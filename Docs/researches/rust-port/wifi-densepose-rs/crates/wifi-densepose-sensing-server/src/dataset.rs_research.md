# dataset.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`dataset.rs` 是 WiFi-DensePose Rust 传感服务器 (`wifi-densepose-sensing-server`) 的数据集加载模块，实现了 ADR-023 Phase 1 规范，提供统一的数据加载管道用于 WiFi-to-DensePose 训练。

### 1.2 核心职责
该模块实现了以下关键功能：
- **多数据集支持**：统一加载 MM-Fi (NeurIPS 2023) 和 Wi-Pose 数据集
- **从零实现的文件解析器**：不依赖外部库，自行实现 `.npy` 和 `.mat` v5 格式解析
- **子载波重采样**：通过线性插值或零填充统一不同数据集的子载波数量（统一到 56）
- **数据管道抽象**：提供 `DataPipeline` 统一处理数据加载、窗口化、归一化

### 1.3 在系统中的位置
```
trainer.rs / training_api.rs / graph_transformer.rs (调用方)
    └── dataset.rs (本模块)
        ├── NpyReader (NumPy 格式解析)
        ├── MatReader (MATLAB v5 格式解析)
        ├── SubcarrierResampler (子载波重采样)
        ├── MmFiDataset (MM-Fi 数据集加载)
        ├── WiPoseDataset (Wi-Pose 数据集加载)
        └── DataPipeline (统一数据管道)
```

---

## 2. 功能点目的

### 2.1 文件格式解析
| 功能 | 目的 | 关键结构 |
|------|------|----------|
| NPY 解析 | 加载 NumPy 数组文件 | `NpyReader` |
| MAT v5 解析 | 加载 MATLAB 数据文件 | `MatReader` |
| 字节序处理 | 支持大端/小端数据 | 解析器内部 |
| Fortran 顺序转换 | 列优先转行优先 | `NpyReader::parse` |

### 2.2 数据重采样
| 功能 | 目的 | 关键方法 |
|------|------|----------|
| 幅度重采样 | 统一不同数据集的子载波数 | `SubcarrierResampler::resample` |
| 相位重采样 | 带解卷绕的相位插值 | `SubcarrierResampler::resample_phase` |
| 零填充上采样 | 保持频谱特性的填充策略 | `zero_pad` |
| 线性插值下采样 | 平滑降采样 | `interpolate` |

### 2.3 数据集加载
| 功能 | 目的 | 关键结构 |
|------|------|----------|
| MM-Fi 加载 | 加载 56 子载波 CSI 数据 | `MmFiDataset` |
| Wi-Pose 加载 | 加载 30→56 子载波 CSI 数据 | `WiPoseDataset` |
| 关键点映射 | 18→17 COCO 关键点转换 | `map_18_to_17` |
| 训练/验证分割 | 数据集划分 | `split_train_val` |

### 2.4 数据管道
| 功能 | 目的 | 关键结构 |
|------|------|----------|
| 统一数据加载 | 支持多数据源组合 | `DataPipeline` |
| 滑动窗口 | 生成时序训练样本 | `extract_windows` |
| 数据归一化 | Z-score 标准化 | `normalize_samples` |
| 数据源配置 | 声明式数据源定义 | `DataSource`, `DataConfig` |

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// CSI 样本
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CsiSample {
    pub amplitude: Vec<f32>,      // 子载波幅度
    pub phase: Vec<f32>,          // 子载波相位
    pub timestamp_ms: u64,        // 时间戳
}

/// 身体部位 UV 坐标（DensePose）
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct BodyPartUV {
    pub part_id: u8,
    pub u_coords: Vec<f32>,
    pub v_coords: Vec<f32>,
}

/// 姿态标签（17 COCO 关键点）
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct PoseLabel {
    pub keypoints: [(f32, f32, f32); 17],  // (x, y, confidence)
    pub body_parts: Vec<BodyPartUV>,
    pub confidence: f32,
}

/// NPY 数组
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct NpyArray {
    pub shape: Vec<usize>,
    pub data: Vec<f32>,
}

/// 训练样本
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TrainingSample {
    pub csi_window: Vec<Vec<f32>>,  // [window_size, n_subcarriers]
    pub pose_label: PoseLabel,
    pub source: &'static str,        // "mmfi" 或 "wipose"
}
```

### 3.2 NPY 格式解析实现

```rust
/// NPY 文件头结构：
/// [0..6]   : magic "\x93NUMPY"
/// [6]      : major version (1, 2, or 3)
/// [7]      : minor version
/// [8..10]  : header length (v1: u16 LE, v2/v3: u32 LE)
/// [header] : ASCII dict with 'descr', 'fortran_order', 'shape'
/// [data]   : raw array data

impl NpyReader {
    pub fn parse(buf: &[u8]) -> Result<NpyArray> {
        // 1. 验证 magic
        if &buf[0..6] != b"\x93NUMPY" { ... }
        
        // 2. 解析版本和头部长度
        let (header_len, header_start) = match major {
            1 => (u16::from_le_bytes([buf[8], buf[9]]) as usize, 10),
            2 | 3 => (u32::from_le_bytes([buf[8..12]]) as usize, 12),
            _ => error
        };
        
        // 3. 提取 dtype 信息
        let dtype = Self::extract_field(hdr, "descr")?;
        let is_f64 = dtype.contains("f8") || dtype.contains("float64");
        let is_big = dtype.starts_with('>');
        
        // 4. 解析形状
        let shape = Self::parse_shape(hdr)?;
        
        // 5. 读取数据（处理字节序和精度转换）
        let data: Vec<f32> = if is_f64 { ... } else { ... };
        
        // 6. Fortran 顺序转置
        if fortran && shape.len() == 2 { ... }
    }
}
```

### 3.3 MAT v5 格式解析实现

```rust
/// MAT v5 文件结构：
/// [0..116]    : 文本头
/// [116..124]  : 子系统数据偏移
/// [124..126]  : 版本 (0x0100)
/// [126..128]  : 字节序标记 (0x4D49 = MI, big-endian)
/// [128..]     : 数据元素序列

/// 数据类型标记
const MI_INT8: u32 = 1;
const MI_INT32: u32 = 5;
const MI_UINT32: u32 = 6;
const MI_SINGLE: u32 = 7;
const MI_DOUBLE: u32 = 9;
const MI_MATRIX: u32 = 14;

impl MatReader {
    pub fn parse(buf: &[u8]) -> Result<HashMap<String, NpyArray>> {
        // 1. 检测字节序
        let swap = u16::from_le_bytes([buf[126], buf[127]]) == 0x4D49;
        
        // 2. 遍历数据元素
        while off + 8 <= buf.len() {
            let (dt, ds, ts) = Self::read_tag(buf, off, swap)?;
            if dt == MI_MATRIX {
                if let Ok((name, array)) = Self::parse_matrix(...) {
                    result.insert(name, array);
                }
            }
        }
    }
    
    fn parse_matrix(buf: &[u8], swap: bool) -> Result<(String, NpyArray)> {
        // 解析矩阵维度、名称、数据
        // 处理 MI_INT32 (dims), MI_INT8 (name), MI_SINGLE/MI_DOUBLE (data)
    }
}
```

### 3.4 子载波重采样算法

```rust
impl SubcarrierResampler {
    pub fn resample(input: &[f32], from: usize, to: usize) -> Vec<f32> {
        if from == to { return input.to_vec(); }
        if from < to { Self::zero_pad(input, from, to) } 
        else { Self::interpolate(input, from, to) }
    }
    
    /// 零填充上采样（保持中心对齐）
    fn zero_pad(input: &[f32], from: usize, to: usize) -> Vec<f32> {
        let pad_left = (to - from) / 2;
        let mut out = vec![0.0f32; to];
        for i in 0..from.min(input.len()) {
            if pad_left + i < to { out[pad_left + i] = input[i]; }
        }
        out
    }
    
    /// 线性插值下采样
    fn interpolate(input: &[f32], from: usize, to: usize) -> Vec<f32> {
        let n = input.len().min(from);
        (0..to).map(|i| {
            let pos = i as f64 * (n - 1) as f64 / (to - 1).max(1) as f64;
            let lo = pos.floor() as usize;
            let hi = (lo + 1).min(n - 1);
            let f = (pos - lo as f64) as f32;
            input[lo] * (1.0 - f) + input[hi] * f
        }).collect()
    }
    
    /// 相位解卷绕 + 重采样
    pub fn resample_phase(input: &[f32], from: usize, to: usize) -> Vec<f32> {
        let unwrapped = Self::phase_unwrap(input);  // 解卷绕
        let resampled = if from < to { ... } else { ... };
        // 重新卷绕到 [-π, π]
        resampled.iter().map(|&p| {
            let mut w = p % (2.0 * pi);
            if w > pi { w -= 2.0 * pi; }
            if w < -pi { w += 2.0 * pi; }
            w
        }).collect()
    }
    
    fn phase_unwrap(phase: &[f32]) -> Vec<f32> {
        let mut out = vec![0.0f32; phase.len()];
        out[0] = phase[0];
        for i in 1..phase.len() {
            let mut d = phase[i] - phase[i - 1];
            while d > pi { d -= 2.0 * pi; }
            while d < -pi { d += 2.0 * pi; }
            out[i] = out[i - 1] + d;
        }
        out
    }
}
```

### 3.5 MM-Fi 数据集加载流程

```rust
impl MmFiDataset {
    pub const SUBCARRIERS: usize = 56;  // 目标子载波数
    
    pub fn load_from_directory(path: &Path) -> Result<Self> {
        // 1. 加载幅度数据 (csi_amplitude.npy 或 csi.npy)
        let amp = NpyReader::read_file(&Self::find(path, &["csi_amplitude.npy", "csi.npy"])?)?;
        let n_frames = amp.shape[0];
        let raw_sc = amp.shape[1];
        
        // 2. 可选：加载相位数据
        let phase_arr = Self::find(path, &["csi_phase.npy"]).ok()
            .and_then(|p| NpyReader::read_file(&p).ok());
        
        // 3. 加载关键点标签 (labels.npy 或 keypoints.npy)
        let lab = NpyReader::read_file(&Self::find(path, &["labels.npy", "keypoints.npy"])?)?;
        
        // 4. 逐帧处理
        for i in 0..n_frames {
            // 重采样幅度到 56 子载波
            let amplitude = SubcarrierResampler::resample(&amp.data[s..s+raw_sc], raw_sc, 56);
            
            // 重采样相位（带解卷绕）
            let phase = phase_arr.as_ref().map(|pa| {
                SubcarrierResampler::resample_phase(&pa.data[ps..ps+raw_sc], raw_sc, 56)
            }).unwrap_or_else(|| vec![0.0; 56]);
            
            // 解析 17 个 COCO 关键点 (x, y, confidence)
            let ks = i * 17 * 3;
            let mut kp = [(0.0f32, 0.0, 0.0); 17];
            for k in 0..17 { kp[k] = (d[k*3], d[k*3+1], d[k*3+2]); }
            
            csi_frames.push(CsiSample { amplitude, phase, timestamp_ms: i as u64 * 50 });
            labels.push(PoseLabel { keypoints: kp, body_parts: Vec::new(), confidence: 1.0 });
        }
        
        Ok(Self { csi_frames, labels, sample_rate_hz: 20.0, n_subcarriers: 56 })
    }
}
```

### 3.6 Wi-Pose 数据集加载流程

```rust
impl WiPoseDataset {
    pub const RAW_SUBCARRIERS: usize = 30;      // 原始子载波数
    pub const TARGET_SUBCARRIERS: usize = 56;   // 目标子载波数
    pub const RAW_KEYPOINTS: usize = 18;        // 原始关键点数
    pub const COCO_KEYPOINTS: usize = 17;       // 目标 COCO 关键点数
    
    pub fn load_from_mat(path: &Path) -> Result<Self> {
        let arrays = MatReader::read_file(path)?;
        
        // 1. 查找 CSI 数据变量（支持多种命名）
        let csi = arrays.get("csi")
            .or_else(|| arrays.get("csi_data"))
            .or_else(|| arrays.get("CSI"))
            .ok_or_else(|| DatasetError::Missing("no CSI variable".into()))?;
        
        // 2. 查找关键点数据
        let lab = arrays.get("keypoints")
            .or_else(|| arrays.get("labels"))
            .or_else(|| arrays.get("pose"));
        
        // 3. 逐帧处理
        for i in 0..n {
            // 30→56 子载波重采样
            let amp = SubcarrierResampler::resample(&csi.data[s..s+raw], 30, 56);
            
            // 18→17 关键点映射（丢弃索引 1）
            let label = lab.and_then(|la| {
                let ks = i * 18 * 3;
                Some(Self::map_18_to_17(&la.data[ks..ks + 54]))
            }).unwrap_or_default();
            
            csi_frames.push(CsiSample { 
                amplitude: amp, 
                phase: vec![0.0; 56],  // Wi-Pose 无相位数据
                timestamp_ms: i as u64 * 100 
            });
            labels.push(label);
        }
        
        Ok(Self { csi_frames, labels, sample_rate_hz: 10.0, n_subcarriers: 56 })
    }
    
    /// 18→17 COCO 关键点映射
    /// 保留索引 0 (nose)，丢弃索引 1，将 2..18 映射到 1..17
    fn map_18_to_17(data: &[f32]) -> PoseLabel {
        let mut kp = [(0.0f32, 0.0, 0.0); 17];
        if data.len() >= 18 * 3 {
            kp[0] = (data[0], data[1], data[2]);  // nose
            for i in 1..17 { 
                let s = (i + 1) * 3; 
                kp[i] = (data[s], data[s+1], data[s+2]); 
            }
        }
        PoseLabel { keypoints: kp, body_parts: Vec::new(), confidence: 1.0 }
    }
}
```

### 3.7 数据管道实现

```rust
pub struct DataPipeline { config: DataConfig }

impl DataPipeline {
    pub fn load(&self) -> Result<Vec<TrainingSample>> {
        let mut out = Vec::new();
        self.load_source(&self.config.source, &mut out)?;
        if self.config.normalize && !out.is_empty() { 
            Self::normalize_samples(&mut out); 
        }
        Ok(out)
    }
    
    fn load_source(&self, src: &DataSource, out: &mut Vec<TrainingSample>) -> Result<()> {
        match src {
            DataSource::MmFi(p) => {
                let mut ds = MmFiDataset::load_from_directory(p)?;
                if ds.n_subcarriers != self.config.target_subcarriers {
                    ds.resample_subcarriers(ds.n_subcarriers, self.config.target_subcarriers);
                }
                self.extract_windows(&ds.csi_frames, &ds.labels, "mmfi", out);
            }
            DataSource::WiPose(p) => { ... }
            DataSource::Combined(srcs) => { 
                for s in srcs { self.load_source(s, out)?; } 
            }
        }
        Ok(())
    }
    
    /// 滑动窗口提取
    fn extract_windows(&self, frames: &[CsiSample], labels: &[PoseLabel],
                       source: &'static str, out: &mut Vec<TrainingSample>) {
        let (ws, stride) = (self.config.window_size, self.config.stride.max(1));
        let mut s = 0;
        while s + ws <= frames.len() {
            let window: Vec<Vec<f32>> = frames[s..s+ws].iter()
                .map(|f| f.amplitude.clone()).collect();
            let label = labels.get(s + ws / 2).cloned().unwrap_or_default();
            out.push(TrainingSample { csi_window: window, pose_label: label, source });
            s += stride;
        }
    }
    
    /// Z-score 归一化
    fn normalize_samples(samples: &mut [TrainingSample]) {
        // 1. 计算全局均值和标准差
        let (mut sum, mut sq) = (vec![0.0f64; ns], vec![0.0f64; ns]);
        for s in samples.iter() {
            for f in &s.csi_window {
                for (j, &v) in f.iter().enumerate().take(ns) {
                    let v = v as f64; sum[j] += v; sq[j] += v * v;
                }
            }
        }
        let mean: Vec<f64> = sum.iter().map(|s| s / cnt as f64).collect();
        let std: Vec<f64> = sq.iter().zip(mean.iter())
            .map(|(&s, &m)| (s / cnt as f64 - m * m).max(0.0).sqrt().max(1e-8))
            .collect();
        
        // 2. 应用归一化
        for s in samples.iter_mut() {
            for f in &mut s.csi_window {
                for (j, v) in f.iter_mut().enumerate().take(ns) {
                    *v = ((*v as f64 - mean[j]) / std[j]) as f32;
                }
            }
        }
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| serde | 外部 crate | 数据结构序列化 |
| std::io | 标准库 | 文件 I/O |
| std::collections::HashMap | 标准库 | MAT 解析结果存储 |

### 4.2 调用方引用
| 调用方 | 引用方式 | 用途 |
|--------|----------|------|
| `lib.rs` | `pub mod dataset;` | 模块导出 |
| `trainer.rs` | `use crate::dataset;` | 训练数据加载 |
| `trainer.rs` | `dataset::TrainingSample` | 训练样本类型 |
| `training_api.rs` | `use wifi_densepose_sensing_server::dataset;` | API 层数据加载 |
| `graph_transformer.rs` | 间接通过 trainer | 模型输入准备 |

### 4.3 关键代码行号
| 功能 | 行号范围 | 说明 |
|------|----------|------|
| 错误类型定义 | 15-44 | `DatasetError` 枚举 |
| NPY 解析 | 46-151 | `NpyArray`, `NpyReader` |
| MAT 解析 | 153-264 | `MatReader` 及常量定义 |
| 核心数据结构 | 266-296 | `CsiSample`, `BodyPartUV`, `PoseLabel` |
| 子载波重采样 | 298-359 | `SubcarrierResampler` |
| MM-Fi 数据集 | 361-450 | `MmFiDataset` |
| Wi-Pose 数据集 | 452-507 | `WiPoseDataset` |
| 数据管道 | 509-610 | `DataPipeline`, `DataConfig`, `TrainingSample` |
| 单元测试 | 612-850 | 全面的测试覆盖 |

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖
```toml
[dependencies]
serde = { workspace = true }      # 用于数据结构序列化
```

### 5.2 文件系统交互
| 操作 | 路径/模式 | 说明 |
|------|-----------|------|
| NPY 读取 | `*.npy` | NumPy 数组文件 |
| MAT 读取 | `*.mat` | MATLAB v5 文件 |
| 目录扫描 | `data/mmfi/*/` | MM-Fi 数据集目录结构 |

### 5.3 数据集文件格式

#### MM-Fi 数据集结构
```
data/mmfi/
└── <scene>/
    ├── csi_amplitude.npy  # [n_frames, n_subcarriers] 或 [n_frames, n_subcarriers, ...]
    ├── csi_phase.npy      # 可选，同幅度维度
    └── labels.npy         # [n_frames, 17, 3] - 17 COCO 关键点 (x, y, confidence)
```

#### Wi-Pose 数据集结构
```
data/wipose/
└── <dataset>.mat          # 包含变量: csi/csi_data/CSI, keypoints/labels/pose
```

### 5.4 数据流
```
文件系统 (.npy/.mat)
    ↓
NpyReader / MatReader
    ↓
原始数组数据
    ↓
SubcarrierResampler (30/56/114 → 56)
    ↓
MmFiDataset / WiPoseDataset
    ↓
CsiSample + PoseLabel
    ↓
DataPipeline::extract_windows
    ↓
TrainingSample (窗口化数据)
    ↓
DataPipeline::normalize_samples (可选)
    ↓
trainer.rs / graph_transformer.rs
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 | 代码位置 |
|------|----------|------|----------|
| 大文件内存占用 | 高 | 整个文件加载到内存 | `NpyReader::read_file` |
| 无内存映射 | 中 | 不支持大文件流式读取 | 整体设计 |
| MAT v7.3 不支持 | 中 | 仅支持 v5 格式 | `MatReader::parse` |
| NPY v2/v3 测试不足 | 低 | 主要测试 v1 格式 | 测试代码 |
| 相位数据缺失处理 | 低 | Wi-Pose 使用零填充 | `WiPoseDataset::load_from_mat` |

### 6.2 边界条件

| 边界 | 行为 | 代码位置 |
|------|------|----------|
| 空文件 | 返回 FormatError "file too small" | L72 |
| 不支持的 dtype | 返回 FormatError | L94-96 |
| 截断的数据 | 返回 FormatError "data truncated" | L102-104 |
| 空输入重采样 | 返回空向量或原样复制 | L306, L312 |
| 单元素插值 | 返回重复该元素的向量 | L336 |
| 缺失标签文件 | 返回 Missing 错误 | `MmFiDataset::find` |

### 6.3 改进建议

#### 高优先级
1. **内存映射支持**
   ```rust
   // 添加 memmap2 依赖，支持大文件流式读取
   use memmap2::Mmap;
   pub fn read_file_mmap(path: &Path) -> Result<NpyArray> { ... }
   ```

2. **MAT v7.3 (HDF5) 支持**
   ```rust
   // HDF5 格式使用不同的文件结构
   // 需要添加 hdf5 依赖或文档说明限制
   ```

3. **并发加载**
   ```rust
   // 使用 rayon 并行加载多个文件
   use rayon::prelude::*;
   pub fn load_parallel(paths: &[PathBuf]) -> Vec<Result<MmFiDataset>> { ... }
   ```

#### 中优先级
4. **数据验证增强**
   ```rust
   // 添加形状验证和数值范围检查
   impl NpyArray {
       pub fn validate_shape(&self, expected: &[usize]) -> Result<()> { ... }
       pub fn check_finite(&self) -> Result<()> { ... }
   }
   ```

5. **增量加载支持**
   ```rust
   // 支持从检查点恢复加载
   pub struct DataLoader {
       checkpoint: Option<usize>,
       batch_size: usize,
   }
   ```

6. **更多数据集格式**
   - WiAR
   - Widar3
   - 自定义 CSV/JSON 格式

#### 低优先级
7. **缓存层**
   ```rust
   // 添加磁盘缓存避免重复解析
   pub struct CachedDataset {
       cache_dir: PathBuf,
       underlying: Box<dyn Dataset>,
   }
   ```

8. **数据增强集成**
   ```rust
   // 在 DataPipeline 中添加增强步骤
   pub struct DataConfig {
       // ... existing fields
       pub augmentation: Option<AugmentationConfig>,
   }
   ```

### 6.4 测试覆盖分析
当前测试覆盖良好（238 行测试代码），包括：
- ✅ NPY 解析（1D/2D/3D，f32/f64）
- ✅ 子载波重采样（直通/上采样/下采样/DC 保持）
- ✅ Wi-Pose 关键点映射
- ✅ 训练/验证分割
- ✅ 滑动窗口
- ✅ 数据归一化
- ✅ 组合数据源

建议补充：
- MAT 解析测试（需要样本文件）
- 错误处理测试（损坏文件、不支持的格式）
- 大文件性能测试
- 并发加载测试
