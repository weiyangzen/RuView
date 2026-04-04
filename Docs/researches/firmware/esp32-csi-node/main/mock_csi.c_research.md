# mock_csi.c 深度研究文档

## 场景与职责

`mock_csi.c` 实现了 ADR-061 规范的模拟 CSI 生成器，专为 ESP32-S3 QEMU 测试环境设计。该模块通过 `esp_timer` 周期性生成合成 CSI 帧，直接注入边缘处理流水线，使得在没有 WiFi 硬件的情况下仍能进行全栈信号处理、生命体征提取和存在检测算法的测试验证。

**核心定位**: 测试基础设施 + 信号模型仿真器 + 场景生成器

## 功能点目的

### 1. 合成信号生成
基于物理模型生成 I/Q 数据：
- **幅度模型**: 基础幅度 + 高斯分布的人员影响 + 噪声
- **相位模型**: 基础相位 + 距离相位 + 呼吸调制 + 噪声
- **LFSR 噪声**: 使用 32 位伽罗瓦 LFSR 生成确定性伪随机噪声

### 2. 多场景测试支持
提供 10 个预定义测试场景：
- **场景 0 (EMPTY)**: 空房间基线测试
- **场景 1 (STATIC_PERSON)**: 静态人员呼吸检测
- **场景 2 (WALKING)**: 行走人员移动检测
- **场景 3 (FALL)**: 跌倒事件检测（相位突变）
- **场景 4 (MULTI_PERSON)**: 多人同时检测
- **场景 5 (CHANNEL_SWEEP)**: 信道切换测试
- **场景 6 (MAC_FILTER)**: MAC 地址过滤测试
- **场景 7 (RING_OVERFLOW)**: 环形缓冲区溢出测试
- **场景 8 (BOUNDARY_RSSI)**: RSSI 边界值测试
- **场景 9 (ZERO_LENGTH)**: 错误处理测试（零长度数据）
- **场景 255 (ALL)**: 顺序运行所有场景

### 3. 物理信号建模
```
A_k(t) = A_base + A_person * exp(-d_k^2 / sigma^2) + noise
phi_k(t) = phi_base + (2*pi*d / lambda) + breathing_mod(t) + noise
```

### 4. 边界条件测试
- 信道频率计算（2.4GHz/5GHz）
- RSSI 范围扫描（-90 到 -10 dBm）
- 突发数据测试（1000 帧连续注入）

## 具体技术实现

### 关键流程

**初始化流程**:
```
mock_csi_init(scenario)
├── 验证未重复初始化
├── 重置状态结构
├── 设置初始位置和速度
├── 记录场景开始时间
├── 重置 LFSR 到确定性种子 (0xDEADBEEF)
├── 处理 SCENARIO_ALL 模式
└── 创建并启动 esp_timer (50ms 周期)
```

**定时器回调流程**:
```
mock_timer_cb()
├── 检查场景完成标志
├── 检查场景超时（SCENARIO_ALL 模式）
├── 调用场景生成函数
│   ├── gen_empty()
│   ├── gen_static_person()
│   ├── gen_walking()
│   ├── gen_fall()
│   ├── gen_multi_person()
│   ├── gen_channel_sweep()
│   ├── gen_mac_filter()
│   ├── gen_ring_overflow()
│   ├── gen_boundary_rssi()
│   └── gen_zero_length()
├── 注入数据到 edge_enqueue_csi()
└── 周期性日志输出
```

### 数据结构

**模块状态** (`mock_state_t`):
```c
typedef struct {
    uint8_t  scenario;           // 当前场景
    uint32_t frame_count;        // 总帧数
    float    person_x;           // 人员 X 位置 (米)
    float    person_speed;       // 移动速度 (m/s)
    float    breathing_phase;    // 呼吸相位 (弧度)
    float    person2_x;          // 第二人员位置
    float    person2_speed;      // 第二人员速度
    uint8_t  channel_idx;        // 信道索引
    int8_t   rssi_sweep;         // RSSI 扫描值
    int64_t  scenario_start_ms;  // 场景开始时间
    uint8_t  all_idx;            // SCENARIO_ALL 索引
} mock_state_t;
```

**LFSR 状态**:
```c
static uint32_t s_lfsr = 0xDEADBEEF;
// 多项式: x^32 + x^31 + x^29 + x^1 (0xD0000001)
```

### 物理常数

```c
#define SPEED_OF_LIGHT_MHZ  300.0f      // c (m * MHz)
#define FREQ_CH6_MHZ        2437.0f     // 信道 6 中心频率
#define LAMBDA_CH6          (SPEED_OF_LIGHT_MHZ / FREQ_CH6_MHZ)  // ~0.123m
#define BREATHING_FREQ_HZ   0.25f       // 15 次/分钟
#define BREATHING_AMP_RAD   0.3f        // 呼吸调制幅度
#define WALK_SPEED_MS       1.0f        // 行走速度
#define ROOM_WIDTH_M        6.0f        // 房间宽度
#define PERSON_SIGMA        8.0f        // 高斯影响范围
#define A_BASE              80.0f       // 基础幅度
#define A_PERSON            40.0f       // 人员影响幅度
#define NOISE_AMP           3.0f        // 噪声幅度
#define PHASE_NOISE_AMP     0.05f       // 相位噪声
```

### 核心信号生成算法

**I/Q 生成函数**:
```c
static void generate_person_iq(uint8_t *iq_buf, float person_x,
                                float breathing, bool has_person,
                                float lambda)
{
    for (int k = 0; k < MOCK_N_SUBCARRIERS; k++) {
        // 子载波 k 到人员的距离
        float d_k = (float)k - person_x * (MOCK_N_SUBCARRIERS / ROOM_WIDTH_M);

        // 幅度模型: 基础 + 高斯影响 + 噪声
        float amp = A_BASE;
        if (has_person) {
            float gauss = expf(-(d_k * d_k) / (2.0f * PERSON_SIGMA * PERSON_SIGMA));
            amp += A_PERSON * gauss;
        }
        amp += NOISE_AMP * lfsr_float();

        // 相位模型: 基础 + 距离 + 呼吸 + 噪声
        float phase = (float)k * 0.1f;
        if (has_person) {
            float d_meters = fabsf(d_k) * (ROOM_WIDTH_M / MOCK_N_SUBCARRIERS);
            phase += (2.0f * M_PI * d_meters) / lambda;
            phase += BREATHING_AMP_RAD * sinf(breathing);
        }
        phase += PHASE_NOISE_AMP * lfsr_float();

        // 转换为 I/Q (int8)
        iq_buf[k * 2]     = (uint8_t)clamp_i8((int32_t)(amp * cosf(phase)));
        iq_buf[k * 2 + 1] = (uint8_t)clamp_i8((int32_t)(amp * sinf(phase)));
    }
}
```

**LFSR 随机数生成**:
```c
static uint32_t lfsr_next(void) {
    uint32_t lsb = s_lfsr & 1u;
    s_lfsr >>= 1;
    if (lsb) {
        s_lfsr ^= 0xD0000001u;  // 多项式
    }
    return s_lfsr;
}

static float lfsr_float(void) {
    uint32_t r = lfsr_next();
    return ((float)(r & 0xFFFF) / 32768.0f) - 1.0f;  // [-1.0, +1.0]
}
```

### 场景实现细节

**跌倒场景 (FALL)**:
```c
static void gen_fall(uint8_t *iq_buf, uint8_t *channel, int8_t *rssi) {
    // 跌倒发生在场景 70% 时间点
    uint32_t fall_start = (duration * 70) / 100;
    uint32_t fall_end   = fall_start + (FALL_FRAME_COUNT * MOCK_CSI_INTERVAL_MS);
    
    if (elapsed >= fall_start && elapsed < fall_end) {
        extra_phase = FALL_PHASE_JUMP;  // 3.14 弧度相位跳变
    }
    // ...
}
```

**MAC 过滤场景**:
```c
static void gen_mac_filter(uint8_t *iq_buf, uint8_t *channel, int8_t *rssi,
                           bool *skip_inject) {
    // 首次调用时设置过滤 MAC
    if (!s_mac_filter_initialized) {
        memcpy(g_nvs_config.filter_mac, s_good_mac, 6);
        g_nvs_config.filter_mac_set = 1;
    }
    // 奇数帧跳过注入（模拟错误 MAC）
    if ((s_state.frame_count & 1) != 0) {
        *skip_inject = true;
    }
}
```

**环形缓冲区溢出场景**:
```c
static void gen_ring_overflow(uint8_t *iq_buf, uint8_t *channel, int8_t *rssi,
                              uint16_t *burst_count) {
    if (!s_overflow_burst_done) {
        *burst_count = OVERFLOW_BURST_COUNT;  // 1000 帧突发
        s_overflow_burst_done = true;
    }
}
```

## 关键代码路径与文件引用

### 头文件依赖
```c
#include "sdkconfig.h"          // 条件编译
#include "mock_csi.h"           // 自身头文件
#include "edge_processing.h"    // 数据注入
#include "nvs_config.h"         // MAC 过滤场景使用
#include "esp_log.h"            // 日志
#include "esp_timer.h"          // 定时器
```

### 调用关系

**被调用方** (导出 API):
- `mock_csi_init()` - `main.c:162` 初始化调用
- `mock_csi_stop()` - 测试结束清理
- `mock_csi_get_frame_count()` - 测试验证

**调用方** (依赖模块):
- `edge_enqueue_csi()` - `edge_processing.c` 数据注入
- `g_nvs_config` - 全局配置（MAC 过滤场景）

### 条件编译

```c
#ifdef CONFIG_CSI_MOCK_ENABLED
// ... 完整实现 ...
#endif /* CONFIG_CSI_MOCK_ENABLED */
```

整个文件被包裹在条件编译中，生产构建时完全排除。

## 依赖与外部交互

### ESP-IDF 依赖
- `esp_timer.h` - 高精度定时器 API
- `esp_log.h` - 日志系统
- `freertos/FreeRTOS.h` - 任务延迟

### 项目模块依赖
- `edge_processing.h` - `edge_enqueue_csi()` 数据注入
- `nvs_config.h` - `g_nvs_config` 全局配置
- `mock_csi.h` - 常量定义

### 数学库依赖
- `<math.h>` - `sinf()`, `cosf()`, `expf()`, `fabsf()`, `atan2f()`

### 配置依赖
- `CONFIG_CSI_MOCK_ENABLED` - 启用模拟
- `CONFIG_CSI_MOCK_SCENARIO` - 默认场景
- `CONFIG_CSI_MOCK_SCENARIO_DURATION_MS` - 场景持续时间

## 风险、边界与改进建议

### 已知风险

1. **浮点精度累积误差**
   - 风险: 长时间运行的 `breathing_phase` 累积可能溢出
   - 缓解: 已添加 2π 归一化
   ```c
   if (s_state.breathing_phase > 2.0f * M_PI) {
       s_state.breathing_phase -= 2.0f * M_PI;
   }
   ```

2. **定时器精度**
   - 风险: FreeRTOS 软件定时器精度约 1 个 tick，可能抖动
   - 影响: 20Hz 采样率可能不完全精确

3. **内存使用**
   - 风险: I/Q 缓冲区 `iq_buf[MOCK_IQ_LEN]` 在栈上分配（104 字节）
   - 状态: 安全，未超过典型任务栈限制

4. **场景转换竞态**
   - 风险: `advance_scenario()` 修改状态时定时器可能中断
   - 缓解: ESP-IDF 定时器回调在任务上下文执行，非 ISR

### 边界条件

| 场景 | 边界条件 | 处理 |
|------|----------|------|
| 信道计算 | 无效信道号 | 默认返回信道 6 (2437 MHz) |
| I/Q 裁剪 | 幅度超出 int8 范围 | `clamp_i8()` 限制到 [-128, 127] |
| RSSI 扫描 | 线性插值边界 | `frac` 限制到 [0.0, 1.0] |
| 突发注入 | 1000 帧连续 | 循环调用 `edge_enqueue_csi()` |

### 改进建议

1. **更真实的信道模型**
   - 添加多径效应模拟
   - 实现瑞利/莱斯衰落模型
   - 添加动态障碍物影响

2. **扩展场景库**
   ```c
   MOCK_SCENARIO_PET_DETECTION = 10,    // 宠物检测
   MOCK_SCENARIO_GESTURE_RECOGNITION,    // 手势识别
   MOCK_SCENARIO_VITALS_ANOMALY,         // 异常生命体征
   MOCK_SCENARIO_INTERFERENCE,           // 干扰测试
   ```

3. **可配置参数**
   ```c
   typedef struct {
       float breathing_freq_hz;
       float breathing_amp_rad;
       float walk_speed_ms;
       float noise_level;
       uint8_t n_subcarriers;
   } mock_signal_params_t;
   ```

4. **记录回放功能**
   - 支持记录真实 CSI 数据到文件
   - 回放记录数据进行回归测试

5. **统计验证**
   ```c
   typedef struct {
       float mean_amplitude;
       float variance_phase;
       uint32_t drop_count;
       uint32_t inject_count;
   } mock_stats_t;
   ```

6. **与硬件测试对比**
   - 添加模式切换：模拟数据 vs 真实数据直通
   - 支持 A/B 测试验证算法正确性

7. **性能分析**
   - 测量 `generate_person_iq()` 执行时间
   - 验证 20Hz 生成速率是否满足实时要求
