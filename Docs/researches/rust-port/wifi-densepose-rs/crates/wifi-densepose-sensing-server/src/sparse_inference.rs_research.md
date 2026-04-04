# sparse_inference.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`sparse_inference.rs` 实现 WiFi-DensePose 的**稀疏推理和权重量化系统**，对应 ADR-023 Phase 6。该模块专注于边缘部署优化，通过激活分析、稀疏计算和量化技术实现高效推理。

### 1.2 核心职责
- **神经元分析**: 跟踪每个神经元的激活频率，识别"热"（高频激活）和"冷"（低频激活）神经元
- **稀疏线性层**: 仅计算热神经元输出，跳过冷神经元以节省计算
- **权重量化**: 支持 INT8（对称/非对称）、FP16 和 INT4 量化模式
- **稀疏模型管理**: 整合分析、稀疏化和量化功能的全模型推理引擎
- **性能基准测试**: 提供延迟、吞吐量和精度损失的测量工具

### 1.3 架构上下文
```
┌─────────────────────────────────────────────────────────────┐
│                 Sparse Inference Architecture                │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌──────────────┐     ┌──────────────┐     ┌─────────────┐ │
│   │   Neuron     │────►│   Sparse     │────►│  Quantized  │ │
│   │   Profiler   │     │   Linear     │     │   Weights   │ │
│   │              │     │   Layer      │     │             │ │
│   │ 激活频率分析  │     │ 热神经元计算  │     │ INT8/FP16   │ │
│   └──────────────┘     └──────────────┘     └─────────────┘ │
│          │                    │                    │        │
│          └────────────────────┼────────────────────┘        │
│                               ▼                             │
│                    ┌──────────────────┐                     │
│                    │    SparseModel   │                     │
│                    │  (完整推理引擎)   │                     │
│                    └────────┬─────────┘                     │
│                             │                               │
│                    ┌────────▼─────────┐                     │
│                    │ BenchmarkRunner  │                     │
│                    │  (性能评估)       │                     │
│                    └──────────────────┘                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 神经元分析 (NeuronProfiler)
**目的**: 通过运行时分析识别哪些神经元对推理结果贡献最大。

**关键指标**:
- **激活频率**: 神经元在多少比例的样本中激活（输出 > 0）
- **稀疏度**: 激活频率 < 0.1 的神经元比例
- **Top-K 热神经元**: 激活频率最高的 K 个神经元

**应用场景**:
- 模型部署前的离线分析
- 运行时动态调整热/冷分区

### 2.2 稀疏线性层 (SparseLinear)
**目的**: 利用神经元分析结果，仅计算热神经元输出，减少计算量。

**计算策略**:
- **稀疏前向**: 仅计算 `hot_neurons` 列表中的行，冷神经元输出设为 0
- **密集前向**: 计算所有行（用于对比和验证）

**节省计算**:
- FLOPs 节省: `(n_outputs - n_hot) × n_inputs`
- 内存节省: 取决于量化模式

### 2.3 权重量化 (Quantizer)
**目的**: 减少模型内存占用和推理延迟，支持边缘设备部署。

**支持的量化模式**:
| 模式 | 位宽 | 描述 | 适用场景 |
|------|------|------|----------|
| `F32` | 32-bit | 全精度浮点 | 训练/高精度需求 |
| `F16` | 16-bit | 半精度浮点 | GPU/现代 CPU |
| `Int8Symmetric` | 8-bit | 对称 INT8，零点为 0 | 权重分布对称 |
| `Int8Asymmetric` | 8-bit | 非对称 INT8，可偏移 | 权重分布偏移 |
| `Int4` | 4-bit | 4-bit 量化（预留） | 极端压缩 |

### 2.4 稀疏模型 (SparseModel)
**目的**: 提供端到端的稀疏推理引擎，整合分析、稀疏化和量化功能。

**工作流程**:
1. **分析阶段**: 使用样本输入分析神经元激活频率
2. **稀疏化阶段**: 基于阈值将层转换为稀疏模式
3. **量化阶段**: 将权重转换为低精度表示
4. **推理阶段**: 执行稀疏量化推理

---

## 3. 具体技术实现

### 3.1 神经元分析实现

```rust
pub struct NeuronProfiler {
    activation_counts: Vec<u64>,  // 每个神经元的激活计数
    samples: usize,               // 样本数
    n_neurons: usize,
}

impl NeuronProfiler {
    /// 记录单个神经元的激活状态
    pub fn record_activation(&mut self, neuron_idx: usize, activation: f32) {
        if neuron_idx < self.n_neurons && activation > 0.0 {
            self.activation_counts[neuron_idx] += 1;
        }
    }
    
    /// 计算激活频率
    pub fn activation_frequency(&self, neuron_idx: usize) -> f32 {
        if neuron_idx >= self.n_neurons || self.samples == 0 { return 0.0; }
        self.activation_counts[neuron_idx] as f32 / self.samples as f32
    }
    
    /// 热/冷分区
    pub fn partition_hot_cold(&self, hot_threshold: f32) -> (Vec<usize>, Vec<usize>) {
        let mut hot = Vec::new();
        let mut cold = Vec::new();
        for i in 0..self.n_neurons {
            if self.activation_frequency(i) >= hot_threshold { hot.push(i); }
            else { cold.push(i); }
        }
        (hot, cold)
    }
}
```

### 3.2 稀疏线性层实现

```rust
pub struct SparseLinear {
    weights: Vec<Vec<f32>>,   // 完整权重矩阵
    bias: Vec<f32>,
    hot_neurons: Vec<usize>,  // 热神经元索引列表
    n_outputs: usize,
    n_inputs: usize,
}

impl SparseLinear {
    /// 稀疏前向: 仅计算热神经元
    pub fn forward(&self, input: &[f32]) -> Vec<f32> {
        let mut out = vec![0.0f32; self.n_outputs];
        for &r in &self.hot_neurons {
            if r < self.n_outputs { 
                out[r] = dot_bias(&self.weights[r], input, self.bias[r]); 
            }
        }
        out
    }
    
    /// 密集前向: 计算所有神经元
    pub fn forward_full(&self, input: &[f32]) -> Vec<f32> {
        (0..self.n_outputs)
            .map(|r| dot_bias(&self.weights[r], input, self.bias[r]))
            .collect()
    }
}

/// 带偏置的点积
fn dot_bias(row: &[f32], input: &[f32], bias: f32) -> f32 {
    let len = row.len().min(input.len());
    let mut s = bias;
    for i in 0..len { s += row[i] * input[i]; }
    s
}
```

### 3.3 INT8 对称量化

```rust
/// 对称 INT8: 零点映射到 0，scale = max(|w|) / 127
pub fn quantize_symmetric(weights: &[f32]) -> QuantizedWeights {
    if weights.is_empty() { /* 返回空 */ }
    
    let max_abs = weights.iter().map(|w| w.abs()).fold(0.0f32, f32::max);
    let scale = if max_abs < f32::EPSILON { 1.0 } else { max_abs / 127.0 };
    
    let data = weights.iter()
        .map(|&w| (w / scale).round().clamp(-127.0, 127.0) as i8)
        .collect();
    
    QuantizedWeights { data, scale, zero_point: 0, mode: QuantMode::Int8Symmetric }
}
```

**量化过程**:
1. 找到权重的最大绝对值 `max_abs`
2. 计算缩放因子 `scale = max_abs / 127`
3. 量化: `q = round(w / scale)`，限制在 [-127, 127]
4. 反量化: `w ≈ q * scale`

### 3.4 INT8 非对称量化

```rust
/// 非对称 INT8: 映射 [min,max] 到 [0,255]
pub fn quantize_asymmetric(weights: &[f32]) -> QuantizedWeights {
    if weights.is_empty() { /* 返回空 */ }
    
    let w_min = weights.iter().cloned().fold(f32::INFINITY, f32::min);
    let w_max = weights.iter().cloned().fold(f32::NEG_INFINITY, f32::max);
    let range = w_max - w_min;
    let scale = if range < f32::EPSILON { 1.0 } else { range / 255.0 };
    let zp = if range < f32::EPSILON { 0u8 } 
             else { (-w_min / scale).round().clamp(0.0, 255.0) as u8 };
    
    let data = weights.iter()
        .map(|&w| ((w - w_min) / scale).round().clamp(0.0, 255.0) as u8 as i8)
        .collect();
    
    QuantizedWeights { data, scale, zero_point: zp as i8, mode: QuantMode::Int8Asymmetric }
}
```

**量化过程**:
1. 找到权重的最小值和最大值
2. 计算缩放因子 `scale = (max - min) / 255`
3. 计算零点 `zero_point = round(-min / scale)`
4. 量化: `q = round((w - min) / scale)`，限制在 [0, 255]
5. 反量化: `w ≈ (q - zp) * scale`

### 3.5 FP16 位操作实现

```rust
/// f32 转 IEEE 754 half-precision (u16)
fn f32_to_f16(val: f32) -> u16 {
    let bits = val.to_bits();
    let sign = (bits >> 31) & 1;
    let exp = ((bits >> 23) & 0xFF) as i32;
    let man = bits & 0x007F_FFFF;
    
    // 处理特殊值
    if exp == 0xFF {  // Inf 或 NaN
        let hm = if man != 0 { 0x0200 } else { 0 };
        return ((sign << 15) | 0x7C00 | hm) as u16;
    }
    if exp == 0 { return (sign << 15) as u16; }  // 零/次正规数
    
    // 指数转换: f32 偏置 127, f16 偏置 15
    let ne = exp - 127 + 15;
    if ne >= 31 { return ((sign << 15) | 0x7C00) as u16; }  // 溢出 -> Inf
    if ne <= 0 {
        if ne < -10 { return (sign << 15) as u16; }
        // 次正规数处理
        let full = man | 0x0080_0000;
        return ((sign << 15) | (full >> (13 + 1 - ne))) as u16;
    }
    
    // 正规数: 符号 + 指数 + 尾数（截断）
    ((sign << 15) | ((ne as u32) << 10) | (man >> 13)) as u16
}
```

### 3.6 稀疏模型推理流程

```rust
pub struct SparseModel {
    layers: Vec<ModelLayer>,
    config: SparseConfig,
    profiled: bool,
}

impl SparseModel {
    /// 分析阶段: 收集激活统计
    pub fn profile(&mut self, inputs: &[Vec<f32>]) {
        let n = inputs.len().min(self.config.profile_frames);
        for sample in inputs.iter().take(n) {
            let mut act = sample.clone();
            for layer in &mut self.layers {
                let out = layer.forward_dense(&act);
                for (i, &v) in out.iter().enumerate() { 
                    layer.profiler.record_activation(i, v); 
                }
                layer.profiler.end_sample();
                act = out.iter().map(|&v| v.max(0.0)).collect();  // ReLU
            }
        }
        self.profiled = true;
    }
    
    /// 稀疏化阶段: 转换为稀疏层
    pub fn apply_sparsity(&mut self) {
        if !self.profiled { return; }
        let th = self.config.hot_threshold;
        for layer in &mut self.layers {
            let (hot, _) = layer.profiler.partition_hot_cold(th);
            layer.sparse = Some(SparseLinear::new(
                layer.weights.clone(), layer.bias.clone(), hot
            ));
            layer.is_sparse = true;
        }
    }
    
    /// 量化阶段: 应用 INT8 量化
    pub fn apply_quantization(&mut self) {
        for layer in &mut self.layers {
            let qrows: Vec<QuantizedWeights> = layer.weights.iter()
                .map(|row| match self.config.quant_mode {
                    QuantMode::Int8Symmetric => Quantizer::quantize_symmetric(row),
                    QuantMode::Int8Asymmetric => Quantizer::quantize_asymmetric(row),
                    _ => Quantizer::quantize_symmetric(row),
                }).collect();
            layer.quantized = Some(qrows);
            layer.use_quantized = true;
        }
    }
    
    /// 推理阶段: 稀疏量化前向传播
    pub fn forward(&self, input: &[f32]) -> Vec<f32> {
        let mut act = input.to_vec();
        for layer in &self.layers {
            act = layer.forward(&act).iter().map(|&v| v.max(0.0)).collect();  // ReLU
        }
        act
    }
}
```

### 3.7 量化前向传播

```rust
impl ModelLayer {
    fn forward_quantized(&self, input: &[f32], qrows: &[QuantizedWeights]) -> Vec<f32> {
        let n_out = qrows.len().min(self.bias.len());
        let mut out = vec![0.0f32; n_out];
        
        for r in 0..n_out {
            let qw = &qrows[r];
            let len = qw.data.len().min(input.len());
            let mut s = self.bias[r];
            
            for i in 0..len {
                // 反量化: val = (q - zero_point) * scale
                let w = (qw.data[i] as f32 - qw.zero_point as f32) * qw.scale;
                s += w * input[i];
            }
            out[r] = s;
        }
        out
    }
}
```

### 3.8 性能基准测试

```rust
pub struct BenchmarkRunner;

impl BenchmarkRunner {
    /// 基准测试: 测量推理延迟和吞吐量
    pub fn benchmark_inference(model: &SparseModel, input: &[f32], n: usize) -> BenchmarkResult {
        let mut lat = Vec::with_capacity(n);
        for _ in 0..n {
            let t = Instant::now();
            let _ = model.forward(input);
            lat.push(t.elapsed().as_micros() as f64);
        }
        
        lat.sort_by(|a, b| a.partial_cmp(b).unwrap_or(std::cmp::Ordering::Equal));
        let sum: f64 = lat.iter().sum();
        let mean = sum / lat.len().max(1) as f64;
        let total_s = sum / 1e6;
        
        BenchmarkResult {
            mean_latency_us: mean,
            p50_us: pctl(&lat, 50),
            p99_us: pctl(&lat, 99),
            throughput_fps: if total_s > 0.0 { n as f64 / total_s } else { f64::INFINITY },
            memory_bytes: model.stats().est_memory_bytes,
        }
    }
    
    /// 对比密集 vs 稀疏推理
    pub fn compare_dense_vs_sparse(
        dw: &[Vec<Vec<f32>>], db: &[Vec<f32>], 
        sparse: &SparseModel, input: &[f32], n: usize
    ) -> ComparisonResult {
        // 密集推理计时
        let mut dl = Vec::with_capacity(n);
        for _ in 0..n {
            let t = Instant::now();
            // ... 密集前向传播
            dl.push(t.elapsed().as_micros() as f64);
        }
        
        // 稀疏推理计时
        let mut sl = Vec::with_capacity(n);
        for _ in 0..n {
            let t = Instant::now();
            let s_out = sparse.forward(input);
            sl.push(t.elapsed().as_micros() as f64);
        }
        
        ComparisonResult {
            dense_latency_us: dm,
            sparse_latency_us: sm,
            speedup: if sm > 0.0 { dm / sm } else { 1.0 },
            accuracy_loss: loss,
        }
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图
```
sparse_inference.rs
├── 依赖:
│   └── std::time::Instant (基准测试)
├── 被依赖:
│   ├── rvf_pipeline.rs (ProgressiveLoader 加载热神经元)
│   │   └── LayerBData::hot_neuron_ids
│   ├── 潜在: 推理服务 (实时推理调用)
│   └── 潜在: 模型优化工具 (离线分析)
└── 测试:
    └── 内联单元测试 (#[cfg(test)])
```

### 4.2 关键数据结构定义

**NeuronProfiler** (行 11-16):
```rust
pub struct NeuronProfiler {
    activation_counts: Vec<u64>,  // 激活计数器
    samples: usize,               // 样本计数
    n_neurons: usize,
}
```

**SparseLinear** (行 73-79):
```rust
pub struct SparseLinear {
    weights: Vec<Vec<f32>>,   // 权重矩阵
    bias: Vec<f32>,
    hot_neurons: Vec<usize>,  // 热神经元索引
    n_outputs: usize,
    n_inputs: usize,
}
```

**QuantMode** (行 126):
```rust
pub enum QuantMode { 
    F32, 
    F16, 
    Int8Symmetric, 
    Int8Asymmetric, 
    Int4 
}
```

**QuantizedWeights** (行 137-143):
```rust
pub struct QuantizedWeights {
    pub data: Vec<i8>,      // 量化后的权重
    pub scale: f32,         // 缩放因子
    pub zero_point: i8,     // 零点偏移
    pub mode: QuantMode,
}
```

**SparseConfig** (行 245-253):
```rust
pub struct SparseConfig {
    pub hot_threshold: f32,      // 热神经元阈值 (默认 0.5)
    pub quant_mode: QuantMode,   // 量化模式
    pub profile_frames: usize,   // 分析帧数 (默认 100)
}
```

**ModelStats** (行 309-317):
```rust
pub struct ModelStats {
    pub total_params: usize,
    pub hot_params: usize,
    pub cold_params: usize,
    pub sparsity: f32,           // 稀疏度比例
    pub quant_mode: QuantMode,
    pub est_memory_bytes: usize,
    pub est_flops: usize,
}
```

**SparseModel** (行 320-324):
```rust
pub struct SparseModel {
    layers: Vec<ModelLayer>,
    config: SparseConfig,
    profiled: bool,
}
```

### 4.3 配置默认值

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `hot_threshold` | 0.5 | 激活频率 ≥50% 视为热神经元 |
| `quant_mode` | `Int8Symmetric` | 默认对称 INT8 量化 |
| `profile_frames` | 100 | 分析 100 帧确定热/冷分区 |

### 4.4 测试覆盖

文件包含 25 个单元测试，覆盖：
- NeuronProfiler 初始状态和激活记录
- 热/冷分区正确性
- 稀疏度比例计算
- SparseLinear 稀疏/密集输出一致性
- 冷神经元跳过验证
- FLOPs 节省计算
- INT8 对称/非对称量化范围
- 零点映射正确性
- 反量化往返误差
- FP16 往返精度
- FP16 特殊值处理（Inf, NaN, 0）
- SparseModel 层添加和前向传播
- 分析和稀疏化集成
- 统计报告正确性
- 基准测试输出有效性
- 密集 vs 稀疏速度比测量
- 量化集成（启用量化后前向传播）
- 多层量化精度（<5% 误差）

---

## 5. 依赖与外部交互

### 5.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `Instant` | `std::time` | 基准测试计时 |

### 5.2 外部 crate 依赖
当前文件为**纯 Rust 实现**，无外部依赖。

### 5.3 与 RVF Pipeline 的交互
热神经元信息通过 `rvf_pipeline.rs` 的 `ProgressiveLoader` 加载：

**代码路径**:
```rust
// rvf_pipeline.rs: load_layer_b
let hot_neuron_ids: Vec<usize> = self.reader.find_segment(SEG_INDEX)
    .and_then(|data| HnswIndex::from_bytes(data).ok())
    .map(|idx| idx.layers.first().map(|l| l.nodes.iter().map(|n| n.id).collect()).unwrap_or_default())
    .unwrap_or_default();
```

**使用方式**:
```rust
// sparse_inference.rs: SparseLinear::set_hot_neurons
sparse_linear.set_hot_neurons(layer_b_data.hot_neuron_ids);
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 简化的 ReLU 假设
**问题**: `profile` 和 `forward` 硬编码 ReLU 激活。
```rust
// 行 342, 379
act = out.iter().map(|&v| v.max(0.0)).collect();  // ReLU
```
**影响**: 不支持其他激活函数（Sigmoid, Tanh, GELU 等）。
**建议**: 添加激活函数枚举配置。

#### 风险 2: INT4 未实现
**问题**: `QuantMode::Int4` 定义但无实现。
**影响**: 选择 INT4 时回退到 INT8 对称量化。
**建议**: 实现 INT4 打包/解包逻辑。

#### 风险 3: 量化粒度粗糙
**问题**: 当前按行量化，未考虑层间或通道间差异。
**影响**: 某些层可能因范围差异大而产生较大量化误差。
**建议**: 实现逐通道或逐层独立量化参数。

#### 风险 4: 无动态稀疏调整
**问题**: 热/冷分区在分析后固定，不支持运行时调整。
**影响**: 输入分布变化时稀疏策略可能次优。
**建议**: 添加运行时稀疏度监控和动态调整。

### 6.2 边界情况

#### 边界 1: 空权重
- **处理**: 量化返回空数据，scale=1.0, zero_point=0
- **代码**: `quantize_symmetric`/`quantize_asymmetric` 首行检查

#### 边界 2: 全零权重
- **处理**: scale 设为 1.0 避免除零
- **代码**: `if max_abs < f32::EPSILON { 1.0 }`

#### 边界 3: 单一样本分析
- **处理**: 正常记录，激活频率为 0 或 1
- **影响**: 阈值 0.5 会将激活的神经元视为热神经元

#### 边界 4: 空热神经元列表
- **处理**: SparseLinear 输出全零
- **影响**: 推理结果无效，但无 panic

### 6.3 改进建议

#### 建议 1: 支持多种激活函数
```rust
pub enum Activation {
    ReLU,
    Sigmoid,
    Tanh,
    GELU,
    LeakyReLU(f32),
}

impl ModelLayer {
    fn apply_activation(&self, x: f32) -> f32 {
        match self.activation {
            Activation::ReLU => x.max(0.0),
            Activation::Sigmoid => 1.0 / (1.0 + (-x).exp()),
            // ...
        }
    }
}
```

#### 建议 2: 实现 INT4 量化
```rust
pub fn quantize_int4(weights: &[f32]) -> Vec<u8> {
    // 每字节打包两个 4-bit 权重
    let mut packed = Vec::with_capacity((weights.len() + 1) / 2);
    for chunk in weights.chunks(2) {
        let q0 = quantize_to_nibble(chunk[0]);
        let q1 = if chunk.len() > 1 { quantize_to_nibble(chunk[1]) } else { 0 };
        packed.push((q0 << 4) | q1);
    }
    packed
}
```

#### 建议 3: 逐通道量化
```rust
pub struct ChannelQuantizedWeights {
    pub data: Vec<i8>,
    pub scales: Vec<f32>,    // 每通道一个 scale
    pub zero_points: Vec<i8>, // 每通道一个 zero_point
}
```

#### 建议 4: 动态稀疏调整
```rust
pub struct AdaptiveSparseModel {
    base: SparseModel,
    runtime_profiler: NeuronProfiler,
    adaptation_threshold: f32,
}

impl AdaptiveSparseModel {
    pub fn forward_with_adaptation(&mut self, input: &[f32]) -> Vec<f32> {
        // 运行时收集统计
        // 当分布漂移时触发重新分析
    }
}
```

#### 建议 5: 向量化计算
```rust
#[cfg(target_arch = "x86_64")]
use std::arch::x86_64::*;

fn dot_bias_simd(row: &[f32], input: &[f32], bias: f32) -> f32 {
    // 使用 AVX2/SSE 加速点积计算
}
```

#### 建议 6: 量化感知训练支持
```rust
pub struct QATConfig {
    pub quant_mode: QuantMode,
    pub observer: ObserverType,  // MinMax, MovingAverage, Histogram
    pub fake_quantize: bool,     // 训练时模拟量化
}
```

### 6.4 性能考虑

| 操作 | 当前复杂度 | 优化潜力 |
|------|-----------|----------|
| 稀疏前向 | O(hot × in) | SIMD, 多线程 |
| 量化 | O(params) | 向量化 clamp/round |
| 分析 | O(samples × layers × neurons) | 采样减少 |
| 反量化 | O(params) | 延迟反量化（on-the-fly）|

**内存优化**:
- INT8 量化可将权重内存减少 4×
- FP16 量化可减少 2×
- 稀疏存储可进一步减少冷神经元权重存储

---

## 7. 附录：代码统计

| 指标 | 数值 |
|------|------|
| 总行数 | ~753 行 |
| 代码行 | ~520 行 |
| 注释行 | ~40 行 |
| 测试行 | ~193 行 |
| 公共结构体 | 10 个 |
| 公共函数 | 30+ 个 |
| 单元测试 | 25 个 |
