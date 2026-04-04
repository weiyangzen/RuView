# validate_mesh_test.py 研究文档

## 场景与职责

`validate_mesh_test.py` 是 ADR-061 (QEMU ESP32-S3 Firmware Testing) Layer 3 的核心验证组件，专门用于多节点 Mesh 网络测试结果的自动化验证。该脚本解析 QEMU 多节点模拟产生的聚合结果和节点日志，执行 6 项关键检查，确保 TDM (Time-Division Multiplexing) 时隙分配、帧计数平衡和协议合规性。

**核心职责**:
1. 验证多节点 QEMU 实例是否正常启动和运行
2. 检查 TDM 时隙分配的正确性（无冲突、顺序正确）
3. 验证 ADR-018 帧序列化协议的合规性
4. 确保各节点产生均衡的帧数和生命体征数据

## 功能点目的

### 1. 六层验证体系

| 检查项 | 严重级别 | 通过标准 | 失败影响 |
|-------|---------|---------|---------|
| All nodes booted | FATAL | 所有节点日志包含启动标记 | 系统无法运行 |
| TDM ordering | ERROR | 时隙分配为顺序 0..N-1 | 网络时序混乱 |
| No slot collision | ERROR | 无两节点共享时隙 | 数据冲突 |
| Frame count balance | WARN | 各节点帧数差异 ≤10% | 负载不均衡 |
| ADR-018 compliance | WARN | 帧中包含 magic 0xC5110001 | 协议不兼容 |
| Vitals per node | WARN | 每个节点产生生命体征输出 | 功能缺失 |

### 2. 严重级别系统 (Severity)
- **PASS (0)**: 检查通过
- **SKIP (1)**: 检查跳过（数据不可用）
- **WARN (2)**: 警告（非关键问题）
- **ERROR (3)**: 错误（关键检查失败）
- **FATAL (4)**: 致命（崩溃或节点缺失）

### 3. 退出码映射
- `0`: 全部通过或仅 SKIP
- `1`: 存在 WARN
- `2`: 存在 ERROR
- `3`: 存在 FATAL

## 具体技术实现

### 核心数据结构

```python
@dataclass
class CheckResult:
    name: str           # 检查名称
    severity: Severity  # 严重级别
    message: str        # 描述信息
    count: int = 0      # 计数（如节点数、帧数）

@dataclass
class ValidationReport:
    checks: List[CheckResult]
    
    @property
    def max_severity(self) -> Severity:
        return max(c.severity for c in self.checks)
```

### 关键流程

#### 1. 日志解析 (行 136-182)
```python
def check_node_booted(log_text: str) -> bool:
    """检测节点启动标记"""
    boot_patterns = [
        r"app_main\(\)",      # ESP-IDF 主函数
        r"main_task:",         # FreeRTOS 任务标记
        r"ESP32-S3 CSI Node"   # 自定义启动标记
    ]
    return any(re.search(p, log_text) for p in boot_patterns)

def check_node_crashed(log_text: str) -> Optional[str]:
    """检测崩溃指示器"""
    crash_patterns = [
        r"Guru Meditation",    # ESP32  panic
        r"assert failed",      # 断言失败
        r"LoadProhibited",     # 内存访问错误
        r"InstrFetchProhibited"
    ]
```

#### 2. TDM 时隙验证 (行 253-306)
```python
# 从聚合结果或日志提取时隙分配
tdm_slots: Dict[int, int] = {}

# 优先从 JSON 结果提取
if results and "nodes" in results:
    for node_entry in results["nodes"]:
        nid = node_entry.get("node_id")
        slot = node_entry.get("tdm_slot")
        tdm_slots[int(nid)] = int(slot)

# 回退到日志正则提取
if not tdm_slots:
    for idx in range(n_nodes):
        log_text = node_logs.get(idx, "")
        nid = extract_node_id_from_log(log_text)
        if nid is not None:
            tdm_slots[idx] = nid

# 验证时隙顺序
expected = list(range(n_nodes))
actual = [tdm_slots.get(i, -1) for i in range(n_nodes)]
```

#### 3. 帧计数平衡检查 (行 308-366)
```python
# 计算各节点帧数与平均值的偏差
if len(frame_counts) >= 2:
    counts = list(frame_counts.values())
    avg = sum(counts) / len(counts)
    max_deviation = max(abs(c - avg) / avg for c in counts)
    
    if max_deviation <= 0.10:
        severity = Severity.PASS
    elif max_deviation <= 0.25:
        severity = Severity.WARN
    else:
        severity = Severity.ERROR
```

#### 4. ADR-018 协议验证 (行 368-408)
```python
ADR018_MAGIC = "c5110001"

# 检查聚合结果中的 magic
if results:
    results_str = json.dumps(results).lower()
    if ADR018_MAGIC in results_str:
        magic_found = True
    
    # 检查 per-node magic 字段
    if "nodes" in results:
        for node_entry in results["nodes"]:
            magic = node_entry.get("magic", "")
            if isinstance(magic, int) and magic == 0xC5110001:
                magic_found = True
```

### 命令行接口
```bash
python3 validate_mesh_test.py \
    --nodes N \
    [--results mesh_results.json] \
    [--log node0.log] [--log node1.log] ...
```

## 关键代码路径与文件引用

### 调用方
- `scripts/qemu-mesh-test.sh` (行 409): Mesh 测试脚本主验证入口
  ```bash
  python3 "$VALIDATE_SCRIPT" "${VALIDATE_ARGS[@]}"
  ```

### 被调用方/依赖
- `scripts/validate_qemu_output.py`: 单节点验证脚本（共享 Severity 模式）
- `rust-port/wifi-densepose-hardware/src/bin/aggregator.rs`: Rust 聚合器，生成 `mesh_results.json`

### 数据文件格式

#### 聚合结果 JSON (mesh_results.json)
```json
{
  "nodes": [
    {
      "node_id": 0,
      "tdm_slot": 0,
      "frame_count": 1234,
      "magic": "0xC5110001",
      "vitals": { "breathing_bpm": 15.2 }
    }
  ]
}
```

#### 节点日志 (qemu_node{N}.log)
```
ESP32-S3 CSI Node starting...
app_main(): TDM slot 0/3, node_id=0
mock_csi: Generated 100 frames
vitals: breathing_bpm=15.2, presence=1
```

## 依赖与外部交互

### 外部依赖
1. **Python 3.7+**: dataclasses、typing、pathlib
2. **标准库**: argparse、json、re、sys
3. **QEMU 输出**: `qemu-mesh-test.sh` 生成的日志和 JSON

### 数据流
```
qemu-mesh-test.sh
    ├── 启动 N 个 QEMU 实例
    ├── 启动 Rust 聚合器
    ├── 等待 TIMEOUT 秒
    ├── 生成 mesh_results.json
    └── 调用 validate_mesh_test.py
            ├── 解析 JSON 结果
            ├── 解析 N 个节点日志
            ├── 执行 6 项检查
            └── 输出验证报告 + 退出码
```

## 风险、边界与改进建议

### 风险
1. **日志格式漂移**: 固件日志格式变更导致正则匹配失败
2. **时序竞争**: 聚合器在 QEMU 完全启动前开始计数，导致帧数不准确
3. **TAP 网络不稳定**: 桥接网络问题导致节点间通信失败，误判为 TDM 错误

### 边界条件
- **最小节点数**: 2（行 474-476 强制检查）
- **最大测试节点**: 受限于 TAP 接口数量（Linux 默认 256）
- **日志大小**: 未限制，大日志可能导致内存压力
- **时隙范围**: 0-255（受 node_id 字段限制）

### 改进建议
1. **结构化日志**: 改用 JSON 格式日志，避免正则解析脆弱性
2. **增量验证**: 支持在测试运行期间实时验证，而非事后分析
3. **时序图生成**: 添加 TDM 时序可视化，帮助调试时隙冲突
4. **统计显著性**: 帧数平衡检查增加最小样本阈值（如 >100 帧）
5. **网络健康检查**: 在 TDM 验证前添加 ping/连通性检查
6. **并发优化**: 多节点日志解析并行化

### 测试覆盖建议
```python
# 建议添加的单元测试场景
test_cases = [
    ("all_pass", 3, {...}, [...], 0),      # 全部通过
    ("one_crashed", 3, {...}, [...], 3),   # 单节点崩溃
    ("slot_collision", 3, {...}, [...], 2), # 时隙冲突
    ("unbalanced", 3, {...}, [...], 1),    # 帧数不平衡
    ("no_results", 3, None, [...], 1),     # 无聚合结果
]
```
