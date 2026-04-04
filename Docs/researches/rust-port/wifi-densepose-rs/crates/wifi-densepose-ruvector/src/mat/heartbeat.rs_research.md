# heartbeat.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/mat/heartbeat.rs`
- **大小**: 3851 bytes
- **所属 crate**: `wifi-densepose-ruvector`
- **依赖 crate**: `ruvector-temporal-tensor`

---

## 1. 场景与职责

### 1.1 业务场景
该模块实现**灾难救援场景**中的心跳微多普勒频谱压缩存储功能，属于 WiFi-DensePose 项目 MAT (Mass Casualty Assessment Tool) 多AP分诊模块。系统通过分析 WiFi CSI 信号的相位变化，检测被困人员的心跳信号（胸部微小位移约 0.5mm）。

### 1.2 核心职责
- **频谱压缩存储**: 为每个频率 bin 独立维护压缩缓冲，实现细粒度内存管理
- **滚动频谱图**: 存储时频域表示的心跳微多普勒特征
- **频带功率提取**: 支持从特定频率范围提取平均功率，用于实时分诊

### 1.3 架构定位
```
MAT Pipeline:
  CSI Phase → Spectrogram → heartbeat.rs (压缩存储) → Heartbeat Detection → Triage
```

---

## 2. 功能点目的

### 2.1 CompressedHeartbeatSpectrogram 结构
| 字段 | 类型 | 用途 |
|------|------|------|
| `bin_buffers` | `Vec<TemporalTensorCompressor>` | 每个频率 bin 独立的压缩器 |
| `encoded` | `Vec<Vec<u8>>` | 每个 bin 的压缩数据存储 |
| `n_freq_bins` | `usize` | 频率 bin 数量（如 128） |
| `frame_count` | `u32` | 已推送列数（时间步） |

### 2.2 与 breathing.rs 的关键差异
| 特性 | breathing.rs | heartbeat.rs |
|------|--------------|--------------|
| 数据结构 | 单压缩器 | 每频率 bin 一个压缩器 |
| 输入维度 | 子载波 (空间) | 频率 bin (频域) |
| 特殊功能 | 基础压缩 | 频带功率提取 |
| 应用场景 | 呼吸波形 | 心跳微多普勒 |

### 2.3 分层量化策略
与 breathing.rs 相同的三层策略：
- **Hot tier**: 最近 ~10 帧，8-bit 精度
- **Warm tier**: 5-7-bit 精度
- **Cold tier**: 3-bit 精度

### 2.4 主要方法
- `new(n_freq_bins)`: 创建频谱图缓冲，为每个 bin 初始化压缩器
- `push_column(column)`: 推送单时间步的所有频率 bin 值
- `band_power(low_bin, high_bin)`: 提取指定频带的平均功率
- `frame_count()`: 获取已存储列数

---

## 3. 具体技术实现

### 3.1 关键流程

#### 列推送流程
```rust
pub fn push_column(&mut self, column: &[f32]) {
    let ts = self.frame_count;
    for (i, (&val, buf)) in column.iter().zip(self.bin_buffers.iter_mut()).enumerate() {
        buf.set_access(ts, ts);  // 同步访问时间戳
        buf.push_frame(&[val], ts, &mut self.encoded[i]);  // 单值压缩
    }
    self.frame_count += 1;
}
```

#### 频带功率计算
```rust
pub fn band_power(&self, low_bin: usize, high_bin: usize) -> f32 {
    let n = (high_bin.min(self.n_freq_bins - 1) + 1).saturating_sub(low_bin);
    if n == 0 { return 0.0; }
    
    (low_bin..=high_bin.min(self.n_freq_bins - 1))
        .map(|b| {
            let mut out = Vec::new();
            tt_segment::decode(&self.encoded[b], &mut out);
            // 取最近 100 帧的平方和
            out.iter().rev().take(100).map(|x| x * x).sum::<f32>()
        })
        .sum::<f32>() / n as f32
}
```

### 3.2 数据结构

#### 输入数据格式
- **column**: `&[f32]` - 单时间步的所有频率 bin 值
- **典型配置**: 128 bins × N frames

#### 输出数据格式
- **压缩存储**: `Vec<Vec<u8>>` - 每个 bin 独立压缩
- **频带功率**: `f32` - 指定范围的平均功率

### 3.3 算法细节

#### 功率计算优化
- 仅解码请求的 bin 范围，避免全量解码
- 取最近 100 帧（约 1 秒 @ 100Hz），平衡实时性与准确性
- 使用平方和表示信号能量

---

## 4. 关键代码路径与文件引用

### 4.1 本文件内关键路径
| 行号 | 代码 | 说明 |
|------|------|------|
| 15-21 | `CompressedHeartbeatSpectrogram` 定义 | 核心结构体 |
| 28-38 | `new()` 构造函数 | 初始化 N 个压缩器 |
| 43-50 | `push_column()` | 列数据推送 |
| 62-75 | `band_power()` | 频带功率提取 |

### 4.2 调用方 (上游)
| 文件 | 用途 |
|------|------|
| `wifi-densepose-mat/src/detection/heartbeat.rs` | MAT crate 的心跳检测器使用此频谱图 |
| `wifi-densepose-mat/src/integration/hardware_adapter.rs` | 硬件适配器存储 CSI 相位数据 |

### 4.3 被调用方 (下游)
| Crate | 模块 | 用途 |
|-------|------|------|
| ruvector-temporal-tensor | `TemporalTensorCompressor` | 核心压缩算法 |
| ruvector-temporal-tensor | `segment::decode` | 分段解码 |

### 4.4 模块导出
```rust
// mat/mod.rs 行 24
pub use heartbeat::CompressedHeartbeatSpectrogram;
```

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖
```toml
[dependencies]
ruvector-temporal-tensor = { workspace = true }
```

### 5.2 跨 crate 调用关系
```
wifi-densepose-mat
    └── detection/heartbeat.rs (CompressedHeartbeatSpectrogram)
            └── wifi-densepose-ruvector
                    └── mat/heartbeat.rs (本文件)
                            └── ruvector-temporal-tensor
                                    └── TemporalTensorCompressor
```

### 5.3 MAT crate 对比实现
MAT crate (`wifi-densepose-mat/src/detection/heartbeat.rs`) 提供了更完整的实现：
- 支持 `flush()` 显式刷新
- `band_power()` 支持自定义 `n_recent` 参数
- 更多辅助方法如 `n_freq_bins()`

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 描述 | 严重程度 |
|--------|------|----------|
| 硬编码帧数 | `band_power()` 中 100 帧为硬编码，不够灵活 | 中 |
| 全解码开销 | 每次功率计算需完整解码 bin 数据 | 中 |
| 空范围处理 | `n == 0` 时返回 0.0，可能掩盖配置错误 | 低 |
| 并发安全 | 结构体非 Send/Sync，多线程使用受限 | 低 |

### 6.2 边界条件
- **最小 bin 数**: 1
- **频率范围**: 0.8-3.3 Hz 对应 48-200 BPM
- **心跳检测**: 需要至少 10 秒数据以保证准确性

### 6.3 改进建议

1. **可配置历史帧数**
   ```rust
   // 当前实现
   out.iter().rev().take(100).map(|x| x * x).sum::<f32>()
   
   // 建议改为参数化
   pub fn band_power(&self, low_bin: usize, high_bin: usize, n_frames: usize) -> f32
   ```

2. **增量功率计算**
   - 维护滑动窗口功率缓存，避免重复解码
   - 使用环形缓冲区存储最近解码值

3. **频带预定义常量**
   ```rust
   impl CompressedHeartbeatSpectrogram {
       /// 典型心跳频带: 0.8-1.5 Hz (48-90 BPM)
       pub const HEARTBEAT_BAND: (usize, usize) = (10, 19); // 假设 128 bins @ 10Hz
       
       /// 快速心跳频带: 1.5-3.3 Hz (90-200 BPM)  
       pub const TACHYCARDIA_BAND: (usize, usize) = (19, 42);
   }
   ```

4. **与 MAT crate 对齐**
   - 添加 `flush()` 方法
   - 支持 `decode_single_frame` 单帧解码
   - 统一 API 签名

### 6.4 测试覆盖
- `heartbeat_spectrogram_frame_count`: 验证列计数
- `heartbeat_band_power_runs`: 验证功率计算不 panic 且非负

### 6.5 ADR-017 合规性
本模块实现 ADR-017 架构决策记录中的 Integration 7 (CompressedHeartbeatSpectrogram)，使用 ruvector-temporal-tensor 实现按频率 bin 分层的频谱压缩。

### 6.6 性能考量
- **时间复杂度**: `push_column` O(n_freq_bins), `band_power` O(n_bins × decode_cost)
- **空间复杂度**: O(n_freq_bins × compressed_size_per_bin)
- **建议**: 对于实时系统，考虑使用 SIMD 加速功率计算
