# Browser Agent 深度研究文档

**研究对象**: `.claude/agents/browser/`  
**研究执行器**: kimi (k2p5)  
**研究日期**: 2026-04-04  
**项目**: wifi-densepose / claude-flow v3

---

## 1. 场景与职责

### 1.1 定位与目标

Browser Agent 是 Claude Flow V3 生态系统中专门负责**网页浏览器自动化**的代理配置。它作为 claude-flow 框架与底层浏览器自动化工具（agent-browser）之间的桥梁，为 AI 代理提供标准化的 Web 交互能力。

**核心场景**:
- **Web 数据抓取**: 从网页提取结构化数据用于分析或训练
- **自动化测试**: 执行端到端的 Web 应用测试
- **表单自动化**: 自动填写和提交 Web 表单
- **登录流程**: 处理需要认证的 Web 服务
- **截图与文档生成**: 捕获网页截图或生成 PDF
- **网络监控**: 拦截和分析网络请求

### 1.2 在系统架构中的位置

```
┌─────────────────────────────────────────────────────────────┐
│                    Claude Flow V3                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   Core      │  │   Swarm     │  │   Agent Templates   │ │
│  │   Agents    │  │   Coord     │  │                     │ │
│  │  (coder,    │  │(hierarchical│  │  ┌───────────────┐  │ │
│  │  tester...) │  │   mesh...)  │  │  │ Browser Agent │  │ │
│  └─────────────┘  └─────────────┘  │  │  (browser-    │  │ │
│                                    │  │   agent.yaml) │  │ │
│  ┌─────────────┐  ┌─────────────┐  │  └───────┬───────┘  │ │
│  │   Skills    │  │   Hooks     │  │          │          │ │
│  │  (browser/  │  │ (pre/post)  │  │          ▼          │ │
│  │   SKILL.md) │  │             │  │  ┌───────────────┐  │ │
│  └─────────────┘  └─────────────┘  │  │ agent-browser │  │ │
│                                    │  │   (CLI tool)  │  │ │
└────────────────────────────────────┴──┴───────────────┴──┴─┘
                                           │
                                           ▼
                                    ┌──────────────┐
                                    │  Playwright  │
                                    │  (Browser    │
                                    │  Engine)     │
                                    └──────────────┘
```

### 1.3 职责边界

| 职责 | 说明 |
|------|------|
| **配置管理** | 定义浏览器代理的能力、工具和默认参数 |
| **路由决策** | 通过关键词匹配将浏览器相关任务路由至此代理 |
| **工具封装** | 将底层 agent-browser 命令映射为 MCP 工具 |
| **工作流模板** | 提供常见浏览器自动化场景的标准流程 |
| **内存集成** | 存储和检索浏览器会话模式 |

---

## 2. 功能点目的

### 2.1 核心能力 (Capabilities)

```yaml
capabilities:
  - web-navigation      # 页面导航（打开、后退、前进、刷新）
  - form-interaction    # 表单交互（填写、选择、提交）
  - screenshot-capture  # 截图捕获
  - data-extraction     # 数据提取
  - network-interception # 网络拦截
  - session-management  # 会话管理
  - multi-tab-coordination # 多标签协调
```

### 2.2 工具分类与用途

| 类别 | 工具 | 用途 |
|------|------|------|
| **导航** | `browser/open`, `browser/back`, `browser/forward`, `browser/reload`, `browser/close` | 页面生命周期管理 |
| **快照** | `browser/snapshot`, `browser/screenshot`, `browser/pdf` | 页面状态捕获 |
| **交互** | `browser/click`, `browser/fill`, `browser/type`, `browser/press`, `browser/hover`, `browser/select`, `browser/check`, `browser/uncheck`, `browser/scroll`, `browser/upload` | 用户操作模拟 |
| **信息** | `browser/get-text`, `browser/get-html`, `browser/get-value`, `browser/get-attr`, `browser/get-title`, `browser/get-url`, `browser/get-count` | 数据提取 |
| **状态** | `browser/is-visible`, `browser/is-enabled`, `browser/is-checked` | 元素状态检查 |
| **等待** | `browser/wait` | 同步与超时控制 |
| **执行** | `browser/eval` | JavaScript 执行 |
| **存储** | `browser/cookies-get`, `browser/cookies-set`, `browser/cookies-clear`, `browser/localstorage-get`, `browser/localstorage-set` | 浏览器存储操作 |
| **网络** | `browser/network-route`, `browser/network-unroute`, `browser/network-requests` | 网络层控制 |
| **标签** | `browser/tab-list`, `browser/tab-new`, `browser/tab-switch`, `browser/tab-close`, `browser/session-list` | 多标签管理 |
| **设置** | `browser/set-viewport`, `browser/set-device`, `browser/set-geolocation`, `browser/set-offline`, `browser/set-media` | 环境模拟 |
| **调试** | `browser/trace-start`, `browser/trace-stop`, `browser/console`, `browser/errors`, `browser/highlight`, `browser/state-save`, `browser/state-load` | 调试与诊断 |
| **查找** | `browser/find-role`, `browser/find-text`, `browser/find-label`, `browser/find-testid` | 语义定位 |

### 2.3 AI 优化快照 (AI-Optimized Snapshots)

**核心创新**: 使用元素引用（`@e1`, `@e2`）替代完整 DOM，减少 93% 的上下文占用。

**工作流程**:
1. 执行 `browser/snapshot -i` 获取可交互元素快照
2. 快照输出包含带 ref 标记的元素列表：`button "Submit" [ref=e2]`
3. 使用 ref 进行交互：`browser/click @e2`
4. 页面变化后重新快照获取新引用

**优势**:
- 大幅减少 LLM 上下文窗口占用
- 避免脆弱的 CSS 选择器
- 更可靠的元素定位

### 2.4 工作流模板

#### 登录流程 (login)
```yaml
steps:
  - open: "{url}/login"
  - snapshot: { interactive: true }
  - fill: { target: "@e1", value: "{username}" }
  - fill: { target: "@e2", value: "{password}" }
  - click: "@e3"
  - wait: { url: "**/dashboard" }
  - state-save: "auth-state.json"
```

#### 列表抓取 (scrape_list)
```yaml
steps:
  - open: "{url}"
  - snapshot: { interactive: true, compact: true }
  - eval: "Array.from(document.querySelectorAll('{selector}')).map(el => el.textContent)"
```

#### 表单提交 (form_submit)
```yaml
steps:
  - open: "{url}"
  - snapshot: { interactive: true }
  - fill_fields: "{fields}"
  - click: "{submit_button}"
  - wait: { text: "{success_text}" }
```

---

## 3. 具体技术实现

### 3.1 配置文件结构

```yaml
# browser-agent.yaml
name: browser-agent                          # 代理标识符
description: Web automation specialist...    # 功能描述
version: 1.0.0                               # 版本

routing:                                     # 路由配置
  complexity: medium                         # 任务复杂度
  model: sonnet                              # 推荐模型（视觉推理）
  priority: normal                           # 优先级
  keywords:                                  # 触发关键词
    - browser
    - web
    - scrape
    - screenshot
    - navigate
    - login
    - form
    - click
    - automate

capabilities: [...]                          # 能力列表
tools: {...}                                 # 工具分类
memory:                                      # 内存配置
  namespace: browser-sessions
  persist: true
  patterns:
    - login-flows
    - form-submissions
    - scraping-patterns
    - navigation-sequences

swarm:                                       # 集群集成
  roles: [navigator, scraper, validator, tester, monitor]
  topology: hierarchical
  max_sessions: 5

hooks:                                       # 钩子集成
  pre_task: [route, memory_search]
  post_task: [memory_store, post_edit]

defaults:                                    # 默认参数
  timeout: 30000
  headless: true
  viewport: { width: 1280, height: 720 }

workflows: {...}                             # 工作流模板
```

### 3.2 关键流程

#### 3.2.1 任务路由流程

```
用户输入 → 关键词匹配 → 复杂度评估 → 模型选择 → Agent 分配
              ↓
        browser-agent.yaml
        keywords: [browser, web, scrape...]
              ↓
        routing.complexity: medium
        routing.model: sonnet
```

#### 3.2.2 浏览器交互流程

```
┌─────────────────┐
│  browser/open   │──→ 启动浏览器/导航到 URL
└────────┬────────┘
         ▼
┌─────────────────┐
│ browser/snapshot│──→ 获取 AI 优化的页面快照
│    -i (interactive) │   包含 @e1, @e2 等元素引用
└────────┬────────┘
         ▼
┌─────────────────┐
│  browser/click  │──→ 使用 @ref 点击元素
│  browser/fill   │──→ 使用 @ref 填写输入
└────────┬────────┘
         ▼
┌─────────────────┐
│ browser/wait    │──→ 等待条件满足
└────────┬────────┘
         ▼
┌─────────────────┐
│ browser/close   │──→ 关闭浏览器/清理资源
└─────────────────┘
```

#### 3.2.3 内存集成流程

```
Pre-Task Hook:
  1. route ──────────────→ 获取最优路由
  2. memory_search ──────→ 检查相似模式（HNSW 加速）

Post-Task Hook:
  1. memory_store ───────→ 保存成功模式
  2. post_edit ──────────→ 训练结果反馈
```

### 3.3 数据结构

#### 3.3.1 快照输出格式

```
- button "Submit" [ref=e2]
- input "Email" [ref=e3]
- input "Password" [ref=e4]
- link "Forgot password" [ref=e5]
```

#### 3.3.2 会话状态

```json
{
  "sessionId": "browser-session-xxx",
  "url": "https://example.com",
  "viewport": { "width": 1280, "height": 720 },
  "cookies": [...],
  "localStorage": {...},
  "elementRefs": {
    "e1": { "selector": "...", "type": "button" },
    "e2": { "selector": "...", "type": "input" }
  }
}
```

### 3.4 协议与接口

#### 3.4.1 MCP 工具协议

所有浏览器操作通过 MCP (Model Context Protocol) 暴露：

```typescript
// MCP 工具调用格式
{
  "tool": "browser/snapshot",
  "params": {
    "interactive": true,
    "compact": false
  }
}
```

#### 3.4.2 底层命令映射

| MCP 工具 | agent-browser CLI |
|----------|-------------------|
| `browser/open <url>` | `agent-browser open <url>` |
| `browser/snapshot -i` | `agent-browser snapshot -i` |
| `browser/click @e2` | `agent-browser click @e2` |
| `browser/fill @e3 "text"` | `agent-browser fill @e3 "text"` |

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 作用 |
|----------|------|
| `.claude/agents/browser/browser-agent.yaml` | Browser Agent 主配置（182 行） |
| `.claude/skills/browser/SKILL.md` | 浏览器自动化技能文档（204 行） |
| `.claude/settings.json` | Claude Flow 全局配置（272 行） |

### 4.2 依赖文件

| 文件路径 | 作用 |
|----------|------|
| `.claude/helpers/hook-handler.cjs` | 钩子处理器（232 行） |
| `.claude/helpers/router.js` | 任务路由器（66 行） |
| `.claude/helpers/memory.js` | 内存管理（83 行） |
| `.claude/helpers/session.js` | 会话管理（135 行） |
| `.claude/helpers/intelligence.cjs` | 智能层（928 行） |

### 4.3 相关 Agent 配置

| 文件路径 | 关联性 |
|----------|--------|
| `.claude/agents/core/researcher.md` | 可能调用 browser 进行 Web 研究 |
| `.claude/agents/swarm/hierarchical-coordinator.md` | 协调 browser agent 执行任务 |
| `.claude/agents/templates/orchestrator-task.md` | 任务编排可能涉及浏览器任务 |

### 4.4 代码引用关系

```
browser-agent.yaml
    ├── 引用 → .claude/skills/browser/SKILL.md (技能定义)
    ├── 引用 → .claude/settings.json (全局配置)
    │       └── hooks → .claude/helpers/hook-handler.cjs
    │           ├── router.js (路由决策)
    │           ├── memory.js (内存操作)
    │           ├── session.js (会话管理)
    │           └── intelligence.cjs (智能层)
    └── 被引用 ← .claude/agents/swarm/* (集群协调)
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 类型 | 用途 |
|------|------|------|
| `agent-browser` | CLI 工具 | 底层浏览器自动化 |
| `playwright` | 浏览器引擎 | agent-browser 的底层实现 |
| `@claude-flow/cli` | MCP 服务 | claude-flow 协议实现 |

### 5.2 内部依赖

| 组件 | 依赖关系 |
|------|----------|
| Hook System | browser-agent 依赖 hooks 进行 pre/post 处理 |
| Memory System | 存储/检索浏览器会话模式 |
| Router | 任务路由到 browser-agent |
| Swarm Coordination | 多 browser agent 协调 |

### 5.3 交互协议

#### 5.3.1 与 Skills 系统的交互

```
Skill: browser (SKILL.md)
    └── 定义了 agent-browser 的使用方法
        └── browser-agent.yaml 引用这些能力
            └── 通过 MCP 工具暴露给 Claude Code
```

#### 5.3.2 与 Swarm 的交互

```yaml
swarm:
  roles:
    - navigator      # 处理认证和导航
    - scraper        # 使用快照提取数据
    - validator      # 验证提取的数据
    - tester         # 运行自动化测试
    - monitor        # 监控错误和网络问题
  topology: hierarchical
  max_sessions: 5
```

#### 5.3.3 与 Memory 的交互

```yaml
memory:
  namespace: browser-sessions
  persist: true
  patterns:
    - login-flows        # 存储成功的登录模式
    - form-submissions   # 表单提交模式
    - scraping-patterns  # 数据抓取模式
    - navigation-sequences # 导航序列
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 描述 | 严重程度 |
|------|------|----------|
| **状态同步** | 页面变化后元素引用 (@e1) 可能失效 | 中 |
| **超时处理** | 默认 30s 超时可能不足以处理慢加载页面 | 低 |
| **并发限制** | max_sessions: 5 可能限制大规模并行 | 低 |
| **依赖外部 CLI** | 依赖 agent-browser 可用性 | 中 |
| **Cookie 安全** | 存储的认证状态需要安全管理 | 高 |

### 6.2 边界条件

| 边界 | 说明 |
|------|------|
| **无头模式** | 默认 headless: true，某些站点可能检测并阻止 |
| **视口限制** | 默认 1280x720，可能需要调整以测试响应式布局 |
| **JavaScript 依赖** | 重度依赖 JS 的站点可能需要额外等待 |
| **文件上传** | 受限于本地文件系统访问权限 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **动态超时配置**
   ```yaml
   defaults:
     timeout: 30000
     dynamic_timeout: true  # 根据页面加载时间调整
   ```

2. **元素引用自动刷新**
   - 在页面变化后自动重新获取快照
   - 维护元素引用的生命周期

3. **错误重试机制**
   ```yaml
   retry:
     max_attempts: 3
     backoff: exponential
     retry_on: [timeout, stale_element]
   ```

#### 6.3.2 中期改进

1. **智能等待策略**
   - 基于网络空闲状态等待
   - 基于特定元素出现等待
   - 基于 JavaScript 条件等待

2. **多浏览器支持**
   ```yaml
   browser_engines:
     - chromium  # 当前默认
     - firefox
     - webkit
   ```

3. **性能监控集成**
   ```yaml
   metrics:
     - page_load_time
     - element_interaction_time
     - memory_usage
   ```

#### 6.3.3 长期改进

1. **视觉回归测试**
   - 集成截图对比
   - 像素级差异检测

2. **AI 驱动的元素定位**
   - 基于视觉的 UI 元素识别
   - 自然语言描述定位（"点击蓝色的提交按钮"）

3. **分布式浏览器集群**
   - 跨多机器的浏览器实例管理
   - 地理位置分布的测试节点

### 6.4 测试建议

| 测试类型 | 覆盖点 |
|----------|--------|
| **单元测试** | 配置文件解析、工具映射 |
| **集成测试** | 与 agent-browser 的集成 |
| **E2E 测试** | 完整工作流（登录→抓取→退出） |
| **性能测试** | 大页面快照性能、并发会话 |
| **安全测试** | Cookie 处理、本地存储隔离 |

---

## 7. 附录

### 7.1 相关 ADR

- ADR-001: Deep Integration Architecture
- ADR-006: Unified Memory Service
- ADR-050: Intelligence Layer (PageRank-based memory)

### 7.2 相关文档

| 文档 | 路径 |
|------|------|
| Browser Skill | `.claude/skills/browser/SKILL.md` |
| Swarm Orchestration | `.claude/skills/swarm-orchestration/SKILL.md` |
| Skill Builder | `.claude/skills/skill-builder/SKILL.md` |

### 7.3 命令速查

```bash
# 初始化浏览器会话
npx @claude-flow/cli browser init

# 打开页面
npx @claude-flow/cli browser open https://example.com

# 获取快照
npx @claude-flow/cli browser snapshot --interactive

# 执行工作流
npx @claude-flow/cli browser workflow login --url https://example.com
```

---

**文档结束**

*本研究文档基于对 `.claude/agents/browser/` 目录及其上下文的深度分析生成。*
