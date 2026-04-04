# esp_stubs.h 研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/test/stubs/esp_stubs.h`
- **大小**: 6698 bytes (190 行)
- **类型**: ESP-IDF Stubs 统一头文件

---

## 场景与职责

### 使用场景
此文件是 ESP32 CSI 固件主机端模糊测试（fuzz testing）的核心头文件，集中定义了所有 ESP-IDF 类型、宏和函数 stubs。它是整个 stubs 系统的中心枢纽，其他 stub 头文件（如 `esp_err.h`, `esp_log.h` 等）都重定向到此文件。

### 核心职责
1. **类型定义**: 提供 ESP-IDF 核心类型（`esp_err_t`, `wifi_csi_info_t` 等）
2. **宏定义**: 实现 ESP-IDF 宏（`ESP_LOGI`, `ESP_OK`, `pdMS_TO_TICKS` 等）
3. **函数声明**: 声明 stub 函数（`esp_timer_get_time`, `stream_sender_send` 等）
4. **配置默认值**: 提供 Kconfig 配置的默认值
5. **编译保护**: 定义 `CONFIG_ESP_WIFI_CSI_ENABLED` 等编译时开关

---

## 功能点目的

### 1. 错误码系统 (esp_err.h)
```c
typedef int esp_err_t;
#define ESP_OK          0
#define ESP_FAIL        (-1)
#define ESP_ERR_NO_MEM      0x101
#define ESP_ERR_INVALID_ARG 0x102
#define ESP_ERR_NOT_FOUND   0x105
```
**目的**: 提供 ESP-IDF 错误码类型和常用错误值。

### 2. 日志系统 (esp_log.h)
```c
#define ESP_LOGI(tag, fmt, ...)  ((void)0)
#define ESP_LOGW(tag, fmt, ...)  ((void)0)
#define ESP_LOGE(tag, fmt, ...)  ((void)0)
#define ESP_LOGD(tag, fmt, ...)  ((void)0)
#define ESP_ERROR_CHECK(x)       ((void)(x))
```
**目的**: 在主机端禁用日志输出，避免 I/O 干扰 fuzz 测试。

### 3. 定时器系统 (esp_timer.h)
```c
typedef void *esp_timer_handle_t;
typedef void (*esp_timer_cb_t)(void *arg);
typedef struct {
    esp_timer_cb_t callback;
    void          *arg;
    const char    *name;
} esp_timer_create_args_t;

int64_t esp_timer_get_time(void);
```
**目的**: 提供软件定时器类型和获取时间的函数声明。

### 4. WiFi CSI 类型 (esp_wifi_types.h)
```c
typedef struct {
    signed   rssi        : 8;
    unsigned channel     : 4;
    unsigned noise_floor : 8;
    unsigned rx_ant      : 2;
    unsigned _pad        : 10;
} wifi_pkt_rx_ctrl_t;

typedef struct {
    wifi_pkt_rx_ctrl_t rx_ctrl;
    uint8_t            mac[6];
    int16_t            len;
    int8_t            *buf;
} wifi_csi_info_t;
```
**目的**: 定义 CSI 数据结构，这是 fuzz 测试的核心输入类型。

### 5. Kconfig 默认值
```c
#ifndef CONFIG_CSI_NODE_ID
#define CONFIG_CSI_NODE_ID  1
#endif
#ifndef CONFIG_CSI_WIFI_CHANNEL
#define CONFIG_CSI_WIFI_CHANNEL  6
#endif
// ... 更多配置
```
**目的**: 在没有真实 sdkconfig 时提供编译所需的默认值。

### 6. FreeRTOS Stubs
```c
#define pdMS_TO_TICKS(x) ((x))
#define pdPASS  1
typedef int BaseType_t;

static inline int xPortGetCoreID(void) { return 0; }
static inline void vTaskDelay(uint32_t ticks) { (void)ticks; }
```
**目的**: 模拟 FreeRTOS API，支持多核代码在单核主机上运行。

### 7. WiFi API Stubs
```c
static inline esp_err_t esp_wifi_set_promiscuous(bool en) { (void)en; return ESP_OK; }
static inline esp_err_t esp_wifi_set_csi_rx_cb(void *cb, void *ctx) { (void)cb; (void)ctx; return ESP_OK; }
// ... 更多 WiFi API
```
**目的**: 提供 WiFi 配置函数的 no-op 实现。

### 8. NVS Stubs
```c
typedef uint32_t nvs_handle_t;
#define NVS_READONLY 0
static inline esp_err_t nvs_open(const char *ns, int mode, nvs_handle_t *h) { return ESP_FAIL; }
// ... 更多 NVS API
```
**目的**: 模拟非易失性存储 API，fuzz 测试中 NVS 操作总是失败。

---

## 具体技术实现

### 关键数据结构

#### CSI 信息结构
```c
typedef struct {
    wifi_pkt_rx_ctrl_t rx_ctrl;  // 接收控制信息
    uint8_t            mac[6];   // 源 MAC 地址
    int16_t            len;      // I/Q 缓冲区长度（字节）
    int8_t            *buf;      // I/Q 数据指针
} wifi_csi_info_t;
```

#### WiFi 接收控制结构（位域）
```c
typedef struct {
    signed   rssi        : 8;     // 信号强度（-128 到 127 dBm）
    unsigned channel     : 4;     // 信道号（0-15）
    unsigned noise_floor : 8;     // 噪声底（dBm）
    unsigned rx_ant      : 2;     // 接收天线
    unsigned _pad        : 10;    // 填充对齐
} wifi_pkt_rx_ctrl_t;
```
**总大小**: 32 位（4 字节），紧凑打包。

#### CSI 配置结构
```c
typedef struct {
    int lltf_en;           // 长训练字段使能
    int htltf_en;          // HT 长训练字段使能
    int stbc_htltf2_en;    // STBC HT-LTF2 使能
    int ltf_merge_en;      // LTF 合并使能
    int channel_filter_en; // 信道滤波使能
    int manu_scale;        // 手动缩放
    int shift;             // 移位值
} wifi_csi_config_t;
```

### 关键宏定义

| 宏 | 值 | 说明 |
|---|-----|------|
| `CSI_MAGIC` | `0xC5110001` | ADR-018 帧魔数 |
| `CSI_HEADER_SIZE` | `20` | 帧头大小 |
| `CSI_MAX_FRAME_SIZE` | `CSI_HEADER_SIZE + 4*256*2` | 最大帧大小 |
| `EDGE_RING_SLOTS` | `16` | SPSC 环形缓冲区槽数 |
| `EDGE_MAX_IQ_BYTES` | `1024` | 每槽最大 I/Q 字节数 |

### 内联函数实现模式
```c
static inline esp_err_t esp_timer_create(const esp_timer_create_args_t *args, 
                                          esp_timer_handle_t *h) {
    (void)args; 
    if (h) *h = (void *)1;  // 返回非空句柄
    return ESP_OK;
}
```
**模式特点**:
- 使用 `(void)param` 消除未使用参数警告
- 返回成功状态（`ESP_OK`）
- 对输出指针提供最小化有效值

---

## 关键代码路径与文件引用

### 包含关系图
```
esp_stubs.h (中心枢纽)
    ├── 标准 C 头文件
    │   ├── <stdint.h>
    │   ├── <stddef.h>
    │   ├── <stdbool.h>
    │   ├── <stdio.h>
    │   └── <string.h>
    ├── 被以下 stub 头文件包含/重定向
    │   ├── esp_err.h ──┐
    │   ├── esp_log.h ──┤
    │   ├── esp_timer.h─┤
    │   ├── esp_wifi.h ─┤
    │   ├── esp_wifi_types.h ─┤
    │   ├── nvs.h ──────┤── 都重定向到 esp_stubs.h
    │   ├── nvs_flash.h─┤
    │   ├── sdkconfig.h─┤
    │   └── freertos/*.h┘
    └── 被 fuzz 测试直接包含
        ├── fuzz_csi_serialize.c
        ├── fuzz_edge_enqueue.c
        └── fuzz_nvs_config.c
```

### 被引用文件详情

| 引用文件 | 引用方式 | 使用内容 |
|---------|---------|---------|
| `fuzz_csi_serialize.c` | `#include "esp_stubs.h"` | `wifi_csi_info_t`, `ESP_OK` |
| `fuzz_edge_enqueue.c` | `#include "esp_stubs.h"` | `esp_timer_get_time`, `uint32_t` |
| `fuzz_nvs_config.c` | `#include "esp_stubs.h"` | 基础类型和宏 |
| `esp_stubs.c` | `#include "esp_stubs.h"` | 函数声明 |
| `csi_collector.c` | 通过 stub 重定向 | `wifi_csi_info_t`, WiFi API |
| `edge_processing.c` | 通过 stub 重定向 | FreeRTOS API, 定时器 API |

---

## 依赖与外部交互

### 直接依赖
| 依赖项 | 类型 | 说明 |
|-------|------|------|
| `<stdint.h>` | 系统头文件 | 固定宽度整数类型 |
| `<stddef.h>` | 系统头文件 | `size_t`, `NULL` |
| `<stdbool.h>` | 系统头文件 | `bool`, `true`, `false` |
| `<stdio.h>` | 系统头文件 | 标准 I/O（主要用于类型）|
| `<string.h>` | 系统头文件 | 内存操作 |

### 被依赖方（下游）
| 下游 | 依赖内容 |
|-----|---------|
| 所有 fuzz 测试文件 | 完整 ESP-IDF 环境 |
| `esp_stubs.c` | 函数声明和类型 |
| 固件主代码（通过 stubs）| ESP-IDF API |

---

## 风险、边界与改进建议

### 当前风险

#### 1. 位域布局依赖
```c
typedef struct {
    signed   rssi        : 8;
    unsigned channel     : 4;
    // ...
} wifi_pkt_rx_ctrl_t;
```
**风险**: C 标准不确定位域布局，不同编译器可能产生不同内存布局。

#### 2. 配置值硬编码
```c
#define CONFIG_CSI_NODE_ID  1
#define CONFIG_CSI_WIFI_CHANNEL  6
```
**风险**: 与真实固件配置可能不一致，导致测试行为差异。

#### 3. NVS 始终失败
```c
static inline esp_err_t nvs_open(...) { return ESP_FAIL; }
```
**风险**: 无法测试 NVS 成功路径的代码。

#### 4. 缺少 ESP-IDF 版本标记
**风险**: 无法确定 stubs 基于的 ESP-IDF 版本，升级时可能不兼容。

### 边界条件

| 边界条件 | 当前处理 | 说明 |
|---------|---------|------|
| 空指针输入 | 部分检查（如 `if (h) *h = ...`）| 不一致，有些函数未检查 |
| 最大值 | 未验证 | 如 `channel` 位域 4 位，但无范围检查 |
| 多线程 | 未考虑 | 静态内联函数无同步 |

### 改进建议

#### 1. 添加版本标记
```c
/* ESP-IDF version these stubs are based on */
#define ESP_STUBS_IDF_VERSION_MAJOR 5
#define ESP_STUBS_IDF_VERSION_MINOR 0
#define ESP_STUBS_IDF_VERSION_PATCH 0
```

#### 2. 统一空指针处理
```c
/* 使用宏统一处理 */
#define STUB_RETURN_IF_NULL(ptr, ret) do { if (!(ptr)) return (ret); } while(0)

static inline esp_err_t nvs_open(const char *ns, int mode, nvs_handle_t *h) {
    STUB_RETURN_IF_NULL(h, ESP_ERR_INVALID_ARG);
    return ESP_FAIL;
}
```

#### 3. 可配置默认值
```c
#ifndef STUB_CONFIG_CSI_NODE_ID
#define STUB_CONFIG_CSI_NODE_ID  1
#endif
#define CONFIG_CSI_NODE_ID STUB_CONFIG_CSI_NODE_ID
```

#### 4. 添加静态断言验证位域大小
```c
_Static_assert(sizeof(wifi_pkt_rx_ctrl_t) == 4, 
               "wifi_pkt_rx_ctrl_t must be 4 bytes");
```

#### 5. 模拟 NVS 成功路径
```c
#ifdef STUB_NVS_SUCCESS
static inline esp_err_t nvs_open(...) { 
    if (h) *h = 1;  // 返回有效句柄
    return ESP_OK; 
}
#else
static inline esp_err_t nvs_open(...) { return ESP_FAIL; }
#endif
```

#### 6. 添加文档注释
```c
/**
 * @brief Stub for esp_wifi_set_csi_rx_cb
 * @note This is a no-op stub for host-based fuzz testing
 * @param cb Callback function (ignored)
 * @param ctx Context pointer (ignored)
 * @return Always ESP_OK
 */
static inline esp_err_t esp_wifi_set_csi_rx_cb(void *cb, void *ctx) { ... }
```

---

## 总结

`esp_stubs.h` 是 ESP32 CSI 固件模糊测试框架的核心头文件，提供了完整的 ESP-IDF 环境模拟。它采用 "统一 stubs" 设计模式，将所有类型定义、宏和函数声明集中在一处，其他 stub 头文件仅作为重定向入口。

主要特点：
- **集中管理**: 所有 stubs 定义在一个文件
- **位域结构**: 精确模拟硬件寄存器布局
- **内联函数**: 零开销的 API 模拟
- **配置默认**: 提供编译时必需的 Kconfig 值

关键设计决策：
1. 日志宏实现为空操作，避免 I/O 干扰
2. NVS API 始终返回失败，简化测试
3. WiFi API 始终返回成功，允许代码执行
4. FreeRTOS 任务创建模拟成功但不实际创建线程

改进优先级：
1. 高：添加 ESP-IDF 版本标记
2. 高：验证位域布局的静态断言
3. 中：可配置的 NVS 模拟
4. 低：统一文档注释风格
