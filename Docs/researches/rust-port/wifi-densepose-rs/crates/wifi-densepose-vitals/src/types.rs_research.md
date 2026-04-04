# types.rs 深度研究文档

## 场景与职责

`types.rs` 是 `wifi-densepose-vitals` crate 的核心类型定义模块，为整个生命体征处理管道提供基础数据结构。作为基础模块，它被 crate 内所有其他模块依赖：

1. **预处理** (`preprocessor.rs`) - 使用 `CsiFrame`
2. **呼吸提取** (`breathing.rs`) - 使用 `VitalEstimate`, `VitalStatus`
3. **心率提取** (`heartrate.rs`) - 使用 `VitalEstimate`, `VitalStatus`
4. **异常检测** (`anomaly.rs`) - 使用 `VitalReading`
5. **数据存储** (`store.rs`) - 使用 `VitalReading`, `VitalStatus`

### 核心职责
- 定义生命体征测量的状态枚举
- 定义单一生理参数估计结构
- 定义完整的生命体征读数结构
- 定义 CSI（Channel State Information）帧输入结构
- 提供构造方法和辅助函数

## 功能点目的

### 1. 生命体征状态 (`VitalStatus`)
四状态枚举表示测量质量：
- `Valid`: 临床级置信度测量
- `Degraded`: 置信度降低但仍可用
- `Unreliable`: 不可靠（如单 RSSI 源）
- `Unavailable`: 无法测量

### 2. 生理参数估计 (`VitalEstimate`)
封装单一生命体征参数的估计结果：
- 估计值（BPM）
- 置信度 [0.0, 1.0]
- 测量状态

提供 `unavailable()` 构造器用于缺失数据场景。

### 3. 完整生命体征读数 (`VitalReading`)
组合呼吸率和心率的完整测量记录：
- 呼吸率估计
- 心率估计
- 使用的子载波数量
- 信号质量评分
- 时间戳

### 4. CSI 帧输入 (`CsiFrame`)
原始 CSI 数据输入结构：
- 每个子载波的幅度
- 每个子载波的相位（弧度）
- 子载波数量
- 样本索引
- 采样率

提供 `new()` 构造器进行长度一致性验证。

## 具体技术实现

### 关键数据结构

```rust
/// 生命体征测量状态
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub enum VitalStatus {
    Valid,       // 临床级置信度
    Degraded,    // 置信度降低
    Unreliable,  // 不可靠
    Unavailable, // 无法测量
}

/// 单一生命体征估计
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub struct VitalEstimate {
    pub value_bpm: f64,      // BPM 值
    pub confidence: f64,     // 置信度 [0,1]
    pub status: VitalStatus, // 状态
}

/// 完整生命体征读数
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub struct VitalReading {
    pub respiratory_rate: VitalEstimate,  // 呼吸率
    pub heart_rate: VitalEstimate,        // 心率
    pub subcarrier_count: usize,          // 子载波数
    pub signal_quality: f64,              // 信号质量 [0,1]
    pub timestamp_secs: f64,              // 时间戳（秒）
}

/// CSI 帧输入
#[derive(Debug, Clone)]
pub struct CsiFrame {
    pub amplitudes: Vec<f64>,      // 幅度向量
    pub phases: Vec<f64>,          // 相位向量（弧度）
    pub n_subcarriers: usize,      // 子载波数
    pub sample_index: u64,         // 样本索引
    pub sample_rate_hz: f64,       // 采样率 (Hz)
}
```

### 关键方法实现

#### 1. CsiFrame 构造器
```rust
impl CsiFrame {
    /// 创建新 CSI 帧，验证幅度和相位向量长度
    pub fn new(
        amplitudes: Vec<f64>,
        phases: Vec<f64>,
        n_subcarriers: usize,
        sample_index: u64,
        sample_rate_hz: f64,
    ) -> Option<Self> {
        if amplitudes.len() != n_subcarriers || phases.len() != n_subcarriers {
            return None;
        }
        Some(Self {
            amplitudes,
            phases,
            n_subcarriers,
            sample_index,
            sample_rate_hz,
        })
    }
}
```

**设计意图**：
- 使用 `Option` 返回类型处理验证失败
- 在构造时捕获长度不匹配错误
- 避免运行时 panic

#### 2. VitalEstimate 不可用构造器
```rust
impl VitalEstimate {
    /// 创建不可用估计（无测量可能）
    pub fn unavailable() -> Self {
        Self {
            value_bpm: 0.0,
            confidence: 0.0,
            status: VitalStatus::Unavailable,
        }
    }
}
```

**使用场景**：
```rust
// 在 lib.rs 示例中
let reading = VitalReading {
    respiratory_rate: rr.unwrap_or_else(VitalEstimate::unavailable),
    heart_rate: hr.unwrap_or_else(VitalEstimate::unavailable),
    // ...
};
```

### Serde 序列化支持

所有公共类型都支持可选的 serde 序列化：
```rust
#[cfg(feature = "serde")]
use serde::{Deserialize, Serialize};

#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub enum VitalStatus { ... }

#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub struct VitalEstimate { ... }

#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub struct VitalReading { ... }
```

**注意**：`CsiFrame` 未实现 serde，因其为内部处理类型，通常不需要持久化。

## 关键代码路径与文件引用

### 模块依赖关系

```
types.rs (本模块)
├── preprocessor.rs  → CsiFrame
├── breathing.rs     → VitalEstimate, VitalStatus
├── heartrate.rs     → VitalEstimate, VitalStatus
├── anomaly.rs       → VitalReading
├── store.rs         → VitalReading, VitalStatus
└── lib.rs           → 重导出所有类型
```

### 文件结构
```
wifi-densepose-vitals/src/
├── types.rs            # 本文件 - 基础类型定义
├── lib.rs              # 重导出所有类型
└── 其他模块            # 使用本模块定义的类型
```

### 类型使用矩阵

| 类型 | preprocessor | breathing | heartrate | anomaly | store |
|-----|-------------|-----------|-----------|---------|-------|
| `CsiFrame` | ✓ | - | - | - | - |
| `VitalEstimate` | - | ✓ (输出) | ✓ (输出) | ✓ (输入) | ✓ (输入) |
| `VitalStatus` | - | ✓ | ✓ | ✓ | ✓ |
| `VitalReading` | - | - | - | ✓ (输入) | ✓ (存储) |

### 测试覆盖
模块包含 6 个单元测试：
- `vital_status_equality` - 状态枚举相等性
- `vital_estimate_unavailable` - 不可用构造器
- `csi_frame_new_valid` - 有效帧构造
- `csi_frame_new_mismatched_lengths` - 长度不匹配处理
- `csi_frame_clone` - 克隆功能
- `vital_reading_serde_roundtrip` - 序列化往返（需 serde 特性）

## 依赖与外部交互

### 外部依赖
- `serde` (可选): 支持类型序列化/反序列化

### 被调用方
所有 crate 内模块都依赖本模块：
- `preprocessor::CsiVitalPreprocessor::process()` 接收 `&CsiFrame`
- `breathing::BreathingExtractor::extract()` 返回 `Option<VitalEstimate>`
- `heartrate::HeartRateExtractor::extract()` 返回 `Option<VitalEstimate>`
- `anomaly::VitalAnomalyDetector::check()` 接收 `&VitalReading`
- `store::VitalSignStore::push()` 接收 `VitalReading`

### 通过 lib.rs 的公共 API
```rust
pub use types::{CsiFrame, VitalEstimate, VitalReading, VitalStatus};
```

### 典型数据流

```
CsiFrame (输入)
    ↓ preprocessor
Vec<f64> (残差)
    ↓ breathing/heartrate
VitalEstimate (RR/HR)
    ↓ 组合
VitalReading
    ↓ anomaly/store
Alerts + Storage
```

## 风险、边界与改进建议

### 已知风险

1. **时间戳精度**
   - 使用 `f64` 秒级时间戳，微秒级精度可能丢失
   - 无时区信息

2. **置信度语义**
   - `confidence` 字段为 [0,1] 浮点数，但无明确计算标准
   - 不同模块可能使用不同的置信度计算方式

3. **CsiFrame 验证**
   - 仅验证向量长度，不验证数值范围
   - 可能接受 NaN/Inf 值

4. **状态转换**
   - 无明确的状态转换规则
   - 外部模块可能设置不一致的状态/置信度组合

### 边界条件

| 边界场景 | 当前处理 |
|---------|---------|
| CsiFrame 长度不匹配 | `new()` 返回 None |
| confidence > 1.0 | 无限制，依赖调用方 |
| confidence < 0.0 | 无限制，依赖调用方 |
| value_bpm < 0 | 无限制，依赖调用方 |
| 空幅度/相位向量 | 可被构造，但 preprocessor 会拒绝 |

### 改进建议

1. **类型安全**
   - 考虑使用 newtype 模式封装置信度
   ```rust
   pub struct Confidence(f64);  // 保证 [0,1]
   impl Confidence {
       pub fn new(value: f64) -> Option<Self> {
           if (0.0..=1.0).contains(&value) {
               Some(Self(value))
           } else {
               None
           }
       }
   }
   ```

2. **时间戳改进**
   - 考虑使用 `std::time::SystemTime` 或 `chrono::DateTime`
   - 添加持续时间计算辅助方法

3. **CsiFrame 增强验证**
   - 添加 NaN/Inf 检查
   - 添加相位范围验证（[-π, π] 或已展开）

4. **状态机**
   - 考虑为 `VitalStatus` 实现状态转换方法
   ```rust
   impl VitalStatus {
       pub fn from_confidence(confidence: f64) -> Self {
           match confidence {
               c if c >= 0.7 => Self::Valid,
               c if c >= 0.4 => Self::Degraded,
               c if c > 0.0 => Self::Unreliable,
               _ => Self::Unavailable,
           }
       }
   }
   ```

5. **文档完善**
   - 为每个字段添加更详细的语义说明
   - 添加单位和范围文档

6. **CsiFrame Serde 支持**
   - 考虑为 `CsiFrame` 添加 serde 支持（用于日志/调试）

7. **性能优化**
   - 考虑使用 `smallvec` 或固定大小数组（如果子载波数固定为 56）
   - 评估 `Copy` trait 的适用性（当前仅 `VitalStatus` 实现）
