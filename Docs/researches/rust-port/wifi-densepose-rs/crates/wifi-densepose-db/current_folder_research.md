# wifi-densepose-db Crate 研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-db`  
**研究时间**: 2026-04-05  
**执行器**: kimi (k2p5)  
**状态**: STUB (占位实现)

---

## 1. 场景与职责

### 1.1 定位与边界

`wifi-densepose-db` 是 WiFi-DensePose 系统的**数据库持久层 crate**，位于 workspace 架构中的存储边界上下文 (Storage Bounded Context)。根据 ADR-001 架构决策记录，该 crate 负责：

- **CSI 帧数据持久化**: 存储原始 Channel State Information 数据
- **姿态估计结果存储**: 保存神经网络推理生成的 PoseEstimate 数据
- **扫描会话管理**: 记录扫描会话元数据和配置
- **告警历史**: 存储 MAT (Mass Casualty Assessment Tool) 生成的告警记录

### 1.2 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose Workspace                  │
├─────────────────────────────────────────────────────────────┤
│  wifi-densepose-api/         ← 消费方 (REST API)            │
│  wifi-densepose-mat/         ← 消费方 (灾难检测)              │
│  wifi-densepose-signal/      ← 被调用方依赖 (CSI 数据)        │
│  wifi-densepose-nn/          ← 被调用方依赖 (推理结果)        │
├─────────────────────────────────────────────────────────────┤
│  wifi-densepose-db/          ← 本 crate (存储层)             │
│    ├── 实现 DataStore trait (来自 wifi-densepose-core)      │
│    ├── SQLx 关系型存储 (PostgreSQL/SQLite)                   │
│    └── Redis 缓存层 (可选)                                   │
├─────────────────────────────────────────────────────────────┤
│  wifi-densepose-core/        ← 依赖方 (trait 定义)           │
│    ├── DataStore trait                                      │
│    ├── AsyncDataStore trait                                 │
│    └── 核心数据类型 (CsiFrame, PoseEstimate, etc.)          │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 当前状态

**⚠️ 重要**: 该 crate 目前为 **STUB 状态** (占位实现)，仅包含：
- 空的 `lib.rs` (仅有一行文档注释)
- 无实际依赖声明 (`Cargo.toml` 中 `[dependencies]` 为空)
- 无测试代码
- 无 CI/CD 集成

---

## 2. 功能点目的

### 2.1 规划功能 (根据 README.md 和架构设计)

| 功能点 | 目的 | 优先级 |
|--------|------|--------|
| **双后端支持** | PostgreSQL (生产) + SQLite (单节点/嵌入式) | 高 |
| **Redis 缓存** | 低延迟姿态估计查询、会话状态、Pub/Sub | 中 |
| **迁移管理** | SQLx 嵌入式迁移，启动时自动应用 | 高 |
| **Repository 模式** | PoseRepository, SessionRepository, AlertRepository | 高 |
| **连接池** | 可配置的 sqlx::PgPool / sqlx::SqlitePool | 中 |
| **事务支持** | 多表写入的事务范围 (如幸存者检测+告警创建) | 中 |
| **时序优化** | 分区表和保留策略用于高频 CSI 帧存储 | 低 |

### 2.2 计划中的 Feature Flags

| Flag | 默认 | 描述 |
|------|------|------|
| `postgres` | no | 启用 PostgreSQL 后端 |
| `sqlite` | yes | 启用 SQLite 后端 |
| `redis` | no | 启用 Redis 缓存层 |

### 2.3 规划的数据库 Schema

```sql
-- CSI 帧表
CREATE TABLE csi_frames (
    id          UUID PRIMARY KEY,
    session_id  UUID NOT NULL,
    timestamp   TIMESTAMPTZ NOT NULL,
    subcarriers BYTEA NOT NULL,
    antenna_id  INTEGER NOT NULL
);

-- 姿态估计表
CREATE TABLE pose_estimates (
    id          UUID PRIMARY KEY,
    frame_id    UUID REFERENCES csi_frames(id),
    timestamp   TIMESTAMPTZ NOT NULL,
    keypoints   JSONB NOT NULL,
    confidence  REAL NOT NULL
);

-- 扫描会话表
CREATE TABLE scan_sessions (
    id          UUID PRIMARY KEY,
    started_at  TIMESTAMPTZ NOT NULL,
    ended_at    TIMESTAMPTZ,
    config      JSONB NOT NULL
);
```

---

## 3. 具体技术实现

### 3.1 当前实现状态

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-db/src/lib.rs`

```rust
//! WiFi-DensePose database layer (stub)
```

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-db/Cargo.toml`

```toml
[package]
name = "wifi-densepose-db"
version.workspace = true
edition.workspace = true
description = "Database layer for WiFi-DensePose"
license.workspace = true
authors = ["rUv <ruv@ruv.net>", "WiFi-DensePose Contributors"]
repository.workspace = true
documentation.workspace = true
keywords = ["wifi", "database", "storage", "densepose", "persistence"]
categories = ["database", "science"]
readme = "README.md"

[dependencies]
# 当前为空 - 依赖未声明
```

### 3.2 依赖方 trait 定义 (来自 wifi-densepose-core)

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-core/src/traits.rs`

DataStore trait (第 335-407 行):

```rust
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

AsyncDataStore trait (第 495-537 行):

```rust
#[cfg(feature = "async")]
#[async_trait]
pub trait AsyncDataStore: Send + Sync {
    fn is_connected(&self) -> bool;
    async fn store_csi_frame(&self, frame: &CsiFrame) -> Result<(), StorageError>;
    async fn get_csi_frame(&self, id: &FrameId) -> Result<CsiFrame, StorageError>;
    async fn query_csi_frames(&self, options: &QueryOptions) -> Result<Vec<CsiFrame>, StorageError>;
    async fn store_pose_estimate(&self, estimate: &PoseEstimate) -> Result<(), StorageError>;
    async fn get_pose_estimate(&self, id: &FrameId) -> Result<PoseEstimate, StorageError>;
    async fn query_pose_estimates(&self, options: &QueryOptions) -> Result<Vec<PoseEstimate>, StorageError>;
    async fn get_recent_estimates(&self, count: usize) -> Result<Vec<PoseEstimate>, StorageError>;
    async fn delete_csi_frames_before(&self, timestamp: &Timestamp) -> Result<u64, StorageError>;
    async fn delete_pose_estimates_before(&self, timestamp: &Timestamp) -> Result<u64, StorageError>;
    fn stats(&self) -> StorageStats;
}
```

### 3.3 核心数据结构 (依赖 wifi-densepose-core)

**CsiFrame** (第 363-417 行):
```rust
pub struct CsiFrame {
    pub id: FrameId,                    // UUID
    pub metadata: CsiMetadata,          // 时间戳、设备ID、频段等
    pub data: Array2<Complex64>,        // 复数 CSI 数据 [空间流, 子载波]
    pub amplitude: Array2<f64>,         // 幅度数据
    pub phase: Array2<f64>,             // 相位数据 (弧度)
}
```

**PoseEstimate** (第 947-962 行):
```rust
pub struct PoseEstimate {
    pub id: FrameId,                    // 唯一标识
    pub timestamp: Timestamp,           // 时间戳
    pub source_signal_ids: Vec<FrameId>, // 源信号ID列表
    pub persons: Vec<PersonPose>,       // 检测到的人体姿态
    pub confidence: Confidence,         // 置信度 [0.0, 1.0]
    pub latency_ms: f32,                // 推理延迟 (毫秒)
    pub model_version: String,          // 模型版本
}
```

**QueryOptions** (第 285-299 行):
```rust
pub struct QueryOptions {
    pub limit: Option<usize>,           // 最大返回数量
    pub offset: Option<usize>,          // 跳过数量
    pub start_time: Option<Timestamp>,  // 开始时间 (含)
    pub end_time: Option<Timestamp>,    // 结束时间 (含)
    pub device_id: Option<String>,      // 设备ID过滤
    pub sort_order: SortOrder,          // 排序方式 (Asc/Desc)
}
```

**StorageStats** (第 410-422 行):
```rust
pub struct StorageStats {
    pub csi_frame_count: u64,           // CSI 帧总数
    pub pose_estimate_count: u64,       // 姿态估计总数
    pub total_size_bytes: u64,          // 总存储大小
    pub oldest_record: Option<Timestamp>, // 最早记录
    pub newest_record: Option<Timestamp>, // 最新记录
}
```

### 3.4 错误类型 (来自 wifi-densepose-core)

**StorageError** (第 366-437 行):
```rust
pub enum StorageError {
    ConnectionFailed { message: String },
    QueryFailed { query_type: String, message: String },
    RecordNotFound { table: String, id: String },
    DuplicateKey { table: String, key: String },
    TransactionError { message: String },
    SerializationError { message: String },
    CacheError { message: String },
    MigrationError { message: String },
    CapacityExceeded { current: u64, limit: u64 },
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本 crate 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-db/
├── Cargo.toml              # 包配置 (依赖为空)
├── README.md               # 文档 (规划功能描述)
└── src/
    └── lib.rs              # 仅包含 stub 注释
```

### 4.2 依赖方关键文件

| 文件路径 | 作用 |
|----------|------|
| `crates/wifi-densepose-core/src/traits.rs` | DataStore / AsyncDataStore trait 定义 (第 335-537 行) |
| `crates/wifi-densepose-core/src/types.rs` | CsiFrame, PoseEstimate, QueryOptions, StorageStats 定义 |
| `crates/wifi-densepose-core/src/error.rs` | StorageError 定义 (第 366-437 行) |
| `crates/wifi-densepose-core/src/lib.rs` | 核心类型和 trait 的 re-export |

### 4.3 消费方 (调用本 crate 的代码)

**当前状态**: 无 crate 实际依赖 `wifi-densepose-db`

搜索 `wifi_densepose_db` 或 `wifi-densepose-db` 作为依赖的结果为空，说明：
1. 该 crate 尚未被集成到任何其他 crate 中
2. 所有需要持久化的功能目前使用内存存储 (如 MAT crate 中的 `InMemoryEventStore`)

**MAT crate 中的临时实现** (`crates/wifi-densepose-mat/src/lib.rs` 第 312-313 行):
```rust
let event_store: std::sync::Arc<dyn domain::events::EventStore> =
    std::sync::Arc::new(InMemoryEventStore::new());
```

---

## 5. 依赖与外部交互

### 5.1 当前依赖

**Cargo.toml 依赖**: 空

**Workspace 级可用依赖** (未声明但规划使用):

| 依赖 | Workspace 版本 | 用途 |
|------|----------------|------|
| `sqlx` | 0.7 | PostgreSQL/SQLite 异步 ORM |
| `redis` | 0.24 | 缓存和 Pub/Sub |
| `tokio` | 1.35 | 异步运行时 |
| `uuid` | 1.6 | UUID 生成和序列化 |
| `chrono` | 0.4 | 时间戳处理 |
| `serde` | 1.0 | JSON 序列化 |
| `serde_json` | 1.0 | JSON 处理 |
| `thiserror` | 1.0 | 错误定义 |
| `anyhow` | 1.0 | 错误处理 |

### 5.2 内部依赖

| Crate | 用途 |
|-------|------|
| `wifi-densepose-core` | DataStore trait, 核心数据类型, StorageError |
| `wifi-densepose-config` | 数据库连接配置 (规划中) |

### 5.3 外部系统交互

```
┌─────────────────────────────────────────────────────────────┐
│                    wifi-densepose-db                         │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   SQLx       │  │    Redis     │  │  Migration   │      │
│  │  (PostgreSQL)│  │   (Cache)    │  │   Manager    │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                 │              │
│         ▼                 ▼                 ▼              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  PostgreSQL  │  │ Redis Server │  │  SQL Files   │      │
│  │   (可选)      │  │   (可选)     │  │ (embedded)   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                             │
│  ┌──────────────┐                                          │
│  │   SQLite     │  ← 默认/嵌入式部署                        │
│  └──────────────┘                                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 严重程度 | 描述 |
|------|----------|------|
| **STUB 状态** | 🔴 高 | crate 完全未实现，阻塞持久化功能 |
| **无依赖声明** | 🔴 高 | Cargo.toml 中缺少 sqlx, redis 等必要依赖 |
| **无测试覆盖** | 🟡 中 | 零测试代码，无法验证功能正确性 |
| **架构漂移** | 🟡 中 | MAT crate 已使用 InMemoryEventStore，可能形成技术债务 |
| **无 CI 集成** | 🟢 低 | 未配置自动化测试和发布流程 |

### 6.2 技术边界

1. **数据量边界**: CSI 帧数据高频产生 (1000Hz 采样率)，需要：
   - 时序数据库或分区表策略
   - 数据保留策略 (TTL)
   - 压缩存储

2. **延迟边界**: 姿态估计查询需要低延迟 (< 100ms)：
   - Redis 缓存层必须实现
   - 连接池配置优化

3. **兼容性边界**: 
   - SQLite 适合单节点/嵌入式 (WASM 不支持)
   - PostgreSQL 适合生产多节点部署

### 6.3 改进建议

#### 短期 (立即执行)

1. **声明依赖** (`Cargo.toml`):
```toml
[dependencies]
wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
sqlx = { workspace = true, features = ["runtime-tokio", "postgres", "sqlite"] }
redis = { workspace = true, optional = true }
tokio = { workspace = true }
uuid = { workspace = true }
chrono = { workspace = true }
serde = { workspace = true }
serde_json = { workspace = true }
thiserror = { workspace = true }
tracing = { workspace = true }

[features]
default = ["sqlite"]
postgres = ["sqlx/postgres"]
sqlite = ["sqlx/sqlite"]
redis = ["dep:redis"]
```

2. **实现基础结构**:
```rust
// lib.rs 基础框架
pub mod error;
pub mod repository;
pub mod connection;
pub mod migration;

use wifi_densepose_core::{DataStore, AsyncDataStore, StorageError};

pub struct Database {
    pool: sqlx::AnyPool,
    config: DatabaseConfig,
}

impl Database {
    pub async fn connect(url: &str) -> Result<Self, StorageError> {
        // 实现连接逻辑
    }
    
    pub async fn run_migrations(&self) -> Result<(), StorageError> {
        // 实现迁移逻辑
    }
}
```

#### 中期 (1-2 周)

3. **实现 Repository 模式**:
   - `PoseRepository`: 姿态估计 CRUD
   - `CsiFrameRepository`: CSI 帧存储和查询
   - `SessionRepository`: 扫描会话管理
   - `AlertRepository`: 告警历史

4. **集成到 MAT crate**:
   - 替换 `InMemoryEventStore` 为持久化实现
   - 添加数据库配置到 `DisasterConfig`

5. **添加测试**:
   - 单元测试 (使用 sqlx 的测试特性)
   - 集成测试 (使用 testcontainers 或内存数据库)

#### 长期 (1 月+)

6. **性能优化**:
   - 实现 Redis 缓存层
   - 添加连接池监控
   - 实现数据分区策略

7. **可观测性**:
   - 存储指标导出 (prometheus)
   - 查询性能追踪
   - 慢查询日志

8. **WASM 兼容性**:
   - 评估 IndexedDB 作为 WASM 目标存储
   - 条件编译隔离 SQLite (WASM 不支持)

### 6.4 参考实现模式

可以参考以下成熟项目的数据库层设计：

1. **SeaORM**: 如果考虑切换 ORM
2. **sqlx::migrate**: 迁移管理
3. **deadpool**: 连接池替代方案

---

## 附录 A: 相关文件清单

### A.1 本 crate 文件
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-db/Cargo.toml`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-db/src/lib.rs`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-db/README.md`

### A.2 依赖方文件
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-core/src/traits.rs` (DataStore trait)
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-core/src/types.rs` (核心数据类型)
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-core/src/error.rs` (StorageError)
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-core/src/lib.rs` (re-exports)

### A.3 消费方文件 (当前使用内存存储)
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/lib.rs` (InMemoryEventStore)

### A.4 架构文档
- `rust-port/wifi-densepose-rs/docs/adr/ADR-001-workspace-structure.md`
- `rust-port/wifi-densepose-rs/Cargo.toml` (workspace 配置)

---

## 附录 B: 代码统计

| 指标 | 数值 |
|------|------|
| Rust 源文件数 | 1 |
| 代码行数 | 1 (仅注释) |
| 测试文件数 | 0 |
| 测试代码行数 | 0 |
| 依赖 crate 数 | 0 (声明) / 18+ (规划) |

---

*文档结束*
