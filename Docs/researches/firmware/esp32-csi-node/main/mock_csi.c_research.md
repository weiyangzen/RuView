# mock_csi.c 研究报告

## 场景与职责

`mock_csi.c` 实现 ADR-061 规范，是 ESP32-S3 CSI Node 的模拟 CSI 数据生成器。核心场景包括：

1. **QEMU 硬件在环仿真**：在无 WiFi 硬件的模拟环境中测试完整固件
2. **CI/CD 自动化测试**：为持续集成提供可重复的测试数据源
3. **算法验证**：验证边缘处理流水线的信号处理算法
4. **场景化测试**：10 种预定义场景覆盖各种使用案例
5. **回归测试**：确保代码变更不会破坏现有功能

该模块通过合成 CSI 数据替代真实 WiFi CSI 回调，使开发团队能够在桌面环境进行全栈测试。

## 功能点目的

### 1. 物理信号模型
- **目的**：生成物理合理的 CSI 数据
- **数学模型**：
  ```
  A_k(t) = A_base + A_person * exp(-d_k^2 / sigma^2) + noise
  phi_k(t) = phi_base + (2*pi*d / lambda) + breathing_mod(t) + noise
  ```
- **参数**：
  - `A_base = 80.0f`：基础幅度
  - `A_person = 40.0f`：人体引起的幅度扰动
  - `PERSON_SIGMA = 8.0f`：高斯影响范围
  - `BREATHING_FREQ_HZ = 0.25f`：呼吸频率 (~15 次/分)
  - `BREATHING_AMP_RAD = 0.3f`：呼吸相位调制幅度

### 2. LFSR 伪随机数生成器
- **目的**：提供确定性的噪声生成，避免使用 stdlib rand()
- **实现**：32 位 Galois LFSR，多项式 `0xD0000001`
- **种子**：固定 `0xDEADBEEF` 确保可重复性
- **优势**：
  - 无需 C 库支持（适用于裸机环境）
  - 确定性输出便于测试验证
  - 周期 2^32-1 足够长

### 3. 10 种测试场景

| 场景 | ID | 描述 | 测试目的 |
|---|---|---|---|
| EMPTY | 0 | 空房间，仅噪声 | 基线校准 |
| STATIC_PERSON | 1 | 静态人员，呼吸调制 | 生命体征提取 |
| WALKING | 2 | 行走人员 | 运动检测 |
| FALL | 3 | 跌倒事件 | 跌倒检测算法 |
| MULTI_PERSON | 4 | 多人场景 | 多人分离 |
| CHANNEL_SWEEP | 5 | 信道扫描 1/6/11/36 | 多频感知 |
| MAC_FILTER | 6 | MAC 地址过滤测试 | 过滤器验证 |
| RING_OVERFLOW | 7 | 环形缓冲区溢出 | 压力测试 |
| BOUNDARY_RSSI | 8 | RSSI 边界扫描 | 信号强度边界 |
| ZERO_LENGTH | 9 | 零长度 I/Q | 错误处理 |
| ALL | 255 | 顺序运行所有场景 | 完整回归测试 |

### 4. 定时器驱动架构
- **频率**：20 Hz（50ms 间隔）
- **机制**：`esp_timer` 周期性回调
- **注入点**：直接调用 `edge_enqueue_csi()` 绕过 WiFi 层

### 5. 信道频率计算
- **2.4GHz**：`2412 + (channel - 1) * 5` MHz（ch 1-13）
- **5GHz**：`5000 + channel * 5` MHz（ch 36-177）
- **波长**：`lambda = c / f = 300 / freq_MHz` 米

## 具体技术实现

### 核心信号生成函数

```c
static void generate_person_iq(uint8_t *iq_buf, float person_x,
                                float breathing, bool has_person,
                                float lambda)
{
    for (int k = 0; k < MOCK_N_SUBCARRIERS; k++) {
        /* 子载波 k 到人员的距离 */
        float d_k = (float)k - person_x * (MOCK_N_SUBCARRIERS / ROOM_WIDTH_M);
        
        /* 幅度模型：基础 + 高斯影响 + 噪声 */
        float amp = A_BASE;
        if (has_person) {
            float gauss = expf(-(d_k * d_k) / (2.0f * PERSON_SIGMA * PERSON_SIGMA));
            amp += A_PERSON * gauss;
        }
        amp += NOISE_AMP * lfsr_float();
        
        /* 相位模型：基础 + 距离相位 + 呼吸调制 + 噪声 */
        float phase = (float)k * 0.1f;
        if (has_person) {
            float d_meters = fabsf(d_k) * (ROOM_WIDTH_M / MOCK_N_SUBCARRIERS);
            phase += (2.0f * M_PI * d_meters) / lambda;
            phase += BREATHING_AMP_RAD * sinf(breathing);
        }
        phase += PHASE_NOISE_AMP * lfsr_float();
        
        /* 转换为 I/Q (int8) */
        iq_buf[k * 2]     = (uint8_t)clamp_i8((int32_t)(amp * cosf(phase)));
        iq_buf[k * 2 + 1] = (uint8_t)clamp_i8((int32_t)(amp * sinf(phase)));
    }
}
```

### LFSR 实现

```c
static uint32_t s_lfsr = 0xDEADBEEF;

static uint32_t lfsr_next(void)
{
    uint32_t lsb = s_lfsr & 1u;
    s_lfsr >>= 1;
    if (lsb) {
        s_lfsr ^= 0xD0000001u;  /* x^32 + x^31 + x^29 + x^1 */
    }
    return s_lfsr;
}

static float lfsr_float(void)
{
    uint32_t r = lfsr_next();
    return ((float)(r & 0xFFFF) / 32768.0f) - 1.0f;  /* [-1.0, +1.0] */
}
```

### 跌倒场景实现

```c
static void gen_fall(uint8_t *iq_buf, uint8_t *channel, int8_t *rssi)
{
    int64_t elapsed = scenario_elapsed_ms();
    uint32_t duration = CONFIG_CSI_MOCK_SCENARIO_DURATION_MS;
    
    /* 跌倒发生在场景 70% 时间点 */
    uint32_t fall_start = (duration * 70) / 100;
    uint32_t fall_end   = fall_start + (FALL_FRAME_COUNT * MOCK_CSI_INTERVAL_MS);
    
    float extra_phase = 0.0f;
    if (elapsed >= fall_start && elapsed < fall_end) {
        extra_phase = FALL_PHASE_JUMP;  /* 3.14 弧度相位跳变 */
    }
    
    /* 生成带跌倒扰动的 I/Q */
    /* ... */
}
```

### 多人场景实现

```c
static void gen_multi_person(uint8_t *iq_buf, uint8_t *channel, int8_t *rssi)
{
    /* 两人独立运动 */
    s_state.person_x  += s_state.person_speed * dt;
    s_state.person2_x += s_state.person2_speed * dt;
    
    /* 叠加两人的信号贡献 */
    for (int k = 0; k < MOCK_N_SUBCARRIERS; k++) {
        float d1 = (float)k - s_state.person_x * (MOCK_N_SUBCARRIERS / ROOM_WIDTH_M);
        float d2 = (float)k - s_state.person2_x * (MOCK_N_SUBCARRIERS / ROOM_WIDTH_M);
        
        float g1 = expf(-(d1 * d1) / (2.0f * PERSON_SIGMA * PERSON_SIGMA));
        float g2 = expf(-(d2 * d2) / (2.0f * PERSON_SIGMA * PERSON_SIGMA));
        
        /* 幅度叠加 */
        float amp = A_BASE + A_PERSON * g1 + (A_PERSON * 0.7f) * g2 + noise;
        
        /* 相位叠加（带距离权重） */
        float phase = base + (2π*d1/λ)*g1 + (2π*d2/λ)*g2 + breathing1*g1 + breathing2*g2;
    }
}
```

### 场景切换机制

```c
static void advance_scenario(void)
{
    s_state.all_idx++;
    if (s_state.all_idx >= MOCK_SCENARIO_COUNT) {
        s_all_done = true;
        return;
    }
    
    s_state.scenario = s_state.all_idx;
    s_state.scenario_start_ms = esp_timer_get_time() / 1000;
    
    /* 重置场景状态 */
    s_state.person_x = 1.0f;
    s_state.person_speed = WALK_SPEED_MS;
    s_state.person2_x = 4.0f;
    s_state.person2_speed = WALK_SPEED_MS * 0.6f;
    s_state.breathing_phase = 0.0f;
}
```

## 关键代码路径与文件引用

### 文件依赖

```
mock_csi.c
├── sdkconfig.h          /* CONFIG_CSI_MOCK_ENABLED */
├── mock_csi.h           /* 类型定义和常量 */
├── edge_processing.h    /* edge_enqueue_csi() */
├── nvs_config.h         /* g_nvs_config (MAC 过滤) */
├── esp_log.h            /* 日志 */
├── esp_timer.h          /* 定时器 */
└── math.h               /* sinf, cosf, expf */
```

### 调用关系

**被调用**（由 main.c）：
```c
mock_csi_init(CONFIG_CSI_MOCK_SCENARIO);  /* 启动模拟 */
mock_csi_stop();                          /* 停止模拟 */
mock_csi_get_frame_count();               /* 获取帧计数 */
```

**调用外部**（到 edge_processing.c）：
```c
edge_enqueue_csi(iq_buf, iq_len, rssi, channel);  /* 注入 CSI 帧 */
```

### 定时器回调流程

```
esp_timer (50ms)
    ↓
mock_timer_cb()
    ├── 检查场景超时 → advance_scenario()
    ├── 根据 s_state.scenario 选择生成器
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
    │
    └── 注入帧
        ├── skip 检查 (MAC 过滤场景)
        ├── burst 循环 (溢出场景)
        └── edge_enqueue_csi() × N
```

## 依赖与外部交互

### 编译时依赖

| 宏 | 来源 | 用途 |
|---|---|---|
| `CONFIG_CSI_MOCK_ENABLED` | sdkconfig | 条件编译整个文件 |
| `CONFIG_CSI_MOCK_SCENARIO` | sdkconfig | 默认场景选择 |
| `CONFIG_CSI_MOCK_SCENARIO_DURATION_MS` | sdkconfig | 场景持续时间 |

### ESP-IDF 依赖

| 组件 | 用途 |
|---|---|
| `esp_timer` | 高精度周期性定时器 |
| `esp_log` | 日志输出 |
| `freertos` | 任务延迟 `vTaskDelay` |

### 数学库依赖

| 函数 | 用途 |
|---|---|
| `sinf`, `cosf` | 相位计算、呼吸调制 |
| `expf` | 高斯影响函数 |
| `fabsf` | 绝对值 |

### 与 edge_processing 的交互

```
┌─────────────────┐
│   mock_csi.c    │
│  (定时器任务)    │
└────────┬────────┘
         │ edge_enqueue_csi()
         ↓
┌─────────────────┐
│ edge_processing │
│  (SPSC 环形缓冲区)│
└─────────────────┘
```

**注意**：`edge_enqueue_csi()` 直接注入数据，绕过 WiFi CSI 回调和 MAC 过滤器。

## 风险、边界与改进建议

### 已知风险

1. **浮点精度差异**
   - 风险：不同编译器/平台的浮点结果可能有微小差异
   - 影响：测试断言可能因精度问题失败
   - 缓解：使用相对误差比较而非精确相等

2. **定时器漂移**
   - 风险：`esp_timer` 在轻睡眠模式下可能不准确
   - 影响：帧率可能偏离 20Hz
   - 现状：测试环境通常禁用轻睡眠

3. **MAC 过滤测试局限**
   - 风险：`gen_mac_filter` 通过 skip 注入模拟过滤，而非真实过滤
   - 影响：不测试实际的 MAC 过滤代码路径
   - 注释：明确说明此限制

4. **内存使用**
   - 风险：大 burst（1000 帧）可能短暂占用大量栈空间
   - 现状：使用静态缓冲区，但循环注入

### 边界条件

| 边界 | 处理 |
|---|---|
| 场景 ID 无效 | 默认到 EMPTY 场景 |
| 定时器创建失败 | 返回 ESP_ERR_INVALID_STATE |
| 重复初始化 | 返回 ESP_ERR_INVALID_STATE |
| 所有场景完成 | 停止生成（s_all_done = true） |
| RSSI 边界 | -90 到 -10 dBm 线性扫描 |

### 改进建议

1. **场景配置化**
   - 现状：场景硬编码在 C 文件中
   - 建议：支持从 NVS 或 HTTP 加载场景参数
   - 实现：JSON 场景描述语言

2. **实时参数调整**
   - 建议：通过 HTTP API 实时修改模拟参数
   - 用途：交互式调试和演示

3. **记录/回放**
   - 建议：支持记录真实 CSI 数据并回放
   - 实现：SD 卡或 SPIFFS 存储

4. **统计验证**
   - 建议：自动生成预期统计（均值、方差）用于验证
   - 实现：场景元数据包含预期值

5. **多节点模拟**
   - 建议：支持模拟多个 CSI 节点
   - 用途：测试集群算法

6. **噪声模型扩展**
   - 现状：简单均匀噪声
   - 建议：支持高斯噪声、脉冲噪声、多径衰落模型

### 测试建议

1. **场景覆盖**：确保所有 10 个场景在 CI 中执行
2. **帧率验证**：验证实际帧率接近 20Hz
3. **数据质量**：验证生成数据的统计特性符合预期
4. **内存泄漏**：长时间运行测试检查内存使用
5. **边界测试**：测试场景 ID 边界值

### 代码质量建议

1. **常量文档**：为所有物理常量添加单位和参考来源
2. **场景描述**：为每个场景添加详细的物理场景描述
3. **可视化**：添加工具将生成的 I/Q 数据可视化
4. **基准测试**：添加性能基准确保生成效率
