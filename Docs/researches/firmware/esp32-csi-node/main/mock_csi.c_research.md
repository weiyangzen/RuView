# mock_csi.c 深度研究文档

## 1. 场景与职责

`mock_csi.c` 实现 **ADR-061** 规范，是 ESP32-S3 CSI Node 的模拟 CSI 生成器。核心目标是在 **QEMU 仿真环境** 或 **离线测试** 中提供可重复的 CSI 数据流，无需真实 WiFi 硬件。

### 核心场景
1. **CI/CD 自动化测试**：在 QEMU 中运行完整固件进行回归测试
2. **算法验证**：可重复的信号模式验证 DSP 算法正确性
3. **场景仿真**：模拟人员走动、跌倒、多人等复杂场景
4. **压力测试**：突发数据测试环形缓冲区溢出处理

### 架构定位
```
真实模式：WiFi CSI Callback → edge_enqueue_csi()
模拟模式：mock_timer_cb() → edge_enqueue_csi()
                              ↑
                    合成 I/Q 数据生成
```

## 2. 功能点目的

### 2.1 10 种测试场景

| 场景 ID | 名称 | 描述 | 测试目标 |
|---------|------|------|----------|
| 0 | EMPTY | 空房间，低噪声基线 | 背景噪声处理 |
| 1 | STATIC_PERSON | 静态人员，呼吸调制 | 呼吸率提取 |
| 2 | WALKING | 人员走动，位置变化 | 运动检测、距离估计 |
| 3 | FALL | 正常行走后跌倒 | 跌倒检测算法 |
| 4 | MULTI_PERSON | 两人不同位置 | 多人分离算法 |
| 5 | CHANNEL_SWEEP | 信道 1/6/11/36 扫描 | 多频感知 |
| 6 | MAC_FILTER | 交替正确/错误 MAC | 过滤逻辑验证 |
| 7 | RING_OVERFLOW | 突发 1000 帧 | 缓冲区溢出处理 |
| 8 | BOUNDARY_RSSI | RSSI -90 到 -10 扫描 | 信号强度边界 |
| 9 | ZERO_LENGTH | 零长度 I/Q | 错误处理路径 |
| 255 | ALL | 顺序运行所有场景 | 完整回归测试 |

### 2.2 物理信号模型

**幅度模型**（高斯空间分布 + 噪声）：
```
A_k(t) = A_base + A_person * exp(-d_k² / 2σ²) + noise
```

**相位模型**（距离 + 呼吸调制 + 噪声）：
```
φ_k(t) = φ_base + (2πd/λ) + A_breath * sin(2πf_breath*t) + noise
```

**参数定义**：
```c
#define SPEED_OF_LIGHT_MHZ  300.0f      // c (m·MHz)
#define FREQ_CH6_MHZ        2437.0f     // 信道 6 中心频率
#define LAMBDA_CH6          0.123f      // 波长 ~12.3cm
#define BREATHING_FREQ_HZ   0.25f       // 15 次/分钟 = 0.25Hz
#define BREATHING_AMP_RAD   0.3f        // 呼吸相位调制幅度
#define PERSON_SIGMA        8.0f        // 空间高斯分布 σ
```

### 2.3 LFSR 伪随机生成器

**设计目标**：确定性噪声，避免 `rand()` 的不可移植性

```c
// 32 位 Galois LFSR，多项式：x³² + x³¹ + x²⁹ + x¹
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

**周期**：2³² - 1 ≈ 42 亿，足够测试使用

## 3. 具体技术实现

### 3.1 I/Q 数据生成流程

```c
generate_person_iq(iq_buf, person_x, breathing, has_person, lambda)
├── 遍历 52 个子载波 (k = 0..51)
│   ├── 计算距离：d_k = k - person_x * (52/6)
│   ├── 幅度：amp = 80 + 40*exp(-d_k²/128) + noise
│   ├── 相位：phase = k*0.1 + (2π*d_meters/λ) + 0.3*sin(breathing) + noise
│   ├── I = amp * cos(phase)
│   ├── Q = amp * sin(phase)
│   └── 量化到 int8：iq_buf[k*2] = I, iq_buf[k*2+1] = Q
└── 返回 104 字节 I/Q 数据
```

### 3.2 场景实现详解

**跌倒场景 (Scenario 3)**：
```c
static void gen_fall(uint8_t *iq_buf, uint8_t *channel, int8_t *rssi) {
    int64_t elapsed = scenario_elapsed_ms();
    uint32_t fall_start = (duration * 70) / 100;  // 70% 时间点
    uint32_t fall_end = fall_start + (5 * 50);    // 5 帧跌倒
    
    float extra_phase = 0.0f;
    if (elapsed >= fall_start && elapsed < fall_end) {
        extra_phase = 3.14f;  // π 弧度相位突变
    }
    // 叠加到正常行走信号上
}
```

**多人场景 (Scenario 4)**：
```c
static void gen_multi_person(uint8_t *iq_buf, ...) {
    // 人员 1：位置 person_x，速度 WALK_SPEED_MS
    // 人员 2：位置 person2_x，速度 0.6 * WALK_SPEED_MS
    // 呼吸相位：breathing2 = breathing * 1.3（稍快）
    
    for (每个子载波 k) {
        // 叠加两人的高斯影响
        float g1 = exp(-(d1*d1) / (2*σ²));  // 人员 1 影响
        float g2 = exp(-(d2*d2) / (2*σ²));  // 人员 2 影响
        
        amp = 80 + 40*g1 + 28*g2 + noise;   // 第二人幅度稍弱
        phase = base + (2π*dm1/λ)*g1 + (2π*dm2/λ)*g2 + ...;
    }
}
```

**MAC 过滤场景 (Scenario 6)**：
```c
static void gen_mac_filter(...) {
    if (!s_mac_filter_initialized) {
        // 首次调用：设置 NVS filter_mac
        memcpy(g_nvs_config.filter_mac, s_good_mac, 6);
        g_nvs_config.filter_mac_set = 1;
    }
    
    // 奇数帧：跳过注入（模拟错误 MAC 被过滤）
    if ((s_state.frame_count & 1) != 0) {
        *skip_inject = true;
    }
}
```

### 3.3 定时器回调流程

```c
static void mock_timer_cb(void *arg) {
    if (s_all_done) return;  // 全部完成，停止生成
    
    // 检查场景超时（SCENARIO_ALL 模式）
    if (elapsed >= CONFIG_CSI_MOCK_SCENARIO_DURATION_MS) {
        advance_scenario();  // 切换到下一个场景
    }
    
    // 根据当前场景生成数据
    switch (active_scenario) {
        case MOCK_SCENARIO_EMPTY: gen_empty(...); break;
        case MOCK_SCENARIO_STATIC_PERSON: gen_static_person(...); break;
        // ... 其他场景
    }
    
    // 注入到边缘处理管道
    if (!skip) {
        for (i = 0; i < burst; i++) {
            edge_enqueue_csi(iq_buf, iq_len, rssi, channel);
        }
    }
    
    // 每 20 帧记录日志（1 秒）
    if ((frame_count % 20) == 0) {
        ESP_LOGI(TAG, "scenario=%u frames=%lu ...", ...);
    }
}
```

## 4. 关键代码路径与文件引用

### 4.1 核心调用链

| 函数 | 行号 | 功能 |
|------|------|------|
| `mock_csi_init()` | 616 | 公共 API：初始化状态、创建定时器 |
| `mock_timer_cb()` | 518 | 定时器回调：场景调度、数据生成 |
| `advance_scenario()` | 491 | 场景切换逻辑 |
| `generate_person_iq()` | 194 | 核心 I/Q 生成算法 |
| `gen_*()` 系列 | 234-475 | 各场景具体实现 |
| `edge_enqueue_csi()` | 598 | 数据注入到边缘处理 |

### 4.2 文件依赖

```
mock_csi.c
├── mock_csi.h           # 场景枚举、状态结构
├── edge_processing.h    # edge_enqueue_csi() 声明
├── nvs_config.h         # g_nvs_config 外部声明
├── sdkconfig.h          # CONFIG_CSI_MOCK_ENABLED 条件编译
├── esp_log.h            # 日志输出
├── esp_timer.h          # 高精度定时器
└── math.h               # sinf, cosf, expf
```

### 4.3 配置参数

```c
// 时序
#define MOCK_CSI_INTERVAL_MS    50      // 20 Hz 采样率
#define CONFIG_CSI_MOCK_SCENARIO_DURATION_MS 5000  // 每场景 5 秒

// 几何
#define MOCK_N_SUBCARRIERS      52      // HT20 子载波数
#define MOCK_IQ_LEN             104     // 52 * 2 字节
#define ROOM_WIDTH_M            6.0f    // 房间宽度（米）

// 物理
#define A_BASE                  80.0f   // 基础幅度
#define A_PERSON                40.0f   // 人员引起的幅度变化
#define NOISE_AMP               3.0f    // 噪声幅度
#define PHASE_NOISE_AMP         0.05f   // 相位噪声
```

## 5. 依赖与外部交互

### 5.1 与边缘处理层集成

```c
// mock_csi.c 调用 edge_processing.c
edge_enqueue_csi(iq_buf, iq_len, rssi, channel);

// 数据流向：
Mock CSI → SPSC Ring Buffer → DSP Task (Core 1) → UDP Stream
```

### 5.2 与 NVS 配置交互

```c
// 外部声明，用于 MAC 过滤场景
extern nvs_config_t g_nvs_config;

// MAC 过滤场景修改全局配置：
memcpy(g_nvs_config.filter_mac, s_good_mac, 6);
g_nvs_config.filter_mac_set = 1;
```

### 5.3 主程序集成

```c
// main.c:160-167
#ifdef CONFIG_CSI_MOCK_ENABLED
    esp_err_t mock_ret = mock_csi_init(CONFIG_CSI_MOCK_SCENARIO);
    if (mock_ret != ESP_OK) {
        ESP_LOGE(TAG, "Mock CSI init failed: %s", esp_err_to_name(mock_ret));
    } else {
        ESP_LOGI(TAG, "Mock CSI active (scenario=%d)", CONFIG_CSI_MOCK_SCENARIO);
    }
#else
    csi_collector_init();  // 真实 CSI
#endif
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 等级 | 描述 |
|------|------|------|
| 浮点精度 | 低 | `sinf/cosf` 累积误差长期可能漂移 |
| 定时器抖动 | 中 | esp_timer 非硬实时，实际间隔可能有抖动 |
| 内存溢出 | 低 | 栈上分配 104 字节 I/Q 缓冲区，安全 |
| 场景竞争 | 低 | `s_state` 无锁，但定时器回调单线程 |

### 6.2 边界条件

- **最大突发**：1000 帧（`OVERFLOW_BURST_COUNT`）
- **心率范围**：模拟 72±2 BPM（正弦调制）
- **呼吸范围**：模拟 16±1 次/分钟
- **距离范围**：0-6 米（房间宽度）
- **RSSI 范围**：-90 到 -10 dBm（场景 8）

### 6.3 改进建议

1. **更真实的信道模型**：
   ```c
   // 当前：简单高斯分布
   // 建议：添加多径效应、衰落模型
   float multipath = A_PATH2 * sinf(2*M_PI*d_meters/lambda * PATH2_FACTOR);
   ```

2. **可配置场景参数**：
   ```c
   // 建议：通过 NVS 或命令行参数配置
   typedef struct {
       float breathing_rate;      // 默认 0.25 Hz
       float walking_speed;       // 默认 1.0 m/s
       float room_width;          // 默认 6.0 m
       uint32_t scenario_duration_ms;
   } mock_scenario_config_t;
   ```

3. **动态场景切换**：
   ```c
   // 建议：运行时切换场景（用于交互式测试）
   esp_err_t mock_csi_switch_scenario(uint8_t new_scenario);
   ```

4. **记录与回放**：
   ```c
   // 建议：记录真实 CSI 数据并回放
   esp_err_t mock_csi_load_recording(const char *filename);
   ```

5. **多人扩展**：
   ```c
   // 建议：支持 3+ 人场景
   #define MOCK_MAX_PERSONS 4
   typedef struct {
       float x, y;           // 2D 位置
       float breathing_phase;
       float breathing_rate;
   } mock_person_t;
   ```

6. **统计验证**：
   ```c
   // 建议：添加生成数据的统计验证
   typedef struct {
       float mean_amplitude;
       float std_phase;
       uint32_t zero_crossings;  // 用于验证呼吸率
   } mock_stats_t;
   ```

### 6.4 测试覆盖建议

- **单元测试**：验证每个场景的 I/Q 数据格式正确性
- **集成测试**：验证场景切换时序准确性
- **压力测试**：验证 1000 帧突发不导致内存溢出
- **长时间测试**：验证 24 小时运行无定时器漂移
