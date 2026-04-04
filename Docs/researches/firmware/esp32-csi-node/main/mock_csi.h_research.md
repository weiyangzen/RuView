# mock_csi.h 研究文档

## 场景与职责

`mock_csi.h` 是 ADR-061 Mock CSI 生成器的公共接口头文件，定义了：

- **时序常量**: CSI 帧生成间隔（20Hz = 50ms）
- **子载波几何**: HT20 模式下的 52 个子载波，104 字节 I/Q 数据
- **场景枚举**: 10 种测试场景标识符
- **状态结构**: 生成器内部状态暴露（用于调试和测试验证）
- **公共 API**: 初始化、停止、获取帧计数

该头文件是 Mock CSI 模块与主程序之间的契约，支持 QEMU 无硬件测试环境。

## 功能点目的

### 1. 时序配置
```c
#define MOCK_CSI_INTERVAL_MS    50   // 20 Hz 采样率
```
与真实 CSI 采集速率一致，确保测试的真实性。

### 2. HT20 子载波几何
```c
#define MOCK_N_SUBCARRIERS      52   // OFDM HT20 子载波数
#define MOCK_IQ_LEN             104  // 52 * 2 bytes (I + Q)
```
匹配 ESP32 WiFi 驱动在 HT20 模式下的 CSI 数据格式。

### 3. 测试场景枚举
```c
typedef enum {
    MOCK_SCENARIO_EMPTY = 0,         // 空房间基线
    MOCK_SCENARIO_STATIC_PERSON = 1, // 静态人员
    MOCK_SCENARIO_WALKING = 2,       // 行走
    MOCK_SCENARIO_FALL = 3,          // 跌倒事件
    MOCK_SCENARIO_MULTI_PERSON = 4,  // 多人员
    MOCK_SCENARIO_CHANNEL_SWEEP = 5, // 信道扫描
    MOCK_SCENARIO_MAC_FILTER = 6,    // MAC 过滤测试
    MOCK_SCENARIO_RING_OVERFLOW = 7, // 环形缓冲区溢出
    MOCK_SCENARIO_BOUNDARY_RSSI = 8, // RSSI 边界测试
    MOCK_SCENARIO_ZERO_LENGTH = 9,   // 零长度错误
    MOCK_SCENARIO_COUNT = 10,        // 场景总数
    MOCK_SCENARIO_ALL = 255          // 顺序运行所有
} mock_scenario_t;
```

### 4. 状态结构
```c
typedef struct {
    uint8_t  scenario;          // 当前场景
    uint32_t frame_count;       // 总帧数（测试验证用）
    float    person_x;          // 人员位置
    float    person_speed;      // 移动速度
    float    breathing_phase;   // 呼吸相位
    float    person2_x;         // 第二人位置
    float    person2_speed;     // 第二人速度
    uint8_t  channel_idx;       // 信道索引
    int8_t   rssi_sweep;        // RSSI 扫描值
    int64_t  scenario_start_ms; // 场景开始时间
    uint8_t  all_idx;           // SCENARIO_ALL 索引
} mock_state_t;
```

### 5. 公共 API
- `mock_csi_init()`: 启动生成器，选择场景
- `mock_csi_stop()`: 停止并清理资源
- `mock_csi_get_frame_count()`: 获取已生成帧数（测试断言）

## 具体技术实现

### 常量定义详解

```c
/* 时序 */
#define MOCK_CSI_INTERVAL_MS    50   // 20 Hz = 50ms 周期

/* HT20 子载波几何
 * 
 * 802.11n HT20 使用 64 点 FFT，其中：
 * - 52 个数据子载波（含 4 个导频）
 * - 12 个空子载波（直流和边带保护）
 * CSI 报告包含所有 52 个子载波的 I/Q
 */
#define MOCK_N_SUBCARRIERS      52
#define MOCK_IQ_LEN             (MOCK_N_SUBCARRIERS * 2)  // 104 bytes

/* 场景枚举
 * 
 * 场景 0-9：独立测试场景
 * 255 (0xFF)：元场景，顺序执行 0-9
 */
```

### API 设计

```c
/**
 * 初始化并启动 Mock CSI 生成器
 *
 * 创建周期性 esp_timer，每 MOCK_CSI_INTERVAL_MS 触发一次，
 * 注入合成 CSI 帧到 edge_enqueue_csi()
 *
 * @param scenario  场景 ID (0-9) 或 MOCK_SCENARIO_ALL (255)
 * @return ESP_OK 成功，ESP_ERR_INVALID_STATE 如果已在运行
 */
esp_err_t mock_csi_init(uint8_t scenario);

/**
 * 停止并销毁 Mock CSI 定时器
 *
 * 安全调用，即使定时器未运行也不会出错
 */
void mock_csi_stop(void);

/**
 * 获取自初始化以来生成的总帧数
 *
 * @return 帧数（用于测试验证）
 */
uint32_t mock_csi_get_frame_count(void);
```

### C++ 兼容性
```c
#ifdef __cplusplus
extern "C" {
#endif
// ... 声明 ...
#ifdef __cplusplus
}
#endif
```

## 关键代码路径与文件引用

### 包含关系

```
mock_csi.h
├── <stdint.h>      // uint8_t, uint32_t 等
└── esp_err.h       // esp_err_t
```

### 被包含关系

```
main.c
├── mock_csi.h      // 主程序条件编译包含

mock_csi.c
├── mock_csi.h      // 实现声明

edge_processing.h (可能)
├── mock_csi.h      // 了解 I/Q 长度常量
```

### 使用示例

```c
// main.c 中的典型用法
#ifdef CONFIG_CSI_MOCK_ENABLED
#include "mock_csi.h"

// 启动场景 3（跌倒测试）
esp_err_t mock_ret = mock_csi_init(3);
if (mock_ret != ESP_OK) {
    ESP_LOGE(TAG, "Mock CSI init failed");
}

// 后续获取帧数验证
uint32_t frames = mock_csi_get_frame_count();
ESP_LOGI(TAG, "Generated %lu frames", frames);
#endif
```

## 依赖与外部交互

### 标准库依赖

| 头文件 | 用途 |
|--------|------|
| `<stdint.h>` | 固定宽度整数 |

### ESP-IDF 依赖

| 头文件 | 用途 |
|--------|------|
| `esp_err.h` | 错误码类型 |

### 模块交互

| 模块 | 交互方式 |
|------|----------|
| `main.c` | 条件编译包含，调用 API |
| `mock_csi.c` | 实现声明的 API |
| `edge_processing.c` | 接收注入的 CSI 数据 |

## 风险、边界与改进建议

### 已知风险

1. **场景 ID 无验证**
   - 头文件不验证传入的 scenario 值
   - 越界值可能导致未定义行为
   - 建议：实现中添加范围检查

2. **状态结构暴露**
   - `mock_state_t` 包含内部实现细节
   - 修改可能影响二进制兼容性
   - 建议：标记为内部使用，或添加版本字段

3. **缺少错误码定义**
   - 仅使用标准 `esp_err_t`，无模块特定错误
   - 建议：添加 `MOCK_ERR_INVALID_SCENARIO` 等

### 边界条件

| 场景 | 处理 |
|------|------|
| scenario > 9 && != 255 | 实现中默认到 empty 场景 |
| 定时器创建失败 | 返回 ESP_ERR 并清理 |
| 重复初始化 | 返回 `ESP_ERR_INVALID_STATE` |

### 改进建议

1. **添加场景名称函数**
   ```c
   const char* mock_scenario_name(uint8_t scenario);
   ```

2. **运行时场景切换**
   ```c
   esp_err_t mock_csi_switch_scenario(uint8_t new_scenario);
   ```

3. **状态快照 API**
   ```c
   void mock_csi_get_state(mock_state_t* state);
   ```

4. **自定义场景支持**
   ```c
   typedef void (*mock_generator_fn)(uint8_t* iq, uint8_t* ch, int8_t* rssi);
   esp_err_t mock_csi_register_custom(uint8_t id, mock_generator_fn fn);
   ```

5. **添加版本信息**
   ```c
   #define MOCK_CSI_VERSION_MAJOR 1
   #define MOCK_CSI_VERSION_MINOR 0
   ```
