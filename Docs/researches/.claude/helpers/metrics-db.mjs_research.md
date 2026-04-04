# metrics-db.mjs 深度研究文档

## 1. 场景与职责

`metrics-db.mjs` 是 Claude Flow V3 的指标数据库管理器，使用 sql.js 实现跨平台的 SQLite 存储。它集中管理 V3 实现进度、安全审计、Swarm 活动、性能指标等多维度数据，并提供 JSON 导出能力用于状态展示。

**核心职责：**
- V3 实现进度跟踪（领域完成度、DDD 进度）
- 安全审计状态管理（CVE 修复状态）
- Swarm 活动监控（进程计数、协调状态）
- 性能指标记录（Flash Attention 加速、内存优化）
- 模块状态统计（文件数、代码行数、测试覆盖）
- 向后兼容的 JSON 导出

## 2. 功能点目的

### 2.1 数据库初始化 (initDatabase)
- **目的**：创建/加载 SQLite 数据库
- **表结构**：
  - `v3_progress`: V3 实现进度
  - `security_audit`: 安全审计状态
  - `swarm_activity`: Swarm 活动指标
  - `performance_metrics`: 性能指标
  - `module_status`: 各模块状态
  - `cve_status`: 单个 CVE 跟踪

### 2.2 文件统计 (countFilesAndLines)
- **目的**：递归统计目录中的 TypeScript 文件
- **安全**：路径遍历防护（验证 `..`、解析后路径检查）
- **排除**：node_modules 目录

### 2.3 模块进度计算 (calculateModuleProgress)
- **目的**：评估 DDD 架构合规性
- **工具包特殊处理**：cli/hooks/mcp 等视为 100% 完成
- **评分标准**：
  - src/domain: +30%
  - src/application: +30%
  - src: +10%
  - index.ts: +10%
  - __tests__: +10%
  - package.json: +10%

### 2.4 安全文件检查 (checkSecurityFile)
- **目的**：验证 CVE 修复文件存在性和内容
- **检查文件**：input-validator.ts、path-validator.ts、safe-executor.ts
- **阈值**：最小 100 行代码

### 2.5 进程计数 (countProcesses)
- **目的**：检测活跃 agentic-flow 和 MCP 进程
- **方法**：`ps aux` + 正则匹配
- **计数**：agentic-flow、mcp、agent/swarm/coordinator

### 2.6 指标同步 (syncMetrics)
- **目的**：从实际代码库状态同步所有指标
- **流程**：
  1. 扫描 V3 模块目录
  2. 计算每个模块的进度和统计
  3. 检查安全文件状态
  4. 统计活跃进程
  5. 更新所有数据库表

### 2.7 JSON 导出 (exportToJSON)
- **目的**：向后兼容的状态文件生成
- **输出文件**：
  - `.claude-flow/metrics/v3-progress.json`
  - `.claude-flow/security/audit-status.json`
  - `.claude-flow/metrics/swarm-activity.json`

## 3. 具体技术实现

### 3.1 sql.js 使用模式
```javascript
import initSqlJs from 'sql.js';

// 初始化
SQL = await initSqlJs();

// 加载或创建
if (existsSync(DB_PATH)) {
  const buffer = readFileSync(DB_PATH);
  db = new SQL.Database(buffer);
} else {
  db = new SQL.Database();
}

// 持久化
function persist() {
  const data = db.export();
  const buffer = Buffer.from(data);
  writeFileSync(DB_PATH, buffer);
}
```

### 3.2 路径遍历防护
```javascript
// 验证文件名
if (entry.name.includes('..') || entry.name.includes('/') || entry.name.includes('\\')) {
  continue;
}

// 验证解析后路径
const resolvedPath = resolve(fullPath);
const resolvedCurrentDir = resolve(currentDir);
if (!resolvedPath.startsWith(resolvedCurrentDir)) {
  continue;
}
```

### 3.3 工具包白名单
```javascript
const UTILITY_PACKAGES = new Set([
  'cli', 'hooks', 'mcp', 'shared', 'testing', 'agents', 'integration',
  'embeddings', 'deployment', 'performance', 'plugins', 'providers'
]);
```

### 3.4 数据库 Schema

**v3_progress 表：**
```sql
CREATE TABLE v3_progress (
  id INTEGER PRIMARY KEY,
  domains_completed INTEGER DEFAULT 0,
  domains_total INTEGER DEFAULT 5,
  ddd_progress INTEGER DEFAULT 0,
  total_modules INTEGER DEFAULT 0,
  total_files INTEGER DEFAULT 0,
  total_lines INTEGER DEFAULT 0,
  last_updated TEXT
);
```

**cve_status 表：**
```sql
CREATE TABLE cve_status (
  id TEXT PRIMARY KEY,
  description TEXT,
  severity TEXT DEFAULT 'critical',
  status TEXT DEFAULT 'pending',
  fixed_by TEXT,
  last_updated TEXT
);
```

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用
| 路径 | 用途 |
|------|------|
| `.claude-flow/metrics.db` | SQLite 数据库文件 |
| `v3/@claude-flow/` | 模块扫描目标目录 |
| `v3/@claude-flow/security/src/` | 安全文件检查目标 |

### 4.2 输出文件
| 路径 | 用途 |
|------|------|
| `.claude-flow/metrics/v3-progress.json` | V3 进度状态 |
| `.claude-flow/security/audit-status.json` | 安全审计状态 |
| `.claude-flow/metrics/swarm-activity.json` | Swarm 活动状态 |

### 4.3 CLI 接口
```bash
node metrics-db.mjs [sync|export|status|daemon [interval]]
```

| 命令 | 功能 |
|------|------|
| sync | 同步指标并导出（默认） |
| export | 仅导出到 JSON |
| status | 显示当前指标 |
| daemon [interval] | 后台守护进程模式 |

## 5. 依赖与外部交互

### 5.1 外部依赖
| 包名 | 用途 | 类型 |
|------|------|------|
| sql.js | SQLite 引擎 | 运行时依赖 |

### 5.2 调用方
- `worker-manager.sh`: 定期调度执行
- `statusline.cjs`: 读取指标数据
- 用户/CI: 手动执行

### 5.3 被调用方
- 系统 `ps` 命令：进程统计

## 6. 风险、边界与改进建议

### 6.1 风险点

1. **sql.js 内存数据库限制**
   - 现状：整个数据库加载到内存
   - 风险：大数据集时内存占用高
   - 建议：考虑 better-sqlite3 用于大容量场景

2. **ps 命令解析脆弱性**
   - 现状：正则匹配 `ps aux` 输出
   - 风险：不同系统 ps 格式差异
   - 示例：BSD vs GNU ps

3. **文件行数统计不准确**
   - 现状：简单按 `\n` 分割
   - 风险：无换行符结尾的文件少计一行

4. **硬编码 CVE 列表**
   - 现状：CVE-1/2/3 固定初始化
   - 风险：新增 CVE 需要修改代码

5. **Daemon 模式无优雅退出**
   - 现状：`setInterval` 无信号处理
   - 风险：强制终止可能损坏数据库

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| v3 目录不存在 | 模块列表为空，进度为 0 |
| security/src 不存在 | CVE 状态保持 pending |
| ps 命令失败 | 返回全 0 进程计数 |
| package-lock.json 不存在 | npm audit 跳过（返回 0） |
| 模块无 src 目录 | progress 基础分 10% |

### 6.3 改进建议

1. **添加信号处理**
   ```javascript
   process.on('SIGTERM', async () => {
     await persist();
     db.close();
     process.exit(0);
   });
   ```

2. **跨平台进程检测**
   ```javascript
   function countProcesses() {
     try {
       // Windows
       if (process.platform === 'win32') {
         const ps = execSync('tasklist /FO CSV', { encoding: 'utf-8' });
         // Parse CSV...
       }
       // Unix
       const ps = execSync('ps aux', { encoding: 'utf-8' });
       // ...
     }
   }
   ```

3. **增量同步**
   - 当前：每次全量扫描
   - 建议：基于文件修改时间增量更新

4. **CVE 配置外部化**
   ```json
   // cve-config.json
   {
     "cves": [
       {"id": "CVE-1", "description": "...", "fixed_by": "..."}
     ]
   }
   ```

5. **指标历史记录**
   - 当前：仅最新状态
   - 建议：添加时间序列表

6. **并发写入保护**
   ```javascript
   import { lock } from 'proper-lockfile';
   
   async function persist() {
     await lock(DB_PATH);
     try {
       // write...
     } finally {
       await unlock(DB_PATH);
     }
   }
   ```
