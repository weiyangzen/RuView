# mock_csi.h 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/mock_csi.h`
- **大小**: 4,012 bytes
- **功能**: ADR-061 Mock CSI 生成器公共接口定义

---

## 一、场景与职责

### 1.1 定位
`mock_csi.h` 是 Mock CSI 生成器的公共头文件，定义了：
- 测试场景枚举
- HT20 子载波几何参数
- 状态数据结构
- 驱动程序 API 接口

### 1.2 设计目标
1. **测试场景标准化**: 明确定义 10 种标准测试场景
2. **物理模型参数**: 提供 I/Q 生成的几何参数
3. **易用性**: 简单的初始化/停止/查询 API
4. **可扩展性**: 支持自定义场景扩展

---

## 二、功能点目的

### 2.1 时序参数
```c
#define MOCK_CSI_INTERVAL_MS    50   // 20 Hz 采样率
```

**设计考量**:
- 20 Hz 是 CSI 处理的典型频率
- 50ms 间隔与真实 WiFi 数据包到达率匹配
- 足够低以避免 QEMU 性能问题

### 2.2 HT20 子载波几何
```c
#define MOCK_N_SUBCARRIERS      52   // OFDM HT20 子载波数
#define MOCK_IQ_LEN             (MOCK_N_SUBCARRIERS * 2)  // 104 bytes
```

**802.11n HT20 子载波布局**:
```
总子载波: 64 (FFT 大小)
数据子载波: 52
导频子载波: 4
保护带: 8 (每侧 4 个)

索引映射:
-26 到 -1: 26 个负频率子载波
0: DC (空)
+1 到 +26: 26 个正频率子载波
```

### 2.3 测试场景枚举 (`mock_scenario_t`)
```c
typedef enum {
    MOCK_SCENARIO_EMPTY         = 0,   // 空房间基线
    MOCK_SCENARIO_STATIC_PERSON = 1,   // 静态人员呼吸
    MOCK_SCENARIO_WALKING       = 2,   // 行走人员
    MOCK_SCENARIO_FALL          = 3,   // 跌倒事件
    MOCK_SCENARIO_MULTI_PERSON  = 4,   // 多人场景
    MOCK_SCENARIO_CHANNEL_SWEEP = 5,   // 信道扫描
    MOCK_SCENARIO_MAC_FILTER    = 6,   // MAC 过滤测试
    MOCK_SCENARIO_RING_OVERFLOW = 7,   // 环形缓冲区溢出
    MOCK_SCENARIO_BOUNDARY_RSSI = 8,   // RSSI 边界测试
    MOCK_SCENARIO_ZERO_LENGTH   = 9,   // 零长度错误

    MOCK_SCENARIO_COUNT         = 10,  // 场景总数
    MOCK_SCENARIO_ALL           = 255  // 顺序运行所有场景
} mock_scenario_t;
```

**场景分类**:
| 类别 | 场景 | 测试目标 |
|------|------|----------|
| 基线 | EMPTY | 噪声基线校准 |
| 单人 | STATIC_PERSON, WALKING, FALL | 基本检测算法 |
| 多人 | MULTI_PERSON | 分离算法 |
| 系统 | CHANNEL_SWEEP, MAC_FILTER | 系统功能 |
| 边界 | RING_OVERFLOW, BOUNDARY_RSSI, ZERO_LENGTH | 鲁棒性 |

### 2.4 状态结构 (`mock_state_t`)
```c
typedef struct {
    uint8_t  scenario;          // 当前场景 ID
    uint32_t frame_count;       // 总帧计数
    float    person_x;          // 人员 X 位置 (米)
    float    person_speed;      // 移动速度 (m/s)
    float    breathing_phase;   // 呼吸相位 (弧度)
    float    person2_x;         // 第二人 X 位置
    float    person2_speed;     // 第二人速度
    uint8_t  channel_idx;       // 信道索引
    int8_t   rssi_sweep;        // RSSI 扫描值
    int64_t  scenario_start_ms; // 场景开始时间戳
    uint8_t  all_idx;           // SCENARIO_ALL 模式索引
} mock_state_t;
```

**内存布局**:
```
Offset  Field              Size  Alignment
0       scenario           1     1
1       (padding)          3     -
4       frame_count        4     4
8       person_x           4     4
12      person_speed       4     4
16      breathing_phase    4     4
20      person2_x          4     4
24      person2_speed      4     4
28      channel_idx        1     1
29      rssi_sweep         1     1
30      (padding)          2     -
32      scenario_start_ms  8     8
40      all_idx            1     1
41      (padding)          3     -
Total: 44 bytes (对齐到 44)
```

### 2.5 API 接口

#### 初始化与启动
```c
esp_err_t mock_csi_init(uint8_t scenario);
```
- **参数**: `scenario` - 场景 ID (0-9) 或 255 (ALL)
- **返回**: `ESP_OK` 成功，`ESP_ERR_INVALID_STATE` 已运行
- **副作用**: 创建并启动周期性定时器

#### 停止
```c
void mock_csi_stop(void);
```
- **安全**: 可多次调用，无运行时错误
- **清理**: 停止并删除定时器

#### 状态查询
```c
uint32_t mock_csi_get_frame_count(void);
```
- **用途**: 测试验证帧生成数量
- **线程安全**: 只读访问 `s_state.frame_count`

---

## 三、具体技术实现

### 3.1 头文件保护
```c
#ifndef MOCK_CSI_H
#define MOCK_CSI_H
...
#endif /* MOCK_CSI_H */
```

### 3.2 C++ 兼容性
```c
#ifdef __cplusplus
extern "C" {
#endif
...
#ifdef __cplusplus
}
#endif
```

### 3.3 依赖头文件
```c
#include <stdint.h>     // 固定宽度整数
#include "esp_err.h"    // ESP-IDF 错误码
```

---

## 四、关键代码路径与文件引用

### 4.1 文件依赖关系
```
mock_csi.h
├── <stdint.h>       // uint8_t, uint32_t, int64_t
└── "esp_err.h"      // esp_err_t
```

### 4.2 被引用关系
```
mock_csi.h ←──┬── mock_csi.c      // 实现
              ├── main.c          // 条件包含和初始化
              └── (其他测试文件)   // 可能直接使用场景枚举
```

### 4.3 条件包含模式
在 `main.c` 中的使用：
```c
#ifdef CONFIG_CSI_MOCK_ENABLED
#include "mock_csi.h"
#endif

// ...

#ifdef CONFIG_CSI_MOCK_ENABLED
    mock_csi_init(CONFIG_CSI_MOCK_SCENARIO);
#else
    csi_collector_init();
#endif
```

---

## 五、依赖与外部交互

### 5.1 编译时依赖
| 头文件 | 用途 |
|--------|------|
| `<stdint.h>` | 固定宽度整数类型 |
| `"esp_err.h"` | ESP-IDF 错误码 |

### 5.2 运行时依赖
| 模块 | 交互方式 |
|------|----------|
| `main.c` | 条件调用 `mock_csi_init()` |
| `edge_processing.c` | 接收注入的 CSI 帧 |
| `esp_timer` | 底层定时器驱动 |

### 5.3 Kconfig 配置依赖
```
CONFIG_CSI_MOCK_ENABLED=y          // 启用 Mock 模块
CONFIG_CSI_MOCK_SCENARIO=255       // 默认场景 (ALL)
CONFIG_CSI_MOCK_SCENARIO_DURATION_MS=5000  // 场景时长
CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT=y // 跳过 WiFi
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### R1: 场景 ID 硬编码
**问题**: 场景编号 0-9 是硬编码的魔法数字  
**影响**: 添加新场景时需要同步更新所有使用处  
**建议**: 使用枚举值而非字面量

#### R2: SCENARIO_ALL 魔法值
**问题**: 255 作为 ALL 的标识是魔法数字  
**建议**: 使用显式枚举或常量

#### R3: 状态结构暴露
**问题**: `mock_state_t` 定义在头文件中，但仅内部使用  
**影响**: 不必要的编译依赖  
**建议**: 移至 `.c` 文件，头文件仅保留 API

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| 无效场景 ID | 实现中默认使用 EMPTY 场景 |
| 重复初始化 | 返回错误，不重置状态 |
| 未初始化查询 | 返回 0（静态变量默认） |

### 6.3 改进建议

#### I1: 场景元数据
```c
// 建议添加
typedef struct {
    const char *name;
    const char *description;
    uint32_t expected_duration_ms;
    uint32_t expected_frames;
} mock_scenario_info_t;

const mock_scenario_info_t* mock_csi_get_scenario_info(uint8_t scenario);
```

#### I2: 场景组合
```c
// 建议添加
#define MOCK_SCENARIO_QUICK_TEST  0x100  // 快速测试组合
#define MOCK_SCENARIO_FULL_TEST   0x101  // 完整测试组合
```

#### I3: 运行时场景查询
```c
// 建议添加
uint8_t mock_csi_get_current_scenario(void);
int64_t mock_csi_get_scenario_elapsed_ms(void);
```

#### I4: 自定义场景注册
```c
// 建议添加
typedef void (*mock_generator_fn_t)(uint8_t *iq_buf, uint8_t *channel, int8_t *rssi);

esp_err_t mock_csi_register_custom(uint8_t scenario_id, mock_generator_fn_t generator);
```

#### I5: 场景参数化
```c
// 建议添加
typedef struct {
    float breathing_rate_hz;    // 默认 0.25
    float walking_speed_ms;     // 默认 1.0
    float room_width_m;         // 默认 6.0
    float noise_level;          // 默认 3.0
} mock_scenario_params_t;

esp_err_t mock_csi_set_params(const mock_scenario_params_t *params);
```

---

## 七、设计模式

### 7.1 场景模式 (Scenario Pattern)
将不同测试条件封装为独立场景，支持：
- 单独测试特定功能
- 顺序执行全量测试
- 易于扩展新场景

### 7.2 状态机模式
`mock_state_t` 记录当前场景状态，支持：
- 场景切换时重置状态
- 场景内状态持续累积
- 时间驱动的场景推进

---

## 八、ADR-061 合规性

| 要求 | 实现状态 |
|------|----------|
| 场景枚举定义 | ✓ `mock_scenario_t` |
| 子载波几何 | ✓ `MOCK_N_SUBCARRIERS`, `MOCK_IQ_LEN` |
| 状态结构 | ✓ `mock_state_t` |
| 初始化 API | ✓ `mock_csi_init()` |
| 停止 API | ✓ `mock_csi_stop()` |
| 查询 API | ✓ `mock_csi_get_frame_count()` |
| C++ 兼容 | ✓ `extern "C"` 包裹 |
