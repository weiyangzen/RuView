# tracker.rs 深度研究文档

## 场景与职责

`tracker.rs` 实现了幸存者跟踪系统的聚合根（Aggregate Root），是整个MAT（Multi-Object Tracking） crate的核心组件。它协调卡尔曼滤波、数据关联、指纹重识别和生命周期管理四个子系统，提供完整的端到端跟踪能力。

**核心职责：**
1. **状态预测**：每帧对所有非终端track执行卡尔曼预测
2. **数据关联**：使用马氏距离门控和匈牙利算法匹配观测与track
3. **重识别**：通过CSI指纹匹配恢复丢失的track
4. **生命周期管理**：处理命中/丢失/超时状态转换
5. **资源清理**：移除过期终端track

**应用场景：**
- 灾难救援中的多幸存者实时跟踪
- WiFi CSI信号的多目标关联
- 遮挡、信号丢失后的目标恢复

---

## 功能点目的

### 1. TrackId 标识符

**设计：** UUID v4 包装器，提供稳定的track标识

**特性：**
- 跨重识别保持同一ID（与SurvivorId不同）
- 支持Display trait用于日志输出
- 实现Hash、Eq等trait用于集合操作

### 2. DetectionObservation 观测输入

**结构：**
```rust
pub struct DetectionObservation {
    pub position: Option<Coordinates3D>,  // 3D位置（可能缺失）
    pub vital_signs: VitalSignsReading,   // 生命体征
    pub confidence: f64,                   // 置信度 [0,1]
    pub zone_id: ScanZoneId,              // 扫描区域
}
```

**设计 rationale：**
- position为Option：三角定位可能失败
- 包含完整生命体征：用于指纹提取
- zone_id：支持多区域场景下的区域匹配

### 3. AssociationResult 更新结果

**结构：**
```rust
pub struct AssociationResult {
    pub matched_track_ids: Vec<TrackId>,      // 本帧匹配的track
    pub born_track_ids: Vec<TrackId>,         // 新生成的track
    pub lost_track_ids: Vec<TrackId>,         // 转为Lost的track
    pub reidentified_track_ids: Vec<TrackId>, // 重识别恢复的track
    pub terminated_track_ids: Vec<TrackId>,   // 终止的track
    pub rescued_track_ids: Vec<TrackId>,      // 标记救援的track
}
```

**用途：**
- 向调用方报告本帧发生的所有事件
- 支持UI更新（显示新检测、丢失报警等）
- 审计和日志记录

### 4. TrackedSurvivor 聚合实体

**结构：**
```rust
pub struct TrackedSurvivor {
    pub id: TrackId,                    // 稳定标识
    pub survivor: Survivor,             // 领域实体
    pub kalman: KalmanState,            // 位置滤波器
    pub fingerprint: CsiFingerprint,    // 生物指纹
    pub lifecycle: TrackLifecycle,      // 状态机
    terminated_at: Option<Instant>,     // 终止时间戳
}
```

**设计 rationale：**
- 组合模式：将四个子系统的状态聚合在一起
- 每个track独立维护自己的Survivor实体
- terminated_at用于延迟清理

### 5. SurvivorTracker 聚合根

**核心方法：**

| 方法 | 用途 |
|------|------|
| `new(config)` | 使用自定义配置创建 |
| `with_defaults()` | 使用默认配置创建 |
| `update(observations, dt_secs)` | 主更新循环 |
| `mark_rescued(id)` | 人工标记救援 |
| `active_tracks()` | 获取活跃track迭代器 |
| `all_tracks()` | 获取所有track |
| `get_track(id)` | 按ID查询 |
| `track_count()` | track总数 |
| `active_count()` | 活跃track数 |

---

## 具体技术实现

### 主更新算法（update方法）

```rust
pub fn update(&mut self, observations: Vec<DetectionObservation>, dt_secs: f64) -> AssociationResult {
    let now = Instant::now();
    let mut result = AssociationResult::default();
    
    // Step 1: 卡尔曼预测
    for track in &mut self.tracks {
        if !track.lifecycle.is_terminal() {
            track.kalman.predict(dt_secs);
        }
    }
    
    // Step 2-3: 数据关联（马氏距离门控 + 匈牙利/贪心算法）
    // ... 详见下方
    
    // Step 4: 重识别（指纹匹配）
    // ...
    
    // Step 5: 新生track
    // ...
    
    // Step 6: 更新匹配track
    // ...
    
    // Step 7: 处理未匹配track的miss
    // ...
    
    // Step 8: 清理过期终端track
    self.tracks.retain(|t| { /* 保留条件 */ });
    
    result
}
```

### 数据关联算法详解

**Step 2: 构建代价矩阵**
```rust
let mut costs: Vec<Vec<f64>> = vec![vec![f64::MAX; n_obs]; n_tracks];

for (ti, &track_idx) in active_indices.iter().enumerate() {
    for (oi, obs) in observations.iter().enumerate() {
        if let Some(pos) = &obs.position {
            let obs_vec = [pos.x, pos.y, pos.z];
            let d_sq = self.tracks[track_idx].kalman.mahalanobis_distance_sq(obs_vec);
            if d_sq < self.config.gate_mahalanobis_sq {
                costs[ti][oi] = d_sq;
            }
        }
    }
}
```

**Step 3: 分配算法选择**
```rust
let assignments = if n_tracks <= 10 && n_obs <= 10 {
    hungarian_assign(&costs, n_tracks, n_obs)  // 最优解，O(n³)
} else {
    greedy_assign(&costs, n_tracks, n_obs)     // 近似解，O(n²)
};
```

**贪心算法实现：**
```rust
fn greedy_assign(costs: &[Vec<f64>], n_tracks: usize, n_obs: usize) -> Vec<Option<usize>> {
    loop {
        // 寻找全局最小未分配代价
        let mut best = f64::MAX;
        let mut best_ti = usize::MAX;
        let mut best_oi = usize::MAX;
        
        for ti in 0..n_tracks {
            if track_used[ti] { continue; }
            for oi in 0..n_obs {
                if obs_used[oi] { continue; }
                if costs[ti][oi] < best {
                    best = costs[ti][oi];
                    best_ti = ti;
                    best_oi = oi;
                }
            }
        }
        
        if best >= f64::MAX { break; }
        
        assignment[best_ti] = Some(best_oi);
        track_used[best_ti] = true;
        obs_used[best_oi] = true;
    }
    assignment
}
```

**匈牙利算法实现：**
```rust
fn hungarian_assign(costs: &[Vec<f64>], n_tracks: usize, n_obs: usize) -> Vec<Option<usize>> {
    // 构建邻接表：每个track可匹配的观测
    let adj: Vec<Vec<usize>> = (0..n_tracks)
        .map(|ti| {
            (0..n_obs)
                .filter(|&oi| costs[ti][oi] < f64::MAX)
                .collect()
        })
        .collect();
    
    // 增广路径DFS
    for ti in 0..n_tracks {
        let mut visited = vec![false; n_obs];
        augment(ti, &adj, &mut match_obs, &mut visited);
    }
    
    // 反转匹配得到track→obs映射
    // ...
}

fn augment(ti: usize, adj: &[Vec<usize>], match_obs: &mut Vec<Option<usize>>, visited: &mut Vec<bool>) -> bool {
    for &oi in &adj[ti] {
        if visited[oi] { continue; }
        visited[oi] = true;
        
        let can_match = match match_obs[oi] {
            None => true,
            Some(other_ti) => augment(other_ti, adj, match_obs, visited),
        };
        
        if can_match {
            match_obs[oi] = Some(ti);
            return true;
        }
    }
    false
}
```

### 重识别算法

```rust
// Step 4: 重识别
let lost_indices: Vec<usize> = self.tracks
    .iter()
    .enumerate()
    .filter(|(_, t)| t.lifecycle.is_lost())
    .map(|(i, _)| i)
    .collect();

for (oi, obs) in observations.iter().enumerate() {
    if obs_assigned[oi] { continue; }
    
    let obs_fp = CsiFingerprint::from_vitals(&obs.vital_signs, obs.position.as_ref());
    
    let mut best_dist = f32::MAX;
    let mut best_lost_idx: Option<usize> = None;
    
    for &track_idx in &lost_indices {
        if !self.tracks[track_idx].lifecycle.can_reidentify(now, self.config.max_lost_age_secs) {
            continue;
        }
        let dist = self.tracks[track_idx].fingerprint.distance(&obs_fp);
        if dist < best_dist {
            best_dist = dist;
            best_lost_idx = Some(track_idx);
        }
    }
    
    if best_dist < self.config.reid_threshold {
        // 重识别成功，恢复track
        self.tracks[track_idx].lifecycle.hit();
        // 更新Kalman、指纹、Survivor...
        result.reidentified_track_ids.push(...);
    }
}
```

### 无位置观测的特殊处理

```rust
// Step 3b: 仅基于生命体征的匹配（当position为None时）
'obs_loop: for (oi, obs) in observations.iter().enumerate() {
    if obs_assigned[oi] || obs.position.is_some() { continue; }
    
    // 收集同区域的活跃track
    let zone_matches: Vec<usize> = active_indices
        .iter()
        .enumerate()
        .filter(|(ti, &track_idx)| {
            !matched_pairs.iter().any(|(t, _)| *t == *ti)
                && self.tracks[track_idx].survivor.zone_id() == &obs.zone_id
        })
        .map(|(ti, _)| ti)
        .collect();
    
    // 仅当该区域只有一个候选track时匹配
    if zone_matches.len() == 1 {
        let ti = zone_matches[0];
        let fp_dist = self.tracks[track_idx].fingerprint.distance(&obs_fp);
        if fp_dist < self.config.reid_threshold {
            // 匹配成功
            obs_assigned[oi] = true;
            matched_pairs.push((ti, oi));
        }
    }
}
```

---

## 关键代码路径与文件引用

### 内部模块依赖

```
tracker.rs
├── domain::coordinates::Coordinates3D
├── domain::scan_zone::ScanZoneId
├── domain::survivor::Survivor
├── domain::vital_signs::VitalSignsReading
├── tracking::kalman::KalmanState
├── tracking::fingerprint::CsiFingerprint
└── tracking::lifecycle::{TrackLifecycle, TrackState, TrackerConfig}
```

### 关键函数复杂度分析

| 函数 | 时间复杂度 | 空间复杂度 | 关键路径 |
|------|-----------|-----------|---------|
| `update` | O(T·O + T³) | O(T·O) | 主循环 |
| `predict_all` | O(T) | O(1) | Step 1 |
| `build_cost_matrix` | O(T·O) | O(T·O) | Step 2 |
| `hungarian_assign` | O(T²·O) | O(T+O) | Step 3 (n≤10) |
| `greedy_assign` | O(T²·O²) | O(T+O) | Step 3 (n>10) |
| `reidentify` | O(L·O) | O(1) | Step 4 |
| `birth_tracks` | O(O) | O(O) | Step 5 |
| `cleanup` | O(T) | O(1) | Step 8 |

其中 T=track数, O=观测数, L=Lost track数

### 调用链

```
外部调用 (CLI/API)
    │
    ▼
SurvivorTracker::update(observations, dt)
    │
    ├──► KalmanState::predict(dt) × N
    │
    ├──► 构建代价矩阵
    │   └──► KalmanState::mahalanobis_distance_sq() × N×M
    │
    ├──► hungarian_assign() 或 greedy_assign()
    │
    ├──► CsiFingerprint::distance() × L×M (重识别)
    │
    ├──► TrackedSurvivor::from_observation() × 新track数
    │   ├──► KalmanState::new()
    │   ├──► CsiFingerprint::from_vitals()
    │   ├──► TrackLifecycle::new()
    │   └──► Survivor::new()
    │
    ├──► KalmanState::update() × 匹配数
    ├──► CsiFingerprint::update_from_vitals() × 匹配数
    ├──► TrackLifecycle::hit()/miss() × track数
    │
    └──► 清理 terminated track
```

---

## 依赖与外部交互

### 编译依赖

**Cargo.toml:**
```toml
[dependencies]
uuid = "1.0"          # TrackId
tracing = "0.1"       # 日志记录
chrono = "0.4"        # 时间戳（通过domain）
```

### 运行时数据流

```
WiFi感知管道
    │
    ├──► CSI处理 → 三角定位 → DetectionObservation
    │                              ├── position: Option<Coordinates3D>
    │                              ├── vital_signs: VitalSignsReading
    │                              ├── confidence: f64
    │                              └── zone_id: ScanZoneId
    │
    ▼
SurvivorTracker::update()
    │
    ▼
AssociationResult
    ├── matched_track_ids
    ├── born_track_ids      ──► UI: 显示新检测
    ├── lost_track_ids      ──► UI: 丢失报警
    ├── reidentified_track_ids
    ├── terminated_track_ids
    └── rescued_track_ids
```

### 配置参数

```rust
TrackerConfig {
    birth_hits_required: 2,        // 新track确认阈值
    max_active_misses: 3,          // 丢失前容忍帧数
    max_lost_age_secs: 30.0,       // 重识别窗口
    reid_threshold: 0.35,          // 指纹匹配阈值
    gate_mahalanobis_sq: 9.0,      // 马氏距离门控
    obs_noise_var: 2.25,           // 观测噪声 (1.5m²)
    process_noise_var: 0.01,       // 过程噪声
}
```

---

## 风险、边界与改进建议

### 已知风险

**1. 计算复杂度随目标数增长**
- **风险**：匈牙利算法O(n³)，当track+obs > 10时切换到贪心算法
- **当前处理**：n≤10用匈牙利，n>10用贪心
- **潜在问题**：贪心算法非最优，可能导致次优关联

**2. 无位置观测的区域歧义**
- **风险**：当多个track在同一zone且都无位置时无法区分
- **当前处理**：仅当zone内只有一个候选时才匹配
- **潜在问题**：高密度场景下大量无位置观测无法关联

**3. 重识别的O(L×O)复杂度**
- **风险**：大量Lost track和观测时计算量大
- **当前处理**：线性搜索最近邻
- **潜在问题**：100+ Lost track × 100+ 观测 = 10k次距离计算

**4. 内存累积**
- **风险**：Terminal track保留60秒，极端场景内存压力
- **当前处理**：60秒后清理
- **潜在问题**：1000+ track同时终止时内存峰值

### 边界条件

| 边界情况 | 当前行为 | 潜在问题 |
|---------|---------|---------|
| observations为空 | 所有track miss | 正常行为 |
| dt_secs = 0 | 预测无效果 | 时间戳错误检测缺失 |
| 所有position为None | 仅依赖区域匹配 | 关联质量下降 |
| track数=0 | 所有obs生成新track | 正常行为 |
| 单track多obs | 匈牙利算法选择最优 | 其余obs生成新track |
| 多track单obs | 最近邻匹配 | 其余track miss |

### 改进建议

**1. 空间索引加速重识别（高优先级）**
```rust
use spatial::kdtree::KdTree;

pub struct SurvivorTracker {
    tracks: Vec<TrackedSurvivor>,
    lost_index: KdTree<3, TrackId>,  // 3D空间索引
}

// 重识别时仅搜索空间邻近的Lost track
let nearby_lost = self.lost_index.within_radius(obs_position, SEARCH_RADIUS);
```

**2. 自适应分配算法选择（中优先级）**
```rust
fn select_assignment_algorithm(n_tracks: usize, n_obs: usize) -> AssignmentAlg {
    match n_tracks.max(n_obs) {
        n if n <= 10 => AssignmentAlg::Hungarian,  // 最优
        n if n <= 50 => AssignmentAlg::Greedy,     // 快速
        _ => AssignmentAlg::GatingOnly,            // 仅门控，批量处理
    }
}
```

**3. 批量无位置观测处理（中优先级）**
```rust
// 当前：每个无位置obs单独处理
// 优化：批量处理，考虑所有可能的指纹匹配组合
fn batch_vitals_only_matching(&mut self, obs_without_pos: &[DetectionObservation]) {
    // 使用匈牙利算法在zone内匹配
}
```

**4. 预测-验证机制（低优先级）**
```rust
// 重识别后验证预测一致性
fn verify_reidentification(&self, track_idx: usize, obs: &DetectionObservation) -> bool {
    let predicted_pos = self.tracks[track_idx].kalman.position();
    let actual_pos = obs.position.as_ref()?;
    let distance = euclidean_distance(predicted_pos, actual_pos);
    distance < REIDENTIFICATION_VERIFY_THRESHOLD
}
```

**5. 内存优化（低优先级）**
```rust
// 使用对象池减少分配
pub struct SurvivorTracker {
    tracks: Vec<TrackedSurvivor>,
    track_pool: ObjectPool<TrackedSurvivor>,  // 复用终止的track
}

// 延迟加载Survivor实体
pub struct TrackedSurvivor {
    id: TrackId,
    survivor: Option<Survivor>,  // Tentative时延迟创建
    // ...
}
```

**6. 并行处理（低优先级）**
```rust
// 并行计算代价矩阵
let costs: Vec<Vec<f64>> = active_indices
    .par_iter()  // Rayon并行迭代
    .map(|&track_idx| {
        observations.iter().map(|obs| {
            // 计算马氏距离
        }).collect()
    })
    .collect();
```

### 性能特征

| 场景 | 预估耗时 | 瓶颈 |
|------|---------|------|
| 10 tracks, 10 obs | <1ms | 匈牙利算法 |
| 50 tracks, 50 obs | ~5ms | 贪心算法+重识别 |
| 100 tracks, 100 obs | ~20ms | 重识别O(L×O) |
| 大量无位置obs | 额外开销 | 区域匹配循环 |

**目标帧率：** 2Hz (dt=0.5s)
**可用计算时间：** 500ms
**当前性能：** 100目标场景 < 20ms，满足要求

### 测试覆盖分析

当前测试覆盖：
- ✅ 空观测处理
- ✅ 新track生成（birth）
- ✅ miss→Lost转换
- ✅ 重识别流程

建议增加：
- 大规模场景压力测试（100+ tracks）
- 所有position为None的场景
- 时钟异常测试（dt为负或极大值）
- 并发安全测试（如未来支持多线程）
- 内存使用测试（长时间运行）
