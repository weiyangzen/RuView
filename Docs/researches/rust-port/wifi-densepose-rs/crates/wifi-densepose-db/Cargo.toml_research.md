# wifi-densepose-db Cargo.toml 研究文档

> 研究目标: `rust-port/wifi-densepose-rs/crates/wifi-densepose-db/Cargo.toml`  
> 研究范围: 代码、脚本、配置、测试及实现上下文  
> 执行器: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位与边界

`wifi-densepose-db` 是 WiFi-DensePose 系统的**数据库持久层 crate**，位于 Rust 移植版工作空间的 `crates/wifi-densepose-db/` 目录。该 crate 目前处于**占位/Stub 状态**，仅包含最小化的 Cargo.toml 配置和空的 lib.rs 实现。

在系统架构中，该 crate 的职责边界如下：

- **上游调用方**: 
  - `wifi-densepose-api` - REST API 服务（文档中标记为依赖数据库持久层）
  - `wifi-densepose-config` - 配置管理（文档中标记为数据库层消费者）
  - `wifi-densepose-cli` - 命令行工具（潜在消费者）
  - `wifi-densepose-sensing-server` - 感知服务器（潜在消费者）
  
- **下游被调用方**:
  - 无直接下游 crate（作为叶子节点 crate）
  
- **同级依赖**:
  - `wifi-densepose-core` - 核心类型与 trait（预期依赖，DataStore trait 定义处）

### 1.2 架构角色

根据项目 ADR-001（Workspace Structure）文档，该 crate 被定义为：

> **wifi-densepose-db**: Database operations with SQLx

在 DDD 架构文档中归类为 **Storage bounded context**，负责：
- CSI 数据持久化
- 姿态估计结果存储
- 训练数据管理
- 配置/状态存储

---

## 2. 功能点目的

### 2.1 当前状态

该 crate 目前为**最小化占位实现**，功能尚未展开：

| 组件 | 状态 | 说明 |
|------|------|------|
| Cargo.toml | 骨架配置 | 仅包含包元数据，无实际依赖声明 |
| src/lib.rs | 空实现 | 仅包含模块级文档注释 "WiFi-DensePose database layer (stub)" |
| 依赖项 | 未声明 | [dependencies] 节为空 |
| 功能特性 | 未定义 | 无 [features] 节 |

### 2.2 预期功能（基于架构文档推断）

根据 README.md 和架构文档，`wifi-densepose-db` 预期实现：

1. **DataStore Trait 实现**
   - 实现 `wifi-densepose-core` 中定义的 `DataStore` trait
   - 提供统一的数据存储抽象接口

2. **多后端数据库支持**
   - **PostgreSQL**: 生产环境主数据库（通过 SQLx）
   - **SQLite**: 嵌入式/边缘部署场景
   - **Redis**: 缓存与会话存储

3. **数据模型管理**
   - CSI 原始数据记录
   - 姿态估计结果（Pose/Skeleton）
   - 训练样本与标签
   - 系统配置与元数据

4. **迁移与 Schema 管理**
   - 数据库迁移脚本
   - Schema 版本控制

---

## 3. 具体技术实现

### 3.1 包配置分析

```toml
[package]
name = "wifi-densepose-db"
version.workspace = true      # 继承 workspace.version = "0.3.0"
edition.workspace = true      # 继承 workspace.edition = "2021"
description = "Database layer for WiFi-DensePose"
license.workspace = true      # 继承 workspace.license = "MIT OR Apache-2.0"
authors = ["rUv <ruv@ruv.net>", "WiFi-DensePose Contributors"]
repository.workspace = true   # 继承 workspace.repository
documentation.workspace = true # 继承 workspace.documentation
keywords = ["wifi", "database", "storage", "densepose", "persistence"]
categories = ["database", "science"]
readme = "README.md"
```

**关键配置决策**:
- 使用 Workspace 继承机制保持版本一致性
- 关键字明确标识数据库与持久化领域
- 分类为 `database` + `science`，符合科学计算数据库定位

### 3.2 工作空间依赖上下文

该 crate 所在工作空间 (`rust-port/wifi-densepose-rs/Cargo.toml`) 已预配置以下数据库相关依赖：

```toml
[workspace.dependencies]
# Database
sqlx = { version = "0.7", features = ["runtime-tokio", "postgres", "sqlite", "uuid", "chrono", "json"] }
redis = { version = "0.24", features = ["tokio-comp", "connection-manager"] }

# Internal crates
wifi-densepose-db = { version = "0.3.0", path = "crates/wifi-densepose-db" }
```

**技术选型分析**:
- **SQLx 0.7**: 编译时检查 SQL + 异步运行时支持
  - `runtime-tokio`: 与系统其余部分共享 Tokio 运行时
  - `postgres` + `sqlite`: 双后端支持
  - `uuid` + `chrono` + `json`: 复杂类型支持
- **Redis 0.24**: 高性能缓存层
  - `tokio-comp`: Tokio 兼容
  - `connection-manager`: 连接池管理

### 3.3 当前代码结构

```
crates/wifi-densepose-db/
├── Cargo.toml          # 14 行，骨架配置
├── README.md           # 文档说明
└── src/
    └── lib.rs          # 1 行，仅模块文档
```

**lib.rs 内容**:
```rust
//! WiFi-DensePose database layer (stub)
```

---

## 4. 关键代码路径与文件引用

### 4.1 本 crate 文件

| 文件路径 | 行数 | 说明 |
|---------|------|------|
| `Cargo.toml` | 14 | 包配置，无依赖声明 |
| `src/lib.rs` | 1 | 空模块，仅文档注释 |
| `README.md` | - |  crate 说明文档（非代码） |

### 4.2 工作空间引用点

**Cargo.toml 工作空间定义** (`rust-port/wifi-densepose-rs/Cargo.toml`):
```toml
members = [
    # ...
    "crates/wifi-densepose-db",
    # ...
]

[workspace.dependencies]
wifi-densepose-db = { version = "0.3.0", path = "crates/wifi-densepose-db" }
```

**Cargo.lock 锁定条目**:
```
name = "wifi-densepose-db"
version = "0.3.0"
```

### 4.3 预期调用方（文档引用）

| 调用方 | 引用位置 | 引用方式 |
|--------|---------|---------|
| wifi-densepose-api | `crates/wifi-densepose-api/README.md:64` | 文档标记为依赖 |
| wifi-densepose-config | `crates/wifi-densepose-config/README.md:83` | 文档标记为消费者 |
| 工作空间 | `crates/README.md:34` | crates 索引表 |

---

## 5. 依赖与外部交互

### 5.1 当前依赖状态

```toml
[dependencies]
# 空 - 未声明任何依赖
```

### 5.2 预期依赖（基于架构推断）

当功能完全实现时，预期依赖包括：

**核心依赖**:
```toml
[dependencies]
# 错误处理
thiserror.workspace = true
anyhow.workspace = true

# 序列化
serde.workspace = true
serde_json.workspace = true

# 异步运行时
tokio.workspace = true

# 日志
tracing.workspace = true

# 数据库
sqlx.workspace = true
redis.workspace = true

# 时间处理
chrono = { version = "0.4", features = ["serde"] }

# UUID
uuid = { version = "1.6", features = ["v4", "serde"] }

# 内部 crate
wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
```

### 5.3 与其他 crate 的关系

```
wifi-densepose-db (当前: 孤立节点)
    │
    ├── 预期依赖 ──> wifi-densepose-core (DataStore trait)
    │
    ├── 预期被依赖 <── wifi-densepose-api (REST API)
    ├── 预期被依赖 <── wifi-densepose-config (配置管理)
    └── 预期被依赖 <── wifi-densepose-cli (CLI 工具)
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险等级 | 问题 | 影响 |
|---------|------|------|
| **高** | 完全空实现 | 阻塞依赖该 crate 的功能开发 |
| **高** | 无依赖声明 | 无法编译任何实际数据库代码 |
| **中** | 无测试覆盖 | 无法验证数据库操作正确性 |
| **中** | 无 CI 集成 | 无法自动检测编译失败 |

### 6.2 架构边界

**设计约束**:
1. **SQLx 编译时检查**: 使用 SQLx 需要在编译时连接数据库或使用离线模式
2. **多后端兼容性**: PostgreSQL (生产) vs SQLite (边缘) 的 SQL 方言差异
3. **异步要求**: 必须与 Tokio 运行时兼容
4. **WASM 限制**: 若未来需要 WASM 支持，需考虑 `wasm32-unknown-unknown` 目标限制

### 6.3 改进建议

#### 短期（立即执行）

1. **添加基础依赖**
   ```toml
   [dependencies]
   thiserror.workspace = true
   anyhow.workspace = true
   serde.workspace = true
   tokio.workspace = true
   tracing.workspace = true
   wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
   ```

2. **定义 DataStore trait 骨架**
   ```rust
   // src/lib.rs
   use wifi_densepose_core::DataStore;
   
   pub struct SqlxDataStore {
       // TODO: 实现
   }
   
   #[async_trait]
   impl DataStore for SqlxDataStore {
       // TODO: 实现方法
   }
   ```

3. **添加编译占位测试**
   ```rust
   #[cfg(test)]
   mod tests {
       #[test]
       fn it_compiles() {
           assert!(true);
       }
   }
   ```

#### 中期（功能实现）

1. **实现核心数据模型**
   - CSI 记录表 (timestamp, device_id, csi_data)
   - 姿态结果表 (timestamp, person_id, keypoints)
   - 配置表 (key, value, updated_at)

2. **添加 SQLx 迁移**
   ```bash
   sqlx migrate add initial_schema
   ```

3. **实现连接池管理**
   - PostgreSQL 连接池
   - SQLite 连接管理（单文件/内存模式）

#### 长期（生产就绪）

1. **性能优化**
   - 批量插入支持
   - 查询缓存层
   - 读写分离（主从复制）

2. **可观测性**
   - 数据库查询指标（延迟、QPS）
   - 连接池状态监控
   - 慢查询日志

3. **安全加固**
   - 连接加密（TLS）
   - 凭据管理（环境变量/密钥管理服务）
   - SQL 注入防护（SQLx 编译时检查已提供基础防护）

### 6.4 实现优先级建议

```
P0 (阻塞): 添加基础依赖，确保 crate 可编译
P1 (高): 定义 DataStore trait 接口
P2 (中): 实现 SQLite 后端（开发/测试友好）
P3 (中): 实现 PostgreSQL 后端（生产环境）
P4 (低): 添加 Redis 缓存层
P5 (低): 性能优化与监控
```

---

## 附录 A: 相关文件索引

### A.1 本 crate 文件
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-db/Cargo.toml`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-db/src/lib.rs`

### A.2 工作空间配置
- `rust-port/wifi-densepose-rs/Cargo.toml` (workspace root)
- `rust-port/wifi-densepose-rs/Cargo.lock` (dependency lock)

### A.3 预期调用方
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/Cargo.toml`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-config/Cargo.toml`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-cli/Cargo.toml`

### A.4 预期被依赖方
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-core/Cargo.toml` (trait 定义)

---

*文档生成时间: 2026-04-05*  
*研究范围: 代码、配置、工作空间依赖关系*  
*排除范围: README 文档、ADR 文档、用户指南*
