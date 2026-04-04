# MAT Module Research Document

## 研究对象

**目标目录**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/mat`

**研究范围**: 
- `mod.rs` - 模块入口与公共接口导出
- `triangulation.rs` - TDoA三角定位实现
- `breathing.rs` - 呼吸信号压缩缓冲区
- `heartbeat.rs` - 心跳频谱压缩存储

---

## 1. 场景与职责

### 1.1 业务场景

MAT (Multi-AP Triage) 模块是 WiFi-DensePose 系统的灾难检测组件，用于在地震、建筑倒塌等灾难场景中通过 WiFi CSI (Channel State Information) 信号检测和定位幸存者。

**核心应用场景**:
- **地震搜救**: 检测被困在瓦砾下的幸存者生命体征
- **建筑倒塌**: 多AP (Access Point) 部署下的幸存者定位
- **雪崩救援**: 通过WiFi信号检测被埋人员
- **矿难救援**: 地下空间的生命迹象检测

### 1.2 模块职责

MAT模块在ADR-017架构规范下，提供三个核心集成点：

| 集成点 | 职责 | 对应文件 |
|--------|------|----------|
| **TDoA三角定位** | 基于到达时间差的多AP幸存者定位 | `triangulation.rs` |
| **呼吸信号压缩** | 分层压缩存储呼吸波形数据 | `breathing.rs` |
| **心跳频谱压缩** | 分层压缩存储心跳微多普勒频谱 | `heartbeat.rs` |

### 1.3 架构定位

```
┌─────────────────────────────────────────────────────────────┐
│              wifi-densepose-ruvector crate                   │
│                      (ADR-017集成层)                         │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │   signal    │  │       mat       │  │   viewpoint     │  │
│  │  (信号处理)  │  │   (灾难检测)     │  │   (视角融合)     │  │
│  └─────────────┘  └─────────────────┘  └─────────────────┘  │
│         │                   │                      │         │
│         ▼                   ▼                      ▼         │
│  ruvector-mincut    ruvector-solver         ruvector-*       │
│  ruvector-attn-*    ruvector-temporal-tensor                 │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
              ┌───────────────────────────────┐
              │    wifi-densepose-mat crate    │
              │      (MAT业务逻辑层)            │
              └───────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 TDoA三角定位 (`solve_triangulation`)

**目的**: 通过多个WiFi接入点(AP)的TDoA测量值，计算幸存者的二维位置坐标。

**数学原理**:
- 利用双曲线定位原理：TDoA测量值定义了以两个AP为焦点的双曲线
- 线性化TDoA双曲线方程，构建最小二乘系统
- 使用Tikhonov正则化 (λ=0.01) 解决病态问题

**精度目标**: 在≥3个TDoA测量值条件下，实现亚5米定位精度。

### 2.2 呼吸信号压缩 (`CompressedBreathingBuffer`)

**目的**: 在资源受限的救援设备上，高效存储长时间的呼吸波形数据。

**压缩策略**:
- **Hot tier** (最近~10帧): 8-bit精度，保证最新数据的准确性
- **Warm tier**: 5-7-bit精度，平衡存储与精度
- **Cold tier**: 3-bit精度，历史数据的最大化压缩

**内存优化效果**:
- 原始数据 (56子载波 × 60秒 × 100Hz × f32): **13.4 MB**
- 压缩后: **3.4-6.7 MB** (节省50-75%内存)

### 2.3 心跳频谱压缩 (`CompressedHeartbeatSpectrogram`)

**目的**: 存储心跳检测所需的微多普勒频谱，支持按频段提取能量进行实时分析。

**设计特点**:
- 每个频率bin独立使用`TemporalTensorCompressor`
- 支持`band_power()`方法提取指定频段的平均能量
- 适用于心跳频率范围 (0.8-1.5 Hz, 约48-90 BPM)

---

## 3. 具体技术实现

### 3.1 TDoA三角定位实现

#### 3.1.1 核心算法流程

```rust
pub fn solve_triangulation(
    tdoa_measurements: &[(usize, usize, f32)],  // (AP_i, AP_j, TDoA秒)
    ap_positions: &[(f32, f32)],                // AP坐标列表
) -> Option<(f32, f32)>
```

**算法步骤**:

1. **输入验证**: 至少需要3个TDoA测量值
   ```rust
   if tdoa_measurements.len() < 3 { return None; }
   ```

2. **线性化方程构建**:
   - 以AP[0]为参考点 (x_ref, y_ref)
   - 对每个TDoA测量 (i, j, tdoa):
     ```
     A_row = [xi - xj, yi - yj]
     b = C*tdoa/2 + (xi²-xj²+yi²-yj²)/2 - x_ref*(xi-xj) - y_ref*(yi-yj)
     ```

3. **正规方程组装** (A^T A 和 A^T b):
   ```rust
   let a00 = lambda + col0.iter().map(|v| v * v).sum::<f32>();
   let a01 = col0.iter().zip(&col1).map(|(a, b)| a * b).sum();
   let a11 = lambda + col1.iter().map(|v| v * v).sum::<f32>();
   ```

4. **Neumann级数求解**:
   - 使用`NeumannSolver`，容差1e-5，最大500次迭代
   - 将2×2系统转换为CSR稀疏矩阵格式

#### 3.1.2 关键数据结构

```rust
// 来自 ruvector_solver::types
pub struct CsrMatrix<T> {
    rows: usize,
    cols: usize,
    row_ptr: Vec<usize>,
    col_idx: Vec<usize>,
    values: Vec<T>,
}

// Neumann求解器配置
NeumannSolver::new(tolerance: f32, max_iterations: usize)
```

#### 3.1.3 测试验证

- **小规模布局测试**: 1米网格上的4个AP，验证5米内精度
- **测量不足测试**: 少于3个测量值时返回None

### 3.2 呼吸信号压缩实现

#### 3.2.1 核心结构

```rust
pub struct CompressedBreathingBuffer {
    compressor: TemporalTensorCompressor,  // ruvector-temporal-tensor
    segments: Vec<Vec<u8>>,                // 压缩后的数据段
    frame_count: u32,                      // 帧计数
    n_subcarriers: usize,                  // 每帧子载波数(通常56)
}
```

#### 3.2.2 关键流程

**初始化**:
```rust
pub fn new(n_subcarriers: usize, zone_id: u32) -> Self {
    Self {
        compressor: TemporalTensorCompressor::new(
            TierPolicy::default(),      // 默认分层策略
            n_subcarriers as u32,       // 特征维度
            zone_id,                    // 张量ID(用于追踪)
        ),
        segments: Vec::new(),
        frame_count: 0,
        n_subcarriers,
    }
}
```

**帧推送**:
```rust
pub fn push_frame(&mut self, amplitudes: &[f32]) {
    let ts = self.frame_count;
    self.compressor.set_access(ts, ts);  // 同步访问时间戳
    let mut seg = Vec::new();
    self.compressor.push_frame(amplitudes, ts, &mut seg);
    if !seg.is_empty() {
        self.segments.push(seg);
    }
    self.frame_count += 1;
}
```

**解码**:
```rust
pub fn to_vec(&self) -> Vec<f32> {
    let mut out = Vec::new();
    for seg in &self.segments {
        tt_segment::decode(seg, &mut out);
    }
    out
}
```

#### 3.2.3 分层策略

`TierPolicy`定义了基于数据"年龄"的压缩策略:
- 年龄 = now_ts - last_access_ts + 1
- 热数据(age小): 高bit精度
- 冷数据(age大): 低bit精度

### 3.3 心跳频谱压缩实现

#### 3.3.1 核心结构

```rust
pub struct CompressedHeartbeatSpectrogram {
    bin_buffers: Vec<TemporalTensorCompressor>,  // 每频率bin一个压缩器
    encoded: Vec<Vec<u8>>,                       // 每bin的编码数据
    n_freq_bins: usize,                          // 频率bin数量(如128)
    frame_count: u32,
}
```

#### 3.3.2 关键流程

**初始化**:
```rust
pub fn new(n_freq_bins: usize) -> Self {
    let bin_buffers = (0..n_freq_bins)
        .map(|i| TemporalTensorCompressor::new(
            TierPolicy::default(), 
            1,              // 每bin只有1个值
            i as u32        // bin索引作为张量ID
        ))
        .collect();
    Self {
        bin_buffers,
        encoded: vec![Vec::new(); n_freq_bins],
        n_freq_bins,
        frame_count: 0,
    }
}
```

**列推送** (频谱的一列 = 一个时间点所有频率bin的值):
```rust
pub fn push_column(&mut self, column: &[f32]) {
    let ts = self.frame_count;
    for (i, (&val, buf)) in column.iter()
        .zip(self.bin_buffers.iter_mut()).enumerate() {
        buf.set_access(ts, ts);
        buf.push_frame(&[val], ts, &mut self.encoded[i]);
    }
    self.frame_count += 1;
}
```

**频段能量提取**:
```rust
pub fn band_power(&self, low_bin: usize, high_bin: usize) -> f32 {
    let n = (high_bin.min(self.n_freq_bins - 1) + 1)
        .saturating_sub(low_bin);
    if n == 0 { return 0.0; }
    
    (low_bin..=high_bin.min(self.n_freq_bins - 1))
        .map(|b| {
            let mut out = Vec::new();
            tt_segment::decode(&self.encoded[b], &mut out);
            out.iter().rev().take(100)  // 最近100帧
                .map(|x| x * x).sum::<f32>()
        })
        .sum::<f32>() / n as f32
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/mat/
├── mod.rs              # 模块入口，导出公共接口
├── triangulation.rs    # TDoA定位 (138行)
├── breathing.rs        # 呼吸压缩 (112行)
└── heartbeat.rs        # 心跳压缩 (109行)
```

### 4.2 关键代码路径

#### 4.2.1 三角定位路径

```
solve_triangulation() [triangulation.rs:28]
    ├── 输入验证 (≥3测量值)
    ├── 构建正规方程 (A^T A, A^T b)
    │   └── 线性化TDoA双曲线方程
    ├── CsrMatrix::from_coo() [ruvector_solver::types]
    └── NeumannSolver::solve() [ruvector_solver::neumann]
        └── 返回 (x, y) 或 None
```

#### 4.2.2 呼吸压缩路径

```
CompressedBreathingBuffer::new() [breathing.rs:34]
    └── TemporalTensorCompressor::new() [ruvector-temporal-tensor]

push_frame() [breathing.rs:52]
    ├── set_access() 同步时间戳
    └── push_frame() 压缩数据
        └── 数据存入 segments

to_vec() [breathing.rs:73]
    └── tt_segment::decode() 解码所有段
```

#### 4.2.3 心跳压缩路径

```
CompressedHeartbeatSpectrogram::new() [heartbeat.rs:28]
    └── 为每个bin创建独立TemporalTensorCompressor

push_column() [heartbeat.rs:43]
    └── 遍历所有bin，分别压缩

band_power() [heartbeat.rs:62]
    └── 解码指定范围bin，计算均方能量
```

### 4.3 测试覆盖

| 测试文件 | 测试项 | 目的 |
|----------|--------|------|
| `triangulation.rs:89-130` | `triangulation_small_scale_layout` | 验证1米网格4AP定位精度 |
| `triangulation.rs:132-137` | `triangulation_too_few_measurements` | 验证少于3测量值返回None |
| `breathing.rs:86-97` | `breathing_buffer_frame_count` | 验证帧计数正确性 |
| `breathing.rs:99-111` | `breathing_buffer_to_vec_runs` | 验证解码不panic |
| `heartbeat.rs:82-93` | `heartbeat_spectrogram_frame_count` | 验证列计数正确性 |
| `heartbeat.rs:95-108` | `heartbeat_band_power_runs` | 验证频段能量计算 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖crate | 用途 | 版本来源 |
|-----------|------|----------|
| `ruvector_solver` | NeumannSolver稀疏求解器、CsrMatrix | workspace |
| `ruvector_temporal_tensor` | TemporalTensorCompressor分层压缩 | workspace |

### 5.2 调用方分析

#### 5.2.1 直接调用方

**`wifi-densepose-mat` crate**:
- `src/detection/breathing.rs` - 使用`CompressedBreathingBuffer`进行呼吸检测
- `src/detection/heartbeat.rs` - 使用`CompressedHeartbeatSpectrogram`进行心跳检测
- `src/localization/triangulation.rs` - 使用`solve_tdoa_triangulation` (类似实现)

**`wifi-densepose-train` crate**:
- `src/dataset.rs` - 使用`ruvector_temporal_tensor`进行数据集压缩
- `src/subcarrier.rs` - 使用`ruvector_solver`进行子载波分析

#### 5.2.2 间接调用方

**`wifi-densepose-cli` crate**:
- 通过`wifi-densepose-mat`间接使用MAT功能

**`wifi-densepose-wasm` crate**:
- 将MAT模块导出为WASM接口

### 5.3 依赖关系图

```
┌─────────────────────────────────────────────────────────────┐
│                    wifi-densepose-mat                        │
│  ┌──────────────┐  ┌──────────────────┐  ┌───────────────┐  │
│  │   Breathing  │  │     Heartbeat    │  │ Localization │  │
│  │   Detector   │  │     Detector     │  │Triangulation │  │
│  └──────┬───────┘  └────────┬─────────┘  └───────┬───────┘  │
│         │                   │                    │          │
│         └───────────────────┼────────────────────┘          │
│                             │                               │
│                             ▼                               │
│              wifi-densepose-ruvector::mat                   │
└─────────────────────────────────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
┌───────────────┐   ┌─────────────────┐   ┌─────────────┐
│ ruvector_solver│   │ruvector_temporal│   │ ruvector_*  │
│               │   │   -tensor       │   │  (其他)     │
└───────────────┘   └─────────────────┘   └─────────────┘
```

### 5.4 与`wifi-densepose-mat`的对比

`wifi-densepose-mat` crate中有类似的实现：

| 功能 | ruvector集成层 | MAT业务层 |
|------|---------------|-----------|
| TDoA定位 | `solve_triangulation` (简化版) | `solve_tdoa_triangulation` (带Cramer回退) |
| 呼吸压缩 | `CompressedBreathingBuffer` (基础版) | `CompressedBreathingBuffer` (带flush/get_frame) |
| 心跳压缩 | `CompressedHeartbeatSpectrogram` | `CompressedHeartbeatSpectrogram` (带n_recent参数) |

**设计意图**: `wifi-densepose-ruvector`提供纯净的ruvector集成，而`wifi-densepose-mat`在此基础上添加业务逻辑(如错误处理、额外功能方法)。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 三角定位风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **Neumann级数不收敛** | 当矩阵对角线元素远离1时，Neumann级数可能发散 | 定位失败返回None |
| **数值稳定性** | f32精度在大型坐标(如100米级)下可能不足 | 定位精度下降 |
| **最小测量数限制** | 严格需要≥3个TDoA测量 | 在AP数量不足时无法工作 |

**缓解措施**:
- 测试用例使用1米网格保持矩阵元素接近1
- `wifi-densepose-mat`中已实现Cramer法则回退

#### 6.1.2 压缩缓冲区风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **数据丢失** | `to_vec()`返回的数据量可能小于`frame_count * n_subcarriers` | 分析时数据不完整 |
| **时间戳回绕** | u32时间戳在长时间运行后可能回绕 | 分层策略异常 |
| **除零风险** | `set_access`调用防止了`wrapping_div`的除零 | 已缓解 |

### 6.2 边界条件

#### 6.2.1 三角定位边界

```rust
// 最小测量数边界
assert!(tdoa_measurements.len() >= 3);

// AP索引越界处理
// 代码中使用ap_positions.get(i).copied()安全访问

// 正则化参数
const LAMBDA: f32 = 0.01;  // 固定值，不可配置
```

#### 6.2.2 压缩缓冲区边界

```rust
// 子载波数边界
n_subcarriers: usize  // 通常56，但无硬性限制

// 频率bin边界
// band_power中处理: high_bin.min(self.n_freq_bins - 1)

// 解码长度边界
// 最近100帧限制: out.iter().rev().take(100)
```

### 6.3 改进建议

#### 6.3.1 功能增强

1. **可配置的正则化参数**
   ```rust
   // 当前: 固定lambda = 0.01
   // 建议: 作为参数传入或配置
   pub fn solve_triangulation_with_lambda(
       tdoa_measurements: &[(usize, usize, f32)],
       ap_positions: &[(f32, f32)],
       lambda: f32,  // 新增
   ) -> Option<(f32, f32)>
   ```

2. **Cramer法则回退**
   ```rust
   // 当前: ruvector层仅使用NeumannSolver
   // 建议: 添加2×2系统的Cramer法则回退(如MAT层实现)
   if NeumannSolver fails {
       // Cramer's rule for 2x2
       let det = a00*a11 - a01*a10;
       if det.abs() > 1e-10 { /* solve */ }
   }
   ```

3. **压缩统计信息**
   ```rust
   // 建议添加
   impl CompressedBreathingBuffer {
       pub fn compression_ratio(&self) -> f32 {
           let raw_size = self.frame_count as usize * self.n_subcarriers * 4;
           let compressed_size: usize = self.segments.iter().map(|s| s.len()).sum();
           raw_size as f32 / compressed_size as f32
       }
   }
   ```

#### 6.3.2 性能优化

1. **预分配缓冲区**
   ```rust
   // 当前: segments和encoded动态增长
   // 建议: 根据预期帧数预分配
   pub fn with_capacity(n_subcarriers: usize, zone_id: u32, expected_frames: usize) -> Self
   ```

2. **并行解码**
   ```rust
   // 心跳频谱的band_power可并行化
   pub fn band_power_parallel(&self, low_bin: usize, high_bin: usize) -> f32 {
       // 使用rayon等并行迭代
   }
   ```

#### 6.3.3 测试增强

1. **大规模定位测试**
   ```rust
   // 当前测试仅覆盖1米网格
   // 需要: 10米、100米级真实场景测试
   ```

2. **压缩精度测试**
   ```rust
   // 当前仅测试"不panic"
   // 需要: 量化误差度量、信噪比测试
   ```

3. **边界测试**
   ```rust
   // 空缓冲区、单帧、最大帧数等边界
   ```

### 6.4 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| **文档完整性** | ★★★★★ | 详细rustdoc，含数学公式和内存计算 |
| **代码简洁性** | ★★★★★ | 平均100行/文件，职责单一 |
| **测试覆盖** | ★★★☆☆ | 基础功能测试，缺少精度/性能测试 |
| **错误处理** | ★★★☆☆ | 使用Option返回，但缺少详细错误信息 |
| **可配置性** | ★★☆☆☆ | 硬编码参数较多(如lambda=0.01) |

---

## 7. 总结

MAT模块(`wifi-densepose-ruvector/src/mat`)是ADR-017架构下的关键集成层，提供了：

1. **TDoA三角定位**: 基于Neumann级数求解器的幸存者定位，代码简洁但需注意数值稳定性
2. **呼吸信号压缩**: 分层量化策略实现50-75%内存节省，适合长时间监测
3. **心跳频谱压缩**: 每bin独立压缩设计，支持灵活的频段能量分析

模块设计遵循"单一职责"原则，通过ruvector生态提供高性能底层能力，同时保持接口简洁。主要改进空间在于增强可配置性、添加回退机制、以及完善测试覆盖。

---

**研究完成时间**: 2026-04-05  
**研究执行器**: kimi (k2p5)  
**研究范围**: 代码、测试、配置、依赖关系
