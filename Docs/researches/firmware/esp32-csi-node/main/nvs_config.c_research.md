# nvs_config.c 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/nvs_config.c`
- **大小**: 12,177 bytes
- **功能**: 运行时配置管理，NVS 与 Kconfig 默认值融合

---

## 一、场景与职责

### 1.1 定位
`nvs_config.c` 实现 ESP32-S3 CSI 节点的配置管理系统，支持：
- 编译时 Kconfig 默认值
- 运行时 NVS (Non-Volatile Storage) 覆盖
- 多 ADR 配置项的统一管理

### 1.2 核心职责
1. **配置分层**: Kconfig 默认 → NVS 覆盖
2. **ADR 支持**: 管理 ADR-029/039/040/060/066 等配置项
3. **验证与回退**: 范围检查、无效值回退到默认值
4. **日志输出**: 记录每个 NVS 覆盖项

### 1.3 运行场景
| 场景 | 说明 |
|------|------|
| 首次启动 | 无 NVS 数据，使用全部 Kconfig 默认值 |
| 配置更新 | 通过 provisioning 脚本写入 NVS |
| 固件升级 | 保留现有 NVS 配置，新配置项使用默认值 |
| 配置恢复 | 擦除 NVS 恢复出厂设置 |

---

## 二、功能点目的

### 2.1 配置分层架构
```
┌─────────────────────────────────────┐
│  Layer 3: Runtime (RAM)             │
│  nvs_config_t g_nvs_config          │
└─────────────────────────────────────┘
           ↑
    nvs_config_load()
           ↑
┌─────────────────────────────────────┐
│  Layer 2: NVS (Flash)               │
│  Namespace: "csi_cfg"               │
│  Keys: ssid, password, target_ip... │
└─────────────────────────────────────┘
           ↑ (覆盖)
┌─────────────────────────────────────┐
│  Layer 1: Compile-time (ROM)        │
│  Kconfig defaults                   │
│  CONFIG_CSI_WIFI_SSID, etc.         │
└─────────────────────────────────────┘
```

### 2.2 配置项分类

#### 基础网络配置
| 配置项 | NVS Key | Kconfig | 说明 |
|--------|---------|---------|------|
| WiFi SSID | `"ssid"` | `CONFIG_CSI_WIFI_SSID` | 最大 32 字符 |
| WiFi 密码 | `"password"` | `CONFIG_CSI_WIFI_PASSWORD` | 最大 64 字符 |
| 目标 IP | `"target_ip"` | `CONFIG_CSI_TARGET_IP` | UDP 聚合器地址 |
| 目标端口 | `"target_port"` | `CONFIG_CSI_TARGET_PORT` | UDP 端口 |
| 节点 ID | `"node_id"` | `CONFIG_CSI_NODE_ID` | 唯一标识 |

#### ADR-029: 信道跳频与 TDM
| 配置项 | NVS Key | 类型 | 范围 |
|--------|---------|------|------|
| 跳频数量 | `"hop_count"` | u8 | 1..6 |
| 信道列表 | `"chan_list"` | blob | 最多 6 字节 |
| 停留时间 | `"dwell_ms"` | u32 | >= 10 ms |
| TDM 槽位 | `"tdm_slot"` | u8 | 0..N-1 |
| TDM 节点数 | `"tdm_nodes"` | u8 | >= 1 |

#### ADR-039: 边缘智能
| 配置项 | NVS Key | 类型 | 说明 |
|--------|---------|------|------|
| 处理层级 | `"edge_tier"` | u8 | 0=原始, 1=基础, 2=完整 |
| 存在阈值 | `"pres_thresh"` | u16 | 值 * 1000 存储 |
| 跌倒阈值 | `"fall_thresh"` | u16 | 值 * 1000 存储 |
| 生命窗口 | `"vital_win"` | u16 | 32..256 |
| 生命间隔 | `"vital_int"` | u16 | >= 100 ms |
| Top-K | `"subk_count"` | u8 | 1..32 |
| 电源占空比 | `"power_duty"` | u8 | 10..100% |

#### ADR-040: WASM 可编程感知
| 配置项 | NVS Key | 类型 | 说明 |
|--------|---------|------|------|
| 最大模块数 | `"wasm_max"` | u8 | 1..8 |
| 签名验证 | `"wasm_verify"` | u8 | 0/1 |
| 公钥 | `"wasm_pubkey"` | blob | 32 字节 Ed25519 |

#### ADR-060: CSI 信道与 MAC 过滤
| 配置项 | NVS Key | 类型 | 说明 |
|--------|---------|------|------|
| CSI 信道 | `"csi_channel"` | u8 | 1-14, 36-177 |
| 过滤 MAC | `"filter_mac"` | blob | 6 字节 |

#### ADR-066: Swarm 桥接
| 配置项 | NVS Key | 类型 | 说明 |
|--------|---------|------|------|
| Seed URL | `"seed_url"` | string | 64 字符 |
| Seed Token | `"seed_token"` | string | 64 字符 |
| 区域名称 | `"zone_name"` | string | 16 字符 |
| 心跳间隔 | `"swarm_hb"` | u16 | 秒 |
| 摄取间隔 | `"swarm_ingest"` | u16 | 秒 |

### 2.3 数值缩放存储
```c
// 行 210-214: 存在阈值 (float → uint16)
uint16_t pres_thresh_val;
if (nvs_get_u16(handle, "pres_thresh", &pres_thresh_val) == ESP_OK) {
    cfg->presence_thresh = (float)pres_thresh_val / 1000.0f;
}

// 行 216-221: 跌倒阈值 (float → uint16)
uint16_t fall_thresh_val;
if (nvs_get_u16(handle, "fall_thresh", &fall_thresh_val) == ESP_OK) {
    cfg->fall_thresh = (float)fall_thresh_val / 1000.0f;
}
```

**缩放原因**: NVS 不直接支持 float，使用定点数存储保留 3 位小数。

---

## 三、具体技术实现

### 3.1 配置结构定义 (`nvs_config.h`)
```c
typedef struct {
    // 基础配置
    char     wifi_ssid[NVS_CFG_SSID_MAX];      // 33
    char     wifi_password[NVS_CFG_PASS_MAX];  // 65
    char     target_ip[NVS_CFG_IP_MAX];        // 16
    uint16_t target_port;
    uint8_t  node_id;
    
    // ADR-029
    uint8_t  channel_hop_count;
    uint8_t  channel_list[NVS_CFG_HOP_MAX];    // 6
    uint32_t dwell_ms;
    uint8_t  tdm_slot_index;
    uint8_t  tdm_node_count;
    
    // ADR-039
    uint8_t  edge_tier;
    float    presence_thresh;
    float    fall_thresh;
    uint16_t vital_window;
    uint16_t vital_interval_ms;
    uint8_t  top_k_count;
    uint8_t  power_duty;
    
    // ADR-040
    uint8_t  wasm_max_modules;
    uint8_t  wasm_verify;
    uint8_t  wasm_pubkey[32];
    uint8_t  wasm_pubkey_valid;
    
    // ADR-060
    uint8_t  csi_channel;
    uint8_t  filter_mac[6];
    uint8_t  filter_mac_set;
    
    // ADR-066
    char     seed_url[64];
    char     seed_token[64];
    char     zone_name[16];
    uint16_t swarm_heartbeat_sec;
    uint16_t swarm_ingest_sec;
} nvs_config_t;
```

### 3.2 加载流程
```c
void nvs_config_load(nvs_config_t *cfg)
{
    // 1. 设置 Kconfig 默认值
    strncpy(cfg->wifi_ssid, CONFIG_CSI_WIFI_SSID, ...);
    cfg->target_port = (uint16_t)CONFIG_CSI_TARGET_PORT;
    // ... 其他默认值
    
    // 2. 尝试打开 NVS 命名空间
    nvs_handle_t handle;
    esp_err_t err = nvs_open("csi_cfg", NVS_READONLY, &handle);
    if (err != ESP_OK) {
        ESP_LOGI(TAG, "No NVS config found, using compiled defaults");
        return;  // 使用默认值
    }
    
    // 3. 逐个读取 NVS 值并覆盖
    // WiFi SSID
    if (nvs_get_str(handle, "ssid", buf, &len) == ESP_OK) {
        strncpy(cfg->wifi_ssid, buf, ...);
        ESP_LOGI(TAG, "NVS override: ssid=%s", cfg->wifi_ssid);
    }
    
    // ... 其他配置项
    
    // 4. 验证并修正
    if (cfg->tdm_slot_index >= cfg->tdm_node_count) {
        ESP_LOGW(TAG, "tdm_slot_index >= tdm_node_count, clamping to 0");
        cfg->tdm_slot_index = 0;
    }
    
    nvs_close(handle);
}
```

### 3.3 范围验证
```c
// 行 149-158: 跳频数量范围检查
if (hop_count_val >= 1 && hop_count_val <= NVS_CFG_HOP_MAX) {
    cfg->channel_hop_count = hop_count_val;
} else {
    ESP_LOGW(TAG, "NVS hop_count=%u out of range [1..%u], ignored", ...);
}

// 行 223-229: 生命窗口范围检查
if (vital_win_val >= 32 && vital_win_val <= 256) {
    cfg->vital_window = vital_win_val;
}

// 行 247-253: 电源占空比范围检查
if (duty_val >= 10 && duty_val <= 100) {
    cfg->power_duty = duty_val;
}
```

### 3.4 特殊处理

#### TDM 一致性检查
```c
// 行 325-330
if (cfg->tdm_slot_index >= cfg->tdm_node_count) {
    ESP_LOGW(TAG, "tdm_slot_index=%u >= tdm_node_count=%u, clamping to 0",
             (unsigned)cfg->tdm_slot_index, (unsigned)cfg->tdm_node_count);
    cfg->tdm_slot_index = 0;
}
```

#### WASM 公钥加载
```c
// 行 271-283
size_t pubkey_len = 32;
if (nvs_get_blob(handle, "wasm_pubkey", cfg->wasm_pubkey, &pubkey_len) == ESP_OK
    && pubkey_len == 32)
{
    cfg->wasm_pubkey_valid = 1;
    ESP_LOGI(TAG, "NVS: wasm_pubkey loaded (%02x%02x...%02x%02x)", ...);
} else if (cfg->wasm_verify) {
    ESP_LOGW(TAG, "wasm_verify=1 but no wasm_pubkey in NVS — uploads will be rejected");
}
```

---

## 四、关键代码路径与文件引用

### 4.1 文件依赖
```
nvs_config.c
├── nvs_config.h          // 结构定义和常量
├── esp_log.h             // 日志输出
├── nvs_flash.h           // NVS API
├── nvs.h                 // NVS 操作
└── sdkconfig.h           // Kconfig 宏
```

### 4.2 调用链
```
main.c
└── nvs_config_load(&g_nvs_config)
    ├── 设置 Kconfig 默认值
    ├── nvs_open("csi_cfg", NVS_READONLY, &handle)
    │   └── [失败] 使用默认值返回
    ├── nvs_get_str/u8/u16/u32/blob (逐个配置项)
    │   └── [成功] 覆盖默认值，输出日志
    ├── 范围验证和修正
    └── nvs_close(handle)
```

### 4.3 全局配置访问
```c
// nvs_config.c 不导出全局变量
// main.c 中定义:
nvs_config_t g_nvs_config;

// 被以下模块引用:
// - main.c: 所有初始化参数
// - mock_csi.c: MAC 过滤测试 (extern 声明)
// - wasm_upload.c: 公钥验证 (通过 main.c 传递)
```

---

## 五、依赖与外部交互

### 5.1 ESP-IDF 组件
| 组件 | 用途 |
|------|------|
| `nvs_flash` | NVS 初始化和管理 |
| `nvs` | NVS 读写操作 |
| `esp_log` | 配置覆盖日志 |

### 5.2 NVS 命名空间
```
Namespace: "csi_cfg"
├── Keys (string): ssid, password, target_ip, seed_url, seed_token, zone_name
├── Keys (u8): node_id, hop_count, tdm_slot, tdm_nodes, edge_tier, subk_count, power_duty, wasm_max, wasm_verify, csi_channel
├── Keys (u16): target_port, pres_thresh, fall_thresh, vital_win, vital_int, swarm_hb, swarm_ingest
├── Keys (u32): dwell_ms
└── Keys (blob): chan_list, wasm_pubkey, filter_mac
```

### 5.3 配置工具交互
```
Provisioning Script (Python)
    │
    │ esptool.py write_flash
    │ or
    │ idf.py -p /dev/ttyUSB0 flash_nvs_partition
    ▼
┌─────────────────┐
│ NVS Partition   │
│ (Flash)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ nvs_config_load │
│ (Boot)          │
└─────────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### R1: NVS 磨损
**问题**: NVS 写入次数有限（约 10 万次）  
**影响**: 频繁配置更新可能缩短 Flash 寿命  
**缓解**: 配置主要在 provisioning 时写入，运行时只读

#### R2: 字符串截断
**问题**: `strncpy` 不保证 null 终止（当源字符串过长）  
**缓解**: 代码中显式设置 `cfg->xxx[NVS_CFG_XXX_MAX - 1] = '\0'`

#### R3: 浮点精度损失
**问题**: float 缩放存储损失精度  
**影响**: 阈值设置精度限制为 0.001  
**现状**: 对应用场景足够

#### R4: 配置不一致
**问题**: 部分配置项相互依赖（如 TDM 槽位和节点数）  
**缓解**: 行 325-330 进行一致性检查

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| NVS 命名空间不存在 | 使用全部 Kconfig 默认值 |
| 单个 Key 不存在 | 该项保持默认值 |
| 数值超出范围 | 记录警告，忽略 NVS 值 |
| 字符串过长 | 截断并 null 终止 |
| blob 长度不匹配 | 忽略该配置 |

### 6.3 改进建议

#### I1: 配置版本控制
```c
// 建议添加
#define NVS_CONFIG_VERSION 1

// 在 nvs_config_t 中添加
uint16_t config_version;

// 加载时检查版本，支持迁移
```

#### I2: 配置导出功能
```c
// 建议添加
esp_err_t nvs_config_save(const nvs_config_t *cfg);
esp_err_t nvs_config_export_json(char *buf, size_t buf_len);
```

#### I3: 配置验证 API
```c
// 建议添加
typedef struct {
    bool is_valid;
    char error_msg[128];
} nvs_config_validation_t;

nvs_config_validation_t nvs_config_validate(const nvs_config_t *cfg);
```

#### I4: 配置差异报告
```c
// 建议添加
void nvs_config_diff(const nvs_config_t *cfg, char *buf, size_t buf_len);
// 输出: "ssid: Kconfig='default' NVS='mywifi'"
```

#### I5: 安全擦除
```c
// 建议添加
esp_err_t nvs_config_factory_reset(void);
// 安全擦除敏感字段（密码、token）
```

### 6.4 测试建议
1. **边界值测试**: 测试所有范围边界（0, 最小值, 最大值, 最大值+1）
2. **字符串边界**: 测试 32/33 字符 SSID，64/65 字符密码
3. **blob 测试**: 验证 6 字节信道列表和 32 字节公钥加载
4. **一致性测试**: 验证 TDM 槽位 >= 节点数时的修正

---

## 七、ADR 配置映射

| ADR | 配置项 | NVS Keys |
|-----|--------|----------|
| ADR-029 | 信道跳频 | hop_count, chan_list, dwell_ms, tdm_slot, tdm_nodes |
| ADR-039 | 边缘智能 | edge_tier, pres_thresh, fall_thresh, vital_win, vital_int, subk_count, power_duty |
| ADR-040 | WASM | wasm_max, wasm_verify, wasm_pubkey |
| ADR-050 | OTA 安全 | (在 ota_update.c 中独立管理) |
| ADR-060 | CSI 过滤 | csi_channel, filter_mac |
| ADR-066 | Swarm | seed_url, seed_token, zone_name, swarm_hb, swarm_ingest |
