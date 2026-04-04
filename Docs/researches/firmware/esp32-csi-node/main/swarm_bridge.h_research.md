# swarm_bridge.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`swarm_bridge.h` 是 ESP32 CSI 节点中 **Swarm 桥接模块的公共接口头文件**（ADR-066）。它定义了节点与 Cognitum Seed 协调器通信所需的 API、配置结构和数据类型，是分布式感知系统中实现节点注册、心跳保活和幸福感向量上报的契约层。

### 1.2 设计原则
- **清晰分离**: 将配置、状态和 API 明确分离
- **固定维度**: 8 维幸福感向量，平衡表达能力和传输效率
- **线程安全**: 通过互斥锁保护共享数据更新
- **可观测性**: 提供统计接口用于运行时监控

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────────────┐
│                        软件分层架构                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Application Layer (main.c, edge_processing.c)                      │
│                      │                                               │
│                      ▼                                               │
│  ┌───────────────────────────────────────────────────────────────┐ │
│  │              swarm_bridge.h (本文件 - 接口定义)                 │ │
│  │  - swarm_config_t          (配置结构)                          │ │
│  │  - swarm_bridge_init()     (初始化)                            │ │
│  │  - swarm_bridge_update_*() (数据更新)                          │ │
│  │  - swarm_bridge_get_stats()(统计查询)                          │ │
│  └───────────────────────────────────────────────────────────────┘ │
│                      │                                               │
│                      ▼                                               │
│  Implementation Layer (swarm_bridge.c)                              │
│                      │                                               │
│                      ▼                                               │
│  ESP-IDF (HTTP Client, FreeRTOS)                                    │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心数据结构

| 结构/常量 | 目的 | 说明 |
|-----------|------|------|
| `SWARM_VECTOR_DIM` | 定义幸福感向量维度 | 固定 8 维，平衡精度和传输效率 |
| `swarm_config_t` | 配置参数封装 | URL、Token、区域、间隔等 |
| `swarm_bridge_init()` | 模块初始化 | 创建任务，开始与 Seed 通信 |
| `swarm_bridge_update_vitals()` | 更新生命体征 | 从 edge_processing 接收数据 |
| `swarm_bridge_update_happiness()` | 更新幸福感向量 | 接收 8 维浮点向量 |
| `swarm_bridge_get_stats()` | 获取统计信息 | 注册、心跳、错误计数 |

### 2.2 幸福感向量设计

```c
#define SWARM_VECTOR_DIM  8

// 向量语义（建议分配）：
// [0] presence_confidence  - 存在检测置信度 (0.0 - 1.0)
// [1] breathing_rate       - 呼吸率 (BPM)
// [2] heart_rate           - 心率 (BPM)
// [3] motion_energy        - 运动能量
// [4] person_count         - 检测到的人数
// [5] signal_quality       - 信号质量
// [6-7] reserved           - 保留用于扩展
```

---

## 3. 具体技术实现

### 3.1 接口定义

```c
#ifndef SWARM_BRIDGE_H
#define SWARM_BRIDGE_H

#include <stdint.h>
#include "esp_err.h"
#include "edge_processing.h"

/** Happiness vector dimension. */
#define SWARM_VECTOR_DIM  8

/** Swarm bridge configuration. */
typedef struct {
    char     seed_url[64];     // Cognitum Seed base URL
    char     seed_token[64];   // Bearer token for Seed WiFi API auth
    char     zone_name[16];    // Zone name for this node
    uint16_t heartbeat_sec;    // Heartbeat interval (default 30)
    uint16_t ingest_sec;       // Happiness ingest interval (default 5)
    uint8_t  enabled;          // 1 = bridge active, 0 = disabled
} swarm_config_t;

// 初始化函数
esp_err_t swarm_bridge_init(const swarm_config_t *cfg, uint8_t node_id);

// 数据更新函数
void swarm_bridge_update_vitals(const edge_vitals_pkt_t *vitals);
void swarm_bridge_update_happiness(const float *vector, uint8_t dim);

// 统计查询函数
void swarm_bridge_get_stats(uint32_t *regs, uint32_t *heartbeats,
                            uint32_t *ingests, uint32_t *errors);

#endif /* SWARM_BRIDGE_H */
```

### 3.2 配置结构详解

```c
typedef struct {
    // 网络配置
    char     seed_url[64];     // 如 "http://192.168.1.10:8080"
    char     seed_token[64];   // JWT Bearer Token，配对时获得
    
    // 区域标识
    char     zone_name[16];    // 如 "bedroom", "lobby"
    
    // 定时配置
    uint16_t heartbeat_sec;    // 默认 30 秒，范围 1-3600
    uint16_t ingest_sec;       // 默认 5 秒，范围 1-300
    
    // 功能开关
    uint8_t  enabled;          // 0 = 禁用，1 = 启用
} swarm_config_t;

// 内存占用: 64 + 64 + 16 + 2 + 2 + 1 = 149 bytes
```

### 3.3 线程安全设计

```c
// 生产者（edge_processing 任务 - Core 1）
void edge_processing_task() {
    while (1) {
        edge_vitals_pkt_t vitals = process_frame();
        swarm_bridge_update_vitals(&vitals);  // 内部加锁
        
        float happiness[8] = compute_happiness();
        swarm_bridge_update_happiness(happiness, 8);  // 内部加锁
    }
}

// 消费者（swarm_task - Core 0）
void swarm_task() {
    while (1) {
        // 快照数据（内部加锁）
        xSemaphoreTake(s_mutex, portMAX_DELAY);
        memcpy(local_vitals, s_vitals, sizeof(s_vitals));
        memcpy(local_happiness, s_happiness, sizeof(s_happiness));
        xSemaphoreGive(s_mutex);
        
        // 发送 HTTP 请求（无锁）
        send_heartbeat(local_vitals, local_happiness);
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 包含关系图

```
swarm_bridge.h
    │
    ├── <stdint.h>           // 标准整数类型
    ├── "esp_err.h"          // ESP-IDF 错误码
    ├── "edge_processing.h"  // edge_vitals_pkt_t
    │
    └── 被以下文件包含:
        ├── swarm_bridge.c       // 实现文件
        ├── main.c               // 系统初始化
        └── edge_processing.c    // 数据更新
```

### 4.2 使用示例

#### 4.2.1 初始化配置
```c
// main.c
#include "swarm_bridge.h"
#include "nvs_config.h"

extern nvs_config_t g_nvs_config;

void app_main(void) {
    // 从 NVS 加载配置
    swarm_config_t swarm_cfg = {
        .heartbeat_sec = g_nvs_config.swarm_heartbeat_sec,
        .ingest_sec    = g_nvs_config.swarm_ingest_sec,
        .enabled       = 1,
    };
    strncpy(swarm_cfg.seed_url, g_nvs_config.seed_url, sizeof(swarm_cfg.seed_url) - 1);
    strncpy(swarm_cfg.seed_token, g_nvs_config.seed_token, sizeof(swarm_cfg.seed_token) - 1);
    strncpy(swarm_cfg.zone_name, g_nvs_config.zone_name, sizeof(swarm_cfg.zone_name) - 1);
    
    // 初始化 Swarm Bridge
    esp_err_t ret = swarm_bridge_init(&swarm_cfg, g_nvs_config.node_id);
    if (ret != ESP_OK) {
        ESP_LOGW(TAG, "Swarm bridge init failed: %s", esp_err_to_name(ret));
    }
}
```

#### 4.2.2 数据更新
```c
// edge_processing.c
#include "swarm_bridge.h"

void process_and_update() {
    edge_vitals_pkt_t vitals;
    compute_vitals(&vitals);
    
    // 更新生命体征（线程安全）
    swarm_bridge_update_vitals(&vitals);
    
    // 计算并更新幸福感向量
    float happiness[SWARM_VECTOR_DIM] = {
        vitals.presence_score,
        vitals.breathing_rate / 100.0f,
        vitals.heartrate / 10000.0f,
        vitals.motion_energy,
        (float)vitals.n_persons,
        0, 0, 0
    };
    swarm_bridge_update_happiness(happiness, SWARM_VECTOR_DIM);
}
```

#### 4.2.3 统计查询
```c
// 诊断或监控任务
void monitor_task(void *arg) {
    while (1) {
        vTaskDelay(pdMS_TO_TICKS(60000));  // 每分钟报告一次
        
        uint32_t regs, hbs, ingests, errors;
        swarm_bridge_get_stats(&regs, &hbs, &ingests, &errors);
        
        ESP_LOGI(TAG, "Swarm Stats: regs=%lu, heartbeats=%lu, ingests=%lu, errors=%lu",
                 regs, hbs, ingests, errors);
    }
}
```

---

## 5. 依赖与外部交互

### 5.1 头文件依赖

| 头文件 | 来源 | 用途 |
|--------|------|------|
| `<stdint.h>` | C 标准库 | 固定宽度整数类型 |
| `esp_err.h` | ESP-IDF | `esp_err_t` 错误码 |
| `edge_processing.h` | 本地 | `edge_vitals_pkt_t` 结构体 |

### 5.2 模块间依赖

```
┌─────────────────────────────────────────────────────────────────────┐
│                        模块依赖图                                    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌───────────────────────────────────────────────────────────────┐ │
│  │                    swarm_bridge.h                              │ │
│  │              (本文件 - 接口定义)                                │ │
│  └───────────────────────────────────────────────────────────────┘ │
│           ▲              ▲              ▲                           │
│           │              │              │                           │
│  ┌────────┴──────┐ ┌─────┴──────┐ ┌─────┴──────┐                   │
│  │  main.c       │ │edge_process│ │swarm_bridge│                   │
│  │  (初始化)      │ │  ing.c     │ │  .c        │                   │
│  └───────────────┘ └────────────┘ └────────────┘                   │
│           │              │                                         │
│           └──────────────┘                                         │
│                  │                                                   │
│                  ▼                                                   │
│         ┌─────────────────┐                                         │
│         │ edge_processing │                                         │
│         │     .h          │                                         │
│         └─────────────────┘                                         │
│                  │                                                   │
│                  ▼                                                   │
│         ┌─────────────────┐                                         │
│         │ edge_vitals_pkt │                                         │
│         │     _t          │                                         │
│         └─────────────────┘                                         │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 5.3 配置系统集成

```c
// nvs_config.h 中的 Swarm 配置映射

typedef struct {
    // ... 其他配置 ...
    
    // ADR-066: Swarm bridge configuration
    char     seed_url[64];
    char     seed_token[64];
    char     zone_name[16];
    uint16_t swarm_heartbeat_sec;
    uint16_t swarm_ingest_sec;
} nvs_config_t;

// 在 main.c 中映射到 swarm_config_t
swarm_config_t swarm_cfg = {
    .heartbeat_sec = g_nvs_config.swarm_heartbeat_sec,
    .ingest_sec    = g_nvs_config.swarm_ingest_sec,
    .enabled       = 1,
};
strncpy(swarm_cfg.seed_url, g_nvs_config.seed_url, sizeof(swarm_cfg.seed_url) - 1);
// ...
```

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

| 风险 | 描述 | 建议 |
|------|------|------|
| 硬编码维度 | `SWARM_VECTOR_DIM` 固定为 8 | 考虑使用可配置维度（内存 vs 灵活性） |
| 无版本控制 | 配置结构无版本字段 | 添加 `version` 字段支持向后兼容 |
| 字符串长度 | URL/Token 长度可能不足 | 评估 64 字节是否满足所有场景 |

### 6.2 边界条件

1. **向量维度**: 固定 8 维，传入 `dim > 8` 时会被截断
2. **字符串截断**: `strncpy` 不保证 null 终止，调用方需确保
3. **空指针检查**: `swarm_bridge_update_*` 函数内部检查 NULL
4. **互斥锁未创建**: 如果 `init()` 失败，更新函数会静默返回

### 6.3 改进建议

#### 6.3.1 API 增强
```c
// 建议添加：运行时状态查询
typedef enum {
    SWARM_STATE_DISCONNECTED = 0,
    SWARM_STATE_CONNECTING,
    SWARM_STATE_REGISTERED,
    SWARM_STATE_ERROR
} swarm_state_t;

swarm_state_t swarm_bridge_get_state(void);

// 建议添加：动态重配置
esp_err_t swarm_bridge_reconfigure(const swarm_config_t *cfg);

// 建议添加：强制立即上报
esp_err_t swarm_bridge_flush(void);
```

#### 6.3.2 数据结构扩展
```c
// 建议添加：配置版本控制
typedef struct {
    uint16_t version;          // 配置结构版本
    char     seed_url[64];
    // ...
} swarm_config_t;

// 建议添加：扩展向量维度（可选）
#ifdef CONFIG_SWARM_VECTOR_DIM
#define SWARM_VECTOR_DIM CONFIG_SWARM_VECTOR_DIM
#else
#define SWARM_VECTOR_DIM 8
#endif
```

---

## 7. 相关文档

- **ADR-066**: Swarm Bridge 架构决策记录
- **swarm_bridge.c**: 实现文件
- **edge_processing.h**: 生命体征数据结构
- **nvs_config.h**: 配置系统集成

---

## 8. 总结

`swarm_bridge.h` 是一个设计良好的模块接口头文件，它清晰地定义了 ESP32 CSI 节点与 Cognitum Seed 协调器之间的通信契约。8 维幸福感向量的设计为分布式感知提供了足够的状态表达能力，而线程安全的更新机制确保了多核心环境下的数据一致性。

主要特点：
- ✅ 清晰的 API 分层（init/update/get）
- ✅ 线程安全的共享数据更新
- ✅ 可配置的定时参数
- ⚠️ 固定 8 维向量可能限制某些场景
- ⚠️ 缺少运行时状态查询接口
