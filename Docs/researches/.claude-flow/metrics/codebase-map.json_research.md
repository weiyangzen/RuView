# codebase-map.json 研究报告

## 文件基本信息

- **路径**: `.claude-flow/metrics/codebase-map.json`
- **大小**: 253 bytes
- **格式**: JSON
- **所属系统**: Claude Flow V3 运行时指标系统

---

## 场景与职责

### 核心场景
`codebase-map.json` 是 Claude Flow V3 代码库映射模块的持久化指标文件，用于记录项目结构扫描结果。该文件由 **map worker**（代码库映射工作器）生成和维护，在 daemon-state.json 中定义为每 15 分钟（900000ms）执行一次的定时任务。

### 主要职责
1. **项目结构快照**: 记录项目根目录、关键配置文件存在性检测结果
2. **Claude Flow 集成状态**: 标识项目是否已初始化 Claude Flow 配置
3. **时间戳追踪**: 记录扫描时间，用于判断数据新鲜度
4. **状态同步**: 为状态栏（statusline）和监控面板提供代码库结构数据

---

## 功能点目的

### 数据结构解析
```json
{
  "timestamp": "2026-02-28T16:13:19.193Z",    // ISO 8601 格式扫描时间戳
  "projectRoot": "/home/user/wifi-densepose",  // 项目绝对路径
  "structure": {                                // 项目结构检测结果
    "hasPackageJson": false,                    // 是否存在 package.json
    "hasTsConfig": false,                       // 是否存在 tsconfig.json
    "hasClaudeConfig": true,                    // 是否存在 .claude/config.yaml
    "hasClaudeFlow": true                       // 是否存在 .claude-flow/ 目录
  },
  "scannedAt": 1772295199193                    // Unix 时间戳（毫秒）
}
```

### 各字段功能目的

| 字段 | 类型 | 目的 |
|------|------|------|
| `timestamp` | string | 人类可读的时间戳，用于日志和显示 |
| `projectRoot` | string | 标识被扫描的项目路径，支持多项目场景 |
| `structure.hasPackageJson` | boolean | 检测 Node.js/npm 项目 |
| `structure.hasTsConfig` | boolean | 检测 TypeScript 项目 |
| `structure.hasClaudeConfig` | boolean | 检测 Claude Code 配置 |
| `structure.hasClaudeFlow` | boolean | 检测 Claude Flow V3 初始化状态 |
| `scannedAt` | number | 机器可读时间戳，用于快速比较和排序 |

---

## 具体技术实现

### 关键流程

#### 1. 扫描触发流程
```
daemon-state.json 中的 map worker
    ↓ 每 15 分钟触发（intervalMs: 900000）
worker-manager.sh → run_worker("map", "perf-worker.sh")
    ↓
实际执行: .claude/helpers/ 目录下的映射逻辑
    ↓
生成/更新 codebase-map.json
```

#### 2. 文件检测逻辑
根据 `daemon-state.json` 中 workers.map 的实现，扫描流程包括：
- 检测 `package.json` 存在性 → `hasPackageJson`
- 检测 `tsconfig.json` 存在性 → `hasTsConfig`
- 检测 `.claude/config.yaml` 存在性 → `hasClaudeConfig`
- 检测 `.claude-flow/` 目录存在性 → `hasClaudeFlow`

### 数据结构

#### 内部存储格式
```typescript
interface CodebaseMap {
  timestamp: string;      // ISO 8601
  projectRoot: string;    // 绝对路径
  structure: {
    hasPackageJson: boolean;
    hasTsConfig: boolean;
    hasClaudeConfig: boolean;
    hasClaudeFlow: boolean;
  };
  scannedAt: number;      // Unix timestamp (ms)
}
```

#### 扩展字段（潜在）
根据 `sync-v3-metrics.sh` 的实现，该文件可能被扩展以包含：
- `modules`: 检测到的模块数量
- `domains`: DDD 领域数量
- `totalFiles`: TypeScript 文件总数
- `totalLines`: 代码总行数

### 协议与命令

#### 读取命令
```bash
# 直接读取
cat .claude-flow/metrics/codebase-map.json

# 使用 jq 解析特定字段
jq -r '.projectRoot' .claude-flow/metrics/codebase-map.json
jq '.structure.hasClaudeFlow' .claude-flow/metrics/codebase-map.json
```

#### 更新触发
```bash
# 通过 worker-manager 强制刷新
.claude/helpers/worker-manager.sh run

# 或通过 daemon-manager 重启监控
.claude/helpers/daemon-manager.sh restart
```

---

## 关键代码路径与文件引用

### 生成/更新该文件的代码

| 文件 | 角色 | 相关逻辑 |
|------|------|----------|
| `.claude/helpers/worker-manager.sh` | Worker 调度器 | 定义 map worker，每 15 分钟触发 |
| `.claude/helpers/sync-v3-metrics.sh` | 指标同步脚本 | 扫描 v3/ 目录结构，生成指标 |
| `.claude/helpers/daemon-manager.sh` | 守护进程管理 | 启动 metrics daemon 定期更新 |

### 消费该文件的代码

| 文件 | 角色 | 消费方式 |
|------|------|----------|
| `.claude/helpers/v3-quick-status.sh` | 快速状态显示 | 读取 projectRoot 和 structure 字段 |
| `CAPABILITIES.md` | 能力文档 | 引用结构检测结果 |
| 状态栏/CLI 输出 | 用户界面 | 实时显示代码库映射状态 |

### 相关配置文件

| 文件 | 关联关系 |
|------|----------|
| `.claude-flow/daemon-state.json` | 定义 map worker 的执行间隔和状态 |
| `.claude-flow/config.yaml` | 配置 metrics 存储路径和保留策略 |
| `.claude-flow/metrics/v3-progress.json` | 关联的进度指标文件 |

---

## 依赖与外部交互

### 上游依赖（输入）

```
文件系统扫描
    ├── package.json 检测
    ├── tsconfig.json 检测
    ├── .claude/config.yaml 检测
    └── .claude-flow/ 目录检测
```

### 下游消费（输出）

```
codebase-map.json
    ├── CLI 状态显示 (v3-quick-status.sh)
    ├── 监控面板 (swarm-monitor.sh)
    ├── 工作器调度决策
    └── 文档生成 (CAPABILITIES.md)
```

### 外部系统交互

| 系统 | 交互方式 | 说明 |
|------|----------|------|
| Claude Flow CLI | 读取 | `npx @claude-flow/cli@latest status` |
| Worker Manager | 写入 | 定期更新指标 |
| Daemon Manager | 读写 | 启动时初始化和监控 |

---

## 风险、边界与改进建议

### 已知风险

#### 1. 数据新鲜度风险
- **问题**: `scannedAt` 时间戳显示文件可能不是实时更新的
- **影响**: 状态显示可能滞后实际项目结构变化
- **缓解**: daemon-state.json 中配置了 15 分钟间隔，可通过 `worker-manager.sh force` 强制刷新

#### 2. 路径硬编码风险
- **问题**: `projectRoot` 字段包含绝对路径 `/home/user/wifi-densepose`
- **影响**: 项目迁移后路径信息失效
- **缓解**: 应使用相对路径或环境变量

#### 3. 单项目限制
- **问题**: 文件只记录单个项目根目录
- **影响**: 不支持多项目/ monorepo 场景下的多根目录映射

### 边界条件

| 边界条件 | 行为 |
|----------|------|
| 文件不存在 | 系统会尝试重新生成，worker 会创建默认值 |
| JSON 损坏 | 可能导致状态显示异常，需要手动删除重建 |
| 权限不足 | worker 执行失败，记录在 daemon-state.json 的 failureCount 中 |
| 项目迁移 | projectRoot 指向旧路径，需要重新扫描 |

### 改进建议

#### 1. 增强结构检测
```json
{
  "structure": {
    "hasPackageJson": true,
    "packageManager": "npm|yarn|pnpm",  // 新增：识别包管理器
    "hasTsConfig": true,
    "tsVersion": "5.3.0",               // 新增：TypeScript 版本
    "hasClaudeConfig": true,
    "hasClaudeFlow": true,
    "hasGit": true,                      // 新增：Git 仓库检测
    "hasDocker": true                    // 新增：容器化检测
  }
}
```

#### 2. 多项目支持
```json
{
  "projects": [
    {
      "root": "./apps/web",
      "type": "frontend",
      "structure": { ... }
    },
    {
      "root": "./apps/api",
      "type": "backend",
      "structure": { ... }
    }
  ]
}
```

#### 3. 增量扫描优化
- 实现基于文件系统事件（inotify/fsevents）的实时更新
- 减少定期扫描的资源消耗

#### 4. 路径标准化
- 使用相对于项目根目录的路径存储
- 支持环境变量替换（如 `$PROJECT_ROOT`）

#### 5. 版本兼容性
- 添加 `schemaVersion` 字段
- 便于未来格式升级时向后兼容

---

## 相关命令速查

```bash
# 查看当前代码库映射
cat .claude-flow/metrics/codebase-map.json | jq

# 强制刷新所有指标
.claude/helpers/worker-manager.sh force

# 查看 worker 状态
.claude/helpers/worker-manager.sh status

# 重启监控守护进程
.claude/helpers/daemon-manager.sh restart
```
