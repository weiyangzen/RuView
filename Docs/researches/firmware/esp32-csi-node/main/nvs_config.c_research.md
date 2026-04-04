# nvs_config.c 研究报告

## 场景与职责

`nvs_config.c` 实现 ESP32-S3 CSI Node 的运行时配置管理系统，核心场景包括：

1. **固件二进制分发**：单固件镜像适配多设备，通过 NVS 配置区分
2. **现场部署配置**：无需重新编译即可修改 WiFi 凭证、目标地址等
3. **功能开关控制**：动态启用/禁用边缘处理、WASM 验证等功能
4. **校准数据持久化**：保存传感器校准参数和阈值设置
5. **集群节点标识**：TDM 时隙分配、节点 ID 管理

该模块作为系统的"配置中心"，实现 Kconfig 编译时默认值与 NVS 运行时覆盖的层次化配置架构。

## 功能点目的

### 1. 分层配置架构
- **第一层 - Kconfig 默认值**：编译时确定的默认配置
- **第二层 - NVS 覆盖**：运行时从 Flash 读取的持久化配置
- **优先级**：NVS > Kconfig，允许现场覆盖

### 2. 配置命名空间
- **NVS 命名空间**：`"csi_cfg"`
- **设计理由**：隔离 CSI 节点配置与其他 ESP-IDF 组件

### 3. 配置项分类

| 类别 | 配置项 | 用途 |
|---|---|---|
| **网络** | ssid, password, target_ip, target_port | WiFi 和聚合器连接 |
| **节点** | node_id | 集群节点标识 |
| **信道** | hop_count, chan_list, dwell_ms | ADR-029 多频扫描 |
| **TDM** | tdm_slot, tdm_nodes | ADR-031 时分复用 |
| **边缘** | edge_tier, pres_thresh, fall_thresh | ADR-039 边缘智能 |
| **WASM** | wasm_max, wasm_verify, wasm_pubkey | ADR-040 可编程感知 |
| **CSI** | csi_channel, filter_mac | ADR-060 CSI 控制 |
| **集群** | seed_url, seed_token, zone_name | ADR-066 Swarm Bridge |

### 4. 数据类型映射

| NVS 类型 | C 类型 | 转换说明 |
|---|---|---|
| `nvs_get_str` | `char[]` | 直接拷贝，确保 null 终止 |
| `nvs_get_u8` | `uint8_t` | 直接映射 |
| `nvs_get_u16` | `uint16_t` | 直接映射 |
| `nvs_get_u32` | `uint32_t` | 直接映射 |
| `nvs_get_blob` | `uint8_t[]` | MAC 地址、信道列表、公钥 |
| `nvs_get_u16` + `/1000` | `float` | 阈值定点数转换 |

### 5. 验证与边界检查
- **范围检查**：hop_count [1..6], dwell_ms [>=10], edge_tier [0..2]
- **有效性检查**：tdm_slot_index < tdm_node_count
- **默认值回退**：NVS 读取失败时使用 Kconfig 默认值

## 具体技术实现

### 配置加载流程

```c
void nvs_config_load(nvs_config_t *cfg)
{
    /* 1. 初始化 Kconfig 默认值 */
    strncpy(cfg->wifi_ssid, CONFIG_CSI_WIFI_SSID, NVS_CFG_SSID_MAX - 1);
    cfg->target_port = (uint16_t)CONFIG_CSI_TARGET_PORT;
    /* ... 更多默认值 ... */
    
    /* 2. 尝试打开 NVS 命名空间 */
    nvs_handle_t handle;
    esp_err_t err = nvs_open("csi_cfg", NVS_READONLY, &handle);
    if (err != ESP_OK) {
        ESP_LOGI(TAG, "No NVS config found, using compiled defaults");
        return;  /* 使用默认值 */
    }
    
    /* 3. 逐项读取 NVS 并覆盖默认值 */
    /* WiFi 配置 */
    len = sizeof(buf);
    if (nvs_get_str(handle, "ssid", buf, &len) == ESP_OK && len > 1) {
        strncpy(cfg->wifi_ssid, buf, NVS_CFG_SSID_MAX - 1);
        ESP_LOGI(TAG, "NVS override: ssid=%s", cfg->wifi_ssid);
    }
    
    /* 数值配置 */
    uint16_t port_val;
    if (nvs_get_u16(handle, "target_port", &port_val) == ESP_OK) {
        cfg->target_port = port_val;
    }
    
    /* Blob 配置（信道列表） */
    len = NVS_CFG_HOP_MAX;
    if (nvs_get_blob(handle, "chan_list", ch_blob, &len) == ESP_OK) {
        /* 拷贝到 cfg->channel_list */
    }
    
    /* 4. 验证和修正 */
    if (cfg->tdm_slot_index >= cfg->tdm_node_count) {
        ESP_LOGW(TAG, "tdm_slot_index >= tdm_node_count, clamping to 0");
        cfg->tdm_slot_index = 0;
    }
    
    nvs_close(handle);
}
```

### 浮点阈值处理

```c
/* 存在阈值：NVS 存储为 u16 (value * 1000) */
uint16_t pres_thresh_val;
if (nvs_get_u16(handle, "pres_thresh", &pres_thresh_val) == ESP_OK) {
    cfg->presence_thresh = (float)pres_thresh_val / 1000.0f;
    ESP_LOGI(TAG, "NVS override: presence_thresh=%.3f", cfg->presence_thresh);
}

/* 跌倒阈值：Kconfig 存储为整数，除以 1000 */
#ifdef CONFIG_EDGE_FALL_THRESH
cfg->fall_thresh = (float)CONFIG_EDGE_FALL_THRESH / 1000.0f;
#else
cfg->fall_thresh = 15.0f;  /* 默认 15.0 rad/s^2 */
#endif
```

### WASM 公钥加载

```c
cfg->wasm_pubkey_valid = 0;
memset(cfg->wasm_pubkey, 0, 32);
size_t pubkey_len = 32;
if (nvs_get_blob(handle, "wasm_pubkey", cfg->wasm_pubkey, &pubkey_len) == ESP_OK
    && pubkey_len == 32)
{
    cfg->wasm_pubkey_valid = 1;
    ESP_LOGI(TAG, "NVS: wasm_pubkey loaded (%02x%02x...%02x%02x)",
             cfg->wasm_pubkey[0], cfg->wasm_pubkey[1],
             cfg->wasm_pubkey[30], cfg->wasm_pubkey[31]);
} else if (cfg->wasm_verify) {
    ESP_LOGW(TAG, "wasm_verify=1 but no wasm_pubkey in NVS — uploads will be rejected");
}
```

### MAC 地址过滤配置

```c
size_t mac_len = 6;
if (nvs_get_blob(handle, "filter_mac", cfg->filter_mac, &mac_len) == ESP_OK 
    && mac_len == 6) {
    cfg->filter_mac_set = 1;
    ESP_LOGI(TAG, "NVS override: filter_mac=%02x:%02x:%02x:%02x:%02x:%02x",
             cfg->filter_mac[0], cfg->filter_mac[1], cfg->filter_mac[2],
             cfg->filter_mac[3], cfg->filter_mac[4], cfg->filter_mac[5]);
}
```

## 关键代码路径与文件引用

### 文件依赖

```
nvs_config.c
├── nvs_config.h         /* 类型定义 */
├── esp_log.h            /* 日志 */
├── nvs_flash.h          /* NVS Flash API */
├── nvs.h                /* NVS 读写 API */
└── sdkconfig.h          /* Kconfig 宏 */
```

### 被依赖关系

```
main.c ─────────┐
                ├──→ nvs_config.c (nvs_config_load)
ota_update.c ───┤
                │
wasm_upload.c ──┘
```

**全局配置实例**：
```c
/* main.c */
nvs_config_t g_nvs_config;

/* 其他模块通过 extern 访问 */
extern nvs_config_t g_nvs_config;
```

### 配置使用流程

```
┌─────────────────┐
│   Kconfig       │
│  (编译时默认值)  │
└────────┬────────┘
         │
         ↓
┌─────────────────┐     ┌─────────────────┐
│  nvs_config_load│←────│   nvs_flash     │
│  (合并默认值和  │     │  (运行时覆盖)    │
│   NVS 覆盖)     │     └─────────────────┘
└────────┬────────┘
         │ g_nvs_config
         ↓
┌─────────────────┐
│    main.c       │
│  (分发到各模块)  │
└────────┬────────┘
         │
    ┌────┴────┬────────┬────────┐
    ↓         ↓        ↓        ↓
┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐
│ WiFi  │ │ Edge  │ │ WASM  │ │Swarm  │
│ Init  │ │ Proc  │ │Runtime│ │Bridge │
└───────┘ └───────┘ └───────┘ └───────┘
```

## 依赖与外部交互

### ESP-IDF 依赖

| 组件 | 用途 |
|---|---|
| `nvs_flash` | NVS 分区初始化和访问 |
| `esp_log` | 配置覆盖日志 |

### NVS 键值映射

| 键 | 类型 | 对应字段 | 说明 |
|---|---|---|---|
| `ssid` | string | `wifi_ssid` | WiFi SSID |
| `password` | string | `wifi_password` | WiFi 密码 |
| `target_ip` | string | `target_ip` | 聚合器 IP |
| `target_port` | u16 | `target_port` | 聚合器端口 |
| `node_id` | u8 | `node_id` | 节点 ID |
| `hop_count` | u8 | `channel_hop_count` | 跳频数量 |
| `chan_list` | blob | `channel_list` | 信道列表 |
| `dwell_ms` | u32 | `dwell_ms` | 驻留时间 |
| `tdm_slot` | u8 | `tdm_slot_index` | TDM 时隙 |
| `tdm_nodes` | u8 | `tdm_node_count` | TDM 节点数 |
| `edge_tier` | u8 | `edge_tier` | 边缘处理层级 |
| `pres_thresh` | u16 | `presence_thresh` | 存在阈值×1000 |
| `fall_thresh` | u16 | `fall_thresh` | 跌倒阈值×1000 |
| `vital_win` | u16 | `vital_window` | 生命体征窗口 |
| `vital_int` | u16 | `vital_interval_ms` | 生命体征间隔 |
| `subk_count` | u8 | `top_k_count` | Top-K 子载波数 |
| `power_duty` | u8 | `power_duty` | 电源占空比 |
| `wasm_max` | u8 | `wasm_max_modules` | 最大 WASM 模块数 |
| `wasm_verify` | u8 | `wasm_verify` | 是否验证签名 |
| `wasm_pubkey` | blob | `wasm_pubkey` | Ed25519 公钥 |
| `csi_channel` | u8 | `csi_channel` | CSI 信道覆盖 |
| `filter_mac` | blob | `filter_mac` | MAC 过滤地址 |
| `seed_url` | string | `seed_url` | Seed URL |
| `seed_token` | string | `seed_token` | Seed 令牌 |
| `zone_name` | string | `zone_name` | 区域名称 |
| `swarm_hb` | u16 | `swarm_heartbeat_sec` | 心跳间隔 |
| `swarm_ingest` | u16 | `swarm_ingest_sec` | 数据上报间隔 |

### 配置工具交互

**Python 配置脚本**（典型实现）：
```python
import esptool
import nvs_partition_gen

# 生成 NVS 分区镜像
nvs_partition_gen.generate(
    input_file='config.csv',
    output_file='nvs.bin',
    size=0x6000
)

# 烧录到设备
esptool.write_flash(0x9000, 'nvs.bin')
```

## 风险、边界与改进建议

### 已知风险

1. **字符串截断**
   - 风险：`strncpy` 可能产生非 null 终止字符串
   - 缓解：显式设置 `cfg->field[MAX-1] = '\0'`

2. **NVS 磨损均衡**
   - 风险：频繁写入缩短 Flash 寿命
   - 现状：配置主要为只读，运行时很少修改
   - 建议：提供批量更新 API 减少写入次数

3. **并发访问**
   - 风险：`g_nvs_config` 全局变量无互斥保护
   - 现状：启动后只读，风险较低
   - 建议：添加 `const` 修饰或访问器函数

4. **配置漂移**
   - 风险：NVS 中的配置与固件版本不兼容
   - 建议：添加配置版本字段

### 边界条件

| 边界 | 检查 | 处理 |
|---|---|---|
| NVS 未初始化 | `err != ESP_OK` | 使用 Kconfig 默认值 |
| 字符串过长 | `len > MAX` | `strncpy` 截断 |
| 数值越界 | 范围检查 | 记录警告，使用默认值 |
| TDM 配置无效 | `slot >= count` | 钳制到 0 |
| 空字符串 | `len <= 1` | 忽略，保留默认值 |

### 改进建议

1. **配置版本控制**
   ```c
   #define NVS_CONFIG_VERSION 1
   
   typedef struct {
       uint16_t config_version;  /* NVS_CONFIG_VERSION */
       /* ... 现有字段 ... */
   } nvs_config_t;
   ```

2. **原子更新接口**
   ```c
   typedef struct {
       const char *key;
       nvs_config_value_t value;
   } nvs_config_update_t;
   
   esp_err_t nvs_config_update_batch(const nvs_config_update_t *updates, 
                                      size_t count);
   ```

3. **配置验证回调**
   ```c
   typedef esp_err_t (*nvs_config_validator_t)(const nvs_config_t *cfg);
   
   void nvs_config_register_validator(nvs_config_validator_t validator);
   ```

4. **运行时配置查询**
   ```c
   esp_err_t nvs_config_get_json(char *buf, size_t buf_len);
   /* 返回当前配置的 JSON 表示 */
   ```

5. **配置差异报告**
   ```c
   void nvs_config_diff(const nvs_config_t *a, const nvs_config_t *b,
                        void (*callback)(const char *key, const char *old, 
                                         const char *new));
   ```

6. **加密支持**
   - 建议：支持 NVS 加密保护敏感配置（WiFi 密码、Token）
   - 实现：使用 ESP-IDF NVS 加密功能

### 测试建议

1. **默认值测试**：验证所有 Kconfig 默认值有效
2. **NVS 覆盖测试**：验证 NVS 值正确覆盖默认值
3. **边界测试**：测试最大值、最小值、无效值
4. **Flash 磨损测试**：模拟大量写入验证寿命
5. **兼容性测试**：验证新旧配置版本兼容
