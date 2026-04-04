# validate_qemu_output.py 研究文档

## 场景与职责

`validate_qemu_output.py` 是 ADR-061 (QEMU ESP32-S3 Firmware Testing) Layer 2 的核心验证组件，用于单节点 QEMU 固件测试的 UART 日志自动化分析。该脚本执行 16 项检查，覆盖启动流程、NVS 配置加载、CSI 帧生成、边缘处理管道、生命体征检测、跌倒检测、MAC 过滤、ADR-018 序列化等全链路验证。

**核心职责**:
1. 验证固件是否正常启动（Boot + NVS + Mock CSI）
2. 检测崩溃、堆栈溢出、内存错误等严重问题
3. 验证边缘处理管道（Edge Pipeline）各阶段输出
4. 检查 ADR-018 帧序列化和 UDP 流发送
5. 识别场景完成情况（Scenario Completion）

## 功能点目的

### 1. 十六层验证体系

| # | 检查项 | 严重级别 | 通过标准 |
|---|-------|---------|---------|
| 1 | Boot | FATAL | 检测到 `app_main()` 或启动标记 |
| 2 | NVS load | WARN | 检测到 `nvs_config:` 日志行 |
| 3 | Mock CSI init | SKIP | 检测到 Mock CSI 初始化（非强制） |
| 4 | Frame generation | PASS | 帧计数 > 0 或 I/Q 数据活动 |
| 5 | Edge pipeline | WARN | 检测到边缘处理标记 |
| 6 | Vitals output | WARN | 检测到生命体征输出 |
| 7 | Presence detection | WARN | `presence=1` 或 `presence_score>0` |
| 8 | Fall detection | SKIP | `fall=1` 事件（场景依赖） |
| 9 | MAC filter | SKIP | MAC 过滤活动（场景依赖） |
| 10 | ADR-018 serialize | WARN | 序列化/流发送活动 |
| 11 | No crash | FATAL | 无 Guru Meditation、assert、panic |
| 12 | Heap OK | ERROR | 无堆错误、OOM |
| 13 | Stack OK | FATAL | 无栈溢出 |
| 14 | Clean exit | WARN | 无意外重启 |
| 15 | Scenario completion | WARN | 所有场景完成标记 |
| 16 | Frame rate | SKIP | 帧计数器合理 |

### 2. 场景感知验证
- **SKIP 级别**: 某些检查仅在特定场景下适用（如 Fall detection 仅在跌倒场景）
- **严格模式**: `--strict` 标志使 WARN 也导致非零退出码（用于 Mock CSI 场景）

### 3. 帧计数提取
支持多种帧报告格式：
```regex
frame[_ ]count[=: ]+(\d+)
frames?[=: ]+(\d+)
emitted[=: ]+(\d+)
scenario=\d+ frames=(\d+)
```

## 具体技术实现

### 核心验证逻辑 (行 123-365)

```python
def validate_log(log_text: str) -> ValidationReport:
    """对 UART 日志文本执行全部 16 项验证检查"""
    report = ValidationReport()
    lines = log_text.splitlines()
    log_lower = log_text.lower()
    
    # 每项检查使用正则模式匹配
    # 返回 CheckResult 添加到 report
    
    return report
```

### 关键检查实现

#### 1. 启动检查 (行 129-136)
```python
boot_patterns = [
    r"app_main\(\)",      # ESP-IDF 入口
    r"main_task:",         # FreeRTOS 主任务
    r"main:",
    r"ESP32-S3 CSI Node"   # 项目特定标记
]
boot_found = any(re.search(p, log_text) for p in boot_patterns)
```

#### 2. 崩溃检测 (行 278-293)
```python
crash_patterns = [
    r"Guru Meditation",    # ESP32 panic 标记
    r"assert failed",      # 断言失败
    r"abort\(\)",          # 异常终止
    r"panic",
    r"LoadProhibited",     # 内存访问违规
    r"StoreProhibited",
    r"InstrFetchProhibited",
    r"IllegalInstruction"
]
```

#### 3. 堆/栈错误检测 (行 295-317)
```python
# 堆错误
heap_patterns = [
    r"HEAP_ERROR",
    r"out of memory",
    r"heap_caps_alloc.*failed",
    r"malloc.*fail",
    r"heap corruption"
]

# 栈溢出
stack_patterns = [
    r"[Ss]tack overflow",
    r"stack_overflow",
    r"vApplicationStackOverflowHook"
]
```

#### 4. 帧生成计数 (行 156-191)
```python
frame_patterns = [
    r"frame[_ ]count[=: ]+(\d+)",
    r"frames?[=: ]+(\d+)",
    r"emitted[=: ]+(\d+)",
    r"mock_csi:.*frame",
    r"csi_collector:.*frame",
    r"CSI frame",
]

frame_count = 0
for line in lines:
    for pat in frame_patterns:
        m = re.search(pat, line, re.IGNORECASE)
        if m:
            if m.lastindex and m.lastindex >= 1:
                frame_count = max(frame_count, int(m.group(1)))
            else:
                frame_count = max(frame_count, 1)
```

#### 5. 生命体征检测 (行 202-212)
```python
vitals_patterns = [
    r"vitals",
    r"breathing",
    r"presence",
    r"heartrate",
    r"breathing_bpm",
    r"heart_rate"
]
vitals_count = sum(1 for line in lines
                   if any(re.search(p, line, re.IGNORECASE) for p in vitals_patterns))
```

#### 6. 场景完成检查 (行 332-348)
```python
# 检查 "All N scenarios complete" 标记
all_scenarios_pattern = r"All (\d+) scenarios complete"
scenario_match = re.search(all_scenarios_pattern, log_text)

if scenario_match:
    n_scenarios = int(scenario_match.group(1))
    report.add("Scenario completion", Severity.PASS, ...)
else:
    # 检查是否有场景启动但未完成
    scenario_starts = re.findall(r"=== Scenario (\d+) started ===", log_text)
    if scenario_starts:
        report.add("Scenario completion", Severity.WARN, 
                   f"Started {len(scenario_starts)} scenarios but no completion marker")
```

### 报告输出格式
```
============================================================
  QEMU Firmware Validation Report (ADR-061)
============================================================

  [PASS] Boot: Firmware booted successfully
  [PASS] NVS load: NVS configuration loaded
  [SKIP] Mock CSI init: No mock CSI indicator (expected if mock not enabled)
  ...

  14/16 checks passed (with warnings)
```

## 关键代码路径与文件引用

### 调用方
- `scripts/qemu-esp32s3-test.sh` (行 207): 单节点测试验证入口
  ```bash
  python3 "$SCRIPT_DIR/validate_qemu_output.py" "$LOG_FILE"
  ```
- `scripts/qemu-snapshot-test.sh`: 快照测试验证
- CI 工作流 `.github/workflows/firmware-qemu.yml`

### 被调用方/依赖
- `scripts/validate_mesh_test.py`: 多节点验证（共享 Severity 枚举和报告模式）
- `firmware/esp32-csi-node/`: 产生日志的固件源码

### 日志来源
| 固件模块 | 日志标记 | 验证检查 |
|---------|---------|---------|
| `main/main.c` | `app_main()` | Boot |
| `nvs_config.c` | `nvs_config:` | NVS load |
| `mock_csi.c` | `mock_csi:` | Mock CSI init |
| `csi_collector.c` | `csi_collector:`, `CSI frame` | Frame generation |
| `edge_processing.c` | `edge_processing:`, `DSP task` | Edge pipeline |
| `edge_processing.c` | `vitals:`, `breathing_bpm` | Vitals output |
| `stream_sender.c` | `stream_sender`, `UDP.*send` | ADR-018 serialize |

## 依赖与外部交互

### 外部依赖
1. **Python 3.7+**: dataclasses、pathlib、typing
2. **标准库**: argparse、re、sys
3. **QEMU UART 输出**: `build/qemu_output.log`

### 数据流
```
qemu-esp32s3-test.sh
    ├── idf.py build (SDKCONFIG_DEFAULTS=sdkconfig.qemu)
    ├── esptool.py merge_bin
    ├── timeout $QEMU_TIMEOUT qemu-system-xtensa ...
    │       └── UART 输出 → qemu_output.log
    └── validate_qemu_output.py qemu_output.log
            ├── 读取日志文件
            ├── 执行 16 项正则匹配
            ├── 生成 ValidationReport
            └── 打印报告 + 退出码
```

### 环境变量影响
- `QEMU_TIMEOUT`: 影响日志完整性（太短可能导致场景未完成）
- `SKIP_BUILD`: 跳过时可能使用旧固件
- `NVS_BIN`: 注入的 NVS 配置影响日志内容

## 风险、边界与改进建议

### 风险
1. **正则脆弱性**: 固件日志格式微调可能导致检查失效
2. **假阴性**: 某些错误模式可能未覆盖（新的 panic 类型）
3. **时序敏感**: 超时设置不当导致场景未完成检查失败
4. **国际化**: 日志中的非 ASCII 字符可能影响匹配

### 边界条件
- **日志大小**: 未限制读取大小，超大日志可能消耗大量内存
- **行数限制**: 无限制，百万行日志可能影响性能
- **编码**: 假设 UTF-8，错误字符通过 `errors="replace"` 处理
- **并发**: 单进程，无并发验证能力

### 改进建议
1. **结构化日志**: 固件输出 JSON 格式日志，避免正则解析
   ```json
   {"type":"boot","timestamp":1234,"status":"ok"}
   ```
2. **增量解析**: 支持流式解析大日志文件
3. **检查配置化**: 将 16 项检查改为配置文件驱动，便于扩展
4. **历史对比**: 与基线日志对比，检测回归
5. **可视化**: 生成时序图展示各检查点的时间分布
6. **性能优化**: 预编译正则表达式，并行检查

### 代码质量建议
```python
# 当前：每次调用重新编译正则
if re.search(p, log_text):  # 重复编译

# 优化：预编译
COMPILED_PATTERNS = {name: re.compile(p) for name, p in PATTERNS.items()}
if COMPILED_PATTERNS[name].search(log_text):
```

### 扩展性设计
建议将验证框架抽象为插件系统：
```python
class CheckPlugin(ABC):
    @abstractmethod
    def run(self, log_text: str) -> CheckResult:
        pass

# 注册新检查
registry.register("new_check", NewCheckPlugin())
```
