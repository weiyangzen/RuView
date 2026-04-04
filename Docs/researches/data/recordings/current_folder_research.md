# data/recordings 目录研究文档

> 研究范围：CSI (Channel State Information) 数据录制存储系统
> 研究执行器：kimi (k2p5)
> 研究时间：2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`data/recordings/` 是 WiFi-DensePose/RuView 项目的**核心数据存储目录**，用于持久化存储从 ESP32 节点采集的 CSI (Channel State Information) 原始数据帧。该目录作为以下功能的中央数据枢纽：

- **实时数据录制**：从 ESP32 设备通过 UDP 接收 CSI 数据并持久化
- **训练数据供给**：为机器学习模型训练提供标注数据集
- **数据回放分析**：支持历史数据的离线分析、可视化和基准测试
- **多节点融合**：存储来自多个 ESP32 节点的同步 CSI 帧

### 1.2 核心职责

| 职责维度 | 具体描述 |
|---------|---------|
| 数据持久化 | 将实时 CSI 流保存为 `.csi.jsonl` 文件，支持断点续传和增量写入 |
| 元数据管理 | 每个录制会话生成配套的 `.csi.meta.json` 元数据文件 |
| 训练数据供给 | 为 WiFlow、RuVLLM、自适应分类器等训练管道提供数据源 |
| 离线分析 | 支持 spectrogram 可视化、生命体征监测、步态分析等离线处理 |
| 模型评估 | 提供基准测试数据用于模型性能验证 |

---

## 2. 功能点目的

### 2.1 文件格式设计

#### 2.1.1 `.csi.jsonl` - 核心数据文件

**格式**：JSON Lines (每行一个独立 JSON 对象)

**支持的帧类型**：

| 类型 | Magic | 说明 |
|-----|-------|------|
| `raw_csi` | 0xC5110001 | 原始 CSI 帧，包含 I/Q 数据和子载波幅度 |
| `vitals` | 0xC5110002 | ESP32 边缘计算的生命体征数据（呼吸率、心率） |
| `feature` | 0xC5110003 | 预提取的 8 维特征向量 |

**典型帧结构示例**：
```json
{
  "timestamp": 1775182186.9577758,
  "node_id": 2,
  "magic": "0xC5110001",
  "size": 148,
  "rssi": 1,
  "type": "raw_csi",
  "iq_hex": "00000f030d030e040d030d030d030c020d020d010c000c000cff0c000dff0cff0e000d000d000d000d000d020c030b020b020b030b03000000000000000000000000000000000000000000000a000a010a020b030a030b040b040b040b050a050b050b050b050a050b050b050b040b040b040c030c030d030d020e020d020f03",
  "subcarriers": 64
}
```

#### 2.1.2 `.csi.meta.json` - 元数据文件

**生成时机**：录制会话结束时自动生成

**结构**：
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
  "file_path": "data/recordings\\pretrain-1775182186.csi.jsonl",
  "nodes": {
    "2": 2886,
    "1": 2897
  }
}
```

### 2.2 当前存储数据分析

| 文件 | 帧数 | 大小 | 类型分布 |
|-----|------|------|---------|
| `pretrain-1775182186.csi.jsonl` | 5,783 | 2.5 MB | raw_csi + vitals + feature |
| `overnight-1775217646.csi.jsonl` | 144,976 | ~60 MB | raw_csi (132,815) + vitals (6,063) + feature (6,063) |

**数据特征**：
- 支持多节点数据（node_id 1 和 2）
- 子载波数量：64 或 128（取决于硬件配置）
- 采样率：约 48 fps（根据 120 秒 5783 帧计算）

---

## 3. 具体技术实现

### 3.1 数据写入流程

#### 3.1.1 Python 采集端 (`scripts/collect-training-data.py`)

**核心类**：`CsiRecorder`

```python
class CsiRecorder:
    def __init__(self, output_dir: str, session_name: str, label: Optional[str] = None):
        self.file_path = self.output_dir / f"{self.session_id}.csi.jsonl"
        self.meta_path = self.output_dir / f"{self.session_id}.csi.meta.json"
        
    def write_frame(self, frame: dict):
        record = {
            "timestamp": frame.get("timestamp", time.time()),
            "subcarriers": frame.get("subcarriers", []),
            "rssi": frame.get("rssi", 0.0),
            "noise_floor": frame.get("noise_floor", 0.0),
            "features": {k: v for k, v in frame.items() if k not in (...)}
        }
        line = json.dumps(record, separators=(",", ":"))
        self._file.write(line + "\n")
        # 每 500 帧 flush 一次
        if self.frame_count % 500 == 0:
            self._file.flush()
```

**数据包解析**：
- 支持 ADR-018 (raw CSI, magic 0xC5110001)
- 支持 ADR-069 (feature vector, magic 0xC5110003)
- I/Q 数据转换为幅度：$amplitude = \sqrt{I^2 + Q^2}$

#### 3.1.2 Rust 服务端 (`rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/`)

**双轨录制系统**：

1. **Legacy 录制** (`main.rs`):
   - REST API: `POST /api/v1/recording/start`, `POST /api/v1/recording/stop`
   - 使用 broadcast channel 接收 CSI 帧
   - 后台 tokio 任务写入文件
   - 每 100 帧 flush 一次

2. **新版录制** (`recording.rs`):
   - 更完善的会话管理
   - 支持自动停止（按持续时间）
   - 更丰富的元数据追踪

**关键代码路径**：
```rust
// recording.rs: maybe_record_frame - 每帧 CSI 数据回调
pub async fn maybe_record_frame(
    state: &AppState,
    subcarriers: &[f64],
    rssi: f64,
    noise_floor: f64,
    features: &serde_json::Value,
) {
    // 检查录制状态
    let s = state.read().await;
    if !rec.active { return; }
    
    // 序列化并追加写入
    let frame = RecordedFrame { timestamp, subcarriers, rssi, noise_floor, features };
    let line = serde_json::to_string(&frame)?;
    append_line(&file_path, &line).await?;
}
```

### 3.2 数据读取流程

#### 3.2.1 训练数据加载 (`training_api.rs`)

```rust
async fn load_recording_frames(dataset_ids: &[String]) -> Vec<RecordedFrame> {
    let recordings_dir = PathBuf::from(RECORDINGS_DIR); // "data/recordings"
    for id in dataset_ids {
        let file_path = recordings_dir.join(format!("{id}.csi.jsonl"));
        let data = tokio::fs::read_to_string(&file_path).await?;
        for line in data.lines() {
            let frame: RecordedFrame = serde_json::from_str(line)?;
            all_frames.push(frame);
        }
    }
}
```

#### 3.2.2 特征提取流程

**特征维度计算** (`training_api.rs:296`):
```rust
fn feature_dim(n_sub: usize) -> usize {
    // subcarrier amplitudes + subcarrier variances + temporal gradients
    // + Goertzel freq bands + global scalars
    n_sub + n_sub + n_sub + N_FREQ_BANDS + N_GLOBAL_FEATURES
}
```

**特征组成**：
- 子载波幅度 (n_sub)
- 子载波方差 (n_sub, 滑动窗口 10 帧)
- 时序梯度 (n_sub)
- Goertzel 频带功率 (9 个频段)
- 全局标量特征 (3 个：平均幅度、标准差、运动分数)

### 3.3 数据协议

#### 3.3.1 UDP 数据包格式 (ESP32 → Server)

**Raw CSI Header** (16 bytes):
```
magic(4) + node_id(1) + antenna_cfg(1) + n_sub(2) + rssi(1) + noise(1) + channel(1) + reserved(1) + timestamp_ms(4)
```

**Payload**: n_sub × 2 × 2 bytes (I/Q 对，int16)

#### 3.3.2 JSONL 记录格式

```typescript
interface RecordedFrame {
  timestamp: number;      // Unix timestamp (seconds)
  subcarriers: number[];  // Amplitude per subcarrier
  rssi: number;          // Received Signal Strength Indicator
  noise_floor: number;   // Noise floor level
  features: object;      // Additional metadata
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件路径 | 功能描述 | 关键函数/结构 |
|---------|---------|--------------|
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/recording.rs` | 录制系统核心实现 | `RecordingState`, `maybe_record_frame`, `start_recording`, `stop_recording` |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs` | Legacy 录制 API 和状态管理 | `list_recordings`, `start_recording`, `stop_recording`, `scan_recording_files` |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/training_api.rs` | 训练数据加载 | `load_recording_frames`, `real_training_loop` |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/adaptive_classifier.rs` | 自适应分类器训练 | `train_from_recordings` |
| `scripts/collect-training-data.py` | Python 数据采集器 | `CsiRecorder`, `parse_packet`, `collect_session` |

### 4.2 消费端脚本

| 脚本 | 用途 | 数据使用方式 |
|-----|------|-------------|
| `scripts/csi-spectrogram.js` | Spectrogram 可视化 | 读取 `.csi.jsonl` 生成时频图 |
| `scripts/train-wiflow.js` | WiFlow 模型训练 | 加载 CSI 数据进行对比学习训练 |
| `scripts/train-ruvllm.js` | RuVLLM 训练 | 使用录制数据训练姿势估计模型 |
| `scripts/sleep-monitor.js` | 睡眠监测分析 | 回放 overnight 录制数据 |
| `scripts/gait-analyzer.js` | 步态分析 | 分析行走模式 |
| `scripts/benchmark-model.py` | 模型基准测试 | 使用 `.csi.jsonl` 评估模型性能 |

### 4.3 UI 组件

| 文件 | 功能 |
|-----|------|
| `ui/services/training.service.js` | 录制列表 API 调用 (`listRecordings`, `startRecording`, `stopRecording`) |
| `ui/components/TrainingPanel.js` | 录制管理 UI (开始/停止/删除录制，选择数据集训练) |
| `ui/components/SettingsPanel.js` | 录制目录配置 (`recordingDirectory: 'data/recordings/'`) |

---

## 5. 依赖与外部交互

### 5.1 上游依赖（数据生产者）

```
ESP32 Firmware (firmware/esp32-csi-node)
    ↓ UDP (port 5005/5006)
Python 采集器 (scripts/collect-training-data.py)
    ↓ 写入
Rust Sensing Server (rust-port/.../sensing-server)
    ↓ 广播 channel
    ↓ 文件写入
data/recordings/*.csi.jsonl
```

### 5.2 下游依赖（数据消费者）

```
data/recordings/*.csi.jsonl
    ├──→ 训练管道
    │       ├── WiFlow (scripts/train-wiflow.js)
    │       ├── RuVLLM (scripts/train-ruvllm.js)
    │       └── 自适应分类器 (adaptive_classifier.rs)
    ├──→ 分析工具
    │       ├── CSI Spectrogram (scripts/csi-spectrogram.js)
    │       ├── 睡眠监测 (scripts/sleep-monitor.js)
    │       ├── 步态分析 (scripts/gait-analyzer.js)
    │       └── 穿墙检测 (scripts/through-wall-detector.js)
    └──→ 基准测试
            └── benchmark-model.py
```

### 5.3 API 接口

**REST Endpoints** (Rust sensing-server):

| 方法 | 路径 | 功能 |
|-----|------|------|
| GET | `/api/v1/recording/list` | 列出所有录制会话 |
| POST | `/api/v1/recording/start` | 开始新录制 |
| POST | `/api/v1/recording/stop` | 停止当前录制 |
| GET | `/api/v1/recording/download/:id` | 下载录制文件 |
| DELETE | `/api/v1/recording/:id` | 删除录制 |

### 5.4 目录依赖

```
data/
├── recordings/          # 本目录：CSI 录制数据
├── models/             # 训练输出模型目录
└── (其他数据目录)
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 数据完整性风险

| 风险点 | 描述 | 影响 |
|-------|------|------|
| 非原子性写入 | JSONL 写入和元数据生成是分离操作 | 崩溃时可能丢失元数据 |
| 无校验和 | 数据文件无完整性校验 | 磁盘错误可能导致静默数据损坏 |
| 单文件大小 | overnight 录制已达 60MB+ | 大文件影响加载性能 |

#### 6.1.2 并发访问风险

```rust
// main.rs:3072 - 扫描时读取文件
fn scan_recording_files() -> Vec<serde_json::Value> {
    // 读取文件统计信息时，文件可能正在被写入
    let frame_count = std::fs::read_to_string(&path)
        .map(|s| s.lines().count())
        .unwrap_or(0);
}
```

**问题**：录制过程中扫描可能得到不准确的帧数。

#### 6.1.3 路径兼容性问题

```rust
// pretrain-1775182186.csi.meta.json
"file_path": "data/recordings\\pretrain-1775182186.csi.jsonl"
```

使用 Windows 路径分隔符 `\`，在 Linux 环境可能导致路径解析问题。

### 6.2 边界限制

| 维度 | 当前限制 | 说明 |
|-----|---------|------|
| 单文件大小 | 无硬性限制 | 但大文件影响训练加载性能 |
| 帧率 | ~48 fps | 受 ESP32 和 UDP 带宽限制 |
| 子载波数 | 64/128 | 取决于 WiFi 带宽模式 (20MHz/40MHz) |
| 多节点 | 支持 2+ 节点 | 通过 node_id 区分 |
| 存储格式 | JSONL | 文本格式，压缩率低 |

### 6.3 改进建议

#### 6.3.1 短期优化

1. **添加文件锁机制**
   ```rust
   // 录制时创建 .recording.lock 文件
   // 扫描时跳过锁定文件
   ```

2. **路径标准化**
   ```rust
   use std::path::PathBuf;
   let normalized = PathBuf::from(path).to_slash_lossy(); // 统一使用 /
   ```

3. **增量元数据更新**
   ```rust
   // 每 1000 帧更新一次 meta.json
   // 避免会话结束时丢失全部元数据
   ```

#### 6.3.2 中期改进

1. **二进制格式支持**
   - 添加 `.csi.bin` 格式选项
   - 使用 Arrow/Parquet 提高压缩率和读取速度
   - 预估：60MB JSONL → ~15MB Parquet

2. **分片存储**
   ```
   data/recordings/
   ├── 2026-04-03/
   │   ├── session-001.csi.jsonl
   │   └── session-002.csi.jsonl
   └── 2026-04-04/
       └── session-003.csi.jsonl
   ```

3. **数据校验**
   ```json
   // meta.json 添加校验和
   {
     "checksum": "sha256:abc123...",
     "checksum_algorithm": "sha256"
   }
   ```

#### 6.3.3 长期架构

1. **时序数据库集成**
   - 评估 InfluxDB/TimescaleDB 存储高频 CSI 数据
   - 支持高效的时间范围查询和聚合

2. **数据版本控制**
   - 录制数据格式版本标记
   - 向后兼容的解析器

3. **自动数据清理策略**
   ```rust
   // 配置保留策略
   pub struct RetentionPolicy {
       pub max_age_days: u32,
       pub max_total_size_gb: f64,
       pub min_free_space_gb: f64,
   }
   ```

---

## 7. 附录

### 7.1 录制文件命名规范

```
{session_name}-{timestamp}.csi.jsonl
{session_name}-{timestamp}.csi.meta.json

示例：
- pretrain-1775182186.csi.jsonl
- overnight-1775217646.csi.jsonl
```

### 7.2 相关 ADR 文档

| ADR | 描述 |
|-----|------|
| ADR-018 | Raw CSI Frame Protocol |
| ADR-039 | ESP32 Edge Vitals Packet |
| ADR-069 | Feature Vector Packet |
| ADR-072 | WiFlow Architecture |
| ADR-076 | CSI Spectrogram Embeddings |

### 7.3 测试覆盖

`recording.rs` 包含单元测试：
- `default_recording_state_is_inactive` - 默认状态测试
- `recorded_frame_serializes_to_json` - 序列化测试
- `recording_session_deserializes` - 反序列化测试

---

*文档结束*
