# predictive_gate.rs 深度研究文档

## 场景与职责

`PredictiveGate` 是 WiFi DensePose 信号智能管道的第一阶段（Stage 1），负责基于 EMA（指数移动平均）预测器进行残差门控。其核心职责是抑制静态 BSSID（背景 AP），仅当检测到显著变化（人体交互）时才传递帧数据。

### 应用场景

- **静态环境过滤**：过滤掉无人体存在时的背景噪声
- **变化检测**：识别人体进入/离开感应区域
- **数据压缩**：仅传递有意义的帧，减少下游处理负载
- **节能**：减少不必要的信号处理

### 设计约束

- 使用轻量级 EMA 预测器（非完整的 PredictiveLayer）
- 每 BSSID 独立预测和门控
- 可动态调整阈值（支持 SONA 自适应）
- 首帧总是通过（用于初始化预测）

## 功能点目的

1. **EMA 预测**：使用指数移动平均预测下一帧的 RSSI 值
2. **残差计算**：计算预测值与实际值的差异
3. **门控决策**：基于最大残差决定是否传递帧
4. **动态阈值**：支持运行时阈值调整

## 具体技术实现

### 核心数据结构

```rust
pub struct PredictiveGate {
    predictions: Vec<f32>,     // 每 BSSID 的 EMA 预测值
    initialised: Vec<bool>,    // 每 BSSID 是否已初始化
    alpha: f32,                // EMA 平滑因子（默认 0.3）
    threshold: f32,            // 残差门控阈值
    last_residuals: Vec<f32>, // 上一帧的残差（供下游使用）
    n_bssids: usize,           // BSSID 槽位数
}
```

### 关键算法流程

**1. 主门控流程（gate）**

```rust
pub fn gate(&mut self, amplitudes: &[f32]) -> Option<Vec<f32>>
```

算法步骤：
1. 遍历每个 BSSID：
   - 如果已初始化：
     - 计算残差：`residual = amplitude - prediction`
     - 更新 EMA：`prediction = alpha * amplitude + (1 - alpha) * prediction`
     - 跟踪最大残差
   - 如果未初始化：
     - 种子化预测值：`prediction = amplitude`
     - 标记为已初始化
     - 设置最大残差为 MAX（确保首帧通过）

2. 存储残差副本

3. 门控决策：
   ```rust
   if max_residual > threshold { Some(residuals) } else { None }
   ```

**2. EMA 更新公式**

```
prediction[t] = alpha * amplitude[t] + (1 - alpha) * prediction[t-1]

where alpha = 0.3 (默认)
```

- **高 alpha**：快速跟踪变化，但对噪声敏感
- **低 alpha**：平滑噪声，但响应延迟
- **当前值 0.3**：平衡响应速度和稳定性

**3. 残差计算**

```rust
residual = amplitude - prediction
```

- 正残差：信号增强（可能人体靠近）
- 负残差：信号减弱（可能人体远离）
- 零残差：信号符合预期（静态环境）

### 动态阈值支持

```rust
pub fn set_threshold(&mut self, threshold: f32);  // 更新阈值
pub fn threshold(&self) -> f32;                   // 查询当前阈值
```

支持 SONA（Self-Optimizing Network Architecture）自适应调整。

## 关键代码路径与文件引用

### 文件内关键路径

| 行号 | 代码 | 说明 |
|------|------|------|
| 12-25 | `PredictiveGate` 结构体 | 主结构体定义 |
| 33-42 | `new()` 构造函数 | 创建门控实例 |
| 46-74 | `gate()` 主方法 | 门控核心逻辑 |
| 77-80 | `last_residuals()` | 获取上一帧残差 |
| 83-91 | 阈值管理方法 | set_threshold, threshold |

### 调用关系

**被调用方：**
- `orchestrator.rs` (Stage 8): 行 155-158
  ```rust
  let Some(residuals) = self.gate.gate(&amps_f32) else {
      // Static environment, no body present.
      return Self::make_empty_result(frame, n);
  };
  ```
  作为管道的第一个处理阶段，决定是否继续处理

**依赖类型：**
- 无外部类型依赖，使用原始 f32 向量

## 依赖与外部交互

### 内部依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `pipeline/mod.rs` | 模块 | 通过 `pub mod predictive_gate` 暴露 |

### 外部 crate 依赖

- 纯 Rust 标准库实现
- 注释提及未来可能使用 `ruvector-nervous-system` 的 `PredictiveLayer`

### 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| alpha | 0.3 | EMA 平滑因子 |
| threshold | 构造时指定（默认 0.05） | 门控阈值 |

### ADR-022 默认配置

```rust
// orchestrator.rs PipelineConfig::default
gate_threshold: 0.05
```

## 风险、边界与改进建议

### 已知风险

1. **初始化延迟**：
   - 每个 BSSID 需要首帧初始化
   - 新出现的 BSSID 可能产生误触发

2. **EMA 滞后**：
   - 慢速变化可能被 EMA 跟踪而漏检
   - 极慢速人体移动可能无法触发

3. **阈值敏感性**：
   - 固定阈值可能不适用于所有环境
   - 需要针对特定部署校准

### 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 首次观测 | 种子化预测，残差设为 MAX（强制通过） |
| 输入长度 > n_bssids | 通过 min() 截断处理 |
| 输入为空 | 返回空残差向量，max_residual = 0 |
| 所有残差 < 阈值 | 返回 None（门控关闭） |

### 测试覆盖

测试文件位置：本文件底部 `#[cfg(test)]` 模块（行 94-141）

| 测试用例 | 目的 |
|----------|------|
| `static_signal_is_gated` | 验证静态信号最终被门控 |
| `changing_signal_transmits` | 验证变化信号通过门控 |
| `residuals_are_stored` | 验证残差存储功能 |
| `threshold_can_be_updated` | 验证动态阈值更新 |

### 改进建议

1. **算法升级（注释中已提及）**：
   - 实现完整的 `PredictiveLayer`（来自 `ruvector-nervous-system`）
   - 支持更复杂的预测模型（如 ARMA、LSTM）
   - 添加季节性/周期性检测

2. **自适应阈值**：
   - 基于历史残差分布自动调整阈值
   - 实现 SONA 集成进行在线优化
   - 添加环境噪声估计

3. **多尺度分析**：
   - 使用多个 EMA（快/慢）检测不同速度的变化
   - 添加变化率检测（残差导数）
   - 实现累积残差检测慢速漂移

4. **初始化改进**：
   - 使用更智能的初始化策略（如中位数而非首个值）
   - 添加初始化期概念（前几帧不门控）
   - 支持批量初始化

5. **状态持久化**：
   - 添加保存/加载预测状态功能
   - 支持跨会话学习
   - 实现预测模型序列化

6. **诊断功能**：
   - 添加门控统计（通过率、平均残差等）
   - 实现残差直方图输出
   - 添加门控原因日志

### 与架构文档的对应

本模块对应 ADR-022 Phase 2 中的 Stage 1:
> "Predictive gating via EMA-based residual filter" - 通过计算预测（EMA）与实际 RSSI 值之间的残差抑制静态 BSSID

注释明确说明当前为轻量级实现：
> "This is a lightweight pure-Rust implementation. When `ruvector-nervous-system` becomes available, the inner EMA predictor can be replaced with `PredictiveLayer` for more sophisticated prediction."

### 数学原理

**EMA（指数移动平均）**：
```
EMA_t = alpha * x_t + (1 - alpha) * EMA_{t-1}

展开形式：
EMA_t = alpha * x_t + alpha*(1-alpha)*x_{t-1} + alpha*(1-alpha)^2*x_{t-2} + ...
```

**等效窗口大小**：
```
N ≈ 2/alpha - 1 = 5.67 (当 alpha=0.3)
```

表示 EMA 大致等效于 6 帧的简单移动平均。
