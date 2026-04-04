# ci_matrix.yaml 深度研究文档

## 文件基本信息

- **文件路径**: `scripts/swarm_presets/ci_matrix.yaml`
- **文件大小**: 499 bytes
- **所属模块**: QEMU Swarm Configurator (ADR-062)
- **用途**: CI/CD 优化的快速矩阵测试预设

---

## 场景与职责

### 核心场景
`ci_matrix.yaml` 是专为 **持续集成/持续部署 (CI/CD)** 环境设计的 Swarm 测试预设配置。其主要目标是在最短的时间内验证多节点 Swarm 测试的基础功能是否正常运作，作为代码提交前的快速健康检查。

### 具体职责
1. **快速回归验证**: 在 30 秒内完成基础功能验证
2. **资源节约**: 仅使用 3 个节点，最小化 CI 运行器资源消耗
3. **基础断言覆盖**: 验证节点启动、无崩溃、TDM 无冲突等核心功能
4. **星型拓扑测试**: 使用最常见的 hub-and-spoke 网络拓扑

---

## 功能点目的

### 1. Swarm 全局配置

```yaml
swarm:
  name: ci-matrix
  duration_s: 30
  topology: star
  aggregator_port: 5005
```

| 字段 | 值 | 目的 |
|------|-----|------|
| `name` | `ci-matrix` | 标识这是 CI 矩阵测试配置 |
| `duration_s` | 30 | 极短的测试时长，适合 CI 快速反馈 |
| `topology` | `star` | 星型拓扑，协调器作为中心枢纽 |
| `aggregator_port` | 5005 | 聚合器监听端口，与 Rust 聚合器默认端口一致 |

### 2. 节点配置

| 节点 | role | node_id | scenario | channel | tdm_slot | edge_tier | 目的 |
|------|------|---------|----------|---------|----------|-----------|------|
| 0 | coordinator | 0 | 0 | 6 | - | 1 | 中心协调器，空房间场景 |
| 1 | sensor | 1 | 1 | 6 | 1 | - | 传感器，静态人物场景 |
| 2 | sensor | 2 | 2 | 6 | 2 | - | 传感器，行走人物场景 |

**scenario 值含义** (来自 `firmware/esp32-csi-node/main/mock_csi.h`):
- `0` (MOCK_SCENARIO_EMPTY): 空房间基线
- `1` (MOCK_SCENARIO_STATIC_PERSON): 静态人物，测试存在检测
- `2` (MOCK_SCENARIO_WALKING): 行走人物，测试运动检测

### 3. 断言配置

```yaml
assertions:
  - all_nodes_boot        # 验证所有节点成功启动
  - no_crashes            # 验证无崩溃/异常
  - tdm_no_collision      # 验证 TDM 时隙无冲突
  - max_boot_time_s: 10   # 验证启动时间不超过 10 秒
```

**断言详细说明**:

| 断言 | 检查内容 | 实现位置 |
|------|----------|----------|
| `all_nodes_boot` | 日志中包含 `app_main`, `main_task`, `ESP32-S3 CSI Node` 等启动标记 | `scripts/qemu_swarm.py:591-600` |
| `no_crashes` | 无 `Guru Meditation`, `assert failed`, `panic` 等崩溃标记 | `scripts/qemu_swarm.py:602-613` |
| `tdm_no_collision` | TDM slot 分配唯一，无重复 | `scripts/qemu_swarm.py:615-627` |
| `max_boot_time_s` | 启动时间戳在 10 秒内 | `scripts/qemu_swarm.py:694-716` |

---

## 具体技术实现

### 1. 配置加载流程

```
cli --preset ci_matrix
    └── qemu_swarm.py:load_preset("ci_matrix")
        └── 读取 scripts/swarm_presets/ci_matrix.yaml
            └── yaml.safe_load() → Python dict
                └── validate_config() → SwarmConfig 对象
```

### 2. 节点预配置流程

每个节点通过 `provision.py` 生成独立的 NVS 二进制文件:

```python
# scripts/qemu_swarm.py:237-314
provision_node(node, build_dir, n_total=3, aggregator_ip, aggregator_port)
    └── 调用 provision.py --dry-run
        └── 生成 nvs_node{node_id}.bin
            └── 合并到 qemu_flash_node{node_id}.bin (注入到 0x9000 偏移)
```

**NVS 配置参数**:
- `node_id`: 节点唯一标识
- `tdm_slot`: TDM 时隙 (0, 1, 2)
- `target_ip`: 聚合器 IP (10.0.0.1)
- `target_port`: 5005
- `channel`: WiFi 信道 6

### 3. 网络拓扑实现

**Star 拓扑网络结构** (`scripts/qemu_swarm.py:390-421`):

```
┌─────────────────────────────────────────┐
│           qemu-br0 (bridge)             │
│  ┌─────────┐      ┌─────────────────┐  │
│  │tap-s1   │      │tap-c0-b0        │  │
│  │(sensor1)│◄────►│(coordinator)    │  │
│  └─────────┘      └─────────────────┘  │
└─────────────────────────────────────────┘
┌─────────────────────────────────────────┐
│           qemu-br1 (bridge)             │
│  ┌─────────┐      ┌─────────────────┐  │
│  │tap-s2   │      │tap-c0-b1        │  │
│  │(sensor2)│◄────►│(coordinator)    │  │
│  └─────────┘      └─────────────────┘  │
└─────────────────────────────────────────┘
```

**MAC 地址分配规则**:
- 传感器: `52:54:00:01:{bridge_idx:02x}:{node_id:02x}`
- 协调器: `52:54:00:02:{bridge_idx:02x}:{node_id:02x}`

### 4. 断言执行流程

```
run_assertions(cfg, build_dir, results_file)
    ├── 收集所有节点日志 qemu_node{i}.log
    ├── 逐个执行断言检查
    │   ├── all_nodes_boot: 检查启动标记
    │   ├── no_crashes: 正则匹配崩溃模式
    │   ├── tdm_no_collision: 解析 TDM slot 分配
    │   └── max_boot_time_s: 解析启动时间戳
    └── 返回最坏结果 (EXIT_PASS/WARN/FAIL/FATAL)
```

---

## 关键代码路径与文件引用

### 核心调用链

```
scripts/qemu-cli.sh
    └── cmd_swarm()
        └── qemu_swarm.py --preset ci_matrix
            ├── load_preset("ci_matrix") 
            │   └── 读取 ci_matrix.yaml
            ├── validate_config()
            │   └── 验证拓扑、角色、节点ID唯一性
            ├── SwarmOrchestrator.run()
            │   ├── _check_prerequisites()
            │   ├── provision_node() × 3
            │   │   └── provision.py --dry-run
            │   ├── setup_network()
            │   │   └── 创建 TAP/bridge (star拓扑)
            │   ├── start_aggregator()
            │   │   └── cargo run aggregator
            │   ├── launch_node() × 3
            │   │   └── qemu-system-xtensa
            │   ├── sleep(30s)
            │   ├── cleanup()
            │   └── run_assertions()
            │       └── 执行 4 个断言检查
            └── _write_summary()
```

### 关键文件引用

| 文件 | 作用 |
|------|------|
| `scripts/qemu_swarm.py` | 主编排器，解析配置并执行测试 |
| `scripts/swarm_health.py` | 健康检查独立工具 (功能与 qemu_swarm.py 内联断言重复) |
| `scripts/provision.py` | 生成节点特定的 NVS 配置 |
| `firmware/esp32-csi-node/main/mock_csi.c` | 模拟 CSI 数据生成 (scenario 0-2) |
| `rust-port/wifi-densepose-rs/` | Rust 聚合器接收节点数据 |

---

## 依赖与外部交互

### 1. 外部依赖

| 依赖 | 用途 | 检查位置 |
|------|------|----------|
| `qemu-system-xtensa` | ESP32-S3 模拟器 | `qemu_swarm.py:976-991` |
| `ip` (iproute2) | 创建 TAP/bridge | `qemu_swarm.py:328-334` |
| `cargo` | 编译/运行 Rust 聚合器 | `qemu_swarm.py:506-512` |
| `python3-yaml` | 解析 YAML 配置 | `qemu_swarm.py:35-41` |
| `esptool` | 固件烧录 (provision.py) | `provision.py:134-146` |

### 2. 固件依赖

| 固件组件 | 配置要求 |
|----------|----------|
| `CONFIG_CSI_MOCK_ENABLED=y` | 启用模拟 CSI 生成 |
| `CONFIG_CSI_MOCK_SCENARIO_DURATION_MS` | 场景持续时间 |
| NVS 分区 @ 0x9000 | 存储节点配置 |

### 3. 网络交互

```
QEMU Node (sensor) 
    └── UDP ──► Aggregator (0.0.0.0:5005)
        └── 二进制帧格式 (ADR-018: magic 0xC5110001)
```

---

## 风险、边界与改进建议

### 1. 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 需要 root 权限创建 TAP/bridge | CI 环境可能受限 | 自动降级到 SLIRP 模式 (无节点间通信) |
| QEMU 资源消耗 | 3 个实例约 600MB RAM | 短时长 (30s) 限制 |
| 时间敏感断言 | 虚拟机性能波动 | `max_boot_time_s: 10` 留有裕量 |
| 断言与 swarm_health.py 重复 | 维护负担 | ADR-062 注释建议未来统一 |

### 2. 边界条件

- **最小节点数**: 2 (1 coordinator + 1 sensor)
- **最大测试时长**: 受 CI 超时限制 (通常 5-10 分钟)
- **TDM 时隙**: 自动分配 0, 1, 2，无冲突检测前置

### 3. 改进建议

1. **并行断言执行**: 当前串行执行，可优化为并行解析日志
2. **更细粒度断言**: 添加 `coordinator_receives_from_all` 验证数据流
3. **资源监控**: 添加内存/CPU 使用监控断言
4. **覆盖率集成**: 与 firmware 代码覆盖率报告集成
5. **多信道测试**: 当前仅测试信道 6，可扩展多信道矩阵

### 4. 与相关预设对比

| 预设 | 节点数 | 时长 | 拓扑 | 适用场景 |
|------|--------|------|------|----------|
| `smoke` | 2 | 15s | star | 极快速冒烟测试 |
| **ci_matrix** | **3** | **30s** | **star** | **CI 快速验证** |
| `standard` | 3 | 60s | star | 完整功能测试 |
| `large_mesh` | 6 | 90s | mesh | 规模测试 |

---

## 附录: Mock CSI Scenario 参考

来自 `firmware/esp32-csi-node/main/mock_csi.h`:

```c
typedef enum {
    MOCK_SCENARIO_EMPTY         = 0,  // 空房间
    MOCK_SCENARIO_STATIC_PERSON = 1,  // 静态人物
    MOCK_SCENARIO_WALKING       = 2,  // 行走人物
    MOCK_SCENARIO_FALL          = 3,  // 跌倒事件
    MOCK_SCENARIO_MULTI_PERSON  = 4,  // 多人物
    MOCK_SCENARIO_CHANNEL_SWEEP = 5,  // 信道扫描
    MOCK_SCENARIO_MAC_FILTER    = 6,  // MAC 过滤
    MOCK_SCENARIO_RING_OVERFLOW = 7,  // 环形缓冲区溢出
    MOCK_SCENARIO_BOUNDARY_RSSI = 8,  // RSSI 边界
    MOCK_SCENARIO_ZERO_LENGTH   = 9,  // 零长度数据
} mock_scenario_t;
```
