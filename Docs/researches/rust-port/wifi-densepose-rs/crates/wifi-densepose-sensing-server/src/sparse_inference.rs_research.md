# sparse_inference.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/sparse_inference.rs`
- **大小**: 29,373 bytes
- **所属模块**: wifi-densepose-sensing-server
- **关联 ADR**: ADR-023 Phase 6

---

## 一、场景与职责

### 1.1 模块定位
`sparse_inference.rs` 是 WiFi-DensePose 感知服务器的 **稀疏推理与量化推理引擎**，专为边缘设备部署设计。该模块实现了激活分析、稀疏矩阵运算、多精度量化（INT8/FP16/FP32）的完整推理 pipeline。

### 1.2 核心职责
1. **神经元分析**: 通过激活频率分析识别热/冷神经元
2. **稀疏计算**: 仅计算热神经元，跳过冷神经元以节省 FLOPs
3. **权重量化**: 支持 INT8 对称/非对称、FP16、FP32 多种精度
4. **性能基准**: 提供推理延迟、吞吐量、内存占用的测量工具

### 1.3 应用场景
- **边缘设备部署**: 资源受限环境下的高效推理
- **实时推理**: 低延迟要求的应用场景
- **功耗优化**: 通过稀疏性和量化降低计算量和内存带宽

---

## 二、功能点目的

### 2.1 神经元分析器 (NeuronProfiler)
**目的**: 分析模型各神经元的激活频率，为稀疏化提供数据支持。

**核心指标**:
- **激活频率**: 神经元在样本中激活 (>0) 的比例
- **稀疏率**: 激活频率 < 0.1 的神经元占比
- **热/冷分区**: 基于阈值将神经元分为热区（高频激活）和冷区（低频激活）

### 2.2 稀疏线性层 (SparseLinear)
**目的**: 仅计算热神经元对应的输出行，跳过冷神经元以节省计算。

**计算优化**:
- 标准密集计算: `O(n_outputs * n_inputs)`
- 稀疏计算: `O(n_hot * n_inputs)`，其中 `n_hot << n_outputs`

### 2.3 量化器 (Quantizer)
**目的**: 将 FP32 权重量化为低精度表示，减少内存占用和计算复杂度。

**支持模式**:
| 模式 | 存储 | 典型压缩比 | 适用场景 |
|------|------|-----------|---------|
| F32 | 4 bytes | 1x | 高精度要求 |
| F16 | 2 bytes | 2x | 平衡精度/性能 |
| Int8Symmetric | 1 byte | 4x | 对称权重分布 |
| Int8Asymmetric | 1 byte | 4x | 非对称权重分布 |
| Int4 | 0.5 byte | 8x | 极致压缩 |

### 2.4 稀疏模型 (SparseModel)
**目的**: 整合分析、稀疏化、量化的完整推理引擎。

**工作流程**:
1. **Profiling**: 收集激活统计
2. **Sparsity**: 应用热/冷分区
3. **Quantization**: 权重量化
4. **Inference**: 稀疏量化推理

---

## 三、具体技术实现

### 3.1 神经元分析器实现

**结构定义**:
```rust
pub struct NeuronProfiler {
    activation_counts: Vec<u64>,  // 各神经元激活计数
    samples: usize,               // 样本数
    n_neurons: usize,             // 神经元总数
}
```

**激活记录**:
```rust
pub fn record_activation(&mut self, neuron_idx: usize, activation: f32) {
    if neuron_idx < self.n_neurons && activation > 0.0 {
        self.activation_counts[neuron_idx] += 1;
    }
}
```

**热/冷分区**:
```rust
pub fn partition_hot_cold(&self, hot_threshold: f32) -> (Vec<usize>, Vec<usize>) {
    let mut hot = Vec::new();
    let mut cold = Vec::new();
    
    for i in 0..self.n_neurons {
        if self.activation_frequency(i) >= hot_threshold {
            hot.push(i);
        } else {
            cold.push(i);
        }
    }
    (hot, cold)
}
```

**Top-K 神经元选择**:
```rust
pub fn top_k_neurons(&self, k: usize) -> Vec<usize> {
    let mut idx: Vec<usize> = (0..self.n_neurons).collect();
    
    // 按激活频率降序排序
    idx.sort_by(|&a, &b| {
        self.activation_frequency(b)
            .partial_cmp(&self.activation_frequency(a))
            .unwrap_or(std::cmp::Ordering::Equal)
    });
    
    idx.truncate(k);
    idx
}
```

### 3.2 稀疏线性层实现

**结构定义**:
```rust
pub struct SparseLinear {
    weights: Vec<Vec<f32>>,  // 完整权重矩阵
    bias: Vec<f32>,
    hot_neurons: Vec<usize>, // 热神经元索引
    n_outputs: usize,
    n_inputs: usize,
}
```

**稀疏前向传播**:
```rust
pub fn forward(&self, input: &[f32]) -> Vec<f32> {
    let mut out = vec![0.0f32; self.n_outputs];
    
    // 仅计算热神经元对应的行
    for &r in &self.hot_neurons {
        if r < self.n_outputs {
            out[r] = dot_bias(&self.weights[r], input, self.bias[r]);
        }
    }
    
    out
}
```

**密集前向传播** (对比/回退):
```rust
pub fn forward_full(&self, input: &[f32]) -> Vec<f32> {
    (0..self.n_outputs)
        .map(|r| dot_bias(&self.weights[r], input, self.bias[r]))
        .collect()
}
```

**FLOPs 节省计算**:
```rust
pub fn n_flops_saved(&self) -> usize {
    // 跳过的行数 × 每行乘法次数
    self.n_outputs.saturating_sub(self.hot_neurons.len()) * self.n_inputs
}
```

### 3.3 量化实现

#### 对称 INT8 量化
```rust
pub fn quantize_symmetric(weights: &[f32]) -> QuantizedWeights {
    if weights.is_empty() { /* 返回空 */ }
    
    // 找到最大绝对值
    let max_abs = weights.iter().map(|w| w.abs()).fold(0.0f32, f32::max);
    
    // scale = max_abs / 127
    let scale = if max_abs < f32::EPSILON { 1.0 } else { max_abs / 127.0 };
    
    // 量化: q = round(w / scale)，限制在 [-127, 127]
    let data = weights.iter()
        .map(|&w| (w / scale).round().clamp(-127.0, 127.0) as i8)
        .collect();
    
    QuantizedWeights { data, scale, zero_point: 0, mode: QuantMode::Int8Symmetric }
}
```

#### 非对称 INT8 量化
```rust
pub fn quantize_asymmetric(weights: &[f32]) -> QuantizedWeights {
    if weights.is_empty() { /* 返回空 */ }
    
    // 找到最小最大值
    let w_min = weights.iter().cloned().fold(f32::INFINITY, f32::min);
    let w_max = weights.iter().cloned().fold(f32::NEG_INFINITY, f32::max);
    let range = w_max - w_min;
    
    // scale = range / 255, zero_point = round(-w_min / scale)
    let scale = if range < f32::EPSILON { 1.0 } else { range / 255.0 };
    let zp = if range < f32::EPSILON { 0u8 } else { (-w_min / scale).round().clamp(0.0, 255.0) as u8 };
    
    // 量化: q = round((w - w_min) / scale)，限制在 [0, 255]
    let data = weights.iter()
        .map(|&w| ((w - w_min) / scale).round().clamp(0.0, 255.0) as u8 as i8)
        .collect();
    
    QuantizedWeights { data, scale, zero_point: zp as i8, mode: QuantMode::Int8Asymmetric }
}
```

#### 反量化
```rust
pub fn dequantize(qw: &QuantizedWeights) -> Vec<f32> {
    match qw.mode {
        QuantMode::Int8Symmetric => {
            qw.data.iter().map(|&q| q as f32 * qw.scale).collect()
        }
        QuantMode::Int8Asymmetric => {
            let zp = qw.zero_point as u8;
            qw.data.iter().map(|&q| (q as u8 as f32 - zp as f32) * qw.scale).collect()
        }
        _ => qw.data.iter().map(|&q| q as f32 * qw.scale).collect()
    }
}
```

#### FP16 量化 (位操作实现)
```rust
fn f32_to_f16(val: f32) -> u16 {
    let bits = val.to_bits();
    let sign = (bits >> 31) & 1;
    let exp = ((bits >> 23) & 0xFF) as i32;
    let man = bits & 0x007F_FFFF;
    
    // 处理特殊值
    if exp == 0xFF { // Inf/NaN
        let hm = if man != 0 { 0x0200 } else { 0 };
        return ((sign << 15) | 0x7C00 | hm) as u16;
    }
    if exp == 0 { return (sign << 15) as u16; } // 零/次正规 -> 零
    
    // 指数转换: f32_exp - 127 + 15 = f16_exp
    let ne = exp - 127 + 15;
    
    if ne >= 31 { return ((sign << 15) | 0x7C00) as u16; } // 溢出 -> Inf
    if ne <= 0 {
        if ne < -10 { return (sign << 15) as u16; }
        // 次正规数处理
        let full = man | 0x0080_0000;
        return ((sign << 15) | (full >> (13 + 1 - ne))) as u16;
    }
    
    // 正规数: 符号 + 指数 + 尾数(截断)
    ((sign << 15) | ((ne as u32) << 10) | (man >> 13)) as u16
}
```

### 3.4 稀疏模型实现

**配置结构**:
```rust
pub struct SparseConfig {
    pub hot_threshold: f32,      // 热神经元阈值 (默认 0.5)
    pub quant_mode: QuantMode,   // 量化模式 (默认 Int8Symmetric)
    pub profile_frames: usize,   // 分析帧数 (默认 100)
}
```

**模型层实现**:
```rust
struct ModelLayer {
    name: String,
    weights: Vec<Vec<f32>>,           // 原始权重
    bias: Vec<f32>,
    sparse: Option<SparseLinear>,     // 稀疏层 (可选)
    profiler: NeuronProfiler,         // 激活分析器
    is_sparse: bool,                  // 是否启用稀疏
    quantized: Option<Vec<QuantizedWeights>>, // 量化权重
    use_quantized: bool,              // 是否使用量化
}
```

**分析流程**:
```rust
pub fn profile(&mut self, inputs: &[Vec<f32>]) {
    let n = inputs.len().min(self.config.profile_frames);
    
    for sample in inputs.iter().take(n) {
        let mut act = sample.clone();
        
        for layer in &mut self.layers {
            // 密集前向获取激活
            let out = layer.forward_dense(&act);
            
            // 记录激活
            for (i, &v) in out.iter().enumerate() {
                layer.profiler.record_activation(i, v);
            }
            layer.profiler.end_sample();
            
            // ReLU 激活
            act = out.iter().map(|&v| v.max(0.0)).collect();
        }
    }
    
    self.profiled = true;
}
```

**应用稀疏化**:
```rust
pub fn apply_sparsity(&mut self) {
    if !self.profiled { return; }
    
    let th = self.config.hot_threshold;
    
    for layer in &mut self.layers {
        let (hot, _) = layer.profiler.partition_hot_cold(th);
        layer.sparse = Some(SparseLinear::new(
            layer.weights.clone(),
            layer.bias.clone(),
            hot
        ));
        layer.is_sparse = true;
    }
}
```

**应用量化**:
```rust
pub fn apply_quantization(&mut self) {
    for layer in &mut self.layers {
        let qrows: Vec<QuantizedWeights> = layer.weights.iter()
            .map(|row| match self.config.quant_mode {
                QuantMode::Int8Symmetric => Quantizer::quantize_symmetric(row),
                QuantMode::Int8Asymmetric => Quantizer::quantize_asymmetric(row),
                _ => Quantizer::quantize_symmetric(row),
            })
            .collect();
        
        layer.quantized = Some(qrows);
        layer.use_quantized = true;
    }
}
```

**量化前向传播**:
```rust
fn forward_quantized(&self, input: &[f32], qrows: &[QuantizedWeights]) -> Vec<f32> {
    let n_out = qrows.len().min(self.bias.len());
    let mut out = vec![0.0f32; n_out];
    
    for r in 0..n_out {
        let qw = &qrows[r];
        let len = qw.data.len().min(input.len());
        let mut s = self.bias[r];
        
        // 反量化并计算: w = (q - zp) * scale
        for i in 0..len {
            let w = (qw.data[i] as f32 - qw.zero_point as f32) * qw.scale;
            s += w * input[i];
        }
        
        out[r] = s;
    }
    
    out
}
```

### 3.5 基准测试实现

**推理基准**:
```rust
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
```

**密集 vs 稀疏对比**:
```rust
pub fn compare_dense_vs_sparse(
    dw: &[Vec<Vec<f32>>],  // 密集权重
    db: &[Vec<f32>],       // 密集偏置
    sparse: &SparseModel,  // 稀疏模型
    input: &[f32],
    n: usize,
) -> ComparisonResult {
    // 密集推理计时
    let mut dl = Vec::with_capacity(n);
    for _ in 0..n {
        let t = Instant::now();
        let mut a = input.to_vec();
        for (w, b) in dw.iter().zip(db.iter()) {
            a = w.iter().enumerate()
                .map(|(r, row)| dot_bias(row, &a, b[r]))
                .collect::<Vec<_>>()
                .iter().map(|&v| v.max(0.0))
                .collect();
        }
        dl.push(t.elapsed().as_micros() as f64);
    }
    
    // 稀疏推理计时
    let mut sl = Vec::with_capacity(n);
    for _ in 0..n {
        let t = Instant::now();
        let _ = sparse.forward(input);
        sl.push(t.elapsed().as_micros() as f64);
    }
    
    // 计算加速比和精度损失
    let dm: f64 = dl.iter().sum::<f64>() / dl.len().max(1) as f64;
    let sm: f64 = sl.iter().sum::<f64>() / sl.len().max(1) as f64;
    
    ComparisonResult {
        dense_latency_us: dm,
        sparse_latency_us: sm,
        speedup: if sm > 0.0 { dm / sm } else { 1.0 },
        accuracy_loss,  // MSE between dense and sparse outputs
    }
}
```

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖关系
```
sparse_inference.rs
├── lib.rs (公开模块)
└── rvf_pipeline.rs (通过量化配置交互)
    └── QuantConfig, QuantMode
```

### 4.2 核心数据结构关系
```
SparseModel
├── SparseConfig
│   ├── hot_threshold: f32
│   ├── quant_mode: QuantMode
│   └── profile_frames: usize
├── layers: Vec<ModelLayer>
│   ├── weights: Vec<Vec<f32>>
│   ├── bias: Vec<f32>
│   ├── sparse: Option<SparseLinear>
│   │   └── hot_neurons: Vec<usize>
│   ├── profiler: NeuronProfiler
│   │   └── activation_counts: Vec<u64>
│   └── quantized: Option<Vec<QuantizedWeights>>
│       └── data: Vec<i8>, scale: f32, zero_point: i8
└── profiled: bool

Quantizer (工具结构)
├── quantize_symmetric()
├── quantize_asymmetric()
├── dequantize()
├── f16_quantize() / f16_dequantize()
└── quantization_error()

BenchmarkRunner (工具结构)
├── benchmark_inference()
└── compare_dense_vs_sparse()
```

### 4.3 量化模式枚举
```rust
pub enum QuantMode {
    F32,              // 32位浮点
    F16,              // 16位浮点
    Int8Symmetric,    // 对称 INT8
    Int8Asymmetric,   // 非对称 INT8
    Int4,             // 4位整数 (预留)
}
```

---

## 五、依赖与外部交互

### 5.1 外部依赖
| Crate | 用途 |
|-------|------|
| std::time::Instant | 基准测试计时 |
| (无其他外部依赖) | 纯 Rust 标准库实现 |

### 5.2 模块间交互
| 调用方 | 功能 |
|--------|------|
| rvf_pipeline.rs | 使用 QuantConfig 进行模型量化配置 |
| (未来) inference 服务 | 调用 SparseModel 进行实际推理 |

### 5.3 配置默认值
```rust
impl Default for SparseConfig {
    fn default() -> Self {
        Self {
            hot_threshold: 0.5,              // 50% 激活频率为热神经元
            quant_mode: QuantMode::Int8Symmetric, // 默认对称 INT8
            profile_frames: 100,             // 分析 100 帧
        }
    }
}

impl Default for QuantConfig {
    fn default() -> Self {
        Self {
            mode: QuantMode::Int8Symmetric,
            calibration_samples: 100,
        }
    }
}
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 量化精度损失
- **问题**: INT8 量化可能引入显著精度损失，特别是对于权重分布不均匀的情况
- **影响**: 模型精度下降
- **缓解**: 使用非对称量化或 FP16；校准样本数量充足

#### 风险 2: 稀疏性阈值敏感
- **问题**: `hot_threshold` 固定为 0.5 可能不适合所有模型
- **影响**: 过度稀疏导致精度损失，稀疏不足失去优化效果
- **建议**: 自适应阈值或基于验证集选择

#### 风险 3: 分析阶段开销
- **问题**: `profile()` 需要运行密集前向传播收集统计
- **影响**: 初始化延迟
- **缓解**: 预计算分析结果并存储

#### 风险 4: 内存占用
- **问题**: 同时存储原始权重和量化权重
- **影响**: 峰值内存翻倍
- **现状**: `apply_quantization()` 后原始权重仍保留

### 6.2 边界条件

| 边界场景 | 处理方式 |
|---------|---------|
| 空权重 | 返回空量化结果，scale=1.0, zp=0 |
| 全零权重 | max_abs=0，scale=1.0，所有量化值为 0 |
| 热神经元为空 | 稀疏层输出全零 |
| 输入维度不匹配 | `dot_bias` 取最小长度计算 |
| 未分析直接稀疏化 | 空操作，返回无稀疏 |
| 量化后反量化 | MSE 通常 < 0.01 |

### 6.3 改进建议

#### 建议 1: 动态稀疏阈值
```rust
pub fn auto_select_threshold(&self, validation_data: &[Vec<f32>]) -> f32 {
    // 尝试不同阈值，选择验证精度损失最小的
    let candidates = [0.3, 0.5, 0.7, 0.9];
    // ... 网格搜索
}
```

#### 建议 2: 逐层量化策略
```rust
pub struct LayerWiseQuantConfig {
    // 不同层使用不同精度
    // 例如：第一层 FP16，中间层 INT8，最后一层 FP32
    layer_modes: Vec<QuantMode>,
}
```

#### 建议 3: 权重复用优化
```rust
pub fn apply_quantization_inplace(&mut self) {
    // 量化后释放原始权重
    for layer in &mut self.layers {
        // ... 量化 ...
        layer.weights = vec![]; // 释放
        layer.weights.shrink_to_fit();
    }
}
```

#### 建议 4: SIMD 优化
```rust
// 当前：标量点积
fn dot_bias(row: &[f32], input: &[f32], bias: f32) -> f32 {
    let len = row.len().min(input.len());
    let mut s = bias;
    for i in 0..len { s += row[i] * input[i]; }
    s
}

// 建议：使用 SIMD (portable_simd 或 target-specific)
#[cfg(target_arch = "x86_64")]
use std::arch::x86_64::*;

fn dot_bias_simd(row: &[f32], input: &[f32], bias: f32) -> f32 {
    // AVX2 实现
}
```

#### 建议 5: 量化感知训练支持
```rust
pub struct QATConfig {
    pub quant_mode: QuantMode,
    pub observer_type: ObserverType,  // MinMax, MovingAverage, Histogram
    pub fake_quantize: bool,          // 训练时模拟量化
}

impl SparseModel {
    pub fn enable_qat(&mut self, config: &QATConfig) {
        // 启用量化感知训练模式
    }
}
```

#### 建议 6: 结构化稀疏
```rust
// 当前：非结构化稀疏（逐神经元）
// 建议：结构化稀疏（通道/块级别）
pub enum SparsityPattern {
    Unstructured,      // 当前实现
    ChannelWise,       // 整通道稀疏
    Block { size: usize }, // 块稀疏
}
```

### 6.4 测试覆盖分析

| 测试类型 | 覆盖度 | 说明 |
|---------|-------|------|
| NeuronProfiler 初始状态 | ✅ | 空状态验证 |
| 激活记录 | ✅ | 多样本记录 |
| 热/冷分区 | ✅ | 阈值分割 |
| 稀疏率计算 | ✅ | 冷神经元比例 |
| SparseLinear 密集匹配 | ✅ | 稀疏与密集结果一致 |
| SparseLinear 跳过冷区 | ✅ | 冷神经元输出为零 |
| FLOPs 节省 | ✅ | 计算量节省验证 |
| 对称量化范围 | ✅ | [-127, 127] |
| 非对称量化范围 | ✅ | [0, 255] |
| 反量化 round-trip | ✅ | MSE < 0.01 |
| INT8 误差边界 | ✅ | 正弦波数据测试 |
| FP16 round-trip | ✅ | 相对误差 < 0.001 |
| FP16 特殊值 | ✅ | 0, Inf, NaN |
| SparseModel 层添加 | ✅ | 多层前向 |
| Profile + Apply | ✅ | 分析与稀疏化 |
| 统计报告 | ✅ | 参数/内存/FLOPs |
| 基准测试 | ✅ | 延迟/吞吐量 |
| 密集 vs 稀疏对比 | ✅ | 加速比/精度损失 |
| 量化集成 | ✅ | 量化前后对比 |
| 量化精度 | ✅ | 多层模型 <5% 误差 |

---

## 七、总结

`sparse_inference.rs` 实现了完整的边缘优化推理引擎，核心特点：

1. **激活分析**: 基于实际数据识别热神经元
2. **稀疏计算**: 跳过冷神经元，显著减少 FLOPs
3. **多精度量化**: INT8/FP16/FP32 灵活选择
4. **性能基准**: 内置延迟、吞吐量、内存测量

性能优化潜力：
- 当前为纯 Rust 实现，无 SIMD 优化
- 稀疏模式为运行时决定，非编译时优化
- 量化为 per-row，非 per-tensor

推荐在生产环境中：
1. 根据目标硬件选择量化模式（ARM NEON 推荐 INT8，x86 推荐 FP16）
2. 使用代表性数据校准分析阈值
3. 考虑添加 SIMD 优化或迁移到专用推理框架（如 ONNX Runtime、TensorRT）
