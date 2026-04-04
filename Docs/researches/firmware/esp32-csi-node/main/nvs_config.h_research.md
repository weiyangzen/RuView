# nvs_config.h 深度研究文档

## 场景与职责

`nvs_config.h` 是 ESP32-S3 CSI 节点运行时配置系统的公共接口头文件，定义了配置结构体、缓冲区大小常量和加载函数声明。该头文件作为配置子系统与应用程序其他模块之间的契约，支持从 NVS 加载配置覆盖 Kconfig 编译期默认值。

**核心定位**: 配置接口契约 + 数据结构定义 + 缓冲区大小规范

## 功能点目的

### 1. 缓冲区大小规范
定义字符串字段的最大长度，确保内存安全和协议兼容性：
- `NVS_CFG_SSID_MAX`: 33 字节（32 字符 SSID + null）
- `NVS_CFG_PASS_MAX`: 65 字节（64 字符密码 + null）
- `NVS_CFG_IP_MAX`: 16 字节（IPv4 字符串 + null）
- `NVS_CFG_HOP_MAX`: 6 信道（匹配 CSI_HOP_CHANNELS_MAX）

### 2. 配置结构体定义
定义 `nvs_config_t` 结构体，整合所有可配置参数：
- 基础网络配置（WiFi、目标地址）
- ADR-029 信道跳频和 TDM 配置
- ADR-039 边缘智能配置
- ADR-040 WASM 可编程感知配置
- ADR-060 信道覆盖和 MAC 过滤配置
- ADR-066 集群桥接配置

### 3. API 接口声明
提供单一入口函数：
- `nvs_config_load()`: 从 NVS 加载配置，失败时使用默认值

## 具体技术实现

### 常量定义

**字符串缓冲区大小**:
```c
#define NVS_CFG_SSID_MAX     33   // WiFi SSID: 32 字符 + null
#define NVS_CFG_PASS_MAX     65   // WiFi 密码: 64 字符 + null
#define NVS_CFG_IP_MAX       16   // IP 地址: xxx.xxx.xxx.xxx + null
```

**信道跳频限制**:
```c
#define NVS_CFG_HOP_MAX      6    // 最大跳频信道数
// 必须与 CSI_HOP_CHANNELS_MAX 保持一致
```

### 配置结构体

```c
typedef struct {
    // ===== 基础网络配置 =====
    char     wifi_ssid[NVS_CFG_SSID_MAX];      // WiFi SSID
    char     wifi_password[NVS_CFG_PASS_MAX];  // WiFi 密码
    char     target_ip[NVS_CFG_IP_MAX];        // 聚合器 IP
    uint16_t target_port;                      // 聚合器端口
    uint8_t  node_id;                          // 节点标识符

    // ===== ADR-029: 信道跳频和 TDM =====
    uint8_t  channel_hop_count;                // 跳频信道数 (1 = 不跳频)
    uint8_t  channel_list[NVS_CFG_HOP_MAX];    // 信道列表
    uint32_t dwell_ms;                         // 每信道停留时间
    uint8_t  tdm_slot_index;                   // TDM 时隙索引 (0 起始)
    uint8_t  tdm_node_count;                   // TDM 节点总数

    // ===== ADR-039: 边缘智能 =====
    uint8_t  edge_tier;                        // 处理层级 (0=原始, 1=基础, 2=完整)
    float    presence_thresh;                  // 存在检测阈值 (0 = 自动校准)
    float    fall_thresh;                      // 跌倒检测阈值 (rad/s^2)
    uint16_t vital_window;                     // 相位历史窗口大小
    uint16_t vital_interval_ms;               // 生命体征包发送间隔
    uint8_t  top_k_count;                     // 跟踪的 Top-K 子载波数
    uint8_t  power_duty;                      // 电源占空比 (10-100%)

    // ===== ADR-040: WASM 可编程感知 =====
    uint8_t  wasm_max_modules;                // 最大并发 WASM 模块数 (1-8)
    uint8_t  wasm_verify;                     // 是否验证 Ed25519 签名
    uint8_t  wasm_pubkey[32];                 // Ed25519 公钥
    uint8_t  wasm_pubkey_valid;               // 公钥已加载标志

    // ===== ADR-060: 信道覆盖和 MAC 过滤 =====
    uint8_t  csi_channel;                     // CSI 信道覆盖 (0 = 自动检测)
    uint8_t  filter_mac[6];                   // 过滤的 MAC 地址
    uint8_t  filter_mac_set;                  // MAC 过滤启用标志

    // ===== ADR-066: 集群桥接 =====
    char     seed_url[64];                    // Cognitum Seed URL
    char     seed_token[64];                  // Seed Bearer Token
    char     zone_name[16];                   // 区域名称
    uint16_t swarm_heartbeat_sec;             // 心跳间隔 (秒)
    uint16_t swarm_ingest_sec;                // 数据摄取间隔 (秒)
} nvs_config_t;
```

### API 接口

**配置加载函数**:
```c
void nvs_config_load(nvs_config_t *cfg);
```
- 参数: `cfg` - 输出配置结构体指针
- 前置条件: `nvs_flash_init()` 已调用
- 行为: 
  1. 填充 Kconfig 默认值
  2. 尝试从 NVS "csi_cfg" 命名空间读取覆盖值
  3. 验证配置一致性

### 头文件保护
```c
#ifndef NVS_CONFIG_H
#define NVS_CONFIG_H

// ... 内容 ...

#endif /* NVS_CONFIG_H */
```

## 关键代码路径与文件引用

### 包含的头文件
```c
#include <stdint.h>   // 固定宽度整数类型
```

### 被包含关系

**直接包含此头文件的源文件**:
- `nvs_config.c` - 实现文件
- `main.c` - 声明 `g_nvs_config` 并调用 `nvs_config_load()`

**通过其他头文件间接包含**:
- `edge_processing.c` - 通过 `extern nvs_config_t g_nvs_config` 引用
- `mock_csi.c` - 引用全局配置
- `wasm_upload.c` - 引用 WASM 公钥配置

### 使用场景

| 字段 | 使用位置 | 用途 |
|------|----------|------|
| `wifi_ssid/password` | `main.c:101-102` | WiFi 连接配置 |
| `target_ip/port` | `main.c:153` | UDP 发送器初始化 |
| `node_id` | `main.c:140` | 节点标识日志 |
| `channel_hop_count` | `main.c:172` | 信道跳频启用判断 |
| `channel_list/dwell_ms` | `main.c:176-179` | 跳频表配置 |
| `edge_tier` | `main.c:185` | 边缘处理层级 |
| `presence_thresh` | `main.c:186` | 存在检测阈值 |
| `fall_thresh` | `main.c:187` | 跌倒检测阈值 |
| `seed_url` | `main.c:258` | 集群桥接启用判断 |
| `power_duty` | `main.c:279` | 电源管理初始化 |

## 依赖与外部交互

### 标准库依赖
- `<stdint.h>` - `uint8_t`, `uint16_t`, `uint32_t`, `float` 等

### 无 ESP-IDF 依赖
作为纯数据结构头文件，不直接依赖 ESP-IDF API。

### 无项目内依赖
作为基础配置头文件，不依赖项目内其他模块。

### 外部工具交互
- `provision.py` 配置脚本需要与此头文件保持键名一致
- 测试固件 `fuzz_nvs_config.c` 测试配置解析

## 风险、边界与改进建议

### 已知风险

1. **结构体大小**
   - 当前大小约 400+ 字节，在栈上分配需注意
   - 建议: `main.c` 中作为全局静态变量分配

2. **字符串缓冲区对齐**
   - 结构体包含混合类型，可能有填充字节
   - 影响: 不影响功能，但增加内存占用

3. **浮点可移植性**
   - `float` 字段的二进制表示依赖于编译器
   - 影响: NVS 不存储 float，使用定点数转换，无此问题

4. **版本兼容性**
   - 结构体修改后，旧 NVS 数据可能不匹配
   - 现状: 无版本字段，添加新字段需向后兼容

### 边界条件

| 字段 | 有效范围 | 默认值 |
|------|----------|--------|
| channel_hop_count | 1-6 | 1 (单信道) |
| edge_tier | 0-2 | 2 (完整) |
| vital_window | 32-256 | 256 |
| vital_interval_ms | >=100 | 1000 |
| top_k_count | 1-32 | 8 |
| power_duty | 10-100 | 100 |
| wasm_max_modules | 1-8 | 4 |
| csi_channel | 0,1-14,36-177 | 0 (自动) |
| swarm_heartbeat_sec | >=1 | 30 |
| swarm_ingest_sec | >=1 | 5 |

### 改进建议

1. **配置版本字段**
   ```c
   typedef struct {
       uint16_t config_version;  // 配置结构体版本
       // ... 现有字段
   } nvs_config_t;
   #define NVS_CONFIG_VERSION 1
   ```

2. **位域优化**
   ```c
   typedef struct {
       uint32_t edge_tier : 2;        // 0-3
       uint32_t wasm_verify : 1;      // 0-1
       uint32_t filter_mac_set : 1;   // 0-1
       uint32_t reserved : 28;
   } nvs_config_flags_t;
   ```

3. **分组结构**
   ```c
   typedef struct {
       char ssid[NVS_CFG_SSID_MAX];
       char password[NVS_CFG_PASS_MAX];
   } nvs_wifi_config_t;
   
   typedef struct {
       uint8_t tier;
       float presence_thresh;
       // ...
   } nvs_edge_config_t;
   
   typedef struct {
       nvs_wifi_config_t wifi;
       nvs_edge_config_t edge;
       // ...
   } nvs_config_t;
   ```

4. **常量约束宏**
   ```c
   #define NVS_EDGE_TIER_MIN 0
   #define NVS_EDGE_TIER_MAX 2
   #define NVS_POWER_DUTY_MIN 10
   #define NVS_POWER_DUTY_MAX 100
   ```

5. **文档注释增强**
   ```c
   /**
    * @brief 跌倒检测阈值 (rad/s^2)
    * @note 0 表示使用自动校准
    * @range [0.0, 100.0]
    * @default 15.0
    */
   float fall_thresh;
   ```

6. **配置模板**
   ```c
   // 提供预设配置模板
   extern const nvs_config_t NVS_CONFIG_DEFAULT_HOME;
   extern const nvs_config_t NVS_CONFIG_DEFAULT_OFFICE;
   extern const nvs_config_t NVS_CONFIG_DEFAULT_LOW_POWER;
   ```
