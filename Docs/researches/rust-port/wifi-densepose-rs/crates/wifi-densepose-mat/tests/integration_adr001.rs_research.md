# 研究文档: integration_adr001.rs

## 文件信息
- **文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/tests/integration_adr001.rs`
- **文件类型**: Rust 集成测试
- **所属 Crate**: `wifi-densepose-mat` (Mass Casualty Assessment Tool)
- **研究范围**: ADR-001 WiFi-Mat 灾难响应流水线集成测试

---

## 1. 场景与职责

### 1.1 测试目标
该文件是 **ADR-001 (Architecture Decision Record 001)** 的集成测试实现，验证 WiFi-Mat 灾难响应系统的完整数据流水线。ADR-001 定义了基于 WiFi CSI (Channel State Information) 的灾难幸存者检测与分类架构。

### 1.2 核心职责
1. **端到端流水线验证**: 从 CSI 数据输入到分类结果输出的完整链路
2. **确定性测试**: 使用非随机的合成正弦波信号，确保测试结果可重复
3. **组件集成验证**: 验证 DetectionPipeline、EnsembleClassifier、EventStore 等核心组件的协同工作
4. **数据验证**: 验证 CSI 数据格式校验（长度匹配、非空检查）

### 1.3 适用场景
- 地震、建筑倒塌、雪崩等灾难现场的幸存者检测
- 基于 WiFi 信号的生命体征监测（呼吸、心跳、运动）
- 灾难响应中的 START 分诊协议自动化

---

## 2. 功能点目的

### 2.1 测试函数清单

| 测试函数 | 目的 | 验证场景 |
|---------|------|---------|
| `test_detection_pipeline_accepts_deterministic_data` | 验证检测流水线可接收确定性数据 | CSI 数据输入、缓冲存储 |
| `test_ensemble_classifier_triage_logic` | 验证集成分类器的分诊逻辑 | START 协议分诊决策 |
| `test_event_store_append_and_query` | 验证事件存储的追加和查询 | 领域事件持久化 |
| `test_disaster_response_with_event_store` | 验证完整灾难响应流程 | 端到端集成 |
| `test_push_csi_data_validation` | 验证 CSI 数据校验逻辑 | 错误处理、边界条件 |
| `test_deterministic_signal_properties` | 验证测试信号的确定性 | 测试基础设施 |

### 2.2 功能点详细说明

#### 2.2.1 呼吸信号生成 (`generate_breathing_signal`)
```rust
fn generate_breathing_signal(sample_rate: f64, duration_secs: f64) -> (Vec<f64>, Vec<f64>)
```
- **功能**: 生成模拟呼吸的确定性正弦波信号
- **参数**: 
  - 采样率 (Hz): 通常为 100.0 或 1000.0
  - 持续时间 (秒): 生成样本的时间长度
- **信号特征**:
  - 呼吸频率: 0.267 Hz (16 BPM - 每分钟呼吸次数)
  - 振幅调制: `0.5 + 0.3 * sin(...)`，模拟呼吸强度变化
  - 相位调制: `0.2 * sin(...)`，模拟相位变化
- **确定性保证**: 相同的输入参数总是产生相同的输出序列

#### 2.2.2 分诊逻辑验证
测试覆盖 START 分诊协议的五种状态：

| 分诊状态 | 颜色 | 触发条件 | 测试用例 |
|---------|------|---------|---------|
| `Immediate` (紧急) | 红 | 濒死呼吸、呼吸暂停、呼吸率<10或>30 | 呼吸率 6 BPM + Agonal 模式 |
| `Delayed` (延迟) | 黄 | 正常呼吸 + 无运动 | 呼吸率 14 BPM + 心跳 72 BPM |
| `Minor` (轻微) | 绿 | 正常呼吸 + 主动运动 | 呼吸率 16 BPM + 周期性运动 |
| `Deceased` (死亡) | 黑 | 无生命体征 | 无呼吸 + 无运动 |
| `Unknown` (未知) | 灰 | 置信度不足 | 低置信度输入 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CSI 数据处理流水线
```
CSI 数据输入 (amplitudes[], phases[])
    ↓
DetectionPipeline::add_data() → CsiDataBuffer 存储
    ↓
DetectionPipeline::process_zone() 触发处理
    ↓
├─ BreathingDetector::detect() → FFT 频谱分析 → 呼吸模式
├─ HeartbeatDetector::detect() → 微多普勒分析 → 心跳特征
└─ MovementClassifier::classify() → 方差/自相关分析 → 运动类型
    ↓
VitalSignsReading 聚合结果
    ↓
EnsembleClassifier::classify() → 加权投票 → 分诊建议
    ↓
DomainEvent 生成 → EventStore 持久化
```

#### 3.1.2 呼吸检测算法 (`BreathingDetector`)
1. **FFT 频谱计算**: 使用 `rustfft` 库进行快速傅里叶变换
2. **频率范围过滤**: 0.1-0.67 Hz (6-40 BPM)
3. **峰值检测**: 在有效频率范围内寻找主导频率
4. **模式分类**: 基于呼吸率和规律性分类为 Normal/Shallow/Labored/Irregular/Agonal/Apnea
5. **置信度计算**: `amplitude * regularity`

#### 3.1.3 心跳检测算法 (`HeartbeatDetector`)
1. **呼吸信号滤除**: 使用陷波滤波器去除呼吸频率及其谐波
2. **高通滤波**: 保留 0.8 Hz 以上频率（心跳范围）
3. **微多普勒谱分析**: Blackman 窗 FFT 提高频率分辨率
4. **心率变异性估计**: 通过谱峰宽度计算 HRV

#### 3.1.4 运动分类算法 (`MovementClassifier`)
1. **信号统计**: 计算方差、最大变化率
2. **周期性检测**: 自相关分析计算周期性得分
3. **运动类型判定**:
   - `Gross`: 大幅度运动（肢体、躯干）
   - `Fine`: 细微运动（手指、头部）
   - `Tremor`: 不自主震颤
   - `Periodic`: 周期性运动（与呼吸相关）
   - `None`: 无显著运动

### 3.2 关键数据结构

#### 3.2.1 CSI 数据缓冲 (`CsiDataBuffer`)
```rust
pub struct CsiDataBuffer {
    pub amplitudes: Vec<f64>,    // 幅度样本
    pub phases: Vec<f64>,        // 相位样本（解卷绕）
    pub timestamps: Vec<f64>,    // 采样时间戳
    pub sample_rate: f64,        // 采样率 (Hz)
}
```
- **数据保留策略**: 仅保留最近 30 秒数据
- **最小分析窗口**: 5 秒

#### 3.2.2 生命体征读数 (`VitalSignsReading`)
```rust
pub struct VitalSignsReading {
    pub breathing: Option<BreathingPattern>,    // 呼吸模式
    pub heartbeat: Option<HeartbeatSignature>,  // 心跳特征
    pub movement: MovementProfile,              // 运动概况
    pub timestamp: DateTime<Utc>,               // 时间戳
    pub confidence: ConfidenceScore,            // 综合置信度 (0.0-1.0)
}
```

#### 3.2.3 集成分类器配置 (`EnsembleConfig`)
```rust
pub struct EnsembleConfig {
    pub breathing_weight: f64,      // 0.50 (默认)
    pub heartbeat_weight: f64,      // 0.30 (默认)
    pub movement_weight: f64,       // 0.20 (默认)
    pub min_ensemble_confidence: f64, // 0.3 (默认)
}
```

#### 3.2.4 领域事件枚举 (`DomainEvent`)
```rust
pub enum DomainEvent {
    Detection(DetectionEvent),  // 检测相关事件
    Alert(AlertEvent),          // 警报相关事件
    Zone(ZoneEvent),            // 扫描区域事件
    System(SystemEvent),        // 系统级事件
    Tracking(TrackingEvent),    // 跟踪相关事件
}
```

### 3.3 协议与接口

#### 3.3.1 EventStore  trait 定义
```rust
pub trait EventStore: Send + Sync {
    fn append(&self, event: DomainEvent) -> Result<(), MatError>;
    fn all(&self) -> Result<Vec<DomainEvent>, MatError>;
    fn since(&self, timestamp: DateTime<Utc>) -> Result<Vec<DomainEvent>, MatError>;
    fn for_survivor(&self, survivor_id: &SurvivorId) -> Result<Vec<DomainEvent>, MatError>;
}
```

#### 3.3.2 InMemoryEventStore 实现
- 使用 `parking_lot::RwLock<Vec<DomainEvent>>` 实现线程安全
- 内存存储，适用于测试和短期运行场景
- 支持时间范围查询和幸存者关联查询

---

## 4. 关键代码路径与文件引用

### 4.1 被测代码路径

| 测试点 | 被测代码文件 | 关键函数/结构 |
|-------|-------------|--------------|
| 检测流水线 | `src/detection/pipeline.rs` | `DetectionPipeline::new()`, `add_data()`, `process_zone()` |
| 集成分类器 | `src/detection/ensemble.rs` | `EnsembleClassifier::classify()`, `determine_triage()` |
| 事件存储 | `src/domain/events.rs` | `InMemoryEventStore`, `EventStore` trait |
| 灾难响应 | `src/lib.rs` | `DisasterResponse::new()`, `push_csi_data()`, `with_event_store()` |
| 生命体征 | `src/domain/vital_signs.rs` | `VitalSignsReading::new()`, `BreathingPattern`, `HeartbeatSignature` |
| 分诊状态 | `src/domain/triage.rs` | `TriageStatus`, `TriageCalculator::calculate()` |
| 呼吸检测 | `src/detection/breathing.rs` | `BreathingDetector::detect()` |
| 心跳检测 | `src/detection/heartbeat.rs` | `HeartbeatDetector::detect()` |
| 运动分类 | `src/detection/movement.rs` | `MovementClassifier::classify()` |

### 4.2 核心调用链

```
test_detection_pipeline_accepts_deterministic_data
    └── DetectionPipeline::new(config)
        └── CsiDataBuffer::new(sample_rate)
    └── DetectionPipeline::add_data(amplitudes, phases)
        └── CsiDataBuffer::add_samples()

test_ensemble_classifier_triage_logic
    └── EnsembleClassifier::new(config)
    └── EnsembleClassifier::classify(vital_signs)
        ├── 提取各信号置信度
        ├── 加权计算集成置信度
        └── determine_triage() → START 协议逻辑

test_event_store_append_and_query
    └── InMemoryEventStore::new()
    └── EventStore::append(event)
    └── EventStore::all()

test_disaster_response_with_event_store
    └── DisasterResponse::with_event_store(config, event_store)
    └── DisasterResponse::push_csi_data()
        └── DetectionPipeline::add_data()

test_push_csi_data_validation
    └── DisasterResponse::push_csi_data()
        ├── 长度匹配校验
        └── 非空校验
```

---

## 5. 依赖与外部交互

### 5.1 Crate 依赖

#### 5.1.1 工作空间依赖
```toml
wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
wifi-densepose-signal = { version = "0.3.0", path = "../wifi-densepose-signal" }
wifi-densepose-nn = { version = "0.3.0", path = "../wifi-densepose-nn" }
```

#### 5.1.2 外部库依赖
| 库 | 用途 | 版本 |
|---|------|------|
| `tokio` | 异步运行时 | 1.35 |
| `chrono` | 时间处理 | 0.4 |
| `rustfft` | FFT 频谱分析 | 6.1 |
| `ndarray` | 数值数组 | 0.15 |
| `parking_lot` | 同步原语 | 0.12 |
| `uuid` | 唯一标识符 | 1.6 |
| `geo` | 地理坐标 | 0.27 |

### 5.2 特征标志 (Feature Flags)

| 特征 | 说明 | 依赖 |
|-----|------|------|
| `default` | 默认特征: `["std", "api", "ruvector"]` | - |
| `ruvector` | 启用 ruvector 压缩缓冲区 | `ruvector-solver`, `ruvector-temporal-tensor` |
| `api` | 启用 REST API 和序列化 | `serde`, `chrono/serde` |
| `serde` | 启用序列化支持 | `serde`, `serde_json` |
| `portable` | 低功耗便携模式 | `low-power` |
| `distributed` | 分布式模式 | `tokio/sync` |
| `drone` | 无人机部署模式 | `distributed` |

### 5.3 开发依赖
- `tokio-test`: 异步测试支持
- `criterion`: 基准测试框架
- `proptest`: 属性测试
- `approx`: 浮点数近似比较

---

## 6. 风险、边界与改进建议

### 6.1 潜在风险

#### 6.1.1 测试覆盖风险
| 风险项 | 严重程度 | 说明 |
|-------|---------|------|
| 无真实硬件 CSI 数据测试 | 中 | 测试仅使用合成正弦波，未验证真实 WiFi CSI 数据处理能力 |
| 无并发压力测试 | 中 | 缺少多线程/高并发场景下的流水线稳定性测试 |
| 无长时间运行测试 | 低 | 缺少内存泄漏和缓冲区溢出防护验证 |
| ML 增强检测未测试 | 中 | `enable_ml` 路径在集成测试中未覆盖 |

#### 6.1.2 代码实现风险
1. **硬编码阈值**: 呼吸率阈值 (10 BPM, 30 BPM) 和置信度阈值 (0.3) 为硬编码，未针对不同灾难类型自适应调整
2. **时区依赖**: 使用 `chrono::Utc::now()`，测试在跨时区执行时可能产生不一致的时间戳
3. **浮点精度**: `test_deterministic_signal_properties` 使用 `1e-15` 精度阈值，在不同架构上可能失败

### 6.2 边界条件

#### 6.2.1 已处理边界
- 空 CSI 数据数组 → 返回错误
- 幅度/相位长度不匹配 → 返回错误
- 不足 5 秒数据 → `process_zone()` 返回 `None`
- 超过 30 秒数据 → 自动丢弃旧数据

#### 6.2.2 未处理边界
- 极高采样率 (>10kHz) 的内存消耗
- 超长持续时间 (>1小时) 的事件存储增长
- 极端信号噪声比下的检测稳定性

### 6.3 改进建议

#### 6.3.1 测试增强
1. **添加模糊测试**: 使用 `proptest` 生成随机但有效的 CSI 数据模式
   ```rust
   use proptest::prelude::*;
   
   proptest! {
       #[test]
       fn test_pipeline_never_panics(data in prop::collection::vec(any::<f64>(), 100..10000)) {
           // 验证流水线在任意输入下不 panic
       }
   }
   ```

2. **添加并发测试**: 验证多线程环境下的数据竞争安全性
   ```rust
   #[tokio::test]
   async fn test_concurrent_csi_data_push() {
       // 多个任务同时推送 CSI 数据
   }
   ```

3. **添加性能基准**: 使用 `criterion` 测量检测延迟
   ```rust
   fn bench_detection_pipeline(c: &mut Criterion) {
       c.bench_function("process_zone", |b| {
           b.iter(|| pipeline.process_zone(&zone))
       });
   }
   ```

#### 6.3.2 代码改进
1. **配置外部化**: 将硬编码阈值移至 `DetectionConfig`
   ```rust
   pub struct DetectionConfig {
       pub critical_breathing_rate_low: f64,  // 替代硬编码 10.0
       pub critical_breathing_rate_high: f64, // 替代硬编码 30.0
   }
   ```

2. **添加可观测性**: 在关键路径添加 `tracing` 日志
   ```rust
   tracing::debug!(
       sample_count = amplitudes.len(),
       sample_rate = self.config.sample_rate,
       "CSI data added to pipeline"
   );
   ```

3. **内存优化**: 考虑使用环形缓冲区替代 `Vec::drain` 操作
   ```rust
   pub struct RingBuffer<T> {
       buffer: Vec<T>,
       head: usize,
       capacity: usize,
   }
   ```

#### 6.3.3 架构改进
1. **事件存储持久化**: 当前 `InMemoryEventStore` 仅适用于测试，生产环境应实现基于文件或数据库的持久化存储
2. **流式处理**: 当前实现使用轮询模式 (`scan_cycle`)，可考虑改为事件驱动架构
3. **配置热更新**: 支持运行时动态调整检测参数而无需重启服务

---

## 7. 附录

### 7.1 相关 ADR 参考
- **ADR-001**: WiFi-Mat 灾难响应流水线架构 (本测试目标)
- **ADR-017**: ruvector 时间张量压缩集成 (影响 `CompressedBreathingBuffer`)

### 7.2 测试执行命令
```bash
# 运行本测试文件
cd rust-port/wifi-densepose-rs/crates/wifi-densepose-mat
cargo test --test integration_adr001

# 运行所有测试
cargo test

# 启用 ruvector 特性测试
cargo test --features ruvector

# 运行基准测试
cargo bench
```

### 7.3 版本信息
- Crate 版本: 0.3.0
- Rust Edition: 2021
- 最后更新: 基于代码库当前状态 (2026-04-05)
