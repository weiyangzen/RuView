# nvs_config.c 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/nvs_config.c`
- **大小**: 12,177 bytes
- **所属模块**: ESP32-S3 CSI Node - 非易失性存储配置
- **架构标准**: ADR-029, ADR-039, ADR-040, ADR-060, ADR-066

---

## 1. 场景与职责

### 1.1 核心定位
`nvs_config.c` 实现了**运行时配置管理系统**，通过 ESP-IDF 的 NVS（Non-Volatile Storage）机制，允许在编译后动态修改设备配置，实现"一次编译，多处部署"的运维模式。

### 1.2 运行场景

| 场景 | 描述 |
|------|------|
| **工厂出货** | 使用 Kconfig 默认值，设备首次启动 |
| **现场配置** | 通过 provisioning 脚本写入 NVS |
| **OTA 更新** | 远程修改配置，无需重新刷机 |
| **批量部署** | 相同固件，不同 NVS 配置 |
| **配置回滚** | 删除 NVS 键值恢复默认值 |

### 1.3 关键职责

1. **配置分层**: Kconfig 默认值 → NVS 覆盖值
2. **类型安全**: 支持字符串、整数、blob 等多种数据类型
3. **范围校验**: 验证 NVS 值在有效范围内
4. **向后兼容**: 新增配置项有合理默认值
5. **安全敏感**: WiFi 密码、OTA PSK 安全存储

---

## 2. 功能点目的

### 2.1 配置命名空间

```c
#define NVS_NAMESPACE "csi_cfg"
```

**设计考量**:
- 专用命名空间避免与其他应用冲突
- 便于批量导出/导入配置

### 2.2 配置项分类

| 类别 | 配置项 | ADR | 说明 |
|------|--------|-----|------|
| **网络** | ssid, password, target_ip, target_port | - | WiFi 和聚合器配置 |
| **节点** | node_id | - | 设备唯一标识 |
| **信道** | hop_count, chan_list, dwell_ms | ADR-029 | 多频信道跳变 |
| **TDM** | tdm_slot, tdm_nodes | ADR-029/031 | 时分多址 |
| **边缘** | edge_tier, pres_thresh, fall_thresh, vital_window, vital_int, subk_count, power_duty | ADR-039 | 边缘智能 |
| **WASM** | wasm_max, wasm_verify, wasm_pubkey | ADR-040 | 可编程感知 |
| **CSI** | csi_channel, filter_mac | ADR-060 | CSI 覆盖和过滤 |
| **Swarm** | seed_url, seed_token, zone_name, swarm_hb, swarm_ingest | ADR-066 | 集群协调 |

### 2.3 配置加载策略

```
加载流程:
1. 设置 Kconfig 默认值
2. 尝试打开 NVS 命名空间 "csi_cfg"
3. 如果失败: 使用默认值，记录日志
4. 如果成功: 逐个读取 NVS 键值
5. 对每个键值:
   - 读取成功: 覆盖默认值，记录日志
   - 范围无效: 记录警告，保留默认值
6. 关闭 NVS 句柄
7. 验证交叉约束 (如 tdm_slot < tdm_nodes)
```

### 2.4 类型映射

| 配置类型 | C 类型 | NVS 函数 | 存储方式 |
|----------|--------|----------|----------|
| 字符串 | char[] | `nvs_get_str` | 可变长度 |
| 8位整数 | uint8_t | `nvs_get_u8` | 1 byte |
| 16位整数 | uint16_t | `nvs_get_u16` | 2 bytes |
| 32位整数 | uint32_t | `nvs_get_u32` | 4 bytes |
| 浮点数 | float | `nvs_get_u16` + 缩放 | 2 bytes (×1000) |
| 二进制 | uint8_t[] | `nvs_get_blob` | 固定长度 |

**浮点数存储**:
```c
// 存储: uint16_t (value * 1000)
// 读取: float = u16_value / 1000.0f

// 示例: fall_thresh = 15.0
// NVS 存储: 15000 (0x3A98)
// 精度: 0.001
```

---

## 3. 具体技术实现

### 3.1 核心函数 (`nvs_config_load`)

```c
void nvs_config_load(nvs_config_t *cfg)
{
    // 1. 参数校验
    if (cfg == NULL) { ESP_LOGE(...); return; }
    
    // 2. 加载 Kconfig 默认值
    strncpy(cfg->wifi_ssid, CONFIG_CSI_WIFI_SSID, NVS_CFG_SSID_MAX - 1);
    cfg->target_port = (uint16_t)CONFIG_CSI_TARGET_PORT;
    // ... 更多默认值
    
    // 3. ADR-029: 信道跳变默认值
    cfg->channel_hop_count = 1;
    cfg->channel_list[0] = (uint8_t)CONFIG_CSI_WIFI_CHANNEL;
    cfg->dwell_ms = 50;
    
    // 4. ADR-039: 边缘智能默认值
    cfg->edge_tier = 2;
    cfg->fall_thresh = 15.0f;
    // ...
    
    // 5. 尝试打开 NVS
    nvs_handle_t handle;
    esp_err_t err = nvs_open("csi_cfg", NVS_READONLY, &handle);
    if (err != ESP_OK) {
        ESP_LOGI(TAG, "No NVS config found, using compiled defaults");
        return;
    }
    
    // 6. 逐个读取 NVS 覆盖值
    // WiFi SSID
    len = sizeof(buf);
    if (nvs_get_str(handle, "ssid", buf, &len) == ESP_OK && len > 1) {
        strncpy(cfg->wifi_ssid, buf, NVS_CFG_SSID_MAX - 1);
        ESP_LOGI(TAG, "NVS override: ssid=%s", cfg->wifi_ssid);
    }
    
    // ... 更多配置项
    
    // 7. 验证交叉约束
    if (cfg->tdm_slot_index >= cfg->tdm_node_count) {
        ESP_LOGW(TAG, "tdm_slot_index >= tdm_node_count, clamping to 0");
        cfg->tdm_slot_index = 0;
    }
    
    nvs_close(handle);
}
```

### 3.2 范围校验示例

```c
// 信道跳变数量: 1-6
uint8_t hop_count_val;
if (nvs_get_u8(handle, "hop_count", &hop_count_val) == ESP_OK) {
    if (hop_count_val >= 1 && hop_count_val <= NVS_CFG_HOP_MAX) {
        cfg->channel_hop_count = hop_count_val;
    } else {
        ESP_LOGW(TAG, "NVS hop_count=%u out of range [1..%u], ignored", ...);
    }
}

// 驻留时间: >= 10ms
uint32_t dwell_val;
if (nvs_get_u32(handle, "dwell_ms", &dwell_val) == ESP_OK) {
    if (dwell_val >= 10) {
        cfg->dwell_ms = dwell_val;
    } else {
        ESP_LOGW(TAG, "NVS dwell_ms=%lu too small, ignored", ...);
    }
}

// 边缘层级: 0-2
uint8_t edge_tier_val;
if (nvs_get_u8(handle, "edge_tier", &edge_tier_val) == ESP_OK) {
    if (edge_tier_val <= 2) {
        cfg->edge_tier = edge_tier_val;
    }
}
```

### 3.3 特殊配置处理

#### WASM 公钥加载 (ADR-040)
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

#### MAC 地址过滤 (ADR-060)
```c
size_t mac_len = 6;
if (nvs_get_blob(handle, "filter_mac", cfg->filter_mac, &mac_len) == ESP_OK 
    && mac_len == 6) 
{
    cfg->filter_mac_set = 1;
    ESP_LOGI(TAG, "NVS override: filter_mac=%02x:%02x:%02x:%02x:%02x:%02x", ...);
}
```

#### Swarm 桥接 (ADR-066)
```c
// URL: 空表示禁用
len = sizeof(cfg->seed_url);
if (nvs_get_str(handle, "seed_url", cfg->seed_url, &len) != ESP_OK) {
    cfg->seed_url[0] = '\0';  // 禁用
}

// Token: 空字符串
len = sizeof(cfg->seed_token);
if (nvs_get_str(handle, "seed_token", cfg->seed_token, &len) != ESP_OK) {
    cfg->seed_token[0] = '\0';
}

// 区域名: 默认值 "default"
len = sizeof(cfg->zone_name);
if (nvs_get_str(handle, "zone_name", cfg->zone_name, &len) != ESP_OK) {
    strncpy(cfg->zone_name, "default", sizeof(cfg->zone_name) - 1);
}

// 心跳间隔: 默认 30 秒
if (nvs_get_u16(handle, "swarm_hb", &cfg->swarm_heartbeat_sec) != ESP_OK) {
    cfg->swarm_heartbeat_sec = 30;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
nvs_config.c
├── 头文件包含 (L9-15)
├── 日志标签定义 (L17)
├── nvs_config_load() 函数 (L19-333)
│   ├── 参数校验 (L21-24)
│   ├── Kconfig 默认值 (L26-81)
│   │   ├── 网络配置 (L27-41)
│   │   ├── ADR-029 信道/TDM (L43-52)
│   │   ├── ADR-039 边缘智能 (L54-81)
│   │   ├── ADR-040 WASM (L83-92)
│   │   └── ADR-060 CSI (L94-97)
│   ├── NVS 读取 (L99-323)
│   │   ├── 打开命名空间 (L101-105)
│   │   ├── WiFi 配置 (L110-124)
│   │   ├── 目标地址 (L126-139)
│   │   ├── 节点 ID (L141-146)
│   │   ├── 信道跳变 (L148-169)
│   │   ├── TDM (L182-198)
│   │   ├── 边缘智能 (L200-253)
│   │   ├── WASM (L255-283)
│   │   ├── CSI 覆盖 (L285-303)
│   │   └── Swarm (L305-323)
│   └── 交叉验证 (L325-330)
```

### 4.2 NVS 键值表

| 键名 | 类型 | 范围 | 默认值来源 | ADR |
|------|------|------|------------|-----|
| ssid | string | 1-32 字节 | CONFIG_CSI_WIFI_SSID | - |
| password | string | 0-64 字节 | CONFIG_CSI_WIFI_PASSWORD | - |
| target_ip | string | 1-15 字节 | CONFIG_CSI_TARGET_IP | - |
| target_port | u16 | 1-65535 | CONFIG_CSI_TARGET_PORT | - |
| node_id | u8 | 0-255 | CONFIG_CSI_NODE_ID | - |
| hop_count | u8 | 1-6 | 1 | ADR-029 |
| chan_list | blob | 1-6 字节 | [CONFIG_CSI_WIFI_CHANNEL] | ADR-029 |
| dwell_ms | u32 | >= 10 | 50 | ADR-029 |
| tdm_slot | u8 | 0-255 | 0 | ADR-031 |
| tdm_nodes | u8 | >= 1 | 1 | ADR-031 |
| edge_tier | u8 | 0-2 | 2 | ADR-039 |
| pres_thresh | u16 | ×1000 | 0 | ADR-039 |
| fall_thresh | u16 | ×1000 | 15000 | ADR-039 |
| vital_win | u16 | 32-256 | 256 | ADR-039 |
| vital_int | u16 | >= 100 | 1000 | ADR-039 |
| subk_count | u8 | 1-32 | 8 | ADR-039 |
| power_duty | u8 | 10-100 | 100 | ADR-039 |
| wasm_max | u8 | 1-8 | 4 | ADR-040 |
| wasm_verify | u8 | 0-1 | 1 | ADR-040 |
| wasm_pubkey | blob | 32 字节 | 空 | ADR-040 |
| csi_channel | u8 | 1-14, 36-177 | 0 | ADR-060 |
| filter_mac | blob | 6 字节 | 空 | ADR-060 |
| seed_url | string | 0-63 字节 | 空 | ADR-066 |
| seed_token | string | 0-63 字节 | 空 | ADR-066 |
| zone_name | string | 0-15 字节 | "default" | ADR-066 |
| swarm_hb | u16 | >= 1 | 30 | ADR-066 |
| swarm_ingest | u16 | >= 1 | 5 | ADR-066 |

### 4.3 依赖关系

```
nvs_config.c
├── 依赖的头文件
│   ├── "nvs_config.h"      (结构定义)
│   ├── <string.h>          (strncpy, memset)
│   ├── "esp_log.h"         (日志)
│   ├── "nvs_flash.h"       (NVS 初始化)
│   ├── "nvs.h"             (NVS 操作)
│   └── "sdkconfig.h"       (Kconfig 宏)
├── 被依赖的模块
│   ├── main.c              (全局 g_nvs_config)
│   ├── wasm_upload.c       (访问 wasm_pubkey)
│   └── 所有需要配置的模块
```

---

## 5. 依赖与外部交互

### 5.1 外部全局变量

```c
// main.c 中定义
extern nvs_config_t g_nvs_config;

// wasm_upload.c 中访问
// - g_nvs_config.wasm_pubkey[32]
// - g_nvs_config.wasm_pubkey_valid
// - g_nvs_config.wasm_verify
```

### 5.2 配置使用矩阵

| 配置项 | 使用模块 | 用途 |
|--------|----------|------|
| wifi_ssid/password | main.c | WiFi 连接 |
| target_ip/port | stream_sender.c | UDP 目标 |
| node_id | 所有模块 | 设备标识 |
| channel_hop_count/list/dwell_ms | csi_collector.c | 信道跳变 |
| edge_tier | edge_processing.c | 处理层级 |
| wasm_max/verify/pubkey | wasm_runtime.c, wasm_upload.c | WASM 安全 |
| seed_url/token | swarm_bridge.c | 集群协调 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 等级 | 描述 | 缓解 |
|------|------|------|------|
| NVS 损坏 | 中 | 断电导致 NVS 损坏 | ESP-IDF 自动恢复 |
| 配置冲突 | 中 | 交叉约束未满足 | 启动时验证并修正 |
| 敏感信息泄露 | 高 | WiFi 密码明文存储 | 生产环境使用加密 NVS |
| 配置漂移 | 低 | 多设备配置不一致 | 配置管理工具 |

### 6.2 边界条件

1. **字符串截断**
   ```c
   strncpy(dst, src, MAX_LEN - 1);
   dst[MAX_LEN - 1] = '\0';  // 确保终止
   ```

2. **浮点精度损失**
   ```c
   // 存储: 15.0 -> 15000 (u16)
   // 读取: 15000 / 1000.0f = 15.0
   // 精度: 0.001，足够用于阈值
   ```

3. **Blob 长度验证**
   ```c
   size_t len = expected_len;
   if (nvs_get_blob(handle, key, buf, &len) == ESP_OK && len == expected_len)
   ```

### 6.3 改进建议

#### 高优先级

1. **配置版本控制**
   ```c
   typedef struct {
       uint16_t config_version;  // 新增
       // ... 现有字段
   } nvs_config_t;
   
   // 加载时检查版本，必要时迁移
   if (cfg->config_version < CURRENT_CONFIG_VERSION) {
       migrate_config(cfg);
   }
   ```

2. **配置校验和**
   ```c
   // 添加 CRC32 校验，检测 NVS 损坏
   uint32_t config_crc;
   if (nvs_get_u32(handle, "config_crc", &config_crc) == ESP_OK) {
       if (calculate_crc(cfg) != config_crc) {
           ESP_LOGE(TAG, "Config CRC mismatch, using defaults");
           load_defaults(cfg);
       }
   }
   ```

#### 中优先级

3. **配置保存 API**
   ```c
   // 当前: 只读加载
   // 建议: 支持运行时保存
   esp_err_t nvs_config_save(const nvs_config_t *cfg);
   esp_err_t nvs_config_set_string(const char *key, const char *value);
   ```

4. **配置导入导出**
   ```c
   // JSON 格式配置
   esp_err_t nvs_config_export_json(char *buf, size_t buf_len);
   esp_err_t nvs_config_import_json(const char *json);
   ```

#### 低优先级

5. **配置热重载**
   ```c
   // 无需重启应用新配置
   void nvs_config_reload(void);
   
   // 注册变更回调
   typedef void (*config_change_cb_t)(const char *key);
   void nvs_config_register_callback(config_change_cb_t cb);
   ```

6. **配置加密**
   ```c
   // 敏感字段加密存储
   #ifdef CONFIG_NVS_ENCRYPTION
   esp_err_t nvs_config_load_secure(nvs_config_t *cfg);
   #endif
   ```

### 6.4 测试覆盖建议

| 测试场景 | 验证点 |
|----------|--------|
| 首次启动 | 使用 Kconfig 默认值 |
| NVS 覆盖 | 每个配置项正确覆盖 |
| 范围超限 | 警告日志，保留默认值 |
| 交叉约束 | tdm_slot >= tdm_nodes 时自动修正 |
| NVS 损坏 | 优雅降级到默认值 |
| 字符串截断 | 超长 SSID 正确截断 |

---

## 7. 与架构决策的关联

### 7.1 ADR-029 信道跳变

```c
// 配置项
uint8_t  channel_hop_count;
uint8_t  channel_list[NVS_CFG_HOP_MAX];  // 最多 6 信道
uint32_t dwell_ms;
uint8_t  tdm_slot_index;
uint8_t  tdm_node_count;
```

### 7.2 ADR-039 边缘智能

```c
// 配置项
uint8_t  edge_tier;           // 0=raw, 1=basic, 2=full
float    presence_thresh;     // 0 = auto-calibrate
float    fall_thresh;         // rad/s²
uint16_t vital_window;        // 相位历史窗口
uint16_t vital_interval_ms;   // 生命体征上报间隔
uint8_t  top_k_count;         // 追踪的子载波数
uint8_t  power_duty;          // 功耗占空比
```

### 7.3 ADR-040 WASM 可编程感知

```c
// 配置项
uint8_t  wasm_max_modules;    // 1-8
uint8_t  wasm_verify;         // 0/1
uint8_t  wasm_pubkey[32];     // Ed25519 公钥
uint8_t  wasm_pubkey_valid;   // 加载标志
```

### 7.4 ADR-060 CSI 覆盖和过滤

```c
// 配置项
uint8_t  csi_channel;         // 0 = auto-detect
uint8_t  filter_mac[6];       // 过滤的 MAC
uint8_t  filter_mac_set;      // 启用标志
```

### 7.5 ADR-066 Swarm 桥接

```c
// 配置项
char     seed_url[64];        // Seed 服务地址
char     seed_token[64];      // Bearer Token
char     zone_name[16];       // 区域名称
uint16_t swarm_heartbeat_sec; // 心跳间隔
uint16_t swarm_ingest_sec;    // 向量上报间隔
```
