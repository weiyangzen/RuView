# WiFi-DensePose Sensing Server 代码研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 整体定位

`wifi-densepose-sensing-server` 是 WiFi-DensePose 项目的核心服务端组件，负责：

1. **CSI 数据采集与处理**: 接收 ESP32 设备通过 UDP 发送的 CSI (Channel State Information) 帧，或从 Windows WiFi 接口采集 RSSI 数据
2. **实时人体感知**: 基于 WiFi 信号变化检测人体存在、运动状态、姿态关键点
3. **生命体征监测**: 从 CSI 数据中提取呼吸率和心率
4. **模型推理服务**: 加载训练好的 RVF 模型进行姿态估计
5. **Web 服务**: 提供 HTTP API 和 WebSocket 实时数据流
6. **数据记录与训练**: 支持 CSI 数据录制和在线模型训练

### 1.2 架构角色

```
┌─────────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose System                        │
├─────────────────────────────────────────────────────────────────┤
│  ESP32 Firmware          │  WiFi CSI Frames (UDP port 5005)     │
│  (firmware/)             │                                      │
├──────────────────────────┼──────────────────────────────────────┤
│  Windows WiFi Stack      │  netsh wlan show interfaces          │
│                          │  netsh wlan show networks mode=bssid │
├──────────────────────────┼──────────────────────────────────────┤
│  SENSING SERVER          │  Core Processing Pipeline            │
│  (this crate)            │  - Frame parsing & validation        │
│                          │  - Feature extraction                │
│                          │  - Vital sign detection              │
│                          │  - Pose estimation                   │
│                          │  - Multi-node fusion                 │
├──────────────────────────┼──────────────────────────────────────┤
│  Signal Processing Lib   │  wifi-densepose-signal crate         │
│  (PoseTracker, etc)      │  - Kalman filtering                  │
│                          │  - Multistatic fusion                │
│                          │  - Field model (SVD-based counting)  │
├──────────────────────────┼──────────────────────────────────────┤
│  WiFi Scan Lib           │  wifi-densepose-wifiscan crate       │
│                          │  - Multi-BSSID pipeline              │
├──────────────────────────┼──────────────────────────────────────┤
│  Web UI                  │  HTTP + WebSocket (port 8080/8765)   │
│  (ui/)                   │  Static file serving                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 运行模式

服务器支持多种数据源模式（通过 `--source` 参数或自动探测）：

| 模式 | 数据源 | 用途 |
|------|--------|------|
| `esp32` | UDP port 5005 接收 CSI 帧 | 生产环境，实际部署 |
| `wifi` | Windows netsh WiFi 扫描 | Windows 开发测试 |
| `simulate` | 内部生成模拟 CSI 数据 | 算法验证、UI 测试 |
| `auto` | 自动探测可用数据源 | 默认模式 |

---

## 2. 功能点目的

### 2.1 核心功能模块

| 模块 | 文件 | 功能目的 |
|------|------|----------|
| **主服务** | `main.rs` | Axum HTTP/WebSocket 服务器、UDP 监听、主事件循环 |
| **生命体征** | `vital_signs.rs` | 呼吸率/心率检测，基于 FFT 的频谱分析 |
| **RVF 容器** | `rvf_container.rs` | 模型权重打包/解包格式（RuVector Format）|
| **RVF 管道** | `rvf_pipeline.rs` | HNSW 索引、Overlay 图、渐进式加载 |
| **图 Transformer** | `graph_transformer.rs` | CSI 到姿态的图神经网络模型 |
| **训练器** | `trainer.rs` | 6 项损失函数的模型训练循环 |
| **训练 API** | `training_api.rs` | REST API 暴露训练功能 |
| **数据集** | `dataset.rs` | MM-Fi / Wi-Pose 数据集加载器 |
| **SONA** | `sona.rs` | LoRA + EWC++ 在线适应算法 |
| **嵌入** | `embedding.rs` | 对比学习嵌入模型（SimCLR 风格）|
| **稀疏推理** | `sparse_inference.rs` | INT8 量化、稀疏神经元推理 |
| **模型管理** | `model_manager.rs` | RVF 模型加载/卸载 REST API |
| **记录** | `recording.rs` | CSI 数据录制到 JSONL |
| **自适应分类器** | `adaptive_classifier.rs` | 环境特定的活动分类器训练 |
| **追踪桥** | `tracker_bridge.rs` | 与 signal crate 的 PoseTracker 集成 |
| **场桥** | `field_bridge.rs` | SVD 场模型用于人数统计 |
| **多静态桥** | `multistatic_bridge.rs` | 多节点 CSI 融合 |

### 2.2 关键数据结构

#### 2.2.1 CSI 帧结构 (`Esp32Frame`)

```rust
// main.rs:169-182
struct Esp32Frame {
    magic: u32,              // 0xC511_0001 标识符
    node_id: u8,             // ESP32 节点 ID
    n_antennas: u8,          // 天线数量
    n_subcarriers: u8,       // 子载波数量
    freq_mhz: u16,           // 频率 (MHz)
    sequence: u32,           // 帧序列号
    rssi: i8,                // 信号强度
    noise_floor: i8,         // 噪声基底
    amplitudes: Vec<f64>,    // 幅度值
    phases: Vec<f64>,        // 相位值
}
```

#### 2.2.2 感知更新消息 (`SensingUpdate`)

```rust
// main.rs:185-235
struct SensingUpdate {
    msg_type: String,              // "sensing_update"
    timestamp: f64,
    source: String,                // 数据源标识
    tick: u64,
    nodes: Vec<NodeInfo>,          // 各节点信息
    features: FeatureInfo,         // 提取的特征
    classification: ClassificationInfo,  // 分类结果
    signal_field: SignalField,     // 信号场可视化
    vital_signs: Option<VitalSigns>,
    enhanced_motion: Option<Value>,      // ADR-022 多 BSSID
    enhanced_breathing: Option<Value>,
    posture: Option<String>,
    signal_quality_score: Option<f64>,
    quality_verdict: Option<String>,
    bssid_count: Option<usize>,
    pose_keypoints: Option<Vec<[f64; 4]>>,  // ADR-023 模型推理
    model_status: Option<Value>,
    persons: Option<Vec<PersonDetection>>,  // 多人检测
    estimated_persons: Option<usize>,
    node_features: Option<Vec<PerNodeFeatureInfo>>,
}
```

#### 2.2.3 节点状态 (`NodeState`)

```rust
// main.rs:301-331
struct NodeState {
    frame_history: VecDeque<Vec<f64>>,  // 帧历史（时序分析）
    smoothed_person_score: f64,
    prev_person_count: usize,
    smoothed_motion: f64,
    current_motion_level: String,
    debounce_counter: u32,
    debounce_candidate: String,
    baseline_motion: f64,
    baseline_frames: u64,
    smoothed_hr: f64,              // 心率平滑值
    smoothed_br: f64,              // 呼吸率平滑值
    hr_buffer: VecDeque<f64>,      // 心率中值滤波缓冲
    br_buffer: VecDeque<f64>,
    rssi_history: VecDeque<f64>,
    vital_detector: VitalSignDetector,
    latest_vitals: VitalSigns,
    last_frame_time: Option<Instant>,
    prev_keypoints: Option<Vec<[f64; 3]>>,  // EMA 时序平滑
    motion_energy_history: VecDeque<f64>,   // 一致性评分
    coherence_score: f64,
}
```

---

## 3. 具体技术实现

### 3.1 CSI 帧解析 (`parse_esp32_frame`)

**位置**: `main.rs:684-745`

**协议格式** (20 字节头部 + IQ 数据):
```
[0..3]   magic (u32 LE) = 0xC511_0001
[4]      node_id (u8)
[5]      n_antennas (u8)
[6]      n_subcarriers (u8)
[8..9]   freq_mhz (u16 LE)
[10..13] sequence (u32 LE)
[14]     rssi (i8)
[15]     noise_floor (i8)
[16..19] reserved
[20..]   I/Q pairs (i8 each)
```

**关键实现**:
```rust
// 幅度计算: sqrt(I² + Q²)
amplitudes.push((i_val * i_val + q_val * q_val).sqrt());
// 相位计算: atan2(Q, I)
phases.push(q_val.atan2(i_val));
```

### 3.2 特征提取 (`extract_features_from_frame`)

**位置**: `main.rs:1009-1149`

**提取的特征**:

| 特征 | 计算方法 | 用途 |
|------|----------|------|
| `mean_rssi` | 直接使用帧头 RSSI | 信号强度 |
| `variance` | 子载波幅度方差（加权）| 运动检测 |
| `motion_band_power` | 高频子载波能量 | 快速运动 |
| `breathing_band_power` | 低频子载波能量 | 呼吸检测 |
| `dominant_freq_hz` | 峰值子载波索引 × 0.05 | 主导频率 |
| `change_points` | 阈值穿越计数 | 信号变化 |
| `spectral_power` | 幅度平方均值 | 整体能量 |

**子载波重要性加权** (RuVector Phase 1):
```rust
// main.rs:1018-1023
let sub_sensitivity: Vec<f64> = frame.amplitudes.iter().map(|a| a.abs()).collect();
let importance_weights = compute_subcarrier_importance_weights(&sub_sensitivity);
// 敏感子载波权重 1.0-2.0，不敏感 0.5
```

**运动评分计算**:
```rust
// main.rs:1114-1117
let motion_score = (
    temporal_motion_score * 0.4 + 
    variance_motion * 0.2 + 
    mbp_motion * 0.25 + 
    cp_motion * 0.15
).clamp(0.0, 1.0);
```

### 3.3 生命体征检测 (`vital_signs.rs`)

**核心算法**: FFT 频谱分析 + 带通滤波

**生理频段**:
```rust
const BREATHING_MIN_HZ: f64 = 0.1;   // 6 BPM
const BREATHING_MAX_HZ: f64 = 0.5;   // 30 BPM
const HEARTBEAT_MIN_HZ: f64 = 0.667; // 40 BPM
const HEARTBEAT_MAX_HZ: f64 = 2.0;   // 120 BPM
```

**处理流程**:
1. **特征提取**: 平均幅度（呼吸）、相位方差（心跳）
2. **带通滤波**: 窗化 sinc FIR 滤波器
3. **FFT 分析**: Radix-2 DIT Cooley-Tukey 算法
4. **峰值检测**: 抛物线插值提高频率精度
5. **置信度计算**: 峰值/均值比

**关键代码**:
```rust
// vital_signs.rs:188-196
pub fn extract_breathing(&self) -> (Option<f64>, f64) {
    let data: Vec<f64> = self.breathing_buffer.iter().copied().collect();
    let filtered = bandpass_filter(&data, BREATHING_MIN_HZ, BREATHING_MAX_HZ, self.sample_rate);
    self.compute_fft_peak(&filtered, BREATHING_MIN_HZ, BREATHING_MAX_HZ)
}
```

### 3.4 图 Transformer 模型 (`graph_transformer.rs`)

**架构**: CSI Embedding → Cross-Attention → GNN → Regression

```
Input: [n_antenna_pairs, n_subcarriers=56]
    ↓
Linear(csi_embed): 56 → d_model=64
    ↓
CrossAttention: 17 keypoint queries × d_model
    ↓
GnnStack (2 layers): GCN message passing on body graph
    ↓
xyz_head: d_model → 3 (x,y,z)
conf_head: d_model → 1 (confidence)
Output: 17 keypoints with (x,y,z,conf)
```

**身体图结构** (COCO 17 关键点):
```rust
// graph_transformer.rs:184-187
const COCO_EDGES: [(usize, usize); 16] = [
    (0,1),(0,2),(1,3),(2,4),    // 头部
    (5,6),(5,7),(7,9),(6,8),(8,10),  // 上肢
    (5,11),(6,12),(11,12),      // 躯干
    (11,13),(13,15),(12,14),(14,16), // 下肢
];
```

**GCN 层**:
```rust
// graph_transformer.rs:332-342
pub fn forward(&self, node_features: &[Vec<f32>]) -> Vec<Vec<f32>> {
    // H' = ReLU(A_norm H W)
    // A_norm = D^{-1/2} A D^{-1/2}
    let mut agg = vec![vec![0.0f32; self.in_features]; 17];
    for i in 0..17 { for j in 0..17 {
        let a = self.norm_adj[i][j];
        if a.abs() > 1e-10 {
            for (ag, &f) in agg[i].iter_mut().zip(&node_features[j]) {
                *ag += a * f;
            }
        }
    }}
    agg.iter().map(|a| self.weight.forward(a).into_iter().map(relu).collect()).collect()
}
```

### 3.5 SONA 在线适应 (`sona.rs`)

**目的**: 快速适应新环境而不遗忘已学知识

**技术**: LoRA (Low-Rank Adaptation) + EWC++ (Elastic Weight Consolidation)

**LoRA 结构**:
```rust
// sona.rs:11-19
pub struct LoraAdapter {
    pub a: Vec<Vec<f32>>,      // (in_features, rank)
    pub b: Vec<Vec<f32>>,      // (rank, out_features)
    pub scale: f32,            // alpha / rank
    pub in_features: usize,
    pub out_features: usize,
    pub rank: usize,
}
```

**前向计算**: `ΔW = scale × A × B`

**EWC++ 正则化**:
```rust
// sona.rs:136-146
pub fn penalty(&self, current_params: &[f32]) -> f32 {
    // 0.5 * lambda * sum(F_i * (theta_i - theta_i*)^2)
    let mut sum = 0.0f32;
    for i in 0..n {
        let d = current_params[i] - self.reference_params[i];
        sum += self.fisher_diag[i] * d * d;
    }
    0.5 * self.lambda * sum
}
```

### 3.6 RVF 容器格式 (`rvf_container.rs`)

**文件格式**: 分段二进制，64 字节对齐

```
[Segment Header: 64 bytes]
    - magic: 0x52564653 ("RVFS")
    - version: 1
    - seg_type: u8 (见下表)
    - payload_length: u64
    - content_hash: [u8; 16] (CRC32)
    - alignment_pad: u32
[Payload: N bytes]
[Padding: 对齐到 64 字节]
```

**段类型**:
| 类型 | 值 | 用途 |
|------|-----|------|
| SEG_VEC | 0x01 | 模型权重 (f32 LE) |
| SEG_INDEX | 0x02 | HNSW 索引 |
| SEG_OVERLAY | 0x03 | 预计算 min-cut 图 |
| SEG_MANIFEST | 0x05 | 模型元数据 (JSON) |
| SEG_QUANT | 0x06 | 量化参数 |
| SEG_META | 0x07 | 任意元数据 |
| SEG_WITNESS | 0x0A | 训练证明 |
| SEG_PROFILE | 0x0B | 配置文件 |
| SEG_EMBED | 0x0C | 嵌入模型权重 |
| SEG_LORA | 0x0D | LoRA 适配权重 |

### 3.7 训练管道 (`trainer.rs`)

**6 项复合损失函数**:
```rust
// trainer.rs:24-35
pub struct LossComponents {
    pub keypoint: f32,      // MSE on (x,y,conf)
    pub body_part: f32,     // 身体部位分类交叉熵
    pub uv: f32,            // UV 坐标 L1 损失
    pub temporal: f32,      // 时序一致性
    pub edge: f32,          // 骨骼长度约束
    pub symmetry: f32,      // 左右对称性
    pub contrastive: f32,   // InfoNCE (预训练)
}
```

**优化器**: SGD with Momentum + Cosine Annealing

**验证指标**:
- PCK@0.2: Percentage of Correct Keypoints (阈值 0.2×躯干高度)
- OKS: Object Keypoint Similarity

### 3.8 多节点融合 (`multistatic_bridge.rs`)

**目的**: 融合多个 ESP32 节点的 CSI 数据提高覆盖范围和精度

**流程**:
1. 将各 `NodeState` 转换为 `MultiBandCsiFrame`
2. 调用 `MultistaticFuser::fuse()` 进行注意力加权融合
3. 失败时回退到单节点最大人数

**关键转换**:
```rust
// multistatic_bridge.rs:34-63
pub fn node_frame_from_state(node_id: u8, ns: &NodeState) -> Option<MultiBandCsiFrame> {
    let amplitude: Vec<f32> = latest.iter().map(|&v| v as f32).collect();
    let canonical = CanonicalCsiFrame {
        amplitude,
        phase: vec![0.0_f32; n_sub],
        hardware_type: HardwareType::Esp32S3,
    };
    MultiBandCsiFrame {
        node_id,
        timestamp_us: last_time.duration_since(*EPOCH).as_micros() as u64,
        channel_frames: vec![canonical],
        frequencies_mhz: vec![DEFAULT_FREQ_MHZ],
        coherence: 1.0,
    }
}
```

### 3.9 场模型人数统计 (`field_bridge.rs`)

**原理**: SVD 分解 CSI 观测为环境漂移和人体扰动

**能量阈值**:
```rust
const ENERGY_THRESH_2: f64 = 12.0;  // 第二人检测
const ENERGY_THRESH_3: f64 = 25.0;  // 第三人检测
```

**使用场景**:
- 校准后: 使用 `estimate_occupancy()` 特征值计数
- 校准时: 使用 `extract_perturbation()` 能量阈值
- 未校准: 回退到启发式分数计数

---

## 4. 关键代码路径与文件引用

### 4.1 主事件循环

```
main.rs::main()
    ├── Args 解析 (CLI 参数)
    ├── AppStateInner 初始化
    │   └── 加载自适应模型 (data/adaptive_model.json)
    ├── 数据源探测/启动
    │   ├── esp32_udp_task() [UDP 监听]
    │   ├── windows_wifi_task() [Windows WiFi]
    │   └── simulate_task() [模拟数据]
    ├── Axum 服务器启动
    │   ├── HTTP 路由 (REST API)
    │   └── WebSocket 处理器
    └── 信号处理循环
```

### 4.2 CSI 处理流程

```
esp32_udp_task() / windows_wifi_task()
    ├── 接收原始数据
    ├── parse_esp32_frame() / netsh 解析
    ├── extract_features_from_frame()
    │   ├── compute_subcarrier_importance_weights()
    │   ├── compute_subcarrier_variances()
    │   └── estimate_breathing_rate_hz() [Goertzel]
    ├── smooth_and_classify() / smooth_and_classify_node()
    │   ├── 自适应基线更新
    │   ├── EMA 平滑
    │   └── 滞后去抖
    ├── VitalSignDetector::process_frame()
    │   ├── extract_breathing() [FFT]
    │   └── extract_heartbeat() [FFT]
    ├── smooth_vitals() / smooth_vitals_node()
    │   └── 中值滤波 + EMA
    ├── derive_pose_from_sensing() [启发式姿态]
    ├── tracker_bridge::tracker_update() [Kalman 追踪]
    │   └── PoseTracker (来自 signal crate)
    ├── 多节点融合 (如启用)
    │   ├── multistatic_bridge::fuse_or_fallback()
    │   └── field_bridge::occupancy_or_fallback()
    └── 广播 SensingUpdate (WebSocket)
```

### 4.3 模型推理路径

```
加载: --model 参数或 POST /api/v1/models/load
    ├── model_manager::load_model_from_disk()
    │   └── RvfReader::from_file()
    └── 存储到 AppStateInner.loaded_model

推理: 每帧处理时 (main.rs)
    ├── 检查 model_loaded 标志
    ├── 如有模型，提取 pose_keypoints
    └── tracker_update() 使用模型输出替代启发式
```

### 4.4 训练路径

```
POST /api/v1/train/start
    └── training_api::start_training()
        └── real_training_loop()
            ├── load_recording_frames() [从 .csi.jsonl]
            ├── extract_features_and_targets()
            │   ├── extract_features_for_frame()
            │   │   └── goertzel_power() [频域特征]
            │   └── compute_teacher_targets() [启发式标签]
            ├── 训练/验证分割 (80/20)
            ├── Xavier 初始化
            └── 训练循环
                ├── forward() [矩阵乘法]
                ├── compute_mse()
                ├── compute_pck()
                ├── 梯度下降更新
                └── 早停检查
```

### 4.5 关键文件索引

| 文件 | 行数 | 核心功能 |
|------|------|----------|
| `main.rs` | ~2000 | 主服务、UDP/HTTP/WebSocket、特征提取 |
| `vital_signs.rs` | 774 | FFT、带通滤波、生命体征检测 |
| `graph_transformer.rs` | 865 | GNN、Cross-Attention、姿态估计模型 |
| `trainer.rs` | 1000+ | 训练循环、损失函数、优化器 |
| `training_api.rs` | 1000+ | 训练 REST API、特征提取、教师标签生成 |
| `rvf_container.rs` | 1000+ | RVF 格式、序列化/反序列化 |
| `rvf_pipeline.rs` | 1000+ | HNSW、Overlay 图、渐进加载 |
| `sona.rs` | 639 | LoRA、EWC++、在线适应 |
| `embedding.rs` | 1000+ | 对比学习、InfoNCE、指纹索引 |
| `sparse_inference.rs` | 753 | INT8 量化、稀疏推理、Benchmark |
| `dataset.rs` | 850 | MM-Fi/Wi-Pose 加载、.npy/.mat 解析 |
| `adaptive_classifier.rs` | 521 | 环境自适应分类器训练 |
| `recording.rs` | 486 | CSI 录制、JSONL 存储 |
| `model_manager.rs` | 482 | 模型管理 REST API |
| `tracker_bridge.rs` | 409 | Kalman 追踪器集成 |
| `field_bridge.rs` | 161 | SVD 场模型集成 |
| `multistatic_bridge.rs` | 264 | 多节点 CSI 融合 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖 (Workspace)

```toml
# Cargo.toml:44-47
wifi-densepose-wifiscan = { path = "../wifi-densepose-wifiscan" }
wifi-densepose-signal = { path = "../wifi-densepose-signal" }
```

**wifi-densepose-wifiscan**:
- `BssidRegistry`: 多 BSSID 注册表
- `WindowsWifiPipeline`: Windows WiFi 处理管道
- `parse_netsh_output`: netsh 输出解析

**wifi-densepose-signal**:
- `PoseTracker`: Kalman 滤波姿态追踪
- `MultistaticFuser`: 多节点 CSI 融合
- `FieldModel`: SVD 场模型

### 5.2 外部依赖

| Crate | 用途 |
|-------|------|
| `axum` | HTTP/Web 框架 |
| `tokio` | 异步运行时 |
| `serde`/`serde_json` | 序列化 |
| `tracing` | 日志/追踪 |
| `chrono` | 时间处理 |
| `clap` | CLI 参数解析 |
| `tower-http` | HTTP 中间件 (CORS, 静态文件) |
| `futures-util` | 异步工具 |

### 5.3 文件系统交互

| 路径 | 用途 |
|------|------|
| `data/models/*.rvf` | 模型文件存储 |
| `data/recordings/*.csi.jsonl` | CSI 录制数据 |
| `data/recordings/*.meta.json` | 录制元数据 |
| `data/adaptive_model.json` | 自适应分类器模型 |
| `../../ui` | 静态 UI 文件 (默认) |

### 5.4 网络交互

| 端口 | 协议 | 用途 |
|------|------|------|
| 8080 (默认) | HTTP | REST API、静态文件 |
| 8765 (默认) | WebSocket | 实时感知数据流 |
| 5005 (默认) | UDP | ESP32 CSI 帧接收 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数值稳定性

**问题**: FFT 和滤波器实现使用纯 Rust，未经过广泛数值测试

**位置**: `vital_signs.rs:fft_magnitude()`, `bandpass_filter()`

**缓解**: 单元测试覆盖基本场景，但极端输入可能溢出

#### 6.1.2 内存使用

**问题**: `frame_history` 和缓冲区无上限增长风险

**位置**: `main.rs:FRAME_HISTORY_CAPACITY = 100`

**现状**: 已设置固定容量，但多节点场景下总内存 = 100 × n_nodes × n_subcarriers × 8 bytes

#### 6.1.3 并发安全

**问题**: `AppStateInner` 使用 `RwLock`，长时间持有锁可能阻塞

**位置**: `main.rs:575`

**风险**: 特征提取和模型推理在锁内进行，可能延迟 WebSocket 广播

#### 6.1.4 模型加载阻塞

**问题**: `load_model_from_disk()` 使用 `spawn_blocking` 但大模型仍可能延迟

**位置**: `model_manager.rs:270-290`

### 6.2 边界条件

| 边界 | 限制 | 代码位置 |
|------|------|----------|
| 最大子载波数 | 255 (u8) | `Esp32Frame.n_subcarriers` |
| 最大节点数 | 256 (u8 node_id) | `HashMap<u8, NodeState>` |
| 帧历史 | 100 帧 | `FRAME_HISTORY_CAPACITY` |
| 生命体征缓冲 | 30s 呼吸 / 15s 心跳 | `VitalSignDetector` |
| 训练批大小 | 内存限制 | `TrainingConfig.batch_size` |
| WebSocket 客户端 | 广播 channel 容量 | `broadcast::Sender<String>` |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **SIMD 加速**: 当前特征提取和 FFT 未使用 SIMD，可考虑 `packed_simd` 或 `std::simd`
   - 目标文件: `vital_signs.rs`, `graph_transformer.rs`

2. **零拷贝解析**: CSI 帧解析目前分配新 Vec，可考虑 `bytes` crate 的零拷贝视图
   - 目标文件: `main.rs:parse_esp32_frame()`

3. **锁粒度优化**: 将 `AppStateInner` 拆分为多个 `RwLock` 保护的子结构
   - 当前: 单个大锁
   - 建议: `latest_update`, `node_states`, `recording_state` 分离

#### 6.3.2 可靠性改进

1. **CRC 验证**: ESP32 帧目前无 CRC，建议固件添加并验证
   - 相关: `main.rs:684-745`, `firmware/csi_collector.c`

2. **心跳机制**: WebSocket 无应用层心跳，可能无法及时检测断开
   - 建议: 添加 ping/pong 或定期状态消息

3. **模型热重载**: 当前需 API 调用，可添加文件系统监视自动重载
   - 目标: `model_manager.rs`

#### 6.3.3 功能扩展

1. **多模态融合**: 当前仅 WiFi CSI，可扩展雷达/摄像头融合接口
   - 建议位置: 新增 `fusion/` 模块

2. **在线学习**: SONA 已实现但需更多测试，可添加自动触发机制
   - 相关: `sona.rs`, `adaptive_classifier.rs`

3. **模型量化部署**: `sparse_inference.rs` 已实现，但需与 RVF 格式集成
   - 建议: 添加 `--quantize` 启动参数

#### 6.3.4 代码质量

1. **错误处理**: 多处使用 `unwrap_or_default()` 静默失败，建议显式错误传播
   - 例如: `graph_transformer.rs:predict_keypoints_transformer()`

2. **配置管理**: CLI 参数较多，可考虑 `config` crate 支持配置文件

3. **文档**: 部分复杂算法（如 Goertzel、EWC++）内联文档可更详细

### 6.4 测试覆盖

当前测试覆盖较好的模块:
- ✅ `vital_signs.rs`: FFT、滤波器、检测器
- ✅ `rvf_container.rs`: 序列化/反序列化
- ✅ `graph_transformer.rs`: 前向传播、权重序列化
- ✅ `sona.rs`: LoRA、EWC、适配器
- ✅ `sparse_inference.rs`: 量化、稀疏推理

测试覆盖不足的模块:
- ⚠️ `main.rs`: 集成测试缺失，依赖手动测试
- ⚠️ `training_api.rs`: 训练循环复杂，单元测试有限
- ⚠️ `model_manager.rs`: 文件 I/O 错误场景未充分测试

---

## 7. 附录

### 7.1 术语表

| 术语 | 解释 |
|------|------|
| CSI | Channel State Information，信道状态信息 |
| RSSI | Received Signal Strength Indicator，接收信号强度 |
| LoRA | Low-Rank Adaptation，低秩适应 |
| EWC++ | Elastic Weight Consolidation++，弹性权重巩固 |
| RVF | RuVector Format，项目自定义模型格式 |
| HNSW | Hierarchical Navigable Small World，分层可导航小世界图 |
| GCN | Graph Convolutional Network，图卷积网络 |
| PCK | Percentage of Correct Keypoints，正确关键点百分比 |
| OKS | Object Keypoint Similarity，目标关键点相似度 |
| SVD | Singular Value Decomposition，奇异值分解 |
| EMA | Exponential Moving Average，指数移动平均 |

### 7.2 相关 ADR 参考

- **ADR-018**: ESP32 CSI 二进制帧格式
- **ADR-021**: 生命体征检测管道
- **ADR-022**: 多 BSSID WiFi 扫描管道
- **ADR-023**: WiFi-DensePose 训练管道 (Phases 1-8)
- **ADR-024**: 对比学习嵌入模型
- **ADR-039**: ESP32 边缘生命体征包
- **ADR-040**: ESP32 WASM 输出包
- **ADR-047**: 运动平滑与自适应基线调优

### 7.3 启动命令示例

```bash
# 基础启动 (ESP32 模式)
cargo run --bin sensing-server -- --source esp32 --udp-port 5005

# Windows WiFi 模式
cargo run --bin sensing-server -- --source wifi --tick-ms 500

# 带模型加载
cargo run --bin sensing-server -- --model data/models/my_model.rvf --progressive

# 训练模式
cargo run --bin sensing-server -- --train --dataset data/mmfi --epochs 100

# 预训练 + 微调
cargo run --bin sensing-server -- --pretrain --pretrain-epochs 50 --train
```

---

*文档结束*
