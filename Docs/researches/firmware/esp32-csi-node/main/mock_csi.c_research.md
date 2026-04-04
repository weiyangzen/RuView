# mock_csi.c 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/mock_csi.c`
- **大小**: 21,784 bytes
- **所属模块**: ESP32-S3 CSI Node - Mock CSI 生成器
- **架构标准**: ADR-061

---

## 1. 场景与职责

### 1.1 核心定位
`mock_csi.c` 实现了一个**高保真 CSI 信号模拟器**，用于 QEMU 环境下的全栈测试。它通过数学模型生成合成 CSI 帧，无需真实 WiFi 硬件即可验证信号处理管道、边缘智能算法和跌倒检测逻辑。

### 1.2 运行场景

| 场景 | 描述 |
|------|------|
| **QEMU 全栈测试** | 在模拟器中运行完整固件，验证功能正确性 |
| **CI/CD 自动化** | 持续集成中运行回归测试 |
| **算法开发** | 快速迭代信号处理算法，无需硬件 |
| **边界条件测试** | 生成极端场景（溢出、零长度、RSSI 边界） |
| **多场景序列** | 自动运行所有场景进行完整验证 |

### 1.3 关键职责

1. **信号建模**: 基于物理模型生成 realistic 的 I/Q 数据
2. **场景模拟**: 10 种预定义场景覆盖主要用例
3. **确定性输出**: LFSR 伪随机确保可重复测试
4. **边界测试**: 验证错误处理和边界条件
5. **性能测试**: 突发模式测试环形缓冲区溢出

---

## 2. 功能点目的

### 2.1 信号模型

**数学模型**（每子载波 k，时刻 t）：
```
幅度模型:
A_k(t) = A_base + A_person * exp(-d_k² / σ²) + noise

相位模型:
φ_k(t) = φ_base + (2πd / λ) + breathing_mod(t) + noise
```

**参数说明**:
| 参数 | 值 | 含义 |
|------|-----|------|
| A_base | 80.0 | 基础幅度 |
| A_person | 40.0 | 人体引起的幅度扰动 |
| σ (PERSON_SIGMA) | 8.0 | 高斯分布标准差 |
| λ (CH6) | 0.123m | 2.4GHz 信道 6 波长 |
| BREATHING_FREQ_HZ | 0.25 | 15 次/分钟 = 0.25Hz |
| BREATHING_AMP_RAD | 0.3 | 呼吸调制幅度 |

### 2.2 场景定义

| 场景 ID | 名称 | 描述 | 测试目的 |
|---------|------|------|----------|
| 0 | EMPTY | 空房间，低噪声基线 | 校准和噪声基准 |
| 1 | STATIC_PERSON | 静态人员，呼吸调制 | 基础 presence 检测 |
| 2 | WALKING | 行走人员，移动反射体 | 运动检测算法 |
| 3 | FALL | 跌倒事件，相位突变 | 跌倒检测验证 |
| 4 | MULTI_PERSON | 多人不同位置 | 多人分离算法 |
| 5 | CHANNEL_SWEEP | 信道 1/6/11/36 扫描 | 多频感知验证 |
| 6 | MAC_FILTER | 交替正确/错误 MAC | MAC 过滤测试 |
| 7 | RING_OVERFLOW | 突发 1000 帧 | 环形缓冲区压力测试 |
| 8 | BOUNDARY_RSSI | RSSI -90 到 -10 扫描 | RSSI 边界处理 |
| 9 | ZERO_LENGTH | 零长度 I/Q | 错误处理验证 |
| 255 | ALL | 顺序运行所有场景 | 完整回归测试 |

### 2.3 LFSR 伪随机生成器

**目的**: 提供确定性噪声，确保测试可重复

**实现** (Galois LFSR):
```c
// 多项式: x³² + x³¹ + x²⁹ + x¹ + 1 (0xD0000001)
static uint32_t s_lfsr = 0xDEADBEEF;

static uint32_t lfsr_next(void) {
    uint32_t lsb = s_lfsr & 1u;
    s_lfsr >>= 1;
    if (lsb) {
        s_lfsr ^= 0xD0000001u;
    }
    return s_lfsr;
}
```

**特性**:
- 周期: 2³² - 1 (约 42 亿)
- 种子: 0xDEADBEEF（可重现）
- 分布: 近似均匀

---

## 3. 具体技术实现

### 3.1 核心信号生成 (`generate_person_iq`)

```c
static void generate_person_iq(uint8_t *iq_buf, float person_x,
                                float breathing, bool has_person,
                                float lambda)
{
    for (int k = 0; k < MOCK_N_SUBCARRIERS; k++) {
        // 1. 计算子载波到人员的距离
        float d_k = (float)k - person_x * (MOCK_N_SUBCARRIERS / ROOM_WIDTH_M);
        
        // 2. 幅度模型: 基础 + 高斯扰动 + 噪声
        float amp = A_BASE;
        if (has_person) {
            float gauss = expf(-(d_k * d_k) / (2.0f * PERSON_SIGMA * PERSON_SIGMA));
            amp += A_PERSON * gauss;
        }
        amp += NOISE_AMP * lfsr_float();
        
        // 3. 相位模型: 基础 + 距离相位 + 呼吸调制 + 噪声
        float phase = (float)k * 0.1f;
        if (has_person) {
            float d_meters = fabsf(d_k) * (ROOM_WIDTH_M / MOCK_N_SUBCARRIERS);
            phase += (2.0f * M_PI * d_meters) / lambda;
            phase += BREATHING_AMP_RAD * sinf(breathing);
        }
        phase += PHASE_NOISE_AMP * lfsr_float();
        
        // 4. 转换为 I/Q (int8)
        float i_f = amp * cosf(phase);
        float q_f = amp * sinf(phase);
        iq_buf[k * 2]     = (uint8_t)clamp_i8((int32_t)i_f);
        iq_buf[k * 2 + 1] = (uint8_t)clamp_i8((int32_t)q_f);
    }
}
```

### 3.2 场景实现详解

#### 场景 3: 跌倒检测 (`gen_fall`)

```c
static void gen_fall(uint8_t *iq_buf, uint8_t *channel, int8_t *rssi)
{
    int64_t elapsed = scenario_elapsed_ms();
    uint32_t duration = CONFIG_CSI_MOCK_SCENARIO_DURATION_MS;
    
    // 跌倒发生在 70% 时间点
    uint32_t fall_start = (duration * 70) / 100;
    uint32_t fall_end = fall_start + (FALL_FRAME_COUNT * MOCK_CSI_INTERVAL_MS);
    
    // 正常行走阶段
    s_state.person_x += 0.5f * dt;
    
    // 跌倒阶段: 添加相位突变
    float extra_phase = 0.0f;
    if (elapsed >= fall_start && elapsed < fall_end) {
        extra_phase = FALL_PHASE_JUMP;  // 3.14 rad
    }
    
    // 生成带跌倒特征的 I/Q
    // ... (高斯加权相位突变)
}
```

#### 场景 4: 多人 (`gen_multi_person`)

```c
static void gen_multi_person(uint8_t *iq_buf, uint8_t *channel, int8_t *rssi)
{
    // 两人独立运动
    s_state.person_x  += s_state.person_speed * dt;
    s_state.person2_x += s_state.person2_speed * dt;
    
    // 不同呼吸频率
    float breathing2 = s_state.breathing_phase * 1.3f;
    
    for (int k = 0; k < MOCK_N_SUBCARRIERS; k++) {
        // 计算两人各自的距离
        float d1 = (float)k - s_state.person_x * scale;
        float d2 = (float)k - s_state.person2_x * scale;
        
        // 幅度叠加
        float g1 = expf(-(d1 * d1) / (2.0f * σ²));
        float g2 = expf(-(d2 * d2) / (2.0f * σ²));
        float amp = A_BASE + A_PERSON * g1 + (A_PERSON * 0.7f) * g2;
        
        // 相位叠加（加权）
        float phase = base + (2π * dm1 / λ) * g1 + (2π * dm2 / λ) * g2
                    + breathing1 * g1 + breathing2 * g2;
    }
}
```

#### 场景 7: 环形缓冲区溢出 (`gen_ring_overflow`)

```c
static void gen_ring_overflow(uint8_t *iq_buf, uint8_t *channel, int8_t *rssi,
                              uint16_t *burst_count)
{
    // 首次触发时突发 1000 帧
    if (!s_overflow_burst_done) {
        *burst_count = OVERFLOW_BURST_COUNT;  // 1000
        s_overflow_burst_done = true;
    } else {
        *burst_count = 1;
    }
}
```

**测试目的**: 验证 SPSC 环形缓冲区在极端压力下的行为

### 3.3 定时器回调 (`mock_timer_cb`)

```c
static void mock_timer_cb(void *arg)
{
    // 1. 检查是否完成所有场景
    if (s_all_done) return;
    
    // 2. 检查场景超时（SCENARIO_ALL 模式）
    if (elapsed >= CONFIG_CSI_MOCK_SCENARIO_DURATION_MS) {
        advance_scenario();
    }
    
    // 3. 根据当前场景生成数据
    switch (active_scenario) {
        case MOCK_SCENARIO_EMPTY: gen_empty(...); break;
        case MOCK_SCENARIO_STATIC_PERSON: gen_static_person(...); break;
        // ... 其他场景
    }
    
    // 4. 注入到边缘处理管道
    if (!skip) {
        for (uint16_t i = 0; i < burst; i++) {
            edge_enqueue_csi(iq_buf, iq_len, rssi, channel);
        }
    }
    
    // 5. 周期性日志（每 20 帧 = 1 秒）
    if ((s_state.frame_count % 20) == 0) {
        ESP_LOGI(TAG, "scenario=%u frames=%lu...", ...);
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
mock_csi.c
├── 条件编译保护 (L18-20, L696)
├── 头文件包含 (L22-31)
├── 配置默认值 (L34-39)
├── 物理常量定义 (L41-86)
├── 信道扫描表 (L88-91)
├── MAC 地址定义 (L93-99)
├── LFSR 实现 (L101-128)
├── 模块状态 (L130-142)
├── 辅助函数 (L144-181)
│   ├── channel_to_freq_mhz()
│   ├── channel_to_lambda()
│   ├── scenario_elapsed_ms()
│   └── clamp_i8()
├── 核心信号生成 (L183-226)
│   └── generate_person_iq()
├── 场景生成器 (L228-475)
│   ├── gen_empty()
│   ├── gen_static_person()
│   ├── gen_walking()
│   ├── gen_fall()
│   ├── gen_multi_person()
│   ├── gen_channel_sweep()
│   ├── gen_mac_filter()
│   ├── gen_ring_overflow()
│   └── gen_boundary_rssi()
├── 场景切换 (L477-514)
│   └── advance_scenario()
├── 定时器回调 (L516-612)
│   └── mock_timer_cb()
└── 公共 API (L614-694)
    ├── mock_csi_init()
    ├── mock_csi_stop()
    └── mock_csi_get_frame_count()
```

### 4.2 关键调用链

#### 初始化流程
```
main.c: mock_csi_init(scenario)
├── 初始化状态结构
├── 设置 LFSR 种子 (0xDEADBEEF)
├── 配置场景参数
├── 创建 esp_timer
└── 启动周期定时器 (50ms = 20Hz)
```

#### 数据流
```
esp_timer -> mock_timer_cb()
├── 场景选择器
├── 场景生成函数
│   └── generate_person_iq()
└── edge_enqueue_csi()  // 注入到 DSP 管道
```

### 4.3 条件编译

```c
#ifdef CONFIG_CSI_MOCK_ENABLED
    // 完整实现
#else
    // 空实现（文件不编译）
#endif
```

**CMake 集成**:
```cmake
if(CONFIG_CSI_MOCK_ENABLED)
    list(APPEND SRCS "mock_csi.c")
endif()
```

---

## 5. 依赖与外部交互

### 5.1 头文件依赖

```c
#include "sdkconfig.h"           // 配置宏
#ifdef CONFIG_CSI_MOCK_ENABLED
#include "mock_csi.h"            // 自身接口
#include "edge_processing.h"     // 数据注入目标
#include "nvs_config.h"          // MAC 过滤场景使用
#include <string.h>, <math.h>    // 标准库
#include "esp_log.h", "esp_timer.h"  // ESP-IDF
#include "sdkconfig.h"           // 配置值
#endif
```

### 5.2 外部模块交互

| 模块 | 交互 | 说明 |
|------|------|------|
| `edge_processing.c` | 调用 `edge_enqueue_csi()` | 数据注入 |
| `nvs_config.c` | 访问 `g_nvs_config` | MAC 过滤场景 |
| `main.c` | 调用 `mock_csi_init()` | 初始化触发 |
| ESP-IDF Timer | 注册回调 | 定时生成 |

### 5.3 全局状态

```c
// 外部依赖
extern nvs_config_t g_nvs_config;  // MAC 过滤场景使用
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 等级 | 描述 | 缓解 |
|------|------|------|------|
| 浮点精度 | 低 | ESP32 FPU 双精度模拟 | 使用 float 而非 double |
| 定时器漂移 | 低 | esp_timer 累积误差 | 50ms 周期足够短 |
| 内存使用 | 低 | 栈上 104 字节 I/Q 缓冲 | 可接受 |
| 场景状态混乱 | 中 | 切换场景时状态未清理 | advance_scenario 重置 |

### 6.2 边界条件

1. **I/Q 值范围**
   ```c
   // clamp_i8 确保在 [-128, 127]
   static int8_t clamp_i8(int32_t val) {
       if (val < -128) return -128;
       if (val >  127) return  127;
       return (int8_t)val;
   }
   ```

2. **信道范围**
   ```c
   // 2.4GHz: 1-14
   // 5GHz: 36-177
   if (channel >= 1 && channel <= 13) return 2412 + (channel - 1) * 5;
   ```

3. **场景持续时间**
   ```c
   // 默认 5000ms，可通过 Kconfig 覆盖
   #ifndef CONFIG_CSI_MOCK_SCENARIO_DURATION_MS
   #define CONFIG_CSI_MOCK_SCENARIO_DURATION_MS 5000
   #endif
   ```

### 6.3 改进建议

#### 高优先级

1. **添加场景配置文件**
   ```c
   // 当前: 硬编码场景参数
   // 建议: JSON/YAML 配置文件，动态加载
   typedef struct {
       const char *name;
       float person_x_start;
       float person_speed;
       float breathing_freq;
       // ...
   } mock_scenario_config_t;
   ```

2. **录制回放功能**
   ```c
   // 记录真实 CSI 数据到文件
   // Mock 模式下回放录制数据
   esp_err_t mock_csi_load_recording(const char *path);
   ```

#### 中优先级

3. **多节点模拟**
   ```c
   // 模拟多个 CSI 节点，测试分布式算法
   typedef struct {
       uint8_t node_id;
       float x, y;  // 空间位置
   } mock_node_config_t;
   ```

4. **噪声模型扩展**
   ```c
   // 当前: 均匀分布噪声
   // 建议: 高斯噪声、脉冲噪声、多径衰落
   typedef enum {
       NOISE_UNIFORM,
       NOISE_GAUSSIAN,
       NOISE_RAYLEIGH,
   } mock_noise_type_t;
   ```

#### 低优先级

5. **可视化输出**
   ```c
   // 生成 CSV 或 Matlab 格式，便于分析
   void mock_csi_export_csv(const char *path);
   ```

6. **随机种子控制**
   ```c
   // 当前: 固定种子 0xDEADBEEF
   // 建议: 支持运行时设置种子
   void mock_csi_set_seed(uint32_t seed);
   ```

### 6.4 测试覆盖建议

| 测试场景 | 验证点 |
|----------|--------|
| 所有场景序列 | 10 个场景正常完成 |
| 边界 RSSI | -90 到 -10 线性变化 |
| 零长度注入 | edge_enqueue_csi 正确处理 |
| 突发 1000 帧 | 环形缓冲区不崩溃 |
| MAC 过滤 | 奇数帧跳过，偶数帧通过 |
| 定时精度 | 20Hz 实际频率验证 |

---

## 7. 物理模型详解

### 7.1 信道频率计算

```c
static uint32_t channel_to_freq_mhz(uint8_t channel)
{
    if (channel >= 1 && channel <= 13) {
        return 2412 + (channel - 1) * 5;  // 2.4GHz: 2412, 2417, ..., 2472
    } else if (channel == 14) {
        return 2484;  // 日本信道 14
    } else if (channel >= 36 && channel <= 177) {
        return 5000 + channel * 5;  // 5GHz: 5180, 5185, ...
    }
    return 2437;  // 默认信道 6
}
```

### 7.2 波长与相位关系

```
λ = c / f = 300 / 2437 ≈ 0.123 米 (信道 6)

相位变化与距离关系:
Δφ = (2π * Δd) / λ

例如: 1cm 距离变化 -> 0.51 rad 相位变化
```

### 7.3 呼吸调制模型

```
呼吸频率: 15 次/分钟 = 0.25 Hz
调制幅度: 0.3 rad (约 6mm 胸部位移)

breathing_phase(t) = 2π * 0.25 * t
phase_modulation = 0.3 * sin(breathing_phase)
```

### 7.4 高斯空间分布

```
人员影响随距离衰减:
g(d) = exp(-d² / (2σ²))

σ = 8 个子载波 (约 0.92 米 @ 6 米房间)
半高全宽 (FWHM) = 2.355 * σ ≈ 19 子载波
```
