# esp_wifi.h 研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/test/stubs/esp_wifi.h`
- **大小**: 124 bytes
- **类型**: ESP-IDF WiFi 驱动头文件 Stub

---

## 场景与职责

### 使用场景
此文件是 ESP32 CSI 固件测试框架的一部分，用于在主机（Linux/macOS）环境下进行模糊测试时提供 ESP-IDF WiFi 驱动 API 的兼容层。WiFi 是 ESP32 的核心功能，CSI（Channel State Information）数据采集依赖于 WiFi 硬件，此 stub 允许固件代码在主机上编译而不需要实际的 WiFi 硬件或驱动。

### 核心职责
1. **头文件重定向**: 作为 `esp_wifi.h` 的替代实现，将所有内容重定向到统一的 stubs 头文件 `esp_stubs.h`
2. **防止重复包含**: 使用宏保护 (`ESP_WIFI_H_STUB`) 避免重复包含
3. **编译兼容性**: 确保引用 ESP-IDF WiFi API 的代码能够在主机编译环境中正常编译

---

## 功能点目的

### 1. 宏保护机制
```c
#ifndef ESP_WIFI_H_STUB
#define ESP_WIFI_H_STUB
```
- 防止同一编译单元中重复包含此头文件
- 使用 `ESP_WIFI_H_STUB` 作为唯一标识符，避免与真实 ESP-IDF 的 `ESP_WIFI_H` 冲突

### 2. 统一 Stubs 包含
```c
#include "esp_stubs.h"
```
- 所有实际的 WiFi API 类型和函数都在 `esp_stubs.h` 中集中实现

---

## 具体技术实现

### 关键类型和函数（在 esp_stubs.h 中定义）
```c
/* ---- WiFi API stubs (no-ops) ---- */
typedef int wifi_interface_t;
typedef int wifi_second_chan_t;
#define WIFI_IF_STA  0
#define WIFI_SECOND_CHAN_NONE  0

typedef struct {
    unsigned filter_mask;
} wifi_promiscuous_filter_t;

typedef int wifi_promiscuous_pkt_type_t;
#define WIFI_PROMIS_FILTER_MASK_MGMT 1
#define WIFI_PROMIS_FILTER_MASK_DATA 2

static inline esp_err_t esp_wifi_set_promiscuous(bool en) { 
    (void)en; 
    return ESP_OK; 
}

static inline esp_err_t esp_wifi_set_promiscuous_rx_cb(void *cb) { 
    (void)cb; 
    return ESP_OK; 
}

static inline esp_err_t esp_wifi_set_promiscuous_filter(wifi_promiscuous_filter_t *f) { 
    (void)f; 
    return ESP_OK; 
}

static inline esp_err_t esp_wifi_set_csi_config(wifi_csi_config_t *c) { 
    (void)c; 
    return ESP_OK; 
}

static inline esp_err_t esp_wifi_set_csi_rx_cb(void *cb, void *ctx) { 
    (void)cb; 
    (void)ctx; 
    return ESP_OK; 
}

static inline esp_err_t esp_wifi_set_csi(bool en) { 
    (void)en; 
    return ESP_OK; 
}

static inline esp_err_t esp_wifi_set_channel(uint8_t ch, wifi_second_chan_t sc) { 
    (void)ch; 
    (void)sc; 
    return ESP_OK; 
}

static inline esp_err_t esp_wifi_80211_tx(wifi_interface_t ifx, const void *b, 
                                           int len, bool en) { 
    (void)ifx; 
    (void)b; 
    (void)len; 
    (void)en; 
    return ESP_OK; 
}

static inline esp_err_t esp_wifi_sta_get_ap_info(wifi_ap_record_t *ap) { 
    (void)ap; 
    return ESP_FAIL; 
}

static inline const char *esp_err_to_name(esp_err_t code) { 
    (void)code; 
    return "STUB"; 
}
```

### 函数说明

| 函数 | ESP-IDF 功能 | Stub 行为 |
|-----|-------------|----------|
| `esp_wifi_set_promiscuous()` | 设置混杂模式 | 返回 ESP_OK |
| `esp_wifi_set_promiscuous_rx_cb()` | 设置混杂模式接收回调 | 返回 ESP_OK |
| `esp_wifi_set_promiscuous_filter()` | 设置混杂模式过滤器 | 返回 ESP_OK |
| `esp_wifi_set_csi_config()` | 配置 CSI 参数 | 返回 ESP_OK |
| `esp_wifi_set_csi_rx_cb()` | 设置 CSI 接收回调 | 返回 ESP_OK |
| `esp_wifi_set_csi()` | 启用/禁用 CSI | 返回 ESP_OK |
| `esp_wifi_set_channel()` | 设置 WiFi 信道 | 返回 ESP_OK |
| `esp_wifi_80211_tx()` | 发送 802.11 帧（NDP）| 返回 ESP_OK |
| `esp_wifi_sta_get_ap_info()` | 获取连接的 AP 信息 | 返回 ESP_FAIL |
| `esp_err_to_name()` | 错误码转字符串 | 返回 "STUB" |

### 包含关系图
```
esp_wifi.h (stub)
    └── esp_stubs.h (统一实现)
        ├── wifi_interface_t, wifi_second_chan_t 类型
        ├── WIFI_IF_STA, WIFI_SECOND_CHAN_NONE 宏
        ├── wifi_promiscuous_filter_t 结构体
        ├── wifi_promiscuous_pkt_type_t 类型
        ├── WiFi 过滤器掩码宏
        └── esp_wifi_* 内联函数
```

---

## 关键代码路径与文件引用

### 被以下文件引用
| 文件路径 | 引用方式 | 用途 |
|---------|---------|------|
| `firmware/esp32-csi-node/test/fuzz_csi_serialize.c` | 间接通过 `esp_stubs.h` | CSI 序列化测试 |
| `firmware/esp32-csi-node/test/fuzz_edge_enqueue.c` | 间接通过 `esp_stubs.h` | Edge 处理测试 |
| `firmware/esp32-csi-node/test/fuzz_nvs_config.c` | 间接通过 `esp_stubs.h` | NVS 配置测试 |
| `firmware/esp32-csi-node/main/csi_collector.c` | 通过 stub 重定向 | CSI 采集实现 |

### 固件中的实际使用
在真实固件 `csi_collector.c` 中，WiFi API 的典型使用：
```c
// 初始化 CSI 采集
esp_wifi_set_promiscuous(true);
esp_wifi_set_promiscuous_rx_cb(promiscuous_callback);

wifi_promiscuous_filter_t filter = {
    .filter_mask = WIFI_PROMIS_FILTER_MASK_MGMT | WIFI_PROMIS_FILTER_MASK_DATA
};
esp_wifi_set_promiscuous_filter(&filter);

wifi_csi_config_t csi_config = {
    .lltf_en = 1,
    .htltf_en = 1,
    .stbc_htltf2_en = 1,
    .ltf_merge_en = 1,
    .channel_filter_en = 0,
    .manu_scale = 0,
    .shift = 0
};
esp_wifi_set_csi_config(&csi_config);
esp_wifi_set_csi_rx_cb(csi_callback, NULL);
esp_wifi_set_csi(true);
```

### CSI 数据采集流程
```
csi_collector_init()
    ├── esp_wifi_set_promiscuous(true)
    ├── esp_wifi_set_promiscuous_rx_cb(promisc_cb)
    ├── esp_wifi_set_promiscuous_filter(&filter)
    ├── esp_wifi_set_csi_config(&csi_config)
    ├── esp_wifi_set_csi_rx_cb(csi_callback, NULL)
    └── esp_wifi_set_csi(true)
        └── 在真实设备上开始接收 CSI 数据
        └── 在 fuzz 测试中所有调用返回 ESP_OK
```

---

## 依赖与外部交互

### 直接依赖
| 依赖项 | 路径 | 说明 |
|-------|------|------|
| esp_stubs.h | `firmware/esp32-csi-node/test/stubs/esp_stubs.h` | 统一 stubs 实现 |

### 被依赖方
- 所有使用 WiFi API 的模糊测试目标文件
- 固件主代码中的 CSI 采集模块

---

## 风险、边界与改进建议

### 当前风险

#### 1. 回调函数永不调用
```c
static inline esp_err_t esp_wifi_set_csi_rx_cb(void *cb, void *ctx) { 
    (void)cb;  // 回调被忽略
    (void)ctx; 
    return ESP_OK; 
}
```
- 固件注册的 CSI 回调在 fuzz 测试中永远不会被调用
- 无法测试回调函数内部的逻辑

#### 2. 无状态验证
```c
// 即使未启用混杂模式，设置 CSI 也返回成功
esp_wifi_set_csi(true);  // 直接返回 ESP_OK
```
- 不验证 API 调用顺序（如应先启用混杂模式再启用 CSI）
- 无法检测非法的 API 使用模式

#### 3. 信道值未验证
```c
static inline esp_err_t esp_wifi_set_channel(uint8_t ch, wifi_second_chan_t sc) { 
    (void)ch;  // 任何值都被接受
    (void)sc; 
    return ESP_OK; 
}
```
- 无效信道号（如 0 或 255）也返回成功
- 真实 ESP-IDF 会拒绝无效信道

#### 4. NDP 发送模拟不完整
```c
static inline esp_err_t esp_wifi_80211_tx(wifi_interface_t ifx, const void *b, 
                                           int len, bool en) { 
    // 不验证帧内容
    return ESP_OK; 
}
```
- 用于 ADR-029 的 NDP 帧发送无法验证
- 不检查帧格式是否正确

### 边界条件

| 边界条件 | 当前行为 | 真实 ESP-IDF 行为 |
|---------|---------|------------------|
| 未初始化 WiFi | 所有调用返回成功 | 可能返回 ESP_ERR_WIFI_NOT_INIT |
| 无效信道 (0, 15-35, >177) | 返回成功 | 返回 ESP_ERR_INVALID_ARG |
| NULL 回调指针 | 返回成功 | 可能返回 ESP_ERR_INVALID_ARG |
| 超大帧长度 | 返回成功 | 可能返回错误 |

### 改进建议

#### 1. 添加基本参数验证
```c
static inline esp_err_t esp_wifi_set_channel(uint8_t ch, wifi_second_chan_t sc) { 
    (void)sc;
    // 验证 2.4GHz (1-14) 或 5GHz (36-177) 信道
    if ((ch >= 1 && ch <= 14) || (ch >= 36 && ch <= 177)) {
        return ESP_OK;
    }
    return ESP_ERR_INVALID_ARG;
}
```

#### 2. 模拟回调调用（可选）
```c
#ifdef STUB_CALL_CSI_CALLBACK
static void *s_csi_cb = NULL;
static void *s_csi_ctx = NULL;

static inline esp_err_t esp_wifi_set_csi_rx_cb(void *cb, void *ctx) {
    s_csi_cb = cb;
    s_csi_ctx = ctx;
    return ESP_OK;
}

// 在 fuzz 测试中手动触发回调
void stub_trigger_csi_callback(wifi_csi_info_t *info) {
    if (s_csi_cb) {
        ((void(*)(void*, void*))s_csi_cb)(s_csi_ctx, info);
    }
}
#endif
```

#### 3. 添加 WiFi 状态追踪
```c
#ifdef STUB_TRACK_WIFI_STATE
static struct {
    bool promiscuous;
    bool csi_enabled;
    uint8_t channel;
} s_wifi_state;

static inline esp_err_t esp_wifi_set_promiscuous(bool en) {
    s_wifi_state.promiscuous = en;
    return ESP_OK;
}

static inline esp_err_t esp_wifi_set_csi(bool en) {
    if (en && !s_wifi_state.promiscuous) {
        return ESP_ERR_INVALID_STATE;  // 需要先启用混杂模式
    }
    s_wifi_state.csi_enabled = en;
    return ESP_OK;
}
#endif
```

#### 4. 验证 NDP 帧格式
```c
static inline esp_err_t esp_wifi_80211_tx(wifi_interface_t ifx, const void *b, 
                                           int len, bool en) {
    (void)ifx; (void)en;
#ifdef STUB_VALIDATE_NDP
    // 验证是否为有效的 NDP 帧
    if (len < 24) return ESP_ERR_INVALID_ARG;
    const uint8_t *frame = b;
    // 检查帧控制字段
    if ((frame[0] & 0x0C) != 0x04) {  // 不是空数据帧
        return ESP_ERR_INVALID_ARG;
    }
#endif
    return ESP_OK;
}
```

---

## 总结

`esp_wifi.h` stub 是一个简单的重定向头文件，将所有 WiFi API 委托给 `esp_stubs.h` 中的 no-op 实现。这种设计允许 CSI 相关代码在主机上编译，但存在明显的功能限制：

主要限制：
- WiFi 回调永远不会被调用
- 不验证 API 调用顺序和参数
- 无法模拟真实的 CSI 数据流

适用场景：
- 测试不依赖 WiFi 回调的纯数据处理逻辑
- 验证 CSI 序列化/反序列化代码
- 编译时检查 API 使用正确性

不适用场景：
- 测试 CSI 回调处理逻辑
- 验证 WiFi 配置顺序依赖
- 模拟真实 CSI 数据流

对于需要更真实 WiFi 模拟的测试，建议添加可选的回调触发和状态验证机制。
