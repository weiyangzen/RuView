# swarm_bridge.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`swarm_bridge.c` 是 ESP32 CSI 节点的 **Swarm 桥接模块**（ADR-066 实现），负责与 Cognitum Seed 协调器通信。它实现了边缘节点到云端协调器的注册、心跳保活和幸福感向量（Happiness Vector）上报功能，是分布式感知系统中节点自治和集群协调的关键组件。

### 1.2 运行环境
- **硬件平台**: ESP32-S3
- **操作系统**: FreeRTOS（ESP-IDF 框架）
- **网络协议**: HTTP/1.1 over TCP（ESP HTTP Client）
- **核心绑定**: Core 0（与 WiFi 任务同核心，避免跨核心通信开销）
- **任务参数**: 3KB 栈空间，优先级 3

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────────────┐
│                         Cognitum Seed                               │
│                    (集群协调器 / 云端控制器)                          │
│                         ▲                                           │
│                         │ HTTP POST                                  │
│    ┌────────────────────┼─────────────────────────────────────┐    │
│    │                    │                                     │    │
│    │    ESP32 CSI Node (Swarm Bridge - Core 0)               │    │
│    │  ┌─────────────────┴─────────────────────────────────┐  │    │
│    │  │              swarm_bridge.c                        │  │    │
│    │  │  - Registration (节点注册)                         │  │    │
│    │  │  - Heartbeat (心跳保活)                            │  │    │
│    │  │  - Happiness Ingest (幸福感向量上报)               │  │    │
│    │  └───────────────────────────────────────────────────┘  │    │
│    │                         │                               │    │
│    │                         ▼                               │    │
│    │              ┌─────────────────────┐                    │    │
│    │              │   ESP HTTP Client   │                    │    │
│    │              └─────────────────────┘                    │    │
│    └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 | 触发频率 | 数据格式 |
|------|------|----------|----------|
| **Registration** | 向 Seed 注册节点，建立身份 | 启动时一次 | `{"vectors":[[id,[0,0,0,0,0,0,0,0]]]}` |
| **Heartbeat** | 保活检测，上报节点状态 | 默认 30 秒 | `{"vectors":[[id,[v0,v1,v2,v3,v4,v5,v6,v7]]]}` |
| **Happiness Ingest** | 上报边缘处理结果（有人时） | 默认 5 秒 | 同 Heartbeat |

### 2.2 幸福感向量（Happiness Vector）

8 维浮点向量，用于跨区域分析和集群决策：
```c
#define SWARM_VECTOR_DIM  8

// 向量内容（由 edge_processing 或 WASM 模块填充）：
// [0] - 存在检测置信度
// [1] - 呼吸率 (BPM)
// [2] - 心率 (BPM)
// [3] - 运动能量
// [4] - 多人数目
// [5-7] - 保留/扩展
```

### 2.3 ID 编码方案

```c
// ID 格式: node_id * 1000000 + type_code + timestamp
// type_code: 0=注册, 100000=心跳, 200000=幸福感

uint32_t reg_id = (uint32_t)s_node_id * 1000000U;                    // 注册
uint32_t hb_id  = (uint32_t)s_node_id * 1000000U + 100000U + ts;     // 心跳
uint32_t h_id   = (uint32_t)s_node_id * 1000000U + 200000U + ts;     // 幸福感
```

---

## 3. 具体技术实现

### 3.1 数据结构

```c
// 模块配置（从 NVS 加载）
typedef struct {
    char     seed_url[64];      // Seed 基础 URL
    char     seed_token[64];    // Bearer Token（配对时获得）
    char     zone_name[16];     // 区域名称（如 "bedroom"）
    uint16_t heartbeat_sec;     // 心跳间隔（默认 30s）
    uint16_t ingest_sec;        // 上报间隔（默认 5s）
    uint8_t  enabled;           // 启用标志
} swarm_config_t;

// 共享数据（受互斥锁保护）
static edge_vitals_pkt_t s_vitals;      // 最新生命体征
static float             s_happiness[SWARM_VECTOR_DIM];  // 幸福感向量
static bool              s_vitals_valid;                 // 数据有效性

// 统计计数器
static uint32_t s_cnt_regs;        // 成功注册次数
static uint32_t s_cnt_heartbeats;  // 成功心跳次数
static uint32_t s_cnt_ingests;     // 成功上报次数
static uint32_t s_cnt_errors;      // HTTP 错误次数
```

### 3.2 任务生命周期

```
swarm_bridge_init(cfg, node_id)
    ├── 参数校验（seed_url 非空）
    ├── 应用默认值（heartbeat_sec=30, ingest_sec=5）
    ├── 创建互斥锁
    ├── 初始化统计计数器
    └── xTaskCreatePinnedToCore(swarm_task, ..., Core 0)

swarm_task()
    ├── 构建完整 URL（seed_url + "/api/v1/store/ingest"）
    ├── 创建 HTTP 客户端
    ├── 设置请求头（Content-Type, Authorization）
    ├── 发送注册 POST
    └── 进入主循环:
            ├── 每秒唤醒一次（vTaskDelay 1000ms）
            ├── 快照共享数据（加锁）
            ├── 检查心跳间隔 → 发送心跳 POST
            └── 检查上报间隔 + 有人检测 → 发送幸福感 POST
```

### 3.3 HTTP 通信机制

```c
// 请求配置
esp_http_client_config_t http_cfg = {
    .url        = "http://192.168.1.10:8080/api/v1/store/ingest",
    .method     = HTTP_METHOD_POST,
    .timeout_ms = 3000,  // 3 秒超时
};

// 请求头
Content-Type: application/json
Authorization: Bearer <seed_token>  // 如果配置了 token

// 请求体（Seed tuple 格式）
{"vectors":[[123000000,[0.8500,15.5000,72.3000,0.1200,1.0000,0,0,0]]]}
```

### 3.4 错误处理与重试

```c
static esp_err_t swarm_post_json(esp_http_client_handle_t client,
                                 const char *json, int json_len)
{
    esp_http_client_set_post_field(client, json, json_len);
    
    // 第一次尝试
    esp_err_t err = esp_http_client_perform(client);
    if (err != ESP_OK) {
        // 连接可能被 Seed 关闭，关闭并重试
        esp_http_client_close(client);
        err = esp_http_client_perform(client);  // 第二次尝试
        if (err != ESP_OK) {
            s_cnt_errors++;
            return err;
        }
    }
    
    // 检查 HTTP 状态码
    int status = esp_http_client_get_status_code(client);
    esp_http_client_close(client);  // 每次请求后关闭连接
    
    if (status < 200 || status >= 300) {
        s_cnt_errors++;
        return ESP_FAIL;
    }
    return ESP_OK;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用关系

```
swarm_bridge.c
├── swarm_bridge_init() ──────┐
├── swarm_bridge_update_vitals() ──┤
├── swarm_bridge_update_happiness()┼──▶ 共享数据更新（加锁）
├── swarm_bridge_get_stats() ──────┤
│
└── swarm_task() ──────────────────┐
        ├── swarm_post_json() ─────┤
        ├── swarm_get_ip_str() ────┼──▶ HTTP 通信辅助
        └── 主循环逻辑 ────────────┘
```

### 4.2 外部调用方

| 调用方文件 | 调用函数 | 用途 |
|------------|----------|------|
| `main.c` | `swarm_bridge_init()` | 系统初始化时启动 Swarm 桥接 |
| `main.c` | 检查 `g_nvs_config.seed_url` | 条件决定是否启用 Swarm |
| `edge_processing.c` | `swarm_bridge_update_vitals()` | 更新生命体征数据 |
| `edge_processing.c` | `swarm_bridge_update_happiness()` | 更新幸福感向量 |

### 4.3 关键代码片段

#### 4.3.1 任务创建与配置
```c
// 行 93-107: 初始化任务
BaseType_t ret = xTaskCreatePinnedToCore(
    swarm_task, "swarm", SWARM_TASK_STACK, NULL,
    SWARM_TASK_PRIO, &s_task_handle, SWARM_TASK_CORE);

ESP_LOGI(TAG, "bridge init OK — seed=%s zone=%s hb=%us ingest=%us",
         s_cfg.seed_url, s_cfg.zone_name,
         s_cfg.heartbeat_sec, s_cfg.ingest_sec);
```

#### 4.3.2 心跳发送逻辑
```c
// 行 285-301: 心跳处理
if ((now - last_heartbeat) >= pdMS_TO_TICKS(s_cfg.heartbeat_sec * 1000U)) {
    last_heartbeat = now;
    
    bool presence = vit_valid && (vit.flags & 0x01);
    
    // ID: node_id * 1000000 + 100000 + timestamp
    uint32_t hb_id = (uint32_t)s_node_id * 1000000U + 100000U + (uptime_s % 100000U);
    
    char json[SWARM_JSON_BUF];
    int len = snprintf(json, sizeof(json),
        "{\"vectors\":[[%lu,[%.4f,%.4f,%.4f,%.4f,%.4f,%.4f,%.4f,%.4f]]]}",
        (unsigned long)hb_id,
        hv[0], hv[1], hv[2], hv[3], hv[4], hv[5], hv[6], hv[7]);
    
    if (swarm_post_json(client, json, len) == ESP_OK) {
        s_cnt_heartbeats++;
    }
}
```

#### 4.3.3 有人检测与幸福感上报
```c
// 行 304-321: 幸福感上报（仅在检测到有人时）
if ((now - last_ingest) >= pdMS_TO_TICKS(s_cfg.ingest_sec * 1000U)) {
    last_ingest = now;
    
    bool presence = vit_valid && (vit.flags & 0x01);
    if (presence) {
        // 发送幸福感向量...
    }
}
```

---

## 5. 依赖与外部交互

### 5.1 头文件依赖

| 头文件 | 来源 | 用途 |
|--------|------|------|
| `swarm_bridge.h` | 本地 | 接口定义和数据结构 |
| `edge_processing.h` | 本地 | `edge_vitals_pkt_t` 类型 |
| `freertos/FreeRTOS.h` | ESP-IDF | FreeRTOS 核心 API |
| `freertos/task.h` | ESP-IDF | 任务管理 |
| `freertos/semphr.h` | ESP-IDF | 互斥锁 |
| `esp_http_client.h` | ESP-IDF | HTTP 客户端 |
| `esp_netif.h` | ESP-IDF | 网络接口（获取本地 IP） |
| `esp_app_desc.h` | ESP-IDF | 固件版本信息 |

### 5.2 外部模块交互

```
┌─────────────────────────────────────────────────────────────────────┐
│                        外部交互图                                    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────────┐                                               │
│  │   main.c         │──▶ swarm_bridge_init()                        │
│  │  (系统初始化)     │                                               │
│  └──────────────────┘                                               │
│           │                                                          │
│           ▼                                                          │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    swarm_bridge.c                              │  │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌───────────────┐  │  │
│  │  │ FreeRTOS Task   │  │ Mutex           │  │ HTTP Client   │  │  │
│  │  │ (Core 0)        │  │ (数据保护)       │  │ (ESP-IDF)     │  │  │
│  │  └─────────────────┘  └─────────────────┘  └───────┬───────┘  │  │
│  │                                                    │          │  │
│  └────────────────────────────────────────────────────┼──────────┘  │
│                                                       │              │
│                                                       ▼              │
│                                           ┌───────────────────────┐ │
│                                           │   Cognitum Seed       │ │
│                                           │   /api/v1/store/ingest│ │
│                                           └───────────────────────┘ │
│                                                                      │
│  ┌──────────────────┐                                               │
│  │ edge_processing.c│──▶ swarm_bridge_update_vitals()               │
│  │                  │──▶ swarm_bridge_update_happiness()            │
│  └──────────────────┘                                               │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 5.3 配置集成

```c
// nvs_config.h 中的 Swarm 相关配置
typedef struct {
    char     seed_url[64];         // Seed URL
    char     seed_token[64];       // Bearer Token
    char     zone_name[16];        // 区域名称
    uint16_t swarm_heartbeat_sec;  // 心跳间隔
    uint16_t swarm_ingest_sec;     // 上报间隔
} nvs_config_t;
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| HTTP 连接失败 | 中 | Seed 不可达导致持续重试 | 指数退避、离线缓存 |
| 内存不足 | 中 | 3KB 栈 + HTTP 客户端 ~2.5KB | 使用静态缓冲区、PSRAM |
| 时间漂移 | 低 | TickCount 溢出（约 49.7 天） | FreeRTOS 自动处理 |
| Token 泄露 | 高 | Bearer Token 在内存中明文存储 | 考虑加密存储 |

### 6.2 边界条件

1. **最大 URL 长度**: 128 字节（seed_url + ingest path）
2. **JSON 缓冲区**: 256 字节（足够容纳 8 维向量）
3. **向量维度**: 固定 8 维，超出部分被截断
4. **HTTP 超时**: 3 秒，局域网 Seed 应 <100ms 响应

### 6.3 改进建议

#### 6.3.1 短期优化
1. **离线缓存**: 当 Seed 不可达时，缓存最近 N 条数据，恢复后批量上报
2. **指数退避**: 连接失败后增加重试间隔（1s → 2s → 4s → ... → 60s）
3. **压缩传输**: 使用 MessagePack 或 CBOR 替代 JSON，减少带宽

#### 6.3.2 长期优化
1. **WebSocket 支持**: 升级为长连接，减少连接开销
2. **mTLS 认证**: 替换 Bearer Token，增强安全性
3. **边缘聚合**: 支持节点间 P2P 通信，形成本地集群后再统一上报

#### 6.3.3 代码改进
```c
// 建议添加：连接健康检查
bool swarm_bridge_is_connected(void);

// 建议添加：动态配置更新
esp_err_t swarm_bridge_reconfigure(const swarm_config_t *cfg);

// 建议添加：批量数据上报
esp_err_t swarm_bridge_upload_batch(const void *data, size_t count);
```

### 6.4 调试技巧

```c
// 启用详细日志
CONFIG_LOG_DEFAULT_LEVEL_DEBUG=y

// 监控关键指标
// - 注册成功: "registered node %u with seed"
// - 心跳发送: 每 30 秒一次 HTTP POST
// - 错误计数: s_cnt_errors 持续增长表示连接问题

// 使用 swarm_bridge_get_stats() 获取运行时统计
uint32_t regs, hbs, ingests, errors;
swarm_bridge_get_stats(&regs, &hbs, &ingests, &errors);
ESP_LOGI(TAG, "Swarm stats: regs=%lu, hbs=%lu, ingests=%lu, errors=%lu",
         regs, hbs, ingests, errors);
```

---

## 7. 相关文档

- **ADR-066**: Swarm Bridge 架构决策记录
- **swarm_bridge.h**: 接口定义和数据结构
- **nvs_config.h**: 配置系统集成
- **ESP-IDF 文档**: [HTTP Client](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/protocols/esp_http_client.html)

---

## 8. 总结

`swarm_bridge.c` 实现了 ESP32 CSI 节点与 Cognitum Seed 协调器之间的可靠通信。通过独立的 FreeRTOS 任务、互斥锁保护的共享数据和健壮的 HTTP 重试机制，它确保了在复杂网络环境下的稳定运行。幸福感向量的设计为跨区域的集群分析和智能决策提供了数据基础。

主要特点：
- ✅ 独立的 Core 0 任务，不影响 CSI 采集
- ✅ 互斥锁保护共享数据，线程安全
- ✅ 自动重连和错误恢复
- ⚠️ HTTP 短连接开销较大
- ⚠️ 缺少离线缓存机制
