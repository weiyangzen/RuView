# ESP32 CSI Node Test Stubs 深度研究文档

**研究范围**: `firmware/esp32-csi-node/test/stubs`  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  
**关联 ADR**: ADR-061 (Layer 6 Fuzz Testing), ADR-018, ADR-029, ADR-039, ADR-040, ADR-063

---

## 1. 场景与职责

### 1.1 目录定位

`firmware/esp32-csi-node/test/stubs` 是 ESP32 CSI 固件项目的**主机端模糊测试基础设施**，其核心使命是：

> **在不依赖完整 ESP-IDF SDK 的情况下，使固件核心代码能够在 Linux/macOS 主机上编译并运行 libFuzzer 模糊测试。**

### 1.2 解决的问题

| 问题 | 解决方案 |
|------|----------|
| ESP-IDF 无法直接在主机编译 | 提供最小化的头文件 stubs，模拟 ESP-IDF API |
| 硬件依赖（WiFi/Timer/NVS） | 用软件模拟或空操作替换硬件调用 |
| 模糊测试需要快速迭代 | 主机端运行比烧录到 ESP32 快 1000x+ |
| CI/CD 集成困难 | 无需硬件即可在 GitHub Actions 运行测试 |

### 1.3 测试目标覆盖

该 stubs 目录支持三个模糊测试目标（ADR-061 Layer 6）：

1. **`fuzz_csi_serialize.c`** → 测试 `csi_serialize_frame()`  
   - 验证 ADR-018 二进制帧序列化的鲁棒性
   - 检测缓冲区溢出、空指针解引用等

2. **`fuzz_edge_enqueue.c`** → 测试 SPSC 环形缓冲区  
   - 验证 `edge_enqueue_csi()` 的线程安全
   - 测试溢出处理和边界条件

3. **`fuzz_nvs_config.c`** → 测试 NVS 配置验证逻辑  
   - 验证配置值范围检查
   - 测试字符串边界和阈值转换

---

## 2. 功能点目的

### 2.1 核心设计原则

```
┌─────────────────────────────────────────────────────────────┐
│                    主机端模糊测试架构                         │
├─────────────────────────────────────────────────────────────┤
│  测试目标 (fuzz_*.c)                                        │
│       │                                                     │
│       ▼                                                     │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │  固件代码    │◄───│  stubs 层   │◄───│ 主机标准库  │     │
│  │ csi_collector│    │ esp_stubs.* │    │ libc/clang  │     │
│  │ edge_processing    │  模拟 ESP-IDF  │    │ libFuzzer   │     │
│  │ nvs_config   │    │  类型/API    │    │ ASAN/UBSAN  │     │
│  └─────────────┘    └─────────────┘    └─────────────┘     │
│         ▲                                                   │
│         │ 通过 -Istubs -I../main 包含路径                    │
│    原始 ESP-IDF 头文件被 stubs 替换                          │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 各 Stub 文件职责

| 文件 | 模拟的 ESP-IDF 组件 | 关键功能 |
|------|---------------------|----------|
| `esp_stubs.h/c` | 统一入口 | 所有 stubs 的核心实现 |
| `esp_err.h` | `esp_err.h` | 错误码类型定义 |
| `esp_log.h` | `esp_log.h` | 日志宏（空操作） |
| `esp_timer.h` | `esp_timer.h` | 时间戳模拟 |
| `esp_wifi.h` | `esp_wifi.h` | WiFi API stubs |
| `esp_wifi_types.h` | `esp_wifi_types.h` | CSI 数据结构 |
| `nvs.h` / `nvs_flash.h` | `nvs_flash.h` | NVS 存储 stubs |
| `sdkconfig.h` | `sdkconfig.h` | 构建配置宏 |
| `freertos/FreeRTOS.h` | `FreeRTOS.h` | RTOS 类型 |
| `freertos/task.h` | `task.h` | 任务创建 stubs |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CSI 信息结构 (`wifi_csi_info_t`)

```c
// 位置: esp_stubs.h:76-81
/** Minimal wifi_csi_info_t needed by csi_serialize_frame. */
typedef struct {
    wifi_pkt_rx_ctrl_t rx_ctrl;  // 接收控制信息
    uint8_t            mac[6];   // 源 MAC 地址
    int16_t            len;      // I/Q 缓冲区长度（字节）
    int8_t            *buf;      // 指向 I/Q 数据的指针
} wifi_csi_info_t;
```

**位域压缩的 `wifi_pkt_rx_ctrl_t`**:
```c
// 位置: esp_stubs.h:66-73
typedef struct {
    signed   rssi        : 8;    // 信号强度 (-128 ~ 127 dBm)
    unsigned channel     : 4;    // WiFi 信道 (1-14, 36-177)
    unsigned noise_floor : 8;    // 噪声底 (dBm)
    unsigned rx_ant      : 2;    // 接收天线索引
    unsigned _pad        : 10;   // 填充对齐
} wifi_pkt_rx_ctrl_t;  // 总计 32 位 (4 字节)
```

#### 3.1.2 定时器抽象 (`esp_timer_handle_t`)

```c
// 位置: esp_stubs.h:35-45
typedef void *esp_timer_handle_t;
typedef void (*esp_timer_cb_t)(void *arg);

typedef struct {
    esp_timer_cb_t callback;
    void          *arg;
    const char    *name;
} esp_timer_create_args_t;
```

**时间模拟实现**:
```c
// 位置: esp_stubs.c:15-23
static int64_t s_fake_time_us = 0;

int64_t esp_timer_get_time(void)
{
    /* Advance by 50ms each call (~20 Hz CSI rate simulation). */
    s_fake_time_us += 50000;
    return s_fake_time_us;
}
```

### 3.2 关键流程

#### 3.2.1 模糊测试构建流程

```makefile
# 位置: test/Makefile:23-31
CFLAGS = -fsanitize=fuzzer,address,undefined -g -O1 \
         -Istubs -I../main \
         -DCONFIG_CSI_NODE_ID=1 \
         -DCONFIG_CSI_WIFI_CHANNEL=6 \
         -DCONFIG_CSI_WIFI_SSID=\"test\" \
         -DCONFIG_CSI_TARGET_IP=\"192.168.1.1\" \
         -DCONFIG_CSI_TARGET_PORT=5500 \
         -DCONFIG_ESP_WIFI_CSI_ENABLED=1
```

**编译命令示例**:
```bash
# fuzz_serialize 构建
clang -fsanitize=fuzzer,address,undefined -g -O1 \
      -Istubs -I../main \
      -DCONFIG_CSI_NODE_ID=1 ... \
      fuzz_csi_serialize.c ../main/csi_collector.c stubs/esp_stubs.c \
      -o fuzz_serialize -lm
```

#### 3.2.2 Stubs 头文件重定向机制

所有独立头文件使用统一的重定向模式：

```c
// 位置: esp_err.h, esp_log.h, esp_timer.h 等
#ifndef ESP_ERR_H_STUB
#define ESP_ERR_H_STUB
#include "esp_stubs.h"  // 全部重定向到统一 stubs
#endif
```

**包含路径优先级**:
```
-Istubs -I../main
   │        │
   │        └── 固件源代码
   └── stubs 优先于系统 ESP-IDF
```

### 3.3 协议与接口

#### 3.3.1 错误码协议 (`esp_err_t`)

```c
// 位置: esp_stubs.h:20-25
typedef int esp_err_t;
#define ESP_OK          0
#define ESP_FAIL        (-1)
#define ESP_ERR_NO_MEM      0x101
#define ESP_ERR_INVALID_ARG 0x102
#define ESP_ERR_NOT_FOUND   0x105
```

#### 3.3.2 WiFi CSI 配置协议

```c
// 位置: esp_stubs.h:142-150
typedef struct {
    int lltf_en;           // Legacy Long Training Field
    int htltf_en;          // HT Long Training Field
    int stbc_htltf2_en;    // STBC HT-LTF2
    int ltf_merge_en;      // LTF 合并
    int channel_filter_en; // 信道滤波
    int manu_scale;        // 手动缩放
    int shift;             // 移位
} wifi_csi_config_t;
```

#### 3.3.3 配置默认值协议

```c
// 位置: esp_stubs.h:84-107
#ifndef CONFIG_CSI_NODE_ID
#define CONFIG_CSI_NODE_ID  1
#endif

#ifndef CONFIG_CSI_WIFI_CHANNEL
#define CONFIG_CSI_WIFI_CHANNEL  6
#endif

#ifndef CONFIG_CSI_WIFI_SSID
#define CONFIG_CSI_WIFI_SSID  "test_ssid"
#endif

#ifndef CONFIG_CSI_TARGET_IP
#define CONFIG_CSI_TARGET_IP  "192.168.1.1"
#endif

#ifndef CONFIG_CSI_TARGET_PORT
#define CONFIG_CSI_TARGET_PORT  5500
#endif

/* Suppress the build-time guard in csi_collector.c */
#ifndef CONFIG_ESP_WIFI_CSI_ENABLED
#define CONFIG_ESP_WIFI_CSI_ENABLED 1
#endif
```

### 3.4 外部模块 Stubs

#### 3.4.1 Stream Sender Stubs

```c
// 位置: esp_stubs.h:179-182, esp_stubs.c:25-46
int stream_sender_send(const uint8_t *data, size_t len)
{
    (void)data;
    return (int)len;  // 假装发送成功
}

int stream_sender_init(void) { return 0; }
int stream_sender_init_with(const char *ip, uint16_t port) { return 0; }
void stream_sender_deinit(void) {}
```

#### 3.4.2 WASM Runtime Stubs

```c
// 位置: esp_stubs.c:48-65
void wasm_runtime_on_frame(const float *phases, const float *amplitudes,
                           const float *variances, uint16_t n_sc,
                           const edge_vitals_pkt_t *vitals)
{
    (void)phases; (void)amplitudes; (void)variances;
    (void)n_sc; (void)vitals;
}

esp_err_t wasm_runtime_init(void) { return ESP_OK; }
esp_err_t wasm_runtime_load(const uint8_t *d, uint32_t l, uint8_t *id) { return ESP_OK; }
esp_err_t wasm_runtime_start(uint8_t id) { return ESP_OK; }
esp_err_t wasm_runtime_stop(uint8_t id) { return ESP_OK; }
esp_err_t wasm_runtime_unload(uint8_t id) { return ESP_OK; }
// ...
```

#### 3.4.3 mmWave Sensor Stubs (ADR-063)

```c
// 位置: esp_stubs.c:67-75
#include "mmwave_sensor.h"

static mmwave_state_t s_stub_mmwave = {0};

esp_err_t mmwave_sensor_init(int tx, int rx) { 
    (void)tx; (void)rx; 
    return ESP_ERR_NOT_FOUND;  // 模拟未检测到传感器
}

bool mmwave_sensor_get_state(mmwave_state_t *s) { 
    if (s) *s = s_stub_mmwave; 
    return false; 
}

const char *mmwave_type_name(mmwave_type_t t) { 
    (void)t; 
    return "None"; 
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图

```
firmware/esp32-csi-node/test/
├── stubs/
│   ├── esp_stubs.h          # 核心 stubs 定义 [190 行]
│   ├── esp_stubs.c          # stubs 实现 [75 行]
│   ├── esp_err.h            # 错误码重定向 [5 行]
│   ├── esp_log.h            # 日志宏重定向 [5 行]
│   ├── esp_timer.h          # 定时器重定向 [5 行]
│   ├── esp_wifi.h           # WiFi 重定向 [5 行]
│   ├── esp_wifi_types.h     # CSI 类型重定向 [5 行]
│   ├── nvs.h                # NVS 重定向 [5 行]
│   ├── nvs_flash.h          # NVS Flash 重定向 [5 行]
│   ├── sdkconfig.h          # 配置宏重定向 [5 行]
│   └── freertos/
│       ├── FreeRTOS.h       # RTOS 重定向 [5 行]
│       └── task.h           # 任务重定向 [5 行]
│
├── fuzz_csi_serialize.c     # CSI 序列化模糊测试 [203 行]
├── fuzz_edge_enqueue.c      # 边缘队列模糊测试 [217 行]
├── fuzz_nvs_config.c        # NVS 配置模糊测试 [286 行]
├── Makefile                 # 构建系统 [79 行]
└── corpus/                  # 种子语料库
    ├── seed_edge_normal.bin
    ├── seed_edge_overflow.bin
    ├── seed_empty.bin
    ├── seed_large.bin
    ├── seed_normal.bin
    └── seed_nvs.bin
```

### 4.2 关键代码路径

#### 路径 1: CSI 序列化测试

```
LLVMFuzzerTestOneInput (fuzz_csi_serialize.c:47)
    │
    ├──► 构造 wifi_csi_info_t (模拟 CSI 回调数据)
    │
    ├──► csi_serialize_frame (&info, out_buf, out_len)
    │       │
    │       └──► 实际代码: ../main/csi_collector.c:87-150
    │           ├── 验证指针非空
    │           ├── 计算子载波数: n_sc = len / (2 * n_antennas)
    │           ├── 信道到频率映射 (2.4GHz/5GHz)
    │           ├── 写入 ADR-018 帧头 (20 bytes)
    │           └── 复制 I/Q 数据
    │
    └──► 验证结果: result <= out_len (防溢出)
```

#### 路径 2: 边缘队列测试

```
LLVMFuzzerTestOneInput (fuzz_edge_enqueue.c:117)
    │
    ├──► ring_push (本地复现 edge_processing.c 逻辑)
    │       │
    │       ├── 检查环形缓冲区满: (head+1) % SLOTS == tail
    │       ├── 长度截断: copy_len = min(len, EDGE_MAX_IQ_BYTES)
    │       ├── 数据复制到 slot
    │       ├── 时间戳: esp_timer_get_time() & 0xFFFFFFFF
    │       └── 内存屏障: __sync_synchronize()
    │
    ├──► ring_pop (验证消费者逻辑)
    │
    └──► 金丝雀检查 (检测越界写入)
```

#### 路径 3: NVS 配置验证测试

```
LLVMFuzzerTestOneInput (fuzz_nvs_config.c:172)
    │
    ├──► 从 fuzz 数据提取配置字段
    │       ├── hop_count (1-6)
    │       ├── dwell_ms (>=10)
    │       ├── edge_tier (0-2)
    │       ├── vital_window (32-256)
    │       └── ...
    │
    ├──► 验证器函数 (模拟 nvs_config.c 逻辑)
    │       ├── validate_hop_count()
    │       ├── validate_dwell_ms()
    │       └── ...
    │
    └──► 构造 nvs_config_t 并验证一致性
```

### 4.3 行号引用表

| 功能 | 文件 | 行号范围 |
|------|------|----------|
| 错误码定义 | `esp_stubs.h` | 19-26 |
| 日志宏 | `esp_stubs.h` | 28-32 |
| 定时器类型 | `esp_stubs.h` | 35-45 |
| 定时器实现 | `esp_stubs.c` | 15-23 |
| CSI 类型 | `esp_stubs.h` | 63-81 |
| FreeRTOS stubs | `esp_stubs.h` | 112-126 |
| WiFi API stubs | `esp_stubs.h` | 128-165 |
| NVS stubs | `esp_stubs.h` | 167-176 |
| Stream sender stubs | `esp_stubs.c` | 25-46 |
| WASM runtime stubs | `esp_stubs.c` | 48-65 |
| mmWave stubs | `esp_stubs.c` | 67-75 |
| Kconfig 默认值 | `esp_stubs.h` | 84-107 |

---

## 5. 依赖与外部交互

### 5.1 编译时依赖

```
┌────────────────────────────────────────────────────────────┐
│ 模糊测试目标                                                │
├────────────────────────────────────────────────────────────┤
│ fuzz_csi_serialize.c                                       │
│   ├── esp_stubs.h          (stubs 层)                      │
│   ├── nvs_config.h         (来自 ../main)                  │
│   └── csi_collector.h      (来自 ../main)                  │
│                                                            │
│ fuzz_edge_enqueue.c                                        │
│   └── esp_stubs.h          (stubs 层)                      │
│                                                            │
│ fuzz_nvs_config.c                                          │
│   ├── esp_stubs.h          (stubs 层)                      │
│   └── nvs_config.h         (来自 ../main)                  │
└────────────────────────────────────────────────────────────┘
```

### 5.2 运行时依赖

| 依赖 | 用途 | 来源 |
|------|------|------|
| libFuzzer | 模糊测试引擎 | LLVM/Clang |
| ASAN | 地址 sanitizer | LLVM/Clang |
| UBSAN | 未定义行为检测 | LLVM/Clang |
| libc | 标准 C 库 | 系统 |
| libm | 数学库 | 系统 |

### 5.3 与 ESP-IDF 的 API 兼容性

#### 完全模拟的 API

| API | 模拟程度 | 说明 |
|-----|----------|------|
| `esp_timer_get_time()` | 功能模拟 | 返回递增的假时间戳 |
| `esp_err_t` / 错误码 | 完全兼容 | 类型和值与 ESP-IDF 一致 |
| `wifi_csi_info_t` | 子集兼容 | 仅包含 fuzz 测试需要的字段 |
| `wifi_pkt_rx_ctrl_t` | 位域兼容 | 使用位域匹配原始布局 |

#### 空操作 (No-op) API

```c
// 日志宏 - 完全空操作
#define ESP_LOGI(tag, fmt, ...)  ((void)0)
#define ESP_LOGW(tag, fmt, ...)  ((void)0)
#define ESP_LOGE(tag, fmt, ...)  ((void)0)
#define ESP_LOGD(tag, fmt, ...)  ((void)0)

// WiFi API - 返回成功但无实际操作
static inline esp_err_t esp_wifi_set_promiscuous(bool en) { return ESP_OK; }
static inline esp_err_t esp_wifi_set_csi(bool en) { return ESP_OK; }

// NVS API - 返回失败（模拟空存储）
static inline esp_err_t nvs_open(...) { return ESP_FAIL; }
```

#### 部分模拟的 API

```c
// FreeRTOS 任务创建 - 接受参数但不创建真实任务
static inline BaseType_t xTaskCreatePinnedToCore(...)
{
    (void)fn; (void)name; ...;
    return pdPASS;  // 假装成功
}

// 定时器生命周期 - 无实际定时器
static inline esp_err_t esp_timer_create(...) {
    if (h) *h = (void *)1;  // 返回非空句柄
    return ESP_OK;
}
```

### 5.4 与固件代码的交互边界

```
┌─────────────────────────────────────────────────────────────┐
│                    交互边界示意图                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   主机端测试代码                    ESP32 固件代码           │
│   ────────────────                  ──────────────          │
│                                                             │
│   fuzz_csi_serialize.c              csi_collector.c         │
│        │                                  │                 │
│        │ 调用                             │ 调用            │
│        ▼                                  ▼                 │
│   ┌─────────────┐                  ┌─────────────┐         │
│   │ esp_stubs.h │                  │ esp_wifi.h  │         │
│   │ (模拟)      │                  │ (真实)      │         │
│   └─────────────┘                  └─────────────┘         │
│        │                                  │                 │
│        │ 通过 -Istubs 优先               │ 链接到 ESP-IDF  │
│        ▼                                  ▼                 │
│   主机 libc 标准库                   ESP32 ROM/驱动         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 风险 1: 结构体布局漂移

**问题**: `wifi_pkt_rx_ctrl_t` 使用位域定义，可能与真实 ESP-IDF 结构体布局不同。

```c
// stubs 中的定义 (esp_stubs.h:66-73)
typedef struct {
    signed   rssi        : 8;
    unsigned channel     : 4;
    unsigned noise_floor : 8;
    unsigned rx_ant      : 2;
    unsigned _pad        : 10;
} wifi_pkt_rx_ctrl_t;
```

**影响**: 模糊测试可能无法检测到依赖于特定位布局的 bug。

**缓解**: 当前仅用于主机端测试，不影响实际固件。

#### 风险 2: 时间模拟不精确

```c
// esp_stubs.c:18-23
int64_t esp_timer_get_time(void)
{
    s_fake_time_us += 50000;  // 固定 50ms 增量
    return s_fake_time_us;
}
```

**问题**: 时间单调递增但不反映真实时间流逝，可能掩盖时间相关的竞态条件。

#### 风险 3: 内存屏障语义差异

```c
// fuzz_edge_enqueue.c:71
__sync_synchronize();
```

**问题**: 主机端的 `__sync_synchronize()` 与 ESP32 的内存屏障指令语义可能不同。

#### 风险 4: 浮点行为差异

**问题**: x86/x64 的 FP 单元使用 80 位扩展精度，而 ESP32 使用 32/64 位 IEEE-754。可能导致浮点结果微小差异。

### 6.2 边界条件

| 边界 | 测试覆盖 | 说明 |
|------|----------|------|
| I/Q 长度 = 0 | ✅ | `test_case & 0x20` |
| I/Q 长度 > 1024 | ✅ | `fuzz_edge_enqueue.c` 截断测试 |
| 信道 = 0 / 15 | ✅ | `test_case & 0x08` |
| RSSI = -128 / 127 | ✅ | `test_case & 0x10` |
| 环形缓冲区满 | ✅ | `seed_edge_overflow.bin` |
| 输出缓冲区过小 | ✅ | `out_buf_scale < 20` |
| NULL 指针 | ✅ | test_case 0x01, 0x02, 0x04 |

### 6.3 改进建议

#### 建议 1: 添加结构体验证测试

```c
// 建议添加: 验证 stubs 结构体大小与 ESP-IDF 一致
_Static_assert(sizeof(wifi_pkt_rx_ctrl_t) == 4, 
               "rx_ctrl size mismatch");
_Static_assert(sizeof(wifi_csi_info_t) == EXPECTED_SIZE, 
               "csi_info size mismatch");
```

#### 建议 2: 使用真实时间戳

```c
// 改进: 使用主机真实时间
#include <time.h>

int64_t esp_timer_get_time(void)
{
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return (int64_t)ts.tv_sec * 1000000 + ts.tv_nsec / 1000;
}
```

#### 建议 3: 添加更多 ESP-IDF API stubs

当前 stubs 仅覆盖测试所需的最小 API 集。建议添加：

- `esp_system.h` 相关 stubs（复位、芯片信息等）
- `esp_mac.h` 相关 stubs（MAC 地址获取）
- `esp_event.h` 相关 stubs（事件循环）

#### 建议 4: 自动化结构体验证

```python
# 建议: CI 脚本验证 stubs 与 ESP-IDF 头文件兼容性
import subprocess

# 提取 ESP-IDF 结构体定义
idf_csi_info = extract_from_idf("wifi_csi_info_t")
stubs_csi_info = extract_from_stubs("wifi_csi_info_t")

# 比较字段偏移和大小
assert idf_csi_info.offsets == stubs_csi_info.offsets
```

#### 建议 5: 扩展模糊测试覆盖

| 新增测试目标 | 测试内容 |
|--------------|----------|
| `fuzz_channel_hop.c` | 信道跳变逻辑 |
| `fuzz_wasm_runtime.c` | WASM 模块加载/执行 |
| `fuzz_mmwave_fusion.c` | mmWave 数据融合 |

#### 建议 6: 文档化 stubs 与真实 API 的差异

创建 `STUBS_DIFF.md` 文档，列出：
- 哪些 API 是完全模拟的
- 哪些是空操作
- 哪些行为与真实 ESP-IDF 不同

### 6.4 长期演进方向

```
当前状态                    目标状态
──────────                  ──────────
最小化 stubs                完整 ESP-IDF 模拟
手工维护                    自动生成 (从 IDF 头)
主机 only                   主机 + QEMU 双模式
libFuzzer only              libFuzzer + AFL++ + SymCC
```

---

## 附录 A: 文件清单

| 文件路径 | 大小 | 用途 |
|----------|------|------|
| `stubs/esp_stubs.h` | 6,698 B | 核心 stubs 头文件 |
| `stubs/esp_stubs.c` | 2,307 B | stubs 实现 |
| `stubs/esp_err.h` | 122 B | 错误码重定向 |
| `stubs/esp_log.h` | 122 B | 日志重定向 |
| `stubs/esp_timer.h` | 126 B | 定时器重定向 |
| `stubs/esp_wifi.h` | 124 B | WiFi 重定向 |
| `stubs/esp_wifi_types.h` | 136 B | CSI 类型重定向 |
| `stubs/nvs.h` | 114 B | NVS 重定向 |
| `stubs/nvs_flash.h` | 126 B | NVS Flash 重定向 |
| `stubs/sdkconfig.h` | 152 B | 配置宏重定向 |
| `stubs/freertos/FreeRTOS.h` | 122 B | RTOS 重定向 |
| `stubs/freertos/task.h` | 122 B | 任务重定向 |

---

## 附录 B: 构建命令参考

```bash
# 进入测试目录
cd firmware/esp32-csi-node/test

# 构建所有模糊测试目标
make all

# 运行单个模糊测试（30 秒）
make run_serialize
make run_edge
make run_nvs

# 运行所有模糊测试
make run_all

# 自定义参数
FUZZ_DURATION=60 FUZZ_JOBS=4 make run_all

# 手动运行（更多控制）
./fuzz_serialize corpus/ -max_total_time=60 -max_len=2048 -jobs=4
```

---

*文档结束*
