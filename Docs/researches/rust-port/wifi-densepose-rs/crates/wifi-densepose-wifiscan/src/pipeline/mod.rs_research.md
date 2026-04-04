# mod.rs 深度研究文档

## 场景与职责

`pipeline/mod.rs` 是 WiFi DensePose 信号智能管道的模块入口文件，负责组织和暴露管道的所有阶段（Stage 1-8）。作为 ADR-022 Phase 2 的域服务层，它将多个 `RuVector` 原语组合成一个多阶段感知管道，将多 BSSID RSSI 帧转换为存在、运动和粗略生命体征估计。

### 架构定位

在整体架构中，本模块位于：
- **Bounded Context**: Signal Intelligence (BC2 in ADR-022)
- **Layer**: Domain Service Layer
- **Pattern**: Pipeline (多阶段数据处理)

## 功能点目的

1. **模块组织**：将 8 个管道阶段组织为独立的子模块
2. **条件编译**：通过 `pipeline` feature flag 控制代码包含
3. **统一暴露**：通过 `pub use` 统一暴露管道入口点
4. **文档导航**：提供各阶段模块的文档链接

## 具体技术实现

### 模块结构

```
pipeline/
├── mod.rs                    # 本文件 - 模块入口
├── predictive_gate.rs        # Stage 1: 预测门控 (PredictiveGate)
├── attention_weighter.rs     # Stage 2: 注意力加权 (AttentionWeighter)
├── correlator.rs             # Stage 3: BSSID 相关性 (BssidCorrelator)
├── motion_estimator.rs       # Stage 4: 运动估计 (MultiApMotionEstimator)
├── breathing_extractor.rs    # Stage 5: 呼吸提取 (CoarseBreathingExtractor)
├── quality_gate.rs           # Stage 6: 质量门控 (QualityGate)
├── fingerprint_matcher.rs    # Stage 7: 指纹匹配 (FingerprintMatcher)
└── orchestrator.rs           # Stage 8: 管道编排 (WindowsWifiPipeline)
```

### 管道阶段流程

```
MultiApFrame (输入)
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│ Stage 1: predictive_gate    │ 残差门控 (PredictiveLayer)    │
│ Stage 2: attention_weighter │ BSSID 注意力加权              │
│ Stage 3: correlator         │ 交叉 BSSID Pearson 相关性     │
│ Stage 4: motion_estimator   │ 多 AP 运动估计                │
│ Stage 5: breathing_extractor│ 粗略呼吸率提取                │
│ Stage 6: quality_gate       │ ruQu 三过滤器质量门控         │
│ Stage 7: fingerprint_matcher│ ModernHopfield 姿势指纹       │
│ Stage 8: orchestrator       │ 完整管道编排器                │
└─────────────────────────────────────────────────────────────┘
    │
    ▼
EnhancedSensingResult (输出)
```

### 条件编译配置

```rust
#[cfg(feature = "pipeline")]
pub mod predictive_gate;
#[cfg(feature = "pipeline")]
pub mod attention_weighter;
// ... 所有阶段模块

#[cfg(feature = "pipeline")]
pub use orchestrator::WindowsWifiPipeline;
```

**设计意图**：
- 允许在不使用完整管道的情况下编译库
- 减少二进制大小（当管道功能不需要时）
- 支持嵌入式或资源受限环境

### 文档结构

模块文档使用多行注释详细说明：
- 管道用途和架构背景
- 8 个阶段的列表和链接
- 各阶段模块的文档链接（用于 IDE 导航）

## 关键代码路径与文件引用

### 文件内关键路径

| 行号 | 代码 | 说明 |
|------|------|------|
| 1-16 | 模块文档注释 | 描述管道整体架构 |
| 18-33 | 子模块声明 | 8 个阶段的条件编译声明 |
| 35-36 | 统一暴露 | 暴露 `WindowsWifiPipeline` 作为入口点 |

### 模块依赖关系

```
mod.rs (入口)
    ├── predictive_gate     (独立)
    ├── attention_weighter  (独立)
    ├── correlator          (独立)
    ├── motion_estimator    (依赖: domain::result::MotionLevel)
    ├── breathing_extractor (独立)
    ├── quality_gate        (独立)
    ├── fingerprint_matcher (依赖: domain::result::PostureClass)
    └── orchestrator        (依赖: 所有其他阶段 + domain)
```

### 调用链

**外部调用入口：**
```rust
// 外部代码通过以下路径访问管道
use crate::pipeline::WindowsWifiPipeline;

// 或直接使用编排器模块
use crate::pipeline::orchestrator::WindowsWifiPipeline;
```

**内部调用链（由 orchestrator 协调）：**
```
orchestrator::process()
    ├── predictive_gate::gate()
    ├── attention_weighter::weight()
    ├── correlator::update()
    ├── motion_estimator::estimate()
    ├── breathing_extractor::extract() [条件]
    ├── quality_gate::evaluate()
    └── fingerprint_matcher::classify() [条件]
```

## 依赖与外部交互

### 内部依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `domain::frame` | 模块 | `MultiApFrame` 输入类型 |
| `domain::result` | 模块 | `EnhancedSensingResult` 输出类型及中间类型 |

### 外部 crate 依赖

- 本文件无直接外部依赖
- 各子模块可能有独立依赖

### Feature 标志

| Feature | 说明 |
|---------|------|
| `pipeline` | 启用完整信号智能管道（默认启用） |

### Cargo.toml 配置

```toml
[features]
default = ["pipeline"]
pipeline = []  # 定义 pipeline feature
```

## 风险、边界与改进建议

### 已知风险

1. **Feature 一致性**：
   - 所有阶段模块使用相同的 `#[cfg(feature = "pipeline")]` 条件
   - 如果忘记添加条件编译，可能导致编译错误

2. **模块可见性**：
   - 所有阶段模块都是 `pub mod`，对外可见
   - 理论上外部代码可以直接调用单个阶段，可能破坏管道完整性

### 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| pipeline feature 禁用 | 模块内容为空，仅保留模块声明 |
| 单独使用某阶段 | 技术上可行，但可能导致数据流不完整 |

### 改进建议

1. **可见性控制**：
   - 考虑将阶段模块改为 `pub(crate)`，强制通过 orchestrator 访问
   - 保留 `pub` 仅用于需要外部直接访问的特定场景

2. **文档增强**：
   - 添加各阶段之间的数据流图示
   - 添加配置示例代码
   - 添加性能特征说明

3. **Feature 细化**：
   - 考虑为各阶段添加独立的 feature flags：
     ```rust
     #[cfg(feature = "pipeline-breathing")]
     pub mod breathing_extractor;
     ```
   - 允许用户选择性地包含特定功能

4. **版本管理**：
   - 添加模块版本信息
   - 记录各阶段的稳定性状态

5. **测试组织**：
   - 考虑添加集成测试模块
   - 添加端到端管道测试

### 与架构文档的对应

本模块对应 ADR-022 Phase 2 Section 3.2:
> "Signal Intelligence Pipeline" - 将 `RuVector` 原语组合成多阶段感知管道

文档注释中的阶段列表：
```
1. predictive_gate    -- residual gating via PredictiveLayer
2. attention_weighter -- BSSID attention weighting
3. correlator         -- cross-BSSID Pearson correlation & clustering
4. motion_estimator   -- multi-AP motion estimation
5. breathing_extractor-- coarse breathing rate extraction
6. quality_gate       -- ruQu three-filter quality gate
7. fingerprint_matcher-- ModernHopfield posture fingerprinting
8. orchestrator       -- full pipeline orchestrator
```
