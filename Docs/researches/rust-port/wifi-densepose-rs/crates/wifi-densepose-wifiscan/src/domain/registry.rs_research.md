# 研究文档: `registry.rs` — BSSID Registry 聚合根

## 1. 场景与职责

`registry.rs` 实现了 **BSSID Acquisition 有界上下文的聚合根（Aggregate Root）**——`BssidRegistry`。在 DDD 术语中，聚合根是维护领域不变式、封装内部实体/值对象生命周期的核心对象。该文件的职责包括：

1. **BSSID 生命周期管理**：跟踪所有可见 AP 的首次发现、持续观测、过期淘汰
2. **子载波映射维护**：为每个 BSSID 分配稳定的索引（subcarrier index），保证 `MultiApFrame` 向量字段的顺序一致性
3. **在线统计计算**：使用 Welford 算法实时计算每个 BSSID 的均值和方差，无需存储完整历史
4. **帧构造**：将当前 registry 状态转换为 `MultiApFrame`，供下游 pipeline 消费
5. **容量与过期控制**：防止内存无限增长，自动清理长时间未观测到的 BSSID

`BssidRegistry` 是扫描层与信号处理层之间的**状态枢纽**，其设计直接影响多 AP 感知的稳定性和准确性。

## 2. 功能点目的

| 组件 | 核心目的 |
|------|----------|
| **`RunningStats`** | Welford 在线算法实现，O(1) 空间复杂度维护均值和方差，用于检测人体相关的信号波动 |
| **`BssidMeta`** | 静态元数据（SSID、信道、频段、标准、首次观测时间），在 BSSID 生命周期内基本不变 |
| **`BssidEntry`** | 实体对象，封装单个 BSSID 的完整状态：元数据、RSSI 历史 ring buffer、Welford 统计、子载波索引 |
| **`BssidRegistry`** | 聚合根，维护 BSSID 映射表、子载波索引表、容量/过期策略，提供 `update()` 和 `to_multi_ap_frame()` 两个核心操作 |

### 关键设计决策

- **Ring Buffer 容量 128**：存储最近 128 个 RSSI 样本，在 2Hz 采样率下约 64 秒历史，足够 correlator 的 30 帧窗口和 breathing extractor 的 30 秒窗口
- **默认最大 32 个 BSSID**：与 `PipelineConfig::max_bssids` 对齐，保证子载波映射与 pipeline 维度一致
- **默认 30 秒过期**：平衡了环境稳定性（避免频繁重建 subcarrier_map）与响应速度（及时清理消失的 AP）
- **按首次发现时间排序**：subcarrier_map 按 `first_seen` 排序，确保映射的确定性（不因 HashMap 迭代顺序变化）

## 3. 具体技术实现

### 3.1 `RunningStats` — Welford 在线统计

```rust
#[derive(Debug, Clone)]
pub struct RunningStats {
    count: u64,
    mean: f64,
    m2: f64,  // sum of squared differences from mean
}
```

**算法**（Welford's online algorithm）：
```rust
pub fn push(&mut self, value: f64) {
    self.count += 1;
    let delta = value - self.mean;
    self.mean += delta / self.count as f64;
    let delta2 = value - self.mean;
    self.m2 += delta * delta2;
}
```

- **均值**：`mean()` 返回运行均值
- **总体方差**：`variance() = m2 / count`（用于 motion detection，关注整体波动程度）
- **样本方差**：`sample_variance() = m2 / (count - 1)`（Bessel 校正，用于统计推断）

**复杂度**：每次 `push()` O(1) 时间，O(1) 空间。相比存储完整历史再计算，节省大量内存。

### 3.2 `BssidEntry` — BSSID 实体

```rust
pub struct BssidEntry {
    pub id: BssidId,
    pub meta: BssidMeta,
    pub history: VecDeque<f64>,  // ring buffer
    pub stats: RunningStats,
    pub last_seen: Instant,
    pub subcarrier_idx: Option<usize>,
}
```

**构造**（`BssidEntry::new()`）：
- 从首次观测初始化 `RunningStats` 和 `history`
- `subcarrier_idx` 初始为 `None`，由 Registry 在插入后赋值

**记录更新**（`BssidEntry::record()`）：
```rust
fn record(&mut self, obs: &BssidObservation) {
    self.stats.push(obs.rssi_dbm);
    
    if self.history.len() >= Self::DEFAULT_HISTORY_CAPACITY {
        self.history.pop_front();
    }
    self.history.push_back(obs.rssi_dbm);
    
    self.last_seen = obs.timestamp;
    
    // 可变元数据更新（AP 可能切换信道）
    self.meta.channel = obs.channel;
    self.meta.band = obs.band;
    self.meta.radio_type = obs.radio_type;
    if !obs.ssid.is_empty() {
        self.meta.ssid = obs.ssid.clone();
    }
}
```

### 3.3 `BssidRegistry` — 聚合根

```rust
pub struct BssidRegistry {
    entries: HashMap<BssidId, BssidEntry>,
    subcarrier_map: Vec<BssidId>,  // 有序列表，按首次发现时间排序
    max_bssids: usize,
    expiry_secs: u64,
}
```

#### 核心操作：`update()`

```rust
pub fn update(&mut self, observations: &[BssidObservation]) {
    let now = observations.first().map(|o| o.timestamp).unwrap_or(return);
    
    // 1. 更新或插入每个观测到的 BSSID
    for obs in observations {
        if let Some(entry) = self.entries.get_mut(&obs.bssid) {
            entry.record(obs);  // 已有：更新统计和历史
        } else if self.subcarrier_map.len() < self.max_bssids {
            // 新 BSSID：注册并分配索引
            let mut entry = BssidEntry::new(obs);
            let idx = self.subcarrier_map.len();
            entry.subcarrier_idx = Some(idx);
            self.subcarrier_map.push(obs.bssid);
            self.entries.insert(obs.bssid, entry);
        }
        // 容量满时静默忽略新 BSSID
    }
    
    // 2. 清理过期 BSSID
    self.expire(now);
}
```

#### 过期处理：`expire()`

```rust
fn expire(&mut self, now: Instant) {
    let expiry = Duration::from_secs(self.expiry_secs);
    let stale: Vec<BssidId> = self.entries.iter()
        .filter(|(_, e)| now.duration_since(e.last_seen) > expiry)
        .map(|(id, _)| *id)
        .collect();
    
    for id in &stale {
        self.entries.remove(id);
    }
    
    if !stale.is_empty() {
        // 重建 subcarrier_map，保留相对顺序
        self.subcarrier_map.retain(|id| !stale.contains(id));
        // 重新索引
        for (idx, id) in self.subcarrier_map.iter().enumerate() {
            if let Some(entry) = self.entries.get_mut(id) {
                entry.subcarrier_idx = Some(idx);
            }
        }
    }
}
```

**关键不变式**：`subcarrier_map` 的顺序与 `entries[*id].subcarrier_idx` 的值始终保持一致。

#### 帧构造：`to_multi_ap_frame()`

```rust
pub fn to_multi_ap_frame(&self) -> MultiApFrame {
    let n = self.subcarrier_map.len();
    // 预分配等长向量...
    for (idx, bssid_id) in self.subcarrier_map.iter().enumerate() {
        if let Some(entry) = self.entries.get(bssid_id) {
            rssi_dbm[idx] = entry.latest_rssi().unwrap_or(-100.0);
            amplitudes[idx] = BssidObservation::rssi_to_amplitude(latest);
            phases[idx] = (entry.meta.channel as f64 / 48.0) * PI;
            per_bssid_variance[idx] = entry.variance();
            histories.push(entry.history.clone());
        }
    }
    // ...
}
```

#### 采样率估计：`estimate_sample_rate()`

```rust
fn estimate_sample_rate(&self) -> f64 {
    if self.entries.is_empty() { return 2.0; }
    
    for entry in self.entries.values() {
        if entry.stats.count() >= 4 {
            let elapsed = entry.last_seen.duration_since(entry.meta.first_seen).as_secs_f64();
            if elapsed > 0.0 {
                return entry.stats.count() as f64 / elapsed;
            }
        }
    }
    2.0  // fallback
}
```

## 4. 关键代码路径与文件引用

### 内部调用链

```
BssidRegistry::update(observations)
  ├── entries.get_mut() ──► BssidEntry::record(obs)
  │   ├── stats.push(rssi) ──► RunningStats
  │   ├── history.push_back(rssi) ──► VecDeque
  │   └── meta 更新
  ├── BssidEntry::new(obs) ──► 新 BSSID 构造
  └── expire(now)
      ├── entries.remove() ──► HashMap 删除
      ├── subcarrier_map.retain() ──► Vec 过滤
      └── subcarrier_idx 重新赋值

BssidRegistry::to_multi_ap_frame()
  ├── entry.latest_rssi() ──► VecDeque::back()
  ├── BssidObservation::rssi_to_amplitude() ──► [bssid.rs]
  ├── entry.variance() ──► RunningStats::variance()
  ├── entry.history.clone() ──► VecDeque 深拷贝
  └── estimate_sample_rate()
```

### 跨文件依赖

| 被依赖文件 | 使用的类型/方法 |
|-----------|----------------|
| `domain/bssid.rs` | `BssidId`, `BssidObservation`, `BandType`, `RadioType`, `rssi_to_amplitude()` |
| `domain/frame.rs` | `MultiApFrame`（构造目标） |
| `pipeline/orchestrator.rs` | 通过 `MultiApFrame` 间接使用 |
| `adapter/netsh_scanner.rs` | 产出 `Vec<BssidObservation>` 作为 `update()` 输入 |

### 被依赖方

| 引用方 | 引用内容 |
|--------|----------|
| `domain/mod.rs` | `pub use registry::{BssidEntry, BssidMeta, BssidRegistry, RunningStats}` |
| `lib.rs` | `pub use domain::registry::{BssidEntry, BssidMeta, BssidRegistry, RunningStats}` |
| `pipeline/orchestrator.rs` | 通过 `MultiApFrame` 消费 registry 输出 |

## 5. 依赖与外部交互

### 与扫描适配器的交互

```
NetshBssidScanner::scan() ──► Vec<BssidObservation>
                                    │
                                    ▼
                         BssidRegistry::update()
```

适配器负责从平台 API 获取原始扫描数据并转换为 `BssidObservation`，Registry 负责状态维护和生命周期管理。

### 与 Pipeline 的交互

```
BssidRegistry::to_multi_ap_frame() ──► MultiApFrame
                                              │
                                              ▼
                                   WindowsWifiPipeline::process()
                                              │
                                              ▼
                                   EnhancedSensingResult
```

Pipeline 不直接与 Registry 交互，而是通过 `MultiApFrame` 这个不可变快照消费数据。这种解耦设计允许：
- Registry 和 Pipeline 独立演进
- 多个 Pipeline 实例可以消费同一 Registry 的输出
- 便于单元测试（可直接构造 `MultiApFrame` 测试 Pipeline）

### 数据流时序

```
时间 t0:  scan() ──► update(obs_t0) ──► to_multi_ap_frame() ──► process(frame_t0)
时间 t1:  scan() ──► update(obs_t1) ──► to_multi_ap_frame() ──► process(frame_t1)
  ...
```

每个扫描周期产生一帧，Pipeline 逐帧处理。

## 6. 风险、边界与改进建议

### 6.1 风险

| 风险点 | 说明 | 严重程度 |
|--------|------|----------|
| **容量满时静默丢弃** | 当 BSSID 数量超过 `max_bssids` 时，新 BSSID 被静默忽略。这可能导致重要的 body-sensitive AP 被排除在外 | **高** |
| **subcarrier_map 重建开销** | 每次过期清理后重建 subcarrier_map 并重新索引，时间复杂度 O(n)。在高频过期场景（如移动环境）可能成为瓶颈 | 中 |
| **采样率估计不准确** | `estimate_sample_rate()` 仅使用第一个 count≥4 的 entry，若该 BSSID 不稳定则估计偏差大 | 中 |
| **VecDeque 深拷贝** | `to_multi_ap_frame()` 中对每个 BSSID 的 history 执行 clone，32×128×8B = 32KB 每帧 | 中 |
| **过期时间固定** | 30 秒过期时间对所有环境一视同仁，在 AP 密集/稀疏环境可能不适用 | 低 |
| **HashMap 迭代顺序** | `entries.values()` 的迭代顺序不确定，但 `subcarrier_map` 保证输出顺序，不影响正确性 | 低 |

### 6.2 边界条件

| 条件 | 行为 |
|------|------|
| `observations` 为空 | `update()` 立即返回，不修改状态 |
| `max_bssids = 0` | 所有 BSSID 被忽略，registry 始终为空 |
| `expiry_secs = 0` | 所有 BSSID 在下次 `update()` 时被过期（除非在同一批次中重新观测） |
| 唯一 BSSID 过期 | `subcarrier_map` 清空，下次 `to_multi_ap_frame()` 返回空帧 |
| RSSI 历史满 128 | 最旧的样本被 `pop_front()`，保持窗口大小 |
| `count < 2` | `variance()` 返回 0.0（Welford 算法无法计算方差） |

### 6.3 改进建议

1. **智能容量管理（高优先级）**：
   当前容量满时静默丢弃。建议实现基于方差的 eviction 策略：
   ```rust
   // 当容量满时，优先保留高方差（body-sensitive）的 BSSID
   if self.subcarrier_map.len() >= self.max_bssids {
       // 找到方差最低的 BSSID 进行替换
       if let Some((evict_id, _)) = self.entries.iter()
           .min_by(|a, b| a.1.variance().partial_cmp(&b.1.variance()).unwrap()) {
           if entry.variance() > evict_id.variance() {
               // 替换逻辑...
           }
       }
   }
   ```

2. **采样率估计改进**：
   - 使用所有 entry 的采样率中位数而非首个
   - 或记录 `update()` 调用的时间戳，用时间差分计算实际采样间隔

3. **避免 history 深拷贝**：
   - 方案 A：使用 `Arc<VecDeque<f64>>` 共享所有权
   - 方案 B：将 `histories` 从 `MultiApFrame` 中移除，让 correlator 直接访问 registry
   - 方案 C：提供 `to_multi_ap_frame_ref()` 返回借用型帧

4. **自适应过期时间**：
   根据环境动态调整过期时间：
   - AP 密集环境：缩短过期时间，快速响应环境变化
   - AP 稀疏环境：延长过期时间，避免频繁重建映射

5. **添加 BSSID 优先级**：
   为每个 BSSID 添加优先级分数（基于方差、信号强度、稳定性），在容量受限时优先保留高优先级 BSSID。

6. **并发安全**：
   当前 `BssidRegistry` 不是 `Sync` 安全的（虽然内部类型是）。若未来需要多线程共享，考虑添加 `Arc<Mutex<BssidRegistry>>` 包装或设计无锁数据结构。

7. **持久化支持**：
   添加 `serde` feature 支持，允许将 registry 状态序列化到磁盘，实现跨会话的 BSSID 学习。
