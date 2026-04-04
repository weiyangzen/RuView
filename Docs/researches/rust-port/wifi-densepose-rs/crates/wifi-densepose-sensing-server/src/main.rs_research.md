# WiFi-DensePose Sensing Server - main.rs 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs` 及其直接依赖模块  
> **代码行数**: ~4800 行  
> **研究日期**: 2026-04-05  
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 核心定位

`main.rs` 是 **WiFi-DensePose Sensing Server** 的二进制入口点，实现了一个基于 Rust + Axum 的轻量级服务器，用于接收、处理 WiFi CSI (Channel State Information) 数据，并通过 WebSocket/REST API 向客户端提供实时人体感知数据。

### 1.2 主要使用场景

| 场景 | 描述 |
|------|------|
| **ESP32 CSI 接收** | 通过 UDP 端口 5005 接收 ESP32 设备发送的 CSI 帧数据 |
| **Windows WiFi 扫描** | 在 Windows 环境下通过 `netsh` 命令扫描多 BSSID WiFi 信号 |
| **模拟数据生成** | 当无硬件时生成合成 CSI 数据用于开发和测试 |
| **实时姿态估计** | 从 CSI 特征推导人体姿态 (17 COCO keypoints) |
| **生命体征检测** | 估计呼吸率 (6-30 BPM) 和心率 (40-120 BPM) |
| **多人检测** | 支持 1-3 人同时检测 (单 ESP32) |

### 1.3 架构角色

```
┌─────────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose Sensing Server                 │
├─────────────────────────────────────────────────────────────────┤
│  main.rs (本文件)                                                │
│  ├── UDP Receiver (ESP32 CSI)                                   │
│  ├── Windows WiFi Task (netsh multi-BSSID)                      │
│  ├── Simulated Data Generator                                   │
│  ├── Feature Extraction & Classification                        │
│  ├── Vital Sign Detection                                       │
│  ├── Pose Estimation (signal-derived / model-inference)         │
│  ├── Kalman-based Pose Tracking                                 │
│  ├── WebSocket Broadcast (ws://localhost:8765/ws/sensing)       │
│  └── REST API Server (http://localhost:8080)                    │
└─────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
   ┌─────────┐          ┌──────────┐          ┌──────────┐
   │ ESP32   │          │ Windows  │          │ Web UI   │
   │ Devices │          │ WiFi NIC │          │ Clients  │
   └─────────┘          └──────────┘          └──────────┘
```

---

## 2. 功能点目的

### 2.1 数据接收与解析

#### ESP32 CSI 帧格式 (ADR-018)

```rust
// Magic: 0xC511_0001
struct Esp32Frame {
    magic: u32,              // 0xC511_0001
    node_id: u8,             // 设备标识
    n_antennas: u8,          // 天线数量
    n_subcarriers: u8,       // 子载波数量 (通常 56)
    freq_mhz: u16,           // 频率 (如 2437 = Channel 6)
    sequence: u32,           // 帧序列号
    rssi: i8,                // 信号强度 (dBm)
    noise_floor: i8,         // 噪声基底
    amplitudes: Vec<f64>,    // 幅度数据 (n_antennas * n_subcarriers)
    phases: Vec<f64>,        // 相位数据
}
```

#### Edge Vitals 包 (ADR-039)

Magic: `0xC511_0002`，32 字节固定长度，包含边缘设备预处理的生命体征数据。

#### WASM 输出包 (ADR-040)

Magic: `0xC511_0004`，支持 ESP32 Tier 3 运行时 WASM 模块输出。

### 2.2 特征提取

从 CSI 数据提取 7 个核心特征：

| 特征 | 说明 | 用途 |
|------|------|------|
| `mean_rssi` | 平均信号强度 | 距离估计、信号质量 |
| `variance` | 子载波方差 | 运动检测 |
| `motion_band_power` | 高频段功率 | 大幅度运动检测 |
| `breathing_band_power` | 低频段功率 | 呼吸检测 |
| `dominant_freq_hz` | 主导频率 | 活动分类 |
| `change_points` | 阈值穿越计数 | 突变检测 |
| `spectral_power` | 总频谱功率 | 整体活动水平 |

### 2.3 分类系统

四级运动状态分类：

```rust
fn raw_classify(score: f64) -> String {
    if score > 0.25 { "active".into() }           // 剧烈运动
    else if score > 0.12 { "present_moving".into() }  // 走动
    else if score > 0.04 { "present_still".into() }   // 静止存在
    else { "absent".into() }                      // 无人
}
```

采用 **EMA 平滑** + **自适应基线** + **滞后防抖** 三重机制确保分类稳定性。

### 2.4 生命体征检测

基于 `vital_signs.rs` 模块：

- **呼吸率**: 0.1-0.5 Hz (6-30 BPM)，基于幅度时间序列 FFT
- **心率**: 0.667-2.0 Hz (40-120 BPM)，基于相位子载波方差
- **信号质量**: 基于变异系数 (CV) 和缓冲区填充度

### 2.5 姿态估计

两种模式：

1. **Signal-Derived** (默认): 从 CSI 特征启发式生成 17 COCO keypoints
2. **Model-Inference** (加载模型后): 使用训练好的 Transformer 模型推理

### 2.6 多人检测

- **启发式计数**: 基于特征加权和阈值
- **DynamicMinCut**: 基于子载波时间相关性的图分割算法
- **Field Model**: 基于 SVD 特征值的环境场模型 (校准后)

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### AppStateInner (共享状态)

```rust
struct AppStateInner {
    // 核心数据
    latest_update: Option<SensingUpdate>,
    frame_history: VecDeque<Vec<f64>>,  // 帧历史 (容量 100)
    tick: u64,
    source: String,
    
    // 生命体征
    vital_detector: VitalSignDetector,
    latest_vitals: VitalSigns,
    
    // 平滑状态
    smoothed_person_score: f64,
    smoothed_motion: f64,
    baseline_motion: f64,
    
    // 多节点支持
    node_states: HashMap<u8, NodeState>,
    
    // 追踪器
    pose_tracker: PoseTracker,
    multistatic_fuser: MultistaticFuser,
    field_model: Option<FieldModel>,
    
    // 模型管理
    progressive_loader: Option<ProgressiveLoader>,
    adaptive_model: Option<AdaptiveModel>,
    
    // 录制
    recordings: Vec<serde_json::Value>,
    recording_active: bool,
    
    // WebSocket 广播
    tx: broadcast::Sender<String>,
}
```

#### NodeState (每节点隔离状态)

```rust
struct NodeState {
    frame_history: VecDeque<Vec<f64>>,
    smoothed_person_score: f64,
    smoothed_motion: f64,
    current_motion_level: String,
    vital_detector: VitalSignDetector,
    latest_vitals: VitalSigns,
    last_frame_time: Option<Instant>,
    // RuVector Phase 2: 时间平滑
    prev_keypoints: Option<Vec<[f64; 3]>>,
    motion_energy_history: VecDeque<f64>,
    coherence_score: f64,
}
```

#### SensingUpdate (WebSocket 广播消息)

```rust
struct SensingUpdate {
    msg_type: String,           // "sensing_update"
    timestamp: f64,
    source: String,             // "esp32", "wifi:<ssid>", "simulated"
    tick: u64,
    nodes: Vec<NodeInfo>,
    features: FeatureInfo,
    classification: ClassificationInfo,
    signal_field: SignalField,  // 20x20 网格可视化数据
    vital_signs: Option<VitalSigns>,
    persons: Option<Vec<PersonDetection>>,  // 17 COCO keypoints
    estimated_persons: Option<usize>,
    // ADR-022: 多 BSSID 增强字段
    enhanced_motion: Option<serde_json::Value>,
    enhanced_breathing: Option<serde_json::Value>,
    posture: Option<String>,
    signal_quality_score: Option<f64>,
    quality_verdict: Option<String>,
    bssid_count: Option<usize>,
}
```

### 3.2 核心算法流程

#### 3.2.1 ESP32 UDP 处理流程

```
UDP Socket (0.0.0.0:5005)
    │
    ├──► Magic 0xC511_0002? ──► Edge Vitals 解析 ──► 快速路径
    │                              (ADR-039)
    │
    ├──► Magic 0xC511_0004? ──► WASM 输出解析 ──► 事件广播
    │                              (ADR-040)
    │
    └──► Magic 0xC511_0001? ──► CSI 帧解析
                                   │
                                   ▼
                        ┌─────────────────────┐
                        │   Per-Node State    │
                        │  (Issue #249 隔离)  │
                        └─────────────────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    ▼              ▼              ▼
              ┌─────────┐   ┌──────────┐   ┌──────────┐
              │ Feature │   │  Vital   │   │  Person  │
              │Extract  │   │  Signs   │   │  Count   │
              └─────────┘   └──────────┘   └──────────┘
                    │              │              │
                    └──────────────┼──────────────┘
                                   ▼
                         ┌─────────────────┐
                         │  Cross-Node     │
                         │  Fusion (RSSI   │
                         │  weighted)      │
                         └─────────────────┘
                                   │
                                   ▼
                         ┌─────────────────┐
                         │  Kalman Tracker │
                         │  Update         │
                         └─────────────────┘
                                   │
                                   ▼
                         ┌─────────────────┐
                         │  WebSocket      │
                         │  Broadcast      │
                         └─────────────────┘
```

#### 3.2.2 特征提取算法

```rust
fn extract_features_from_frame(
    frame: &Esp32Frame,
    frame_history: &VecDeque<Vec<f64>>,
    sample_rate_hz: f64,
) -> (FeatureInfo, ClassificationInfo, f64, Vec<f64>, f64) {
    // 1. RuVector Phase 1: 子载波重要性加权
    let sub_sensitivity: Vec<f64> = frame.amplitudes.iter().map(|a| a.abs()).collect();
    let importance_weights = compute_subcarrier_importance_weights(&sub_sensitivity);
    
    // 2. 加权平均幅度
    let mean_amp = weighted_mean(&frame.amplitudes, &importance_weights);
    
    // 3. 帧内方差 (加权)
    let intra_variance = weighted_variance(&frame.amplitudes, mean_amp, &importance_weights);
    
    // 4. 时间方差 (跨 frame_history)
    let sub_variances = compute_subcarrier_variances(frame_history, n_sub);
    let temporal_variance = mean(&sub_variances);
    
    // 5. 运动分数 (多因子混合)
    let temporal_motion = compute_temporal_motion(&frame, frame_history);
    let variance_motion = (temporal_variance / 10.0).clamp(0.0, 1.0);
    let mbp_motion = (motion_band_power / 25.0).clamp(0.0, 1.0);
    let cp_motion = (change_points as f64 / 15.0).clamp(0.0, 1.0);
    
    let motion_score = temporal_motion * 0.4 
                     + variance_motion * 0.2 
                     + mbp_motion * 0.25 
                     + cp_motion * 0.15;
    
    // 6. 信号质量 (SNR + 稳定性)
    let snr_quality = ((frame.rssi - frame.noise_floor) as f64 / 40.0).clamp(0.0, 1.0);
    let signal_quality = snr_quality * 0.6 + stability * 0.4;
    
    // 7. 呼吸率估计 (Goertzel 滤波器组)
    let breathing_rate_hz = estimate_breathing_rate_hz(frame_history, sample_rate_hz);
    
    (...)
}
```

#### 3.2.3 EMA 平滑与分类

```rust
fn smooth_and_classify(state: &mut AppStateInner, raw: &mut ClassificationInfo, raw_motion: f64) {
    // 1. 自适应基线更新 (仅低运动时)
    if state.baseline_frames < BASELINE_WARMUP {
        state.baseline_motion = state.baseline_motion * 0.9 + raw_motion * 0.1;
    } else if raw_motion < state.smoothed_motion + 0.05 {
        state.baseline_motion = state.baseline_motion * (1.0 - BASELINE_EMA_ALPHA)
                              + raw_motion * BASELINE_EMA_ALPHA;
    }
    
    // 2. 基线减除
    let adjusted = (raw_motion - state.baseline_motion * 0.7).max(0.0);
    
    // 3. EMA 平滑 (alpha = 0.15, ~1s 时间常数 @ 10 FPS)
    state.smoothed_motion = state.smoothed_motion * (1.0 - MOTION_EMA_ALPHA)
                          + adjusted * MOTION_EMA_ALPHA;
    
    // 4. 滞后防抖 (4 帧 = ~0.4s)
    let candidate = raw_classify(state.smoothed_motion);
    if candidate == state.debounce_candidate {
        state.debounce_counter += 1;
        if state.debounce_counter >= DEBOUNCE_FRAMES {
            state.current_motion_level = candidate;
        }
    } else {
        state.debounce_candidate = candidate;
        state.debounce_counter = 1;
    }
}
```

#### 3.2.4 时间平滑与骨骼长度约束 (RuVector Phase 2)

```rust
fn apply_temporal_smoothing(persons: &mut [PersonDetection], ns: &mut NodeState) {
    let alpha = ns.ema_alpha();  // 基于 coherence_score 动态调整
    
    // EMA 平滑关键点位置
    let smoothed: Vec<[f64; 3]> = current_kps.iter().zip(prev.iter())
        .map(|(cur, prv)| [
            alpha * cur[0] + (1.0 - alpha) * prv[0],
            alpha * cur[1] + (1.0 - alpha) * prv[1],
            alpha * cur[2] + (1.0 - alpha) * prv[2],
        ])
        .collect();
    
    // 骨骼长度约束 (±20%)
    clamp_bone_lengths_f64(&mut smoothed, prev);
}

fn clamp_bone_lengths_f64(pose: &mut Vec<[f64; 3]>, prev: &[[f64; 3]]) {
    for &(parent, child) in POSE_BONE_PAIRS {
        let prev_len = dist_f64(&prev[parent], &prev[child]);
        let cur_len = dist_f64(&pose[parent], &pose[child]);
        let ratio = cur_len / prev_len;
        
        // 限制变化率在 [0.8, 1.2] 区间
        if ratio < 0.8 || ratio > 1.2 {
            let target = prev_len * ratio.clamp(0.8, 1.2);
            // 调整子节点位置
            scale_bone_to_target(pose, parent, child, target);
        }
    }
}
```

### 3.3 协议与命令

#### 3.3.1 CLI 参数

```rust
#[derive(Parser, Debug)]
struct Args {
    #[arg(long, default_value = "8080")]
    http_port: u16,           // HTTP/REST 端口
    
    #[arg(long, default_value = "8765")]
    ws_port: u16,             // WebSocket 端口
    
    #[arg(long, default_value = "5005")]
    udp_port: u16,            // ESP32 UDP 端口
    
    #[arg(long, default_value = "100")]
    tick_ms: u64,             // 模拟/WiFi 模式 tick 间隔
    
    #[arg(long, default_value = "auto")]
    source: String,           // auto | wifi | esp32 | simulate
    
    #[arg(long)]
    benchmark: bool,          // 运行生命体征检测基准测试
    
    #[arg(long, value_name = "PATH")]
    load_rvf: Option<PathBuf>, // 加载 RVF 模型容器
    
    #[arg(long, value_name = "PATH")]
    model: Option<PathBuf>,    // 加载训练模型
    
    #[arg(long)]
    progressive: bool,         // 启用渐进式加载
    
    #[arg(long)]
    train: bool,               // 训练模式
    
    #[arg(long)]
    pretrain: bool,            // 对比预训练 (ADR-024)
    
    #[arg(long)]
    calibrate: bool,           // 启动场模型校准
}
```

#### 3.3.2 REST API 端点

| 端点 | 方法 | 说明 |
|------|------|------|
| `/health` | GET | 健康检查 |
| `/api/v1/sensing/latest` | GET | 最新感知数据 |
| `/api/v1/vital-signs` | GET | 生命体征数据 |
| `/api/v1/pose/current` | GET | 当前姿态估计 |
| `/api/v1/nodes` | GET | 多节点状态 |
| `/api/v1/models` | GET | 模型列表 |
| `/api/v1/models/load` | POST | 加载模型 |
| `/api/v1/recording/start` | POST | 开始录制 |
| `/api/v1/calibration/start` | POST | 开始场校准 |
| `/ws/sensing` | WS | 实时感知数据流 |
| `/api/v1/stream/pose` | WS | 姿态数据流 (pose_data 格式) |

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图

```
main.rs
├── lib.rs (导出模块)
│   ├── vital_signs.rs      # 生命体征检测
│   ├── rvf_container.rs    # RVF 容器格式
│   ├── rvf_pipeline.rs     # 渐进式加载
│   ├── graph_transformer.rs # Transformer 模型
│   ├── trainer.rs          # 训练逻辑
│   ├── dataset.rs          # 数据集加载
│   ├── embedding.rs        # 嵌入提取
│   └── sparse_inference.rs # 稀疏推理
│
├── adaptive_classifier.rs  # 自适应分类器
├── field_bridge.rs         # 场模型桥接
├── multistatic_bridge.rs   # 多静态融合桥接
├── tracker_bridge.rs       # 姿态追踪桥接
└── vital_signs.rs (直接使用)

外部依赖:
├── wifi-densepose-signal   # 信号处理库
│   ├── ruvsense/pose_tracker.rs    # Kalman 追踪
│   ├── ruvsense/multistatic.rs     # 多静态融合
│   ├── ruvsense/field_model.rs     # 场模型
│   └── ...
│
└── wifi-densepose-wifiscan # WiFi 扫描库
    └── WindowsWifiPipeline # 多 BSSID 扫描
```

### 4.2 关键代码路径

| 功能 | 文件路径 | 行号范围 |
|------|----------|----------|
| ESP32 帧解析 | `main.rs` | 684-745 |
| Edge Vitals 解析 | `main.rs` | 596-628 |
| WASM 输出解析 | `main.rs` | 648-680 |
| 特征提取 | `main.rs` | 1009-1149 |
| EMA 平滑分类 | `main.rs` | 1170-1216 |
| 生命体征平滑 | `main.rs` | 1299-1354 |
| 信号场生成 | `main.rs` | 761-843 |
| 姿态推导 | `main.rs` | 2318-2492 |
| 时间平滑 | `main.rs` | 2523-2559 |
| UDP 接收任务 | `main.rs` | 3504-3926 |
| Windows WiFi 任务 | `main.rs` | 1456-1674 |
| 模拟数据任务 | `main.rs` | 3930-4045 |
| WebSocket 处理 | `main.rs` | 1867-2035 |
| REST API 端点 | `main.rs` | 2039-3484 |
| 主函数 | `main.rs` | 4069-4846 |

### 4.3 测试文件

| 测试文件 | 覆盖功能 |
|----------|----------|
| `tests/multi_node_test.rs` | 多节点 UDP 帧构建与发送测试 |
| `tests/rvf_container_test.rs` | RVF 容器读写测试 |
| `tests/vital_signs_test.rs` | 生命体征检测测试 |

---

## 5. 依赖与外部交互

### 5.1 Crate 依赖

```toml
[dependencies]
# Web 框架
axum = { workspace = true }
tower-http = { version = "0.5", features = ["fs", "cors", "set-header"] }
tokio = { workspace = true, features = ["full", "process"] }

# 序列化
serde = { workspace = true }
serde_json.workspace = true

# 日志
tracing.workspace = true
tracing-subscriber = { workspace = true }

# 时间
chrono = { version = "0.4", features = ["serde"] }

# CLI
clap = { workspace = true }

# 内部 crate
wifi-densepose-wifiscan = { version = "0.3.0", path = "../wifi-densepose-wifiscan" }
wifi-densepose-signal = { version = "0.3.0", path = "../wifi-densepose-signal" }
```

### 5.2 外部系统交互

| 外部系统 | 交互方式 | 说明 |
|----------|----------|------|
| ESP32 设备 | UDP 5005 | 接收 CSI 帧和 Edge Vitals |
| Windows netsh | 命令执行 | `netsh wlan show networks mode=bssid` |
| Web 浏览器 | WebSocket/HTTP | UI 实时数据展示 |
| 文件系统 | 读写 | `data/models/`, `data/recordings/` |

### 5.3 内部 Crate 交互

```
┌─────────────────────────────────────────────────────────────┐
│              wifi-densepose-sensing-server                   │
│                      (main.rs)                               │
└───────────────────────┬─────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│   wifiscan   │ │    signal    │ │   ruvector   │
│   (ADR-022)  │ │  (ruvsense)  │ │  (mincut)    │
└──────────────┘ └──────────────┘ └──────────────┘
        │               │               │
        ▼               ▼               ▼
   BssidRegistry   PoseTracker    DynamicMinCut
   WindowsWifiPipe MultistaticFuser
                   FieldModel
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 并发与状态管理

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| RwLock 竞争 | `SharedState` (Arc<RwLock<AppStateInner>>) 在 UDP 高频接收时可能产生锁竞争 | UDP 任务使用 `write().await` 后立即释放；考虑按节点分片 |
| 节点状态泄漏 | `node_states` HashMap 可能无限增长 | 每 100 ticks 清理 60s 未更新的节点 (行 3907-3916) |

#### 6.1.2 数值稳定性

```rust
// 潜在除零风险 (已部分缓解)
let ref_energy = mean_amp * mean_amp + 1e-9;  // epsilon 保护

// 但其他位置如:
let ratio = cur_len / prev_len;  // 如果 prev_len = 0 会 panic
// 实际代码已检查 prev_len < 1e-6
```

#### 6.1.3 网络与 I/O

| 风险 | 描述 | 缓解 |
|------|------|------|
| UDP 丢包 | 高并发 CSI 帧可能丢包 | 使用序列号检测丢包；客户端可重传 |
| netsh 失败 | Windows WiFi 扫描依赖外部命令 | 失败时自动降级到单 RSSI 模式 |

### 6.2 边界条件

#### 6.2.1 支持的硬件限制

| 参数 | 最小值 | 典型值 | 最大值 |
|------|--------|--------|--------|
| 子载波数 | 1 | 56 | 256 (受协议限制) |
| ESP32 节点数 | 1 | 1-3 | 255 (u8 node_id) |
| 采样率 | 2 Hz | 10-20 Hz | 100 Hz |
| 并发 WebSocket 客户端 | 1 | 5-10 | 256 (broadcast channel 容量) |

#### 6.2.2 分类阈值边界

```rustn// 运动分数阈值 (raw_classify)
score > 0.25  → "active"
score > 0.12  → "present_moving"
score > 0.04  → "present_still"
else          → "absent"

// 人数估计阈值 (score_to_person_count)
1→2: 0.70 (上升) / 0.55 (下降)
2→3: 0.92 (上升) / 0.78 (下降)
```

### 6.3 改进建议

#### 6.3.1 性能优化

1. **锁粒度优化**: 将 `AppStateInner` 按功能域拆分，使用细粒度锁或 lock-free 结构
   ```rust
   // 建议: 按节点分片
   struct NodeShard {
       states: DashMap<u8, NodeState>,  // 并发哈希表
   }
   ```

2. **批处理**: UDP 接收改为批处理模式，减少锁竞争
   ```rust
   // 当前: 每帧处理都获取锁
   // 建议: 累积 10ms 的数据批量处理
   ```

3. **SIMD 优化**: 特征提取中的向量运算可使用 `std::simd` 或 `packed_simd`

#### 6.3.2 可靠性增强

1. **自适应阈值**: 当前分类阈值是硬编码的，建议根据环境噪声动态调整
   ```rust
   // 建议: 基于历史 variance 分布计算自适应阈值
   let adaptive_threshold = baseline_variance * 3.0;
   ```

2. **异常检测**: 添加 CSI 数据异常检测，识别并丢弃损坏帧
   ```rust
   // 检测异常: 幅度全零、相位跳变过大等
   if frame.amplitudes.iter().all(|&a| a == 0.0) {
       warn!("All-zero amplitude frame detected");
       return None;
   }
   ```

3. **持久化状态**: 支持崩溃恢复，定期保存 `node_states` 和校准状态

#### 6.3.3 功能扩展

1. **多频段支持**: 当前仅支持 2.4GHz (2437MHz)，需扩展 5GHz 支持
2. **方向估计**: 利用多天线相位差估计人体朝向
3. **活动识别**: 扩展分类器支持更多活动类型 (跌倒、坐下、站起)

#### 6.3.4 代码质量

1. **错误处理**: 部分 `unwrap()` 和 `expect()` 应改为更优雅的错误处理
   ```rust
   // 当前:
   let kp_names = ["nose", ...]; // 硬编码
   
   // 建议: 从配置加载
   let kp_names = config.keypoint_names();
   ```

2. **配置化**: 将硬编码阈值提取到配置文件
   ```rust
   // constants 区块 (行 334-344, 1159-1166 等)
   const TEMPORAL_EMA_ALPHA_DEFAULT: f64 = 0.15;
   const DEBOUNCE_FRAMES: u32 = 4;
   // 建议: 从 yaml/json 配置加载
   ```

3. **测试覆盖**: 当前测试主要集中在单元测试，建议增加集成测试覆盖：
   - 端到端 UDP → WebSocket 数据流测试
   - 长时间运行稳定性测试
   - 多节点并发压力测试

---

## 7. 附录

### 7.1 缩写词汇表

| 缩写 | 全称 | 说明 |
|------|------|------|
| CSI | Channel State Information | 信道状态信息 |
| RSSI | Received Signal Strength Indicator | 接收信号强度指示 |
| EMA | Exponential Moving Average | 指数移动平均 |
| BPM | Beats/Breaths Per Minute | 每分钟心跳/呼吸次数 |
| RVF | RuVector Format | 模型容器格式 |
| SONA | Self-Optimizing Neural Architecture | 自优化神经架构 |
| LoRA | Low-Rank Adaptation | 低秩适配 |
| HNSW | Hierarchical Navigable Small World | 层次化可导航小世界图 |
| ADR | Architecture Decision Record | 架构决策记录 |

### 7.2 相关 ADR 参考

| ADR | 描述 | 代码位置 |
|-----|------|----------|
| ADR-018 | ESP32 CSI 二进制帧格式 | 行 168-182 |
| ADR-021 | 生命体征检测管道 | `vital_signs.rs` |
| ADR-022 | 多 BSSID WiFi 扫描 | 行 54-57, 1456-1674 |
| ADR-023 | 8 阶段模型管道 | `rvf_pipeline.rs` |
| ADR-024 | 对比预训练 | 行 4144-4247 |
| ADR-039 | Edge Vitals 包格式 | 行 577-628 |
| ADR-040 | WASM 输出包格式 | 行 630-680 |
| ADR-047 | 运动平滑调优 | 行 456-470 |
| ADR-050 | 安全路径处理 | 行 2788-2816 |
| ADR-068 | 多节点状态隔离 | `NodeState` 结构 |

### 7.3 性能基准

基于代码中的基准测试 (`vital_signs::run_benchmark`):

| 指标 | 数值 |
|------|------|
| 测试帧数 | 1000 |
| 子载波数 | 56 |
| 采样率 | 20 Hz |
| 目标处理延迟 | < 50ms/帧 |
| WebSocket 广播延迟 | < 10ms |

---

*文档结束*
