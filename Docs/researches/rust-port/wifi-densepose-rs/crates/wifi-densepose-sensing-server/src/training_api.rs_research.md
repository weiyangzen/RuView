# training_api.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/training_api.rs`
- **大小**: 66,505 bytes (约 1947 行)
- **所属 crate**: `wifi-densepose-sensing-server`
- **依赖模块**: `recording`, `rvf_container`

---

## 1. 场景与职责

### 1.1 核心定位
`training_api.rs` 是 WiFi-DensePose 感知服务器的**训练管道核心模块**，实现了从 CSI (Channel State Information) 数据到人体姿态估计模型的完整训练流程。该模块提供了：

1. **REST API 端点** - 用于启动/停止/监控训练任务
2. **WebSocket 实时流** - 训练进度实时推送
3. **纯 Rust 训练引擎** - 无需 PyTorch/tch 依赖的线性模型训练
4. **RVF 模型导出** - 训练完成的模型自动打包为 `.rvf` 格式

### 1.2 业务场景

| 场景 | 说明 |
|------|------|
| 监督学习训练 | 从记录的 CSI 数据训练 CSI-to-pose 映射模型 |
| 对比预训练 | 自监督对比学习预训练 (ADR-024) |
| LoRA 微调 | 环境特定的低秩适配微调 |
| 实时推理 | 加载训练好的模型进行实时姿态推断 |

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────┐
│                    Sensing Server (Axum)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │  REST API    │  │  WebSocket   │  │  Training Engine │  │
│  │  (training)  │  │  (progress)  │  │  (this file)     │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
│           │                │                   │            │
│           ▼                ▼                   ▼            │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Training Pipeline                        │  │
│  │  Data Loading → Feature Extraction → Training Loop   │  │
│  │  → Validation → Early Stopping → RVF Export          │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 REST API 端点

| 端点 | 方法 | 功能 |
|------|------|------|
| `/api/v1/train/start` | POST | 启动监督学习训练 |
| `/api/v1/train/stop` | POST | 停止当前训练 |
| `/api/v1/train/status` | GET | 获取训练状态 |
| `/api/v1/train/pretrain` | POST | 启动对比预训练 |
| `/api/v1/train/lora` | POST | 启动 LoRA 微调 |
| `/ws/train/progress` | WebSocket | 实时训练进度流 |

### 2.2 训练类型支持

#### 2.2.1 监督学习 (Supervised)
- 使用记录的 CSI 数据作为输入
- 通过信号启发式生成教师姿态目标
- 训练线性回归模型映射 CSI 特征到 COCO 17 关键点

#### 2.2.2 对比预训练 (Pretrain)
- ADR-024 实现的自监督学习
- 学习 CSI 数据的嵌入表示
- 为下游任务提供更好的初始化

#### 2.2.3 LoRA 微调 (LoRA)
- Low-Rank Adaptation 适配
- 针对特定环境（办公室/家庭/户外）微调
- 低学习率 (0.0005) 防止灾难性遗忘

### 2.3 训练流程阶段

```
Phase 1: Loading Data          → 从 .csi.jsonl 加载记录帧
       ↓
Phase 2: Extracting Features   → 特征提取与归一化
       ↓
Phase 3: Train/Val Split       → 80/20 分割
       ↓
Phase 4: Initialize Weights    → Xavier 初始化
       ↓
Phase 5: Training Loop         → Mini-batch 梯度下降
       ↓
Phase 6: Export RVF            → 导出训练好的模型
```

---

## 3. 具体技术实现

### 3.1 核心常量定义

```rust
pub const MODELS_DIR: &str = "data/models";           // 模型输出目录
const N_KEYPOINTS: usize = 17;                        // COCO 关键点数量
const DIMS_PER_KP: usize = 3;                         // 每关键点维度 (x,y,z)
const N_TARGETS: usize = N_KEYPOINTS * DIMS_PER_KP;   // 51 (17×3)
const DEFAULT_N_SUB: usize = 56;                      // 默认子载波数
const VARIANCE_WINDOW: usize = 10;                    // 方差计算窗口
const N_FREQ_BANDS: usize = 9;                        // Goertzel 频段数
const N_GLOBAL_FEATURES: usize = 3;                   // 全局特征数
```

### 3.2 配置数据结构

#### TrainingConfig
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TrainingConfig {
    pub epochs: u32,                    // 默认: 100
    pub batch_size: u32,                // 默认: 8
    pub learning_rate: f64,             // 默认: 0.001
    pub weight_decay: f64,              // 默认: 1e-4 (L2 正则化)
    pub early_stopping_patience: u32,   // 默认: 20
    pub warmup_epochs: u32,             // 默认: 5
    pub pretrained_rvf: Option<String>, // 预训练模型路径
    pub lora_profile: Option<String>,   // LoRA 配置名
}
```

#### TrainingStatus
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TrainingStatus {
    pub active: bool,              // 是否正在训练
    pub epoch: u32,                // 当前 epoch
    pub total_epochs: u32,         // 总 epoch 数
    pub train_loss: f64,           // 训练损失
    pub val_pck: f64,              // 验证 PCK@0.2
    pub val_oks: f64,              // 验证 OKS (近似)
    pub lr: f64,                   // 当前学习率
    pub best_pck: f64,             // 最佳 PCK
    pub best_epoch: u32,           // 最佳 epoch
    pub patience_remaining: u32,   // 早停剩余耐心
    pub eta_secs: Option<u64>,     // 预计完成时间
    pub phase: String,             // 当前阶段
}
```

### 3.3 特征提取实现

#### 特征维度计算
```rust
fn feature_dim(n_sub: usize) -> usize {
    // 子载波幅度 + 方差 + 时序梯度 + Goertzel 频段 + 全局标量
    n_sub + n_sub + n_sub + N_FREQ_BANDS + N_GLOBAL_FEATURES
}
// 56 子载波时: 56 + 56 + 56 + 9 + 3 = 180 维特征
```

#### Goertzel 算法实现
```rust
fn goertzel_power(signal: &[f64], freq_norm: f64) -> f64 {
    let n = signal.len();
    let coeff = 2.0 * (2.0 * std::f64::consts::PI * freq_norm).cos();
    let mut s0 = 0.0f64;
    let mut s1 = 0.0f64;
    let mut s2;
    for &x in signal {
        s2 = s1;
        s1 = s0;
        s0 = x + coeff * s1 - s2;
    }
    let power = s0 * s0 + s1 * s1 - coeff * s0 * s1;
    (power / (n as f64)).max(0.0)
}
```

#### 特征提取流程 (extract_features_for_frame)
1. **原始子载波幅度** (n_sub 维)
2. **滑动窗口方差** (n_sub 维) - 计算每个子载波在窗口内的方差
3. **时序梯度** (n_sub 维) - 与前一帧的绝对差值
4. **Goertzel 频段功率** (9 维) - 0.1, 0.15, 0.2, 0.3, 0.4, 0.5, 1.0, 2.0, 3.0 Hz
5. **全局标量特征** (3 维) - 平均幅度、标准差、运动分数

### 3.4 教师目标生成

`compute_teacher_targets` 函数通过信号启发式生成伪标签：

```rust
fn compute_teacher_targets(frame: &RecordedFrame, prev_frame: Option<&RecordedFrame>) -> Vec<f64> {
    // 1. 计算信号统计量
    let mean_amp = ...;
    let variance = ...;
    let motion_band_power = ...;  // 上半子载波功率
    let breathing_band_power = ...; // 下半子载波功率
    
    // 2. 运动检测
    let is_walking = motion_score > 0.55;
    
    // 3. 呼吸相位
    let breath_amp = (breathing_band_power * 4.0).clamp(0.0, 12.0);
    let breath_phase = (frame.timestamp * 0.25 * TAU).sin();
    
    // 4. 为 17 个 COCO 关键点生成 (x, y, z) 坐标
    // 基于预定义的偏移量 + 呼吸抖动 + 运动摆动 + 噪声
}
```

### 3.5 训练循环实现

#### 学习率调度
```rust
let lr = if epoch <= config.warmup_epochs {
    // 线性预热
    config.learning_rate * (epoch as f64 / config.warmup_epochs.max(1) as f64)
} else {
    // 余弦衰减
    let progress_ratio = (epoch - config.warmup_epochs) as f64
        / (total_epochs - config.warmup_epochs).max(1) as f64;
    config.learning_rate * (1.0 + (PI * progress_ratio).cos()) / 2.0
};
```

#### Mini-batch 梯度下降
```rust
for batch_start_idx in (0..n_train).step_by(batch_size) {
    // 1. 确定性随机打乱 (Fisher-Yates + LCG)
    let indices = deterministic_shuffle(n_train, epoch as u64);
    
    // 2. 前向传播: predictions = X @ W^T + bias
    let preds = forward(&batch_x, &weights, &bias, n_feat, N_TARGETS);
    
    // 3. 计算梯度
    // dW = (1/bs) * sum_i (pred_i - y_i) x_i^T + lambda * W
    // db = (1/bs) * sum_i (pred_i - y_i)
    
    // 4. 参数更新 (带 L2 正则化)
    weights[i] -= lr * (grad_w[i] / bs + lambda * weights[i]);
    bias[t] -= lr * grad_b[t] / bs;
}
```

#### 评估指标
- **MSE** (Mean Squared Error): 均方误差
- **PCK@0.2** (Percentage of Correct Keypoints): 
  - 阈值 = 0.2 × 躯干高度
  - 躯干高度 = 鼻子到髋部中点的距离
- **OKS** (Object Keypoint Similarity): 近似为 PCK × 0.88

### 3.6 RVF 模型导出

训练完成后自动导出 `.rvf` 文件：

```rust
// SEG_MANIFEST: 模型身份和配置
builder.add_manifest(&model_id, env!("CARGO_PKG_VERSION"), &description);

// SEG_META: 特征归一化统计 + 模型配置
builder.add_metadata(&serde_json::json!({
    "training": { /* 训练元数据 */ },
    "feature_stats": feature_stats,  // mean, std
    "model_config": { /* 模型架构 */ }
}));

// SEG_VEC: 训练好的权重
// Layout: [weights (N_TARGETS * n_feat), bias (N_TARGETS)] as f32
builder.add_weights(&model_weights_f32);

// SEG_WITNESS: 训练证明
builder.add_witness(&training_hash, &metrics);
```

### 3.7 推理函数

```rust
pub fn infer_pose_from_model(
    model_weights: &[f32],           // RVF 权重
    feature_stats: &FeatureStats,    // 归一化统计
    raw_subcarriers: &[f64],         // 当前 CSI 帧
    frame_history: &VecDeque<Vec<f64>>, // 历史窗口
    prev_subcarriers: Option<&[f64]>,   // 前一帧
    sample_rate_hz: f64,
) -> Vec<[f64; 4]> {  // 17 个 [x, y, z, confidence]
    // 1. 提取特征
    // 2. 归一化: (x - mean) / std
    // 3. 矩阵乘法: output = W @ x + b
    // 4. 计算置信度
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用图

```
training_api.rs
├── 数据加载
│   ├── load_recording_frames() → recording.rs (RecordedFrame)
│   └── load_frames_from_history() → AppState.frame_history
│
├── 特征提取
│   ├── extract_features_for_frame()
│   │   ├── goertzel_power()              # Goertzel DFT
│   │   └── compute_teacher_targets()     # 伪标签生成
│   └── extract_features_and_targets()
│       └── FeatureStats (归一化统计)
│
├── 训练循环
│   └── real_training_loop()
│       ├── deterministic_shuffle()       # LCG 随机打乱
│       ├── forward()                     # 前向传播
│       ├── compute_mse()                 # 损失计算
│       ├── compute_pck()                 # PCK 评估
│       └── 早停逻辑
│
├── 模型导出
│   └── RvfBuilder → rvf_container.rs
│       ├── add_manifest()
│       ├── add_metadata()
│       ├── add_weights()
│       └── add_witness()
│
└── HTTP 处理器
    ├── start_training()      → POST /api/v1/train/start
    ├── stop_training()       → POST /api/v1/train/stop
    ├── training_status()     → GET  /api/v1/train/status
    ├── start_pretrain()      → POST /api/v1/train/pretrain
    ├── start_lora_training() → POST /api/v1/train/lora
    └── ws_train_progress_handler() → WS /ws/train/progress
```

### 4.2 外部依赖

| 依赖 | 用途 |
|------|------|
| `axum` | HTTP/WebSocket 服务器框架 |
| `tokio::sync::broadcast` | 训练进度广播通道 |
| `serde` | JSON 序列化/反序列化 |
| `chrono` | 时间戳生成 |
| `recording.rs` | CSI 记录数据加载 |
| `rvf_container.rs` | RVF 模型容器构建 |

---

## 5. 依赖与外部交互

### 5.1 与 recording.rs 的交互

```rust
// 导入
use crate::recording::{RecordedFrame, RECORDINGS_DIR};

// 数据流
// recording.rs 写入 .csi.jsonl 文件
//     ↓
// training_api.rs 读取并解析为 RecordedFrame
//     ↓
// 提取特征并训练
```

### 5.2 与 rvf_container.rs 的交互

```rust
// 导入
use crate::rvf_container::RvfBuilder;

// 训练完成后构建 RVF 容器
let mut builder = RvfBuilder::new();
builder.add_manifest(...);
builder.add_metadata(...);
builder.add_weights(&model_weights_f32);
builder.add_witness(...);
builder.write_to_file(&rvf_path)?;
```

### 5.3 与 main.rs/AppState 的交互

```rust
// AppStateInner 中的训练状态字段
pub struct TrainingState {
    pub status: TrainingStatus,
    pub task_handle: Option<tokio::task::JoinHandle<()>>,
}

// 训练进度广播通道
training_progress_tx: broadcast::Sender<String>
```

### 5.4 WebSocket 进度推送

```rust
async fn handle_train_ws_client(mut socket: WebSocket, state: AppState) {
    let mut rx = state.read().await.training_progress_tx.subscribe();
    
    loop {
        tokio::select! {
            result = rx.recv() => {
                // 将 TrainingProgress JSON 发送到客户端
                let ws_msg = serde_json::json!({
                    "type": "progress",
                    "data": parsed,
                });
                socket.send(Message::Text(ws_msg.to_string().into())).await?;
            }
            // ...
        }
    }
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 伪标签质量 | 高 | 教师目标基于启发式生成，可能与真实姿态偏差较大 |
| 单线程训练 | 中 | 使用 tokio 单线程训练，未利用多核 CPU |
| 内存占用 | 中 | 大数据集时 feature_matrix 可能占用大量内存 |
| 数值稳定性 | 低 | 特征归一化时 std 接近 0 的处理 |

### 6.2 边界条件

```rust
// 最小训练数据检查
if frames.len() < 10 {
    warn!("Insufficient training data: only {} frames (minimum 10 required)", frames.len());
    // 返回失败状态
}

// 权重维度检查
if model_weights.len() < expected_params {
    warn!("Model weights too short: {} < {} expected", model_weights.len(), expected_params);
    return default_keypoints();
}

// 除零保护
let s = if s < 1e-9 { 1.0 } else { s };  // 避免除以零
```

### 6.3 改进建议

#### 6.3.1 训练效率优化
```rust
// 当前: 纯 Rust 实现，单线程
// 建议: 考虑使用 ndarray + BLAS 加速矩阵运算
// 建议: 使用 rayon 并行化 batch 处理
```

#### 6.3.2 模型架构扩展
```rust
// 当前: 纯线性模型 (特征 → 关键点)
// 建议: 添加 MLP 隐藏层支持
// 建议: 添加注意力机制处理时序特征
```

#### 6.3.3 数据增强
```rust
// 建议: 添加时间抖动 (time jitter)
// 建议: 添加子载波 dropout
// 建议: 添加噪声注入
```

#### 6.3.4 评估指标完善
```rust
// 当前: PCK@0.2, OKS 近似
// 建议: 实现完整的 COCO 评估协议
// 建议: 添加每关键点精度分析
```

### 6.4 测试覆盖

模块包含 25+ 单元测试，覆盖：
- 配置默认值验证
- 特征维度计算
- Goertzel 算法 (DC 分量、空输入)
- 确定性随机打乱
- 前向传播 (零权重、单位矩阵、偏置)
- MSE 计算
- PCK 计算
- 特征统计序列化
- 模型推理 (正常/权重不足情况)

---

## 7. 关键算法详解

### 7.1 Goertzel 算法

用于检测特定频率的功率，比完整 FFT 更高效：

```
对于目标频率 f 和采样率 Fs:
    coeff = 2 * cos(2π * f / Fs)
    
    对每个样本 x[n]:
        s[n] = x[n] + coeff * s[n-1] - s[n-2]
    
    功率 = s[N-1]² + s[N-2]² - coeff * s[N-1] * s[N-2]
```

### 7.2 PCK@0.2 计算

```
对于每个关键点 k:
    阈值 = 0.2 * 躯干高度
    躯干高度 = |鼻子_y - 髋部中点_y|
    
    如果 预测点_k 与 目标点_k 的距离 < 阈值:
        correct += 1
    total += 1

PCK = correct / total
```

### 7.3 早停逻辑

```
如果 val_pck > best_pck:
    best_pck = val_pck
    best_epoch = epoch
    best_weights = weights.clone()
    patience_remaining = patience
否则:
    patience_remaining -= 1
    
如果 patience_remaining == 0:
    触发早停，恢复 best_weights
```

---

## 8. 配置示例

### 8.1 启动监督训练
```json
POST /api/v1/train/start
{
    "dataset_ids": ["session1", "session2"],
    "config": {
        "epochs": 100,
        "batch_size": 8,
        "learning_rate": 0.001,
        "weight_decay": 0.0001,
        "early_stopping_patience": 20,
        "warmup_epochs": 5
    }
}
```

### 8.2 启动 LoRA 微调
```json
POST /api/v1/train/lora
{
    "base_model_id": "wifi-densepose-v1",
    "dataset_ids": ["office-session"],
    "profile_name": "office-env",
    "rank": 8,
    "epochs": 30
}
```

---

*文档生成时间: 2026-04-05*
*基于代码版本: wifi-densepose-rs 最新主干*
