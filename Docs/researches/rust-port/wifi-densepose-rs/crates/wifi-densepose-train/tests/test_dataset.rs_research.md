# test_dataset.rs 研究文档

## 场景与职责

`test_dataset.rs` 是 `wifi-densepose-train` crate 的数据集模块集成测试文件，负责验证 CSI (Channel State Information) 数据集的加载、访问、批处理和迭代功能。测试覆盖合成数据集 (`SyntheticCsiDataset`) 和真实数据集 (`MmFiDataset`) 两种实现，确保数据管道在各种场景下都能可靠工作。

该测试文件是训练管道数据层的核心验证，直接关系到模型训练的数据质量和一致性。

## 功能点目的

### 1. 合成数据集基础功能测试
- **目的**: 验证 `SyntheticCsiDataset` 的基本属性和行为
- **测试项**:
  - `len_returns_constructor_count`: 验证 `len()` 返回构造函数指定的样本数
  - `is_empty_true_for_zero_length`: 零长度数据集返回 `is_empty() == true`
  - `is_empty_false_for_non_empty`: 非空数据集返回 `is_empty() == false`

### 2. 样本形状验证
- **目的**: 确保 `CsiSample` 的各个张量具有正确的形状
- **测试项**:
  - `get_sample_amplitude_shape`: 幅度张量形状为 `[T, n_tx, n_rx, n_sc]`
  - `get_sample_phase_shape`: 相位张量形状与幅度相同
  - `get_sample_keypoints_shape`: 关键点形状为 `[17, 2]`
  - `get_sample_visibility_shape`: 可见性形状为 `[17]`

### 3. 样本值范围验证
- **目的**: 验证合成数据集生成的值在预期范围内
- **测试项**:
  - `keypoints_in_unit_square`: 关键点坐标在 [0, 1] 范围内
  - `visibility_all_visible_in_synthetic`: 合成数据集中所有关键点可见性为 2.0
  - `amplitude_values_in_physics_range`: 幅度值在 [0.2, 0.8] 范围内 (物理模型: `0.5 + 0.3 * sin(...)`)

### 4. 确定性验证
- **目的**: 确保合成数据集是完全确定的（无随机性）
- **测试项**:
  - `get_is_deterministic_same_index`: 同一索引多次调用返回位相同结果
  - `different_indices_produce_different_samples`: 不同索引产生不同样本
  - `two_datasets_same_config_same_samples`: 相同配置的数据集产生相同样本
  - `different_config_produces_different_data`: 不同配置产生不同数据

### 5. 边界错误处理
- **目的**: 验证数据集正确处理越界访问
- **测试项**:
  - `get_out_of_bounds_returns_error`: 索引等于长度时返回错误
  - `get_large_index_returns_error`: 大索引返回错误

### 6. MM-Fi 数据集测试
- **目的**: 验证真实数据集加载器的错误处理
- **测试项**:
  - `mmfi_dataset_nonexistent_directory_returns_error`: 不存在目录返回 `DataNotFound` 错误
  - `mmfi_dataset_empty_directory_produces_empty_dataset`: 空目录产生空数据集

### 7. DataLoader 集成测试
- **目的**: 验证批处理和随机打乱功能
- **测试项**:
  - `dataloader_yields_all_samples_no_shuffle`: 无打乱时返回所有样本
  - `dataloader_yields_all_samples_with_shuffle`: 打乱时仍返回所有样本
  - `dataloader_shuffle_is_deterministic_same_seed`: 相同种子产生相同打乱顺序
  - `dataloader_shuffle_different_seeds_differ`: 不同种子产生不同顺序
  - `dataloader_num_batches_ceiling_division`: 批次数计算正确 (`ceil(n / batch_size)`)
  - `dataloader_empty_dataset_zero_batches`: 空数据集产生零批次

## 具体技术实现

### 关键流程

```rust
// 合成数据集创建和访问流程
let cfg = SyntheticConfig::default();
let ds = SyntheticCsiDataset::new(10, cfg.clone());
let sample = ds.get(0).expect("get(0) must succeed");
// sample.amplitude: Array4<f32> 形状 [100, 3, 3, 56]
// sample.phase: Array4<f32> 形状 [100, 3, 3, 56]
// sample.keypoints: Array2<f32> 形状 [17, 2]
// sample.keypoint_visibility: Array1<f32> 形状 [17]

// DataLoader 使用流程
let ds = SyntheticCsiDataset::new(n, default_cfg());
let dl = DataLoader::new(&ds, batch_size, shuffle, seed);
let total: usize = dl.iter().map(|batch| batch.len()).sum();
assert_eq!(total, n);  // 验证所有样本都被迭代
```

### 数据结构

**CsiSample** (来自 `src/dataset.rs`):
```rust
pub struct CsiSample {
    /// CSI 幅度张量 [window_frames, n_tx, n_rx, n_subcarriers]
    pub amplitude: Array4<f32>,
    /// CSI 相位张量 [window_frames, n_tx, n_rx, n_subcarriers]
    pub phase: Array4<f32>,
    /// COCO 17 关键点位置 [17, 2] (x, y)，归一化到 [0, 1]
    pub keypoints: Array2<f32>,
    /// 关键点可见性标志 [17]，COCO 约定: 0=未标注, 1=标注但不可见, 2=可见
    pub keypoint_visibility: Array1<f32>,
    /// 受试者标识符 (如 S01 对应 1)
    pub subject_id: u32,
    /// 动作标识符 (如 A01 对应 1)
    pub action_id: u32,
    /// 原始录制中的绝对帧索引
    pub frame_id: u64,
}
```

**SyntheticConfig**:
```rust
pub struct SyntheticConfig {
    pub num_subcarriers: usize,      // 默认: 56
    pub num_antennas_tx: usize,      // 默认: 3
    pub num_antennas_rx: usize,      // 默认: 3
    pub window_frames: usize,        // 默认: 100
    pub num_keypoints: usize,        // 默认: 17
    pub signal_frequency_hz: f32,    // 默认: 2.4e9
}
```

**CsiDataset Trait**:
```rust
pub trait CsiDataset: Send + Sync {
    fn len(&self) -> usize;
    fn get(&self, idx: usize) -> Result<CsiSample, DatasetError>;
    fn is_empty(&self) -> bool { self.len() == 0 }
    fn name(&self) -> &str;
}
```

**DataLoader**:
```rust
pub struct DataLoader<'a> {
    dataset: &'a dyn CsiDataset,
    batch_size: usize,
    shuffle: bool,
    seed: u64,
}
```

### 确定性算法

**Xorshift 随机打乱** (来自 `src/dataset.rs`):
```rust
fn xorshift_shuffle(indices: &mut [usize], seed: u64) {
    let n = indices.len();
    if n <= 1 { return; }
    let mut state = if seed == 0 { 0x853c49e6748fea9b } else { seed };
    for i in (1..n).rev() {
        state ^= state << 13;
        state ^= state >> 7;
        state ^= state << 17;
        let j = (state as usize) % (i + 1);
        indices.swap(i, j);
    }
}
```

**合成数据生成公式**:
- 幅度: `A = 0.5 + 0.3 × sin(2π × (idx × 0.01 + t × 0.1 + k × 0.05))`
- 相位: `φ = (2π × k / num_subcarriers) × (i + 1) × (j + 1)`
- 关键点: 
  - `x = 0.5 + 0.1 × sin(2π × idx × 0.007 + j)`
  - `y = 0.3 + j × 0.04`

## 关键代码路径与文件引用

### 被测试代码
- **`src/dataset.rs`**: 数据集模块实现
  - `CsiSample` - 样本结构
  - `CsiDataset` trait - 数据集接口
  - `SyntheticCsiDataset` - 合成数据集实现
  - `MmFiDataset` - MM-Fi 真实数据集实现
  - `DataLoader` - 批处理加载器
  - `xorshift_shuffle` - 确定性打乱算法

### 测试依赖
- **`tempfile::TempDir`**: 创建临时目录测试 MM-Fi 数据集
- **`ndarray`**: 张量操作和形状验证

### 相关文件
```
wifi-densepose-train/
├── src/
│   ├── dataset.rs       # 数据集实现
│   ├── error.rs         # DatasetError 定义
│   └── lib.rs           # 模块导出
└── tests/
    ├── test_dataset.rs  # 本文件
    └── ...
```

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 |
|------|------|
| `tempfile` | 临时目录创建用于 MM-Fi 测试 |
| `ndarray` | 张量形状验证和元素级比较 |

### 内部依赖
| 模块 | 用途 |
|------|------|
| `wifi_densepose_train::dataset::*` | 被测试的数据集类型 |
| `wifi_densepose_train::DatasetError` | 错误类型验证 |

### MM-Fi 数据集目录结构
```
<root>/
  S01/
    A01/
      wifi_csi.npy          # 幅度 [T, n_tx, n_rx, n_sc]
      wifi_csi_phase.npy    # 相位 [T, n_tx, n_rx, n_sc]
      gt_keypoints.npy      # 关键点 [T, 17, 3] (x, y, vis)
    A02/
      ...
  S02/
    ...
```

## 风险、边界与改进建议

### 潜在风险

1. **浮点数位级比较**
   - 风险: `to_bits()` 比较可能在不同架构上表现不同（如 x86 vs ARM）
   - 缓解: 使用 epsilon 比较的测试作为后备

2. **临时目录清理**
   - 风险: `TempDir` 在测试 panic 时可能无法及时清理
   - 缓解: 操作系统会自动清理临时目录

3. **大内存分配**
   - 风险: 测试创建多个大型张量（100×3×3×56 = 50,400 f32 = 200KB 每样本）
   - 缓解: 测试使用小样本数（5-20）

### 边界情况

1. **零样本数据集**
   - 已测试: `is_empty()` 和 DataLoader 空数据集行为

2. **单样本数据集**
   - 未明确测试，但 `len_returns_constructor_count` 包含 n=1 情况

3. **极大索引**
   - 已测试: `get_large_index_returns_error` 使用 1,000,000 作为测试

4. **MM-Fi 文件格式变化**
   - 风险: NPY 文件格式或形状变化可能导致测试失败
   - 缓解: 使用合成数据集进行主要测试

### 改进建议

1. **增加并发测试**
   ```rust
   #[test]
   fn dataset_is_thread_safe() {
       fn assert_send_sync<T: Send + Sync>() {}
       assert_send_sync::<SyntheticCsiDataset>();
   }
   ```

2. **增加压力测试**
   ```rust
   #[test]
   fn large_dataset_performance() {
       let ds = SyntheticCsiDataset::new(10000, cfg);
       // 测量迭代性能
   }
   ```

3. **增加 MM-Fi 模拟测试**
   ```rust
   #[test]
   fn mmfi_dataset_with_mock_files() {
       // 创建模拟 NPY 文件并测试完整加载流程
   }
   ```

4. **增加 DataLoader 边界测试**
   ```rust
   #[test]
   fn dataloader_batch_size_larger_than_dataset() {
       // 测试 batch_size > dataset.len() 的情况
   }
   ```

5. **增加子载波插值集成测试**
   ```rust
   #[test]
   fn mmfi_dataset_auto_interpolation() {
       // 验证 MmFiDataset 自动调用 interpolate_subcarriers
   }
   ```

### 测试覆盖率分析

| 功能 | 覆盖率 | 备注 |
|------|--------|------|
| SyntheticCsiDataset | 95% | 主要功能已覆盖 |
| MmFiDataset | 40% | 仅错误处理测试，缺少完整加载测试 |
| DataLoader | 90% | 主要功能已覆盖 |
| CsiSample | 100% | 形状和值范围已覆盖 |
| 错误处理 | 80% | 主要错误类型已覆盖 |

### 相关文档
- `src/dataset.rs` - 数据集实现
- `src/error.rs` - 错误类型定义
- `src/subcarrier.rs` - 子载波插值（数据集使用）
