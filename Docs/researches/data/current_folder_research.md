# DIR data 深度研究文档

## 研究执行信息
- **执行器**: kimi
- **模型**: k2p5
- **研究范围**: `/home/sansha/Github/RuView/data/` 目录及其相关依赖代码
- **研究时间**: 2026-04-05

---

## 一、场景与职责

### 1.1 目录定位
`data/` 目录是 **WiFi-DensePose 项目的数据存储根目录**，承担以下核心职责：

| 职责 | 说明 |
|------|------|
| **CSI 数据录制存储** | 存储从 ESP32 节点接收的原始 CSI (Channel State Information) 帧数据 |
| **训练数据管理** | 为模型训练 pipeline 提供标准化数据格式 |
| **模型持久化** | 存储训练完成的 `.rvf` 模型文件 |
| **自适应分类器模型** | 存储环境特定的自适应分类模型 |

### 1.2 使用场景

```
┌─────────────────────────────────────────────────────────────────┐
│                        WiFi-DensePose 数据流                     │
├─────────────────────────────────────────────────────────────────┤
│  ESP32 Node ──UDP──> Sensing Server ──> data/recordings/*.jsonl │
│                              │                                   │
│                              ▼                                   │
│                    Training Pipeline ──> data/models/*.rvf      │
│                              │                                   │
│                              ▼                                   │
│                    Inference Engine <──┘                        │
└─────────────────────────────────────────────────────────────────┘
```

**主要使用场景：**
1. **实时数据录制**: ESP32 CSI 数据通过 UDP 接收并持久化到 `data/recordings/`
2. **离线训练**: Rust training pipeline 从 recordings 加载数据进行模型训练
3. **模型部署**: 训练完成的 `.rvf` 模型存储在 `data/models/` 供推理使用
4. **环境适配**: `data/adaptive_model.json` 存储环境特定的分类阈值

---

## 二、功能点目的

### 2.1 数据录制功能 (Recording)

**目的**: 将 ESP32 发送的 CSI 帧数据持久化为可训练的格式

**数据格式演进**:
- **ADR-018**: 原始 CSI 帧格式 (magic: 0xC5110001)
- **ADR-069**: 特征向量格式 (magic: 0xC5110003) - 8维预提取特征
- **ADR-039**: 边缘生命体征包 (magic: 0xC5110002)
- **ADR-040**: WASM 输出包 (magic: 0xC5110004)

### 2.2 训练数据 Pipeline

**目的**: 为神经网络训练提供标准化数据接口

**支持的训练类型**:
| 训练类型 | 说明 | 输出 |
|----------|------|------|
| `supervised` | 监督训练 | `data/models/trained-supervised-{timestamp}.rvf` |
| `pretrain` | 对比预训练 | `data/models/trained-pretrain-{timestamp}.rvf` |
| `lora` | LoRA 微调 | `data/models/trained-lora-{timestamp}.rvf` |

### 2.3 模型管理功能

**目的**: 版本化管理训练好的模型，支持动态加载/卸载

**模型元数据**:
- Manifest: 模型身份和配置
- Metadata: 训练统计和特征归一化参数
- Weights: 模型参数 (f32 数组)
- Witness: 训练证明和指标

---

## 三、具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CSI 帧格式 (JSONL)

```json
{
  "timestamp": 1775182186.9577758,
  "subcarriers": [64个或128个浮点数],
  "rssi": 1.0,
  "noise_floor": -90.0,
  "features": {
    "variance": 0.5,
    "motion_band_power": 0.3,
    "breathing_band_power": 0.2,
    "dominant_freq_hz": 0.15,
    "change_points": 12,
    "spectral_power": 0.8,
    "mean_rssi": -45.0
  }
}
```

#### 3.1.2 录制会话元数据 (.meta.json)

```rust
pub struct RecordingSession {
    pub id: String,              // 会话ID: "{name}-{timestamp}"
    pub name: String,            // 会话名称
    pub label: Option<String>,   // 活动标签 (如 "walking", "standing")
    pub started_at: String,      // ISO-8601 开始时间
    pub ended_at: Option<String>,// ISO-8601 结束时间
    pub frame_count: u64,        // 帧数
    pub file_size_bytes: u64,    // 文件大小
    pub file_path: String,       // 文件路径
}
```

#### 3.1.3 训练配置

```rust
pub struct TrainingConfig {
    pub epochs: u32,                    // 默认: 100
    pub batch_size: u32,                // 默认: 8
    pub learning_rate: f64,             // 默认: 0.001
    pub weight_decay: f64,              // 默认: 1e-4
    pub early_stopping_patience: u32,   // 默认: 20
    pub warmup_epochs: u32,             // 默认: 5
    pub pretrained_rvf: Option<String>, // 预训练模型路径
    pub lora_profile: Option<String>,   // LoRA 配置名
}
```

### 3.2 关键流程

#### 3.2.1 数据录制流程

```rust
// recording.rs
pub async fn maybe_record_frame(
    state: &AppState,
    subcarriers: &[f64],
    rssi: f64,
    noise_floor: f64,
    features: &serde_json::Value,
) {
    // 1. 检查录制状态
    // 2. 检查自动停止条件 (duration_secs)
    // 3. 序列化帧为 JSON
    // 4. 异步追加到文件
    // 5. 更新帧计数器
}
```

**REST API 端点**:
- `POST /api/v1/recording/start` - 开始录制
- `POST /api/v1/recording/stop` - 停止录制
- `GET /api/v1/recording/list` - 列录制列表
- `GET /api/v1/recording/download/:id` - 下载录制
- `DELETE /api/v1/recording/:id` - 删除录制

#### 3.2.2 特征提取流程

```rust
// training_api.rs
fn extract_features_for_frame(
    frame: &RecordedFrame,
    window: &[&RecordedFrame],
    prev_frame: Option<&RecordedFrame>,
    sample_rate_hz: f64,
) -> Vec<f64> {
    // 1. 原始子载波幅度 (n_sub features)
    // 2. 滑动窗口方差 (n_sub features)
    // 3. 时间梯度 (n_sub features)
    // 4. Goertzel 频带功率 (9 bands)
    // 5. 全局标量特征 (3 features)
    // 总计: 3*n_sub + 12 features
}
```

**Goertzel 算法**:
```rust
fn goertzel_power(signal: &[f64], freq_norm: f64) -> f64 {
    // 计算特定归一化频率的信号功率
    // 用于提取呼吸频带 (0.1-0.5 Hz) 和运动频带特征
}
```

#### 3.2.3 训练流程

```rust
// real_training_loop (training_api.rs)
async fn real_training_loop(
    state: AppState,
    progress_tx: broadcast::Sender<String>,
    config: TrainingConfig,
    dataset_ids: Vec<String>,
    training_type: &str,
) {
    // Phase 1: 加载数据 (load_recording_frames)
    // Phase 2: 特征提取 (extract_features_and_targets)
    // Phase 3: 训练/验证集分割 (80/20)
    // Phase 4: 权重初始化 (Xavier)
    // Phase 5: 训练循环 (mini-batch SGD)
    // Phase 6: 导出 .rvf 模型
}
```

**学习率调度**:
- Warmup: 线性增长 (epoch ≤ warmup_epochs)
- Decay: 余弦衰减 (epoch > warmup_epochs)

#### 3.2.4 自适应分类器训练

```rust
// adaptive_classifier.rs
pub fn train_from_recordings(recordings_dir: &Path) -> Result<AdaptiveModel, String> {
    // 1. 扫描文件名发现类别
    // 2. 加载标记的录制数据
    // 3. 计算全局归一化统计
    // 4. 计算每类统计 (centroid + spread)
    // 5. 训练逻辑回归 (mini-batch SGD)
    // 6. 评估准确率
}
```

**类别发现规则**:
- `*empty*` / `*absent*` → absent
- `*still*` / `*sitting*` → present_still
- `*walking*` / `*moving*` → present_moving
- `*active*` / `*exercise*` → active
- `train_<class>_*.jsonl` → <class>

### 3.3 存储协议

#### 3.3.1 目录结构

```
data/
├── recordings/                    # CSI 录制数据
│   ├── pretrain-1775182186.csi.jsonl      (2.5 MB, 5783 frames)
│   ├── pretrain-1775182186.csi.meta.json  # 元数据
│   ├── overnight-1775217646.csi.jsonl     (61.7 MB, 144976 frames)
│   └── manifest.json              # 数据集清单
├── models/                        # 训练好的模型 (.rvf)
│   └── trained-supervised-*.rvf
└── adaptive_model.json            # 自适应分类器模型
```

#### 3.3.2 RVF 容器格式

RVF (RuVector Format) 是一种分段的模型容器格式：

| 段类型 | 内容 |
|--------|------|
| `SEG_MANIFEST` | 模型身份、版本、描述 |
| `SEG_META` | 训练配置、特征统计 |
| `SEG_VEC` | 模型权重 (f32 数组) |
| `SEG_WITNESS` | 训练证明和指标 |
| `SEG_LORA` | LoRA 适配器权重 |
| `SEG_QUANT` | 量化信息 |

### 3.4 关键命令/脚本

#### 3.4.1 Python 数据收集脚本

```bash
# 交互式数据收集
python scripts/collect-training-data.py --port 5006

# 固定标签录制
python scripts/collect-training-data.py --port 5006 --label walking --duration 60

# 多场景顺序录制
python scripts/collect-training-data.py --port 5006 --scenarios walking,standing,sitting --duration 30

# 仅生成清单
python scripts/collect-training-data.py --manifest-only
```

#### 3.4.2 Rust 训练命令

```bash
# 启动 sensing server 并训练
cargo run --bin sensing-server -- --train --dataset data/recordings --epochs 100

# 对比预训练
cargo run --bin sensing-server -- --pretrain --pretrain-epochs 50

# 加载模型推理
cargo run --bin sensing-server -- --model data/models/trained-supervised-*.rvf
```

---

## 四、关键代码路径与文件引用

### 4.1 核心 Rust 模块

| 文件路径 | 职责 |
|----------|------|
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/recording.rs` | 录制状态管理、REST API、文件I/O |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/training_api.rs` | 训练流程、特征提取、模型导出 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/model_manager.rs` | 模型扫描、加载、LoRA 管理 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/adaptive_classifier.rs` | 自适应分类器训练与推理 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/rvf_container.rs` | RVF 容器读写 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/dataset.rs` | MM-Fi/Wi-Pose 数据集加载器 |

### 4.2 Python 脚本

| 文件路径 | 职责 |
|----------|------|
| `scripts/collect-training-data.py` | UDP 数据接收、JSONL 录制、清单生成 |

### 4.3 前端组件

| 文件路径 | 职责 |
|----------|------|
| `ui/components/SettingsPanel.js` | 录制目录、模型目录配置 |
| `ui/components/ModelPanel.js` | 模型加载、训练配置 |
| `ui/components/TrainingPanel.js` | 训练控制、进度显示 |

### 4.4 关键常量定义

```rust
// recording.rs
pub const RECORDINGS_DIR: &str = "data/recordings";

// training_api.rs
pub const MODELS_DIR: &str = "data/models";

// adaptive_classifier.rs
pub fn model_path() -> PathBuf {
    PathBuf::from("data/adaptive_model.json")
}
```

---

## 五、依赖与外部交互

### 5.1 上游依赖 (调用方)

| 调用方 | 交互方式 | 用途 |
|--------|----------|------|
| `main.rs` CSI 处理循环 | 调用 `maybe_record_frame()` | 每帧数据录制 |
| `main.rs` 训练命令 | 调用 `training_api::routes()` | 启动训练任务 |
| `adaptive_classifier.rs` | 读取 `data/recordings/train_*.jsonl` | 自适应模型训练 |
| `collect-training-data.py` | 写入 `data/recordings/*.csi.jsonl` | Python 数据采集 |

### 5.2 下游依赖 (被调用方)

| 被调用方 | 交互方式 | 用途 |
|----------|----------|------|
| `rvf_container.rs` | `RvfBuilder::write_to_file()` | 模型序列化 |
| `rvf_container.rs` | `RvfReader::from_file()` | 模型反序列化 |
| `tokio::fs` | 异步文件 I/O | 录制文件写入 |
| `serde_json` | JSON 序列化 | 帧数据和元数据 |

### 5.3 外部系统交互

| 系统 | 协议 | 数据流向 |
|------|------|----------|
| ESP32 节点 | UDP (port 5005/5006) | ESP32 → data/recordings/ |
| Web UI | WebSocket/REST | 训练进度、模型管理 |
| MM-Fi Dataset | .npy/.mat 文件 | 外部数据集 → 训练 pipeline |

### 5.4 配置依赖

```rust
// main.rs CLI 参数
#[arg(long, default_value = "data/models")]
checkpoint_dir: Option<PathBuf>,

// SettingsPanel.js
recordingDirectory: 'data/recordings/',
checkpointDirectory: 'data/models/',
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数据一致性风险

**风险**: 录制过程中服务器崩溃可能导致 JSONL 文件不完整

**缓解措施**:
- 每 500 帧调用 `flush()` (Python 端)
- 元数据仅在正常停止时写入

**建议改进**:
```rust
// 添加 WAL (Write-Ahead Logging) 机制
// 或使用更健壮的存储格式如 Parquet
```

#### 6.1.2 存储空间风险

**风险**: 长时间录制可能耗尽磁盘空间

**当前状态**: 
- overnight 录制: 61.7 MB (144976 frames)
- 约 1MB / 2300 frames

**建议改进**:
```rust
// 添加磁盘空间检查和自动清理策略
pub async fn check_disk_space(min_gb: f64) -> Result<(), Error>;
```

#### 6.1.3 并发访问风险

**风险**: 训练过程中删除录制文件可能导致 panic

**当前状态**: 训练 API 中缺乏文件存在性检查

**建议改进**:
```rust
// 在 load_recording_frames 中添加文件存在性检查
async fn load_recording_frames(dataset_ids: &[String]) -> Vec<RecordedFrame> {
    for id in dataset_ids {
        if !file_path.exists() {
            warn!("Recording not found: {}", file_path.display());
            continue;
        }
    }
}
```

### 6.2 边界条件

| 边界条件 | 当前行为 | 限制 |
|----------|----------|------|
| 最小训练数据 | < 10 frames 时训练中止 | 需要至少 10 帧 |
| 最大帧历史 | `FRAME_HISTORY_CAPACITY = 100` | 约 10 秒 @ 10fps |
| 子载波数量 | 支持 64/128/256/384 | 自动检测 |
| 文件命名 | 必须匹配 `*.csi.jsonl` | 硬编码模式 |
| 类别发现 | 依赖文件名前缀 `train_*` | 需要遵循命名约定 |

### 6.3 改进建议

#### 6.3.1 短期改进 (Low Hanging Fruit)

1. **添加录制配额管理**
```rust
pub struct RecordingQuota {
    max_total_size_bytes: u64,
    max_file_age_days: u32,
    auto_cleanup_enabled: bool,
}
```

2. **支持增量清单更新**
```rust
// 当前: 重新扫描整个目录
// 建议: 基于文件系统事件 (inotify/kqueue) 的增量更新
```

3. **添加数据验证**
```rust
pub fn validate_recording(path: &Path) -> Result<ValidationReport, Error> {
    // 检查 JSON 格式、时间戳单调性、帧完整性
}
```

#### 6.3.2 中期改进

1. **数据压缩**
```rust
// 对 CSI 数据进行量化压缩
// 原始: f64 (8 bytes) per subcarrier
// 压缩: u16 (2 bytes) with scaling factor
```

2. **分片存储**
```rust
// 大录制文件自动分片
// pretrain-1775182186.csi.jsonl.0001
// pretrain-1775182186.csi.jsonl.0002
```

3. **数据版本控制**
```rust
pub struct DatasetVersion {
    version: String,  // semver
    schema: CsiSchema, // 字段定义
    migrations: Vec<Migration>,
}
```

#### 6.3.3 长期改进

1. **数据库后端支持**
```rust
// 可选的 SQLite/PostgreSQL 后端
pub enum StorageBackend {
    FileSystem(FileSystemConfig),
    Sqlite(SqliteConfig),
    Postgres(PostgresConfig),
}
```

2. **数据血缘追踪**
```rust
// 记录每个模型的训练数据来源
pub struct DataLineage {
    model_id: String,
    source_recordings: Vec<RecordingRef>,
    preprocessing_steps: Vec<Transform>,
    created_at: DateTime<Utc>,
}
```

3. **联邦学习支持**
```rust
// 支持多节点数据聚合
pub struct FederatedDataset {
    nodes: Vec<NodeDataset>,
    aggregation_strategy: AggregationStrategy,
}
```

### 6.4 测试建议

```rust
#[cfg(test)]
mod tests {
    // 1. 录制完整性测试
    #[tokio::test]
    async fn test_recording_survives_crash() {}
    
    // 2. 并发训练测试
    #[tokio::test]
    async fn test_concurrent_training_and_recording() {}
    
    // 3. 大文件测试
    #[test]
    fn test_large_recording_handling() {}
    
    // 4. 数据迁移测试
    #[test]
    fn test_backward_compatibility() {}
}
```

---

## 七、附录

### 7.1 数据文件样例

**pretrain-1775182186.csi.meta.json**:
```json
{
  "id": "pretrain-1775182186",
  "name": "pretrain-1775182186",
  "label": "mixed-activity",
  "started_at": "2026-04-03T02:09:46Z",
  "ended_at": "2026-04-03T02:11:46Z",
  "duration_secs": 120,
  "frame_count": 5783,
  "file_size_bytes": 2580539,
  "file_path": "data/recordings/pretrain-1775182186.csi.jsonl",
  "nodes": {
    "2": 2886,
    "1": 2897
  }
}
```

### 7.2 相关 ADR (Architecture Decision Records)

| ADR | 描述 |
|-----|------|
| ADR-018 | ESP32 CSI 二进制帧格式 |
| ADR-023 | 训练 Pipeline 架构 |
| ADR-039 | 边缘生命体征检测 |
| ADR-040 | WASM 边缘运行时 |
| ADR-069 | 特征向量包格式 |

### 7.3 监控指标建议

```rust
// 建议添加的 Prometheus 指标
pub static ref RECORDING_FRAMES_TOTAL: Counter = ...;
pub static ref RECORDING_BYTES_TOTAL: Counter = ...;
pub static ref TRAINING_DURATION_SECONDS: Histogram = ...;
pub static ref MODEL_EXPORT_DURATION_SECONDS: Histogram = ...;
```

---

*文档结束*
