# session.js 深度研究文档

## 1. 场景与职责

`session.js` 是 Claude Flow 的会话管理器，处理会话的生命周期管理（启动、恢复、结束）。它跟踪会话元数据、上下文和指标，支持跨会话的状态持久化。

**核心职责：**
- 会话启动和初始化
- 会话状态恢复
- 会话结束和归档
- 会话指标跟踪（编辑、命令、任务、错误）
- 上下文键值存储

## 2. 功能点目的

### 2.1 会话启动 (start)
- **目的**：创建新会话
- **生成 ID**：`session-${Date.now()}`
- **记录信息**：
  - 开始时间
  - 当前工作目录
  - 空上下文对象
  - 零值指标

### 2.2 会话恢复 (restore)
- **目的**：恢复中断的会话
- **行为**：更新 `restoredAt` 时间戳
- **限制**：仅恢复元数据，不恢复运行时状态

### 2.3 会话结束 (end)
- **目的**：完成会话并归档
- **操作**：
  - 计算持续时间
  - 归档到 `sessions/${sessionId}.json`
  - 删除当前会话文件
  - 输出会话统计

### 2.4 状态查看 (status)
- **目的**：显示当前会话信息
- **输出**：ID、开始时间、持续时间、指标

### 2.5 上下文管理 (update/get)
- **目的**：存储和检索会话特定数据
- **机制**：键值对存储在 `session.context`

### 2.6 指标跟踪 (metric)
- **目的**：记录可计数事件
- **支持指标**：edits、commands、tasks、errors
- **操作**：递增指定指标计数器

## 3. 具体技术实现

### 3.1 数据结构
```javascript
// 会话对象结构
{
  id: "session-1234567890",
  startedAt: "2024-01-01T00:00:00.000Z",
  cwd: "/path/to/project",
  context: {
    // 用户定义的键值对
  },
  metrics: {
    edits: 0,
    commands: 0,
    tasks: 0,
    errors: 0
  },
  restoredAt: "2024-01-01T01:00:00.000Z",  // 可选
  endedAt: "2024-01-01T02:00:00.000Z",     // 结束时
  duration: 3600000                          // 毫秒
}
```

### 3.2 文件路径
```javascript
const SESSION_DIR = path.join(process.cwd(), '.claude-flow', 'sessions');
const SESSION_FILE = path.join(SESSION_DIR, 'current.json');
```

### 3.3 关键实现细节

**会话 ID 生成：**
```javascript
const sessionId = `session-${Date.now()}`;
```

**持续时间计算：**
```javascript
session.duration = Date.now() - new Date(session.startedAt).getTime();
```

**归档流程：**
```javascript
const archivePath = path.join(SESSION_DIR, `${session.id}.json`);
fs.writeFileSync(archivePath, JSON.stringify(session, null, 2));
fs.unlinkSync(SESSION_FILE);
```

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用
| 路径 | 用途 |
|------|------|
| `.claude-flow/sessions/` | 会话存储目录 |
| `.claude-flow/sessions/current.json` | 当前活跃会话 |
| `.claude-flow/sessions/session-*.json` | 归档会话 |

### 4.2 CLI 接口
```bash
node session.js <command> [args]
```

| 命令 | 功能 | 示例 |
|------|------|------|
| start | 启动新会话 | `session.js start` |
| restore | 恢复会话 | `session.js restore` |
| end | 结束会话 | `session.js end` |
| status | 查看状态 | `session.js status` |
| update | 更新上下文 | `session.js update key value` |
| get | 获取上下文 | `session.js get [key]` |
| metric | 记录指标 | `session.js metric edits` |

### 4.3 程序导出
```javascript
module.exports = commands;
```

## 5. 依赖与外部交互

### 5.1 外部依赖
| 模块 | 用途 | 内置 |
|------|------|------|
| fs | 文件操作 | 是 |
| path | 路径处理 | 是 |

### 5.2 调用方
- `learning-hooks.sh`: 会话生命周期集成
- `statusline.cjs`: 读取会话持续时间
- 其他脚本：程序化会话管理

### 5.3 被调用方
- 无

## 6. 风险、边界与改进建议

### 6.1 风险点

1. **无并发控制**
   - 现状：无文件锁
   - 风险：多进程同时修改会话文件

2. **process.cwd() 依赖**
   - 现状：基于当前工作目录解析路径
   - 风险：从不同目录运行会创建独立会话

3. **无会话过期机制**
   - 现状：current.json 永久存在
   - 风险：陈旧会话被误恢复

4. **指标类型硬编码**
   - 现状：仅支持 edits/commands/tasks/errors
   - 限制：无法扩展自定义指标

5. **无会话验证**
   - 现状：不检查会话数据完整性
   - 风险：损坏的 JSON 导致异常

6. **同步 I/O 阻塞**
   - 现状：使用同步文件操作
   - 风险：高频调用时性能影响

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 会话文件不存在 | restore/end/status 返回 null/错误 |
| 重复启动 | 覆盖 current.json（无警告） |
| 无活跃会话时 end | 输出 "No active session" |
| 无效 JSON | get 返回 null，其他命令可能崩溃 |
| 空上下文 get | 返回整个 context 对象 |

### 6.3 改进建议

1. **添加文件锁**
   ```javascript
   const lockfile = require('proper-lockfile');
   
   async function withLock(fn) {
     const release = await lockfile.lock(SESSION_FILE);
     try {
       return await fn();
     } finally {
       await release();
     }
   }
   ```

2. **基于项目根目录的路径**
   ```javascript
   const findRoot = require('find-root');
   const PROJECT_ROOT = findRoot(process.cwd());
   const SESSION_DIR = path.join(PROJECT_ROOT, '.claude-flow', 'sessions');
   ```

3. **会话过期检测**
   ```javascript
   function isSessionExpired(session, maxAge = 24 * 60 * 60 * 1000) {
     const age = Date.now() - new Date(session.startedAt).getTime();
     return age > maxAge;
   }
   
   // restore 时检查
   if (isSessionExpired(session)) {
     console.log('Session expired, creating new...');
     return commands.start();
   }
   ```

4. **动态指标支持**
   ```javascript
   metric: (name) => {
     const session = loadSession();
     if (!session.metrics[name]) {
       session.metrics[name] = 0;  // 自动初始化
     }
     session.metrics[name]++;
     saveSession(session);
   }
   ```

5. **会话数据验证**
   ```javascript
   const Joi = require('joi');
   const sessionSchema = Joi.object({
     id: Joi.string().required(),
     startedAt: Joi.date().iso().required(),
     metrics: Joi.object().pattern(Joi.string(), Joi.number())
   });
   
   const { error } = sessionSchema.validate(session);
   if (error) {
     console.error('Invalid session data:', error);
     return null;
   }
   ```

6. **异步 API**
   ```javascript
   const commands = {
     start: async () => {
       await fs.promises.mkdir(SESSION_DIR, { recursive: true });
       await fs.promises.writeFile(SESSION_FILE, JSON.stringify(session));
     }
   };
   ```

7. **会话历史查询**
   ```javascript
   list: () => {
     const archives = fs.readdirSync(SESSION_DIR)
       .filter(f => f.startsWith('session-') && f.endsWith('.json'))
       .map(f => JSON.parse(fs.readFileSync(path.join(SESSION_DIR, f))))
       .sort((a, b) => new Date(b.startedAt) - new Date(a.startedAt));
     return archives;
   }
   ```

8. **会话标签**
   ```javascript
   tag: (tagName) => {
     const session = loadSession();
     session.tags = session.tags || [];
     session.tags.push(tagName);
     saveSession(session);
   }
   ```
