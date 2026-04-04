# sensor.rs 研究报告

## 场景与职责

`sensor.rs` 是 `ruv-neural-core` crate 中定义传感器类型和配置的模块。该模块抽象了多种神经信号采集技术（从传统的 EEG 到前沿的量子传感器），提供统一的接口来描述传感器阵列的几何布局、灵敏度特性和采样参数。

**核心职责：**
1. 定义传感器技术类型（NV Diamond、OPM、EEG、SQUID MEG、原子干涉仪）
2. 提供传感器通道的元数据结构（位置、方向、灵敏度、采样率）
3. 管理传感器阵列配置（多通道集合）
4. 支持传感器几何属性的计算（边界框、通道计数）

## 功能点目的

### 1. SensorType 枚举
定义支持的神经信号采集技术：
- **NvDiamond**: 氮空位金刚石磁强计，室温量子传感，高空间分辨率
- **Opm**: 光泵磁强计，SERF 模式，中等灵敏度，可穿戴
- **Eeg**: 脑电图，电生理测量，成熟技术，低成本
- **SquidMeg**: 超导量子干涉器件 MEG，最高灵敏度，需低温
- **AtomInterferometer**: 原子干涉仪，用于引力神经传感研究

### 2. SensorType::typical_sensitivity_ft_sqrt_hz()
返回各技术的典型灵敏度（fT/√Hz）：
- AtomInterferometer: 1.0（最低，最灵敏）
- SquidMeg: 3.0
- Opm: 7.0
- NvDiamond: 10.0
- Eeg: 1000.0（注意：EEG 测量电场，此处为等效值）

### 3. SensorChannel 结构体
单个传感器通道的完整描述：
- `id`: 通道索引
- `sensor_type`: 传感器技术类型
- `position`: 头坐标系中的位置（米，x, y, z）
- `orientation`: 方向单位法向量
- `sensitivity_ft_sqrt_hz`: 实际灵敏度（可能因校准而异）
- `sample_rate_hz`: 采样率
- `label`: 人类可读标签（如 "Fz", "OPM-L01"）

### 4. SensorArray 结构体
同类型传感器的通道集合：
- `channels`: 通道向量
- `sensor_type`: 阵列的统一技术类型
- `name`: 阵列名称

## 具体技术实现

### 关键数据结构

```rust
// 传感器类型枚举（行 6-18）
pub enum SensorType {
    NvDiamond,
    Opm,
    Eeg,
    SquidMeg,
    AtomInterferometer,
}

// SensorChannel 结构体（行 34-50）
pub struct SensorChannel {
    pub id: usize,
    pub sensor_type: SensorType,
    pub position: [f64; 3],        // 米
    pub orientation: [f64; 3],     // 单位向量
    pub sensitivity_ft_sqrt_hz: f64,
    pub sample_rate_hz: f64,
    pub label: String,
}

// SensorArray 结构体（行 53-61）
pub struct SensorArray {
    pub channels: Vec<SensorChannel>,
    pub sensor_type: SensorType,
    pub name: String,
}
```

### 核心算法实现

**典型灵敏度查询**（行 22-30）：
```rust
pub fn typical_sensitivity_ft_sqrt_hz(&self) -> f64 {
    match self {
        SensorType::NvDiamond => 10.0,
        SensorType::Opm => 7.0,
        SensorType::Eeg => 1000.0,
        SensorType::SquidMeg => 3.0,
        SensorType::AtomInterferometer => 1.0,
    }
}
```

**边界框计算**（行 80-97）：
```rust
pub fn bounding_box(&self) -> Option<([f64; 3], [f64; 3])> {
    if self.channels.is_empty() {
        return None;
    }
    let mut min = [f64::INFINITY; 3];
    let mut max = [f64::NEG_INFINITY; 3];
    for ch in &self.channels {
        for i in 0..3 {
            if ch.position[i] < min[i] { min[i] = ch.position[i]; }
            if ch.position[i] > max[i] { max[i] = ch.position[i]; }
        }
    }
    Some((min, max))
}
```
时间复杂度 O(N)，N 为通道数。

## 关键代码路径与文件引用

| 功能 | 代码位置 | 说明 |
|------|----------|------|
| SensorType | 行 6-30 | 传感器技术枚举及灵敏度 |
| SensorChannel | 行 34-50 | 单通道元数据 |
| SensorArray | 行 53-97 | 阵列结构及方法 |

**测试覆盖**（位于 `lib.rs` 行 84-144）：
- `sensor_type_sensitivity`: 验证各传感器类型的灵敏度值（SQUID < 5, EEG > 100）
- `sensor_array_operations`: 测试通道计数、空检查、通道访问、边界框计算
- `sensor_serialize_roundtrip`: 验证 JSON 序列化/反序列化

## 依赖与外部交互

### 内部依赖
- 无（本模块为纯数据定义）

### 外部依赖
- `serde`（行 3）: 序列化支持

### 被依赖情况
- `traits.rs`: `SensorSource` trait 使用 `SensorType`
- `lib.rs`: 重新导出所有公共类型
- 下游 `ruv-neural-sensor` crate 实现具体传感器模拟/驱动

## 风险、边界与改进建议

### 潜在风险
1. **单位混淆**: `position` 使用米，但神经影像学常用毫米，易出错
2. **方向未归一化**: `orientation` 字段无验证确保为单位向量
3. **灵敏度单位**: EEG 的 1000 fT/√Hz 是等效值，实际物理意义不同
4. **坐标系未指定**: 未明确是 MNI、头坐标系还是设备坐标系

### 边界情况
1. **空阵列**: `is_empty()` 返回 true，但 `sensor_type` 仍有值
2. **单通道**: `bounding_box()` 返回单点（min=max）
3. **重复 ID**: 多个通道可能有相同 `id`，无唯一性约束
4. **非有限坐标**: `position` 可能包含 NaN/Inf，边界框计算产生异常
5. **方向零向量**: `orientation` 可能为 [0, 0, 0]，导致后续计算错误

### 改进建议

1. **添加单位类型**: 
   ```rust
   pub struct Meters(pub f64);
   pub struct FemtoteslaPerSqrtHz(pub f64);
   ```

2. **方向验证**: 
   ```rust
   impl SensorChannel {
       pub fn validate(&self) -> Result<()> {
           let norm = self.orientation.iter().map(|x| x*x).sum::<f64>().sqrt();
           if (norm - 1.0).abs() > 1e-6 {
               return Err(RuvNeuralError::Config("Orientation must be unit vector".into()));
           }
           Ok(())
       }
   }
   ```

3. **坐标系枚举**: 
   ```rust
   pub enum CoordinateSystem {
       Mni152,      // 标准 MNI 空间
       HeadNative,  // 个体头坐标
       Device,      // 设备本地坐标
   }
   ```

4. **唯一 ID 约束**: 使用 `HashMap<usize, SensorChannel>` 替代 `Vec`

5. **空间查询**: 添加最近邻查询方法
   ```rust
   pub fn nearest_channel(&self, point: [f64; 3]) -> Option<&SensorChannel>;
   ```

6. **阵列验证**: 检查所有通道的 `sensor_type` 与阵列一致

7. **灵敏度矩阵**: 对于矢量磁强计，支持 3x3 灵敏度张量

8. **时间同步**: 添加各通道的时钟偏移校正参数
