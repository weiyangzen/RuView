# Auto Memory Bridge Hook 深度研究

## 场景与职责

`auto-memory-hook.mjs` 是 Claude Flow V3 的记忆桥接钩子，实现 ADR-048/049 规范，负责在 Claude Code 会话生命周期中自动导入/同步记忆数据。该脚本连接 AutoMemoryBridge、LearningBridge 和 MemoryGraph，实现跨会话的上下文持久化。

**核心职责：**
- **SessionStart:** 从自动记忆文件导入到后端存储
- **SessionEnd:** 将洞察同步回 MEMORY.md 文件
- **状态查询:** 显示桥接状态和配置
- **配置读取:** 解析 `.claude-flow/config.yaml` 中的记忆设置

## 功能点目的

### 1. 记忆导入 (doImport)
**目的：** 会话开始时加载历史记忆，提供上下文连续性
**流程：**
1. 尝试加载 `@claude-flow/memory` 包
2. 读取配置文件获取学习/图配置
3. 初始化 JsonFileBackend 存储后端
4. 创建 AutoMemoryBridge 实例
5. 执行 `importFromAutoMemory()` 导入条目

### 2. 记忆同步 (doSync)
**目的：** 会话结束时持久化新产生的洞察
**流程：**
1. 检查后端是否有条目待同步
2. 创建 AutoMemoryBridge 实例
3. 执行 `syncToAutoMemory()` 同步条目
4. 调用 `curateIndex()` 整理 MEMORY.md 索引
5. 清理资源

### 3. 状态查询 (doStatus)
**目的：** 诊断记忆系统健康状态
**输出：**
- 记忆包可用性
- 存储文件状态
- LearningBridge/MemoryGraph/AgentScopes 启用状态
- 条目数量统计

## 具体技术实现

### 关键流程

```javascript
// 导入流程
async function doImport() {
  const memPkg = await loadMemoryPackage();  // 三级加载策略
  if (!memPkg) return;  // 静默跳过
  
  const config = readConfig();
  const backend = new JsonFileBackend(STORE_PATH);
  await backend.initialize();
  
  const bridge = new memPkg.AutoMemoryBridge(backend, bridgeConfig);
  const result = await bridge.importFromAutoMemory();
  // 输出导入统计
}

// 同步流程
async function doSync() {
  const entryCount = await backend.count();
  if (entryCount === 0) return;  // 无数据跳过
  
  const bridge = new memPkg.AutoMemoryBridge(backend, bridgeConfig);
  const syncResult = await bridge.syncToAutoMemory();
  await bridge.curateIndex();
  
  if (bridge.destroy) bridge.destroy();
  await backend.shutdown();
}
```

### 数据结构

#### JsonFileBackend (IMemoryBackend 实现)
```javascript
class JsonFileBackend {
  entries = new Map();  // id -> entry
  
  // 核心方法
  async store(entry)    // 存储条目
  async get(id)         // 按 ID 获取
  async getByKey(key, ns)  // 按 key + namespace 获取
  async query(opts)     // 条件查询
  async search()        // 向量搜索(空实现)
  async bulkInsert/bulkDelete  // 批量操作
}
```

#### 条目结构
```javascript
{
  id: string,
  key: string,
  content: string,
  namespace: string,
  type: 'semantic' | 'episodic' | 'procedural' | 'working' | 'cache',
  metadata: object,
  tags: string[],
  createdAt: number,
  updatedAt: number
}
```

#### 配置结构
```javascript
{
  learningBridge: {
    enabled: boolean,
    sonaMode: 'conservative' | 'balanced' | 'aggressive',
    confidenceDecayRate: number,
    accessBoostAmount: number,
    consolidationThreshold: number
  },
  memoryGraph: {
    enabled: boolean,
    pageRankDamping: number,
    maxNodes: number,
    similarityThreshold: number
  },
  agentScopes: {
    enabled: boolean,
    defaultScope: 'project' | 'global'
  }
}
```

### 记忆包加载策略

```javascript
async function loadMemoryPackage() {
  // 策略1: 本地开发构建
  const localDist = join(PROJECT_ROOT, 'v3/@claude-flow/memory/dist/index.js');
  if (existsSync(localDist)) return await import(`file://${localDist}`);
  
  // 策略2: npm 安装包
  try { return await import('@claude-flow/memory'); } catch {}
  
  // 策略3: CLI 捆绑包
  const cliMemory = join(PROJECT_ROOT, 'node_modules/@claude-flow/memory/dist/index.js');
  if (existsSync(cliMemory)) return await import(`file://${cliMemory}`);
  
  return null;
}
```

### YAML 配置解析

```javascript
function readConfig() {
  // 简单正则解析，非完整 YAML 解析器
  const getBool = (key) => {
    const match = yaml.match(new RegExp(`${key}:\\s*(true|false)`, 'i'));
    return match ? match[1] === 'true' : undefined;
  };
  // 提取 learningBridge.enabled 等配置项
}
```

## 关键代码路径与文件引用

### 内部路径
- **脚本位置：** `.claude/helpers/auto-memory-hook.mjs`
- **数据目录：** `.claude-flow/data/`
- **存储文件：** `auto-memory-store.json`
- **配置文件：** `.claude-flow/config.yaml`

### 依赖包路径
- `v3/@claude-flow/memory/dist/index.js` - 本地开发
- `@claude-flow/memory` - npm 包
- `node_modules/@claude-flow/memory/dist/index.js` - CLI 捆绑

### 调用关系
```
Claude Code settings.json
  ├── SessionStart: auto-memory-hook.mjs import
  └── SessionEnd: auto-memory-hook.mjs sync

Manual Usage:
  node auto-memory-hook.mjs {import|sync|status}
```

### 集成组件
- `AutoMemoryBridge` - 自动记忆桥接核心
- `LearningBridge` - 学习模式管理
- `MemoryGraph` - 记忆图网络
- `intelligence.cjs` - 智能层(读取 graph-state.json)

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| `node` | ESM 执行环境 | 是 |
| `@claude-flow/memory` | 记忆核心功能 | 否(优雅降级) |
| `fs` | 文件系统操作 | 是 |
| `path` | 路径处理 | 是 |
| `url` | fileURLToPath | 是 |

### 配置文件依赖
- `.claude-flow/config.yaml` - 记忆系统配置
- 缺失时使用硬编码默认值

### 被依赖方
- Claude Code `settings.json` 钩子配置
- `hook-handler.cjs` - 可能通过 session-restore/session-end 调用

## 风险、边界与改进建议

### 已知风险

1. **记忆包缺失导致功能降级**
   - 如果 `@claude-flow/memory` 不可用，整个记忆系统失效
   - **缓解：** 已实现优雅降级，静默跳过

2. **YAML 解析简陋**
   - 使用正则表达式而非完整 YAML 解析器
   - 复杂配置可能解析失败
   - **缓解：** 使用默认值回退

3. **存储文件损坏**
   - JSON 文件损坏会导致整个记忆丢失
   - **缓解：** 备份机制缺失

4. **并发访问冲突**
   - 无文件锁机制
   - 多 Claude Code 实例可能冲突
   - **缓解：** 建议单实例运行

### 边界条件

| 场景 | 行为 |
|------|------|
| 记忆包不可用 | 静默跳过，输出 "Memory package not available" |
| 存储文件不存在 | 初始化空存储 |
| 配置文件不存在 | 使用硬编码默认值 |
| 无条目可同步 | 提前返回，不创建空同步 |
| 导入/同步失败 | 捕获异常，非关键错误不中断 |

### 改进建议

1. **完整 YAML 解析**
   ```javascript
   import yaml from 'js-yaml';
   const config = yaml.load(readFileSync(configPath, 'utf-8'));
   ```

2. **存储备份机制**
   ```javascript
   // 写入前创建备份
   if (existsSync(STORE_PATH)) {
     copyFileSync(STORE_PATH, `${STORE_PATH}.backup`);
   }
   ```

3. **文件锁机制**
   ```javascript
   import { lock } from 'proper-lockfile';
   await lock(STORE_PATH);
   ```

4. **增量同步**
   - 只同步变更的条目
   - 减少 I/O 和冲突风险

5. **记忆压缩**
   - 大记忆文件自动压缩
   - 减少存储占用

6. **跨设备同步**
   - 集成云存储 API
   - 多设备记忆共享

### 性能特征

- **启动开销：** ~50-200ms (取决于存储大小)
- **存储限制：** 无硬性限制，但大文件影响性能
- **内存占用：** 加载整个存储到内存
- **I/O 模式：** 全量读写，非增量

### 调试建议

```bash
# 查看当前状态
node .claude/helpers/auto-memory-hook.mjs status

# 手动触发导入
node .claude/helpers/auto-memory-hook.mjs import

# 检查存储文件
ls -la .claude-flow/data/auto-memory-store.json
cat .claude-flow/data/auto-memory-store.json | jq '. | length'
```
