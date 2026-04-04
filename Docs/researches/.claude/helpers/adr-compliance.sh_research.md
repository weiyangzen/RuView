# ADR Compliance Checker Worker 深度研究

## 场景与职责

`adr-compliance.sh` 是 Claude Flow V3 架构决策记录(ADR)合规性检查工作器，负责自动验证项目代码库是否符合预定义的架构决策。该脚本作为 V3 架构治理体系的关键组件，确保开发团队遵循统一的架构规范，包括 Domain-Driven Design 结构、MCP-first API 设计、统一内存服务等核心决策。

**核心职责：**
- 定期检查代码库对 10 项核心 ADR 的遵循情况
- 生成合规性评分报告，量化架构健康度
- 提供详细的 ADR 级别合规状态，便于针对性改进
- 支持节流机制(15分钟间隔)，避免过度检查

## 功能点目的

### 1. ADR-001: agentic-flow 作为核心基础
**目的：** 确保项目正确集成 agentic-flow@alpha 作为底层框架
**检查点：**
- package.json 中是否声明 agentic-flow 依赖 (50分)
- v3/src 目录中 agentic-flow 的导入引用数量 (>5次得50分)

### 2. ADR-002: 领域驱动设计结构
**目的：** 验证 DDD 分层架构的正确实施
**检查点：**
- 领域目录存在性 (30分)
- 限界上下文数量 (>0个得35分)
- 防腐层/适配器/端口模式引用 (>0个得35分)

### 3. ADR-003: 单一协调引擎
**目的：** 避免多协调器冲突，确保统一的 SwarmCoordinator
**检查点：**
- SwarmCoordinator/UnifiedCoordinator 类存在 (50分)
- 协调器类数量控制 (≤3个得50分)

### 4. ADR-005: MCP-first API 设计
**目的：** 确保 MCP 服务器实现的完整性
**检查点：**
- v3/@claude-flow/mcp 目录存在 (40分)
- MCP 工具注册数量 (>5个得30分)
- JSON Schema 定义存在 (30分)

### 5. ADR-008: Vitest 替代 Jest
**目的：** 统一测试框架，避免混合使用
**检查点：**
- package.json 中 vitest 声明 (50分)
- 无 Jest 残留引用 (50分)

### 6. 其他 ADR 简化检查
ADR-004(插件架构)、ADR-006(统一内存)、ADR-007(事件溯源)、ADR-009(混合内存后端)采用固定评分，ADR-010(移除 Deno 支持)直接满分。

## 具体技术实现

### 关键流程

```bash
# 执行流程
1. 解析命令行参数 (run/check/force/status/details)
2. should_run() 检查节流状态 (15分钟间隔)
3. 遍历 ADRS 关联数组，调用对应 check_adr_XXX 函数
4. 汇总分数，计算平均合规率
5. 生成 JSON 报告写入 $ADR_FILE
6. 更新最后运行时间戳
```

### 数据结构

```bash
# ADR 定义关联数组
declare -A ADRS=(
  ["ADR-001"]="agentic-flow as core foundation"
  ["ADR-002"]="Domain-Driven Design structure"
  ...
)

# 输出 JSON 结构
{
  "timestamp": "ISO8601",
  "overallCompliance": 85,
  "compliantCount": 8,
  "totalADRs": 10,
  "adrs": {
    "ADR-001": {"score": 100, "title": "..."},
    ...
  }
}
```

### 核心命令

| 命令 | 用途 |
|------|------|
| `grep -q "agentic-flow" package.json` | 检查依赖声明 |
| `grep -r "from.*agentic-flow" v3 src` | 统计导入引用 |
| `find v3 src -type d -name "domain"` | 查找领域目录 |
| `jq -r '.overallCompliance'` | 解析合规报告 |

## 关键代码路径与文件引用

### 内部路径
- **脚本位置：** `.claude/helpers/adr-compliance.sh`
- **输出目录：** `.claude-flow/metrics/`
- **输出文件：** `adr-compliance.json`
- **节流文件：** `.adr-last-run`

### 检查目标路径
- `package.json` - 依赖检查
- `v3/` - V3 模块目录
- `src/` - 源代码目录(向后兼容)

### 调用关系
```
daemon-manager.sh (start-metrics)
  └── metrics-db.mjs daemon
       └── 间接触发 adr-compliance.sh check

手动调用:
  adr-compliance.sh [run|check|force|status|details]
```

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| `bash` | 脚本执行环境 | 是 |
| `grep` | 文本模式匹配 | 是 |
| `find` | 目录遍历 | 是 |
| `jq` | JSON 解析输出 | 否(仅 status/details) |
| `date` | 时间戳生成 | 是 |

### 被依赖方
- `daemon-manager.sh` - 通过 metrics 守护进程间接调用
- `v3-quick-status.sh` - 可能读取 adr-compliance.json
- 其他监控脚本 - 读取合规状态

## 风险、边界与改进建议

### 已知风险

1. **硬编码路径风险**
   - 检查路径 `v3/` 和 `src/` 是硬编码的
   - 如果项目结构变更，检查会失效
   - **缓解：** 增加配置化路径支持

2. **grep 模式脆弱性**
   - `grep -r "class.*Coordinator"` 可能误匹配注释或字符串
   - 正则表达式不够精确
   - **缓解：** 使用 AST 解析替代文本匹配

3. **评分主观性**
   - ADR-004/006/007/009 采用固定评分(50-75分)
   - 无法反映真实实现质量
   - **缓解：** 实现具体检查逻辑

4. **节流文件竞争**
   - `.adr-last-run` 无锁机制
   - 并发执行可能产生竞态条件
   - **缓解：** 使用 flock 或原子写入

### 边界条件

| 场景 | 行为 |
|------|------|
| 首次运行(无 .adr-last-run) | 立即执行检查 |
| 15分钟内重复调用 | 跳过，输出 "Skipping (throttled)" |
| 目标目录不存在 | grep/find 返回空，对应 ADR 得0分 |
| jq 未安装 | status/details 命令输出原始文本 |
| 权限不足 | 因 `set -e` 而失败退出 |

### 改进建议

1. **配置化 ADR 列表**
   ```bash
   # 建议从外部配置文件加载
   ADR_CONFIG="${ADR_CONFIG:-.claude-flow/adrs.yaml}"
   ```

2. **增量检查优化**
   - 基于 git diff 只检查变更文件
   - 大幅缩短检查时间

3. **AST 基础检查**
   - 集成 TypeScript 编译器 API
   - 精确检测类定义、导入语句

4. **历史趋势追踪**
   - 追加模式写入合规历史
   - 生成趋势图表

5. **CI/CD 集成**
   - 返回非零退出码表示不合规
   - 支持 GitHub Actions 等流水线

### 性能特征

- **执行时间：** ~100-500ms (取决于代码库大小)
- **磁盘 I/O：** 读取大量源文件进行 grep
- **内存占用：** 低(<10MB)
- **节流：** 15分钟冷却期
