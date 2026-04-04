# pose_tracker.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/pose_tracker.rs`
- **大小**: 51,326 bytes
- **所属模块**: `ruvsense` - RuvSense Sensing-First RF Mode
- **ADR参考**: ADR-029 Section 2.7, ADR-026

---

## 1. 场景与职责

### 1.1 核心定位
`pose_tracker.rs` 实现了 **17关键点卡尔曼姿态追踪器**，是 RuvSense 多静态感知管道的最终阶段（第6阶段）。它负责将 DensePose 模型输出的单帧姿态检测转换为跨时间的持续人体追踪，支持多人场景下的身份保持（Re-ID）和遮挡恢复。

### 1.2 应用场景
- **多人持续追踪**: 在 20Hz 的 TDMA 周期内追踪多个人的 17 关键点骨架
- **遮挡恢复**: 通过 5 秒 Re-ID 窗口恢复被临时遮挡的追踪目标
- **姿态平滑**: 使用时序注意力机制减少单帧检测的抖动
- **手势交互前置**: 为 `gesture.rs` 和 `temporal_gesture.rs` 提供稳定的单人姿态序列

### 1.3 架构位置
```
RuvSense Pipeline (ADR-029):
1. Multi-Band Fusion (multiband)
2. Phase Alignment (phase_align)
3. Multistatic Fusion (multistatic)
4. Coherence Scoring (coherence)
5. Coherence Gating (coherence_gate)
6. Pose Tracking (pose_tracker) <-- 本文件
```

---

## 2. 功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 输出 |
|---------|------|------|
| `KeypointState` | 单关键点的 6D 卡尔曼状态估计 | 位置、速度、协方差 |
| `PoseTrack` | 单人的 17 关键点聚合追踪 | 完整骨架状态、生命周期 |
| `PoseTracker` | 多人追踪管理器 | 活跃追踪列表、分配成本 |
| `SkeletonConstraints` | 骨骼运动学约束 | 物理合理的姿态修正 |
| `CompressedPoseHistory` | 压缩姿态历史存储 | 时序相似性查询 |
| `TemporalKeypointAttention` | 时序平滑注意力 | 抖动减少的姿态输出 |

### 2.2 追踪生命周期状态机

```
Tentative (试探) -> Active (活跃) -> Lost (丢失) -> Terminated (终止)
     |                  ^                |
     |                  |                |
     +-- 2帧确认 -------+                |
                        +-- 5帧未更新 ----+
                        |
                        +-- 100帧未更新 ---> 终止
```

### 2.3 Re-ID 机制
- **嵌入维度**: 128-dim AETHER 身体形状判别向量
- **更新策略**: EMA 衰减 (decay=0.95)
- **匹配成本**: 60% 马氏距离 + 40% 余弦相似度
- **恢复窗口**: 5 秒 (100 帧 @ 20Hz)

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 KeypointState - 单关键点卡尔曼状态
```rust
pub struct KeypointState {
    pub state: [f32; 6],      // [x, y, z, vx, vy, vz]
    pub covariance: [f32; 21], // 6x6 上三角矩阵 (行优先)
    pub confidence: f32,
}
```

**协方差矩阵索引映射**:
```
(0,0)=0   (0,1)=1   (0,2)=2   (0,3)=3   (0,4)=4   (0,5)=5
          (1,1)=6   (1,2)=7   (1,3)=8   (1,4)=9   (1,5)=10
                    (2,2)=11  (2,3)=12  (2,4)=13  (2,5)=14
                              (3,3)=15  (3,4)=16  (3,5)=17
                                        (4,4)=18  (4,5)=19
                                                  (5,5)=20
```

#### 3.1.2 PoseTrack - 单人姿态追踪
```rust
pub struct PoseTrack {
    pub id: TrackId,                    // 唯一追踪ID
    pub keypoints: [KeypointState; 17], // COCO-17 关键点
    pub lifecycle: TrackLifecycleState, // 生命周期状态
    pub embedding: Vec<f32>,            // 128-dim Re-ID 嵌入
    pub age: u64,                       // 总帧数
    pub time_since_update: u64,         // 未更新帧数
    pub consecutive_hits: u64,          // 连续命中数
    pub created_at: u64,                // 创建时间戳 (μs)
    pub updated_at: u64,                // 更新时间戳 (μs)
}
```

#### 3.1.3 TrackerConfig - 追踪器配置
```rust
pub struct TrackerConfig {
    pub process_noise: f32,        // 过程噪声加速度 (m/s²), 默认 0.3
    pub measurement_noise: f32,    // 测量噪声标准差 (m), 默认 0.08
    pub mahalanobis_gate: f32,     // 马氏距离门限, 默认 9.0 (3-sigma)
    pub birth_hits: u64,           // 确认所需帧数, 默认 2
    pub loss_misses: u64,          // 丢失判定帧数, 默认 5
    pub reid_window: u64,          // Re-ID 窗口帧数, 默认 100
    pub embedding_decay: f32,      // 嵌入 EMA 衰减, 默认 0.95
    pub embedding_dim: usize,      // 嵌入维度, 默认 128
    pub position_weight: f32,      // 位置成本权重, 默认 0.6
    pub embedding_weight: f32,     // 嵌入成本权重, 默认 0.4
}
```

### 3.2 关键算法实现

#### 3.2.1 卡尔曼预测步 (Constant-Velocity 模型)
```rust
pub fn predict(&mut self, dt: f32, process_noise_accel: f32) {
    // 状态预测: x' = x + v * dt
    self.state[0] += self.state[3] * dt;  // x += vx * dt
    self.state[1] += self.state[4] * dt;  // y += vy * dt
    self.state[2] += self.state[5] * dt;  // z += vz * dt

    // 过程噪声 Q (恒定加速度模型)
    let dt2 = dt * dt;
    let dt4 = dt2 * dt2;
    let q = process_noise_accel * process_noise_accel;
    
    // 仅更新对角元素以保持数值稳定性
    self.covariance[0] += q * dt4 / 4.0;   // xx 位置方差
    self.covariance[6] += q * dt4 / 4.0;   // yy
    self.covariance[11] += q * dt4 / 4.0;  // zz
    self.covariance[15] += q * dt2;        // vxvx 速度方差
    self.covariance[18] += q * dt2;        // vyvy
    self.covariance[20] += q * dt2;        // vzvz
}
```

**参数选择依据**:
- `process_noise = 0.3 m/s²`: 对应正常步行加速度
- `measurement_noise = 0.08 m`: 目标躯干 RMS < 8cm

#### 3.2.2 卡尔曼更新步 (位置观测)
```rust
pub fn update(&mut self, measurement: &[f32; 3], measurement_noise: f32, noise_multiplier: f32) {
    let r = measurement_noise * measurement_noise * noise_multiplier;
    
    // 创新 (残差)
    let innov = [measurement[0] - self.state[0], ...];
    
    // 创新协方差 S = H*P*H^T + R (简化为对角)
    let s = [self.covariance[0] + r, self.covariance[6] + r, self.covariance[11] + r];
    
    // 卡尔曼增益 K = P*H^T*S^-1 (对角简化)
    let k = [
        [self.covariance[0] / s[0], 0.0, 0.0],
        [0.0, self.covariance[6] / s[1], 0.0],
        [0.0, 0.0, self.covariance[11] / s[2]],
        [self.covariance[3] / s[0], 0.0, 0.0],   // vx 行
        ...
    ];
    
    // 状态更新: x' = x + K * innov
    for i in 0..6 {
        for j in 0..3 {
            self.state[i] += k[i][j] * innov[j];
        }
    }
    
    // 协方差更新: P' = (I - K*H) * P (对角简化)
    self.covariance[0] *= 1.0 - k[0][0];
    ...
}
```

#### 3.2.3 马氏距离计算
```rust
pub fn mahalanobis_distance(&self, measurement: &[f32; 3]) -> f32 {
    let innov = [measurement[0] - self.state[0], ...];
    
    // 对角近似
    let variances = [self.covariance[0], self.covariance[6], self.covariance[11]];
    let mut dist_sq = 0.0;
    for i in 0..3 {
        let v = variances[i].max(1e-6);
        dist_sq += innov[i] * innov[i] / v;
    }
    dist_sq.sqrt()
}
```

#### 3.2.4 骨骼运动学约束 (Jakobsen 松弛)
```rust
const BONE_LENGTHS: &[(usize, usize, f32)] = &[
    (5, 7, 0.15),   // L shoulder -> L elbow
    (7, 9, 0.14),   // L elbow -> L wrist
    (6, 8, 0.15),   // R shoulder -> R elbow
    (8, 10, 0.14),  // R elbow -> R wrist
    (5, 11, 0.25),  // L shoulder -> L hip
    (6, 12, 0.25),  // R shoulder -> R hip
    (11, 13, 0.22), // L hip -> L knee
    (13, 15, 0.22), // L knee -> L ankle
    (12, 14, 0.22), // R hip -> R knee
    (14, 16, 0.22), // R knee -> R ankle
    (5, 6, 0.18),   // L shoulder -> R shoulder
    (11, 12, 0.15), // L hip -> R hip
];

pub fn enforce_constraints(keypoints: &mut [[f32; 3]; 17]) {
    for _ in 0..Self::ITERATIONS {  // 3 次迭代
        for &(a, b, rest_len) in BONE_LENGTHS {
            let current_len = distance(keypoints[a], keypoints[b]);
            let ratio = current_len / rest_len;
            
            // 仅当偏差超过 30% 容差时修正
            if ratio < 0.70 || ratio > 1.30 {
                let correction = (rest_len - current_len) / current_len * 0.5;
                // 向 rest_len 方向调整两个端点
                keypoints[a] -= delta * correction;
                keypoints[b] += delta * correction;
            }
        }
    }
}
```

#### 3.2.5 压缩姿态历史 (两级存储)
```rust
pub struct CompressedPoseHistory {
    hot: VecDeque<[[f32; 3]; 17]>,   // 最近 10 帧, f32 精度
    warm: VecDeque<[[i16; 3]; 17]>,  // 历史 50 帧, i16 量化
    scale: f32,                       // 量化比例因子 (默认 0.001)
}

fn quantise(&self, pose: &[[f32; 3]; 17]) -> [[i16; 3]; 17] {
    let inv = 1.0 / self.scale;
    for kp in 0..17 {
        for d in 0..3 {
            out[kp][d] = (pose[kp][d] * inv)
                .round()
                .clamp(i16::MIN as f32, i16::MAX as f32) as i16;
        }
    }
}
```

**存储效率**:
- Hot: 10 × 17 × 3 × 4 = 2,040 bytes
- Warm: 50 × 17 × 3 × 2 = 5,100 bytes
- 总计: ~7KB 每追踪目标

#### 3.2.6 时序关键点注意力 (Temporal Smoothing)
```rust
pub struct TemporalKeypointAttention {
    window: VecDeque<[[f32; 3]; 17]>,
    window_size: usize,  // 默认 10
    decay: f32,          // 默认 0.7
}

pub fn smooth_keypoints(&mut self, current: &[[f32; 3]; 17]) -> [[f32; 3]; 17] {
    // 1. 压入窗口
    if self.window.len() >= self.window_size {
        self.window.pop_front();
    }
    self.window.push_back(*current);
    
    // 2. 指数衰减加权平均
    for (age, frame) in self.window.iter().rev().enumerate() {
        let w = self.decay.powi(age as i32);  // 越新权重越高
        // 累加加权位置
    }
    
    // 3. 骨骼长度约束 (帧间变化 < 20%)
    clamp_bone_lengths(&mut result, &prev_frame);
    
    result
}
```

### 3.3 分配成本计算

```rust
pub fn assignment_cost(&self, track: &PoseTrack, detection_centroid: &[f32; 3], detection_embedding: &[f32]) -> f32 {
    // 位置成本: 马氏距离
    let centroid_kp = track.centroid();
    let maha = centroid_state.mahalanobis_distance(detection_centroid);
    
    // 嵌入成本: 1 - 余弦相似度
    let embed_cost = 1.0 - cosine_similarity(&track.embedding, detection_embedding);
    
    // 联合成本
    self.config.position_weight * maha + self.config.embedding_weight * embed_cost
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图

```
pose_tracker.rs
├── mod.rs (TrackId, NUM_KEYPOINTS)
├── gesture.rs (GestureResult.person_id)
├── temporal_gesture.rs (GestureResult.person_id)
└── ruvector-mincut (DynamicPersonMatcher - 外部 crate)
```

### 4.2 关键类型导出 (mod.rs)

```rust
pub use pose_tracker::{
    CompressedPoseHistory,
    KeypointState,
    PoseTrack,
    SkeletonConstraints,
    TemporalKeypointAttention,
    TrackLifecycleState,
};
```

### 4.3 测试覆盖

| 测试类别 | 测试数量 | 覆盖率 |
|---------|---------|--------|
| KeypointState | 4 | predict, update, mahalanobis |
| TrackLifecycle | 3 | 状态转换逻辑 |
| PoseTrack | 6 | 创建、更新、生命周期、嵌入 |
| PoseTracker | 4 | 创建、预测、剪枝、成本 |
| SkeletonConstraints | 4 | 约束执行、边界条件 |
| CompressedPoseHistory | 5 | 存储、溢出、相似度 |
| TemporalKeypointAttention | 4 | 平滑、窗口、清除 |
| 工具函数 | 5 | 余弦相似度、检测辅助 |

**总计**: 35+ 单元测试

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖项 | 用途 | 位置 |
|-------|------|------|
| `TrackId` | 追踪唯一标识 | `mod.rs` |
| `NUM_KEYPOINTS` | 关键点数量常量 (17) | `mod.rs` |
| `keypoint::TORSO_INDICES` | 躯干关键点索引 | `mod.rs` |
| `GestureResult` | 手势结果关联追踪 | `gesture.rs` |

### 5.2 外部 Crate 依赖

| Crate | 用途 | 版本约束 |
|-------|------|---------|
| `thiserror` | 错误类型派生 | workspace |
| `ruvector-mincut` | 人员分离与追踪分配 | (计划中) |
| `ruvector-attention` | 跨通道特征加权 | (计划中) |

### 5.3 调用方

1. **RuvSensePipeline** (`mod.rs`): 顶层管道协调器
2. **GestureClassifier** (`gesture.rs`): 获取 person_id 对应的关键点
3. **TemporalGestureClassifier** (`temporal_gesture.rs`): 获取稳定的姿态序列

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数值稳定性风险
**问题**: 卡尔曼滤波使用对角近似，忽略了位置-速度相关性
```rust
// 当前仅更新对角
self.covariance[0] += pos_q;  // xx
// 缺少: self.covariance[3] += cross_q;  // x-vx 交叉项
```
**影响**: 高速运动时协方差估计不准确
**缓解**: 过程噪声参数保守设置 (0.3 m/s²)

#### 6.1.2 ID 切换风险
**问题**: 密集人群场景下 Re-ID 可能失败
**触发条件**: 
- 多人交叉路径
- 相似体型/服装
- 长时间遮挡 (>5s)

#### 6.1.3 内存增长风险
**问题**: `PoseTracker.tracks` 无限增长（仅标记 Terminated 不自动清理）
```rust
// 需要显式调用
tracker.prune_terminated();
```

### 6.2 边界条件

| 边界 | 行为 | 测试覆盖 |
|-----|------|---------|
| 零速度输入 | 正常处理，协方差增长由过程噪声驱动 | ✅ |
| 全零骨架 | SkeletonConstraints 跳过零长度骨骼 | ✅ |
| 空历史查询 | CompressedPoseHistory::similarity 返回 0.0 | ✅ |
| 单帧检测 | 创建 Tentative 追踪，需 2 帧确认 | ✅ |
| 嵌入维度不匹配 | update_embedding 静默返回 | ⚠️ 无警告 |

### 6.3 改进建议

#### 6.3.1 短期优化
1. **自动剪枝**: 在 `predict_all` 中自动调用 `prune_terminated`
2. **嵌入维度警告**: 添加 debug_assert! 或日志
3. **协方差矩阵完整更新**: 实现完整的 6x6 矩阵运算（可选特征）

#### 6.3.2 中期增强
1. **自适应过程噪声**: 根据运动状态动态调整
   ```rust
   let adaptive_noise = if is_moving { 0.3 } else { 0.1 };
   ```
2. **多假设追踪 (MHT)**: 处理分配歧义
3. **学习式 Re-ID**: 在线适应新人员

#### 6.3.3 长期架构
1. **GPU 加速**: 批量卡尔曼更新
2. **分布式追踪**: 跨节点追踪状态同步
3. **语义关联**: 结合手势/意图进行身份保持

### 6.4 性能特征

| 操作 | 时间复杂度 | 空间复杂度 | 典型耗时 |
|-----|-----------|-----------|---------|
| predict_all (N tracks) | O(N × 17) | O(1) | < 10μs |
| update_keypoints | O(17) | O(1) | < 5μs |
| assignment_cost | O(1) | O(1) | < 1μs |
| SkeletonConstraints::enforce | O(17 × 12) | O(1) | < 5μs |
| TemporalKeypointAttention::smooth | O(10 × 17) | O(10 × 17) | < 10μs |

**20Hz 目标**: 单帧处理 < 50ms，追踪器占用 < 1%

---

## 7. 参考文档

- ADR-029: Project RuvSense - Sensing-First RF Mode
- ADR-026: Track Lifecycle State Machine
- Wilson & Patwari (2010): "Radio Tomographic Imaging"
- COCO Keypoint Format: https://cocodataset.org/
