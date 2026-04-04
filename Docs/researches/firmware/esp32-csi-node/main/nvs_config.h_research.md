# nvs_config.h 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/nvs_config.h`
- **大小**: 3,587 bytes
- **所属模块**: ESP32-S3 CSI Node - 非易失性存储配置接口
- **架构标准**: ADR-029, ADR-039, ADR-040, ADR-060, ADR-066

---

## 1. 场景与职责

### 1.1 核心定位
`nvs_config.h` 定义了 CSI Node 的**运行时配置数据结构**，作为连接 Kconfig 编译时配置和 NVS 运行时配置的桥梁，实现配置的持久化和动态修改。

### 1.2 设计目标

| 目标 | 实现方式 |
|------|----------|
| **单一真相源** | 统一的 `nvs_config_t` 结构 |
| **内存高效** | 紧凑布局，无填充浪费 |
| **扩展性** | 预留字段和版本机制 |
| **类型安全** | 明确的大小和范围 |

### 1.3 使用场景

1. **启动加载**: `main.c` 调用 `nvs_config_load(&g_nvs_config)`
2. **全局访问**: 各模块通过 `extern nvs_config_t g_nvs_config` 读取
3. **安全访问**: `wasm_upload.c` 访问 `wasm_pubkey` 进行签名验证
4. **配置工具**: provisioning 脚本通过 NVS API 写入配置

---

## 2. 功能点目的

### 2.1 长度常量

```c
#define NVS_CFG_SSID_MAX     33   // WiFi SSID: 32 + null
#define NVS_CFG_PASS_MAX     65   // WiFi 密码: 64 + null
#define NVS_CFG_IP_MAX       16   // IP 地址: "xxx.xxx.xxx.xxx" + null
#define NVS_CFG_HOP_MAX      6    // 最大跳变信道数
```

**设计依据**:
- SSID: IEEE 802.11 标准最大 32 字节
- 密码: WPA2-PSK 最大 63 字节，留 1 字节余量
- IP: IPv4 点分十进制最大 15 字符 + null
- 跳变信道: 匹配 `CSI_HOP_CHANNELS_MAX`

### 2.2 配置结构 (`nvs_config_t`)

```c
typedef struct {
    // === 基础网络配置 (116 bytes) ===
    char     wifi_ssid[NVS_CFG_SSID_MAX];      // 33 bytes
    char     wifi_password[NVS_CFG_PASS_MAX];  // 65 bytes
    char     target_ip[NVS_CFG_IP_MAX];        // 16 bytes
    uint16_t target_port;                       // 2 bytes
    uint8_t  node_id;                           // 1 byte
    
    // === ADR-029: 信道跳变和 TDM (16 bytes) ===
    uint8_t  channel_hop_count;                 // 1 byte
    uint8_t  channel_list[NVS_CFG_HOP_MAX];     // 6 bytes
    uint32_t dwell_ms;                          // 4 bytes
    uint8_t  tdm_slot_index;                    // 1 byte
    uint8_t  tdm_node_count;                    // 1 byte
    // padding: 3 bytes
    
    // === ADR-039: 边缘智能 (16 bytes) ===
    uint8_t  edge_tier;                         // 1 byte
    // padding: 3 bytes
    float    presence_thresh;                   // 4 bytes
    float    fall_thresh;                       // 4 bytes
    uint16_t vital_window;                      // 2 bytes
    uint16_t vital_interval_ms;                 // 2 bytes
    uint8_t  top_k_count;                       // 1 byte
    uint8_t  power_duty;                        // 1 byte
    // padding: 2 bytes
    
    // === ADR-040: WASM 配置 (36 bytes) ===
    uint8_t  wasm_max_modules;                  // 1 byte
    uint8_t  wasm_verify;                       // 1 byte
    uint8_t  wasm_pubkey[32];                   // 32 bytes
    uint8_t  wasm_pubkey_valid;                 // 1 byte
    // padding: 1 byte
    
    // === ADR-060: CSI 覆盖和过滤 (8 bytes) ===
    uint8_t  csi_channel;                       // 1 byte
    uint8_t  filter_mac[6];                     // 6 bytes
    uint8_t  filter_mac_set;                    // 1 byte
    
    // === ADR-066: Swarm 桥接 (148 bytes) ===
    char     seed_url[64];                      // 64 bytes
    char     seed_token[64];                    // 64 bytes
    char     zone_name[16];                     // 16 bytes
    uint16_t swarm_heartbeat_sec;               // 2 bytes
    uint16_t swarm_ingest_sec;                  // 2 bytes
    // padding: 4 bytes (to align 64-bit)
    
} nvs_config_t;  // 总计: ~340 bytes
```

### 2.3 内存布局分析

```
假设 4 字节对齐:

Offset  Field                      Size  Cumulative
------  -----                      ----  ----------
0       wifi_ssid[33]              33    33
33      wifi_password[65]          65    98
98      target_ip[16]              16    114
114     target_port                2     116
116     node_id                    1     117
117     channel_hop_count          1     118
118     channel_list[6]            6     124
124     dwell_ms                   4     128
128     tdm_slot_index             1     129
129     tdm_node_count             1     130
130     [padding]                  2     132
132     edge_tier                  1     133
133     [padding]                  3     136
136     presence_thresh            4     140
140     fall_thresh                4     144
144     vital_window               2     146
146     vital_interval_ms          2     148
148     top_k_count                1     149
149     power_duty                 1     150
150     [padding]                  2     152
152     wasm_max_modules           1     153
153     wasm_verify                1     154
154     wasm_pubkey[32]            32    186
186     wasm_pubkey_valid          1     187
187     [padding]                  1     188
188     csi_channel                1     189
189     filter_mac[6]              6     195
195     filter_mac_set             1     196
196     seed_url[64]               64    260
260     seed_token[64]             64    324
324     zone_name[16]              16    340
340     swarm_heartbeat_sec        2     342
342     swarm_ingest_sec           2     344
344     [end]                      -     344 (可能填充到 348)

实际大小: ~344-348 bytes
```

### 2.4 API 设计

```c
void nvs_config_load(nvs_config_t *cfg);
```

**设计考量**:
- 单一函数简化接口
- 内部处理所有默认值和覆盖逻辑
- 调用者只需提供结构体指针

---

## 3. 具体技术实现

### 3.1 头文件保护

```c
#ifndef NVS_CONFIG_H
#define NVS_CONFIG_H

// ... 内容 ...

#endif /* NVS_CONFIG_H */
```

### 3.2 最小依赖

```c
#include <stdint.h>  // 仅依赖标准 C 类型
```

**设计考量**:
- 可被任何 C 代码包含，无 ESP-IDF 依赖
- 测试桩易于实现
- 避免循环依赖

### 3.3 字段注释规范

```c
uint8_t  edge_tier;           /**< Processing tier (0=raw, 1=basic, 2=full). */
float    presence_thresh;     /**< Presence threshold (0 = auto-calibrate). */
float    fall_thresh;         /**< Fall detection threshold (rad/s^2). */
```

**格式**: Doxygen 风格，包含单位和特殊值说明

---

## 4. 关键代码路径与文件引用

### 4.1 文件引用关系

```
nvs_config.h
├── 被引用者:
│   ├── main.c              (全局配置实例)
│   ├── nvs_config.c        (实现)
│   ├── wasm_upload.c       (访问 wasm_pubkey)
│   └── 所有需要配置的模块
├── 引用者:
│   └── <stdint.h>
```

### 4.2 代码行分析

| 行号范围 | 内容 | 说明 |
|----------|------|------|
| 1-9 | 文件头注释 | 功能说明和架构决策引用 |
| 11-12 | 头文件保护 | 标准宏保护 |
| 14 | 系统头文件 | 最小依赖 |
| 16-22 | 长度常量 | 字符串和数组最大长度 |
| 24-65 | 配置结构 | nvs_config_t 定义 |
| 67-74 | API 声明 | nvs_config_load |
| 76 | 头文件结束 | #endif |

---

## 5. 依赖与外部交互

### 5.1 编译时依赖

| 依赖项 | 用途 | 替代方案 |
|--------|------|----------|
| `stdint.h` | 固定宽度类型 | 定义本地类型 |

### 5.2 运行时依赖

| 模块 | 交互 | 说明 |
|------|------|------|
| `nvs_config.c` | 实现 | 必须链接 |
| `main.c` | 定义全局实例 | `nvs_config_t g_nvs_config` |
| `wasm_upload.c` | 读取公钥 | 签名验证 |

### 5.3 全局实例

```c
// main.c:45
nvs_config_t g_nvs_config;

// 其他模块通过 extern 访问
extern nvs_config_t g_nvs_config;
```

**设计考量**:
- 单例模式简化访问
- 启动时一次性加载
- 运行时为只读（无并发问题）

---

## 6. 风险、边界与改进建议

### 6.1 结构体风险

| 风险 | 等级 | 描述 | 缓解 |
|------|------|------|------|
| ABI 变化 | 高 | 字段增减导致二进制不兼容 | 添加版本字段 |
| 对齐差异 | 中 | 不同编译器填充不同 | 使用 packed 属性 |
| 大小溢出 | 低 | 结构体超过内存预算 | 当前 348 bytes 可接受 |

### 6.2 边界条件

1. **字符串缓冲区**
   ```c
   // SSID: 32 字符 + null = 33 bytes
   // 危险: strncpy 不保证 null 终止
   // 缓解: 调用者必须确保 dst[MAX-1] = '\0'
   ```

2. **数组索引**
   ```c
   // channel_list[NVS_CFG_HOP_MAX] = 6
   // 访问前必须检查 channel_hop_count <= 6
   ```

3. **浮点比较**
   ```c
   // presence_thresh = 0.0 表示 auto-calibrate
   // 比较时使用 epsilon: fabs(val) < 0.0001
   ```

### 6.3 改进建议

#### 高优先级

1. **添加版本字段**
   ```c
   typedef struct {
       uint16_t version;  // NVS_CONFIG_VERSION = 1
       // ... 现有字段
   } nvs_config_t;
   ```

2. **使用 packed 属性**
   ```c
   typedef struct __attribute__((packed)) {
       // ... 字段
   } nvs_config_t;
   ```

#### 中优先级

3. **分离敏感信息**
   ```c
   // 当前: 密码和 token 在明文结构
   // 建议: 分离到加密存储
   typedef struct {
       char wifi_password[NVS_CFG_PASS_MAX];
       char seed_token[64];
   } nvs_secrets_t;
   ```

4. **添加校验和**
   ```c
   typedef struct {
       // ... 字段
       uint32_t crc32;  // 结构体验证
   } nvs_config_t;
   ```

#### 低优先级

5. **配置子结构**
   ```c
   typedef struct {
       nvs_network_config_t network;
       nvs_edge_config_t edge;
       nvs_wasm_config_t wasm;
   } nvs_config_t;
   ```

6. **只读标记**
   ```c
   typedef struct {
       // ... 字段
       uint32_t readonly_mask;  // 位标记不可修改项
   } nvs_config_t;
   ```

### 6.4 文档改进

1. **添加范围注释**
   ```c
   uint8_t  edge_tier;       /**< 0=raw, 1=basic, 2=full; default=2 */
   uint16_t vital_window;    /**< 32-256; default=256 */
   ```

2. **添加单位注释**
   ```c
   float    fall_thresh;        /**< rad/s^2; default=15.0 */
   uint32_t dwell_ms;           /**< milliseconds; default=50 */
   uint16_t swarm_heartbeat_sec; /**< seconds; default=30 */
   ```

---

## 7. 与架构决策的关联

### 7.1 配置分层架构

```
┌─────────────────────────────────────┐
│  Layer 3: Runtime (RAM)             │
│  g_nvs_config (nvs_config_t)        │
├─────────────────────────────────────┤
│  Layer 2: Persistent (Flash/NVS)    │
│  Namespace "csi_cfg"                │
├─────────────────────────────────────┤
│  Layer 1: Build-time (sdkconfig)    │
│  CONFIG_* macros                    │
├─────────────────────────────────────┤
│  Layer 0: Source (Kconfig.defaults) │
│  Default values                     │
└─────────────────────────────────────┘
```

### 7.2 ADR 映射

| ADR | 相关字段 | 说明 |
|-----|----------|------|
| ADR-029 | channel_hop_count, channel_list[6], dwell_ms, tdm_slot_index, tdm_node_count | 信道跳变和 TDM |
| ADR-039 | edge_tier, presence_thresh, fall_thresh, vital_window, vital_interval_ms, top_k_count, power_duty | 边缘智能 |
| ADR-040 | wasm_max_modules, wasm_verify, wasm_pubkey[32], wasm_pubkey_valid | WASM 可编程感知 |
| ADR-060 | csi_channel, filter_mac[6], filter_mac_set | CSI 覆盖和过滤 |
| ADR-066 | seed_url[64], seed_token[64], zone_name[16], swarm_heartbeat_sec, swarm_ingest_sec | Swarm 桥接 |

### 7.3 配置演进策略

```
版本 1 (当前):
- 基础网络配置
- 信道跳变
- 边缘智能
- WASM
- CSI 过滤
- Swarm

版本 2 (未来):
- 添加 config_version 字段
- 添加校准数据
- 添加统计信息
- 分离敏感信息

版本 3 (远期):
- 压缩存储
- 加密字段
- 动态配置
```
