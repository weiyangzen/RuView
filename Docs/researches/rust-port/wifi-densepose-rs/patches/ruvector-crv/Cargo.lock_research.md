# Cargo.lock 研究文档

## 场景与职责

`Cargo.lock` 是 Rust 项目的依赖锁定文件，由 Cargo 自动生成和维护。它记录了项目所有依赖的确切版本、校验和以及依赖关系图，确保构建的可重现性。本文件属于 `ruvector-crv` crate，这是一个实现 CRV (Coordinate Remote Viewing) 协议的 Rust 库，用于将 6 阶段信号线方法论映射到向量数据库子系统。

## 功能点目的

### 1. 依赖版本锁定
- **目的**: 确保所有开发者使用完全相同的依赖版本，避免"在我机器上能运行"问题
- **实现**: 记录每个 crate 的精确版本号（如 `ruvector-core = "2.0.1"`）和 SHA256 校验和

### 2. 传递依赖解析
- **目的**: 自动处理间接依赖，构建完整的依赖树
- **实现**: 每个 `[[package]]` 条目包含 `dependencies` 数组，明确声明该 crate 依赖的其他 crate

### 3. 构建可重现性
- **目的**: 保证不同时间、不同环境下的构建结果一致
- **实现**: 通过 `source` 字段指定 crate 来源（registry+https://github.com/rust-lang/crates.io-index）

## 具体技术实现

### 数据结构

```toml
# 文件格式: TOML
version = 3  # Cargo.lock 格式版本

[[package]]
name = "crate-name"
version = "x.y.z"
source = "registry+..."  # 来源
checksum = "sha256:..."  # 完整性校验
dependencies = ["dep1", "dep2"]  # 传递依赖
```

### 关键依赖分析

本 crate 的核心依赖链：

```
ruvector-crv (0.1.1)
├── ruvector-attention (0.1.31)      # 注意力机制（Stage II）
├── ruvector-gnn (2.0.1)             # 图神经网络（Stage III/V）
├── ruvector-mincut (2.0.1)          # 最小割算法（Stage VI）
├── ruvector-core (2.0.1)            # 核心向量操作
│   ├── ndarray (0.16.1)             # N维数组
│   ├── rkyv (0.8.12)                # 零拷贝序列化
│   ├── dashmap (6.1.0)              # 并发哈希表
│   └── parking_lot (0.12.5)         # 高效锁
├── serde (1.0.228)                  # 序列化框架
├── serde_json (1.0.145)             # JSON支持
└── thiserror (1.0.69)               # 错误处理
```

### 关键外部 crate 说明

| Crate | 版本 | 用途 |
|-------|------|------|
| `ndarray` | 0.16.1 | N维数组，用于向量/矩阵运算 |
| `rkyv` | 0.8.12 | 零拷贝序列化，高性能数据持久化 |
| `rayon` | 1.11.0 | 数据并行，用于并行计算 |
| `crossbeam` | 0.8.4 | 无锁并发原语 |
| `dashmap` | 6.1.0 | 并发哈希表，用于会话存储 |
| `petgraph` | 0.6.5 | 图数据结构，用于 GNN |
| `roaring` | 0.10.12 | 压缩位图，用于 MinCut |
| `bincode` | 2.0.1 | 二进制序列化 |
| `chrono` | 0.4.42 | 日期时间处理 |

## 关键代码路径与文件引用

### 依赖使用位置

1. **ruvector-attention** → `src/stage_ii.rs`
   - `MultiHeadAttention` 用于感官数据的多头注意力编码
   
2. **ruvector-gnn** → `src/stage_iii.rs`, `src/stage_v.rs`
   - `RuvectorLayer` 用于空间草图的 GNN 处理
   - `differentiable_search` 用于可微分搜索

3. **ruvector-mincut** → `src/stage_vi.rs`, `src/stage_iv.rs`
   - `MinCutBuilder` 用于复合模型的图分割
   - `SpikingNetwork` 用于 SNN 时序编码

4. **ruvector-core** → 所有 stage 文件
   - 基础向量操作、距离计算等

## 依赖与外部交互

### 运行时依赖 (dependencies)

```toml
ruvector-attention = "0.1.31"
ruvector-gnn = { version = "2.0", default-features = false }
ruvector-mincut = { version = "2.0", default-features = false, features = ["exact"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
thiserror = "1.0"
```

### 开发依赖 (dev-dependencies)

```toml
approx = "0.5"  # 浮点数近似比较，用于测试
```

### 依赖特性说明

- `ruvector-gnn`: 禁用默认特性以减少编译体积
- `ruvector-mincut`: 启用 `exact` 特性以使用精确 MinCut 算法

## 风险、边界与改进建议

### 风险

1. **版本冲突风险**
   - `thiserror` 同时存在 1.0.69 和 2.0.17 两个版本（ruvector-core 使用 2.0.17）
   - 可能导致编译警告或微妙的兼容性问题

2. **传递依赖膨胀**
   - 总依赖数约 80+ 个 crate
   - 包含 WASM 相关依赖（wasm-bindgen, js-sys），可能在非 WASM 目标下造成编译开销

3. **安全性依赖**
   - 依赖 crates.io 的完整性，如果 crate 被恶意篡改，checksum 机制可提供保护

### 边界

1. **平台支持**
   - 通过 `windows-core`, `iana-time-zone` 等依赖支持 Windows
   - 通过 `libc`, `parking_lot_core` 支持 Unix 系统

2. **架构限制**
   - `portable-atomic` 用于支持无原生原子操作的架构

### 改进建议

1. **依赖精简**
   ```toml
   # 建议: 如果不需要 WASM 支持，考虑禁用相关特性
   [dependencies]
   ruvector-core = { version = "2.0", default-features = false }
   ```

2. **版本统一**
   - 建议统一 `thiserror` 版本到 2.x，避免双版本共存

3. **安全审计**
   ```bash
   # 定期运行 cargo audit 检查已知漏洞
   cargo audit
   ```

4. **锁定文件管理**
   - 对于库 crate（非应用），通常不提交 Cargo.lock
   - 但本 crate 作为 patch 使用，提交 lock 文件有助于构建稳定性

5. **依赖更新策略**
   - 定期运行 `cargo update` 获取安全修复
   - 使用 `cargo outdated` 检查可更新的依赖
