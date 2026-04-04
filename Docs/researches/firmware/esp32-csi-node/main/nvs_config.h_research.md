# nvs_config.h 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/nvs_config.h`
- **大小**: 3,587 bytes
- **功能**: 运行时配置结构定义和常量

---

## 一、场景与职责

### 1.1 定位
`nvs_config.h` 定义 ESP32-S3 CSI 节点的运行时配置数据结构和常量，是配置子系统的核心头文件。它实现了"单固件二进制，多设备配置"的设计目标。

### 1.2 核心职责
1. **数据结构定义**: `nvs_config_t` 统一配置结构
2. **常量定义**: 字符串长度限制、数组大小等
3. **API 声明**: 配置加载函数
4. **ADR 整合**: 集中管理多 ADR 配置项

### 1.3 设计哲学
- **编译时默认**: Kconfig 提供合理的出厂默认值
- **运行时覆盖**: NVS 允许设备特定配置
- **向后兼容**: 新增配置项有安全默认值
- **内存效率**: 紧凑的结构体布局

---

## 二、功能点目的

### 2.1 字符串长度常量
```c
#define NVS_CFG_SSID_MAX     33   // WiFi SSID: 32 + null
#define NVS_CFG_PASS_MAX     65   // WiFi 密码: 64 + null
#define NVS_CFG_IP_MAX       16   // IP 地址: xxx.xxx.xxx.xxx + null
```

**设计依据**:
- SSID: 802.11 标准最大 32 字节
- 密码: WPA2-PSK 最大 63 字符 + null
- IP: IPv4 点分十进制最大 15 字符 + null

### 2.2 跳频最大信道数
```c
#define NVS_CFG_HOP_MAX      6    // 匹配 CSI_HOP_CHANNELS_MAX
```

**约束**: 必须与 `csi_collector.h` 中的 `CSI_HOP_CHANNELS_MAX` 保持一致。

### 2.3 配置结构 (`nvs_config_t`)

#### 基础网络配置
```c
char     wifi_ssid[NVS_CFG_SSID_MAX];
char     wifi_password[NVS_CFG_PASS_MAX];
char     target_ip[NVS_CFG_IP_MAX];
uint16_t target_port;
uint8_t  node_id;
```

#### ADR-029: 信道跳频与 TDM
```c
uint8_t  channel_hop_count;               // 跳频数量 (1 = 不跳频)
uint8_t  channel_list[NVS_CFG_HOP_MAX];   // 信道列表
uint32_t dwell_ms;                        // 每信道停留时间
uint8_t  tdm_slot_index;                  // TDM 槽位 (0-based)
uint8_t  tdm_node_count;                  // TDM 总节点数
```

#### ADR-039: 边缘智能
```c
uint8_t  edge_tier;           // 0=原始, 1=基础, 2=完整
float    presence_thresh;     // 存在检测阈值 (0 = 自动校准)
float    fall_thresh;         // 跌倒检测阈值 (rad/s^2)
uint16_t vital_window;        // 生命体征窗口大小
uint16_t vital_interval_ms;   // 生命体征发送间隔
uint8_t  top_k_count;         // Top-K 子载波数
uint8_t  power_duty;          // 电源占空比 (10-100%)
```

#### ADR-040: WASM 可编程感知
```c
uint8_t  wasm_max_modules;    // 最大并发 WASM 模块数 (1-8)
uint8_t  wasm_verify;         // 是否验证签名 (0/1)
uint8_t  wasm_pubkey[32];     // Ed25519 公钥
uint8_t  wasm_pubkey_valid;   // 公钥是否有效 (1 = 已加载)
```

#### ADR-060: CSI 信道与 MAC 过滤
```c
uint8_t  csi_channel;         // CSI 信道覆盖 (0 = 自动检测)
uint8_t  filter_mac[6];       // 过滤 MAC 地址
uint8_t  filter_mac_set;      // 过滤器是否设置 (1 = 已设置)
```

#### ADR-066: Swarm 桥接
```c
char     seed_url[64];        // Cognitum Seed URL
char     seed_token[64];      // Bearer Token
char     zone_name[16];       // 区域名称
uint16_t swarm_heartbeat_sec; // 心跳间隔 (秒)
uint16_t swarm_ingest_sec;    // 向量摄取间隔 (秒)
```

### 2.4 内存布局分析
```
Offset  Size  Field
0       33    wifi_ssid
33      65    wifi_password
98      16    target_ip
114     2     target_port
116     1     node_id
117     1     channel_hop_count
118     6     channel_list
124     4     dwell_ms
128     1     tdm_slot_index
129     1     tdm_node_count
130     1     edge_tier
131     3     (padding)
134     4     presence_thresh (float)
138     4     fall_thresh (float)
142     2     vital_window
144     2     vital_interval_ms
146     1     top_k_count
147     1     power_duty
148     1     wasm_max_modules
149     1     wasm_verify
150     32    wasm_pubkey
182     1     wasm_pubkey_valid
183     1     csi_channel
184     6     filter_mac
190     1     filter_mac_set
191     1     (padding)
192     64    seed_url
256     64    seed_token
320     16    zone_name
336     2     swarm_heartbeat_sec
338     2     swarm_ingest_sec
Total: 340 bytes
```

---

## 三、具体技术实现

### 3.1 头文件保护
```c
#ifndef NVS_CONFIG_H
#define NVS_CONFIG_H
...
#endif /* NVS_CONFIG_H */
```

### 3.2 依赖头文件
```c
#include <stdint.h>  // 固定宽度整数类型
```

### 3.3 API 声明
```c
void nvs_config_load(nvs_config_t *cfg);
```

**前置条件**: 必须先调用 `nvs_flash_init()`

---

## 四、关键代码路径与文件引用

### 4.1 文件依赖
```
nvs_config.h
└── <stdint.h>
```

### 4.2 被引用关系
```
nvs_config.h ←──┬── nvs_config.c      // 实现
                ├── main.c            // 全局实例
                ├── mock_csi.c        // MAC 过滤测试
                └── (其他使用配置的模块)
```

### 4.3 与 csi_collector.h 的关系
```c
// csi_collector.h
#define CSI_HOP_CHANNELS_MAX 6

// nvs_config.h
#define NVS_CFG_HOP_MAX 6  // 必须保持一致
```

---

## 五、依赖与外部交互

### 5.1 编译时依赖
| 头文件 | 用途 |
|--------|------|
| `<stdint.h>` | 固定宽度整数类型 |

### 5.2 运行时依赖
| 模块 | 交互方式 |
|------|----------|
| `nvs_config.c` | 实现加载逻辑 |
| `main.c` | 定义全局实例 `g_nvs_config` |
| Kconfig | 提供默认值宏 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### R1: 结构体大小增长
**问题**: 随着 ADR 增加，结构体不断膨胀  
**当前大小**: 340 字节  
**建议**: 考虑将不常用配置分离到独立结构

#### R2: 浮点成员
**问题**: `presence_thresh` 和 `fall_thresh` 是 float  
**影响**: NVS 存储时需要缩放转换  
**现状**: 在 `nvs_config.c` 中处理

#### R3: 字符串缓冲区
**问题**: URL 和 Token 限制 64 字符可能不够  
**建议**: 评估是否需要增加到 128 或 256

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| 空字符串 | 有效，表示未配置 |
| 零值 | 通常表示"自动"或"默认" |
| 数组越界 | 由 `nvs_config.c` 范围检查保护 |

### 6.3 改进建议

#### I1: 配置版本字段
```c
typedef struct {
    uint16_t config_version;  // 当前为 1
    // ... 现有字段
} nvs_config_t;
```

#### I2: 分组结构
```c
typedef struct {
    // 基础配置 ( always present )
} nvs_config_base_t;

typedef struct {
    // 可选功能配置
} nvs_config_optional_t;
```

#### I3: 动态字符串
```c
// 对于大字符串使用指针 + 长度
struct {
    const char *data;
    uint16_t len;
} dynamic_string_t;
```

#### I4: 配置校验和
```c
uint32_t config_checksum;  // 运行时计算验证完整性
```

---

## 七、ADR 配置映射

| ADR | 配置字段 | 大小 (bytes) |
|-----|----------|--------------|
| 基础 | wifi_ssid, wifi_password, target_ip, target_port, node_id | 117 |
| ADR-029 | channel_hop_count, channel_list, dwell_ms, tdm_slot_index, tdm_node_count | 12 |
| ADR-039 | edge_tier, presence_thresh, fall_thresh, vital_window, vital_interval_ms, top_k_count, power_duty | 16 |
| ADR-040 | wasm_max_modules, wasm_verify, wasm_pubkey, wasm_pubkey_valid | 35 |
| ADR-060 | csi_channel, filter_mac, filter_mac_set | 8 |
| ADR-066 | seed_url, seed_token, zone_name, swarm_heartbeat_sec, swarm_ingest_sec | 148 |
| **总计** | | **~340** |
