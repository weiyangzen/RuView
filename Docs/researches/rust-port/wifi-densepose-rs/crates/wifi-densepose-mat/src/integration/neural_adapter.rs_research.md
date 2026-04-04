# neural_adapter.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`neural_adapter.rs` 是 WiFi-DensePose MAT 系统的**神经网络推理适配层**，负责将信号处理层提取的特征转换为生命体征分类结果。该模块作为 wifi-densepose-nn crate 的适配器，将神经网络的输出映射到领域层的生命体征概念。

### 1.2 核心职责
- **生命体征分类**: 基于特征向量识别呼吸模式和心跳特征
- **双模式推理**: 支持神经网络推理（生产环境）和规则分类（回退/测试）
- **置信度计算**: 综合呼吸、心跳和信号质量计算整体置信度
- **模型管理**: 加载和管理 ONNX 模型（当前为占位实现）

### 1.3 应用场景
1. **实时检测**: 对 CSI 数据流进行连续的生命体征识别
2. **离线分析**: 对历史数据进行批量分类
3. **模型验证**: 在神经网络模型训练期间进行对比验证

---

## 2. 功能点目的

### 2.1 分类能力矩阵

| 检测目标 | 输入特征 | 输出 | 模式 |
|---------|---------|------|------|
| 呼吸模式 | 呼吸频带特征 (0.1-0.5 Hz) | `BreathingPattern` | 规则/NN |
| 心跳特征 | 心跳频带特征 (0.8-2.0 Hz) | `HeartbeatSignature` | 规则/NN |
| 综合生命体征 | 全部特征 | `VitalsClassification` | 组合 |

### 2.2 呼吸类型分类

| 类型 | 频率范围 (BPM) | 规则条件 |
|-----|---------------|---------|
| `Agonal` | < 6 | 濒死喘息 |
| `Shallow` | 6-10 | 浅呼吸 |
| `Labored` | > 30 | 呼吸困难 |
| `Irregular` | 10-30 | 规律性 < 0.3 |
| `Normal` | 10-30 | 规律性 >= 0.3 |

### 2.3 心跳强度分级

| 强度 | 功率比阈值 | 置信度 |
|-----|-----------|-------|
| `Strong` | > 0.15 | 0.9 |
| `Moderate` | 0.08-0.15 | 0.7 |
| `Weak` | 0.04-0.08 | 0.4 |
| `VeryWeak` | < 0.04 | 0.2 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
/// 神经网络适配器
pub struct NeuralAdapter {
    /// 是否使用 GPU 加速
    use_gpu: bool,
    /// 有效检测的置信度阈值
    confidence_threshold: f32,
    /// 模型加载状态
    models_loaded: bool,
}

impl NeuralAdapter {
    /// 创建新适配器
    pub fn new(use_gpu: bool) -> Self {
        Self {
            use_gpu,
            confidence_threshold: 0.5,
            models_loaded: false,
        }
    }
    
    /// 默认设置（CPU）
    pub fn with_defaults() -> Self {
        Self::new(false)
    }
}
```

### 3.2 输入特征结构

```rust
// 来自 signal_adapter.rs
pub struct VitalFeatures {
    /// 呼吸频率特征（峰值频率、功率比、频带比）
    pub breathing_features: Vec<f64>,
    /// 心跳频率特征
    pub heartbeat_features: Vec<f64>,
    /// 运动能量特征（方差、最大变化、过零率）
    pub movement_features: Vec<f64>,
    /// 整体信号质量（0.0-1.0）
    pub signal_quality: f64,
}
```

### 3.3 分类结果结构

```rust
/// 生命体征分类结果
#[derive(Debug, Clone)]
pub struct VitalsClassification {
    /// 检测到的呼吸模式
    pub breathing: Option<BreathingPattern>,
    /// 检测到的心跳
    pub heartbeat: Option<HeartbeatSignature>,
    /// 整体分类置信度
    pub confidence: f32,
    /// 信号质量指示
    pub signal_quality: f64,
}

impl VitalsClassification {
    /// 检查是否检测到任何生命体征
    pub fn has_vitals(&self) -> bool {
        self.breathing.is_some() || self.heartbeat.is_some()
    }
    
    /// 检查置信度是否达到阈值
    pub fn is_confident(&self, threshold: f32) -> bool {
        self.confidence >= threshold
    }
}
```

### 3.4 关键流程

#### 3.4.1 呼吸分类流程
```rust
pub fn classify_breathing(
    &self,
    features: &VitalFeatures,
) -> Result<Option<BreathingPattern>, AdapterError> {
    // 1. 检查模型是否加载
    if !self.models_loaded {
        // 回退到规则分类
        return Ok(self.classify_breathing_rules(features));
    }
    
    // 2. TODO: 神经网络推理（当前未实现）
    Ok(self.classify_breathing_rules(features))
}

/// 规则分类实现
fn classify_breathing_rules(&self, features: &VitalFeatures) -> Option<BreathingPattern> {
    // 1. 检查特征数量
    if features.breathing_features.len() < 3 {
        return None;
    }
    
    // 2. 提取特征值
    let peak_freq = features.breathing_features[0];      // 峰值频率 (Hz)
    let power_ratio = features.breathing_features.get(1).copied().unwrap_or(0.0);
    let band_ratio = features.breathing_features.get(2).copied().unwrap_or(0.0);
    
    // 3. 信号质量检查
    if power_ratio < 0.05 || band_ratio < 0.1 {
        return None;  // 信号太弱
    }
    
    // 4. 计算 BPM
    let rate_bpm = (peak_freq * 60.0) as f32;
    
    // 5. 验证范围（4-60 BPM）
    if rate_bpm < 4.0 || rate_bpm > 60.0 {
        return None;
    }
    
    // 6. 分类呼吸类型
    let pattern_type = if rate_bpm < 6.0 {
        BreathingType::Agonal
    } else if rate_bpm < 10.0 {
        BreathingType::Shallow
    } else if rate_bpm > 30.0 {
        BreathingType::Labored
    } else if band_ratio < 0.3 {
        BreathingType::Irregular
    } else {
        BreathingType::Normal
    };
    
    Some(BreathingPattern {
        rate_bpm,
        amplitude: power_ratio as f32,
        regularity: band_ratio as f32,
        pattern_type,
    })
}
```

#### 3.4.2 心跳分类流程
```rust
pub fn classify_heartbeat(
    &self,
    features: &VitalFeatures,
) -> Result<Option<HeartbeatSignature>, AdapterError> {
    if !self.models_loaded {
        return Ok(self.classify_heartbeat_rules(features));
    }
    
    // TODO: 神经网络推理
    Ok(self.classify_heartbeat_rules(features))
}

fn classify_heartbeat_rules(&self, features: &VitalFeatures) -> Option<HeartbeatSignature> {
    // 1. 检查特征数量
    if features.heartbeat_features.len() < 3 {
        return None;
    }
    
    // 2. 提取特征
    let peak_freq = features.heartbeat_features[0];
    let power_ratio = features.heartbeat_features.get(1).copied().unwrap_or(0.0);
    let band_ratio = features.heartbeat_features.get(2).copied().unwrap_or(0.0);
    
    // 3. 心跳检测需要更强的信号
    if power_ratio < 0.03 || band_ratio < 0.08 {
        return None;
    }
    
    // 4. 计算 BPM
    let rate_bpm = (peak_freq * 60.0) as f32;
    
    // 5. 验证范围（30-200 BPM）
    if rate_bpm < 30.0 || rate_bpm > 200.0 {
        return None;
    }
    
    // 6. 分级信号强度
    let strength = if power_ratio > 0.15 {
        SignalStrength::Strong
    } else if power_ratio > 0.08 {
        SignalStrength::Moderate
    } else if power_ratio > 0.04 {
        SignalStrength::Weak
    } else {
        SignalStrength::VeryWeak
    };
    
    Some(HeartbeatSignature {
        rate_bpm,
        variability: band_ratio as f32 * 0.5,
        strength,
    })
}
```

#### 3.4.3 综合分类流程
```rust
pub fn classify_vitals(
    &self,
    features: &VitalFeatures,
) -> Result<VitalsClassification, AdapterError> {
    // 1. 分别分类呼吸和心跳
    let breathing = self.classify_breathing(features)?;
    let heartbeat = self.classify_heartbeat(features)?;
    
    // 2. 计算整体置信度
    let confidence = self.calculate_confidence(
        &breathing,
        &heartbeat,
        features.signal_quality,
    );
    
    Ok(VitalsClassification {
        breathing,
        heartbeat,
        confidence,
        signal_quality: features.signal_quality,
    })
}

/// 置信度计算（加权平均）
fn calculate_confidence(
    &self,
    breathing: &Option<BreathingPattern>,
    heartbeat: &Option<HeartbeatSignature>,
    signal_quality: f64,
) -> f32 {
    // 权重分配：
    // - 信号质量: 30%
    // - 呼吸检测: 40%（更可靠）
    // - 心跳检测: 30%
    let mut confidence = signal_quality as f32 * 0.3;
    
    if let Some(b) = breathing {
        confidence += 0.4 * b.confidence() as f32;
    }
    
    if let Some(h) = heartbeat {
        confidence += 0.3 * h.confidence() as f32;
    }
    
    confidence.clamp(0.0, 1.0)
}
```

### 3.5 模型加载（占位实现）

```rust
/// 加载神经网络模型
pub fn load_models(&mut self, _model_path: &str) -> Result<(), AdapterError> {
    // 生产环境：使用 wifi-densepose-nn 加载 ONNX 模型
    // 当前：标记为已加载以启用模拟
    self.models_loaded = true;
    Ok(())
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图
```
neural_adapter.rs
├── 依赖:
│   ├── super::AdapterError (mod.rs)
│   ├── crate::domain::{BreathingPattern, BreathingType, HeartbeatSignature, SignalStrength}
│   └── super::signal_adapter::VitalFeatures
├── 被依赖:
│   ├── mod.rs (pub use)
│   └── lib.rs (pub use NeuralAdapter)
└── 测试: 内联 #[cfg(test)] 模块
```

### 4.2 关键代码路径

| 功能 | 路径 | 行号范围 |
|-----|------|---------|
| 适配器结构 | `NeuralAdapter` | 7-15 |
| 构造函数 | `new`, `with_defaults` | 17-30 |
| 模型加载 | `load_models` | 32-38 |
| 呼吸分类 | `classify_breathing` | 40-53 |
| 心跳分类 | `classify_heartbeat` | 55-66 |
| 综合分类 | `classify_vitals` | 68-89 |
| 呼吸规则分类 | `classify_breathing_rules` | 91-131 |
| 心跳规则分类 | `classify_heartbeat_rules` | 133-170 |
| 置信度计算 | `calculate_confidence` | 172-191 |
| 默认实现 | `Default` impl | 193-197 |
| 分类结果结构 | `VitalsClassification` | 199-222 |
| 测试模块 | `mod tests` | 224-293 |

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 | 版本约束 |
|-------|------|---------|
| （无直接外部依赖） | | |

### 5.2 内部模块交互

```rust
// 导入依赖
use super::AdapterError;
use crate::domain::{BreathingPattern, BreathingType, HeartbeatSignature, SignalStrength};
use super::signal_adapter::VitalFeatures;  // ⚠️ 跨子模块依赖
```

### 5.3 与领域层的关系

```rust
// 使用的领域类型（来自 domain/vital_signs.rs）
pub struct BreathingPattern {
    pub rate_bpm: f32,           // 呼吸频率
    pub amplitude: f32,          // 幅度
    pub regularity: f32,         // 规律性
    pub pattern_type: BreathingType,
}

impl BreathingPattern {
    pub fn confidence(&self) -> f64 {
        (self.amplitude * self.regularity) as f64
    }
}

pub struct HeartbeatSignature {
    pub rate_bpm: f32,           // 心率
    pub variability: f32,        // 变异性
    pub strength: SignalStrength,
}

impl HeartbeatSignature {
    pub fn confidence(&self) -> f64 {
        match self.strength {
            SignalStrength::Strong => 0.9,
            SignalStrength::Moderate => 0.7,
            SignalStrength::Weak => 0.4,
            SignalStrength::VeryWeak => 0.2,
        }
    }
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 实现未完成项
| 功能 | 状态 | 影响 |
|-----|------|------|
| ONNX 模型加载 | 占位 | 无法使用真实神经网络 |
| GPU 加速 | 未使用 | `use_gpu` 标志被忽略 |
| 神经网络推理 | 未实现 | 仅规则分类可用 |

#### 6.1.2 架构问题
1. **循环依赖风险**: `neural_adapter` 依赖 `signal_adapter::VitalFeatures`
2. **硬编码阈值**: 所有分类阈值硬编码，无法配置
3. **单一模型**: 不支持多模型集成或模型切换

### 6.2 边界条件

| 边界 | 处理 | 说明 |
|-----|------|------|
| 特征不足 | 返回 None | `features.len() < 3` |
| 信号太弱 | 返回 None | 功率比/频带比低于阈值 |
| 频率越界 | 返回 None | BPM 超出生理范围 |
| 置信度计算 | 钳制到 [0,1] | `clamp(0.0, 1.0)` |
| 模型未加载 | 回退规则 | 静默使用备用方案 |

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）
1. **实现 ONNX 推理**: 集成 `ort` crate 加载和运行 ONNX 模型
2. **配置化阈值**: 将分类阈值提取到配置结构
3. **特征验证**: 添加输入特征的范围和有效性检查

#### 6.3.2 中期改进
1. **模型管理器**: 支持多模型加载和动态切换
2. **批处理推理**: 支持批量特征分类以提高吞吐
3. **GPU 支持**: 使用 `candle` 或 `burn` 实现 GPU 加速
4. **A/B 测试**: 支持规则 vs NN 的并行运行和对比

#### 6.3.3 长期改进
1. **在线学习**: 支持模型微调和增量学习
2. **集成学习**: 多模型投票或堆叠
3. **可解释性**: 添加注意力可视化或特征重要性分析

### 6.4 测试覆盖

当前测试:
- ✅ 呼吸分类（正常特征）
- ✅ 弱信号不检测
- ✅ 综合生命体征分类
- ✅ 置信度计算

缺失测试:
- ❌ 边界 BPM 值测试
- ❌ 各种呼吸类型分类测试
- ❌ 心跳强度分级测试
- ❌ 模型加载/卸载测试
- ❌ 并发分类测试

---

## 7. 附录

### 7.1 使用示例

```rust
use wifi_densepose_mat::integration::{
    NeuralAdapter, SignalAdapter
};

// 创建适配器
let neural = NeuralAdapter::with_defaults();

// 从信号适配器获取特征
let signal = SignalAdapter::with_defaults();
let features = signal.extract_vital_features(&csi_data)?;

// 分类生命体征
let vitals = neural.classify_vitals(&features)?;

// 检查结果
if vitals.has_vitals() && vitals.is_confident(0.7) {
    if let Some(breathing) = vitals.breathing {
        println!("呼吸频率: {} BPM", breathing.rate_bpm);
    }
    if let Some(heartbeat) = vitals.heartbeat {
        println!("心率: {} BPM", heartbeat.rate_bpm);
    }
}
```

### 7.2 分类阈值参考

| 参数 | 值 | 说明 |
|-----|---|------|
| 呼吸功率比阈值 | 0.05 | 最小有效信号 |
| 呼吸频带比阈值 | 0.1 | 频带能量占比 |
| 心跳功率比阈值 | 0.03 | 比呼吸更严格 |
| 心跳频带比阈值 | 0.08 | 频带能量占比 |
| 呼吸频率范围 | 4-60 BPM | 生理范围 |
| 心跳频率范围 | 30-200 BPM | 生理范围 |
| 置信度权重-信号 | 30% | 信号质量权重 |
| 置信度权重-呼吸 | 40% | 呼吸检测权重 |
| 置信度权重-心跳 | 30% | 心跳检测权重 |

### 7.3 特征向量格式

```rust
// breathing_features 向量结构
[
    peak_freq_hz,      // 峰值频率 (Hz)
    power_ratio,       // 峰值功率 / 总功率
    band_ratio,        // 频带功率 / 总功率
    // ... 可扩展更多特征
]

// heartbeat_features 向量结构
[
    peak_freq_hz,      // 峰值频率 (Hz)
    power_ratio,       // 峰值功率 / 总功率
    band_ratio,        // 频带功率 / 总功率
    // ... 可扩展更多特征
]

// movement_features 向量结构
[
    variance,          // 信号方差
    max_change,        // 最大绝对变化
    zcr,               // 过零率
]
```
