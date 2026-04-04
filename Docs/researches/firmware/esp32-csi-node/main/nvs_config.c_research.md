# nvs_config.c 深度研究文档

## 1. 场景与职责

`nvs_config.c` 实现 ESP32-S3 CSI Node 的运行时配置管理系统，基于 ESP-IDF 的 **NVS（Non-Volatile Storage）** 机制。核心职责：

- **配置分层**：Kconfig 编译默认值 → NVS 持久化覆盖 → 运行时结构
- **动态重配置**：无需重新编译固件即可修改设备行为
- **多 ADR 支持**：统一承载 ADR-029/039/040/060/066 等规范的配置参数
- **向后兼容**：单信道模式与多信道跳频模式兼容

### 配置继承链
```
Kconfig 默认值（编译时）
    ↓ 覆盖
NVS 键值（持久化）
    ↓ 加载到
nvs_config_t g_nvs_config（运行时全局）
```

## 2. 功能点目的

### 2.1 配置命名空间与键

**NVS 命名空间**：`"csi_cfg"`

| 键名 | 类型 | 对应字段 | ADR 规范 |
|------|------|----------|----------|
| `ssid` | string | `wifi_ssid` | 基础 |
| `password` | string | `wifi_password` | 基础 |
| `target_ip` | string | `target_ip` | 基础 |
| `target_port` | u16 | `target_port` | 基础 |
| `node_id` | u8 | `node_id` | 基础 |
| `hop_count` | u8 | `channel_hop_count` | ADR-029 |
| `chan_list` | blob | `channel_list` | ADR-029 |
| `dwell_ms` | u32 | `dwell_ms` | ADR-029 |
| `tdm_slot` | u8 | `tdm_slot_index` | ADR-031 |
| `tdm_nodes` | u8 | `tdm_node_count` | ADR-031 |
| `edge_tier` | u8 | `edge_tier` | ADR-039 |
| `pres_thresh` | u16 | `presence_thresh` | ADR-039 |
| `fall_thresh` | u16 | `fall_thresh` | ADR-039 |
| `vital_win` | u16 | `vital_window` | ADR-039 |
| `vital_int` | u16 | `vital_interval_ms` | ADR-039 |
| `subk_count` | u8 | `top_k_count` | ADR-039 |
| `power_duty` | u8 | `power_duty` | ADR-039 |
| `wasm_max` | u8 | `wasm_max_modules` | ADR-040 |
| `wasm_verify` | u8 | `wasm_verify` | ADR-040 |
| `wasm_pubkey` | blob | `wasm_pubkey` | ADR-040 |
| `csi_channel` | u8 | `csi_channel` | ADR-060 |
| `filter_mac` | blob | `filter_mac` | ADR-060 |
| `seed_url` | string | `seed_url` | ADR-066 |
| `seed_token` | string | `seed_token` | ADR-066 |
| `zone_name` | string | `zone_name` | ADR-066 |
| `swarm_hb` | u16 | `swarm_heartbeat_sec` | ADR-066 |
| `swarm_ingest` | u16 | `swarm_ingest_sec` | ADR-066 |

### 2.2 数值缩放约定

| 字段 | 存储格式 | 转换公式 | 原因 |
|------|----------|----------|------|
| `presence_thresh` | u16 | `val / 1000.0f` | NVS 不支持 float |
| `fall_thresh` | u16 | `val / 1000.0f` | NVS 不支持 float |
| `fall_thresh` (Kconfig) | int | `val / 1000.0f` | 兼容整数配置 |

### 2.3 范围验证

```c
// hop_count: [1, NVS_CFG_HOP_MAX]
if (hop_count_val >= 1 && hop_count_val <= NVS_CFG_HOP_MAX)

// dwell_ms: >= 10ms
if (dwell_val >= 10)

// edge_tier: [0, 2]
if (edge_tier_val <= 2)

// vital_window: [32, 256]
if (vital_win_val >= 32 && vital_win_val <= 256)

// vital_interval_ms: >= 100ms
if (vital_int_val >= 100)

// top_k_count: [1, 32]
if (topk_val >= 1 && topk_val <= 32)

// power_duty: [10, 100]
if (duty_val >= 10 && duty_val <= 100)

// wasm_max_modules: [1, 8]
if (wasm_max_val >= 1 && wasm_max_val <= 8)

// csi_channel: 1-14 或 36-177
if ((csi_ch_val >= 1 && csi_ch_val <= 14) || 
    (csi_ch_val >= 36 && csi_ch_val <= 177))
```

## 3. 具体技术实现

### 3.1 加载流程

```c
void nvs_config_load(nvs_config_t *cfg) {
    // 1. 从 Kconfig 设置默认值
    strncpy(cfg->wifi_ssid, CONFIG_CSI_WIFI_SSID, ...);
    cfg->target_port = (uint16_t)CONFIG_CSI_TARGET_PORT;
    // ... 更多默认值
    
    // 2. 尝试打开 NVS 命名空间
    nvs_open("csi_cfg", NVS_READONLY, &handle);
    if (err != ESP_OK) {
        ESP_LOGI(TAG, "No NVS config found, using compiled defaults");
        return;  // 使用默认值
    }
    
    // 3. 逐个键读取并覆盖默认值
    // 每个成功读取的键记录日志："NVS override: key=value"
    
    // 4. 验证一致性
    if (cfg->tdm_slot_index >= cfg->tdm_node_count) {
        ESP_LOGW(TAG, "tdm_slot_index >= tdm_node_count, clamping to 0");
        cfg->tdm_slot_index = 0;
    }
    
    nvs_close(handle);
}
```

### 3.2 字符串安全处理

```c
// 模式：strncpy + 显式终止
strncpy(cfg->wifi_ssid, buf, NVS_CFG_SSID_MAX - 1);
cfg->wifi_ssid[NVS_CFG_SSID_MAX - 1] = '\0';
```

**安全特性**：
- 预留 1 字节给终止符
- 强制设置最后一个字符为 `'\0'`
- 防止缓冲区溢出和未终止字符串

### 3.3 Blob 数据处理

**信道列表**：
```c
uint8_t ch_blob[NVS_CFG_HOP_MAX];  // 最大 6 字节
size_t len = NVS_CFG_HOP_MAX;
if (nvs_get_blob(handle, "chan_list", ch_blob, &len) == ESP_OK && len > 0) {
    uint8_t count = (len < cfg->channel_hop_count) ? (uint8_t)len : cfg->channel_hop_count;
    for (uint8_t i = 0; i < count; i++) {
        cfg->channel_list[i] = ch_blob[i];
    }
}
```

**MAC 地址过滤**：
```c
size_t mac_len = 6;
if (nvs_get_blob(handle, "filter_mac", cfg->filter_mac, &mac_len) == ESP_OK && mac_len == 6) {
    cfg->filter_mac_set = 1;
}
```

**WASM 公钥**：
```c
size_t pubkey_len = 32;
if (nvs_get_blob(handle, "wasm_pubkey", cfg->wasm_pubkey, &pubkey_len) == ESP_OK && pubkey_len == 32) {
    cfg->wasm_pubkey_valid = 1;
}
```

## 4. 关键代码路径与文件引用

### 4.1 核心调用链

| 函数 | 行号 | 功能 |
|------|------|------|
| `nvs_config_load()` | 19 | 唯一公共 API |
| 默认值设置 | 27-98 | Kconfig 宏展开 |
| NVS 读取循环 | 100-323 | 键值覆盖逻辑 |
| 验证与清理 | 325-332 | TDM 一致性检查 |

### 4.2 文件依赖

```
nvs_config.c
├── nvs_config.h       # 结构定义和常量
├── nvs_flash.h        # ESP-IDF NVS API
├── nvs.h              # NVS 操作函数
├── esp_log.h          # 日志输出
├── sdkconfig.h        # Kconfig 宏定义
└── string.h           # strncpy, memset
```

### 4.3 主程序集成

```c
// main.c:129-138
esp_err_t ret = nvs_flash_init();
if (ret == ESP_ERR_NVS_NO_FREE_PAGES || ret == ESP_ERR_NVS_NEW_VERSION_FOUND) {
    ESP_ERROR_CHECK(nvs_flash_erase());
    ret = nvs_flash_init();
}
ESP_ERROR_CHECK(ret);

// 加载运行时配置
nvs_config_load(&g_nvs_config);
```

## 5. 依赖与外部交互

### 5.1 ESP-IDF 组件

| 组件 | 用途 |
|------|------|
| `nvs_flash` | NVS 分区初始化和访问 |
| `esp_log` | 配置覆盖日志记录 |

### 5.2 配置使用方

```
nvs_config_load()
    ↓
    ├── main.c              # WiFi 连接参数
    ├── csi_collector.c     # 信道跳频配置
    ├── edge_processing.c   # 边缘处理参数
    ├── wasm_runtime.c      # WASM 模块限制
    ├── ota_update.c        # （未来扩展）
    └── swarm_bridge.c      # Seed 集群配置
```

### 5.3 配置工具链

**设置 NVS 值**（通过 `nvs_set` 工具或代码）：
```bash
# 字符串值
idf.py -p /dev/ttyUSB0 nvs_set ssid str -v "MyWiFi"

# 数值
idf.py -p /dev/ttyUSB0 nvs_set node_id u8 -v 42
idf.py -p /dev/ttyUSB0 nvs_set target_port u16 -v 8080

# Blob（信道列表）
idf.py -p /dev/ttyUSB0 nvs_set chan_list blob -v "01060B"
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 等级 | 描述 |
|------|------|------|
| 字符串截断 | 低 | 超长字符串被静默截断 |
| 类型不匹配 | 中 | NVS 类型与代码期望不符可能导致未定义行为 |
| 并发访问 | 低 | NVS 读取非线程安全，但仅在启动时调用 |
| 默认值漂移 | 中 | Kconfig 与代码硬编码默认值可能不一致 |

### 6.2 边界条件

- **最大 SSID 长度**：32 字符 + 终止符
- **最大密码长度**：64 字符 + 终止符
- **最大跳频信道数**：6（`NVS_CFG_HOP_MAX`）
- **信道号范围**：1-14（2.4GHz）或 36-177（5GHz）
- **TDM 槽位验证**：自动钳制到有效范围

### 6.3 改进建议

1. **配置版本控制**：
   ```c
   // 建议：添加配置结构版本号
   #define NVS_CONFIG_VERSION 1
   
   typedef struct {
       uint8_t version;  // 结构版本，用于迁移
       // ... 现有字段
   } nvs_config_t;
   ```

2. **配置验证增强**：
   ```c
   // 建议：添加校验和验证配置完整性
   uint32_t config_crc;  // 结构校验和
   
   bool nvs_config_validate(const nvs_config_t *cfg);
   ```

3. **运行时重载**：
   ```c
   // 建议：支持运行时重新加载（无需重启）
   esp_err_t nvs_config_reload(nvs_config_t *cfg);
   
   // 配合配置变更回调
   typedef void (*config_change_cb_t)(const char *key, void *ctx);
   esp_err_t nvs_config_register_callback(config_change_cb_t cb, void *ctx);
   ```

4. **配置导出**：
   ```c
   // 建议：支持配置导出为 JSON/文本
   esp_err_t nvs_config_export(char *buf, size_t buf_len);
   ```

5. **敏感信息保护**：
   ```c
   // 建议：密码加密存储
   // 当前：明文存储 WiFi 密码
   // 改进：使用设备唯一密钥加密
   uint8_t password_encrypted[NVS_CFG_PASS_MAX];
   ```

6. **配置模板**：
   ```c
   // 建议：预定义配置模板（家庭/办公室/工业）
   typedef enum {
       NVS_PRESET_HOME,
       NVS_PRESET_OFFICE,
       NVS_PRESET_INDUSTRIAL,
   } nvs_preset_t;
   
   esp_err_t nvs_config_load_preset(nvs_preset_t preset, nvs_config_t *cfg);
   ```

7. **批量设置原子性**：
   ```c
   // 建议：支持事务性批量更新
   esp_err_t nvs_config_begin_transaction(void);
   esp_err_t nvs_config_commit_transaction(void);
   esp_err_t nvs_config_rollback_transaction(void);
   ```
