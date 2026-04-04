# scripts/swarm_presets 深度研究文档

**研究范围**: `scripts/swarm_presets/` 目录及其上下文依赖  
**研究执行器**: kimi (k2p5)  
**文档版本**: 1.0  
**日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与目标

`scripts/swarm_presets/` 是 RuView 项目中 **QEMU Swarm 测试框架** 的预设配置文件目录，实现了 ADR-062 架构决策中定义的声明式多节点测试场景管理。

**核心职责**:
- 提供标准化的 Swarm 测试场景模板（YAML 格式）
- 定义不同拓扑结构、节点角色、测试时长的组合配置
- 支持 CI/CD 流水线的快速集成测试
- 为开发者提供即用的测试预设，无需手动编写复杂配置

### 1.2 使用场景

| 场景 | 使用的预设 | 目的 |
|------|-----------|------|
| CI 快速冒烟测试 | `smoke.yaml` | 15秒验证基本功能 |
| 标准功能验证 | `standard.yaml` | 3节点星型拓扑，60秒完整测试 |
| 大规模压力测试 | `large_mesh.yaml` | 6节点全网状拓扑 |
| 多跳中继测试 | `line_relay.yaml` | 4节点线性链式拓扑 |
| 故障恢复测试 | `ring_fault.yaml` | 4节点环形拓扑 |
| 异构场景测试 | `heterogeneous.yaml` | 5节点混合场景（行走、跌倒、静态等） |
| CI 矩阵测试 | `ci_matrix.yaml` | 3节点精简版，30秒快速验证 |

### 1.3 架构上下文

```
┌─────────────────────────────────────────────────────────────┐
│                    调用方 (Callers)                          │
├─────────────────────────────────────────────────────────────┤
│  qemu-cli.sh swarm [preset]    # 统一 CLI 入口              │
│  qemu_swarm.py --preset [name] # Python orchestrator        │
│  swarm_health.py --config      # Health oracle              │
│  CI workflows (firmware-qemu.yml)                            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              scripts/swarm_presets/*.yaml                   │
│  - smoke.yaml, standard.yaml, large_mesh.yaml               │
│  - line_relay.yaml, ring_fault.yaml                         │
│  - heterogeneous.yaml, ci_matrix.yaml                       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   被调用方 (Callees)                          │
├─────────────────────────────────────────────────────────────┤
│  qemu_swarm.py                 # 主编排器                   │
│    ├── provision_node()        # NVS 配置生成               │
│    ├── setup_network()         # 网络拓扑搭建               │
│    ├── launch_node()           # QEMU 实例启动              │
│    └── run_assertions()        # 断言验证                   │
│  swarm_health.py               # 健康检查                   │
│  firmware/provision.py         # NVS 二进制生成             │
│  rust-port/wifi-densepose-rs   # Aggregator 聚合器          │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 预设文件功能矩阵

| 预设文件 | 节点数 | 拓扑 | 时长 | 核心测试目的 |
|---------|-------|------|------|-------------|
| `smoke.yaml` | 2 | star | 15s | 快速冒烟测试，验证基本启动和通信 |
| `standard.yaml` | 3 | star | 60s | 标准功能验证，包含跌倒检测断言 |
| `large_mesh.yaml` | 6 | mesh | 90s | 规模测试，验证 6 节点全网状通信 |
| `line_relay.yaml` | 4 | line | 60s | 多跳中继测试，验证链式网络转发 |
| `ring_fault.yaml` | 4 | ring | 75s | 环形拓扑测试，验证故障恢复能力 |
| `heterogeneous.yaml` | 5 | star | 90s | 异构场景测试，混合 CSI 场景验证 |
| `ci_matrix.yaml` | 3 | star | 30s | CI 优化，最小断言集快速验证 |

### 2.2 配置字段语义

#### 2.2.1 Swarm 级配置 (`swarm` 段)

```yaml
swarm:
  name: ci-matrix           # 测试名称，用于输出和日志标识
  duration_s: 30            # 测试持续时间（秒）
  topology: star            # 网络拓扑：star|mesh|line|ring
  aggregator_port: 5005     # Rust aggregator 监听端口
```

**拓扑说明**:
- `star`: 星型拓扑，所有 sensor 连接到一个 coordinator，最常用
- `mesh`: 全网状，所有节点在同一个 bridge 上，互相可见
- `line`: 线性链，节点 0-1-2-3 串联，测试多跳转发
- `ring`: 环形链，line 的变种，首尾相连

#### 2.2.2 节点配置 (`nodes` 段)

```yaml
nodes:
  - role: coordinator       # 角色：sensor|coordinator|gateway
    node_id: 0              # 节点唯一标识 (0-255)
    scenario: 0             # Mock CSI 场景 ID (0-9)
    channel: 6              # WiFi 信道 (1-14 或 36-177)
    edge_tier: 2            # 边缘计算层级 (ADR-039)
    is_gateway: true        # 是否作为网关
    tdm_slot: 0             # TDM 时隙索引（sensor 必需）
```

**角色定义**:
| 角色 | 功能 | NVS 关键配置 |
|------|------|-------------|
| `sensor` | 采集 CSI 数据，发送到 coordinator | `node_id`, `tdm_slot`, `target_ip` |
| `coordinator` | 聚合 sensor 数据，运行边缘算法 | `node_id`, `tdm_slot=0`, `edge_tier=2` |
| `gateway` | 类似 coordinator，同时桥接到主机 UDP | `is_gateway=1`, `target_ip=host` |

**Scenario ID 定义** (ADR-061):
| ID | 场景 | 预期输出 |
|----|------|---------|
| 0 | Empty room | `presence=0` |
| 1 | Static person | `presence=1`, `breathing_rate ∈ [10,25]` |
| 2 | Walking person | `presence=1`, `motion_energy > 0.5` |
| 3 | Fall event | `fall=1` 标志 |
| 4 | Multi-person | `n_persons=2` |
| 5 | Channel sweep | 信道 1,6,11 序列 |

#### 2.2.3 断言配置 (`assertions` 段)

```yaml
assertions:
  - all_nodes_boot           # 所有节点成功启动
  - no_crashes               # 无崩溃/断言失败
  - tdm_no_collision         # TDM 时隙无冲突
  - all_nodes_produce_frames # 所有 sensor 产生帧
  - coordinator_receives_from_all  # coordinator 收到所有 sensor 数据
  - fall_detected_by_node_3  # 特定节点检测到跌倒
  - frame_rate_above: 12     # 最小帧率 (Hz)
  - max_boot_time_s: 10      # 最大启动时间 (秒)
  - no_heap_errors           # 无堆内存错误
```

---
## 3. 具体技术实现

### 3.1 YAML 配置解析流程

**入口**: `qemu_swarm.py::load_preset(name)` (line 215-231)

```python
def load_preset(name: str) -> dict:
    """Load a preset YAML file by name."""
    path = PRESETS_DIR / f"{name}.yaml"
    if not path.exists():
        # 支持连字符/下划线互换（如 large-mesh ↔ large_mesh）
        alt = PRESETS_DIR / f"{name.replace('-', '_')}.yaml"
        if alt.exists():
            path = alt
        else:
            fatal(f"Preset '{name}' not found at {path}")
            # 列出可用预设...
    return yaml.safe_load(path.read_text(encoding="utf-8"))
```

**配置验证**: `qemu_swarm.py::validate_config(raw)` (line 121-188)

验证逻辑:
1. 提取 `swarm` 段：name, duration_s, topology, aggregator_port
2. 验证 topology ∈ {star, mesh, line, ring}
3. 验证 duration_s ≥ 5（最小测试时长）
4. 遍历 nodes 数组，验证每个节点:
   - role ∈ {sensor, coordinator, gateway}
   - node_id 唯一性检查
   - 自动分配 tdm_slot（如未指定）
5. 提取 assertions 列表

### 3.2 网络拓扑实现

**数据结构**: `qemu_swarm.py::NetworkState` (line 320-325)

```python
@dataclass
class NetworkState:
    bridges: List[str] = field(default_factory=list)  # 创建的网桥
    taps: List[str] = field(default_factory=list)     # TAP 接口
    use_slirp: bool = False                           # 是否使用 SLIRP 模式
```

#### 3.2.1 Mesh 拓扑实现 (line 370-388)

```
拓扑结构: 单一网桥，所有节点连接

    ┌─────────┐
    │qemu-sw0 │  ← 网桥 10.0.0.1/24
    └────┬────┘
    ┌────┼────┐
    ▼    ▼    ▼
  Node0 Node1 Node2
```

代码逻辑:
```python
if cfg.topology == "mesh":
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

#### 3.2.2 Star 拓扑实现 (line 390-421)

```
拓扑结构: 每个 sensor 一个独立网桥，coordinator 连接所有网桥

    ┌─────────┐     ┌─────────┐
    │qemu-br0 │     │qemu-br1 │
    └────┬────┘     └────┬────┘
    ┌────┴────┐     ┌────┴────┐
    ▼         ▼     ▼         ▼
  Sensor0   Coord  Sensor1   Coord
    (tap-s0) (tap-c0-b0)    (tap-c0-b1)
```

关键逻辑: coordinator 为每个 sensor 网桥创建一个 TAP 接口。

#### 3.2.3 Line/Ring 拓扑实现 (line 423-451)

```
Line 拓扑 (4节点):  Node0 ↔ Node1 ↔ Node2 ↔ Node3
                   br0       br1       br2

Ring 拓扑 (4节点):  Node0 ↔ Node1 ↔ Node2 ↔ Node3 ↔ Node0
                   br0       br1       br2       br3(额外)
```

### 3.3 节点预配置 (Provisioning)

**流程**: `qemu_swarm.py::provision_node()` (line 237-314)

```
1. 调用 provision.py --dry-run 生成 NVS 配置
   参数: --node-id, --tdm-slot, --tdm-total, --target-ip, --target-port
         --channel, --edge-tier, --filter-mac (可选)

2. provision.py 生成 nvs_provision.bin (24KB)

3. 复制基础 flash 镜像 -> qemu_flash_node{N}.bin

4. 将 NVS 二进制注入到偏移 0x9000:
   dd if=nvs_node{N}.bin of=qemu_flash_node{N}.bin bs=1 seek=36864 conv=notrunc
```

**NVS 分区布局**:
| 偏移 | 大小 | 内容 |
|------|------|------|
| 0x9000 | 0x6000 (24KB) | NVS 分区 |
| 0x0 | - | Bootloader |
| 0x8000 | - | 分区表 |
| 0x20000 | - | 应用程序 |

### 3.4 断言验证系统

**双轨验证架构**:

1. **qemu_swarm.py::run_assertions()** (line 539-745): 内联断言检查
2. **swarm_health.py**: 独立的健康检查工具

**断言实现细节**:

| 断言 | 检测模式 | 日志匹配正则 |
|------|---------|-------------|
| `all_nodes_boot` | 启动标志检测 | `app_main\(\)`, `main_task:`, `ESP32-S3 CSI Node` |
| `no_crashes` | 崩溃模式检测 | `Guru Meditation`, `assert failed`, `panic` |
| `tdm_no_collision` | TDM 时隙冲突 | `TDM slot[=: ]+(\d+)` |
| `all_nodes_produce_frames` | 帧生成检测 | `frame`, `CSI`, `emitted` |
| `coordinator_receives_from_all` | 数据接收检测 | `(from\|node_id\|src)[=: ]+(\d+)` |
| `fall_detected_by_node_N` | 跌倒事件 | `fall[=: ]+1`, `fall detected` |
| `frame_rate_above` | 帧率检测 | `(fps\|frame.?rate)[=: ]+([0-9.]+)` |
| `max_boot_time_s` | 启动时间 | `\((\d+)\)\s` (毫秒时间戳) |
| `no_heap_errors` | 堆错误 | `HEAP_ERROR`, `out of memory`, `heap corruption` |

### 3.5 QEMU 实例启动

**启动参数**: `qemu_swarm.py::launch_node()` (line 473-495)

```python
args = [
    qemu_bin,
    "-machine", "esp32s3",           # ESP32-S3 机器类型
    "-nographic",                     # 无图形界面
    "-drive", f"file={flash_image},if=mtd,format=raw",  # Flash 镜像
    "-serial", f"file:{log_file}",   # UART 输出到文件
    "-no-reboot",                     # 崩溃时不重启
]
args.extend(net_args)  # 网络配置（TAP 或 SLIRP）
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心调用链

```
用户调用
    │
    ├──► qemu-cli.sh swarm --preset standard
    │       └──► qemu_swarm.py --preset standard
    │
    └──► python3 qemu_swarm.py --config scripts/swarm_presets/standard.yaml
            │
            ├──► load_preset("standard") 
            │       └──► scripts/swarm_presets/standard.yaml
            │
            ├──► validate_config(raw_dict)
            │       └──► SwarmConfig 对象
            │
            ├──► SwarmOrchestrator.run()
            │       │
            │       ├──► _check_prerequisites()
            │       │       └──► 检查 qemu-system-xtensa, flash 镜像
            │       │
            │       ├──► provision_node() [每个节点]
            │       │       └──► firmware/provision.py --dry-run
            │       │               └──► nvs_node{N}.bin
            │       │       └──► 注入 NVS 到 flash 镜像
            │       │
            │       ├──► setup_network()
            │       │       └──► ip link add bridge/tap
            │       │
            │       ├──► start_aggregator()
            │       │       └──► cargo run --bin aggregator
            │       │
            │       ├──► launch_node() [每个节点]
            │       │       └──► qemu-system-xtensa ...
            │       │
            │       ├──► sleep(duration_s)
            │       │
            │       ├──► cleanup()
            │       │       └──► 终止 QEMU, 删除网络
            │       │
            │       └──► run_assertions()
            │               └──► 解析 qemu_node{N}.log
            │               └──► 验证断言列表
            │
            └──► _write_summary()
                    └──► swarm_summary.json
```

### 4.2 文件依赖图

```
scripts/swarm_presets/*.yaml
         │
         ├── 被读取 ──► scripts/qemu_swarm.py
         │                   │
         │                   ├── 调用 ──► firmware/provision.py
         │                   │               └── 生成 NVS 二进制
         │                   │
         │                   ├── 调用 ──► qemu-system-xtensa
         │                   │               └── 生成 qemu_node*.log
         │                   │
         │                   └── 调用 ──► rust-port/wifi-densepose-rs
         │                                   └── Aggregator 二进制
         │
         └── 被读取 ──► scripts/swarm_health.py
                             └── 独立健康检查工具
```

### 4.3 关键文件路径汇总

| 文件 | 路径 | 作用 |
|------|------|------|
| 预设文件 | `scripts/swarm_presets/*.yaml` | 测试场景配置 |
| 主编排器 | `scripts/qemu_swarm.py` | Swarm 测试 orchestrator |
| 健康检查 | `scripts/swarm_health.py` | 日志分析和断言验证 |
| CLI 入口 | `scripts/qemu-cli.sh` | 统一命令行接口 |
| NVS 配置 | `firmware/provision.py` | 节点配置二进制生成 |
| Mesh 验证 | `scripts/validate_mesh_test.py` | 多节点 mesh 验证 |
| 聚合器 | `rust-port/wifi-densepose-rs` | Rust UDP 帧聚合器 |
| ADR-062 | `docs/adr/ADR-062-qemu-swarm-configurator.md` | 架构决策文档 |

---

## 5. 依赖与外部交互

### 5.1 系统依赖

| 依赖 | 用途 | 检查位置 |
|------|------|---------|
| `qemu-system-xtensa` | ESP32-S3 模拟器 | `qemu_swarm.py:_check_prerequisites()` |
| `python3` + `pyyaml` | 配置解析 | `qemu_swarm.py` 导入时 |
| `ip` (iproute2) | 网络拓扑管理 | `setup_network()` |
| `cargo` | 编译 aggregator | `start_aggregator()` |
| `esptool.py` | Flash 镜像合并 | `qemu-mesh-test.sh` |

### 5.2 项目内部依赖

```
scripts/swarm_presets/
    │
    ├── 依赖 ──► scripts/qemu_swarm.py
    │               ├── 依赖 ──► firmware/provision.py
    │               │               └── 依赖 ──► ESP-IDF NVS 工具
    │               │
    │               ├── 依赖 ──► rust-port/wifi-densepose-rs
    │               │               └── 依赖 ──► Cargo/Rust
    │               │
    │               └── 依赖 ──► qemu-system-xtensa
    │
    └── 依赖 ──► scripts/swarm_health.py
```

### 5.3 网络端口使用

| 端口 | 用途 | 配置来源 |
|------|------|---------|
| 5005 (默认) | Aggregator UDP 监听 | `swarm.aggregator_port` |
| 5005+100+N | SLIRP 模式端口转发 | `setup_network()` 自动生成 |

### 5.4 输出产物

| 产物 | 路径模板 | 说明 |
|------|---------|------|
| 节点日志 | `{output_dir}/qemu_node{N}.log` | 每个节点的 UART 输出 |
| 聚合结果 | `{output_dir}/swarm_results.json` | Aggregator 收集的帧数据 |
| 测试摘要 | `{output_dir}/swarm_summary.json` | 测试结果和元数据 |
| Aggregator 日志 | `{output_dir}/aggregator.log` | Rust aggregator 输出 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 权限要求风险

**问题**: TAP/bridge 拓扑需要 root 权限运行。

```python
# qemu_swarm.py:347-365
can_tap = (IS_LINUX and hasattr(os, 'geteuid') and os.geteuid() == 0
           and shutil.which("ip") is not None)

if not can_tap:
    warn("Not running as root; falling back to SLIRP user-mode networking.")
    warn("Nodes can reach the aggregator but cannot see each other.")
```

**影响**: 
- SLIRP 模式下节点间无法直接通信
- Star/Line/Ring 拓扑退化为无效状态
- CI 环境可能需要特殊配置

#### 6.1.2 资源消耗风险

**问题**: 6+ QEMU 实例同时运行消耗大量资源。

```yaml
# large_mesh.yaml: 6 节点，90 秒
swarm:
  duration_s: 90
nodes:
  - ... # 6 nodes
```

**影响**:
- 每个 QEMU 实例约 300-500MB RAM
- 6 节点测试约需 2GB+ RAM
- CI runner 可能 OOM

#### 6.1.3 配置漂移风险

**问题**: `qemu_swarm.py::run_assertions()` 和 `swarm_health.py` 存在代码重复。

```python
# qemu_swarm.py:550-553 注释明确说明
"""
NOTE: These inline assertions duplicate swarm_health.py. A future refactor
should delegate to swarm_health.run_assertions() to avoid divergence.
See ADR-062 architecture diagram.
"""
```

**影响**: 断言逻辑变更需要修改两处，容易遗漏。

### 6.2 边界条件

#### 6.2.1 节点数量边界

| 边界 | 限制来源 | 行为 |
|------|---------|------|
| 最小节点数 | 拓扑逻辑 | 2 节点（smoke 预设） |
| 最大测试节点 | 资源限制 | 6 节点（large_mesh 预设） |
| node_id 范围 | NVS u8 类型 | 0-255 |
| TDM 时隙 | NVS u8 类型 | 0-255 |

#### 6.2.2 时长边界

```python
# qemu_swarm.py:134-135
if duration_s < 5:
    errors.append(f"duration_s={duration_s} too short; minimum is 5")
```

#### 6.2.3 信道边界

```python
# firmware/provision.py:225-227
if args.channel is not None:
    if not ((1 <= args.channel <= 14) or (36 <= args.channel <= 177)):
        parser.error(f"--channel must be 1-14 (2.4GHz) or 36-177 (5GHz)")
```

### 6.3 改进建议

#### 6.3.1 高优先级

1. **统一断言系统**
   - 将 `qemu_swarm.py::run_assertions()` 迁移到调用 `swarm_health.py`
   - 消除代码重复，单一事实来源

2. **资源限制检测**
   ```python
   # 建议添加
   def check_resource_limits(n_nodes: int) -> bool:
       available_ram = psutil.virtual_memory().available
       required_ram = n_nodes * 512 * 1024 * 1024  # 512MB per node
       if available_ram < required_ram:
           warn(f"Low memory: {available_ram}MB available, "
                f"{required_ram}MB recommended for {n_nodes} nodes")
           return False
       return True
   ```

3. **预设验证工具**
   ```bash
   # 建议添加
   qemu_swarm.py --validate-presets
   # 验证所有预设文件的语法和逻辑一致性
   ```

#### 6.3.2 中优先级

4. **动态拓扑发现**
   - 当前拓扑是静态配置的
   - 建议支持运行时拓扑变更测试（模拟节点加入/离开）

5. **断言结果历史追踪**
   ```yaml
   # 建议扩展
   assertions:
     - name: frame_rate_above
       threshold: 15
       history:  # 追踪历史趋势
         compare_with_last: 5  # 与最近 5 次运行比较
   ```

6. **预设继承机制**
   ```yaml
   # 建议添加
   extends: standard.yaml  # 基础配置继承
   overrides:
     swarm:
       duration_s: 120  # 覆盖父配置
   ```

#### 6.3.3 低优先级

7. **可视化拓扑输出**
   ```bash
   # 建议添加
   qemu_swarm.py --preset standard --visualize-topology
   # 输出 ASCII 拓扑图或 Graphviz 格式
   ```

8. **预设性能基准**
   - 为每个预设记录预期性能指标
   - 自动检测性能回归

### 6.4 测试覆盖建议

| 测试类型 | 覆盖范围 | 优先级 |
|---------|---------|--------|
| 预设语法验证 | 所有 7 个 YAML 文件 | 高 |
| 拓扑网络连通性 | mesh/star/line/ring | 高 |
| 断言准确性 | 所有断言类型 | 高 |
| 资源限制测试 | 6+ 节点场景 | 中 |
| 故障注入测试 | ring_fault 预设 | 中 |
| 长时稳定性 | duration_s > 300s | 低 |

---

## 7. 附录

### 7.1 预设文件完整清单

```
scripts/swarm_presets/
├── ci_matrix.yaml      # CI 优化: 3节点, 30秒, 最小断言
├── heterogeneous.yaml  # 异构: 5节点, 混合场景
├── large_mesh.yaml     # 大规模: 6节点, mesh拓扑
├── line_relay.yaml     # 多跳: 4节点, line拓扑
├── ring_fault.yaml     # 故障: 4节点, ring拓扑
├── smoke.yaml          # 冒烟: 2节点, 15秒快速测试
└── standard.yaml       # 标准: 3节点, 星型, 完整测试
```

### 7.2 快速参考命令

```bash
# 列出所有预设
python3 scripts/qemu_swarm.py --list-presets

# 运行标准测试
python3 scripts/qemu_swarm.py --preset standard

# 使用自定义配置
python3 scripts/qemu_swarm.py --config scripts/swarm_presets/custom.yaml

# 干运行（不实际执行）
python3 scripts/qemu_swarm.py --preset standard --dry-run

# 健康检查（对已完成的测试）
python3 scripts/swarm_health.py \
    --config scripts/swarm_presets/standard.yaml \
    --log-dir firmware/esp32-csi-node/build/swarm_standard/
```

### 7.3 相关 ADR 文档

- **ADR-061**: QEMU ESP32-S3 Firmware Testing Platform
- **ADR-062**: QEMU Swarm Configurator（本文档主要架构依据）
- **ADR-018**: Binary CSI Frame Format (magic `0xC5110001`)
- **ADR-039**: Edge Intelligence Pipeline
- **ADR-060**: Channel Override and MAC Filter
