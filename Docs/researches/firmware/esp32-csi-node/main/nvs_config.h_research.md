# nvs_config.h 研究报告

## 场景与职责

`nvs_config.h` 是 ESP32-S3 CSI Node 的配置管理子系统的公共头文件，定义了：

1. **配置结构体**：`nvs_config_t` 集中定义所有运行时配置参数
2. **常量定义**：字符串长度限制、数组大小等边界常量
3. **跨 ADR 配置聚合**：整合来自多个 ADR 的配置需求
4. **模块间契约**：为系统各模块提供统一的配置访问接口

该头文件是系统配置的"单一真相源"，确保所有模块使用一致的配置定义。

## 功能点目的

### 1. 字符串长度限制
- **`NVS_CFG_SSID_MAX = 33`**：WiFi SSID 最大长度（含 null）
  - 802.11 标准：32 字符 + null 终止
- **`NVS_CFG_PASS_MAX = 65`**：WiFi 密码最大长度
  - WPA2-PSK：64 字符 + null 终止
- **`NVS_CFG_IP_MAX = 16`**：IP 地址字符串长度
  - IPv4：xxx.xxx.xxx.xxx + null = 16

### 2. 信道跳频限制
- **`NVS_CFG_HOP_MAX = 6`**：最大跳频信道数
  - 与 `CSI_HOP_CHANNELS_MAX` 保持一致
  - 覆盖 2.4GHz 和 5GHz 典型信道组合

### 3. 配置结构体 (`nvs_config_t`)

#### 网络配置
```c
char     wifi_ssid[NVS_CFG_SSID_MAX];
char     wifi_password[NVS_CFG_PASS_MAX];
char     target_ip[NVS_CFG_IP_MAX];
uint16_t target_port;
uint8_t  node_id;
```

#### ADR-029: 信道跳频和 TDM
```c
uint8_t  channel_hop_count;
uint8_t  channel_list[NVS_CFG_HOP_MAX];
uint32_t dwell_ms;
uint8_t  tdm_slot_index;
uint8_t  tdm_node_count;
```

#### ADR-039: 边缘智能
```c
uint8_t  edge_tier;           /* 0=raw, 1=basic, 2=full */
float    presence_thresh;     /* 0 = auto-calibrate */
float    fall_thresh;         /* rad/s^2 */
uint16_t vital_window;
uint16_t vital_interval_ms;
uint8_t  top_k_count;
uint8_t  power_duty;          /* 10-100% */
```

#### ADR-040: WASM 可编程感知
```c
uint8_t  wasm_max_modules;    /* 1-8 */
uint8_t  wasm_verify;         /* 0/1 */
uint8_t  wasm_pubkey[32];     /* Ed25519 公钥 */
uint8_t  wasm_pubkey_valid;   /* 1 if loaded */
```

#### ADR-060: CSI 控制
```c
uint8_t  csi_channel;         /* 0 = auto-detect */
uint8_t  filter_mac[6];
uint8_t  filter_mac_set;      /* 1 if loaded */
```

#### ADR-066: Swarm Bridge
```c
char     seed_url[64];
char     seed_token[64];
char     zone_name[16];
uint16_t swarm_heartbeat_sec;
uint16_t swarm_ingest_sec;
```

### 4. 公共 API
```c
void nvs_config_load(nvs_config_t *cfg);
```
- **前置条件**：`nvs_flash_init()` 已调用
- **后置条件**：`cfg` 包含合并后的配置（Kconfig 默认值 + NVS 覆盖）

## 具体技术实现

### 结构体内存布局

```
nvs_config_t (约 400 字节)
├── Network (116 bytes)
│   ├── wifi_ssid[33]
│   ├── wifi_password[65]
│   ├── target_ip[16]
│   ├── target_port (2)
│   └── node_id (1) + padding
├── Channel Hop (16 bytes)
│   ├── channel_hop_count (1)
│   ├── channel_list[6] (6)
│   ├── dwell_ms (4)
│   ├── tdm_slot_index (1)
│   └── tdm_node_count (1) + padding
├── Edge Intelligence (16 bytes)
│   ├── edge_tier (1)
│   ├── presence_thresh (4)
│   ├── fall_thresh (4)
│   ├── vital_window (2)
│   ├── vital_interval_ms (2)
│   ├── top_k_count (1)
│   └── power_duty (1) + padding
├── WASM (36 bytes)
│   ├── wasm_max_modules (1)
│   ├── wasm_verify (1)
│   ├── wasm_pubkey[32] (32)
│   └── wasm_pubkey_valid (1) + padding
├── CSI Control (8 bytes)
│   ├── csi_channel (1)
│   ├── filter_mac[6] (6)
│   └── filter_mac_set (1)
└── Swarm Bridge (148 bytes)
    ├── seed_url[64] (64)
    ├── seed_token[64] (64)
    ├── zone_name[16] (16)
    ├── swarm_heartbeat_sec (2)
    └── swarm_ingest_sec (2)
```

### 常量设计原理

```c
/* 字符串长度：标准值 + 1 (null 终止) */
#define NVS_CFG_SSID_MAX     33   /* 802.11: 32 chars */
#define NVS_CFG_PASS_MAX     65   /* WPA2: 64 chars */
#define NVS_CFG_IP_MAX       16   /* IPv4: xxx.xxx.xxx.xxx */

/* 信道列表：与 CSI_HOP_CHANNELS_MAX 保持一致 */
#define NVS_CFG_HOP_MAX      6    /* 2.4G: 1,6,11 + 5G: 36,40,44 */
```

### 浮点配置存储策略

| 配置项 | C 类型 | NVS 存储 | 转换 |
|---|---|---|---|
| `presence_thresh` | `float` | u16 | `value * 1000` |
| `fall_thresh` | `float` | u16 | `value * 1000` |

**设计理由**：
- NVS 不直接支持 float 类型
- 定点数表示保留 3 位小数精度
- 避免浮点精度问题在 NVS 中累积

## 关键代码路径与文件引用

### 包含关系

```
nvs_config.h
├── <stdint.h>           /* 固定宽度整数 */
└── nvs_config.c         /* 实现 */
```

### 被包含关系

```
main.c ─────────┐
                ├──→ nvs_config.h
ota_update.c ───┤
wasm_upload.c ──┤
csi_collector.c ┤
edge_processing.c
csi_collector.c ┘
```

### 全局实例声明

**main.c**:
```c
nvs_config_t g_nvs_config;
```

**其他模块**:
```c
extern nvs_config_t g_nvs_config;
```

### 配置访问模式

**直接字段访问**（最常见）：
```c
/* WiFi 初始化 */
strncpy((char *)wifi_config.sta.ssid, g_nvs_config.wifi_ssid, 
        sizeof(wifi_config.sta.ssid) - 1);

/* 边缘处理配置 */
edge_cfg.tier = g_nvs_config.edge_tier;
edge_cfg.fall_thresh = g_nvs_config.fall_thresh;
```

**条件检查**：
```c
/* WASM 签名验证 */
if (g_nvs_config.wasm_verify && g_nvs_config.wasm_pubkey_valid) {
    /* 执行验证 */
}

/* MAC 过滤 */
if (g_nvs_config.filter_mac_set) {
    /* 应用过滤器 */
}
```

## 依赖与外部交互

### 标准库依赖

| 头文件 | 用途 |
|---|---|
| `<stdint.h>` | `uint8_t`, `uint16_t`, `int64_t` 等 |

### 模块间契约

**与 main.c 的契约**：
- main.c 声明全局实例 `g_nvs_config`
- 调用 `nvs_config_load()` 初始化
- 将配置分发到各子系统

**与各子系统的契约**：
- 子系统通过 `extern` 访问全局配置
- 配置在启动后视为只读
- 子系统负责解释配置含义

### 配置与功能映射

```
┌─────────────────┐     ┌─────────────────┐
│  nvs_config_t   │     │    功能模块      │
├─────────────────┤     ├─────────────────┤
│ wifi_ssid       │────→│   WiFi Init     │
│ target_ip       │────→│ Stream Sender   │
│ channel_list    │────→│ CSI Collector   │
│ edge_tier       │────→│ Edge Processing │
│ wasm_max_modules│────→│  WASM Runtime   │
│ seed_url        │────→│  Swarm Bridge   │
│ filter_mac      │────→│ CSI Callback    │
└─────────────────┘     └─────────────────┘
```

## 风险、边界与改进建议

### 设计风险

1. **结构体 ABI 稳定性**
   - 风险：字段增减导致二进制不兼容
   - 影响：需要重新编译所有依赖模块
   - 建议：添加版本字段，预留填充空间

2. **全局变量并发**
   - 风险：多任务环境下读写竞争
   - 现状：启动后只读，风险较低
   - 建议：添加 `const` 修饰或访问器宏

3. **字符串缓冲区溢出**
   - 风险：`strncpy` 使用不当导致非 null 终止
   - 现状：实现中显式设置 null 终止
   - 建议：提供安全的包装宏

4. **浮点比较**
   - 风险：`presence_thresh == 0.0f` 可能不可靠
   - 现状：用于判断"自动校准"模式
   - 建议：使用 epsilon 比较或专用标志位

### 边界条件

| 边界 | 定义 | 处理 |
|---|---|---|
| 空 SSID | 长度为 0 | 使用 Kconfig 默认值 |
| 空密码 | 长度为 0 | 使用开放认证 |
| hop_count = 0 | 无效值 | 强制设为 1 |
| edge_tier > 2 | 无效层级 | 强制设为 2 |
| wasm_max_modules = 0 | 无效值 | 强制设为 1 |
| seed_url 为空 | 首字节为 '\0' | 禁用 Swarm Bridge |

### 改进建议

1. **结构体版本控制**
   ```c
   typedef struct {
       uint16_t version;  /* NVS_CONFIG_STRUCT_VERSION = 1 */
       /* ... 现有字段 ... */
       uint8_t _reserved[16];  /* 未来扩展 */
   } nvs_config_t;
   ```

2. **只读保护**
   ```c
   /* 访问器宏 */
   #define NVS_CFG_GET(field) (g_nvs_config.field)
   
   /* 编译时保护 */
   extern const nvs_config_t g_nvs_config;
   ```

3. **配置验证结构**
   ```c
   typedef struct {
       const char *name;
       bool (*validate)(const void *value);
       const char *error_msg;
   } nvs_config_validator_t;
   ```

4. **分组访问接口**
   ```c
   typedef struct {
       uint8_t tier;
       float presence_thresh;
       float fall_thresh;
       /* ... */
   } nvs_edge_config_t;
   
   void nvs_config_get_edge(const nvs_config_t *cfg, 
                            nvs_edge_config_t *edge_cfg);
   ```

5. **JSON 序列化支持**
   ```c
   size_t nvs_config_to_json(const nvs_config_t *cfg, 
                             char *buf, size_t buf_len);
   esp_err_t nvs_config_from_json(const char *json, 
                                  nvs_config_t *cfg);
   ```

6. **配置差异检测**
   ```c
   typedef struct {
       const char *field_name;
       char old_value[64];
       char new_value[64];
   } nvs_config_change_t;
   
   int nvs_config_compare(const nvs_config_t *a, 
                          const nvs_config_t *b,
                          nvs_config_change_t *changes, 
                          size_t max_changes);
   ```

### 文档建议

1. **字段详细说明**：为每个字段添加单位、范围、默认值
2. **ADR 映射表**：记录每个字段对应的 ADR 规范
3. **配置示例**：提供典型部署场景的配置示例
4. **迁移指南**：版本升级时的配置迁移说明
