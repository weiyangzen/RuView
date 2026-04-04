# mock_csi.c 研究文档

## 场景与职责

`mock_csi.c` 实现 ADR-061 规范的 Mock CSI 生成器，用于 ESP32-S3 QEMU 测试环境。它生成合成 CSI 帧并直接注入边缘处理管道，实现：

- **无硬件测试**: 无需 WiFi 硬件即可测试完整 CSI 信号处理管道
- **可控场景模拟**: 10 种预定义场景覆盖各种使用情况
- **确定性输出**: 使用 LFSR 伪随机数生成器确保可重复测试
- **边界条件测试**: 支持零长度、溢出、边界 RSSI 等异常场景

## 功能点目的

### 1. 信号模型
基于物理模型生成 I/Q 数据：
```
A_k(t) = A_base + A_person * exp(-d_k^2 / sigma^2) + noise
phi_k(t) = phi_base + (2*pi*d / lambda) + breathing_mod(t) + noise
```

**参数**：
- `A_BASE = 80.0f`: 基础幅度
- `A_PERSON = 40.0f`: 人员引起的幅度扰动
- `PERSON_SIGMA = 8.0f`: 高斯分布 sigma
- `BREATHING_FREQ_HZ = 0.25f`: 呼吸频率 (~15 次/分钟)
- `BREATHING_AMP_RAD = 0.3f`: 呼吸调制幅度

### 2. 10 种测试场景

| 场景 ID | 名称 | 描述 |
|---------|------|------|
| 0 | EMPTY | 空房间：低噪声基线 |
| 1 | STATIC_PERSON | 静态人员：幅度凹陷，无运动 |
| 2 | WALKING | 行走人员：移动反射体 |
| 3 | FALL | 跌倒事件：突发相位跳变 |
| 4 | MULTI_PERSON | 多人员：不同位置的多人 |
| 5 | CHANNEL_SWEEP | 信道扫描：循环 1, 6, 11, 36 |
| 6 | MAC_FILTER | MAC 过滤测试：交替正确/错误 MAC |
| 7 | RING_OVERFLOW | 环形缓冲区溢出：突发 1000 帧 |
| 8 | BOUNDARY_RSSI | RSSI 边界扫描：-90 到 -10 dBm |
| 9 | ZERO_LENGTH | 零长度 I/Q：错误处理测试 |
| 255 | ALL | 顺序运行所有场景 |

### 3. LFSR 伪随机数生成器
使用 32 位 Galois LFSR 替代 `rand()`：
- 多项式：`x^32 + x^31 + x^29 + x^1` (0xD0000001)
- 种子：`0xDEADBEEF`
- 确定性：相同种子产生相同序列
- 平台无关：不依赖标准库

### 4. 多人员叠加
场景 4 (MULTI_PERSON) 支持两人叠加：
- 独立位置和速度
- 独立呼吸相位（第二人频率 ×1.3）
- 幅度加权叠加（第二人 70% 幅度）

## 具体技术实现

### 关键流程

```
mock_csi_init(scenario)
├── 检查是否已运行
├── 初始化状态结构体
├── 重置 LFSR 种子
├── 设置场景参数
└── 创建周期性 esp_timer (50ms = 20Hz)

mock_timer_cb() [每 50ms 调用]
├── 检查场景超时（SCENARIO_ALL 模式）
├── 根据场景生成 I/Q 数据
│   ├── gen_empty(): 无人员
│   ├── gen_static_person(): 固定位置 + 呼吸
│   ├── gen_walking(): 移动位置
│   ├── gen_fall(): 70% 时间点相位跳变
│   ├── gen_multi_person(): 两人叠加
│   ├── gen_channel_sweep(): 循环信道
│   ├── gen_mac_filter(): 设置 filter_mac，奇数帧跳过
│   ├── gen_ring_overflow(): 突发 1000 帧
│   ├── gen_boundary_rssi(): RSSI 线性扫描
│   └── gen_zero_length(): iq_len = 0
├── 注入到 edge_enqueue_csi()
└── 每 20 帧记录日志
```

### 核心信号生成

```c
static void generate_person_iq(uint8_t *iq_buf, float person_x,
                                float breathing, bool has_person,
                                float lambda)
{
    for (int k = 0; k < MOCK_N_SUBCARRIERS; k++) {
        // 子载波 k 到人员的距离
        float d_k = (float)k - person_x * (MOCK_N_SUBCARRIERS / ROOM_WIDTH_M);

        // 幅度模型：基础 + 高斯加权 + 噪声
        float amp = A_BASE;
        if (has_person) {
            float gauss = expf(-(d_k * d_k) / (2.0f * PERSON_SIGMA * PERSON_SIGMA));
            amp += A_PERSON * gauss;
        }
        amp += NOISE_AMP * lfsr_float();

        // 相位模型：基础梯度 + 距离相位 + 呼吸调制 + 噪声
        float phase = (float)k * 0.1f;
        if (has_person) {
            float d_meters = fabsf(d_k) * (ROOM_WIDTH_M / MOCK_N_SUBCARRIERS);
            phase += (2.0f * M_PI * d_meters) / lambda;
            phase += BREATHING_AMP_RAD * sinf(breathing);
        }
        phase += PHASE_NOISE_AMP * lfsr_float();

        // 转换为 I/Q (int8)
        iq_buf[k * 2]     = clamp_i8((int32_t)(amp * cosf(phase)));
        iq_buf[k * 2 + 1] = clamp_i8((int32_t)(amp * sinf(phase)));
    }
}
```

### 关键数据结构

```c
/* 场景枚举 */
typedef enum {
    MOCK_SCENARIO_EMPTY = 0,
    MOCK_SCENARIO_STATIC_PERSON = 1,
    MOCK_SCENARIO_WALKING = 2,
    MOCK_SCENARIO_FALL = 3,
    MOCK_SCENARIO_MULTI_PERSON = 4,
    MOCK_SCENARIO_CHANNEL_SWEEP = 5,
    MOCK_SCENARIO_MAC_FILTER = 6,
    MOCK_SCENARIO_RING_OVERFLOW = 7,
    MOCK_SCENARIO_BOUNDARY_RSSI = 8,
    MOCK_SCENARIO_ZERO_LENGTH = 9,
    MOCK_SCENARIO_COUNT = 10,
    MOCK_SCENARIO_ALL = 255
} mock_scenario_t;

/* 生成器状态 */
typedef struct {
    uint8_t  scenario;          // 当前场景
    uint32_t frame_count;       // 总帧数
    float    person_x;          // 人员 X 位置
    float    person_speed;      // 移动速度
    float    breathing_phase;   // 呼吸相位
    float    person2_x;         // 第二人位置
    float    person2_speed;     // 第二人速度
    uint8_t  channel_idx;       // 信道索引
    int8_t   rssi_sweep;        // RSSI 扫描值
    int64_t  scenario_start_ms; // 场景开始时间
    uint8_t  all_idx;           // SCENARIO_ALL 模式索引
} mock_state_t;

/* 常量 */
#define MOCK_CSI_INTERVAL_MS    50      // 20 Hz
#define MOCK_N_SUBCARRIERS      52      // HT20
#define MOCK_IQ_LEN             104     // 52 * 2 bytes
```

### LFSR 实现

```c
static uint32_t s_lfsr = 0xDEADBEEF;

static uint32_t lfsr_next(void)
{
    uint32_t lsb = s_lfsr & 1u;
    s_lfsr >>= 1;
    if (lsb) {
        s_lfsr ^= 0xD0000001u;  // x^32 + x^31 + x^29 + x^1
    }
    return s_lfsr;
}

static float lfsr_float(void)
{
    uint32_t r = lfsr_next();
    return ((float)(r & 0xFFFF) / 32768.0f) - 1.0f;  // [-1.0, +1.0]
}
```

## 关键代码路径与文件引用

### 核心调用链

```
main.c:160
#ifdef CONFIG_CSI_MOCK_ENABLED
    └── mock_csi_init(CONFIG_CSI_MOCK_SCENARIO)
        ├── mock_csi.c:616 检查 s_timer 是否为 NULL
        ├── mock_csi.c:624 memset(&s_state, 0, ...)
        ├── mock_csi.c:635 s_lfsr = 0xDEADBEEF
        ├── mock_csi.c:637-648 设置场景参数
        ├── mock_csi.c:651-657 esp_timer_create()
        └── mock_csi.c:663-670 esp_timer_start_periodic(50ms)

[每 50ms 中断]
    └── mock_csi.c:518 mock_timer_cb()
        ├── 场景超时检查
        ├── switch(s_state.scenario) 选择生成器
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
        ├── edge_processing.c:?? edge_enqueue_csi()
        └── 日志记录
```

### 文件依赖关系

```
mock_csi.c
├── sdkconfig.h          # CONFIG_CSI_MOCK_ENABLED
├── mock_csi.h           # 自身头文件
├── edge_processing.h    # edge_enqueue_csi()
├── nvs_config.h         # g_nvs_config (MAC 过滤场景)
├── esp_log.h            # 日志
├── esp_timer.h          # 定时器
├── sdkconfig.h          # 配置值
├── <string.h>           # memcpy, memset
└── <math.h>             # sinf, cosf, expf
```

### 被调用方

```
main.c
└── mock_csi_init()       # 初始化
    └── mock_csi_get_frame_count()  # 获取帧数（测试验证）
```

## 依赖与外部交互

### ESP-IDF 依赖

| 组件 | 用途 |
|------|------|
| `esp_log.h` | 日志输出 |
| `esp_timer.h` | 高精度定时器 |
| `sdkconfig.h` | 配置宏 |

### 内部模块依赖

| 模块 | 交互方式 |
|------|----------|
| `edge_processing.c` | 调用 `edge_enqueue_csi()` 注入数据 |
| `nvs_config.c` | 访问 `g_nvs_config.filter_mac` (MAC 过滤场景) |
| `main.c` | 调用 `mock_csi_init()` 和 `mock_csi_get_frame_count()` |

### 配置交互

| Kconfig 选项 | 用途 |
|--------------|------|
| `CONFIG_CSI_MOCK_ENABLED` | 启用整个 Mock 模块 |
| `CONFIG_CSI_MOCK_SCENARIO` | 选择默认场景 |
| `CONFIG_CSI_MOCK_SCENARIO_DURATION_MS` | 场景持续时间 |

## 风险、边界与改进建议

### 已知风险

1. **全局变量 `g_nvs_config` 依赖**
   - MAC 过滤场景直接修改全局配置
   - 可能影响其他模块的行为
   - 建议：使用局部副本或恢复机制

2. **浮点运算开销**
   - 每帧执行大量 `sinf`, `cosf`, `expf`
   - 在 20Hz 下可能占用显著 CPU
   - 建议：预计算查找表或降低精度

3. **场景转换边界**
   - SCENARIO_ALL 模式下场景切换时状态重置
   - 可能导致数据不连续
   - 建议：添加平滑过渡

4. **溢出场景阻塞**
   - 场景 7 突发 1000 帧可能阻塞边缘处理
   - 建议：添加流量控制或分批注入

### 边界条件

| 场景 | 边界行为 |
|------|----------|
| 人员位置越界 | `gen_walking()` 中自动回绕 (mod ROOM_WIDTH_M) |
| 相位溢出 | `gen_static_person()` 中自动归一化到 [0, 2π) |
| RSSI 扫描结束 | `gen_boundary_rssi()` 中钳制到 1.0 |
| 定时器已运行 | `mock_csi_init()` 返回 `ESP_ERR_INVALID_STATE` |
| 所有场景完成 | `s_all_done = true`，定时器回调提前返回 |

### 改进建议

1. **场景可配置化**
   - 当前场景参数硬编码
   - 建议：从 NVS 或 HTTP 接口加载场景配置

2. **添加更多场景**
   - 快速运动（跑步）
   - 多人复杂交互
   - 环境干扰（风扇、宠物）

3. **性能优化**
   - 使用定点数替代浮点数
   - 预计算三角函数表
   - SIMD 优化 I/Q 生成

4. **验证模式**
   - 添加已知输出模式用于自动化测试
   - 例如：固定 I/Q 序列，验证管道完整性

5. **与真实 CSI 对比**
   - 记录真实 CSI 数据作为基准
   - 调整模型参数使合成数据更接近真实
