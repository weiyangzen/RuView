# spt_spiking_tracker.rs 深度研究文档

## 场景与职责

`spt_spiking_tracker.rs` 是 WiFi-DensePose WASM Edge 模块中 **Spatial Reasoning（空间推理）** 类别的核心组件，实现了基于脉冲神经网络（Spiking Neural Network, SNN）的人体空间位置追踪功能。该模块遵循 ADR-041 架构设计，专门用于 ESP32-S3 等边缘设备的 WASM 运行时环境。

### 核心职责
1. **人体空间定位**：将 32 个子载波划分为 4 个空间区域（zone），通过脉冲发放率判断人体所在区域
2. **速度估计**：追踪区域间的切换频率，计算人体移动速度
3. **在线学习**：通过 STDP（Spike-Timing-Dependent Plasticity）机制自适应调整突触权重
4. **目标丢失检测**：当所有区域脉冲率低于阈值时，触发 TRACK_LOST 事件

### 应用场景
- 室内人员定位与追踪
- 多区域入侵检测
- 人员移动速度监测
- 空间 occupancy 分析

---

## 功能点目的

### 1. LIF 神经元模型（Leaky Integrate-and-Fire）
- **目的**：模拟生物神经元的膜电位动态
- **机制**：
  - 膜电位随时间泄漏衰减（LEAK = 0.95）
  - 当膜电位超过阈值（THRESHOLD = 1.0）时发放脉冲
  - 发放后膜电位重置为 0

### 2. 空间区域映射
- **目的**：将 CSI 子载波映射到物理空间区域
- **映射关系**：
  - Zone 0: 子载波 0-7
  - Zone 1: 子载波 8-15
  - Zone 2: 子载波 16-23
  - Zone 3: 子载波 24-31

### 3. STDP 学习机制
- **目的**：根据脉冲时间差强化或弱化突触连接
- **规则**：
  - 前神经元先发放、后神经元后发放 → 长时程增强（LTP，+0.01）
  - 前神经元发放、后神经元未发放 → 长时程抑制（LTD，-0.005）
  - 时间窗口：1 帧（约 20ms @ 50Hz）

### 4. 事件输出系统
| Event ID | 名称 | 含义 |
|---------|------|------|
| 770 | TRACK_UPDATE | 当前追踪的区域 ID |
| 771 | TRACK_VELOCITY | 区域切换速度（EMA 平滑） |
| 772 | SPIKE_RATE | 平均脉冲发放率 |
| 773 | TRACK_LOST | 目标丢失事件 |

---

## 具体技术实现

### 关键数据结构

```rust
pub struct SpikingTracker {
    membrane: [f32; N_INPUT],              // 32 个输入神经元的膜电位
    weights: [[f32; N_OUTPUT]; N_INPUT],   // 32×4 突触权重矩阵
    input_spike_time: [u32; N_INPUT],      // 输入神经元上次发放时间
    output_spike_time: [u32; N_OUTPUT],    // 输出神经元上次发放时间
    zone_rate: [f32; N_OUTPUT],            // 4 个区域的 EMA 脉冲率
    zone_spikes: [u32; N_OUTPUT],          // 当前帧各区域脉冲计数
    prev_zone: i8,                         // 上一活跃区域
    velocity_ema: f32,                     // 速度 EMA 值
    track_active: bool,                    // 是否正在追踪
    frame_count: u32,                      // 帧计数器
    frames_since_transition: u32,          // 距离上次区域切换的帧数
}
```

### 核心处理流程

#### 1. 帧处理流程（process_frame）
```
输入: phases[32], prev_phases[32]
  │
  ▼
计算相位变化 → 注入电流 → LIF 更新 → 输入脉冲检测
  │
  ▼
突触传播: output_potential[z] = Σ(weights[i][z] * input_spikes[i])
  │
  ▼
输出脉冲检测 → STDP 权重更新
  │
  ▼
区域脉冲率 EMA 更新 → 确定活跃区域 → 速度计算
  │
  ▼
构建事件输出
```

#### 2. STDP 权重更新算法
```rust
for each input neuron i that fired:
    for each output zone z:
        if output_spikes[z]:
            // 同时发放 → 增强
            if |t_pre - t_post| <= STDP_WINDOW:
                weights[i][z] += STDP_LR_PLUS  // +0.01
        else:
            // 前发放、后未发放 → 抑制
            weights[i][z] -= STDP_LR_MINUS   // -0.005
        
        // 权重裁剪到 [0.0, 2.0]
        weights[i][z] = clamp(weights[i][z], W_MIN, W_MAX)
```

#### 3. 速度计算
```rust
if best_zone != prev_zone && prev_zone >= 0:
    transition_speed = 1.0 / frames_since_transition
    velocity_ema = VEL_ALPHA * transition_speed + (1.0 - VEL_ALPHA) * velocity_ema
    frames_since_transition = 0
```

### 性能优化

1. **稀疏性利用**：仅处理实际发放脉冲的输入神经元（典型稀疏度 10-30%，跳过 70-90% 的权重更新）
2. **静态事件缓冲区**：使用 `static mut EVENTS` 避免堆分配
3. **常量初始化**：所有结构体支持 `const fn new()`，编译期确定初始状态

---

## 关键代码路径与文件引用

### 本文件关键路径
| 行号 | 函数/结构 | 功能 |
|------|----------|------|
| 71-95 | `SpikingTracker` struct | 核心数据结构定义 |
| 97-124 | `new()` | 常量构造函数，初始化权重矩阵 |
| 126-242 | `process_frame()` | 主处理循环 |
| 175-205 | STDP 学习代码块 | 突触可塑性实现 |
| 244-281 | `build_events()` | 事件构建与输出 |
| 304-456 | 单元测试 | 9 个测试用例 |

### 依赖文件
| 文件 | 关系 | 说明 |
|------|------|------|
| `lib.rs` | 被调用 | 模块导出，事件类型注册（770-773） |
| `vendor_common.rs` | 依赖 | 使用 `libm::fabsf` 计算相位差 |
| `vendor_modules_test.rs` | 测试调用方 | 集成测试（行 640-689） |
| `vendor_modules_bench.rs` | 基准测试调用方 | 性能基准（行 246-253） |

### 调用关系图
```
ESP32 Firmware (WASM3 Runtime)
    │
    ▼
host_get_phase() / host_get_amplitude()  [FFI Import]
    │
    ▼
lib.rs::on_frame()
    │
    ▼
SpikingTracker::process_frame()
    │
    ├── LIF 神经元更新
    ├── 突触传播
    ├── STDP 学习
    ├── 区域选择
    └── 事件构建
    │
    ▼
host_emit_event()  [FFI Export]
```

---

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 版本 |
|------|------|------|
| `libm` | 无标准库数学函数（fabsf） | 0.2 |

### FFI 接口（由宿主提供）
- **输入**：`csi_get_phase()`, `csi_get_amplitude()` 等（在 lib.rs 中定义）
- **输出**：`csi_emit_event(event_type: i32, value: f32)`

### 模块间交互
- **被依赖**：`vendor_modules_test.rs`, `vendor_modules_bench.rs`
- **无向上依赖**：本模块不依赖其他业务模块，仅使用数学库

---

## 风险、边界与改进建议

### 已知风险

1. **静态可变状态风险**
   - 代码使用 `static mut EVENTS` 存储事件输出
   - 风险：非线程安全，多线程环境下可能导致数据竞争
   - 缓解：WASM 单线程执行模型天然避免此问题

2. **权重饱和**
   - 长期运行后权重可能达到边界值（0.0 或 2.0）
   - 影响：降低学习灵活性
   - 检测：通过 `zone_spike_rate()` 监控各区域活跃度

3. **相位突变敏感**
   - 输入脉冲依赖相位差的绝对值
   - 风险：CSI 信号噪声可能导致误触发

### 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| n_sc < 32 | `min()` 截断 | 支持可变子载波数 |
| 无相位变化 | 无脉冲发放 | 正常静默状态 |
| 多区域同时活跃 | 选择最高脉冲率区域 |  winner-take-all 策略 |
| 权重越界 | clamp 裁剪 | 硬边界约束 |

### 改进建议

1. **动态阈值调整**
   ```rust
   // 建议：根据环境噪声自适应调整 THRESHOLD
   let adaptive_threshold = base_threshold * (1.0 + noise_estimate);
   ```

2. **多目标追踪扩展**
   - 当前仅支持单目标追踪
   - 建议：增加多输出神经元组，支持并行追踪多个目标

3. **STDP 窗口优化**
   - 当前固定 1 帧窗口
   - 建议：根据实际采样率动态调整 STDP_WINDOW

4. **权重正则化**
   - 添加 L2 正则化防止权重过度集中
   - 有助于长期稳定性

5. **测试覆盖增强**
   - 当前测试主要验证功能正确性
   - 建议：添加长时间运行稳定性测试（如 24 小时模拟）

### 性能特征

| 指标 | 数值 | 说明 |
|------|------|------|
| 典型处理延迟 | ~50μs | 基准测试 p99 |
| 内存占用 | ~1KB | 结构体大小 |
| 计算复杂度 | O(N_INPUT × N_OUTPUT) | 最坏情况 128 次操作 |
| 实际复杂度 | O(active_inputs × N_OUTPUT) | 通常 30-40 次操作 |

---

## 附录：事件 ID 注册表

```rust
// lib.rs 行 485-489
pub const TRACK_UPDATE: i32 = 770;
pub const TRACK_VELOCITY: i32 = 771;
pub const SPIKE_RATE: i32 = 772;
pub const TRACK_LOST: i32 = 773;
```

## 附录：常量配置

| 常量 | 值 | 说明 |
|------|-----|------|
| N_INPUT | 32 | 输入神经元数（子载波数） |
| N_OUTPUT | 4 | 输出神经元数（空间区域数） |
| THRESHOLD | 1.0 | LIF 发放阈值 |
| LEAK | 0.95 | 膜电位泄漏系数 |
| STDP_LR_PLUS | 0.01 | 长时程增强学习率 |
| STDP_LR_MINUS | 0.005 | 长时程抑制学习率 |
| RATE_ALPHA | 0.1 | 脉冲率 EMA 系数 |
| VEL_ALPHA | 0.2 | 速度 EMA 系数 |
| MIN_SPIKE_RATE | 0.05 | 区域激活最小脉冲率 |
