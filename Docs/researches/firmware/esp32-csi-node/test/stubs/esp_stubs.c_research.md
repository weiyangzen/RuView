# esp_stubs.c 研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/test/stubs/esp_stubs.c`
- **大小**: 2307 bytes (75 行)
- **类型**: ESP-IDF Stubs 实现文件

---

## 场景与职责

### 使用场景
此文件是 ESP32 CSI 固件主机端模糊测试（fuzz testing）的核心 stubs 实现。它提供了 ESP-IDF 关键 API 的最小化实现，使得固件代码能够在 Linux/macOS 主机上编译和运行，而无需完整的 ESP-IDF SDK。

### 核心职责
1. **时间模拟**: 提供 `esp_timer_get_time()` 的模拟实现，产生单调递增的时间戳
2. **流发送器 Stubs**: 实现 `stream_sender_*` 函数的空操作版本
3. **WASM 运行时 Stubs**: 提供 WASM 运行时 API 的最小化实现
4. **mmWave 传感器 Stubs**: 实现毫米波传感器 API 的模拟（ADR-063）

---

## 功能点目的

### 1. 时间模拟 (`esp_timer_get_time`)
```c
static int64_t s_fake_time_us = 0;

int64_t esp_timer_get_time(void)
{
    /* Advance by 50ms each call (~20 Hz CSI rate simulation). */
    s_fake_time_us += 50000;
    return s_fake_time_us;
}
```
**目的**: 模拟 ESP32 的微秒级时间戳，每次调用递增 50ms，对应约 20Hz 的 CSI 数据采集频率。

### 2. 流发送器 Stubs
```c
int stream_sender_send(const uint8_t *data, size_t len)
{
    (void)data;
    return (int)len;
}
```
**目的**: 模拟 UDP 流发送功能，假装数据已成功发送，返回发送长度。

### 3. WASM 运行时 Stubs
```c
esp_err_t wasm_runtime_init(void) { return ESP_OK; }
void wasm_runtime_on_frame(const float *phases, ...) { (void)phases; ... }
```
**目的**: 提供 WASM 可编程感知运行时（ADR-040）的 API 存根，允许固件代码编译但不实际执行 WASM。

### 4. mmWave 传感器 Stubs (ADR-063)
```c
esp_err_t mmwave_sensor_init(int tx, int rx) { return ESP_ERR_NOT_FOUND; }
bool mmwave_sensor_get_state(mmwave_state_t *s) { if (s) *s = s_stub_mmwave; return false; }
```
**目的**: 模拟毫米波传感器检测，始终返回 "未找到传感器" 状态。

---

## 具体技术实现

### 关键流程

#### 时间戳生成流程
```
调用 esp_timer_get_time()
    └── s_fake_time_us += 50000
        └── 返回递增后的时间戳
```

#### 流发送器调用流程
```
stream_sender_send(data, len)
    └── (void)data  // 忽略数据
        └── return (int)len  // 假装全部发送成功
```

### 数据结构

#### 静态状态变量
```c
static int64_t s_fake_time_us = 0;           // 模拟时间戳
static mmwave_state_t s_stub_mmwave = {0};   // mmWave 传感器状态
```

### 函数清单

| 函数名 | 返回值 | 功能描述 |
|-------|-------|---------|
| `esp_timer_get_time()` | `int64_t` | 返回递增的微秒时间戳 |
| `stream_sender_send()` | `int` | 假装发送数据，返回长度 |
| `stream_sender_init()` | `int` | 初始化流发送器，返回 0 |
| `stream_sender_init_with()` | `int` | 带参数的初始化，返回 0 |
| `stream_sender_deinit()` | `void` | 空操作 |
| `wasm_runtime_on_frame()` | `void` | 空操作 |
| `wasm_runtime_init()` | `esp_err_t` | 返回 ESP_OK |
| `wasm_runtime_load()` | `esp_err_t` | 返回 ESP_OK |
| `wasm_runtime_start()` | `esp_err_t` | 返回 ESP_OK |
| `wasm_runtime_stop()` | `esp_err_t` | 返回 ESP_OK |
| `wasm_runtime_unload()` | `esp_err_t` | 返回 ESP_OK |
| `wasm_runtime_on_timer()` | `void` | 空操作 |
| `wasm_runtime_get_info()` | `void` | 设置 count 为 0 |
| `wasm_runtime_set_manifest()` | `esp_err_t` | 返回 ESP_OK |
| `mmwave_sensor_init()` | `esp_err_t` | 返回 ESP_ERR_NOT_FOUND |
| `mmwave_sensor_get_state()` | `bool` | 返回 false |
| `mmwave_type_name()` | `const char*` | 返回 "None" |

---

## 关键代码路径与文件引用

### 直接依赖的头文件
```c
#include "esp_stubs.h"           // 本 stubs 的头文件
#include "edge_processing.h"     // Edge 处理 API
#include "wasm_runtime.h"        // WASM 运行时 API
#include "mmwave_sensor.h"       // mmWave 传感器 API
#include <stdint.h>
```

### 被以下文件链接
| 文件路径 | 用途 |
|---------|------|
| `firmware/esp32-csi-node/test/Makefile` | 作为 STUBS_SRC 被所有 fuzz 目标链接 |
| `fuzz_csi_serialize.c` | 通过 `esp_stubs.h` 间接使用 |
| `fuzz_edge_enqueue.c` | 直接使用 `esp_timer_get_time()` |
| `fuzz_nvs_config.c` | 通过 `esp_stubs.h` 间接使用 |

### Makefile 中的使用
```makefile
STUBS_SRC = stubs/esp_stubs.c

fuzz_serialize: fuzz_csi_serialize.c $(MAIN_DIR)/csi_collector.c $(STUBS_SRC)
    $(CC) $(CFLAGS) $^ -o $@ -lm
```

---

## 依赖与外部交互

### 直接依赖
| 依赖项 | 路径 | 说明 |
|-------|------|------|
| esp_stubs.h | `test/stubs/esp_stubs.h` | 类型定义和宏 |
| edge_processing.h | `main/edge_processing.h` | `edge_vitals_pkt_t` 类型 |
| wasm_runtime.h | `main/wasm_runtime.h` | WASM API 原型 |
| mmwave_sensor.h | `main/mmwave_sensor.h` | mmWave API 原型 |

### 被依赖方
- 所有模糊测试目标文件（通过链接）
- 固件主代码中的 `csi_collector.c`, `edge_processing.c` 等

---

## 风险、边界与改进建议

### 当前风险

#### 1. 时间戳非线程安全
```c
static int64_t s_fake_time_us = 0;  // 全局静态变量，无锁保护
```
- 如果 fuzz 测试使用多线程，时间戳可能不一致

#### 2. mmWave 始终返回未找到
```c
esp_err_t mmwave_sensor_init(int tx, int rx) { return ESP_ERR_NOT_FOUND; }
```
- 无法测试 mmWave 融合代码路径（ADR-063）

#### 3. 数据未实际处理
```c
int stream_sender_send(const uint8_t *data, size_t len)
{
    (void)data;  // 数据被完全忽略
    return (int)len;
}
```
- 无法检测序列化后的数据格式问题

### 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|---------|---------|---------|
| 时间戳溢出 | 持续递增，可能溢出 | 长时间运行的 fuzz 测试可能遇到问题 |
| 大数据包发送 | 始终返回成功 | 无法测试缓冲区溢出处理 |
| WASM 模块加载 | 始终返回成功 | 无法测试无效 WASM 二进制 |

### 改进建议

#### 1. 添加可选的数据验证
```c
#ifdef FUZZ_VALIDATE_OUTPUT
int stream_sender_send(const uint8_t *data, size_t len)
{
    // 验证数据格式是否符合 ADR-018
    if (len >= 4 && *(uint32_t*)data != CSI_MAGIC) {
        __builtin_trap();  // 无效数据格式
    }
    return (int)len;
}
#endif
```

#### 2. 线程安全时间戳
```c
#include <stdatomic.h>
static _Atomic int64_t s_fake_time_us = 0;

int64_t esp_timer_get_time(void)
{
    return atomic_fetch_add(&s_fake_time_us, 50000) + 50000;
}
```

#### 3. 可配置的 mmWave 模拟
```c
static bool s_mmwave_simulate_present = false;

void stub_mmwave_set_simulated(bool present) {
    s_mmwave_simulate_present = present;
}

esp_err_t mmwave_sensor_init(int tx, int rx) {
    return s_mmwave_simulate_present ? ESP_OK : ESP_ERR_NOT_FOUND;
}
```

#### 4. 添加覆盖率辅助
```c
void __attribute__((weak)) stub_trace(const char* func) {
    // 可被 fuzzer 覆盖以追踪代码路径
}

int64_t esp_timer_get_time(void) {
    stub_trace(__func__);
    // ...
}
```

---

## 总结

`esp_stubs.c` 是 ESP32 CSI 固件模糊测试框架的核心实现文件，提供了 ESP-IDF API 的最小化替代实现。它使得固件代码能够在主机上编译和运行，是 ADR-061（Layer 6 模糊测试）的关键组件。

主要特点：
- **时间模拟**: 50ms 递增模拟 20Hz CSI 采集
- **空操作实现**: 大多数函数返回成功状态
- **轻量级**: 仅实现测试所需的最小功能集

改进方向：
- 添加线程安全支持
- 提供可选的数据验证
- 支持 mmWave 传感器模拟
- 增加覆盖率追踪辅助
