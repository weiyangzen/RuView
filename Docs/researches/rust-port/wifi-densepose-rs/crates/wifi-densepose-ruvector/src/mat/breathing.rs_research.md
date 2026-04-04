# breathing.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/mat/breathing.rs`
- **大小**: 3648 bytes
- **所属 crate**: `wifi-densepose-ruvector`
- **依赖 crate**: `ruvector-temporal-tensor`

---

## 1. 场景与职责

### 1.1 业务场景
该模块实现**灾难救援场景**中的呼吸信号压缩存储功能，属于 WiFi-DensePose 项目 MAT (Mass Casualty Assessment Tool) 多AP分诊模块的一部分。在地震、建筑倒塌等灾难现场，系统需要通过 WiFi CSI (Channel State Information) 信号检测被困人员的呼吸模式。

### 1.2 核心职责
- **流式压缩缓冲**: 存储每帧子载波幅度数组，采用分层量化策略减少内存占用
- **时间序列管理**: 管理 60 秒 × 100Hz 采样率的高频 CSI 数据流
- **内存优化**: 将原始 13.4MB 数据压缩至 3.4-6.7MB

### 1.3 架构定位
```
MAT Pipeline:
  CSI Receiver → Signal Processing → breathing.rs (压缩存储) → Detection → Triage
```

---

## 2. 功能点目的

### 2.1 CompressedBreathingBuffer 结构
| 字段 | 类型 | 用途 |
|------|------|------|
| `compressor` | `TemporalTensorCompressor` | 核心压缩引擎，来自 ruvector-temporal-tensor |
| `segments` | `Vec<Vec<u8>>` | 压缩后的数据段存储 |
| `frame_count` | `u32` | 已推送帧计数 |
| `n_subcarriers` | `usize` | 每帧子载波数量（通常56） |

### 2.2 分层量化策略 (Tiered Quantization)
| 层级 | 精度 | 适用数据 | 内存节省 |
|------|------|----------|----------|
| Hot (最近~10帧) | 8-bit | 实时分析数据 | 50% |
| Warm | 5-7-bit | 近期历史数据 | 62.5% |
| Cold | 3-bit | 长期历史数据 | 87.5% |

### 2.3 主要方法
- `new(n_subcarriers, zone_id)`: 创建缓冲，zone_id 作为 tensor ID 用于灾难区域标识
- `push_frame(amplitudes)`: 推送单帧幅度值，自动压缩
- `to_vec()`: 解码所有压缩帧为 f32 向量
- `frame_count()`: 获取已存储帧数

---

## 3. 具体技术实现

### 3.1 关键流程

#### 数据推送流程
```rust
pub fn push_frame(&mut self, amplitudes: &[f32]) {
    let ts = self.frame_count;
    self.compressor.set_access(ts, ts);  // 同步访问时间戳
    let mut seg = Vec::new();
    self.compressor.push_frame(amplitudes, ts, &mut seg);  // 压缩
    if !seg.is_empty() {
        self.segments.push(seg);  // 存储非空段
    }
    self.frame_count += 1;
}
```

#### 解码流程
```rust
pub fn to_vec(&self) -> Vec<f32> {
    let mut out = Vec::new();
    for seg in &self.segments {
        tt_segment::decode(seg, &mut out);  // 逐段解码
    }
    out
}
```

### 3.2 数据结构

#### 输入数据格式
- **amplitudes**: `&[f32]` - 单帧所有子载波的幅度值
- **典型配置**: 56 subcarriers × 6000 frames (60s @ 100Hz)

#### 输出数据格式
- **压缩存储**: `Vec<Vec<u8>>` - 变长压缩段
- **解码输出**: `Vec<f32>` - 扁平化 f32 数组

### 3.3 依赖接口

#### ruvector-temporal-tensor API
```rust
// 来自外部 crate
pub struct TemporalTensorCompressor;
pub struct TierPolicy;
pub mod segment {
    pub fn decode(input: &[u8], output: &mut Vec<f32>);
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本文件内关键路径
| 行号 | 代码 | 说明 |
|------|------|------|
| 19-25 | `CompressedBreathingBuffer` 定义 | 核心结构体 |
| 34-45 | `new()` 构造函数 | 初始化压缩器 |
| 52-61 | `push_frame()` | 数据推送与压缩 |
| 73-79 | `to_vec()` | 解码接口 |

### 4.2 调用方 (上游)
| 文件 | 用途 |
|------|------|
| `wifi-densepose-mat/src/detection/breathing.rs` | MAT crate 的呼吸检测器使用此缓冲 |
| `wifi-densepose-mat/src/integration/csi_receiver.rs` | CSI 接收器存储原始数据 |

### 4.3 被调用方 (下游)
| Crate | 模块 | 用途 |
|-------|------|------|
| ruvector-temporal-tensor | `TemporalTensorCompressor` | 核心压缩算法 |
| ruvector-temporal-tensor | `segment::decode` | 分段解码 |

### 4.4 模块导出
```rust
// mat/mod.rs 行 23
pub use breathing::CompressedBreathingBuffer;
```

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖
```toml
[dependencies]
ruvector-temporal-tensor = { workspace = true }
```

### 5.2 特性标志
- 无特定 feature flag，默认启用

### 5.3 跨 crate 调用关系
```
wifi-densepose-mat
    └── detection/breathing.rs (CompressedBreathingBuffer)
            └── wifi-densepose-ruvector
                    └── mat/breathing.rs (本文件)
                            └── ruvector-temporal-tensor
                                    └── TemporalTensorCompressor
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 描述 | 严重程度 |
|--------|------|----------|
| 压缩器刷新延迟 | `to_vec()` 输出长度可能小于 `frame_count * n_subcarriers`，因压缩器可能未刷新所有帧 | 中 |
| 空段处理 | 压缩器缓冲时可能产生空段，代码已处理但可能导致内存碎片 | 低 |
| 时间戳回绕 | `frame_count` 使用 u32，在极端长时间运行下可能回绕 | 低 |

### 6.2 边界条件
- **最小测量数**: 无硬性限制，但检测算法通常需要至少 3 个 TDoA 测量
- **矩阵规模**: NeumannSolver 要求矩阵对角线元素接近 1 以保证收敛
- **精度损失**: 分层量化引入的误差在 3-bit 层级可能达到 12.5%

### 6.3 改进建议

1. **显式刷新接口**
   ```rust
   // 建议添加
   pub fn flush(&mut self) {
       self.compressor.flush(&mut self.encoded);
   }
   ```

2. **单帧解码支持**
   ```rust
   // 如 MAT crate 中的实现
   pub fn get_frame(&self, frame_idx: usize) -> Option<Vec<f32>> {
       segment::decode_single_frame(&self.encoded, frame_idx)
   }
   ```

3. **内存预分配**
   - 根据预期帧数预分配 `segments` 容量，减少重新分配

4. **监控指标**
   - 添加压缩率统计接口，便于运行时监控
   ```rust
   pub fn compression_ratio(&self) -> f32 {
       let raw_size = self.frame_count as usize * self.n_subcarriers * 4;
       let compressed_size: usize = self.segments.iter().map(|s| s.len()).sum();
       compressed_size as f32 / raw_size as f32
   }
   ```

### 6.4 测试覆盖
- `breathing_buffer_frame_count`: 验证帧计数准确性
- `breathing_buffer_to_vec_runs`: 验证解码不 panic

### 6.5 ADR-017 合规性
本模块实现 ADR-017 架构决策记录中的 Integration 6 (CompressedBreathingBuffer)，使用 ruvector-temporal-tensor 实现分层时间压缩。
