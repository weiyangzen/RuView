# memory.js 深度研究文档

## 1. 场景与职责

`memory.js` 是 Claude Flow 的简单键值内存管理工具，提供跨会话的轻量级上下文持久化能力。作为最基础的内存抽象层，它支持基本的 CRUD 操作，用于存储和检索跨会话的上下文数据。

**核心职责：**
- 简单的键值对存储
- 跨会话数据持久化
- 基础内存管理（get/set/delete/clear/keys）
- 为其他组件提供轻量级状态存储

## 2. 功能点目的

### 2.1 内存加载 (loadMemory)
- **目的**：从磁盘加载内存数据
- **路径**：`.claude-flow/data/memory.json`
- **容错**：文件不存在或解析失败时返回空对象

### 2.2 内存保存 (saveMemory)
- **目的**：将内存数据持久化到磁盘
- **行为**：自动创建目录结构
- **格式**：格式化的 JSON（2空格缩进）

### 2.3 命令集
| 命令 | 功能 | 参数 |
|------|------|------|
| get | 获取值/全部内存 | [key] |
| set | 设置键值 | key, value |
| delete | 删除键 | key |
| clear | 清空内存 | - |
| keys | 列出所有键 | - |

## 3. 具体技术实现

### 3.1 数据结构
```javascript
// memory.json 格式
{
  "key1": "value1",
  "key2": { "nested": "data" },
  "_updated": "2024-01-01T00:00:00.000Z"
}
```

### 3.2 关键实现细节

**路径解析：**
```javascript
const MEMORY_DIR = path.join(process.cwd(), '.claude-flow', 'data');
const MEMORY_FILE = path.join(MEMORY_DIR, 'memory.json');
```

**自动更新戳：**
```javascript
memory._updated = new Date().toISOString();
```

**键过滤（keys 命令）：**
```javascript
const keys = Object.keys(memory).filter(k => !k.startsWith('_'));
```

### 3.3 CLI 解析
```javascript
const [,, command, key, ...valueParts] = process.argv;
const value = valueParts.join(' ');
```

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用
| 路径 | 用途 |
|------|------|
| `.claude-flow/data/memory.json` | 内存数据文件 |

### 4.2 CLI 接口
```bash
node memory.js <get|set|delete|clear|keys> [key] [value]
```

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
- 其他脚本：通过 `require('./memory.js')` 程序化调用
- 用户：CLI 直接操作

### 5.3 被调用方
- 无

## 6. 风险、边界与改进建议

### 6.1 风险点

1. **无并发控制**
   - 现状：无文件锁机制
   - 风险：多进程同时写入可能导致数据损坏
   - 场景：并行脚本同时调用 set

2. **同步 I/O 阻塞**
   - 现状：使用 `readFileSync`/`writeFileSync`
   - 风险：大内存文件时阻塞事件循环

3. **无数据验证**
   - 现状：直接存储任意值
   - 风险：循环引用导致 JSON 序列化失败

4. **路径依赖 process.cwd()**
   - 现状：使用 `process.cwd()` 解析路径
   - 风险：从不同目录运行时找不到内存文件

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 内存文件不存在 | 返回空对象 |
| JSON 解析失败 | 返回空对象（静默忽略） |
| set 无 key 参数 | 输出错误，不执行 |
| delete 无 key 参数 | 输出错误，不执行 |
| value 含空格 | 自动拼接所有剩余参数 |

### 6.3 改进建议

1. **添加文件锁机制**
   ```javascript
   const lockfile = require('proper-lockfile');
   async function saveMemory(memory) {
     await lockfile.lock(MEMORY_FILE);
     try {
       fs.writeFileSync(MEMORY_FILE, JSON.stringify(memory, null, 2));
     } finally {
       await lockfile.unlock(MEMORY_FILE);
     }
   }
   ```

2. **异步 API 支持**
   ```javascript
   async function loadMemoryAsync() {
     try {
       const data = await fs.promises.readFile(MEMORY_FILE, 'utf-8');
       return JSON.parse(data);
     } catch {
       return {};
     }
   }
   ```

3. **Schema 验证**
   ```javascript
   const Joi = require('joi');
   const memorySchema = Joi.object().pattern(
     Joi.string(),
     Joi.alternatives().try(Joi.string(), Joi.number(), Joi.object())
   );
   ```

4. **基于项目根目录的路径解析**
   ```javascript
   const PROJECT_ROOT = require('find-root')(process.cwd());
   const MEMORY_DIR = path.join(PROJECT_ROOT, '.claude-flow', 'data');
   ```

5. **添加命名空间支持**
   ```javascript
   // 支持按功能隔离内存
   memory.js set --namespace=swarm key value
   ```

6. **历史版本**
   ```javascript
   // 保存修改历史
   memory._history = memory._history || [];
   memory._history.push({
     key, oldValue: memory[key], newValue: value,
     timestamp: new Date().toISOString()
   });
   ```
