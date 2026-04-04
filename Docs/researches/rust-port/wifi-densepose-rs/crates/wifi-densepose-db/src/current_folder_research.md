# wifi-densepose-db 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-db/src`  
> **研究时间**: 2026-04-05  
> **执行器**: kimi (k2p5)  
> **状态**: 当前 crate 为 **STUB（桩实现）**

---

## 1. 场景与职责

### 1.1 定位与架构角色

`wifi-densepose-db` 是 WiFi-DensePose 系统的**数据库持久层 crate**，位于 workspace 的存储边界上下文（Storage Bounded Context）中。根据 DDD 架构设计，它负责：

- **CSI 帧数据持久化**: 存储原始 Channel State Information 数据
- **姿态估计结果存储**: 保存神经网络推理生成的 PoseEstimate 结果
- **扫描会话管理**: 记录扫描会话元数据与配置
- **警报历史**: 存储 MAT (Mass Casualty Assessment Tool) 模块生成的警报记录
- **实时缓存**: 通过 Redis 提供低延迟的姿态估计查询

### 1.2 系统上下文

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         WiFi-DensePose Workspace                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐       │
│   │ wifi-densepose  │────▶│ wifi-densepose  │────▶│ wifi-densepose  │       │
│   │     -api        │     │     -mat        │     │    -desktop     │       │
│   │   (REST API)    │     │  (Disaster Resp)│     │   (Desktop App) │       │
│   └────────┬────────┘     └────────┬────────┘     └────────┬────────┘       │
│            │                       │                       │                │
│            └───────────────────────┼───────────────────────┘                │
│                                    │                                         │
│                                    ▼                                         │
│   ┌─────────────────────────────────────────────────────────────────┐       │
│   │                    wifi-densepose-db                            │       │
│   │              (Database Persistence Layer)                       │       │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │       │
│   │  │ PostgreSQL  │  │   SQLite    │  │         Redis           │  │       │
│   │  │  (Production)│  │ (Embedded)  │  │    (Cache/ PubSub)      │  │       │
│   │  └─────────────┘  └─────────────┘  └─────────────────────────┘  │       │
│   └─────────────────────────────────────────────────────────────────┘       │
│                                    ▲                                         │
│                                    │                                         │
│                           ┌────────┴────────┐                                │
│                           │ wifi-densepose  │                                │
│                           │     -core       │                                │
│                           │ (DataStore Trait)│                                │
│                           └─────────────────┘                                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.3 当前状态

**⚠️ 重要**: 该 crate 当前为 **STUB 状态**，仅包含占位代码：

```rust
//! WiFi-DensePose database layer (stub)
```

所有计划功能尚未实现，但架构设计和接口契约已在 `wifi-densepose-core` 中定义。

---

## 2. 功能点目的

### 2.1 计划功能清单

根据 README.md 和架构文档，该 crate 计划实现以下功能：

| 功能模块 | 目的 | 优先级 |
|---------|------|--------|
| **双后端支持** | PostgreSQL 用于生产，SQLite 用于单节点/嵌入式 | 高 |
| **Redis 缓存** | 连接池化的 Redis，用于低延迟姿态估计查询 | 高 |
| **SQLx 迁移** | 嵌入式 SQL 迁移，启动时自动应用 | 中 |
| **Repository 模式** | PoseRepository, SessionRepository, AlertRepository | 高 |
| **连接池管理** | 可配置的 sqlx::PgPool / sqlx::SqlitePool | 中 |
| **事务支持** | 多表写入的事务范围（如幸存者检测+警报创建） | 中 |
| **时序优化** | 分区表和保留策略，用于高频 CSI 帧存储 | 低 |

### 2.2 计划特性标志

```toml
[features]
postgres = ["sqlx/postgres"]  # 启用 PostgreSQL 后端
sqlite = ["sqlx/sqlite"]      # 启用 SQLite 后端（默认）
redis = ["dep:redis"]         # 启用 Redis 缓存层
```

---

## 3. 具体技术实现

### 3.1 依赖契约分析

当前 `Cargo.toml` 依赖配置：

```toml
[package]
name = "wifi-densepose-db"
version.workspace = true  # 继承 workspace version = "0.3.0"
edition.workspace = true  # 继承 2021 edition

[dependencies]
# 当前为空 - 所有依赖待添加
```

**Workspace 级预配置依赖**（计划使用）：

| 依赖 | 版本 | 用途 |
|------|------|------|
| `sqlx` | 0.7 | 异步 SQL 框架，支持 PostgreSQL/SQLite |
| `redis` | 0.24 | Redis 客户端，支持 tokio 兼容 |
| `wifi-densepose-core` | 0.3.0 | DataStore trait 定义 |

### 3.2 DataStore Trait 契约

**定义位置**: `wifi-densepose-core/src/traits.rs:335-407`

```rust
pub trait DataStore: Send + Sync {
    fn is_connected(&self) -> bool;
    
    // CSI 帧操作
    fn store_csi_frame(&self, frame: &CsiFrame) -> Result<(), StorageError>;
    fn get_csi_frame(&self, id: &FrameId) -> Result<CsiFrame, StorageError>;
    fn query_csi_frames(&self, options: &QueryOptions) -> Result<Vec<CsiFrame>, StorageError>;
    
    // 姿态估计操作
    fn store_pose_estimate(&self, estimate: &PoseEstimate) -> Result<(), StorageError>;
    fn get_pose_estimate(&self, id: &FrameId) -> Result<PoseEstimate, StorageError>;
    fn query_pose_estimates(&self, options: &QueryOptions) -> Result<Vec<PoseEstimate>, StorageError>;
    fn get_recent_estimates(&self, count: usize) -> Result<Vec<PoseEstimate>, StorageError>;
    
    // 数据清理
    fn delete_csi_frames_before(&self, timestamp: &Timestamp) -> Result<u64, StorageError>;
    fn delete_pose_estimates_before(&self, timestamp: &Timestamp) -> Result<u64, StorageError>;
    
    // 统计
    fn stats(&self) -> StorageStats;
}
```

**Async 版本**: `AsyncDataStore` trait (`traits.rs:498-537`)

### 3.3 核心数据结构

**CsiFrame** (`wifi-densepose-core/src/types.rs:363-417`):
```rust
pub struct CsiFrame {
    pub id: FrameId,                    // UUID v4
    pub metadata: CsiMetadata,          // 时间戳、设备ID、频段等
    pub data: Array2<Complex64>,        // 复数 CSI 数据 [spatial_streams, subcarriers]
    pub amplitude: Array2<f64>,         // 幅度（复数模）
    pub phase: Array2<f64>,             // 相位（复数角，弧度）
}
```

**PoseEstimate** (`wifi-densepose-core/src/types.rs:947-1009`):
```rust
pub struct PoseEstimate {
    pub id: FrameId,
    pub timestamp: Timestamp,           // 秒 + 纳秒
    pub source_signal_ids: Vec<FrameId>,
    pub persons: Vec<PersonPose>,       // COCO 格式 17 关键点
    pub confidence: Confidence,         // [0.0, 1.0]
    pub latency_ms: f32,
    pub model_version: String,
}
```

**StorageStats** (`wifi-densepose-core/src/traits.rs:410-422`):
```rust
pub struct StorageStats {
    pub csi_frame_count: u64,
    pub pose_estimate_count: u64,
    pub total_size_bytes: u64,
    pub oldest_record: Option<Timestamp>,
    pub newest_record: Option<Timestamp>,
}
```

### 3.4 计划数据库 Schema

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

### 3.5 错误处理契约

**StorageError** (`wifi-densepose-core/src/error.rs:366-437`):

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

### 4.1 当前文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-db/
├── Cargo.toml          # 包配置（无依赖）
├── README.md           # 详细设计文档
└── src/
    └── lib.rs          # 桩实现（41 字节）
```

### 4.2 依赖方代码路径

| 调用方 | 文件路径 | 依赖方式 |
|--------|----------|----------|
| wifi-densepose-api | `crates/wifi-densepose-api/src/lib.rs` | 计划依赖（当前 stub） |
| wifi-densepose-mat | `crates/wifi-densepose-mat/src/lib.rs` | 通过 EventStore 间接使用 |
| wifi-densepose-config | `crates/wifi-densepose-config/src/lib.rs` | 配置数据库连接 |

### 4.3 被依赖方代码路径

| 被调用方 | 文件路径 | 用途 |
|----------|----------|------|
| wifi-densepose-core | `crates/wifi-densepose-core/src/traits.rs:335` | DataStore trait |
| wifi-densepose-core | `crates/wifi-densepose-core/src/types.rs` | CsiFrame, PoseEstimate |
| wifi-densepose-core | `crates/wifi-densepose-core/src/error.rs:366` | StorageError |

### 4.4 Workspace 配置引用

- **Workspace 成员**: `Cargo.toml:8` 包含 `crates/wifi-densepose-db`
- **Workspace 依赖**: `Cargo.toml:135` 定义 `wifi-densepose-db = { version = "0.3.0", path = "..." }`
- **预配置依赖**: `Cargo.toml:69-70` 定义 `sqlx` 和 `redis`

---

## 5. 依赖与外部交互

### 5.1 内部依赖图

```
wifi-densepose-db
    │
    ├──▶ wifi-densepose-core (DataStore trait, 核心类型)
    │
    ├──▶ sqlx (计划 - 数据库访问)
    │       ├──▶ postgres (可选)
    │       └──▶ sqlite (默认)
    │
    └──▶ redis (计划 - 缓存层)
```

### 5.2 外部系统交互

| 外部系统 | 协议 | 用途 |
|----------|------|------|
| PostgreSQL | TCP/5432 | 生产数据持久化 |
| SQLite | 文件系统 | 嵌入式/单节点部署 |
| Redis | TCP/6379 | 缓存、Pub/Sub、会话状态 |

### 5.3 配置集成

计划从 `wifi-densepose-config` 获取配置：

```toml
[database]
url = "sqlite://data/wifi-densepose.db"
# 或
url = "postgres://user:pass@localhost/wifi_densepose"

[redis]
url = "redis://localhost:6379"
pool_size = 10
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险等级 | 描述 | 影响 |
|----------|------|------|
| 🔴 **高** | 完全未实现，阻塞数据持久化功能 | 系统无法保存 CSI 数据或姿态估计结果 |
| 🔴 **高** | 依赖方（api, mat）可能需要 mock 实现 | 集成测试困难 |
| 🟡 **中** | 高频 CSI 数据写入性能未知 | 可能成为系统瓶颈 |
| 🟡 **中** | 时序数据保留策略未定义 | 存储无限增长风险 |

### 6.2 技术边界

1. **SQLx 编译时检查**: 使用 SQLx 需要 `DATABASE_URL` 环境变量进行编译时查询验证
2. **SQLite 并发**: SQLite 在 WAL 模式下支持有限并发，不适合高写入场景
3. **Redis 连接池**: 需要合理配置连接池大小，避免连接耗尽
4. **序列化开销**: CSI 帧数据（`Array2<Complex64>`）序列化到 BYTEA 可能有性能开销

### 6.3 改进建议

#### 短期（MVP）

1. **实现 SQLite 后端**:
   ```rust
   pub struct SqliteDataStore {
       pool: SqlitePool,
   }
   
   impl DataStore for SqliteDataStore { ... }
   ```

2. **添加基本依赖**:
   ```toml
   [dependencies]
   sqlx = { workspace = true, features = ["sqlite", "runtime-tokio"] }
   wifi-densepose-core = { workspace = true }
   tokio = { workspace = true }
   ```

3. **实现迁移系统**:
   - 使用 `sqlx migrate` 或 `refinery`
   - 嵌入式迁移脚本

#### 中期

4. **实现 Repository 模式**:
   ```rust
   pub struct PoseRepository<T: DataStore> {
       store: T,
   }
   
   impl<T: DataStore> PoseRepository<T> {
       pub async fn find_recent(&self, count: usize) -> Result<Vec<PoseEstimate>, StorageError>;
       pub async fn insert(&self, estimate: &PoseEstimate) -> Result<(), StorageError>;
   }
   ```

5. **添加 PostgreSQL 支持**:
   - 特性标志 `postgres`
   - 共享连接池抽象

6. **Redis 缓存层**:
   - 姿态估计缓存（TTL: 5分钟）
   - 会话状态存储
   - Pub/Sub 事件分发

#### 长期

7. **时序数据库优化**:
   - 考虑 TimescaleDB 扩展（PostgreSQL）
   - 分区策略：按时间范围分区 `csi_frames_YYYY_MM`
   - 自动数据归档

8. **性能优化**:
   - 批量插入 API
   - 连接池动态调整
   - 读写分离（主从复制）

9. **监控与可观测性**:
   ```rust
   // 存储指标
   pub struct StorageMetrics {
       pub query_latency: Histogram,
       pub connection_pool_usage: Gauge,
       pub cache_hit_rate: Gauge,
   }
   ```

### 6.4 测试策略建议

```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    // 使用 sqlx::test 进行集成测试
    #[sqlx::test]
    async fn test_store_and_retrieve_csi_frame(pool: SqlitePool) {
        let store = SqliteDataStore::new(pool);
        let frame = create_test_csi_frame();
        
        store.store_csi_frame(&frame).await.unwrap();
        let retrieved = store.get_csi_frame(&frame.id).await.unwrap();
        
        assert_eq!(frame.id, retrieved.id);
    }
}
```

---

## 7. 相关文档引用

| 文档 | 路径 | 内容 |
|------|------|------|
| 当前 crate README | `crates/wifi-densepose-db/README.md` | 详细 API 设计 |
| DataStore trait | `crates/wifi-densepose-core/src/traits.rs:335` | 存储接口契约 |
| 核心类型 | `crates/wifi-densepose-core/src/types.rs` | CsiFrame, PoseEstimate |
| 错误类型 | `crates/wifi-densepose-core/src/error.rs:366` | StorageError |
| Workspace 配置 | `Cargo.toml:69-70` | sqlx, redis 依赖 |
| ADR-001 | `docs/adr/ADR-001-workspace-structure.md:20` | 架构决策记录 |

---

## 8. 总结

`wifi-densepose-db` 是 WiFi-DensePose 系统中负责数据持久化的关键 crate，但目前处于 **STUB 状态**。其设计目标是为 CSI 帧数据、姿态估计结果和警报历史提供双后端（PostgreSQL/SQLite）持久化，以及 Redis 缓存支持。

**关键发现**:
1. 接口契约已在 `wifi-densepose-core` 中完整定义（`DataStore` trait）
2. 依赖配置已在 workspace 级别准备就绪（sqlx, redis）
3. 调用方（api, mat, desktop）已规划但未实际集成
4. 需要优先实现 SQLite 后端以解锁 MVP 功能

**下一步行动建议**:
1. 实现 `SqliteDataStore` 结构体和 `DataStore` trait
2. 添加 SQLx 迁移系统
3. 集成到 `wifi-densepose-mat` 进行灾难响应数据持久化
4. 添加基准测试验证高频写入性能
