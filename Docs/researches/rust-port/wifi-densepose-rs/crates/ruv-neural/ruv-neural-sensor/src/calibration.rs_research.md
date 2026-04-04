# calibration.rs 深度研究文档

## 场景与职责

`calibration.rs` 是 rUv Neural Sensor  crate 中的传感器校准工具模块，负责提供增益/偏移校正和交叉校准功能。该模块在神经磁信号采集系统中扮演关键角色，用于：

1. **传感器阵列校准**：为多通道传感器（NV Diamond、OPM、EEG）提供统一的校准数据结构和算法
2. **信号预处理**：在原始信号进入下游处理流程前进行线性校正
3. **噪声评估**：估计各通道的噪声基底，用于信号质量评估
4. **跨通道一致性**：支持不同传感器之间的交叉校准，确保多模态数据的一致性

该模块是传感器数据采集 pipeline 的第一道质量关卡，直接影响后续脑图构建和认知状态解码的准确性。

## 功能点目的

### 1. CalibrationData 结构体

```rust
pub struct CalibrationData {
    pub gains: Vec<f64>,           // 每通道增益因子
    pub offsets: Vec<f64>,         // 每通道 DC 偏移
    pub noise_floors: Vec<f64>,    // 每通道噪声基底估计 (fT RMS)
}
```

**设计目的**：
- 封装传感器阵列的完整校准参数
- 支持每通道独立的校准参数，适应传感器制造差异
- 噪声基底用于动态范围评估和信噪比计算

### 2. calibrate_channel 函数

**公式**：`corrected = (raw - offset) * gain`

**目的**：
- 消除传感器直流偏置（offset）
- 校正通道增益差异（gain）
- 提供安全的默认值处理（越界通道使用 offset=0, gain=1）

### 3. estimate_noise_floor 函数

**算法**：RMS (Root Mean Square) 计算

```rust
mean_sq = sum(x²) / N
noise_floor = sqrt(mean_sq)
```

**目的**：
- 量化安静信号段的噪声水平
- 为信号质量监控提供基准值
- 用于检测传感器故障或环境干扰

### 4. cross_calibrate 函数

**算法**：简单线性回归

```
给定参考信号 R 和目标信号 T：
- 计算均值: mean_R, mean_T
- 计算协方差: cov(R,T) = Σ(Ri-mean_R)(Ti-mean_T)
- 计算方差: var(T) = Σ(Ti-mean_T)²
- gain = cov(R,T) / var(T)
- offset = mean_R - gain * mean_T
```

**目的**：
- 实现两个传感器通道之间的相对校准
- 支持多模态传感器融合（如 OPM 与 NV Diamond 互校准）
- 处理奇异矩阵情况（当 var(T) ≈ 0 时回退到 gain=1）

## 具体技术实现

### 关键流程

#### 单通道校准流程
```
输入: raw_value, channel_index, calibration_data
  ↓
检查 channel 是否在 offsets/gains 范围内
  ↓
获取 offset (越界则默认 0.0)
获取 gain (越界则默认 1.0)
  ↓
计算: (raw - offset) * gain
  ↓
返回 corrected_value
```

#### 噪声基底估计流程
```
输入: signal_slice
  ↓
检查空切片 → 返回 0.0
  ↓
计算信号平方和
  ↓
计算均方值: sum_sq / N
  ↓
返回平方根: sqrt(mean_sq)
```

#### 交叉校准流程
```
输入: reference_signal, target_signal
  ↓
确定有效长度: n = min(len(ref), len(target))
  ↓
计算两信号的均值
  ↓
计算协方差分子和分母（单遍算法）
  ↓
检查分母是否接近零 (< 1e-15)
  ├─ 是: 返回 (1.0, mean_R - mean_T)  // 退化为偏移校正
  └─ 否: 计算 gain = num/den, offset = mean_R - gain*mean_T
  ↓
返回 (gain, offset)
```

### 数据结构

| 结构/类型 | 字段 | 说明 |
|-----------|------|------|
| `CalibrationData` | `gains: Vec<f64>` | 每通道增益校正因子，典型值 0.9-1.1 |
| | `offsets: Vec<f64>` | 每通道 DC 偏移，单位与原始信号一致 |
| | `noise_floors: Vec<f64>` | 噪声基底估计，单位 fT RMS |

### 算法复杂度

| 函数 | 时间复杂度 | 空间复杂度 | 说明 |
|------|-----------|-----------|------|
| `calibrate_channel` | O(1) | O(1) | 常数时间查找 |
| `estimate_noise_floor` | O(n) | O(1) | n 为信号长度 |
| `cross_calibrate` | O(n) | O(1) | 单遍计算，无需存储中间结果 |

### 数值稳定性

1. **除零保护**：`cross_calibrate` 中检查 `den.abs() < 1e-15`
2. **空值处理**：`estimate_noise_floor` 对空切片返回 0.0
3. **越界保护**：所有通道索引访问使用 `get().copied().unwrap_or(default)`

## 关键代码路径与文件引用

### 当前文件内引用

```
calibration.rs
├── CalibrationData (struct, line 4-11)
├── calibrate_channel (fn, line 16-20)
├── estimate_noise_floor (fn, line 23-29)
└── cross_calibrate (fn, line 35-60)
```

### 外部调用方

| 调用方 | 位置 | 用途 |
|--------|------|------|
| `lib.rs` 单元测试 | `tests::calibration_apply_gain_offset` | 验证校准计算正确性 |
| | `tests::calibration_noise_floor_estimate` | 验证噪声估计 |
| | `tests::calibration_cross_calibrate` | 验证交叉校准 |
| 潜在下游模块 | `nv_diamond.rs` | 荧光计数到磁场转换后的校准 |
| | `opm.rs` | 串扰补偿后的精细校准 |
| | `quality.rs` | 噪声基底用于 SNR 计算 |

### 依赖的外部类型

```rust
// 无直接外部类型依赖，仅使用标准库 Vec<f64>
```

## 依赖与外部交互

### 编译依赖

```toml
# Cargo.toml 依赖
[dependencies]
# 本模块无额外依赖，仅使用标准库
```

### 运行时交互

```
┌─────────────────┐
│  SensorSource   │  (传感器数据源)
│  (read_chunk)   │
└────────┬────────┘
         │ MultiChannelTimeSeries
         ▼
┌─────────────────┐
│ calibration.rs  │  ← 本模块
│  - calibrate_   │
│    channel      │
│  - estimate_    │
│    noise_floor  │
└────────┬────────┘
         │ 校正后的数据
         ▼
┌─────────────────┐
│   quality.rs    │  (质量监控)
│  (check_quality)│
└─────────────────┘
```

### 与 lib.rs 的集成

`lib.rs` 中通过 `pub mod calibration` 公开本模块，并在单元测试中验证：
- 增益偏移校准: `(100.0 - 10.0) * 2.0 = 180.0`
- 噪声估计: 交替 ±1 信号的 RMS = 1.0
- 交叉校准: 目标信号为参考信号一半时，gain=2.0, offset=0

## 风险、边界与改进建议

### 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 越界通道静默处理 | 低 | 使用默认值而非报错，可能掩盖配置错误 |
| 线性回归简化 | 中 | `cross_calibrate` 使用简单线性回归，未考虑异常值 |
| 噪声估计假设 | 中 | `estimate_noise_floor` 假设输入信号均值为零，对非零均值信号会高估 |

### 边界条件

1. **空信号处理**：`estimate_noise_floor(&[])` 返回 0.0，可能掩盖数据采集失败
2. **单点信号**：`cross_calibrate` 对单点信号会计算 gain=1.0（分母为零保护触发）
3. **极端增益值**：未对 gain 值进行范围限制，异常校准数据可能导致数值溢出

### 改进建议

#### 短期改进

1. **添加校准参数验证**:
```rust
impl CalibrationData {
    pub fn validate(&self) -> Result<(), CalibrationError> {
        let n = self.gains.len();
        if self.offsets.len() != n || self.noise_floors.len() != n {
            return Err(CalibrationError::DimensionMismatch);
        }
        for (i, &g) in self.gains.iter().enumerate() {
            if !g.is_finite() || g <= 0.0 {
                return Err(CalibrationError::InvalidGain(i, g));
            }
        }
        Ok(())
    }
}
```

2. **改进噪声估计**:
```rust
// 使用标准差而非 RMS，消除 DC 偏移影响
pub fn estimate_noise_floor_std(signal: &[f64]) -> f64 {
    if signal.len() < 2 { return 0.0; }
    let mean = signal.iter().sum::<f64>() / signal.len() as f64;
    let var = signal.iter().map(|x| (x - mean).powi(2)).sum::<f64>() 
              / (signal.len() - 1) as f64;
    var.sqrt()
}
```

#### 中期改进

3. **支持批量校准**：
   - 当前 `calibrate_channel` 为单点处理，建议添加 SIMD 优化的批量处理函数
   - 适用于高频数据流的实时校准

4. **添加校准持久化**：
   - 与 `serde` 集成，支持从配置文件加载校准参数
   - 支持校准历史版本管理

#### 长期改进

5. **自适应校准**：
   - 集成在线校准算法，根据参考信号动态调整校准参数
   - 实现温度漂移补偿（对 NV Diamond 尤为重要）

6. **多模态融合校准**：
   - 扩展 `cross_calibrate` 支持多参考源的加权融合
   - 实现卡尔曼滤波器进行最优校准参数估计

### 测试覆盖建议

当前 `lib.rs` 中的测试已覆盖基本功能，建议补充：
- 边界条件测试（空切片、单元素、极大值）
- 数值稳定性测试（接近零的分母、极大/极小增益）
- 并发安全测试（如添加批量校准后的线程安全）
