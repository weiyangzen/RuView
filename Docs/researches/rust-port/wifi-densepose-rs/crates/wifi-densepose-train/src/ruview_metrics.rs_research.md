# ruview_metrics.rs 深度研究文档

## 1. 场景与职责

`ruview_metrics.rs` 实现了 **RuView 三指标验收测试**（ADR-031 规范），这是 WiFi-DensePose 多静态融合系统的质量门禁机制。该模块定义了从原型演示到全面部署的**分层验收标准**，确保系统在不同成熟度阶段满足相应的性能要求。

### 1.1 验收层级体系

| 层级 | 要求 | 部署门禁 | 典型应用场景 |
|------|------|----------|--------------|
| **Bronze** | Metric 2 (跟踪) 通过 | 原型演示 | 实验室演示、概念验证 |
| **Silver** | Metrics 1+2 (姿态+跟踪) 通过 | 生产候选 | 受限环境部署、试点项目 |
| **Gold** | 全部三个指标通过 | 全面部署 | 生产环境、商业部署 |
| **Fail** | 任何指标未通过 | 禁止部署 | 需要进一步优化 |

### 1.2 核心职责

1. **Metric 1 - 关节误差**：评估姿态估计精度（PCK@0.2、OKS）
2. **Metric 2 - 多人分离**：评估跟踪身份保持能力（MOTA、ID切换）
3. **Metric 3 - 生命体征**：评估呼吸/心跳检测精度
4. **层级判定**：根据三个指标的通过情况确定部署层级

## 2. 功能点目的

### 2.1 三大评估指标

#### Metric 1: Joint Error (关节误差)

```rust
pub struct JointErrorThresholds {
    pub pck_all: f32,        // PCK@0.2 全部17个关键点 >= 0.70
    pub pck_torso: f32,      // PCK@0.2 躯干关键点 >= 0.80
    pub oks: f32,            // 平均 OKS >= 0.50
    pub jitter_rms_m: f32,   // 躯干抖动RMS < 0.03米
    pub max_error_p95_m: f32, // 每关键点最大误差95分位 < 0.15米
}
```

**评估维度**：
- **PCK (Percentage of Correct Keypoints)**：预测点与真实点距离在阈值内的比例
- **OKS (Object Keypoint Similarity)**：COCO 标准，考虑关节重要性的加权相似度
- **时序稳定性**：抖动指标确保跟踪平滑性
- **极端值控制**：95分位误差限制最坏情况

#### Metric 2: Multi-Person Separation (多人分离)

```rust
pub struct TrackingThresholds {
    pub max_id_switches: usize,      // 最大允许ID切换次数 = 0
    pub max_frag_ratio: f32,         // 最大跟踪碎片化率 < 0.05
    pub max_false_tracks_per_min: f32, // 每分钟误检轨迹数 = 0
}
```

**核心概念**：
- **ID Switch**：同一真人在连续帧中被分配不同预测ID
- **Fragmentation**：跟踪轨迹中断后重新连接
- **False Tracks**：不存在真人但产生的虚假轨迹
- **MOTA (Multiple Object Tracking Accuracy)**：综合准确率指标

#### Metric 3: Vital Sign Accuracy (生命体征精度)

```rust
pub struct VitalSignThresholds {
    pub breathing_bpm_tolerance: f32,    // 呼吸频率误差容限 ±2 BPM
    pub breathing_snr_db: f32,           // 呼吸带 SNR >= 6 dB
    pub heartbeat_bpm_tolerance: f32,    // 心跳频率误差容限 ±5 BPM（ aspirational）
    pub heartbeat_snr_db: f32,           // 心跳带 SNR >= 3 dB（ aspirational）
    pub micro_motion_m: f32,             // 微动分辨率 0.001米
    pub micro_motion_range_m: f32,       // 微动测试范围 3米
}
```

**设计考虑**：
- 呼吸检测是**必需**的（必须满足阈值）
- 心跳检测是**期望**的（不满足不导致失败）
- 基于 CSI 相位变化检测胸腔微动

### 2.2 层级判定逻辑

```rust
pub fn determine_tier(
    joint_error: &JointErrorResult,
    tracking: &TrackingResult,
    vital_signs: &VitalSignResult,
) -> RuViewTier {
    if !tracking.passes { return RuViewTier::Fail; }
    if !joint_error.passes { return RuViewTier::Bronze; }
    if !vital_signs.passes { return RuViewTier::Silver; }
    RuViewTier::Gold
}
```

## 3. 具体技术实现

### 3.1 Metric 1: 关节误差计算

**PCK@0.2 计算**（行124-210）：
```rust
pub fn evaluate_joint_error(
    pred_kpts: &[Array2<f32>],
    gt_kpts: &[Array2<f32>],
    visibility: &[Array1<f32>],
    scale: &[f32],
    thresholds: &JointErrorThresholds,
) -> JointErrorResult {
    for i in 0..n {
        // 计算边界框对角线作为归一化因子
        let bbox_diag = compute_bbox_diag(&gt_kpts[i], &visibility[i]);
        let safe_diag = bbox_diag.max(1e-3);
        let dist_thr = pck_threshold * safe_diag;  // 0.2 * diag
        
        for j in 0..17 {
            if visibility[i][j] < 0.5 { continue; }
            
            // 欧氏距离
            let dx = pred_kpts[i][[j, 0]] - gt_kpts[i][[j, 0]];
            let dy = pred_kpts[i][[j, 1]] - gt_kpts[i][[j, 1]];
            let dist = (dx * dx + dy * dy).sqrt();
            
            // PCK 统计
            all_total += 1;
            if dist <= dist_thr { all_correct += 1; }
            
            // 躯干关键点特殊统计
            if TORSO_INDICES.contains(&j) { /* ... */ }
        }
        
        // OKS 计算
        let oks_frame = compute_single_oks(&pred_kpts[i], &gt_kpts[i], &visibility[i], s);
    }
    
    // 抖动计算
    let jitter_rms_m = compute_torso_jitter(pred_kpts, visibility);
    // 95分位误差
    let max_error_p95_m = compute_p95_max_error(&per_kp_errors);
}
```

**OKS 计算**（行621-637）：
```rust
fn compute_single_oks(pred: &Array2<f32>, gt: &Array2<f32>, vis: &Array1<f32>, s: f32) -> f32 {
    let s_sq = s * s;
    for j in 0..17 {
        if vis[j] < 0.5 { continue; }
        let dx = pred[[j, 0]] - gt[[j, 0]];
        let dy = pred[[j, 1]] - gt[[j, 1]];
        let d_sq = dx * dx + dy * dy;
        let k = COCO_SIGMAS[j];  // 每关节预定义 sigma
        // exp(-d² / (2·s²·k²))
        num += (-d_sq / (2.0 * s_sq * k * k)).exp();
        den += 1.0;
    }
    if den > 0.0 { num / den } else { 0.0 }
}
```

**COCO 关节 Sigma 值**（行102-105）：
```rust
const COCO_SIGMAS: [f32; 17] = [
    0.026, 0.025, 0.025, 0.035, 0.035,  // 鼻子、双眼、双耳
    0.079, 0.079, 0.072, 0.072,         // 双肩、双肘
    0.062, 0.062, 0.107, 0.107,         // 双腕、双髋
    0.087, 0.087, 0.089, 0.089,         // 双膝、双踝
];
```

### 3.2 Metric 2: MOTA 跟踪评估

**跟踪帧结构**（行237-248）：
```rust
pub struct TrackingFrame {
    pub frame_idx: usize,
    pub gt_ids: Vec<u32>,           // 真实人物ID
    pub pred_ids: Vec<u32>,         // 预测人物ID
    pub assignments: Vec<(u32, u32)>, // (预测ID, 真实ID) 匹配对
}
```

**MOTA 计算**（行267-390）：
```rust
pub fn evaluate_tracking(
    frames: &[TrackingFrame],
    duration_minutes: f32,
    thresholds: &TrackingThresholds,
) -> TrackingResult {
    for frame in frames {
        // ID 切换检测：比较当前帧与前一帧的分配
        for &(pred_id, gt_id) in &frame.assignments {
            if let Some(&prev_pred) = prev_assignment.get(&gt_id) {
                if prev_pred != pred_id { id_switches += 1; }
            }
        }
        
        // 碎片化检测：跟踪轨迹中断后重新出现
        for &gt_id in &frame.gt_ids {
            gt_track_presence.entry(gt_id).or_default()
                .push(frame.assignments.iter().any(|&(_, gid)| gid == gt_id));
        }
        
        // 误检统计
        total_misses += frame.gt_ids.len().saturating_sub(n_matched);
        total_false_positives += frame.pred_ids.len().saturating_sub(n_matched);
    }
    
    // MOTA = 1 - (misses + FP + ID switches) / total_gt
    let mota = if total_gt > 0 {
        1.0 - (total_misses + total_false_positives + id_switches) as f32 / total_gt as f32
    } else { 0.0 };
}
```

### 3.3 Metric 3: 生命体征评估

**生命体征测量结构**（行426-441）：
```rust
pub struct VitalSignMeasurement {
    pub breathing_bpm: f32,          // 估计呼吸频率
    pub gt_breathing_bpm: f32,       // 真实呼吸频率
    pub breathing_snr_db: f32,       // 呼吸带 SNR
    pub heartbeat_bpm: Option<f32>,  // 估计心跳（可选）
    pub gt_heartbeat_bpm: Option<f32>, // 真实心跳（可选）
    pub heartbeat_snr_db: Option<f32>, // 心跳 SNR（可选）
}
```

**评估逻辑**（行466-536）：
```rust
pub fn evaluate_vital_signs(
    measurements: &[VitalSignMeasurement],
    thresholds: &VitalSignThresholds,
) -> VitalSignResult {
    // 呼吸指标（必需）
    let breathing_error_mean = breathing_errors.iter().sum::<f32>() / n as f32;
    let breathing_snr_mean = measurements.iter().map(|m| m.breathing_snr_db).sum::<f32>() / n as f32;
    let breathing_passes = breathing_error_mean <= thresholds.breathing_bpm_tolerance
        && breathing_snr_mean >= thresholds.breathing_snr_db;
    
    // 心跳指标（期望但不强制）
    let heartbeat_passes = match (heartbeat_error, heartbeat_snr) {
        (Some(err), Some(snr)) => err <= thresholds.heartbeat_bpm_tolerance 
                                   && snr >= thresholds.heartbeat_snr_db,
        _ => true,  // 无数据视为通过
    };
    
    let passes = breathing_passes && heartbeat_passes;
}
```

### 3.4 综合结果结构

**RuViewAcceptanceResult**（行542-568）：
```rust
pub struct RuViewAcceptanceResult {
    pub joint_error: JointErrorResult,
    pub tracking: TrackingResult,
    pub vital_signs: VitalSignResult,
    pub tier: RuViewTier,
}

impl RuViewAcceptanceResult {
    pub fn summary(&self) -> String {
        format!(
            "RuView Tier={} | PCK={:.3} OKS={:.3} | MOTA={:.3} IDsw={} | Breathing={:.1}BPM err",
            self.tier, self.joint_error.pck_all, self.joint_error.oks,
            self.tracking.mota, self.tracking.id_switches,
            self.vital_signs.breathing_error_bpm,
        )
    }
}
```

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
ruview_metrics.rs
├── RuViewTier (enum)                    // 行30-40
├── JointErrorThresholds (struct)        // 行58-70
├── JointErrorResult (struct)            // 行85-99
├── evaluate_joint_error()               // 行124-210
├── TrackingThresholds (struct)          // 行217-226
├── TrackingFrame (struct)               // 行237-248
├── TrackingResult (struct)              // 行251-265
├── evaluate_tracking()                  // 行267-390
├── VitalSignThresholds (struct)         // 行396-411
├── VitalSignMeasurement (struct)        // 行426-441
├── VitalSignResult (struct)             // 行444-458
├── evaluate_vital_signs()               // 行466-536
├── RuViewAcceptanceResult (struct)      // 行542-568
├── determine_tier()                     // 行571-589
├── 内部辅助函数                         // 行595-694
└── 单元测试                             // 行700-947
```

### 4.2 关键代码位置

| 功能 | 行号范围 |
|------|----------|
| 层级枚举 | 30-51 |
| Metric 1 阈值/结果 | 58-99 |
| Metric 1 评估函数 | 124-210 |
| COCO sigmas | 102-105 |
| 躯干索引 | 109 |
| Metric 2 阈值/帧/结果 | 217-265 |
| Metric 2 评估函数 | 267-390 |
| Metric 3 阈值/测量/结果 | 396-458 |
| Metric 3 评估函数 | 466-536 |
| 综合结果/层级判定 | 542-589 |
| 内部辅助函数 | 595-694 |
| 单元测试 | 700-947 |

### 4.3 外部依赖

| crate | 用途 |
|-------|------|
| `ndarray` | NumPy 风格数组操作 |

## 5. 依赖与外部交互

### 5.1 与训练管道的集成

```
trainer.rs
    │
    ▼
evaluate() → MetricsAccumulator (metrics.rs)
    │
    ▼
RuView 验收测试 (ruview_metrics.rs)
    │
    ▼
部署决策（Bronze/Silver/Gold/Fail）
```

### 5.2 与 metrics.rs 的关系

| 特性 | metrics.rs | ruview_metrics.rs |
|------|------------|-------------------|
| 目的 | 训练/验证指标 | 部署验收测试 |
| 指标 | PCK, OKS | PCK, OKS + MOTA + 生命体征 |
| 层级 | 无 | Bronze/Silver/Gold |
| 使用时机 | 每 epoch | 最终验收 |
| 阈值 | 单一 | 分层 |

### 5.3 数据流

```
模型预测
    ├──► 关键点坐标 ──► Metric 1 (PCK/OKS)
    ├──► 跟踪 ID 分配 ──► Metric 2 (MOTA)
    └──► 微动信号 ──► Metric 3 (生命体征)
                           │
                           ▼
                    RuViewTier 判定
                           │
                    ┌──────┴──────┐
                    ▼             ▼
                通过(Gold)    失败(Fail)
                    │
            生产部署授权
```

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **阈值刚性** | 固定阈值可能不适用于所有场景 | 某些有效场景被误判为失败 |
| **生命体征依赖外部** | 生命体征数据来自其他模块 | 接口不匹配导致评估失败 |
| **MOTA 计算复杂度** | O(N²) 的分配跟踪 | 长时间序列性能下降 |
| **抖动敏感** | 抖动计算对异常值敏感 | 单帧异常影响整体评估 |

### 6.2 边界条件

1. **空输入处理**：
   - 空预测/真实值列表 → 返回失败状态
   - 全不可见关键点 → PCK 视为 0

2. **单帧评估**：
   - 抖动计算需要至少 2 帧
   - MOTA 需要至少 2 帧检测 ID 切换

3. **阈值边界**：
   - PCK 阈值 0.2 对应 COCO 标准
   - OKS 阈值 0.5 对应 COCO "中等" 质量

### 6.3 改进建议

**高优先级**：
1. **自适应阈值**：根据场景复杂度动态调整阈值
2. **置信度加权**：使用模型置信度加权指标计算
3. **时间衰减**：近期帧权重更高，适应非平稳环境
4. **异常值过滤**：使用鲁棒统计（中位数 vs 均值）

**中优先级**：
5. **细粒度报告**：每关节、每帧的详细分析
6. **可视化工具**：生成评估报告图表
7. **历史趋势**：跟踪指标随时间的变化
8. **A/B 测试支持**：对比不同模型版本的指标

**低优先级**：
9. **多摄像头融合**：支持多视角指标聚合
10. **实时流评估**：在线指标计算而非批处理
11. **因果评估**：确保评估不泄露未来信息

### 6.4 测试覆盖

当前测试（700-947行）覆盖：
- ✅ 完美预测通过
- ✅ 空输入返回失败
- ✅ 噪声预测降低 PCK
- ✅ 无 ID 切换通过
- ✅ ID 切换检测
- ✅ 呼吸精度通过/失败
- ✅ 层级判定（Gold/Silver/Bronze/Fail）
- ✅ 层级排序

建议补充：
- 边界阈值测试（刚好通过/刚好失败）
- 大规模数据集性能测试
- 不同分布数据的鲁棒性测试
