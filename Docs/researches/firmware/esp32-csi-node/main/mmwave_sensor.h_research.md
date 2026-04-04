# mmwave_sensor.h 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/mmwave_sensor.h`
- **大小**: 3,029 bytes
- **功能**: ADR-063 mmWave 传感器驱动公共接口定义

---

## 一、场景与职责

### 1.1 定位
`mmwave_sensor.h` 是 mmWave 传感器子系统的公共头文件，定义了：
- 传感器类型枚举
- 能力标志位掩码
- 共享状态数据结构
- 驱动程序 API 接口

### 1.2 设计目标
1. **硬件抽象**: 为上层模块提供统一的传感器访问接口
2. **类型安全**: 明确的传感器类型和状态定义
3. **能力发现**: 通过能力标志支持功能查询
4. **线程安全**: 状态获取 API 设计支持并发访问

---

## 二、功能点目的

### 2.1 传感器类型枚举 (`mmwave_type_t`)
```c
typedef enum {
    MMWAVE_TYPE_NONE      = 0,   // 无传感器检测
    MMWAVE_TYPE_MR60BHA2  = 1,   // Seeed 60GHz 传感器
    MMWAVE_TYPE_LD2410    = 2,   // HLK 24GHz 传感器
    MMWAVE_TYPE_MOCK      = 99,  // QEMU 模拟传感器
} mmwave_type_t;
```

**设计考量**:
- `NONE=0` 作为默认值，未初始化时安全
- `MOCK=99` 远离正常枚举值，避免冲突
- 支持扩展：保留 3-98 用于未来传感器类型

### 2.2 能力标志系统
```c
#define MMWAVE_CAP_HEART_RATE   (1 << 0)   // 心率检测
#define MMWAVE_CAP_BREATHING    (1 << 1)   // 呼吸检测
#define MMWAVE_CAP_PRESENCE     (1 << 2)   // 存在检测
#define MMWAVE_CAP_DISTANCE     (1 << 3)   // 距离测量
#define MMWAVE_CAP_FALL         (1 << 4)   // 跌倒检测
#define MMWAVE_CAP_MULTI_TARGET (1 << 5)   // 多目标跟踪
```

**能力矩阵**:

| 传感器 | HEART_RATE | BREATHING | PRESENCE | DISTANCE | FALL | MULTI_TARGET |
|--------|:----------:|:---------:|:--------:|:--------:|:----:|:------------:|
| MR60BHA2 | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ |
| LD2410 | ✗ | ✗ | ✓ | ✓ | ✗ | ✗ |
| Mock | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

### 2.3 共享状态结构 (`mmwave_state_t`)
```c
typedef struct {
    // 检测信息
    mmwave_type_t type;          // 传感器类型
    uint16_t      capabilities;  // 能力位掩码
    bool          detected;      // 检测状态
    
    // 生命体征 (MR60BHA2)
    float    heart_rate_bpm;     // 心率 (BPM)
    float    breathing_rate;     // 呼吸率 (breaths/min)
    
    // 存在与距离
    bool     person_present;     // 人员存在标志
    float    distance_cm;        // 距离 (厘米)
    uint8_t  target_count;       // 目标数量
    
    // 质量指标
    uint32_t frame_count;        // 总帧数
    uint32_t error_count;        // 错误计数
    int64_t  last_update_us;     // 最后更新时间戳
} mmwave_state_t;
```

**内存布局**:
```
Offset  Field           Size    Alignment
0       type            4       4
4       capabilities    2       2
6       detected        1       1
7       (padding)       1       -
8       heart_rate_bpm  4       4
12      breathing_rate  4       4
16      person_present  1       1
17      (padding)       3       -
20      distance_cm     4       4
24      target_count    1       1
25      (padding)       3       -
28      frame_count     4       4
32      error_count     4       4
36      last_update_us  8       8
Total: 44 bytes
```

### 2.4 API 接口

#### 初始化
```c
esp_err_t mmwave_sensor_init(int uart_tx_pin, int uart_rx_pin);
```
- `-1` 表示使用默认引脚（TX=17, RX=18）
- 自动探测传感器类型
- 启动后台解析任务

#### 状态获取
```c
bool mmwave_sensor_get_state(mmwave_state_t *state);
```
- 线程安全的快照复制
- 返回 `false` 表示无有效数据

#### 类型名称
```c
const char *mmwave_type_name(mmwave_type_t type);
```
- 人类可读的传感器类型字符串
- 用于日志输出和调试

---

## 三、具体技术实现

### 3.1 头文件保护
```c
#ifndef MMWAVE_SENSOR_H
#define MMWAVE_SENSOR_H
...
#endif /* MMWAVE_SENSOR_H */
```

### 3.2 依赖头文件
```c
#include <stdint.h>    // 固定宽度整数类型
#include <stdbool.h>   // bool 类型
#include "esp_err.h"   // ESP-IDF 错误码
```

### 3.3 类型定义策略
- 使用 `typedef enum` 增强类型安全
- 显式赋值确保数值稳定
- 结构体字段按大小降序排列，优化内存布局

---

## 四、关键代码路径与文件引用

### 4.1 文件依赖关系
```
mmwave_sensor.h
├── <stdint.h>      // uint8_t, uint16_t, int64_t 等
├── <stdbool.h>     // bool, true, false
└── "esp_err.h"     // esp_err_t, ESP_OK 等
```

### 4.2 被引用关系
```
mmwave_sensor.h ←──┬── mmwave_sensor.c    // 实现
                   ├── main.c             // 初始化调用
                   └── edge_processing.c  // 数据融合
```

### 4.3 与 edge_processing.h 的协作
```c
// edge_processing.h 中引用 mmwave 数据
typedef struct __attribute__((packed)) {
    ...
    uint8_t  mmwave_type;       // mmwave_type_t 值
    float    mmwave_hr_bpm;     // 原始 mmWave 心率
    float    mmwave_br_bpm;     // 原始 mmWave 呼吸率
    ...
} edge_fused_vitals_pkt_t;
```

---

## 五、依赖与外部交互

### 5.1 编译时依赖
| 头文件 | 用途 |
|--------|------|
| `<stdint.h>` | 固定宽度整数类型 |
| `<stdbool.h>` | 布尔类型 |
| `"esp_err.h"` | ESP-IDF 错误码定义 |

### 5.2 运行时依赖
| 模块 | 交互方式 |
|------|----------|
| `main.c` | 调用 `mmwave_sensor_init()` 初始化 |
| `edge_processing.c` | 调用 `mmwave_sensor_get_state()` 获取数据融合 |
| UART 驱动 | 底层硬件通信 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### R1: 结构体版本兼容性
**问题**: `mmwave_state_t` 修改会影响二进制兼容性  
**影响**: 固件升级后，依赖模块可能需要重新编译  
**建议**: 添加版本字段支持未来扩展

#### R2: 浮点精度
**问题**: `float` 类型用于生命体征，精度约 7 位有效数字  
**影响**: 对心率 72.123456 BPM 的表示足够  
**现状**: 设计合理，无需修改

#### R3: 时间戳溢出
**问题**: `last_update_us` 使用 `int64_t`，约 292,471 年后溢出  
**影响**: 实际无影响  
**状态**: 安全

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| 未初始化状态获取 | 返回 `false` |
| 传感器断开 | 数据不再更新，`last_update_us` 停滞 |
| 并发访问 | 实现负责线程安全（`mmwave_sensor_get_state` 做快照复制） |

### 6.3 改进建议

#### I1: 添加版本字段
```c
typedef struct {
    uint16_t version;  // 结构体版本，当前为 1
    // ... 现有字段
} mmwave_state_t;
```

#### I2: 添加传感器序列号
```c
uint8_t sensor_serial[16];  // 传感器唯一标识
```

#### I3: 扩展能力标志
```c
#define MMWAVE_CAP_GESTURE    (1 << 6)   // 手势识别
#define MMWAVE_CAP_SLEEP_STAGE (1 << 7)  // 睡眠阶段检测
```

#### I4: 添加校准状态
```c
bool calibration_needed;     // 需要校准
float calibration_progress;  // 校准进度 0.0-1.0
```

---

## 七、设计模式

### 7.1 能力发现模式
通过位掩码实现运行时能力查询，避免硬编码传感器类型判断：
```c
if (state.capabilities & MMWAVE_CAP_HEART_RATE) {
    // 使用心率数据
}
```

### 7.2 状态快照模式
`mmwave_sensor_get_state()` 返回完整结构体副本，确保：
- 调用者获得一致的数据视图
- 避免长时间持有锁
- 支持多消费者并发读取

---

## 八、ADR-063 合规性

| 要求 | 实现状态 |
|------|----------|
| 传感器类型枚举 | ✓ `mmwave_type_t` |
| 能力标志系统 | ✓ `MMWAVE_CAP_*` |
| 共享状态结构 | ✓ `mmwave_state_t` |
| 线程安全 API | ✓ `mmwave_sensor_get_state()` |
| 类型名称服务 | ✓ `mmwave_type_name()` |
