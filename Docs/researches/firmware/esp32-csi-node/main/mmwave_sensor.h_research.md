# mmwave_sensor.h 深度研究文档

## 1. 场景与职责

`mmwave_sensor.h` 是 ADR-063 毫米波传感器子系统的公共接口头文件，定义了：

- **传感器类型枚举**：支持 MR60BHA2、LD2410 和模拟模式
- **能力标志系统**：声明传感器支持的功能集合
- **共享状态结构**：线程安全的数据交换格式
- **公共 API**：初始化、状态获取、类型名称解析

### 设计目标
1. **硬件抽象**：调用方无需关心具体传感器型号
2. **能力协商**：运行时查询传感器支持的功能
3. **零拷贝访问**：状态快照拷贝避免锁竞争
4. **可测试性**：模拟模式支持离线开发

## 2. 功能点目的

### 2.1 传感器类型枚举
```c
typedef enum {
    MMWAVE_TYPE_NONE      = 0,   // 未检测到传感器
    MMWAVE_TYPE_MR60BHA2  = 1,   // Seeed 60GHz 心率/呼吸传感器
    MMWAVE_TYPE_LD2410    = 2,   // HLK 24GHz 存在/距离传感器
    MMWAVE_TYPE_MOCK      = 99,  // QEMU 模拟传感器
} mmwave_type_t;
```

**设计考量**：
- 0 作为无效/未检测状态（C 语言惯用法）
- 99 作为模拟类型，与真实硬件明显区分
- 预留 3-98 供未来传感器扩展

### 2.2 能力标志位掩码
```c
#define MMWAVE_CAP_HEART_RATE   (1 << 0)   // 心率检测
#define MMWAVE_CAP_BREATHING    (1 << 1)   // 呼吸检测
#define MMWAVE_CAP_PRESENCE     (1 << 2)   // 存在检测
#define MMWAVE_CAP_DISTANCE     (1 << 3)   // 距离测量
#define MMWAVE_CAP_FALL         (1 << 4)   // 跌倒检测（预留）
#define MMWAVE_CAP_MULTI_TARGET (1 << 5)   // 多目标跟踪（预留）
```

**能力矩阵**：
| 传感器 | HEART_RATE | BREATHING | PRESENCE | DISTANCE |
|--------|------------|-----------|----------|----------|
| MR60BHA2 | ✓ | ✓ | ✓ | ✓ |
| LD2410 | ✗ | ✗ | ✓ | ✓ |
| MOCK | ✓ | ✓ | ✓ | ✓ |

### 2.3 共享状态结构
```c
typedef struct {
    // 检测元数据
    mmwave_type_t type;         // 传感器类型
    uint16_t      capabilities; // 能力标志位掩码
    bool          detected;     // 检测成功标志

    // 生命体征（MR60BHA2 支持）
    float    heart_rate_bpm;    // 心率（BPM），0 表示无效
    float    breathing_rate;    // 呼吸率（次/分钟）

    // 存在与测距（两者都支持）
    bool     person_present;    // 人员存在状态
    float    distance_cm;       // 最近目标距离（厘米）
    uint8_t  target_count;      // 检测到的目标数量

    // 质量指标
    uint32_t frame_count;       // 自启动以来的总帧数
    uint32_t error_count;       // 解析错误/CRC 失败计数
    int64_t  last_update_us;    // 最后有效帧的时间戳（微秒）
} mmwave_state_t;
```

## 3. 具体技术实现

### 3.1 内存布局分析

```
mmwave_state_t (预计 48-56 字节，取决于对齐)
├─ type              (4 bytes, enum)
├─ capabilities      (2 bytes, uint16)
├─ detected          (1 byte, bool)
├─ padding           (1 byte)
├─ heart_rate_bpm    (4 bytes, float)
├─ breathing_rate    (4 bytes, float)
├─ person_present    (1 byte, bool)
├─ padding           (3 bytes)
├─ distance_cm       (4 bytes, float)
├─ target_count      (1 byte, uint8)
├─ padding           (3 bytes)
├─ frame_count       (4 bytes, uint32)
├─ error_count       (4 bytes, uint32)
└─ last_update_us    (8 bytes, int64)
```

### 3.2 API 设计模式

**初始化 API**：
```c
esp_err_t mmwave_sensor_init(int uart_tx_pin, int uart_rx_pin);
```
- 参数 -1 表示使用默认 GPIO
- 返回 ESP_OK 表示传感器检测到并启动成功
- 返回 ESP_ERR_NOT_FOUND 表示无传感器响应

**状态获取 API**：
```c
bool mmwave_sensor_get_state(mmwave_state_t *state);
```
- 返回 true 表示有效数据可用
- 内部执行 `memcpy` 实现快照拷贝
- 调用方负责分配状态结构内存

**工具函数**：
```c
const char *mmwave_type_name(mmwave_type_t type);
```
- 返回静态字符串，无需释放
- 支持所有枚举值，未知类型返回 "None"

## 4. 关键代码路径与文件引用

### 4.1 引用关系图

```
mmwave_sensor.h
    ↑
    ├── mmwave_sensor.c      # 实现文件
    ├── main.c               # 系统初始化调用
    └── edge_processing.h    # 数据融合（可能引用状态结构）
```

### 4.2 主程序集成点

```c
// main.c:244-276
esp_err_t mmwave_ret = mmwave_sensor_init(-1, -1);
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

### 4.3 配置依赖

- 无直接 Kconfig 依赖
- 通过 `CONFIG_CSI_MOCK_ENABLED` 间接控制模拟模式

## 5. 依赖与外部交互

### 5.1 标准库依赖

```c
#include <stdint.h>   // 固定宽度整数类型
#include <stdbool.h>  // bool 类型
#include "esp_err.h"  // ESP-IDF 错误码
```

### 5.2 与边缘处理层协作

虽然头文件不直接引用 edge_processing.h，但设计意图明确：

```c
// 边缘处理层可通过以下方式融合数据：
mmwave_state_t mw;
if (mmwave_sensor_get_state(&mw)) {
    // 融合 CSI 和 mmWave 的存在检测结果
    fused_presence = csi_presence || mw.person_present;
    
    // 使用 mmWave 距离校准 CSI 测距
    if (mw.distance_cm > 0) {
        calibration_distance = mw.distance_cm;
    }
}
```

## 6. 风险、边界与改进建议

### 6.1 接口契约风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 空指针 | `state` 参数可能为 NULL | 实现层检查（已实现） |
| 未初始化 | 结构体字段可能未清零 | 调用方使用前应 memset |
| 精度损失 | float 精度对医学应用可能不足 | 文档注明非医疗级 |

### 6.2 扩展性边界

**当前限制**：
- 单目标距离（`distance_cm` 为标量）
- 无原始 I/Q 数据访问
- 无传感器配置接口（灵敏度、范围等）

**预留扩展点**：
```c
// 建议：多目标支持
#define MMWAVE_MAX_TARGETS 4
typedef struct {
    float distance_cm;
    uint8_t energy;
} mmwave_target_t;

// 在 mmwave_state_t 中添加：
mmwave_target_t targets[MMWAVE_MAX_TARGETS];
```

### 6.3 改进建议

1. **版本控制**：
   ```c
   #define MMWAVE_API_VERSION 1
   // 在状态结构中添加版本字段，支持未来扩展
   ```

2. **配置接口**：
   ```c
   // 建议添加运行时配置 API
   esp_err_t mmwave_set_sensitivity(uint8_t level);  // 1-10
   esp_err_t mmwave_set_range(uint16_t min_cm, uint16_t max_cm);
   ```

3. **诊断接口**：
   ```c
   // 建议添加诊断查询
   typedef struct {
       uint32_t uart_frame_errors;
       uint32_t uart_fifo_overruns;
       uint32_t checksum_failures;
       int32_t rssi;  // 如传感器支持
   } mmwave_diag_t;
   
   bool mmwave_get_diagnostics(mmwave_diag_t *diag);
   ```

4. **事件回调**：
   ```c
   // 建议添加异步事件通知
   typedef enum {
       MMWAVE_EVENT_PRESENCE_ON,
       MMWAVE_EVENT_PRESENCE_OFF,
       MMWAVE_EVENT_FALL_DETECTED,
   } mmwave_event_t;
   
   typedef void (*mmwave_event_cb_t)(mmwave_event_t event, void *ctx);
   esp_err_t mmwave_register_callback(mmwave_event_cb_t cb, void *ctx);
   ```

5. **校准接口**：
   ```c
   // 建议添加环境校准
   esp_err_t mmwave_start_calibration(void);
   esp_err_t mmwave_get_calibration_status(bool *complete);
   ```
