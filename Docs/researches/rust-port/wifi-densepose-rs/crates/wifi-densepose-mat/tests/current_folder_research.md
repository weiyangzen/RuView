# WiFi-DensePose MAT Tests 目录深度研究报告

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/tests`  
> **目标文件**: `integration_adr001.rs`  
> **研究执行器**: kimi (k2p5)  
> **研究时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`tests/` 目录位于 `wifi-densepose-mat` crate 根目录下，是该 Mass Casualty Assessment Tool (MAT) 模块的**集成测试套件**。该 crate 实现了基于 WiFi CSI (Channel State Information) 的灾难幸存者检测与定位系统。

### 1.2 核心职责

该测试文件 `integration_adr001.rs` 承担以下关键职责：

1. **端到端管道验证**: 验证从 CSI 数据输入到幸存者检测、分类、分诊的完整数据流
2. **ADR-001 合规性测试**: 确保 WiFi-Mat 灾难响应管道符合架构决策记录 ADR-001 的规范
3. **确定性信号测试**: 使用确定性正弦波信号（非随机数据）验证系统行为的一致性和可重复性
4. **事件存储验证**: 验证领域事件 (Domain Events) 的正确生成和持久化
5. **API 数据验证**: 验证 CSI 数据推送 API 的数据验证逻辑

### 1.3 业务场景

该测试覆盖以下真实灾难响应场景：

- **地震搜救**: 检测被困在瓦砾下的幸存者呼吸信号
- **建筑倒塌**: 通过 WiFi 信号穿透废墟进行生命迹象检测
- **分诊决策**: 根据呼吸模式、心跳、运动状态自动进行 START 协议分诊

---

## 2. 功能点目的

### 2.1 测试功能矩阵

| 测试函数 | 功能目的 | 验证范围 |
|---------|---------|---------|
| `test_detection_pipeline_accepts_deterministic_data` | 验证检测管道接受确定性 CSI 数据 | `DetectionPipeline::add_data()` 数据注入 |
| `test_ensemble_classifier_triage_logic` | 验证集成分类器的分诊逻辑 | `EnsembleClassifier::classify()` 分诊决策 |
| `test_event_store_append_and_query` | 验证事件存储的追加和查询 | `InMemoryEventStore` 事件持久化 |
| `test_disaster_response_with_event_store` | 验证完整灾难响应流程 | `DisasterResponse::with_event_store()` 协调器 |
| `test_push_csi_data_validation` | 验证 CSI 数据输入验证 | `DisasterResponse::push_csi_data()` 数据校验 |
| `test_deterministic_signal_properties` | 验证测试信号的确定性 | `generate_breathing_signal()` 信号生成器 |

### 2.2 关键测试场景详解

#### 2.2.1 分诊逻辑验证 (`test_ensemble_classifier_triage_logic`)

测试覆盖 START 分诊协议的五种状态：

```rust
// 正常呼吸 + 运动 = Minor (Green) - 轻伤
let normal_breathing = VitalSignsReading::new(
    Some(BreathingPattern {
        rate_bpm: 16.0,           // 正常呼吸频率
        pattern_type: BreathingType::Normal,
        amplitude: 0.5,
        regularity: 0.9,
    }),
    None,
    MovementProfile { movement_type: MovementType::Periodic, ... },
);
assert_eq!(result.recommended_triage, TriageStatus::Minor);

// 濒死呼吸 = Immediate (Red) - 需立即救治
let agonal = VitalSignsReading::new(
    Some(BreathingPattern {
        rate_bpm: 6.0,            // 呼吸过慢
        pattern_type: BreathingType::Agonal,  // 濒死呼吸模式
        ...
    }),
    ...
);
assert_eq!(result.recommended_triage, TriageStatus::Immediate);
```

#### 2.2.2 CSI 数据验证 (`test_push_csi_data_validation`)

验证三种边界条件：
- 振幅/相位数组长度不匹配 → 返回错误
- 空数据数组 → 返回错误  
- 有效数据 → 成功接受

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 测试信号生成流程

```rust
fn generate_breathing_signal(sample_rate: f64, duration_secs: f64) -> (Vec<f64>, Vec<f64>) {
    let num_samples = (sample_rate * duration_secs) as usize;
    let breathing_freq = 0.267; // 16 BPM 对应 0.267 Hz

    // 振幅调制: 基础值 0.5 + 正弦变化 0.3
    let amplitudes: Vec<f64> = (0..num_samples)
        .map(|i| {
            let t = i as f64 / sample_rate;
            0.5 + 0.3 * (2.0 * std::f64::consts::PI * breathing_freq * t).sin()
        })
        .collect();

    // 相位调制: 较小幅度变化
    let phases: Vec<f64> = (0..num_samples)
        .map(|i| {
            let t = i as f64 / sample_rate;
            0.2 * (2.0 * std::f64::consts::PI * breathing_freq * t).sin()
        })
        .collect();

    (amplitudes, phases)
}
```

#### 3.1.2 检测管道数据流

```
CSI Data Input
    ↓
DetectionPipeline::add_data(amplitudes, phases)
    ↓
CsiDataBuffer (30秒滑动窗口, parking_lot::RwLock保护)
    ↓
DetectionPipeline::process_zone(zone) [async]
    ↓
├─ BreathingDetector::detect() ──→ BreathingPattern
├─ HeartbeatDetector::detect() ──→ HeartbeatSignature (可选)
└─ MovementClassifier::classify() ──→ MovementProfile
    ↓
VitalSignsReading::new(breathing, heartbeat, movement)
    ↓
EnsembleClassifier::classify()
    ↓
EnsembleResult { confidence, recommended_triage, ... }
```

#### 3.1.3 集成分类器加权算法

```rust
// 权重配置 (EnsembleConfig::default())
let breathing_weight = 0.50;   // 呼吸最重要
let heartbeat_weight = 0.30;   // 心跳次要
let movement_weight = 0.20;    // 运动辅助

// 加权置信度计算
let ensemble_confidence = 
    (breathing_conf * breathing_weight +
     heartbeat_conf * heartbeat_weight +
     movement_conf * movement_weight) / total_weight;
```

#### 3.1.4 分诊决策逻辑

```rust
fn determine_triage(&self, reading: &VitalSignsReading, confidence: f64) -> TriageStatus {
    // 1. 危急模式优先判断 (无视置信度)
    if let Some(ref breathing) = reading.breathing {
        match breathing.pattern_type {
            BreathingType::Agonal | BreathingType::Apnea => 
                return TriageStatus::Immediate,
            _ => {}
        }
        if rate < 10.0 || rate > 30.0 {
            return TriageStatus::Immediate;  // 呼吸过慢/过快
        }
    }

    // 2. 置信度检查
    if confidence < self.config.min_ensemble_confidence {
        return TriageStatus::Unknown;
    }

    // 3. 组合判断
    match (has_breathing, has_movement) {
        (false, false) => TriageStatus::Deceased,
        (false, true) => TriageStatus::Immediate,  // 无呼吸但有运动 = 气道阻塞
        (true, true) => TriageStatus::Minor,       // 正常 + 运动
        (true, false) => TriageStatus::Delayed,    // 正常但无运动
    }
}
```

### 3.2 关键数据结构

#### 3.2.1 CSI 数据缓冲区

```rust
// src/detection/pipeline.rs
pub struct CsiDataBuffer {
    pub amplitudes: Vec<f64>,      // 振幅样本
    pub phases: Vec<f64>,          // 相位样本 (已解卷)
    pub timestamps: Vec<f64>,      // 样本时间戳
    pub sample_rate: f64,          // 采样率 (Hz)
}

impl CsiDataBuffer {
    pub fn has_sufficient_data(&self, min_duration: f64) -> bool {
        self.duration() >= min_duration  // 默认需要 5 秒数据
    }
    
    // 30秒滑动窗口自动清理
    fn maintain_window(&mut self, max_duration: f64) {
        let max_samples = (max_duration * self.sample_rate) as usize;
        if self.amplitudes.len() > max_samples {
            let drain_count = self.amplitudes.len() - max_samples;
            self.amplitudes.drain(0..drain_count);
            self.phases.drain(0..drain_count);
            self.timestamps.drain(0..drain_count);
        }
    }
}
```

#### 3.2.2 生命体征读数

```rust
// src/domain/vital_signs.rs
pub struct VitalSignsReading {
    pub breathing: Option<BreathingPattern>,
    pub heartbeat: Option<HeartbeatSignature>,
    pub movement: MovementProfile,
    pub timestamp: DateTime<Utc>,
    pub confidence: ConfidenceScore,  // 0.0-1.0
}

pub struct BreathingPattern {
    pub rate_bpm: f32,              // 呼吸频率 (次/分钟)
    pub amplitude: f32,             // 信号幅度
    pub regularity: f32,            // 规律性 (0.0-1.0)
    pub pattern_type: BreathingType,
}

pub enum BreathingType {
    Normal,     // 正常
    Shallow,    // 浅呼吸
    Labored,    // 费力呼吸
    Irregular,  // 不规则
    Agonal,     // 濒死呼吸
    Apnea,      // 呼吸暂停
}
```

#### 3.2.3 领域事件枚举

```rust
// src/domain/events.rs
pub enum DomainEvent {
    Detection(DetectionEvent),
    Alert(AlertEvent),
    Zone(ZoneEvent),
    System(SystemEvent),
    Tracking(TrackingEvent),
}

pub enum DetectionEvent {
    SurvivorDetected { survivor_id, zone_id, vital_signs, location, timestamp },
    VitalsUpdated { survivor_id, previous_triage, current_triage, confidence, timestamp },
    TriageStatusChanged { survivor_id, previous, current, reason, timestamp },
    SurvivorLost { survivor_id, last_detection, reason, timestamp },
    SurvivorRescued { survivor_id, rescue_team, timestamp },
    SurvivorDeceased { survivor_id, timestamp },
}
```

### 3.3 协议与接口

#### 3.3.1 EventStore Trait

```rust
// src/domain/events.rs
pub trait EventStore: Send + Sync {
    fn append(&self, event: DomainEvent) -> Result<(), crate::MatError>;
    fn all(&self) -> Result<Vec<DomainEvent>, crate::MatError>;
    fn since(&self, timestamp: DateTime<Utc>) -> Result<Vec<DomainEvent>, crate::MatError>;
    fn for_survivor(&self, survivor_id: &SurvivorId) -> Result<Vec<DomainEvent>, crate::MatError>;
}

// 内存实现 (测试用)
pub struct InMemoryEventStore {
    events: parking_lot::RwLock<Vec<DomainEvent>>,
}
```

#### 3.3.2 检测管道配置

```rust
// src/detection/pipeline.rs
pub struct DetectionConfig {
    pub breathing: BreathingDetectorConfig,
    pub heartbeat: HeartbeatDetectorConfig,
    pub movement: MovementClassifierConfig,
    pub sample_rate: f64,           // 默认 1000.0 Hz
    pub enable_heartbeat: bool,     // 高灵敏度时启用
    pub min_confidence: f64,        // 最小置信度阈值
    pub enable_ml: bool,            // 启用 ML 增强
    pub ml_config: Option<MlDetectionConfig>,
}
```

### 3.4 关键命令

#### 3.4.1 测试执行命令

```bash
# 运行所有集成测试
cargo test --test integration_adr001

# 运行特定测试
cargo test --test integration_adr001 test_ensemble_classifier_triage_logic

# 带输出运行
cargo test --test integration_adr001 -- --nocapture
```

#### 3.4.2 模块依赖图

```
wifi-densepose-mat/tests/integration_adr001.rs
    ↓ uses
wifi_densepose_mat::{
    DisasterConfig, DisasterResponse, DisasterType,      ← src/lib.rs
    DetectionPipeline, DetectionConfig,                   ← src/detection/pipeline.rs
    EnsembleClassifier, EnsembleConfig,                   ← src/detection/ensemble.rs
    InMemoryEventStore, EventStore,                       ← src/domain/events.rs
}
    ↓ uses
wifi_densepose_mat::domain::{
    BreathingPattern, BreathingType, MovementProfile,     ← src/domain/vital_signs.rs
    MovementType, HeartbeatSignature, SignalStrength,
    VitalSignsReading, TriageStatus,                      ← src/domain/triage.rs
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件路径 | 行数 | 职责 | 测试关联 |
|---------|------|------|---------|
| `tests/integration_adr001.rs` | 201 | 集成测试套件 | - |
| `src/lib.rs` | 626 | 库入口，DisasterResponse 协调器 | `test_disaster_response_with_event_store` |
| `src/detection/pipeline.rs` | 471 | 检测管道实现 | `test_detection_pipeline_accepts_deterministic_data` |
| `src/detection/ensemble.rs` | 327 | 集成分类器 | `test_ensemble_classifier_triage_logic` |
| `src/detection/breathing.rs` | 407 | 呼吸检测器 | 信号处理底层 |
| `src/domain/events.rs` | 564 | 领域事件系统 | `test_event_store_append_and_query` |
| `src/domain/vital_signs.rs` | 375 | 生命体征值对象 | 测试数据构造 |
| `src/domain/triage.rs` | 350 | 分诊计算 | 分诊逻辑验证 |
| `src/domain/survivor.rs` | 424 | 幸存者实体 | 领域模型 |
| `src/tracking/tracker.rs` | 815 | 幸存者跟踪器 | 多目标跟踪 |
| `src/api/state.rs` | 291 | API 应用状态 | 事件存储集成 |
| `src/ml/mod.rs` | 690 | ML 增强检测 | 可选 ML 管道 |

### 4.2 关键代码片段

#### 4.2.1 测试中的信号生成器 (行 19-42)

```rust
/// Generate deterministic CSI data simulating a breathing survivor.
///
/// Creates a sinusoidal signal at 0.267 Hz (16 BPM breathing rate)
/// with known amplitude and phase patterns.
fn generate_breathing_signal(sample_rate: f64, duration_secs: f64) -> (Vec<f64>, Vec<f64>) {
    let num_samples = (sample_rate * duration_secs) as usize;
    let breathing_freq = 0.267; // 16 BPM

    let amplitudes: Vec<f64> = (0..num_samples)
        .map(|i| {
            let t = i as f64 / sample_rate;
            0.5 + 0.3 * (2.0 * std::f64::consts::PI * breathing_freq * t).sin()
        })
        .collect();

    let phases: Vec<f64> = (0..num_samples)
        .map(|i| {
            let t = i as f64 / sample_rate;
            0.2 * (2.0 * std::f64::consts::PI * breathing_freq * t).sin()
        })
        .collect();

    (amplitudes, phases)
}
```

#### 4.2.2 集成分类器测试 (行 67-129)

```rust
#[test]
fn test_ensemble_classifier_triage_logic() {
    use wifi_densepose_mat::domain::{
        BreathingPattern, BreathingType, MovementProfile,
        MovementType, HeartbeatSignature, SignalStrength,
        VitalSignsReading, TriageStatus,
    };

    let classifier = EnsembleClassifier::new(EnsembleConfig::default());

    // Normal breathing + movement = Minor (Green)
    let normal_breathing = VitalSignsReading::new(
        Some(BreathingPattern {
            rate_bpm: 16.0,
            pattern_type: BreathingType::Normal,
            amplitude: 0.5,
            regularity: 0.9,
        }),
        None,
        MovementProfile {
            movement_type: MovementType::Periodic,
            intensity: 0.5,
            frequency: 0.3,
            is_voluntary: true,
        },
    );
    let result = classifier.classify(&normal_breathing);
    assert_eq!(result.recommended_triage, TriageStatus::Minor);
    assert!(result.breathing_detected);

    // Agonal breathing = Immediate (Red)
    let agonal = VitalSignsReading::new(
        Some(BreathingPattern {
            rate_bpm: 6.0,
            pattern_type: BreathingType::Agonal,
            amplitude: 0.3,
            regularity: 0.2,
        }),
        None,
        MovementProfile::default(),
    );
    let result = classifier.classify(&agonal);
    assert_eq!(result.recommended_triage, TriageStatus::Immediate);
    // ...
}
```

#### 4.2.3 事件存储测试 (行 131-148)

```rust
#[test]
fn test_event_store_append_and_query() {
    let store = InMemoryEventStore::new();

    // Append a system event
    let event = wifi_densepose_mat::DomainEvent::System(
        wifi_densepose_mat::domain::events::SystemEvent::SystemStarted {
            version: "test-v1".to_string(),
            timestamp: chrono::Utc::now(),
        },
    );

    store.append(event).unwrap();

    let all = store.all().unwrap();
    assert_eq!(all.len(), 1);
    assert_eq!(all[0].event_type(), "SystemStarted");
}
```

---

## 5. 依赖与外部交互

### 5.1 Crate 依赖

```toml
# Cargo.toml [dependencies]
wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
wifi-densepose-signal = { version = "0.3.0", path = "../wifi-densepose-signal" }
wifi-densepose-nn = { version = "0.3.0", path = "../wifi-densepose-nn" }

# Async runtime
tokio = { version = "1.35", features = ["rt", "sync", "time"] }
async-trait = "0.1"

# Web framework
axum = { version = "0.7", features = ["ws"] }

# Math and signal processing
num-complex = "0.4"
ndarray = "0.15"
rustfft = "6.1"

# Time handling
chrono = { version = "0.4", features = ["serde"] }

# Utilities
uuid = { version = "1.6", features = ["v4", "serde"] }
tracing = "0.1"
parking_lot = "0.12"
```

### 5.2 外部硬件依赖

| 硬件 | 用途 | 当前状态 |
|-----|------|---------|
| ESP32 CSI 采集器 | 实时 CSI 数据采集 | 未连接 (ADR-012) |
| Intel 5300 NIC | Linux CSI 采集 | 未连接 (ADR-013) |
| 模拟信号源 | 测试用确定性信号 | 测试中活跃使用 |

### 5.3 可选功能特性

```toml
[features]
default = ["std", "api", "ruvector"]
ruvector = ["dep:ruvector-solver", "dep:ruvector-temporal-tensor"]
serde = ["dep:serde", "chrono/serde", "geo/use-serde"]
portable = ["low-power"]
distributed = ["tokio/sync"]
drone = ["distributed"]
```

### 5.4 测试依赖

```toml
[dev-dependencies]
tokio-test = "0.4"
criterion = { version = "0.5", features = ["html_reports"] }
proptest = "1.4"
approx = "0.5"
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试覆盖风险

| 风险项 | 严重程度 | 描述 |
|-------|---------|------|
| 心跳检测未测试 | 中 | `enable_heartbeat: false` 导致心跳检测路径未覆盖 |
| ML 管道未测试 | 中 | `enable_ml: false` 默认配置下 ML 增强检测未验证 |
| 异步扫描循环未测试 | 高 | `start_scanning()` 的完整异步循环无集成测试 |
| 硬件适配器未测试 | 高 | ESP32/Intel 5300 硬件适配器为模拟实现 |
| WebSocket 实时推送未测试 | 中 | API WebSocket 端点无集成测试覆盖 |

#### 6.1.2 确定性信号局限

```rust
// 当前测试使用理想正弦波
let breathing_freq = 0.267; // 16 BPM

// 风险: 真实 CSI 信号包含:
// - 多径干扰
// - 噪声
// - 频率选择性衰落
// - 其他 WiFi 设备干扰
```

#### 6.1.3 内存事件存储局限

```rust
// InMemoryEventStore 仅适用于测试
pub struct InMemoryEventStore {
    events: parking_lot::RwLock<Vec<DomainEvent>>,
}

// 生产环境需要持久化实现 (PostgreSQL, Redis Streams, etc.)
```

### 6.2 边界条件

#### 6.2.1 数据量边界

| 参数 | 当前值 | 边界行为 |
|-----|-------|---------|
| CSI 缓冲区大小 | 30 秒 | 超过后滑动窗口丢弃旧数据 |
| 最小检测数据 | 5 秒 | 不足时 `process_zone()` 返回 `None` |
| 事件历史 | 100 条/幸存者 | 超过后 FIFO 丢弃 |
| 跟踪器终止清理 | 60 秒 | Terminated 状态 60 秒后移除 |

#### 6.2.2 数值边界

```rust
// 呼吸频率检测范围
pub min_rate_bpm: f32 = 4.0;   // 极低呼吸
pub max_rate_bpm: f32 = 40.0;  // 快速呼吸 (应激状态)

// 置信度阈值
pub min_confidence: f64 = 0.3;  // 低于此值视为无检测

// 分诊临界值
rate < 10.0 || rate > 30.0  → Immediate
```

### 6.3 改进建议

#### 6.3.1 测试增强建议

1. **添加噪声信号测试**
```rust
#[test]
fn test_detection_with_noisy_signal() {
    let (clean_a, clean_p) = generate_breathing_signal(100.0, 10.0);
    let noise: Vec<f64> = (0..clean_a.len())
        .map(|_| rand::random::<f64>() * 0.1)
        .collect();
    let noisy_a: Vec<f64> = clean_a.iter()
        .zip(noise.iter())
        .map(|(a, n)| a + n)
        .collect();
    // 验证在 SNR 降低时仍能检测
}
```

2. **添加并发压力测试**
```rust
#[tokio::test]
async fn test_concurrent_csi_push() {
    let response = Arc::new(DisasterResponse::new(config));
    let mut handles = vec![];
    
    for _ in 0..100 {
        let r = response.clone();
        handles.push(tokio::spawn(async move {
            let (a, p) = generate_breathing_signal(100.0, 1.0);
            r.push_csi_data(&a, &p)
        }));
    }
    // 验证并发安全
}
```

3. **添加 ML 管道测试** (当模型可用时)
```rust
#[test]
#[cfg(feature = "ml-test")]
fn test_ml_enhanced_detection() {
    let ml_config = MlDetectionConfig::cpu()
        .with_vital_model("test-models/vitals.onnx");
    let pipeline = DetectionPipeline::new(
        DetectionConfig::default().with_ml(ml_config)
    );
    // 验证 ML 增强结果
}
```

#### 6.3.2 架构改进建议

| 建议 | 优先级 | 影响 |
|-----|-------|------|
| 添加持久化 EventStore 实现 | 高 | 生产就绪 |
| 实现 CSI 数据回放系统 | 中 | 回归测试 |
| 添加性能基准测试 | 中 | 性能监控 |
| 实现硬件在环测试 | 中 | 真实场景验证 |
| 添加模糊测试 (proptest) | 低 | 边界条件发现 |

#### 6.3.3 代码质量建议

1. **提取测试辅助函数**
```rust
// 当前测试中存在重复的信号生成代码
// 建议提取到 test_helpers 模块
pub mod test_helpers {
    pub fn generate_breathing_signal(rate_bpm: f64, duration: f64) -> (Vec<f64>, Vec<f64>);
    pub fn generate_heartbeat_signal(rate_bpm: f64, duration: f64) -> (Vec<f64>, Vec<f64>);
    pub fn add_gaussian_noise(signal: &[f64], snr_db: f64) -> Vec<f64>;
}
```

2. **添加测试场景 DSL**
```rust
// 提高测试可读性
let scenario = TestScenario::new()
    .with_breathing(16.0, BreathingType::Normal)
    .with_movement(MovementType::Periodic)
    .for_duration(10.0);
    
let result = scenario.run(&classifier);
assert_eq!(result.triage, TriageStatus::Minor);
```

### 6.4 已知限制

1. **信号模拟限制**: 当前测试使用理想正弦波，未模拟多径效应、频率选择性衰落等真实信道特性
2. **硬件抽象**: 硬件适配器 (`integration/hardware_adapter.rs`) 为占位实现，实际 CSI 采集未验证
3. **ML 模型依赖**: 生产级 ML 模型未包含在测试套件中，ML 增强路径依赖外部 ONNX 文件
4. **并发模型**: 测试为单线程，未验证高并发 CSI 数据推送场景

---

## 7. 附录

### 7.1 术语表

| 术语 | 解释 |
|-----|------|
| CSI | Channel State Information，信道状态信息，WiFi 物理层信号度量 |
| MAT | Mass Casualty Assessment Tool，大规模伤亡评估工具 |
| ADR | Architecture Decision Record，架构决策记录 |
| START | Simple Triage and Rapid Treatment，简单分诊快速处理协议 |
| Triage | 分诊，根据伤情优先级分类处理 |
| BPM | Breaths Per Minute，每分钟呼吸次数 |
| FFT | Fast Fourier Transform，快速傅里叶变换 |
| ML | Machine Learning，机器学习 |
| ONNX | Open Neural Network Exchange，开放神经网络交换格式 |

### 7.2 相关 ADR

- **ADR-001**: WiFi-Mat 灾难响应管道架构
- **ADR-012**: ESP32 CSI 采集器集成
- **ADR-013**: Linux WiFi 接口集成
- **ADR-017**: ruvector 时间张量压缩

---

*文档结束*
