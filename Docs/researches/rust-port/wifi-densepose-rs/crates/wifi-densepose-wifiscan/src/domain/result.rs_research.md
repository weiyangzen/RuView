# 研究文档: `result.rs` — 增强感知结果值对象

## 1. 场景与职责

`result.rs` 定义了 **Signal Intelligence Pipeline 的输出类型**——`EnhancedSensingResult` 及其关联类型。作为 ADR-022 中 "Sensing Output" 有界上下文的输入，该模块的职责是：

1. **统一感知结果表示**：将 pipeline 8 个阶段的处理结果封装为单一值对象
2. **质量门控表达**：通过 `Verdict` 枚举明确标识结果的可靠性等级
3. **多维度感知输出**：同时携带运动检测、呼吸估计、姿态分类、信号质量等多维度信息
4. **序列化支持**：可选 `serde` feature 支持，便于跨进程/网络传输

`EnhancedSensingResult` 是 `WindowsWifiPipeline::process()` 的返回类型，也是整个 wifi-densepose-wifiscan crate 对外的**最终数据产品**。

## 2. 功能点目的

| 类型 | 核心目的 |
|------|----------|
| **`MotionLevel`** | 运动强度的四级分类（None/Minimal/Moderate/High），将连续的运动分数离散化为可解释的类别 |
| **`MotionEstimate`** | 定量运动估计，包含归一化分数、离散级别、贡献 BSSID 数量 |
| **`BreathingEstimate`** | 呼吸率粗估计，仅在静止状态下有效（`MotionLevel::Minimal`），包含 BPM、置信度、使用的 BSSID 数 |
| **`PostureClass`** | 姿态六分类（Empty/Standing/Sitting/LyingDown/Walking/Unknown），基于指纹匹配的粗略姿态识别 |
| **`SignalQuality`** | 信号质量指标，包含综合评分、BSSID 数量、谱间隙、平均 RSSI |
| **`Verdict`** | 质量门控裁决（Permit/Warn/Deny），基于 ruQu 三过滤器架构 |
| **`EnhancedSensingResult`** | 聚合上述所有信息的最终输出类型 |

### 设计哲学

该模块采用**嵌套值对象**的设计：顶层 `EnhancedSensingResult` 聚合多个子值对象，每个子对象负责一个感知维度。这种设计：
- 使结果结构清晰、易于扩展
- 支持部分字段为 `Option`（如呼吸估计仅在静止时有效）
- 便于下游 UI/API 层按需消费特定维度

## 3. 具体技术实现

### 3.1 `MotionLevel` — 运动级别枚举

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub enum MotionLevel {
    None,     // score < 0.05
    Minimal,  // 0.05 <= score < 0.20
    Moderate, // 0.20 <= score < 0.60
    High,     // score >= 0.60
}
```

**阈值设计 rationale**：
- `None` (0.05)：低于此阈值视为环境噪声/静态
- `Minimal` (0.20)：微小波动，对应呼吸、微动等静止人体特征
- `Moderate` (0.60)：明显运动，对应行走、手势等
- `High`：剧烈运动

这些阈值与 `MultiApMotionEstimator` 中的阈值（0.02/0.10/0.30）不同，因为 `MotionLevel::from_score()` 接收的是**已平滑的 EMA 分数**，而 estimator 内部使用的是**原始加权方差**。

### 3.2 `MotionEstimate` — 运动估计

```rust
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub struct MotionEstimate {
    pub score: f64,              // 归一化运动分数 [0, 1]
    pub level: MotionLevel,      // 离散级别
    pub contributing_bssids: usize, // 参与估计的 BSSID 数
}
```

`contributing_bssids` 由 orchestrator 计算：注意力权重超过 1.5 倍平均值的 BSSID 数量。

### 3.3 `BreathingEstimate` — 呼吸估计

```rust
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub struct BreathingEstimate {
    pub rate_bpm: f64,    // 典型值 12-20 BPM（成人静息）
    pub confidence: f64,  // [0, 1]
    pub bssid_count: usize, // 用于谱分析的 BSSID 数
}
```

**有效性约束**（在 orchestrator 中强制执行）：
- 仅当 `motion.level == MotionLevel::Minimal` 时计算
- 需要至少 3 个 body-sensitive BSSID
- 受限于 Tier 1 扫描的低采样率（~2 Hz），精度有限

### 3.4 `PostureClass` — 姿态分类

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub enum PostureClass {
    Empty, Standing, Sitting, LyingDown, Walking, Unknown,
}
```

基于 `FingerprintMatcher` 的余弦相似度匹配，与 Hopfield 模板匹配关联（注释提及）。`Unknown` 表示置信度不足。

### 3.5 `SignalQuality` — 信号质量

```rust
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub struct SignalQuality {
    pub score: f64,         // 综合质量 [0, 1]
    pub bssid_count: usize, // 当前帧 BSSID 数
    pub spectral_gap: f64,  // 谱间隙（BSSID 相关图）
    pub mean_rssi_dbm: f64, // 平均 RSSI
}
```

`spectral_gap` 使用 `correlator.mean_correlation()` 作为代理指标，大间隙表示信号分离良好。

### 3.6 `Verdict` — 质量裁决

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub enum Verdict {
    Permit,  // 通过所有质量门
    Warn,    // 有异常但可用（降低置信度）
    Deny,    // 未通过质量检查，应丢弃
}
```

与 pipeline 内部 `quality_gate::Verdict` 的映射关系：
- `Permit` → `Permit`
- `Defer` → `Warn`
- `Deny(String)` → `Deny`

### 3.7 `EnhancedSensingResult` — 聚合结果

```rust
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub struct EnhancedSensingResult {
    pub motion: MotionEstimate,
    pub breathing: Option<BreathingEstimate>,
    pub posture: Option<PostureClass>,
    pub signal_quality: SignalQuality,
    pub bssid_count: usize,
    pub verdict: Verdict,
}
```

**构造位置**：`WindowsWifiPipeline::process()` 和 `make_empty_result()`。

## 4. 关键代码路径与文件引用

### 本文件内部

```
MotionLevel::from_score(score)
  └── 阈值比较链：0.05 → 0.20 → 0.60

EnhancedSensingResult { ... } 构造
  └── 由 orchestrator.rs 中的 process() 和 make_empty_result() 调用
```

### 跨文件调用链

```
WindowsWifiPipeline::process() [orchestrator.rs]
  ├── motion_estimator.estimate() ──► MotionEstimate { score, level, n_contributing }
  │   └── level ──► MotionLevel::from_score()
  ├── breathing_extractor.extract() ──► BreathingEstimate { bpm, confidence }
  │   └── 映射到 DomainBreathingEstimate
  ├── fingerprint_matcher.classify() ──► Option<PostureClass>
  ├── quality_gate.evaluate() ──► QualityResult { verdict, quality }
  │   └── verdict 映射：Permit→Permit, Defer→Warn, Deny→Deny
  └── 组装 EnhancedSensingResult

WindowsWifiPipeline::make_empty_result() [orchestrator.rs]
  └── 构造 "空" EnhancedSensingResult
      ├── motion: score=0.0, level=None, contributing=0
      ├── breathing: None
      ├── posture: None
      ├── signal_quality: score=0.0
      └── verdict: Deny
```

### 类型映射（Pipeline 内部 → Domain）

| Pipeline 内部类型 | Domain 类型 | 映射说明 |
|-------------------|-------------|----------|
| `motion_estimator::MotionEstimate` | `domain::MotionEstimate` | 字段名相同，类型从 f32 提升到 f64 |
| `breathing_extractor::BreathingEstimate` | `domain::BreathingEstimate` | 添加 `bssid_count` 字段 |
| `quality_gate::Verdict` | `domain::Verdict` | `Defer` → `Warn` |
| `fingerprint_matcher::MatchResult` | `Option<PostureClass>` | 仅提取 posture 字段 |

### 跨文件依赖

| 被依赖文件 | 使用的类型 |
|-----------|-----------|
| `pipeline/orchestrator.rs` | `EnhancedSensingResult`, `MotionLevel`, `MotionEstimate`, `BreathingEstimate`, `PostureClass`, `SignalQuality`, `Verdict` |
| `pipeline/motion_estimator.rs` | `MotionLevel`（返回类型） |
| `pipeline/fingerprint_matcher.rs` | `PostureClass`（模板标签） |
| `domain/mod.rs` | `pub use result::EnhancedSensingResult` |
| `lib.rs` | `pub use domain::result::EnhancedSensingResult` |

## 5. 依赖与外部交互

### 与 Pipeline Orchestrator 的交互

`EnhancedSensingResult` 是 `WindowsWifiPipeline::process()` 的唯一返回类型。Orchestrator 负责：
1. 调用各 stage 获取中间结果
2. 将 pipeline 内部类型映射为 domain 类型
3. 处理边界情况（BSSID 不足、静态信号等）返回 `make_empty_result()`

```rust
// orchestrator.rs 中的映射示例
let domain_verdict = match &quality_result.verdict {
    Verdict::Permit => DomainVerdict::Permit,
    Verdict::Defer => DomainVerdict::Warn,
    Verdict::Deny(_) => DomainVerdict::Deny,
};

let domain_breathing = breathing.map(|b| DomainBreathingEstimate {
    rate_bpm: f64::from(b.bpm),
    confidence: f64::from(b.confidence),
    bssid_count: sensitive_count,
});
```

### 与下游消费方的交互

`EnhancedSensingResult` 的设计目标是供以下消费方使用：
- **UI 层**：展示运动状态、呼吸率、姿态、信号质量
- **API 层**：通过 serde 序列化为 JSON 响应
- **日志/遥测**：记录感知历史用于后续分析
- **控制逻辑**：基于 `Verdict` 决定是否触发告警或动作

### 数据流终点

```
Scan ──► Registry ──► MultiApFrame ──► Pipeline ──► EnhancedSensingResult
                                                          │
                    ┌─────────────────────────────────────┼─────────────────────────────────────┐
                    ▼                                     ▼                                     ▼
              UI Display                              API Response                         Logging
```

## 6. 风险、边界与改进建议

### 6.1 风险

| 风险点 | 说明 | 严重程度 |
|--------|------|----------|
| **阈值硬编码** | `MotionLevel::from_score()` 的阈值（0.05/0.20/0.60）是编译期常量，无法根据环境自适应调整 | 中 |
| **呼吸估计条件严格** | 仅在 `MotionLevel::Minimal` 时计算，若人在缓慢移动（如调整坐姿）会错过呼吸信号 | 中 |
| **姿态分类精度有限** | `FingerprintMatcher` 使用简单的余弦相似度，且默认模板是启发式生成的，实际精度可能较低 | 中 |
| **f32→f64 转换** | Pipeline 内部使用 f32 计算，结果转换为 f64 存储。对于小数值这可能引入微小精度损失，但通常可忽略 | 低 |
| **serde 兼容性** | 若未来添加/删除字段，需考虑向后兼容的序列化策略 | 低 |
| **Verdict 语义不一致** | Pipeline 内部有 `Defer`，Domain 层映射为 `Warn`，但 "Warn" 在消费方可能被误解为 "可以继续使用"，而 "Defer" 更准确表达 "证据不足" | 低 |

### 6.2 边界条件

| 条件 | 行为 |
|------|------|
| `score = 0.0` | `MotionLevel::None` |
| `score = 0.05` | `MotionLevel::Minimal`（左闭右开区间） |
| `score = 0.20` | `MotionLevel::Moderate` |
| `score = 0.60` | `MotionLevel::High` |
| `score > 1.0` | `MotionLevel::High`（无上限截断） |
| `score < 0.0` | `MotionLevel::None`（负数视为无运动） |
| BSSID 不足 | `make_empty_result()`：verdict=Deny，所有分数为 0 |
| 静态信号 | `make_empty_result()`：predictive gate 拦截，verdict=Deny |
| 无指纹模板 | `posture = None` |
| 呼吸频率超出 [0.1, 0.5] Hz | `breathing = None` |

### 6.3 改进建议

1. **可配置阈值**：
   将 `MotionLevel` 阈值改为可配置参数，通过 `PipelineConfig` 传入：
   ```rust
   pub struct MotionThresholds {
       pub none_to_minimal: f64,
       pub minimal_to_moderate: f64,
       pub moderate_to_high: f64,
   }
   ```

2. **扩展呼吸估计条件**：
   考虑在 `MotionLevel::None` 时也尝试呼吸估计（人完全静止时信号最稳定），当前仅在 `Minimal` 时计算可能过于严格。

3. **添加置信度传播**：
   当前 `MotionEstimate` 只有 `score` 和 `level`，建议添加 `confidence` 字段，综合考量 BSSID 数量、信号质量等因素。

4. **姿态分类增强**：
   - 使用更复杂的模板匹配算法（如注释中提到的 `ModernHopfield`）
   - 支持在线学习：用户确认姿态后自动更新模板
   - 添加 `Walking` 姿态的默认模板（当前 `generate_defaults()` 只生成 Empty/Standing/Sitting）

5. **结果版本化**：
   为 `EnhancedSensingResult` 添加版本字段，便于 API 演进：
   ```rust
   pub struct EnhancedSensingResult {
       pub version: u32,  // 当前 = 1
       // ... existing fields
   }
   ```

6. **时间序列支持**：
   当前结果是单帧快照。建议添加 `frame_timestamp` 和 `sequence_number` 字段，便于下游进行时序分析。

7. **诊断信息**：
   添加 `diagnostics: Option<Diagnostics>` 字段，包含各 stage 的中间结果（如 attention weights、correlation matrix 摘要），便于调试和性能分析。

8. **空结果语义优化**：
   当前 `make_empty_result()` 的 `verdict = Deny` 可能过于严厉。考虑区分：
   - `Deny`：质量检查失败（有数据但不可靠）
   - `Insufficient`：数据不足（BSSID 不够）
   - `Static`：环境静态（predictive gate 拦截）
