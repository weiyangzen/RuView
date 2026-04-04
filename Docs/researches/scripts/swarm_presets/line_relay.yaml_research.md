# line_relay.yaml 深度研究文档

## 文件基本信息

- **文件路径**: `scripts/swarm_presets/line_relay.yaml`
- **文件大小**: 616 bytes
- **所属模块**: QEMU Swarm Configurator (ADR-062)
- **用途**: 多跳中继链测试预设

---

## 场景与职责

### 核心场景
`line_relay.yaml` 设计用于测试 **多跳中继 (Multi-hop Relay)** 网络场景，模拟真实部署中传感器数据需要通过中间节点转发才能到达网关的情况。这是物联网和边缘计算中常见的网络拓扑，特别适用于大范围覆盖但节点间无法直接通信的场景。

### 具体职责
1. **多跳路由验证**: 验证数据从 sensor → coordinator → gateway 的转发路径
2. **链式拓扑测试**: 4 节点线性链，测试逐跳转发行为
3. **角色分离**: gateway 与 coordinator 分离，测试分层架构
4. **中继延迟测量**: 验证多跳引入的延迟在可接受范围
5. **链路故障模拟基础**: 为未来的分区/故障恢复测试提供基础

---

## 功能点目的

### 1. Swarm 全局配置

```yaml
swarm:
  name: line-relay
  duration_s: 60
  topology: line
  aggregator_port: 5005
```

| 字段 | 值 | 目的 |
|------|-----|------|
| `name` | `line-relay` | 线性中继测试标识 |
| `duration_s` | 60 | 中等时长，平衡覆盖与效率 |
| `topology` | `line` | 线性链式拓扑 |
| `aggregator_port` | 5005 | 标准聚合端口 |

### 2. 4 节点链式角色配置

```yaml
nodes:
  - role: gateway      # 节点 0: 网关，连接外部网络
    node_id: 0
    scenario: 0
    channel: 6
    edge_tier: 2
    is_gateway: true

  - role: coordinator  # 节点 1: 协调器，汇聚传感器数据
    node_id: 1
    scenario: 0
    channel: 6
    edge_tier: 1

  - role: sensor       # 节点 2: 传感器，数据源
    node_id: 2
    scenario: 2        # 行走场景
    channel: 6
    tdm_slot: 2

  - role: sensor       # 节点 3: 传感器，数据源
    node_id: 3
    scenario: 1        # 静态场景
    channel: 6
    tdm_slot: 3
```

**角色架构分析**:

```
┌─────────────────────────────────────────────────────────────────┐
│                        网络分层架构                              │
├─────────────────────────────────────────────────────────────────┤
│  Layer 3: Gateway (Node 0)                                      │
│  ├─ role: gateway                                               │
│  ├─ edge_tier: 2 (完整处理)                                      │
│  ├─ is_gateway: true                                            │
│  └─ 职责: 连接外部聚合器，最终数据出口                              │
├─────────────────────────────────────────────────────────────────┤
│  Layer 2: Coordinator (Node 1)                                  │
│  ├─ role: coordinator                                           │
│  ├─ edge_tier: 1 (基础处理)                                      │
│  └─ 职责: 汇聚传感器数据，转发到网关                               │
├─────────────────────────────────────────────────────────────────┤
│  Layer 1: Sensors (Node 2, 3)                                   │
│  ├─ role: sensor                                                │
│  ├─ scenario: 1, 2 (静态/行走)                                   │
│  ├─ tdm_slot: 2, 3                                              │
│  └─ 职责: 数据采集，发送到协调器                                  │
└─────────────────────────────────────────────────────────────────┘
```

**数据流向**:
```
Sensor 3 (scenario 1) ──┐
                        ├──► Coordinator 1 ──► Gateway 0 ──► Host Aggregator
Sensor 2 (scenario 2) ──┘         ↑
                                  │
                            (edge_tier=1 处理)
```

### 3. 断言配置

```yaml
assertions:
  - all_nodes_boot
  - no_crashes
  - tdm_no_collision
  - all_nodes_produce_frames
  - max_boot_time_s: 12
```

**与其他预设对比**:

| 断言 | line_relay | standard | 差异说明 |
|------|------------|----------|----------|
| `coordinator_receives_from_all` | **无** | 有 | 协调器非最终汇聚点 |
| `fall_detected` | 无 | 有 | 不测试特定功能 |
| `frame_rate_above` | 无 | 15Hz | 中继可能降速，不强制 |
| `max_boot_time_s` | 12s | 10s | 链式启动更慢 |

---

## 具体技术实现

### 1. Line 拓扑网络实现

**拓扑结构** (`scripts/qemu_swarm.py:423-451`):

```python
elif cfg.topology in ("line", "ring"):
    # Chain of bridges: br_i connects node_i <-> node_(i+1)
    pairs = list(range(n - 1))  # [0, 1, 2] for 4 nodes
    
    for pair_idx in range(len(pairs)):
        left_idx = pairs[pair_idx]      # 0, 1, 2
        right_idx = (pairs[pair_idx] + 1) % n  # 1, 2, 3
        
        left_node = cfg.nodes[left_idx]
        right_node = cfg.nodes[right_idx]
        
        br = f"qemu-br{pair_idx}"  # qemu-br0, qemu-br1, qemu-br2
        _run_ip(["link", "add", "name", br, "type", "bridge"])
        _run_ip(["addr", "add", f"10.0.{pair_idx + 1}.1/24", "dev", br])
```

**Line 拓扑网络图**:

```
┌─────────────────────────────────────────────────────────────────┐
│                      Line 拓扑 (4 节点)                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────┐      ┌─────────┐      ┌─────────┐      ┌─────────┐│
│  │ Node 0  │◄────►│ Node 1  │◄────►│ Node 2  │◄────►│ Node 3  ││
│  │ Gateway │      │Coordina-│      │ Sensor  │      │ Sensor  ││
│  │         │      │  tor    │      │ (walk)  │      │(static) ││
│  └────┬────┘      └────┬────┘      └─────────┘      └─────────┘│
│       │                │                                       │
│       │                │                                       │
│  ┌────▼────┐      ┌────▼────┐                                  │
│  │qemu-br0 │      │qemu-br1 │      ┌─────────┐                 │
│  │10.0.1.x │      │10.0.2.x │      │qemu-br2 │                 │
│  └─────────┘      └─────────┘      │10.0.3.x │                 │
│                                    └─────────┘                 │
│                                                                 │
│  网络分段:                                                        │
│  - br0: Node 0 <-> Node 1 (网关到协调器)                          │
│  - br1: Node 1 <-> Node 2 (协调器到传感器2)                        │
│  - br2: Node 2 <-> Node 3 (传感器2到传感器3)                        │
│                                                                 │
│  注意: Node 0 和 Node 3 不直接连通!                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**TAP 接口命名规则**:

| Bridge | 左节点 | 右节点 | TAP 命名 |
|--------|--------|--------|----------|
| qemu-br0 | Node 0 | Node 1 | tap-l0-b0, tap-r1-b0 |
| qemu-br1 | Node 1 | Node 2 | tap-l1-b1, tap-r2-b1 |
| qemu-br2 | Node 2 | Node 3 | tap-l2-b2, tap-r3-b2 |

### 2. 多跳数据转发机制

**假设的路由路径**:

```
Sensor 3 (Node 3) 发送数据:
    └── 广播到 qemu-br2 (Node 2 和 Node 3 共享)
        └── Node 2 接收到 (但 Node 2 是 sensor，不转发)
        └── 需要显式路由到 Node 1
            └── Node 1 在 qemu-br1 上接收
                └── Node 1 (coordinator) 处理并转发
                    └── 发送到 qemu-br0
                        └── Node 0 (gateway) 接收
                            └── 转发到 Host Aggregator
```

**实际实现依赖**:
- 固件需要实现路由表或默认网关配置
- coordinator 需要启用 IP 转发功能
- gateway 需要配置 NAT 或代理

### 3. 角色特定 NVS 配置

**Gateway (Node 0)**:
```
node_id=0
target_ip=10.0.0.1       # 主机聚合器 IP
edge_tier=2
is_gateway=1
```

**Coordinator (Node 1)**:
```
node_id=1
target_ip=10.0.1.1       # 指向 Gateway
tdm_slot=0               # Coordinator 通常不发送
edge_tier=1
```

**Sensor (Node 2, 3)**:
```
node_id=2/3
target_ip=10.0.2.1       # 指向 Coordinator
tdm_slot=2/3
scenario=2/1
```

---

## 关键代码路径与文件引用

### Line 拓扑创建流程

```
setup_network(cfg, net_state)
    └── cfg.topology == "line"
        ├── n = 4
        ├── pairs = [0, 1, 2]  # n-1 个 bridge
        │
        ├── pair_idx=0: left=0, right=1
        │   ├── br = "qemu-br0"
        │   ├── _run_ip(["link", "add", "name", br, "type", "bridge"])
        │   ├── _run_ip(["addr", "add", "10.0.1.1/24", "dev", br])
        │   ├── tap-l0-b0: Node 0 的接口
        │   └── tap-r1-b0: Node 1 的接口
        │
        ├── pair_idx=1: left=1, right=2
        │   ├── br = "qemu-br1"
        │   ├── _run_ip(["addr", "add", "10.0.2.1/24", "dev", br])
        │   ├── tap-l1-b1: Node 1 的接口 (第二个接口!)
        │   └── tap-r2-b1: Node 2 的接口
        │
        └── pair_idx=2: left=2, right=3
            ├── br = "qemu-br2"
            ├── _run_ip(["addr", "add", "10.0.3.1/24", "dev", br])
            ├── tap-l2-b2: Node 2 的接口 (第二个接口!)
            └── tap-r3-b2: Node 3 的接口
```

### 多接口节点配置

**Node 1 (Coordinator) 的特殊性**:
```python
# Node 1 需要两个 TAP 接口:
# - tap-r1-b0: 连接到 Node 0 (Gateway)
# - tap-l1-b1: 连接到 Node 2 (Sensor)

node_net_args[1] = [
    "-nic", "tap,ifname=tap-r1-b0,script=no,downscript=no,mac=52:54:00:03:00:01",
    "-nic", "tap,ifname=tap-l1-b1,script=no,downscript=no,mac=52:54:00:03:01:01",
]
```

### 关键文件引用

| 文件 | 作用 |
|------|------|
| `scripts/qemu_swarm.py:423-451` | Line/Ring 拓扑网络实现 |
| `firmware/esp32-csi-node/main/network_manager.c` | 固件网络管理 |
| `firmware/esp32-csi-node/main/routing_table.c` | 路由表实现 (假设) |
| `firmware/esp32-csi-node/main/udp_client.c` | UDP 数据发送 |

---

## 依赖与外部交互

### 1. 网络路由依赖

**需要固件支持的功能**:

| 功能 | 依赖组件 | 配置 |
|------|----------|------|
| 默认网关 | LwIP 栈 | gateway 字段 in NVS |
| IP 转发 | 内核转发 | CONFIG_IP_FORWARD=y |
| 路由表 | 静态路由 | 目标网络 -> 下一跳 |

**IP 地址规划**:

| 节点 | 角色 | 网络段 | IP 范围 |
|------|------|--------|---------|
| 0 | Gateway | 10.0.1.0/24 | 10.0.1.2 |
| 1 | Coordinator | 10.0.1.0/24, 10.0.2.0/24 | 10.0.1.3, 10.0.2.2 |
| 2 | Sensor | 10.0.2.0/24, 10.0.3.0/24 | 10.0.2.3, 10.0.3.2 |
| 3 | Sensor | 10.0.3.0/24 | 10.0.3.3 |

### 2. 固件角色行为依赖

```
Gateway 行为:
  - 接收来自 Coordinator 的数据
  - 转发到 Host Aggregator (10.0.0.1:5005)
  - 可能执行 NAT 转换

Coordinator 行为:
  - 接收来自 Sensors 的数据
  - 本地处理 (edge_tier=1)
  - 转发到 Gateway

Sensor 行为:
  - 生成 CSI 数据
  - 发送到 Coordinator (默认网关)
```

---

## 风险、边界与改进建议

### 1. 关键风险

| 风险 | 描述 | 概率 | 影响 |
|------|------|------|------|
| 路由未配置 | 固件缺乏多跳路由支持 | 高 | 数据无法到达网关 |
| 单点故障 | Node 1 故障导致网络分割 | 中 | 部分传感器失联 |
| 延迟累积 | 每跳引入额外延迟 | 高 | 实时性下降 |
| 配置复杂 | 多网络段配置容易出错 | 中 | 测试不稳定 |

### 2. 边界条件

- **最大跳数**: 当前 3 跳 (Sensor -> Coordinator -> Gateway)
- **延迟预算**: 每跳约 1-5ms (估计)
- **MTU 限制**: 跨 bridge 可能产生分片
- **广播域**: 每个 bridge 是独立广播域

### 3. 改进建议

1. **自动路由配置**:
```python
# 在 provision_node 中自动计算路由
def calculate_routes(node, topology):
    if topology == "line":
        return {
            "default_gateway": f"10.0.{node.node_id}.1",
            "routes": generate_upstream_routes(node)
        }
```

2. **健康检查增强**:
```yaml
assertions:
  # 新增: 验证端到端连通性
  - end_to_end_reachability:
      from: node_3
      to: aggregator
      max_hops: 3
      max_latency_ms: 50
```

3. **故障注入测试**:
```yaml
# 扩展 line_relay 为故障恢复测试
line_fault_injection:
  phases:
    - duration: 20s
      action: normal
    - duration: 10s
      action: kill_node_1  # 测试协调器故障
    - duration: 30s
      action: recover
```

4. **可视化支持**:
```python
# 生成网络拓扑图
swarm_topology_graph:
  format: dot
  output: line_relay_topology.dot
```

### 4. 与 Ring 拓扑对比

| 特性 | Line | Ring | 说明 |
|------|------|------|------|
| 跳数 (n=4) | 3 | 2 (平均) | Ring 有冗余路径 |
| 单点故障 | 是 | 否 | Ring 更容错 |
| 配置复杂度 | 低 | 高 | Line 更简单 |
| 测试重点 | 中继 | 冗余 | 不同验证目标 |
| 适用场景 | 走廊/管道 | 环形空间 | 物理布局匹配 |

---

## 附录: 多跳延迟估算

```
理论延迟组成:
├── 生成延迟: ~1ms (mock_csi 定时器间隔)
├── 处理延迟: ~0.1ms (edge_processing)
├── 传输延迟: ~0.01ms (TAP 虚拟网络)
├── 队列延迟: ~0-5ms (取决于负载)
└── 转发延迟: ~0.1ms (per hop)

总延迟估算 (3 跳):
1ms + 0.1ms + 0.01ms + 2ms + 0.2ms ≈ 3.3ms

对比直接连接 (Star):
1ms + 0.1ms + 0.01ms + 1ms ≈ 2.1ms

多跳开销: ~1.2ms (可接受)
```
