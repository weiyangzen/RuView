# swarm_bridge.c 深度研究文档

## 1. 场景与职责

### 1.1 定位
`swarm_bridge.c` 是 ESP32 CSI 节点固件中的 **Swarm 桥接模块**（ADR-066），实现与 Cognitum Seed 协调器的客户端通信。它作为边缘节点与云端/中心协调器之间的桥梁，支持节点注册、心跳维持和幸福感向量（Happiness Vector）上报。

### 1.2 核心职责
- **节点注册**：向 Cognitum Seed 注册本节点，建立身份标识
- **心跳维持**：周期性发送心跳包，保持与 Seed 的连接活性
- **数据上报**：上报边缘处理产生的幸福感向量（8维浮点数组）
- **状态同步**：同步节点的生命体征（vitals）数据到云端

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────────────┐
│                         Cognitum Cloud                               │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐ │
│  │   Seed API      │◄───│   Analytics     │◄───│   Dashboard     │ │
│  │   (HTTP Server) │    │   Engine        │    │   (UI)          │ │
│  └────────┬────────┘    └─────────────────┘    └─────────────────┘ │
└───────────┼─────────────────────────────────────────────────────────┘
            │ HTTP POST
            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         ESP32 CSI Node                               │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐ │
│  │  swarm_bridge   │───▶│  HTTP Client    │───▶│   WiFi STA      │ │
│  │  (Core 0 Task)  │    │  (esp_http_)    │    │   (Network)     │ │
│  └────────┬────────┘    └─────────────────┘    └─────────────────┘ │
│           ▲                                                         │
│           │ 更新 vitals / happiness                                  │
│  ┌────────┴────────┐                                                │
│  │  edge_processing│                                                │
│  │  (DSP Task)     │                                                │
│  └─────────────────┘                                                │
└─────────────────────────────────────────────────────────────────────┘
```

## 2. 功能点目的

### 2.1 核心功能矩阵

| 功能 | 目的 | 触发条件 |
|------|------|----------|
| Registration | 向 Seed 注册节点身份 | 任务启动时一次性 |
| Heartbeat | 维持连接活性，上报基本状态 | 每 30 秒（可配置） |
| Happiness Ingest | 上报 8 维幸福感向量 | 每 5 秒（可配置），且检测到人体存在时 |
| Vitals Sync | 同步生命体征数据 | 随心跳一起上报 |

### 2.2 幸福感向量（Happiness Vector）
8 维浮点数组，用于量化节点的"幸福感"状态：
```c
float happiness[SWARM_VECTOR_DIM];  // SWARM_VECTOR_DIM = 8
```

向量维度含义（由 edge_processing 填充）：
| 索引 | 含义 | 数据源 |
|------|------|--------|
| 0 | 存在检测置信度 | presence_score |
| 1 | 呼吸率 | breathing_rate |
| 2 | 心率 | heartrate |
| 3 | 运动能量 | motion_energy |
| 4-7 | 预留/扩展 | 未来使用 |

### 2.3 Seed Ingest 协议
使用 Seed 的向量存储 API 格式：
```json
{
  "vectors": [[id, [v0, v1, v2, v3, v4, v5, v6, v7]]]
}
```

ID 编码方案：
- Registration: `node_id * 1000000 + 0`
- Heartbeat: `node_id * 1000000 + 100000 + (uptime % 100000)`
- Happiness: `node_id * 1000000 + 200000 + (timestamp / 1000 % 100000)`

## 3. 具体技术实现

### 3.1 关键数据结构

```c
/* 任务配置 */
#define SWARM_TASK_STACK   3072    // 3KB 栈空间
#define SWARM_TASK_PRIO    3       // 任务优先级
#define SWARM_TASK_CORE    0       // 绑定到 Core 0
#define SWARM_HTTP_TIMEOUT 3000    // HTTP 超时 3 秒

/* 模块状态 */
static swarm_config_t  s_cfg;           // 配置副本
static uint8_t         s_node_id;       // 节点 ID
static SemaphoreHandle_t s_mutex;       // 保护共享数据
static TaskHandle_t    s_task_handle;   // 任务句柄

/* 共享数据（受互斥锁保护） */
static edge_vitals_pkt_t s_vitals;      // 最新 vitals
static float             s_happiness[SWARM_VECTOR_DIM];  // 幸福感向量
static bool              s_vitals_valid; // vitals 有效性标志

/* 统计计数器 */
static uint32_t s_cnt_regs;        // 成功注册次数
static uint32_t s_cnt_heartbeats;  // 成功心跳次数
static uint32_t s_cnt_ingests;     // 成功上报次数
static uint32_t s_cnt_errors;      // HTTP 错误次数
```

### 3.2 核心流程

#### 3.2.1 初始化流程
```
swarm_bridge_init(cfg, node_id)
├── 参数校验 (cfg != NULL, seed_url 非空)
├── 复制配置到 s_cfg
├── 应用默认间隔（heartbeat_sec=30, ingest_sec=5）
├── 创建互斥锁 s_mutex
├── 初始化统计计数器
└── 创建 swarm_task 任务（Core 0）
```

#### 3.2.2 任务主循环
```
swarm_task()
├── 构建完整 URL (seed_url + "/api/v1/store/ingest")
├── 初始化 HTTP 客户端
├── 设置 Bearer Token（如果配置）
├── 获取固件版本和本地 IP
├── 执行 Registration POST
│   └── 失败则记录警告，下次心跳重试
│
└── 主循环（每秒轮询）
    ├── vTaskDelay(1秒)
    ├── 加锁获取 vitals 和 happiness 快照
    ├── 获取 uptime 和 free_heap
    │
    ├── 心跳检查（每 heartbeat_sec 秒）
    │   ├── 构建心跳 JSON
    │   │   ├── 包含 happiness 向量
    │   │   └── ID = node_id * 1000000 + 100000 + uptime%100000
    │   └── POST 到 Seed
    │       └── 成功则 s_cnt_heartbeats++
    │
    └── 数据上报检查（每 ingest_sec 秒，且 presence=true）
        ├── 构建 happiness JSON
        │   └── ID = node_id * 1000000 + 200000 + ts/1000%100000
        └── POST 到 Seed
            └── 成功则 s_cnt_ingests++
```

#### 3.2.3 HTTP POST 流程
```
swarm_post_json(client, json, json_len)
├── esp_http_client_set_post_field()
├── esp_http_client_perform()
│   └── 失败则关闭连接，重试一次
├── 检查 HTTP 状态码 (200-299 为成功)
├── 关闭连接（避免 keep-alive 过期）
└── 返回 ESP_OK 或错误码
```

### 3.3 关键代码路径

#### 初始化与任务创建（行 62-108）
```c
esp_err_t swarm_bridge_init(const swarm_config_t *cfg, uint8_t node_id)
{
    // 参数校验
    if (cfg == NULL || cfg->seed_url[0] == '\0') {
        ESP_LOGW(TAG, "seed_url is empty — swarm bridge disabled");
        return ESP_ERR_INVALID_ARG;
    }
    
    // 应用默认配置
    if (s_cfg.heartbeat_sec == 0) s_cfg.heartbeat_sec = 30;
    if (s_cfg.ingest_sec == 0) s_cfg.ingest_sec = 5;
    
    // 创建互斥锁
    s_mutex = xSemaphoreCreateMutex();
    
    // 创建任务（绑定到 Core 0）
    xTaskCreatePinnedToCore(swarm_task, "swarm", SWARM_TASK_STACK,
                            NULL, SWARM_TASK_PRIO, &s_task_handle, SWARM_TASK_CORE);
}
```

#### 心跳构建与发送（行 284-301）
```c
/* Heartbeat ID: node_id * 1000000 + 100000 + ts_sec */
uint32_t hb_id = (uint32_t)s_node_id * 1000000U + 100000U + (uptime_s % 100000U);

char json[SWARM_JSON_BUF];
int len = snprintf(json, sizeof(json),
    "{\"vectors\":[[%lu,[%.4f,%.4f,%.4f,%.4f,%.4f,%.4f,%.4f,%.4f]]]}",
    (unsigned long)hb_id,
    hv[0], hv[1], hv[2], hv[3], hv[4], hv[5], hv[6], hv[7]);

if (swarm_post_json(client, json, len) == ESP_OK) {
    s_cnt_heartbeats++;
}
```

#### 数据更新接口（行 110-135）
```c
void swarm_bridge_update_vitals(const edge_vitals_pkt_t *vitals)
{
    if (vitals == NULL || s_mutex == NULL) return;
    xSemaphoreTake(s_mutex, portMAX_DELAY);
    memcpy(&s_vitals, vitals, sizeof(s_vitals));
    s_vitals_valid = true;
    xSemaphoreGive(s_mutex);
}

void swarm_bridge_update_happiness(const float *vector, uint8_t dim)
{
    if (vector == NULL || s_mutex == NULL) return;
    uint8_t n = (dim < SWARM_VECTOR_DIM) ? dim : SWARM_VECTOR_DIM;
    
    xSemaphoreTake(s_mutex, portMAX_DELAY);
    memcpy(s_happiness, vector, n * sizeof(float));
    // 剩余维度清零
    for (uint8_t i = n; i < SWARM_VECTOR_DIM; i++) s_happiness[i] = 0.0f;
    xSemaphoreGive(s_mutex);
}
```

## 4. 关键代码路径与文件引用

### 4.1 文件内函数调用图
```
swarm_bridge_init(cfg, node_id)
├── xSemaphoreCreateMutex()
└── xTaskCreatePinnedToCore(swarm_task, ...)

swarm_task()
├── esp_http_client_init()
├── esp_http_client_set_header() [Authorization]
├── esp_app_get_description()    [固件版本]
├── swarm_get_ip_str()           [获取本地 IP]
├── swarm_post_json()            [Registration]
│   └── esp_http_client_perform()
└── 主循环
    ├── xSemaphoreTake/Give()    [访问共享数据]
    ├── esp_timer_get_time()
    ├── esp_get_free_heap_size()
    └── swarm_post_json()        [Heartbeat/Ingest]

swarm_bridge_update_vitals(vitals)
└── xSemaphoreTake/Give()

swarm_bridge_update_happiness(vector, dim)
└── xSemaphoreTake/Give()

swarm_bridge_get_stats(regs, heartbeats, ingests, errors)
└── 直接读取计数器（原子操作，无需锁）
```

### 4.2 外部调用关系

#### 调用方（上游）
| 调用方 | 调用函数 | 场景 |
|--------|----------|------|
| `main.c` | `swarm_bridge_init()` | 系统启动时初始化 |
| `main.c` | `swarm_bridge_update_vitals()` | 从主循环更新 vitals |
| `main.c` | `swarm_bridge_update_happiness()` | 从主循环更新 happiness |
| `display_task.c` | `swarm_bridge_get_stats()` | 显示统计信息 |

#### 被调用方（下游）
| 被调用接口 | 所属库 | 用途 |
|------------|--------|------|
| `esp_http_client_*` | ESP-IDF HTTP Client | HTTP 通信 |
| `esp_netif_*` | ESP-IDF Network | 获取本地 IP |
| `esp_app_get_description()` | ESP-IDF App Update | 获取固件版本 |
| `xTaskCreatePinnedToCore()` | FreeRTOS | 创建任务 |
| `xSemaphore*` | FreeRTOS | 线程同步 |

## 5. 依赖与外部交互

### 5.1 头文件依赖
```c
#include "swarm_bridge.h"         // 自身头文件
#include <string.h>               // memcpy, snprintf
#include <stdio.h>                // snprintf
#include "freertos/FreeRTOS.h"    // FreeRTOS 核心
#include "freertos/task.h"        // 任务 API
#include "freertos/semphr.h"      // 信号量
#include "esp_log.h"              // 日志
#include "esp_timer.h"            // 时间戳
#include "esp_system.h"           // esp_get_free_heap_size
#include "esp_app_desc.h"         // 固件版本
#include "esp_netif.h"            // 网络接口
#include "esp_http_client.h"      // HTTP 客户端
```

### 5.2 配置依赖（Kconfig）
| 配置项 | 说明 | 影响 |
|--------|------|------|
| `CONFIG_SWARM_SEED_URL` | Seed 服务器 URL | 目标地址 |
| `CONFIG_SWARM_ZONE_NAME` | 区域名称 | 元数据上报 |
| `CONFIG_SWARM_HEARTBEAT_SEC` | 心跳间隔 | 默认 30s |
| `CONFIG_SWARM_INGEST_SEC` | 上报间隔 | 默认 5s |

### 5.3 与 edge_processing 的交互
```
┌──────────────────┐         ┌──────────────────┐
│ edge_processing  │         │  swarm_bridge    │
│   (DSP Task)     │         │   (Core 0)       │
│                  │         │                  │
│ 产生 vitals 数据  │────────▶│ s_vitals（共享）  │
│ 计算 happiness   │────────▶│ s_happiness（共享）│
│                  │  互斥锁  │                  │
└──────────────────┘         └──────────────────┘
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：Seed 服务器不可达
- **描述**：如果 Seed URL 配置错误或服务器离线，HTTP 请求会超时
- **影响**：任务持续重试，消耗 CPU 和网络资源
- **缓解**：3 秒超时，失败后继续下一次循环
- **残余风险**：无指数退避，可能产生频繁重试

#### 风险 2：内存泄漏
- **描述**：HTTP 客户端连接异常时可能泄漏资源
- **缓解**：每次请求后调用 `esp_http_client_close()`
- **注意**：任务退出时的 `esp_http_client_cleanup()` 不可达代码

#### 风险 3：互斥锁优先级反转
- **描述**：DSP 任务（通常高优先级）可能被 Swarm 任务阻塞
- **当前**：使用普通互斥锁，无优先级继承
- **建议**：考虑使用 `xSemaphoreCreateMutexStatic` 或优先级继承

#### 风险 4：JSON 缓冲区溢出
- **描述**：`SWARM_JSON_BUF = 256` 字节，格式化字符串可能溢出
- **当前**：使用 `snprintf` 限制长度
- **风险**：如果 happiness 值非常大，可能截断

### 6.2 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| `seed_url` 为空 | 返回 ESP_ERR_INVALID_ARG，禁用桥接 | 合理 |
| `heartbeat_sec = 0` | 应用默认值 30 | 合理 |
| `ingest_sec = 0` | 应用默认值 5 | 合理 |
| `dim > SWARM_VECTOR_DIM` | 截断到 8 | 合理 |
| HTTP 返回非 2xx | 记录警告，增加错误计数 | 合理 |
| 网络断开 | HTTP 超时，下次重试 | 合理 |

### 6.3 改进建议

#### 建议 1：实现指数退避
```c
// 当前：固定 1 秒轮询
// 建议：失败后增加退避时间
static uint32_t s_backoff_sec = 1;
if (err != ESP_OK) {
    s_backoff_sec = (s_backoff_sec * 2 > 60) ? 60 : s_backoff_sec * 2;
} else {
    s_backoff_sec = 1;
}
vTaskDelay(pdMS_TO_TICKS(s_backoff_sec * 1000));
```

#### 建议 2：添加连接健康检查
```c
// 建议添加
bool swarm_bridge_is_connected(void);
uint32_t swarm_bridge_get_last_success_time(void);
```

#### 建议 3：支持批量上报
```c
// 当前：每次上报一个向量
// 建议：累积多个样本后批量上报，减少 HTTP 开销
typedef struct {
    float values[SWARM_VECTOR_DIM];
    uint32_t timestamp;
} happiness_sample_t;

#define SWARM_BATCH_SIZE 10
static happiness_sample_t s_batch[SWARM_BATCH_SIZE];
```

#### 建议 4：添加配置热更新
```c
// 建议添加
esp_err_t swarm_bridge_reconfigure(const swarm_config_t *cfg);
// 允许运行时修改 seed_url、heartbeat_sec 等，无需重启
```

#### 建议 5：使用静态内存
```c
// 当前：动态分配互斥锁
// 建议：使用静态互斥锁，避免堆碎片
static StaticSemaphore_t s_mutex_buffer;
static SemaphoreHandle_t s_mutex;
// 初始化：s_mutex = xSemaphoreCreateMutexStatic(&s_mutex_buffer);
```

### 6.4 测试建议
1. **网络恢复测试**：模拟 Seed 离线后恢复，验证自动重连
2. **高负载测试**：高频更新 vitals，验证互斥锁性能
3. **内存测试**：长时间运行，验证无内存泄漏
4. **边界测试**：测试最大/最小 happiness 值，验证 JSON 格式正确
5. **故障注入**：模拟 HTTP 超时、DNS 失败等场景
