# nvs_config.c 深度研究文档

## 场景与职责

`nvs_config.c` 实现了 ESP32-S3 CSI 节点的运行时配置管理系统，通过 ESP-IDF 的 NVS (Non-Volatile Storage) API 提供持久化配置存储。该模块支持从 NVS 加载配置覆盖编译期 Kconfig 默认值，实现"单固件二进制 + 每设备配置"的部署模式。

**核心定位**: 配置管理器 + NVS 抽象层 + 默认值协调器

## 功能点目的

### 1. 配置分层加载
实现三层配置优先级：
- **第一层**: Kconfig 编译期默认值
- **第二层**: NVS 持久化值（如果存在）
- **第三层**: 运行时动态修改（未来扩展）

### 2. 多 ADR 配置支持
支持多个架构决策记录 (ADR) 相关的配置：
- **ADR-029**: 信道跳频和 TDM 配置
- **ADR-039**: 边缘智能配置
- **ADR-040**: WASM 可编程感知配置
- **ADR-060**: 信道覆盖和 MAC 过滤
- **ADR-066**: 集群桥接配置

### 3. 配置验证
加载时对配置值进行范围验证：
- `hop_count`: [1, NVS_CFG_HOP_MAX]
- `dwell_ms`: >= 10ms
- `edge_tier`: [0, 2]
- `vital_window`: [32, 256]
- `power_duty`: [10, 100]

### 4. 安全配置管理
- WASM 签名公钥加载（32 字节 Ed25519 公钥）
- OTA PSK 存储（通过独立命名空间）
- MAC 地址过滤配置

## 具体技术实现

### 关键流程

```
nvs_config_load(cfg)
├── 设置 Kconfig 默认值
│   ├── WiFi SSID/Password
│   ├── 目标 IP/端口
│   ├── 节点 ID
│   ├── ADR-029: 信道跳频默认值
│   ├── ADR-039: 边缘智能默认值
│   ├── ADR-040: WASM 默认值
│   ├── ADR-060: 信道/MAC 默认值
│   └── ADR-066: 集群桥接默认值
├── 打开 NVS 命名空间 "csi_cfg"
│   └── 失败则使用默认值，记录日志
├── 逐个读取 NVS 键值
│   ├── 字符串类型 (ssid, password, target_ip, seed_url, seed_token, zone_name)
│   ├── 整数类型 (target_port, node_id, hop_count, dwell_ms, edge_tier, ...)
│   ├── 浮点类型 (presence_thresh, fall_thresh) - 存储为定点数
│   ├── Blob 类型 (chan_list, wasm_pubkey, filter_mac)
│   └── 记录每个覆盖的日志
└── 验证 tdm_slot_index < tdm_node_count
```

### 数据结构

**配置结构体** (`nvs_config_t`):
```c
typedef struct {
    // 基础配置
    char     wifi_ssid[NVS_CFG_SSID_MAX];      // 33 字节
    char     wifi_password[NVS_CFG_PASS_MAX];  // 65 字节
    char     target_ip[NVS_CFG_IP_MAX];        // 16 字节
    uint16_t target_port;
    uint8_t  node_id;

    // ADR-029: 信道跳频和 TDM
    uint8_t  channel_hop_count;                // 跳频信道数
    uint8_t  channel_list[NVS_CFG_HOP_MAX];    // 6 信道列表
    uint32_t dwell_ms;                         // 停留时间
    uint8_t  tdm_slot_index;                   // TDM 时隙索引
    uint8_t  tdm_node_count;                   // TDM 节点总数

    // ADR-039: 边缘智能
    uint8_t  edge_tier;                        // 处理层级
    float    presence_thresh;                  // 存在阈值
    float    fall_thresh;                      // 跌倒阈值
    uint16_t vital_window;                     // 生命体征窗口
    uint16_t vital_interval_ms;                // 发送间隔
    uint8_t  top_k_count;                      // Top-K 子载波数
    uint8_t  power_duty;                       // 电源占空比

    // ADR-040: WASM 配置
    uint8_t  wasm_max_modules;                 // 最大模块数
    uint8_t  wasm_verify;                      // 签名验证开关
    uint8_t  wasm_pubkey[32];                  // Ed25519 公钥
    uint8_t  wasm_pubkey_valid;                // 公钥有效标志

    // ADR-060: 信道覆盖和 MAC 过滤
    uint8_t  csi_channel;                      // CSI 信道覆盖
    uint8_t  filter_mac[6];                    // 过滤 MAC 地址
    uint8_t  filter_mac_set;                   // 过滤启用标志

    // ADR-066: 集群桥接
    char     seed_url[64];                     // Seed URL
    char     seed_token[64];                   // Bearer Token
    char     zone_name[16];                    // 区域名称
    uint16_t swarm_heartbeat_sec;              // 心跳间隔
    uint16_t swarm_ingest_sec;                 // 摄取间隔
} nvs_config_t;
```

### NVS 键值映射

| 配置字段 | NVS 键 | 类型 | 范围/格式 |
|----------|--------|------|-----------|
| wifi_ssid | "ssid" | string | 最大 32 字符 |
| wifi_password | "password" | string | 最大 64 字符 |
| target_ip | "target_ip" | string | IP 地址字符串 |
| target_port | "target_port" | u16 | 1-65535 |
| node_id | "node_id" | u8 | 0-255 |
| channel_hop_count | "hop_count" | u8 | 1-6 |
| channel_list | "chan_list" | blob | 6 字节数组 |
| dwell_ms | "dwell_ms" | u32 | >= 10 |
| tdm_slot_index | "tdm_slot" | u8 | 0-255 |
| tdm_node_count | "tdm_nodes" | u8 | >= 1 |
| edge_tier | "edge_tier" | u8 | 0-2 |
| presence_thresh | "pres_thresh" | u16 | 值 × 1000 |
| fall_thresh | "fall_thresh" | u16 | 值 × 1000 |
| vital_window | "vital_win" | u16 | 32-256 |
| vital_interval_ms | "vital_int" | u16 | >= 100 |
| top_k_count | "subk_count" | u8 | 1-32 |
| power_duty | "power_duty" | u8 | 10-100 |
| wasm_max_modules | "wasm_max" | u8 | 1-8 |
| wasm_verify | "wasm_verify" | u8 | 0/1 |
| wasm_pubkey | "wasm_pubkey" | blob | 32 字节 |
| csi_channel | "csi_channel" | u8 | 1-14, 36-177 |
| filter_mac | "filter_mac" | blob | 6 字节 |
| seed_url | "seed_url" | string | URL |
| seed_token | "seed_token" | string | Token |
| zone_name | "zone_name" | string | 区域名 |
| swarm_heartbeat_sec | "swarm_hb" | u16 | 秒数 |
| swarm_ingest_sec | "swarm_ingest" | u16 | 秒数 |

### 浮点存储转换

由于 NVS 不直接支持 float，使用定点数存储：
```c
// 存储: 值 × 1000
uint16_t pres_thresh_val;
if (nvs_get_u16(handle, "pres_thresh", &pres_thresh_val) == ESP_OK) {
    cfg->presence_thresh = (float)pres_thresh_val / 1000.0f;
}

// 示例: 0.5 存储为 500
// 示例: 15.0 存储为 15000
```

### 默认值设置

**ADR-039 边缘智能默认值**:
```c
#ifdef CONFIG_EDGE_TIER
    cfg->edge_tier = (uint8_t)CONFIG_EDGE_TIER;
#else
    cfg->edge_tier = 2;  // 默认完整处理
#endif
cfg->presence_thresh = 0.0f;  // 0 = 自动校准
#ifdef CONFIG_EDGE_FALL_THRESH
    cfg->fall_thresh = (float)CONFIG_EDGE_FALL_THRESH / 1000.0f;
#else
    cfg->fall_thresh = 15.0f;  // 默认 15.0 (issue #263)
#endif
cfg->vital_window = 256;
cfg->vital_interval_ms = 1000;  // 1 秒
cfg->top_k_count = 8;
cfg->power_duty = 100;  // 100% 占空比
```

## 关键代码路径与文件引用

### 头文件依赖
```c
#include "nvs_config.h"      // 自身头文件
#include "esp_log.h"         // 日志
#include "nvs_flash.h"       // NVS 初始化
#include "nvs.h"             // NVS API
#include "sdkconfig.h"       // Kconfig 默认值
```

### 调用关系

**被调用方** (导出 API):
- `nvs_config_load()` - `main.c:138` 系统启动调用

**调用方** (依赖全局配置):
- `main.c` - 所有子系统初始化
- `edge_processing.c` - `extern nvs_config_t g_nvs_config`
- `mock_csi.c` - MAC 过滤场景
- `wasm_upload.c` - WASM 公钥验证

### 全局变量

```c
// main.c 中定义
nvs_config_t g_nvs_config;

// 被以下模块引用:
// - edge_processing.c
// - mock_csi.c
// - wasm_upload.c
```

## 依赖与外部交互

### ESP-IDF 依赖
- `nvs_flash.h` - `nvs_flash_init()`
- `nvs.h` - `nvs_open()`, `nvs_get_*()`, `nvs_close()`
- `esp_log.h` - `ESP_LOGI()`, `ESP_LOGW()`

### 配置依赖
- `sdkconfig.h` - Kconfig 生成的默认值

### NVS 命名空间
- **"csi_cfg"**: 主配置命名空间
- **"security"**: OTA PSK 存储（在 `ota_update.c` 中）

### 配置工具交互
- `provision.py` 脚本用于写入 NVS 配置
- 支持命令行配置设备 SSID、密码、目标地址等

## 风险、边界与改进建议

### 已知风险

1. **字符串截断**
   - 风险: NVS 字符串可能超过缓冲区大小
   - 缓解: 使用 `strncpy()` 并确保 null 终止
   - 代码:
     ```c
     strncpy(cfg->wifi_ssid, buf, NVS_CFG_SSID_MAX - 1);
     cfg->wifi_ssid[NVS_CFG_SSID_MAX - 1] = '\0';
     ```

2. **浮点精度损失**
   - 风险: 定点数存储损失小数点后 3 位以上精度
   - 影响: 阈值配置精度受限

3. **NVS 磨损均衡**
   - 风险: 频繁写入同一键值可能加速 Flash 磨损
   - 现状: 配置主要为读取操作，风险较低

4. **并发访问**
   - 风险: `g_nvs_config` 全局变量无锁保护
   - 现状: 配置主要在启动时读取，运行时只读

### 边界条件

| 检查项 | 条件 | 处理 |
|--------|------|------|
| cfg 为 NULL | 提前返回 | 记录错误日志 |
| hop_count 越界 | 忽略 NVS 值 | 使用默认值 |
| dwell_ms 过小 | 忽略 NVS 值 | 记录警告 |
| tdm_nodes 无效 | 忽略 NVS 值 | 记录警告 |
| vital_window 越界 | 忽略 NVS 值 | 使用默认值 |
| tdm_slot >= tdm_nodes | 重置为 0 | 记录警告 |

### 改进建议

1. **配置版本控制**
   ```c
   #define NVS_CONFIG_VERSION 1
   // 存储版本号，支持配置迁移
   ```

2. **结构化存储**
   ```c
   // 使用单一 blob 存储整个结构体
   nvs_set_blob(handle, "config_v1", cfg, sizeof(nvs_config_t));
   ```

3. **配置校验和**
   ```c
   uint32_t calc_checksum(const nvs_config_t *cfg);
   // 检测配置损坏或篡改
   ```

4. **运行时修改接口**
   ```c
   esp_err_t nvs_config_set_string(const char *key, const char *value);
   esp_err_t nvs_config_set_u8(const char *key, uint8_t value);
   esp_err_t nvs_config_commit(void);  // 批量写入
   ```

5. **配置导入导出**
   ```c
   esp_err_t nvs_config_export_json(char *buf, size_t buf_size);
   esp_err_t nvs_config_import_json(const char *json);
   ```

6. **敏感信息加密**
   ```c
   // 使用设备唯一密钥加密 WiFi 密码
   esp_err_t nvs_config_set_password_encrypted(const uint8_t *enc_pass, size_t len);
   ```

7. **配置热重载**
   ```c
   esp_err_t nvs_config_reload(void);
   // 不重启应用新配置（部分支持）
   ```
