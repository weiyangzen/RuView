# mock_csi.c 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/mock_csi.c`
- **大小**: 21,784 bytes
- **功能**: ADR-061 Mock CSI 生成器，用于 ESP32-S3 QEMU 测试

---

## 一、场景与职责

### 1.1 定位
`mock_csi.c` 是 ESP32-S3 CSI 节点固件的测试基础设施组件，在 QEMU 模拟环境中生成合成 CSI 帧，替代真实 WiFi CSI 采集。它使开发者能够在无硬件环境下进行全栈信号处理测试。

### 1.2 核心职责
1. **合成 CSI 生成**: 基于物理模型生成逼真的 I/Q 数据
2. **场景模拟**: 提供 10 种测试场景覆盖各种使用案例
3. **信号模型**: 实现高斯分布人体影响模型 + 呼吸调制
4. **测试注入**: 通过 `edge_enqueue_csi()` 直接注入处理管道

### 1.3 运行场景
| 场景 | 说明 |
|------|------|
| QEMU 单元测试 | 验证信号处理算法正确性 |
| CI/CD 流水线 | 自动化测试无需硬件 |
| 算法开发 | 快速迭代 CSI 处理逻辑 |
| 边界测试 | 生成极端条件数据（溢出、零长度等） |

---

## 二、功能点目的

### 2.1 信号模型

#### 物理基础
```
A_k(t) = A_base + A_person * exp(-d_k^2 / sigma^2) + noise
phi_k(t) = phi_base + (2*pi*d / lambda) + breathing_mod(t) + noise
```

**参数说明**:
| 参数 | 值 | 含义 |
|------|-----|------|
| `A_base` | 80.0 | 基础幅度 |
| `A_person` | 40.0 | 人体引起的幅度扰动 |
| `PERSON_SIGMA` | 8.0 | 高斯分布宽度（子载波单位） |
| `BREATHING_FREQ_HZ` | 0.25 | 呼吸频率 (~15 breaths/min) |
| `BREATHING_AMP_RAD` | 0.3 | 呼吸相位调制幅度 |
| `NOISE_AMP` | 3.0 | 幅度噪声 |
| `PHASE_NOISE_AMP` | 0.05 | 相位噪声 |

#### 核心生成函数 (`generate_person_iq`)
```c
// 行 194-226
static void generate_person_iq(uint8_t *iq_buf, float person_x,
                                float breathing, bool has_person,
                                float lambda)
{
    for (int k = 0; k < MOCK_N_SUBCARRIERS; k++) {
        // 1. 计算子载波到人体的距离
        float d_k = (float)k - person_x * (MOCK_N_SUBCARRIERS / ROOM_WIDTH_M);
        
        // 2. 幅度模型：基础 + 高斯影响 + 噪声
        float amp = A_BASE;
        if (has_person) {
            float gauss = expf(-(d_k * d_k) / (2.0f * PERSON_SIGMA * PERSON_SIGMA));
            amp += A_PERSON * gauss;
        }
        amp += NOISE_AMP * lfsr_float();
        
        // 3. 相位模型：基础 + 距离相位 + 呼吸调制 + 噪声
        float phase = (float)k * 0.1f;
        if (has_person) {
            float d_meters = fabsf(d_k) * (ROOM_WIDTH_M / MOCK_N_SUBCARRIERS);
            phase += (2.0f * M_PI * d_meters) / lambda;
            phase += BREATHING_AMP_RAD * sinf(breathing);
        }
        phase += PHASE_NOISE_AMP * lfsr_float();
        
        // 4. 转换为 I/Q (int8)
        iq_buf[k * 2]     = (uint8_t)clamp_i8((int32_t)(amp * cosf(phase)));
        iq_buf[k * 2 + 1] = (uint8_t)clamp_i8((int32_t)(amp * sinf(phase)));
    }
}
```

### 2.2 测试场景详解

#### 场景 0: Empty Room (`gen_empty`)
- **目的**: 建立噪声基线
- **行为**: 无人员，仅基础幅度 + 噪声
- **验证点**: 存在检测阈值校准

#### 场景 1: Static Person (`gen_static_person`)
- **目的**: 验证呼吸检测算法
- **行为**: 固定位置 3m，正弦呼吸调制
- **验证点**: BPM 提取准确性

#### 场景 2: Walking (`gen_walking`)
- **目的**: 验证运动跟踪
- **行为**: 人员以 1m/s 移动，房间宽度 6m 环绕
- **验证点**: 多普勒效应处理

#### 场景 3: Fall (`gen_fall`)
- **目的**: 验证跌倒检测
- **行为**: 70% 时间点产生 5 帧相位跳变 (π rad)
- **验证点**: 跌倒检测触发阈值

#### 场景 4: Multi-Person (`gen_multi_person`)
- **目的**: 验证多人分离
- **行为**: 两人独立移动，不同呼吸频率
- **验证点**: 子载波聚类算法

#### 场景 5: Channel Sweep (`gen_channel_sweep`)
- **目的**: 验证多信道处理
- **行为**: 循环切换信道 1, 6, 11, 36
- **验证点**: 信道切换处理

#### 场景 6: MAC Filter (`gen_mac_filter`)
- **目的**: 验证 MAC 地址过滤
- **行为**: 奇数帧跳过注入（模拟错误 MAC）
- **验证点**: 过滤器正确性

#### 场景 7: Ring Overflow (`gen_ring_overflow`)
- **目的**: 验证环形缓冲区溢出处理
- **行为**: 突发 1000 帧
- **验证点**: SPSC 缓冲区鲁棒性

#### 场景 8: Boundary RSSI (`gen_boundary_rssi`)
- **目的**: 验证 RSSI 边界处理
- **行为**: RSSI 从 -90 到 -10 dBm 线性扫描
- **验证点**: 信号强度范围处理

#### 场景 9: Zero Length (`MOCK_SCENARIO_ZERO_LENGTH`)
- **目的**: 验证错误处理
- **行为**: 注入 iq_len=0 的帧
- **验证点**: 零长度数据安全处理

### 2.3 LFSR 伪随机生成器
```c
// 行 108-128: 32-bit Galois LFSR
// 多项式: x^32 + x^31 + x^29 + x^1 (0xD0000001)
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

**特点**:
- 周期: 2^32 - 1
- 确定性: 相同种子产生相同序列
- 无库依赖: 适用于裸机环境

---

## 三、具体技术实现

### 2.1 配置常量
```c
#define MOCK_CSI_INTERVAL_MS         50      // 20 Hz 采样率
#define MOCK_N_SUBCARRIERS           52      // HT20 子载波数
#define MOCK_IQ_LEN                  104     // 52 * 2 bytes
#define CONFIG_CSI_MOCK_SCENARIO_DURATION_MS 5000  // 每场景 5 秒
```

### 2.2 状态管理
```c
typedef struct {
    uint8_t  scenario;           // 当前场景
    uint32_t frame_count;        // 总帧数
    float    person_x;           // 人员 X 位置
    float    person_speed;       // 移动速度
    float    breathing_phase;    // 呼吸相位
    float    person2_x;          // 第二人位置
    float    person2_speed;      // 第二人速度
    uint8_t  channel_idx;        // 信道索引
    int8_t   rssi_sweep;         // RSSI 扫描值
    int64_t  scenario_start_ms;  // 场景开始时间
    uint8_t  all_idx;            // SCENARIO_ALL 模式索引
} mock_state_t;
```

### 2.3 定时器回调流程
```c
// 行 518-611: mock_timer_cb
static void mock_timer_cb(void *arg)
{
    // 1. 检查是否全部完成
    if (s_all_done) return;
    
    // 2. 检查场景超时（SCENARIO_ALL 模式）
    if (scenario_elapsed_ms() >= CONFIG_CSI_MOCK_SCENARIO_DURATION_MS) {
        advance_scenario();
    }
    
    // 3. 生成 I/Q 数据
    switch (active_scenario) {
        case MOCK_SCENARIO_EMPTY:         gen_empty(...); break;
        case MOCK_SCENARIO_STATIC_PERSON: gen_static_person(...); break;
        // ... 其他场景
    }
    
    // 4. 注入到边缘处理管道
    if (!skip) {
        for (uint16_t i = 0; i < burst; i++) {
            edge_enqueue_csi(iq_buf, iq_len, rssi, channel);
        }
    }
}
```

---

## 四、关键代码路径与文件引用

### 4.1 文件依赖
```
mock_csi.c
├── sdkconfig.h              // CONFIG_CSI_MOCK_ENABLED 等
├── mock_csi.h               // 公共接口
├── edge_processing.h        // edge_enqueue_csi()
├── nvs_config.h             // g_nvs_config 外部声明
├── esp_log.h                // 日志输出
├── esp_timer.h              // 定时器 API
├── string.h                 // memset
└── math.h                   // sinf, cosf, expf
```

### 4.2 调用链
```
main.c
└── mock_csi_init(scenario)
    ├── 初始化状态
    ├── 重置 LFSR 种子
    └── esp_timer_create() + esp_timer_start_periodic()
        └── mock_timer_cb() [每 50ms]
            ├── 场景切换检查
            ├── 场景生成函数
            │   └── generate_person_iq()
            │       └── lfsr_float() [噪声]
            └── edge_enqueue_csi()
                └── 进入边缘处理管道
```

### 4.3 与真实 CSI 的对比

| 特性 | 真实 CSI | Mock CSI |
|------|----------|----------|
| 数据源 | WiFi 硬件 | 数学模型 |
| 触发方式 | 数据包接收 | 定时器 (20Hz) |
| 信道切换 | esp_wifi_set_channel() | 模拟值 |
| RSSI | 真实测量 | 预设/扫描 |
| MAC 过滤 | 硬件过滤 | 软件模拟 |
| 噪声特性 | 真实环境 | LFSR 伪随机 |

---

## 五、依赖与外部交互

### 5.1 条件编译保护
```c
#ifdef CONFIG_CSI_MOCK_ENABLED
// 整个文件内容
#endif
```

### 5.2 外部符号依赖
```c
// 行 142: 外部配置
extern nvs_config_t g_nvs_config;
```

用于 MAC 过滤测试场景设置过滤器。

### 5.3 对外接口
```c
// 初始化
esp_err_t mock_csi_init(uint8_t scenario);

// 停止
void mock_csi_stop(void);

// 获取帧计数
uint32_t mock_csi_get_frame_count(void);
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### R1: 浮点性能
**问题**: 大量使用 `sinf`, `cosf`, `expf` 浮点运算  
**影响**: QEMU 模拟可能比真实硬件慢  
**缓解**: 20Hz 采样率足够低，现代 CPU 可处理

#### R2: 信号模型简化
**问题**: 高斯模型过于简化，不反映真实多径  
**影响**: 算法在真实环境可能表现不同  
**建议**: 添加更复杂的多径模型选项

#### R3: 定时器精度
**问题**: QEMU 定时器精度非周期准确  
**影响**: 帧间隔可能有抖动  
**缓解**: 用于功能测试，非时序严格测试

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| 重复初始化 | 返回 `ESP_ERR_INVALID_STATE` |
| 场景 255 (ALL) | 顺序执行所有场景，每场景 5 秒 |
| 溢出突发 | 1000 帧一次性注入测试缓冲区 |
| 零长度帧 | 明确测试错误路径 |

### 6.3 改进建议

#### I1: 录制回放功能
```c
// 建议添加
esp_err_t mock_csi_record_start(const char *filename);
esp_err_t mock_csi_record_stop(void);
esp_err_t mock_csi_playback(const char *filename);
```

#### I2: 更真实的多径模型
```c
// 建议添加
#define MOCK_MULTIPATH_TAPS 4
static float s_multipath_delay[MOCK_MULTIPATH_TAPS];
static float s_multipath_gain[MOCK_MULTIPATH_TAPS];
```

#### I3: 动态场景切换
```c
// 建议添加
esp_err_t mock_csi_switch_scenario(uint8_t new_scenario);
```

#### I4: 自定义场景定义
```c
// 建议添加
typedef struct {
    uint32_t duration_ms;
    float (*position_fn)(int64_t t_ms);  // 位置函数
    float (*breathing_fn)(int64_t t_ms); // 呼吸函数
} mock_custom_scenario_t;
```

#### I5: 与真实数据对比
```c
// 建议添加
float mock_csi_compare_with_real(const uint8_t *real_iq, uint16_t len);
```

### 6.4 测试建议
1. **场景覆盖**: 确保所有 10 个场景在 CI 中运行
2. **长时间测试**: 验证 24 小时连续运行稳定性
3. **内存检查**: 验证无内存泄漏（Valgrind/QEMU）
4. **确定性验证**: 相同种子产生相同输出

---

## 七、性能特征

| 指标 | 值 | 说明 |
|------|-----|------|
| 采样率 | 20 Hz | 每 50ms 一帧 |
| 子载波数 | 52 | HT20 标准 |
| I/Q 数据量 | 104 bytes/帧 | 52 * 2 |
| 数据率 | 2.08 KB/s | 104 * 20 |
| 场景时长 | 5 秒/场景 | 可配置 |
| 总时长 (ALL) | 50 秒 | 10 场景 * 5 秒 |

---

## 八、ADR-061 合规性

| 要求 | 实现 | 代码位置 |
|------|------|----------|
| 条件编译 | `CONFIG_CSI_MOCK_ENABLED` | 行 20, 314 |
| 定时器驱动 | `esp_timer` 周期性回调 | 行 651-670 |
| 场景系统 | 10 个预定义场景 | 行 44-58 |
| 信号模型 | 高斯 + 呼吸调制 | 行 194-226 |
| 确定性噪声 | LFSR 伪随机 | 行 108-128 |
| 管道注入 | `edge_enqueue_csi()` | 行 598 |
| 场景 ALL | 顺序自动切换 | 行 491-514 |
