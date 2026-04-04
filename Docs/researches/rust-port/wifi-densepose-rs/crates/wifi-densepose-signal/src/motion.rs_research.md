# motion.rs 研究文档

## 场景与职责

本模块实现基于 CSI (Channel State Information) 特征的运动检测和人体存在检测功能。这是 WiFi 感知系统的核心组件，用于从 WiFi 信号变化中检测人体运动、估计运动强度和方向。

**核心场景：**
- 智能家居中的人体存在检测
- 安防监控中的入侵检测
- 健康监测中的活动识别
- 手势识别前的运动触发

**关键能力：**
- 多维度运动评分（幅度、相位、相关、多普勒）
- 时序平滑减少误报
- 自适应阈值适应环境变化
- 校准机制建立环境基线

## 功能点目的

### 1. 运动评分 (Motion Score)
综合多个特征维度计算统一的运动强度评分 (0.0-1.0)：
- **Variance Component**: 基于幅度方差的运动指示
- **Correlation Component**: 基于天线间相关性的运动指示
- **Phase Component**: 基于相位变化的运畴指示
- **Doppler Component**: 基于多普勒频移的速度指示（可选）

### 2. 人体存在检测 (Human Detection)
基于运动评分和特征质量指标，判断环境中是否有人体存在。

### 3. 运动分析 (Motion Analysis)
提供详细的运动特征分析：
- 时序方差（运动稳定性）
- 空间方差（多子载波响应）
- 估计速度
- 运动方向

### 4. 自适应阈值 (Adaptive Thresholding)
根据历史运动评分动态调整检测阈值，适应环境变化。

## 具体技术实现

### 核心数据结构

```rust
/// 运动评分（多维度分解）
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct MotionScore {
    pub total: f64,                    // 综合评分 (0.0-1.0)
    pub variance_component: f64,       // 方差分量
    pub correlation_component: f64,    // 相关性分量
    pub phase_component: f64,          // 相位分量
    pub doppler_component: Option<f64>, // 多普勒分量
}

/// 运动分析结果
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct MotionAnalysis {
    pub score: MotionScore,
    pub temporal_variance: f64,        // 时序方差
    pub spatial_variance: f64,         // 空间方差
    pub estimated_velocity: f64,       // 估计速度
    pub motion_direction: Option<f64>, // 运动方向（弧度）
    pub confidence: f64,               // 置信度
}

/// 人体检测结果
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct HumanDetectionResult {
    pub human_detected: bool,
    pub confidence: f64,
    pub motion_score: f64,
    pub raw_confidence: f64,           // 未平滑的原始置信度
    pub timestamp: DateTime<Utc>,
    pub threshold: f64,
    pub motion_analysis: MotionAnalysis,
    pub metadata: DetectionMetadata,
}

/// 检测器配置
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct MotionDetectorConfig {
    pub human_detection_threshold: f64,  // 默认 0.8
    pub motion_threshold: f64,           // 默认 0.3
    pub smoothing_factor: f64,           // 默认 0.9 (EMA 因子)
    pub amplitude_threshold: f64,        // 默认 0.1
    pub phase_threshold: f64,          // 默认 0.05
    pub history_size: usize,             // 默认 100
    pub adaptive_threshold: bool,        // 默认 false
    pub amplitude_weight: f64,           // 默认 0.4
    pub phase_weight: f64,               // 默认 0.3
    pub motion_weight: f64,              // 默认 0.3
}
```

### 运动评分计算

#### 综合评分公式
```rust
// 无多普勒时
total = 0.4 * variance_component + 0.3 * correlation_component + 0.3 * phase_component

// 有多普勒时
total = 0.3 * variance_component + 0.2 * correlation_component + 
        0.2 * phase_component + 0.3 * doppler_component
```

#### 各分量计算

**1. 方差分量 (Variance Score)**
```rust
fn calculate_variance_score(&self, amplitude: &AmplitudeFeatures) -> f64 {
    let mean_variance = amplitude.variance.iter().sum::<f64>() / amplitude.variance.len() as f64;
    
    if let Some(baseline) = self.baseline_variance {
        // 校准模式：与基线比较
        let ratio = mean_variance / (baseline + 1e-10);
        (ratio - 1.0).max(0.0).tanh()
    } else {
        // 启发式归一化
        (mean_variance / 0.5).clamp(0.0, 1.0)
    }
}
```

**2. 相关性分量 (Correlation Score)**
```rust
fn calculate_correlation_score(&self, correlation: &CorrelationFeatures) -> f64 {
    // 计算相关矩阵与单位矩阵的平均偏差
    // 运动越大，天线间相关性偏离恒等矩阵越多
    let mean_deviation = deviation_sum / count as f64;
    mean_deviation.clamp(0.0, 1.0)
}
```

**3. 相位分量 (Phase Score)**
```rust
fn calculate_phase_score(&self, phase: &PhaseFeatures) -> f64 {
    let mean_variance = phase.variance.iter().sum::<f64>() / phase.variance.len() as f64;
    let coherence_factor = 1.0 - phase.coherence.abs();
    
    // 结合方差和相干度
    let score = 0.5 * (mean_variance / 0.5).clamp(0.0, 1.0) + 0.5 * coherence_factor;
    score.clamp(0.0, 1.0)
}
```

### 置信度计算

```rust
fn calculate_motion_confidence(&self, features: &CsiFeatures) -> f64 {
    // 多指标加权组合
    let amp_quality = (features.amplitude.dynamic_range / 2.0).clamp(0.0, 1.0);
    let phase_quality = features.phase.coherence.abs();
    let corr_quality = (1.0 - features.correlation.correlation_spread).clamp(0.0, 1.0);
    
    // 权重：幅度 0.3, 相位 0.3, 相关 0.2, 多普勒 0.2
    confidence = (amp_quality * 0.3 + phase_quality * 0.3 + 
                  corr_quality * 0.2 + doppler_quality * 0.2) / weight_sum
}
```

### 时序平滑 (EMA)

```rust
fn apply_temporal_smoothing(&mut self, raw_confidence: f64) -> f64 {
    let smoothed = self.config.smoothing_factor * self.previous_confidence
        + (1.0 - self.config.smoothing_factor) * raw_confidence;
    self.previous_confidence = smoothed;
    smoothed
}
```

### 自适应阈值

```rust
fn calculate_adaptive_threshold(&self) -> f64 {
    if self.motion_history.len() < 10 {
        return self.config.human_detection_threshold;
    }
    
    let mean = scores.iter().sum::<f64>() / scores.len() as f64;
    let std = var.sqrt();
    
    // 阈值 = 均值 + 1 标准差，限制在 [0.3, 0.95]
    (mean + std).clamp(0.3, 0.95)
}
```

## 关键代码路径与文件引用

### 核心方法

| 方法 | 行号 | 职责 |
|------|------|------|
| `MotionScore::new` | 32 | 创建运动评分（加权计算 total） |
| `MotionDetector::new` | 272 | 创建检测器 |
| `MotionDetector::analyze_motion` | 294 | 分析运动模式 |
| `MotionDetector::detect_human` | 484 | 人体存在检测（主入口） |
| `calculate_variance_score` | 347 | 计算方差分量 |
| `calculate_correlation_score` | 361 | 计算相关性分量 |
| `calculate_phase_score` | 384 | 计算相位分量 |
| `calculate_motion_confidence` | 407 | 计算检测置信度 |
| `apply_temporal_smoothing` | 476 | 时序平滑 |
| `calculate_adaptive_threshold` | 536 | 自适应阈值计算 |
| `calibrate` | 553 | 基线校准 |

### 依赖关系

```rust
// 内部依赖
use crate::features::{AmplitudeFeatures, CorrelationFeatures, CsiFeatures, PhaseFeatures};

// 外部依赖
use chrono::{DateTime, Utc};
use serde::{Deserialize, Serialize};
use std::collections::VecDeque;
```

### 测试覆盖

| 测试函数 | 行号 | 测试内容 |
|----------|------|----------|
| `test_motion_score` | 644 | 基础运动评分 |
| `test_motion_score_with_doppler` | 653 | 带多普勒的评分 |
| `test_motion_analysis` | 667 | 运动分析 |
| `test_human_detection` | 677 | 人体检测 |
| `test_temporal_smoothing` | 692 | 时序平滑效果 |
| `test_calibration` | 711 | 校准功能 |
| `test_adaptive_threshold` | 755 | 自适应阈值 |
| `test_low_motion_no_detection` | 803 | 低运动不触发 |

## 依赖与外部交互

### 上游依赖（输入）
- `features.rs`: 提供 `CsiFeatures`, `AmplitudeFeatures`, `CorrelationFeatures`, `PhaseFeatures`
- `csi_processor.rs`: 间接通过 `CsiData` → `CsiFeatures`

### 下游消费（输出）
- 被 `lib.rs` 重新导出
- 上层应用调用 `detect_human()` 获取检测结果

### 外部 Crate
- `chrono`: 时间戳生成
- `serde`: 结果序列化
- `ndarray`: 通过 `features` 模块间接使用

## 风险、边界与改进建议

### 已知风险

1. **阈值敏感性**
   - 默认阈值 (human_detection_threshold=0.8) 可能不适合所有环境
   - 建议根据实际部署环境进行校准

2. **平滑因子选择**
   - 高平滑因子 (0.9) 导致响应延迟
   - 低平滑因子增加误报风险
   - **建议**: 提供自适应平滑因子

3. **基线漂移**
   - 环境变化可能导致基线方差过时
   - **建议**: 定期自动重新校准或在线更新基线

### 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 历史记录不足 (<2) | 时序方差返回 0.0 |
| 自适应阈值历史不足 (<10) | 回退到固定阈值 |
| 空特征输入 | 依赖调用方验证 |
| 多普勒不可用 | `doppler_component` 为 `None`，调整权重 |

### 改进建议

1. **机器学习增强**
   - 当前使用启发式规则和固定权重
   - 建议添加轻量级 ML 模型（如随机森林）进行运动分类

2. **多区域检测**
   - 当前是全局检测
   - 建议支持空间分区，检测多个独立运动源

3. **能耗优化**
   - 添加低功耗模式，降低采样率
   - 运动检测后自动切换到高分辨率模式

4. **置信度校准**
   - 当前置信度是启发式计算
   - 建议使用 Platt Scaling 或 Isotonic Regression 校准为真实概率

5. **异常处理增强**
   ```rust
   // 建议添加专门的错误类型
   #[derive(Debug, thiserror::Error)]
   pub enum MotionDetectionError {
       #[error("Insufficient features: {0}")]
       InsufficientFeatures(String),
       #[error("Calibration required")]
       CalibrationRequired,
       #[error("History overflow")]
       HistoryOverflow,
   }
   ```

6. **并发安全**
   - 当前 `MotionDetector` 不是 `Send + Sync`
   - 建议添加内部锁或提供线程安全包装器
