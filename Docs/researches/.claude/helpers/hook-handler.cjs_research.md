# Hook Handler (Cross-Platform) 深度研究

## 场景与职责

`hook-handler.cjs` 是 Claude Flow V3 的跨平台钩子分发器，作为 Claude Code 与各种辅助模块之间的桥梁。该脚本负责将钩子事件路由到适当的处理模块，并协调会话生命周期管理。

**核心职责：**
- 分发钩子事件到对应处理函数
- 安全加载辅助模块(抑制 stdout 污染)
- 集成 Intelligence 层提供上下文
- 管理会话生命周期(start/restore/end)
- 记录编辑和任务指标
- 提供任务路由决策

## 功能点目的

### 1. 任务路由 (route)
**目的：** 将用户任务路由到最优代理
**流程：**
1. 调用 `intelligence.getContext()` 获取智能上下文
2. 调用 `router.routeTask()` 获取路由决策
3. 格式化输出为 Claude Code 可解析的格式

**输出格式：** 包含路由方法、语义匹配、主要推荐、替代代理、估计指标等

### 2. 命令前验证 (pre-bash)
**目的：** 防止危险命令执行
**检查：** 黑名单匹配(`rm -rf /`, `format c:`, fork bomb 等)
**行为：** 发现危险命令时输出错误并退出码 1

### 3. 编辑后记录 (post-edit)
**目的：** 记录编辑操作用于学习和指标
**操作：**
- 调用 `session.metric('edits')` 更新会话指标
- 调用 `intelligence.recordEdit()` 记录到智能层

### 4. 会话恢复 (session-restore)
**目的：** 恢复或启动新会话
**流程：**
1. 尝试 `session.restore()`
2. 如失败则 `session.start()`
3. 调用 `intelligence.init()` 初始化智能图

### 5. 会话结束 (session-end)
**目的：** 清理和持久化会话数据
**流程：**
1. 调用 `intelligence.consolidate()` 整合洞察
2. 调用 `session.end()` 结束会话

### 6. 任务生命周期 (pre-task/post-task)
**目的：** 追踪任务执行并提供反馈
**操作：**
- pre-task: 更新任务计数，执行路由
- post-task: 提供成功反馈给智能层

### 7. 统计查询 (stats)
**目的：** 显示智能层诊断信息
**实现：** 调用 `intelligence.stats()`

## 具体技术实现

### 模块安全加载

```javascript
// 抑制 stdout 的安全 require
function safeRequire(modulePath) {
  try {
    if (fs.existsSync(modulePath)) {
      const origLog = console.log;
      const origError = console.error;
      console.log = () => {};
      console.error = () => {};
      try {
        const mod = require(modulePath);
        return mod;
      } finally {
        console.log = origLog;
        console.error = origError;
      }
    }
  } catch (e) {}
  return null;
}
```

### 处理函数映射

```javascript
const handlers = {
  'route': () => { /* 路由逻辑 */ },
  'pre-bash': () => { /* 命令验证 */ },
  'post-edit': () => { /* 编辑记录 */ },
  'session-restore': () => { /* 会话恢复 */ },
  'session-end': () => { /* 会话结束 */ },
  'pre-task': () => { /* 任务开始 */ },
  'post-task': () => { /* 任务结束 */ },
  'stats': () => { /* 统计查询 */ },
};
```

### 路由输出格式

```
[INFO] Routing task: <prompt>

Routing Method
  - Method: keyword
  - Backend: keyword matching
  - Latency: 0.234ms
  - Matched Pattern: keyword-fallback

Semantic Matches:
  bugfix-task: 15.0%
  devops-task: 14.0%
  testing-task: 13.0%

+------------------- Primary Recommendation -------------------+
| Agent: coder                                                 |
| Confidence: 80.0%                                            |
| Reason: Matched pattern: implement|create|build...           |
+--------------------------------------------------------------+

Alternative Agents
+------------+------------+-------------------------------------+
| Agent Type | Confidence | Reason                              |
+------------+------------+-------------------------------------+
| researcher |      60.0% | Alternative agent...                |
| tester     |      50.0% | Alternative agent...                |
+------------+------------+-------------------------------------+

Estimated Metrics
  - Success Probability: 70.0%
  - Estimated Duration: 10-30 min
  - Complexity: LOW
```

### 危险命令黑名单

```javascript
const dangerous = [
  'rm -rf /',      // 删除根目录
  'format c:',     // 格式化 C 盘
  'del /s /q c:\\', // Windows 删除
  ':(){:|:&};:',   // Fork bomb
];
```

## 关键代码路径与文件引用

### 内部路径
- **脚本位置：** `.claude/helpers/hook-handler.cjs`
- **辅助模块目录：** `.claude/helpers/`

### 依赖模块
- `router.js` - 任务路由决策
- `session.js` - 会话生命周期管理
- `memory.js` - 内存/存储操作
- `intelligence.cjs` - 智能层(PageRank、反馈)

### 调用关系
```
Claude Code settings.json:
  SessionStart: hook-handler.cjs session-restore
  SessionEnd: hook-handler.cjs session-end
  PreCommand: hook-handler.cjs pre-bash
  PostEdit: hook-handler.cjs post-edit
  PreTask: hook-handler.cjs pre-task
  PostTask: hook-handler.cjs post-task

Manual Usage:
  node hook-handler.cjs <command> [args]
```

### 数据流
```
User Input
  └── route
       ├── intelligence.getContext() ──> ranked-context.json
       └── router.routeTask() ──> AGENT_CAPABILITIES

Session Lifecycle
  ├── session-restore
  │   ├── session.restore/start()
  │   └── intelligence.init() ──> graph-state.json
  └── session-end
      ├── intelligence.consolidate() ──> pending-insights.jsonl
      └── session.end()

Edit/Task Tracking
  ├── post-edit ──> intelligence.recordEdit()
  ├── pre-task ──> session.metric('tasks')
  └── post-task ──> intelligence.feedback(true)
```

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| `node` | CommonJS 执行环境 | 是 |
| `path` | 路径处理 | 是 |
| `fs` | 文件系统 | 是 |

### 可选模块依赖
| 模块 | 功能 | 降级行为 |
|------|------|----------|
| `router.js` | 任务路由 | 使用默认路由 |
| `session.js` | 会话管理 | 最小化实现 |
| `memory.js` | 内存操作 | 跳过 |
| `intelligence.cjs` | 智能层 | 跳过智能功能 |

### 被依赖方
- Claude Code `settings.json` 钩子配置
- 命令行手动调用

## 风险、边界与改进建议

### 已知风险

1. **模块加载失败**
   - 辅助模块缺失时功能降级
   - 但可能静默失败，用户不知情
   - **缓解：** 添加更明显的降级提示

2. **错误抑制过度**
   - `try-catch` 包裹可能隐藏真正的问题
   - **缓解：** 区分可恢复错误和致命错误

3. **stdout 抑制副作用**
   - `safeRequire` 可能抑制重要的初始化日志
   - **缓解：** 使用更精细的日志级别控制

4. **路由输出硬编码**
   - 部分路由输出是硬编码的模拟数据
   - 如语义匹配百分比固定
   - **缓解：** 集成真实语义分析

### 边界条件

| 场景 | 行为 |
|------|------|
| 无命令参数 | 显示使用说明 |
| 未知命令 | 输出 "[OK] Hook: <command>" |
| 模块加载失败 | 静默降级，使用默认行为 |
| 处理函数抛出异常 | 捕获并输出警告，不中断 Claude Code |
| 环境变量缺失 | 使用空字符串或默认值 |

### 改进建议

1. **模块加载诊断**
   ```javascript
   // 显示加载状态
   const modules = {
     router: safeRequire('./router.js'),
     session: safeRequire('./session.js'),
     intelligence: safeRequire('./intelligence.cjs'),
   };
   
   if (process.env.DEBUG) {
     console.log('[hook-handler] Loaded modules:', 
       Object.entries(modules)
           .filter(([_, v]) => v)
           .map(([k]) => k)
     );
   }
   ```

2. **异步处理支持**
   ```javascript
   // 支持 async 处理函数
   const handlers = {
     'route': async () => {
       const ctx = await intelligence?.getContextAsync?.(prompt);
     },
   };
   
   // 执行时 await
   if (command && handlers[command]) {
     try {
       await handlers[command]();
     } catch (e) {
       console.log(`[WARN] Hook ${command} error: ${e.message}`);
     }
   }
   ```

3. **配置化危险命令**
   ```javascript
   // 从文件加载黑名单
   const dangerousPath = path.join(__dirname, 'dangerous-commands.json');
   const dangerous = fs.existsSync(dangerousPath)
     ? JSON.parse(fs.readFileSync(dangerousPath))
     : ['rm -rf /', 'format c:', ...];
   ```

4. **钩子链支持**
   ```javascript
   // 支持多个处理函数串联
   const handlers = {
     'post-edit': [
       () => session?.metric?.('edits'),
       () => intelligence?.recordEdit?.(file),
       () => learning?.record?.('edit', file),
     ],
   };
   
   // 执行所有处理器
   handlers[command]?.forEach(fn => {
     try { fn(); } catch (e) {}
   });
   ```

5. **性能监控**
   ```javascript
   // 记录钩子执行时间
   const start = performance.now();
   handlers[command]();
   const duration = performance.now() - start;
   
   if (duration > 100) {
     console.log(`[WARN] Slow hook ${command}: ${duration.toFixed(2)}ms`);
   }
   ```

6. **类型安全**
   ```typescript
   // 迁移到 TypeScript 获得类型检查
   type HookCommand = 'route' | 'pre-bash' | 'post-edit' | ...;
   
   interface HookContext {
     prompt: string;
     file?: string;
     command?: string;
   }
   ```

### 性能特征

- **启动时间：** ~50-100ms (模块加载)
- **执行时间：** <10ms (大多数钩子)
- **内存占用：** 取决于加载的模块
- **I/O：** 读写 session 和 intelligence 文件

### 使用示例

```bash
# 路由任务
node hook-handler.cjs route "Implement login feature"

# 会话恢复
node hook-handler.cjs session-restore

# 记录编辑
TOOL_INPUT_file_path=src/auth.ts node hook-handler.cjs post-edit

# 查看统计
node hook-handler.cjs stats

# 查看 JSON 格式统计
node hook-handler.cjs stats --json
```
