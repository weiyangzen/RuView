# Browser Agent 配置深度研究文档

> **研究对象**: `.claude/agents/browser/browser-agent.yaml`  
> **研究范围**: 代码、脚本、配置、测试及必要实现上下文  
> **执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 一、场景与职责

### 1.1 核心定位

`browser-agent.yaml` 是 **Claude Flow V3** 生态系统中专门用于**网页浏览器自动化**的 Agent 配置文件。它定义了一个 AI 驱动的浏览器自动化专家，通过集成 `agent-browser` 工具链实现网页导航、数据提取、表单交互等功能。

### 1.2 典型应用场景

| 场景 | 描述 | 工作流示例 |
|------|------|-----------|
| **登录流程自动化** | 自动填充用户名密码、点击登录按钮、等待跳转 | `login` workflow (lines 157-166) |
| **数据抓取** | 从列表页提取结构化数据 | `scrape_list` workflow (lines 168-173) |
| **表单提交** | 自动填充表单字段并提交 | `form_submit` workflow (lines 175-182) |
| **网页截图** | 捕获页面状态用于验证或文档 | `browser/screenshot` tool (line 52) |
| **多标签协调** | 同时管理多个浏览器会话 | `tabs` 工具组 (lines 91-95) |
| **网络拦截** | 监控和修改网络请求 | `network` 工具组 (lines 87-90) |

### 1.3 在系统中的角色

```
┌─────────────────────────────────────────────────────────────┐
│                    Claude Flow V3 架构                        │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │  Core Agents │    │ Specialized  │    │  Swarm Coord │  │
│  │  - coder     │    │  - browser   │◄───┤  - mesh      │  │
│  │  - tester    │    │  - github    │    │  - hierarchy │  │
│  │  - reviewer  │    │  - sparc     │    │  - adaptive  │  │
│  └──────────────┘    └──────────────┘    └──────────────┘  │
│                                                              │
│  Browser Agent 职责边界:                                      │
│  • 仅处理网页自动化任务 (HTTP/WebSocket)                       │
│  • 不处理本地文件系统操作                                      │
│  • 不处理编译构建任务                                          │
│  • 通过 MCP 协议与主系统通信                                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 二、功能点目的

### 2.1 功能模块拆解

#### 2.1.1 路由配置 (lines 17-30)

```yaml
routing:
  complexity: medium      # 任务复杂度评估
  model: sonnet           # 指定使用 Claude Sonnet 模型
  priority: normal        # 任务优先级
  keywords:               # 触发该 Agent 的关键词
    - browser
    - web
    - scrape
    - screenshot
    - navigate
    - login
    - form
    - click
    - automate
```

**设计意图**:
- **complexity: medium**: 浏览器任务通常涉及多步骤操作和 DOM 解析，复杂度中等
- **model: sonnet**: Sonnet 模型在视觉推理和 DOM 解释方面表现优异
- **关键词匹配**: 当用户输入包含这些关键词时，Router 会将任务分配给 browser-agent

#### 2.1.2 能力声明 (lines 33-41)

```yaml
capabilities:
  - web-navigation
  - form-interaction
  - screenshot-capture
  - data-extraction
  - network-interception
  - session-management
  - multi-tab-coordination
```

**能力映射到工具**:

| 能力 | 对应工具组 | 具体工具 |
|------|-----------|---------|
| web-navigation | `navigation` | `browser/open`, `browser/back`, `browser/forward` |
| form-interaction | `interaction` | `browser/fill`, `browser/type`, `browser/click` |
| screenshot-capture | `snapshot` | `browser/screenshot`, `browser/pdf` |
| data-extraction | `info` + `find` | `browser/get-text`, `browser/find-role` |
| network-interception | `network` | `browser/network-route`, `browser/network-requests` |
| session-management | `tabs` + `storage` | `browser/session-list`, `browser/cookies-get` |
| multi-tab-coordination | `tabs` | `browser/tab-new`, `browser/tab-switch` |

#### 2.1.3 工具分组设计 (lines 43-115)

工具按功能域划分为 12 个类别，共 54 个 MCP 工具：

```
navigation  (5)  ──►  open, back, forward, reload, close
snapshot    (3)  ──►  snapshot, screenshot, pdf
interaction (9)  ──►  click, fill, type, press, hover, select, check, uncheck, scroll, upload
info        (7)  ──►  get-text, get-html, get-value, get-attr, get-title, get-url, get-count
state       (3)  ──►  is-visible, is-enabled, is-checked
wait        (1)  ──►  wait
eval        (1)  ──►  eval (执行 JavaScript)
storage     (5)  ──►  cookies-get/set/clear, localstorage-get/set
network     (3)  ──►  network-route, network-unroute, network-requests
tabs        (5)  ──►  tab-list, tab-new, tab-switch, tab-close, session-list
settings    (6)  ──►  set-viewport, set-device, set-geolocation, set-offline, set-media
debug       (7)  ──►  trace-start/stop, console, errors, highlight, state-save/load
find        (4)  ──►  find-role, find-text, find-label, find-testid
```

#### 2.1.4 记忆配置 (lines 118-126)

```yaml
memory:
  namespace: browser-sessions    # 隔离的命名空间
  persist: true                  # 跨会话持久化
  patterns:                      # 自动学习的模式类型
    - login-flows
    - form-submissions
    - scraping-patterns
    - navigation-sequences
```

**记忆系统实现**:
- 基于 `.claude/helpers/intelligence.cjs` 的 PageRank 算法
- 存储路径: `.claude-flow/data/auto-memory-store.json`
- 学习模式通过 `hooks.post_task.memory_store` 触发

#### 2.1.5 Swarm 集成 (lines 128-136)

```yaml
swarm:
  roles:
    - navigator      # 处理认证和导航
    - scraper        # 使用快照提取数据
    - validator      # 验证提取的数据
    - tester         # 运行自动化测试
    - monitor        # 监控错误和网络问题
  topology: hierarchical  # 协调器管理浏览器 Agent
  max_sessions: 5
```

**角色分工**:

```
┌─────────────────────────────────────────┐
│         Hierarchical Topology           │
│                                         │
│    ┌─────────────┐                      │
│    │ Coordinator │ ◄── 任务分配中心      │
│    │   (Queen)   │                      │
│    └──────┬──────┘                      │
│           │                             │
│    ┌──────┼──────┬────────┬────────┐   │
│    ▼      ▼      ▼        ▼        ▼   │
│ ┌────┐ ┌────┐ ┌────┐  ┌────┐  ┌────┐  │
│ │Nav │ │Scr │ │Val │  │Tst │  │Mon │  │
│ │igator│aper│ │idator│ │er  │  │itor│  │
│ └────┘ └────┘ └────┘  └────┘  └────┘  │
│                                         │
└─────────────────────────────────────────┘
```

#### 2.1.6 Hooks 集成 (lines 139-145)

```yaml
hooks:
  pre_task:
    - route         # 获取最优路由
    - memory_search # 检查相似模式
  post_task:
    - memory_store  # 保存成功模式
    - post_edit     # 基于结果训练
```

**Hook 执行流程**:

```
用户请求
    │
    ▼
┌─────────────┐
│  pre_task   │
│  - route    │ ──► 调用 router.js routeTask()
│  - memory_search│ ──► 调用 intelligence.cjs getContext()
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  执行任务    │ ──► 调用 browser/* MCP 工具
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  post_task  │
│  - memory_store │ ──► 保存到 auto-memory-store.json
│  - post_edit    │ ──► 调用 intelligence.cjs recordEdit()
└─────────────┘
```

#### 2.1.7 默认配置 (lines 148-153)

```yaml
defaults:
  timeout: 30000        # 30秒超时
  headless: true        # 无头模式运行
  viewport:
    width: 1280
    height: 720         # 标准 720p 视口
```

---

## 三、具体技术实现

### 3.1 关键流程

#### 3.1.1 AI 优化快照流程 (AI-Optimized Snapshot)

```
传统方式                    Browser Agent 方式
───────────                 ──────────────────
获取完整 DOM                 获取可访问性树
(10,000+ 节点)              (仅交互元素)
     │                            │
     ▼                            ▼
发送完整 HTML              发送带引用的快照
(500KB-5MB)                (30-50KB)
     │                            │
     ▼                            ▼
AI 解析选择器              AI 直接使用 @e1, @e2
(CSS/XPath 易变)           (引用稳定)
```

**技术实现**:
- 使用 `browser/snapshot` 工具获取可访问性树 (Accessibility Tree)
- 工具参数:
  - `-i` / `interactive: true`: 仅交互元素 (按钮、链接、输入框)
  - `-c` / `compact: true`: 移除空元素
  - `-d N` / `depth: N`: 限制深度层级

#### 3.1.2 元素引用系统 (Element Refs)

```yaml
# 快照输出示例 (概念性)
[ref=e1] button "Submit" 
[ref=e2] input "Email" type=email
[ref=e3] input "Password" type=password

# 工作流使用方式
steps:
  - fill: { target: "@e1", value: "user@example.com" }  # 使用 @ 前缀引用
  - fill: { target: "@e2", value: "password123" }
  - click: "@e3"
```

**引用稳定性机制**:
- 引用基于元素在可访问性树中的位置生成
- 页面结构变化时，引用可能失效，需要重新获取快照
- 工作流中建议在关键操作后重新执行 `snapshot`

#### 3.1.3 多会话协调流程

```yaml
# 配置中的多会话示例
workflows:
  multi_session_auth:
    steps:
      # Session 1: Navigator
      - browser/session: nav
      - open: "{url}"
      - state-save: "auth.json"
      
      # Session 2: Scraper (复用认证状态)
      - browser/session: scrape
      - state-load: "auth.json"
      - open: "{url}/data"
```

**会话隔离机制**:
- 每个会话拥有独立的 Cookie、LocalStorage、会话存储
- 会话状态可通过 `state-save` / `state-load` 持久化
- 最大会话数限制: `max_sessions: 5`

### 3.2 数据结构

#### 3.2.1 Agent 配置 Schema

```typescript
interface BrowserAgentConfig {
  name: string;                    // "browser-agent"
  description: string;             // 功能描述
  version: string;                 // "1.0.0"
  
  routing: {
    complexity: 'low' | 'medium' | 'high';
    model: string;                 // 推荐模型
    priority: 'low' | 'normal' | 'high';
    keywords: string[];            // 路由关键词
  };
  
  capabilities: string[];          // 能力标签
  
  tools: {
    [category: string]: string[];  // 按类别分组的 MCP 工具
  };
  
  memory: {
    namespace: string;
    persist: boolean;
    patterns: string[];
  };
  
  swarm: {
    roles: string[];
    topology: 'mesh' | 'hierarchical' | 'adaptive';
    max_sessions: number;
  };
  
  hooks: {
    pre_task: string[];
    post_task: string[];
  };
  
  defaults: {
    timeout: number;
    headless: boolean;
    viewport: { width: number; height: number };
  };
  
  workflows: {
    [name: string]: {
      description: string;
      steps: WorkflowStep[];
    };
  };
}
```

#### 3.2.2 工作流步骤 Schema

```typescript
type WorkflowStep = 
  | { open: string }                                    // 导航到 URL
  | { snapshot: { interactive?: boolean; compact?: boolean } }
  | { fill: { target: string; value: string } }
  | { click: string }
  | { wait: { url?: string; text?: string; ms?: number } }
  | { eval: string }                                    // 执行 JS
  | { 'state-save': string }
  | { 'state-load': string };
```

### 3.3 协议与通信

#### 3.3.1 MCP (Model Context Protocol) 集成

Browser Agent 通过 MCP 协议与 Claude Code 通信：

```json
// .mcp.json 配置片段
{
  "mcpServers": {
    "claude-flow": {
      "command": "npx",
      "args": ["-y", "@claude-flow/cli@latest", "mcp", "start"],
      "env": {
        "CLAUDE_FLOW_MODE": "v3",
        "CLAUDE_FLOW_HOOKS_ENABLED": "true"
      }
    }
  }
}
```

**MCP 工具调用格式**:
```
mcp__claude-flow__:<tool_name>

例如:
- mcp__claude-flow__:browser/open
- mcp__claude-flow__:browser/snapshot
- mcp__claude-flow__:browser/click
```

#### 3.3.2 Hooks 协议

```javascript
// .claude/settings.json 中的 Hooks 配置
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "node \"$CLAUDE_PROJECT_DIR/.claude/helpers/hook-handler.cjs\" route",
            "timeout": 10000
          }
        ]
      }
    ]
  }
}
```

**Hook 执行语义**:
- Exit 0 + stdout → 上下文添加到 Claude 视图
- Exit 2 + stderr → 阻止操作并显示解释
- JSON `additionalContext` → Swarm 协调消息

### 3.4 命令与工具映射

| YAML 工具名 | MCP 工具名 | 对应 Skill 命令 | 功能 |
|------------|-----------|----------------|------|
| `browser/open` | `browser/open` | `agent-browser open <url>` | 导航到 URL |
| `browser/snapshot` | `browser/snapshot` | `agent-browser snapshot [-i]` | 获取页面快照 |
| `browser/click` | `browser/click` | `agent-browser click <sel>` | 点击元素 |
| `browser/fill` | `browser/fill` | `agent-browser fill <sel> <text>` | 填充输入框 |
| `browser/screenshot` | `browser/screenshot` | `agent-browser screenshot [path]` | 截图 |
| `browser/eval` | `browser/eval` | `agent-browser eval <js>` | 执行 JS |

---

## 四、关键代码路径与文件引用

### 4.1 核心文件依赖图

```
browser-agent.yaml
       │
       ├──► .claude/skills/browser/SKILL.md          (技能文档)
       │
       ├──► .claude/settings.json                     (Hooks 配置)
       │         └──► hook-handler.cjs                (Hook 分发器)
       │                   ├──► router.js             (任务路由)
       │                   ├──► session.js            (会话管理)
       │                   ├──► memory.js             (内存存储)
       │                   └──► intelligence.cjs      (智能层/PageRank)
       │
       ├──► .mcp.json                                 (MCP 服务器配置)
       │         └──► @claude-flow/cli                (NPM 包)
       │
       └──► .claude/helpers/swarm-hooks.sh            (Swarm 协调)
                 ├──► swarm-monitor.sh                (监控)
                 └──► learning-hooks.sh               (学习)
```

### 4.2 关键代码路径详解

#### 4.2.1 路由决策路径

```
用户输入
    │
    ▼
.claude/settings.json
  UserPromptSubmit Hook
    │
    ▼
.claude/helpers/hook-handler.cjs:56-105
  handlers.route()
    │
    ├──► intelligence.cjs:411-466
    │      getContext(prompt) ──► 匹配历史模式
    │
    └──► router.js:32-53
           routeTask(task) ──► 关键词匹配
             │
             ├──► 匹配 browser/web/scrape 等关键词
             │      └──► 返回 { agent: 'browser-agent', confidence: 0.8 }
             │
             └──► 无匹配
                    └──► 默认返回 { agent: 'coder', confidence: 0.5 }
```

#### 4.2.2 记忆学习路径

```
任务完成
    │
    ▼
.claude/helpers/hook-handler.cjs:200-208
  handlers.post_task()
    │
    ├──► intelligence.cjs:487-493
    │      feedback(success) ──► 调整匹配模式置信度
    │
    └──► intelligence.cjs:472-481
           recordEdit(file) ──► 追加到 pending-insights.jsonl

会话结束
    │
    ▼
.claude/helpers/hook-handler.cjs:170-185
  handlers.session_end()
    │
    └──► intelligence.cjs:527-665
           consolidate() ──► 处理 pending insights
             │
             ├──► 计算 PageRank (lines 109-157)
             ├──► 构建边关系 (lines 161-213)
             ├──► 保存到 graph-state.json
             └──► 保存到 ranked-context.json
```

#### 4.2.3 Swarm 协调路径

```
.claude/agents/browser/browser-agent.yaml:128-136
  swarm 配置
    │
    ▼
.claude/helpers/swarm-hooks.sh
    │
    ├──► 角色注册 (lines 67-86)
    │      AGENT_ID="agent_$(date +%s)_$(head -c 4 /dev/urandom | xxd -p)"
    │
    ├──► 消息传递 (lines 92-165)
    │      send_message() / get_messages()
    │
    ├──► 共识机制 (lines 276-418)
    │      initiate_consensus() / vote_consensus()
    │
    └──► 任务交接 (lines 424-574)
           initiate_handoff() / accept_handoff()
```

### 4.3 数据文件位置

| 文件 | 路径 | 用途 |
|------|------|------|
| Agent 配置 | `.claude/agents/browser/browser-agent.yaml` | 本文件 |
| Skill 文档 | `.claude/skills/browser/SKILL.md` | 使用指南 |
| 记忆存储 | `.claude-flow/data/auto-memory-store.json` | 持久化记忆 |
| 图状态 | `.claude-flow/data/graph-state.json` | PageRank 图 |
| 排序上下文 | `.claude-flow/data/ranked-context.json` | 预计算排名 |
| 待处理洞察 | `.claude-flow/data/pending-insights.jsonl` | 追加日志 |
| 会话状态 | `.claude-flow/sessions/current.json` | 当前会话 |
| Swarm 消息 | `.claude-flow/swarm/messages/` | 消息队列 |
| Swarm 模式 | `.claude-flow/swarm/patterns/` | 共享模式 |
| Swarm 共识 | `.claude-flow/swarm/consensus/` | 共识状态 |

---

## 五、依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 NPM 包依赖

```
@claude-flow/cli@latest
  ├── 提供 MCP 服务器实现
  ├── 提供 browser/* 工具集
  └── 提供 agent-browser CLI

agent-browser (隐含依赖)
  ├── 基于 Playwright 的浏览器自动化
  ├── 提供可访问性树提取
  └── 提供元素引用系统
```

#### 5.1.2 系统依赖

```
Node.js 18+          (运行 helpers/*.js)
Bash 4.0+            (运行 helpers/*.sh)
jq                   (JSON 处理，可选但推荐)
bc                   (计算，用于共识)
Playwright browsers  (Chromium, Firefox, WebKit)
```

### 5.2 内部依赖

#### 5.2.1 核心模块依赖

| 模块 | 被依赖方 | 依赖类型 |
|------|---------|---------|
| `browser-agent.yaml` | `settings.json` | 配置注入 |
| `browser-agent.yaml` | `hook-handler.cjs` | Hook 执行 |
| `browser-agent.yaml` | `swarm-hooks.sh` | Swarm 协调 |
| `intelligence.cjs` | `memory.js` | 数据存储 |
| `router.js` | `intelligence.cjs` | 智能上下文 |

#### 5.2.2 配置继承关系

```
.claude/settings.json (全局配置)
       │
       ├──► env.CLAUDE_FLOW_MODE = "v3"
       ├──► env.CLAUDE_FLOW_HOOKS_ENABLED = "true"
       ├──► swarm.topology = "hierarchical-mesh"
       └──► swarm.maxAgents = 15
                │
                ▼
    .claude/agents/browser/browser-agent.yaml
           │
           ├──► swarm.topology = "hierarchical"  (覆盖)
           └──► swarm.max_sessions = 5           (子集限制)
```

### 5.3 交互接口

#### 5.3.1 输入接口

```yaml
# 来自 Router 的输入
{
  "task": "scrape data from example.com",
  "context": {
    "previousSnapshots": [...],  // 历史快照
    "sessionState": {...}        // 会话状态
  }
}
```

#### 5.3.2 输出接口

```yaml
# 执行结果输出
{
  "success": true,
  "data": {
    "snapshot": {...},           // 页面快照
    "extractedData": [...],      // 提取的数据
    "screenshots": [...]         // 截图路径
  },
  "metrics": {
    "duration": 15000,
    "steps": 5
  }
}
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 元素引用稳定性风险

**风险描述**: 页面动态变化导致元素引用 (@e1, @e2) 失效

**触发条件**:
- AJAX 加载后 DOM 结构变化
- 单页应用 (SPA) 路由切换
- 动态内容加载 (无限滚动)

**缓解措施**:
```yaml
# 当前工作流中的最佳实践
steps:
  - open: "{url}"
  - snapshot: { interactive: true }   # 获取最新引用
  - click: "@e1"
  - wait: { ms: 1000 }                 # 等待动态加载
  - snapshot: { interactive: true }   # 重新获取引用！
  - fill: { target: "@e2", value: "..." }
```

#### 6.1.2 会话隔离风险

**风险描述**: 多会话并发时 Cookie/Storage 冲突

**代码位置**: `browser-agent.yaml:136` (`max_sessions: 5`)

**建议**: 添加会话命名空间隔离验证

#### 6.1.3 超时配置风险

**风险描述**: `timeout: 30000` 对于慢速网络或复杂页面可能不足

**建议**: 根据任务类型动态调整超时
```yaml
defaults:
  timeout: 30000
  # 建议添加分级配置
  timeouts:
    navigation: 30000
    snapshot: 10000
    form_submit: 60000
    file_upload: 120000
```

### 6.2 边界条件

#### 6.2.1 功能边界

| 边界 | 限制 | 说明 |
|------|------|------|
| 最大会话数 | 5 | `max_sessions: 5` |
| 视口尺寸 | 1280x720 | 默认值，可覆盖 |
| 超时上限 | 依赖底层 | Playwright 默认 30s |
| 快照深度 | 可配置 | `snapshot -d N` |
| 文件上传大小 | 依赖系统 | 无显式限制 |

#### 6.2.2 兼容性边界

- **浏览器支持**: Chromium (默认), Firefox, WebKit
- **JavaScript 执行**: 沙箱环境，无 Node.js API
- **网络拦截**: 仅支持 HTTP/HTTPS，不支持 WebSocket 拦截

### 6.3 改进建议

#### 6.3.1 高优先级改进

1. **添加自动重试机制**
   ```yaml
   # 建议添加
   resilience:
     max_retries: 3
     retry_delay: 1000
     retry_on:
       - timeout
       - stale_element_reference
   ```

2. **增强元素定位策略**
   ```yaml
   # 建议添加备用选择器
   steps:
     - click: 
         primary: "@e1"
         fallback: "button#submit"
         timeout: 5000
   ```

3. **添加健康检查端点**
   ```yaml
   # 建议添加
   health_check:
     enabled: true
     interval: 30000
     checks:
       - browser_responsive
       - session_valid
   ```

#### 6.3.2 中优先级改进

4. **支持自定义等待条件**
   ```yaml
   wait_conditions:
     - element_visible
     - element_clickable
     - network_idle
     - custom_js: "return window.loaded === true"
   ```

5. **添加执行追踪**
   ```yaml
   tracing:
     enabled: true
     screenshots: true
     snapshots: true
     har: true  # HTTP Archive
   ```

6. **支持并行执行**
   ```yaml
   parallel:
     max_workers: 3
     strategy: "session_per_worker"
   ```

#### 6.3.3 低优先级改进

7. **添加视觉回归测试支持**
   ```yaml
   visual_testing:
     baseline_path: "./baselines"
     threshold: 0.1  # 10% 差异容忍
   ```

8. **支持浏览器扩展**
   ```yaml
   extensions:
     - path: "./extensions/adblocker"
       enabled: true
   ```

### 6.4 测试建议

```yaml
# 建议的测试配置
test_suites:
  unit:
    - tool_invocation_test
    - snapshot_parsing_test
  integration:
    - login_flow_test
    - form_submission_test
    - multi_session_test
  e2e:
    - real_website_test
    - error_recovery_test
```

---

## 七、附录

### 7.1 相关 ADR (Architecture Decision Records)

| ADR | 标题 | 相关性 |
|-----|------|--------|
| ADR-050 | Intelligence Layer | 记忆系统实现 |
| ADR-006 | Unified Memory Service | 记忆命名空间 |
| ADR-009 | Hybrid Memory Backend | 混合存储后端 |

### 7.2 变更历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 1.0.0 | - | 初始版本 |

### 7.3 参考链接

- **Skill 文档**: `.claude/skills/browser/SKILL.md`
- **Swarm 编排**: `.claude/skills/swarm-orchestration/SKILL.md`
- **Hooks 自动化**: `.claude/skills/hooks-automation/SKILL.md`

---

*文档结束*
