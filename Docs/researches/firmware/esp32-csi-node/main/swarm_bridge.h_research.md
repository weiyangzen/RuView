# swarm_bridge.h 深度研究文档

## 1. 场景与职责

### 1.1 定位
`swarm_bridge.h` 是 ESP32 CSI 节点固件中 **Swarm 桥接模块（ADR-066）的公共接口头文件**。它定义了与 Cognitum Seed 协调器通信的 API 契约，支持节点注册、心跳维持和幸福感向量上报。

### 1.2 核心职责
- **API 契约**：声明 Swarm 桥接的初始化、数据更新、统计查询接口
- **数据结构定义**：定义配置结构体 `swarm_config_t` 和常量
- **模块边界**：明确模块对外暴露的能力范围和数据格式

### 1.3 设计原则
- **配置驱动**：通过 `swarm_config_t` 结构体传递所有配置参数
- **线程安全**：更新接口设计为线程安全（内部使用互斥锁）
- **维度抽象**：8 维幸福感向量，支持未来扩展

## 2. 功能点目的

### 2.1 接口功能矩阵

| 函数 | 目的 | 线程安全 | 调用上下文 |
|------|------|----------|------------|
| `swarm_bridge_init()` | 初始化桥接模块并启动后台任务 | ❌ 否（仅启动时调用） | main() |
| `swarm_bridge_update_vitals()` | 更新生命体征数据 | ✅ 是 | DSP 任务 / 主循环 |
| `swarm_bridge_update_happiness()` | 更新幸福感向量 | ✅ 是 | DSP 任务 / 主循环 |
| `swarm_bridge_get_stats()` | 获取统计计数器 | ✅ 是（原子读取） | 任意任务 |

### 2.2 配置结构体设计
```c
typedef struct {
    char     seed_url[64];      // Seed 服务器基础 URL
    char     seed_token[64];    // Bearer Token（配对获得）
    char     zone_name[16];     // 区域名称（如 "bedroom"）
    uint16_t heartbeat_sec;     // 心跳间隔（默认 30s）
    uint16_t ingest_sec;        // 上报间隔（默认 5s）
    uint8_t  enabled;           // 启用标志
} swarm_config_t;
```

### 2.3 幸福感向量维度
```c
#define SWARM_VECTOR_DIM  8
```

向量索引约定：
| 索引 | 标准含义 | 填充来源 |
|------|----------|----------|
| 0 | 存在置信度 | `vitals.presence_score` |
| 1 | 呼吸率 (BPM) | `vitals.breathing_rate / 100.0` |
| 2 | 心率 (BPM) | `vitals.heartrate / 10000.0` |
| 3 | 运动能量 | `vitals.motion_energy` |
| 4-7 | 预留/扩展 | 自定义算法 |

## 3. 具体技术实现

### 3.1 头文件完整结构

```c
#ifndef SWARM_BRIDGE_H
#define SWARM_BRIDGE_H

#include <stdint.h>
#include "esp_err.h"
#include "edge_processing.h"    // 依赖 edge_vitals_pkt_t

/* 常量定义 */
#define SWARM_VECTOR_DIM  8

/* 配置结构体 */
typedef struct {
    char     seed_url[64];
    char     seed_token[64];
    char     zone_name[16];
    uint16_t heartbeat_sec;
    uint16_t ingest_sec;
    uint8_t  enabled;
} swarm_config_t;

/* API 声明 */
esp_err_t swarm_bridge_init(const swarm_config_t *cfg, uint8_t node_id);
void swarm_bridge_update_vitals(const edge_vitals_pkt_t *vitals);
void swarm_bridge_update_happiness(const float *vector, uint8_t dim);
void swarm_bridge_get_stats(uint32_t *regs, uint32_t *heartbeats,
                            uint32_t *ingests, uint32_t *errors);

#endif /* SWARM_BRIDGE_H */
```

### 3.2 依赖关系分析

```
swarm_bridge.h
├── <stdint.h>              // 标准整数类型
├── "esp_err.h"             // ESP 错误码
├── "edge_processing.h"     // edge_vitals_pkt_t 定义
│   ├── <stdint.h>
│   ├── <stdbool.h>
│   └── "esp_err.h"
│
└── 被以下文件包含：
    ├── swarm_bridge.c      // 自身实现
    ├── main.c              // 初始化和数据更新
    └── display_task.c      // 统计查询
```

### 3.3 与 edge_processing.h 的耦合

**强耦合点**：`edge_vitals_pkt_t`
```c
// swarm_bridge.h 直接依赖
#include "edge_processing.h"

// 用于 update_vitals 接口
void swarm_bridge_update_vitals(const edge_vitals_pkt_t *vitals);
```

**耦合原因**：
- Vitals 数据格式由 edge_processing 定义
- Swarm 桥接需要访问完整的 vitals 结构

**解耦建议**（如需要）：
```c
// 方案：在 swarm_bridge.h 中定义简化版本
typedef struct {
    float presence_score;
    float breathing_rate;
    float heartrate;
    float motion_energy;
    uint8_t flags;  // presence, fall, motion
} swarm_vitals_t;

void swarm_bridge_update_vitals_simple(const swarm_vitals_t *vitals);
```

## 4. 关键代码路径与文件引用

### 4.1 调用链完整视图

```
main.c:app_main()
├── nvs_config_load(&g_nvs_config)
│
├── swarm_bridge_init(&swarm_cfg, g_nvs_config.node_id)
│   └── swarm_bridge.c:swarm_bridge_init()
│       └── xTaskCreatePinnedToCore(swarm_task, ...)
│
├── edge_processing_init(&edge_cfg)
│
└── 主循环
    ├── edge_get_vitals(&vitals)
    │
    ├── swarm_bridge_update_vitals(&vitals)
    │   └── swarm_bridge.c:swarm_bridge_update_vitals()
    │       └── xSemaphoreTake/Give()
    │
    └── swarm_bridge_update_happiness(happiness, 8)
        └── swarm_bridge.c:swarm_bridge_update_happiness()
            └── xSemaphoreTake/Give()

display_task.c:display_task()
└── swarm_bridge_get_stats(&regs, &hbs, &ingests, &errs)
    └── 直接读取计数器
```

### 4.2 配置传递路径

```
sdkconfig / NVS
    │
    ▼
nvs_config.h:nvs_config_t
    ├── seed_url[64]
    ├── seed_token[64]
    ├── zone_name[16]
    ├── swarm_heartbeat_sec
    └── swarm_ingest_sec
    │
    ▼
main.c: 构建 swarm_config_t
    │
    ▼
swarm_bridge.h:swarm_bridge_init(&cfg, node_id)
```

## 5. 依赖与外部交互

### 5.1 标准库依赖
| 头文件 | 类型 | 用途 |
|--------|------|------|
| `<stdint.h>` | 标准 C | 固定宽度整数 |

### 5.2 ESP-IDF 依赖
| 头文件 | 组件 | 用途 |
|--------|------|------|
| `"esp_err.h"` | esp_common | 错误码定义（`esp_err_t`） |

### 5.3 项目内部依赖
| 头文件 | 模块 | 用途 |
|--------|------|------|
| `"edge_processing.h"` | Edge Processing | `edge_vitals_pkt_t` 定义 |

### 5.4 模块依赖图
```
                    ┌─────────────────┐
                    │  swarm_bridge.h │
                    │   (本头文件)     │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│ swarm_bridge.c│    │    main.c     │    │ display_task.c│
│   (实现)       │    │  (调用方)      │    │  (统计查询)    │
└───────────────┘    └───────────────┘    └───────────────┘
        │
        ▼
┌───────────────┐
│edge_processing│
│    .h/.c      │
└───────────────┘
```

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

#### 风险 1：结构体大小变化
- **问题**：`swarm_config_t` 中的数组大小（64, 16）是硬编码的
- **影响**：如果 Seed URL 超过 63 字符，会被截断
- **建议**：添加静态断言验证大小
  ```c
  _Static_assert(sizeof(((swarm_config_t*)0)->seed_url) >= 64,
                 "seed_url buffer too small");
  ```

#### 风险 2： Happiness 向量语义不明确
- **问题**：8 维向量的每个维度含义没有在头文件中定义
- **影响**：调用方可能填充错误的数据
- **建议**：添加维度语义枚举
  ```c
  typedef enum {
      SWARM_DIM_PRESENCE = 0,
      SWARM_DIM_BREATHING = 1,
      SWARM_DIM_HEARTRATE = 2,
      SWARM_DIM_MOTION = 3,
      SWARM_DIM_RESERVED_4 = 4,
      // ...
  } swarm_dimension_t;
  ```

#### 风险 3：无返回值检查提示
- **问题**：`update_vitals` 和 `update_happiness` 返回 void
- **影响**：调用方无法知道更新是否成功（如互斥锁获取失败）
- **建议**：考虑返回 bool 表示成功/失败

### 6.2 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| `vector == NULL` | 实现中检查并返回 | 文档明确说明 |
| `dim == 0` | 清零所有维度 | 合理 |
| `dim > 8` | 截断到 8 | 合理，但可添加警告 |
| `vitals == NULL` | 实现中检查并返回 | 文档明确说明 |
| `cfg->enabled == 0` | 未在头文件层面处理 | 建议添加说明 |

### 6.3 改进建议

#### 建议 1：添加版本信息
```c
// 建议添加
#define SWARM_BRIDGE_API_VERSION 1
#define SWARM_BRIDGE_MIN_SEED_API_VERSION 1

uint32_t swarm_bridge_get_api_version(void);
```

#### 建议 2：添加状态查询接口
```c
// 建议添加
typedef enum {
    SWARM_STATE_DISABLED = 0,   // 未初始化
    SWARM_STATE_INIT,           // 已初始化
    SWARM_STATE_CONNECTING,     // 正在连接 Seed
    SWARM_STATE_CONNECTED,      // 已连接
    SWARM_STATE_ERROR,          // 错误状态
} swarm_state_t;

swarm_state_t swarm_bridge_get_state(void);
```

#### 建议 3：添加详细统计接口
```c
// 建议扩展
typedef struct {
    uint32_t regs;
    uint32_t heartbeats;
    uint32_t ingests;
    uint32_t errors;
    uint32_t last_success_timestamp;
    uint32_t last_error_timestamp;
    uint32_t last_error_code;
    char last_error_msg[64];
} swarm_detailed_stats_t;

void swarm_bridge_get_detailed_stats(swarm_detailed_stats_t *stats);
```

#### 建议 4：配置验证接口
```c
// 建议添加
esp_err_t swarm_bridge_validate_config(const swarm_config_t *cfg);
// 在 init 之前验证配置有效性
```

#### 建议 5：动态配置更新
```c
// 建议添加
esp_err_t swarm_bridge_update_config(const swarm_config_t *cfg);
// 运行时更新配置（如 URL 变更）
```

#### 建议 6：批量数据上报接口
```c
// 建议添加
typedef struct {
    float values[SWARM_VECTOR_DIM];
    uint32_t timestamp_ms;
} swarm_sample_t;

esp_err_t swarm_bridge_submit_samples(const swarm_sample_t *samples, 
                                       uint8_t count);
// 批量提交样本，由模块内部累积后上报
```

### 6.4 文档改进
1. **添加使用示例**：
   ```c
   // 典型使用模式
   swarm_config_t cfg = {
       .seed_url = "http://192.168.1.10:8080",
       .seed_token = "",
       .zone_name = "living_room",
       .heartbeat_sec = 30,
       .ingest_sec = 5,
       .enabled = 1,
   };
   ESP_ERROR_CHECK(swarm_bridge_init(&cfg, node_id));
   
   // 在主循环中更新数据
   edge_vitals_pkt_t vitals;
   if (edge_get_vitals(&vitals)) {
       swarm_bridge_update_vitals(&vitals);
       float happiness[8] = {vitals.presence_score, ...};
       swarm_bridge_update_happiness(happiness, 8);
   }
   ```

2. **明确线程安全保证**：
   - `init()`：必须在单线程启动时调用
   - `update_*()`：线程安全，可从任意任务调用
   - `get_stats()`：原子读取，线程安全

3. **添加性能特征说明**：
   - `update_vitals()`：O(1)，约 10-50us（含互斥锁）
   - `update_happiness()`：O(1)，约 10-50us（含互斥锁）
   - `get_stats()`：O(1)，原子操作
