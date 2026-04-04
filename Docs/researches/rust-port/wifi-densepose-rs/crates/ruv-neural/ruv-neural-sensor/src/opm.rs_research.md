# opm.rs 深度研究文档

## 场景与职责

`opm.rs` 实现光泵磁强计（Optically Pumped Magnetometer, OPM）传感器接口，是 rUv Neural Sensor crate 中平衡灵敏度与实用性的传感器方案。该模块提供：

1. **SERF 模式 OPM 模拟**：自旋交换弛豫自由（Spin-Exchange Relaxation Free）模式，达到 ~7 fT/sqrt(Hz) 灵敏度
2. **串扰补偿**：通过高斯消元法求解线性系统，消除传感器间的磁耦合
3. **主动屏蔽建模**：模拟环境磁场补偿系数
4. **工频干扰**：模拟 50/60 Hz 及其谐波的电磁干扰

OPM 在可穿戴 MEG 系统中具有独特优势：无需液氦冷却、可贴近头皮放置、支持灵活阵列几何。

## 功能点目的

### 1. OpmConfig 配置结构

```rust
pub struct OpmConfig {
    pub num_channels: usize,              // 传感器数量（默认 32）
    pub sample_rate_hz: f64,             // 采样率（默认 1000 Hz）
    pub serf_mode: bool,                 // SERF 模式开关（默认 true）
    pub channel_positions: Vec<[f64; 3]>, // 头盔几何位置
    pub sensitivities: Vec<f64>,         // 每通道灵敏度 fT/sqrt(Hz)
    pub cross_talk: Vec<Vec<f64>>,       // 串扰矩阵（n×n）
    pub active_shielding_coeffs: Vec<f64>, // 主动屏蔽系数
}
```

**设计目的**：
- **SERF 模式**：区分高灵敏度 SERF 模式与传统 OP 模式
- **串扰矩阵**：`cross_talk[i][j]` 表示通道 j 对通道 i 的耦合
- **主动屏蔽**：系数 1.0 表示完全补偿，<1.0 表示残余干扰

### 2. 串扰补偿系统

**数学模型**：
```
raw = cross_talk × corrected
求解: corrected = cross_talk⁻¹ × raw
```

**实现策略**：
1. **完整矩阵求逆**：使用高斯消元法求解线性系统
2. **对角回退**：矩阵奇异时退化为逐通道除以对角元

### 3. 信号生成模型

| 成分 | 物理来源 | 幅值/特性 |
|------|----------|-----------|
| 脑磁信号 | 神经电流磁场 | α: 50 fT, β: 20 fT, γ: 5 fT |
| 工频干扰 | 电力线电磁辐射 | 基波 60 Hz + 2/3 次谐波 |
| 白噪声 | SERF 热噪声 | 与灵敏度和采样率相关 |

**工频模型**：
```rust
let residual = (1.0 - shielding.clamp(0.0, 1.0)).max(0.0);
let powerline = 500.0 * residual * (
    sin(2π × 60Hz × t) +
    0.3 × sin(2π × 120Hz × t) +
    0.1 × sin(2π × 180Hz × t)
);
```

## 具体技术实现

### 关键流程

#### 串扰补偿流程（compensate_cross_talk）
```
输入: raw_data (长度 = num_channels)
  ↓
验证输入长度
  ↓
尝试求解线性系统: cross_talk × corrected = raw
  ├─ 成功: 复制结果到 raw
  └─ 失败: 对角回退
       └─ 对每个通道: raw[i] /= cross_talk[i][i]
  ↓
返回 Ok(())
```

#### 完整时序串扰补偿（full_cross_talk_compensation）
```
输入: data (channels × samples)
  ↓
验证维度一致性
  ↓
对每个时间样本 t:
  ├─ 提取列向量: col[i] = data[i][t]
  ├─ 调用 compensate_cross_talk(&mut col)
  └─ 写回: data[i][t] = col[i]
  ↓
返回 Ok(())
```

**复杂度**：O(samples × n³)，n 为通道数。对于典型 n=32，samples=1000，计算量可接受。

#### 高斯消元算法（solve_linear_system）
```rust
// 1. 构建增广矩阵 [A | b]
// 2. 前向消元（带部分主元选择）
for col in 0..n {
    // 寻找主元
    find max |aug[row][col]| for row >= col
    if max < 1e-12: return None  // 奇异矩阵
    swap rows if needed
    
    // 消元
    for row in (col+1)..n {
        factor = aug[row][col] / aug[col][col]
        aug[row][col..] -= factor × aug[col][col..]
    }
}

// 3. 回代求解
for i in (0..n).rev() {
    x[i] = (aug[i][n] - Σ(aug[i][j] × x[j])) / aug[i][i]
}
```

**数值稳定性**：
- 部分主元选择避免小主元导致的精度损失
- 奇异阈值 1e-12 平衡精度和稳定性

### 数据结构

| 结构 | 关键字段 | 说明 |
|------|----------|------|
| `OpmArray` | `config: OpmConfig` | 完整配置 |
| | `array: SensorArray` | 传感器元数据 |
| | `sample_counter: u64` | 采样计数 |
| `OpmConfig` | `cross_talk: Vec<Vec<f64>>` | n×n 串扰矩阵 |
| | `active_shielding_coeffs: Vec<f64>` | 屏蔽系数 |

### 算法复杂度分析

| 操作 | 时间复杂度 | 空间复杂度 | 说明 |
|------|-----------|-----------|------|
| `compensate_cross_talk` | O(n³) | O(n²) | 高斯消元 |
| `full_cross_talk_compensation` | O(m × n³) | O(n) | m 为样本数 |
| `apply_active_shielding` | O(n) | O(1) | 逐点乘法 |
| `read_chunk` | O(m × n) | O(m × n) | 信号生成 |

### 信号合成公式

```rust
// 归一化因子
let scale = sens / 7.0;
let shielding = active_shielding_coeffs[ch];

// 脑磁信号
let alpha = 50.0 * scale * sin(2π × 10Hz × t + 0.3 × ch);
let beta  = 20.0 * scale * sin(2π × 20Hz × t + 0.7 × ch);
let gamma =  5.0 * scale * sin(2π × 40Hz × t + 1.1 × ch);
let brain = alpha + beta + gamma;

// 工频干扰（残余部分）
let residual = (1.0 - shielding.clamp(0.0, 1.0)).max(0.0);
let powerline = 500.0 * residual * (
    sin(2π × 60Hz × t) +
    0.3 × sin(2π × 120Hz × t) +
    0.1 × sin(2π × 180Hz × t)
);

// 白噪声
let white_sigma = sens * sqrt(sample_rate / 2.0);
let white = white_sigma * gaussian_random();

output = brain + powerline + white
```

## 关键代码路径与文件引用

### 当前文件内引用

```
opm.rs
├── OpmConfig (struct, line 18-35)
│   └── Default impl (line 37-72)
├── OpmArray (struct, line 82-86)
│   ├── new (fn, line 89-122)
│   ├── sensor_array (fn, line 125-127)
│   ├── compensate_cross_talk (fn, line 134-153)
│   ├── full_cross_talk_compensation (fn, line 156-187)
│   └── apply_active_shielding (fn, line 190-201)
├── solve_linear_system (fn, line 204-272)  // 高斯消元
├── SensorSource impl (line 274-336)
│   └── read_chunk (fn, line 287-335)
└── tests module (line 338-500)
    ├── make_opm (helper)
    ├── identity_cross_talk_is_noop
    ├── known_3x3_cross_talk_solution
    ├── singular_matrix_falls_back_to_diagonal
    ├── solve_linear_system_basic
    ├── solve_linear_system_singular_returns_none
    ├── full_cross_talk_compensation_time_series
    └── dimension_mismatch_error
```

### 外部依赖

| 依赖项 | 位置 | 用途 |
|--------|------|------|
| `SensorSource` | `ruv_neural_core::traits` | 传感器接口 |
| `SensorArray/SensorChannel` | `ruv_neural_core::sensor` | 元数据 |
| `MultiChannelTimeSeries` | `ruv_neural_core::signal` | 数据输出 |
| `RuvNeuralError` | `ruv_neural_core::error` | 错误处理 |
| `rand` | 外部 | 随机数 |
| `serde` | 外部 | 序列化 |

### 调用方

| 调用方 | 位置 | 用途 |
|--------|------|------|
| `lib.rs` 测试 | `tests::opm_sensor_source` | 接口验证 |
| 内部测试 | `tests::*` | 串扰算法验证 |
| 潜在应用 | 下游处理 | 串扰补偿调用 |

## 依赖与外部交互

### 编译依赖

```toml
[features]
opm = []  # 条件编译

[dependencies]
ruv_neural_core = { workspace = true }
serde = { workspace = true }
rand = { workspace = true }
```

### 运行时数据流

```
┌─────────────────────────────────────────────────────────────┐
│                      OpmArray                                │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐  │
│  │   Config    │    │  CrossTalk  │    │ ActiveShielding │  │
│  │(灵敏度/位置)│    │   Matrix    │    │    Coeffs       │  │
│  └──────┬──────┘    └──────┬──────┘    └─────────────────┘  │
│         │                  │                                 │
│         └──────────────────┼─────────────────┐               │
│                            ▼                 │               │
│                   ┌─────────────────┐       │               │
│                   │  read_chunk()   │◄──────┘               │
│                   │  (信号生成)      │                       │
│                   └────────┬────────┘                       │
│                            │                                │
│    ┌───────────────────────┼───────────────────────┐        │
│    ▼                       ▼                       ▼        │
│ ┌─────────┐          ┌──────────┐            ┌──────────┐  │
│ │ 脑磁信号 │          │ 工频干扰  │            │ 白噪声   │  │
│ │(α/β/γ) │          │(60Hz+谐波)│            │(SERF)   │  │
│ └────┬────┘          └────┬─────┘            └────┬─────┘  │
│      │                    │                       │         │
│      └────────────────────┼───────────────────────┘         │
│                           │                                 │
│                           ▼                                 │
│              ┌─────────────────────────┐                    │
│              │   MultiChannelTimeSeries │                    │
│              │      (fT 单位)           │                    │
│              └─────────────────────────┘                    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                   ┌─────────────────────┐
                   │ compensate_cross_   │  (后处理)
                   │    talk()           │
                   └─────────────────────┘
```

### 串扰补偿矩阵示例

```rust
// 3 通道系统的串扰矩阵
// 对角元 = 1.0（自身响应）
// 非对角元 = 耦合系数（典型值 0.01-0.1）
let cross_talk = vec![
    vec![1.0,  0.05, 0.02],  // 通道 0 接收: 自身 + 5% 通道 1 + 2% 通道 2
    vec![0.03, 1.0,  0.04],  // 通道 1 接收: 3% 通道 0 + 自身 + 4% 通道 2
    vec![0.01, 0.06, 1.0 ],  // 通道 2 接收: 1% 通道 0 + 6% 通道 1 + 自身
];
```

## 风险、边界与改进建议

### 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 高斯消元 O(n³) | 中 | 大通道数（>100）时计算开销显著 |
| 矩阵条件数 | 中 | 高度耦合的串扰矩阵可能导致数值不稳定 |
| 固定工频频率 | 低 | 硬编码 60 Hz，不支持 50 Hz 地区 |
| 无实时自适应 | 中 | 串扰矩阵固定，不支持在线更新 |

### 边界条件

1. **奇异矩阵**：`cross_talk` 行列式为零时回退到对角校正
2. **维度不匹配**：输入数据长度与配置不符时返回 `DimensionMismatch` 错误
3. **屏蔽系数范围**：`clamp(0.0, 1.0)` 确保物理合理性
4. **样本对齐**：`full_cross_talk_compensation` 要求所有通道样本数一致

### 改进建议

#### 短期改进

1. **支持 50/60 Hz 切换**：
```rust
pub struct OpmConfig {
    // ...
    pub powerline_freq_hz: f64,  // 50.0 或 60.0
}

impl Default for OpmConfig {
    fn default() -> Self {
        // 根据系统区域检测默认值
        let powerline_freq = detect_system_frequency();  // 50 或 60
        // ...
    }
}
```

2. **LU 分解缓存**：
```rust
pub struct OpmArray {
    // ...
    cross_talk_lu: Option<LUFactorization>,  // 缓存分解结果
}

impl OpmArray {
    pub fn new(config: OpmConfig) -> Self {
        // 预计算 LU 分解
        let cross_talk_lu = compute_lu(&config.cross_talk);
        // ...
    }
    
    fn compensate_cross_talk_fast(&self, raw: &mut [f64]) {
        // 使用缓存的 LU 分解，O(n²) 而非 O(n³)
        if let Some(lu) = &self.cross_talk_lu {
            lu.solve_inplace(raw);
        }
    }
}
```

3. **添加迭代精化**：
```rust
// 对病态矩阵使用迭代精化提高精度
fn compensate_with_refinement(&self, raw: &mut [f64]) -> Result<()> {
    let x0 = self.compensate_cross_talk(raw)?;
    // 计算残差并迭代精化
    for _ in 0..3 {
        let residual = compute_residual(&self.cross_talk, &x0, raw);
        let correction = solve_with_lu(&self.cross_talk_lu, &residual)?;
        x0.iter_mut().zip(correction).for_each(|(x, c)| *x += c);
    }
    raw.copy_from_slice(&x0);
    Ok(())
}
```

#### 中期改进

4. **自适应串扰估计**：
   - 实现在线串扰矩阵估计（基于参考信号）
   - 支持递归最小二乘（RLS）更新
   - 添加串扰变化检测

5. **梯度计补偿**：
   - 添加三轴梯度计数据接口
   - 实现高阶环境噪声抑制
   - 支持参考通道自适应滤波

6. **并行处理**：
   - 使用 Rayon 并行化 `full_cross_talk_compensation`
   - 时间样本间独立，天然可并行

#### 长期改进

7. **真实硬件接口**：
   - 实现与 QuSpin、FieldLine 等商用 OPM 的通信
   - 支持实时数据流和硬件配置
   - 集成触发和同步接口

8. **高级信号处理**：
   - 实现子空间投影干扰抑制
   - 添加信号空间分离（SSS）算法
   - 支持时频分析和动态成像

9. **阵列优化设计**：
   - 实现最优传感器位置计算
   - 支持非均匀采样和自适应重采样
   - 集成正向/逆向问题求解

### 测试覆盖分析

当前测试已覆盖：
- ✅ 单位矩阵无串扰情况
- ✅ 已知 3×3 矩阵求解验证
- ✅ 奇异矩阵回退机制
- ✅ 高斯消元基础功能
- ✅ 时序数据完整补偿
- ✅ 维度不匹配错误处理

建议补充：
- 病态矩阵精度测试（条件数 > 1e6）
- 大规模矩阵性能测试（n=128, 256）
- 实时性能测试（延迟 < 1ms 要求）
- 数值稳定性压力测试

### 性能优化路径

| 优化 | 预期加速 | 实现复杂度 |
|------|----------|-----------|
| LU 分解缓存 | 10-50× | 低 |
| SIMD 并行 | 2-8× | 中 |
| GPU 加速 (cuSOLVER) | 50-200× | 高 |
| 稀疏矩阵优化 | 2-10× | 中 |

对于典型 32 通道系统，当前实现已足够高效；对于 >128 通道的大规模阵列，建议实施 LU 缓存和并行优化。
