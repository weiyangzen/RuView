# stage_iv.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/patches/ruvector-crv/src/stage_iv.rs`
- **大小**: 11,751 bytes
- **所属 crate**: ruvector-crv v0.1.1
- **用途**: CRV Stage IV (Emotional/AOL Data) 编码器 - SNN 时序编码

---

## 场景与职责

### 业务场景

CRV Stage IV 是远程观察的第四阶段，涉及**情感、审美和无形印象**，以及关键的 **AOL (Analytical Overlay) 检测**：

**情感数据**:
- **Emotional Impact**: 情感冲击（敬畏、不安、好奇等）及强度
- **Tangibles**: 有形物体印象（石头、金属等）
- **Intangibles**: 无形概念（历史意义、目的、功能等）

**AOL (分析覆盖)**:
- 定义：观察者的分析心智试图用已知标签/概念解释信号线数据
- 问题：可能污染原始感知，引入认知偏见
- 示例：看到模糊图像时立即想到"城堡"，而非描述实际感知的特征

### 技术方案

使用 **SNN (Spiking Neural Network)** 脉冲神经网络：
- **时序编码**: 情感强度作为输入电流随时间变化
- **脉冲模式分析**: 
  - 高频脉冲爆发 → AOL 污染信号
  - 持续低频模式 → 干净的信号线数据
- **不应期机制**: 防止 AOL 级联（分析失控）

### 核心职责

`StageIVEncoder` 负责：
1. 将情感强度转换为 SNN 输入电流
2. 运行 SNN 时序仿真
3. 分析脉冲率检测 AOL 事件
4. 结合脉冲统计和文本特征生成嵌入
5. 提供 AOL 异常分数查询

---

## 功能点目的

### 1. SNN 网络架构

```rust
fn create_network(&self, input_size: usize) -> SpikingNetwork
```

**三层结构**:

| 层 | 大小 | 配置 | 功能 |
|----|------|------|------|
| Input | input_size | 标准神经元 | 接收情感电流 |
| Hidden | max(16, min(128, input*2)) | 循环连接 | 时序模式处理 |
| Output | min(64, dim) | 标准神经元 | 生成嵌入维度 |

**神经元配置**:
```rust
NeuronConfig {
    tau_membrane: 20.0,      // 膜时间常数 (ms)
    v_rest: 0.0,             // 静息电位
    v_reset: 0.0,            // 重置电位
    threshold: 1.0,          // 发放阈值
    t_refrac: 50.0,          // 不应期 (ms) - 防止 AOL 级联
    resistance: 1.0,         // 膜电阻
    threshold_adapt: 0.1,    // 阈值适应
    tau_threshold: 100.0,    // 阈值适应时间常数
    homeostatic: true,       // 稳态可塑性
    target_rate: 0.01,       // 目标发放率
    tau_homeostatic: 1000.0, // 稳态时间常数
}
```

### 2. 情感到电流转换

```rust
fn emotional_to_currents(intensities: &[(String, f32)]) -> Vec<f64>
```

**转换公式**:
```
current = intensity * 5.0
```

- 强度范围 [0, 1] → 电流范围 [0, 5]
- 缩放因子 5.0 确保足够的脉冲驱动

### 3. AOL 检测算法

```rust
fn detect_aol(&self, spike_rates: &[f64], window_ms: f64) -> Vec<AOLDetection>
```

**检测逻辑**:
1. 监控脉冲率时间序列
2. 超过阈值 `aol_threshold` (默认 0.7) 标记为 AOL
3. 超过 1.5×阈值自动标记为强 AOL
4. 计算异常分数: `min(rate / threshold, 1.0)`

**AOLDetection 结构**:
```rust
pub struct AOLDetection {
    pub content: String,       // AOL 内容描述
    pub timestamp_ms: u64,     // 时间戳
    pub flagged: bool,         // 是否标记/搁置
    pub anomaly_score: f32,    // 异常分数 0-1
}
```

### 4. 完整编码流程

```rust
pub fn encode(&self, data: &StageIVData) -> CrvResult<Vec<f32>>
```

**步骤**:

1. **检查输入**:
   - 如果 `emotional_impact` 为空 → 回退到文本编码

2. **SNN 仿真** (100 步 = 100ms):
   ```rust
   for step in 0..num_steps {
       // 调制电流（添加时序变化）
       let modulated = currents.iter()
           .map(|c| c * (1.0 + 0.3 * sin(step * 0.1)))
           .collect();
       
       network.inject_current(&modulated);
       let spikes = network.step();
       
       // 统计脉冲
       for spike in &spikes {
           spike_counts[spike.neuron_id] += 1;
       }
       
       // 每 10 步记录脉冲率
       if step % 10 == 9 {
           step_rates.push(spikes.len() as f64 / 10.0);
       }
   }
   ```

3. **构建嵌入** (三部分):
   - **第一部分 (dim/3)**: 脉冲计数特征（归一化）
   - **第二部分 (dim/3)**: 膜电位输出
   - **第三部分 (dim/3)**: 文本特征（有形/无形描述符哈希）

4. **AOL 信息编码**:
   - 最后一维存储 AOL 污染水平: `aol_count / num_steps`

5. **L2 归一化**

### 5. 文本特征编码（回退）

```rust
fn encode_from_text(&self, data: &StageIVData) -> CrvResult<Vec<f32>>
```

**算法**:
```rust
fn encode_text_features(&self, data: &StageIVData, features: &mut [f32]) {
    // 有形描述符哈希
    for (i, tangible) in data.tangibles.iter().enumerate() {
        for (j, byte) in tangible.bytes().enumerate() {
            let idx = (i * 7 + j) % features.len();
            features[idx] += (byte as f32 / 255.0) * 0.3;
        }
    }
    
    // 无形描述符哈希（偏移一半维度）
    for (i, intangible) in data.intangibles.iter().enumerate() {
        for (j, byte) in intangible.bytes().enumerate() {
            let idx = (i * 11 + j + features.len() / 2) % features.len();
            features[idx] += (byte as f32 / 255.0) * 0.3;
        }
    }
}
```

---

## 具体技术实现

### 数据结构

```rust
pub struct StageIVEncoder {
    dim: usize,                    // 嵌入维度
    aol_threshold: f32,            // AOL 检测阈值
    dt: f64,                       // 时间步长 (ms)
    refractory_period: f64,        // 不应期 (ms)
}

// 输入数据
pub struct StageIVData {
    pub emotional_impact: Vec<(String, f32)>,  // (情感, 强度)
    pub tangibles: Vec<String>,                // 有形描述
    pub intangibles: Vec<String>,              // 无形描述
    pub aol_detections: Vec<AOLDetection>,     // 预检测的 AOL
}
```

### SNN 网络配置

```rust
let neuron_config = NeuronConfig {
    tau_membrane: 20.0,
    v_rest: 0.0,
    v_reset: 0.0,
    threshold: 1.0,
    t_refrac: self.refractory_period,  // 50ms
    resistance: 1.0,
    threshold_adapt: 0.1,
    tau_threshold: 100.0,
    homeostatic: true,
    target_rate: 0.01,
    tau_homeostatic: 1000.0,
};

let config = NetworkConfig {
    layers: vec![
        LayerConfig::new(input_size).with_neuron_config(neuron_config.clone()),
        LayerConfig::new(hidden_size)
            .with_neuron_config(neuron_config.clone())
            .with_recurrence(),  // 循环连接
        LayerConfig::new(output_size).with_neuron_config(neuron_config),
    ],
    stdp_config: Default::default(),
    dt: self.dt,  // 1.0 ms
    winner_take_all: false,
    wta_strength: 0.0,
};
```

### 外部依赖

```rust
use ruvector_mincut::snn::{LayerConfig, NetworkConfig, NeuronConfig, SpikingNetwork};
```

| 类型 | 来源 | 用途 |
|------|------|------|
| `SpikingNetwork` | ruvector-mincut | 脉冲神经网络 |
| `NeuronConfig` | ruvector-mincut | LIF 神经元配置 |
| `LayerConfig` | ruvector-mincut | 网络层配置 |
| `NetworkConfig` | ruvector-mincut | 整体网络配置 |

---

## 关键代码路径与文件引用

### 调用链

```
CrvSessionManager::add_stage_iv (session.rs:152)
└── StageIVEncoder::encode (stage_iv.rs:126)
    ├── emotional_to_currents (stage_iv.rs:88)
    ├── create_network (stage_iv.rs:52)
    │   └── SpikingNetwork::new (ruvector-mincut)
    ├── SNN 仿真循环 (100 steps)
    │   ├── inject_current
    │   └── network.step()
    ├── detect_aol (stage_iv.rs:99)
    ├── encode_text_features (stage_iv.rs:224)
    └── L2 归一化
```

### AOL 分数查询

```rust
pub fn aol_score(&self, embedding: &[f32]) -> f32 {
    if embedding.len() >= self.dim && self.dim > 2 {
        embedding[self.dim - 1].abs()  // 最后一维
    } else {
        0.0
    }
}
```

### 测试覆盖

| 测试 | 目的 | 验证点 |
|------|------|--------|
| test_encoder_creation | 构造器 | 参数正确性 |
| test_text_only_encode | 文本回退 | 无 SNN 时正确编码 |
| test_full_encode_with_snn | 完整流程 | SNN + 文本融合 |
| test_aol_detection | AOL 检测 | 高脉冲率检测 |

---

## 依赖与外部交互

### 配置参数 (CrvConfig)

```rust
pub struct CrvConfig {
    pub dimensions: usize,           // 嵌入维度
    pub aol_threshold: f32,          // AOL 阈值 (默认 0.7)
    pub refractory_period_ms: f64,   // 不应期 (默认 50.0)
    pub snn_dt: f64,                 // 时间步 (默认 1.0)
    // ...
}
```

### 数据流

```
StageIVData
├── emotional_impact ──┐
├── tangibles ─────────┼──> StageIVEncoder::encode()
├── intangibles ───────┤         │
└── aol_detections ────┘         │
                                 ▼
                    ┌─────────────────────┐
                    │  SNN 时序仿真        │
                    │  (100 steps, 100ms) │
                    └─────────────────────┘
                                 │
                    ┌────────────┴────────────┐
                    ▼                         ▼
            spike_counts              text_features
            (脉冲统计)                 (描述符哈希)
                    │                         │
                    └───────────┬─────────────┘
                                ▼
                    ┌─────────────────────┐
                    │  嵌入向量构建        │
                    │  [spike|potential|text|aol] │
                    └─────────────────────┘
```

---

## 风险、边界与改进建议

### 当前风险

1. **SNN 随机性**: 脉冲神经网络有随机成分，相同输入可能产生不同输出
2. **仿真时长固定**: 100ms 可能不足以捕获长时时序模式
3. **电流调制任意**: `0.3 * sin(step * 0.1)` 是经验值，无理论依据
4. **AOL 阈值敏感**: 0.7 是经验值，可能需要针对数据调优

### 边界情况

| 场景 | 行为 | 评估 |
|------|------|------|
| emotional_impact 为空 | 回退到文本编码 | ✅ 优雅降级 |
| 单情感输入 | hidden_size = 16 (max 约束) | ✅ 合理 |
| 大量情感输入 | hidden_size = 128 (min 约束) | ⚠️ 可能信息瓶颈 |
| 维度 < 3 | AOL 分数无法存储 | ⚠️ 数据丢失 |
| 所有脉冲率为 0 | 无 AOL 检测 | ✅ 正确 |
| 持续高脉冲率 | 大量 AOL 检测 | ⚠️ 可能误报 |

### 数值考虑

**电流调制**:
```rust
let modulated: Vec<f64> = currents
    .iter()
    .map(|&c| c * (1.0 + 0.3 * ((step as f64 * 0.1).sin())))
    .collect();
```

- 目的：添加时序变化，避免静态输入
- 问题：正弦调制可能与实际情感动态不符

### 改进建议

1. **确定性 SNN**:
   ```rust
   // 设置随机种子确保可重复
   pub fn encode_deterministic(&self, data: &StageIVData, seed: u64) -> CrvResult<Vec<f32>> {
       // 使用种子初始化网络
   }
   ```

2. **自适应仿真时长**:
   ```rust
   // 基于输入复杂度动态调整
   let num_steps = (100 + data.emotional_impact.len() * 20).min(500);
   ```

3. **更真实的情感动态**:
   ```rust
   // 使用情感衰减模型替代正弦调制
   fn emotional_dynamics(&self, initial: f64, step: usize) -> f64 {
       initial * (-0.01 * step as f64).exp()  // 指数衰减
   }
   ```

4. **AOL 阈值自适应**:
   ```rust
   // 基于历史数据自动调整阈值
   pub fn calibrate_aol_threshold(&mut self, labeled_data: &[(StageIVData, bool)]) {
       // 使用 ROC 曲线找到最优阈值
   }
   ```

5. **多层 SNN**:
   ```rust
   // 添加更多隐藏层捕获复杂时序模式
   layers: vec![
       LayerConfig::new(input_size),
       LayerConfig::new(hidden_size / 2).with_recurrence(),
       LayerConfig::new(hidden_size).with_recurrence(),
       LayerConfig::new(output_size),
   ]
   ```

6. **STDP 学习**:
   ```rust
   // 启用 Spike-Timing Dependent Plasticity
   stdp_config: StdpConfig {
       a_plus: 0.1,
       a_minus: 0.1,
       tau_plus: 20.0,
       tau_minus: 20.0,
   }
   ```

7. **AOL 可视化**:
   ```rust
   #[cfg(feature = "viz")]
   pub fn visualize_spike_raster(&self, data: &StageIVData) -> Vec<u8> {
       // 生成脉冲光栅图
   }
   ```

8. **批量处理**:
   ```rust
   pub fn encode_batch(&self, batch: &[StageIVData]) -> Vec<CrvResult<Vec<f32>>> {
       // 并行 SNN 仿真
   }
   ```

9. **情感本体集成**:
   ```rust
   // 使用预定义情感本体而非自由文本
   pub enum Emotion {
       Awe, Unease, Curiosity, Joy, Sadness, // ...
   }
   ```

10. **不确定性量化**:
    ```rust
    pub fn encode_with_uncertainty(&self, data: &StageIVData, n_samples: usize) -> (Vec<f32>, Vec<f32>) {
        // 多次运行 SNN，返回均值和方差
    }
    ```
