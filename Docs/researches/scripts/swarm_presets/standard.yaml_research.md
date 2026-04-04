# standard.yaml 深度研究文档

## 文件基本信息

- **文件路径**: `scripts/swarm_presets/standard.yaml`
- **文件大小**: 634 bytes
- **所属模块**: QEMU Swarm Configurator (ADR-062)
- **用途**: 标准功能测试预设

---

## 场景与职责

### 核心场景
`standard.yaml` 是 RuView 系统的 **标准功能测试 (Standard Functional Test)** 配置，代表最常见的部署场景：1 个协调器 + 2 个传感器，星型拓扑。这是 ADR-062 文档中定义的 "default 3-node" 配置，作为其他测试的基准参考。

### 具体职责
1. **功能基线**: 定义系统正常工作的标准行为
2. **回归测试**: 验证新代码不破坏基本功能
3. **性能基准**: 15Hz 帧率作为性能参考点
4. **跌倒检测验证**: 专门测试关键安全功能
5. **文档示例**: ADR-062 中引用的标准配置

---

## 功能点目的

### 1. Swarm 全局配置

```yaml
swarm:
  name: standard
  duration_s: 60
  topology: star
  aggregator_port: 5005
```

| 字段 | 值 | 目的 |
|------|-----|------|
| `name` | `standard` | 标准测试标识 |
| `duration_s` | 60 | 标准测试时长，平衡覆盖与效率 |
| `topology` | `star` | 标准星型拓扑 |
| `aggregator_port` | 5005 | 标准端口 |

### 2. 标准 3 节点配置

```yaml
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

  - role: sensor
    node_id: 2
    scenario: 3
    channel: 6
    tdm_slot: 2
```

**标准部署模式**:

```
┌─────────────────────────────────────────────┐
│           标准 3 节点部署架构                 │
├─────────────────────────────────────────────┤
│                                             │
│              ┌─────────────┐                │
│              │ Coordinator │                │
│              │  Node 0     │                │
│              │  Scenario 0 │                │
│              │  edge_tier=2│                │
│              │  is_gateway │                │
│              └──────┬──────┘                │
│                     │                       │
│        ┌────────────┼────────────┐          │
│        │            │            │          │
│   ┌────▼────┐  ┌────▼────┐  ┌────▼────┐    │
│   │ Sensor 1│  │ Sensor 2│  │ (预留)  │    │
│   │Scenario2│  │Scenario3│  │         │    │
│   │ Walk    │  │ Fall    │  │         │    │
│   │tdm_slot1│  │tdm_slot2│  │         │    │
│   └─────────┘  └─────────┘  └─────────┘    │
│                                             │
│  场景组合:                                   │
│  - Sensor 1: 行走人物 (运动检测)              │
│  - Sensor 2: 跌倒事件 (安全关键)              │
│                                             │
└─────────────────────────────────────────────┘
```

**场景选择意图**:

| 节点 | scenario | 场景 | 测试目的 |
|------|----------|------|----------|
| 0 | 0 | Empty | 协调器专注处理，不生成数据 |
| 1 | 2 | Walking | 验证运动检测算法 |
| 2 | 3 | Fall | **验证跌倒检测 (安全关键)** |

### 3. 完整断言矩阵

```yaml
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

**断言分类**:

| 类别 | 断言 | 重要性 |
|------|------|--------|
| 基础功能 | all_nodes_boot, no_crashes | 必需 |
| 时序协调 | tdm_no_collision | 高 |
| 数据流 | all_nodes_produce_frames, coordinator_receives_from_all | 高 |
| **安全功能** | **fall_detected_by_node_2** | **最高** |
| 性能 | frame_rate_above: 15 | 中 |
| 启动性能 | max_boot_time_s: 10 | 中 |

---

## 具体技术实现

### 1. 跌倒检测完整链路

**信号生成** (`mock_csi.c:286-330`):

```c
static void gen_fall(uint8_t *iq_buf, uint8_t *channel, int8_t *rssi)
{
    // 跌倒发生在 70% 时间点
    uint32_t fall_start = (duration * 70) / 100;
    
    if (elapsed >= fall_start && elapsed < fall_end) {
        // 突然相位跳跃模拟跌倒
        extra_phase = FALL_PHASE_JUMP;  // 3.14 弧度
    }
    
    // 生成带相位跳跃的 I/Q 数据
    for (int k = 0; k < MOCK_N_SUBCARRIERS; k++) {
        // ... 信号模型
        phase += extra_phase * gauss;  // 跌倒影响附近子载波
    }
}
```

**边缘处理流水线**:

```
mock_csi.c:gen_fall()
    └── edge_enqueue_csi()
        └── edge_processing.c
            ├── biquad_filter()      # 双二阶滤波
            ├── phase_unwrap()       # 相位解卷绕
            ├── phase_difference()   # 差分计算速度
            ├── detect_fall()        # 跌倒检测
            │   └── if (phase_accel > FALL_THRESHOLD)
            │       └── ESP_LOGI("fall detected")
            └── udp_send()
                └── Aggregator
```

**断言验证** (`qemu_swarm.py:660-668`):

```python
elif assert_name.startswith("fall_detected_by_node_"):
    target_id = int(assert_name.split("_")[-1])  # 2
    log_text = logs.get(target_id, "")
    found = bool(re.search(r"fall[_ ]?detect|fall[_ ]?event", 
                           log_text, re.IGNORECASE))
```

### 2. 15Hz 帧率保证

**帧率计算逻辑**:

```python
# 从日志解析帧率
fps_pat = re.compile(r"(?:fps|frame.?rate)[=: ]+([0-9.]+)", re.IGNORECASE)
count_pat = re.compile(r"(?:frame[_ ]?count|frames)[=: ]+(\d+)", re.IGNORECASE)

# 优先显式 FPS 声明
for line in nl.lines:
    m = fps_pat.search(line)
    if m:
        best_fps = max(best_fps or 0.0, float(m.group(1)))

# 备选: 从帧数估算
if best_fps is None:
    counts = [解析 frame_count]
    best_fps = float(counts[-1] - counts[0]) / max(len(counts) - 1, 1)
```

**15Hz 来源**:
- Mock CSI 生成频率: 20Hz (50ms 间隔)
- 考虑处理开销和网络延迟
- 15Hz 是保守但可实现的指标

### 3. Star 拓扑 3 节点实现

**网络结构**:

```
┌─────────────────────────────────────────┐
│           qemu-br0 (10.0.1.0/24)        │
│  ┌─────────┐      ┌─────────────────┐  │
│  │tap-s1   │      │tap-c0-b0        │  │
│  │ Sensor 1│◄────►│ Coordinator 0   │  │
│  └─────────┘      └─────────────────┘  │
└─────────────────────────────────────────┘
┌─────────────────────────────────────────┐
│           qemu-br1 (10.0.2.0/24)        │
│  ┌─────────┐      ┌─────────────────┐  │
│  │tap-s2   │      │tap-c0-b1        │  │
│  │ Sensor 2│◄────►│ Coordinator 0   │  │
│  └─────────┘      └─────────────────┘  │
└─────────────────────────────────────────┘

Coordinator 0 有两个 TAP 接口:
  - tap-c0-b0: 连接到 Sensor 1 (bridge 0)
  - tap-c0-b1: 连接到 Sensor 2 (bridge 1)
```

---

## 关键代码路径与文件引用

### 标准测试完整调用链

```
cli: qemu_swarm.py --preset standard
    ├── load_preset("standard")
    │   └── yaml.load() → SwarmConfig
    │       ├── name: "standard"
    │       ├── duration_s: 60
    │       ├── topology: "star"
    │       └── nodes: [coordinator, sensor, sensor]
    │
    ├── SwarmOrchestrator.run()
    │   ├── _check_prerequisites()
    │   │   ├── qemu-system-xtensa --version
    │   │   └── check firmware build
    │   │
    │   ├── provision_node() × 3
    │   │   ├── Node 0: node_id=0, tdm_slot=0, edge_tier=2
    │   │   ├── Node 1: node_id=1, tdm_slot=1, scenario=2
    │   │   └── Node 2: node_id=2, tdm_slot=2, scenario=3
    │   │
    │   ├── setup_network()
    │   │   └── star topology
    │   │       ├── bridge qemu-br0: Node 1 <-> Node 0
    │   │       └── bridge qemu-br1: Node 2 <-> Node 0
    │   │
    │   ├── start_aggregator()
    │   │   └── cargo run aggregator
    │   │
    │   ├── launch_node() × 3
    │   │   └── qemu-system-xtensa (3 instances)
    │   │
    │   ├── sleep(60s)
    │   │   └── Nodes run mock CSI scenarios
    │   │       ├── Node 2 generates fall event at 42s (70% of 60s)
    │   │       └── All nodes log activity
    │   │
    │   ├── cleanup()
    │   │   └── terminate QEMU processes
    │   │
    │   └── run_assertions()
    │       ├── all_nodes_boot ✓
    │       ├── no_crashes ✓
    │       ├── tdm_no_collision ✓
    │       ├── all_nodes_produce_frames ✓
    │       ├── coordinator_receives_from_all ✓
    │       ├── fall_detected_by_node_2 ✓ (关键)
    │       ├── frame_rate_above: 15 ✓
    │       └── max_boot_time_s: 10 ✓
    │
    └── _write_summary()
        └── swarm_summary.json
```

### 关键文件引用

| 文件 | 作用 |
|------|------|
| `docs/adr/ADR-062-qemu-swarm-configurator.md` | 架构设计，引用 standard.yaml 作为示例 |
| `firmware/esp32-csi-node/main/mock_csi.c` | 场景 2, 3 生成 |
| `firmware/esp32-csi-node/main/fall_detector.c` | 跌倒检测算法 |
| `scripts/qemu_swarm.py` | 主编排器 |
| `scripts/swarm_health.py` | 健康检查 (功能重复) |

---

## 依赖与外部交互

### 1. 固件功能依赖

| 功能 | 组件 | 配置 |
|------|------|------|
| Mock CSI | mock_csi.c | CONFIG_CSI_MOCK_ENABLED=y |
| 跌倒检测 | fall_detector.c | CONFIG_FALL_DETECTION_ENABLED=y |
| TDM 调度 | tdm_scheduler.c | CONFIG_TDM_ENABLED=y |
| 边缘处理 | edge_processing.c | CONFIG_EDGE_TIER_2=y |

### 2. 数据流验证

```
Sensor 2 (Fall scenario)
    └── generates CSI with phase jump at 42s
        └── edge_processing detects fall
            └── logs "fall detected"
                └── qemu_node2.log
                    └── run_assertions() parses log
                        └── regex match "fall[_ ]?detect"
                            └── assertion PASS
```

---

## 风险、边界与改进建议

### 1. 关键风险

| 风险 | 描述 | 概率 | 缓解 |
|------|------|------|------|
| 跌倒检测假阴性 | 相位跳跃未被识别 | 中 | 调整阈值，增加日志 |
| 帧率波动 | 60s 内帧率不稳定 | 低 | 取平均或中位数 |
| TDM 冲突 | 时隙分配错误 | 低 | 自动分配验证 |
| 协调器过载 | 处理 2 个传感器数据 | 低 | edge_tier=2 分担 |

### 2. 边界条件

- **最小测试时长**: 需要足够时间触发跌倒 (70% 点)
  - 跌倒触发时间: 60s × 70% = 42s
  - 最短 practical 时长: ~30s (跌倒 at 21s)
- **传感器数量**: 2 个是星型拓扑的常见配置
- **信道**: 统一信道 6，避免切换干扰

### 3. 改进建议

1. **跌倒检测增强**:
```yaml
# 扩展断言
assertions:
  - fall_detected_by_node_2:
      confidence_threshold: 0.8
      max_detection_delay_s: 5
```

2. **性能趋势分析**:
```python
# 记录帧率历史
frame_rate_history = []
for log in logs:
    rates = extract_fps_samples(log)
    frame_rate_history.append(rates)

# 检查帧率稳定性
assert_frame_rate_stable(history, max_variance=0.2)
```

3. **多跌倒源测试**:
```yaml
nodes:
  - role: sensor
    node_id: 1
    scenario: 3  # Fall
  - role: sensor
    node_id: 2
    scenario: 3  # Fall

assertions:
  - fall_detected_by_any: [1, 2]
  - fall_detected_by_all: [1, 2]  # 更严格
```

### 4. 作为基准的扩展

| 变体 | 修改 | 用途 |
|------|------|------|
| `standard_fast` | duration_s: 30 | 快速回归 |
| `standard_slow` | duration_s: 120 | 稳定性测试 |
| `standard_5node` | +2 sensors | 扩展性测试 |
| `standard_channel_sweep` | scenario: 5 | 信道测试 |

---

## 附录: ADR-062 中的标准配置引用

```yaml
# 来自 docs/adr/ADR-062-qemu-swarm-configurator.md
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

  - role: sensor
    node_id: 2
    scenario: 3
    channel: 6
    tdm_slot: 2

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

**文档与实际配置的对应**:
- ADR-062 中的示例与 `standard.yaml` 基本一致
- `name` 字段不同 ("3-sensor-star" vs "standard")
- 这是有意的设计，standard.yaml 是 ADR-062 的具体实现
