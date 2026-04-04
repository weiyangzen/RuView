# swarm_bridge.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`swarm_bridge.h` 是 ESP32 CSI 节点 Swarm 桥接模块的 **公共接口头文件**（ADR-066）。它定义了与 Cognitum Seed 协调器通信的 API，支持节点注册、心跳维护和幸福感向量（happiness vector）上报。

### 1.2 架构位置
```
┌────────────────────────────────────────────────────────────────┐
│                      模块依赖关系                               │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│   main.c ────────▶ swarm_bridge.h ────────▶ swarm_bridge.c    │
│   (初始化调用)      (公共接口)                (实现)            │
│                                                                │
│   edge_processing.c ────────▶ swarm_bridge.h                   │
│   (数据更新)                                                    │
│                                                                │
│   display_ui.c ────────▶ swarm_bridge.h                        │
│   (UI 状态更新)                                                 │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责
- **配置定义**：`swarm_config_t` 结构体定义 Seed 连接参数
- **向量维度定义**：`SWARM_VECTOR_DIM` 定义 happiness 向量大小
- **API 契约**：声明初始化、数据更新、统计查询接口
- **架构文档**：头文件注释包含 ADR-066 架构说明

---

## 2. 功能点目的

### 2.1 接口分类

| 类别 | 接口 | 目的 |
|------|------|------|
| 生命周期 | `swarm_bridge_init()` | 初始化桥接并启动后台任务 |
| 数据输入 | `swarm_bridge_update_vitals()` | 更新生命体征数据 |
| 数据输入 | `swarm_bridge_update_happiness()` | 更新幸福感向量 |
| 监控 | `swarm_bridge_get_stats()` | 获取桥接统计信息 |

### 2.2 数据流设计
```
┌──────────────────┐     ┌──────────────────┐     ┌──────────────┐
│  Edge Processing │────▶│  swarm_bridge.h  │────▶│  Swarm Task  │
│  (生命体征数据)   │     │  (接口定义)       │     │  (Core 0)    │
└──────────────────┘     └──────────────────┘     └──────────────┘
                              │                           │
                              │                           ▼
┌──────────────────┐          │                    ┌──────────────┐
│  Display/UI      │──────────┘                    │  HTTP POST   │
│  (Happiness 向量)│                               │  to Seed     │
└──────────────────┘                               └──────────────┘
```

---

## 3. 具体技术实现

### 3.1 头文件保护
```c
#ifndef SWARM_BRIDGE_H
#define SWARM_BRIDGE_H
...
#endif /* SWARM_BRIDGE_H */
```

### 3.2 依赖的头文件
```c
#include <stdint.h>           // 固定宽度整数类型
#include "esp_err.h"          // ESP-IDF 错误码
#include "edge_processing.h"  // edge_vitals_pkt_t 定义
```

### 3.3 核心常量与宏

```c
/** Happiness vector dimension. */
#define SWARM_VECTOR_DIM  8
```
- 定义 happiness 向量的维度为 8
- 与 Seed 的向量存储格式对应

### 3.4 数据结构

#### 3.4.1 `swarm_config_t` - 桥接配置
```c
typedef struct {
    char     seed_url[64];     /**< Cognitum Seed base URL */
    char     seed_token[64];   /**< Bearer token for Seed WiFi API auth */
    char     zone_name[16];    /**< Zone name (e.g. "bedroom") */
    uint16_t heartbeat_sec;    /**< Heartbeat interval (default 30) */
    uint16_t ingest_sec;       /**< Happiness ingest interval (default 5) */
    uint8_t  enabled;          /**< 1 = active, 0 = disabled */
} swarm_config_t;
```

| 字段 | 大小 | 用途 | 默认值 |
|------|------|------|--------|
| `seed_url` | 64B | Seed 基础 URL | 必填 |
| `seed_token` | 64B | WiFi 配对 Token | 可选 |
| `zone_name` | 16B | 区域名称 | 可选 |
| `heartbeat_sec` | 2B | 心跳间隔（秒） | 30 |
| `ingest_sec` | 2B | 上报间隔（秒） | 5 |
| `enabled` | 1B | 启用标志 | 1 |

### 3.5 API 详细说明

#### 3.5.1 `swarm_bridge_init()`
```c
/**
 * Initialize the swarm bridge and start the background task.
 * Registers this node with the Cognitum Seed on first successful POST.
 *
 * @param cfg      Swarm bridge configuration.
 * @param node_id  This node's identifier (from NVS).
 * @return ESP_OK on success, ESP_ERR_INVALID_ARG if seed_url is empty.
 */
esp_err_t swarm_bridge_init(const swarm_config_t *cfg, uint8_t node_id);
```
- **线程模型**：创建 FreeRTOS 任务运行于 Core 0
- **返回值**：
  - `ESP_OK`：初始化成功
  - `ESP_ERR_INVALID_ARG`：`seed_url` 为空或 `cfg` 为 NULL
  - `ESP_ERR_NO_MEM`：互斥锁创建失败
  - `ESP_FAIL`：任务创建失败

#### 3.5.2 `swarm_bridge_update_vitals()`
```c
/**
 * Feed the latest vitals packet into the swarm bridge.
 * Called from the main loop whenever new vitals are available.
 *
 * @param vitals  Pointer to the latest vitals packet.
 */
void swarm_bridge_update_vitals(const edge_vitals_pkt_t *vitals);
```
- **线程安全**：使用互斥锁保护共享数据
- **NULL 安全**：参数为 NULL 时静默返回
- **调用频率**：与 CSI 帧率相关（约 20Hz）

#### 3.5.3 `swarm_bridge_update_happiness()`
```c
/**
 * Update the happiness vector to be pushed at the next ingest cycle.
 *
 * @param vector  Float array of happiness values.
 * @param dim     Number of elements (clamped to SWARM_VECTOR_DIM).
 */
void swarm_bridge_update_happiness(const float *vector, uint8_t dim);
```
- **维度处理**：`dim > 8` 时只取前 8 个元素
- **零填充**：不足 8 维时剩余元素填充 0
- **线程安全**：使用互斥锁保护

#### 3.5.4 `swarm_bridge_get_stats()`
```c
/**
 * Get cumulative bridge statistics.
 *
 * @param regs        Output: number of successful registrations.
 * @param heartbeats  Output: number of successful heartbeats sent.
 * @param ingests     Output: number of successful happiness ingests sent.
 * @param errors      Output: number of HTTP errors encountered.
 */
void swarm_bridge_get_stats(uint32_t *regs, uint32_t *heartbeats,
                            uint32_t *ingests, uint32_t *errors);
```
- **参数可选**：任何参数可为 NULL，跳过该统计项
- **原子性**：读取是原子的（32 位整数），无需锁

---

## 4. 关键代码路径与文件引用

### 4.1 本文件结构
```
swarm_bridge.h
├── 文件头注释 (行 1-8)
│   └── ADR-066 架构说明
├── 头文件保护 (行 10-11, 67)
├── 依赖包含 (行 13-15)
├── 常量定义
│   └── SWARM_VECTOR_DIM = 8 (行 18)
├── 数据结构
│   └── swarm_config_t (行 21-28)
└── API 声明
    ├── swarm_bridge_init() (行 30-38)
    ├── swarm_bridge_update_vitals() (行 40-46)
    ├── swarm_bridge_update_happiness() (行 48-54)
    └── swarm_bridge_get_stats() (行 56-65)
```

### 4.2 引用本文件的模块

| 文件 | 引用方式 | 用途 |
|------|----------|------|
| `swarm_bridge.c` | `#include "swarm_bridge.h"` | 实现声明的 API |
| `main.c` | 间接引用 | 初始化和配置传递 |
| `edge_processing.c` | 推测引用 | 更新 vitals 数据 |

### 4.3 与实现文件的对应关系

| 头文件声明 | 实现文件位置 | 行号 |
|------------|--------------|------|
| `swarm_bridge_init()` | `swarm_bridge.c` | 行 62-108 |
| `swarm_bridge_update_vitals()` | `swarm_bridge.c` | 行 110-119 |
| `swarm_bridge_update_happiness()` | `swarm_bridge.c` | 行 121-135 |
| `swarm_bridge_get_stats()` | `swarm_bridge.c` | 行 137-144 |

### 4.4 与 edge_processing.h 的依赖关系
```c
#include "edge_processing.h"
```
依赖内容：
- `edge_vitals_pkt_t` 结构体定义

---

## 5. 依赖与外部交互

### 5.1 标准库依赖
```c
#include <stdint.h>   // uint8_t, uint16_t, uint32_t
```

### 5.2 ESP-IDF 依赖
```c
#include "esp_err.h"          // esp_err_t, ESP_OK, etc.
#include "edge_processing.h"  // edge_vitals_pkt_t
```

### 5.3 与 NVS 配置的集成
通过 `main.c` 中的典型用法：
```c
// main.c 行 255-276
swarm_config_t swarm_cfg = {
    .heartbeat_sec = g_nvs_config.swarm_heartbeat_sec,
    .ingest_sec    = g_nvs_config.swarm_ingest_sec,
    .enabled       = 1,
};
strncpy(swarm_cfg.seed_url, g_nvs_config.seed_url, sizeof(swarm_cfg.seed_url) - 1);
strncpy(swarm_cfg.seed_token, g_nvs_config.seed_token, sizeof(swarm_cfg.seed_token) - 1);
strncpy(swarm_cfg.zone_name, g_nvs_config.zone_name, sizeof(swarm_cfg.zone_name) - 1);
swarm_bridge_init(&swarm_cfg, g_nvs_config.node_id);
```

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| 非原子统计读取 | `get_stats` 读取可能看到不一致的计数器 | 32 位整数读取是原子的，跨字段一致性由调用方保证 |
| 无返回值检查 | `update_*` 函数返回 void | 设计为 fire-and-forget，错误在日志中记录 |
| 字符串截断 | strncpy 可能截断长 URL/Token | 调用方需确保字符串长度在限制内 |

### 6.2 边界条件

| 边界 | 预期行为 |
|------|----------|
| `cfg = NULL` | 初始化返回 ESP_ERR_INVALID_ARG |
| `seed_url[0] = '\0'` | 初始化返回 ESP_ERR_INVALID_ARG |
| `vitals = NULL` | `update_vitals()` 静默返回 |
| `vector = NULL` | `update_happiness()` 静默返回 |
| `dim = 0` | 向量全部填充为 0 |
| `dim > 8` | 只取前 8 个元素 |

### 6.3 改进建议

#### 6.3.1 接口增强
1. **添加配置查询接口**
   ```c
   esp_err_t swarm_bridge_get_config(swarm_config_t *cfg);
   ```

2. **添加运行时配置更新**
   ```c
   esp_err_t swarm_bridge_reconfigure(const swarm_config_t *cfg);
   ```

3. **添加状态查询接口**
   ```c
   typedef enum {
       SWARM_STATE_DISABLED,
       SWARM_STATE_CONNECTING,
       SWARM_STATE_CONNECTED,
       SWARM_STATE_ERROR,
   } swarm_state_t;
   
   swarm_state_t swarm_bridge_get_state(void);
   ```

#### 6.3.2 数据结构改进
1. **扩展配置结构**
   ```c
   typedef struct {
       // ... 现有字段 ...
       uint8_t  max_retries;        // 最大重试次数
       uint16_t retry_backoff_ms;   // 重试退避时间
       uint8_t  use_https;          // 启用 HTTPS
   } swarm_config_t;
   ```

2. **添加详细统计**
   ```c
   typedef struct {
       uint32_t regs;
       uint32_t heartbeats;
       uint32_t ingests;
       uint32_t errors;
       uint32_t last_latency_ms;    // 上次请求延迟
       uint32_t avg_latency_ms;     // 平均延迟
       char     last_error[64];     // 上次错误信息
   } swarm_stats_t;
   ```

### 6.4 兼容性考虑

| 方面 | 当前状态 | 建议 |
|------|----------|------|
| C 标准 | C99 | 保持兼容 |
| ESP-IDF 版本 | v5.x | 测试 v4.x 兼容性 |
| 结构体打包 | 未打包 | 考虑添加 `__attribute__((packed))` 用于网络传输 |

---

## 7. 使用示例

### 7.1 基础初始化
```c
#include "swarm_bridge.h"
#include "nvs_config.h"

extern nvs_config_t g_nvs_config;

void init_swarm() {
    swarm_config_t cfg = {
        .heartbeat_sec = 30,
        .ingest_sec = 5,
        .enabled = 1,
    };
    strncpy(cfg.seed_url, "http://192.168.1.10:8080", sizeof(cfg.seed_url) - 1);
    strncpy(cfg.zone_name, "living_room", sizeof(cfg.zone_name) - 1);
    
    esp_err_t ret = swarm_bridge_init(&cfg, g_nvs_config.node_id);
    if (ret != ESP_OK) {
        ESP_LOGE("app", "Swarm bridge init failed: %s", esp_err_to_name(ret));
    }
}
```

### 7.2 更新 Happiness 向量
```c
void update_happiness(float presence, float breathing, float heart_rate) {
    float vector[SWARM_VECTOR_DIM] = {
        presence,      // 存在置信度
        breathing,     // 呼吸指标
        heart_rate,    // 心率指标
        0, 0, 0, 0, 0  // 保留
    };
    swarm_bridge_update_happiness(vector, 3);
}
```

### 7.3 查询统计信息
```c
void print_stats() {
    uint32_t regs, heartbeats, ingests, errors;
    swarm_bridge_get_stats(&regs, &heartbeats, &ingests, &errors);
    
    ESP_LOGI("stats", "Swarm: regs=%lu, hb=%lu, ingests=%lu, errors=%lu",
             regs, heartbeats, ingests, errors);
}
```

---

## 8. 相关文档

- **ADR-066**: Swarm Bridge 架构决策记录
- **swarm_bridge.c**: 实现文件
- **edge_processing.h**: 生命体征数据结构
- **nvs_config.h**: NVS 配置结构（seed_url, seed_token 等）
