# 研究文档: `frame.rs` — 多 AP 帧值对象

## 1. 场景与职责

`frame.rs` 定义了 **`MultiApFrame`** 结构体，它是 BSSID Acquisition 有界上下文与 Signal Intelligence Pipeline（Bounded Context 2，ADR-022）之间的**核心数据契约**。该类型的职责是：

- 在单个时间点上聚合所有被追踪 BSSID 的观测数据
- 为下游 8 阶段 pipeline 提供统一的多维伪-CSI（pseudo-CSI）输入格式
- 替代传统单-RSSI 感知方案，利用多 AP 的空间多样性提升感知精度

`MultiApFrame` 是 `BssidRegistry::to_multi_ap_frame()` 的产出物，也是 `WindowsWifiPipeline::process()` 的输入。它架起了**扫描层**与**信号处理层**之间的桥梁。

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| **多维向量字段** (`rssi_dbm`, `amplitudes`, `phases`, `per_bssid_variance`, `histories`) | 将 registry 中分散的 BSSID 观测数据对齐到统一的子载波索引空间，使 pipeline 能以数组/向量方式批量处理 |
| **`is_sufficient()`** | 前置校验：确保当前帧有足够多的 BSSID 满足多 AP 感知的最低要求（由 `PipelineConfig::min_bssids` 控制） |
| **`max_amplitude()`** | 提供信号强度上限指标，可用于动态阈值调整或质量评估 |
| **`mean_rssi()`** | 计算平均 RSSI，供 quality gate 的 drift detection 使用 |
| **`total_variance()`** | 汇总所有 BSSID 的方差，作为环境变化程度的宏观指标，与人体存在/运动相关 |
| **`sample_rate_hz`** | 标注有效采样率，使 breathing extractor 等时域算法能正确设置滤波器参数 |

### 设计哲学

`MultiApFrame` 采用**预分配等长向量**的设计：所有字段长度均为 `bssid_count`，通过 `subcarrier_map` 的索引顺序保证一一对应。这种设计使 pipeline 各阶段可以用简单的数组索引访问数据，避免 HashMap 查找开销。

## 3. 具体技术实现

### 3.1 数据结构

```rust
#[derive(Debug, Clone)]
pub struct MultiApFrame {
    pub bssid_count: usize,
    pub rssi_dbm: Vec<f64>,           // 最新 RSSI，每 BSSID 一个
    pub amplitudes: Vec<f64>,         // 线性幅度 = 10^((rssi+100)/20)
    pub phases: Vec<f64>,             // 伪相位 = (channel/48)*PI
    pub per_bssid_variance: Vec<f64>, // Welford 方差
    pub histories: Vec<VecDeque<f64>>, // 每 BSSID 的 RSSI 历史（ring buffer）
    pub sample_rate_hz: f64,          // 有效采样率估计
    pub timestamp: Instant,           // 帧构造时间
}
```

### 3.2 构造流程（在 `BssidRegistry::to_multi_ap_frame()` 中）

```rust
pub fn to_multi_ap_frame(&self) -> MultiApFrame {
    let n = self.subcarrier_map.len();
    // 预分配等长向量
    let mut rssi_dbm = vec![0.0_f64; n];
    let mut amplitudes = vec![0.0_f64; n];
    let mut phases = vec![0.0_f64; n];
    let mut per_bssid_variance = vec![0.0_f64; n];
    let mut histories: Vec<VecDeque<f64>> = Vec::with_capacity(n);

    for (idx, bssid_id) in self.subcarrier_map.iter().enumerate() {
        if let Some(entry) = self.entries.get(bssid_id) {
            let latest = entry.latest_rssi().unwrap_or(-100.0);
            rssi_dbm[idx] = latest;
            amplitudes[idx] = BssidObservation::rssi_to_amplitude(latest);
            phases[idx] = (entry.meta.channel as f64 / 48.0) * std::f64::consts::PI;
            per_bssid_variance[idx] = entry.variance();
            histories.push(entry.history.clone());
        } else {
            histories.push(VecDeque::new());
        }
    }
    // ...
}
```

### 3.3 统计方法实现

```rust
pub fn is_sufficient(&self, min_bssids: usize) -> bool {
    self.bssid_count >= min_bssids
}

pub fn max_amplitude(&self) -> f64 {
    self.amplitudes.iter().copied().fold(0.0_f64, f64::max)
}

pub fn mean_rssi(&self) -> f64 {
    if self.rssi_dbm.is_empty() { return f64::NEG_INFINITY; }
    self.rssi_dbm.iter().sum::<f64>() / self.rssi_dbm.len() as f64
}

pub fn total_variance(&self) -> f64 {
    self.per_bssid_variance.iter().sum()
}
```

### 3.4 采样率估计

采样率由 `BssidRegistry::estimate_sample_rate()` 计算：
- 默认 2.0 Hz（Tier 1 netsh 扫描速率）
- 若有足够历史（≥4 个样本），用 `count / elapsed_time` 计算实际速率
- 回退到 2.0 Hz

## 4. 关键代码路径与文件引用

### 本文件内部

```
make_frame() [test helper]
  └── 构造 MultiApFrame 实例用于单元测试
```

### 跨文件调用链

```
BssidRegistry::to_multi_ap_frame() [registry.rs:346-380]
  ├── entry.latest_rssi() ──► 取最新 RSSI
  ├── BssidObservation::rssi_to_amplitude() ──► [bssid.rs:202-204]
  ├── entry.variance() ──► RunningStats::variance() [registry.rs:194-196]
  ├── entry.history.clone() ──► VecDeque<f64> 深拷贝
  └── estimate_sample_rate() ──► 计算有效采样率

WindowsWifiPipeline::process() [orchestrator.rs]
  ├── frame.is_sufficient(config.min_bssids)
  ├── frame.amplitudes ──► 转换为 f32 供 pipeline 使用
  ├── frame.mean_rssi() ──► quality gate drift detection
  └── frame.bssid_count ──► 结果元数据

QualityGate::evaluate() [quality_gate.rs]
  └── frame.mean_rssi() ──► RSSI drift 基线比较
```

### 被依赖的类型

| 类型 | 来源文件 | 用途 |
|------|----------|------|
| `BssidObservation::rssi_to_amplitude()` | `bssid.rs` | 幅度转换 |
| `BssidEntry::latest_rssi()` | `registry.rs` | 获取最新 RSSI |
| `BssidEntry::variance()` | `registry.rs` | 获取 Welford 方差 |
| `BssidEntry::history` | `registry.rs` | 克隆历史数据 |

## 5. 依赖与外部交互

### 与 Pipeline 的交互

`MultiApFrame` 是 `WindowsWifiPipeline::process()` 的唯一输入：

```rust
pub fn process(&mut self, frame: &MultiApFrame) -> EnhancedSensingResult {
    let n = frame.bssid_count;
    let amps_f32: Vec<f32> = frame.amplitudes.iter().map(|&a| a as f32).collect();
    
    // Stage 1: PredictiveGate::gate(&amps_f32)
    // Stage 2: AttentionWeighter::weight()
    // Stage 3: BssidCorrelator::update(&amps_f32)
    // Stage 4: MultiApMotionEstimator::estimate()
    // Stage 5: CoarseBreathingExtractor::extract()
    // Stage 6: QualityGate::evaluate(n, frame.mean_rssi(), ...)
    // Stage 7: FingerprintMatcher::classify(&amps_f32)
}
```

### 与 Registry 的交互

`BssidRegistry` 维护 `subcarrier_map`（`Vec<BssidId>`），保证 BSSID 到索引的**稳定映射**。`to_multi_ap_frame()` 按此映射顺序填充 `MultiApFrame` 的向量字段。这种设计的关键约束是：**一旦 BSSID 被分配索引，其位置在 subcarrier_map 重建前保持不变**。

### 数据流总览

```
Scan Adapter ──► Vec<BssidObservation>
                    │
                    ▼
            BssidRegistry::update()
                    │
                    ▼
            BssidRegistry::to_multi_ap_frame()
                    │
                    ▼
            MultiApFrame ──► WindowsWifiPipeline::process()
                                    │
                                    ▼
                            EnhancedSensingResult
```

## 6. 风险、边界与改进建议

### 6.1 风险

| 风险点 | 说明 | 严重程度 |
|--------|------|----------|
| `histories` 的深拷贝开销 | `to_multi_ap_frame()` 中对每个 BSSID 的 `VecDeque` 执行 `clone()`，当 BSSID 数量多（32 个）且历史长（128 样本）时，每次帧构造复制 4096 个 f64（32KB），在高频场景可能成为瓶颈 | 中 |
| `phases` 的范围溢出 | 同 `bssid.rs` 中的 `pseudo_phase()` 问题：5GHz 信道（36-177）会产生超出 π 的相位值 | 中 |
| 空帧处理不一致 | `mean_rssi()` 返回 `NEG_INFINITY`，但 `max_amplitude()` 返回 `0.0`，`total_variance()` 返回 `0.0`。调用方需要分别处理这些边界 | 低 |
| `sample_rate_hz` 估计精度 | `estimate_sample_rate()` 仅使用第一个有足够历史的 entry，若该 BSSID 不稳定（时隐时现），采样率估计可能偏差较大 | 中 |
| f64→f32 精度损失 | `orchestrator.rs` 中将 `amplitudes` 从 f64 转为 f32 供 pipeline 使用，对于大动态范围信号（-100 dBm ~ -30 dBm，幅度 1.0 ~ 316.2）f32 精度足够，但文档应明确说明 | 低 |

### 6.2 边界条件

| 条件 | 行为 |
|------|------|
| `bssid_count = 0` | `is_sufficient(any)` → `false`; `max_amplitude()` → `0.0`; `mean_rssi()` → `NEG_INFINITY`; `total_variance()` → `0.0` |
| `bssid_count < min_bssids` | Pipeline 返回 `make_empty_result()`（verdict = Deny） |
| `histories` 包含空 `VecDeque` | 由 `to_multi_ap_frame()` 中 `entries.get()` 失败时产生，correlator 会将其视为无历史数据（`pearson_r` 返回 0.0） |
| `sample_rate_hz = 2.0` | 默认值，对应 Tier 1 netsh 扫描速率 |

### 6.3 改进建议

1. **优化 `histories` 拷贝**：考虑使用引用或 `Arc<VecDeque<f64>>` 共享历史数据，避免每次帧构造时的深拷贝。或者将 `histories` 从 `MultiApFrame` 中移出，让 correlator 直接从 registry 读取。

2. **统一空帧行为**：建议添加 `is_empty()` 方法，并在所有统计方法中保持一致的空值处理策略（如统一返回 `Option<f64>`）。

3. **采样率估计改进**：
   - 使用中位数而非首个 entry 的采样率
   - 添加时间戳差分法：记录最近两次 `to_multi_ap_frame()` 调用的时间间隔
   - 考虑将采样率作为配置参数而非动态估计

4. **添加帧元数据**：当前 `timestamp` 是帧构造时间而非扫描时间。建议添加 `scan_timestamp` 字段，记录最近一次扫描的时间，使采样率计算更准确。

5. **考虑不可变借用优化**：`process(&mut self, frame: &MultiApFrame)` 中 `frame` 是不可变引用，但内部数据被多次遍历。若未来需要零拷贝处理，可考虑将 `MultiApFrame` 设计为 `&[f64]` 视图而非拥有型结构体。

6. **相位范围修正**：配合 `bssid.rs` 的改进，修正 `phases` 的计算公式，确保所有频段都在 `[0, π]` 范围内。
