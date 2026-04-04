# large_mesh.yaml 深度研究文档

## 文件基本信息

- **文件路径**: `scripts/swarm_presets/large_mesh.yaml`
- **文件大小**: 857 bytes
- **所属模块**: QEMU Swarm Configurator (ADR-062)
- **用途**: 大规模 Mesh 拓扑压力测试预设

---

## 场景与职责

### 核心场景
`large_mesh.yaml` 是 RuView 系统的 **规模压力测试 (Scale Test)** 配置，用于验证系统在节点数量增加时的表现。6 个节点全连接的 Mesh 拓扑模拟高密度部署场景，测试系统的可扩展性、网络拥塞处理能力和资源管理。

### 具体职责
1. **规模验证**: 6 节点全连接，验证系统最大 practical 节点数
2. **Mesh 拓扑测试**: 所有节点互相可见，测试广播/组播行为
3. **多场景并发**: 6 种不同场景同时运行，最大化异构性
4. **资源压力测试**: 验证内存、CPU、网络在高负载下的稳定性
5. **TDM 大规模验证**: 6 个 TDM 时隙无冲突验证

---

## 功能点目的

### 1. Swarm 全局配置

```yaml
swarm:
  name: large-mesh
  duration_s: 90
  topology: mesh
  aggregator_port: 5005
```

| 字段 | 值 | 目的 |
|------|-----|------|
| `name` | `large-mesh` | 大规模 Mesh 测试标识 |
| `duration_s` | 90 | 充足时间观察长期稳定性 |
| `topology` | `mesh` | 全连接拓扑，所有节点互通 |
| `aggregator_port` | 5005 | 标准聚合端口 |

### 2. 6 节点完整配置矩阵

| 节点 | role | node_id | scenario | channel | tdm_slot | edge_tier | is_gateway | 场景描述 |
|------|------|---------|----------|---------|----------|-----------|------------|----------|
| 0 | coordinator | 0 | 0 | 6 | 0 | 2 | true | 空房间 + 网关 |
| 1 | sensor | 1 | 1 | 6 | 1 | - | - | 静态人物 |
| 2 | sensor | 2 | 2 | 6 | 2 | - | - | 行走人物 |
| 3 | sensor | 3 | 3 | 6 | 3 | - | - | 跌倒事件 |
| 4 | sensor | 4 | 4 | 6 | 4 | - | - | 多人物 |
| 5 | sensor | 5 | 5 | 6 | 5 | - | - | 信道扫描 |

**场景覆盖度分析**:
- 覆盖 0-5 号场景 (6/10 种可用场景)
- 包含静态、动态、异常检测、多目标、信道扫描全类型
- 所有节点同信道 (6)，避免信道切换干扰

### 3. 断言配置分析

```yaml
assertions:
  - all_nodes_boot              # 6 节点全部启动
  - no_crashes                  # 无崩溃
  - tdm_no_collision            # 6 个 TDM 时隙无冲突
  - all_nodes_produce_frames    # 5 个传感器都产生帧
  - coordinator_receives_from_all  # 协调器接收所有数据
  - no_heap_errors              # 内存健康
  - frame_rate_above: 10        # 性能门槛 10Hz (低于其他预设)
  - max_boot_time_s: 15         # 启动时间放宽到 15 秒
```

**与其他预设对比**:

| 断言 | ci_matrix | standard | large_mesh | 差异原因 |
|------|-----------|----------|------------|----------|
| `frame_rate_above` | N/A | 15 Hz | **10 Hz** | 节点多，资源竞争 |
| `max_boot_time_s` | 10s | 10s | **15s** | 启动负载大 |
| `fall_detected` | N/A | 有 | 无 | 规模测试不关注特定功能 |
| `coordinator_receives_from_all` | N/A | 有 | 有 | 核心数据流验证 |

---

## 具体技术实现

### 1. Mesh 拓扑网络实现

**与 Star 拓扑的关键差异** (`scripts/qemu_swarm.py:370-388`):

```python
if cfg.topology == "mesh":
    # Single bridge, all nodes attached
    br = "qemu-sw0"
    _run_ip(["link", "add", "name", br, "type", "bridge"])
    _run_ip(["addr", "add", "10.0.0.1/24", "dev", br])
    _run_ip(["link", "set", br, "up"])
    
    for node in cfg.nodes:
        tap = f"tap{node.node_id}"
        mac = f"52:54:00:00:00:{node.node_id:02x}"
        _run_ip(["tuntap", "add", "dev", tap, "mode", "tap"])
        _run_ip(["link", "set", tap, "master", br])
        _run_ip(["link", "set", tap, "up"])
```

**网络拓扑对比**:

```
Star 拓扑 (standard.yaml):
                    ┌─────────────┐
                    │ Coordinator │
                    └──────┬──────┘
           ┌───────────────┼───────────────┐
           │               │               │
      ┌────▼────┐     ┌────▼────┐    ┌────▼────┐
      │ Sensor1 │     │ Sensor2 │    │ Sensor3 │
      └─────────┘     └─────────┘    └─────────┘
      (独立 bridge  per sensor)

Mesh 拓扑 (large_mesh.yaml):
      ┌─────────┐     ┌─────────┐    ┌─────────┐
      │ Node 0  │◄───►│ Node 1  │◄──►│ Node 2  │
      │(coord)  │     │(sensor) │    │(sensor) │
      └────┬────┘     └────┬────┘    └────┬────┘
           │               │              │
           └───────────────┼──────────────┘
           ┌───────────────┼──────────────┐
           │               │              │
      ┌────▼────┐     ┌────▼────┐   ┌────▼────┐
      │ Node 3  │◄───►│ Node 4  │◄─►│ Node 5  │
      │(sensor) │     │(sensor) │   │(sensor) │
      └─────────┘     └─────────┘   └─────────┘
      
      (单一 bridge: qemu-sw0, 所有节点互通)
```

### 2. TDM 时隙分配机制

**自动分配逻辑** (`scripts/qemu_swarm.py:168-171`):

```python
# Auto-assign TDM slots if not set
for i, n in enumerate(nodes):
    if n.tdm_slot is None:
        n.tdm_slot = i
```

**large_mesh 的 TDM 分配**:

| node_id | tdm_slot | 说明 |
|---------|----------|------|
| 0 | 0 | Coordinator，时隙 0 |
| 1 | 1 | Sensor 1，时隙 1 |
| 2 | 2 | Sensor 2，时隙 2 |
| 3 | 3 | Sensor 3，时隙 3 |
| 4 | 4 | Sensor 4，时隙 4 |
| 5 | 5 | Sensor 5，时隙 5 |

**TDM 冲突检测** (`scripts/qemu_swarm.py:615-627`):

```python
def assert_tdm_no_collision(logs):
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
    
    collisions = {s: nids for s, nids in slot_map.items() if len(nids) > 1}
```

### 3. 多人物场景实现 (Scenario 4)

**双人物信号叠加** (`firmware/esp32-csi-node/main/mock_csi.c:336-379`):

```c
static void gen_multi_person(uint8_t *iq_buf, uint8_t *channel, int8_t *rssi)
{
    // 两个人物独立运动
    s_state.person_x  += s_state.person_speed * dt;
    s_state.person2_x += s_state.person2_speed * dt;
    
    // 信号叠加
    for (int k = 0; k < MOCK_N_SUBCARRIERS; k++) {
        float d1 = (float)k - s_state.person_x * scale;
        float d2 = (float)k - s_state.person2_x * scale;
        
        float g1 = expf(-(d1 * d1) / (2.0f * PERSON_SIGMA * PERSON_SIGMA));
        float g2 = expf(-(d2 * d2) / (2.0f * PERSON_SIGMA * PERSON_SIGMA));
        
        // 幅度叠加
        float amp = A_BASE + A_PERSON * g1 + (A_PERSON * 0.7f) * g2;
        
        // 相位叠加
        float phase = base + phase1 * g1 + phase2 * g2;
    }
}
```

### 4. 性能断言降级原理

**帧率计算** (`scripts/qemu_swarm.py:670-692`):

```python
elif assert_name == "frame_rate_above":
    min_rate = int(assert_param) if assert_param else 10
    # ...
    for nl in logs:
        m = re.search(r"frame[_ ]?rate[=: ]+([\d.]+)", log, re.IGNORECASE)
        if m:
            rate = float(m.group(1))
            if rate < min_rate:
                all_ok = False
```

**large_mesh 降级原因**:
1. 6 个 QEMU 实例共享主机 CPU
2. 协调器需要处理 5 倍的数据量
3. 网络缓冲区可能产生背压
4. 日志写入 I/O 竞争

---

## 关键代码路径与文件引用

### Mesh 拓扑创建完整流程

```
SwarmOrchestrator.run()
    └── setup_network(cfg, net_state)
        └── cfg.topology == "mesh"
            ├── _run_ip(["link", "add", "name", "qemu-sw0", "type", "bridge"])
            ├── _run_ip(["addr", "add", "10.0.0.1/24", "dev", "qemu-sw0"])
            ├── _run_ip(["link", "set", "qemu-sw0", "up"])
            │
            ├── for node in cfg.nodes (6 iterations):
            │   ├── tap = f"tap{node.node_id}"  # tap0, tap1, ... tap5
            │   ├── mac = f"52:54:00:00:00:{node.node_id:02x}"
            │   ├── _run_ip(["tuntap", "add", "dev", tap, "mode", "tap"])
            │   ├── _run_ip(["link", "set", tap, "master", "qemu-sw0"])
            │   └── _run_ip(["link", "set", tap, "up"])
            │
            └── return node_net_args
                └── {0: ["-nic", "tap,ifname=tap0,..."], 
                     1: ["-nic", "tap,ifname=tap1,..."],
                     ...}
```

### 6 节点资源消耗估算

| 资源 | 单节点 | 6 节点总计 | 备注 |
|------|--------|------------|------|
| RAM | ~150MB | ~900MB | QEMU 内存分配 |
| CPU | ~10% | ~60% | 单核估算 |
| 网络接口 | 1 TAP | 6 TAP + 1 bridge | Linux 网络栈 |
| 日志文件 | ~500KB | ~3MB | 90 秒运行 |
| 磁盘 (flash) | 4MB | 24MB | 每节点独立镜像 |

### 关键文件引用

| 文件 | 作用 |
|------|------|
| `scripts/qemu_swarm.py:370-388` | Mesh 拓扑网络设置 |
| `scripts/qemu_swarm.py:168-171` | TDM 时隙自动分配 |
| `firmware/esp32-csi-node/main/mock_csi.c:336-379` | 多人物场景生成 |
| `firmware/esp32-csi-node/main/tdm_scheduler.c` | TDM 调度器实现 |

---

## 依赖与外部交互

### 1. 系统资源依赖

| 资源 | 需求 | 检查 |
|------|------|------|
| RAM | >= 2GB | 运行时检查 |
| 磁盘 | >= 100MB | 日志和镜像存储 |
| CPU | >= 4 核 | 并行 QEMU 执行 |
| root | 需要 | TAP/bridge 创建 |

### 2. Linux 网络栈依赖

```bash
# Mesh 拓扑创建的网络对象
ip link add name qemu-sw0 type bridge
ip addr add 10.0.0.1/24 dev qemu-sw0

# 6 个 TAP 接口
for i in {0..5}; do
    ip tuntap add dev tap$i mode tap
    ip link set tap$i master qemu-sw0
done
```

### 3. 固件运行时依赖

```
# 每个节点的固件配置
CONFIG_CSI_MOCK_ENABLED=y
CONFIG_TDM_SLOT={node_id}      # 0-5
CONFIG_TDM_TOTAL_SLOTS=6
CONFIG_NODE_ID={node_id}
```

---

## 风险、边界与改进建议

### 1. 关键风险

| 风险 | 描述 | 概率 | 缓解措施 |
|------|------|------|----------|
| 资源耗尽 | 6 QEMU 实例耗尽 RAM | 中 | 监控系统内存，OOM 时自动降级 |
| 启动超时 | 15 秒不足以启动 6 节点 | 低 | 串行启动改为并行 |
| TDM 漂移 | 长期运行时钟漂移 | 中 | 定期同步机制 |
| 网络风暴 | Mesh 广播风暴 | 低 | 限制广播频率 |

### 2. 边界条件

- **最大节点数**: 6 个 (ADR-062 设计上限)
- **TDM 时隙上限**: 受固件实现限制 (通常 8-16)
- **网络带宽**: 桥接接口共享 1Gbps (理论)
- **日志缓冲区**: 无限制增长可能导致内存压力

### 3. 改进建议

1. **并行启动优化**:
```python
# 当前: 串行启动
for node in self.cfg.nodes:
    launch_node(node)  # 顺序执行

# 建议: 并行启动
from concurrent.futures import ThreadPoolExecutor
with ThreadPoolExecutor(max_workers=4) as executor:
    executor.map(launch_node, self.cfg.nodes)
```

2. **动态资源调整**:
```yaml
# 根据主机资源动态调整
adaptive:
  max_nodes: "${HOST_RAM_MB / 256}"
  duration_s: "${max(30, 90 - (n_nodes - 3) * 10)}"
```

3. **分层断言**:
```yaml
assertions:
  critical:  # 必须通过
    - all_nodes_boot
    - no_crashes
  performance:  # 可接受降级
    - frame_rate_above: "${10 if n_nodes > 4 else 15}"
```

4. **监控集成**:
```python
# 添加系统资源监控断言
assert_system_resources:
  max_memory_usage_mb: 1500
  max_cpu_percent: 80
```

### 4. 扩展测试建议

| 扩展方向 | 配置 | 目的 |
|----------|------|------|
| 8 节点测试 | 添加 node 6,7 | 验证硬上限 |
| 全场景覆盖 | scenario 6-9 | 测试边界场景 |
| 长时测试 | duration_s: 300 | 稳定性验证 |
| 故障注入 | 随机 kill 节点 | 容错测试 |

---

## 附录: Mesh vs Star 拓扑决策矩阵

| 维度 | Star | Mesh | 适用场景 |
|------|------|------|----------|
| 节点可见性 | 仅协调器可见 | 全员互通 | Mesh 适合 P2P |
| 网络复杂度 | O(n) bridges | O(1) bridge | Star 更易调试 |
| 协调器负载 | 高 (汇聚点) | 中 (可选) | Mesh 负载分散 |
| 故障隔离 | 好 (独立) | 差 (共享) | Star 更稳定 |
| 扩展性 | 受限于协调器 | 受限于广播域 | 各有上限 |
| 测试重点 | 数据汇聚 | 节点互通 | 不同验证目标 |
