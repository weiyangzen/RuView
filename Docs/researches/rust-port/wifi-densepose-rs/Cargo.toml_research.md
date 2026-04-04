# Cargo.toml 研究文档: rust-port/wifi-densepose-rs

> **研究对象**: `rust-port/wifi-densepose-rs/Cargo.toml`  
> **项目**: WiFi-DensePose Rust 移植版  
> **版本**: 0.3.0  
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 文件定位

`rust-port/wifi-densepose-rs/Cargo.toml` 是整个 WiFi-DensePose Rust 项目的**工作区根配置（Workspace Root）**，它定义了一个包含 16 个成员 crate 的大型 Rust 工作区。该文件位于项目根目录 `rust-port/wifi-densepose-rs/` 下，是所有子 crate 构建和依赖管理的中心枢纽。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **工作区管理** | 定义 16 个成员 crate，协调跨 crate 的依赖关系 |
| **依赖集中管理** | 通过 `[workspace.dependencies]` 统一声明 60+ 个外部依赖版本 |
| **构建配置** | 定义 `release`、`release-with-debug`、`bench` 三种构建配置文件 |
| **元数据管理** | 统一声明项目版本、作者、许可证、仓库地址等信息 |
| **WASM 边缘支持** | 通过 `exclude` 机制隔离 `wasm32-unknown-unknown` 目标 crate |

### 1.3 项目架构

```
wifi-densepose-rs (Workspace Root)
├── crates/
│   ├── wifi-densepose-core          # 核心类型与 trait
│   ├── wifi-densepose-signal        # CSI 信号处理
│   ├── wifi-densepose-nn            # 神经网络推理
│   ├── wifi-densepose-api           # REST API
│   ├── wifi-densepose-db            # 数据库层
│   ├── wifi-densepose-config        # 配置管理
│   ├── wifi-densepose-hardware      # 硬件接口 (ESP32, Intel 5300)
│   ├── wifi-densepose-wasm          # WASM 绑定
│   ├── wifi-densepose-mat           # 大规模伤亡评估工具
│   ├── wifi-densepose-train         # 训练管道
│   ├── wifi-densepose-sensing-server # 感知服务器
│   ├── wifi-densepose-wifiscan      # WiFi 扫描
│   ├── wifi-densepose-vitals        # 生命体征提取
│   ├── wifi-densepose-ruvector      # RuVector 集成层
│   ├── wifi-densepose-desktop       # Tauri 桌面应用
│   └── wifi-densepose-wasm-edge     # WASM 边缘部署 (排除在工作区外)
├── patches/ruvector-crv/            # ruvector-crv 补丁
└── Cargo.toml (本文件)
```

---

## 2. 功能点目的

### 2.1 工作区成员定义

```toml
[workspace]
resolver = "2"
members = [
    "crates/wifi-densepose-core",
    "crates/wifi-densepose-signal",
    "crates/wifi-densepose-nn",
    "crates/wifi-densepose-api",
    "crates/wifi-densepose-db",
    "crates/wifi-densepose-config",
    "crates/wifi-densepose-hardware",
    "crates/wifi-densepose-wasm",
    "crates/wifi-densepose-cli",
    "crates/wifi-densepose-mat",
    "crates/wifi-densepose-train",
    "crates/wifi-densepose-sensing-server",
    "crates/wifi-densepose-wifiscan",
    "crates/wifi-densepose-vitals",
    "crates/wifi-densepose-ruvector",
    "crates/wifi-densepose-desktop",
]
```

**设计意图**:
- 采用 **Domain-Driven Design (DDD)** 架构，每个 crate 对应一个限界上下文
- 通过工作区共享依赖版本，避免版本冲突
- 支持独立编译和测试各个模块

### 2.2 WASM 边缘部署隔离

```toml
# ADR-040: WASM edge crate targets wasm32-unknown-unknown (no_std),
# excluded from workspace to avoid breaking `cargo test --workspace`.
exclude = [
    "crates/wifi-densepose-wasm-edge",
]
```

**技术决策 (ADR-040)**:
- `wifi-densepose-wasm-edge` 目标平台为 `wasm32-unknown-unknown`，使用 `no_std`
- 排除在工作区外以防止 `cargo test --workspace` 失败
- 独立构建命令: `cargo build -p wifi-densepose-wasm-edge --target wasm32-unknown-unknown --release`

### 2.3 统一依赖管理

工作区通过 `[workspace.dependencies]` 集中管理 60+ 个依赖项，分为以下类别:

#### 2.3.1 核心工具依赖
| 依赖 | 版本 | 用途 |
|------|------|------|
| `thiserror` | 1.0 | 错误处理宏 |
| `anyhow` | 1.0 | 通用错误处理 |
| `serde` | 1.0 | 序列化/反序列化 |
| `tokio` | 1.35 | 异步运行时 |
| `tracing` | 0.1 | 结构化日志 |

#### 2.3.2 信号处理依赖
| 依赖 | 版本 | 用途 |
|------|------|------|
| `ndarray` | 0.15 | N 维数组 |
| `ndarray-linalg` | 0.16 | 线性代数 (BLAS) |
| `rustfft` | 6.1 | FFT 变换 |
| `num-complex` | 0.4 | 复数运算 |

#### 2.3.3 神经网络依赖
| 依赖 | 版本 | 用途 |
|------|------|------|
| `tch` | 0.14 | PyTorch 绑定 |
| `ort` | 2.0.0-rc.11 | ONNX Runtime |
| `candle-core` | 0.4 | Candle 推理框架 |

#### 2.3.4 Web 框架依赖
| 依赖 | 版本 | 用途 |
|------|------|------|
| `axum` | 0.7 | Web 框架 |
| `tower` | 0.4 | 中间件堆栈 |
| `tower-http` | 0.5 | HTTP 中间件 |

#### 2.3.5 数据库依赖
| 依赖 | 版本 | 用途 |
|------|------|------|
| `sqlx` | 0.7 | 异步 SQL |
| `redis` | 0.24 | 缓存 |

### 2.4 RuVector 生态系统集成

```toml
# ruvector integration (published on crates.io)
ruvector-mincut = "2.0.4"
ruvector-attn-mincut = "2.0.4"
ruvector-temporal-tensor = "2.0.4"
ruvector-solver = "2.0.4"
ruvector-attention = "2.0.4"
ruvector-crv = "0.1.1"
ruvector-gnn = { version = "2.0.5", default-features = false }
```

**功能说明**:
- `ruvector-mincut`: 子多项式时间最小割算法
- `ruvector-attn-mincut`: 注意力引导的最小割
- `ruvector-temporal-tensor`: 时序张量压缩
- `ruvector-solver`: 稀疏求解器
- `ruvector-attention`: 注意力机制实现
- `ruvector-crv`: 持续表示验证
- `ruvector-gnn`: 图神经网络

### 2.5 Midstreamer 集成

```toml
# midstreamer integration (published on crates.io)
midstreamer-quic = "0.1.0"
midstreamer-scheduler = "0.1.0"
midstreamer-temporal-compare = "0.1.0"
midstreamer-attractor = "0.1.0"
```

**功能说明**:
- `midstreamer-quic`: QUIC 传输协议 (ADR-032a)
- `midstreamer-scheduler`: 实时 TDM 调度
- `midstreamer-temporal-compare`: 时序比较
- `midstreamer-attractor`: 吸引子漂移检测

### 2.6 构建配置优化

```toml
[profile.release]
lto = true              # 启用链接时优化
codegen-units = 1       # 单代码生成单元，最大化优化
panic = "abort"         # 恐慌时直接终止，减少二进制大小
strip = true            # 剥离符号
opt-level = 3           # 最高优化级别

[profile.release-with-debug]
inherits = "release"
debug = true            # 保留调试信息
strip = false           # 不剥离符号

[profile.bench]
inherits = "release"
debug = true            # 基准测试保留调试信息
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 核心类型定义 (wifi-densepose-core)

```rust
// crates/wifi-densepose-core/src/types.rs

/// CSI 帧数据结构
pub struct CsiFrame {
    pub id: FrameId,
    pub metadata: CsiMetadata,
    pub data: Array2<Complex64>,        // [spatial_streams, subcarriers]
    pub amplitude: Array2<f64>,
    pub phase: Array2<f64>,
}

/// 处理后的信号
pub struct ProcessedSignal {
    pub source_frame_ids: Vec<FrameId>,
    pub timestamp: Timestamp,
    pub amplitude_tensor: Array3<f32>,  // [time_steps, spatial_streams, subcarriers]
    pub phase_tensor: Array3<f32>,
    pub features: SignalFeatures,
    pub device_id: DeviceId,
}

/// 姿态估计结果
pub struct PoseEstimate {
    pub id: FrameId,
    pub timestamp: Timestamp,
    pub source_signal_ids: Vec<FrameId>,
    pub persons: Vec<PersonPose>,
    pub confidence: Confidence,
    pub latency_ms: f32,
    pub model_version: String,
}

/// 人体关键点 (COCO 格式，17 个关键点)
pub struct Keypoint {
    pub keypoint_type: KeypointType,  // Nose, LeftEye, RightEye, ..., RightAnkle
    pub x: f32,
    pub y: f32,
    pub z: Option<f32>,
    pub confidence: Confidence,
}
```

#### 3.1.2 核心 Trait 定义

```rust
// crates/wifi-densepose-core/src/traits.rs

/// 信号处理器 Trait
pub trait SignalProcessor: Send + Sync {
    fn config(&self) -> &SignalProcessorConfig;
    fn set_config(&mut self, config: SignalProcessorConfig) -> Result<(), SignalError>;
    fn push_frame(&mut self, frame: CsiFrame) -> Result<(), SignalError>;
    fn try_process(&mut self) -> Result<Option<ProcessedSignal>, SignalError>;
    fn force_process(&mut self) -> Result<ProcessedSignal, SignalError>;
    fn buffered_frame_count(&self) -> usize;
    fn clear_buffer(&mut self);
    fn reset(&mut self);
}

/// 神经网络推理 Trait
pub trait NeuralInference: Send + Sync {
    fn config(&self) -> &InferenceConfig;
    fn is_ready(&self) -> bool;
    fn model_version(&self) -> &str;
    fn load_model(&mut self) -> Result<(), InferenceError>;
    fn unload_model(&mut self);
    fn infer(&self, signal: &ProcessedSignal) -> Result<PoseEstimate, InferenceError>;
    fn infer_batch(&self, signals: &[ProcessedSignal]) -> Result<Vec<PoseEstimate>, InferenceError>;
    fn warmup(&mut self) -> Result<(), InferenceError>;
    fn stats(&self) -> InferenceStats;
}

/// 数据存储 Trait
pub trait DataStore: Send + Sync {
    fn is_connected(&self) -> bool;
    fn store_csi_frame(&self, frame: &CsiFrame) -> Result<(), StorageError>;
    fn get_csi_frame(&self, id: &FrameId) -> Result<CsiFrame, StorageError>;
    fn query_csi_frames(&self, options: &QueryOptions) -> Result<Vec<CsiFrame>, StorageError>;
    fn store_pose_estimate(&self, estimate: &PoseEstimate) -> Result<(), StorageError>;
    fn get_pose_estimate(&self, id: &FrameId) -> Result<PoseEstimate, StorageError>;
    fn query_pose_estimates(&self, options: &QueryOptions) -> Result<Vec<PoseEstimate>, StorageError>;
    fn get_recent_estimates(&self, count: usize) -> Result<Vec<PoseEstimate>, StorageError>;
    fn delete_csi_frames_before(&self, timestamp: &Timestamp) -> Result<u64, StorageError>;
    fn delete_pose_estimates_before(&self, timestamp: &Timestamp) -> Result<u64, StorageError>;
    fn stats(&self) -> StorageStats;
}
```

### 3.2 关键流程

#### 3.2.1 CSI 数据处理流程

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   CSI Frame     │────▶│  Signal Processor │────▶│ ProcessedSignal │
│  (Raw Data)     │     │                  │     │  (Features)     │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │ 1. Phase Unwrapping  │
                    │ 2. Noise Filtering   │
                    │ 3. Amplitude Norm    │
                    │ 4. Feature Extraction│
                    └──────────────────────┘
```

#### 3.2.2 姿态估计推理流程

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ ProcessedSignal │────▶│  NeuralInference │────▶│  PoseEstimate   │
│  (Features)     │     │   (ONNX/tch/     │     │  (Keypoints)    │
└─────────────────┘     │    Candle)       │     └─────────────────┘
                        └──────────────────┘
```

#### 3.2.3 MAT (大规模伤亡评估) 流程

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   CSI Data      │────▶│ DetectionPipeline │────▶│ VitalSigns      │
│  (Amplitude/    │     │                  │     │  (Breathing/    │
│   Phase)        │     │ 1. Breathing Det │     │   Heartbeat/    │
└─────────────────┘     │ 2. Heartbeat Det │     │   Movement)     │
                        │ 3. Movement Det  │     └─────────────────┘
                        └──────────────────┘              │
                                                          ▼
                        ┌──────────────────┐     ┌─────────────────┐
                        │  AlertDispatcher │◀────│  Ensemble Class │
                        │                  │     │  (Confidence)   │
                        └──────────────────┘     └─────────────────┘
```

### 3.3 协议与接口

#### 3.3.1 硬件接口协议

- **ESP32**: 串口数据解析，支持 ESP-IDF CSI 数据格式
- **Intel 5300**: CSI Tool 日志解析
- **Atheros**: 兼容 CSI 数据格式
- **Linux WiFi**: 商品级 WiFi 感知 (ADR-013)

#### 3.3.2 网络协议

- **QUIC**: 通过 `midstreamer-quic` 实现 (ADR-032a)
- **WebSocket**: 实时数据流传输
- **REST API**: Axum 框架提供 HTTP 接口

#### 3.3.3 序列化协议

- **JSON**: 通用数据交换
- **YAML**: 配置文件
- **CSV**: 日志记录
- **NPY**: NumPy 数组数据加载

---

## 4. 关键代码路径与文件引用

### 4.1 核心 Crate 文件映射

| Crate | 关键文件 | 功能 |
|-------|----------|------|
| **wifi-densepose-core** | `src/types.rs` | CSI 帧、姿态估计类型定义 |
| | `src/traits.rs` | SignalProcessor、NeuralInference、DataStore trait |
| | `src/error.rs` | 统一错误类型 (CoreError、SignalError、InferenceError、StorageError) |
| | `src/utils.rs` | 相位展开、归一化、SNR 计算等工具函数 |
| **wifi-densepose-signal** | `src/csi_processor.rs` | CSI 数据预处理 |
| | `src/phase_sanitizer.rs` | 相位清洗与展开 |
| | `src/features.rs` | 特征提取 |
| | `src/motion.rs` | 运动检测 |
| **wifi-densepose-nn** | `src/inference.rs` | 推理引擎 |
| | `src/onnx.rs` | ONNX Runtime 后端 |
| | `src/densepose.rs` | DensePose 头实现 |
| | `src/translator.rs` | CSI 到视觉特征转换 |
| **wifi-densepose-mat** | `src/lib.rs` | DisasterResponse 协调器 |
| | `src/detection/` | 呼吸、心跳、运动检测 |
| | `src/localization/` | 三角测量、深度估计 |
| | `src/alerting/` | 警报生成与分发 |
| **wifi-densepose-cli** | `src/main.rs` | CLI 入口 |
| | `src/mat.rs` | MAT 命令执行 |

### 4.2 构建脚本

| 文件 | 用途 |
|------|------|
| `crates/wifi-densepose-desktop/build.rs` | Tauri v2 桌面应用构建脚本 |

### 4.3 测试文件

| 文件 | 测试内容 |
|------|----------|
| `crates/wifi-densepose-signal/tests/validation_test.rs` | 信号处理验证测试 |
| `crates/wifi-densepose-mat/tests/integration_adr001.rs` | ADR-001 集成测试 |
| `crates/wifi-densepose-sensing-server/tests/multi_node_test.rs` | 多节点测试 |
| `crates/wifi-densepose-sensing-server/tests/vital_signs_test.rs` | 生命体征测试 |

### 4.4 基准测试

| 文件 | 测试内容 |
|------|----------|
| `crates/wifi-densepose-signal/benches/signal_bench.rs` | 信号处理性能基准 |
| `crates/wifi-densepose-nn/benches/inference_bench.rs` | 推理性能基准 |
| `crates/wifi-densepose-mat/benches/detection_bench.rs` | 检测性能基准 |
| `crates/wifi-densepose-train/benches/training_bench.rs` | 训练性能基准 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖分类

```
┌─────────────────────────────────────────────────────────────────┐
│                    外部依赖架构图                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   核心工具    │  │   信号处理    │  │   神经网络    │          │
│  │              │  │              │  │              │          │
│  │ • thiserror  │  │ • ndarray    │  │ • tch        │          │
│  │ • anyhow     │  │ • rustfft    │  │ • ort        │          │
│  │ • serde      │  │ • num-complex│  │ • candle-*   │          │
│  │ • tokio      │  │ • ndarray-   │  │              │          │
│  │ • tracing    │  │   linalg     │  │              │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Web 框架    │  │   数据库      │  │   RuVector    │          │
│  │              │  │              │  │   生态系统    │          │
│  │ • axum       │  │ • sqlx       │  │              │          │
│  │ • tower      │  │ • redis      │  │ • mincut     │          │
│  │ • tower-http │  │              │  │ • attention  │          │
│  │ • hyper      │  │              │  │ • solver     │          │
│  └──────────────┘  └──────────────┘  │ • gnn        │          │
│                                      └──────────────┘          │
│  ┌──────────────┐  ┌──────────────┐                             │
│  │   Midstreamer │  │   硬件接口    │                             │
│  │   生态系统    │  │              │                             │
│  │              │  │ • serialport │                             │
│  │ • quic       │  │ • pcap       │                             │
│  │ • scheduler  │  │              │                             │
│  │ • temporal   │  │              │                             │
│  └──────────────┘  └──────────────┘                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 内部 Crate 依赖关系

```
wifi-densepose-core (基础层)
    ↑
    ├── wifi-densepose-signal ──→ ruvector-*
    │       ↑
    │       ├── wifi-densepose-nn ──→ ort/tch/candle
    │       │
    │       ├── wifi-densepose-mat ──→ axum (API)
    │       │       ↑
    │       │       └── wifi-densepose-cli
    │       │
    │       ├── wifi-densepose-train
    │       │
    │       └── wifi-densepose-vitals
    │
    ├── wifi-densepose-hardware ──→ midstreamer-*
    │
    ├── wifi-densepose-db ──→ sqlx/redis
    │
    ├── wifi-densepose-config
    │
    ├── wifi-densepose-api
    │
    ├── wifi-densepose-wasm ──→ wasm-bindgen
    │
    ├── wifi-densepose-wifiscan
    │
    ├── wifi-densepose-ruvector
    │
    └── wifi-densepose-desktop ──→ tauri
```

### 5.3 硬件交互

| 硬件 | 接口 | Crate |
|------|------|-------|
| ESP32 | 串口/UART | `wifi-densepose-hardware` |
| Intel 5300 | CSI Tool 日志 | `wifi-densepose-hardware` |
| Atheros | CSI 数据解析 | `wifi-densepose-hardware` |
| Linux WiFi | nl80211 | `wifi-densepose-hardware` |
| Windows WiFi | WlanAPI | `wifi-densepose-wifiscan` |

### 5.4 外部服务交互

| 服务 | 协议 | 用途 |
|------|------|------|
| PostgreSQL | SQL | 数据持久化 |
| Redis | RESP | 缓存 |
| Web 浏览器 | WebSocket/HTTP | 实时可视化 |
| ESP32 设备 | QUIC (ADR-032a) | 实时数据传输 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 依赖风险

| 风险 | 级别 | 说明 |
|------|------|------|
| `ort` 预发布版本 | **中** | 使用 `2.0.0-rc.11`，可能存在 API 不稳定 |
| `candle-*` 版本较旧 | **低** | 使用 0.4，新版本可能有性能改进 |
| `tch` 绑定复杂性 | **中** | PyTorch C++ API 依赖，跨平台构建复杂 |

#### 6.1.2 架构风险

| 风险 | 级别 | 说明 |
|------|------|------|
| WASM 边缘隔离 | **低** | `wifi-densepose-wasm-edge` 排除在工作区外，可能导致版本漂移 |
| 空依赖 crate | **中** | `wifi-densepose-api`、`wifi-densepose-db`、`wifi-densepose-config` 依赖为空，可能未实现 |
| 特性标志复杂性 | **低** | 多后端支持 (`onnx`/`tch-backend`/`candle-backend`) 增加测试矩阵 |

#### 6.1.3 安全风险

| 风险 | 级别 | 说明 |
|------|------|------|
| `unsafe_code = "forbid"` 未全局启用 | **低** | 仅在部分 crate 启用，建议全局统一 |
| 加密依赖 | **低** | 使用 `sha2`、`hmac`，需关注算法更新 |

### 6.2 边界条件

#### 6.2.1 构建边界

- **标准构建**: `cargo build --workspace`
- **WASM 边缘构建**: `cargo build -p wifi-densepose-wasm-edge --target wasm32-unknown-unknown --release`
- **发布构建**: `cargo build --profile release`
- **调试发布**: `cargo build --profile release-with-debug`
- **基准测试**: `cargo bench --profile bench`

#### 6.2.2 平台边界

| 平台 | 支持状态 | 备注 |
|------|----------|------|
| Linux (x86_64) | ✅ 完整支持 | 主要开发平台 |
| Linux (ARM64) | ✅ 支持 | ESP32 交叉编译 |
| macOS | ✅ 支持 | 开发平台 |
| Windows | ✅ 支持 | `wifi-densepose-wifiscan` 专门支持 |
| WASM (浏览器) | ✅ 支持 | `wifi-densepose-wasm` |
| WASM (no_std) | ✅ 支持 | `wifi-densepose-wasm-edge` |

#### 6.2.3 功能边界

```
Feature Flags:
├── wifi-densepose-core
│   ├── std (default)
│   ├── serde
│   └── async
│
├── wifi-densepose-signal
│   ├── eigenvalue (default) - 需要 BLAS
│   └── (none) - 使用对角线回退
│
├── wifi-densepose-nn
│   ├── onnx (default)
│   ├── tch-backend
│   ├── candle-backend
│   ├── cuda
│   ├── tensorrt
│   └── all-backends
│
├── wifi-densepose-mat
│   ├── std (default)
│   ├── api (default)
│   ├── ruvector (default)
│   ├── portable
│   ├── low-power
│   ├── distributed
│   └── drone
│
└── wifi-densepose-hardware
    ├── std (default)
    ├── esp32
    ├── intel5300
    └── linux-wifi
```

### 6.3 改进建议

#### 6.3.1 依赖管理改进

1. **升级 `ort` 到稳定版本**
   ```toml
   # 当前
   ort = { version = "2.0.0-rc.11" }
   # 建议
   ort = { version = "2.0" }  # 等待正式版发布
   ```

2. **统一 `chrono` 版本**
   ```toml
   # 当前在 workspace 和子 crate 中重复声明
   # 建议统一在 workspace.dependencies 中管理
   ```

3. **考虑升级 `candle-*` 到 0.5+**
   ```toml
   candle-core = "0.5"
   candle-nn = "0.5"
   ```

#### 6.3.2 架构改进

1. **完善空依赖 crate**
   - `wifi-densepose-api`: 添加 axum 依赖和路由实现
   - `wifi-densepose-db`: 添加 sqlx/redis 依赖和存储实现
   - `wifi-densepose-config`: 添加 config/envy 依赖和配置加载

2. **WASM 边缘工作区集成**
   ```toml
   # 考虑使用条件编译替代 exclude
   [workspace]
   members = [
       # ...
       "crates/wifi-densepose-wasm-edge",
   ]
   
   # 在 crate 的 Cargo.toml 中
   [target.'cfg(target_arch = "wasm32")'.dependencies]
   # no_std 依赖
   
   [target.'cfg(not(target_arch = "wasm32"))'.dependencies]
   # std 依赖
   ```

3. **添加依赖审计配置**
   ```toml
   [workspace.metadata.cargo-deny]
   # 配置 cargo-deny 进行依赖安全检查
   ```

#### 6.3.3 安全改进

1. **全局启用 `unsafe_code = "forbid"`**
   ```toml
   [workspace.lints.rust]
   unsafe_code = "forbid"
   ```

2. **添加供应链安全扫描**
   ```toml
   [workspace.metadata.cargo-vet]
   # 配置 cargo-vet 进行供应链审计
   ```

#### 6.3.4 性能改进

1. **考虑添加 `mold` 链接器支持**
   ```toml
   [workspace]
   # 在 .cargo/config.toml 中
   [target.x86_64-unknown-linux-gnu]
   linker = "clang"
   rustflags = ["-C", "link-arg=-fuse-ld=mold"]
   ```

2. **优化 `release` 配置**
   ```toml
   [profile.release]
   # 现有配置已较好，可考虑添加：
   overflow-checks = false  # 如果确定无溢出风险
   ```

#### 6.3.5 文档改进

1. **添加 workspace 级文档**
   ```toml
   [workspace.package]
   # 添加
   readme = "README.md"
   homepage = "https://wifi-densepose.ruv.net"
   ```

2. **添加 crate 分类标签**
   ```toml
   [workspace.package]
   # 现有标签较全，可考虑添加
   keywords = ["wifi", "densepose", "csi", "pose-estimation", "rust", "machine-learning"]
   ```

---

## 7. 附录

### 7.1 相关 ADR 参考

| ADR | 描述 | 相关 Crate |
|-----|------|-----------|
| ADR-001 | 架构决策记录 | 全局 |
| ADR-013 | Linux WiFi 商品级感知 | wifi-densepose-hardware |
| ADR-017 | RuVector 信号处理集成 | wifi-densepose-signal, wifi-densepose-ruvector |
| ADR-021 | ESP32 CSI 级生命体征 | wifi-densepose-vitals |
| ADR-022 | Windows WiFi 多 BSSID 扫描 | wifi-densepose-wifiscan |
| ADR-032a | Midstreamer QUIC 传输 | wifi-densepose-hardware |
| ADR-040 | WASM 边缘部署 | wifi-densepose-wasm-edge |
| ADR-050 | HMAC 安全传输 | wifi-densepose-hardware |

### 7.2 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 0.3.0 | 当前 | 16 crate 工作区，RuVector v2.0.4 集成，Midstreamer 集成 |

### 7.3 构建命令速查

```bash
# 标准构建
cargo build --workspace

# 发布构建
cargo build --workspace --release

# 测试
cargo test --workspace

# WASM 边缘构建
cargo build -p wifi-densepose-wasm-edge --target wasm32-unknown-unknown --release

# 基准测试
cargo bench --workspace

# 文档生成
cargo doc --workspace --no-deps

# 特定 crate 构建
cargo build -p wifi-densepose-mat
cargo build -p wifi-densepose-cli
```

---

*文档生成时间: 2026-04-05*  
*基于 Cargo.toml 和源代码分析*
