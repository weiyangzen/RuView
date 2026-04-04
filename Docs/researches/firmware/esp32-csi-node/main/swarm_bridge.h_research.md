# swarm_bridge.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`swarm_bridge.h` 是 ADR-066 ESP32 Swarm Bridge 模块的公共接口头文件，定义了 CSI 节点与 Cognitum Seed 协调器通信所需的配置结构、常量和服务接口。

### 1.2 设计目标
- **配置透明**: 清晰的配置结构体，支持运行时动态配置
- **数据解耦**: 通过更新接口解耦数据生产（DSP）与数据消费（HTTP 上报）
- **可观测性**: 提供统计查询接口，支持监控和调试

### 1.3 在系统中的位置
```
应用层 (main.c)
    ↓ 配置初始化
swarm_bridge.h (本模块接口)
    ↓ 数据更新
edge_processing.c (DSP 层)
    ↓ 数据上报
Cognitum Seed (云端)
```

---

## 2. 功能点目的

### 2.1 核心数据结构

#### `swarm_config_t` - 桥接配置
```c
typedef struct {
    char     seed_url[64];      // Seed 服务器基础 URL
    char     seed_token[64];    // Bearer Token (WiFi 配对)
    char     zone_name[16];     // 区域名称 (如 "lobby")
    uint16_t heartbeat_sec;     // 心跳间隔 (默认 30s)
    uint16_t ingest_sec;        // 数据上报间隔 (默认 5s)
    uint8_t  enabled;           // 启用开关
} swarm_config_t;
```

**字段设计说明**:
- `seed_url`: 64 字节支持完整 URL 含端口（如 `http://192.168.1.10:8080`）
- `seed_token`: 64 字节支持标准 JWT 长度
- `zone_name`: 16 字节限制，鼓励简短区域标识
- 间隔字段使用 `uint16_t`，最大支持约 18 小时，足够实用

#### `SWARM_VECTOR_DIM` - 向量维度
```c
#define SWARM_VECTOR_DIM 8
```
- 8 维向量用于 happiness/感知数据上报
- 维度固定，简化 Seed 端解析

### 2.2 服务接口

| 函数 | 用途 | 调用上下文 |
|------|------|-----------|
| `swarm_bridge_init()` | 初始化并启动后台任务 | main.c 启动时 |
| `swarm_bridge_update_vitals()` | 更新 vitals 数据 | edge_processing.c DSP 任务 |
| `swarm_bridge_update_happiness()` | 更新 happiness 向量 | 应用层/算法层 |
| `swarm_bridge_get_stats()` | 查询统计信息 | 监控/调试接口 |

### 2.3 接口设计模式

**生产者-消费者模式**:
```
生产者 (Core 1 - DSP)
    ↓ swarm_bridge_update_vitals()
共享缓冲区 (受互斥锁保护)
    ↓ 主任务读取
消费者 (Core 0 - HTTP)
    ↓ HTTP POST
Seed 服务器
```

这种设计允许：
1. DSP 任务不被 HTTP 延迟阻塞
2. HTTP 任务独立运行，失败不影响 DSP
3. 数据新鲜度由调用频率决定

---

## 3. 具体技术实现

### 3.1 配置结构体内存布局

```
swarm_config_t (约 150 bytes)
├── seed_url[64]      @ offset 0
├── seed_token[64]    @ offset 64
├── zone_name[16]     @ offset 128
├── heartbeat_sec     @ offset 144 (2 bytes)
├── ingest_sec        @ offset 146 (2 bytes)
└── enabled           @ offset 148 (1 byte)
```

### 3.2 接口契约

#### `swarm_bridge_init`
```c
esp_err_t swarm_bridge_init(const swarm_config_t *cfg, uint8_t node_id);
```
- **前置条件**: WiFi 已连接，HTTP 客户端可用
- **后置条件**: 后台任务已启动，开始周期性上报
- **错误处理**: 
  - `ESP_ERR_INVALID_ARG`: cfg 为 NULL 或 seed_url 为空
  - `ESP_ERR_NO_MEM`: 互斥锁或任务创建失败
  - `ESP_FAIL`: 其他内部错误

#### `swarm_bridge_update_vitals`
```c
void swarm_bridge_update_vitals(const edge_vitals_pkt_t *vitals);
```
- **线程安全**: 是（内部使用互斥锁）
- **阻塞性**: 否（仅短暂持有锁）
- **NULL 处理**: 安全，直接返回

#### `swarm_bridge_update_happiness`
```c
void swarm_bridge_update_happiness(const float *vector, uint8_t dim);
```
- **参数**: `dim` 可小于 8，超出部分自动补零
- **线程安全**: 是
- **数据拷贝**: 是（立即复制，不保存指针）

#### `swarm_bridge_get_stats`
```c
void swarm_bridge_get_stats(uint32_t *regs, uint32_t *heartbeats,
                            uint32_t *ingests, uint32_t *errors);
```
- **参数可为 NULL**: 是，NULL 参数被忽略
- **原子性**: 非原子，但 32 位读取在 32 位平台上是原子的

### 3.3 依赖类型

```c
#include <stdint.h>           // 标准整数类型
#include "esp_err.h"          // ESP-IDF 错误码
#include "edge_processing.h"  // edge_vitals_pkt_t
```

---

## 4. 关键代码路径与文件引用

### 4.1 头文件包含关系

```
swarm_bridge.h
    ↑
    ├── swarm_bridge.c (实现)
    │
    ├── main.c:31 (应用层)
    │   #include "swarm_bridge.h"
    │
    └── edge_processing.c (潜在包含)
        #include "swarm_bridge.h"  // 如需要直接更新
```

### 4.2 使用场景

#### 场景1: 初始化 (main.c)
```c
// main.c:255-276
if (g_nvs_config.seed_url[0] != '\0') {
    swarm_config_t swarm_cfg = {
        .heartbeat_sec = g_nvs_config.swarm_heartbeat_sec,
        .ingest_sec    = g_nvs_config.swarm_ingest_sec,
        .enabled       = 1,
    };
    strncpy(swarm_cfg.seed_url, g_nvs_config.seed_url, sizeof(swarm_cfg.seed_url) - 1);
    strncpy(swarm_cfg.seed_token, g_nvs_config.seed_token, sizeof(swarm_cfg.seed_token) - 1);
    strncpy(swarm_cfg.zone_name, g_nvs_config.zone_name, sizeof(swarm_cfg.zone_name) - 1);
    swarm_ret = swarm_bridge_init(&swarm_cfg, g_nvs_config.node_id);
}
```

#### 场景2: Vitals 更新 (应在 edge_processing.c)
```c
// 应在 process_frame() 或 send_vitals_packet() 中调用
edge_vitals_pkt_t pkt;
if (edge_get_vitals(&pkt)) {
    swarm_bridge_update_vitals(&pkt);
}
```

**注意**: 当前代码中此调用点可能缺失，需要确认。

#### 场景3: Happiness 更新 (应用层)
```c
// 应用层根据业务逻辑设置 happiness 向量
float happiness[8] = {
    presence_score,      // 维度 0: 存在置信度
    motion_energy,       // 维度 1: 运动能量
    breathing_bpm / 40,  // 维度 2: 呼吸率归一化
    heartrate_bpm / 180, // 维度 3: 心率归一化
    0, 0, 0, 0           // 维度 4-7: 保留
};
swarm_bridge_update_happiness(happiness, 8);
```

### 4.3 配置来源

**NVS 配置结构** (`nvs_config.h:59-64`):
```c
/* ADR-066: Swarm bridge configuration */
char     seed_url[64];           // Seed URL
char     seed_token[64];         // Bearer token
char     zone_name[16];          // Zone name
uint16_t swarm_heartbeat_sec;    // Heartbeat interval
uint16_t swarm_ingest_sec;       // Ingest interval
```

---

## 5. 依赖与外部交互

### 5.1 标准库依赖

```c
#include <stdint.h>   // uint8_t, uint16_t, uint32_t
```

### 5.2 ESP-IDF 依赖

```c
#include "esp_err.h"  // esp_err_t, ESP_OK, ESP_ERR_*
```

### 5.3 内部模块依赖

```c
#include "edge_processing.h"  // edge_vitals_pkt_t
```

**edge_vitals_pkt_t 定义** (来自 edge_processing.h:95-108):
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;          // EDGE_VITALS_MAGIC = 0xC5110002
    uint8_t  node_id;
    uint8_t  flags;          // Bit0=presence, Bit1=fall, Bit2=motion
    uint16_t breathing_rate; // BPM * 100
    uint32_t heartrate;      // BPM * 10000
    int8_t   rssi;
    uint8_t  n_persons;
    uint8_t  reserved[2];
    float    motion_energy;
    float    presence_score;
    uint32_t timestamp_ms;
    uint32_t reserved2;
} edge_vitals_pkt_t;
```

### 5.4 与 edge_processing.h 的耦合

**耦合点**:
- `swarm_bridge_update_vitals()` 依赖 `edge_vitals_pkt_t`

**耦合原因**:
- Swarm Bridge 需要 presence 信息来决定是否上报 happiness
- Vitals 数据包含 presence 标志位 (flags & 0x01)

**解耦建议** (未来):
```c
// 引入抽象类型
typedef struct {
    bool presence;
    uint8_t n_persons;
    float presence_score;
} swarm_presence_info_t;

void swarm_bridge_update_presence(const swarm_presence_info_t *info);
```

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

| 风险 | 描述 | 影响 |
|------|------|------|
| 硬编码向量维度 | `SWARM_VECTOR_DIM = 8` 无法动态调整 | 未来扩展需要修改头文件 |
| 字符串缓冲区大小 | URL/Token 64 字节可能不够某些场景 | 长 URL 被截断 |
| 与 edge_processing 耦合 | 依赖特定结构体 | 模块间紧耦合 |

### 6.2 边界条件

1. **dim > SWARM_VECTOR_DIM**: 实现层会截断到 8
2. **dim = 0**: 实现层会将所有维度设为 0
3. **vector = NULL**: 安全返回，无操作
4. **node_id = 0**: 允许，但建议从 1 开始编号
5. **heartbeat_sec = 0**: 实现层使用默认值 30

### 6.3 改进建议

#### 接口增强

1. **版本化配置结构**
   ```c
   #define SWARM_CONFIG_VERSION 1
   
   typedef struct {
       uint16_t version;  // 结构体版本
       // ... 现有字段
   } swarm_config_t;
   ```

2. **动态向量维度**
   ```c
   // 运行时查询支持的最大维度
   uint8_t swarm_bridge_get_max_vector_dim(void);
   
   // 支持可变维度上报
   void swarm_bridge_update_happiness_ex(const float *vector, 
                                          uint8_t dim, 
                                          uint8_t schema_version);
   ```

3. **回调接口**
   ```c
   typedef void (*swarm_state_callback_t)(swarm_state_t new_state, 
                                          void *user_data);
   
   void swarm_bridge_set_state_callback(swarm_state_callback_t cb, 
                                        void *user_data);
   ```

#### 配置改进

1. **扩展 URL 长度**
   ```c
   #define SWARM_URL_MAX 128  // 从 64 扩展到 128
   ```

2. **添加重试配置**
   ```c
   typedef struct {
       // ... 现有字段
       uint8_t max_retries;        // 最大重试次数
       uint16_t retry_base_ms;     // 退避基础间隔
   } swarm_config_t;
   ```

3. **TLS 配置**
   ```c
   typedef struct {
       // ... 现有字段
       uint8_t use_https;
       const char *ca_cert;        // PEM 格式
       const char *client_cert;    // 双向 TLS
       const char *client_key;
   } swarm_config_t;
   ```

#### 文档改进

1. **添加使用示例**
   ```c
   /**
    * @example
    *   swarm_config_t cfg = {
    *       .seed_url = "http://192.168.1.10:8080",
    *       .seed_token = "eyJhbGciOiJIUzI1NiIs...",
    *       .zone_name = "living_room",
    *       .heartbeat_sec = 30,
    *       .ingest_sec = 5,
    *       .enabled = 1
    *   };
    *   ESP_ERROR_CHECK(swarm_bridge_init(&cfg, node_id));
    */
   ```

2. **明确线程安全声明**
   ```c
   /**
    * @note swarm_bridge_update_vitals 和 swarm_bridge_update_happiness 
    *       是线程安全的，可从任意任务调用。
    * @note swarm_bridge_init 必须在 WiFi 连接成功后调用。
    */
   ```

### 6.4 向后兼容性

当前接口设计稳定，但未来扩展时需考虑：
- 保持现有函数签名不变
- 新增函数使用 `_ex` 后缀
- 配置结构体添加版本字段

```c
// 向后兼容的扩展方式
#if SWARM_API_VERSION >= 2
esp_err_t swarm_bridge_init_v2(const swarm_config_v2_t *cfg, uint8_t node_id);
#endif
```
