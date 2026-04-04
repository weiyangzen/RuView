# multiband.rs 深度研究文档

## 场景与职责

`multiband.rs` 实现 **ADR-029 Section 2.3** 定义的多频段 CSI 帧融合功能。该模块解决 ESP32-S3 信道跳变场景下的宽频带虚拟快照生成问题：

1. **信道跳变聚合**：将 50ms 驻留周期内采集的多信道 CSI 帧聚合成统一表示
2. **跨信道相干性评估**：量化不同信道间的一致性，检测异常或干扰
3. **宽频带特征生成**：为下游模型提供扩展频谱信息

核心应用场景：
- ESP32-S3 在信道 1/6/11（2412/2437/2462 MHz）间循环跳变
- 每个感知周期产生 3 个标准 56 子载波 CSI 行
- 融合为单一 `MultiBandCsiFrame` 供多静态融合使用

## 功能点目的

### 1. 多频段 CSI 帧 (`MultiBandCsiFrame`)

```rust
pub struct MultiBandCsiFrame {
    pub node_id: u8,                    // 源节点标识 (0-255)
    pub timestamp_us: u64,              // 感知周期时间戳
    pub channel_frames: Vec<CanonicalCsiFrame>,  // 每信道一帧
    pub frequencies_mhz: Vec<u32>,      // 中心频率列表 (MHz)
    pub coherence: f32,                 // 跨信道相干度 [0.0, 1.0]
}
```

### 2. Builder 模式构造

`MultiBandBuilder` 提供流式 API：

```rust
let frame = MultiBandBuilder::new(node_id, timestamp)
    .add_channel(frame_ch1, 2412)  // 信道 1
    .add_channel(frame_ch6, 2437)  // 信道 6
    .add_channel(frame_ch11, 2462) // 信道 11
    .build()?;
```

### 3. 跨信道相干性计算

使用**皮尔逊相关系数**评估信道间一致性：
- 计算所有信道对的振幅向量相关性
- 将相关系数 [-1, 1] 映射到相干度 [0, 1]
- 高相干度表示稳定的身体反射信号

### 4. 后处理工具函数

| 函数 | 用途 |
|------|------|
| `concatenate_amplitudes` | 拼接所有信道振幅为长向量（56×3=168） |
| `mean_amplitude` | 计算跨信道平均振幅（降噪） |

## 具体技术实现

### 关键数据结构

```rust
/// 多频段融合错误类型
#[derive(Debug, thiserror::Error)]
pub enum MultiBandError {
    #[error("No channel frames provided")]
    NoFrames,
    #[error("Subcarrier count mismatch: channel {channel_idx} has {got}, expected {expected}")]
    SubcarrierMismatch { channel_idx: usize, expected: usize, got: usize },
    #[error("Frequency count ({freq_count}) does not match frame count ({frame_count})")]
    FrequencyCountMismatch { freq_count: usize, frame_count: usize },
    #[error("Duplicate frequency {freq_mhz} MHz at index {idx}")]
    DuplicateFrequency { freq_mhz: u32, idx: usize },
}

/// 融合配置
#[derive(Debug, Clone)]
pub struct MultiBandConfig {
    pub window_us: u64,           // 时间窗口（默认 200ms）
    pub expected_channels: usize, // 预期信道数（默认 3）
    pub min_coherence: f32,       // 最小相干度（默认 0.3）
}
```

### 核心算法流程

#### 1. Builder 构建流程

```
MultiBandBuilder::new(node_id, timestamp)
    ↓
.add_channel(frame, freq) [多次调用]
    ↓
.build()
    ├── 验证：非空帧
    ├── 验证：频率数 == 帧数
    ├── 验证：无重复频率
    ├── 验证：一致子载波数
    ├── 按频率排序
    ├── 计算跨信道相干度
    └── 返回 MultiBandCsiFrame
```

#### 2. 跨信道相干性算法

```rust
fn compute_cross_channel_coherence(frames: &[CanonicalCsiFrame]) -> f32 {
    // 1. 计算所有信道对的皮尔逊相关系数
    for i in 0..frames.len() {
        for j in (i+1)..frames.len() {
            corr = pearson_correlation(&frames[i].amplitude, &frames[j].amplitude);
            total_corr += corr;
            pair_count += 1;
        }
    }
    
    // 2. 平均相关系数
    mean_corr = total_corr / pair_count;
    
    // 3. 映射到 [0, 1] 范围
    coherence = (mean_corr + 1.0) / 2.0
}
```

#### 3. 皮尔逊相关系数

```rust
fn pearson_correlation_f32(a: &[f32], b: &[f32]) -> f32 {
    let n = a.len().min(b.len());
    let mean_a = a.iter().sum::<f32>() / n as f32;
    let mean_b = b.iter().sum::<f32>() / n as f32;
    
    let mut cov = 0.0;
    let mut var_a = 0.0;
    let mut var_b = 0.0;
    
    for i in 0..n {
        let da = a[i] - mean_a;
        let db = b[i] - mean_b;
        cov += da * db;
        var_a += da * da;
        var_b += db * db;
    }
    
    cov / (var_a * var_b).sqrt()
}
```

### 复杂度分析

| 操作 | 时间复杂度 | 空间复杂度 |
|------|-----------|-----------|
| Builder::add_channel | O(1) | O(n_channels) |
| Builder::build | O(n² × n_subcarriers) | O(n_channels) |
| pearson_correlation | O(n_subcarriers) | O(1) |
| concatenate_amplitudes | O(n_channels × n_subcarriers) | O(n_channels × n_subcarriers) |
| mean_amplitude | O(n_channels × n_subcarriers) | O(n_subcarriers) |

## 关键代码路径与文件引用

### 模块结构

```
multiband.rs
├── Error Types
│   └── MultiBandError (4 variants)
├── Data Structures
│   ├── MultiBandCsiFrame
│   ├── MultiBandConfig
│   └── MultiBandBuilder
├── Core Functions
│   ├── compute_cross_channel_coherence
│   ├── pearson_correlation_f32
│   ├── concatenate_amplitudes
│   └── mean_amplitude
└── Tests (14 test cases)
```

### 依赖关系

```
multiband.rs
├── 输入依赖
│   └── CanonicalCsiFrame ← hardware_norm.rs
├── 输出使用
│   └── FusedSensingFrame ← multistatic.rs
└── 调用方
    └── RuvSensePipeline ← mod.rs
```

### 关键代码路径

```rust
// 1. 构造路径
MultiBandBuilder::new(node_id, timestamp)
    → add_channel(frame, freq) [链式]
    → build()
        → validate inputs
        → sort by frequency
        → compute_cross_channel_coherence()
            → pearson_correlation_f32() [pairwise]
        → MultiBandCsiFrame { ... }

// 2. 后处理路径
MultiBandCsiFrame
    → concatenate_amplitudes() → Vec<f32> [168 elements for 3×56]
    → mean_amplitude() → Vec<f32> [56 elements]
```

## 依赖与外部交互

### 输入依赖

| 类型 | 来源 | 用途 |
|------|------|------|
| `CanonicalCsiFrame` | `hardware_norm.rs` | 标准化 CSI 帧 |
| `HardwareType` | `hardware_norm.rs` | 硬件类型标记 |

### 输出接口

| 类型 | 使用者 | 用途 |
|------|--------|------|
| `MultiBandCsiFrame` | `multistatic.rs` | 多静态融合输入 |
| `MultiBandError` | 调用方 | 错误处理 |

### 与硬件抽象层集成

```
Raw CSI (ESP32-S3)
    ↓ 64 subcarriers
HardwareNormalizer::normalize()
    ↓ resample to 56
CanonicalCsiFrame
    ↓ 
MultiBandBuilder::add_channel()
    ↓ 3 channels
MultiBandCsiFrame
```

## 风险、边界与改进建议

### 当前风险

1. **信道顺序依赖**
   - 内部按频率排序，但输入顺序可能影响调试可读性
   - 建议：明确文档化排序行为

2. **相干性计算开销**
   - O(n²) 信道对计算，信道数增加时开销显著
   - 当前 3 信道（3 对）可接受，但 8 信道（28 对）需谨慎

3. **重复频率检测算法**
   - 使用 O(n²) 双重循环检测重复
   - 建议：使用 HashSet 优化至 O(n)

4. **单信道退化**
   - 单信道时相干性恒为 1.0，可能掩盖数据质量问题
   - 建议：添加单信道质量评估指标

### 边界条件

| 边界 | 行为 |
|------|------|
| 空帧列表 | 返回 `MultiBandError::NoFrames` |
| 频率数 ≠ 帧数 | 返回 `FrequencyCountMismatch` |
| 重复频率 | 返回 `DuplicateFrequency` |
| 子载波数不一致 | 返回 `SubcarrierMismatch` |
| 单信道 | 相干性 = 1.0（平凡一致） |
| 正交信号 | 相干性 ≈ 0.5（皮尔逊 ≈ 0） |

### 改进建议

1. **重复检测优化**
   ```rust
   // 当前 O(n²)
   for i in 0..n { for j in i+1..n { ... } }
   
   // 建议 O(n)
   let mut seen = HashSet::new();
   for (i, &freq) in frequencies.iter().enumerate() {
       if !seen.insert(freq) {
           return Err(MultiBandError::DuplicateFrequency { ... });
       }
   }
   ```

2. **加权相干性**
   ```rust
   // 建议：根据信道质量加权
   pub fn compute_weighted_coherence(
       frames: &[CanonicalCsiFrame],
       weights: &[f32],
   ) -> f32 { ... }
   ```

3. **增量更新支持**
   ```rust
   // 建议：支持流式添加信道
   pub struct StreamingMultiBandBuilder {
       partial_coherence: RunningCorrelation,
   }
   ```

4. **频域特征提取**
   ```rust
   // 建议：添加频域分析
   pub fn frequency_domain_features(&self) -> FrequencyFeatures { ... }
   ```

5. **配置验证**
   ```rust
   impl MultiBandConfig {
       pub fn validate(&self) -> Result<(), ConfigError> {
           if self.min_coherence < 0.0 || self.min_coherence > 1.0 {
               return Err(ConfigError::InvalidCoherence);
           }
           Ok(())
       }
   }
   ```

### 测试覆盖

模块包含 14 个单元测试，覆盖：
- 单信道构建
- 三信道排序验证
- 空帧错误
- 子载波不匹配错误
- 重复频率错误
- 相同信道相干性（≈1.0）
- 正交信道相干性（<0.9）
- 振幅拼接长度验证
- 平均振幅计算
- 皮尔逊相关系数（完美相关、负相关、空输入）

**测试缺口**：
- 缺乏大规模信道数测试（>10 信道）
- 缺乏噪声信道相干性测试
- 缺乏边界值测试（最小/最大子载波数）
