# mmwave_sensor.h 深度研究文档

## 场景与职责

`mmwave_sensor.h` 是 ADR-063 mmWave 传感器驱动的公共接口头文件，定义了传感器类型枚举、能力标志、状态结构体和 API 函数声明。该头文件作为 mmWave 子系统与系统其他模块之间的契约，提供抽象接口隐藏底层 UART 协议细节。

**核心定位**: 接口契约 + 数据结构定义 + 能力声明

## 功能点目的

### 1. 传感器类型抽象
定义统一的传感器类型枚举，支持当前和未来的 mmWave 传感器扩展：
- `MMWAVE_TYPE_NONE`: 无传感器
- `MMWAVE_TYPE_MR60BHA2`: Seeed 60GHz 传感器
- `MMWAVE_TYPE_LD2410`: HLK 24GHz 传感器
- `MMWAVE_TYPE_MOCK`: 模拟传感器（QEMU 测试）

### 2. 能力标志系统
使用位掩码表示传感器能力，支持能力组合查询：
- `MMWAVE_CAP_HEART_RATE`: 心率检测
- `MMWAVE_CAP_BREATHING`: 呼吸检测
- `MMWAVE_CAP_PRESENCE`: 存在检测
- `MMWAVE_CAP_DISTANCE`: 距离测量
- `MMWAVE_CAP_FALL`: 跌倒检测（预留）
- `MMWAVE_CAP_MULTI_TARGET`: 多目标跟踪（预留）

### 3. 状态数据结构
定义 `mmwave_state_t` 结构体，包含：
- 检测元数据（类型、能力、检测状态）
- 生命体征数据（心率、呼吸率）
- 存在检测数据（存在状态、距离、目标数）
- 质量指标（帧计数、错误计数、最后更新时间）

### 4. API 接口声明
提供三个核心函数：
- `mmwave_sensor_init()`: 初始化并自动检测传感器
- `mmwave_sensor_get_state()`: 线程安全获取状态快照
- `mmwave_type_name()`: 类型枚举到字符串的映射

## 具体技术实现

### 数据结构定义

**传感器类型枚举**:
```c
typedef enum {
    MMWAVE_TYPE_NONE      = 0,   // 无传感器
    MMWAVE_TYPE_MR60BHA2  = 1,   // Seeed MR60BHA2 (60 GHz)
    MMWAVE_TYPE_LD2410    = 2,   // HLK-LD2410 (24 GHz)
    MMWAVE_TYPE_MOCK      = 99,  // 模拟传感器
} mmwave_type_t;
```

**能力标志位定义**:
```c
#define MMWAVE_CAP_HEART_RATE   (1 << 0)  // 心率检测
#define MMWAVE_CAP_BREATHING    (1 << 1)  // 呼吸检测
#define MMWAVE_CAP_PRESENCE     (1 << 2)  // 存在检测
#define MMWAVE_CAP_DISTANCE     (1 << 3)  // 距离测量
#define MMWAVE_CAP_FALL         (1 << 4)  // 跌倒检测
#define MMWAVE_CAP_MULTI_TARGET (1 << 5)  // 多目标
```

**状态结构体** (`mmwave_state_t`):
```c
typedef struct {
    // 检测信息
    mmwave_type_t type;          // 传感器类型
    uint16_t      capabilities;  // 能力位掩码
    bool          detected;      // 检测成功标志

    // 生命体征 (MR60BHA2)
    float    heart_rate_bpm;     // 心率 (0 = 不可用)
    float    breathing_rate;     // 呼吸率

    // 存在检测 (LD2410 / MR60BHA2)
    bool     person_present;     // 人员存在
    float    distance_cm;        // 距离 (厘米)
    uint8_t  target_count;       // 目标数量

    // 质量指标
    uint32_t frame_count;        // 总解析帧数
    uint32_t error_count;        // 解析错误数
    int64_t  last_update_us;     // 最后更新 (微秒)
} mmwave_state_t;
```

### API 接口规范

**初始化函数**:
```c
esp_err_t mmwave_sensor_init(int uart_tx_pin, int uart_rx_pin);
```
- 参数 `-1` 表示使用默认引脚（TX=17, RX=18）
- 返回 `ESP_OK` 表示检测到传感器
- 返回 `ESP_ERR_NOT_FOUND` 表示无传感器

**状态获取函数**:
```c
bool mmwave_sensor_get_state(mmwave_state_t *state);
```
- 返回 `true` 表示数据有效（传感器已检测）
- 执行结构体内存拷贝，线程安全
- 调用方负责分配输出结构体内存

**类型名称函数**:
```c
const char *mmwave_type_name(mmwave_type_t type);
```
- 返回静态字符串，无需释放
- 未知类型返回 "None"

### 头文件保护
```c
#ifndef MMWAVE_SENSOR_H
#define MMWAVE_SENSOR_H

// ... 内容 ...

#endif /* MMWAVE_SENSOR_H */
```

## 关键代码路径与文件引用

### 包含的头文件
```c
#include <stdint.h>     // 固定宽度整数类型
#include <stdbool.h>    // 布尔类型
#include "esp_err.h"    // ESP-IDF 错误码
```

### 被包含关系

**直接包含此头文件的源文件**:
- `mmwave_sensor.c` - 实现文件
- `main.c` - 初始化调用
- `edge_processing.c` - 数据融合

**间接依赖**:
通过 `edge_processing.h` 包含，影响所有使用边缘处理的模块

### 类型使用场景

| 类型/宏 | 使用位置 | 用途 |
|---------|----------|------|
| `mmwave_type_t` | `main.c` | 传感器类型检测和日志输出 |
| `mmwave_state_t` | `edge_processing.c` | 生命体征数据融合 |
| `MMWAVE_CAP_*` | `mmwave_sensor.c` | 能力标志设置 |
| `mmwave_sensor_init()` | `main.c:244` | 系统初始化 |
| `mmwave_sensor_get_state()` | `edge_processing.c` | 获取传感器数据 |

## 依赖与外部交互

### 标准库依赖
- `<stdint.h>` - `uint8_t`, `uint16_t`, `int64_t` 等
- `<stdbool.h>` - `bool`, `true`, `false`

### ESP-IDF 依赖
- `<esp_err.h>` - `esp_err_t` 错误码类型

### 无外部模块依赖
作为基础头文件，不依赖项目内其他模块，保持最小依赖原则。

## 风险、边界与改进建议

### 已知风险

1. **ABI 兼容性**
   - 风险: 结构体字段顺序和填充影响二进制兼容性
   - 注意: ESP32 使用小端序，与 MR60BHA2 数据一致

2. **浮点精度**
   - 风险: `float` 类型的心率/呼吸率可能在长时间运行后累积误差
   - 建议: 考虑使用定点数或增加校准机制

3. **时间戳溢出**
   - 风险: `int64_t` 微秒时间戳约 29 万年溢出，实际无风险

### 边界条件

| 场景 | 定义值 |
|------|--------|
| 心率无效 | `heart_rate_bpm = 0.0f` |
| 呼吸无效 | `breathing_rate = 0.0f` |
| 距离无效 | `distance_cm = 0.0f` |
| 无目标 | `target_count = 0` |
| 传感器未检测 | `detected = false` |

### 改进建议

1. **版本控制**
   ```c
   #define MMWAVE_API_VERSION 1
   ```
   添加 API 版本宏，便于未来兼容性处理

2. **扩展状态字段**
   ```c
   uint8_t signal_quality;      // 信号质量 0-100
   uint8_t battery_level;       // 电池电量（无线传感器）
   uint32_t firmware_version;   // 传感器固件版本
   ```

3. **配置结构体**
   ```c
   typedef struct {
       int uart_num;
       int tx_pin;
       int rx_pin;
       uint32_t baud_rate;
       uint32_t timeout_ms;
   } mmwave_config_t;
   ```
   支持更灵活的初始化配置

4. **事件回调接口**
   ```c
   typedef void (*mmwave_event_cb_t)(mmwave_event_t event, void *user_data);
   esp_err_t mmwave_sensor_set_callback(mmwave_event_cb_t cb);
   ```
   支持异步事件通知（跌倒检测、存在变化）

5. **校准接口**
   ```c
   esp_err_t mmwave_sensor_calibrate(void);
   esp_err_t mmwave_sensor_set_presence_threshold(float threshold);
   ```
   支持环境自适应校准

6. **多实例支持**
   ```c
   typedef void* mmwave_handle_t;
   esp_err_t mmwave_sensor_create(const mmwave_config_t *cfg, mmwave_handle_t *out_handle);
   ```
   支持同时管理多个传感器实例
