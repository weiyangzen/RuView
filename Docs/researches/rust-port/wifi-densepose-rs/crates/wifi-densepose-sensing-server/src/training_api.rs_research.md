# training_api.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/training_api.rs`
- **大小**: 66,505 bytes (约 1947 行)
- **所属模块**: `wifi-densepose-sensing-server`

---

## 一、场景与职责

### 1.1 核心定位
`training_api.rs` 是 WiFi-DensePose 感知服务器的**训练管道核心模块**，实现了从 CSI (Channel State Information) 数据到人体姿态估计模型的完整训练流水线。该模块提供了一个**纯 Rust 实现**的机器学习训练系统，无需依赖 PyTorch 或 TensorFlow 等外部深度学习框架。

### 1.2 主要应用场景
1. **模型训练服务**: 提供 REST API 和 WebSocket 接口，支持启动、停止和监控训练任务
2. **实时训练流**: 通过 WebSocket 实时推送训练进度（loss、PCK、OKS 等指标）
3. **模型导出**: 训练完成后自动导出 `.rvf` (RuVector Format) 模型容器
4. **推理支持**: 提供 `infer_pose_from_model` 函数用于加载训练好的模型进行姿态估计

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────┐
│                    Sensing Server (Axum)                     │
├─────────────────────────────────────────────────────────────┤
│  REST API Layer  │  WebSocket Layer  │  Training Pipeline   │
│                  │                   │                      │
│  POST /train/    │  /ws/train/       │  training_api.rs     │
│    start/stop    │    progress       │  ├─ Data Loading     │
│  GET /train/     │                   │  ├─ Feature Extract  │
│    status        │                   │  ├─ Training Loop    │
│                  │                   │  ├─ Model Export     │
│                  │                   │  └─ Inference        │
└─────────────────────────────────────────────────────────────┘
```

---

## 二、功能点目的

### 2.1 功能模块概览

| 功能模块 | 目的 | 关键特性 |
|---------|------|---------|
| **REST API** | 提供训练控制接口 | 启动/停止/状态查询/预训练/LoRA微调 |
| **WebSocket 流** | 实时推送训练进度 | 基于 `tokio::sync::broadcast` |
| **数据加载** | 从 `.csi.jsonl` 文件加载 CSI 帧 | 支持录制数据和实时帧历史 |
| **特征提取** | 将 CSI 信号转换为模型输入特征 | 5 类特征，纯 Rust 数学实现 |
| **训练循环** | 执行 mini-batch 梯度下降 | 支持 warmup、cosine decay、early stopping |
| **模型导出** | 生成 `.rvf` 模型容器 | 包含权重、元数据、特征统计 |
| **推理函数** | 使用训练好的模型预测姿态 | 支持实时 CSI 帧输入 |

### 2.2 支持的训练类型

1. **Supervised Training** (`POST /api/v1/train/start`)
   - 标准监督学习，使用信号启发式生成教师目标
   - 可配置 epochs、batch_size、learning_rate、weight_decay 等

2. **Contrastive Pretraining** (`POST /api/v1/train/pretrain`)
   - 自监督对比预训练（ADR-024）
   - 用于学习更好的 CSI 表示

3. **LoRA Fine-tuning** (`POST /api/v1/train/lora`)
   - 低秩适应微调
   - 支持环境特定的模型适配

---

## 三、具体技术实现

### 3.1 关键数据结构

#### 3.1.1 训练配置 (`TrainingConfig`)
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TrainingConfig {
    pub epochs: u32,                    // 默认 100
    pub batch_size: u32,                // 默认 8
    pub learning_rate: f64,             // 默认 0.001
    pub weight_decay: f64,              // 默认 1e-4 (L2 正则化)
    pub early_stopping_patience: u32,   // 默认 20
    pub warmup_epochs: u32,             // 默认 5
    pub pretrained_rvf: Option<String>, // 预训练模型路径
    pub lora_profile: Option<String>,   // LoRA 配置名称
}
```

#### 3.1.2 训练状态 (`TrainingStatus`)
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TrainingStatus {
    pub active: bool,           // 是否正在训练
    pub epoch: u32,             // 当前 epoch
    pub total_epochs: u32,      // 总 epoch 数
    pub train_loss: f64,        // 训练损失
    pub val_pck: f64,           // 验证集 PCK@0.2
    pub val_oks: f64,           // 验证集 OKS (近似)
    pub lr: f64,                // 当前学习率
    pub best_pck: f64,          // 最佳 PCK
    pub best_epoch: u32,        // 最佳 epoch
    pub patience_remaining: u32,// 早停剩余耐心值
    pub eta_secs: Option<u64>,  // 预计剩余时间
    pub phase: String,          // 当前阶段
}
```

#### 3.1.3 特征统计 (`FeatureStats`)
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct FeatureStats {
    pub mean: Vec<f64>,         // 每维特征的均值
    pub std: Vec<f64>,          // 每维特征的标准差
    pub n_features: usize,      // 特征维度
    pub n_subcarriers: usize,   // 子载波数量
}
```

### 3.2 特征提取流程

特征提取是训练管道的核心，将 CSI 帧转换为模型输入向量。

#### 3.2.1 特征维度计算
```rust
fn feature_dim(n_sub: usize) -> usize {
    // n_sub: 子载波幅度
    // n_sub: 子载波方差（滑动窗口）
    // n_sub: 时序梯度
    // N_FREQ_BANDS (9): Goertzel 频带功率
    // N_GLOBAL_FEATURES (3): 全局标量特征
    n_sub + n_sub + n_sub + N_FREQ_BANDS + N_GLOBAL_FEATURES
}
// 56 子载波 => 56 + 56 + 56 + 9 + 3 = 180 维特征
```

#### 3.2.2 五类特征详解

| 特征类别 | 维度 | 计算方法 | 物理意义 |
|---------|------|---------|---------|
| **Raw Amplitudes** | n_sub | 直接使用当前帧子载波幅度 | CSI 原始信号强度 |
| **Subcarrier Variance** | n_sub | 滑动窗口内每子载波方差 | 信号稳定性 |
| **Temporal Gradient** | n_sub | 当前帧与前一帧差值绝对值 | 运动变化 |
| **Goertzel Power** | 9 | Goertzel 算法计算 9 个频带功率 | 频域特征 |
| **Global Scalars** | 3 | 平均幅度、标准差、运动得分 | 全局信号质量 |

#### 3.2.3 Goertzel 算法实现
```rust
fn goertzel_power(signal: &[f64], freq_norm: f64) -> f64 {
    // freq_norm = target_freq_hz / sample_rate_hz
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

### 3.3 教师目标生成 (`compute_teacher_targets`)

由于没有真实标注，使用**信号启发式**生成伪标签：

1. **信号分析**: 计算帧内方差、运动频带功率、呼吸频带功率
2. **运动检测**: `motion_score > 0.55` 判定为行走状态
3. **呼吸模拟**: 使用正弦波模拟胸部起伏（躯干关键点）
4. **噪声注入**: 添加基于方差的高斯噪声增加鲁棒性
5. **步态模拟**: 行走状态下添加四肢摆动

生成的目标是 17 个 COCO 关键点 × 3 维坐标 = 51 维向量。

### 3.4 训练循环实现

#### 3.4.1 训练阶段流程
```
Phase 1: Loading Data
    └─> 从 .csi.jsonl 加载录制帧
    └─> 备选：从 frame_history 加载实时帧

Phase 2: Extracting Features
    └─> 提取特征矩阵 X
    └─> 生成目标矩阵 Y
    └─> 计算特征统计 (mean, std)
    └─> 归一化特征

Phase 3: Train/Val Split
    └─> 80/20 分割

Phase 4: Initialize Weights
    └─> Xavier 初始化

Phase 5: Training Loop
    └─> 每个 epoch:
        ├─> 学习率调度 (warmup + cosine decay)
        ├─> 确定性随机打乱
        ├─> Mini-batch 梯度下降
        ├─> L2 正则化
        ├─> 验证集评估 (PCK@0.2)
        ├─> Early stopping 检查
        └─> 广播进度更新

Phase 6: Export .rvf Model
    └─> 保存最佳权重
    └─> 写入特征统计
    └─> 生成训练见证
```

#### 3.4.2 学习率调度
```rust
let lr = if epoch <= config.warmup_epochs {
    // Linear warmup
    config.learning_rate * (epoch as f64 / config.warmup_epochs.max(1) as f64)
} else {
    // Cosine decay
    let progress_ratio = (epoch - config.warmup_epochs) as f64
        / (total_epochs - config.warmup_epochs).max(1) as f64;
    config.learning_rate * (1.0 + (std::f64::consts::PI * progress_ratio).cos()) / 2.0
};
```

#### 3.4.3 PCK (Percentage of Correct Keypoints) 计算
```rust
fn compute_pck(predictions: &[Vec<f64>], targets: &[Vec<f64>], threshold_ratio: f64) -> f64 {
    // 使用躯干高度作为归一化基准
    // 躯干高度 = 鼻子到髋部中点的距离
    let torso_h = (hip_y - nose_y).abs().max(50.0);
    let thresh = torso_h * threshold_ratio;  // 默认 0.2
    
    // 统计距离小于阈值的关键点比例
    // ...
}
```

### 3.5 模型导出格式

训练完成后，模型以 `.rvf` (RuVector Format) 容器保存：

| Segment 类型 | 内容 |
|-------------|------|
| `SEG_MANIFEST` | 模型 ID、版本、描述 |
| `SEG_META` | 训练配置、特征统计、模型架构 |
| `SEG_VEC` | 权重矩阵 (f32) + 偏置向量 |
| `SEG_WITNESS` | 训练哈希、最佳指标、时间戳 |

权重布局：`[W: N_TARGETS × n_features f32][bias: N_TARGETS f32]`

### 3.6 推理实现 (`infer_pose_from_model`)

```rust
pub fn infer_pose_from_model(
    model_weights: &[f32],       // RVF 权重
    feature_stats: &FeatureStats, // 训练时统计
    raw_subcarriers: &[f64],     // 当前 CSI 帧
    frame_history: &VecDeque<Vec<f64>>, // 历史帧
    prev_subcarriers: Option<&[f64]>,   // 前一帧
    sample_rate_hz: f64,
) -> Vec<[f64; 4]> {  // 17 个关键点 [x, y, z, confidence]
    // 1. 提取特征
    // 2. 使用训练统计归一化
    // 3. 矩阵乘法: output = W @ x + b
    // 4. 计算置信度 (sigmoid of feature magnitude)
}
```

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖

| 依赖文件 | 用途 |
|---------|------|
| `recording.rs` | `RecordedFrame` 结构体、`RECORDINGS_DIR` |
| `rvf_container.rs` | `RvfBuilder` 用于模型导出 |
| `main.rs` | `AppStateInner` 包含 `training_state` 和 `training_progress_tx` |

### 4.2 关键代码路径

```
training_api.rs
├── 常量定义 (lines 47-66)
│   ├── MODELS_DIR = "data/models"
│   ├── N_KEYPOINTS = 17 (COCO)
│   ├── DIMS_PER_KP = 3 (x, y, z)
│   └── VARIANCE_WINDOW = 10
│
├── 类型定义 (lines 68-230)
│   ├── TrainingConfig
│   ├── TrainingStatus
│   ├── TrainingProgress
│   └── FeatureStats
│
├── 数据加载 (lines 231-291)
│   ├── load_recording_frames() - 从 .csi.jsonl 加载
│   └── load_frames_from_history() - 从内存加载
│
├── 特征提取 (lines 292-702)
│   ├── feature_dim()
│   ├── goertzel_power() - Goertzel 算法
│   ├── extract_features_for_frame() - 单帧特征
│   ├── compute_teacher_targets() - 伪标签生成
│   └── extract_features_and_targets() - 批量处理
│
├── 线性代数工具 (lines 704-813)
│   ├── compute_mse()
│   ├── compute_pck()
│   ├── forward() - 前向传播
│   └── deterministic_shuffle() - 确定性打乱
│
├── 训练循环 (lines 815-1297)
│   └── real_training_loop() - 完整训练流程
│
├── 推理函数 (lines 1299-1425)
│   ├── infer_pose_from_model()
│   └── default_keypoints()
│
├── Axum Handlers (lines 1427-1706)
│   ├── start_training()
│   ├── stop_training()
│   ├── training_status()
│   ├── start_pretrain()
│   ├── start_lora_training()
│   └── ws_train_progress_handler()
│
└── 测试 (lines 1721-1946)
```

---

## 五、依赖与外部交互

### 5.1 外部依赖 (Cargo.toml)

```toml
[dependencies]
axum = { version = "0.7", features = ["ws"] }
tokio = { version = "1", features = ["full"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
tracing = "0.1"
chrono = "0.4"
```

### 5.2 与其他模块的交互

```
┌──────────────────────────────────────────────────────────────┐
│                     training_api.rs                          │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐   │
│  │ recording.rs │◄───│  Data Load   │    │ rvf_container│   │
│  │              │    │              │───►│  .rvf export │   │
│  │ RecordedFrame│    │              │    │  RvfBuilder  │   │
│  │ RECORDINGS_DIR   │              │    │              │   │
│  └──────────────┘    └──────────────┘    └──────────────┘   │
│                              │                               │
│                              ▼                               │
│                       ┌──────────────┐                       │
│                       │   main.rs    │                       │
│                       │              │                       │
│                       │ AppStateInner│                       │
│                       │ training_state│                      │
│                       │ training_    │                       │
│                       │ progress_tx  │                       │
│                       └──────────────┘                       │
│                              │                               │
│                              ▼                               │
│                       ┌──────────────┐                       │
│                       │ Axum Router  │                       │
│                       │ WebSocket    │                       │
│                       └──────────────┘                       │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 5.3 REST API 端点

| 方法 | 路径 | 功能 |
|-----|------|------|
| POST | `/api/v1/train/start` | 启动监督训练 |
| POST | `/api/v1/train/stop` | 停止训练 |
| GET | `/api/v1/train/status` | 获取训练状态 |
| POST | `/api/v1/train/pretrain` | 启动对比预训练 |
| POST | `/api/v1/train/lora` | 启动 LoRA 微调 |
| GET | `/ws/train/progress` | WebSocket 进度流 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 教师目标质量风险
- **问题**: `compute_teacher_targets` 使用启发式生成伪标签，可能与真实姿态偏差较大
- **影响**: 模型上限受限于伪标签质量
- **缓解**: 建议结合少量真实标注进行半监督学习

#### 6.1.2 数值稳定性
- **问题**: 特征归一化使用训练集统计，对分布偏移敏感
- **代码位置**: `extract_features_and_targets()` (lines 657-702)
- **建议**: 添加在线统计更新机制

#### 6.1.3 内存使用
- **问题**: 大型数据集会完全加载到内存 (`feature_matrix`, `target_matrix`)
- **代码位置**: `real_training_loop()` (lines 901-902)
- **建议**: 实现数据加载器，支持分块加载

### 6.2 边界条件

| 边界条件 | 处理 | 代码位置 |
|---------|------|---------|
| 数据不足 (< 10 帧) | 返回错误状态 | line 863-881 |
| 空子载波 | 返回默认关键点 | line 1326-1333 |
| 权重维度不匹配 | 返回默认关键点 | line 1324-1333 |
| 训练取消 | 检查 `active` 标志 | line 952-958 |
| 早停触发 | patience 归零 | line 1139-1157 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **添加模型版本检查**
   ```rust
   // 在 infer_pose_from_model 中添加版本验证
   if model_weights.len() != expected_params {
       warn!("Model version mismatch: expected {}, got {}", ...);
   }
   ```

2. **优化特征提取性能**
   - 当前 `extract_features_for_frame` 每帧分配新 Vec
   - 建议：使用对象池复用内存

3. **增强错误处理**
   - 当前部分错误仅记录 warn 日志
   - 建议：返回 Result 类型，让调用方决定处理方式

#### 6.3.2 中期改进

1. **实现真正的 LoRA**
   - 当前 LoRA 训练只是降低学习率的微调
   - 建议：实现低秩矩阵分解 `W = W_0 + BA`

2. **添加学习率重启 (SGDR)**
   ```rust
   // Cosine annealing with warm restarts
   let restart_period = 50;
   let t_cur = epoch % restart_period;
   let lr = config.learning_rate * 0.5 * 
            (1.0 + (PI * t_cur as f64 / restart_period as f64).cos());
   ```

3. **支持多 GPU 训练**
   - 当前仅支持单线程 CPU 训练
   - 建议：添加 `rayon` 并行或 GPU 支持

#### 6.3.3 长期改进

1. **集成真实标注**
   - 支持从 MM-Fi、Wi-Pose 数据集加载真实 3D 姿态
   - 实现多任务损失函数

2. **模型量化支持**
   - 当前仅支持 FP32 权重
   - 建议：添加 INT8 量化，减少模型大小 4x

3. **在线学习**
   - 支持增量更新，无需完整重训练
   - 实现经验回放缓冲区

### 6.4 测试覆盖

当前测试覆盖 (lines 1721-1946)：
- ✅ 配置默认值测试
- ✅ 状态序列化测试
- ✅ 特征维度计算
- ✅ Goertzel 算法
- ✅ 确定性打乱
- ✅ 前向传播
- ✅ MSE/PCK 计算
- ✅ 推理函数

**建议补充测试**:
- 端到端训练流程测试（使用合成数据）
- 大规模数据集性能测试
- 并发训练请求测试
- 模型导出/导入一致性测试

---

## 七、附录

### 7.1 相关 ADR

| ADR | 描述 | 关联 |
|-----|------|------|
| ADR-021 | Vital Sign Pipeline | 特征提取中的生理频带 |
| ADR-022 | Multi-BSSID Pipeline | 数据来源 |
| ADR-024 | Contrastive Learning | 预训练支持 |

### 7.2 性能基准

基于 `vital_signs.rs` 的 benchmark：
- 20 Hz 采样率，56 子载波
- 处理 1000 帧约需 50-100ms (取决于硬件)
- 训练速度：约 100-500 samples/sec (单线程)

### 7.3 文件引用索引

```
训练流程:
  training_api.rs:825-1297  -> real_training_loop()
  training_api.rs:237-272   -> load_recording_frames()
  training_api.rs:630-702   -> extract_features_and_targets()
  
推理流程:
  training_api.rs:1315-1420 -> infer_pose_from_model()
  training_api.rs:326-436   -> extract_features_for_frame()
  
API 端点:
  training_api.rs:1429-1491 -> start_training()
  training_api.rs:1517-1520 -> training_status()
  training_api.rs:1646-1706 -> ws_train_progress_handler()
```
