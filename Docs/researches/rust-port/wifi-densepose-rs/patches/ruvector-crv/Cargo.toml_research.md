# Cargo.toml 研究文档

## 场景与职责

`Cargo.toml` 是 Rust 项目的清单文件（manifest），定义了 `ruvector-crv` crate 的元数据、依赖关系和构建配置。本 crate 是 ruvector 生态系统的扩展模块，实现 CRV (Coordinate Remote Viewing) 协议，将 6 阶段信号线方法论映射到向量数据库子系统。

## 功能点目的

### 1. 包元数据定义
- **name**: `ruvector-crv` - 遵循 ruvector 命名空间约定
- **version**: `0.1.1` - 语义化版本，初始开发阶段
- **edition**: `2021` - 使用 Rust 2021 版特性
- **description**: 明确说明 CRV 协议与 6 阶段信号线方法论的映射关系

### 2. 库配置
- **lib.name**: `ruvector_crv` - 使用下划线命名（Rust 惯例）
- **lib.path**: `src/lib.rs` - 标准库入口点

### 3. 依赖管理
- 声明 3 个 ruvector 生态核心 crate
- 配置序列化和错误处理基础库
- 开发依赖 `approx` 用于浮点数测试

## 具体技术实现

### 完整配置解析

```toml
[package]
name = "ruvector-crv"
version = "0.1.1"
edition = "2021"
authors = ["ruvector contributors"]
description = "CRV (Coordinate Remote Viewing) protocol integration for ruvector - maps 6-stage signal line methodology to vector database subsystems"
license = "MIT OR Apache-2.0"
repository = "https://github.com/ruvnet/ruvector"

[lib]
name = "ruvector_crv"
path = "src/lib.rs"

[dependencies]
ruvector-attention = "0.1.31"
ruvector-gnn = { version = "2.0", default-features = false }
ruvector-mincut = { version = "2.0", default-features = false, features = ["exact"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
thiserror = "1.0"

[dev-dependencies]
approx = "0.5"
```

### 依赖详解

#### 核心依赖

| 依赖 | 版本/配置 | 用途 | 对应 Stage |
|------|-----------|------|------------|
| `ruvector-attention` | 0.1.31 | 多头注意力机制 | Stage II (Sensory) |
| `ruvector-gnn` | 2.0, no-default-features | 图神经网络 | Stage III (Dimensional), Stage V (Interrogation) |
| `ruvector-mincut` | 2.0, exact feature | 最小割算法 + SNN | Stage IV (Emotional), Stage VI (3D Model) |
| `serde` | 1.0, derive | 序列化/反序列化 | 所有数据类型 |
| `serde_json` | 1.0 | JSON 支持 | 元数据存储 |
| `thiserror` | 1.0 | 错误处理宏 | 错误类型定义 |

#### 特性配置分析

```toml
# ruvector-gnn: 禁用默认特性以减少编译时间和二进制体积
ruvector-gnn = { version = "2.0", default-features = false }

# ruvector-mincut: 启用 exact 特性以使用精确 MinCut 算法
ruvector-mincut = { version = "2.0", default-features = false, features = ["exact"] }
```

### CRV 6 阶段映射

```
┌─────────────────────────────────────────────────────────────┐
│                      CRV Protocol                           │
├─────────────┬───────────────────────────┬───────────────────┤
│   Stage     │        Data Type          │   ruvector Comp   │
├─────────────┼───────────────────────────┼───────────────────┤
│ Stage I     │ Ideogram Gestalts         │ Poincaré Ball     │
│ Stage II    │ Sensory impressions       │ Multi-head Attn   │ ← ruvector-attention
│ Stage III   │ Spatial sketches          │ GNN Topology      │ ← ruvector-gnn
│ Stage IV    │ Emotional/AOL             │ SNN Temporal      │ ← ruvector-mincut
│ Stage V     │ Signal line probing       │ Diff. Search      │ ← ruvector-gnn
│ Stage VI    │ Composite 3D model        │ MinCut Partition  │ ← ruvector-mincut
└─────────────┴───────────────────────────┴───────────────────┘
```

## 关键代码路径与文件引用

### 依赖使用映射

```
Cargo.toml
├── ruvector-attention → src/stage_ii.rs
│   └── MultiHeadAttention
├── ruvector-gnn → src/stage_iii.rs, src/stage_v.rs
│   ├── RuvectorLayer
│   └── differentiable_search
├── ruvector-mincut → src/stage_iv.rs, src/stage_vi.rs
│   ├── SpikingNetwork
│   └── MinCutBuilder
├── serde → src/types.rs (所有数据结构)
│   ├── Serialize
│   └── Deserialize
└── thiserror → src/error.rs
    └── #[derive(Error)]
```

### 源代码结构

```
src/
├── lib.rs          # 库入口，重导出公共 API
├── error.rs        # 错误类型定义 (thiserror)
├── types.rs        # 数据类型定义 (serde)
├── session.rs      # 会话管理器
├── stage_i.rs      # Poincaré ball 编码
├── stage_ii.rs     # 多头注意力编码 (ruvector-attention)
├── stage_iii.rs    # GNN 编码 (ruvector-gnn)
├── stage_iv.rs     # SNN 时序编码 (ruvector-mincut)
├── stage_v.rs      # 可微分搜索 (ruvector-gnn)
└── stage_vi.rs     # MinCut 分割 (ruvector-mincut)
```

## 依赖与外部交互

### 运行时依赖图

```
ruvector-crv
│
├─► ruvector-attention ──► 并行计算 (rayon)
│
├─► ruvector-gnn ─────────► ruvector-core
│                           ├── ndarray (矩阵运算)
│                           └── dashmap (并发存储)
│
├─► ruvector-mincut ──────► ruvector-core
│                           ├── petgraph (图算法)
│                           └── roaring (位图)
│
├─► serde ────────────────► serde_derive (宏)
│
└─► thiserror ────────────► thiserror-impl (宏)
```

### 版本兼容性

- **ruvector-attention 0.1.31**: 稳定版本，提供 `MultiHeadAttention` 和超几何函数
- **ruvector-gnn 2.0**: 大版本升级，API 可能有破坏性变更
- **ruvector-mincut 2.0**: 与 GNN 同步的大版本

### 许可证兼容性

- 本项目: `MIT OR Apache-2.0` (双许可)
- 所有依赖均为宽松开源许可（MIT/Apache-2.0/BSD）
- 无 GPL 等传染性许可依赖

## 风险、边界与改进建议

### 风险

1. **版本依赖风险**
   ```toml
   # 当前使用固定版本，但小版本更新可能引入不兼容变更
   ruvector-attention = "0.1.31"  # 精确版本
   ```
   - 建议: 使用 `"~0.1.31"` 允许补丁版本更新

2. **特性配置风险**
   - `ruvector-gnn` 禁用 default-features 可能导致某些功能缺失
   - 需要验证所有需要的功能是否通过显式特性启用

3. **生态耦合风险**
   - 深度依赖 ruvector 生态系统（3 个核心 crate）
   - 如果上游 crate 发布不兼容版本，需要同步更新

### 边界

1. **Rust 版本要求**
   - `edition = "2021"` 要求 Rust >= 1.56
   - 实际可能需要更高版本（依赖 crate 的要求）

2. **平台支持**
   - 依赖 `ruvector-*` crate 的平台支持矩阵
   - 理论上支持所有 Rust Tier 1 平台

3. **功能边界**
   - 纯计算库，无 I/O 操作
   - 无异步运行时依赖
   - 线程安全由 `parking_lot` 等底层 crate 保证

### 改进建议

1. **依赖版本策略优化**
   ```toml
   [dependencies]
   # 允许补丁版本更新，但锁定小版本
   ruvector-attention = "~0.1.31"
   ruvector-gnn = { version = "~2.0", default-features = false }
   ruvector-mincut = { version = "~2.0", default-features = false, features = ["exact"] }
   ```

2. **添加功能特性（features）**
   ```toml
   [features]
   default = ["all-stages"]
   all-stages = ["stage-i", "stage-ii", "stage-iii", "stage-iv", "stage-v", "stage-vi"]
   stage-i = []
   stage-ii = ["ruvector-attention"]
   stage-iii = ["ruvector-gnn"]
   stage-iv = ["ruvector-mincut"]
   stage-v = ["ruvector-gnn"]
   stage-vi = ["ruvector-mincut"]
   ```

3. **添加基准测试依赖**
   ```toml
   [dev-dependencies]
   criterion = "0.5"  # 用于性能基准测试
   proptest = "1.0"   # 用于属性测试
   ```

4. **文档构建配置**
   ```toml
   [package.metadata.docs.rs]
   all-features = true
   rustdoc-args = ["--cfg", "docsrs"]
   ```

5. **工作空间集成**
   - 如果作为 workspace 成员，考虑将版本号统一在工作空间根目录管理
   ```toml
   [workspace.dependencies]
   ruvector-attention = "0.1.31"
   ruvector-gnn = "2.0"
   ruvector-mincut = "2.0"
   ```
