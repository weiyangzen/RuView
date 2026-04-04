# swarm_bridge.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`swarm_bridge.c` 是 **ADR-066** 架构的实现核心，作为 ESP32 CSI 节点与 Cognitum Seed 协调器之间的桥梁。它实现了一个 FreeRTOS 任务，负责节点注册、心跳维护和幸福度向量（Happiness Vector）的周期性上报。

### 1.2 运行环境
- **硬件平台**: ESP32-S3
- **操作系统**: FreeRTOS (Core 0)
- **网络协议**: HTTP/1.1 over TCP
- **执行上下文**: 独立的 FreeRTOS 任务，固定运行在 Core 0

### 1.3 核心职责
1. **节点注册**: 启动时向 Seed 发送注册请求，建立节点身份
2. **心跳维护**: 周期性发送心跳包，证明节点存活
3. **数据摄取**: 当检测到人员存在时，发送 8 维幸福度向量
4. **统计追踪**: 记录注册、心跳、摄取次数和错误计数

---

## 2. 功能点目的

### 2.1 功能模块矩阵

| 功能 | 目的 | 触发频率 |
|------|------|---------|
| `swarm_bridge_init()` | 初始化桥接模块，启动后台任务 | 应用启动时一次 |
| `swarm_bridge_update_vitals()` | 接收最新生命体征数据 | 每帧 CSI 处理完成 |
| `swarm_bridge_update_happiness()` | 更新幸福度向量 | 边缘处理模块计算后 |
| `swarm_bridge_get_stats()` | 获取统计信息 | 调试/监控时 |

### 2.2 任务调度设计
```
┌─────────────────────────────────────────────────────────────┐
│                    swarm_task (Core 0)                       │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  初始化阶段                                          │    │
│  │  ├── 构建完整 URL (seed_url + /api/v1/store/ingest)  │    │
│  │  ├── 创建 HTTP 客户端                                │    │
│  │  ├── 设置 Bearer Token (如配置)                      │    │
│  │  └── 发送注册 POST                                   │    │
│  └─────────────────────────────────────────────────────┘    │
│                          │                                   │
│                          ▼                                   │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  主循环 (每秒唤醒)                                    │    │
│  │  ├── 获取互斥锁，复制共享数据                          │    │
│  │  ├── 检查心跳间隔，如到期则发送心跳                    │    │
│  │  ├── 检查摄取间隔，如到期且有存在检测则发送向量        │    │
│  │  └── vTaskDelay(1s)                                  │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

```c
/* 模块配置 */
static swarm_config_t  s_cfg;           // 配置副本
static uint8_t         s_node_id;       // 节点 ID
static SemaphoreHandle_t s_mutex;       // 数据保护互斥锁
static TaskHandle_t    s_task_handle;   // 任务句柄

/* 共享数据 (受互斥锁保护) */
static edge_vitals_pkt_t s_vitals;      // 最新生命体征
static float             s_happiness[SWARM_VECTOR_DIM];  // 8 维向量
static bool              s_vitals_valid; // 数据有效性标志

/* 统计计数器 */
static uint32_t s_cnt_regs;        // 成功注册次数
static uint32_t s_cnt_heartbeats;  // 成功心跳次数
static uint32_t s_cnt_ingests;     // 成功摄取次数
static uint32_t s_cnt_errors;      // HTTP 错误次数
```

### 3.2 任务参数配置
```c
#define SWARM_TASK_STACK   3072   // 3KB 栈空间 (HTTP 客户端使用 ~2.5KB)
#define SWARM_TASK_PRIO    3      // 任务优先级
#define SWARM_TASK_CORE    0      // 固定在 Core 0
#define SWARM_HTTP_TIMEOUT 3000   // HTTP 超时 3 秒
```

### 3.3 Seed 摄取端点
```c
#define SWARM_INGEST_PATH  "/api/v1/store/ingest"
```

### 3.4 ID 生成方案
Seed 使用向量格式: `{"vectors":[[u64_id, [f32; 8]]]}`

ID 编码方案 (基于 node_id):
- **注册 ID**: `node_id * 1000000 + 0` (type_code = 0)
- **心跳 ID**: `node_id * 1000000 + 100000 + (uptime_s % 100000)` (type_code = 1)
- **摄取 ID**: `node_id * 1000000 + 200000 + (ts / 1000 % 100000)` (type_code = 2)

### 3.5 关键流程

#### 3.5.1 初始化流程
```
swarm_bridge_init(cfg, node_id)
├── 参数校验 (cfg != NULL, seed_url 非空)
├── 复制配置到静态变量
├── 应用默认值 (heartbeat_sec=30, ingest_sec=5)
├── 创建互斥锁
├── 初始化统计计数器
├── 创建 FreeRTOS 任务 (swarm_task)
└── 返回 ESP_OK 或错误码
```

#### 3.5.2 HTTP POST 流程
```
swarm_post_json(client, json, json_len)
├── 设置 POST 字段
├── esp_http_client_perform() 执行请求
│   └── 如果失败，关闭连接并重试一次
├── 获取 HTTP 状态码
├── 关闭连接 (避免 keep-alive 过期)
└── 返回 ESP_OK (2xx) 或错误
```

#### 3.5.3 心跳/摄取 JSON 格式
```json
{
  "vectors": [
    [
      123000100,           // ID: node_id * 1000000 + 100000 + ts
      [
        0.85,              // happiness[0]: presence score
        0.23,              // happiness[1]: motion energy
        0.67,              // happiness[2]: breathing rate normalized
        0.45,              // happiness[3]: heart rate normalized
        0.12,              // happiness[4]: variance mean
        0.89,              // happiness[5]: person count normalized
        0.00,              // happiness[6]: fall risk
        0.95               // happiness[7]: RSSI normalized
      ]
    ]
  ]
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用关系
```
swarm_bridge.c
├── swarm_bridge_init()           [公共 API]
├── swarm_bridge_update_vitals()  [公共 API]
├── swarm_bridge_update_happiness() [公共 API]
├── swarm_bridge_get_stats()      [公共 API]
├── swarm_task()                  [任务入口]
│   ├── swarm_post_json()         [HTTP 辅助]
│   └── swarm_get_ip_str()        [IP 获取辅助]
```

### 4.2 外部调用方
| 调用方文件 | 调用函数 | 用途 |
|-----------|---------|------|
| `main.c` | `swarm_bridge_init()` | 应用启动时初始化桥接 |
| `edge_processing.c` | `swarm_bridge_update_vitals()` | 推送最新生命体征 |
| `edge_processing.c` | `swarm_bridge_update_happiness()` | 推送幸福度向量 |

### 4.3 关键代码片段

**注册 POST** (行 241-257):
```c
uint32_t reg_id = (uint32_t)s_node_id * 1000000U;
char json[SWARM_JSON_BUF];
int len = snprintf(json, sizeof(json),
    "{\"vectors\":[[%lu,[0,0,0,0,0,0,0,0]]]}",
    (unsigned long)reg_id);

if (swarm_post_json(client, json, len) == ESP_OK) {
    s_cnt_regs++;
    ESP_LOGI(TAG, "registered node %u with seed (id=%lu)", ...);
}
```

**心跳发送** (行 284-301):
```c
bool presence = vit_valid && (vit.flags & 0x01);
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

**摄取条件判断** (行 303-321):
```c
if ((now - last_ingest) >= pdMS_TO_TICKS(s_cfg.ingest_sec * 1000U)) {
    last_ingest = now;
    
    bool presence = vit_valid && (vit.flags & 0x01);
    if (presence) {
        // 发送摄取向量
    }
}
```

---

## 5. 依赖与外部交互

### 5.1 头文件依赖
| 头文件 | 用途 |
|--------|------|
| `swarm_bridge.h` | 自身接口定义 |
| `<string.h>` | `memcpy`, `memset`, `snprintf` |
| `<stdio.h>` | 标准 I/O |
| `freertos/FreeRTOS.h` | FreeRTOS 核心 |
| `freertos/task.h` | 任务管理 |
| `freertos/semphr.h` | 互斥锁 |
| `esp_log.h` | 日志系统 |
| `esp_timer.h` | 高精度计时 |
| `esp_system.h` | `esp_get_free_heap_size` |
| `esp_app_desc.h` | 固件版本信息 |
| `esp_netif.h` | 网络接口信息 |
| `esp_http_client.h` | HTTP 客户端 |

### 5.2 外部模块依赖
```
swarm_bridge.c
├── edge_processing.h
│   └── edge_vitals_pkt_t (生命体征数据结构)
├── nvs_config.h (通过 main.c 间接)
│   └── seed_url, seed_token, zone_name 等配置
└── esp_http_client (ESP-IDF 组件)
    └── HTTP 通信能力
```

### 5.3 Seed 服务器交互
```
ESP32 Node                              Cognitum Seed
     │                                         │
     │ POST /api/v1/store/ingest               │
     │ {vectors:[[reg_id, [0,0,0,0,0,0,0,0]]]} │
     │────────────────────────────────────────>│
     │                                         │
     │                              200 OK     │
     │<────────────────────────────────────────│
     │                                         │
     │ [每隔 heartbeat_sec 秒]                  │
     │ POST /api/v1/store/ingest               │
     │ {vectors:[[hb_id, [h0..h7]]]}            │
     │────────────────────────────────────────>│
     │                                         │
     │ [当 presence=true, 每隔 ingest_sec 秒]   │
     │ POST /api/v1/store/ingest               │
     │ {vectors:[[ingest_id, [h0..h7]]]}        │
     │────────────────────────────────────────>│
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: Seed 不可达导致持续重试
- **描述**: 如果 Seed 服务器不可达，每次心跳/摄取都会失败并重试
- **影响**: 浪费 CPU 和网络资源，日志刷屏
- **缓解**: 当前实现每次失败后关闭连接，下次重新建立
- **建议**: 实现指数退避，或标记 Seed 为"不可达"后降低重试频率

#### 风险 2: 内存压力
- **描述**: 每个 HTTP 请求需要分配缓冲区，在内存紧张时可能失败
- **影响**: 无法发送心跳，Seed 可能标记节点为离线
- **缓解**: 使用固定大小的栈缓冲区 (256 字节 JSON)
- **建议**: 监控 `s_cnt_errors`，超过阈值时报警

#### 风险 3: 时间回绕
- **描述**: `uptime_s` 使用 32 位无符号整数，约 136 年后回绕
- **影响**: ID 生成可能冲突（但概率极低）
- **缓解**: 使用 `% 100000` 限制范围

#### 风险 4: 幸福度向量语义不明确
- **描述**: 8 维向量的每个维度含义未在代码中明确定义
- **影响**: Seed 端解析困难，不同版本可能不兼容
- **建议**: 在 manifest 或配置中明确定义各维度含义

### 6.2 边界条件

| 边界条件 | 行为 |
|---------|------|
| seed_url 为空 | 初始化返回 ESP_ERR_INVALID_ARG，桥接禁用 |
| heartbeat_sec = 0 | 应用默认值 30 秒 |
| ingest_sec = 0 | 应用默认值 5 秒 |
| vitals_valid = false | 心跳中 presence = false |
| HTTP 超时 (3s) | 关闭连接，记录错误，下次重试 |
| 网络断开 | 持续失败，错误计数增加 |

### 6.3 改进建议

#### 建议 1: 连接池优化
```c
// 当前: 每次请求后关闭连接
// 建议: 保持连接，使用 HTTP keep-alive，失败时再重建
#define SWARM_KEEP_ALIVE_IDLE_MS 30000  // 30 秒空闲后关闭
```

#### 建议 2: 批量上报
```c
// 当前: 每个事件单独 POST
// 建议: 累积多个事件后批量发送，减少 HTTP 开销
typedef struct {
    uint32_t timestamp;
    float vector[SWARM_VECTOR_DIM];
} swarm_event_t;

#define SWARM_BATCH_SIZE 10
```

#### 建议 3: 离线缓存
```c
// 当 Seed 不可达时，缓存事件到 SPIFFS
// 恢复连接后批量补发
#define SWARM_OFFLINE_CACHE_SIZE (64 * 1024)  // 64KB
```

#### 建议 4: 健康检查端点
```c
// 添加本地 HTTP 端点，暴露桥接状态
GET /swarm/status
{
    "registered": true,
    "last_heartbeat_ms": 12345,
    "heartbeats_sent": 100,
    "heartbeats_failed": 2,
    "seed_url": "http://192.168.1.10:8080"
}
```

#### 建议 5: 动态配置更新
```c
// 支持运行时更新配置，无需重启
esp_err_t swarm_bridge_reconfigure(const swarm_config_t *cfg);
```

### 6.4 测试建议
1. **Seed 故障测试**: 模拟 Seed 服务器崩溃，观察节点行为
2. **网络抖动测试**: 模拟高延迟、丢包网络环境
3. **内存压力测试**: 在低内存条件下测试 HTTP 请求处理
4. **长时间运行测试**: 验证 7x24 小时心跳稳定性
5. **并发安全测试**: 验证 `update_vitals` 和 `update_happiness` 的线程安全

---

## 7. 相关文档与参考

- **ADR-066**: Swarm Bridge 架构设计文档
- **Cognitum Seed API**: `/api/v1/store/ingest` 端点规范
- **ESP-IDF HTTP Client**: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/protocols/esp_http_client.html
- **FreeRTOS Task Management**: 任务优先级、亲和性配置
