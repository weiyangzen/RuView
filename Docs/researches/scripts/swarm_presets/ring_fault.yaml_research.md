# ring_fault.yaml 深度研究文档

## 文件基本信息

- **文件路径**: `scripts/swarm_presets/ring_fault.yaml`
- **文件大小**: 663 bytes
- **所属模块**: QEMU Swarm Configurator (ADR-062)
- **用途**: 环形拓扑故障注入测试预设

---

## 场景与职责

### 核心场景
`ring_fault.yaml` 是 RuView 系统的 **容错测试 (Fault Tolerance Test)** 配置，用于验证系统在环形网络拓扑下的行为。环形拓扑提供了路径冗余，当单点故障发生时，数据可以通过环的另一侧绕行。虽然当前配置未包含实际的故障注入代码，但为未来的故障恢复测试奠定了基础。

### 具体职责
1. **环形拓扑验证**: 4 节点环形连接，测试双向通信能力
2. **冗余路径基础**: 为故障恢复测试提供网络基础
3. **边界场景测试**: 测试环形网络特有的广播/组播行为
4. **时序同步测试**: 环形拓扑对时钟同步更敏感
5. **与 Line 拓扑对比**: 验证环形相比线性的优势

---

## 功能点目的

### 1. Swarm 全局配置

```yaml
swarm:
  name: ring-fault
  duration_s: 75
  topology: ring
  aggregator_port: 5005
```

| 字段 | 值 | 目的 |
|------|-----|------|
| `name` | `ring-fault` | 环形故障测试标识 |
| `duration_s` | 75 | 较长时长，预留故障注入窗口 |
| `topology` | `ring` | 环形拓扑，提供冗余路径 |
| `aggregator_port` | 5005 | 标准聚合端口 |

### 2. 4 节点环形角色配置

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
    scenario: 1
    channel: 6
    tdm_slot: 1

  - role: sensor
    node_id: 2
    scenario: 2
    channel: 6
    tdm_slot: 2

  - role: sensor
    node_id: 3
    scenario: 3
    channel: 6
    tdm_slot: 3
```

**角色分布分析**:

| 节点 | role | scenario | 功能 |
|------|------|----------|------|
| 0 | coordinator | 0 (Empty) | 中心协调 + 网关 |
| 1 | sensor | 1 (Static) | 静态人物检测 |
| 2 | sensor | 2 (Walking) | 行走人物检测 |
| 3 | sensor | 3 (Fall) | 跌倒事件检测 |

**与 Line 拓扑的关键差异**:
- Coordinator 同时承担 Gateway 角色 (简化架构)
- 所有传感器直接连接到 Coordinator (通过环形)
- 场景 3 (Fall) 包含在传感器中，但断言未要求检测

### 3. 断言配置

```yaml
assertions:
  - all_nodes_boot
  - no_crashes
  - tdm_no_collision
  - all_nodes_produce_frames
  - coordinator_receives_from_all
  - no_heap_errors
  - max_boot_time_s: 12
```

**与 line_relay 对比**:

| 断言 | ring_fault | line_relay | 差异原因 |
|------|------------|------------|----------|
| `coordinator_receives_from_all` | **有** | 无 | 环形中协调器是中心 |
| `no_heap_errors` | **有** | 无 | 75s 长时运行需要内存检查 |
| `fall_detected` | 无 | 无 | 当前均未启用 |
| 时长 | 75s | 60s | 预留故障注入时间 |

---

## 具体技术实现

### 1. Ring 拓扑网络实现

**与 Line 拓扑的关键差异** (`scripts/qemu_swarm.py:423-451`):

```python
elif cfg.topology in ("line", "ring"):
    pairs = list(range(n - 1))  # [0, 1, 2] for 4 nodes
    
    if cfg.topology == "ring" and n > 2:
        pairs.append(n - 1)  # 额外 bridge: last <-> first
        # pairs 变为 [0, 1, 2, 3]
```

**Ring 拓扑网络图**:

```
┌─────────────────────────────────────────────────────────────────┐
│                      Ring 拓扑 (4 节点)                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                         ┌─────────┐                             │
│                         │ Node 0  │                             │
│                         │Coordina-│                             │
│                         │  tor    │                             │
│                         │(gateway)│                             │
│                         └───┬─┬───┘                             │
│                             │ │                                 │
│                    ┌────────┘ └────────┐                        │
│                    │                     │                        │
│              ┌─────▼─────┐         ┌─────▼─────┐                │
│              │  qemu-br0 │         │  qemu-br3 │                │
│              │ 10.0.1.x  │         │ 10.0.4.x  │                │
│              └─────┬─────┘         └─────┬─────┘                │
│                    │                     │                        │
│              ┌─────▼─────┐         ┌─────▼─────┐                │
│              │ Node 1    │         │ Node 3    │                │
│              │ (sensor)  │         │ (sensor)  │                │
│              │scenario=1 │         │scenario=3 │                │
│              └─────┬─────┘         └─────┬─────┘                │
│                    │                     │                        │
│              ┌─────▼─────┐         ┌─────▼─────┐                │
│              │  qemu-br1 │         │  qemu-br2 │                │
│              │ 10.0.2.x  │         │ 10.0.3.x  │                │
│              └─────┬─────┘         └─────┬─────┘                │
│                    │                     │                        │
│                    └──────────┬──────────┘                        │
│                               │                                  │
│                         ┌─────▼─────┐                             │
│                         │ Node 2    │                             │
│                         │ (sensor)  │                             │
│                         │scenario=2 │                             │
│                         └───────────┘                             │
│                                                                 │
│  网络特点:                                                       │
│  - 4 个 bridge (比 Line 多 1 个)                                  │
│  - Node 0 和 Node 3 直接连通 (br3)                                 │
│  - 任意两点间有 2 条路径                                          │
│  - 单点故障不会分割网络                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Bridge 连接矩阵**:

| Bridge | 左节点 | 右节点 | 网络段 | 作用 |
|--------|--------|--------|--------|------|
| qemu-br0 | Node 0 | Node 1 | 10.0.1.0/24 | 协调器-传感器1 |
| qemu-br1 | Node 1 | Node 2 | 10.0.2.0/24 | 传感器1-传感器2 |
| qemu-br2 | Node 2 | Node 3 | 10.0.3.0/24 | 传感器2-传感器3 |
| qemu-br3 | Node 3 | Node 0 | 10.0.4.0/24 | 传感器3-协调器 (冗余) |

### 2. 冗余路径分析

**Node 1 到 Node 0 的两条路径**:

```
路径 1 (短): Node 1 ──br0──► Node 0
               (1 跳)

路径 2 (长): Node 1 ──br1──► Node 2 ──br2──► Node 3 ──br3──► Node 0
               (3 跳)
```

**故障恢复场景** (假设实现):

```
故障前: 所有数据走短路径
        Node 1 ──br0──► Node 0

br0 故障后: 自动切换到长路径
        Node 1 ──br1──► Node 2 ──br2──► Node 3 ──br3──► Node 0

恢复时间: 取决于路由协议收敛时间 (通常 < 1s)
```

### 3. 当前配置与故障注入的 gap

**当前状态**:
- 配置名称为 `ring-fault`
- 但断言中 **无故障相关检查**
- 注释说明 "Ring topology with fault injection" 但实现缺失

**缺失的故障注入组件**:

```python
# 建议添加的故障注入代码 (当前不存在)
def inject_fault(node_id, fault_type):
    if fault_type == "network_partition":
        # 断开节点的 TAP 接口
        tap = f"tap{node_id}"
        _run_ip(["link", "set", tap, "down"])
    elif fault_type == "packet_loss":
        # 使用 tc 模拟丢包
        subprocess.run(["tc", "qdisc", "add", ...])
    elif fault_type == "high_latency":
        # 使用 tc 模拟延迟
        subprocess.run(["tc", "qdisc", "add", ...])
```

**相关脚本**:
- `scripts/inject_fault.py`: 存在但主要用于硬件测试
- `scripts/qemu-chaos-test.sh`: 混沌测试脚本，可能相关

---

## 关键代码路径与文件引用

### Ring 拓扑创建流程

```
setup_network(cfg, net_state)
    └── cfg.topology == "ring"
        ├── n = 4
        ├── pairs = [0, 1, 2]  # line 的基础
        ├── pairs.append(3)    # ring 额外添加: 3 (last <-> first)
        │   └── pairs = [0, 1, 2, 3]
        │
        ├── pair_idx=0: left=0, right=1  (同 line)
        ├── pair_idx=1: left=1, right=2  (同 line)
        ├── pair_idx=2: left=2, right=3  (同 line)
        │
        └── pair_idx=3: left=3, right=0  (ring 特有!)
            ├── br = "qemu-br3"
            ├── _run_ip(["addr", "add", "10.0.4.1/24", "dev", br])
            ├── tap-l3-b3: Node 3 的接口
            └── tap-r0-b3: Node 0 的接口 (第二个接口!)
```

### Node 0 (Coordinator) 的多接口

```python
# Node 0 需要两个 TAP 接口:
# - tap-r0-b0: 连接到 Node 1
# - tap-r0-b3: 连接到 Node 3 (环形闭合)

node_net_args[0] = [
    "-nic", "tap,ifname=tap-r0-b0,script=no,downscript=no,mac=52:54:00:03:00:00",
    "-nic", "tap,ifname=tap-r0-b3,script=no,downscript=no,mac=52:54:00:03:03:00",
]
```

### 关键文件引用

| 文件 | 作用 |
|------|------|
| `scripts/qemu_swarm.py:423-451` | Line/Ring 拓扑网络实现 |
| `scripts/inject_fault.py` | 故障注入工具 (独立脚本) |
| `scripts/qemu-chaos-test.sh` | 混沌测试入口 |
| `docs/adr/ADR-062-qemu-swarm-configurator.md` | 架构设计文档 |

---

## 依赖与外部交互

### 1. 路由协议依赖

**环形网络需要的路由功能**:

| 功能 | 需求 | 当前状态 |
|------|------|----------|
| 最短路径优先 | OSPF/RIP 或静态路由 | 未明确 |
| 环路避免 | STP 或 TTL | 依赖 IP TTL |
| 故障检测 | Keepalive/Heartbeat | 未实现 |
| 快速收敛 | < 1s | 未测试 |

### 2. 故障注入工具链

```
建议的故障注入架构:

qemu_swarm.py (orchestrator)
    └── FaultInjector 类 (新增)
        ├── network_partition(node_id)
        │   └── ip link set tapX down
        ├── packet_loss(node_id, percent)
        │   └── tc qdisc add dev tapX netem loss X%
        ├── latency_injection(node_id, ms)
        │   └── tc qdisc add dev tapX netem delay Xms
        └── cpu_stress(node_id, percent)
            └── cgroup 或 QEMU 内置限制
```

### 3. 与 chaos 测试的关系

```bash
# qemu-chaos-test.sh 可能调用 ring_fault.yaml
scripts/qemu-chaos-test.sh
    └── 随机选择故障类型
        ├── 网络分区
        ├── 节点崩溃
        ├── 高延迟
        └── 包损坏
```

---

## 风险、边界与改进建议

### 1. 关键风险

| 风险 | 描述 | 概率 | 影响 |
|------|------|------|------|
| 环路风暴 | 广播包在环中无限循环 | 中 | 网络瘫痪 |
| 路由震荡 | 故障时路由频繁切换 | 低 | 不稳定 |
| 配置名不符 | 名为 fault 但无故障注入 | 高 | 误导用户 |
| 测试覆盖不足 | 仅 4 节点，无法验证大规模环 | 中 | 局限性 |

### 2. 边界条件

- **最小环大小**: 3 节点 (三角形)
- **当前环大小**: 4 节点
- **最大 practical 环**: 受限于广播域大小
- **故障恢复时间**: 未定义基准

### 3. 改进建议

1. **实现故障注入**:
```yaml
# 扩展 ring_fault.yaml
fault_injection:
  enabled: true
  schedule:
    - at: 30s
      action: partition_node_1
      duration: 10s
    - at: 50s
      action: recover
      
assertions:
  - network_partition_recovery:
      max_recovery_time_s: 5
```

2. **添加环路避免**:
```python
# 在 setup_network 中启用 STP
def setup_network(cfg, net_state):
    if cfg.topology == "ring":
        for br in net.bridges:
            _run_ip(["link", "set", br, "type", "bridge"])
            # 启用 STP
            subprocess.run(["brctl", "stp", br, "on"])
```

3. **集成现有 chaos 测试**:
```python
# qemu_swarm.py 添加 chaos 模式
if args.chaos:
    from inject_fault import FaultInjector
    injector = FaultInjector(net_state)
    injector.schedule_random_faults(cfg.duration_s)
```

4. **重命名或拆分**:
```bash
# 方案 A: 重命名为 ring_basic.yaml
mv ring_fault.yaml ring_basic.yaml

# 方案 B: 创建新的 ring_fault_injection.yaml
cat > ring_fault_injection.yaml << 'EOF'
# 包含实际故障注入的配置
EOF
```

### 4. 与相关预设对比

| 预设 | 拓扑 | 节点 | 故障注入 | 适用阶段 |
|------|------|------|----------|----------|
| `line_relay` | Line | 4 | 无 | 基础中继测试 |
| `ring_fault` | Ring | 4 | **无(当前)** | 基础环形测试 |
| `ring_fault_injected` | Ring | 4 | 有 (建议) | 容错测试 |
| `large_mesh` | Mesh | 6 | 无 | 规模测试 |

---

## 附录: 故障注入实现参考

### 基于 tc 的网络故障模拟

```bash
# 延迟注入 (100ms)
sudo tc qdisc add dev tap1 root netem delay 100ms

# 丢包 (10%)
sudo tc qdisc add dev tap1 root netem loss 10%

# 包损坏 (0.1%)
sudo tc qdisc add dev tap1 root netem corrupt 0.1%

# 带宽限制 (1Mbps)
sudo tc qdisc add dev tap1 root tbf rate 1mbit burst 32kbit latency 400ms

# 清除规则
sudo tc qdisc del dev tap1 root
```

### 基于 iproute2 的网络分区

```bash
# 断开节点 1
sudo ip link set tap1 down
sleep 10
sudo ip link set tap1 up
```

### Python 集成示例

```python
class FaultInjector:
    def __init__(self, net_state):
        self.net_state = net_state
        self.faults = []
    
    def inject_latency(self, node_id, latency_ms):
        tap = f"tap{node_id}"
        subprocess.run([
            "tc", "qdisc", "add", "dev", tap, 
            "root", "netem", "delay", f"{latency_ms}ms"
        ])
        self.faults.append((node_id, "latency"))
    
    def clear_all(self):
        for node_id, fault_type in self.faults:
            tap = f"tap{node_id}"
            subprocess.run(["tc", "qdisc", "del", "dev", tap, "root"])
```
