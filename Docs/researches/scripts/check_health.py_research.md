# 研究报告: scripts/check_health.py

## 场景与职责

`check_health.py` 是 **ADR-061: QEMU ESP32-S3 Firmware Testing** 架构的第 9 层组件，用于在故障注入后检查固件健康状态。该脚本读取 QEMU 故障注入后的日志片段，分析固件是否仍然健康运行，是混沌测试（Chaos Testing）流程中的关键验证工具。

该脚本主要用于：
1. **故障后健康检查**: 验证固件在故障注入后是否正常恢复
2. **崩溃检测**: 识别 Guru Meditation、断言失败、panic 等崩溃信号
3. **内存错误检测**: 检测堆错误、OOM、堆损坏等问题
4. **栈溢出检测**: 识别 FreeRTOS 栈溢出
5. **活动性验证**: 确认固件仍在产生 CSI 帧

该脚本被 `qemu-chaos-test.sh` 在每次故障注入后调用，根据退出码判断故障恢复情况。

## 功能点目的

### 1. 崩溃检测 (check_no_crash)
检测以下崩溃模式：
- `Guru Meditation`: ESP32 异常处理程序
- `assert failed`: 断言失败
- `abort()`: 异常终止
- `panic`: 内核 panic
- `LoadProhibited`: 非法内存加载
- `StoreProhibited`: 非法内存存储
- `InstrFetchProhibited`: 非法指令获取
- `IllegalInstruction`: 非法指令
- `Unhandled debug exception`: 未处理的调试异常
- `Fatal exception`: 致命异常

### 2. 堆错误检测 (check_no_heap_errors)
检测内存相关错误：
- `HEAP_ERROR`: 堆错误标记
- `out of memory`: 内存耗尽
- `heap_caps_alloc.*failed`: 堆分配失败
- `malloc.*fail`: malloc 失败
- `heap corruption`: 堆损坏
- `CORRUPT HEAP`: 堆损坏标记
- `multi_heap`: 多堆错误
- `heap_lock`: 堆锁问题

### 3. 栈溢出检测 (check_no_stack_overflow)
检测栈相关问题：
- `Stack overflow`: 栈溢出（大小写不敏感）
- `stack_overflow`: 栈溢出标记
- `vApplicationStackOverflowHook`: FreeRTOS 栈溢出钩子
- `stack smashing`: 栈破坏检测

### 4. 帧活动检测 (check_frame_activity)
验证固件仍在产生输出：
- 检测 CSI 帧相关关键词
- 检测生命体征相关关键词
- 统计活动日志行数
- 无活动标记为 DEGRADED（非致命）

### 5. 健康状态分级
根据检查结果返回分级状态：
- **HEALTHY (0)**: 所有检查通过，固件完全恢复
- **DEGRADED (1)**: 无崩溃但活动减少，固件运行但有问题
- **UNHEALTHY (2)**: 检测到崩溃、堆错误或栈溢出

## 具体技术实现

### 核心数据结构

```python
@dataclass
class HealthCheck:
    name: str           # 检查名称
    passed: bool        # 是否通过
    message: str        # 详细信息
    severity: int       # 严重程度: 0=通过, 1=降级, 2=不健康
```

### 崩溃检测实现

```python
def check_no_crash(lines: List[str]) -> HealthCheck:
    crash_patterns = [
        r"Guru Meditation",
        r"assert failed",
        r"abort\(\)",
        r"panic",
        r"LoadProhibited",
        r"StoreProhibited",
        r"InstrFetchProhibited",
        r"IllegalInstruction",
        r"Unhandled debug exception",
        r"Fatal exception",
    ]
    
    for line in lines:
        for pat in crash_patterns:
            if re.search(pat, line):
                return HealthCheck(
                    name="No crash",
                    passed=False,
                    message=f"Crash detected: {line.strip()[:120]}",
                    severity=2,  # UNHEALTHY
                )
    
    return HealthCheck(name="No crash", passed=True, 
                      message="No crash indicators found", severity=0)
```

### 堆错误检测实现

```python
def check_no_heap_errors(lines: List[str]) -> HealthCheck:
    heap_patterns = [
        r"HEAP_ERROR",
        r"out of memory",
        r"heap_caps_alloc.*failed",
        r"malloc.*fail",
        r"heap corruption",
        r"CORRUPT HEAP",
        r"multi_heap",
        r"heap_lock",
    ]
    
    for line in lines:
        for pat in heap_patterns:
            if re.search(pat, line, re.IGNORECASE):
                return HealthCheck(
                    name="No heap errors",
                    passed=False,
                    message=f"Heap error: {line.strip()[:120]}",
                    severity=2,  # UNHEALTHY
                )
    
    return HealthCheck(name="No heap errors", passed=True,
                      message="No heap errors found", severity=0)
```

### 帧活动检测实现

```python
def check_frame_activity(lines: List[str]) -> HealthCheck:
    frame_patterns = [
        r"frame",
        r"CSI",
        r"mock_csi",
        r"iq_data",
        r"subcarrier",
        r"csi_collector",
        r"enqueue",
        r"presence",
        r"vitals",
        r"breathing",
    ]
    
    activity_lines = 0
    for line in lines:
        for pat in frame_patterns:
            if re.search(pat, line, re.IGNORECASE):
                activity_lines += 1
                break
    
    if activity_lines > 0:
        return HealthCheck(
            name="Frame activity",
            passed=True,
            message=f"Firmware producing output ({activity_lines} activity lines)",
            severity=0,
        )
    else:
        return HealthCheck(
            name="Frame activity",
            passed=False,
            message="No frame/CSI activity detected after fault",
            severity=1,  # DEGRADED
        )
```

### 主检查流程

```python
def run_health_checks(log_path: Path, fault_name: str, tail_lines: int = 200) -> int:
    # 读取日志文件
    text = log_path.read_text(encoding="utf-8", errors="replace")
    all_lines = text.splitlines()
    
    # 仅分析最后 N 行（故障后的输出）
    lines = all_lines[-tail_lines:] if len(all_lines) > tail_lines else all_lines
    
    # 执行所有检查
    checks = [
        check_no_crash(lines),
        check_no_heap_errors(lines),
        check_no_stack_overflow(lines),
        check_frame_activity(lines),
    ]
    
    # 确定最高严重程度
    max_severity = max(check.severity for check in checks)
    
    # 输出结果
    for check in checks:
        icon = green("PASS") if check.passed else \
               yellow("WARN") if check.severity == 1 else red("FAIL")
        print(f"  [{icon}] {check.name}: {check.message}")
    
    return max_severity  # 0, 1, or 2
```

### CLI 参数

| 参数 | 必需 | 默认值 | 说明 |
|------|------|--------|------|
| --log | 是 | - | 日志文件路径 |
| --after-fault | 是 | - | 故障名称（用于报告） |
| --tail | 否 | 200 | 分析日志的最后 N 行 |

### 退出码

| 退出码 | 状态 | 含义 |
|--------|------|------|
| 0 | HEALTHY | 所有检查通过 |
| 1 | DEGRADED | 无崩溃但活动减少 |
| 2 | UNHEALTHY | 检测到崩溃或严重错误 |

## 关键代码路径与文件引用

### 入口点
```
check_health.py:256-290 (main 函数)
```

### 检查函数
```
check_health.py:62-92 (check_no_crash)
check_health.py:95-123 (check_no_heap_errors)
check_health.py:126-150 (check_no_stack_overflow)
check_health.py:153-188 (check_frame_activity)
```

### 主检查流程
```
check_health.py:191-253 (run_health_checks)
```

### 调用方
```
scripts/qemu-chaos-test.sh:341-344
```

### 相关 ADR
```
docs/adr/ADR-061-qemu-esp32s3-firmware-testing.md - QEMU 测试架构
```

### 相关脚本
```
scripts/qemu-chaos-test.sh - 故障注入测试主脚本
scripts/qemu-cli.sh - QEMU CLI 工具
scripts/inject_fault.py - 故障注入实现
```

## 依赖与外部交互

### Python 依赖
- **标准库**: `argparse`, `re`, `sys`, `dataclasses`, `pathlib`, `typing`
- **无外部依赖**: 仅使用 Python 标准库

### 输入文件格式

**QEMU UART 日志文件**:
```
I (1234) main_task: Started
I (1235) csi_collector: CSI frame received
I (1236) vitals: presence=0.8 breathing=15.2
Guru Meditation Error: Core 0 panic'ed (LoadProhibited)
...
```

### 输出格式

**控制台输出**:
```
  Health check after fault: wifi_kill
  Log lines analyzed: 200 (of 1500 total)

  [PASS] No crash: No crash indicators found
  [PASS] No heap errors: No heap errors found
  [PASS] No stack overflow: No stack overflow detected
  [PASS] Frame activity: Firmware producing output (45 activity lines)

  HEALTHY — 4/4 checks passed
```

**颜色编码**:
- 绿色 (\033[32m): PASS
- 黄色 (\033[33m): WARN
- 红色 (\033[1;31m): FAIL

### 调用方

**qemu-chaos-test.sh**:
```bash
python3 "$SCRIPT_DIR/check_health.py" \
    --log "$fault_log" \
    --after-fault "$fault" || fault_exit=$?

case "$fault_exit" in
    0) echo "  [result] HEALTHY — firmware recovered gracefully" ;;
    1) echo "  [result] DEGRADED — firmware running but with issues" ;;
    *) echo "  [result] UNHEALTHY — firmware in bad state" ;;
esac
```

## 风险、边界与改进建议

### 已知风险

1. **模式匹配误报**: 正则表达式可能匹配到非错误上下文
   - 例如: "heap" 可能出现在正常日志中
   - 缓解: 使用更具体的模式，如 `heap_caps_alloc.*failed`

2. **日志截断**: 仅分析最后 200 行可能错过关键错误
   - 如果错误发生在更早但恢复后无新日志
   - 建议: 根据故障类型动态调整分析范围

3. **编码问题**: 使用 `errors="replace"` 处理编码错误，可能丢失信息

4. **时序盲区**: 故障和恢复之间的短暂窗口可能被错过

### 边界条件

1. **空日志文件**: 返回 DEGRADED（退出码 1），因为无法确认健康状态
2. **超大日志**: 读取整个文件可能占用大量内存
3. **并发写入**: 日志文件可能被 QEMU 进程并发写入
4. **非 QEMU 日志**: 可能误分析其他类型的日志

### 改进建议

1. **上下文感知分析**:
   ```python
   def check_with_context(lines, pattern, context_lines=3):
       """返回匹配行及其上下文"""
       matches = []
       for i, line in enumerate(lines):
           if re.search(pattern, line):
               start = max(0, i - context_lines)
               end = min(len(lines), i + context_lines + 1)
               matches.append('\n'.join(lines[start:end]))
       return matches
   ```

2. **时序分析**:
   ```python
   def analyze_recovery_time(lines):
       """分析从故障到恢复的时间"""
       fault_time = None
       recovery_time = None
       for line in lines:
           if is_fault_line(line):
               fault_time = parse_timestamp(line)
           if is_recovery_line(line):
               recovery_time = parse_timestamp(line)
       return recovery_time - fault_time if fault_time and recovery_time else None
   ```

3. **可配置模式**:
   ```python
   # 从配置文件加载检查模式
   import json
   
   def load_patterns(config_path):
       with open(config_path) as f:
           config = json.load(f)
       return config['crash_patterns'], config['heap_patterns'], ...
   ```

4. **历史趋势分析**:
   ```python
   def track_health_trend(current_result, history_file):
       """跟踪健康状态的历史趋势"""
       history = load_history(history_file)
       history.append({'timestamp': now(), 'result': current_result})
       trend = compute_trend(history)
       return trend
   ```

5. **性能指标提取**:
   ```python
   def extract_performance_metrics(lines):
       """提取帧率、延迟等性能指标"""
       fps_pattern = r"fps[=:](\d+\.?\d*)"
       latency_pattern = r"latency[=:](\d+\.?\d*)"
       # ...
       return {'fps': fps_values, 'latency': latency_values}
   ```

6. **JSON 输出模式**:
   ```python
   def output_json(checks, output_path):
       """支持结构化输出"""
       result = {
           'timestamp': datetime.now().isoformat(),
           'checks': [{c.name: c.passed, 'message': c.message} for c in checks],
           'verdict': max(c.severity for c in checks)
       }
       with open(output_path, 'w') as f:
           json.dump(result, f, indent=2)
   ```

7. **增量分析**:
   ```python
   def incremental_check(log_path, last_position):
       """只分析新增内容"""
       with open(log_path) as f:
           f.seek(last_position)
           new_lines = f.readlines()
           new_position = f.tell()
       return check_health(new_lines), new_position
   ```

### 测试建议

1. 使用已知错误模式的测试日志验证检测准确性
2. 测试边界条件：
   - 空日志文件
   - 仅包含正常输出的日志
   - 包含多种错误类型的日志
   - 超大日志文件（>100MB）
3. 测试不同编码的日志文件
4. 与手动分析对比验证结果准确性
5. 集成到 CI/CD 流程中进行回归测试
