# orchestrator.rs 深度研究文档

## 场景与职责

`WindowsWifiPipeline`（编排器）是 WiFi DensePose 信号智能管道的第八阶段（Stage 8），也是整个管道的核心编排组件。作为 ADR-022 Section 3.2 中定义的域服务（Domain Service），它将 Stage 1-7 的所有处理阶段连接成一个统一的处理流程，将 `MultiApFrame` 输入转换为 `EnhancedSensingResult` 输出。

### 应用场景

- **Windows WiFi 感知**：作为 Windows 平台 WiFi 扫描数据的主要处理入口
- **实时信号处理**：以 >100 FPS 的吞吐量处理多 BSSID 帧
- **多阶段协调**：协调 7 个处理阶段的数据流和依赖关系
- **质量评估**：通过质量门控确保输出结果的可靠性

### 架构定位

- **类型**：Domain Service（域服务）
- **输入**：`MultiApFrame`（来自 BssidRegistry）
- **输出**：`EnhancedSensingResult`（传递给 Sensing Output BC）
- **依赖**：所有 Stage 1-7 的组件 + domain 类型

## 功能点目的

1. **阶段编排**：按正确顺序调用 7 个处理阶段
2. **数据转换**：在各阶段之间转换和传递数据
3. **配置管理**：提供可配置的管道参数
4. **状态管理**：维护指纹初始化状态、帧计数等
5. **质量门控**：集成质量评估并映射到域级裁决
6. **生命周期管理**：提供重置和状态查询接口

## 具体技术实现

### 核心数据结构

```rust
/// 管道配置
#[derive(Debug, Clone)]
pub struct PipelineConfig {
    pub max_bssids: usize,              // 最大 BSSID 槽位数（默认 32）
    pub gate_threshold: f32,            // 门控阈值（默认 0.05）
    pub correlation_window: usize,      // 相关性窗口（默认 30 帧）
    pub correlation_threshold: f32,     // 相关性阈值（默认 0.7）
    pub min_bssids: usize,              // 最小 BSSID 数（默认 3）
    pub enable_breathing: bool,         // 启用呼吸提取（默认 true）
    pub enable_fingerprint: bool,       // 启用指纹匹配（默认 true）
    pub sample_rate: f32,               // 采样率（默认 2.0 Hz）
}

/// 主管道结构
pub struct WindowsWifiPipeline {
    gate: PredictiveGate,                    // Stage 1
    attention: AttentionWeighter,            // Stage 2
    correlator: BssidCorrelator,             // Stage 3
    motion: MultiApMotionEstimator,          // Stage 4
    breathing: CoarseBreathingExtractor,     // Stage 5
    quality: QualityGate,                    // Stage 6
    fingerprint: FingerprintMatcher,         // Stage 7
    config: PipelineConfig,
    fingerprints_initialised: bool,          // 指纹默认模板是否已初始化
    frame_count: u64,                        // 处理帧计数
}
```

### 关键算法流程

**1. 主处理流程（process）**

```rust
pub fn process(&mut self, frame: &MultiApFrame) -> EnhancedSensingResult
```

完整处理链：

```
输入: MultiApFrame
    │
    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 1. 数据准备                                                         │
│    - 帧计数递增                                                     │
│    - f64 → f32 幅度转换                                             │
│    - 首次帧指纹模板初始化                                           │
│    - 最小 BSSID 数检查                                              │
└─────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 2. Stage 1: Predictive Gating                                       │
│    - 调用: gate.gate(&amps_f32)                                      │
│    - 输出: residuals (或 None → 返回空结果)                          │
└─────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 3. Stage 2: Attention Weighting                                     │
│    - 构造 query: 平均残差绝对值                                      │
│    - 构造 keys: 每 BSSID 残差                                        │
│    - 构造 values: 每 BSSID 幅度                                      │
│    - 调用: attention.weight(&query, &keys, &values)                  │
│    - 输出: weights                                                   │
└─────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 4. Stage 3: Spatial Correlation                                     │
│    - 调用: correlator.update(&amps_f32)                              │
│    - 输出: corr (矩阵、聚类、多样性)                                  │
└─────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 5. Stage 4: Motion Estimation                                       │
│    - 调用: motion.estimate(&residuals, &weights, &corr.diversity)    │
│    - 输出: motion (分数、级别、贡献数)                                │
└─────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 6. Stage 5: Breathing Extraction [条件]                             │
│    - 条件: enable_breathing && motion.level == Minimal              │
│    - 调用: breathing.extract(&residuals, &weights)                   │
│    - 输出: breathing (或 None)                                       │
└─────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 7. Stage 6: Quality Gate                                            │
│    - 调用: quality.evaluate(n, mean_rssi, mean_correlation, score)  │
│    - 输出: quality_result                                            │
└─────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 8. Stage 7: Fingerprint Matching [条件]                             │
│    - 条件: enable_fingerprint                                        │
│    - 调用: fingerprint.classify(&amps_f32)                          │
│    - 输出: posture (或 None)                                         │
└─────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 9. 结果组装                                                         │
│    - 统计身体敏感 BSSID 数量                                         │
│    - 映射 quality verdict 到 domain Verdict                          │
│    - 构建 EnhancedSensingResult                                      │
└─────────────────────────────────────────────────────────────────────┘
    │
    ▼
输出: EnhancedSensingResult
```

**2. 数据类型转换**

```rust
// f64 → f32 转换（行 137-138）
let amps_f32: Vec<f32> = frame.amplitudes.iter().map(|&a| a as f32).collect();

// 裁决映射（行 203-207）
let domain_verdict = match &quality_result.verdict {
    Verdict::Permit => DomainVerdict::Permit,
    Verdict::Defer => DomainVerdict::Warn,
    Verdict::Deny(_) => DomainVerdict::Deny,
};

// 呼吸估计映射（行 210-214）
let domain_breathing = breathing.map(|b| DomainBreathingEstimate {
    rate_bpm: f64::from(b.bpm),
    confidence: f64::from(b.confidence),
    bssid_count: sensitive_count,
});
```

**3. 指纹初始化（行 141-147）**

```rust
if !self.fingerprints_initialised
    && self.config.enable_fingerprint
    && amps_f32.len() == self.config.max_bssids
{
    self.fingerprint.generate_defaults(&amps_f32);
    self.fingerprints_initialised = true;
}
```

- 仅在首次获得完整 BSSID 数据时初始化
- 生成 Empty、Standing、Sitting 三种默认模板

**4. 身体敏感 BSSID 计数（行 198-200）**

```rust
let avg_weight = 1.0 / n.max(1) as f32;
let sensitive_count = weights.iter().filter(|&&w| w > avg_weight * 1.5).count();
```

统计注意力权重超过平均值 1.5 倍的 BSSID 数量。

### 默认配置（PipelineConfig::default）

| 参数 | 默认值 | 说明 |
|------|--------|------|
| max_bssids | 32 | 最大追踪 BSSID 数 |
| gate_threshold | 0.05 | 预测门控阈值 |
| correlation_window | 30 | 相关性计算窗口 |
| correlation_threshold | 0.7 | 相关性分类阈值 |
| min_bssids | 3 | 最小有效 BSSID 数 |
| enable_breathing | true | 启用呼吸提取 |
| enable_fingerprint | true | 启用指纹匹配 |
| sample_rate | 2.0 | Tier 1 采样率 |

## 关键代码路径与文件引用

### 文件内关键路径

| 行号 | 代码 | 说明 |
|------|------|------|
| 9-14 | use 语句 | 导入 domain 类型和 stage 组件 |
| 25-43 | `PipelineConfig` 结构体 | 配置结构定义 |
| 45-58 | `Default` 实现 | 默认配置值 |
| 73-86 | `WindowsWifiPipeline` 结构体 | 主管道结构 |
| 91-125 | 构造函数 | new, with_defaults, with_config |
| 131-233 | `process()` 方法 | 核心处理流程 |
| 236-254 | `make_empty_result()` | 空结果生成 |
| 257-267 | `store_fingerprint()` | 公共 API：存储指纹 |
| 270-283 | `reset()` | 重置所有状态 |
| 286-296 | 状态查询方法 | frame_count, config |

### 调用关系

**调用方（外部）：**
- 应用层代码通过 `WindowsWifiPipeline::process()` 调用

**被调用组件（内部）：**

| 阶段 | 组件 | 调用位置 | 输入 | 输出 |
|------|------|----------|------|------|
| 1 | `PredictiveGate` | 行 155 | amps_f32 | residuals |
| 2 | `AttentionWeighter` | 行 167 | query, keys, values | weighted, weights |
| 3 | `BssidCorrelator` | 行 170 | amps_f32 | corr |
| 4 | `MultiApMotionEstimator` | 行 173 | residuals, weights, diversity | motion |
| 5 | `CoarseBreathingExtractor` | 行 177 | residuals, weights | breathing |
| 6 | `QualityGate` | 行 183 | n, mean_rssi, mean_correlation, score | quality_result |
| 7 | `FingerprintMatcher` | 行 191 | amps_f32 | posture |

**依赖类型（来自 domain）：**
- `MultiApFrame`（frame.rs）
- `MotionLevel`, `PostureClass`, `SignalQuality`, `Verdict`, `EnhancedSensingResult` 等（result.rs）

## 依赖与外部交互

### 内部依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `domain::frame::MultiApFrame` | 输入类型 | 管道输入 |
| `domain::result::*` | 输出类型 | 管道输出及中间类型 |
| `pipeline::*` | 模块 | Stage 1-7 组件 |

### 外部 crate 依赖

- 标准库：`std::collections::VecDeque`, `std::time::Instant`
- 无外部算法库依赖

### 配置与 Feature

- 通过 `pipeline` feature 控制整个模块的包含
- 运行时配置通过 `PipelineConfig` 传递

## 风险、边界与改进建议

### 已知风险

1. **单线程处理**：
   - 当前为顺序处理，无并行化
   - 各阶段之间存在数据依赖，难以并行

2. **内存分配**：
   - 每帧多次分配 Vec（amps_f32, keys, values 等）
   - 高频处理时可能产生 GC 压力

3. **阈值硬编码**：
   - 敏感 BSSID 计数阈值（1.5x）硬编码
   - 呼吸提取仅检查 Minimal 级别

### 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| BSSID < min_bssids | 返回 Deny 裁决的空结果 |
| 预测门控拒绝 | 返回 Deny 裁决的空结果 |
| 首次帧不完整 | 延迟指纹初始化 |
| 运动级别非 Minimal | 跳过呼吸提取 |
| 指纹禁用 | 返回 None 姿势 |

### 测试覆盖

测试文件位置：本文件底部 `#[cfg(test)]` 模块（行 304-432）

| 测试用例 | 目的 |
|----------|------|
| `pipeline_creates_ok` | 验证管道创建 |
| `too_few_bssids_returns_deny` | 验证最小 BSSID 检查 |
| `first_frame_increments_count` | 验证帧计数 |
| `static_signal_returns_deny_after_learning` | 验证静态信号门控 |
| `changing_signal_increments_count` | 验证变化信号检测 |
| `reset_clears_state` | 验证重置功能 |
| `default_creates_pipeline` | 验证默认构造 |
| `pipeline_throughput_benchmark` | 性能基准测试（>100 FPS） |

### 性能特征

基准测试结果（行 413-431）：
- 目标：>100 帧/秒
- 测试：10,000 帧处理
- 典型性能：远高于目标（实际取决于硬件）

### 改进建议

1. **内存优化**：
   - 使用对象池重用 Vec 分配
   - 预分配固定大小的缓冲区
   - 考虑使用 `smallvec` 减少小向量分配

2. **并行化**：
   - 探索 Stage 2-3 的并行可能性
   - 使用 SIMD 加速数据转换
   - 考虑使用 rayon 进行数据并行

3. **可配置性**：
   - 将硬编码阈值（1.5x）移至配置
   - 支持运行时动态调整参数
   - 添加更多呼吸提取触发条件

4. **错误处理**：
   - 当前使用 `Option` 和默认值
   - 考虑添加更详细的错误类型
   - 实现阶段级错误恢复

5. **监控与可观测性**：
   - 添加各阶段处理时间指标
   - 实现中间结果导出（用于调试）
   - 添加质量指标日志

6. **算法增强**：
   - 实现自适应阈值（SONA 集成）
   - 添加运动预测（减少延迟）
   - 实现多目标跟踪

### 与架构文档的对应

本模块是 ADR-022 Phase 2 的核心实现：

> "Stage 8: Pipeline orchestrator (Domain Service)" - `WindowsWifiPipeline` 将所有管道阶段（1-7）连接成单个处理步骤

文档明确说明：
> "This is the Domain Service described in ADR-022 section 3.2."

阶段映射：
```
Stage 1: Predictive gating (EMA residual filter)
Stage 2: Attention weighting (softmax dot-product)
Stage 3: Spatial correlation (Pearson + clustering)
Stage 4: Motion estimation (weighted variance + EMA)
Stage 5: Breathing extraction (bandpass + zero-crossing)
Stage 6: Quality gate (three-filter: structural/shift/evidence)
Stage 7: Fingerprint matching (cosine similarity templates)
Stage 8: Orchestrator (this file)
```
