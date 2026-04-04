# motion_estimator.rs 深度研究文档

## 场景与职责

`MultiApMotionEstimator` 是 WiFi DensePose 信号智能管道的第四阶段（Stage 4），负责结合多 BSSID 的残差、注意力权重和相关性特征来估计整体运动强度，并将运动分类为四个级别（None / Minimal / Moderate / High）。

### 应用场景

- **存在检测**：检测是否有人进入感应区域
- **运动跟踪**：量化人体运动强度
- **活动识别**：区分静止、轻微活动（如打字）、中度活动（如走动）和剧烈运动
- **呼吸提取触发**：Minimal 级别触发呼吸频率提取

### 设计约束

- 使用加权方差作为运动信号
- 应用 EMA（指数移动平均）平滑减少噪声
- 结合注意力权重和相关性多样性进行加权
- 可配置阈值适应不同环境

## 功能点目的

1. **加权方差计算**：结合注意力权重和相关性多样性计算加权残差方差
2. **EMA 平滑**：使用指数移动平均平滑运动分数
3. **运动分级**：基于阈值将运动分为四个级别
4. **贡献统计**：统计参与运动检测的 BSSID 数量

## 具体技术实现

### 核心数据结构

```rust
pub struct MultiApMotionEstimator {
    alpha: f32,                   // EMA 平滑因子（默认 0.3）
    ema_motion: f32,              // 运动分数的 EMA 值
    threshold_minimal: f32,       // None→Minimal 阈值（默认 0.02）
    threshold_moderate: f32,      // Minimal→Moderate 阈值（默认 0.10）
    threshold_high: f32,          // Moderate→High 阈值（默认 0.30）
}

#[derive(Debug, Clone)]
pub struct MotionEstimate {
    pub score: f32,               // 平滑后的运动分数 [0, 1]
    pub level: MotionLevel,       // 运动级别分类
    pub weighted_variance: f32,   // 原始加权方差（平滑前）
    pub n_contributing: usize,    // 贡献的 BSSID 数量
}
```

### 运动级别枚举（来自 domain/result.rs）

```rust
pub enum MotionLevel {
    None,      // 无显著变化
    Minimal,   // 微小波动（呼吸、轻微动作）
    Moderate,  // 中度变化（走动、手势）
    High,      // 大幅变化（剧烈运动）
}
```

### 关键算法流程

**1. 主估计流程（estimate）**

```rust
pub fn estimate(
    &mut self,
    residuals: &[f32],      // 每 BSSID 残差（来自 PredictiveGate）
    weights: &[f32],        // 每 BSSID 注意力权重（来自 AttentionWeighter）
    diversity: &[f32],      // 每 BSSID 相关性多样性（来自 BssidCorrelator）
) -> MotionEstimate
```

算法步骤：
1. 计算加权残差和：
   ```rust
   combined_w = weight * (0.5 + 0.5 * diversity)
   weighted_sum += combined_w * |residual|
   weight_total += combined_w
   ```

2. 计算加权方差：
   ```rust
   weighted_variance = weighted_sum / weight_total
   ```

3. EMA 平滑：
   ```rust
   ema_motion = alpha * weighted_variance + (1 - alpha) * ema_motion
   ```

4. 运动分级：
   ```rust
   level = if ema_motion < 0.02 { None }
           else if ema_motion < 0.10 { Minimal }
           else if ema_motion < 0.30 { Moderate }
           else { High }
   ```

**2. 权重组合策略**

```rust
let w = weights.get(i).copied().unwrap_or(1.0 / n as f32);
let d = diversity.get(i).copied().unwrap_or(0.5);
let combined_w = w * (0.5 + 0.5 * d);
```

- **注意力权重 (w)**：来自 Stage 2，表示 BSSID 对人体运动的敏感度
- **多样性 (d)**：来自 Stage 3，表示 BSSID 与其他 BSSID 的相关程度
- **组合权重**：高注意力且高多样性的 BSSID 获得更高权重

**3. 贡献计数**

```rust
if residual.abs() > 0.001 {
    n_contributing += 1;
}
```

统计残差绝对值超过阈值的 BSSID 数量，用于评估信号质量。

### 阈值配置

| 阈值 | 默认值 | 含义 |
|------|--------|------|
| threshold_minimal | 0.02 | 从"无运动"到"微小运动" |
| threshold_moderate | 0.10 | 从"微小"到"中度"运动 |
| threshold_high | 0.30 | 从"中度"到"剧烈"运动 |

### 工厂方法

```rust
// 默认阈值
pub fn new() -> Self;

// 自定义阈值
pub fn with_thresholds(minimal: f32, moderate: f32, high: f32) -> Self;
```

## 关键代码路径与文件引用

### 文件内关键路径

| 行号 | 代码 | 说明 |
|------|------|------|
| 7 | `use crate::domain::result::MotionLevel;` | 导入运动级别枚举 |
| 10-21 | `MultiApMotionEstimator` 结构体 | 主结构体定义 |
| 26-34 | `new()` 构造函数 | 默认阈值配置 |
| 37-46 | `with_thresholds()` | 自定义阈值构造 |
| 55-116 | `estimate()` 主方法 | 运动估计核心逻辑 |
| 119-121 | `reset()` | 重置 EMA 状态 |
| 124-128 | `Default` 实现 | 默认构造 |
| 131-141 | `MotionEstimate` 结构体 | 结果类型定义 |

### 调用关系

**被调用方：**
- `orchestrator.rs` (Stage 8): 行 173
  ```rust
  let motion = self.motion.estimate(&residuals, &weights, &corr.diversity);
  ```
  接收 Stage 1-3 的输出，产生运动估计

- `orchestrator.rs`: 行 176
  ```rust
  let breathing = if self.config.enable_breathing && motion.level == MotionLevel::Minimal {
  ```
  运动级别决定是否进行呼吸提取

**依赖类型（来自 domain/result.rs）：**
- `MotionLevel` 枚举（行 7）

## 依赖与外部交互

### 内部依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `domain::result::MotionLevel` | 枚举 | 运动级别分类 |
| `pipeline/mod.rs` | 模块 | 通过 `pub mod motion_estimator` 暴露 |

### 外部 crate 依赖

- 纯 Rust 标准库实现

### 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| alpha | 0.3 | EMA 平滑因子（越高跟踪越快） |
| threshold_minimal | 0.02 | 最小运动阈值 |
| threshold_moderate | 0.10 | 中度运动阈值 |
| threshold_high | 0.30 | 剧烈运动阈值 |

### EMA 特性

- **高 alpha (0.5+)**：快速响应，但对噪声敏感
- **低 alpha (0.1)**：平滑噪声，但延迟较大
- **当前值 (0.3)**：平衡响应速度和噪声抑制

## 风险、边界与改进建议

### 已知风险

1. **阈值敏感性**：
   - 固定阈值可能不适用于所有环境
   - 需要针对特定部署进行校准

2. **EMA 滞后**：
   - 运动开始/结束时存在延迟
   - 快速运动变化可能检测不及时

3. **环境适应性**：
   - 静态环境（无人体）可能产生假阳性
   - 多目标场景可能混淆运动估计

### 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 残差为空 | 返回零分数和 None 级别 |
| 权重缺失 | 使用均匀权重 (1/n) |
| 多样性缺失 | 使用默认值 0.5 |
| 权重总和接近零 | 返回零方差 |

### 测试覆盖

测试文件位置：本文件底部 `#[cfg(test)]` 模块（行 143-210）

| 测试用例 | 目的 |
|----------|------|
| `no_residuals_yields_no_motion` | 验证空输入处理 |
| `zero_residuals_yield_no_motion` | 验证零残差处理 |
| `large_residuals_yield_high_motion` | 验证大残差产生 High 级别 |
| `ema_smooths_transients` | 验证 EMA 平滑效果 |
| `n_contributing_counts_nonzero` | 验证贡献计数 |
| `default_creates_estimator` | 验证默认构造 |

### 改进建议

1. **自适应阈值**：
   - 基于历史数据自动调整阈值
   - 使用百分位数而非绝对值
   - 实现环境学习模式

2. **多尺度分析**：
   - 使用多个 EMA（快/慢）检测运动趋势
   - 添加运动加速度估计
   - 实现运动方向检测

3. **机器学习增强**：
   - 使用轻量级分类器（如 SVM）替代固定阈值
   - 在线学习适应特定环境
   - 集成更多特征（频域特征、时序模式）

4. **多目标跟踪**：
   - 利用相关性聚类区分多个运动源
   - 为每个聚类独立估计运动
   - 实现目标计数功能

5. **能耗优化**：
   - 根据运动级别动态调整采样率
   - 无运动时进入低功耗模式
   - 实现事件驱动唤醒

### 与架构文档的对应

本模块对应 ADR-022 Phase 2 中的 Stage 4:
> "Multi-AP motion estimation" - 结合每 BSSID 残差、注意力权重和相关性特征估计整体运动强度

设计符合文档中描述的域服务职责：
- 接收上游阶段（1-3）的输出
- 产生结构化的运动估计结果
- 为下游阶段（5-7）提供输入
