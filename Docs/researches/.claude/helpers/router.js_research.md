# router.js 深度研究文档

## 1. 场景与职责

`router.js` 是 Claude Flow 的 Agent 任务路由器，基于规则匹配将任务分配给最适合的 Agent 类型。通过关键词模式匹配，实现简单的任务分发逻辑。

**核心职责：**
- 解析任务描述
- 基于关键词匹配路由到对应 Agent
- 提供置信度评分
- 列出可用 Agent 类型

## 2. 功能点目的

### 2.1 Agent 能力定义 (AGENT_CAPABILITIES)
定义8种 Agent 类型及其能力范围：
- **coder**: 代码生成、重构、调试、实现
- **tester**: 单元测试、集成测试、覆盖率、测试生成
- **reviewer**: 代码审查、安全审计、质量检查、最佳实践
- **researcher**: 网络搜索、文档、分析、总结
- **architect**: 系统设计、架构、模式、可扩展性
- **backend-dev**: API、数据库、服务器、认证
- **frontend-dev**: UI、React、CSS、组件
- **devops**: CI/CD、Docker、部署、基础设施

### 2.2 任务模式匹配 (TASK_PATTERNS)
基于正则表达式的路由规则：
- **代码模式**：implement/create/build → coder
- **测试模式**：test/spec/coverage → tester
- **审查模式**：review/audit/check → reviewer
- **研究模式**：research/find/search → researcher
- **设计模式**：design/architect/structure → architect
- **后端模式**：api/endpoint/server → backend-dev
- **前端模式**：ui/frontend/component → frontend-dev
- **DevOps 模式**：deploy/docker/ci → devops

### 2.3 路由决策 (routeTask)
- **匹配逻辑**：按顺序测试所有模式
- **置信度**：匹配成功 0.8，默认 0.5
- **回退**：无匹配时返回 coder

## 3. 具体技术实现

### 3.1 模式匹配实现
```javascript
function routeTask(task) {
  const taskLower = task.toLowerCase();
  
  for (const [pattern, agent] of Object.entries(TASK_PATTERNS)) {
    const regex = new RegExp(pattern, 'i');
    if (regex.test(taskLower)) {
      return {
        agent,
        confidence: 0.8,
        reason: `Matched pattern: ${pattern}`,
      };
    }
  }
  
  // 默认回退
  return {
    agent: 'coder',
    confidence: 0.5,
    reason: 'Default routing - no specific pattern matched',
  };
}
```

### 3.2 数据结构
```javascript
const AGENT_CAPABILITIES = {
  coder: ['code-generation', 'refactoring', 'debugging', 'implementation'],
  // ...
};

const TASK_PATTERNS = {
  'implement|create|build|add|write code': 'coder',
  'test|spec|coverage|unit test|integration': 'tester',
  // ...
};
```

### 3.3 CLI 接口
```javascript
const task = process.argv.slice(2).join(' ');
if (task) {
  const result = routeTask(task);
  console.log(JSON.stringify(result, null, 2));
} else {
  console.log('Usage: router.js <task description>');
  console.log('\nAvailable agents:', Object.keys(AGENT_CAPABILITIES).join(', '));
}
```

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用
无内部文件依赖。

### 4.2 CLI 接口
```bash
node router.js <task description>
```

### 4.3 程序导出
```javascript
module.exports = { routeTask, AGENT_CAPABILITIES, TASK_PATTERNS };
```

## 5. 依赖与外部交互

### 5.1 外部依赖
无外部依赖，纯 Node.js 内置功能。

### 5.2 调用方
- 其他脚本：程序化路由决策
- 用户：CLI 测试路由逻辑

### 5.3 被调用方
- 无

## 6. 风险、边界与改进建议

### 6.1 风险点

1. **简单正则匹配的局限性**
   - 现状：基于关键词的简单 OR 匹配
   - 问题：无法处理复杂语义
   - 示例："Don't implement this" 会错误匹配到 coder

2. **无上下文感知**
   - 现状：单条任务描述独立路由
   - 问题：无法利用历史路由决策

3. **硬编码规则难以维护**
   - 现状：规则内嵌在代码中
   - 问题：新增 Agent 类型需要修改源码

4. **无负载均衡**
   - 现状：总是返回单一 Agent
   - 问题：无法分发到多个可用 Agent

5. **置信度计算简单**
   - 现状：固定 0.8/0.5
   - 问题：无法反映实际匹配质量

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 空任务 | 显示帮助和可用 Agent 列表 |
| 多模式匹配 | 返回第一个匹配的 Agent |
| 无匹配 | 返回 coder（置信度 0.5） |
| 大小写混合 | 统一转小写后匹配 |

### 6.3 改进建议

1. **基于嵌入的语义路由**
   ```javascript
   // 使用 learning-service.mjs 的嵌入服务
   const { EmbeddingService } = require('./learning-service.mjs');
   
   async function routeTaskSemantic(task) {
     const embedding = await embeddingService.embed(task);
     // 与 Agent 描述向量比较余弦相似度
   }
   ```

2. **外部规则配置**
   ```json
   // router-rules.json
   {
     "agents": {
       "coder": {
         "patterns": ["implement", "create", "build"],
         "negative_patterns": ["don't implement"],
         "capabilities": ["code-generation", "refactoring"]
       }
     }
   }
   ```

3. **历史学习**
   ```javascript
   // 记录路由决策和实际效果
   function recordRoutingResult(task, agent, success) {
     // 存储到 learning-service
     // 用于优化未来路由
   }
   ```

4. **多 Agent 推荐**
   ```javascript
   function routeTaskMulti(task, k = 3) {
     const scores = Object.entries(AGENT_CAPABILITIES)
       .map(([agent, caps]) => ({
         agent,
         score: calculateMatchScore(task, caps)
       }))
       .sort((a, b) => b.score - a.score)
       .slice(0, k);
     return scores;
   }
   ```

5. **否定模式支持**
   ```javascript
   const TASK_PATTERNS = {
     positive: { 'implement|create': 'coder' },
     negative: { "don't implement|skip": null }
   };
   ```

6. **领域感知路由**
   ```javascript
   // 根据当前项目类型调整权重
   const projectType = detectProjectType(); // node/python/rust
   const weights = PROJECT_TYPE_WEIGHTS[projectType];
   ```
