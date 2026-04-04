# nvs_config.c 研究文档

## 场景与职责

`nvs_config.c` 实现运行时配置管理系统，基于 ESP-IDF 的 NVS (Non-Volatile Storage) 机制。它允许：

- **编译时默认值**: 通过 Kconfig 设置固件默认配置
- **运行时覆盖**: 通过 NVS 键值对覆盖默认值，实现单固件多设备部署
- **多 ADR 支持**: 整合 ADR-029 (信道跳频)、ADR-039 (边缘处理)、ADR-040 (WASM)、ADR-060 (MAC 过滤)、ADR-066 (集群桥接) 的配置
- **安全默认值**: 如 `wasm_verify = 1` 表示默认启用签名验证

## 功能点目的

### 1. 配置分层策略
```
Kconfig 默认值 → NVS 覆盖值 → 运行时生效值
```

这种设计允许：
- 开发阶段：使用 Kconfig 快速迭代
- 生产部署：通过 NVS 预配置或 OTA 更新配置
- 现场调整：通过 HTTP API 或串口修改 NVS

### 2. 支持的配置项

| 类别 | 配置项 | NVS 键 | 数据类型 |
|------|--------|--------|----------|
| **WiFi** | SSID | `ssid` | string |
| | 密码 | `password` | string |
| **网络** | 目标 IP | `target_ip` | string |
| | 目标端口 | `target_port` | u16 |
| | 节点 ID | `node_id` | u8 |
| **信道跳频** | 跳频数 | `hop_count` | u8 |
| (ADR-029) | 信道列表 | `chan_list` | blob |
| | 驻留时间 | `dwell_ms` | u32 |
| | TDM 槽位 | `tdm_slot` | u8 |
| | TDM 节点数 | `tdm_nodes` | u8 |
| **边缘处理** | 处理层级 | `edge_tier` | u8 |
| (ADR-039) | 存在阈值 | `pres_thresh` | u16 (×1000) |
| | 跌倒阈值 | `fall_thresh` | u16 (×1000) |
| | 生命体征窗口 | `vital_win` | u16 |
| | 生命体征间隔 | `vital_int` | u16 |
| | Top-K 计数 | `subk_count` | u8 |
| | 电源占空比 | `power_duty` | u8 |
| **WASM** | 最大模块数 | `wasm_max` | u8 |
| (ADR-040) | 签名验证 | `wasm_verify` | u8 |
| | 公钥 | `wasm_pubkey` | blob (32B) |
| **CSI** | 信道覆盖 | `csi_channel` | u8 |
| (ADR-060) | MAC 过滤 | `filter_mac` | blob (6B) |
| **集群** | Seed URL | `seed_url` | string |
| (ADR-066) | Seed Token | `seed_token` | string |
| | 区域名称 | `zone_name` | string |
| | 心跳间隔 | `swarm_hb` | u16 |
| | 摄取间隔 | `swarm_ingest` | u16 |

### 3. 数值缩放策略
浮点值存储为定点数以节省空间：
- `presence_thresh`: u16 值 / 1000.0
- `fall_thresh`: u16 值 / 1000.0

### 4. 验证与钳制
- `hop_count`: 范围 [1, NVS_CFG_HOP_MAX]
- `dwell_ms`: 最小 10ms
- `tdm_nodes`: 最小 1
- `edge_tier`: 范围 [0, 2]
- `vital_win`: 范围 [32, 256]
- `vital_int`: 最小 100ms
- `power_duty`: 范围 [10, 100]
- `wasm_max`: 范围 [1, 8]
- `csi_channel`: 1-14 或 36-177

## 具体技术实现

### 关键流程

```
nvs_config_load(cfg)
├── 参数检查 (cfg != NULL)
├── 设置 Kconfig 默认值
│   ├── WiFi SSID/Password
│   ├── 目标 IP/Port
│   ├── 节点 ID
│   ├── ADR-029: 跳频默认 (hop_count=1)
│   ├── ADR-039: 边缘处理默认
│   ├── ADR-040: WASM 默认 (verify=1)
│   ├── ADR-060: CSI 信道/MAC 过滤默认
│   └── ADR-066: 集群桥接默认
├── 打开 NVS 命名空间 "csi_cfg"
│   └── 失败 → 使用默认值，记录日志
└── 逐个读取 NVS 键值
    ├── 成功 → 覆盖默认值，记录日志
    ├── 范围错误 → 记录警告，保持默认
    └── 失败 → 保持默认

└── 最终验证
    └── tdm_slot_index < tdm_node_count
        └── 失败 → 钳制为 0
```

### 关键代码片段

```c
void nvs_config_load(nvs_config_t *cfg)
{
    if (cfg == NULL) { ... }

    /* 从 Kconfig 设置默认值 */
    strncpy(cfg->wifi_ssid, CONFIG_CSI_WIFI_SSID, NVS_CFG_SSID_MAX - 1);
    cfg->target_port = (uint16_t)CONFIG_CSI_TARGET_PORT;
    cfg->node_id = (uint8_t)CONFIG_CSI_NODE_ID;
    
    /* ADR-029 默认值 */
    cfg->channel_hop_count = 1;
    cfg->dwell_ms = 50;
    
    /* ADR-039 默认值 */
    cfg->edge_tier = 2;
    cfg->fall_thresh = 15.0f;
    
    /* ADR-040 安全默认 */
    cfg->wasm_verify = 1;

    /* 尝试从 NVS 覆盖 */
    nvs_handle_t handle;
    if (nvs_open("csi_cfg", NVS_READONLY, &handle) != ESP_OK) {
        ESP_LOGI(TAG, "No NVS config found, using compiled defaults");
        return;
    }

    /* WiFi SSID 覆盖示例 */
    size_t len = sizeof(buf);
    if (nvs_get_str(handle, "ssid", buf, &len) == ESP_OK && len > 1) {
        strncpy(cfg->wifi_ssid, buf, NVS_CFG_SSID_MAX - 1);
        ESP_LOGI(TAG, "NVS override: ssid=%s", cfg->wifi_ssid);
    }

    /* 浮点值缩放示例 */
    uint16_t fall_thresh_val;
    if (nvs_get_u16(handle, "fall_thresh", &fall_thresh_val) == ESP_OK) {
        cfg->fall_thresh = (float)fall_thresh_val / 1000.0f;
        ESP_LOGI(TAG, "NVS override: fall_thresh=%.3f", cfg->fall_thresh);
    }

    /* 范围验证示例 */
    uint8_t hop_count_val;
    if (nvs_get_u8(handle, "hop_count", &hop_count_val) == ESP_OK) {
        if (hop_count_val >= 1 && hop_count_val <= NVS_CFG_HOP_MAX) {
            cfg->channel_hop_count = hop_count_val;
        } else {
            ESP_LOGW(TAG, "NVS hop_count=%u out of range", hop_count_val);
        }
    }

    nvs_close(handle);
}
```

### 关键数据结构

```c
/* 最大长度常量 */
#define NVS_CFG_SSID_MAX     33   // SSID (32 + null)
#define NVS_CFG_PASS_MAX     65   // 密码 (64 + null)
#define NVS_CFG_IP_MAX       16   // IP 地址 (xxx.xxx.xxx.xxx + null)
#define NVS_CFG_HOP_MAX      6    // 最大跳频信道数

/* 运行时配置结构 */
typedef struct {
    /* 基础网络 */
    char     wifi_ssid[NVS_CFG_SSID_MAX];
    char     wifi_password[NVS_CFG_PASS_MAX];
    char     target_ip[NVS_CFG_IP_MAX];
    uint16_t target_port;
    uint8_t  node_id;

    /* ADR-029: 信道跳频 */
    uint8_t  channel_hop_count;
    uint8_t  channel_list[NVS_CFG_HOP_MAX];
    uint32_t dwell_ms;
    uint8_t  tdm_slot_index;
    uint8_t  tdm_node_count;

    /* ADR-039: 边缘处理 */
    uint8_t  edge_tier;
    float    presence_thresh;
    float    fall_thresh;
    uint16_t vital_window;
    uint16_t vital_interval_ms;
    uint8_t  top_k_count;
    uint8_t  power_duty;

    /* ADR-040: WASM */
    uint8_t  wasm_max_modules;
    uint8_t  wasm_verify;
    uint8_t  wasm_pubkey[32];
    uint8_t  wasm_pubkey_valid;

    /* ADR-060: CSI 过滤 */
    uint8_t  csi_channel;
    uint8_t  filter_mac[6];
    uint8_t  filter_mac_set;

    /* ADR-066: 集群桥接 */
    char     seed_url[64];
    char     seed_token[64];
    char     zone_name[16];
    uint16_t swarm_heartbeat_sec;
    uint16_t swarm_ingest_sec;
} nvs_config_t;
```

## 关键代码路径与文件引用

### 核心调用链

```
main.c:138
└── nvs_config_load(&g_nvs_config)
    ├── nvs_config.c:27-98 设置 Kconfig 默认值
    ├── nvs_config.c:100-105 打开 NVS 命名空间
    ├── nvs_config.c:107-303 读取并应用 NVS 覆盖
    │   ├── nvs_get_str()  [ssid, password, target_ip]
    │   ├── nvs_get_u16()  [target_port]
    │   ├── nvs_get_u8()   [node_id, hop_count, ...]
    │   ├── nvs_get_blob() [chan_list, wasm_pubkey, filter_mac]
    │   └── nvs_get_u32()  [dwell_ms]
    └── nvs_config.c:325-330 最终验证
```

### 文件依赖关系

```
nvs_config.c
├── nvs_config.h       # 自身头文件
├── esp_log.h          # 日志
├── nvs_flash.h        # NVS 初始化
├── nvs.h              # NVS 读写 API
└── sdkconfig.h        # Kconfig 默认值
```

### 被调用方

```
main.c
├── nvs_config_load(&g_nvs_config)  # 加载配置
└── 访问 g_nvs_config 各字段       # 使用配置

ota_update.c (可能)
└── 访问 g_nvs_config.wasm_pubkey   # WASM 签名验证
```

## 依赖与外部交互

### ESP-IDF 依赖

| 组件 | 用途 |
|------|------|
| `nvs_flash.h` | NVS 初始化 |
| `nvs.h` | NVS 读写 API |
| `esp_log.h` | 日志输出 |
| `sdkconfig.h` | Kconfig 默认值 |

### 内部模块交互

| 模块 | 交互方式 |
|------|----------|
| `main.c` | 调用 `nvs_config_load()`，访问 `g_nvs_config` |
| `ota_update.c` | 可能访问 `g_nvs_config.wasm_pubkey` |

### NVS 命名空间

| 命名空间 | 键前缀 | 用途 |
|----------|--------|------|
| `csi_cfg` | 见上表 | 主配置存储 |

## 风险、边界与改进建议

### 已知风险

1. **全局配置可变性**
   - `g_nvs_config` 可被任何模块修改
   - 可能导致运行时配置不一致
   - 建议：添加 `const` 访问器或复制语义

2. **NVS 写入磨损**
   - 当前仅实现读取，但其他模块可能频繁写入
   - 建议：添加写入缓存和批处理机制

3. **字符串截断风险**
   - `strncpy` 不保证 null 终止
   - 代码中手动添加 `\0`，但容易遗漏
   - 建议：封装安全的字符串复制函数

4. **浮点精度损失**
   - 缩放因子 1000 可能不足以表示小数值
   - 建议：使用 10000 或更高精度

5. **配置一致性**
   - 某些配置组合可能无效（如 `hop_count > channel_list` 长度）
   - 建议：添加交叉验证逻辑

### 边界条件

| 场景 | 处理 |
|------|------|
| NVS 未初始化 | 使用 Kconfig 默认值 |
| NVS 键不存在 | 保持默认值 |
| 字符串值过长 | `strncpy` 截断，手动 null 终止 |
| 数值越界 | 记录警告，忽略该值 |
| `tdm_slot >= tdm_nodes` | 钳制为 0 |
| `wasm_verify=1` 但无公钥 | 记录警告，上传将被拒绝 |

### 改进建议

1. **配置版本控制**
   ```c
   #define NVS_CONFIG_VERSION 1
   // 存储版本号，支持迁移逻辑
   ```

2. **结构化配置存储**
   - 将整个 `nvs_config_t` 作为 blob 存储
   - 减少 NVS 键数量，提高原子性

3. **配置变更回调**
   ```c
   typedef void (*config_change_cb_t)(const char* key);
   void nvs_config_register_callback(config_change_cb_t cb);
   ```

4. **配置导出/导入**
   ```c
   esp_err_t nvs_config_export_json(char* buf, size_t len);
   esp_err_t nvs_config_import_json(const char* json);
   ```

5. **配置加密**
   - 敏感字段（WiFi 密码、Token）加密存储
   - 使用 ESP32 的 flash 加密或应用层加密

6. **配置校验和**
   ```c
   uint32_t nvs_config_checksum(const nvs_config_t* cfg);
   // 验证配置完整性
   ```
