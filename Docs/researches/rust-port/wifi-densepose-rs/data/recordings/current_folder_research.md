# WiFi-DensePose CSI Recordings 研究文档

> 研究对象：`rust-port/wifi-densepose-rs/data/recordings`
> 执行器：kimi (k2p5)
> 研究时间：2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`data/recordings` 是 WiFi-DensePose Rust 实现的核心数据存储目录，专门用于存储 **CSI (Channel State Information) 录制数据**。该目录位于 `wifi-densepose-rs` 项目的数据层，是 sensing server 与训练 pipeline 之间的数据交换枢纽。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **实时录制存储** | 接收来自 ESP32 或 Windows WiFi 的 CSI 帧数据，持久化为 JSONL 格式 |
| **训练数据源** | 为 `wifi-densepose-train` crate 提供带标签的 CSI 数据集 |
| **元数据管理** | 每个录制会话伴随 `.meta.json` 文件，记录会话元信息 |
| **API 数据服务** | 通过 REST API 提供录制列表、下载、删除等功能 |

### 1.3 系统上下文

```
┌─────────────────────────────────────────────────────────────────┐
│                      WiFi-DensePose System                       │
├─────────────────────────────────────────────────────────────────┤
│  Hardware Layer    │  ESP32 CSI Collector / Windows WiFi NIC    │
├─────────────────────────────────────────────────────────────────┤
│  Sensing Server    │  wifi-densepose-sensing-server (main.rs)   │
│                    │  ├── UDP port 5005 (ESP32)                 │
│                    │  ├── Windows WiFi pipeline                 │
│                    │  └── Recording API (recording.rs)          │
├─────────────────────────────────────────────────────────────────┤
│  Data Layer        │  **data/recordings/**  ← 当前研究对象       │
│                    │  ├── *.csi.jsonl    (CSI frame data)       │
│                    │  └── *.csi.meta.json (session metadata)    │
├─────────────────────────────────────────────────────────────────┤
│  Training Layer    │  wifi-densepose-train                      │
│                    │  └── dataset.rs (MmFiDataset adapter)      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 CSI 数据录制

录制功能由 `wifi-densepose-sensing-server/src/recording.rs` 实现，核心目的是：

1. **数据持久化**：将实时 CSI 流保存到磁盘，用于后续分析和模型训练
2. **标签关联**：支持为录制会话添加标签（如 "pose", "walking", "fall"），便于训练分类
3. **自动分段**：支持按时长自动停止录制，避免单文件过大

### 2.2 数据格式设计

#### JSONL 格式（每行一个 CSI 帧）

```json
{
  "timestamp": 1772470567.087,
  "subcarriers": [0.0, 3.0, 3.0, 7.28, ...],  // 56-114 个子载波幅度值
  "rssi": 0.0,
  "noise_floor": 0.0,
  "features": {
    "breathing_band_power": 37.64,
    "motion_band_power": 63.63,
    "spectral_power": 138.28,
    "variance": 50.64
  }
}
```

#### 元数据格式 (.meta.json)

```json
{
  "id": "rec_1772470567081-20260302_165607",
  "name": "rec_1772470567081",
  "label": "pose",
  "started_at": "2026-03-02T16:56:07.086251700+00:00",
  "ended_at": "2026-03-02T16:56:25.332065200+00:00",
  "frame_count": 253,
  "file_size_bytes": 252818,
  "file_path": "data/recordings\\rec_1772470567081-20260302_165607.csi.jsonl"
}
```

### 2.3 训练数据桥接

录制数据通过 `wifi-densepose-train/src/dataset.rs` 中的 `MmFiDataset` 适配器转换为训练样本：

- 支持从 NPY 格式（MM-Fi 数据集）加载
- 支持从 JSONL 录制文件解析（通过中间转换）
- 提供 `CsiSample` 结构统一数据接口

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### RecordedFrame（单帧 CSI 数据）

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct RecordedFrame {
    pub timestamp: f64,                    // Unix 时间戳（秒）
    pub subcarriers: Vec<f64>,             // 子载波幅度值数组
    pub rssi: f64,                         // 接收信号强度指示
    pub noise_floor: f64,                  // 噪声基底
    pub features: serde_json::Value,       // 提取的特征（呼吸/运动频带功率等）
}
```

#### RecordingSession（会话元数据）

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct RecordingSession {
    pub id: String,                        // 会话唯一标识
    pub name: String,                      // 显示名称
    pub label: Option<String>,             // 标签（用于训练分类）
    pub started_at: String,                // ISO-8601 开始时间
    pub ended_at: Option<String>,          // ISO-8601 结束时间
    pub frame_count: u64,                  // 帧计数
    pub file_size_bytes: u64,              // 文件大小
    pub file_path: String,                 // 文件路径
}
```

#### RecordingState（运行时状态）

```rust
pub struct RecordingState {
    pub active: bool,                      // 是否正在录制
    pub session_id: String,                // 会话 ID
    pub session_name: String,              // 会话名称
    pub label: Option<String>,             // 标签
    pub file_path: PathBuf,                // 文件路径
    pub frame_count: u64,                  // 当前帧数
    pub start_time: Instant,               // 开始时间
    pub started_at: String,                // ISO-8601 时间戳
    pub duration_secs: Option<u64>,        // 自动停止时长
}
```

### 3.2 核心流程

#### 录制启动流程

```rust
async fn start_recording(State(state): State<AppState>, Json(body): Json<StartRecordingRequest>) 
    -> Json<serde_json::Value> 
{
    // 1. 确保 recordings 目录存在
    tokio::fs::create_dir_all(RECORDINGS_DIR).await?;
    
    // 2. 检查是否已有活动录制
    if s.recording_state.active { return error; }
    
    // 3. 生成会话 ID: "{session_name}-{YYYYMMDD_HHMMSS}"
    let session_id = format!("{}-{}", body.session_name, chrono::Utc::now().format("%Y%m%d_%H%M%S"));
    
    // 4. 初始化 RecordingState
    s.recording_state = RecordingState { active: true, ... };
    
    // 5. 返回会话信息
}
```

#### 帧写入流程

```rust
pub async fn maybe_record_frame(
    state: &AppState,
    subcarriers: &[f64],
    rssi: f64,
    noise_floor: f64,
    features: &serde_json::Value,
) {
    // 1. 检查录制是否激活
    if !rec.active { return; }
    
    // 2. 检查自动停止条件
    if auto_stop { stop_recording_inner(state).await; return; }
    
    // 3. 构建 RecordedFrame
    let frame = RecordedFrame { timestamp, subcarriers, rssi, noise_floor, features };
    
    // 4. 序列化为 JSON
    let line = serde_json::to_string(&frame)?;
    
    // 5. 异步追加到文件
    append_line(&file_path, &line).await?;
    
    // 6. 递增帧计数
    s.recording_state.frame_count += 1;
}
```

#### 录制停止流程

```rust
async fn stop_recording_inner(state: &AppState) {
    // 1. 标记为非激活
    s.recording_state.active = false;
    
    // 2. 构建 RecordingSession 元数据
    let session = RecordingSession { ... };
    
    // 3. 写入 .meta.json 文件
    let meta_path = s.recording_state.file_path.with_extension("meta.json");
    tokio::fs::write(&meta_path, serde_json::to_string_pretty(&session)?).await?;
}
```

### 3.3 REST API 端点

| 方法 | 端点 | 功能 |
|------|------|------|
| POST | `/api/v1/recording/start` | 启动录制会话 |
| POST | `/api/v1/recording/stop` | 停止当前录制 |
| GET | `/api/v1/recording/list` | 列出所有录制会话 |
| GET | `/api/v1/recording/download/:id` | 下载指定录制文件 |
| DELETE | `/api/v1/recording/:id` | 删除指定录制 |

### 3.4 文件命名规范

```
{session_name}-{YYYYMMDD_HHMMSS}.csi.jsonl
{session_name}-{YYYYMMDD_HHMMSS}.csi.meta.json
```

示例：
- `rec_1772470567081-20260302_165607.csi.jsonl`
- `rec_1772470567081-20260302_165607.csi.meta.json`

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件路径 | 行数 | 职责 |
|----------|------|------|
| `crates/wifi-densepose-sensing-server/src/recording.rs` | 486 | 录制 API 完整实现 |
| `crates/wifi-densepose-sensing-server/src/main.rs` | 4846 | Sensing Server 主程序，调用录制功能 |
| `crates/wifi-densepose-train/src/dataset.rs` | 1000+ | 训练数据集适配器 |

### 4.2 关键代码片段

#### 录制目录常量

```rust
// crates/wifi-densepose-sensing-server/src/recording.rs:31
pub const RECORDINGS_DIR: &str = "data/recordings";
```

#### 帧写入实现

```rust
// crates/wifi-densepose-sensing-server/src/recording.rs:175-185
async fn append_line(path: &Path, line: &str) -> std::io::Result<()> {
    use tokio::io::AsyncWriteExt;
    let mut file = tokio::fs::OpenOptions::new()
        .create(true)
        .append(true)
        .open(path)
        .await?;
    file.write_all(line.as_bytes()).await?;
    file.write_all(b"\n").await?;
    Ok(())
}
```

#### 元数据生成

```rust
// crates/wifi-densepose-sensing-server/src/recording.rs:197-217
let session = RecordingSession {
    id: s.recording_state.session_id.clone(),
    name: s.recording_state.session_name.clone(),
    label: s.recording_state.label.clone(),
    started_at: s.recording_state.started_at.clone(),
    ended_at: Some(ended_at),
    frame_count: s.recording_state.frame_count,
    file_size_bytes: std::fs::metadata(&s.recording_state.file_path)
        .map(|m| m.len())
        .unwrap_or(0),
    file_path: s.recording_state.file_path.to_string_lossy().to_string(),
};
```

### 4.3 现有录制文件分析

当前目录包含以下录制文件：

| 文件 | 大小 | 帧数 | 时长 | 标签 |
|------|------|------|------|------|
| `rec_1772470567081-20260302_165607.csi.jsonl` | 252,818 bytes | 253 | ~18秒 | "pose" |
| `rec_1772472968919-20260302_173608.csi.jsonl` | 2,810 bytes | 3 | - | - |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
wifi-densepose-sensing-server
├── wifi-densepose-core (CsiFrame, CsiMetadata 类型定义)
├── wifi-densepose-signal (信号处理，特征提取)
└── wifi-densepose-train (训练数据消费)

wifi-densepose-train
└── dataset.rs (MmFiDataset, CsiSample)
```

### 5.2 外部依赖

| Crate | 用途 |
|-------|------|
| `tokio` | 异步文件 I/O |
| `serde` / `serde_json` | JSON 序列化/反序列化 |
| `chrono` | 时间戳处理 |
| `axum` | REST API 框架 |
| `ndarray` / `ndarray-npy` | NPY 文件读写（训练侧） |

### 5.3 数据流向

```
ESP32/Windows WiFi → UDP/Netsh → sensing-server → recording.rs → data/recordings/*.csi.jsonl
                                                                    ↓
                                                            wifi-densepose-train
                                                                    ↓
                                                           dataset.rs (MmFiDataset)
                                                                    ↓
                                                           Model Training
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 影响 | 说明 |
|------|------|------|
| **路径分隔符不一致** | 中 | 元数据中 `file_path` 使用 Windows 反斜杠（`\\`），跨平台兼容性差 |
| **文件大小无限制** | 中 | 长时间录制可能产生超大 JSONL 文件，影响 I/O 性能 |
| **并发写入** | 低 | 当前实现假设单实例运行，多实例可能产生文件冲突 |
| **RSSI/Noise 零值** | 低 | 示例数据中 RSSI 和 noise_floor 均为 0.0，可能是模拟数据或未正确填充 |

### 6.2 边界条件

1. **子载波数量**：当前实现支持 56-114 个子载波（2.4GHz/5GHz）
2. **帧率**：默认 10 FPS（100ms tick），录制帧率与处理帧率一致
3. **存储格式**：纯文本 JSONL，未压缩，存储效率较低

### 6.3 改进建议

#### 短期（高优先级）

1. **统一路径格式**
   ```rust
   // 使用 PathBuf 的 display() 或 to_string_lossy() 确保跨平台一致
   file_path: path.to_slash_lossy().to_string(), // 使用 path-slash crate
   ```

2. **添加文件大小检查**
   ```rust
   const MAX_FILE_SIZE: u64 = 1024 * 1024 * 1024; // 1GB
   if file_size > MAX_FILE_SIZE { 
       // 自动分段或警告
   }
   ```

3. **RSSI 数据验证**
   - 在 `maybe_record_frame` 中添加 RSSI 范围检查
   - 如果 RSSI 为 0，记录警告日志

#### 中期（中优先级）

4. **压缩存储**
   - 使用 `zstd` 或 `gzip` 压缩 JSONL 文件
   - 参考 `CompressedCsiBuffer` 实现（`dataset.rs:522-693`）

5. **录制分段策略**
   - 按时间或文件大小自动分段
   - 支持滚动录制（保留最近 N 小时）

6. **数据完整性校验**
   - 添加 CRC32 或 SHA256 校验和
   - 在元数据中存储校验值

#### 长期（低优先级）

7. **数据库后端**
   - 支持 SQLite 或 PostgreSQL 存储，便于查询
   - 保留文件系统作为可选后端

8. **实时流式上传**
   - 支持录制同时上传到云端存储
   - 使用 `tokio::sync::mpsc` 实现生产者-消费者模式

### 6.4 测试覆盖

当前 `recording.rs` 包含基础单元测试（`tests` 模块）：

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn default_recording_state_is_inactive() { ... }
    
    #[test]
    fn recorded_frame_serializes_to_json() { ... }
    
    #[test]
    fn recording_session_deserializes() { ... }
}
```

**建议补充的测试：**

1. 并发录制测试（验证互斥逻辑）
2. 大文件写入性能测试
3. 磁盘满错误处理测试
4. 跨平台路径序列化测试

---

## 7. 附录

### 7.1 相关 ADR 参考

- ADR-018: ESP32 CSI 二进制帧格式
- ADR-022: 多 BSSID pipeline
- ADR-039: ESP32 Edge Vitals Packet
- ADR-040: WASM Output Packet

### 7.2 文件清单

```
data/recordings/
├── rec_1772470567081-20260302_165607.csi.jsonl      (252,818 bytes)
├── rec_1772470567081-20260302_165607.csi.meta.json  (335 bytes)
└── rec_1772472968919-20260302_173608.csi.jsonl      (2,810 bytes)
```

### 7.3 元数据字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | String | 会话唯一标识，格式：{name}-{timestamp} |
| `name` | String | 用户提供的会话名称 |
| `label` | Option<String> | 活动标签，用于训练分类（如 "pose", "walking"） |
| `started_at` | String | RFC-3339 格式开始时间 |
| `ended_at` | Option<String> | RFC-3339 格式结束时间 |
| `frame_count` | u64 | 录制的 CSI 帧总数 |
| `file_size_bytes` | u64 | JSONL 文件大小 |
| `file_path` | String | 文件相对路径 |

---

*文档生成时间：2026-04-05*
*研究范围：代码、配置、测试、数据文件*
