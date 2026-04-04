# qemu_swarm.py 研究文档

## 场景与职责

`qemu_swarm.py` 是 RuView 项目中用于编排多节点 QEMU ESP32-S3 集群（Swarm）测试的 Python 脚本，实现 **ADR-062** 规范。该脚本支持从 YAML 配置启动多个 QEMU 实例，模拟复杂的网络拓扑（星型/网状/线型/环形），并执行集群级健康断言验证。

**核心职责：**
- 解析 YAML 集群配置（支持 preset 和自定义配置）
- 为每个节点生成独立的 NVS 配置和固件镜像
- 根据拓扑创建 Linux TAP/bridge 网络或回退到 SLIRP 用户模式网络
- 启动 Rust aggregator 聚合器接收节点数据
- 执行集群级断言验证（启动、崩溃、TDM 冲突、帧率等）
- 输出 JSON 格式的测试结果摘要

---

## 功能点目的

### 1. 多节点集群模拟
支持模拟从 2 节点到大规模集群（large_mesh.yaml 定义更多节点）的 ESP32-S3 网络，用于测试分布式 CSI 采集和聚合逻辑。

### 2. 灵活的网络拓扑
支持四种网络拓扑：
- **mesh**: 单桥接，所有节点互通
- **star**: 每传感器独立网桥，协调器连接所有网桥
- **line**: 链式连接，节点 i 只与 i+1 通信
- **ring**: 环形连接，首尾相连

### 3. 角色化节点配置
- **sensor**: 传感器节点，负责 CSI 数据采集
- **coordinator**: 协调器节点，聚合传感器数据
- **gateway**: 网关节点，兼具协调器功能并对外通信

### 4. 自动化健康断言
内置 10+ 种集群级断言：
- `all_nodes_boot` - 所有节点成功启动
- `no_crashes` - 无崩溃/异常
- `tdm_no_collision` - TDM 时隙无冲突
- `all_nodes_produce_frames` - 所有传感器产生数据帧
- `coordinator_receives_from_all` - 协调器接收所有传感器数据
- `frame_rate_above: N` - 帧率高于阈值
- `max_boot_time_s: N` - 启动时间限制

---

## 具体技术实现

### 关键流程

```
┌─────────────────────────────────────────────────────────────┐
│  1. 配置加载与验证                                           │
│     ─────────────────                                        │
│     - 加载 YAML 配置文件或 preset                            │
│     - 验证拓扑类型、角色、节点 ID 唯一性                     │
│     - 自动分配 TDM 时隙（若未指定）                          │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  2. 节点预配置 (per-node provisioning)                       │
│     ─────────────────────────────────                        │
│     - 调用 provision.py --dry-run 生成 NVS 二进制            │
│     - 复制基础固件镜像并注入 NVS 到 0x9000 偏移              │
│     - 生成 per-node flash image: qemu_flash_node{N}.bin      │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  3. 网络拓扑设置                                             │
│     ─────────────────                                        │
│     Linux + root: 创建 TAP 接口和 bridge                     │
│     其他: 回退到 SLIRP 用户模式网络                          │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  4. 启动 Aggregator                                          │
│     ─────────────────                                        │
│     cargo run -p wifi-densepose-hardware --bin aggregator    │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  5. 启动 QEMU 节点                                           │
│     ────────────────                                         │
│     并行启动所有节点，每个使用独立的 flash 镜像和网络配置    │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  6. 等待测试时长                                             │
│     ────────────────                                         │
│     sleep(duration_s)，支持 KeyboardInterrupt                │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  7. 停止节点并收集日志                                       │
│     ────────────────────────                                 │
│     - 终止 QEMU 进程                                         │
│     - 终止 aggregator                                        │
│     - 复制日志到输出目录                                     │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  8. 执行集群断言                                             │
│     ────────────────                                         │
│     分析所有节点日志，验证断言条件                           │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  9. 输出结果摘要                                             │
│     ────────────────                                         │
│     生成 swarm_summary.json                                  │
└─────────────────────────────────────────────────────────────┘
```

### 核心数据结构

**NodeConfig (dataclass):**
```python
@dataclass
class NodeConfig:
    role: str              # sensor/coordinator/gateway
    node_id: int           # 节点唯一标识
    scenario: int = 0      # 测试场景编号
    channel: int = 6       # WiFi 信道
    tdm_slot: Optional[int] = None  # TDM 时隙
    edge_tier: int = 0     # 边缘处理层级
    is_gateway: bool = False
    filter_mac: Optional[str] = None
```

**SwarmConfig (dataclass):**
```python
@dataclass
class SwarmConfig:
    name: str
    duration_s: int
    topology: str          # star/mesh/line/ring
    aggregator_port: int
    nodes: List[NodeConfig]
    assertions: List[Any]
```

**NetworkState (dataclass):**
```python
@dataclass
class NetworkState:
    bridges: List[str] = field(default_factory=list)
    taps: List[str] = field(default_factory=list)
    use_slirp: bool = False
```

### YAML 配置示例

```yaml
# Standard 3-node test
swarm:
  name: standard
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
  - frame_rate_above: 15
```

### 网络拓扑实现

**Mesh 拓扑：**
```python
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

**Star 拓扑：**
```python
# One bridge per sensor; coordinator has a TAP on each bridge
for idx, sensor in enumerate(cfg.sensor_nodes()):
    br = f"qemu-br{idx}"
    # Create bridge with subnet 10.0.{idx+1}.1/24
    # Sensor TAP: tap-s{node_id}
    # Coordinator TAP per bridge: tap-c{coord_id}-b{idx}
```

**Line/Ring 拓扑：**
```python
# Chain of bridges: br_i connects node_i <-> node_(i+1)
pairs = list(range(n - 1))
if cfg.topology == "ring" and n > 2:
    pairs.append(n - 1)  # extra bridge: last <-> first
```

### 断言实现机制

**断言解析：**
```python
# Handle parameterized assertions like {frame_rate_above: 15}
if isinstance(assertion, dict):
    assert_name = list(assertion.keys())[0]
    assert_param = assertion[assert_name]
else:
    assert_name = str(assertion)
    assert_param = None
```

**关键断言实现：**

| 断言名 | 验证逻辑 |
|--------|----------|
| `all_nodes_boot` | 日志中查找 `app_main`, `main_task`, `ESP32-S3 CSI Node` |
| `no_crashes` | 检查 `Guru Meditation`, `assert failed`, `panic` 等模式 |
| `tdm_no_collision` | 正则提取 `TDM slot[=: ]+(\d+)`，检查重复 |
| `all_nodes_produce_frames` | sensor 角色节点日志中查找 `frame`, `CSI`, `emitted` |
| `coordinator_receives_from_all` | 协调器日志中查找各 sensor 的 node_id |
| `frame_rate_above` | 正则提取 `frame[_ ]?rate[=: ]+([\d.]+)` 并比较 |

---

## 关键代码路径与文件引用

### 本脚本内部类与函数

| 名称 | 类型 | 行号 | 功能 |
|------|------|------|------|
| `NodeConfig` | dataclass | 93-102 | 节点配置数据类 |
| `SwarmConfig` | dataclass | 105-119 | 集群配置数据类 |
| `NetworkState` | dataclass | 320-325 | 网络状态跟踪 |
| `SwarmOrchestrator` | class | 751-1038 | 集群生命周期管理 |
| `validate_config()` | function | 121-188 | 配置验证 |
| `provision_node()` | function | 237-314 | 节点预配置 |
| `setup_network()` | function | 337-453 | 网络拓扑设置 |
| `launch_node()` | function | 473-495 | 启动单个 QEMU 节点 |
| `start_aggregator()` | function | 501-533 | 启动 Rust 聚合器 |
| `run_assertions()` | function | 539-745 | 执行集群断言 |

### 依赖的外部文件

| 文件路径 | 用途 |
|----------|------|
| `firmware/esp32-csi-node/provision.py` | 生成 NVS 配置二进制 |
| `firmware/esp32-csi-node/build/qemu_flash.bin` | 基础固件镜像 |
| `rust-port/wifi-densepose-rs/Cargo.toml` | Rust aggregator 构建 |
| `scripts/swarm_presets/*.yaml` | 预设配置模板 |

### 预设配置文件

| 文件 | 描述 |
|------|------|
| `smoke.yaml` | 2 节点快速 CI 测试，15 秒 |
| `standard.yaml` | 3 节点标准测试，60 秒 |
| `large_mesh.yaml` | 大规模网状网络测试 |
| `line_relay.yaml` | 线型中继拓扑测试 |
| `ring_fault.yaml` | 环形故障恢复测试 |
| `heterogeneous.yaml` | 异构节点测试 |
| `ci_matrix.yaml` | CI 矩阵测试配置 |

---

## 依赖与外部交互

### Python 依赖

| 包 | 用途 |
|----|------|
| `PyYAML` | YAML 配置解析 |
| 标准库: `argparse`, `subprocess`, `signal`, `atexit`, `dataclasses` | 核心功能 |

### 系统依赖

| 依赖 | 用途 |
|------|------|
| `qemu-system-xtensa` | ESP32-S3 模拟 |
| `ip` (iproute2) | Linux 网络配置（TAP/bridge） |
| `cargo` | Rust aggregator 编译运行 |
| `idf.py` | 固件构建（若 skip_build=false） |

### 外部调用关系

```
qemu_swarm.py
    ├── provision.py --dry-run (生成 NVS)
    ├── ip link/tuntap (创建网络)
    ├── cargo run -p wifi-densepose-hardware --bin aggregator
    └── qemu-system-xtensa (启动节点)
```

---

## 风险、边界与改进建议

### 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 非 root 运行 | 无法创建 TAP/bridge | 自动回退到 SLIRP 模式 |
| provision.py 失败 | 节点配置缺失 | 检查返回值并退出 |
| aggregator 启动失败 | 无数据聚合 | 警告但不中断测试 |
| QEMU 进程残留 | 资源泄漏 | atexit 注册 cleanup |
| TDM 时隙冲突 | 数据碰撞 | 自动分配时隙 + 断言检测 |

### 边界条件

1. **网络隔离**：SLIRP 模式下节点间无法直接通信，只能访问外部
2. **MAC 地址生成**：使用固定前缀 `52:54:00`，大规模部署可能冲突
3. **IP 地址分配**：mesh 使用 10.0.0.1/24，star 使用 10.0.{n}.1/24
4. **日志解析依赖**：断言依赖特定日志格式，格式变更会导致误判
5. **平台限制**：TAP/bridge 仅支持 Linux

### 代码注释中的技术债务

```python
# NOTE: These inline assertions duplicate swarm_health.py. A future refactor
# should delegate to swarm_health.run_assertions() to avoid divergence.
# See ADR-062 architecture diagram.
```

### 改进建议

1. **统一断言框架**：将断言逻辑迁移到独立的 `swarm_health.py` 模块
2. **支持更多网络模式**：添加 macvtap、ovs 等高级网络选项
3. **动态拓扑变更**：支持运行时模拟节点故障/恢复
4. **可视化输出**：生成网络拓扑图和流量时序图
5. **性能基准**：集成帧率、延迟、吞吐量的自动化基准测试
6. **配置热重载**：支持不重启集群的情况下更新配置
7. **多平台支持**：为 macOS/Windows 提供替代网络方案
8. **分布式执行**：支持跨多台物理机分布 QEMU 实例
