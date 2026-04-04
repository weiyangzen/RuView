# mmwave_sensor.h 研究文档

## 场景与职责

`mmwave_sensor.h` 是 ADR-063 mmWave 传感器驱动的公共接口头文件，定义了：

- **传感器类型枚举**: 支持 MR60BHA2、LD2410 和 Mock 模式
- **能力标志位**: 声明传感器支持的功能（心率、呼吸、存在检测等）
- **状态数据结构**: 统一的生命体征数据格式
- **公共 API**: 初始化、状态获取、类型名称转换

该头文件是传感器驱动与其他模块（如主程序、边缘处理）之间的契约接口。

## 功能点目的

### 1. 传感器类型抽象 (`mmwave_type_t`)
```c
typedef enum {
    MMWAVE_TYPE_NONE = 0,       // 未检测到传感器
    MMWAVE_TYPE_MR60BHA2 = 1,   // Seeed 60GHz (心率+呼吸+存在+距离)
    MMWAVE_TYPE_LD2410 = 2,     // HLK 24GHz (存在+距离)
    MMWAVE_TYPE_MOCK = 99,      // QEMU 模拟模式
} mmwave_type_t;
```

### 2. 能力标志系统
使用位掩码表示传感器能力，便于运行时检查和功能协商：
```c
#define MMWAVE_CAP_HEART_RATE   (1 << 0)   // 心率检测
#define MMWAVE_CAP_BREATHING    (1 << 1)   // 呼吸检测
#define MMWAVE_CAP_PRESENCE     (1 << 2)   // 存在检测
#define MMWAVE_CAP_DISTANCE     (1 << 3)   // 距离测量
#define MMWAVE_CAP_FALL         (1 << 4)   // 跌倒检测
#define MMWAVE_CAP_MULTI_TARGET (1 << 5)   // 多目标跟踪
```

### 3. 统一状态结构 (`mmwave_state_t`)
聚合所有传感器类型的数据，提供一致的访问接口：
- 检测元数据（类型、能力、是否检测到）
- 生命体征（心率、呼吸率）
- 存在与距离（人员存在状态、距离、目标数）
- 质量指标（帧计数、错误计数、最后更新时间）

### 4. 公共 API
- `mmwave_sensor_init()`: 自动检测并初始化传感器
- `mmwave_sensor_get_state()`: 线程安全地获取当前状态快照
- `mmwave_type_name()`: 将类型枚举转换为可读字符串

## 具体技术实现

### 关键数据结构

```c
/* 传感器状态结构 (56 字节，考虑对齐) */
typedef struct {
    /* 检测信息 */
    mmwave_type_t type;          // 4 bytes (enum 通常 int)
    uint16_t      capabilities;  // 2 bytes
    bool          detected;      // 1 byte (+ 1 padding)

    /* 生命体征 (MR60BHA2) */
    float    heart_rate_bpm;     // 4 bytes
    float    breathing_rate;     // 4 bytes

    /* 存在与距离 */
    bool     person_present;     // 1 byte (+ 3 padding)
    float    distance_cm;        // 4 bytes
    uint8_t  target_count;       // 1 byte (+ 3 padding)

    /* 质量指标 */
    uint32_t frame_count;        // 4 bytes
    uint32_t error_count;        // 4 bytes
    int64_t  last_update_us;     // 8 bytes
} mmwave_state_t;
```

### API 设计细节

```c
/**
 * 初始化 mmWave 传感器子系统
 * 
 * 探测配置的 UART 端口寻找已知传感器类型。如果检测到传感器，
 * 启动后台 FreeRTOS 任务解析传入帧。
 *
 * @param uart_tx_pin  UART TX GPIO (到传感器 RX)，-1 使用默认值
 * @param uart_rx_pin  UART RX GPIO (来自传感器 TX)，-1 使用默认值
 * @return ESP_OK 如果检测到传感器，ESP_ERR_NOT_FOUND 如果无传感器
 */
esp_err_t mmwave_sensor_init(int uart_tx_pin, int uart_rx_pin);

/**
 * 获取当前 mmWave 状态的快照（线程安全拷贝）
 *
 * @param state  输出状态结构
 * @return true  如果有效数据可用（传感器已检测并运行）
 */
bool mmwave_sensor_get_state(mmwave_state_t *state);

/**
 * 获取检测到的传感器类型名称字符串
 */
const char *mmwave_type_name(mmwave_type_t type);
```

## 关键代码路径与文件引用

### 包含关系

```
mmwave_sensor.h
├── <stdint.h>      // 固定宽度整数类型
├── <stdbool.h>     // bool 类型
└── esp_err.h       // ESP-IDF 错误码
```

### 被包含关系

```
main.c
├── mmwave_sensor.h      # 主程序初始化传感器

mmwave_sensor.c
├── mmwave_sensor.h      # 实现声明的 API

edge_processing.c (可能)
├── mmwave_sensor.h      # 数据融合
```

### 使用示例

```c
// main.c 中的典型用法
#include "mmwave_sensor.h"

esp_err_t mmwave_ret = mmwave_sensor_init(-1, -1);  // 使用默认引脚
if (mmwave_ret == ESP_OK) {
    mmwave_state_t mw;
    if (mmwave_sensor_get_state(&mw)) {
        ESP_LOGI(TAG, "mmWave sensor: %s (caps=0x%04x)",
                 mmwave_type_name(mw.type), mw.capabilities);
    }
} else {
    ESP_LOGI(TAG, "No mmWave sensor detected (CSI-only mode)");
}
```

## 依赖与外部交互

### 标准库依赖

| 头文件 | 用途 |
|--------|------|
| `<stdint.h>` | `uint8_t`, `uint16_t`, `int64_t` 等 |
| `<stdbool.h>` | `bool`, `true`, `false` |

### ESP-IDF 依赖

| 头文件 | 用途 |
|--------|------|
| `esp_err.h` | `esp_err_t` 错误码类型 |

### 模块交互

| 模块 | 交互方式 |
|------|----------|
| `main.c` | 包含并调用 API |
| `mmwave_sensor.c` | 实现声明 |
| `edge_processing.c` | 可能包含以获取状态 |

## 风险、边界与改进建议

### 已知风险

1. **结构体打包**
   - `mmwave_state_t` 未使用 `__attribute__((packed))`
   - 编译器可能插入填充字节，影响二进制兼容性
   - 建议：显式打包或添加 `static_assert` 验证大小

2. **枚举大小不确定**
   - `mmwave_type_t` 未指定底层类型
   - 不同编译器可能使用不同大小（int vs short）
   - 建议：显式指定 `typedef enum : uint8_t`

3. **API 版本缺失**
   - 无版本号或兼容性检查机制
   - 建议：添加 `MMWAVE_API_VERSION` 宏

### 边界条件

| 场景 | 处理 |
|------|------|
| `state == NULL` | 由实现检查（`mmwave_sensor_get_state` 返回 false） |
| 未初始化调用 | 返回 `detected = false` |
| 类型值越界 | `mmwave_type_name` 返回 "None" |

### 改进建议

1. **添加版本信息**
   ```c
   #define MMWAVE_API_VERSION_MAJOR 1
   #define MMWAVE_API_VERSION_MINOR 0
   ```

2. **扩展能力标志**
   - 添加 `MMWAVE_CAP_SIGNAL_QUALITY` 表示质量报告支持
   - 添加 `MMWAVE_CAP_DIRECTION` 表示方向检测

3. **添加配置结构**
   ```c
   typedef struct {
       int uart_tx_pin;
       int uart_rx_pin;
       uint32_t baud_rate;  // 0 = 自动检测
   } mmwave_config_t;
   ```

4. **错误码细化**
   - 当前仅返回 `ESP_OK` 或 `ESP_ERR_NOT_FOUND`
   - 建议添加 `ESP_ERR_NOT_SUPPORTED`（不支持的波特率）等
