# swarm_bridge.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`swarm_bridge.h` 是 ADR-066 架构的公共接口头文件，定义了 ESP32 与 Cognitum Seed 协调器通信的 API。它是集群感知能力的入口点，使单个 CSI 节点能够融入更大的分布式系统。

### 1.2 架构角色
```
┌────────────────────────────────────────────────────────────┐
│                    Cognitum Seed 集群                       │
│                    (协调与聚合层)                           │
└─────────────────────────┬──────────────────────────────────┘
                          │ HTTP /api/v1/store/ingest
┌─────────────────────────▼──────────────────────────────────┐
│              swarm_bridge.h / swarm_bridge.c                │
│              ┌────────────────────────────────┐             │
│              │  - 节点注册                     │             │
│              │  - 心跳维护                     │             │
│              │  - 幸福感向量上报               │             │
│              └────────────────────────────────┘             │
│                          ▲                                 │
│              ┌───────────┴───────────┐                     │
│              ▼                       ▼                     │
│    edge_processing.c         [其他数据源]                   │
│    (生命体征/幸福感)                                         │
└────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责
1. **配置定义**: `swarm_config_t` 结构体定义所有可配置参数
2. **生命周期管理**: 初始化、数据更新、统计查询接口
3. **数据契约**: 定义 8 维幸福感向量的数据格式

---

## 2. 功能点目的

### 2.1 API 概览
| 函数 | 用途 | 调用时机 |
|------|------|---------|
| `swarm_bridge_init()` | 初始化并启动后台任务 | 系统启动时 |
| `swarm_bridge_update_vitals()` | 更新生命体征数据 | 每帧处理完成 |
| `swarm_bridge_update_happiness()` | 更新幸福感向量 | 幸福感计算完成 |
| `swarm_bridge_get_stats()` | 获取统计信息 | 状态查询/调试 |

### 2.2 配置结构体
```c
typedef struct {
    char     seed_url[64];      // Seed 服务地址
    char     seed_token[64];    // 认证令牌
    char     zone_name[16];     // 区域标识
    uint16_t heartbeat_sec;     // 心跳间隔
    uint16_t ingest_sec;        // 数据上报间隔
    uint8_t  enabled;           // 功能开关
} swarm_config_t;
```

### 2.3 向量维度
```c
#define SWARM_VECTOR_DIM  8
```
- 8 维浮点向量用于上报幸福感/状态数据
- 与 Seed 的 `vectors` 数组格式对应

---

## 3. 具体技术实现

### 3.1 接口设计分析

#### 初始化接口
```c
esp_err_t swarm_bridge_init(const swarm_config_t *cfg, uint8_t node_id);
```
- **参数验证**: 检查 `cfg` 和 `seed_url` 有效性
- **默认值**: 0 值的间隔会被替换为默认值
- **副作用**: 创建 FreeRTOS 任务和互斥锁

#### 数据更新接口
```c
void swarm_bridge_update_vitals(const edge_vitals_pkt_t *vitals);
void swarm_bridge_update_happiness(const float *vector, uint8_t dim);
```
- **线程安全**: 内部使用互斥锁保护
- **非阻塞**: 快速复制数据后返回
- **容错**: NULL 指针检查

#### 统计接口
```c
void swarm_bridge_get_stats(uint32_t *regs, uint32_t *heartbeats,
                            uint32_t *ingests, uint32_t *errors);
```
- **可选输出**: 所有参数可为 NULL
- **原子读取**: 32 位计数器天然原子（ESP32）

### 3.2 类型依赖
```c
#include <stdint.h>
#include "esp_err.h"           // ESP-IDF 错误码
#include "edge_processing.h"   // edge_vitals_pkt_t
```

---

## 4. 关键代码路径与文件引用

### 4.1 包含关系
```
swarm_bridge.h
├── <stdint.h>
├── "esp_err.h"
├── "edge_processing.h"     // 依赖 edge_vitals_pkt_t
│   └── [定义生命体征数据结构]
└── [被以下文件包含]
    ├── swarm_bridge.c      // 实现
    ├── main.c              // 初始化调用
    └── edge_processing.c   // 数据更新调用
```

### 4.2 数据流向
```
edge_processing.c
├── edge_vitals_pkt_t 生成
├── swarm_bridge_update_vitals() ─────┐
│                                     ▼
│                           swarm_bridge.c (任务)
│                                     │
│                           HTTP POST to Seed
│                                     │
└─────────────────────────────────────┘

edge_processing.c
├── happiness vector 计算
├── swarm_bridge_update_happiness() ──┐
│                                     ▼
│                           swarm_bridge.c (任务)
│                                     │
│                           HTTP POST to Seed
│                                     │
└─────────────────────────────────────┘
```

---

## 5. 依赖与外部交互

### 5.1 模块依赖
| 模块 | 依赖内容 | 用途 |
|------|---------|------|
| `edge_processing.h` | `edge_vitals_pkt_t` | 生命体征数据结构 |
| `esp_err.h` | `esp_err_t` | 错误码类型 |

### 5.2 外部系统交互
| 系统 | 协议 | 用途 |
|------|------|------|
| Cognitum Seed | HTTP POST | 注册、心跳、数据上报 |
| FreeRTOS | 内部 API | 任务、互斥锁 |

### 5.3 配置来源
```c
// 从 nvs_config.h 加载
nvs_config_t.seed_url[64]
nvs_config_t.seed_token[64]
nvs_config_t.zone_name[16]
nvs_config_t.swarm_heartbeat_sec
nvs_config_t.swarm_ingest_sec
```

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

#### 风险 1: 硬编码向量维度
```c
#define SWARM_VECTOR_DIM  8
```
- **问题**: 维度固定，无法适应不同场景
- **影响**: 需要修改头文件才能扩展
- **建议**: 考虑运行时配置或版本协商

#### 风险 2: 缺乏错误回调
- **问题**: 调用者无法感知 Seed 连接状态
- **影响**: 无法根据连接状态调整行为
- **建议**: 添加状态回调或事件通知

#### 风险 3: 配置结构体大小
```c
// 64 + 64 + 16 + 2 + 2 + 1 = 149 字节
// 实际对齐后约 152 字节
```
- **问题**: 栈上传递较大结构体
- **建议**: 使用指针传递，或添加 `const` 修饰

### 6.2 边界条件

| 场景 | 当前行为 | 评估 |
|------|---------|------|
| `cfg = NULL` | 返回 ESP_ERR_INVALID_ARG | 正确 |
| `seed_url[0] = '\0'` | 返回 ESP_ERR_INVALID_ARG | 正确 |
| `dim > SWARM_VECTOR_DIM` | 截断到 8 维 | 可接受 |
| `vector = NULL` | 静默返回 | 应报错 |
| `vitals = NULL` | 静默返回 | 应报错 |

### 6.3 改进建议

#### 建议 1: 版本化 API
```c
#define SWARM_BRIDGE_API_VERSION 1

esp_err_t swarm_bridge_init_v1(const swarm_config_t *cfg, uint8_t node_id);
// 未来扩展:
esp_err_t swarm_bridge_init_v2(const swarm_config_v2_t *cfg, uint8_t node_id);
```

#### 建议 2: 状态回调机制
```c
typedef enum {
    SWARM_STATE_DISCONNECTED,
    SWARM_STATE_CONNECTING,
    SWARM_STATE_CONNECTED,
    SWARM_STATE_ERROR
} swarm_state_t;

typedef void (*swarm_state_cb_t)(swarm_state_t state, void *user_data);

esp_err_t swarm_bridge_set_state_callback(swarm_state_cb_t cb, void *user_data);
```

#### 建议 3: 动态向量维度
```c
// 运行时协商维度
esp_err_t swarm_bridge_get_vector_dim(uint8_t *dim);
esp_err_t swarm_bridge_update_happiness_v2(const float *vector, uint8_t dim);
```

#### 建议 4: 配置验证
```c
esp_err_t swarm_bridge_validate_config(const swarm_config_t *cfg);
// 在 init 前验证配置有效性
```

#### 建议 5: 批量数据接口
```c
// 支持批量上报历史数据
typedef struct {
    uint32_t timestamp_ms;
    float vector[SWARM_VECTOR_DIM];
} swarm_happiness_point_t;

esp_err_t swarm_bridge_upload_history(const swarm_happiness_point_t *points, 
                                       uint16_t count);
```

### 6.4 文档改进
1. **线程安全性**: 明确说明哪些函数是线程安全的
2. **实时性保证**: 说明数据更新的延迟预期
3. **资源限制**: 说明任务栈大小、内存占用
4. **故障恢复**: 说明 Seed 断开后的自动恢复行为
