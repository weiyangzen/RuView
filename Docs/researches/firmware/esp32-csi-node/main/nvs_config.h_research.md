# nvs_config.h 研究文档

## 场景与职责

`nvs_config.h` 是 ESP32-S3 CSI Node 运行时配置系统的公共接口头文件，定义了：

- **长度常量**: 字符串字段的最大长度（SSID、密码、IP 等）
- **配置结构体**: `nvs_config_t` 聚合所有运行时配置
- **多 ADR 配置**: 整合信道跳频(ADR-029)、边缘处理(ADR-039)、WASM(ADR-040)、MAC过滤(ADR-060)、集群桥接(ADR-066)的配置字段
- **公共 API**: 配置加载函数声明

该头文件是配置系统与其他模块之间的契约，支持编译时默认值与运行时 NVS 覆盖的混合策略。

## 功能点目的

### 1. 长度常量定义
```c
#define NVS_CFG_SSID_MAX     33   // WiFi SSID (32字符 + null)
#define NVS_CFG_PASS_MAX     65   // WiFi 密码 (64字符 + null)
#define NVS_CFG_IP_MAX       16   // IP地址 "xxx.xxx.xxx.xxx\0"
#define NVS_CFG_HOP_MAX      6    // 最大跳频信道数
```

### 2. 配置结构体 (`nvs_config_t`)
聚合 5 个 ADR 的配置：

**基础网络** (ADR-018):
- WiFi SSID/密码
- UDP 目标 IP/端口
- 节点 ID

**信道跳频** (ADR-029):
- `channel_hop_count`: 跳频数 (1=单信道)
- `channel_list[6]`: 信道列表
- `dwell_ms`: 驻留时间
- `tdm_slot_index`/`tdm_node_count`: TDM 时隙

**边缘处理** (ADR-039):
- `edge_tier`: 处理层级 (0=原始, 1=基础, 2=完整)
- `presence_thresh`: 存在检测阈值 (0=自动校准)
- `fall_thresh`: 跌倒检测阈值 (rad/s²)
- `vital_window`: 相位历史窗口
- `vital_interval_ms`: 生命体征包间隔
- `top_k_count`: 跟踪的子载波数
- `power_duty`: 电源占空比

**WASM 运行时** (ADR-040):
- `wasm_max_modules`: 最大并发模块数
- `wasm_verify`: 是否验证 Ed25519 签名
- `wasm_pubkey[32]`: 签名公钥
- `wasm_pubkey_valid`: 公钥是否有效

**CSI 过滤** (ADR-060):
- `csi_channel`: 显式信道覆盖 (0=自动)
- `filter_mac[6]`: MAC 地址过滤
- `filter_mac_set`: 过滤器是否启用

**集群桥接** (ADR-066):
- `seed_url[64]`: Cognitum Seed URL
- `seed_token[64]`: Bearer Token
- `zone_name[16]`: 区域名称
- `swarm_heartbeat_sec`: 心跳间隔
- `swarm_ingest_sec`: 向量摄取间隔

### 3. 公共 API
```c
void nvs_config_load(nvs_config_t *cfg);
```
从 NVS 加载配置，以 Kconfig 默认值为基础，NVS 值覆盖。

## 具体技术实现

### 结构体内存布局

```c
typedef struct {
    /* 基础网络 (118 bytes) */
    char     wifi_ssid[33];
    char     wifi_password[65];
    char     target_ip[16];
    uint16_t target_port;
    uint8_t  node_id;
    
    /* ADR-029 (16 bytes) */
    uint8_t  channel_hop_count;
    uint8_t  channel_list[6];
    uint32_t dwell_ms;
    uint8_t  tdm_slot_index;
    uint8_t  tdm_node_count;
    
    /* ADR-039 (16 bytes，考虑对齐) */
    uint8_t  edge_tier;
    float    presence_thresh;    // 4 bytes
    float    fall_thresh;        // 4 bytes
    uint16_t vital_window;
    uint16_t vital_interval_ms;
    uint8_t  top_k_count;
    uint8_t  power_duty;
    
    /* ADR-040 (38 bytes) */
    uint8_t  wasm_max_modules;
    uint8_t  wasm_verify;
    uint8_t  wasm_pubkey[32];
    uint8_t  wasm_pubkey_valid;
    
    /* ADR-060 (8 bytes) */
    uint8_t  csi_channel;
    uint8_t  filter_mac[6];
    uint8_t  filter_mac_set;
    
    /* ADR-066 (148 bytes) */
    char     seed_url[64];
    char     seed_token[64];
    char     zone_name[16];
    uint16_t swarm_heartbeat_sec;
    uint16_t swarm_ingest_sec;
} nvs_config_t;
// 总计约 360 bytes
```

### API 设计

```c
/**
 * 从 NVS 加载配置，以 Kconfig 默认值回退
 *
 * 必须在 nvs_flash_init() 之后调用
 *
 * @param cfg  输出配置结构体
 */
void nvs_config_load(nvs_config_t *cfg);
```

## 关键代码路径与文件引用

### 包含关系

```
nvs_config.h
├── <stdint.h>      // 固定宽度整数
└── (无其他依赖)    // 保持轻量
```

### 被包含关系

```
main.c
├── nvs_config.h      // 主程序加载配置

nvs_config.c
├── nvs_config.h      // 实现声明

其他可能使用者:
├── ota_update.c      // 可能需要访问配置
├── wasm_upload.c     // 可能需要 wasm_pubkey
└── edge_processing.c // 可能需要边缘配置
```

### 使用示例

```c
// main.c 中的典型用法
#include "nvs_config.h"

nvs_config_t g_nvs_config;  // 全局配置

void app_main(void) {
    nvs_flash_init();
    nvs_config_load(&g_nvs_config);
    
    // 使用配置
    ESP_LOGI(TAG, "Node ID: %d", g_nvs_config.node_id);
    ESP_LOGI(TAG, "Target: %s:%d", 
             g_nvs_config.target_ip, 
             g_nvs_config.target_port);
}
```

## 依赖与外部交互

### 标准库依赖

| 头文件 | 用途 |
|--------|------|
| `<stdint.h>` | `uint8_t`, `uint16_t`, `int64_t` 等 |

### 模块交互

| 模块 | 交互方式 |
|------|----------|
| `main.c` | 包含并声明全局变量 |
| `nvs_config.c` | 实现声明的 API |
| 其他模块 | 可能包含以访问配置结构定义 |

## 风险、边界与改进建议

### 已知风险

1. **结构体大小增长**
   - 当前约 360 字节，持续增长可能超出某些场景的栈限制
   - 建议：使用堆分配或 `static` 存储

2. **字段对齐填充**
   - 编译器可能在字段间插入填充字节
   - 影响二进制兼容性和网络传输
   - 建议：使用 `__attribute__((packed))` 或显式排序

3. **字符串长度硬编码**
   - URL/Token 64 字节可能不足以容纳长 URL 或 JWT
   - 建议：评估实际需求，必要时增加

4. **缺少版本字段**
   - 结构体变更时无版本标识
   - 建议：添加 `uint16_t config_version` 字段

### 边界条件

| 场景 | 处理 |
|------|------|
| `cfg == NULL` | 实现中检查并记录错误 |
| NVS 未初始化 | 使用 Kconfig 默认值 |
| 字符串字段溢出 | `nvs_config.c` 中截断处理 |
| 数值越界 | 实现中验证并钳制 |

### 改进建议

1. **添加版本字段**
   ```c
   typedef struct {
       uint16_t version;  // NVS_CONFIG_VERSION
       // ... 其他字段
   } nvs_config_t;
   ```

2. **分组子结构**
   ```c
   typedef struct {
       nvs_net_config_t net;
       nvs_hop_config_t hop;
       nvs_edge_config_t edge;
       // ...
   } nvs_config_t;
   ```

3. **常量外部化**
   ```c
   // 当前：硬编码长度
   // 建议：允许 Kconfig 覆盖
   #ifndef NVS_CFG_URL_MAX
   #define NVS_CFG_URL_MAX 64
   #endif
   ```

4. **添加校验和字段**
   ```c
   uint32_t checksum;  // 结构体校验和
   ```

5. **配置描述宏**
   ```c
   #define NVS_CONFIG_FOREACH_FIELD(M) \
       M(wifi_ssid, string, 33) \
       M(target_port, u16, 1) \
       // ...
   // 用于自动生成序列化代码
   ```
