# mock_csi.h 深度研究文档

## 场景与职责

`mock_csi.h` 是 ADR-061 模拟 CSI 生成器的公共接口头文件，定义了定时参数、子载波几何、测试场景枚举和状态结构体。该头文件作为模拟器与系统其他模块之间的契约，特别用于 QEMU 测试环境下的全栈功能验证。

**核心定位**: 测试接口契约 + 场景定义 + 配置常量

## 功能点目的

### 1. 时序配置
定义模拟 CSI 生成的时间参数：
- `MOCK_CSI_INTERVAL_MS`: 50ms 间隔（20Hz 采样率）
- 与真实 CSI 采集速率一致，确保测试代表性

### 2. HT20 子载波几何
定义 802.11n HT20 模式的 I/Q 数据结构：
- `MOCK_N_SUBCARRIERS`: 52 个子载波
- `MOCK_IQ_LEN`: 104 字节（52 × 2 字节 I/Q）
- 与真实 ESP32 CSI 数据结构匹配

### 3. 测试场景枚举
定义 10 个标准测试场景 + 元场景：
- 0-9: 独立测试场景
- 10 (`MOCK_SCENARIO_COUNT`): 场景总数
- 255 (`MOCK_SCENARIO_ALL`): 顺序运行所有场景

### 4. 状态监控
定义 `mock_state_t` 结构体，支持：
- 当前场景跟踪
- 帧计数统计
- 人员位置状态
- 场景时序管理

## 具体技术实现

### 常量定义

**时序参数**:
```c
#define MOCK_CSI_INTERVAL_MS    50   // 20 Hz 采样率
```

**子载波几何** (802.11n HT20):
```c
#define MOCK_N_SUBCARRIERS      52   // OFDM 子载波数
#define MOCK_IQ_LEN             (MOCK_N_SUBCARRIERS * 2)  // 104 字节
```

**场景枚举**:
```c
typedef enum {
    MOCK_SCENARIO_EMPTY         = 0,   // 空房间基线
    MOCK_SCENARIO_STATIC_PERSON = 1,   // 静态人员
    MOCK_SCENARIO_WALKING       = 2,   // 行走人员
    MOCK_SCENARIO_FALL          = 3,   // 跌倒事件
    MOCK_SCENARIO_MULTI_PERSON  = 4,   // 多人检测
    MOCK_SCENARIO_CHANNEL_SWEEP = 5,   // 信道扫描
    MOCK_SCENARIO_MAC_FILTER    = 6,   // MAC 过滤测试
    MOCK_SCENARIO_RING_OVERFLOW = 7,   // 环形缓冲区溢出
    MOCK_SCENARIO_BOUNDARY_RSSI = 8,   // RSSI 边界测试
    MOCK_SCENARIO_ZERO_LENGTH   = 9,   // 零长度错误测试

    MOCK_SCENARIO_COUNT         = 10,  // 场景总数
    MOCK_SCENARIO_ALL           = 255  // 顺序运行所有
} mock_scenario_t;
```

### 数据结构

**状态结构体** (`mock_state_t`):
```c
typedef struct {
    uint8_t  scenario;           // 当前活动场景
    uint32_t frame_count;        // 总发射帧数
    float    person_x;           // 人员 X 位置（米）
    float    person_speed;       // 移动速度（m/s）
    float    breathing_phase;    // 呼吸振荡器相位（弧度）
    float    person2_x;          // 第二人员位置
    float    person2_speed;      // 第二人员速度
    uint8_t  channel_idx;        // 信道扫描表索引
    int8_t   rssi_sweep;         // RSSI 边界扫描值
    int64_t  scenario_start_ms;  // 当前场景开始时间戳
    uint8_t  all_idx;            // SCENARIO_ALL 模式索引
} mock_state_t;
```

### API 接口

**初始化函数**:
```c
esp_err_t mock_csi_init(uint8_t scenario);
```
- 参数: `scenario` - 要运行的场景 (0-9 或 255)
- 返回: `ESP_OK` 成功, `ESP_ERR_INVALID_STATE` 已运行
- 行为: 创建周期性 esp_timer，每 50ms 注入数据

**停止函数**:
```c
void mock_csi_stop(void);
```
- 安全调用（即使定时器未运行）
- 停止并删除定时器

**帧计数查询**:
```c
uint32_t mock_csi_get_frame_count(void);
```
- 返回自初始化以来的总帧数
- 用于测试验证

### 头文件保护

```c
#ifndef MOCK_CSI_H
#define MOCK_CSI_H

#ifdef __cplusplus
extern "C" {
#endif

// ... 内容 ...

#ifdef __cplusplus
}
#endif

#endif /* MOCK_CSI_H */
```

支持 C++ 链接（WASM 模块开发）。

## 关键代码路径与文件引用

### 包含的头文件
```c
#include <stdint.h>     // 固定宽度整数
#include "esp_err.h"    // ESP-IDF 错误码
```

### 被包含关系

**直接包含**:
- `mock_csi.c` - 实现文件
- `main.c` - 初始化调用（条件编译）

**间接使用**:
- 测试脚本 `validate_qemu_output.py` 引用场景编号

### 使用场景

| 常量/类型 | 使用位置 | 用途 |
|-----------|----------|------|
| `MOCK_CSI_INTERVAL_MS` | `mock_csi.c` | 定时器周期设置 |
| `MOCK_N_SUBCARRIERS` | `mock_csi.c` | I/Q 缓冲区大小 |
| `MOCK_IQ_LEN` | `mock_csi.c` | 数据生成循环 |
| `mock_scenario_t` | `main.c`, `mock_csi.c` | 场景选择 |
| `mock_state_t` | `mock_csi.c` | 内部状态管理 |
| `mock_csi_init()` | `main.c:162` | 系统初始化 |

## 依赖与外部交互

### 标准库依赖
- `<stdint.h>` - `uint8_t`, `uint32_t`, `int64_t` 等

### ESP-IDF 依赖
- `<esp_err.h>` - `esp_err_t` 错误码

### 无项目内依赖
作为测试基础设施头文件，不依赖项目内其他模块。

### Kconfig 配置
通过 `sdkconfig.h` 间接依赖：
- `CONFIG_CSI_MOCK_ENABLED` - 启用模拟
- `CONFIG_CSI_MOCK_SCENARIO` - 默认场景

## 风险、边界与改进建议

### 已知风险

1. **场景编号硬编码**
   - 风险: 场景值在头文件、实现、测试脚本中重复定义
   - 建议: 使用统一的场景注册机制

2. **子载波数固定**
   - 风险: `MOCK_N_SUBCARRIERS=52` 仅适用于 HT20
   - 建议: 支持 HT40 (108 子载波) 配置

3. **时间戳类型**
   - 风险: `int64_t` 在 32 位系统上可能效率较低
   - 实际: ESP32-S3 支持 64 位整数，无问题

### 边界条件

| 参数 | 最小值 | 最大值 | 说明 |
|------|--------|--------|------|
| scenario | 0 | 255 | 255 为特殊值 |
| person_x | 0.0 | 6.0 | 房间宽度限制 |
| breathing_phase | 0 | 2π | 周期性归一化 |
| channel_idx | 0 | 3 | 4 信道扫描表 |

### 改进建议

1. **场景配置结构**
   ```c
   typedef struct {
       const char *name;
       uint32_t duration_ms;
       uint8_t flags;
       void (*generator)(uint8_t *iq, uint8_t *ch, int8_t *rssi);
   } mock_scenario_def_t;
   ```

2. **动态场景注册**
   ```c
   esp_err_t mock_csi_register_scenario(uint8_t id, 
                                        const mock_scenario_def_t *def);
   ```

3. **参数化场景**
   ```c
   typedef struct {
       uint8_t scenario;
       union {
           struct { float speed; } walking;
           struct { uint8_t n_persons; } multi;
           struct { int8_t rssi_min, rssi_max; } rssi_sweep;
       } params;
   } mock_scenario_params_t;
   ```

4. **场景链式执行**
   ```c
   #define MOCK_SCENARIO_CHAIN_END 0xFF
   uint8_t chain[] = {0, 1, 2, MOCK_SCENARIO_CHAIN_END};
   mock_csi_init_chain(chain);
   ```

5. **验证模式**
   ```c
   typedef enum {
       MOCK_MODE_NORMAL,      // 正常注入
       MOCK_MODE_VERIFY,      // 验证边缘处理输出
       MOCK_MODE_STRESS,      // 压力测试
   } mock_mode_t;
   ```

6. **与 CI 集成**
   ```c
   // 输出机器可解析的测试结果
   ESP_LOGI(TAG, "TEST_RESULT scenario=%u frames=%lu passed=%d",
            scenario, frame_count, test_passed);
   ```
