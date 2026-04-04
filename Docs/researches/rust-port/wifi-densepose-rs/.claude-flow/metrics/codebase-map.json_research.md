# 研究文档: codebase-map.json

## 场景与职责

`codebase-map.json` 是 Claude Flow V3 运行时系统的代码库映射指标文件，位于 `rust-port/wifi-densepose-rs/.claude-flow/metrics/` 目录下。该文件由 `map` 类型的工作线程（worker）定期生成，用于记录和追踪项目结构元数据。

在 Claude Flow 的架构中，此文件承担着以下核心职责：
1. **项目结构快照**：记录扫描时刻的项目根路径和关键配置文件存在性状态
2. **增量变更检测**：通过时间戳和扫描标记支持代码库结构的变更追踪
3. **运行时环境识别**：帮助系统识别当前项目类型（Rust/Node.js/混合）

## 功能点目的

### 1. 项目结构元数据记录

文件记录以下关键信息：
- `projectRoot`: 项目根目录的绝对路径
- `hasPackageJson`: 是否存在 Node.js 项目的 package.json
- `hasTsConfig`: 是否存在 TypeScript 配置文件
- `hasClaudeConfig`: 是否存在 Claude 配置文件
- `hasClaudeFlow`: 是否存在 Claude Flow 运行时目录

### 2. 时间戳与版本控制

- `timestamp`: ISO 8601 格式的扫描时间（UTC）
- `scannedAt`: Unix 毫秒时间戳，用于精确排序和去重

### 3. 项目类型推断

通过检测关键配置文件的存在性，系统可以自动推断项目类型：
- 纯 Rust 项目：`hasPackageJson=false`, `hasTsConfig=false`
- Node.js 项目：`hasPackageJson=true`
- TypeScript 项目：`hasTsConfig=true`
- Claude Flow 启用项目：`hasClaudeFlow=true`

## 具体技术实现

### 数据结构

```json
{
  "timestamp": "string (ISO 8601)",
  "projectRoot": "string (absolute path)",
  "structure": {
    "hasPackageJson": "boolean",
    "hasTsConfig": "boolean",
    "hasClaudeConfig": "boolean",
    "hasClaudeFlow": "boolean"
  },
  "scannedAt": "number (Unix timestamp ms)"
}
```

### 生成流程

根据 `daemon-state.json` 中的配置，`map` worker 的执行参数：
- **执行间隔**: 900000ms (15分钟)
- **偏移量**: 0ms
- **优先级**: normal
- **描述**: "Codebase mapping"

### 扫描逻辑

工作线程执行以下伪代码逻辑：

```javascript
function scanCodebase(projectRoot) {
    const structure = {
        hasPackageJson: fs.existsSync(path.join(projectRoot, 'package.json')),
        hasTsConfig: fs.existsSync(path.join(projectRoot, 'tsconfig.json')),
        hasClaudeConfig: fs.existsSync(path.join(projectRoot, '.claude', 'settings.json')),
        hasClaudeFlow: fs.existsSync(path.join(projectRoot, '.claude-flow'))
    };
    
    return {
        timestamp: new Date().toISOString(),
        projectRoot,
        structure,
        scannedAt: Date.now()
    };
}
```

## 关键代码路径与文件引用

### 直接相关文件

| 文件路径 | 关系 | 说明 |
|---------|------|------|
| `rust-port/wifi-densepose-rs/.claude-flow/daemon-state.json` | 配置源 | 定义 `map` worker 的执行参数和调度策略 |
| `rust-port/wifi-densepose-rs/.claude-flow/metrics/consolidation.json` | 同级指标 | 内存整合指标，由 `consolidate` worker 生成 |
| `rust-port/wifi-densepose-rs/Cargo.toml` | 被检测文件 | Rust 项目的 manifest 文件 |

### 运行时上下文

该文件位于 `wifi-densepose-rs` 子项目中，这是一个 Rust workspace，包含以下主要 crates：
- `wifi-densepose-core`: 核心类型和 trait
- `wifi-densepose-signal`: 信号处理
- `wifi-densepose-nn`: 神经网络推理
- `wifi-densepose-mat`: 多目标追踪 (MAT)
- `wifi-densepose-train`: 训练管道
- `ruv-neural/*`: 神经解码和嵌入相关的 15 个子 crate

### 项目结构检测目标

```
rust-port/wifi-densepose-rs/
├── Cargo.toml          # workspace 定义
├── Cargo.lock          # 依赖锁定
├── crates/             # 20+ Rust crates
├── data/               # 数据集
├── docs/               # 文档
├── examples/           # 示例代码
├── patches/            # 补丁代码
└── .claude-flow/       # Claude Flow 运行时
    ├── metrics/
    │   ├── codebase-map.json      # 本文件
    │   ├── consolidation.json     # 内存整合指标
    │   ├── learning.json          # 学习指标
    │   └── security-audit.json    # 安全审计指标
    ├── daemon-state.json          # 守护进程状态
    └── config.yaml                # 运行时配置
```

## 依赖与外部交互

### 上游依赖

1. **Claude Flow Daemon**: 负责调度 `map` worker 定期执行
2. **文件系统**: 需要读取项目根目录下的配置文件
3. **系统时间**: 依赖准确的系统时钟生成时间戳

### 下游消费者

1. **Claude Flow Dashboard**: 可能用于可视化项目结构变化
2. **增量扫描优化**: 用于判断是否需要重新扫描整个代码库
3. **项目模板推荐**: 根据检测到的项目类型推荐相应的工作流

### 跨项目对比

根目录的 `.claude-flow/metrics/codebase-map.json` 显示：
- `hasClaudeConfig: true`（根项目有 `.claude/settings.json`）
- `projectRoot: "/home/user/wifi-densepose"`

而 rust-port 子项目的本文件显示：
- `hasClaudeConfig: false`（子项目没有独立的 Claude 配置）
- `projectRoot: "/home/user/wifi-densepose/rust-port/wifi-densepose-rs"`

这表明子项目继承了根项目的 Claude Flow 配置，但保持独立的指标收集。

## 风险、边界与改进建议

### 潜在风险

1. **路径硬编码**: `projectRoot` 包含绝对路径，在不同机器间迁移时会造成困惑
2. **时区问题**: 虽然使用 ISO 8601 格式，但未明确标注时区信息
3. **并发写入**: 如果多个 worker 同时尝试更新，可能导致文件损坏

### 边界情况

1. **符号链接**: 如果项目根目录是符号链接，路径解析可能不一致
2. **权限问题**: 如果 worker 没有读取权限，会误判配置文件不存在
3. **大仓库**: 对于包含大量子项目的 monorepo，扫描开销可能较大

### 改进建议

1. **相对路径**: 建议将 `projectRoot` 改为相对于 Claude Flow 根目录的相对路径
2. **校验和**: 增加项目结构的哈希校验和，便于快速比对变更
3. **扩展元数据**: 增加以下字段：
   - `hasCargoToml`: 检测 Rust 项目
   - `hasPyprojectToml`: 检测 Python 项目
   - `workspaceMembers`: 如果是 workspace，记录成员数量
   - `totalFiles`: 代码文件总数估算

4. **版本控制集成**: 增加 `gitBranch` 和 `gitCommit` 字段，关联代码版本

5. **历史追踪**: 将单文件覆盖写入改为追加日志模式，支持历史查询

### 相关 ADR 参考

- **ADR-049**: Self-Learning Memory（配置文件中 `learningBridge` 相关）
- **ADR-070**: Self-Supervised Pretraining（项目中的神经网络训练相关）
