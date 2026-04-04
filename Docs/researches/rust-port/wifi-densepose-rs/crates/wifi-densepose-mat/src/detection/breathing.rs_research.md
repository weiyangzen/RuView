# breathing.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位

`breathing.rs` 是 WiFi-DensePose MAT (Mass Casualty Assessment Tool) 系统中**呼吸模式检测**的核心模块，负责从 WiFi CSI (Channel State Information) 信号中提取人体呼吸特征，实现灾难救援场景下的生命体征监测。

### 1.2 应用场景

- **地震搜救**: 检测被埋在废墟下的幸存者呼吸信号
- **建筑坍塌**: 穿透混凝土和瓦砾检测微弱呼吸
- **雪崩救援**: 在积雪覆盖下定位受困者
- **矿井事故**: 地下空间生命体征监测

### 1.3 核心职责

1. **呼吸频率检测**: 检测 4-40 次/分钟的呼吸频率范围
2. **呼吸模式分类**: 识别正常、浅呼吸、呼吸困难、不规则、濒死喘息、呼吸暂停等模式
3. **信号压缩存储**: 使用 ruvector 特性实现 50-75% 的内存压缩
4. **置信度评估**: 综合信号幅度和规律性计算检测置信度

---

## 2. 功能点目的

### 2.1 CompressedBreathingBuffer（压缩呼吸缓冲区）

**目的**: 解决长时间监测场景下的内存占用问题

**背景**: 在 100Hz 采样率、56 个子载波、60 秒窗口条件下，原始数据需要 13.4 MB/区域。通过分层时间压缩技术，可将内存降至 3.4-6.7 MB/区域。

**分层策略**:
| 层级 | 时间范围 | 精度 | 用途 |
|------|----------|------|------|
| Hot (热) | 最近数据 | 8-bit | 实时分析 |
| Warm (温) | 中期数据 | 5-7-bit | 趋势分析 |
| Cold (冷) | 历史数据 | 3-bit | 长期存储 |

### 2.2 BreathingDetector（呼吸检测器）

**目的**: 从 CSI 幅度变化中提取呼吸信号

**物理原理**: 人体呼吸导致胸腔周期性运动（约 10mm 位移），调制 WiFi 信号的幅度。检测器在 0.1-0.67 Hz 频率范围（对应 6-40 次/分钟）内寻找周期性变化。

### 2.3 呼吸模式分类

| 模式 | 频率范围 | 特征 | 临床意义 |
|------|----------|------|----------|
| Normal | 12-20 BPM | 规律 | 正常 |
| Shallow | < 10 BPM | 弱信号 | 呼吸抑制 |
| Labored | > 30 BPM | 费力 | 呼吸困难 |
| Irregular | 任意 | 不规律 | 病理状态 |
| Agonal | < 6 BPM | 极不规律 | 濒死喘息 |
| Apnea | 0 | 无信号 | 呼吸暂停 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// 呼吸检测配置
pub struct BreathingDetectorConfig {
    pub min_rate_bpm: f32,          // 最小检测频率 (默认 4.0)
    pub max_rate_bpm: f32,          // 最大检测频率 (默认 40.0)
    pub min_amplitude: f32,         // 最小信号幅度 (默认 0.1)
    pub window_size: usize,         // FFT窗口大小 (默认 512)
    pub window_overlap: f32,        // 窗口重叠率 (默认 0.5)
    pub confidence_threshold: f32,  // 置信度阈值 (默认 0.3)
}

/// 压缩呼吸缓冲区 (ruvector feature)
pub struct CompressedBreathingBuffer {
    compressor: TemporalTensorCompressor,
    encoded: Vec<u8>,
    n_subcarriers: usize,
    frame_count: u64,
}
```

### 3.2 核心检测流程

```
CSI幅度数据
    │
    ▼
[数据长度检查] ──长度不足──> 返回 None
    │
    ▼
[FFT频谱计算] ──使用 rustfft 库
    │
    ▼
[频带滤波] ──提取 0.1-0.67 Hz 频段
    │
    ▼
[峰值检测] ──寻找主导频率
    │
    ▼
[幅度阈值检查] ──低于阈值──> 返回 None
    │
    ▼
[规律性计算] ──评估频谱集中度
    │
    ▼
[模式分类] ──基于频率和规律性
    │
    ▼
[置信度计算] ──低于阈值──> 返回 None
    │
    ▼
返回 BreathingPattern
```

### 3.3 FFT 频谱计算实现

```rust
fn compute_spectrum(&self, signal: &[f64]) -> Vec<f64> {
    // 1. 零填充到 2 的幂次
    let n = signal.len().next_power_of_two();
    
    // 2. 应用 Hanning 窗减少频谱泄漏
    let window = 0.5 * (1.0 - (2.0 * PI * i / n).cos());
    
    // 3. 执行 FFT
    fft.process(&mut buffer);
    
    // 4. 返回幅度谱（仅正频率）
    buffer.iter().take(n/2).map(|c| c.norm()).collect()
}
```

### 3.4 规律性计算算法

规律性评估基于频谱能量集中度，同时考虑谐波成分：

```rust
fn calculate_regularity(&self, spectrum: &[f64], dominant_freq: f64, sample_rate: f64) -> f32 {
    // 1. 计算峰值功率
    let peak_power = spectrum[peak_bin];
    
    // 2. 计算总功率
    let total_power: f64 = spectrum.iter().sum();
    
    // 3. 计算谐波功率 (2x, 3x 频率)
    let harmonic_power = spectrum[peak_bin * 2] + spectrum[peak_bin * 3];
    
    // 4. 综合评估 (峰值功率 + 0.5 * 谐波功率) / 总功率
    ((peak_power + harmonic_power * 0.5) / total_power * 3.0).min(1.0)
}
```

### 3.5 模式分类规则

```rust
fn classify_pattern(&self, rate_bpm: f32, regularity: f32) -> BreathingType {
    if rate_bpm < 6.0 {
        if regularity < 0.3 { BreathingType::Agonal } 
        else { BreathingType::Shallow }
    } else if rate_bpm < 10.0 {
        BreathingType::Shallow
    } else if rate_bpm > 30.0 {
        BreathingType::Labored
    } else if regularity < 0.4 {
        BreathingType::Irregular
    } else {
        BreathingType::Normal
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖关系

```
breathing.rs
    ├── 依赖:
    │   ├── crate::domain::{BreathingPattern, BreathingType}
    │   ├── rustfft::{FftPlanner, num_complex::Complex} (FFT计算)
    │   └── ruvector_temporal_tensor::* (可选压缩特性)
    │
    ├── 被依赖:
    │   ├── detection/mod.rs (模块导出)
    │   ├── detection/pipeline.rs (DetectionPipeline 调用)
    │   └── lib.rs (公开 API)
    │
    └── 测试:
        ├── breathing_buffer_tests (ruvector feature)
        └── tests (标准检测测试)
```

### 4.2 关键代码路径

| 路径 | 行号 | 功能 |
|------|------|------|
| `CompressedBreathingBuffer::new` | 33-44 | 初始化压缩缓冲区 |
| `CompressedBreathingBuffer::push_frame` | 47-56 | 推送单帧数据并压缩 |
| `CompressedBreathingBuffer::to_flat_vec` | 65-69 | 解码所有帧 |
| `BreathingDetector::detect` | 138-184 | 主检测入口 |
| `BreathingDetector::compute_spectrum` | 187-214 | FFT频谱计算 |
| `BreathingDetector::find_dominant_frequency` | 217-253 | 主导频率检测 |
| `BreathingDetector::classify_pattern` | 289-305 | 呼吸模式分类 |

### 4.3 外部 crate 依赖

| Crate | 用途 | 版本约束 |
|-------|------|----------|
| `rustfft` | FFT 频谱分析 | 标准依赖 |
| `ruvector_temporal_tensor` | 时间序列压缩 | optional (ruvector feature) |

---

## 5. 依赖与外部交互

### 5.1 Domain 层交互

```rust
// domain/vital_signs.rs
pub struct BreathingPattern {
    pub rate_bpm: f32,           // 呼吸频率
    pub amplitude: f32,          // 信号幅度
    pub regularity: f32,         // 规律性评分
    pub pattern_type: BreathingType, // 模式类型
}

pub enum BreathingType {
    Normal, Shallow, Labored, 
    Irregular, Agonal, Apnea,
}
```

### 5.2 Pipeline 集成

`DetectionPipeline` 通过以下方式调用呼吸检测：

```rust
// detection/pipeline.rs
let breathing = self.breathing_detector.detect(
    &buffer.amplitudes,    // CSI 幅度数据
    buffer.sample_rate,    // 采样率 (Hz)
);
```

### 5.3 数据流

```
硬件适配器 (ESP32/Intel 5300)
    │
    ▼
CSI 原始数据 (幅度 + 相位)
    │
    ▼
DetectionPipeline::add_data()
    │
    ▼
CsiDataBuffer (30秒滑动窗口)
    │
    ▼
BreathingDetector::detect()
    │
    ▼
BreathingPattern (检测结果)
    │
    ▼
EnsembleClassifier (与其他信号融合)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| **低信噪比环境** | 漏检或误检 | 增加窗口大小、降低置信度阈值 |
| **多目标干扰** | 频率混叠 | 结合空间定位算法 |
| **非呼吸周期性运动** | 误检为呼吸 | 结合运动分类器交叉验证 |
| **呼吸谐波干扰** | 影响心跳检测 | 在心跳检测前使用陷波滤波器 |

### 6.2 边界条件

1. **最小数据长度**: `window_size` (默认 512 样本)
2. **频率范围限制**: 4-40 BPM (超出范围视为无效)
3. **幅度阈值**: 低于 `min_amplitude` 视为噪声
4. **压缩缓冲区**: 需要 `ruvector` feature 启用

### 6.3 改进建议

#### 6.3.1 算法优化

```rust
// 建议: 自适应窗函数选择
enum WindowType {
    Hanning,    // 通用场景
    Blackman,   // 高频率分辨率
    Kaiser(f32), // 可调旁瓣抑制
}

// 建议: 多分辨率分析
fn detect_multiresolution(&self, signal: &[f64]) -> Option<BreathingPattern> {
    // 使用不同窗口大小进行多分辨率检测
    // 合并结果提高鲁棒性
}
```

#### 6.3.2 性能优化

1. **SIMD 加速**: 使用 `packed_simd` 或 `std::simd` 加速 FFT 前处理
2. **零拷贝处理**: 避免 `to_flat_vec()` 时的内存复制
3. **增量 FFT**: 对滑动窗口使用增量更新而非重新计算

#### 6.3.3 功能扩展

1. **呼吸暂停检测**: 增加对呼吸暂停事件的专门检测
2. **趋势分析**: 追踪呼吸频率随时间的变化趋势
3. **多载波融合**: 利用多个子载波的信息进行联合检测

### 6.4 测试覆盖分析

当前测试覆盖：
- ✅ 正常呼吸检测 (16 BPM)
- ✅ 快速呼吸检测 (35 BPM)
- ✅ 噪声抑制测试
- ✅ 压缩缓冲区基本操作

建议增加：
- ⚠️ 边界频率测试 (4 BPM, 40 BPM)
- ⚠️ 极低信噪比测试
- ⚠️ 多目标呼吸分离测试
- ⚠️ 长时间稳定性测试

### 6.5 与心跳检测的协同

```rust
// 当前: 心跳检测使用呼吸率作为先验
let heartbeat = heartbeat_detector.detect(
    &buffer.phases,
    buffer.sample_rate,
    breathing.as_ref().map(|b| b.rate_bpm as f64), // 用于陷波滤波
);
```

建议改进：双向反馈机制，利用心跳信息验证呼吸检测的真实性。
