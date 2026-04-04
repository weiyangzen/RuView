# nvs_config.h 深度研究文档

## 1. 场景与职责

`nvs_config.h` 是 ESP32-S3 CSI Node 运行时配置系统的核心头文件，定义了统一的配置结构 `nvs_config_t`。该结构承载了从基础 WiFi 连接到高级边缘计算、WASM 运行时、集群协调的全量配置参数。

### 设计目标
1. **单一真相源**：所有模块通过统一的结构访问配置
2. **ADR 对齐**：每个字段对应明确的架构决策记录
3. **内存效率**：紧凑布局，适合嵌入式环境
4. **可扩展性**：预留字段和版本控制支持未来扩展

## 2. 功能点目的

### 2.1 基础连接配置
```c
char wifi_ssid[NVS_CFG_SSID_MAX];       // WiFi SSID (max 32+1)
char wifi_password[NVS_CFG_PASS_MAX];   // WiFi 密码 (max 64+1)
char target_ip[NVS_CFG_IP_MAX];         // UDP 目标 IP (max 15+1)
uint16_t target_port;                   // UDP 目标端口
uint8_t  node_id;                       // 节点标识符 (1-255)
```

### 2.2 信道跳频配置（ADR-029）
```c
uint8_t  channel_hop_count;                    // 跳频信道数 (1=单信道)
uint8_t  channel_list[NVS_CFG_HOP_MAX];        // 信道列表 (max 6)
uint32_t dwell_ms;                             // 每信道停留时间 (ms)
uint8_t  tdm_slot_index;                       // TDM 时隙索引
uint8_t  tdm_node_count;                       // TDM 节点总数
```

**TDM 设计**：多节点时分复用，避免 CSI 采集冲突

### 2.3 边缘智能配置（ADR-039）
```c
uint8_t  edge_tier;            // 处理层级 (0=原始, 1=基础, 2=完整)
float    presence_thresh;      // 存在检测阈值 (0=自动校准)
float    fall_thresh;          // 跌倒检测阈值 (rad/s²)
uint16_t vital_window;         // 相位历史窗口 (32-256)
uint16_t vital_interval_ms;    // 生命体征包间隔 (ms)
uint8_t  top_k_count;          // Top-K 子载波数 (1-32)
uint8_t  power_duty;           // 电源占空比 (10-100%)
```

### 2.4 WASM 可编程感知配置（ADR-040）
```c
uint8_t wasm_max_modules;      // 最大并发 WASM 模块数 (1-8)
uint8_t wasm_verify;           // 是否验证 Ed25519 签名
uint8_t wasm_pubkey[32];       // Ed25519 公钥
uint8_t wasm_pubkey_valid;     // 公钥是否有效加载
```

### 2.5 信道覆盖与过滤（ADR-060）
```c
uint8_t csi_channel;           // CSI 信道覆盖 (0=自动检测)
uint8_t filter_mac[6];         // MAC 地址过滤
uint8_t filter_mac_set;        // 过滤是否启用
```

### 2.6 集群桥接配置（ADR-066）
```c
char     seed_url[64];         // Cognitum Seed URL
char     seed_token[64];       // Seed Bearer Token
char     zone_name[16];        // 区域名称
uint16_t swarm_heartbeat_sec;  // 心跳间隔 (秒)
uint16_t swarm_ingest_sec;     // 数据上报间隔 (秒)
```

## 3. 具体技术实现

### 3.1 常量定义
```c
#define NVS_CFG_SSID_MAX     33   // 32 字符 + 终止符
#define NVS_CFG_PASS_MAX     65   // 64 字符 + 终止符
#define NVS_CFG_IP_MAX       16   // 15 字符 (xxx.xxx.xxx.xxx) + 终止符
#define NVS_CFG_HOP_MAX      6    // 最大跳频信道数
```

### 3.2 内存布局分析

```
nvs_config_t (预计 400-450 字节)
├─ wifi_ssid[33]           (33 bytes)
├─ wifi_password[65]       (65 bytes)
├─ target_ip[16]           (16 bytes)
├─ target_port             (2 bytes)
├─ node_id                 (1 byte)
├─ padding                 (1 byte)
├─ channel_hop_count       (1 byte)
├─ channel_list[6]         (6 bytes)
├─ dwell_ms                (4 bytes)
├─ tdm_slot_index          (1 byte)
├─ tdm_node_count          (1 byte)
├─ padding                 (2 bytes)
├─ edge_tier               (1 byte)
├─ padding                 (3 bytes)
├─ presence_thresh         (4 bytes, float)
├─ fall_thresh             (4 bytes, float)
├─ vital_window            (2 bytes)
├─ vital_interval_ms       (2 bytes)
├─ top_k_count             (1 byte)
├─ power_duty              (1 byte)
├─ padding                 (2 bytes)
├─ wasm_max_modules        (1 byte)
├─ wasm_verify             (1 byte)
├─ wasm_pubkey[32]         (32 bytes)
├─ wasm_pubkey_valid       (1 byte)
├─ padding                 (3 bytes)
├─ csi_channel             (1 byte)
├─ filter_mac[6]           (6 bytes)
├─ filter_mac_set          (1 byte)
├─ padding                 (1 byte)
├─ seed_url[64]            (64 bytes)
├─ seed_token[64]          (64 bytes)
├─ zone_name[16]           (16 bytes)
├─ swarm_heartbeat_sec     (2 bytes)
└─ swarm_ingest_sec        (2 bytes)
```

### 3.3 API 设计

```c
void nvs_config_load(nvs_config_t *cfg);
```
- **前置条件**：`nvs_flash_init()` 已调用
- **后置条件**：`cfg` 包含合并后的配置（Kconfig 默认值 + NVS 覆盖）
- **线程安全**：非线程安全，仅在启动时调用

## 4. 关键代码路径与文件引用

### 4.1 引用关系

```
nvs_config.h
    ↑
    ├── nvs_config.c       # 实现文件
    ├── main.c             # 全局实例 g_nvs_config
    ├── csi_collector.c    # 信道跳频配置
    ├── edge_processing.c  # 边缘处理参数
    ├── wasm_runtime.c     # WASM 配置
    ├── wasm_upload.c      # 签名验证公钥
    ├── ota_update.c       # （未来扩展）
    ├── swarm_bridge.c     # 集群配置
    └── mock_csi.c         # MAC 过滤测试
```

### 4.2 全局实例

```c
// main.c:45
nvs_config_t g_nvs_config;

// 外部声明供其他模块访问（如 wasm_upload.c 访问 pubkey）
extern nvs_config_t g_nvs_config;
```

### 4.3 配置使用模式

```c
// 模式 1：直接访问（简单读取）
if (g_nvs_config.wasm_verify && g_nvs_config.wasm_pubkey_valid) {
    // 执行签名验证
}

// 模式 2：拷贝到局部变量（避免并发修改）
uint8_t node_id = g_nvs_config.node_id;

// 模式 3：条件编译（Kconfig 默认值）
#ifdef CONFIG_CSI_WIFI_SSID
    strncpy(cfg->wifi_ssid, CONFIG_CSI_WIFI_SSID, ...);
#endif
```

## 5. 依赖与外部交互

### 5.1 标准库依赖

```c
#include <stdint.h>   // 固定宽度整数
```

### 5.2 ESP-IDF 依赖

```c
// 无直接 ESP-IDF 头文件依赖
// 保持轻量，便于测试和移植
```

### 5.3 跨模块数据流

```
┌─────────────────────────────────────────────────────────────┐
│                    nvs_config_t (g_nvs_config)              │
├─────────────────────────────────────────────────────────────┤
│  WiFi 配置 ───────→ main.c (wifi_init_sta)                  │
│  信道跳频 ───────→ csi_collector.c (跳频表设置)              │
│  边缘处理 ───────→ edge_processing.c (DSP 参数)              │
│  WASM 配置 ──────→ wasm_runtime.c / wasm_upload.c           │
│  集群配置 ───────→ swarm_bridge.c (Seed 连接)                │
│  MAC 过滤 ───────→ mock_csi.c (测试场景)                     │
└─────────────────────────────────────────────────────────────┘
```

## 6. 风险、边界与改进建议

### 6.1 结构体版本控制风险

| 风险 | 描述 | 影响 |
|------|------|------|
| 字段偏移变化 | 添加/删除字段导致二进制不兼容 | 固件升级后 NVS 数据错乱 |
| 对齐变化 | 编译器对齐策略改变 | 结构体大小变化 |
| 尾部长度 | 新增字段在末尾，旧固件忽略 | 部分可接受 |

### 6.2 边界条件

- **最大字符串长度**：SSID 32、密码 64、IP 15
- **最大 URL 长度**：64（可能不足以容纳完整 HTTPS URL）
- **Token 长度**：64（Bearer token 通常足够）
- **信道列表**：6（覆盖 2.4GHz 和 5GHz 典型信道）

### 6.3 改进建议

1. **结构体版本控制**：
   ```c
   typedef struct {
       uint8_t version;  // NVS_CONFIG_STRUCT_VERSION = 1
       
       // 现有字段...
       
       // 版本 2 新增字段
       uint8_t reserved[16];  // 预留扩展
   } nvs_config_t;
   ```

2. **配置校验和**：
   ```c
   typedef struct {
       // ... 配置字段
       uint32_t crc32;  // 结构体校验和
   } nvs_config_t;
   ```

3. **动态字符串**：
   ```c
   // 当前：固定大小数组
   // 建议：对变长数据使用指针 + 长度
   typedef struct {
       char *wifi_ssid;
       size_t ssid_len;
       // 需要配套内存管理
   } nvs_config_dynamic_t;
   ```

4. **配置命名空间**：
   ```c
   // 建议：按功能分组
   typedef struct {
       wifi_config_t wifi;
       edge_config_t edge;
       wasm_config_t wasm;
       swarm_config_t swarm;
   } nvs_config_v2_t;
   ```

5. **常量优化**：
   ```c
   // 建议：使用更紧凑的字符串长度
   #define NVS_CFG_SSID_MAX  33  // 当前
   #define NVS_CFG_URL_MAX   64  // 可能不足，建议 128
   #define NVS_CFG_TOKEN_MAX 64  // JWT 可能更长，建议 256
   ```

6. **安全增强**：
   ```c
   // 建议：敏感字段标记
   typedef struct {
       char wifi_password[NVS_CFG_PASS_MAX];
       uint8_t password_encrypted;  // 标记是否加密存储
   } nvs_config_security_t;
   ```

### 6.4 文档化建议

- 每个字段添加详细注释，包括单位、范围、默认值
- 添加配置示例代码
- 提供配置迁移指南（版本升级时）
