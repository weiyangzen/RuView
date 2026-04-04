# recording.rs 深度研究文档

## 1. 场景与职责

`recording.rs` 是 WiFi-DensePose 感知服务器的 CSI (Channel State Information) 数据录制模块，负责提供 RESTful API 端点来管理 CSI 帧的录制、存储和回放。该模块支持将实时 CSI 数据保存为 `.csi.jsonl` 文件，用于后续的模型训练、算法验证和数据集构建。

### 核心职责
- **录制会话管理**: 启动、停止录制会话，支持自定义会话名称和标签
- **CSI 帧捕获**: 从主处理循环接收 CSI 帧并写入文件
- **自动停止**: 支持按持续时间自动停止录制
- **录制文件管理**: 列出、下载、删除录制文件
- **元数据管理**: 为每个录制生成配套的 `.meta.json` 文件

### 适用场景
- 训练数据收集: 录制带标签的 CSI 数据用于模型训练
- 算法验证: 录制测试数据用于离线算法验证
- 现场调试: 录制现场问题数据用于后续分析
- 数据集构建: 构建 MM-Fi 或 Wi-Pose 格式的数据集

## 2. 功能点目的

### 2.1 启动录制 (POST /api/v1/recording/start)
**目的**: 开始一个新的 CSI 录制会话。

**请求参数**:
- `session_name`: 会话显示名称
- `label`: 可选标签 (如 "walking", "sitting" 等活动标签)
- `duration_secs`: 可选自动停止时长

**处理流程**:
1. 创建 `data/recordings/` 目录
2. 检查是否已有活跃录制
3. 生成会话 ID: `{session_name}-{timestamp}`
4. 创建 `.csi.jsonl` 文件
5. 初始化 `RecordingState`

### 2.2 停止录制 (POST /api/v1/recording/stop)
**目的**: 停止当前录制并生成元数据文件。

**处理流程**:
1. 检查是否有活跃录制
2. 调用 `stop_recording_inner` 停止录制
3. 生成 `.meta.json` 元数据文件
4. 返回录制统计信息

### 2.3 帧录制 (`maybe_record_frame`)
**目的**: 在主处理循环的每个 tick 中调用，条件性地将 CSI 帧写入文件。

**设计特点**:
- 非阻塞设计: 如果未在录制，立即返回
- 自动停止检查: 检查是否超过 `duration_secs`
- 异步文件写入: 使用 Tokio 异步 I/O
- 帧计数器更新: 原子更新已录制帧数

### 2.4 录制列表 (GET /api/v1/recording/list)
**目的**: 获取所有录制会话的元数据列表。

**实现**: 扫描 `data/recordings/` 目录，读取所有 `.meta.json` 文件，按开始时间倒序排列。

### 2.5 录制下载 (GET /api/v1/recording/download/:id)
**目的**: 下载指定录制的原始 CSI 数据文件。

**返回**: `application/x-ndjson` 格式的 `.csi.jsonl` 文件。

### 2.6 录制删除 (DELETE /api/v1/recording/:id)
**目的**: 删除指定录制及其元数据文件。

**处理**: 同时删除 `.csi.jsonl` 和 `.meta.json` 文件。

## 3. 具体技术实现

### 3.1 数据结构

```rust
/// 启动录制请求
#[derive(Debug, Deserialize)]
pub struct StartRecordingRequest {
    pub session_name: String,
    pub label: Option<String>,
    pub duration_secs: Option<u64>,
}

/// 录制会话元数据
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct RecordingSession {
    pub id: String,
    pub name: String,
    pub label: Option<String>,
    pub started_at: String,      // ISO-8601 格式
    pub ended_at: Option<String>,
    pub frame_count: u64,
    pub file_size_bytes: u64,
    pub file_path: String,
}

/// 单帧 CSI 数据 (JSONL 格式)
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct RecordedFrame {
    pub timestamp: f64,          // Unix 时间戳 (秒)
    pub subcarriers: Vec<f64>,   // 子载波幅度
    pub rssi: f64,               // 接收信号强度
    pub noise_floor: f64,        // 噪声底
    pub features: serde_json::Value,  // 提取的特征
}

/// 录制运行时状态
pub struct RecordingState {
    pub active: bool,
    pub session_id: String,
    pub session_name: String,
    pub label: Option<String>,
    pub file_path: PathBuf,
    pub frame_count: u64,
    pub start_time: Instant,     // 用于计算持续时间
    pub started_at: String,      // ISO-8601 用于元数据
    pub duration_secs: Option<u64>,
}
```

### 3.2 关键流程

#### 3.2.1 启动录制流程
```rust
async fn start_recording(State(state): State<AppState>, Json(body): Json<StartRecordingRequest>) {
    // 1. 确保 recordings 目录存在
    tokio::fs::create_dir_all(RECORDINGS_DIR).await?;
    
    // 2. 检查是否已有活跃录制
    let mut s = state.write().await;
    if s.recording_state.active {
        return Json({"status": "error", "message": "..."});
    }
    
    // 3. 生成会话 ID 和文件路径
    let session_id = format!("{}-{}", 
        body.session_name.replace(' ', "_"),
        chrono::Utc::now().format("%Y%m%d_%H%M%S")
    );
    let file_name = format!("{session_id}.csi.jsonl");
    let file_path = PathBuf::from(RECORDINGS_DIR).join(&file_name);
    
    // 4. 初始化 RecordingState
    s.recording_state = RecordingState {
        active: true,
        session_id: session_id.clone(),
        session_name: body.session_name.clone(),
        label: body.label.clone(),
        file_path: file_path.clone(),
        frame_count: 0,
        start_time: Instant::now(),
        started_at: chrono::Utc::now().to_rfc3339(),
        duration_secs: body.duration_secs,
    };
    
    // 5. 返回成功响应
    Json({"status": "recording", "session_id": ...})
}
```

#### 3.2.2 帧录制流程
```rust
pub async fn maybe_record_frame(
    state: &AppState,
    subcarriers: &[f64],
    rssi: f64,
    noise_floor: f64,
    features: &serde_json::Value,
) {
    // 1. 快速检查是否正在录制 (读锁)
    let (should_write, file_path, auto_stop) = {
        let s = state.read().await;
        let rec = &s.recording_state;
        if !rec.active { return; }
        
        // 检查自动停止条件
        let auto_stop = rec.duration_secs
            .map(|d| rec.start_time.elapsed().as_secs() >= d)
            .unwrap_or(false);
        
        (true, rec.file_path.clone(), auto_stop)
    };
    
    // 2. 自动停止
    if auto_stop {
        stop_recording_inner(state).await;
        return;
    }
    
    // 3. 构建帧数据
    let frame = RecordedFrame {
        timestamp: chrono::Utc::now().timestamp_millis() as f64 / 1000.0,
        subcarriers: subcarriers.to_vec(),
        rssi,
        noise_floor,
        features: features.clone(),
    };
    
    // 4. 序列化并写入
    let line = serde_json::to_string(&frame)?;
    append_line(&file_path, &line).await?;
    
    // 5. 更新帧计数 (写锁)
    let mut s = state.write().await;
    s.recording_state.frame_count += 1;
}
```

#### 3.2.3 停止录制流程
```rust
async fn stop_recording_inner(state: &AppState) {
    let mut s = state.write().await;
    if !s.recording_state.active { return; }
    
    s.recording_state.active = false;
    
    // 构建 RecordingSession 元数据
    let session = RecordingSession {
        id: s.recording_state.session_id.clone(),
        name: s.recording_state.session_name.clone(),
        // ... 其他字段
        ended_at: Some(chrono::Utc::now().to_rfc3339()),
        frame_count: s.recording_state.frame_count,
        file_size_bytes: std::fs::metadata(&s.recording_state.file_path)
            .map(|m| m.len()).unwrap_or(0),
    };
    
    // 写入 .meta.json 文件
    let meta_path = s.recording_state.file_path.with_extension("meta.json");
    let json = serde_json::to_string_pretty(&session)?;
    tokio::fs::write(&meta_path, json).await?;
    
    info!("Recording stopped: {} ({} frames)", session.id, session.frame_count);
}
```

### 3.3 API 路由

```rust
pub fn routes() -> Router<AppState> {
    Router::new()
        .route("/api/v1/recording/start", post(start_recording))
        .route("/api/v1/recording/stop", post(stop_recording))
        .route("/api/v1/recording/list", get(list_recordings))
        .route("/api/v1/recording/download/{id}", get(download_recording))
        .route("/api/v1/recording/{id}", delete(delete_recording))
}
```

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `AppStateInner` | `super::AppStateInner` (main.rs) | 共享应用状态 |
| `RecordingState` | 本文件行 69-88 | 录制运行时状态 |

### 4.2 外部依赖
| Crate | 用途 |
|-------|------|
| `axum` | HTTP 路由和响应处理 |
| `serde` | JSON 序列化/反序列化 |
| `tokio` | 异步文件 I/O |
| `chrono` | 时间戳格式化 |
| `tracing` | 日志记录 |

### 4.3 代码位置
- **请求类型定义**: 行 35-41, 43-54, 56-64
- **RecordingState 定义**: 行 66-104
- **帧录制函数**: 行 111-173 (`maybe_record_frame`)
- **文件追加**: 行 175-185 (`append_line`)
- **停止录制内部**: 行 190-223 (`stop_recording_inner`)
- **会话列表**: 行 226-251 (`list_sessions`)
- **API 处理器**: 行 255-425 (start/stop/list/download/delete)
- **路由定义**: 行 429-442 (`routes`)
- **单元测试**: 行 444-486

## 5. 依赖与外部交互

### 5.1 与 main.rs 的交互

#### 5.1.1 AppStateInner 中的录制字段
```rust
// main.rs 中 AppStateInner 的录制相关字段
struct AppStateInner {
    // ... 其他字段 ...
    
    // 录制字段 (行 493-503)
    recordings: Vec<serde_json::Value>,
    recording_active: bool,
    recording_start_time: Option<Instant>,
    recording_current_id: Option<String>,
    recording_stop_tx: Option<tokio::sync::watch::Sender<bool>>,
    
    // 与 recording.rs 共享的 RecordingState
    recording_state: RecordingState,  // 行 69-88
}
```

#### 5.1.2 在主循环中调用录制
```rust
// main.rs 中的 tick 循环 (简化)
async fn process_frame(...) {
    // ... 特征提取 ...
    
    // 调用录制 (行 111-173)
    recording::maybe_record_frame(
        &state,
        &frame.amplitudes,
        frame.rssi as f64,
        frame.noise_floor as f64,
        &serde_json::json!({"motion": motion_score}),
    ).await;
    
    // ... 其他处理 ...
}
```

### 5.2 与 training_api.rs 的交互

```rust
// training_api.rs 使用录制的数据
use crate::recording::{RecordedFrame, RECORDINGS_DIR};

// 加载录制文件进行训练
async fn load_recording_frames(dataset_ids: &[String]) -> Vec<RecordedFrame> {
    for id in dataset_ids {
        let file_path = PathBuf::from(RECORDINGS_DIR).join(format!("{id}.csi.jsonl"));
        // 读取并解析 RecordedFrame ...
    }
}
```

### 5.3 数据流
```
┌─────────────────────────────────────────────────────────────────┐
│                        录制数据流                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐    ┌──────────────┐    ┌──────────────────┐   │
│  │ ESP32/WiFi  │───→│  main.rs     │───→│ maybe_record_    │   │
│  │ CSI Frame   │    │ process_tick │    │ frame()          │   │
│  └─────────────┘    └──────────────┘    └──────────────────┘   │
│                                                    │            │
│                                                    ▼            │
│                                         ┌──────────────────┐   │
│                                         │ data/recordings/ │   │
│                                         │ {id}.csi.jsonl   │   │
│                                         └──────────────────┘   │
│                                                    │            │
│                          ┌─────────────────────────┘            │
│                          ▼                                      │
│               ┌─────────────────────┐                          │
│               │ training_api.rs     │                          │
│               │ load_recording_     │                          │
│               │ frames()            │                          │
│               └─────────────────────┘                          │
│                          │                                      │
│                          ▼                                      │
│               ┌─────────────────────┐                          │
│               │ Feature extraction  │                          │
│               │ Model training      │                          │
│               └─────────────────────┘                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 磁盘空间耗尽
**问题**: 长时间录制或高帧率录制可能耗尽磁盘空间。

**当前状态**: 没有磁盘空间检查。

**建议**: 
- 启动录制前检查可用空间
- 录制过程中定期监控
- 设置最大录制文件大小限制

#### 风险 2: 文件写入失败
**问题**: 磁盘故障或权限问题可能导致写入失败，但错误仅记录日志。

**代码位置**: 行 163-166

```rust
if let Err(e) = append_line(&file_path, &line).await {
    warn!("Failed to write recording frame: {e}");
    return;
}
```

**建议**: 添加写入失败后的优雅处理，如停止录制并通知客户端。

#### 风险 3: 并发录制冲突
**问题**: 当前通过 `active` 标志防止并发录制，但在分布式或多进程场景下可能不够。

**建议**: 使用文件锁或数据库记录录制状态。

### 6.2 边界条件

| 边界条件 | 当前行为 | 评估 |
|----------|----------|------|
| recordings 目录不存在 | 自动创建 | 正确 |
| 已有活跃录制时启动新录制 | 返回错误 | 正确 |
| 磁盘满 | 写入失败，记录日志 | 需要改进 |
| 文件名冲突 | 时间戳确保唯一性 | 正确 |
| 录制期间服务器崩溃 | 数据丢失，无元数据 | 需要改进 |
| 空 session_name | 使用生成的 ID | 可接受 |
| duration_secs = 0 | 立即触发自动停止 | 可能意外 |

### 6.3 改进建议

#### 建议 1: 添加录制健康检查
```rust
// 定期检查
async fn recording_health_check(state: &AppState) {
    // 检查磁盘空间
    // 检查写入速率
    // 检查文件句柄
}
```

#### 建议 2: 崩溃恢复机制
使用预写日志 (WAL) 模式:
1. 每帧写入后 `fsync`
2. 定期更新 `.meta.json` (不只是停止时)
3. 启动时扫描未完成的录制，提供恢复选项

#### 建议 3: 录制压缩
对于长时间录制，考虑:
- 实时压缩 (gzip/zstd)
- 分块存储 (每 1000 帧一个文件)
- 自动清理旧录制

#### 建议 4: 录制预览
添加 API 获取录制的统计预览:
```rust
GET /api/v1/recording/:id/preview
{
    "frame_count": 1000,
    "duration_secs": 100.5,
    "avg_rssi": -45.2,
    "activity_distribution": {"walking": 0.6, "sitting": 0.4}
}
```

#### 建议 5: 批量导出
支持将多个录制合并导出为数据集格式:
```rust
POST /api/v1/recording/export
{
    "recording_ids": ["rec1", "rec2"],
    "format": "mmfi"  // 或 "wipose"
}
```

#### 建议 6: 录制加密
对于敏感场景，支持录制文件加密:
- 使用 AES-256-GCM 加密 JSONL 内容
- 密钥通过环境变量或 KMS 管理

### 6.4 测试覆盖分析
当前测试覆盖 (行 444-486):
- ✅ RecordingState 默认值
- ✅ RecordedFrame JSON 序列化
- ✅ RecordingSession 反序列化

**建议补充测试**:
- 文件 I/O 的 mock 测试
- 并发启动录制的竞争条件测试
- 大文件写入性能测试
- 磁盘满错误处理测试
- 自动停止功能测试
