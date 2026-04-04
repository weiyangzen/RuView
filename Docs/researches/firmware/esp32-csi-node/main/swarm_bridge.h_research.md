# swarm_bridge.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`swarm_bridge.h` 是 **ADR-066** Swarm Bridge 模块的公共接口头文件。它定义了 ESP32 CSI 节点与 Cognitum Seed 协调器通信所需的数据结构和 API 函数。

### 1.2 架构角色
在整体架构中，Swarm Bridge 是连接边缘节点和云端协调器的关键组件：

```
┌─────────────────────────────────────────────────────────────┐
│                      Cognitum Seed                          │
│                    (云端协调器)                              │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTP/JSON
┌──────────────────────────▼──────────────────────────────────┐
│                    Swarm Bridge                             │
│              (swarm_bridge.c/h)                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  - 节点注册                                          │   │
│  │  - 心跳维护                                          │   │
│  │  - 幸福度向量摄取                                     │   │
│  └─────────────────────────────────────────────────────┘   │
└──────────────────────────┬──────────────────────────────────┘
                           │ 函数调用
┌──────────────────────────▼──────────────────────────────────┐
│                   Edge Processing                           │
│              (edge_processing.c)                            │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 设计目标
- **松耦合**: 通过明确的接口与边缘处理模块交互
- **可配置**: 支持运行时配置（NVS）和编译时默认值
- **可观测**: 提供统计接口用于监控和调试

---

## 2. 功能点目的

### 2.1 核心数据结构

#### 2.1.1 幸福度向量维度
```c
#define SWARM_VECTOR_DIM  8
```
定义了上报给 Seed 的向量维度数。8 维向量通常包含：
- [0] 存在检测分数
- [1] 运动能量
- [2] 呼吸率（归一化）
- [3] 心率（归一化）
- [4] 相位方差均值
- [5] 人员数量（归一化）
- [6] 跌倒风险
- [7] RSSI（归一化）

#### 2.1.2 桥接配置结构
```c
typedef struct {
    char     seed_url[64];     // Seed 基础 URL
    char     seed_token[64];   // Bearer Token (WiFi 配对获得)
    char     zone_name[16];    // 区域名称 (如 "bedroom")
    uint16_t heartbeat_sec;    // 心跳间隔 (默认 30 秒)
    uint16_t ingest_sec;       // 摄取间隔 (默认 5 秒)
    uint8_t  enabled;          // 启用标志
} swarm_config_t;
```

### 2.2 API 功能矩阵

| 函数 | 用途 | 调用者 |
|------|------|--------|
| `swarm_bridge_init()` | 初始化桥接，启动后台任务 | `main.c` |
| `swarm_bridge_update_vitals()` | 推送生命体征数据 | `edge_processing.c` |
| `swarm_bridge_update_happiness()` | 推送幸福度向量 | `edge_processing.c` |
| `swarm_bridge_get_stats()` | 获取统计信息 | 调试/监控代码 |

---

## 3. 具体技术实现

### 3.1 配置结构体设计分析

```c
typedef struct {
    char     seed_url[64];     // 足够容纳 "http://xxx.xxx.xxx.xxx:xxxxx"
    char     seed_token[64];   // JWT Bearer Token 典型长度
    char     zone_name[16];    // 简短区域标识
    uint16_t heartbeat_sec;    // 最大 65535 秒 (~18 小时)
    uint16_t ingest_sec;       // 最大 65535 秒
    uint8_t  enabled;          // 布尔标志
} swarm_config_t;
```

**设计考量**:
- **seed_url[64]**: 支持 IPv4 + 端口 + 协议前缀的完整 URL
- **seed_token[64]**: JWT Token 通常 100+ 字符，可能不够（潜在风险）
- **zone_name[16]**: 限制为简短标识，如 "lobby", "bedroom"

### 3.2 向量维度设计
```c
#define SWARM_VECTOR_DIM  8
```

选择 8 的原因：
- 与 Seed 摄取 API 的 `vectors` 格式匹配
- 8 是 2 的幂次，利于 SIMD 优化（如 Seed 端使用）
- 足够表达关键指标，又不至于过于臃肿

---

## 4. 关键代码路径与文件引用

### 4.1 包含关系
```
swarm_bridge.h
├── <stdint.h>           // 标准整数类型
├── "esp_err.h"          // ESP-IDF 错误码
└── "edge_processing.h"  // edge_vitals_pkt_t 依赖
```

### 4.2 被包含关系
```
main.c ───────────────┐
edge_processing.c ────┼──► #include "swarm_bridge.h"
```

### 4.3 与 edge_processing.h 的耦合
```c
#include "edge_processing.h"
```

这个包含引入了 `edge_vitals_pkt_t` 的依赖，使得 Swarm Bridge 可以直接使用边缘处理模块的生命体征数据结构，避免了数据复制和转换。

**耦合分析**:
- **优点**: 类型安全，无转换开销
- **缺点**: 增加了模块间耦合，edge_processing.h 变更会影响本模块

---

## 5. 依赖与外部交互

### 5.1 直接依赖
| 依赖项 | 类型 | 用途 |
|--------|------|------|
| `<stdint.h>` | 标准 C | 固定宽度整数 |
| `esp_err.h` | ESP-IDF | 错误码定义 (ESP_OK, ESP_ERR_*) |
| `edge_processing.h` | 项目内部 | `edge_vitals_pkt_t` 结构体 |

### 5.2 间接依赖（通过 edge_processing.h）
- `esp_err.h`（已直接包含）
- 各种常量定义（如 `EDGE_MAX_PERSONS`）

### 5.3 配置来源
```
Kconfig (sdkconfig)
└── 默认值定义

NVS (运行时)
├── seed_url         → swarm_config_t.seed_url
├── seed_token       → swarm_config_t.seed_token
├── zone_name        → swarm_config_t.zone_name
├── swarm_heartbeat_sec → swarm_config_t.heartbeat_sec
└── swarm_ingest_sec → swarm_config_t.ingest_sec
```

---

## 6. 风险、边界与改进建议

### 6.1 设计风险

#### 风险 1: Token 长度限制
- **问题**: `seed_token[64]` 可能不足以容纳标准 JWT Token
- **示例**: 一个典型的 JWT: `eyJhbGciOiJIUzI1NiIs...` 通常 150+ 字符
- **影响**: 长 Token 被截断，认证失败
- **建议**: 扩展到 256 字节或动态分配

#### 风险 2: URL 长度限制
- **问题**: `seed_url[64]` 不支持长域名或复杂路径
- **示例**: `https://seed.cognitum.example.com:8443/api` 可能超过 64 字符
- **建议**: 扩展到 128 字节

#### 风险 3: 硬编码向量维度
- **问题**: `SWARM_VECTOR_DIM` 是编译时常量
- **影响**: 无法运行时调整维度，不同 Seed 版本可能不兼容
- **建议**: 考虑在配置中添加维度协商机制

### 6.2 边界条件

| 边界条件 | 当前处理 | 建议 |
|---------|---------|------|
| seed_url[0] = '\0' | 初始化失败，桥接禁用 | 明确错误码 |
| heartbeat_sec = 0 | 应用默认值 30 | 文档化 |
| ingest_sec = 0 | 应用默认值 5 | 文档化 |
| vector dim > 8 | 截断 | 添加溢出警告 |
| zone_name 无终止符 | 未定义行为 | 强制 null 终止 |

### 6.3 改进建议

#### 建议 1: 配置验证接口
```c
// 添加配置验证函数
esp_err_t swarm_config_validate(const swarm_config_t *cfg);

// 验证内容:
// - URL 格式合法
// - Token 长度在范围内
// - 间隔时间合理 (> 0)
// - zone_name 可打印字符
```

#### 建议 2: 版本兼容性标记
```c
typedef struct {
    // ... 现有字段
    uint16_t api_version;  // 新增: API 版本号
} swarm_config_t;

#define SWARM_API_VERSION 1
```

#### 建议 3: 动态向量维度
```c
// 运行时协商向量维度
#define SWARM_VECTOR_DIM_MAX 16

typedef struct {
    // ... 现有字段
    uint8_t vector_dim;  // 实际使用的维度 (<= SWARM_VECTOR_DIM_MAX)
} swarm_config_t;
```

#### 建议 4: 扩展统计接口
```c
// 更详细的统计信息
typedef struct {
    uint32_t regs;
    uint32_t heartbeats;
    uint32_t ingests;
    uint32_t errors;
    // 新增:
    uint32_t last_latency_ms;    // 上次请求延迟
    uint32_t avg_latency_ms;     // 平均延迟
    uint32_t reconnects;         // 重连次数
    char last_error[64];         // 上次错误信息
} swarm_stats_t;

void swarm_bridge_get_stats_ex(swarm_stats_t *stats);
```

#### 建议 5: 事件回调机制
```c
// 允许注册状态变更回调
typedef enum {
    SWARM_EVENT_CONNECTED,
    SWARM_EVENT_DISCONNECTED,
    SWARM_EVENT_REGISTERED,
    SWARM_EVENT_ERROR,
} swarm_event_t;

typedef void (*swarm_event_cb_t)(swarm_event_t event, void *user_data);

esp_err_t swarm_bridge_set_event_callback(swarm_event_cb_t cb, void *user_data);
```

### 6.4 文档化建议
```c
// 为每个字段添加详细注释
typedef struct {
    /** 
     * Seed 基础 URL，包含协议、主机和端口。
     * 格式: "http://host:port" 或 "https://host:port"
     * 最大长度: 63 字符（会自动添加 null 终止符）
     * 示例: "http://192.168.1.10:8080"
     */
    char seed_url[64];
    
    /**
     * Bearer Token 用于 Seed API 认证。
     * 从 WiFi 配对流程获得。
     * 警告: 当前最大 63 字符，长 JWT 可能被截断！
     */
    char seed_token[64];
    
    // ... 其他字段
} swarm_config_t;
```

---

## 7. 相关文档与参考

- `swarm_bridge.c`: 实现文件
- `edge_processing.h`: 依赖的生命体征数据结构
- `nvs_config.h`: 配置加载（NVS 键定义）
- **ADR-066**: Swarm Bridge 架构设计文档
