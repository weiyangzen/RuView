# skill-builder 深度研究文档

**研究对象**: `.claude/skills/skill-builder`  
**研究范围**: 代码、脚本、配置、测试及实现上下文  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-04  
**文档版本**: v1.0

---

## 1. 场景与职责

### 1.1 定位与用途

`skill-builder` 是 Claude Code 技能生态系统中的一个**元技能 (Meta-Skill)**，其核心职责是：

1. **技能模板生成**: 提供标准化的 Claude Code Skill 创建模板
2. **规范定义**: 定义 SKILL.md 文件的 YAML frontmatter 规范、目录结构规范
3. **最佳实践指导**: 提供渐进式披露架构 (Progressive Disclosure Architecture) 的写作指南
4. **质量校验**: 提供技能发布前的验证检查清单

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| 创建新 Skill | 开发者参考本 skill 创建符合规范的自定义 skill |
| 规范查阅 | 了解 Claude Code Skill 的完整技术规范 |
| 模板选择 | 根据复杂度选择基础/中级/高级技能模板 |
| 验证检查 | 发布前对照检查清单验证技能完整性 |

### 1.3 调用方分析

- **直接调用方**: 人类开发者（通过阅读 SKILL.md）
- **间接调用方**: Claude Code 系统本身（加载 skill 元数据）
- **无程序调用方**: 本目录不包含可被其他代码导入/调用的脚本或模块

---

## 2. 功能点目的

### 2.1 核心功能模块

```
skill-builder/
├── SKILL.md                          # 主文档：规范定义与使用指南
└── .claude-flow/metrics/             # Claude Flow 运行时指标（自动生成的监控数据）
    ├── agent-metrics.json            # Agent 执行指标（空对象）
    ├── performance.json              # 性能监控数据
    └── task-metrics.json             # 任务执行记录
```

### 2.2 功能点详细说明

#### 2.2.1 YAML Frontmatter 规范定义

**目的**: 确保所有 skill 具有统一的元数据格式，便于 Claude Code 自动发现和加载

**关键约束**:
- `name`: 必填，最大 64 字符，Title Case 格式
- `description`: 必填，最大 1024 字符，必须包含 "what" 和 "when"
- 仅允许这两个字段，额外字段会被忽略

#### 2.2.2 渐进式披露架构

**目的**: 解决 100+ skills 时的上下文膨胀问题

**三级架构**:

| 级别 | 内容 | 加载时机 | 典型大小 |
|------|------|----------|----------|
| Level 1 | Metadata (name + description) | 启动时始终加载 | ~200 chars/skill |
| Level 2 | SKILL.md Body | Skill 被触发时加载 | ~1-10KB |
| Level 3+ | 引用的外部文件 | 按需加载 | Variable |

**收益计算**:
- 100 skills × ~61 chars = ~6KB 上下文（最小化）
- 仅激活 skill 的内容进入上下文

#### 2.2.3 三级技能模板

| 模板 | 复杂度 | 适用场景 | 包含组件 |
|------|--------|----------|----------|
| Template 1: Basic | 最小化 | 简单文档类 skill | SKILL.md only |
| Template 2: Intermediate | 中等 | 带脚本的 skill | SKILL.md + scripts/ |
| Template 3: Advanced | 完整功能 | 复杂工作流 skill | SKILL.md + scripts/ + resources/ + docs/ |

#### 2.2.4 目录结构规范

**强制要求**:
```
# 个人技能（全局可用）
~/.claude/skills/[skill-name]/
    └── SKILL.md

# 项目技能（项目内可用）
<project-root>/.claude/skills/[skill-name]/
    └── SKILL.md
```

**关键约束**: Skills 必须直接位于 `skills/` 下，**不支持嵌套子目录**

#### 2.2.5 验证检查清单

**检查类别**:
1. YAML Frontmatter 验证（5 项检查）
2. 文件结构验证（4 项检查）
3. 内容质量验证（6 项检查）
4. 渐进式披露验证（4 项检查）
5. 测试验证（5 项检查）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 Skill 元数据结构

```yaml
# YAML Frontmatter 规范格式
---
name: "Skill Name"                    # 字符串，最大 64 字符
description: "What and when to use"   # 字符串，最大 1024 字符
---
```

#### 3.1.2 Claude Flow 指标数据结构

**performance.json**:
```json
{
  "startTime": 1760892801445,        // 时间戳（毫秒）
  "sessionId": "session-1760892801445",
  "lastActivity": 1760892801445,
  "sessionDuration": 0,
  "totalTasks": 1,
  "successfulTasks": 1,
  "failedTasks": 0,
  "totalAgents": 0,
  "activeAgents": 0,
  "neuralEvents": 0,
  "memoryMode": {
    "reasoningbankOperations": 0,
    "basicOperations": 0,
    "autoModeSelections": 0,
    "modeOverrides": 0,
    "currentMode": "auto"
  },
  "operations": {
    "store": {"count": 0, "totalDuration": 0, "errors": 0},
    "retrieve": {"count": 0, "totalDuration": 0, "errors": 0},
    "query": {"count": 0, "totalDuration": 0, "errors": 0},
    "list": {"count": 0, "totalDuration": 0, "errors": 0},
    "delete": {"count": 0, "totalDuration": 0, "errors": 0},
    "search": {"count": 0, "totalDuration": 0, "errors": 0},
    "init": {"count": 0, "totalDuration": 0, "errors": 0}
  },
  "performance": {
    "avgOperationDuration": 0,
    "minOperationDuration": null,
    "maxOperationDuration": null,
    "slowOperations": 0,
    "fastOperations": 0,
    "totalOperationTime": 0
  },
  "storage": {
    "totalEntries": 0,
    "reasoningbankEntries": 0,
    "basicEntries": 0,
    "databaseSize": 0,
    "lastBackup": null,
    "growthRate": 0
  },
  "errors": {
    "total": 0,
    "byType": {},
    "byOperation": {},
    "recent": []
  },
  "reasoningbank": {
    "semanticSearches": 0,
    "sqlFallbacks": 0,
    "embeddingGenerated": 0,
    "consolidations": 0,
    "avgQueryTime": 0,
    "cacheHits": 0,
    "cacheMisses": 0
  }
}
```

**task-metrics.json**:
```json
[
  {
    "id": "cmd-hooks-1760892801573",
    "type": "hooks",
    "success": true,
    "duration": 77.53740999999997,
    "timestamp": 1760892801651,
    "metadata": {}
  }
]
```

**agent-metrics.json**: 空对象 `{}`（占位文件）

### 3.2 关键流程

#### 3.2.1 Skill 创建流程

```
1. 创建目录: mkdir -p ~/.claude/skills/my-skill
2. 创建 SKILL.md: 包含 YAML frontmatter + Markdown 内容
3. 可选: 创建 scripts/, resources/, docs/ 子目录
4. 验证: 重启 Claude Code 或刷新 Claude.ai
5. 测试: 确认 skill 出现在技能列表中
```

#### 3.2.2 Skill 加载流程（Claude Code 系统层面）

```
1. 扫描 ~/.claude/skills/ 和 <project>/.claude/skills/
2. 读取每个 skill 目录下的 SKILL.md 前 200 字符（Level 1）
3. 解析 YAML frontmatter 提取 name 和 description
4. 加载到系统 prompt 中用于自主匹配
5. 当 skill 被触发时，加载完整 SKILL.md（Level 2）
6. 当引用外部文件时，按需加载（Level 3+）
```

### 3.3 协议与规范

#### 3.3.1 YAML Frontmatter 解析协议

- **分隔符**: `---` 开头和结尾
- **字段类型**: 仅支持字符串
- **特殊字符**: 必须使用引号包裹
- **多行支持**: 支持，但需保持缩进

#### 3.3.2 文件引用协议

**支持的引用方式**:
1. Markdown 链接: `[Text](path/to/file.md)`
2. 相对路径: `` `resources/templates/template.js` ``
3. 内联代码块: 直接展示文件内容

### 3.4 命令与操作

本 skill 为纯文档型 skill，**不包含可执行脚本或命令**。所有操作均为人工阅读后手动执行。

---

## 4. 关键代码路径与文件引用

### 4.1 文件清单

| 文件路径 | 类型 | 大小 | 作用 |
|----------|------|------|------|
| `.claude/skills/skill-builder/SKILL.md` | 文档 | ~22KB | 主规范文档 |
| `.claude/skills/skill-builder/.claude-flow/metrics/agent-metrics.json` | 数据 | 2B | Agent 指标（空） |
| `.claude/skills/skill-builder/.claude-flow/metrics/performance.json` | 数据 | ~1.5KB | 性能监控数据 |
| `.claude/skills/skill-builder/.claude-flow/metrics/task-metrics.json` | 数据 | ~150B | 任务执行记录 |

### 4.2 关键内容引用

#### 4.2.1 SKILL.md 结构

```markdown
---
name: "Skill Builder"
description: "Create new Claude Code Skills with proper YAML frontmatter..."
---

# Skill Builder

## What This Skill Does
[概述]

## Prerequisites
[前置条件]

## Quick Start
[快速开始]

## Complete Specification
[完整规范]
  ### YAML Frontmatter (REQUIRED)
  ### Directory Structure
  ### Progressive Disclosure Architecture
  ### SKILL.md Content Structure
  ### Content Best Practices
  ### Adding Scripts and Resources
  ### File References and Navigation
  ### Validation Checklist

## Skill Builder Templates
[三个级别的模板]

## Examples from the Wild
[实际示例]

## Learn More
[扩展资源]
```

### 4.3 外部引用

- **官方文档**: https://docs.claude.com/en/docs/agents-and-tools/agent-skills
- **GitHub Skills 仓库**: https://github.com/anthropics/skills
- **Claude Code 文档**: https://docs.claude.com/en/docs/claude-code

---

## 5. 依赖与外部交互

### 5.1 依赖分析

#### 5.1.1 运行时依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| Claude Code 2.0+ | 系统 | 运行环境要求 |
| Markdown 解析器 | 系统 | Claude Code 内置 |
| YAML 解析器 | 系统 | Claude Code 内置 |

#### 5.1.2 无外部代码依赖

本 skill **不依赖**以下类型的外部资源：
- 无 Python/Rust/Node.js 依赖
- 无第三方库导入
- 无系统命令调用
- 无网络 API 调用

### 5.2 被依赖关系

#### 5.2.1 项目内引用

通过全局搜索，未发现项目内其他代码文件直接引用 `skill-builder`：

```bash
# 搜索结果
$ grep -r "skill-builder\|skill_builder\|SKILL_BUILDER" --include="*.{ts,js,py,sh,rs,toml,json,yaml,yml}" .
# 无代码级引用（仅在研究文档 checklist/todo 中提及）
```

#### 5.2.2 隐式依赖

- **Claude Code 系统**: 自动扫描并加载 skill 元数据
- **开发者**: 人工阅读并遵循规范创建新 skill

### 5.3 与其他 Skill 的关系

| Skill | 关系 | 说明 |
|-------|------|------|
| `skill-creator` | 可能相关 | 用户 home 目录存在 skill-creator，功能可能重叠 |
| 其他所有 skills | 被规范 | skill-builder 定义了所有 skills 应遵循的规范 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 文档与实现不同步风险

**风险**: SKILL.md 中定义的规范可能与 Claude Code 实际实现不一致

**证据**: 
- 文档声明 "Only `name` and `description` are used by Claude"
- 但无法验证实际系统是否严格遵循此限制

**缓解**: 
- 定期对照官方文档更新
- 实际测试验证规范有效性

#### 6.1.2 目录结构限制风险

**风险**: "NO nested subdirectories" 限制可能导致 skill 组织困难

**影响**: 
- 大型项目可能需要创建大量顶层 skill 目录
- 命名冲突风险增加

#### 6.1.3 Metrics 数据空置

**观察**: 
- `agent-metrics.json` 为空对象 `{}`
- `performance.json` 中大部分计数器为 0

**可能原因**:
- Claude Flow 系统未实际向此 skill 目录写入数据
- 或该 skill 未被作为 Agent 执行过

### 6.2 边界条件

#### 6.2.1 规范边界

| 边界项 | 限制值 | 超出后果 |
|--------|--------|----------|
| name 长度 | 64 字符 | 可能被截断或报错 |
| description 长度 | 1024 字符 | 可能被截断 |
| 嵌套目录 | 不支持 | Skill 无法被识别 |
| 额外 YAML 字段 | 被忽略 | 无功能影响 |

#### 6.2.2 性能边界

- **Level 1 加载**: 100 skills ≈ 6KB 上下文（可忽略）
- **Level 2 加载**: 单个 skill ~1-10KB（可接受）
- **Level 3 加载**: 取决于引用文件大小

### 6.3 改进建议

#### 6.3.1 短期改进

1. **添加验证脚本**
   ```bash
   # 建议添加 scripts/validate-skill.sh
   # 功能：验证 YAML frontmatter 格式、检查必填字段
   ```

2. **补充 agent-metrics.json 数据**
   - 调查为何 metrics 数据为空
   - 确保 Claude Flow 正确追踪此 skill 的使用情况

3. **添加示例 Skill 目录**
   ```
   examples/
   ├── basic-skill/
   ├── intermediate-skill/
   └── advanced-skill/
   ```

#### 6.3.2 中期改进

1. **自动化测试套件**
   - 创建测试用例验证 skill 规范
   - 集成到 CI/CD 流程

2. **版本控制规范**
   - 当前文档声明 "Version: 1.0.0"
   - 建议添加变更日志和版本迁移指南

3. **国际化支持**
   - 当前仅英文文档
   - 考虑添加多语言模板

#### 6.3.3 长期改进

1. **Schema 定义**
   ```json
   // 建议添加 skill.schema.json
   {
     "$schema": "http://json-schema.org/draft-07/schema#",
     "type": "object",
     "properties": {
       "name": {"type": "string", "maxLength": 64},
       "description": {"type": "string", "maxLength": 1024}
     },
     "required": ["name", "description"]
   }
   ```

2. **Skill 生成器 CLI 工具**
   - 交互式命令行工具
   - 根据用户输入自动生成符合规范的 skill 结构

3. **Skill 市场集成**
   - 与 GitHub Skills Repository 更紧密集成
   - 提供一键发布/更新功能

### 6.4 监控建议

鉴于当前 metrics 数据为空，建议：

1. **启用 Claude Flow 监控**
   - 确认 `.claude-flow/metrics/` 目录被正确写入
   - 定期检查性能指标

2. **添加使用统计**
   - 追踪 skill 被读取的频率
   - 收集常见错误模式

---

## 7. 附录

### 7.1 研究范围说明

本次研究严格遵循 "代码、脚本、配置、测试及必要实现上下文" 的范围：

- ✅ 已分析: SKILL.md 内容结构、metrics JSON 数据、目录组织
- ❌ 未分析: README.md、docs/ 目录中的文档（按用户要求排除）

### 7.2 文件哈希（用于完整性验证）

```bash
# 生成命令示例
$ find .claude/skills/skill-builder -type f -exec sha256sum {} \;
```

### 7.3 相关研究文档

- 项目研究蓝图: `Docs/researches/blueprint_checklist.md`
- 研究待办事项: `Docs/researches/todos_20260404.md`

---

*文档结束*
