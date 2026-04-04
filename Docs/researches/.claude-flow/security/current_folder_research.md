# .claude-flow/security 目录深度研究报告

> 研究范围：`.claude-flow/security/` 及其上下文依赖  
> 研究执行器：kimi (k2p5)  
> 生成时间：2026-04-04

---

## 1. 场景与职责

### 1.1 目录定位

`.claude-flow/security/` 是 Claude Flow V3 运行时安全子系统的状态持久化目录，位于项目根目录下的 `.claude-flow/` 运行时状态树中：

```
.claude-flow/
├── .gitignore              # 运行时文件排除规则
├── .trend-cache.json       # 智能趋势缓存 (intelligence: 7)
├── CAPABILITIES.md         # 功能清单文档
├── config.yaml             # V3 运行时配置 (swarm/memory/neural/hooks/mcp)
├── daemon-state.json       # 守护进程状态 (7类 workers 执行统计)
├── metrics/                # 各类度量指标
│   ├── codebase-map.json   # 代码库结构映射
│   ├── consolidation.json  # 内存合并统计
│   ├── learning.json       # 学习路由统计
│   ├── security-audit.json # 安全审计结果
│   ├── swarm-activity.json # Swarm 活动状态
│   └── v3-progress.json    # V3 实现进度跟踪
└── security/
    └── audit-status.json   # 【核心文件】安全审计状态
```

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **CVE 跟踪** | 记录项目中 3 个关键 CVE (CVE-1, CVE-2, CVE-3) 的修复状态 |
| **安全扫描状态** | 持久化安全扫描的初始化时间、状态、进度 |
| **审计元数据** | 存储上次扫描时间、修复计数、总 CVE 数 |

### 1.3 与 V3 安全架构的关系

该目录是 V3 Security Overhaul (安全架构重构) 的一部分，对应 Skill: `.claude/skills/v3-security-overhaul/SKILL.md`：

- **CVE-1**: Vulnerable Dependencies (易受攻击的依赖项)
- **CVE-2**: Weak Password Hashing (弱密码哈希 - SHA-256 硬编码 salt)
- **CVE-3**: Hardcoded Credentials (硬编码凭证)

---

## 2. 功能点目的

### 2.1 audit-status.json 数据结构

```json
{
  "initialized": "2026-02-28T16:04:10.843Z",  // 安全审计初始化时间戳
  "status": "PENDING",                         // 当前状态: PENDING/IN_PROGRESS/COMPLETED
  "cvesFixed": 0,                              // 已修复 CVE 数量
  "totalCves": 3,                              // 总 CVE 数量
  "lastScan": null,                            // 上次扫描时间戳
  "_note": "Run: npx @claude-flow/cli@latest security scan"  // 操作提示
}
```

### 2.2 状态流转设计

```
[初始化] → PENDING → security scan → IN_PROGRESS → 修复完成 → COMPLETED
                ↑___________________________________________|
```

### 2.3 与 daemon-state.json 的协作

守护进程配置中定义了 `audit` worker：

```json
{
  "type": "audit",
  "intervalMs": 600000,      // 每 10 分钟执行一次
  "offsetMs": 120000,
  "priority": "critical",    // 关键优先级
  "description": "Security analysis",
  "enabled": true
}
```

**执行统计** (截至 2026-03-09)：
- `runCount`: 45 次运行
- `successCount`: 0 次成功
- `failureCount`: 45 次失败
- 状态：**当前未运行** (`isRunning: false`)

> 注：audit worker 持续失败表明安全扫描功能尚未完全配置或 CLI 工具未正确安装。

---

## 3. 具体技术实现

### 3.1 数据持久化机制

| 属性 | 实现 |
|------|------|
| 存储格式 | JSON |
| 更新方式 | 由 `@claude-flow/cli` 工具写入 |
| 并发控制 | 无显式锁，依赖 Node.js 单进程写入 |
| 版本控制 | Git 跟踪 (已提交到仓库) |

### 3.2 触发扫描的命令协议

```bash
# 由 _note 字段指定的扫描命令
npx @claude-flow/cli@latest security scan
```

该命令会：
1. 读取 `audit-status.json` 获取当前状态
2. 更新 `status` 为 `IN_PROGRESS`
3. 执行 CVE 检测逻辑
4. 更新 `cvesFixed` 和 `lastScan`
5. 完成后设置 `status` 为 `COMPLETED` 或保持 `PENDING` (如有未修复)

### 3.3 与 MCP 服务器的集成

`.mcp.json` 中配置了 Claude Flow MCP 服务器：

```json
{
  "mcpServers": {
    "claude-flow": {
      "command": "npx",
      "args": ["-y", "@claude-flow/cli@latest", "mcp", "start"],
      "env": {
        "CLAUDE_FLOW_MODE": "v3",
        "CLAUDE_FLOW_HOOKS_ENABLED": "true",
        "CLAUDE_FLOW_TOPOLOGY": "hierarchical-mesh",
        "CLAUDE_FLOW_MAX_AGENTS": "15",
        "CLAUDE_FLOW_MEMORY_BACKEND": "hybrid"
      },
      "autoStart": false
    }
  }
}
```

安全扫描可通过 MCP 工具调用触发。

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件

| 文件 | 作用 | 关键字段 |
|------|------|----------|
| `audit-status.json` | CVE 修复状态跟踪 | `cvesFixed`, `totalCves`, `status` |

### 4.2 上游依赖 (调用方)

| 文件 | 关系 | 说明 |
|------|------|------|
| `.mcp.json` | 配置依赖 | 定义 MCP 服务器启动参数 |
| `.claude-flow/config.yaml` | 配置依赖 | `hooks.enabled: true` 启用安全 hooks |
| `.claude-flow/daemon-state.json` | 运行时依赖 | `audit` worker 配置与执行统计 |

### 4.3 下游依赖 (被调用方/相关实现)

| 文件 | 关系 | 说明 |
|------|------|------|
| `.claude/skills/v3-security-overhaul/SKILL.md` | 安全策略定义 | 定义 CVE-1/2/3 的修复方案 |
| `CLAUDE.md` | 项目配置 | 包含安全规则和扫描命令引用 |
| `docs/adr/ADR-032-multistatic-mesh-security-hardening.md` | 安全架构 | 多静态网格安全加固设计 |
| `docs/adr/ADR-007-post-quantum-cryptography-secure-sensing.md` | 后量子加密 | 安全感知加密架构 |

### 4.4 相关安全实现代码

```
# V1 API 安全中间件
v1/src/middleware/auth.py          # JWT 认证中间件
v1/src/api/middleware/auth.py      # API 层认证
v1/src/api/dependencies.py         # 依赖注入安全
v1/src/config/settings.py          # 安全相关配置

# 测试覆盖
v1/tests/integration/test_authentication.py  # 认证集成测试
v1/test_auth_rate_limit.py                   # 速率限制测试

# 固件安全
firmware/esp32-csi-node/main/nvs_config.c    # NVS 凭证处理
firmware/esp32-csi-node/main/csi_collector.c # CSI 收集器
```

---

## 5. 依赖与外部交互

### 5.1 外部工具依赖

| 工具 | 版本 | 用途 |
|------|------|------|
| `@claude-flow/cli` | latest | 安全扫描 CLI |
| `npx` | - | Node 包执行器 |

### 5.2 运行时环境变量

| 变量 | 来源 | 作用 |
|------|------|------|
| `CLAUDE_FLOW_MODE` | `.mcp.json` | 设置为 `v3` 启用 V3 安全模式 |
| `CLAUDE_FLOW_HOOKS_ENABLED` | `.mcp.json` | 启用安全 hooks |
| `CLAUDE_FLOW_TOPOLOGY` | `.mcp.json` | Swarm 拓扑: `hierarchical-mesh` |
| `CLAUDE_FLOW_MAX_AGENTS` | `.mcp.json` | 最大代理数: 15 |
| `CLAUDE_FLOW_MEMORY_BACKEND` | `.mcp.json` | 内存后端: `hybrid` |

### 5.3 与 V3 Security Overhaul 的关联

根据 `.claude/skills/v3-security-overhaul/SKILL.md`：

#### CVE-1: Vulnerable Dependencies
```bash
npm update @anthropic-ai/claude-code@^2.0.31
npm audit --audit-level high
```

#### CVE-2: Weak Password Hashing
- **旧实现**: SHA-256 + 硬编码 salt
- **新实现**: bcrypt 12 rounds

#### CVE-3: Hardcoded Credentials
- **修复**: `crypto.randomBytes(32).toString('hex')` 生成安全随机凭证

### 5.4 与 ADR-032 安全加固的关联

`docs/adr/ADR-032-multistatic-mesh-security-hardening.md` 定义了：

| 安全措施 | 实现位置 | 状态 |
|----------|----------|------|
| Beacon 认证 (HMAC-SHA256) | `crates/wifi-densepose-hardware/src/esp32/tdm.rs` | 设计中 |
| CSI 帧完整性 (SipHash-2-4) | `firmware/esp32-csi-node/main/csi_collector.c` | 设计中 |
| NDP 速率限制 | `firmware/esp32-csi-node/main/csi_collector.c` | 设计中 |
| 相干门超时 | `crates/wifi-densepose-signal/src/ruvsense/coherence_gate.rs` | 设计中 |
| 过渡日志边界 | `crates/wifi-densepose-signal/src/ruvsense/cross_room.rs` | 设计中 |
| NVS 密码清零 | `firmware/esp32-csi-node/main/nvs_config.c` | 设计中 |
| 原子状态访问 | `firmware/esp32-csi-node/main/csi_collector.c` | 设计中 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **CVE 未修复** | 🔴 高 | `cvesFixed: 0`，3 个 CVE 全部待修复 |
| **审计 Worker 持续失败** | 🔴 高 | 45 次运行全部失败，安全扫描功能失效 |
| **lastScan 为空** | 🟡 中 | 从未执行过成功扫描 |
| **状态长期 PENDING** | 🟡 中 | 自 2026-02-28 初始化以来无进展 |

### 6.2 边界条件

| 边界 | 当前值 | 限制 |
|------|--------|------|
| CVE 总数 | 3 | 硬编码于 `audit-status.json` |
| 扫描间隔 | 600000ms (10分钟) | 由 `daemon-state.json` 配置 |
| Worker 超时 | 300000ms (5分钟) | 由 `daemon-state.json` 配置 |

### 6.3 改进建议

#### 6.3.1 立即行动

1. **修复审计 Worker 失败**
   ```bash
   # 检查 CLI 安装
   npx @claude-flow/cli@latest doctor --fix
   
   # 手动触发扫描
   npx @claude-flow/cli@latest security scan
   ```

2. **更新 audit-status.json**
   - 执行首次成功扫描后更新 `lastScan` 和 `cvesFixed`

#### 6.3.2 短期改进

3. **添加监控告警**
   - 当 `failureCount` 连续增长时触发告警
   - 当 `status` 长期为 `PENDING` 时通知

4. **增强错误日志**
   - 当前 `audit-status.json` 无错误详情字段
   - 建议添加 `lastError` 和 `errorHistory`

#### 6.3.3 长期架构

5. **与 ADR-032 集成**
   - 将固件安全审计结果纳入 `audit-status.json`
   - 添加 `firmwareSecurity` 子对象跟踪 ESP32 安全状态

6. **后量子加密准备**
   - 参考 `ADR-007` 规划 ML-DSA-65 集成
   - 添加 `postQuantumReady` 布尔标志

### 6.4 验证清单

```markdown
- [ ] `npx @claude-flow/cli@latest security scan` 执行成功
- [ ] `audit-status.json` 中 `status` 变为 `COMPLETED`
- [ ] `cvesFixed` 从 0 更新为 3
- [ ] `lastScan` 填充当前时间戳
- [ ] `daemon-state.json` 中 `audit.successCount` 增加
```

---

## 7. 附录：相关文件完整清单

### 7.1 .claude-flow 运行时文件

| 文件 | 大小 | 最后修改 |
|------|------|----------|
| `.claude-flow/security/audit-status.json` | 187 B | 2026-04-04 |
| `.claude-flow/config.yaml` | 786 B | 2026-04-04 |
| `.claude-flow/daemon-state.json` | 3.4 KB | 2026-04-04 |
| `.claude-flow/metrics/security-audit.json` | 267 B | 2026-04-04 |

### 7.2 安全相关 Skill

| 文件 | 说明 |
|------|------|
| `.claude/skills/v3-security-overhaul/SKILL.md` | V3 安全重构 Skill |

### 7.3 安全相关 ADR

| 文件 | 状态 | 说明 |
|------|------|------|
| `docs/adr/ADR-032-multistatic-mesh-security-hardening.md` | Accepted | 多静态网格安全加固 |
| `docs/adr/ADR-007-post-quantum-cryptography-secure-sensing.md` | Proposed | 后量子加密 |

---

*文档结束*
