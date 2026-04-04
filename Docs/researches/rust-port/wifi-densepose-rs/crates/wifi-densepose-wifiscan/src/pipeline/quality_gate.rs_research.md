# quality_gate.rs 深度研究文档

## 场景与职责

`QualityGate` 是 WiFi DensePose 信号智能管道的第六阶段（Stage 6），负责基于 ruQu 三过滤器架构评估信号质量。通过对结构完整性、分布漂移和证据积累的综合评估，决定当前读数是否可靠，并输出质量裁决（Permit / Defer / Deny）。

### 应用场景

- **信号质量评估**：判断当前 WiFi 扫描数据是否足够可靠
- **异常检测**：识别环境变化（如设备移动、新 AP 出现）
- **置信度控制**：为下游应用提供质量指标
- **数据过滤**：阻止低质量数据进入决策流程

### 设计约束

- 受 ruQu 三过滤器架构启发（结构/偏移/证据）
- 纯 Rust 实现（非完整的 ruQu crate）
- 使用 EMA 进行基线漂移跟踪
- 证据积累需要时间（非瞬时决策）

## 功能点目的

1. **结构过滤**：检查活跃 BSSID 数量是否足够
2. **漂移检测**：监测 RSSI 均值漂移（环境变化指标）
3. **证据积累**：基于运动分数和相关性积累质量证据
4. **质量评分**：计算 [0, 1] 范围内的综合质量分数
5. **裁决决策**：输出 Permit（通过）、Defer（延迟）或 Deny（拒绝）

## 具体技术实现

### 核心数据结构

```rust
/// 质量门配置
#[derive(Debug, Clone)]
pub struct QualityGateConfig {
    pub min_bssids: usize,           // Permit 裁决的最小 BSSID 数（默认 3）
    pub evidence_threshold: f64,     // Permit 的证据阈值（默认 0.5）
    pub drift_threshold: f64,        // 触发 Warn 的 RSSI 漂移阈值 dBm（默认 10.0）
    pub evidence_decay: f64,         // 每帧证据衰减（默认 0.95）
}

/// 质量门
pub struct QualityGate {
    config: QualityGateConfig,
    evidence: f64,                   // 积累的证据分数
    prev_mean_rssi: Option<f64>,    // 漂移检测的 RSSI 基线
    alpha: f64,                      // 漂移基线 EMA 因子（默认 0.3）
}

/// 质量裁决
#[derive(Debug, Clone, PartialEq)]
pub enum Verdict {
    Permit,                    // 通过所有质量门，可靠
    Deny(String),             // 未通过质量检查，附原因
    Defer,                    // 证据仍在积累中
}

/// 质量结果
#[derive(Debug, Clone)]
pub struct QualityResult {
    pub verdict: Verdict,      // 裁决决定
    pub quality: f64,          // 质量分数 [0, 1]
    pub drift_detected: bool,  // 是否检测到环境漂移
}
```

### 关键算法流程

**1. 主评估流程（evaluate）**

```rust
pub fn evaluate(
    &mut self,
    bssid_count: usize,           // 活跃 BSSID 数量
    mean_rssi_dbm: f64,           // 平均 RSSI（dBm）
    mean_correlation: f64,        // 平均交叉 BSSID 相关性
    motion_score: f32,            // 平滑后的运动分数
) -> QualityResult
```

三过滤器处理：

**过滤器 1：结构（Structural）**
```rust
let structural_ok = bssid_count >= self.config.min_bssids;
```
- 检查 BSSID 数量是否达到最小要求
- 代理图连通性（更多 BSSID = 更好的空间覆盖）

**过滤器 2：偏移（Shift）**
```rust
let drift = if let Some(prev) = self.prev_mean_rssi {
    (mean_rssi_dbm - prev).abs()
} else { 0.0 };

// 更新基线 EMA
self.prev_mean_rssi = Some(
    alpha * mean_rssi_dbm + (1 - alpha) * prev_mean_rssi
);

let drift_detected = drift > self.config.drift_threshold;
```
- 检测 RSSI 均值漂移（环境变化）
- 使用 EMA 维护漂移基线

**过滤器 3：证据（Evidence）**
```rust
let evidence_input = motion_score * 0.7 + mean_correlation * 0.3;
self.evidence = self.evidence * self.config.evidence_decay + evidence_input;
```
- 运动和相关性共同贡献证据
- 指数衰减防止无限积累

**2. 质量分数计算（compute_quality_score）**

```rust
fn compute_quality_score(
    n_active: usize,
    weighted_variance: f64,
    mean_correlation: f64,
    drift: bool,
) -> f64
```

四个因素：

| 因素 | 权重 | 计算方式 |
|------|------|----------|
| BSSID 数量 | 0.3 | `(n / 10.0).min(1.0)` |
| 证据强度 | 0.4 | `(variance * 10.0).min(1.0)` |
| 相关性一致性 | 0.3 | `1.0 - |correlation - 0.5| * 2.0` |
| 漂移惩罚 | 乘数 | `if drift { 0.7 } else { 1.0 }` |

```rust
let raw = (bssid_factor * 0.3 + evidence_factor * 0.4 + corr_factor * 0.3) * drift_penalty;
raw.clamp(0.0, 1.0)
```

**3. 裁决决策**

```rust
let verdict = if !structural_ok {
    Verdict::Deny("insufficient BSSIDs".to_string())
} else if self.evidence < self.config.evidence_threshold * 0.5 || drift_detected {
    Verdict::Defer
} else {
    Verdict::Permit
};
```

决策逻辑：
- **Deny**：结构检查失败（BSSID 不足）
- **Defer**：证据不足（< 50% 阈值）或检测到漂移
- **Permit**：所有检查通过

## 关键代码路径与文件引用

### 文件内关键路径

| 行号 | 代码 | 说明 |
|------|------|------|
| 15-25 | `QualityGateConfig` 结构体 | 配置结构定义 |
| 27-36 | `Default` 实现 | 默认配置值 |
| 39-47 | `QualityGate` 结构体 | 主结构体定义 |
| 52-65 | 构造函数 | new, with_config |
| 75-125 | `evaluate()` 主方法 | 质量评估核心逻辑 |
| 128-131 | `reset()` | 重置状态 |
| 140-149 | `QualityResult` 结构体 | 结果类型定义 |
| 152-160 | `Verdict` 枚举 | 裁决类型定义 |
| 163-168 | `Verdict::is_permit()` | 辅助方法 |
| 171-193 | `compute_quality_score()` | 质量分数计算 |

### 调用关系

**被调用方：**
- `orchestrator.rs` (Stage 8): 行 183-188
  ```rust
  let quality_result = self.quality.evaluate(
      n,
      frame.mean_rssi(),
      f64::from(corr.mean_correlation()),
      motion.score,
  );
  ```
  接收前几阶段的输出进行质量评估

- `orchestrator.rs`: 行 203-207
  ```rust
  let domain_verdict = match &quality_result.verdict {
      Verdict::Permit => DomainVerdict::Permit,
      Verdict::Defer => DomainVerdict::Warn,
      Verdict::Deny(_) => DomainVerdict::Deny,
  };
  ```
  裁决映射到域级 Verdict

**依赖类型：**
- 无外部类型依赖，使用原始数值类型

## 依赖与外部交互

### 内部依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `pipeline/mod.rs` | 模块 | 通过 `pub mod quality_gate` 暴露 |

### 外部 crate 依赖

- 纯 Rust 标准库实现
- 注释提及未来可能使用 `ruqu` crate 的 `FilterPipeline`

### 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| min_bssids | 3 | 最小 BSSID 数 |
| evidence_threshold | 0.5 | 证据阈值 |
| drift_threshold | 10.0 dBm | 漂移检测阈值 |
| evidence_decay | 0.95 | 证据衰减因子 |
| alpha | 0.3 | 漂移基线 EMA 因子 |

### 裁决映射

```rust
// QualityGate Verdict → Domain Verdict
Permit → Permit  // 可靠读数
Defer  → Warn   // 可用但置信度降低
Deny   → Deny   // 应丢弃
```

## 风险、边界与改进建议

### 已知风险

1. **证据积累延迟**：
   - 需要多帧才能积累足够证据
   - 初始阶段可能产生 Defer 裁决

2. **漂移误检**：
   - 正常人体移动也可能导致 RSSI 漂移
   - 需要区分"环境漂移"和"目标移动"

3. **阈值敏感性**：
   - 固定阈值可能不适用于所有环境
   - 需要针对特定部署校准

### 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| BSSID < min_bssids | Deny（结构检查失败）|
| 首次评估 | 无漂移检测（无基线）|
| 证据 < 50% 阈值 | Defer（积累中）|
| 检测到漂移 | Defer（等待稳定）|

### 测试覆盖

测试文件位置：本文件底部 `#[cfg(test)]` 模块（行 195-261）

| 测试用例 | 目的 |
|----------|------|
| `new_gate_creates_ok` | 验证门控创建 |
| `evaluate_with_good_signal` | 验证良好信号产生 Permit |
| `too_few_bssids_denied` | 验证 BSSID 不足产生 Deny |
| `quality_increases_with_more_bssids` | 验证 BSSID 数量影响质量 |
| `drift_reduces_quality` | 验证漂移降低质量分数 |
| `verdict_is_permit_check` | 验证裁决辅助方法 |
| `default_creates_gate` | 验证默认构造 |
| `reset_clears_state` | 验证状态重置 |

### 改进建议

1. **算法升级（注释中已提及）**：
   - 集成完整的 `ruqu` crate
   - 使用 `FilterPipeline` 替代手动三过滤器
   - 利用 ruQu 的更复杂质量指标

2. **自适应阈值**：
   - 基于历史数据自动调整漂移阈值
   - 实现环境特定的证据阈值
   - 添加在线阈值学习

3. **多维度漂移检测**：
   - 不仅检测 RSSI 漂移，还检测方差漂移
   - 添加相关性矩阵漂移检测
   - 实现 BSSID 组成变化检测

4. **证据模型改进**：
   - 使用更复杂的证据模型（如 Dempster-Shafer）
   - 添加证据不确定性估计
   - 实现证据来源追溯

5. **预测性质量评估**：
   - 基于趋势预测未来质量
   - 提前警告即将降级的信号
   - 实现质量恢复检测

6. **诊断与可观测性**：
   - 添加各过滤器详细输出
   - 实现质量历史记录
   - 添加质量降级原因分析

### 与架构文档的对应

本模块对应 ADR-022 Phase 2 中的 Stage 6:
> "Signal quality gate" - 使用 ruQu 三过滤器架构（结构完整性、分布漂移、证据积累）评估信号质量

注释明确说明当前为纯 Rust 实现：
> "This is a pure-Rust implementation. When the `ruqu` crate becomes available, the inner filter can be replaced with `FilterPipeline`."

### ruQu 三过滤器架构映射

| ruQu 过滤器 | 本模块实现 | 目的 |
|-------------|-----------|------|
| Structural | `structural_ok` | 图连通性代理 |
| Shift | `drift_detected` | 环境变化检测 |
| Evidence | `evidence` 积累 | 信号可靠性积累 |

### 质量分数因素权重原理

| 因素 | 权重 | 原理 |
|------|------|------|
| BSSID 数量 | 0.3 | 更多 BSSID 提供更好的空间覆盖，但边际效益递减 |
| 证据强度 | 0.4 | 最重要的因素，直接反映信号质量 |
| 相关性一致性 | 0.3 | 中等相关性（~0.5）最佳，过高或过低都不好 |
| 漂移惩罚 | 0.7x | 漂移严重降低质量，但不完全否定 |
