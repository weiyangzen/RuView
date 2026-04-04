# DDD Progress Tracker Worker 深度研究

## 场景与职责

`ddd-tracker.sh` 是 Claude Flow V3 的领域驱动设计(DDD)进度追踪工作器，负责自动评估项目中 DDD 架构的实施进度。该脚本通过检查目录结构、代码模式和测试覆盖率，量化 DDD 实践的完成度，为架构演进提供数据支持。

**核心职责：**
- 追踪 5 个目标领域的实现进度(agent-lifecycle, task-execution, memory-management, coordination, shared-kernel)
- 评估每个领域的 DDD 分层结构完整性
- 统计 DDD 制品数量(实体、值对象、聚合、仓库、服务、领域事件)
- 生成进度报告并更新到 v3-progress.json
- 支持节流机制(10分钟间隔)，避免过度检查

## 功能点目的

### 1. 领域进度检查 (check_domain)
**目的：** 评估单个领域的 DDD 实施完整度
**评分标准(总分100)：**
| 检查项 | 分值 | 条件 |
|--------|------|------|
| 领域目录存在 | 20 | 目录存在 |
| 领域层(domain) | 15 | `domain/` 或 `src/domain/` 存在 |
| 应用层(application) | 15 | `application/` 或 `src/application/` 存在 |
| 基础设施层(infrastructure) | 15 | `infrastructure/` 或 `src/infrastructure/` 存在 |
| API/接口层 | 10 | `api/` 或 `src/api/` 存在 |
| 测试覆盖 | 15 | 存在 `*.test.ts` 或 `*.spec.ts` |
| 导出定义 | 10 | `index.ts` 或 `src/index.ts` 存在 |

### 2. DDD 制品统计 (count_entities)
**目的：** 量化项目中 DDD 核心概念的使用情况
**统计类型：**
- 实体(Entity): `class.*Entity\|interface.*Entity`
- 值对象(ValueObject): `class.*VO\|ValueObject`
- 聚合(Aggregate): `class.*Aggregate\|AggregateRoot`
- 仓库(Repository): `interface.*Repository\|Repository`
- 服务(Service): `class.*Service\|Service`
- 领域事件(DomainEvent): `class.*Event\|DomainEvent`

### 3. 进度追踪 (track_ddd)
**目的：** 汇总所有领域数据，生成综合报告
**输出指标：**
- 总体进度百分比
- 各领域独立分数
- 已完成领域数量(≥50分视为完成)
- 各类 DDD 制品数量

## 具体技术实现

### 关键流程

```bash
# 主追踪流程
track_ddd()
  ├─ 遍历 DOMAINS 数组
  │   └─ check_domain(domain) → 返回 0-100 分数
  ├─ count_entities() 统计各类制品
  │   └─ find + grep + wc -l
  ├─ 计算总体进度
  │   └─ total_score * 100 / (domains * 100)
  ├─ 生成 JSON 报告
  │   └─ 写入 $DDD_FILE
  └─ 更新 v3-progress.json
     └─ jq 更新 ddd.progress 和 domains.completed
```

### 目标领域定义

```bash
DOMAINS=(
  "agent-lifecycle"
  "task-execution"
  "memory-management"
  "coordination"
  "shared-kernel"
)
```

### 目录检查路径

```bash
# 主路径
$PROJECT_ROOT/v3/@claude-flow/$domain

# 备用路径(向后兼容)
$PROJECT_ROOT/src/domains/$domain

# 分层路径检查
$path/domain 或 $path/src/domain        # 领域层
$path/application 或 $path/src/application  # 应用层
$path/infrastructure 或 $path/src/infrastructure  # 基础设施层
$path/api 或 $path/src/api              # API层
```

### 核心命令

```bash
# 统计制品
find "$PROJECT_ROOT/v3" "$PROJECT_ROOT/src" -name "*.ts" 2>/dev/null | \
  xargs grep -l "class.*Entity\|interface.*Entity" 2>/dev/null | \
  grep -v node_modules | grep -v ".test." | wc -l

# 查找测试文件
find "$path" -name "*.test.ts" -o -name "*.spec.ts" 2>/dev/null | wc -l

# 更新 JSON
jq --argjson progress "$progress" --argjson completed "$completed_domains" \
  '.ddd.progress = $progress | .domains.completed = $completed' \
  "$V3_PROGRESS"
```

## 关键代码路径与文件引用

### 内部路径
- **脚本位置：** `.claude/helpers/ddd-tracker.sh`
- **输出文件：** `.claude-flow/metrics/ddd-progress.json`
- **更新目标：** `.claude-flow/metrics/v3-progress.json`
- **节流文件：** `.claude-flow/metrics/.ddd-last-run`

### 检查目标路径
- `v3/@claude-flow/` - V3 模块目录
- `src/domains/` - 向后兼容目录
- `v3/@claude-flow/*/src/` - 分层结构

### 调用关系
```
daemon-manager.sh (start-metrics)
  └── metrics-db.mjs daemon
       └── 间接触发 ddd-tracker.sh check

Manual Usage:
  ddd-tracker.sh [run|check|force|status]
```

### 集成点
- `metrics-db.mjs` - 可能读取 ddd-progress.json
- `v3-quick-status.sh` - 显示 DDD 进度
- `update-v3-progress.sh` - 更新进度数据

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| `bash` | 脚本执行环境 | 是 |
| `find` | 文件查找 | 是 |
| `grep` | 模式匹配 | 是 |
| `wc` | 计数统计 | 是 |
| `jq` | JSON 更新 | 是(用于更新 v3-progress) |
| `date` | 时间戳 | 是 |

### 被依赖方
- Metrics 守护进程定期调用
- 进度显示脚本读取输出

## 风险、边界与改进建议

### 已知风险

1. **硬编码领域列表**
   - 领域列表写死在脚本中
   - 项目结构变更需要修改脚本
   - **缓解：** 从配置文件读取领域列表

2. **简单的文本匹配**
   - 使用 grep 模式匹配类定义
   - 可能误匹配注释或字符串
   - **缓解：** 使用 TypeScript AST 解析

3. **路径硬编码**
   - `v3/` 和 `src/` 路径固定
   - 不适用于其他项目结构
   - **缓解：** 配置化路径支持

4. **评分主观性**
   - 各检查项权重固定
   - 可能不符合所有项目需求
   - **缓解：** 可配置评分规则

### 边界条件

| 场景 | 行为 |
|------|------|
| 首次运行 | 立即执行检查 |
| 10分钟内重复调用 | 跳过，输出 "Skipping (throttled)" |
| 领域目录不存在 | 该领域得 0 分 |
| 无 TypeScript 文件 | 制品统计为 0 |
| jq 未安装 | 无法更新 v3-progress.json |
| v3-progress.json 不存在 | jq 更新失败(静默) |

### 改进建议

1. **配置化领域定义**
   ```bash
   # 从外部配置加载
   DDD_CONFIG="${DDD_CONFIG:-.claude-flow/ddd-config.yaml}"
   DOMAINS=($(yq e '.domains[]' "$DDD_CONFIG"))
   ```

2. **AST 基础分析**
   ```bash
   # 使用 TypeScript 编译器 API
   node -e "
     const ts = require('typescript');
     const program = ts.createProgram(['src/index.ts'], {});
     // 遍历 AST 检测类装饰器、接口等
   "
   ```

3. **权重配置**
   ```yaml
   # .claude-flow/ddd-config.yaml
   scoring:
     directory_exists: 20
     domain_layer: 15
     application_layer: 15
     infrastructure_layer: 15
     api_layer: 10
     tests: 15
     exports: 10
   ```

4. **趋势追踪**
   ```bash
   # 追加历史记录
   echo "$(date -Iseconds),$progress,$completed" >> .claude-flow/ddd-history.csv
   ```

5. **可视化报告**
   ```bash
   # 生成 HTML 报告
   ddd-tracker.sh report --format html > ddd-report.html
   ```

6. **增量检查**
   ```bash
   # 基于 git diff 只检查变更的领域
   changed_domains=$(git diff --name-only | grep -o 'v3/@claude-flow/[^/]*' | sort -u)
   ```

### 性能特征

- **执行时间：** ~500ms-2s (取决于代码库大小)
- **磁盘 I/O：** 遍历大量目录和文件
- **CPU 使用：** grep 操作消耗较多 CPU
- **内存占用：** 低(<10MB)
- **节流：** 10分钟冷却期

### 使用示例

```bash
# 立即执行检查
./ddd-tracker.sh run

# 检查(带节流)
./ddd-tracker.sh check

# 强制重新检查
./ddd-tracker.sh force

# 查看状态
./ddd-tracker.sh status
# 输出: Progress: 65% | Domains: 3/5 | Entities: 12 | Services: 8
```
