# Swarm Health Oracle 深度研究文档

## 文件信息
- **路径**: `scripts/swarm_health.py`
- **大小**: 22,552 bytes
- **类型**: Python 3 可执行脚本
- **关联 ADR**: ADR-062 (QEMU ESP32-S3 Swarm Configurator)

---

## 1. 场景与职责

### 1.1 应用场景

Swarm Health Oracle 是 QEMU ESP32-S3 集群测试框架的核心验证组件，用于**多节点协同行为的自动化验证**。它解决以下场景：

1. **CI/CD 集成测试**: 在持续集成中自动验证固件修改不会破坏集群功能
2. **回归测试**: 验证新功能不会引入集群级别的回归
3. **拓扑验证**: 验证不同网络拓扑 (star/mesh/line/ring) 下的集群行为
4. **故障注入测试**: 验证集群在故障条件下的恢复能力
5. **性能基准**: 验证帧率、启动时间等性能指标

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 日志加载 | 从 `build/swarm_logs/` 加载各节点的 UART 日志 |
| 断言执行 | 运行预定义的集群级健康断言 |
| 交叉验证 | 验证节点间的交互行为 (TDM、帧接收等) |
| 报告生成 | 生成结构化的健康报告 |
| 退出码管理 | 根据验证结果返回适当的退出码 |

---

## 2. 功能点目的

### 2.1 功能模块分解

```
┌─────────────────────────────────────────────────────────────────┐
│                   Swarm Health Oracle                            │
├─────────────────────────────────────────────────────────────────┤
│  CLI Parser → Config Loader → Log Loader                         │
│                      ↓                                           │
│         ┌─────────────────────────────┐                         │
│         │   Assertion Registry        │                         │
│         │  ┌─────────────────────┐    │                         │
│         │  │ all_nodes_boot      │    │                         │
│         │  │ no_crashes          │    │                         │
│         │  │ tdm_no_collision    │    │                         │
│         │  │ all_nodes_produce_  │    │                         │
│         │  │   frames            │    │                         │
│         │  │ coordinator_receives│    │                         │
│         │  │   _from_all         │    │                         │
│         │  │ fall_detected       │    │                         │
│         │  │ frame_rate_above    │    │                         │
│         │  │ max_boot_time       │    │                         │
│         │  │ no_heap_errors      │    │                         │
│         │  └─────────────────────┘    │                         │
│         └─────────────────────────────┘                         │
│                      ↓                                           │
│              Report Printer → Exit Code                          │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 各功能点目的详解

#### 2.2.1 日志加载 (`load_logs`)

**目的**: 从日志目录加载所有节点的 UART 输出

**实现**:
```python
# scripts/swarm_health.py:74-86
def load_logs(log_dir: Path, node_count: int) -> List[NodeLog]:
    logs: List[NodeLog] = []
    for i in range(node_count):
        # 尝试两种命名约定: qemu_node{i}.log 和 node_{i}.log
        path = log_dir / f"qemu_node{i}.log"
        if not path.exists():
            path = log_dir / f"node_{i}.log"
        if path.exists():
            text = path.read_text(encoding="utf-8", errors="replace")
        else:
            text = ""
        logs.append(NodeLog(node_id=i, lines=text.splitlines(), text=text))
    return logs
```

**节点数自动检测**:
```python
def _node_count_from_dir(log_dir: Path) -> int:
    count = 0
    while (log_dir / f"qemu_node{count}.log").exists() or \
          (log_dir / f"node_{count}.log").exists():
        count += 1
    return count
```

#### 2.2.2 断言注册表 (`ASSERTION_REGISTRY`)

**目的**: 提供可扩展的断言机制

**当前断言列表**:

| 断言名称 | 严重级别 | 说明 |
|----------|----------|------|
| `all_nodes_boot` | FAIL (2) | 所有节点在超时内完成启动 |
| `no_crashes` | FAIL (2) | 无崩溃、panic、异常 |
| `tdm_no_collision` | FAIL (2) | TDM 时隙无冲突 |
| `all_nodes_produce_frames` | WARN (1) | 所有传感器节点产生 CSI 帧 |
| `coordinator_receives_from_all` | WARN (1) | 协调器接收到所有传感器的数据 |
| `frame_rate_above` | WARN (1) | 帧率超过阈值 |
| `max_boot_time` | WARN (1) | 启动时间不超过阈值 |
| `no_heap_errors` | FAIL (2) | 无内存错误 |

**严重级别**:
- 0 (PASS): 通过
- 1 (WARN): 警告，不阻塞
- 2 (FAIL): 失败，阻塞

#### 2.2.3 启动验证 (`assert_all_nodes_boot`)

**目的**: 验证所有节点成功启动

**检测模式**:
```python
_BOOT_PATTERNS = [
    r"app_main\(\)",
    r"main_task:",
    r"main:",
    r"ESP32-S3 CSI Node",
]
```

**实现逻辑**:
```python
def assert_all_nodes_boot(logs: List[NodeLog], timeout_s: float = 10.0) -> AssertionResult:
    missing: List[int] = []
    for nl in logs:
        found = any(re.search(p, nl.text) for p in _BOOT_PATTERNS)
        if not found:
            missing.append(nl.node_id)
    # 返回断言结果
```

#### 2.2.4 崩溃检测 (`assert_no_crashes`)

**目的**: 检测 ESP32 崩溃和异常

**检测模式**:
```python
_CRASH_PATTERNS = [
    r"Guru Meditation",      # ESP32 错误处理程序
    r"assert failed",         # 断言失败
    r"abort\(\)",             # 异常终止
    r"panic",                 # 内核 panic
    r"LoadProhibited",        # 内存访问错误
    r"StoreProhibited",
    r"InstrFetchProhibited",
    r"IllegalInstruction",
    r"Unhandled debug exception",
    r"Fatal exception",
]
```

#### 2.2.5 TDM 冲突检测 (`assert_tdm_no_collision`)

**目的**: 验证时分多址 (TDM) 时隙分配无冲突

**算法**:
```python
def assert_tdm_no_collision(logs: List[NodeLog]) -> AssertionResult:
    slot_map: Dict[int, List[int]] = {}  # slot -> [node_ids]
    tdm_pat = re.compile(r"tdm[_ ]?slot[=: ]+(\d+)", re.IGNORECASE)
    
    for nl in logs:
        for line in nl.lines:
            m = tdm_pat.search(line)
            if m:
                slot = int(m.group(1))
                slot_map.setdefault(slot, [])
                if nl.node_id not in slot_map[slot]:
                    slot_map[slot].append(nl.node_id)
                break  # 每节点只取第一个匹配
    
    collisions = {s: nids for s, nids in slot_map.items() if len(nids) > 1}
    # 返回结果
```

#### 2.2.6 帧生产验证 (`assert_all_nodes_produce_frames`)

**目的**: 验证传感器节点产生 CSI 帧

**检测模式**:
```python
_FRAME_PATTERNS = [
    r"frame",
    r"CSI",
    r"mock_csi",
    r"iq_data",
    r"subcarrier",
    r"csi_collector",
    r"enqueue",
]
```

**角色感知**:
```python
def assert_all_nodes_produce_frames(logs: List[NodeLog], sensor_ids: Optional[List[int]] = None):
    # 如果提供了 sensor_ids，只检查传感器节点（跳过协调器）
    if sensor_ids is not None and nl.node_id not in sensor_ids:
        continue
```

#### 2.2.7 协调器接收验证 (`assert_coordinator_receives_from_all`)

**目的**: 验证协调器接收到所有传感器节点的数据

**算法**:
```python
def assert_coordinator_receives_from_all(
    logs: List[NodeLog],
    coordinator_id: int = 0,
    sensor_ids: Optional[List[int]] = None,
) -> AssertionResult:
    # 1. 找到协调器日志
    coord_log = next(nl for nl in logs if nl.node_id == coordinator_id)
    
    # 2. 解析接收到的 node_id
    recv_pat = re.compile(r"(from|node_id|src)[=: ]+(\d+)", re.IGNORECASE)
    received_ids: set = set()
    for line in coord_log.lines:
        m = recv_pat.search(line)
        if m:
            received_ids.add(int(m.group(2)))
    
    # 3. 检查是否所有传感器都被接收
    missing = [sid for sid in sensor_ids if sid not in received_ids]
```

#### 2.2.8 跌倒检测验证 (`assert_fall_detected`)

**目的**: 验证特定节点报告了跌倒事件

**检测模式**:
```python
_FALL_PATTERNS = [
    r"fall[=: ]+1",
    r"fall detected",
    r"fall_event",
]
```

#### 2.2.9 帧率验证 (`assert_frame_rate_above`)

**目的**: 验证节点达到最低帧率要求

**实现**:
```python
def assert_frame_rate_above(logs: List[NodeLog], min_fps: float = 10.0) -> AssertionResult:
    fps_pat = re.compile(r"(?:fps|frame.?rate)[=: ]+([0-9.]+)", re.IGNORECASE)
    count_pat = re.compile(r"(?:frame[_ ]?count|frames)[=: ]+(\d+)", re.IGNORECASE)
    
    for nl in logs:
        # 首先尝试解析显式的 FPS 值
        for line in nl.lines:
            m = fps_pat.search(line)
            if m:
                best_fps = max(best_fps or 0.0, float(m.group(1)))
        
        # 回退: 从帧计数估算
        if best_fps is None:
            counts = []
            for line in nl.lines:
                m = count_pat.search(line)
                if m:
                    counts.append(int(m.group(1)))
            if len(counts) >= 2:
                best_fps = float(counts[-1] - counts[0]) / max(len(counts) - 1, 1)
```

#### 2.2.10 内存错误检测 (`assert_no_heap_errors`)

**目的**: 检测内存分配失败和堆损坏

**检测模式**:
```python
_HEAP_PATTERNS = [
    r"HEAP_ERROR",
    r"out of memory",
    r"heap_caps_alloc.*failed",
    r"malloc.*fail",
    r"heap corruption",
    r"CORRUPT HEAP",
    r"multi_heap",
    r"heap_lock",
]
```

### 2.3 断言解析器 (`_parse_assertion_spec`)

**目的**: 支持灵活的断言配置格式

**支持的格式**:
```yaml
# 字符串形式
assertions:
  - all_nodes_boot
  - no_crashes

# 参数化形式
assertions:
  - frame_rate_above: 15
  - max_boot_time_s: 10

# 特定节点跌倒检测
assertions:
  - fall_detected_by_node_2
```

**解析逻辑**:
```python
def _parse_assertion_spec(spec: Any) -> tuple:
    if isinstance(spec, str):
        # 检查 fall_detected_by_node_N 模式
        m = re.match(r"fall_detected_by_node_(\d+)", spec)
        if m:
            return ("fall_detected", {"node_id": int(m.group(1))})
        return (spec, {})
    
    if isinstance(spec, dict):
        for key, val in spec.items():
            # 处理参数化断言
            if key == "frame_rate_above":
                return ("frame_rate_above", {"min_fps": float(val)})
            if key == "max_boot_time_s":
                return ("max_boot_time", {"max_seconds": float(val)})
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 主流程

```python
# scripts/swarm_health.py:568-667
def main():
    # 1. 解析命令行参数
    parser = argparse.ArgumentParser(...)
    args = parser.parse_args()
    
    # 2. 加载 YAML 配置 (如果提供)
    if args.config:
        config = yaml.safe_load(path.read_text())
        swarm_name = config.get("swarm", {}).get("name", "")
        yaml_assertions = config.get("assertions", [])
    
    # 3. 确定节点数量
    if args.node_count is not None:
        node_count = args.node_count
    elif config and "nodes" in config:
        node_count = len(config["nodes"])
    else:
        node_count = _node_count_from_dir(log_dir)
    
    # 4. 加载日志
    logs = load_logs(log_dir, node_count)
    
    # 5. 确定要运行的断言
    if args.assertions is not None:
        assertion_specs = args.assertions
    elif yaml_assertions:
        assertion_specs = yaml_assertions
    else:
        assertion_specs = ["all_nodes_boot", "no_crashes", "no_heap_errors"]
    
    # 6. 运行断言
    results = run_assertions(logs, assertion_specs, config)
    
    # 7. 打印报告并退出
    max_sev = print_report(results, swarm_name)
    sys.exit(max_sev)
```

#### 3.1.2 断言执行流程

```python
def run_assertions(logs, assertion_specs, config):
    results: List[AssertionResult] = []
    
    # 从配置中提取协调器和传感器 ID
    coordinator_id = 0
    sensor_ids = None
    if config and "nodes" in config:
        for node_def in config["nodes"]:
            if node_def.get("role") == "coordinator":
                coordinator_id = node_def.get("node_id", 0)
        sensor_ids = [n["node_id"] for n in config["nodes"] if n.get("role") == "sensor"]
    
    for spec in assertion_specs:
        name, kwargs = _parse_assertion_spec(spec)
        
        if name == "fall_detected":
            results.append(assert_fall_detected(logs, **kwargs))
        elif name == "coordinator_receives_from_all":
            results.append(assert_coordinator_receives_from_all(
                logs, coordinator_id=coordinator_id, sensor_ids=sensor_ids
            ))
        elif name == "all_nodes_produce_frames":
            results.append(assert_all_nodes_produce_frames(
                logs, sensor_ids=sensor_ids, **kwargs
            ))
        elif name in ASSERTION_REGISTRY:
            fn = ASSERTION_REGISTRY[name]
            results.append(fn(logs, **kwargs))
        else:
            results.append(AssertionResult(
                name=name, passed=False,
                message=f"Unknown assertion: {name}",
                severity=1,
            ))
    
    return results
```

### 3.2 数据结构

#### 3.2.1 断言结果

```python
@dataclass
class AssertionResult:
    name: str       # 断言名称
    passed: bool    # 是否通过
    message: str    # 详细消息
    severity: int   # 0=pass, 1=warn, 2=fail
```

#### 3.2.2 节点日志

```python
@dataclass
class NodeLog:
    node_id: int      # 节点 ID
    lines: List[str]  # 按行分割的日志
    text: str         # 完整日志文本
```

### 3.3 协议与命令

#### 3.3.1 CLI 参数

| 参数 | 说明 |
|------|------|
| `--config` | YAML 配置文件路径 |
| `--log-dir` | 日志目录路径 (必需) |
| `--assertions` | 覆盖 YAML 中的断言列表 |
| `--node-count` | 节点数量 (自动检测如果省略) |

#### 3.3.2 使用示例

```bash
# 使用配置文件
python3 swarm_health.py --config swarm_presets/standard.yaml --log-dir build/swarm_logs/

# 直接指定断言
python3 swarm_health.py --log-dir build/swarm_logs/ --assertions all_nodes_boot no_crashes

# 自动检测节点数
python3 swarm_health.py --log-dir build/swarm_logs/
```

#### 3.3.3 退出码

| 退出码 | 含义 |
|--------|------|
| 0 | 所有断言通过 |
| 1 | 有警告，但无失败 |
| 2 | 有失败 |

---

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用

| 文件 | 引用方式 | 用途 |
|------|----------|------|
| `scripts/swarm_presets/*.yaml` | 配置文件 | 定义集群配置和断言 |
| `build/swarm_logs/qemu_node*.log` | 日志文件 | 节点 UART 输出 |
| `scripts/qemu_swarm.py` | 调用方 | 集群编排器 |

### 4.2 关键代码位置

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| ANSI 颜色辅助 | 27-47 | 终端颜色输出 |
| 数据类型定义 | 53-67 | AssertionResult, NodeLog |
| 日志加载 | 74-95 | `load_logs`, `_node_count_from_dir` |
| 启动验证 | 125-146 | `assert_all_nodes_boot` |
| 崩溃检测 | 148-173 | `assert_no_crashes` |
| TDM 冲突检测 | 175-209 | `assert_tdm_no_collision` |
| 帧生产验证 | 211-245 | `assert_all_nodes_produce_frames` |
| 协调器接收验证 | 247-292 | `assert_coordinator_receives_from_all` |
| 跌倒检测验证 | 294-319 | `assert_fall_detected` |
| 帧率验证 | 321-364 | `assert_frame_rate_above` |
| 启动时间验证 | 366-396 | `assert_max_boot_time` |
| 内存错误检测 | 398-423 | `assert_no_heap_errors` |
| 断言注册表 | 429-439 | `ASSERTION_REGISTRY` |
| 断言解析器 | 442-472 | `_parse_assertion_spec` |
| 断言执行器 | 474-518 | `run_assertions` |
| 报告打印 | 524-562 | `print_report` |
| 主函数 | 568-667 | `main` |

### 4.3 输出示例

```
============================================================
  QEMU Swarm Health Report (ADR-062) - standard
============================================================

  [PASS] all_nodes_boot: All 3 nodes booted (timeout=10.0s)
  [PASS] no_crashes: No crash indicators in any node
  [PASS] tdm_no_collision: TDM slots unique across 3 assignments
  [PASS] all_nodes_produce_frames: All 2 checked nodes show frame activity
  [PASS] coordinator_receives_from_all: Coordinator received from all sensors: [1, 2]
  [WARN] fall_detected_node_2: Node 2 did not report fall event
  [PASS] frame_rate_above: All nodes meet minimum 15.0 fps

  6/7 assertions passed (with warnings)
```

---

## 5. 依赖与外部交互

### 5.1 输入依赖

| 来源 | 格式 | 内容 |
|------|------|------|
| UART 日志文件 | 文本 | `qemu_node{i}.log` 或 `node_{i}.log` |
| YAML 配置 | 文件 | 集群拓扑和断言定义 |

### 5.2 YAML 配置格式

```yaml
swarm:
  name: "3-sensor-star"
  duration_s: 60
  topology: star
  aggregator_port: 5005

nodes:
  - role: coordinator
    node_id: 0
    scenario: 0
    channel: 6
    edge_tier: 2
    is_gateway: true

  - role: sensor
    node_id: 1
    scenario: 2
    channel: 6
    tdm_slot: 1

assertions:
  - all_nodes_boot
  - no_crashes
  - tdm_no_collision
  - all_nodes_produce_frames
  - coordinator_receives_from_all
  - fall_detected_by_node_2
  - frame_rate_above: 15
  - max_boot_time_s: 10
```

### 5.3 上游调用方

| 调用方 | 调用方式 | 用途 |
|--------|----------|------|
| `qemu_swarm.py` | 子进程 | 集群测试后自动验证 |
| CI/CD | 直接执行 | 独立的健康检查 |
| 开发者 | 手动执行 | 调试集群问题 |

### 5.4 下游依赖

| 依赖 | 用途 |
|------|------|
| PyYAML | YAML 配置解析 |
| `argparse` | CLI 参数解析 |
| `re` | 正则表达式匹配 |
| `dataclasses` | 数据结构定义 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 日志模式依赖

**风险**: 断言依赖特定的日志输出模式，固件修改可能破坏检测

**当前缓解**:
- 使用多个备选模式 (如 `_BOOT_PATTERNS`)
- 正则表达式使用 `IGNORECASE` 标志

**建议改进**:
- 定义标准化的日志输出格式
- 添加版本标记，支持多版本固件

#### 6.1.2 与 `qemu_swarm.py` 的代码重复

**风险**: `qemu_swarm.py` 中也有内联断言逻辑，可能导致分歧

**代码注释** (第 551-553 行):
```python
# NOTE: These inline assertions duplicate swarm_health.py. A future refactor
# should delegate to swarm_health.run_assertions() to avoid divergence.
```

**建议改进**:
- 将 `swarm_health.py` 重构为可导入的模块
- `qemu_swarm.py` 直接调用 `swarm_health.run_assertions()`

#### 6.1.3 时序敏感性

**风险**: 某些断言（如 `max_boot_time`）依赖日志中的时间戳格式

**当前实现**:
```python
boot_time_pat = re.compile(r"\((\d+)\)\s", re.IGNORECASE)
```

**建议改进**:
- 支持多种时间戳格式
- 添加时间戳解析的单元测试

### 6.2 边界条件

| 边界 | 行为 | 建议 |
|------|------|------|
| 日志文件不存在 | 视为空日志 | 明确报告缺失的日志 |
| 节点数为 0 | 退出并报告错误 | 当前行为正确 |
| 未知断言 | 标记为 WARN | 考虑改为 FAIL |
| 协调器日志缺失 | 返回 FAIL | 当前行为正确 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **断言超时**: 添加 `--timeout` 参数，限制单个断言的执行时间
2. **详细模式**: 添加 `-v/--verbose` 选项，显示匹配的日志行
3. **JUnit XML 输出**: 添加 `--junit-xml` 选项，生成 CI 友好的报告格式

#### 6.3.2 中期改进

1. **模块重构**: 将断言逻辑提取为可导入的 Python 模块
2. **插件系统**: 支持自定义断言插件
3. **历史趋势**: 保存历史结果，检测性能回归

#### 6.3.3 长期改进

1. **实时监控**: 在集群运行时实时监控，而非事后分析
2. **分布式断言**: 支持跨多个物理主机的集群验证
3. **机器学习异常检测**: 使用历史数据训练异常检测模型

### 6.4 测试建议

| 测试类型 | 方法 | 通过标准 |
|----------|------|----------|
| 断言准确性 | 使用已知日志测试 | 100% 正确识别已知问题 |
| 性能测试 | 100 个节点日志 | 执行时间 < 5 秒 |
| 边界测试 | 空日志、缺失文件 | 优雅处理，不崩溃 |
| 集成测试 | 与 qemu_swarm.py 联调 | 结果一致 |

### 6.5 与 qemu_swarm.py 的关系

```
┌─────────────────────────────────────────────────────────────┐
│                    Cluster Test Flow                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌──────────────┐     ┌──────────────┐     ┌───────────┐  │
│   │ qemu_swarm.py│────→│ QEMU Nodes   │────→│ Log Files │  │
│   │ (orchestrate)│     │ (ESP32-S3)   │     │           │  │
│   └──────────────┘     └──────────────┘     └─────┬─────┘  │
│         │                                         │        │
│         │ (inline assertions)                     │        │
│         ↓                                         ↓        │
│   ┌──────────────┐                         ┌───────────┐  │
│   │ Quick Check  │                         │ swarm_    │  │
│   │ (optional)   │                         │ health.py │  │
│   └──────────────┘                         │ (detailed)│  │
│                                            └───────────┘  │
│                                                              │
│   Note: Inline assertions in qemu_swarm.py should delegate │
│   to swarm_health.py to avoid code duplication (TODO).     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. 相关文档与参考

- **ADR-062**: QEMU ESP32-S3 Swarm Configurator
- **ADR-061**: QEMU ESP32-S3 Firmware Testing Platform
- **qemu_swarm.py**: 集群编排器，调用本工具
- **PyYAML 文档**: https://pyyaml.org/wiki/PyYAMLDocumentation
