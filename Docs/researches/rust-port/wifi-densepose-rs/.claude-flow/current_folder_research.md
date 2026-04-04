# WiFi-DensePose Rust Port - .claude-flow 目录研究文档

**研究范围**: `rust-port/wifi-densepose-rs/.claude-flow`  
**项目类型**: WiFi CSI-based DensePose 估计系统 (Rust 实现)  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 项目定位

`rust-port/wifi-densepose-rs` 是 RuView 项目的核心 Rust 实现，专注于通过 WiFi 信道状态信息 (CSI) 进行人体姿态估计和灾难幸存者检测。`.claude-flow` 目录是 Claude Flow V3 运行时系统的状态与指标存储目录。

### 1.2 .claude-flow 目录职责

该目录作为 Claude Flow 智能开发助手的运行时工作区，承担以下职责：

| 职责 | 说明 |
|------|------|
| **守护进程状态管理** | 存储 daemon 运行状态、PID、启动时间 |
| **工作器指标收集** | 记录代码库映射、安全审计、性能优化等后台任务的执行统计 |
| **趋势缓存** | 缓存智能评分 (`intelligence` 字段，当前值为 35) |
| **代码库结构映射** | 存储项目结构元数据 (hasPackageJson, hasTsConfig, hasClaudeConfig 等) |

### 1.3 与项目的关系

```
RuView Project
├── rust-port/wifi-densepose-rs/          # 主 Rust 项目
│   ├── .claude-flow/                     # [本研究对象] Claude Flow 运行时状态
│   │   ├── daemon-state.json             # 守护进程状态
│   │   ├── daemon.pid                    # 进程 ID
│   │   ├── .trend-cache.json             # 趋势缓存
│   │   └── metrics/                      # 指标数据
│   │       ├── codebase-map.json         # 代码库映射
│   │       └── consolidation.json        # 内存整合指标
│   ├── crates/                           # 工作区 crate
│   └── Cargo.toml                        # 工作区配置
└── .claude-flow/                         # 项目级 Claude Flow 配置
```

---

## 2. 功能点目的

### 2.1 守护进程状态管理 (daemon-state.json)

**文件路径**: `rust-port/wifi-densepose-rs/.claude-flow/daemon-state.json`

**核心功能**:
- 跟踪 7 类后台工作器的运行状态
- 记录每个工作器的执行统计 (运行次数、成功率、平均耗时)
- 配置工作器调度参数 (间隔、优先级、启用状态)

**工作器类型**:

| 工作器 | 间隔 | 优先级 | 用途 | 运行状态 |
|--------|------|--------|------|----------|
| `map` | 15分钟 | normal | 代码库映射 | 5次运行，100%成功 |
| `audit` | 10分钟 | critical | 安全分析 | 3次运行，0%成功 |
| `optimize` | 15分钟 | high | 性能优化 | 2次运行，0%成功 |
| `consolidate` | 30分钟 | low | 内存整合 | 2次运行，100%成功 |
| `testgaps` | 20分钟 | normal | 测试覆盖分析 | 1次运行，0%成功 |
| `predict` | 10分钟 | low | 预测预加载 | 未启用 |
| `document` | 60分钟 | low | 自动文档 | 未启用 |

**关键配置**:
```json
{
  "autoStart": false,
  "maxConcurrent": 2,
  "workerTimeoutMs": 300000,
  "resourceThresholds": {
    "maxCpuLoad": 2,
    "minFreeMemoryPercent": 20
  }
}
```

### 2.2 代码库映射 (metrics/codebase-map.json)

**文件路径**: `rust-port/wifi-densepose-rs/.claude-flow/metrics/codebase-map.json`

**功能**: 存储项目结构快照，用于 Claude Flow 快速理解项目类型：
- `hasPackageJson: false` - 非 Node.js 项目
- `hasTsConfig: false` - 非 TypeScript 项目
- `hasClaudeConfig: false` - 无专用 Claude 配置
- `hasClaudeFlow: true` - 已初始化 Claude Flow

### 2.3 内存整合指标 (metrics/consolidation.json)

**文件路径**: `rust-port/wifi-densepose-rs/.claude-flow/metrics/consolidation.json`

**功能**: 跟踪模式学习和内存优化：
- `patternsConsolidated`: 0 (尚未整合模式)
- `memoryCleaned`: 0 (尚未清理内存)
- `duplicatesRemoved`: 0 (尚未去重)

### 2.4 趋势缓存 (.trend-cache.json)

**文件路径**: `rust-port/wifi-densepose-rs/.claude-flow/.trend-cache.json`

**功能**: 存储智能评分趋势：
- `intelligence: 35` - 当前智能评分
- `timestamp: 1774903706609` - 最后更新时间戳

---

## 3. 具体技术实现

### 3.1 守护进程架构

```
┌─────────────────────────────────────────┐
│           Claude Flow Daemon            │
├─────────────────────────────────────────┤
│  Worker Scheduler (maxConcurrent: 2)    │
├──────────┬──────────┬───────────────────┤
│   map    │  audit   │     optimize      │
│ (15min)  │ (10min)  │      (15min)      │
├──────────┼──────────┼───────────────────┤
│consolidate│testgaps │  predict/document │
│ (30min)  │ (20min)  │    (disabled)     │
└──────────┴──────────┴───────────────────┘
```

### 3.2 工作器执行流程

**状态跟踪数据结构**:
```rust
// 伪代码表示 daemon-state.json 结构
struct WorkerState {
    runCount: u32,           // 总运行次数
    successCount: u32,       // 成功次数
    failureCount: u32,       // 失败次数
    averageDurationMs: f64,  // 平均耗时
    lastRun: DateTime<Utc>,  // 上次运行时间
    nextRun: DateTime<Utc>,  // 下次运行时间
    isRunning: bool,         // 是否正在运行
}
```

**调度算法**:
- 基于时间间隔的轮询调度
- 支持偏移量 (offsetMs) 避免工作器同时启动
- 优先级控制：critical > high > normal > low
- 资源阈值检查：CPU 负载 < 2，可用内存 > 20%

### 3.3 项目级 Claude Flow 配置关联

项目根目录的 `.claude-flow/config.yaml` 定义了全局策略：

```yaml
version: "3.0.0"
swarm:
  topology: hierarchical-mesh
  maxAgents: 15
  autoScale: true

memory:
  backend: hybrid
  enableHNSW: true
  persistPath: .claude-flow/data
  
  # ADR-049: Self-Learning Memory
  learningBridge:
    enabled: true
    sonaMode: balanced
    confidenceDecayRate: 0.005
    accessBoostAmount: 0.03
```

**关联关系**:
- 子目录 `.claude-flow` 继承根配置
- 子目录状态文件记录相对于该子项目的指标
- 守护进程在根级别运行，管理所有子项目

---

## 4. 关键代码路径与文件引用

### 4.1 .claude-flow 目录文件清单

| 文件 | 类型 | 用途 |
|------|------|------|
| `daemon-state.json` | JSON | 守护进程完整状态 |
| `daemon.pid` | Text | 进程 ID (26601) |
| `.trend-cache.json` | JSON | 智能评分缓存 |
| `metrics/codebase-map.json` | JSON | 代码库结构快照 |
| `metrics/consolidation.json` | JSON | 内存整合指标 |

### 4.2 项目核心代码路径

**MAT (Mass Casualty Assessment Tool) Crate**:
```
crates/wifi-densepose-mat/
├── src/
│   ├── lib.rs                    # 库入口，DisasterResponse 协调器
│   ├── domain/
│   │   ├── mod.rs                # 领域模块导出
│   │   ├── survivor.rs           # Survivor 实体 (424行)
│   │   ├── disaster_event.rs     # 灾难事件聚合根
│   │   ├── events.rs             # 领域事件定义
│   │   └── vital_signs.rs        # 生命体征值对象
│   ├── detection/
│   │   ├── mod.rs                # 检测模块导出
│   │   ├── pipeline.rs           # 检测流水线
│   │   ├── ensemble.rs           # 集成分类器
│   │   └── breathing.rs          # 呼吸检测器
│   ├── api/
│   │   ├── mod.rs                # API 路由定义
│   │   ├── handlers.rs           # HTTP 处理器 (1077行)
│   │   ├── state.rs              # 应用状态管理
│   │   └── websocket.rs          # WebSocket 处理器
│   └── tracking/
│       └── lifecycle.rs          # 幸存者追踪生命周期
└── tests/
    └── integration_adr001.rs     # ADR-001 集成测试
```

**Core Crate**:
```
crates/wifi-densepose-core/
└── src/
    ├── lib.rs                    # 核心库入口
    ├── types.rs                  # 核心数据类型 (1000+行)
    │   ├── CsiFrame              # CSI 帧数据
    │   ├── ProcessedSignal       # 处理后信号
    │   ├── PoseEstimate          # 姿态估计结果
    │   └── PersonPose/Keypoint   # 人体姿态/关键点
    ├── traits.rs                 # 核心抽象特征
    └── error.rs                  # 错误类型定义
```

### 4.3 关键数据结构

**CSI 帧结构** (`crates/wifi-densepose-core/src/types.rs`):
```rust
pub struct CsiFrame {
    pub id: FrameId,                    // UUID
    pub metadata: CsiMetadata,          // 时间戳、设备ID、频段等
    pub data: Array2<Complex64>,        // 复数 CSI 数据 [空间流, 子载波]
    pub amplitude: Array2<f64>,         // 幅度 (复数模)
    pub phase: Array2<f64>,             // 相位 (复数角)
}
```

**幸存者实体** (`crates/wifi-densepose-mat/src/domain/survivor.rs`):
```rust
pub struct Survivor {
    id: SurvivorId,
    zone_id: ScanZoneId,
    first_detected: DateTime<Utc>,
    last_updated: DateTime<Utc>,
    location: Option<Coordinates3D>,
    vital_signs: VitalSignsHistory,     // 最多100条历史记录
    triage_status: TriageStatus,        // Immediate/Delayed/Minor/Deceased
    status: SurvivorStatus,             // Active/Rescued/Lost/Deceased
    confidence: f64,
    alert_sent: bool,
}
```

**API 状态管理** (`crates/wifi-densepose-mat/src/api/state.rs`):
```rust
struct AppStateInner {
    events: RwLock<HashMap<Uuid, DisasterEvent>>,
    alerts: RwLock<HashMap<Uuid, AlertWithEventId>>,
    broadcast_tx: broadcast::Sender<WebSocketMessage>,
    detection_pipeline: Arc<DetectionPipeline>,
    event_store: Arc<dyn EventStore>,
    scanning: AtomicBool,
}
```

---

## 5. 依赖与外部交互

### 5.1 项目依赖关系

**工作区结构** (Cargo.toml):
```
wifi-densepose-core        # 核心类型与特征
wifi-densepose-signal      # 信号处理
wifi-densepose-nn          # 神经网络推理
wifi-densepose-api         # HTTP API
wifi-densepose-db          # 数据持久化
wifi-densepose-config      # 配置管理
wifi-densepose-hardware    # 硬件接口
wifi-densepose-mat         # 灾难响应 (MAT)
wifi-densepose-ruvector    # RuVector 集成
wifi-densepose-desktop     # Tauri 桌面应用
└── ui/                    # 前端 UI
    └── .claude-flow/      # 子项目级 Claude Flow
```

### 5.2 外部 Crate 依赖

| Crate | 用途 |
|-------|------|
| `axum` | Web 框架，REST API |
| `tokio` | 异步运行时 |
| `ndarray` | 多维数组，信号处理 |
| `rustfft` | FFT 变换 |
| `tch` | PyTorch 绑定 |
| `candle-core` | 轻量级推理框架 |
| `sqlx` | 数据库访问 |
| `geo` | 地理空间计算 |
| `uuid` | 唯一标识符 |

### 5.3 与父级 .claude-flow 的交互

```
项目根目录 .claude-flow/
├── config.yaml              # 全局配置 (swarm, memory, neural)
├── daemon-state.json        # 全局守护进程状态
├── metrics/                 # 项目级指标
│   ├── v3-progress.json     # V3 实现进度
│   ├── swarm-activity.json  # Swarm 活动状态
│   ├── learning.json        # 学习统计
│   └── security-audit.json  # 安全审计结果
└── security/
    └── audit-status.json    # 审计状态

子项目 rust-port/.../.claude-flow/
├── daemon-state.json        # 继承全局配置，记录子项目特定状态
└── metrics/                 # 子项目特定指标
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 工作器高失败率

**问题**: `audit` 和 `optimize` 工作器失败率 100%
```json
"audit": {
    "runCount": 3,
    "successCount": 0,
    "failureCount": 3
},
"optimize": {
    "runCount": 2,
    "successCount": 0,
    "failureCount": 2
}
```

**影响**: 安全审计和性能优化功能实际未生效

**建议**:
1. 检查工作器执行日志，定位失败原因
2. 验证 Claude Code CLI 是否正确安装
3. 考虑降低工作器执行频率或禁用失败工作器

#### 6.1.2 路径配置不一致

**问题**: `daemon-state.json` 中的路径指向不同环境
```json
"logDir": "/home/user/wifi-densepose/rust-port/wifi-densepose-rs/.claude-flow/logs"
```

实际项目路径为 `/home/sansha/Github/RuView/rust-port/...`

**影响**: 日志可能写入错误位置或失败

**建议**: 重新初始化 Claude Flow 以更新路径配置

#### 6.1.3 智能评分较低

**问题**: `intelligence: 35` 表明学习程度尚浅

**建议**: 
1. 增加与 Claude Flow 的交互频率
2. 启用 `predict` 和 `document` 工作器以加速学习
3. 定期审查 `learning.json` 中的模式质量

### 6.2 边界限制

| 边界 | 当前值 | 说明 |
|------|--------|------|
| maxConcurrent | 2 | 同时运行的工作器上限 |
| workerTimeoutMs | 300000 | 工作器超时时间 (5分钟) |
| maxCpuLoad | 2 | CPU 负载阈值 |
| minFreeMemoryPercent | 20 | 内存可用率阈值 |
| maxEvents | 1000 | API 状态最大事件数 |
| maxSurvivorsPerEvent | 10000 | 每事件最大幸存者数 |
| broadcast_capacity | 1024 | WebSocket 广播通道容量 |

### 6.3 改进建议

#### 6.3.1 监控与告警

建议添加对工作器失败率的监控：
```json
{
  "alertRules": [
    {
      "condition": "worker.failureRate > 0.5",
      "action": "notify",
      "cooldown": "1h"
    }
  ]
}
```

#### 6.3.2 配置同步

建议实现配置同步机制，确保子项目 `.claude-flow` 与根目录配置一致：
```bash
# 建议脚本
#!/bin/bash
# sync-claude-flow-config.sh
ROOT_CONFIG="$PROJECT_ROOT/.claude-flow/config.yaml"
for subproject in $(find . -name ".claude-flow" -type d); do
    cp "$ROOT_CONFIG" "$subproject/"
done
```

#### 6.3.3 指标导出

建议将指标导出到监控系统 (如 Prometheus)：
```yaml
# metrics-export.yaml
endpoints:
  - name: claude-flow-metrics
    path: /metrics
    format: prometheus
    include:
      - worker.runCount
      - worker.successRate
      - intelligence.score
```

#### 6.3.4 代码库特定优化

针对 Rust 项目的特定优化建议：

1. **启用 Rust 特定工作器**:
   ```yaml
   workers:
     - type: rust-check
       intervalMs: 300000
       command: "cargo check --workspace"
     - type: rust-clippy
       intervalMs: 600000
       command: "cargo clippy --workspace -- -D warnings"
   ```

2. **MAT 模块测试覆盖**:
   - 当前 `testgaps` 工作器失败，建议检查测试框架配置
   - 确保 `cargo test -p wifi-densepose-mat` 可正常执行

3. **文档生成**:
   - 启用 `document` 工作器自动生成 RustDoc
   - 配置 `cargo doc --workspace --no-deps` 作为文档任务

---

## 附录 A: 关键文件引用汇总

| 文件路径 | 行数 | 关键内容 |
|----------|------|----------|
| `.claude-flow/daemon-state.json` | 135 | 守护进程完整状态配置 |
| `.claude-flow/metrics/codebase-map.json` | 11 | 项目结构元数据 |
| `crates/wifi-densepose-mat/src/lib.rs` | 626 | MAT 库入口，DisasterResponse 实现 |
| `crates/wifi-densepose-mat/src/domain/survivor.rs` | 424 | Survivor 实体定义 |
| `crates/wifi-densepose-mat/src/api/handlers.rs` | 1077 | HTTP API 处理器 |
| `crates/wifi-densepose-mat/src/api/state.rs` | 291 | 应用状态管理 |
| `crates/wifi-densepose-core/src/types.rs` | 1000+ | 核心数据类型定义 |
| `crates/wifi-densepose-mat/tests/integration_adr001.rs` | 201 | ADR-001 集成测试 |

---

## 附录 B: 术语表

| 术语 | 说明 |
|------|------|
| CSI | Channel State Information，信道状态信息 |
| MAT | Mass Casualty Assessment Tool，大规模伤亡评估工具 |
| ADR | Architecture Decision Record，架构决策记录 |
| DDD | Domain-Driven Design，领域驱动设计 |
| RuVector | 项目自定义的向量计算库 |
| Triage | 伤员分类 (Immediate/Delayed/Minor/Deceased) |
| HNSW | Hierarchical Navigable Small World，层次化可导航小世界 (向量索引算法) |
