# pipeline.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`pipeline.rs` 是 WiFi-DensePose MAT 系统中**检测流水线模块**的实现，位于 `wifi-densepose-mat` crate 的 `detection` 模块内。该模块是检测子系统的**编排层**，负责协调多个检测器（呼吸、心跳、运动）的执行，管理 CSI 数据缓冲区，并可选集成 ML 增强检测。

### 1.2 核心职责
- **数据缓冲管理**：维护 CSI 幅度和相位数据的循环缓冲区
- **多检测器编排**：协调呼吸、心跳、运动检测器的执行顺序和数据传递
- **ML 增强集成**：可选集成机器学习模型进行检测结果增强
- **配置管理**：支持从灾难配置动态生成检测配置
- **实时处理**：支持异步处理和实时数据流

### 1.3 业务场景
在灾难救援场景中，检测流水线需要：
1. **连续数据摄入**：从硬件适配器（ESP32、Intel 5300 等）持续接收 CSI 数据
2. **多维度检测**：同时运行多个检测算法，提高检测可靠性
3. **智能增强**：在高灵敏度模式下启用 ML 模型提升检测精度
4. **资源管理**：限制缓冲区大小，避免内存无限增长

---

## 2. 功能点目的

### 2.1 检测配置 (DetectionConfig)
```rust
pub struct DetectionConfig {
    pub breathing: BreathingDetectorConfig,
    pub heartbeat: HeartbeatDetectorConfig,
    pub movement: MovementClassifierConfig,
    pub sample_rate: f64,           // 默认 1000.0 Hz
    pub enable_heartbeat: bool,     // 默认 false
    pub min_confidence: f64,        // 默认 0.3
    pub enable_ml: bool,            // 默认 false
    pub ml_config: Option<MlDetectionConfig>,
}
```

**设计意图**：
- 统一配置所有检测器的参数
- 心跳检测默认禁用（计算开销大，仅在需要时启用）
- 支持 ML 增强的可选集成
- 提供从 DisasterConfig 转换的便捷方法

### 2.2 CSI 数据缓冲区 (CsiDataBuffer)
```rust
pub struct CsiDataBuffer {
    pub amplitudes: Vec<f64>,
    pub phases: Vec<f64>,
    pub timestamps: Vec<f64>,
    pub sample_rate: f64,
}
```

**设计意图**：
- 统一存储 CSI 数据的三要素：幅度、相位、时间戳
- 支持动态样本添加和容量管理
- 提供数据充足性检查（最小持续时间）

### 2.3 生命体征检测 Trait (VitalSignsDetector)
```rust
pub trait VitalSignsDetector: Send + Sync {
    fn detect(&self, csi_data: &CsiDataBuffer) -> Option<VitalSignsReading>;
}
```

**设计意图**：
- 定义检测器的标准接口
- `Send + Sync` 约束支持多线程环境
- 便于实现不同的检测策略（传统信号处理、ML 模型等）

### 2.4 检测流水线 (DetectionPipeline)
```rust
pub struct DetectionPipeline {
    config: DetectionConfig,
    breathing_detector: BreathingDetector,
    heartbeat_detector: HeartbeatDetector,
    movement_classifier: MovementClassifier,
    data_buffer: parking_lot::RwLock<CsiDataBuffer>,
    ml_pipeline: Option<MlDetectionPipeline>,
}
```

**设计意图**：
- 聚合所有检测器实例
- 使用 `RwLock` 支持并发读/独占写
- 可选 ML 流水线支持智能增强

---

## 3. 具体技术实现

### 3.1 配置转换逻辑

```rust
impl DetectionConfig {
    pub fn from_disaster_config(config: &DisasterConfig) -> Self {
        let mut detection_config = Self::default();

        // 根据灵敏度调整阈值
        // 灵敏度越高 → 阈值越低（更容易检测）
        detection_config.breathing.confidence_threshold = (1.0 - config.sensitivity) as f32 * 0.5;
        detection_config.heartbeat.confidence_threshold = (1.0 - config.sensitivity) as f32 * 0.5;
        detection_config.min_confidence = 1.0 - config.sensitivity * 0.7;

        // 高灵敏度模式启用心跳检测
        detection_config.enable_heartbeat = config.sensitivity > 0.7;

        detection_config
    }
}
```

**转换公式分析**：

| 灵敏度 | breathing/heartbeat 阈值 | min_confidence | enable_heartbeat |
|-------|-------------------------|----------------|------------------|
| 0.5 | 0.25 | 0.65 | false |
| 0.7 | 0.15 | 0.51 | false |
| 0.8 | 0.10 | 0.44 | true |
| 0.9 | 0.05 | 0.37 | true |
| 1.0 | 0.00 | 0.30 | true |

**设计原理**：
- 阈值与灵敏度呈反比：高灵敏度 = 低阈值 = 更容易触发检测
- 心跳检测在灵敏度 > 0.7 时启用，平衡检测能力与计算开销

### 3.2 数据缓冲区管理

```rust
impl CsiDataBuffer {
    pub fn add_samples(&mut self, amplitudes: &[f64], phases: &[f64]) {
        self.amplitudes.extend(amplitudes);
        self.phases.extend(phases);

        // 自动生成时间戳
        let start = self.timestamps.last().copied().unwrap_or(0.0);
        let dt = 1.0 / self.sample_rate;
        for i in 0..amplitudes.len() {
            self.timestamps.push(start + (i + 1) as f64 * dt);
        }
    }

    pub fn has_sufficient_data(&self, min_duration: f64) -> bool {
        self.duration() >= min_duration
    }
}
```

**时间戳生成逻辑**：
- 基于采样率和样本索引计算相对时间
- 支持连续追加，自动延续时间序列
- 假设均匀采样，无抖动补偿

### 3.3 流水线检测流程

```rust
fn detect_from_buffer(
    &self,
    buffer: &CsiDataBuffer,
    _zone: &ScanZone,
) -> Result<Option<VitalSignsReading>, MatError> {
    // 1. 呼吸检测（幅度数据）
    let breathing = self.breathing_detector.detect(
        &buffer.amplitudes,
        buffer.sample_rate,
    );

    // 2. 心跳检测（相位数据，可选）
    let heartbeat = if self.config.enable_heartbeat {
        let breathing_rate = breathing.as_ref().map(|b| b.rate_bpm as f64);
        self.heartbeat_detector.detect(
            &buffer.phases,
            buffer.sample_rate,
            breathing_rate,  // 用于呼吸谐波滤除
        )
    } else {
        None
    };

    // 3. 运动分类（幅度数据）
    let movement = self.movement_classifier.classify(
        &buffer.amplitudes,
        buffer.sample_rate,
    );

    // 4. 综合判断
    if breathing.is_none() && heartbeat.is_none() 
        && movement.movement_type == MovementType::None {
        return Ok(None);
    }

    Ok(Some(VitalSignsReading::new(breathing, heartbeat, movement)))
}
```

**执行顺序设计**：
1. **呼吸优先**：呼吸检测先执行，其结果被传递给心跳检测器用于谐波滤除
2. **心跳可选**：仅在启用时执行，避免不必要的计算
3. **运动独立**：运动检测独立于前两者，使用幅度数据
4. **综合判断**：任一信号检测到即产生结果

### 3.4 异步区域处理

```rust
pub async fn process_zone(&self, zone: &ScanZone) -> Result<Option<VitalSignsReading>, MatError> {
    let buffer = self.data_buffer.read();

    // 检查数据充足性（至少5秒）
    if !buffer.has_sufficient_data(5.0) {
        return Ok(None);
    }

    // 传统检测
    let reading = self.detect_from_buffer(&buffer, zone)?;

    // ML 增强（如果启用且就绪）
    let enhanced_reading = if self.config.enable_ml && self.ml_ready() {
        self.enhance_with_ml(reading, &buffer).await?
    } else {
        reading
    };

    // 置信度过滤
    if let Some(ref r) = enhanced_reading {
        if r.confidence.value() < self.config.min_confidence {
            return Ok(None);
        }
    }

    Ok(enhanced_reading)
}
```

**异步设计要点**：
- 使用 `parking_lot::RwLock` 支持同步读锁
- ML 增强使用 `await`，支持异步模型推理
- 5秒数据要求确保足够的信号分析窗口

### 3.5 ML 增强逻辑

```rust
async fn enhance_with_ml(
    &self,
    traditional_reading: Option<VitalSignsReading>,
    buffer: &CsiDataBuffer,
) -> Result<Option<VitalSignsReading>, MatError> {
    let ml_pipeline = match &self.ml_pipeline {
        Some(ml) => ml,
        None => return Ok(traditional_reading),
    };

    let ml_result = ml_pipeline.process(buffer).await?;

    if let Some(ref ml_vital) = ml_result.vital_classification {
        if let Some(vital_reading) = ml_vital.to_vital_signs_reading() {
            // 置信度比较策略
            if let Some(ref traditional) = traditional_reading {
                if ml_result.overall_confidence() > traditional.confidence.value() as f32 {
                    return Ok(Some(vital_reading));
                }
            } else {
                // 传统检测无结果，使用 ML 结果
                return Ok(Some(vital_reading));
            }
        }
    }

    Ok(traditional_reading)
}
```

**融合策略**：
- **置信度优先**：ML 结果置信度高于传统结果时采用 ML
- **互补策略**：传统检测失败时，ML 作为后备
- **保守策略**：ML 不降低传统检测的可靠性

### 3.6 数据缓冲区循环管理

```rust
pub fn add_data(&self, amplitudes: &[f64], phases: &[f64]) {
    let mut buffer = self.data_buffer.write();
    buffer.add_samples(amplitudes, phases);

    // 保留最近30秒数据
    let max_samples = (30.0 * self.config.sample_rate) as usize;
    if buffer.amplitudes.len() > max_samples {
        let drain_count = buffer.amplitudes.len() - max_samples;
        buffer.amplitudes.drain(0..drain_count);
        buffer.phases.drain(0..drain_count);
        buffer.timestamps.drain(0..drain_count);
    }
}
```

**内存管理策略**：
- 固定 30 秒滑动窗口
- 超出时从头部删除旧数据
- 假设 1000Hz 采样率，30秒 = 30,000 样本/通道
- 双精度浮点：30,000 × 8 bytes × 2 (幅度+相位) ≈ 480 KB/区域

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
DisasterResponse::scan_cycle() [lib.rs:451]
    ├── detection_pipeline.process_zone(zone).await [本文件:195]
    │   ├── data_buffer.read()
    │   ├── has_sufficient_data(5.0)
    │   ├── detect_from_buffer() [本文件:289]
    │   │   ├── breathing_detector.detect() [breathing.rs:138]
    │   │   ├── heartbeat_detector.detect() [heartbeat.rs:140] (可选)
    │   │   └── movement_classifier.classify() [movement.rs:46]
    │   ├── enhance_with_ml().await [本文件:227] (可选)
    │   └── 置信度检查
    └── ensemble_classifier.classify()
```

### 4.2 模块依赖

```rust
// 本文件导入
crate::domain::{ScanZone, VitalSignsReading};
crate::ml::{MlDetectionConfig, MlDetectionPipeline, MlDetectionResult};
crate::{DisasterConfig, MatError};
super::{
    BreathingDetector, BreathingDetectorConfig,
    HeartbeatDetector, HeartbeatDetectorConfig,
    MovementClassifier, MovementClassifierConfig,
};
```

### 4.3 测试覆盖

```rust
#[cfg(test)]
mod tests {
    // 创建测试缓冲区（模拟10秒呼吸信号）
    fn create_test_buffer() -> CsiDataBuffer
    
    // 流水线创建测试
    fn test_pipeline_creation()
    
    // 缓冲区功能测试
    fn test_csi_buffer()
    
    // 生命体征检测测试
    fn test_vital_signs_detection()
    
    // 灾难配置转换测试
    fn test_config_from_disaster_config()
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 路径 | 用途 |
|---------|------|------|
| domain | domain/mod.rs | ScanZone, VitalSignsReading |
| ml | ml/mod.rs | MlDetectionConfig, MlDetectionPipeline |
| breathing | breathing.rs | BreathingDetector |
| heartbeat | heartbeat.rs | HeartbeatDetector |
| movement | movement.rs | MovementClassifier |

### 5.2 外部 crate 依赖

| crate | 用途 |
|-------|------|
| parking_lot | RwLock（更高效的同步原语） |
| async_trait | 异步 trait 支持（通过 ml 模块） |

### 5.3 调用方

| 调用方 | 路径 | 调用方式 |
|-------|------|---------|
| DisasterResponse | lib.rs:467 | detection_pipeline.process_zone(zone).await |
| DisasterResponse | lib.rs:358 | detection_pipeline.add_data(amplitudes, phases) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：缓冲区锁竞争
**问题**：`add_data` 使用写锁，`process_zone` 使用读锁，高频数据摄入可能导致锁竞争。

**当前实现**：
```rust
pub fn add_data(&self, amplitudes: &[f64], phases: &[f64]) {
    let mut buffer = self.data_buffer.write(); // 独占锁
    // ...
}

pub async fn process_zone(&self, zone: &ScanZone) -> Result<...> {
    let buffer = self.data_buffer.read(); // 共享锁
    // ...
}
```

**分析**：
- `parking_lot::RwLock` 性能优于标准库
- 但高频写入（1000Hz）与周期性读取（每5秒）仍可能冲突

**建议改进**：
```rust
// 使用双缓冲区或环形缓冲区避免锁竞争
pub struct DetectionPipeline {
    // ...
    data_buffer: Arc<RwLock<CsiDataBuffer>>,
    pending_samples: Mutex<Vec<(Vec<f64>, Vec<f64>)>>, // 批量处理
}

impl DetectionPipeline {
    pub fn add_data(&self, amplitudes: &[f64], phases: &[f64]) {
        let mut pending = self.pending_samples.lock();
        pending.push((amplitudes.to_vec(), phases.to_vec()));
        
        // 批量刷新到主缓冲区
        if pending.len() > 100 {
            self.flush_pending();
        }
    }
}
```

#### 风险 2：数据不足时的静默失败
**问题**：`process_zone` 在数据不足时返回 `Ok(None)`，调用方难以区分"数据不足"和"无检测"。

**当前实现**：
```rust
if !buffer.has_sufficient_data(5.0) {
    return Ok(None); // 与检测失败相同
}
```

**建议改进**：
```rust
pub enum DetectionResult {
    Detected(VitalSignsReading),
    NoDetection,           // 数据充足但无生命体征
    InsufficientData(f64), // 数据不足，返回当前持续时间
    Error(MatError),
}

pub async fn process_zone(&self, zone: &ScanZone) -> DetectionResult {
    // ...
    if !buffer.has_sufficient_data(5.0) {
        return DetectionResult::InsufficientData(buffer.duration());
    }
    // ...
}
```

#### 风险 3：ML 增强的延迟问题
**问题**：ML 模型推理可能引入显著延迟，影响实时性。

**当前实现**：
```rust
let ml_result = ml_pipeline.process(buffer).await?;
```

**建议改进**：
```rust
// 异步 ML 处理，不阻塞主检测流程
async fn enhance_with_ml(
    &self,
    traditional_reading: Option<VitalSignsReading>,
    buffer: &CsiDataBuffer,
) -> Result<Option<VitalSignsReading>, MatError> {
    // 使用超时机制
    match tokio::time::timeout(
        Duration::from_millis(100),
        ml_pipeline.process(buffer)
    ).await {
        Ok(Ok(ml_result)) => { /* 融合结果 */ }
        Ok(Err(e)) => { /* ML 错误，使用传统结果 */ }
        Err(_) => { /* 超时，使用传统结果 */ }
    }
}
```

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|---------|---------|---------|
| 缓冲区为空 | has_sufficient_data 返回 false | 合理 |
| 幅度/相位长度不匹配 | add_samples 不检查 | 可能导致数据错位 |
| sample_rate = 0 | 时间戳计算除零 | panic |
| 30秒窗口边界 | 恰好删除30秒前数据 | 可能丢失关键历史 |
| ML 模型未就绪 | ml_ready() 返回 false，跳过增强 | 合理降级 |

### 6.3 改进建议

#### 建议 1：添加数据质量检查
```rust
pub fn add_data(&self, amplitudes: &[f64], phases: &[f64]) -> Result<(), MatError> {
    if amplitudes.len() != phases.len() {
        return Err(MatError::Detection(
            "Amplitude and phase length mismatch".into()
        ));
    }
    
    // 检查异常值
    if has_outliers(amplitudes) {
        log::warn!("Detected outliers in CSI data");
    }
    
    // ...
}
```

#### 建议 2：自适应窗口大小
```rust
impl DetectionConfig {
    pub fn adaptive_window(&self, snr: f64) -> usize {
        // 低 SNR 时增加窗口大小以提高检测可靠性
        if snr < 10.0 {
            self.window_size * 2
        } else {
            self.window_size
        }
    }
}
```

#### 建议 3：多区域并行处理
```rust
pub async fn process_zones(&self, zones: &[ScanZone]) -> Vec<(ScanZoneId, Option<VitalSignsReading>)> {
    futures::future::join_all(
        zones.iter().map(|z| async move {
            (z.id().clone(), self.process_zone(z).await)
        })
    ).await
}
```

#### 建议 4：检测历史跟踪
```rust
pub struct DetectionPipeline {
    // ...
    detection_history: Arc<RwLock<VecDeque<DetectionRecord>>>,
}

struct DetectionRecord {
    timestamp: DateTime<Utc>,
    zone_id: ScanZoneId,
    result: Option<VitalSignsReading>,
    confidence: f64,
}
```

#### 建议 5：配置热更新
```rust
impl DetectionPipeline {
    pub fn update_config(&mut self, config: DetectionConfig) {
        // 原子性更新配置
        let old_config = std::mem::replace(&mut self.config, config);
        
        // 重新初始化变化的检测器
        if config.breathing != old_config.breathing {
            self.breathing_detector = BreathingDetector::new(config.breathing.clone());
        }
        // ...
    }
}
```

### 6.4 测试缺口

当前测试覆盖：
- ✅ 流水线创建
- ✅ 缓冲区基本功能
- ✅ 生命体征检测流程
- ✅ 配置转换

缺失测试：
1. 并发安全测试（多线程 add_data + process_zone）
2. 内存限制测试（30秒窗口强制执行）
3. ML 增强路径测试（需要 mock ML 模型）
4. 错误处理测试（各种错误路径）
5. 性能基准测试（端到端延迟）
6. 长时运行稳定性测试

---

## 7. 总结

`pipeline.rs` 是 WiFi-DensePose MAT 检测子系统的核心编排组件，负责协调多个检测器、管理数据流、并集成 ML 增强。其设计体现了以下架构原则：

1. **模块化**：各检测器独立实现，通过统一接口集成
2. **可配置性**：支持从灾难配置动态调整检测参数
3. **可扩展性**：ML 增强作为可选组件，不影响核心功能
4. **资源管理**：固定大小缓冲区防止内存泄漏

主要改进方向包括并发优化、数据质量检查、以及更精细的错误处理，以提升系统在复杂救援现场的可靠性和实时性。
