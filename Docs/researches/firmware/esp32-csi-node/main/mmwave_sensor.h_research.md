# mmwave_sensor.h 研究报告

## 场景与职责

`mmwave_sensor.h` 是 ADR-063 毫米波传感器驱动的公共头文件，定义了：

1. **传感器类型抽象**：统一接口支持多种 mmWave 传感器型号
2. **能力声明机制**：通过标志位声明传感器支持的功能
3. **共享状态结构**：线程安全的状态访问接口
4. **跨模块集成点**：为边缘处理和主程序提供数据契约

该头文件是 mmWave 子系统与系统其余部分的唯一接口边界，实现了实现细节隐藏和模块化设计。

## 功能点目的

### 1. 传感器类型枚举 (`mmwave_type_t`)
- **目的**：类型安全地标识检测到的传感器型号
- **设计**：
  - `MMWAVE_TYPE_NONE` (0)：显式表示未检测到传感器
  - `MMWAVE_TYPE_MR60BHA2` (1)：60GHz 高精度生命体征
  - `MMWAVE_TYPE_LD2410` (2)：24GHz 低成本存在检测
  - `MMWAVE_TYPE_MOCK` (99)：测试/模拟专用

### 2. 能力标志位系统
- **目的**：运行时查询传感器能力，支持能力驱动的 UI/逻辑
- **标志定义**：
  ```c
  #define MMWAVE_CAP_HEART_RATE   (1 << 0)  /* 心率检测 */
  #define MMWAVE_CAP_BREATHING    (1 << 1)  /* 呼吸检测 */
  #define MMWAVE_CAP_PRESENCE     (1 << 2)  /* 存在检测 */
  #define MMWAVE_CAP_DISTANCE     (1 << 3)  /* 距离测量 */
  #define MMWAVE_CAP_FALL         (1 << 4)  /* 跌倒检测 */
  #define MMWAVE_CAP_MULTI_TARGET (1 << 5)  /* 多目标跟踪 */
  ```

### 3. 共享状态结构 (`mmwave_state_t`)
- **目的**：提供线程安全的数据交换格式
- **字段设计**：
  - 检测元数据：type, capabilities, detected
  - 生命体征：heart_rate_bpm, breathing_rate（MR60BHA2 专用）
  - 存在检测：person_present, distance_cm, target_count
  - 质量指标：frame_count, error_count, last_update_us

### 4. 公共 API 接口
- **`mmwave_sensor_init`**：自动检测并初始化传感器
- **`mmwave_sensor_get_state`**：获取状态快照（线程安全拷贝）
- **`mmwave_type_name`**：类型枚举到可读字符串

## 具体技术实现

### 类型定义详解

```c
/* 传感器类型枚举 */
typedef enum {
    MMWAVE_TYPE_NONE      = 0,   /* 无传感器 */
    MMWAVE_TYPE_MR60BHA2  = 1,   /* Seeed 60GHz */
    MMWAVE_TYPE_LD2410    = 2,   /* HLK 24GHz */
    MMWAVE_TYPE_MOCK      = 99,  /* 模拟模式 */
} mmwave_type_t;
```

**设计决策**：
- 使用 `typedef enum` 而非 `#define` 提供类型安全
- 显式数值赋值确保 ABI 稳定性
- MOCK 类型使用 99 避免与未来真实类型冲突

### 能力标志位设计

```c
#define MMWAVE_CAP_HEART_RATE   (1 << 0)  /* csi_get_bpm_heartrate */
#define MMWAVE_CAP_BREATHING    (1 << 1)  /* csi_get_bpm_breathing */
#define MMWAVE_CAP_PRESENCE     (1 << 2)  /* csi_get_presence */
#define MMWAVE_CAP_DISTANCE     (1 << 3)  /* 距离数据可用 */
#define MMWAVE_CAP_FALL         (1 << 4)  /* 跌倒检测 */
#define MMWAVE_CAP_MULTI_TARGET (1 << 5)  /* 多目标跟踪 */
```

**使用模式**：
```c
if (state.capabilities & MMWAVE_CAP_HEART_RATE) {
    /* 显示心率数据 */
}
```

### 状态结构设计

```c
typedef struct {
    /* 检测信息 */
    mmwave_type_t type;         /* 传感器类型 */
    uint16_t      capabilities; /* 能力标志 */
    bool          detected;     /* 检测状态 */
    
    /* 生命体征 (MR60BHA2) */
    float    heart_rate_bpm;    /* 心率 BPM */
    float    breathing_rate;    /* 呼吸率 次/分 */
    
    /* 存在和距离 (通用) */
    bool     person_present;    /* 人员存在 */
    float    distance_cm;       /* 距离厘米 */
    uint8_t  target_count;      /* 目标数量 */
    
    /* 质量指标 */
    uint32_t frame_count;       /* 总帧数 */
    uint32_t error_count;       /* 错误计数 */
    int64_t  last_update_us;    /* 最后更新微秒 */
} mmwave_state_t;
```

**内存布局**：约 48 字节，适合栈拷贝和消息传递

### API 设计原则

1. **初始化接口**：
   ```c
   esp_err_t mmwave_sensor_init(int uart_tx_pin, int uart_rx_pin);
   ```
   - `-1` 表示使用默认 GPIO（17/18）
   - 返回错误码而非断言，支持优雅降级

2. **状态获取接口**：
   ```c
   bool mmwave_sensor_get_state(mmwave_state_t *state);
   ```
   - 返回 `bool` 表示数据有效性
   - 完整结构体拷贝（非指针）确保线程安全

3. **工具函数**：
   ```c
   const char *mmwave_type_name(mmwave_type_t type);
   ```
   - 返回静态字符串，无需释放
   - 覆盖所有枚举值，包含默认值

## 关键代码路径与文件引用

### 包含关系

```
mmwave_sensor.h
├── <stdint.h>           /* 固定宽度整数 */
├── <stdbool.h>          /* bool 类型 */
└── esp_err.h            /* ESP-IDF 错误码 */
```

### 被包含关系

```
main.c ──────┐
             ├──→ mmwave_sensor.h
edge_processing.c ┘
```

### 数据流向

```
┌──────────────────┐
│ mmwave_sensor.c  │
│  (UART 任务)      │
└────────┬─────────┘
         │ 更新 s_state
         ↓
┌──────────────────┐
│ mmwave_sensor.h  │
│  (接口定义)       │
└────────┬─────────┘
         │ mmwave_sensor_get_state()
         ↓
┌──────────────────┐
│  edge_processing │
│   (数据融合)      │
└──────────────────┘
```

## 依赖与外部交互

### 标准库依赖

| 头文件 | 用途 |
|---|---|
| `<stdint.h>` | `uint8_t`, `uint16_t`, `int64_t` 等 |
| `<stdbool.h>` | `bool`, `true`, `false` |

### ESP-IDF 依赖

| 头文件 | 用途 |
|---|---|
| `esp_err.h` | `esp_err_t` 错误码类型 |

### 模块间契约

**与 main.c 的契约**：
- main.c 调用 `mmwave_sensor_init()` 启动检测
- 通过 `mmwave_sensor_get_state()` 轮询状态
- 使用 `mmwave_type_name()` 日志输出

**与 edge_processing.c 的契约**：
- edge_processing 包含此头文件
- 在融合逻辑中读取 `mmwave_state_t` 字段
- 使用 `capabilities` 判断可用数据

## 风险、边界与改进建议

### 设计风险

1. **ABI 稳定性**
   - 风险：结构体字段增减导致二进制不兼容
   - 现状：无版本字段
   - 建议：添加 `struct_version` 字段

2. **浮点 ABI**
   - 风险：`float` 字段在不同编译器/架构下布局可能不同
   - 现状：ESP32-S3 使用 IEEE 754 单精度

3. **时间戳溢出**
   - 风险：`int64_t last_update_us` 约 29 万年后溢出
   - 评估：实际无风险

### 边界条件

| 边界 | 定义 | 处理 |
|---|---|---|
| 未初始化 | `detected == false` | API 返回 false |
| 心率无效 | `heart_rate_bpm == 0.0f` | 表示无有效数据 |
| 距离无效 | `distance_cm == 0.0f` | 表示无目标 |
| 时间戳过期 | 长时间未更新 | 调用方判断 |

### 改进建议

1. **版本控制**
   ```c
   typedef struct {
       uint16_t struct_version;  /* MMWAVE_STATE_VERSION = 1 */
       /* ... 现有字段 ... */
   } mmwave_state_t;
   ```

2. **扩展能力标志**
   - 添加 `MMWAVE_CAP_SIGNAL_QUALITY` 信号质量指示
   - 添加 `MMWAVE_CAP_DIRECTION` 运动方向检测

3. **校准数据接口**
   ```c
   typedef struct {
       float noise_floor;
       float calibration_date;
   } mmwave_calibration_t;
   ```

4. **统计信息扩展**
   ```c
   typedef struct {
       float avg_hr;
       float avg_br;
       float signal_quality;
   } mmwave_statistics_t;
   ```

5. **配置接口**
   ```c
   typedef struct {
       uint8_t sensitivity;      /* 灵敏度 1-10 */
       uint16_t detection_range; /* 检测范围 cm */
   } mmwave_config_t;
   
   esp_err_t mmwave_sensor_configure(const mmwave_config_t *cfg);
   ```

### 文档建议

1. **添加 Doxygen 注释**：完整记录每个字段的单位和有效范围
2. **使用示例**：提供典型使用模式的代码片段
3. **协议文档**：链接到各传感器的官方协议规范
