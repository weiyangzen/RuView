# wifi-densepose-db 深度研究文档

## 基本信息

| 属性 | 值 |
|------|-----|
| **文件路径** | `rust-port/wifi-densepose-rs/crates/wifi-densepose-db/src/lib.rs` |
| **Crate 名称** | wifi-densepose-db |
| **版本** | 0.3.0 |
| **当前状态** | Stub（占位实现） |
| **所属 Workspace** | wifi-densepose-rs |

---

## 1. 场景与职责

### 1.1 定位与架构角色

`wifi-densepose-db` 是 WiFi-DensePose 系统的**数据库持久层（Storage Bounded Context）**，负责为整个系统提供统一的数据持久化能力。根据架构文档 ADR-001，该 crate 被设计为：

- **数据存储抽象层**：实现 `wifi-densepose-core` 中定义的 `DataStore` trait
- **多后端支持**：支持 PostgreSQL（生产环境）、SQLite（单节点/嵌入式）、Redis（缓存层）
- **领域事件持久化**：为 MAT（Mass Casualty Assessment Tool）等模块提供事件存储能力

### 1.2 业务场景

```
┌─────────────────────────────────────────────────────────────────┐
│                      WiFi-DensePose 系统架构                      │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ wifi-densepose │  │ wifi-densepose │  │ wifi-densepose-mat   │  │
│  │    -api      │  │ -sensing-server│  │  (灾难幸存者检测)     │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│         │                 │                     │              │
│         └─────────────────┼─────────────────────┘              │
│                           ▼                                    │
│              ┌────────────────────────┐                        │
│              │   wifi-densepose-db    │  ← 本研究对象          │
│              │   (DataStore 实现)      │                        │
│              └───────────┬────────────┘                        │
│                          │                                     │
│         ┌────────────────┼────────────────┐                   │
│         ▼                ▼                ▼                   │
│    ┌─────────┐     ┌─────────┐     ┌─────────┐               │
│    │PostgreSQL│     │ SQLite  │     │  Redis  │               │
│    │(生产)   │     │(嵌入式) │     │ (缓存)  │               │
│    └─────────┘     └─────────┘     └─────────┘               │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责

1. **CSI 帧持久化**：存储原始 Channel State Information 数据
2. **姿态估计结果存储**：保存 DensePose 推理结果（17个COCO关键点）
3. **会话管理**：扫描会话的生命周期管理
4. **警报历史**：MAT 模块的幸存者检测警报记录
5. **领域事件存储**：为 Event Sourcing 提供持久化支持

---

## 2. 功能点目的

### 2.1 当前实现状态

当前 `lib.rs` 仅为占位实现：

```rust
//! WiFi-DensePose database layer (stub)
```

该 crate 尚未实现实际功能，但已定义了明确的接口契约。

### 2.2 计划功能清单（基于 README 和架构文档）

| 功能模块 | 目的 | 优先级 |
|---------|------|--------|
| `Database` | 连接管理和连接池 | 高 |
| `PoseRepository` | 姿态估计数据的 CRUD | 高 |
| `SessionRepository` | 扫描会话管理 | 中 |
| `AlertRepository` | 警报记录管理 | 中 |
| `CsiFrameRepository` | CSI 原始数据存储 | 中 |
| `EventStore` | 领域事件持久化 | 高 |
| Migration 系统 | 数据库版本管理 | 高 |

### 2.3 与核心 Trait 的契约

根据 `wifi-densepose-core/src/traits.rs` 中的 `DataStore` trait 定义，本 crate 需要实现以下接口：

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

---

## 3. 具体技术实现

### 3.1 依赖分析

**Cargo.toml 依赖（当前为空）**：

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
# 当前无任何依赖声明
```

**Workspace 中已定义的依赖（计划使用）**：

```toml
# 来自 workspace Cargo.toml
sqlx = { version = "0.7", features = ["runtime-tokio", "postgres", "sqlite", "uuid", "chrono", "json"] }
redis = { version = "0.24", features = ["tokio-comp", "connection-manager"] }
tokio = { version = "1.35", features = ["full"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
uuid = { version = "1.6", features = ["v4", "serde"] }
chrono = { version = "0.4", features = ["serde"] }
thiserror = "1.0"
anyhow = "1.0"
```

### 3.2 数据模型设计（基于 README 规划）

#### 3.2.1 计划中的数据库 Schema

```sql
-- CSI 帧表：存储原始信道状态信息
CREATE TABLE csi_frames (
    id          UUID PRIMARY KEY,
    session_id  UUID NOT NULL,
    timestamp   TIMESTAMPTZ NOT NULL,
    subcarriers BYTEA NOT NULL,        -- 二进制存储子载波数据
    antenna_id  INTEGER NOT NULL,
    rssi_dbm    INTEGER,               -- 信号强度
    noise_floor_dbm INTEGER,           -- 噪声底
    channel     INTEGER,               -- WiFi 信道
    bandwidth_mhz INTEGER              -- 带宽
);

-- 姿态估计表：存储 DensePose 推理结果
CREATE TABLE pose_estimates (
    id          UUID PRIMARY KEY,
    frame_id    UUID REFERENCES csi_frames(id),
    timestamp   TIMESTAMPTZ NOT NULL,
    keypoints   JSONB NOT NULL,        -- 17个COCO关键点坐标
    confidence  REAL NOT NULL,         -- 整体置信度
    latency_ms  REAL,                  -- 推理延迟
    model_version TEXT                 -- 模型版本
);

-- 扫描会话表
CREATE TABLE scan_sessions (
    id          UUID PRIMARY KEY,
    started_at  TIMESTAMPTZ NOT NULL,
    ended_at    TIMESTAMPTZ,
    config      JSONB NOT NULL,        -- 会话配置
    device_id   TEXT,                  -- 设备标识
    status      TEXT                   -- active/completed/failed
);

-- 警报记录表（MAT模块）
CREATE TABLE alerts (
    id          UUID PRIMARY KEY,
    survivor_id UUID NOT NULL,
    zone_id     UUID NOT NULL,
    priority    INTEGER NOT NULL,      -- 优先级 1-5
    status      TEXT NOT NULL,         -- pending/acknowledged/resolved
    created_at  TIMESTAMPTZ NOT NULL,
    resolved_at TIMESTAMPTZ
);
```

### 3.3 核心数据结构（来自依赖 crate）

#### 3.3.1 CsiFrame（wifi-densepose-core/src/types.rs）

```rust
pub struct CsiFrame {
    pub id: FrameId,                    // UUID
    pub metadata: CsiMetadata,
    pub data: Array2<Complex64>,        // [spatial_streams, subcarriers]
    pub amplitude: Array2<f64>,         // 幅度
    pub phase: Array2<f64>,             // 相位
}

pub struct CsiMetadata {
    pub timestamp: Timestamp,
    pub device_id: DeviceId,
    pub frequency_band: FrequencyBand,  // 2.4GHz/5GHz/6GHz
    pub channel: u8,
    pub bandwidth_mhz: u16,
    pub antenna_config: AntennaConfig,
    pub rssi_dbm: i8,
    pub noise_floor_dbm: i8,
    pub sequence_number: u32,
}
```

#### 3.3.2 PoseEstimate（wifi-densepose-core/src/types.rs）

```rust
pub struct PoseEstimate {
    pub id: FrameId,
    pub timestamp: Timestamp,
    pub source_signal_ids: Vec<FrameId>,
    pub persons: Vec<PersonPose>,       // 检测到的人物列表
    pub confidence: Confidence,         // [0.0, 1.0]
    pub latency_ms: f32,
    pub model_version: String,
}

pub struct PersonPose {
    pub id: Option<u32>,
    pub keypoints: [Option<Keypoint>; MAX_KEYPOINTS],  // 17个关键点
    pub bounding_box: Option<BoundingBox>,
    pub confidence: Confidence,
}
```

### 3.4 查询选项

```rust
pub struct QueryOptions {
    pub limit: Option<usize>,
    pub offset: Option<usize>,
    pub start_time: Option<Timestamp>,
    pub end_time: Option<Timestamp>,
    pub device_id: Option<String>,
    pub sort_order: SortOrder,          // Ascending/Descending
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本 Crate 文件结构

```
wifi-densepose-db/
├── Cargo.toml              # 依赖配置（当前无实际依赖）
├── README.md               # 功能规划文档
└── src/
    └── lib.rs              # 占位实现（仅文档注释）
```

### 4.2 核心依赖文件

| 文件路径 | 作用 |
|---------|------|
| `wifi-densepose-core/src/traits.rs` | `DataStore` trait 定义（第335-407行） |
| `wifi-densepose-core/src/types.rs` | `CsiFrame`, `PoseEstimate` 等数据类型 |
| `wifi-densepose-core/src/error.rs` | `StorageError` 错误类型定义 |

### 4.3 消费者（调用方）

| Crate | 使用方式 | 相关文件 |
|-------|---------|---------|
| wifi-densepose-api | 计划用于 REST API 数据持久化 | `src/lib.rs` (stub) |
| wifi-densepose-mat | 领域事件存储需求 | `src/domain/events.rs` |
| wifi-densepose-sensing-server | CSI 录制数据管理 | `src/recording.rs` |
| wifi-densepose-config | 数据库连接配置 | `src/lib.rs` (stub) |

### 4.4 参考实现

| 文件 | 参考价值 |
|------|---------|
| `ruv-neural/ruv-neural-memory/src/persistence.rs` | Bincode/RVF 格式持久化实现 |
| `wifi-densepose-mat/src/domain/events.rs` | EventStore trait 定义（第482-495行） |

---

## 5. 依赖与外部交互

### 5.1 上游依赖（被调用）

```
wifi-densepose-db
    ├── wifi-densepose-core (DataStore trait, 核心类型)
    ├── sqlx (计划使用: PostgreSQL/SQLite)
    ├── redis (计划使用: 缓存层)
    ├── tokio (异步运行时)
    ├── serde (序列化)
    ├── uuid (ID生成)
    └── chrono (时间处理)
```

### 5.2 下游消费者（调用方）

```
wifi-densepose-api ──────┐
wifi-densepose-mat ──────┼──► wifi-densepose-db
wifi-densepose-config ───┘
```

### 5.3 与 MAT 模块的交互

MAT（Mass Casualty Assessment Tool）模块通过 `EventStore` trait 与本 crate 交互：

```rust
// wifi-densepose-mat/src/domain/events.rs
pub trait EventStore: Send + Sync {
    fn append(&self, event: DomainEvent) -> Result<(), crate::MatError>;
    fn all(&self) -> Result<Vec<DomainEvent>, crate::MatError>;
    fn since(&self, timestamp: DateTime<Utc>) -> Result<Vec<DomainEvent>, crate::MatError>;
    fn for_survivor(&self, survivor_id: &SurvivorId) -> Result<Vec<DomainEvent>, crate::MatError>;
}
```

当前 MAT 使用 `InMemoryEventStore` 实现，未来应迁移到 `wifi-densepose-db` 提供的持久化实现。

### 5.4 与 Sensing Server 的交互

Sensing Server 当前使用文件系统存储 CSI 录制数据（`recording.rs`），未来可迁移到数据库：

```rust
// 当前实现：文件系统存储
pub const RECORDINGS_DIR: &str = "data/recordings";

// 未来计划：通过 wifi-densepose-db 存储
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 严重程度 | 描述 |
|------|---------|------|
| 功能缺失 | **高** | 当前仅为占位实现，无法提供任何数据持久化能力 |
| 接口不稳定 | 中 | `DataStore` trait 可能在开发过程中变更 |
| 性能未知 | 中 | 未进行任何性能基准测试 |
| 数据兼容性 | 低 | 未来实现需考虑与现有文件格式（.csi.jsonl）的兼容 |

### 6.2 技术边界

#### 6.2.1 数据量边界

- **CSI 帧数据**：高频采集（1000Hz）产生大量数据，需考虑：
  - 时间分区表（Time-series partitioning）
  - 数据保留策略（Retention policy）
  - 压缩存储

- **姿态估计结果**：相对较小，但需支持快速查询最近 N 条记录

#### 6.2.2 并发边界

```rust
// DataStore trait 要求 Send + Sync
pub trait DataStore: Send + Sync {
    // 当前为同步接口
}

// 未来可能需要 async 版本（已规划在 traits.rs 第496-537行）
#[cfg(feature = "async")]
#[async_trait]
pub trait AsyncDataStore: Send + Sync {
    async fn store_csi_frame(&self, frame: &CsiFrame) -> Result<(), StorageError>;
    // ...
}
```

### 6.3 改进建议

#### 6.3.1 短期（立即实施）

1. **添加基础依赖**
   ```toml
   [dependencies]
   wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
   thiserror.workspace = true
   serde.workspace = true
   ```

2. **实现内存存储后端**
   - 先实现 `InMemoryDataStore` 用于测试
   - 验证 `DataStore` trait 的可用性

3. **添加 feature flags**
   ```toml
   [features]
   default = ["sqlite"]
   postgres = ["sqlx/postgres"]
   sqlite = ["sqlx/sqlite"]
   redis = ["dep:redis"]
   ```

#### 6.3.2 中期（1-2 周）

1. **SQLite 实现**
   - 使用 `sqlx` 实现基础 CRUD
   - 添加嵌入式迁移（embedded migrations）
   - 支持 `CsiFrame` 和 `PoseEstimate` 存储

2. **EventStore 实现**
   - 为 MAT 模块提供持久化事件存储
   - 支持事件回放（event replay）

3. **连接池管理**
   - 使用 `sqlx::Pool` 管理数据库连接
   - 配置连接池大小和超时

#### 6.3.3 长期（1 月+）

1. **PostgreSQL 支持**
   - 生产环境数据库支持
   - 时间分区表优化
   - 读写分离

2. **Redis 缓存层**
   - 热点数据缓存
   - Pub/Sub 事件分发
   - 会话状态管理

3. **数据迁移工具**
   - 从文件系统（.csi.jsonl）迁移到数据库
   - 数据导出/备份工具

4. **性能优化**
   - 批量插入（Batch insert）
   - 异步 I/O
   - 查询优化和索引

### 6.4 实现优先级建议

```
Phase 1: 基础框架
  ├── 添加依赖和 feature flags
  ├── 实现 InMemoryDataStore（用于测试）
  └── 添加单元测试

Phase 2: SQLite 支持
  ├── Schema 设计和迁移
  ├── SQLiteDataStore 实现
  └── 集成测试

Phase 3: 生产就绪
  ├── PostgreSQL 支持
  ├── Redis 缓存层
  └── 性能基准测试

Phase 4: 高级功能
  ├── EventStore 完整实现
  ├── 数据迁移工具
  └── 监控和可观测性
```

---

## 7. 参考资源

### 7.1 代码文件

- `rust-port/wifi-densepose-rs/crates/wifi-densepose-db/src/lib.rs` - 本研究对象
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-core/src/traits.rs` - DataStore trait 定义
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-core/src/types.rs` - 核心数据类型
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-core/src/error.rs` - 错误类型
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/domain/events.rs` - EventStore trait
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-memory/src/persistence.rs` - 持久化参考实现

### 7.2 文档

- `rust-port/wifi-densepose-rs/crates/wifi-densepose-db/README.md` - 功能规划
- `rust-port/wifi-densepose-rs/docs/adr/ADR-001-workspace-structure.md` - 架构决策记录
- `rust-port/wifi-densepose-rs/docs/ddd/README.md` - 领域驱动设计文档

---

*研究执行器: kimi (k2p5)*
*研究时间: 2026-04-05*
