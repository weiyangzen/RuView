# wifi-densepose-sensing-server/tests 目录深度研究报告

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/tests`  
> **研究对象**: 3个集成测试文件 + 被测模块实现  
> **执行器**: kimi (k2p5)  
> **时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`tests/` 目录包含 **集成测试（Integration Tests）**，测试目标为 `wifi-densepose-sensing-server` crate 的公共 API。这些测试位于 crate 外部，通过库接口验证功能正确性，模拟真实使用场景。

### 1.2 测试文件职责矩阵

| 测试文件 | 测试目标模块 | 核心职责 | 技术领域 |
|---------|------------|---------|---------|
| `multi_node_test.rs` | `main.rs` (UDP 协议层) | 多节点 CSI 帧隔离、UDP 协议格式验证 | 网络协议、嵌入式通信 |
| `rvf_container_test.rs` | `rvf_container.rs` | RVF 容器格式序列化/反序列化、完整性校验 | 二进制格式、模型打包 |
| `vital_signs_test.rs` | `vital_signs.rs` | 生命体征检测算法（呼吸/心率）正确性 | 信号处理、FFT 频谱分析 |

### 1.3 被测系统架构上下文

```
wifi-densepose-sensing-server/
├── src/
│   ├── main.rs              # Axum HTTP/WebSocket 服务器 + UDP CSI 接收
│   ├── lib.rs               # 库导出: vital_signs, rvf_container, rvf_pipeline
│   ├── vital_signs.rs       # 生命体征检测 (呼吸/心率 FFT 分析)
│   ├── rvf_container.rs     # RVF 二进制容器 (模型权重打包)
│   ├── rvf_pipeline.rs      # RVF 构建管道 + 渐进式加载
│   └── ...
└── tests/
    ├── multi_node_test.rs   # [本目录] ESP32 多节点协议测试
    ├── rvf_container_test.rs # [本目录] 容器格式测试
    └── vital_signs_test.rs  # [本目录] 生命体征算法测试
```

---

## 2. 功能点目的

### 2.1 multi_node_test.rs - 多节点 CSI 帧测试

**目的**: 验证 ADR-068 多节点状态隔离特性，确保每个 ESP32 节点的 CSI 数据独立处理，无交叉污染。

**关键功能点**:
1. **CSI 帧构造器** (`build_csi_frame`): 生成符合 ADR-018 协议的 ESP32 CSI 二进制帧
2. **生命体征包构造器** (`build_vitals_packet`): 生成边缘计算结果包 (magic 0xC511_0002)
3. **多节点 UDP 发送测试**: 模拟 1-255 个节点发送数据，验证服务器可处理大规模节点
4. **网格模拟**: 测试不同发送频率、离线索引场景的节点行为

**协议格式 (ADR-018)**:
```
[0..3]   magic: 0xC511_0001 (LE u32)
[4]      node_id (u8)
[5]      n_antennas (u8)
[6]      n_subcarriers (u8)
[7]      reserved
[8..9]   freq_mhz (u16 LE)
[10..13] sequence (u32 LE)
[14]     rssi (i8)
[15]     noise_floor (i8)
[16..19] reserved
[20..]   I/Q pairs (n_antennas * n_subcarriers * 2 bytes)
```

### 2.2 rvf_container_test.rs - RVF 容器测试

**目的**: 验证 RuVector Format (RVF) 二进制容器的正确性，这是 WiFi-DensePose 模型打包、分发和加载的核心格式。

**关键功能点**:
1. **容器构建/解析**: `RvfBuilder` 构建 → `RvfReader` 解析的完整闭环
2. **段类型覆盖**: Manifest (0x05)、Weights (0x01)、Metadata (0x07)、Witness (0x0A)、VitalConfig (0x0B)、Quant (0x06)
3. **数据完整性**: CRC32 校验、Magic 字节验证 (0x5256_4653)
4. **对齐要求**: 64 字节边界对齐
5. **大负载测试**: 100 万权重 (4MB) 的序列化性能
6. **文件 I/O**: 临时文件读写验证

**RVF 段头格式 (64 字节)**:
```
[0x00..0x04]   magic: 0x52564653 ("RVFS")
[0x04]         version: 1
[0x05]         seg_type: 段类型 discriminator
[0x06..0x08]   flags: u16
[0x08..0x10]   segment_id: u64
[0x10..0x18]   payload_length: u64
[0x18..0x20]   timestamp_ns: u64
[0x20]         checksum_algo: 0=CRC32
[0x21]         compression: 0=none
[0x28..0x38]   content_hash: [u8; 16] (CRC32 in first 4 bytes)
[0x38..0x3C]   uncompressed_len: u32
[0x3C..0x40]   alignment_pad: u32
```

### 2.3 vital_signs_test.rs - 生命体征检测测试

**目的**: 验证从 WiFi CSI 数据中提取呼吸率和心率的算法正确性，这是 WiFi 感知的核心应用之一。

**关键功能点**:
1. **呼吸检测**: 0.1-0.5 Hz 频带 (6-30 BPM) 的 FFT 峰值检测
2. **心率检测**: 0.667-2.0 Hz 频带 (40-120 BPM) 的相位方差分析
3. **置信度计算**: 基于峰值/均值比的置信度评分
4. **信号质量**: 变异系数 (CV) 评估信号稳定性
5. **带通滤波**: 窗函数 sinc FIR 滤波器设计
6. **性能基准**: 10000 帧处理吞吐量测试

**算法流程**:
```
CSI Frame (amplitude[], phase[])
    ↓
[呼吸特征] 平均幅度 → 30秒滚动缓冲区 → 带通滤波(0.1-0.5Hz) → FFT → 峰值检测 → BPM
[心率特征] 相位方差 → 15秒滚动缓冲区 → 带通滤波(0.667-2.0Hz) → FFT → 峰值检测 → BPM
    ↓
VitalSigns { breathing_rate_bpm, heart_rate_bpm, confidence, signal_quality }
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 VitalSigns (生命体征输出)
```rust
// src/vital_signs.rs:37-61
pub struct VitalSigns {
    pub breathing_rate_bpm: Option<f64>,    // 呼吸率 (次/分钟)
    pub heart_rate_bpm: Option<f64>,       // 心率 (次/分钟)
    pub breathing_confidence: f64,         // 呼吸检测置信度 [0,1]
    pub heartbeat_confidence: f64,         // 心率检测置信度 [0,1]
    pub signal_quality: f64,               // 整体信号质量 [0,1]
}
```

#### 3.1.2 VitalSignDetector (检测器状态)
```rust
// src/vital_signs.rs:67-85
pub struct VitalSignDetector {
    breathing_buffer: VecDeque<f64>,       // 呼吸信号历史 (30s @ 20Hz = 600 samples)
    heartbeat_buffer: VecDeque<f64>,       // 心率信号历史 (15s @ 20Hz = 300 samples)
    sample_rate: f64,                      // CSI 采样率 (典型 20Hz)
    breathing_capacity: usize,             // 呼吸缓冲区容量
    heartbeat_capacity: usize,             // 心率缓冲区容量
    frame_count: u64,                      // 处理帧计数
}
```

#### 3.1.3 RVF SegmentHeader (段头)
```rust
// src/rvf_container.rs:108-124
pub struct SegmentHeader {
    pub magic: u32,               // 0x5256_4653
    pub version: u8,              // 1
    pub seg_type: u8,             // 段类型
    pub flags: u16,
    pub segment_id: u64,          // 单调递增段 ID
    pub payload_length: u64,      // 有效载荷字节数
    pub timestamp_ns: u64,        // 创建时间戳
    pub checksum_algo: u8,        // 0=CRC32
    pub compression: u8,          // 0=无压缩
    pub content_hash: [u8; 16],   // CRC32 内容校验
    pub uncompressed_len: u32,
    pub alignment_pad: u32,       // 到 64 字节边界的填充
}
```

#### 3.1.4 VitalSignConfig (检测配置)
```rust
// src/rvf_container.rs:193-224
pub struct VitalSignConfig {
    pub breathing_low_hz: f64,      // 0.1 (6 BPM)
    pub breathing_high_hz: f64,     // 0.5 (30 BPM)
    pub heartrate_low_hz: f64,      // 0.8 (48 BPM)
    pub heartrate_high_hz: f64,     // 2.0 (120 BPM)
    pub min_subcarriers: u32,       // 最小子载波数 (52)
    pub window_size: u32,           // FFT 窗口大小 (512)
    pub confidence_threshold: f64,  // 置信度阈值 (0.6)
}
```

### 3.2 关键算法流程

#### 3.2.1 FFT 频谱分析 (radix-2 DIT)
```rust
// src/vital_signs.rs:449-500
fn fft_magnitude(signal: &[f64]) -> Vec<f64> {
    // 1. 零填充到 2 的幂次
    let fft_len = signal.len().next_power_of_two();
    
    // 2. 应用 Hann 窗减少频谱泄漏
    for i in 0..signal.len() {
        let w = 0.5 * (1.0 - (2.0 * PI * i as f64 / (n - 1.0)).cos());
        signal[i] *= w;
    }
    
    // 3. 位反转置换
    bit_reverse_permute(&mut real, &mut imag);
    
    // 4. Cooley-Tukey 蝶形运算
    for size in [2, 4, 8, ..., fft_len] {
        for each butterfly {
            // 复数乘法: (wr + j*wi) * (real[j] + j*imag[j])
        }
    }
    
    // 5. 计算幅度谱 (仅正频率 0..N/2+1)
}
```

#### 3.2.2 带通 FIR 滤波器 (窗函数 sinc)
```rust
// src/vital_signs.rs:370-441
pub fn bandpass_filter(data: &[f64], low_hz: f64, high_hz: f64, sample_rate: f64) -> Vec<f64> {
    // 1. 计算滤波器阶数: ~3 个最低频率周期
    let filter_order = ((3.0 / low_norm).ceil() as usize).clamp(5, 127);
    
    // 2. 构造带通核: LPF(high) - LPF(low) 差分
    for i in 0..filter_order {
        let n = i as f64 - half as f64;
        let lp_high = if n == 0 { 2.0 * high_norm } else { sin(2π*high_norm*n)/(π*n) };
        let lp_low = if n == 0 { 2.0 * low_norm } else { sin(2π*low_norm*n)/(π*n) };
        
        // 3. 应用 Hamming 窗
        let w = 0.54 - 0.46 * cos(2π*i/(order-1));
        coeffs[i] = (lp_high - lp_low) * w;
    }
    
    // 4. 归一化到中心频率单位增益
    
    // 5. 卷积应用滤波器
}
```

#### 3.2.3 抛物线插值峰值精确定位
```rust
// src/vital_signs.rs:276-290
let peak_freq = if peak_bin > min_bin && peak_bin < max_bin {
    let alpha = spectrum[peak_bin - 1];
    let beta = spectrum[peak_bin];
    let gamma = spectrum[peak_bin + 1];
    let denom = alpha - 2.0 * beta + gamma;
    if denom.abs() > f64::EPSILON {
        let p = 0.5 * (alpha - gamma) / denom;  // 抛物线顶点偏移
        (peak_bin as f64 + p) * freq_res        // 亚 bin 精度
    } else {
        peak_bin as f64 * freq_res
    }
};
```

### 3.3 协议与命令

#### 3.3.1 ESP32 CSI 帧协议 (UDP 端口 5005)

| 字段 | 偏移 | 大小 | 说明 |
|-----|-----|-----|-----|
| magic | 0 | 4 | 0xC511_0001 (LE) |
| node_id | 4 | 1 | 节点标识 (1-255) |
| n_antennas | 5 | 1 | 天线数量 |
| n_subcarriers | 6 | 1 | 子载波数量 |
| freq_mhz | 8 | 2 | 中心频率 (如 2437=Channel 6) |
| sequence | 10 | 4 | 帧序列号 |
| rssi | 14 | 1 | 信号强度 (dBm, 有符号) |
| noise_floor | 15 | 1 | 噪声基底 |
| I/Q data | 20 | N×2 | 复数采样值 |

#### 3.3.2 RVF 段类型常量

| 常量 | 值 | 用途 |
|-----|---|-----|
| SEG_VEC | 0x01 | 模型权重 (f32 LE) |
| SEG_INDEX | 0x02 | HNSW 索引 |
| SEG_OVERLAY | 0x03 | 图覆盖结构 |
| SEG_MANIFEST | 0x05 | 模型清单 (JSON) |
| SEG_QUANT | 0x06 | 量化参数 |
| SEG_META | 0x07 | 元数据 (JSON) |
| SEG_WITNESS | 0x0A | 训练证明 |
| SEG_PROFILE | 0x0B | 生命体征配置 |
| SEG_EMBED | 0x0C | 嵌入模型配置 |
| SEG_LORA | 0x0D | LoRA 适配权重 |

### 3.4 关键配置参数

```rust
// 生命体征频带 (vital_signs.rs:19-25)
const BREATHING_MIN_HZ: f64 = 0.1;   // 6 BPM
const BREATHING_MAX_HZ: f64 = 0.5;   // 30 BPM
const HEARTBEAT_MIN_HZ: f64 = 0.667; // 40 BPM
const HEARTBEAT_MAX_HZ: f64 = 2.0;   // 120 BPM

// 最小样本阈值 (vital_signs.rs:27-29)
const MIN_BREATHING_SAMPLES: usize = 40;  // ~2s @ 20Hz
const MIN_HEARTBEAT_SAMPLES: usize = 30;  // ~1.5s @ 20Hz

// 置信度阈值 (vital_signs.rs:31-32)
const CONFIDENCE_THRESHOLD: f64 = 2.0;  // 峰值/均值比

// RVF 对齐 (rvf_container.rs:21-24)
const SEGMENT_ALIGNMENT: usize = 64;
const SEGMENT_HEADER_SIZE: usize = 64;
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件 → 被测代码映射

```
tests/multi_node_test.rs
├── build_csi_frame() ───────────────→ main.rs:684-745 (parse_esp32_frame)
├── build_vitals_packet() ───────────→ main.rs:596-628 (parse_esp32_vitals)
└── test_multi_node_udp_send() ──────→ main.rs:5005 UDP socket

tests/rvf_container_test.rs
├── RvfBuilder::new() ───────────────→ rvf_container.rs:250-257
├── add_manifest() ──────────────────→ rvf_container.rs:260-270
├── add_weights() ───────────────────→ rvf_container.rs:274-280
├── add_metadata() ──────────────────→ rvf_container.rs:283-286
├── add_vital_config() ──────────────→ rvf_container.rs:289-292
├── add_witness() ───────────────────→ rvf_container.rs:341-348
├── build() ─────────────────────────→ rvf_container.rs:351-369
├── RvfReader::from_bytes() ─────────→ rvf_container.rs:440-504
├── manifest()/weights()/metadata() ─→ rvf_container.rs:522-562
└── write_to_file()/from_file() ─────→ rvf_container.rs:372-378, 507-511

tests/vital_signs_test.rs
├── VitalSignDetector::new() ────────→ vital_signs.rs:94-110
├── process_frame() ─────────────────→ vital_signs.rs:120-184
├── extract_breathing() ─────────────→ vital_signs.rs:188-196
├── extract_heartbeat() ─────────────→ vital_signs.rs:200-208
├── compute_fft_peak() ──────────────→ vital_signs.rs:212-306
├── bandpass_filter() ───────────────→ vital_signs.rs:370-441
└── run_benchmark() ─────────────────→ vital_signs.rs:535-600
```

### 4.2 核心算法实现位置

| 功能 | 文件 | 行号 | 函数/结构体 |
|-----|-----|-----|-----------|
| FFT 幅度谱 | vital_signs.rs | 449-500 | `fft_magnitude()` |
| 位反转置换 | vital_signs.rs | 502-525 | `bit_reverse_permute()` |
| 带通滤波器 | vital_signs.rs | 370-441 | `bandpass_filter()` |
| CRC32 计算 | rvf_container.rs | 45-87 | `crc32()`, `CRC32_TABLE` |
| 段头序列化 | rvf_container.rs | 148-165 | `SegmentHeader::to_bytes()` |
| 段头反序列化 | rvf_container.rs | 168-189 | `SegmentHeader::from_bytes()` |
| 渐进式加载 | rvf_pipeline.rs | 545-698 | `ProgressiveLoader` |
| HNSW 索引 | rvf_pipeline.rs | 25-141 | `HnswIndex` |

### 4.3 测试覆盖统计

| 测试文件 | 测试数量 | 主要覆盖场景 |
|---------|---------|------------|
| multi_node_test.rs | 9 | CSI 帧构造、UDP 发送、多节点规模 (1-255) |
| rvf_container_test.rs | 16 | 空容器、全段类型、大负载 (1M)、文件 I/O、CRC 校验、截断检测 |
| vital_signs_test.rs | 20 | 检测器创建、呼吸/心率检测、SNR 置信度、重置、性能基准 (10K 帧) |

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

```toml
# Cargo.toml [dependencies]
axum = { workspace = true }           # HTTP/WebSocket 服务器
tokio = { workspace = true }          # 异步运行时
serde = { workspace = true }          # 序列化
serde_json.workspace = true           # JSON 处理
tracing.workspace = true              # 日志
tracing-subscriber = { workspace = true }
chrono = { version = "0.4" }          # 时间戳
clap = { workspace = true }           # CLI 解析

# 内部 workspace 依赖
wifi-densepose-wifiscan = { path = "../wifi-densepose-wifiscan" }
wifi-densepose-signal = { path = "../wifi-densepose-signal" }

# Cargo.toml [dev-dependencies]
tempfile = "3.10"                     # 临时文件 (测试用)
```

### 5.2 系统交互

| 交互类型 | 接口 | 用途 |
|---------|-----|-----|
| UDP Socket | 127.0.0.1:5005 | ESP32 CSI 帧接收 (测试发送) |
| 文件系统 | tempfile::tempdir() | RVF 文件 I/O 测试 |
| 时间 | std::time::SystemTime | 段头时间戳、性能基准 |
| 网络 (测试) | UdpSocket::bind("0.0.0.0:0") | 测试 UDP 发送能力 |

### 5.3 被测模块内部依赖

```
vital_signs.rs
├── std::collections::VecDeque    # 滚动缓冲区
├── std::f64::consts::PI          # FFT 计算
└── serde                         # VitalSigns 序列化

rvf_container.rs
├── std::io::Write                # 文件写入
└── serde                         # JSON 段序列化

rvf_pipeline.rs
├── crate::rvf_container::*       # 基础 RVF 功能
└── std::path::Path               # 文件路径
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险点

#### 6.1.1 数值稳定性风险

**问题**: `vital_signs.rs` 中的 FFT 和滤波器使用 `f64` 计算，但在某些边界条件下可能出现数值问题。

```rust
// 风险: denom 接近零时的除法
let denom = alpha - 2.0 * beta + gamma;
if denom.abs() > f64::EPSILON {  // 阈值可能不够保守
    let p = 0.5 * (alpha - gamma) / denom;
}
```

**建议**: 增加更严格的数值检查，或考虑使用 `f64::MIN_POSITIVE` 作为阈值。

#### 6.1.2 缓冲区溢出风险

**问题**: CSI 帧解析依赖 `buf.len() >= expected_len` 检查，但测试中的构造器不验证输入参数。

```rust
// multi_node_test.rs:28
let n_pairs = n_sub as usize;
let mut buf = vec![0u8; 20 + n_pairs * 2];  // n_sub=255 时分配 530 字节，安全
// 但如果 n_sub 来自外部输入，可能溢出
```

**建议**: 在 `build_csi_frame` 中添加 `n_sub` 上限检查 (如 128)。

#### 6.1.3 测试非确定性

**问题**: `test_multi_node_udp_send` 和 `test_mesh_simulation_pattern` 发送 UDP 包到可能不存在的服务器，测试通过仅表示无 panic，不验证实际处理结果。

```rust
// 仅验证无 panic，不验证服务器行为
let _ = sock.send_to(&frame, "127.0.0.1:5005");
```

**建议**: 添加可选的服务器响应验证，或使用 mock UDP socket。

### 6.2 边界条件

| 边界 | 当前处理 | 潜在问题 |
|-----|---------|---------|
| 空幅度帧 | 返回 `VitalSigns::default()` | 正确 |
| 单个子载波 | 相位方差回退到幅度残差 | 心率检测精度下降 |
| 0 样本缓冲区 | `extract_*` 返回 `(None, 0.0)` | 正确 |
| 最大节点 ID (255) | 测试覆盖 | HashMap 键空间充足 |
| 1M 权重负载 | 测试覆盖，约 4MB | 内存使用需监控 |
| 截断 RVF 数据 | CRC/长度校验拒绝 | 正确 |
| 损坏 Magic 字节 | 返回错误 | 正确 |

### 6.3 改进建议

#### 6.3.1 测试增强

1. **添加模糊测试 (Fuzzing)**:
```rust
// 建议添加: 随机 CSI 帧数据不导致 panic
#[test]
fn test_csi_frame_fuzz() {
    use rand::Rng;
    let mut rng = rand::thread_rng();
    for _ in 0..1000 {
        let len = rng.gen_range(20..1000);
        let garbage: Vec<u8> = (0..len).map(|_| rng.gen()).collect();
        // 不应 panic
        let _ = parse_esp32_frame(&garbage);
    }
}
```

2. **添加并发测试**:
```rust
// 验证多线程环境下 VitalSignDetector 独立性
#[test]
fn test_concurrent_detectors() {
    use std::thread;
    let handles: Vec<_> = (0..10)
        .map(|_| thread::spawn(|| run_benchmark(100)))
        .collect();
    for h in handles { h.join().unwrap(); }
}
```

3. **添加精度回归测试**:
```rust
// 固定种子随机数据，确保检测结果可复现
#[test]
fn test_breathing_precision_regression() {
    // 使用固定种子生成信号，验证 BPM 在预期范围内
}
```

#### 6.3.2 性能优化

1. **FFT 优化**: 当前实现是 O(n log n) 的 radix-2，但对于固定 600 样本可考虑预计算 twiddle 因子。

2. **缓冲区预分配**: `VitalSignDetector::new()` 已使用 `VecDeque::with_capacity`，但可考虑使用 `arraydeque` 避免堆分配。

3. **SIMD 优化**: 带通滤波器的卷积可使用 `std::simd` 或 `packed_simd` 加速。

#### 6.3.3 可观测性增强

1. **添加指标导出**:
```rust
// 建议: 检测器内部统计
pub struct DetectorMetrics {
    pub frames_processed: u64,
    pub fft_computations: u64,
    pub peak_detections: u64,
    pub avg_processing_time_us: u64,
}
```

2. **日志增强**: 当前使用 `eprintln!` 输出基准结果，建议改用 `tracing`。

### 6.4 技术债务

| 位置 | 问题 | 优先级 |
|-----|-----|-------|
| vital_signs.rs:150-162 | 相位缺失时的幅度残差回退逻辑复杂 | 中 |
| rvf_container.rs:47-67 | CRC32 表在编译时计算，可考虑 `lazy_static` | 低 |
| rvf_pipeline.rs:464-465 | `SEG_CRYPTO` 段为空占位 | 高 (安全相关) |
| multi_node_test.rs | 无服务器响应验证 | 中 |

---

## 7. 附录

### 7.1 测试执行命令

```bash
# 运行所有测试
cd rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server
cargo test

# 运行特定测试文件
cargo test --test multi_node_test
cargo test --test rvf_container_test
cargo test --test vital_signs_test

# 运行基准测试 (带输出)
cargo test test_benchmark_throughput -- --nocapture

# 运行大负载测试 (release 模式)
cargo test --release test_rvf_large_payload
```

### 7.2 相关 ADR 文档

| ADR | 描述 | 相关测试 |
|-----|-----|---------|
| ADR-018 | ESP32 CSI 二进制帧格式 | multi_node_test.rs |
| ADR-021 | 生命体征检测管道 | vital_signs_test.rs |
| ADR-023 | RVF 模型容器格式 | rvf_container_test.rs |
| ADR-024 | 对比学习嵌入 | rvf_pipeline.rs (SEG_EMBED) |
| ADR-068 | 多节点状态隔离 | multi_node_test.rs |

### 7.3 文件引用索引

```
/home/sansha/Github/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/
├── tests/
│   ├── multi_node_test.rs      # 233 行, 9 个测试
│   ├── rvf_container_test.rs   # 556 行, 16 个测试
│   └── vital_signs_test.rs     # 645 行, 20 个测试
├── src/
│   ├── lib.rs                  # 库导出定义
│   ├── main.rs                 # 服务器主程序 (1000+ 行)
│   ├── vital_signs.rs          # 生命体征检测 (774 行)
│   ├── rvf_container.rs        # RVF 容器 (1000+ 行)
│   └── rvf_pipeline.rs         # RVF 管道 (1000+ 行)
└── Cargo.toml                  # 包配置
```

---

*文档结束*
