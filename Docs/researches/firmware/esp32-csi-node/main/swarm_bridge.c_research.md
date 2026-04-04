# swarm_bridge.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`swarm_bridge.c` 是 ADR-066 架构的实现，作为 **Cognitum Seed 协调器客户端**。它在 ESP32 上运行一个 FreeRTOS 任务，负责将节点注册到 Cognitum Seed 集群，并周期性上报心跳和幸福感向量（happiness vectors）。

### 1.2 架构位置
```
┌─────────────────────────────────────────────────────────────┐
│                    Cognitum Seed 集群                        │
│  (协调器/聚合器，运行在服务器或边缘网关)                       │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTTP POST /api/v1/store/ingest
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                    ESP32 CSI 节点                            │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              swarm_bridge.c (Core 0)                  │   │
│  │  - 注册 (Registration)                                │   │
│  │  - 心跳 (Heartbeat)                                   │   │
│  │  - 幸福感向量 (Happiness Ingest)                      │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              edge_processing.c (Core 1)               │   │
│  │  - 生命体征检测 → 更新 vitals                        │   │
│  │  - 幸福感计算 → 更新 happiness vector                │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责
1. **节点注册**: 启动时向 Seed 注册，获取集群身份
2. **心跳维护**: 周期性发送心跳，证明节点存活
3. **数据上报**: 当检测到人员存在时，上报幸福感向量
4. **统计监控**: 记录注册、心跳、上报和错误计数

---

## 2. 功能点目的

### 2.1 三种上报类型

| 类型 | ID 编码 | 触发条件 | 数据内容 |
|------|---------|---------|---------|
| **Registration** | `node_id * 1000000` | 任务启动时 | 8维零向量 |
| **Heartbeat** | `node_id * 1000000 + 100000 + ts` | 每 `heartbeat_sec` 秒 | 8维 happiness 向量 |
| **Happiness Ingest** | `node_id * 1000000 + 200000 + ts` | 每 `ingest_sec` 秒且 presence=1 | 8维 happiness 向量 |

### 2.2 ID 编码方案
```c
// 注册: type_code = 0
uint32_t reg_id = (uint32_t)s_node_id * 1000000U;

// 心跳: type_code = 1 (100000 偏移)
uint32_t hb_id = (uint32_t)s_node_id * 1000000U + 100000U + (uptime_s % 100000U);

// 幸福感: type_code = 2 (200000 偏移)
uint32_t h_id = (uint32_t)s_node_id * 1000000U + 200000U + (ts / 1000U % 100000U);
```

### 2.3 Seed 数据格式
```json
{
  "vectors": [
    [123000000, [0.1234, 0.5678, 0.9012, 0.3456, 0.7890, 0.1234, 0.5678, 0.9012]]
  ]
}
```
- 向量 ID: uint64 编码的节点+类型+时间戳
- 向量数据: 8 维 float32 数组

---

## 3. 具体技术实现

### 3.1 任务配置
```c
#define SWARM_TASK_STACK   3072    // 3 KB 栈空间
#define SWARM_TASK_PRIO    3       // 中等优先级
#define SWARM_TASK_CORE    0       // 运行在 Core 0 (WiFi 任务同核)
#define SWARM_HTTP_TIMEOUT 3000    // HTTP 超时 3 秒
```

### 3.2 模块状态结构
```c
typedef struct {
    char     seed_url[64];      // Seed 基础 URL
    char     seed_token[64];    // Bearer Token (配对获取)
    char     zone_name[16];     // 区域名称
    uint16_t heartbeat_sec;     // 心跳间隔 (默认 30s)
    uint16_t ingest_sec;        // 上报间隔 (默认 5s)
    uint8_t  enabled;           // 启用开关
} swarm_config_t;
```

### 3.3 共享数据保护
```c
static SemaphoreHandle_t s_mutex;        // 互斥锁
static edge_vitals_pkt_t s_vitals;       // 生命体征 (受保护)
static float             s_happiness[SWARM_VECTOR_DIM];  // 幸福感向量 (受保护)
static bool              s_vitals_valid; // 数据有效性标志
```

### 3.4 主任务循环
```c
static void swarm_task(void *arg)
{
    // 1. 构建完整 URL: seed_url + "/api/v1/store/ingest"
    // 2. 创建 HTTP 客户端
    // 3. 设置 Bearer Token (如果配置)
    // 4. 发送注册 POST
    // 5. 进入主循环:
    //    - 每秒唤醒一次
    //    - 检查心跳间隔，发送心跳
    //    - 检查上报间隔且 presence=1，发送幸福感向量
    //    - 使用互斥锁访问共享数据
}
```

### 3.5 HTTP 发送与重试
```c
static esp_err_t swarm_post_json(client, json, json_len)
{
    esp_http_client_set_post_field(client, json, json_len);
    
    // 第一次尝试
    err = esp_http_client_perform(client);
    if (err != ESP_OK) {
        // 连接可能被 Seed 关闭，关闭本地端并重试
        esp_http_client_close(client);
        err = esp_http_client_perform(client);  // 重试一次
    }
    
    // 检查 HTTP 状态码
    int status = esp_http_client_get_status_code(client);
    esp_http_client_close(client);  // 每次请求后关闭，避免 keep-alive 问题
    
    return (status >= 200 && status < 300) ? ESP_OK : ESP_FAIL;
}
```

### 3.6 数据更新接口
```c
// 从 edge_processing 更新生命体征
void swarm_bridge_update_vitals(const edge_vitals_pkt_t *vitals)
{
    xSemaphoreTake(s_mutex, portMAX_DELAY);
    memcpy(&s_vitals, vitals, sizeof(s_vitals));
    s_vitals_valid = true;
    xSemaphoreGive(s_mutex);
}

// 更新幸福感向量
void swarm_bridge_update_happiness(const float *vector, uint8_t dim)
{
    xSemaphoreTake(s_mutex, portMAX_DELAY);
    // 复制数据，超出维度部分填 0
    xSemaphoreGive(s_mutex);
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用关系
```
swarm_bridge.c
├── swarm_bridge_init(cfg, node_id)
│   ├── 验证参数
│   ├── 应用默认值
│   ├── xSemaphoreCreateMutex()
│   └── xTaskCreatePinnedToCore(swarm_task, ..., CORE 0)
│
├── swarm_bridge_update_vitals(vitals)
│   └── [从 edge_processing.c 调用]
│
├── swarm_bridge_update_happiness(vector, dim)
│   └── [从 edge_processing.c 调用]
│
├── swarm_bridge_get_stats(...)
│   └── [查询接口]
│
└── swarm_task() [私有任务]
    ├── swarm_post_json() [HTTP 发送]
    ├── swarm_get_ip_str() [获取本地 IP]
    └── 主循环 (心跳 + 上报)
```

### 4.2 被调用方
| 调用者文件 | 调用函数 | 场景 |
|-----------|---------|------|
| `main.c` | `swarm_bridge_init()` | 系统启动时初始化 |
| `edge_processing.c` | `swarm_bridge_update_vitals()` | 每帧更新生命体征 |
| `edge_processing.c` | `swarm_bridge_update_happiness()` | 计算幸福感后更新 |
| `ota_update.c` (可能) | `swarm_bridge_get_stats()` | 状态查询 |

### 4.3 依赖的头文件
```c
#include "swarm_bridge.h"           // 自身接口
#include <string.h>
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "freertos/semphr.h"
#include "esp_log.h"
#include "esp_timer.h"
#include "esp_system.h"
#include "esp_app_desc.h"           // 固件版本
#include "esp_netif.h"              // IP 地址获取
#include "esp_http_client.h"        // HTTP 客户端
```

---

## 5. 依赖与外部交互

### 5.1 外部系统依赖
| 系统 | 用途 |
|------|------|
| Cognitum Seed | HTTP 接收端，集群协调器 |
| FreeRTOS | 任务调度、互斥锁 |
| ESP-IDF HTTP Client | HTTP POST 请求 |
| ESP-IDF Netif | 获取本地 IP 地址 |
| Edge Processing | 提供生命体征和幸福感数据 |

### 5.2 网络协议
- **传输**: HTTP/1.1 (TCP)
- **方法**: POST
- **端点**: `/api/v1/store/ingest`
- **认证**: Bearer Token (可选)
- **内容类型**: `application/json`

### 5.3 配置集成
```c
// 从 nvs_config.h 加载的配置
seed_url[64]         // 如 "http://192.168.1.10:8080"
seed_token[64]       // 配对获取的 JWT
zone_name[16]        // 如 "bedroom"
swarm_heartbeat_sec  // 默认 30
swarm_ingest_sec     // 默认 5
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: HTTP 阻塞影响 WiFi 任务
- **问题**: HTTP 请求在 Core 0 执行，与 WiFi 任务同核
- **影响**: 3 秒超时可能阻塞 CSI 采集
- **缓解**: 已设置 3 秒超时，但无异步机制

#### 风险 2: Seed 不可用时无限重试
- **问题**: 每次心跳/上报失败仅记录错误，无退避
- **影响**: 网络分区时持续消耗资源
- **缓解**: 错误计数增加，但无指数退避

#### 风险 3: 共享数据竞态
- **问题**: `s_vitals_valid` 读取时未加锁（主循环中）
- **影响**: 可能读到半更新状态
- **代码位置**: 主循环中 `vit_valid = s_vitals_valid` 在锁外

#### 风险 4: JSON 缓冲区溢出
- **问题**: `SWARM_JSON_BUF = 256` 固定大小
- **风险**: 如果向量维度增加或格式变化可能溢出
- **当前**: snprintf 使用正确，但无动态检查

### 6.2 边界条件

| 边界条件 | 当前行为 | 建议 |
|---------|---------|------|
| seed_url 为空 | 禁用桥接，返回 ESP_ERR_INVALID_ARG | 合理 |
| heartbeat_sec = 0 | 应用默认值 30 | 合理 |
| ingest_sec = 0 | 应用默认值 5 | 合理 |
| HTTP 超时 | 3 秒后失败，记录错误 | 可配置更好 |
| 向量维度 > 8 | 截断到 8 维 | 应报错或动态分配 |
| presence = 0 | 跳过幸福感上报 | 符合设计 |

### 6.3 改进建议

#### 建议 1: 添加指数退避
```c
static uint32_t s_retry_delay_ms = 1000;
static uint32_t s_consecutive_errors = 0;

// 失败时
s_consecutive_errors++;
s_retry_delay_ms = MIN(s_retry_delay_ms * 2, 60000);  // 最大 60s

// 成功时
s_consecutive_errors = 0;
s_retry_delay_ms = 1000;
```

#### 建议 2: 异步 HTTP 支持
```c
// 使用 esp_http_client 的异步模式或自定义队列
static QueueHandle_t s_http_queue;
// 生产者: swarm_task 入队请求
// 消费者: 专用 HTTP 任务处理发送
```

#### 建议 3: 更丰富的上报数据
```c
// 当前仅上报 happiness 向量
// 建议添加:
- 节点健康状态 (CPU, 内存, WiFi RSSI)
- 处理统计 (帧率, 丢帧数)
- 区域环境 (温度, 湿度 - 如果有传感器)
```

#### 建议 4: 断线缓存
```c
static swarm_cached_msg_t s_cache[SWARM_CACHE_SIZE];
// Seed 不可用时缓存上报数据
// 恢复后批量发送
```

#### 建议 5: 动态配置更新
```c
esp_err_t swarm_bridge_reconfigure(const swarm_config_t *cfg);
// 支持运行时更新配置，无需重启
```

#### 建议 6: 完善统计信息
```c
typedef struct {
    uint32_t regs;
    uint32_t heartbeats;
    uint32_t ingests;
    uint32_t errors;
    uint32_t last_latency_ms;      // 上次请求延迟
    uint32_t avg_latency_ms;       // 平均延迟
    char last_error[64];           // 上次错误信息
} swarm_stats_t;
```

### 6.4 测试建议
1. **Seed 故障测试**: 断开 Seed 网络，验证错误处理
2. **高负载测试**: 模拟 100 节点同时注册
3. **长时间测试**: 7x24 小时心跳稳定性
4. **网络切换测试**: WiFi 断开/重连后的恢复
5. **内存泄漏测试**: 频繁创建/销毁客户端
