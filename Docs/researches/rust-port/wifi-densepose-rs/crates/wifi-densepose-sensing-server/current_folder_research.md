# wifi-densepose-sensing-server 研究文档

## 1. 场景与职责

### 1.1 定位

`wifi-densepose-sensing-server` 是 WiFi-DensePose Rust 项目的**核心服务端 crate**，负责：
- 接收 ESP32 CSI (Channel State Information) 数据帧
- 实时信号处理与特征提取
- 生命体征检测（呼吸率、心率）
- 人体姿态估计与跟踪
- 多节点数据融合
- 模型训练与推理服务
- 提供 REST API 和 WebSocket 接口供前端 UI 消费

### 1.2 运行模式

| 模式 | 说明 |
|------|------|
| `esp32` | 接收 ESP32 UDP 数据包 (端口 5005) |
| `wifi` | Windows 系统通过 `netsh` 扫描 WiFi RSSI |
| `simulate` | 生成模拟 CSI 数据进行测试 |
| `auto` | 自动探测可用数据源 |

### 1.3 核心服务端口

- HTTP REST API: 8080 (默认)
- WebSocket 感知流: 8765 (默认)
- UDP CSI 接收: 5005 (默认)

---

## 2. 功能点目的

### 2.1 模块功能矩阵

| 模块 | 文件 | 功能目的 |
|------|------|----------|
| `main` | `main.rs` | 服务入口、CLI 参数解析、数据源调度、HTTP/WebSocket 服务启动 |
| `vital_signs` | `vital_signs.rs` | 从 CSI 数据提取呼吸率(0.1-0.5Hz)和心率(0.8-2.0Hz)，使用纯 Rust FFT 实现 |
| `rvf_container` | `rvf_container.rs` | RVF (RuVector Format) 二进制容器格式，用于模型权重打包和分发 |
| `rvf_pipeline` | `rvf_pipeline.rs` | 渐进式模型加载 (Layer A/B/C)、HNSW 索引、SONA 配置管理 |
| `graph_transformer` | `graph_transformer.rs` | 纯 Rust 实现的 Graph Transformer + GNN，用于 CSI-to-Pose 估计 |
| `trainer` | `trainer.rs` | 6 项复合损失函数训练循环、SGD 优化器、PCK/OKS 评估指标 |
| `dataset` | `dataset.rs` | MM-Fi 和 Wi-Pose 数据集加载器，支持 .npy/.mat 解析 |
| `embedding` | `embedding.rs` | 对比学习嵌入模型 (SimCLR/InfoNCE)、指纹索引、硬负样本挖掘 |
| `sona` | `sona.rs` | LoRA 适配器、EWC++ 正则化、环境漂移检测 |
| `sparse_inference` | `sparse_inference.rs` | 稀疏推理引擎、INT8/FP16 量化、神经元激活分析 |
| `adaptive_classifier` | `adaptive_classifier.rs` | 自适应 CSI 活动分类器，支持从 JSONL 录音训练环境特定阈值 |
| `tracker_bridge` | `tracker_bridge.rs` | 与 `wifi-densepose-signal` PoseTracker 的桥接，Kalman 滤波跟踪 |
| `field_bridge` | `field_bridge.rs` | 场模型桥接，支持特征值人数统计和校准 |
| `multistatic_bridge` | `multistatic_bridge.rs` | 多静态融合桥接，注意力加权 CSI 融合 |
| `model_manager` | `model_manager.rs` | REST API 模型管理（加载/卸载/LoRA 配置） |
| `recording` | `recording.rs` | CSI 帧录制 API，支持 .csi.jsonl 格式 |
| `training_api` | `training_api.rs` | 训练 REST API 和 WebSocket 进度流 |

---

## 3. 具体技术实现

### 3.1 数据协议

#### 3.1.1 ESP32 CSI 帧格式 (ADR-018)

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

#### 3.1.2 Edge Vitals 包格式 (ADR-039)

```
[0..3]   magic: 0xC511_0002 (LE u32)
[4]      node_id (u8)
[5]      flags: presence(0x01) | fall_detected(0x02) | motion(0x04)
[6..7]   breathing_rate_raw (u16 LE, value = BPM * 100)
[8..11]  heartrate_raw (u32 LE, value = BPM * 10000)
[12]     rssi (i8)
[13]     n_persons (u8)
[14..15] reserved
[16..19] motion_energy (f32 LE)
[20..23] presence_score (f32 LE)
[24..27] timestamp_ms (u32 LE)
```

#### 3.1.3 WASM Output 包格式 (ADR-040)

```
[0..3]   magic: 0xC511_0004 (LE u32)
[4]      node_id (u8)
[5]      module_id (u8)
[6..7]   event_count (u16 LE)
[8..]    events: [event_type: u8, value: f32 LE] * event_count
```

### 3.2 关键数据结构

#### 3.2.1 应用状态 (AppStateInner)

```rust
struct AppStateInner {
    // 数据源状态
    latest_update: Option<SensingUpdate>,
    frame_history: VecDeque<Vec<f64>>,  // 100 帧历史
    tick: u64,
    source: String,
    
    // 生命体征检测
    vital_detector: VitalSignDetector,
    latest_vitals: VitalSigns,
    
    // 平滑处理状态
    smoothed_person_score: f64,
    smoothed_motion: f64,
    smoothed_hr: f64,
    smoothed_br: f64,
    
    // 多节点支持
    node_states: HashMap<u8, NodeState>,
    
    // 跟踪器
    pose_tracker: PoseTracker,
    multistatic_fuser: MultistaticFuser,
    field_model: Option<FieldModel>,
    
    // 模型管理
    loaded_model: Option<LoadedModelState>,
    progressive_loader: Option<ProgressiveLoader>,
    
    // 录制状态
    recording_state: RecordingState,
    
    // 广播通道
    tx: broadcast::Sender<String>,
}
```

#### 3.2.2 感知更新 (SensingUpdate)

```rust
struct SensingUpdate {
    msg_type: String,           // "sensing_update"
    timestamp: f64,
    source: String,
    tick: u64,
    nodes: Vec<NodeInfo>,
    features: FeatureInfo,      // 方差、运动带功率、呼吸带功率等
    classification: ClassificationInfo,  // 运动级别、存在性、置信度
    signal_field: SignalField,  // 20x20 网格可视化数据
    vital_signs: Option<VitalSigns>,
    persons: Option<Vec<PersonDetection>>,  // 多人检测
    estimated_persons: Option<usize>,
    pose_keypoints: Option<Vec<[f64; 4]>>,  // 17 COCO 关键点
}
```

### 3.3 核心算法流程

#### 3.3.1 特征提取流程

```
ESP32 Frame (I/Q pairs)
    ↓
Parse amplitudes & phases
    ↓
Subcarrier importance weighting (RuVector Phase 1)
    - 计算敏感度 (amplitude magnitude)
    - 高敏感度子载波权重 1.0-2.0，低敏感度 0.5
    ↓
Temporal feature extraction
    - 帧间时序差分 (temporal motion score)
    - 子载波方差计算
    - Goertzel 滤波器组 (0.1-0.5 Hz 呼吸带)
    ↓
FeatureInfo {
    mean_rssi, variance,
    motion_band_power, breathing_band_power,
    dominant_freq_hz, change_points, spectral_power
}
```

#### 3.3.2 生命体征检测流程

```
VitalSignDetector::process_frame(amplitude, phase)
    ↓
Breathing detection:
    - 计算平均幅度时间序列
    - 带通滤波 (0.1-0.5 Hz)
    - FFT 峰值检测 + 抛物线插值
    - 峰值-均值比置信度计算
    ↓
Heartbeat detection:
    - 计算跨子载波相位方差
    - 带通滤波 (0.8-2.0 Hz)
    - FFT 峰值检测
    ↓
Signal quality:
    - 变异系数 (CV) 评估
    - 缓冲区填充度因子
```

#### 3.3.3 运动分类流程

```
Raw motion score (from feature extraction)
    ↓
Adaptive baseline subtraction
    - 仅在低运动时更新基线 (raw < smoothed + 0.05)
    - 基线 EMA α = 0.003 (~30s 时间常数)
    ↓
EMA smoothing (α = 0.15, ~1s 时间常数)
    ↓
Threshold classification:
    > 0.25 → "active"
    > 0.12 → "present_moving"
    > 0.04 → "present_still"
    else   → "absent"
    ↓
Hysteresis debounce (4 frames, ~0.4s)
    ↓
Adaptive model override (if loaded)
```

### 3.4 RVF 容器格式

#### 3.4.1 段头结构 (64 字节)

```
[0x00..0x04]  magic: "RVFS" = 0x5256_4653
[0x04]        version: 1
[0x05]        seg_type: 见下表
[0x06..0x08]  flags (u16 LE)
[0x08..0x10]  segment_id (u64 LE)
[0x10..0x18]  payload_length (u64 LE)
[0x18..0x20]  timestamp_ns (u64 LE)
[0x20]        checksum_algo: 0 = CRC32
[0x21]        compression: 0 = none
[0x22..0x24]  reserved_0 (u16)
[0x24..0x28]  reserved_1 (u32)
[0x28..0x38]  content_hash ([u8; 16], CRC32 in first 4 bytes)
[0x38..0x3C]  uncompressed_len (u32 LE)
[0x3C..0x40]  alignment_pad (u32 LE)
```

#### 3.4.2 段类型定义

| 类型值 | 常量 | 说明 |
|--------|------|------|
| 0x01 | SEG_VEC | 原始权重向量 |
| 0x02 | SEG_INDEX | HNSW 索引层 |
| 0x03 | SEG_OVERLAY | 预计算 min-cut 图结构 |
| 0x05 | SEG_MANIFEST | 模型清单 (JSON) |
| 0x06 | SEG_QUANT | 量化信息 |
| 0x07 | SEG_META | 元数据 (JSON) |
| 0x0A | SEG_WITNESS | 训练证明/审计追踪 |
| 0x0B | SEG_PROFILE | 领域配置 (生命体征参数) |
| 0x0C | SEG_EMBED | 对比嵌入模型权重 |
| 0x0D | SEG_LORA | LoRA 适配配置 |
| 0x36 | SEG_AGGREGATE_WEIGHTS | SONA 环境适配权重 |

### 3.5 训练系统

#### 3.5.1 6 项复合损失函数

```rust
struct LossComponents {
    keypoint: f32,      // 关键点 MSE
    body_part: f32,     // 身体部位分类交叉熵
    uv: f32,            // UV 坐标 L1 损失
    temporal: f32,      // 时序一致性
    edge: f32,          // 骨骼长度约束
    symmetry: f32,      // 左右对称性
    contrastive: f32,   // 对比学习 (InfoNCE)
}
```

#### 3.5.2 优化器配置

```rust
struct TrainerConfig {
    epochs: usize = 100,
    batch_size: usize = 32,
    lr: f32 = 0.01,
    momentum: f32 = 0.9,
    weight_decay: f32 = 1e-4,
    warmup_epochs: usize = 5,
    min_lr: f32 = 1e-6,
    early_stop_patience: usize = 10,
}
```

#### 3.5.3 学习率调度

- Warmup: 线性增长 0 → initial_lr
- Cosine annealing: initial_lr → min_lr

### 3.6 稀疏推理与量化

#### 3.6.1 神经元分析

```rust
struct NeuronProfiler {
    activation_counts: Vec<u64>,
    samples: usize,
}

// 分区阈值
hot_threshold: f32 = 0.5  // 50% 激活频率视为热神经元
```

#### 3.6.2 量化模式

| 模式 | 说明 | 压缩比 |
|------|------|--------|
| F32 | 原始 32 位浮点 | 1x |
| F16 | 半精度 | 2x |
| Int8Symmetric | 对称 INT8 | 4x |
| Int8Asymmetric | 非对称 INT8 | 4x |
| Int4 | 4 位量化 | 8x |

#### 3.6.3 INT8 对称量化公式

```
scale = max(|w|) / 127
q = round(w / scale).clamp(-127, 127)
dequantize: w' = q * scale
```

---

## 4. 关键代码路径与文件引用

### 4.1 服务启动流程

```
main.rs:main()
    ↓
Args::parse()  // CLI 参数解析
    ↓
probe_windows_wifi() / probe_esp32()  // 数据源探测
    ↓
tokio::spawn(udp_listener())  // UDP 接收任务
    ↓
tokio::spawn(tick_loop())     // 定时处理任务
    ↓
axum::serve(routes).await     // HTTP 服务
```

### 4.2 CSI 处理流程

```
udp_listener (main.rs:2000+)
    ↓
parse_esp32_frame()  // 解析二进制帧
    ↓
extract_features_from_frame()  // 特征提取 (main.rs:1009)
    - compute_subcarrier_variances()
    - estimate_breathing_rate_hz()
    - Goertzel 功率估计
    ↓
smooth_and_classify()  // 平滑与分类 (main.rs:1170)
    ↓
vital_detector.process_frame()  // 生命体征 (vital_signs.rs:120)
    ↓
tracker_bridge::tracker_update()  // 跟踪器更新
    ↓
tx.send(json)  // WebSocket 广播
```

### 4.3 模型加载流程

```
POST /api/v1/models/load
    ↓
model_manager::load_model()
    ↓
RvfReader::from_file()
    - 验证 magic 和 version
    - CRC32 内容校验
    ↓
reader.weights()  // 提取权重
    ↓
LoadedModelState { ... }
    ↓
state.loaded_model = Some(loaded)
```

### 4.4 训练流程

```
POST /api/v1/train/start
    ↓
training_api::start_training()
    ↓
real_training_loop()  // 异步任务
    ↓
load_recording_frames()  // 加载 .csi.jsonl
    ↓
extract_features_and_targets()
    - extract_features_for_frame()
    - compute_teacher_targets()
    ↓
梯度下降循环
    - forward()  // 矩阵乘法
    - compute_mse()
    - compute_pck()
    ↓
RvfBuilder::write_to_file()  // 导出模型
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| Crate | 用途 |
|-------|------|
| `wifi-densepose-signal` | RuVector 信号处理、PoseTracker、MultistaticFuser、FieldModel |
| `wifi-densepose-wifiscan` | Windows WiFi 多 BSSID 扫描管道 |

### 5.2 外部依赖 (Cargo.toml)

| 依赖 | 版本 | 用途 |
|------|------|------|
| `axum` | 0.7 | Web 框架、WebSocket 支持 |
| `tokio` | 1.35 | 异步运行时 |
| `serde` / `serde_json` | 1.0 | 序列化 |
| `chrono` | 0.4 | 时间处理 |
| `clap` | 4.4 | CLI 解析 |
| `tower-http` | 0.5 | 静态文件服务、CORS |
| `futures-util` | 0.3 | 异步工具 |
| `tracing` / `tracing-subscriber` | 0.1/0.3 | 日志记录 |

### 5.3 外部系统交互

| 交互方 | 协议 | 说明 |
|--------|------|------|
| ESP32 设备 | UDP (端口 5005) | 接收 CSI 帧和 Edge Vitals |
| Windows netsh | 进程调用 | WiFi 扫描和 RSSI 采集 |
| 前端 UI | WebSocket/HTTP | 实时数据流和控制接口 |
| 文件系统 | 磁盘 I/O | 模型存储 (`data/models/`)、录制存储 (`data/recordings/`) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数值稳定性

- **风险**: FFT 和 Goertzel 滤波器在极低采样率下可能产生频谱泄漏
- **位置**: `vital_signs.rs:210-300`
- **缓解**: 使用 Hann 窗口和零填充到 2 的幂次

#### 6.1.2 内存使用

- **风险**: `frame_history` 容量为 100 帧，每帧 56 子载riers = 448 字节/节点
- **位置**: `main.rs:573`
- **边界**: 255 节点 × 100 帧 ≈ 11.4 MB，可接受

#### 6.1.3 并发安全

- **风险**: `AppStateInner` 使用 `RwLock`，长时间持有读锁会阻塞写操作
- **位置**: `main.rs:575`
- **缓解**: 关键路径尽量减少锁持有时间，使用 `try_write` 避免死锁

#### 6.1.4 模型加载阻塞

- **风险**: `RvfReader::from_file` 在 `spawn_blocking` 中执行，但大模型可能耗时数秒
- **位置**: `model_manager.rs:142-146`
- **建议**: 添加加载进度回调或流式解析

### 6.2 边界条件

| 边界 | 限制 | 说明 |
|------|------|------|
| 最大节点数 | 255 (u8) | node_id 为 u8 |
| 最大子载波数 | 255 (u8) | n_subcarriers 为 u8 |
| 帧历史容量 | 100 帧 | FRAME_HISTORY_CAPACITY |
| 训练批次大小 | 无硬性限制 | 受内存约束 |
| WebSocket 广播 | 无背压 | 大量客户端可能导致内存增长 |
| UDP 缓冲区 | OS 默认 | 高帧率可能丢包 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **SIMD 加速**: 当前特征提取使用纯标量运算，可考虑 `packed_simd` 或 `std::simd`
2. **零拷贝解析**: UDP 接收后目前有一次拷贝，可使用 `bytes` crate 避免
3. **批处理推理**: 当前逐帧处理，可累积小批量提高缓存效率

#### 6.3.2 可靠性增强

1. **UDP 可靠性**: 添加序列号检测丢包，实现简单重传请求
2. **配置热重载**: 当前配置需重启，可添加文件监听
3. **健康检查端点**: 添加 `/health` 端点供负载均衡器使用

#### 6.3.3 可观测性

1. **指标导出**: 当前仅日志，可添加 Prometheus 端点
2. **分布式追踪**: 多节点场景下添加 trace ID 传播
3. **性能分析**: 添加火焰图友好的 instrumentation

#### 6.3.4 功能扩展

1. **多房间支持**: 当前假设单房间，可添加 room_id 维度
2. **校准工作流**: 场模型校准目前需手动触发，可添加自动检测空房间
3. **模型 A/B 测试**: 支持同时加载多个模型并对比输出

### 6.4 测试覆盖

| 测试类型 | 文件 | 覆盖范围 |
|----------|------|----------|
| 单元测试 | `vital_signs.rs` (602-774) | FFT、滤波器、生命体征检测 |
| 单元测试 | `rvf_container.rs` (663-1000+) | RVF 序列化、CRC 校验 |
| 单元测试 | `rvf_pipeline.rs` (702-1000+) | HNSW、OverlayGraph、渐进加载 |
| 单元测试 | `graph_transformer.rs` (571-865) | Linear、CrossAttention、GNN |
| 单元测试 | `trainer.rs` (856-1000+) | 损失函数、优化器、学习率调度 |
| 单元测试 | `dataset.rs` (612-850) | NPY/MAT 解析、数据加载 |
| 单元测试 | `embedding.rs` (977-1000+) | InfoNCE、指纹索引、量化验证 |
| 单元测试 | `sona.rs` (436-639) | LoRA、EWC、环境检测 |
| 单元测试 | `sparse_inference.rs` (497-753) | 稀疏层、量化器、基准测试 |
| 单元测试 | `adaptive_classifier.rs` (440-521) | 特征提取、模型训练 |
| 单元测试 | `tracker_bridge.rs` (284-409) | 关键点转换、跟踪更新 |
| 单元测试 | `field_bridge.rs` (129-161) | 节点位置解析 |
| 单元测试 | `multistatic_bridge.rs` (153-264) | 帧转换、融合回退 |
| 单元测试 | `model_manager.rs` (443-482) | 模型信息序列化 |
| 单元测试 | `recording.rs` (444-486) | 录制状态、帧序列化 |
| 集成测试 | `tests/multi_node_test.rs` | 多节点 UDP 包构造和发送 |
| 集成测试 | `tests/rvf_container_test.rs` | RVF 完整流程、大负载、文件 I/O |
| 集成测试 | `tests/vital_signs_test.rs` | 生命体征端到端、吞吐量基准 |

---

## 7. 附录

### 7.1 常量汇总

| 常量 | 值 | 位置 | 说明 |
|------|-----|------|------|
| `FRAME_HISTORY_CAPACITY` | 100 | main.rs:573 | 帧历史容量 |
| `TEMPORAL_EMA_ALPHA_DEFAULT` | 0.15 | main.rs:336 | 时序平滑默认 α |
| `COHERENCE_WINDOW` | 20 | main.rs:344 | 相干性计算窗口 |
| `DEBOUNCE_FRAMES` | 4 | main.rs:1160 | 分类防抖帧数 |
| `MOTION_EMA_ALPHA` | 0.15 | main.rs:1162 | 运动平滑 α |
| `BASELINE_EMA_ALPHA` | 0.003 | main.rs:1164 | 基线学习 α |
| `VITAL_MEDIAN_WINDOW` | 21 | main.rs:1285 | 生命体征中值滤波 |
| `VITAL_EMA_ALPHA` | 0.02 | main.rs:1287 | 生命体征平滑 α |
| `ESP32_OFFLINE_TIMEOUT` | 5s | main.rs:528 | ESP32 离线超时 |
| `SEGMENT_ALIGNMENT` | 64 | rvf_container.rs:22 | RVF 段对齐 |
| `SEGMENT_HEADER_SIZE` | 64 | rvf_container.rs:24 | RVF 头大小 |

### 7.2 COCO 17 关键点索引

```
0: nose
1: left_eye      2: right_eye
3: left_ear      4: right_ear
5: left_shoulder 6: right_shoulder
7: left_elbow    8: right_elbow
9: left_wrist   10: right_wrist
11: left_hip    12: right_hip
13: left_knee   14: right_knee
15: left_ankle  16: right_ankle
```

### 7.3 REST API 端点

| 方法 | 路径 | 处理函数 | 说明 |
|------|------|----------|------|
| GET | `/api/v1/status` | `api_status` | 服务状态 |
| GET | `/api/v1/sensing/latest` | `api_latest` | 最新感知数据 |
| GET | `/api/v1/vitals` | `api_vitals` | 生命体征 |
| GET | `/api/v1/models` | `list_models` | 列出模型 |
| GET | `/api/v1/models/:id` | `get_model` | 模型详情 |
| POST | `/api/v1/models/load` | `load_model` | 加载模型 |
| POST | `/api/v1/models/unload` | `unload_model` | 卸载模型 |
| GET | `/api/v1/models/active` | `active_model` | 当前模型 |
| POST | `/api/v1/models/lora/activate` | `activate_lora` | 激活 LoRA |
| GET | `/api/v1/models/lora/profiles` | `list_lora_profiles` | LoRA 配置 |
| POST | `/api/v1/recording/start` | `start_recording` | 开始录制 |
| POST | `/api/v1/recording/stop` | `stop_recording` | 停止录制 |
| GET | `/api/v1/recording/list` | `list_recordings` | 录制列表 |
| GET | `/api/v1/recording/download/:id` | `download_recording` | 下载录制 |
| DELETE | `/api/v1/recording/:id` | `delete_recording` | 删除录制 |
| POST | `/api/v1/train/start` | `start_training` | 开始训练 |
| POST | `/api/v1/train/stop` | `stop_training` | 停止训练 |
| GET | `/api/v1/train/status` | `training_status` | 训练状态 |
| WS | `/ws/sensing` | `ws_sensing_handler` | 感知数据流 |
| WS | `/ws/pose` | `ws_pose_handler` | 姿态数据流 |
| WS | `/ws/train/progress` | `ws_train_progress` | 训练进度流 |

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/*
*代码版本: 基于当前工作目录 HEAD*
