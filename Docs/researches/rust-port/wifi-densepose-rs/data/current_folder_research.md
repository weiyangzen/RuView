# rust-port/wifi-densepose-rs/data 目录研究文档

**研究范围**: `rust-port/wifi-densepose-rs/data`  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`data/` 目录是 WiFi-DensePose Rust 实现的核心数据存储目录，位于 `rust-port/wifi-densepose-rs/` 下。它承担以下关键职责：

1. **CSI 录制数据持久化**: 存储从 ESP32 设备或 Windows WiFi 接口接收的 Channel State Information (CSI) 帧数据
2. **训练数据管理**: 为自适应分类器和模型训练提供带标签的数据集
3. **模型容器存储**: 存储训练好的神经网络模型（RVF 格式）
4. **运行时模型加载**: 为 sensing-server 提供热加载的模型文件

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| 数据采集 | 通过 REST API (`/api/v1/recording/start`) 录制 CSI 帧到 `.csi.jsonl` 文件 |
| 监督学习 | 使用带标签的录制数据训练自适应分类器 (`adaptive_model.json`) |
| 模型训练 | 使用 `training_api.rs` 从录制数据中提取特征并训练 DensePose 模型 |
| 模型部署 | 将训练好的 `.rvf` 模型放入 `models/` 目录供推理使用 |
| 增量学习 | 通过 LoRA 配置文件支持环境特定的模型微调 |

---

## 2. 功能点目的

### 2.1 文件类型与用途

```
data/
├── adaptive_model.json              # 自适应分类器模型（JSON格式）
├── recordings/                      # CSI录制数据目录
│   ├── rec_<id>-<timestamp>.csi.jsonl    # 原始CSI帧数据（JSON Lines格式）
│   └── rec_<id>-<timestamp>.csi.meta.json # 录制会话元数据
└── models/                          # 训练好的模型容器
    ├── trained-pretrain-<timestamp>.rvf   # 预训练模型
    └── trained-supervised-<timestamp>.rvf # 监督训练模型
```

### 2.2 各文件详细说明

#### 2.2.1 `adaptive_model.json`

**目的**: 存储轻量级自适应 CSI 活动分类器模型

**功能特性**:
- 基于15维特征向量（7个服务器计算特征 + 8个子载波统计特征）
- 支持4类活动分类：`absent`, `present_still`, `present_moving`, `active`
- 使用逻辑回归权重进行多分类
- 支持从录制数据动态训练（`train_from_recordings`）

**关键数据结构**:
```rust
pub struct AdaptiveModel {
    pub class_stats: Vec<ClassStats>,      // 每类特征的均值/标准差
    pub weights: Vec<Vec<f64>>,            // 逻辑回归权重 [n_classes x (N_FEATURES + 1)]
    pub global_mean: [f64; N_FEATURES],    // 全局特征均值（用于归一化）
    pub global_std: [f64; N_FEATURES],     // 全局特征标准差
    pub trained_frames: usize,             // 训练帧数
    pub training_accuracy: f64,            // 训练准确率
    pub version: u32,
    pub class_names: Vec<String>,          // 动态发现的类别名称
}
```

**代码引用**: `crates/wifi-densepose-sensing-server/src/adaptive_classifier.rs:126-224`

#### 2.2.2 `.csi.jsonl` 录制文件

**目的**: 存储原始 CSI 帧数据，用于训练和回放

**格式**: JSON Lines（每行一个JSON对象）

**数据结构**:
```json
{
  "timestamp": 1772472969.092,
  "subcarriers": [0.0, 3.0, 4.12, ...],  // 56个子载波幅度值
  "rssi": 0.0,
  "noise_floor": 0.0,
  "features": {
    "breathing_band_power": 36.82,
    "motion_band_power": 60.40,
    "spectral_power": 133.69,
    "variance": 48.61
  }
}
```

**代码引用**: `crates/wifi-densepose-sensing-server/src/recording.rs:56-64`

#### 2.2.3 `.csi.meta.json` 元数据文件

**目的**: 存储录制会话的元数据，便于管理和检索

**数据结构**:
```json
{
  "id": "rec_1772470567081-20260302_165607",
  "name": "rec_1772470567081",
  "label": "pose",
  "started_at": "2026-03-02T16:56:07.086251700+00:00",
  "ended_at": "2026-03-02T16:56:25.332065200+00:00",
  "frame_count": 253,
  "file_size_bytes": 252818,
  "file_path": "data/recordings/rec_1772470567081-20260302_165607.csi.jsonl"
}
```

**代码引用**: `crates/wifi-densepose-sensing-server/src/recording.rs:44-54`

#### 2.2.4 `.rvf` 模型文件

**目的**: 存储训练好的神经网络模型，使用自定义 RVF（RuVector Format）二进制格式

**格式特性**:
- 基于段的容器格式（64字节对齐）
- 支持多种段类型：权重、HNSW索引、覆盖图、量化信息、LoRA配置等
- CRC32 内容校验
- 支持渐进式加载（Layer A/B/C）

**段类型定义**:
```rust
const SEG_VEC: u8 = 0x01;           // 原始权重向量
const SEG_INDEX: u8 = 0x02;         // HNSW索引
const SEG_OVERLAY: u8 = 0x03;       // 预计算min-cut图结构
const SEG_MANIFEST: u8 = 0x05;      // 模型清单/元数据
const SEG_QUANT: u8 = 0x06;         // 量化字典
const SEG_META: u8 = 0x07;          // 任意键值元数据
const SEG_WITNESS: u8 = 0x0A;       // 训练证明/审计跟踪
const SEG_PROFILE: u8 = 0x0B;       // 领域配置文件
const SEG_EMBED: u8 = 0x0C;         // 对比嵌入模型权重
const SEG_LORA: u8 = 0x0D;          // LoRA适配配置
const SEG_AGGREGATE_WEIGHTS: u8 = 0x36;  // SONA聚合权重
```

**代码引用**: `crates/wifi-densepose-sensing-server/src/rvf_container.rs:26-43`

---

## 3. 具体技术实现

### 3.1 录制系统实现

#### 3.1.1 录制状态管理

```rust
pub struct RecordingState {
    pub active: bool,                    // 是否正在录制
    pub session_id: String,              // 会话ID
    pub session_name: String,            // 会话名称
    pub label: Option<String>,           // 可选标签（用于训练分类）
    pub file_path: PathBuf,              // 目标文件路径
    pub frame_count: u64,                // 已写入帧数
    pub start_time: Instant,             // 开始时间
    pub started_at: String,              // ISO-8601时间戳
    pub duration_secs: Option<u64>,      // 可选自动停止时长
}
```

**代码引用**: `crates/wifi-densepose-sensing-server/src/recording.rs:69-88`

#### 3.1.2 帧写入流程

1. **触发条件**: 每个 CSI 处理周期调用 `maybe_record_frame()`
2. **序列化**: 使用 `serde_json` 将 `RecordedFrame` 序列化为 JSON 字符串
3. **异步写入**: 通过 `tokio::fs::OpenOptions` 以追加模式写入文件
4. **计数更新**: 原子更新 `frame_count`

**代码引用**: `crates/wifi-densepose-sensing-server/src/recording.rs:115-173`

#### 3.1.3 REST API 端点

| 端点 | 方法 | 功能 |
|------|------|------|
| `/api/v1/recording/start` | POST | 开始新录制会话 |
| `/api/v1/recording/stop` | POST | 停止当前录制 |
| `/api/v1/recording/list` | GET | 列出所有录制会话 |
| `/api/v1/recording/download/:id` | GET | 下载指定录制文件 |
| `/api/v1/recording/:id` | DELETE | 删除指定录制 |

**代码引用**: `crates/wifi-densepose-sensing-server/src/recording.rs:432-442`

### 3.2 自适应分类器实现

#### 3.2.1 特征提取

**15维特征向量构成**:

| 索引 | 特征名 | 来源 | 说明 |
|------|--------|------|------|
| 0 | variance | 服务器计算 | 子载波方差 |
| 1 | motion_band_power | 服务器计算 | 运动频带功率 |
| 2 | breathing_band_power | 服务器计算 | 呼吸频带功率 |
| 3 | spectral_power | 服务器计算 | 频谱功率 |
| 4 | dominant_freq_hz | 服务器计算 | 主导频率 |
| 5 | change_points | 服务器计算 | 变化点数量 |
| 6 | rssi | 服务器计算 | 平均RSSI |
| 7 | amp_mean | 子载波统计 | 幅度均值 |
| 8 | amp_std | 子载波统计 | 幅度标准差 |
| 9 | amp_skew | 子载波统计 | 幅度偏度 |
| 10 | amp_kurt | 子载波统计 | 幅度峰度 |
| 11 | amp_iqr | 子载波统计 | 四分位距 |
| 12 | amp_entropy | 子载波统计 | 频谱熵 |
| 13 | amp_max | 子载波统计 | 最大幅度 |
| 14 | amp_range | 子载波统计 | 幅度范围 |

**代码引用**: `crates/wifi-densepose-sensing-server/src/adaptive_classifier.rs:31-58`

#### 3.2.2 训练流程

1. **数据加载**: 从 `data/recordings/` 加载 `train_*.jsonl` 文件
2. **类别发现**: 根据文件名模式动态发现类别（`empty`→`absent`, `still`→`present_still` 等）
3. **特征归一化**: 计算全局均值/标准差，对特征进行 z-score 归一化
4. **SGD训练**: 使用 mini-batch 梯度下降训练逻辑回归（200 epochs, batch_size=32）
5. **模型保存**: 将训练好的模型保存为 `data/adaptive_model.json`

**代码引用**: `crates/wifi-densepose-sensing-server/src/adaptive_classifier.rs:284-516`

#### 3.2.3 分类流程

```rust
pub fn classify(&self, raw_features: &[f64; N_FEATURES]) -> (String, f64) {
    // 1. 归一化特征
    let mut x = [0.0f64; N_FEATURES];
    for i in 0..N_FEATURES {
        x[i] = (raw_features[i] - self.global_mean[i]) / (self.global_std[i] + 1e-9);
    }
    
    // 2. 计算 logits: w·x + b
    let mut logits: Vec<f64> = vec![0.0; n_classes];
    for c in 0..n_classes {
        let w = &self.weights[c];
        let mut z = w[N_FEATURES]; // bias
        for i in 0..N_FEATURES {
            z += w[i] * x[i];
        }
        logits[c] = z;
    }
    
    // 3. Softmax 转换
    let max_logit = logits.iter().cloned().fold(f64::NEG_INFINITY, f64::max);
    let exp_sum: f64 = logits.iter().map(|z| (z - max_logit).exp()).sum();
    
    // 4. 返回 argmax 类别和置信度
    (label, confidence)
}
```

**代码引用**: `crates/wifi-densepose-sensing-server/src/adaptive_classifier.rs:168-209`

### 3.3 RVF 容器格式实现

#### 3.3.1 段头结构（64字节）

```rust
pub struct SegmentHeader {
    pub magic: u32,              // 0x00: 魔数 "RVFS" (0x52564653)
    pub version: u8,             // 0x04: 格式版本
    pub seg_type: u8,            // 0x05: 段类型
    pub flags: u16,              // 0x06: 标志位
    pub segment_id: u64,         // 0x08: 段ID
    pub payload_length: u64,     // 0x10: 载荷长度
    pub timestamp_ns: u64,       // 0x18: 时间戳（纳秒）
    pub checksum_algo: u8,       // 0x20: 校验算法（0=CRC32）
    pub compression: u8,         // 0x21: 压缩算法
    pub reserved_0: u16,         // 0x22: 保留
    pub reserved_1: u32,         // 0x24: 保留
    pub content_hash: [u8; 16],  // 0x28: 内容哈希（CRC32）
    pub uncompressed_len: u32,   // 0x38: 解压后长度
    pub alignment_pad: u32,      // 0x3C: 对齐填充字节数
}
```

**代码引用**: `crates/wifi-densepose-sensing-server/src/rvf_container.rs:108-124`

#### 3.3.2 文件布局

```
[Segment Header 64 bytes][Payload N bytes][Padding to 64-byte boundary]
[Segment Header 64 bytes][Payload N bytes][Padding to 64-byte boundary]
...
```

#### 3.3.3 CRC32 校验实现

```rust
const CRC32_TABLE: [u32; 256] = {
    let mut table = [0u32; 256];
    // 使用 IEEE 802.3 多项式 0xEDB88320 预计算
    // ...
    table
};

fn crc32(data: &[u8]) -> u32 {
    let mut crc: u32 = 0xFFFF_FFFF;
    for &byte in data {
        let idx = ((crc ^ byte as u32) & 0xFF) as usize;
        crc = (crc >> 8) ^ CRC32_TABLE[idx];
    }
    crc ^ 0xFFFF_FFFF
}
```

**代码引用**: `crates/wifi-densepose-sensing-server/src/rvf_container.rs:45-77`

### 3.4 渐进式加载实现

支持三层渐进加载以优化启动性能：

| 层 | 内容 | 目标时间 | 用途 |
|----|------|----------|------|
| Layer A | Manifest + 索引 | <5ms | 即时启动，UI响应 |
| Layer B | 热神经元权重子集 | - | 快速推理启动 |
| Layer C | 完整权重 + 覆盖图 | - | 完整精度推理 |

**代码引用**: `crates/wifi-densepose-sensing-server/src/rvf_pipeline.rs:519-698`

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件路径 | 功能 | 关键结构/函数 |
|----------|------|---------------|
| `crates/wifi-densepose-sensing-server/src/recording.rs` | 录制系统 | `RecordingState`, `maybe_record_frame()`, `RECORDINGS_DIR` |
| `crates/wifi-densepose-sensing-server/src/adaptive_classifier.rs` | 自适应分类器 | `AdaptiveModel`, `train_from_recordings()`, `classify()` |
| `crates/wifi-densepose-sensing-server/src/rvf_container.rs` | RVF容器基础 | `RvfBuilder`, `RvfReader`, `SegmentHeader` |
| `crates/wifi-densepose-sensing-server/src/rvf_pipeline.rs` | RVF高级管道 | `RvfModelBuilder`, `ProgressiveLoader`, `HnswIndex` |
| `crates/wifi-densepose-sensing-server/src/model_manager.rs` | 模型管理 | `LoadedModelState`, `MODELS_DIR`, `load_model_from_disk()` |
| `crates/wifi-densepose-sensing-server/src/training_api.rs` | 训练API | `TrainingConfig`, `real_training_loop()`, `extract_features_and_targets()` |

### 4.2 常量定义

```rust
// 录制目录
pub const RECORDINGS_DIR: &str = "data/recordings";

// 模型目录
pub const MODELS_DIR: &str = "data/models";

// 自适应模型默认路径
pub fn model_path() -> PathBuf {
    PathBuf::from("data/adaptive_model.json")
}

// RVF 魔数
const SEGMENT_MAGIC: u32 = 0x5256_4653;  // "RVFS"

// 段对齐
const SEGMENT_ALIGNMENT: usize = 64;
const SEGMENT_HEADER_SIZE: usize = 64;
```

### 4.3 调用链

#### 4.3.1 录制数据流向

```
ESP32 UDP Frame / Windows WiFi
    ↓
parse_esp32_frame() / windows_wifi_task()
    ↓
extract_features_from_frame()
    ↓
maybe_record_frame() ──→ data/recordings/*.csi.jsonl
    ↓
stop_recording_inner() ──→ *.csi.meta.json
```

#### 4.3.2 训练数据流向

```
data/recordings/train_*.jsonl
    ↓
train_from_recordings() [adaptive_classifier.rs]
    ↓
load_recording() → features_from_frame()
    ↓
SGD Training
    ↓
AdaptiveModel::save() ──→ data/adaptive_model.json
```

#### 4.3.3 模型加载流向

```
data/models/*.rvf
    ↓
scan_models() [model_manager.rs]
    ↓
RvfReader::from_file()
    ↓
load_model_from_disk()
    ↓
LoadedModelState (内存中)
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 |
|----------|------|
| `wifi-densepose-signal` | CSI信号处理（方差、频带功率计算） |
| `wifi-densepose-wifiscan` | Windows WiFi 扫描（BSSIDRegistry, WindowsWifiPipeline） |
| `wifi-densepose-vitals` | 生命体征检测（VitalSignDetector） |
| `ruvector-mincut` | 图分割算法（DynamicMinCut） |

### 5.2 外部 crate 依赖

| Crate | 用途 |
|-------|------|
| `serde` / `serde_json` | JSON序列化/反序列化 |
| `tokio` | 异步文件I/O |
| `chrono` | 时间戳处理 |
| `axum` | REST API 端点 |
| `tracing` | 日志记录 |

### 5.3 文件系统交互

| 操作 | 路径模式 | 说明 |
|------|----------|------|
| 读取 | `data/adaptive_model.json` | 启动时加载自适应模型 |
| 写入 | `data/recordings/*.csi.jsonl` | 录制CSI帧 |
| 写入 | `data/recordings/*.csi.meta.json` | 录制元数据 |
| 读取 | `data/models/*.rvf` | 加载训练模型 |
| 扫描 | `data/recordings/train_*.jsonl` | 训练数据发现 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数据完整性风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 录制中断 | 进程崩溃可能导致JSONL文件不完整 | 每帧独立一行，可容忍部分损坏 |
| 并发写入 | 多线程同时写入同一录制文件 | 使用 `RwLock` 保护 `RecordingState` |
| 磁盘空间 | 长时间录制可能耗尽磁盘 | 无内置限制，需外部监控 |

#### 6.1.2 模型兼容性风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 版本不匹配 | RVF格式版本不兼容 | `SegmentHeader::version` 字段检查 |
| 哈希校验失败 | 文件损坏或篡改 | CRC32内容哈希验证 |
| 特征维度不匹配 | 模型与运行时特征维度不一致 | 启动时检查 `n_features` |

### 6.2 边界条件

#### 6.2.1 录制系统边界

```rust
// 帧历史容量限制
const FRAME_HISTORY_CAPACITY: usize = 100;

// 录制文件命名格式
let session_id = format!("{}-{}", 
    body.session_name.replace(' ', "_"),
    chrono::Utc::now().format("%Y%m%d_%H%M%S")
);
```

#### 6.2.2 分类器边界

- **最小训练样本**: 10帧（`training_api.rs:863`）
- **特征维度**: 固定15维（`N_FEATURES = 15`）
- **类别数**: 动态发现，但至少1类

#### 6.2.3 RVF格式边界

- **最大段数**: 无硬性限制（受内存限制）
- **最大载荷**: `u64::MAX` 字节（理论值）
- **对齐要求**: 64字节对齐

### 6.3 改进建议

#### 6.3.1 短期改进

1. **数据压缩**
   - 当前 `.csi.jsonl` 为纯文本，占用空间大
   - 建议：添加可选的 gzip 压缩支持

2. **录制配额管理**
   ```rust
   // 建议添加
   pub struct RecordingQuota {
       max_total_bytes: u64,
       max_file_age_days: u32,
       auto_cleanup: bool,
   }
   ```

3. **模型版本控制**
   - 当前仅依赖文件名时间戳
   - 建议：在 RVF manifest 中添加语义化版本和兼容性标记

#### 6.3.2 中期改进

1. **数据库存储**
   - 当前使用文件系统直接存储
   - 建议：可选的 SQLite/PostgreSQL 后端，支持高效查询和索引

2. **增量训练支持**
   - 当前 `adaptive_model.json` 是完整替换
   - 建议：支持在线增量更新，保留历史版本

3. **数据加密**
   - 当前无加密机制
   - 建议：添加可选的 AES-256-GCM 加密，保护敏感CSI数据

#### 6.3.3 长期改进

1. **分布式存储**
   - 当前为单节点文件系统
   - 建议：支持 S3/MinIO 对象存储，便于集群部署

2. **数据血缘追踪**
   - 当前训练数据与模型关联弱
   - 建议：添加完整的数据血缘链（recording → training → model）

3. **自动数据质量评估**
   ```rust
   pub struct DataQualityReport {
       pub signal_to_noise_ratio: f64,
       pub missing_frames_ratio: f64,
       pub outlier_frames: Vec<usize>,
       pub recommended_action: DataQualityAction,
   }
   ```

---

## 7. 附录

### 7.1 文件清单

```
data/
├── adaptive_model.json (6,211 bytes)
├── recordings/
│   ├── rec_1772470567081-20260302_165607.csi.jsonl (252,818 bytes, 253 frames)
│   ├── rec_1772470567081-20260302_165607.csi.meta.json (335 bytes)
│   └── rec_1772472968919-20260302_173608.csi.jsonl (2,810 bytes)
└── models/
    ├── trained-pretrain-20260302_173607.rvf (141,184 bytes)
    └── trained-supervised-20260302_165735.rvf (12,096 bytes)
```

### 7.2 相关文档

- `CLAUDE.md` - 项目架构概述
- `crates/wifi-densepose-sensing-server/src/main.rs` - 主服务器实现
- `crates/wifi-densepose-sensing-server/tests/rvf_container_test.rs` - RVF容器测试

---

*文档结束*
