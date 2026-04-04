# cross_room.rs 深度研究文档

## 场景与职责

`cross_room.rs` 实现 RuView 系统的**跨房间身份连续性**功能（ADR-030 Tier 5）。该模块维护人员身份在多房间部署中的持久性，无需光学传感器即可实现无缝跟踪。

### 核心应用场景
1. **多房间跟踪**：人员在不同房间间移动时保持身份一致
2. **智能家居**：跨房间行为分析、健康监测
3. **安防监控**：无盲区身份追踪
4. **医疗监护**：病人在病房、走廊、休息室间的连续监测

### 核心设计思想
- **电磁指纹**：每个房间有独特的 128 维 AETHER 静态 CSI 特征
- **出口-入口匹配**：通过 embedding 相似度匹配跨房间转移
- **时间约束**：60 秒内跨房间转移才被视为同一人员
- **不可变审计**：转移图是追加式（append-only），支持事后审计

### 关键不变式
1. 跨房间匹配需要：余弦相似度 > 0.80 **且** 时间间隔 < 60s
2. 转移图是追加式的（不可变审计追踪）
3. 不存储图像数据，仅存储 128 维 embedding 和结构事件
4. 最大支持 100 个房间

---

## 功能点目的

### 1. 房间电磁指纹 (Room Fingerprinting)
**目的**：为每个房间建立唯一的电磁特征签名

- 128 维 AETHER embedding 表示房间静态 CSI 特征
- 用于区分不同房间环境
- 支持房间识别和验证

### 2. 出口事件记录 (Exit Event Recording)
**目的**：捕获人员离开房间时的状态

- 记录人员 embedding（128 维）
- 记录房间 ID 和 track ID
- 记录时间戳
- 标记为未匹配状态

### 3. 入口事件匹配 (Entry Event Matching)
**目的**：将新房间的人员与近期出口关联

**匹配算法**：
1. 遍历所有未匹配的出口事件
2. 排除同一房间的出口
3. 检查时间约束（< 60s）
4. 计算出口与入口 embedding 的余弦相似度
5. 选择相似度最高且 > 0.80 的匹配

### 4. 转移图维护 (Transition Graph)
**目的**：维护不可变的人员流动记录

- 追加式存储所有成功匹配
- 记录：人员 ID、源房间、目标房间、相似度、时间间隔
- 支持按人员 ID 或房间对查询

---

## 具体技术实现

### 关键数据结构

```rust
/// 跨房间错误类型
#[derive(Debug, thiserror::Error)]
pub enum CrossRoomError {
    #[error("Maximum rooms exceeded: limit is {max}")]
    MaxRoomsExceeded { max: usize },
    
    #[error("Unknown room ID: {0}")]
    UnknownRoom(u64),
    
    #[error("Embedding dimension mismatch: expected {expected}, got {got}")]
    EmbeddingDimensionMismatch { expected: usize, got: usize },
    
    #[error("Temporal gap {gap_s:.1}s exceeds maximum {max_s:.1}s")]
    TemporalGapExceeded { gap_s: f64, max_s: f64 },
}

/// 跨房间配置
#[derive(Debug, Clone)]
pub struct CrossRoomConfig {
    pub embedding_dim: usize,      // 嵌入维度（通常 128）
    pub min_similarity: f32,       // 最小余弦相似度（默认 0.80）
    pub max_gap_s: f64,            // 最大时间间隔（默认 60s）
    pub max_rooms: usize,          // 最大房间数（默认 100）
    pub max_pending_exits: usize,  // 最大待处理出口数（默认 200）
}

/// 房间电磁指纹
#[derive(Debug, Clone)]
pub struct RoomFingerprint {
    pub room_id: u64,
    pub embedding: Vec<f32>,       // 128 维 AETHER embedding
    pub computed_at_us: u64,       // 计算时间戳
    pub node_count: usize,         // 贡献节点数
}

/// 出口事件
#[derive(Debug, Clone)]
pub struct ExitEvent {
    pub embedding: Vec<f32>,       // 人员 embedding
    pub room_id: u64,
    pub track_id: u64,
    pub timestamp_us: u64,
    pub matched: bool,             // 是否已匹配
}

/// 入口事件
#[derive(Debug, Clone)]
pub struct EntryEvent {
    pub embedding: Vec<f32>,
    pub room_id: u64,
    pub track_id: u64,
    pub timestamp_us: u64,
}

/// 转移事件（不可变记录）
#[derive(Debug, Clone)]
pub struct TransitionEvent {
    pub person_id: u64,            // 跨房间统一人员 ID
    pub from_room: u64,
    pub to_room: u64,
    pub exit_track_id: u64,
    pub entry_track_id: u64,
    pub similarity: f32,           // 余弦相似度
    pub gap_s: f64,                // 时间间隔（秒）
    pub timestamp_us: u64,         // 转移时间戳
}

/// 匹配结果
#[derive(Debug, Clone)]
pub struct MatchResult {
    pub matched: bool,
    pub transition: Option<TransitionEvent>,
    pub candidates_checked: usize, // 检查的候选数
    pub best_similarity: f32,      // 最佳相似度（即使未匹配）
}

/// 跨房间跟踪器
#[derive(Debug)]
pub struct CrossRoomTracker {
    config: CrossRoomConfig,
    rooms: Vec<RoomFingerprint>,           // 房间指纹索引
    pending_exits: Vec<ExitEvent>,         // 待处理出口
    transitions: Vec<TransitionEvent>,     // 不可变转移日志
    next_person_id: u64,                   // 人员 ID 生成器
}
```

### 核心算法流程

#### 1. 跟踪器初始化
```rust
pub fn new(config: CrossRoomConfig) -> Self {
    Self {
        config,
        rooms: Vec::new(),
        pending_exits: Vec::new(),
        transitions: Vec::new(),
        next_person_id: 1,
    }
}
```

#### 2. 房间注册
```rust
pub fn register_room(&mut self, fingerprint: RoomFingerprint) 
    -> Result<(), CrossRoomError> {
    // 1. 检查房间数限制
    if self.rooms.len() >= self.config.max_rooms {
        return Err(CrossRoomError::MaxRoomsExceeded { ... });
    }
    
    // 2. 检查 embedding 维度
    if fingerprint.embedding.len() != self.config.embedding_dim {
        return Err(CrossRoomError::EmbeddingDimensionMismatch { ... });
    }
    
    // 3. 更新或添加房间指纹
    if let Some(existing) = self.rooms.iter_mut().find(|r| r.room_id == fingerprint.room_id) {
        *existing = fingerprint;  // 更新现有指纹
    } else {
        self.rooms.push(fingerprint);  // 添加新房间
    }
    Ok(())
}
```

#### 3. 出口事件记录
```rust
pub fn record_exit(&mut self, event: ExitEvent) -> Result<(), CrossRoomError> {
    // 1. 维度检查
    if event.embedding.len() != self.config.embedding_dim {
        return Err(CrossRoomError::EmbeddingDimensionMismatch { ... });
    }
    
    // 2. 容量管理：FIFO 淘汰
    if self.pending_exits.len() >= self.config.max_pending_exits {
        self.pending_exits.remove(0);
    }
    
    // 3. 添加事件
    self.pending_exits.push(event);
    Ok(())
}
```

#### 4. 入口事件匹配（核心算法）
```rust
pub fn match_entry(&mut self, entry: &EntryEvent) 
    -> Result<MatchResult, CrossRoomError> {
    // 1. 维度检查
    if entry.embedding.len() != self.config.embedding_dim {
        return Err(CrossRoomError::EmbeddingDimensionMismatch { ... });
    }

    let mut best_idx: Option<usize> = None;
    let mut best_sim: f32 = -1.0;
    let mut candidates_checked = 0;

    // 2. 遍历所有待处理出口
    for (idx, exit) in self.pending_exits.iter().enumerate() {
        // 2.1 跳过已匹配或同房间出口
        if exit.matched || exit.room_id == entry.room_id {
            continue;
        }

        // 2.2 时间约束检查
        let gap_us = entry.timestamp_us.saturating_sub(exit.timestamp_us);
        let gap_s = gap_us as f64 / 1_000_000.0;
        if gap_s > self.config.max_gap_s {
            continue;
        }

        candidates_checked += 1;

        // 2.3 计算余弦相似度
        let sim = cosine_similarity_f32(&exit.embedding, &entry.embedding);
        if sim > best_sim {
            best_sim = sim;
            if sim >= self.config.min_similarity {
                best_idx = Some(idx);
            }
        }
    }

    // 3. 创建转移记录
    if let Some(idx) = best_idx {
        let exit = &self.pending_exits[idx];
        let person_id = self.next_person_id;
        self.next_person_id += 1;

        let transition = TransitionEvent {
            person_id,
            from_room: exit.room_id,
            to_room: entry.room_id,
            exit_track_id: exit.track_id,
            entry_track_id: entry.track_id,
            similarity: best_sim,
            gap_s,
            timestamp_us: entry.timestamp_us,
        };

        // 3.1 标记出口为已匹配
        self.pending_exits[idx].matched = true;
        
        // 3.2 追加到转移日志
        self.transitions.push(transition.clone());

        Ok(MatchResult {
            matched: true,
            transition: Some(transition),
            candidates_checked,
            best_similarity: best_sim,
        })
    } else {
        Ok(MatchResult {
            matched: false,
            transition: None,
            candidates_checked,
            best_similarity: if best_sim >= 0.0 { best_sim } else { 0.0 },
        })
    }
}
```

#### 5. 余弦相似度计算
```rust
fn cosine_similarity_f32(a: &[f32], b: &[f32]) -> f32 {
    let dot: f32 = a.iter().zip(b.iter()).map(|(x, y)| x * y).sum();
    let norm_a: f32 = a.iter().map(|x| x * x).sum::<f32>().sqrt();
    let norm_b: f32 = b.iter().map(|x| x * x).sum::<f32>().sqrt();
    let denom = norm_a * norm_b;
    
    if denom < 1e-9 {
        0.0  // 避免除零
    } else {
        dot / denom
    }
}
```

#### 6. 过期出口清理
```rust
pub fn expire_exits(&mut self, current_us: u64) {
    let max_gap_us = (self.config.max_gap_s * 1_000_000.0) as u64;
    self.pending_exits.retain(|exit| {
        !exit.matched && current_us.saturating_sub(exit.timestamp_us) <= max_gap_us
    });
}
```

---

## 关键代码路径与文件引用

### 文件内关键函数

| 函数 | 行号 | 职责 |
|------|------|------|
| `CrossRoomTracker::new` | 182-192 | 跟踪器初始化 |
| `register_room` | 195-218 | 房间指纹注册 |
| `record_exit` | 221-234 | 出口事件记录 |
| `match_entry` | 240-314 | 入口事件匹配（核心） |
| `expire_exits` | 317-322 | 过期出口清理 |
| `cosine_similarity_f32` | 362-372 | 余弦相似度计算 |
| `transitions_for_person` | 340-345 | 查询人员转移历史 |
| `transitions_between` | 348-353 | 查询房间间转移 |
| `room_fingerprint` | 356-358 | 获取房间指纹 |

### 默认配置值

```rust
impl Default for CrossRoomConfig {
    fn default() -> Self {
        Self {
            embedding_dim: 128,
            min_similarity: 0.80,    // 余弦相似度阈值
            max_gap_s: 60.0,         // 60 秒时间窗口
            max_rooms: 100,
            max_pending_exits: 200,  // 约 200 人同时转移
        }
    }
}
```

### 查询接口

```rust
// 获取人员所有转移记录
pub fn transitions_for_person(&self, person_id: u64) -> Vec<&TransitionEvent>;

// 获取两房间间转移记录
pub fn transitions_between(&self, from_room: u64, to_room: u64) -> Vec<&TransitionEvent>;

// 获取房间指纹
pub fn room_fingerprint(&self, room_id: u64) -> Option<&RoomFingerprint>;

// 统计信息
pub fn room_count(&self) -> usize;
pub fn pending_exit_count(&self) -> usize;
pub fn transition_count(&self) -> usize;
```

---

## 依赖与外部交互

### 模块依赖图
```
cross_room.rs
├── thiserror (错误处理)
└── mod.rs (被导出为 ADR-030 Tier 5)
    └── 与 pose_tracker.rs 协作
        └── 获取 track embedding
```

### 与 pose_tracker.rs 的交互
```rust
// pose_tracker.rs 提供 track embedding
pub struct PoseTrack {
    pub track_id: TrackId,
    pub aether_embedding: Vec<f32>,  // 128 维
    // ...
}

// 使用示例
fn on_track_lost(track: &PoseTrack, room_id: u64) {
    let exit = ExitEvent {
        embedding: track.aether_embedding.clone(),
        room_id,
        track_id: track.track_id.0,
        timestamp_us: current_time(),
        matched: false,
    };
    cross_room_tracker.record_exit(exit).unwrap();
}

fn on_new_track(track: &PoseTrack, room_id: u64) {
    let entry = EntryEvent {
        embedding: track.aether_embedding.clone(),
        room_id,
        track_id: track.track_id.0,
        timestamp_us: current_time(),
    };
    let result = cross_room_tracker.match_entry(&entry).unwrap();
    if result.matched {
        // 关联到跨房间 person_id
        track.set_person_id(result.transition.unwrap().person_id);
    }
}
```

### 与 AETHER 的集成
```rust
//! # References
//! - ADR-030 Tier 5: Cross-Room Identity Continuity
//! 
//! Each room is fingerprinted as a 128-dim AETHER embedding
```

### 测试覆盖

| 测试 | 行号 | 验证内容 |
|------|------|---------|
| `test_tracker_creation` | 421-426 | 初始化状态 |
| `test_register_room` | 429-436 | 房间注册 |
| `test_max_rooms_exceeded` | 439-455 | 房间数限制 |
| `test_successful_cross_room_match` | 458-478 | 成功匹配流程 |
| `test_no_match_different_person` | 481-494 | 不同人员不匹配 |
| `test_no_match_temporal_gap_exceeded` | 497-509 | 超时检测 |
| `test_no_match_same_room` | 512-524 | 同房间不匹配 |
| `test_expire_exits` | 527-542 | 过期清理 |
| `test_transition_log_immutable` | 545-565 | 转移日志追加 |
| `test_transitions_between_rooms` | 568-593 | 房间间查询 |
| `test_embedding_dimension_mismatch` | 596-610 | 维度检查 |
| `test_cosine_similarity_*` | 613-625 | 相似度计算 |

---

## 风险、边界与改进建议

### 已知风险

1. **相似度阈值敏感性**
   - `min_similarity = 0.80` 可能在以下情况失效：
     - 人员快速移动导致 embedding 变化
     - 不同房间间姿态差异大
     - 相似体型人员混淆

2. **时间窗口限制**
   - `max_gap_s = 60s` 对以下场景不足：
     - 大型建筑中远距离房间转移
     - 人员在走廊停留较久
     - 电梯等待时间

3. **内存增长**
   - `transitions` 向量无限增长
   - 长期运行可能占用大量内存
   - 需要持久化和清理策略

4. **ID 生成器溢出**
   - `next_person_id` 使用 `u64`，理论上不会溢出
   - 但重启后从 1 开始，可能与历史数据冲突

5. **无反馈机制**
   - 匹配错误无法自动纠正
   - 需要人工审核和修正机制

### 边界条件

| 边界 | 处理 |
|------|------|
| embedding 维度不匹配 | 返回 `EmbeddingDimensionMismatch` 错误 |
| 房间数超限 | 返回 `MaxRoomsExceeded` 错误 |
| 出口缓冲区满 | FIFO 淘汰最旧事件 |
| 无匹配候选 | 返回 `matched: false` |
| 分母接近零 | 余弦相似度返回 0.0 |
| 时间戳回退 | 使用 `saturating_sub` 避免溢出 |

### 改进建议

1. **自适应相似度阈值**
   ```rust
   pub struct AdaptiveSimilarity {
       base_threshold: f32,
       
       pub fn adjust(&mut self, recent_matches: &[MatchResult]) {
           // 根据近期匹配质量动态调整阈值
           // 高误报率 → 提高阈值
           // 高漏报率 → 降低阈值
       }
   }
   ```

2. **多因素匹配**
   ```rust
   pub struct MultiFactorMatcher {
       embedding_weight: f32,
       gait_weight: f32,
       height_weight: f32,
       
       pub fn match_score(&self, exit: &ExitEvent, entry: &EntryEvent) -> f32 {
           // 结合多种特征提高匹配准确性
           let embedding_sim = cosine_similarity(&exit.embedding, &entry.embedding);
           let gait_sim = compare_gait_features(exit.gait_sig, entry.gait_sig);
           // ...
       }
   }
   ```

3. **图优化匹配**
   ```rust
   pub fn global_match_optimization(&mut self) {
       // 使用全局信息优化匹配
       // 例如：如果 A→B 匹配，B→C 匹配，则 A→C 应该也匹配
       // 检测并解决循环不一致
   }
   ```

4. **持久化与恢复**
   ```rust
   impl CrossRoomTracker {
       pub fn save_to_disk(&self, path: &Path) -> Result<(), Error>;
       pub fn load_from_disk(path: &Path) -> Result<Self, Error>;
       
       // 支持从上次状态恢复
       // 保留 person_id 连续性
   }
   ```

5. **增量 ID 生成**
   ```rust
   pub struct PersistentIdGenerator {
       last_id: u64,
       persist_path: PathBuf,
       
       pub fn next(&mut self) -> u64 {
           self.last_id += 1;
           self.persist();  // 持久化到磁盘
           self.last_id
       }
   }
   ```

6. **匹配置信度**
   ```rust
   pub struct MatchResult {
       pub matched: bool,
       pub confidence: f32,           // 新增：置信度分数
       pub alternative_matches: Vec<(usize, f32)>, // 次优候选
       // ...
   }
   ```

7. **时间窗口自适应**
   ```rust
   pub fn adaptive_time_window(&self, room_distance: f32) -> f64 {
       // 根据房间距离动态调整时间窗口
       // 远距离房间给予更长转移时间
       base_window + room_distance * factor
   }
   ```

8. **隐私增强**
   ```rust
   // 差分隐私保护 embedding
   pub fn privatize_embedding(embedding: &mut [f32], epsilon: f32) {
       // 添加 calibrated noise
       // 防止从 embedding 反推个人身份
   }
   ```

### 性能考虑

| 操作 | 复杂度 | 说明 |
|------|--------|------|
| `record_exit` | O(1) | 均摊（可能触发 FIFO 淘汰） |
| `match_entry` | O(n) | n = pending_exits 数量（默认最大 200） |
| `expire_exits` | O(n) | 线性扫描 |
| `transitions_for_person` | O(m) | m = transitions 数量 |
| 内存占用 | O(n + m) | pending_exits + transitions |

### 扩展性考虑
- 100 房间 × 200 待处理出口 = 20,000 出口事件
- 假设每人每天转移 10 次，100 人 = 1000 转移/天
- 一年约 365,000 转移记录
- 建议定期归档历史转移数据
