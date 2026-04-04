# mod.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/mat/mod.rs`
- **大小**: 955 bytes
- **所属 crate**: `wifi-densepose-ruvector`
- **模块角色**: MAT (Multi-AP Triage) 子模块入口

---

## 1. 场景与职责

### 1.1 业务场景
该模块是 WiFi-DensePose 项目中 **MAT (Mass Casualty Assessment Tool)** 功能的 Rust 集成层入口。MAT 用于灾难救援场景（地震、建筑倒塌、雪崩等），通过多接入点 WiFi CSI 信号检测和定位幸存者。

### 1.2 核心职责
作为 `wifi-densepose-ruvector` crate 的 MAT 模块入口，提供三个 ADR-017 集成点：
1. **triangulation**: TDoA (Time Difference of Arrival) 幸存者定位
2. **breathing**: 分层压缩呼吸信号缓冲
3. **heartbeat**: 分层压缩心跳频谱图

### 1.3 架构定位
```
wifi-densepose-ruvector crate
├── signal/     # CSI 信号处理 (ADR-017 Integrations 1-4)
├── mat/        # 灾难检测 (ADR-017 Integrations 5-7) ← 本模块
│   ├── mod.rs  # 入口与文档
│   ├── triangulation.rs
│   ├── breathing.rs
│   └── heartbeat.rs
└── viewpoint/  # 视角融合
```

---

## 2. 功能点目的

### 2.1 模块组织
| 子模块 | 导出类型 | ADR-017 集成点 |
|--------|----------|----------------|
| `triangulation` | `solve_triangulation` | Integration 5 - TDoA 定位 |
| `breathing` | `CompressedBreathingBuffer` | Integration 6 - 呼吸缓冲 |
| `heartbeat` | `CompressedHeartbeatSpectrogram` | Integration 7 - 心跳频谱 |

### 2.2 内存优化文档
模块级文档详细说明了内存节省效果：
- **原始数据**: 56 subcarriers × 6000 frames × 4 bytes = **13.4 MB**
- **Hot tier (8-bit)**: **3.4 MB** (75% 节省)
- **Mixed tiers**: **3.4-6.7 MB** (50-75% 节省)

---

## 3. 具体技术实现

### 3.1 模块导出结构
```rust
// 子模块声明
pub mod breathing;
pub mod heartbeat;
pub mod triangulation;

// 类型重导出 (方便调用者)
pub use breathing::CompressedBreathingBuffer;
pub use heartbeat::CompressedHeartbeatSpectrogram;
pub use triangulation::solve_triangulation;
```

### 3.2 设计模式
- **门面模式 (Facade)**: 简化三个子模块的访问
- **统一导出**: 调用者只需 `use mat::CompressedBreathingBuffer`

---

## 4. 关键代码路径与文件引用

### 4.1 本文件关键内容
| 行号 | 内容 | 说明 |
|------|------|------|
| 1-18 | 模块文档 | 功能概述与内存优化说明 |
| 19-21 | `pub mod` 声明 | 子模块导出 |
| 23-25 | `pub use` 重导出 | 类型便捷访问 |

### 4.2 调用方 (上游)
| 文件 | 用途 |
|------|------|
| `wifi-densepose-ruvector/src/lib.rs` | crate 入口聚合 mat 模块 |
| `wifi-densepose-mat/src/lib.rs` | MAT crate 使用 ruvector 集成 |
| `wifi-densepose-cli/src/mat.rs` | CLI 工具调用 MAT 功能 |

### 4.3 被调用方 (下游)
| 文件 | 说明 |
|------|------|
| `mat/triangulation.rs` | TDoA 定位实现 |
| `mat/breathing.rs` | 呼吸缓冲实现 |
| `mat/heartbeat.rs` | 心跳频谱实现 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖
```
mat/mod.rs
├── triangulation.rs → ruvector-solver
├── breathing.rs → ruvector-temporal-tensor
└── heartbeat.rs → ruvector-temporal-tensor
```

### 5.2 跨 crate 关系
```
wifi-densepose-mat (用户)
    ↓
wifi-densepose-ruvector::mat (本模块)
    ↓
ruvector-solver + ruvector-temporal-tensor (底层)
```

---

## 6. 风险、边界与改进建议

### 6.1 当前限制
- **纯聚合模块**: 无实际业务逻辑，仅做导出
- **文档重复**: 内存优化数据在 mod.rs 和各子模块重复

### 6.2 改进建议

1. **统一配置常量**
   ```rust
   // 建议添加
   pub mod config {
       pub const DEFAULT_SUBCARRIERS: usize = 56;
       pub const DEFAULT_SAMPLE_RATE_HZ: u32 = 100;
       pub const DEFAULT_WINDOW_SECONDS: u32 = 60;
   }
   ```

2. **模块级特性标志**
   ```rust
   // 建议添加 feature flag 支持
   #[cfg(feature = "mat-triangulation")]
   pub mod triangulation;
   #[cfg(feature = "mat-compression")]
   pub mod breathing;
   #[cfg(feature = "mat-compression")]
   pub mod heartbeat;
   ```

3. **版本兼容性声明**
   ```rust
   //! # Version Compatibility
   //! - ruvector-solver: ^2.0
   //! - ruvector-temporal-tensor: ^2.0
   ```

### 6.3 ADR-017 映射
| ADR-017 集成点 | 模块文件 | 实现状态 |
|----------------|----------|----------|
| Integration 5 | `triangulation.rs` | 实现 |
| Integration 6 | `breathing.rs` | 实现 |
| Integration 7 | `heartbeat.rs` | 实现 |

### 6.4 文档维护建议
- 当内存优化算法更新时，需同步更新行 14-17 的数据
- 当新增 ADR-017 集成点时，需更新模块文档表格
