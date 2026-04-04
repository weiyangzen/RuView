# wifi-densepose-sensing-server Cargo.toml 研究文档

## 1. 场景与职责

### 1.1 定位
`wifi-densepose-sensing-server` 是 WiFi-DensePose Rust 项目中的**核心服务端 crate**，负责：
- 接收 ESP32 设备通过 UDP 发送的 CSI (Channel State Information) 帧数据
- 处理 WiFi 信号以检测人体姿态、生命体征（呼吸率、心率）
- 提供 WebSocket 实时数据流和 REST API 供前端 UI 消费
- 支持模型训练、数据录制和 RVF (RuVector Format) 模型容器管理

### 1.2 运行模式
- **ESP32 模式**: 监听 UDP 5005 端口接收 CSI 二进制帧 (magic: 0xC511_0001)
- **Windows WiFi 模式**: 通过 `netsh wlan` 扫描多 BSSID 信号
- **模拟模式**: 生成合成 CSI 数据用于测试
- **训练模式**: 加载数据集训练姿态估计模型

### 1.3 关键特性
- 多节点部署支持（多 ESP32 设备）
- 实时生命体征检测（呼吸率 6-30 BPM，心率 40-120 BPM）
- 17 关键点 COCO 姿态估计
- 多人体检测（支持 1-3 人）
- 自适应分类器（环境特定阈值学习）
- Kalman 跟踪器稳定人体 ID
- 多静态融合 (Multistatic Fusion) 提升 SNR

---

## 2. 功能点目的

### 2.1 依赖项功能映射

| 依赖 | 版本 | 用途 |
|------|------|------|
| `axum` | workspace (0.7) | Web 框架，提供 HTTP/WebSocket 服务 |
| `tower-http` | 0.5 | 静态文件服务、CORS、响应头设置 |
| `tokio` | workspace (1.35) | 异步运行时，UDP/TCP/进程管理 |
| `futures-util` | 0.3 | 异步流工具 |
| `serde`/`serde_json` | workspace | JSON 序列化/反序列化 |
| `tracing`/`tracing-subscriber` | workspace | 结构化日志 |
| `chrono` | 0.4 | 时间戳处理 |
| `clap` | workspace (4.4) | CLI 参数解析 |
| `wifi-densepose-wifiscan` | 0.3.0 (path) | 多 BSSID WiFi 扫描管道 (ADR-022) |
| `wifi-densepose-signal` | 0.3.0 (path) | 信号处理、Kalman 跟踪、多静态融合 |

### 2.2 二进制与库目标

```toml
[lib]
name = "wifi_densepose_sensing_server"
path = "src/lib.rs"

[[bin]]
name = "sensing-server"
path = "src/main.rs"
```

- **库目标**: 暴露 `vital_signs`, `rvf_container`, `graph_transformer` 等模块供其他 crate 使用
- **二进制目标**: `sensing-server` 可执行文件，完整服务端实现

---

## 3. 具体技术实现

### 3.1 ESP32 CSI 帧协议 (ADR-018)

**帧头结构 (20 bytes)**:
```
[0..3]   magic: u32 LE = 0xC511_0001
[4]      node_id: u8
[5]      n_antennas: u8
[6]      n_subcarriers: u8
[8..9]   freq_mhz: u16 LE
[10..13] sequence: u32 LE
[14]     rssi: i8
[15]     noise_floor: i8
[18..19] reserved
[20..]   I/Q data pairs (i8, q8)
```

**解析实现**: `src/main.rs:684-745` (`parse_esp32_frame`)

### 3.2 生命体征检测算法

**呼吸率检测** (`src/vital_signs.rs`):
- 频段: 0.1-0.5 Hz (6-30 BPM)
- 方法: Goertzel 算法在呼吸频段进行功率谱分析
- 最小样本: 40 帧 (~2s @ 20Hz)
- 带通滤波: 窗口 sinc FIR 滤波器

**心率检测**:
- 频段: 0.667-2.0 Hz (40-120 BPM)
- 特征: 子载波间相位方差（对亚毫米级位移敏感）
- 最小样本: 30 帧 (~1.5s @ 20Hz)

**信号质量评估**:
- 基于幅度变异系数 (CV) 和 SNR
- 填充因子加权（缓冲区填充程度）

### 3.3 RVF 容器格式 (RuVector Format)

**文件结构** (`src/rvf_container.rs`):
```
[Segment Header 64 bytes][Payload][Padding to 64-byte boundary]
```

**段类型**:
- `0x01` SEG_VEC: 模型权重 (f32 LE)
- `0x05` SEG_MANIFEST: 模型元数据 (JSON)
- `0x06` SEG_QUANT: 量化信息
- `0x07` SEG_META: 任意元数据
- `0x0A` SEG_WITNESS: 训练证明
- `0x0B` SEG_PROFILE: 生命体征配置
- `0x0C` SEG_EMBED: 对比学习嵌入配置 (ADR-024)
- `0x0D` SEG_LORA: LoRA 适配器权重

**完整性校验**: CRC32 (IEEE 802.3 多项式 0xEDB88320)

### 3.4 姿态估计流水线

**Graph Transformer** (`src/graph_transformer.rs`):
```
CSI Features [n_antenna_pairs, n_subcarriers=56]
    ↓
CSI Embedding Linear (56 → d_model=64)
    ↓
Cross-Attention (keypoint_queries × CSI embedded)
    ↓
GNN Stack (n_gnn_layers=2, BodyGraph COCO-17)
    ↓
Regression Heads (xyz_head + conf_head)
    ↓
PoseOutput: 17 keypoints (x, y, z, confidence)
```

**关键数据结构**:
- `COCO_KEYPOINT_NAMES`: ["nose", "left_eye", "right_eye", ...]
- `COCO_EDGES`: 16 条解剖学边连接 17 个关键点
- `BodyGraph`: 对称归一化邻接矩阵 D^{-1/2} A D^{-1/2}

### 3.5 训练系统

**6 项复合损失** (`src/trainer.rs`):
```rust
LossComponents {
    keypoint: f32,      // 关键点 MSE
    body_part: f32,     // 身体部位分类交叉熵
    uv: f32,            // UV 坐标 L1 损失
    temporal: f32,      // 时序一致性
    edge: f32,          // 骨骼长度约束
    symmetry: f32,      // 左右对称性
    contrastive: f32,   // 对比学习 (InfoNCE)
}
```

**优化器**: SGD with Momentum + Weight Decay + Cosine Annealing LR

**梯度估计**: 中心差分法 (无需自动微分框架)
```rust
grad[i] = (f(x + eps) - f(x - eps)) / (2 * eps)
```

### 3.6 多节点融合

**Multistatic Fusion** (`src/multistatic_bridge.rs`):
- 将多 ESP32 节点的 CSI 帧转换为 `MultiBandCsiFrame`
- 使用 `MultistaticFuser` 进行注意力加权融合
- 回退策略: 融合失败时使用单节点最大人数

**Field Model** (`src/field_bridge.rs`):
- SVD 特征值分解估计房间占用人数
- 微扰能量阈值: >12.0 (2人), >25.0 (3人)
- 校准状态机: Collecting → Fresh → Stale

### 3.7 跟踪系统

**Kalman 跟踪器** (`src/tracker_bridge.rs`):
- 将检测到的 PersonDetection 与现有轨迹匹配
- Mahalanobis 距离门控 (阈值 9.0)
- 轨迹生命周期: Tentative → Active → Lost → Terminated
- 稳定 ID 保持跨帧一致性

---

## 4. 关键代码路径与文件引用

### 4.1 核心模块结构

```
src/
├── lib.rs                    # 库入口，暴露公共模块
├── main.rs                   # 服务端主程序 (~3000 行)
│   ├── CLI 参数解析 (Args struct)
│   ├── ESP32 UDP 接收循环
│   ├── Windows WiFi 扫描任务
│   ├── WebSocket 处理器
│   └── REST API 端点
├── vital_signs.rs            # 生命体征检测 (~774 行)
│   ├── VitalSignDetector
│   ├── FFT 实现 (radix-2 DIT)
│   └── 带通滤波器
├── rvf_container.rs          # RVF 容器基础 (~1000+ 行)
│   ├── RvfBuilder
│   ├── RvfReader
│   └── CRC32 校验
├── rvf_pipeline.rs           # RVF 扩展管道 (~1000+ 行)
│   ├── RvfModelBuilder
│   ├── ProgressiveLoader (Layer A/B/C)
│   └── HnswIndex / OverlayGraph
├── graph_transformer.rs      # 姿态估计模型 (~865 行)
│   ├── CsiToPoseTransformer
│   ├── CrossAttention
│   └── GnnStack
├── trainer.rs                # 训练循环 (~1000+ 行)
│   ├── Trainer
│   ├── SgdOptimizer
│   └── 6-term loss functions
├── training_api.rs           # 训练 REST API (~1000+ 行)
├── dataset.rs                # 数据集加载器 (~850 行)
│   ├── MmFiDataset (56 subcarriers)
│   └── WiPoseDataset (30→56)
├── embedding.rs              # 对比学习嵌入 (~1000+ 行)
│   ├── ProjectionHead
│   ├── CsiAugmenter
│   └── InfoNCE loss
├── tracker_bridge.rs         # Kalman 跟踪桥接 (~409 行)
├── field_bridge.rs           # 场模型桥接 (~161 行)
├── multistatic_bridge.rs     # 多静态融合桥接 (~264 行)
├── adaptive_classifier.rs    # 自适应分类器 (~521 行)
├── recording.rs              # 数据录制 API (~486 行)
├── sona.rs                   # SONA 环境适应
├── sparse_inference.rs       # 稀疏推理
└── model_manager.rs          # 模型管理
```

### 4.2 关键常量

```rust
// 生命体征频段
const BREATHING_MIN_HZ: f64 = 0.1;   // 6 BPM
const BREATHING_MAX_HZ: f64 = 0.5;   // 30 BPM
const HEARTBEAT_MIN_HZ: f64 = 0.667; // 40 BPM
const HEARTBEAT_MAX_HZ: f64 = 2.0;   // 120 BPM

// EMA 平滑参数
const TEMPORAL_EMA_ALPHA_DEFAULT: f64 = 0.15;
const MOTION_EMA_ALPHA: f64 = 0.15;
const BASELINE_EMA_ALPHA: f64 = 0.003;

// 滞后阈值 (人数检测)
const DEBOUNCE_FRAMES: u32 = 4;

// RVF 格式
const SEGMENT_MAGIC: u32 = 0x5256_4653; // "RVFS"
const SEGMENT_ALIGNMENT: usize = 64;
```

### 4.3 测试覆盖

**单元测试** (内联于各模块):
- `vital_signs.rs`: FFT、滤波器、检测器状态
- `rvf_container.rs`: 段序列化、CRC 校验
- `graph_transformer.rs`: 注意力输出形状、GNN 传播
- `trainer.rs`: 损失函数、优化器步进、学习率调度

**集成测试** (`tests/`):
- `vital_signs_test.rs`: 645 行，合成信号测试
- `rvf_container_test.rs`: 556 行，大负载 (>10MB) 测试
- `multi_node_test.rs`: 多节点融合测试

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| Crate | 路径 | 用途 |
|-------|------|------|
| `wifi-densepose-wifiscan` | `../wifi-densepose-wifiscan` | ADR-022 多 BSSID 扫描 |
| `wifi-densepose-signal` | `../wifi-densepose-signal` | Kalman 跟踪、场模型、多静态融合 |

### 5.2 外部 crates.io 依赖

**Web 服务**:
- `axum` 0.7: HTTP 路由、WebSocket 升级、提取器
- `tower-http` 0.5: `ServeDir` 静态文件、`SetResponseHeaderLayer`

**异步**:
- `tokio` 1.35: UDP socket、spawn_blocking、interval、broadcast channel
- `futures-util` 0.3: WebSocket 消息流处理

**序列化**:
- `serde` 1.0: 派生宏 `Serialize`/`Deserialize`
- `serde_json` 1.0: JSON 行格式 (JSONL)

**时间**:
- `chrono` 0.4: RFC3339 时间戳、UTC 转换

**CLI**:
- `clap` 4.4: 派生宏 `Parser`，支持 `env = "VAR"`

### 5.3 系统依赖

**Windows**:
- `netsh wlan show interfaces`: 获取当前连接 RSSI
- `netsh wlan show networks mode=bssid`: 多 BSSID 扫描

**网络**:
- UDP 端口 5005 (ESP32 CSI 数据)
- TCP 端口 8080 (HTTP API)
- TCP 端口 8765 (WebSocket)

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| **CRC32 碰撞** | 数据完整性误判 | 使用加密安全哈希 (SHA-256) 替代 |
| **浮点精度** | f32/f64 混用导致误差 | 统一使用 f32 进行推理 |
| **内存增长** | frame_history 无界 | 固定容量 VecDeque (100 帧) |
| **UDP 丢包** | CSI 帧丢失 | 序列号检测、应用层重传 |
| **多节点时钟漂移** | 融合时序错误 | 使用单调时钟 Instant，相对时间戳 |

### 6.2 边界条件

**最小运行要求**:
- 呼吸检测: ≥40 帧 @ 20Hz (~2秒数据)
- 心率检测: ≥30 帧 @ 20Hz (~1.5秒数据)
- 姿态估计: ≥1 个 ESP32 节点，≥52 个子载波

**性能边界**:
- 目标帧率: 10 FPS (tick_ms = 100)
- 最大节点数: 未硬性限制，建议 ≤8
- 最大人数: 3 人 (单 ESP32)，更多需要多节点

### 6.3 改进建议

**高优先级**:
1. **量化支持**: 当前仅 FP32，需 INT8 量化减少模型体积 4x
2. **HNSW 索引**: 当前暴力搜索，需近似最近邻加速
3. **模型热加载**: RVF 加载需重启，应支持运行时切换

**中优先级**:
4. **分布式融合**: 多节点跨网络部署时的时钟同步
5. **自适应采样**: 根据信号质量动态调整帧率
6. **增量训练**: 支持在线学习新环境

**低优先级**:
7. **WASM 边缘推理**: 将部分计算下沉到 ESP32
8. **GPU 加速**: 使用 candle-core 进行 CUDA 推理

### 6.4 架构债务

1. **main.rs 过大** (~3000 行): 应将 REST 端点拆分到子模块
2. **特征耦合**: `main.rs` 中 `#[cfg(windows)]` 代码应隔离到平台模块
3. **错误处理**: 多处使用 `unwrap_or_default()` 静默失败，应使用 `Result` 传播
4. **配置硬编码**: 频段阈值、EMA alpha 等应外置到配置文件

---

## 7. 附录

### 7.1 CLI 参数

```bash
sensing-server \
  --http-port 8080 \
  --ws-port 8765 \
  --udp-port 5005 \
  --ui-path ../../ui \
  --tick-ms 100 \
  --bind-addr 127.0.0.1 \
  --source auto|wifi|esp32|simulate \
  --model path/to/model.rvf \
  --progressive \
  --train \
  --dataset path/to/data \
  --epochs 100
```

### 7.2 REST API 端点

**健康检查**:
- `GET /health` - 服务状态
- `GET /health/live` - Kubernetes liveness
- `GET /health/ready` - Kubernetes readiness
- `GET /health/system` - 组件健康详情

**感知数据**:
- `GET /api/v1/latest` - 最新感知更新
- `GET /api/v1/pose/current` - 当前姿态估计
- `GET /api/v1/pose/stats` - 检测统计
- `WS /ws/sensing` - 实时感知流
- `WS /ws/pose` - 实时姿态流

**模型管理**:
- `GET /api/v1/models` - 列出模型
- `POST /api/v1/models/load` - 加载模型
- `POST /api/v1/models/unload` - 卸载模型
- `DELETE /api/v1/models/:id` - 删除模型

**训练**:
- `POST /api/v1/train/start` - 开始训练
- `POST /api/v1/train/stop` - 停止训练
- `GET /api/v1/train/status` - 训练状态
- `WS /ws/train/progress` - 训练进度流

**录制**:
- `POST /api/v1/recording/start` - 开始录制
- `POST /api/v1/recording/stop` - 停止录制
- `GET /api/v1/recording/list` - 列出录制
- `GET /api/v1/recording/download/:id` - 下载录制

### 7.3 版本历史

- **0.3.0**: 当前版本，支持多节点、多静态融合、对比学习预训练
- 工作区版本统一由 `workspace.package.version` 管理
