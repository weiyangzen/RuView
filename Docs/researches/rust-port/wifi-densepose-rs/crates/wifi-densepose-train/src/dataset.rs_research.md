# dataset.rs 深度研究文档

## 场景与职责

`dataset.rs` 是 WiFi-DensePose 训练流水线的**数据加载核心模块**，负责定义数据集抽象和实现具体的数据加载器。该模块处理 MM-Fi 数据集的 NPY 文件读取、时间窗口切分、子载波插值，以及合成数据集的生成。

### 核心职责
1. **数据集抽象**：定义 `CsiDataset` trait，统一数据集接口
2. **MM-Fi 数据集**：从磁盘读取 NPY 文件，支持时间窗口切分
3. **合成数据集**：生成确定性 CSI 数据，用于测试和验证
4. **数据加载器**：提供批量化、可随机打乱的迭代器
5. **CSI 压缩**：使用 ruvector-temporal-tensor 实现时序数据压缩

---

## 功能点目的

### 1. CsiSample 数据结构

```rust
pub struct CsiSample {
    pub amplitude: Array4<f32>,      // [window_frames, n_tx, n_rx, n_subcarriers]
    pub phase: Array4<f32>,          // [window_frames, n_tx, n_rx, n_subcarriers]
    pub keypoints: Array2<f32>,      // [17, 2] - COCO 关键点 (x, y)
    pub keypoint_visibility: Array1<f32>, // [17] - 可见性标志
    pub subject_id: u32,             // 受试者 ID
    pub action_id: u32,              // 动作 ID
    pub frame_id: u64,               // 绝对帧索引
}
```

### 2. CsiDataset Trait

```rust
pub trait CsiDataset: Send + Sync {
    fn len(&self) -> usize;
    fn get(&self, idx: usize) -> Result<CsiSample, DatasetError>;
    fn is_empty(&self) -> bool;
    fn name(&self) -> &str;
}
```

**设计要点**：
- `Send + Sync` 约束支持跨线程共享
- 惰性加载：样本在 `get()` 调用时才从磁盘读取

### 3. DataLoader 批处理

```rust
pub struct DataLoader<'a> {
    dataset: &'a dyn CsiDataset,
    batch_size: usize,
    shuffle: bool,
    seed: u64,
}
```

**特性**：
- 支持确定性随机打乱（Xorshift64 PRNG）
- 失败样本跳过（记录警告日志）
- 最后一个批次可能小于 batch_size

### 4. MmFiDataset 目录结构

```
<root>/
  S01/                    # 受试者 01
    A01/                  # 动作 01
      wifi_csi.npy        # 幅度 [T, n_tx, n_rx, n_sc]
      wifi_csi_phase.npy  # 相位 [T, n_tx, n_rx, n_sc]
      gt_keypoints.npy    # 关键点 [T, 17, 3] (x, y, vis)
    A02/
      ...
  S02/
    ...
```

### 5. 合成数据集模型

**幅度模型**：
```
A = 0.5 + 0.3 × sin(2π × (idx × 0.01 + t × 0.1 + k × 0.05))
```

**相位模型**：
```
φ = (2π × k / num_subcarriers) × (i + 1) × (j + 1)
```

**关键点模型**：
```
x = 0.5 + 0.1 × sin(2π × idx × 0.007 + j)
y = 0.3 + j × 0.04
```

### 6. CompressedCsiBuffer 压缩

使用 `ruvector-temporal-tensor` 实现分层量化：
- 热帧（最近 10 帧）：~8-bit 精度
- 温帧：5-7 bit 精度
- 冷帧：3 bit 精度
- **压缩比**：50-75% 内存减少

---

## 具体技术实现

### 1. Xorshift64 确定性打乱

```rust
fn xorshift_shuffle(indices: &mut [usize], seed: u64) {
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

**特点**：
- 无需外部 RNG crate
- 跨平台可复现
- 零分配

### 2. MmFiDataset 索引构建

```rust
pub fn discover(root: &Path, window_frames: usize, target_subcarriers: usize, num_keypoints: usize) 
    -> Result<Self, DatasetError>
```

**流程**：
1. 遍历 `S??` 受试者目录
2. 遍历 `A??` 动作目录
3. 检查必需文件存在性
4. 使用 `peek_npy_first_dim` 快速读取帧数
5. 构建累积窗口索引（前缀和数组）

**索引结构**：
```rust
struct MmFiEntry {
    subject_id: u32,
    action_id: u32,
    amp_path: PathBuf,
    phase_path: PathBuf,
    kp_path: PathBuf,
    num_frames: usize,
    window_frames: usize,
}

// 累积数组：cumulative[i] 表示前 i-1 个条目的总窗口数
cumulative: Vec<usize>,  // len = entries.len() + 1
```

### 3. 样本定位（二分查找）

```rust
fn locate(&self, idx: usize) -> Option<(usize, usize)> {
    let entry_idx = self.cumulative.partition_point(|&c| c <= idx)
        .saturating_sub(1);
    let frame_offset = idx - self.cumulative[entry_idx];
    Some((entry_idx, frame_offset))
}
```

时间复杂度：O(log n)

### 4. NPY 文件高效读取

**快速读取帧数**（不加载整个文件）：
```rust
fn peek_npy_first_dim(path: &Path) -> Result<usize, DatasetError>
```

解析 NPY 文件头：
1. 读取 6 字节 magic：`\x93NUMPY`
2. 读取 2 字节版本
3. 读取头部长度（v1: 2字节, v2: 4字节）
4. 解析 ASCII header 中的 `'shape': (T, ...)`

### 5. 子载波插值集成

```rust
let amplitude = if n_sc != self.target_subcarriers {
    interpolate_subcarriers(&amp_window, self.target_subcarriers)
} else {
    amp_window
};
```

自动在样本加载时应用插值。

### 6. 压缩缓冲区实现

```rust
impl CompressedCsiBuffer {
    pub fn from_array4(data: &Array4<f32>, tensor_id: u64) -> Self
    pub fn get_frame(&self, t: usize) -> Option<Vec<f32>>
    pub fn to_array4(&self, n_tx: usize, n_rx: usize, n_sc: usize) -> Array4<f32>
}
```

**压缩流程**：
1. 创建 `TemporalTensorCompressor`（分层策略）
2. 逐帧设置访问计数（模拟时间局部性）
3. 推送帧数据到压缩器
4. 收集完成的段（segment）
5. 计算压缩比

---

## 关键代码路径与文件引用

### 内部依赖

```
dataset.rs
    ├── use crate::error::DatasetError      (error.rs)
    ├── use crate::subcarrier::interpolate_subcarriers  (subcarrier.rs)
    ├── use ruvector_temporal_tensor::{TemporalTensorCompressor, TierPolicy}
    └── use ruvector_temporal_tensor::segment as tt_segment
```

### 外部调用方

| 调用方 | 用途 |
|--------|------|
| `trainer.rs` | 创建 DataLoader 进行训练迭代 |
| `bin/train.rs` | 加载 MM-Fi 数据集 |
| `lib.rs` | 重新导出 CsiDataset, DataLoader 等 |

### 关键代码路径

```
MmFiDataset::discover(root)
    ├── read_dir(root) 遍历 S?? 目录
    ├── 对每个 subject 遍历 A?? 目录
    ├── peek_npy_first_dim() 快速获取帧数
    ├── 构建 entries 和 cumulative 数组
    └── info!() 记录扫描统计

MmFiDataset::get(idx)
    ├── locate(idx) 二分查找定位 entry
    ├── load_npy_f32() 加载幅度 NPY
    ├── load_npy_f32() 加载相位 NPY（可选）
    ├── interpolate_subcarriers() 插值
    ├── load_npy_kp() 加载关键点
    └── 构建 CsiSample

DataLoader::iter()
    ├── xorshift_shuffle() 打乱索引（如启用）
    └── DataLoaderIter::next()
        ├── 获取批次索引范围
        ├── dataset.get(idx) 加载每个样本
        ├── 失败时 warn!() 并跳过
        └── 返回 Vec<CsiSample>

SyntheticCsiDataset::get(idx)
    ├── amp_value() 计算确定性幅度
    ├── phase_value() 计算确定性相位
    ├── keypoint_xy() 计算确定性关键点
    └── 构建 CsiSample
```

---

## 依赖与外部交互

### 直接依赖

| crate | 用途 |
|-------|------|
| `ndarray` | N 维数组操作 |
| `ndarray-npy` | NPY 文件读写 |
| `ruvector-temporal-tensor` | 时序数据压缩 |
| `tracing` | 日志记录（debug, info, warn） |
| `std::path` | 路径处理 |

### 数据流

```
磁盘 NPY 文件
    └── MmFiDataset::discover()
        └── MmFiEntry 索引
            └── MmFiDataset::get()
                ├── 幅度/相位数组
                │   └── interpolate_subcarriers()
                │       └── CsiSample
                └── 关键点数组
                    └── CsiSample
                        └── DataLoader::iter()
                            └── Vec<CsiSample> 批次
                                └── Trainer
```

---

## 风险、边界与改进建议

### 当前风险

1. **NPY 文件头解析脆弱**：
   - `peek_npy_first_dim` 使用字符串匹配解析 shape
   - 对非标准 NPY 格式可能失败

2. **相位文件可选性**：
   - 相位文件缺失时返回零数组
   - 可能导致训练数据不完整

3. **内存使用**：
   - 每个样本加载时完整读取 NPY 文件
   - 大文件可能导致内存压力

4. **索引边界检查**：
   - `parse_id_suffix` 对非标准目录名返回 0
   - 可能导致 ID 冲突

### 边界条件

1. **窗口切分**：
   - `num_windows = num_frames - window_frames + 1`
   - 当 `num_frames < window_frames` 时，贡献 0 个窗口

2. **批次处理**：
   - 最后一个批次可能小于 batch_size
   - 空批次返回 None

3. **合成数据集**：
   - 完全确定性，相同 idx 始终返回相同值
   - 关键点坐标限制在 [0, 1] 范围内

### 改进建议

1. **NPY 解析增强**：
   ```rust
   // 使用 ndarray-npy 的 Header 解析而非字符串匹配
   use ndarray_npy::NpzReader;
   ```

2. **内存映射支持**：
   ```rust
   // 对大文件使用 memmap
   use memmap2::Mmap;
   ```

3. **缓存层**：
   ```rust
   pub struct CachedDataset<D: CsiDataset> {
       inner: D,
       cache: LruCache<usize, CsiSample>,
   }
   ```

4. **并行数据加载**：
   ```rust
   // 使用 rayon 并行加载批次
   use rayon::prelude::*;
   ```

5. **数据验证增强**：
   ```rust
   impl CsiSample {
       pub fn validate(&self) -> Result<(), DatasetError> {
           // 检查数值范围、NaN、形状匹配
       }
   }
   ```

6. **进度报告**：
   ```rust
   // 在 discover 中添加进度条
   use indicatif::ProgressBar;
   ```

### 测试覆盖

当前测试覆盖：
- ✅ 合成数据集形状验证
- ✅ 合成数据集确定性验证
- ✅ DataLoader 批次计数
- ✅ DataLoader 打乱确定性
- ✅ 压缩缓冲区往返测试
- ✅ ID 后缀解析

建议增加：
- MM-Fi 数据集模拟测试（使用临时目录）
- 大文件性能测试
- 并发访问测试
- 损坏 NPY 文件错误处理测试
