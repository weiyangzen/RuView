# model_manager.rs 深度研究文档

## 1. 场景与职责

`model_manager.rs` 是 WiFi-DensePose 感知服务器的模型管理模块，负责提供 RESTful API 端点来管理 `.rvf` (RuVector Format) 模型的全生命周期。该模块是 ADR-023 (Phase 7-8) 模型推理架构的核心组成部分，支持模型发现、加载、卸载以及 LoRA (Low-Rank Adaptation) 配置文件的动态切换。

### 核心职责
- **模型发现**: 扫描 `data/models/` 目录，识别所有可用的 `.rvf` 模型文件
- **模型元数据提取**: 使用 `RvfReader` 解析模型文件，提取 manifest、metadata、量化信息、LoRA 配置等
- **模型生命周期管理**: 提供加载/卸载/查询活跃模型的 API
- **LoRA 配置管理**: 支持多环境适配的 LoRA 配置文件激活与切换
- **运行时统计**: 跟踪模型推理帧数、平均推理延迟等性能指标

## 2. 功能点目的

### 2.1 模型发现与列表 (GET /api/v1/models)
**目的**: 允许客户端获取服务器上所有可用模型的概览信息，支持模型选择 UI。

**关键功能**:
- 异步扫描 `data/models/` 目录
- 解析每个 `.rvf` 文件的 segment 结构
- 提取模型版本、描述、PCK 分数、量化状态、LoRA 配置文件列表

### 2.2 模型详情查询 (GET /api/v1/models/:id)
**目的**: 获取特定模型的详细信息，用于模型详情页面展示。

### 2.3 模型加载 (POST /api/v1/models/load)
**目的**: 将指定模型加载到内存，供推理管道使用。

**关键流程**:
- 验证模型文件存在性
- 使用 `spawn_blocking` 在独立线程执行磁盘 I/O
- 解析模型权重到 `Vec<f32>`
- 更新 `AppStateInner.loaded_model` 状态

### 2.4 模型卸载 (POST /api/v1/models/unload)
**目的**: 释放模型占用的内存资源，切换回信号派生模式。

### 2.5 活跃模型查询 (GET /api/v1/models/active)
**目的**: 获取当前加载模型的运行时统计信息。

**返回信息**:
- 模型基础信息 (ID、文件名、版本)
- 运行时统计 (平均推理时间、处理帧数)
- 当前激活的 LoRA 配置文件

### 2.6 LoRA 配置管理
**目的**: 支持环境特定的模型微调，无需重新训练完整模型。

**API**:
- `GET /api/v1/models/lora/profiles`: 列出模型内嵌的所有 LoRA 配置
- `POST /api/v1/models/lora/activate`: 激活指定 LoRA 配置

## 3. 具体技术实现

### 3.1 数据结构

```rust
/// 模型摘要信息 (用于列表展示)
pub struct ModelInfo {
    pub id: String,                    // 模型标识符 (文件名去后缀)
    pub filename: String,              // 原始文件名
    pub version: String,               // 来自 manifest
    pub description: String,           // 来自 manifest
    pub size_bytes: u64,               // 文件大小
    pub created_at: String,            // 创建时间
    pub pck_score: Option<f64>,        // 训练最佳 PCK 分数
    pub has_quantization: bool,        // 是否包含量化信息
    pub lora_profiles: Vec<String>,    // 可用 LoRA 配置列表
    pub segment_count: usize,          // RVF segment 数量
}

/// 活跃模型运行时信息
pub struct ActiveModelInfo {
    pub model_id: String,
    pub filename: String,
    pub version: String,
    pub description: String,
    pub avg_inference_ms: f64,         // 平均推理延迟
    pub frames_processed: u64,         // 已处理帧数
    pub pose_source: String,           // "model_inference" 固定值
    pub lora_profiles: Vec<String>,
    pub active_lora_profile: Option<String>,
}

/// 加载的模型运行时状态
pub struct LoadedModelState {
    pub model_id: String,
    pub filename: String,
    pub version: String,
    pub description: String,
    pub lora_profiles: Vec<String>,
    pub active_lora_profile: Option<String>,
    pub weights: Vec<f32>,             // 模型权重数据
    pub frames_processed: u64,
    pub total_inference_ms: f64,       // 累计推理时间
    pub loaded_at: Instant,            // 加载时间戳
}
```

### 3.2 关键流程

#### 3.2.1 模型扫描流程 (`scan_models`)
```rust
async fn scan_models() -> Vec<ModelInfo> {
    // 1. 读取 data/models/ 目录
    // 2. 过滤 .rvf 文件
    // 3. 对每个文件:
    //    - 获取文件元数据 (大小)
    //    - spawn_blocking 调用 RvfReader::from_file 解析
    //    - 提取 manifest: version, description, created_at
    //    - 提取 metadata: training.best_pck
    //    - 检查 quant_info 存在性
    //    - 提取 lora_profiles 列表
    // 4. 按 ID 排序返回
}
```

#### 3.2.2 模型加载流程 (`load_model_from_disk`)
```rust
fn load_model_from_disk(model_id: &str) -> Result<LoadedModelState, String> {
    // 1. 构建文件路径: data/models/{model_id}.rvf
    // 2. RvfReader::from_file 解析文件
    // 3. 提取 manifest 字段
    // 4. 调用 reader.weights() 获取权重向量
    // 5. 构建 LoadedModelState 返回
}
```

#### 3.2.3 LoRA 激活流程 (`activate_lora`)
```rust
async fn activate_lora(State(state): State<AppState>, Json(body): Json<ActivateLoraRequest>) {
    // 1. 检查是否有模型已加载
    // 2. 验证 model_id 匹配当前活跃模型
    // 3. 检查请求的 profile_name 在 lora_profiles 列表中
    // 4. 更新 active_lora_profile 字段
    // 5. 返回激活成功响应
}
```

### 3.3 API 路由定义

```rust
pub fn routes() -> Router<AppState> {
    Router::new()
        .route("/api/v1/models", get(list_models))
        .route("/api/v1/models/active", get(active_model))
        .route("/api/v1/models/load", post(load_model))
        .route("/api/v1/models/unload", post(unload_model))
        .route("/api/v1/models/lora/activate", post(activate_lora))
        .route("/api/v1/models/lora/profiles", get(list_lora_profiles))
        .route("/api/v1/models/{id}", get(get_model))
}
```

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `RvfReader` | `crate::rvf_container::RvfReader` | 解析 RVF 容器文件 |
| `AppStateInner` | `super::AppStateInner` (main.rs) | 共享应用状态 |

### 4.2 外部依赖
| Crate | 用途 |
|-------|------|
| `axum` | HTTP 路由和请求处理 |
| `serde` | JSON 序列化/反序列化 |
| `tokio` | 异步运行时、spawn_blocking |
| `tracing` | 日志记录 |

### 4.3 关键代码位置
- **模型扫描**: 行 112-203 (`scan_models`)
- **模型加载**: 行 206-237 (`load_model_from_disk`)
- **API 处理器**: 行 241-425 (list/get/load/unload/active/lora)
- **路由定义**: 行 432-441 (`routes`)
- **单元测试**: 行 443-482

## 5. 依赖与外部交互

### 5.1 与 rvf_container.rs 的交互
`model_manager.rs` 重度依赖 `RvfReader` 来解析 `.rvf` 文件:

```rust
// 从文件解析 RVF 容器
let reader = RvfReader::from_file(&path_clone)?;

// 提取各类 segment 数据
let manifest = reader.manifest()?;
let metadata = reader.metadata()?;
let weights = reader.weights()?;
let quant_info = reader.quant_info()?;
let lora_profiles = reader.lora_profiles();
```

### 5.2 与 main.rs 的交互
通过 `AppStateInner` 共享状态:

```rust
// main.rs 中的状态字段 (相关部分)
struct AppStateInner {
    loaded_model: Option<LoadedModelState>,  // model_manager 写入
    model_loaded: bool,                      // 模型加载标志
    // ... 其他字段
}
```

### 5.3 与 training_api.rs 的交互
训练完成后，training_api 将新模型保存到 `data/models/`，model_manager 的扫描功能会自动发现新模型。

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 大模型文件加载阻塞
**问题**: `load_model_from_disk` 使用 `spawn_blocking`，但如果模型文件极大 (GB 级别)，仍可能长时间占用线程池。

**缓解**: 当前实现使用默认 spawn_blocking，对于超大模型应考虑:
- 分块读取和流式解析
- 使用 dedicated thread 而非线程池

#### 风险 2: 并发加载竞争
**问题**: 当前实现没有显式锁防止并发加载请求，多个快速连续的 load 请求可能导致状态不一致。

**代码位置**: 行 263-308

**建议**: 添加加载状态锁或队列机制。

#### 风险 3: 目录遍历安全问题
**问题**: `scan_models` 直接拼接路径，虽然模型 ID 来自文件名，但仍需防范路径遍历。

**状态**: 当前实现相对安全，因为 ID 来自实际目录遍历结果。

### 6.2 边界条件

| 边界条件 | 当前行为 | 评估 |
|----------|----------|------|
| models 目录不存在 | 返回空列表 | 合理 |
| RVF 文件解析失败 | 使用默认值填充 ModelInfo | 可接受，但可能静默失败 |
| 权重 segment 缺失 | 返回空 Vec | 模型加载会成功但推理会失败 |
| LoRA profile 不存在 | 返回 400 错误 | 正确 |
| 重复加载相同模型 | 重新加载覆盖 | 可接受 |

### 6.3 改进建议

#### 建议 1: 添加模型加载进度反馈
对于大模型，当前加载是阻塞的且没有进度反馈。建议:
- 添加 WebSocket 进度推送
- 或使用 SSE (Server-Sent Events) 返回加载进度

#### 建议 2: 模型版本兼容性检查
当前没有检查模型版本与服务器版本的兼容性。建议:
- 在 manifest 中添加 `min_server_version` 字段
- 加载时进行版本兼容性验证

#### 建议 3: 模型缓存机制
频繁切换模型时，每次都要重新从磁盘加载。建议:
- 添加 LRU 缓存，保留最近使用的 2-3 个模型
- 或者支持模型热切换 (LoRA 方式)

#### 建议 4: 异步权重加载
当前 `weights()` 是一次性加载所有权重到内存。对于超大模型:
- 支持按需加载 (lazy loading)
- 支持权重分片 (sharding)

#### 建议 5: 增强错误处理
当前某些错误使用默认值静默处理。建议:
- 添加详细的错误分类 (文件不存在、解析失败、格式不兼容等)
- 返回更详细的错误信息给客户端

### 6.4 测试覆盖
当前单元测试仅覆盖序列化逻辑 (行 443-482)。建议补充:
- 模型扫描的 mock 测试
- 加载/卸载的状态转换测试
- LoRA 激活的边界条件测试
- 并发加载的竞争条件测试
