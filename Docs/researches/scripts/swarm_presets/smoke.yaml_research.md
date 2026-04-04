# smoke.yaml 深度研究文档

## 文件基本信息

- **文件路径**: `scripts/swarm_presets/smoke.yaml`
- **文件大小**: 383 bytes (最小预设)
- **所属模块**: QEMU Swarm Configurator (ADR-062)
- **用途**: 快速冒烟测试预设

---

## 场景与职责

### 核心场景
`smoke.yaml` 是 RuView 系统的 **冒烟测试 (Smoke Test)** 配置，用于在最短时间内验证系统的最基本功能是否正常。名称来源于硬件测试中的 "smoke test" —— 如果测试失败，说明有严重问题（就像设备冒烟一样明显）。

### 具体职责
1. **最快反馈**: 15 秒完成测试，提供即时结果
2. **最小资源**: 仅 2 个节点，最低资源消耗
3. **基础功能验证**: 验证节点能启动、不崩溃
4. **CI 前置检查**: 作为更复杂测试的前置条件
5. **开发调试**: 开发者快速验证本地修改

---

## 功能点目的

### 1. Swarm 全局配置

```yaml
swarm:
  name: smoke
  duration_s: 15
  topology: star
  aggregator_port: 5005
```

| 字段 | 值 | 目的 |
|------|-----|------|
| `name` | `smoke` | 冒烟测试标识 |
| `duration_s` | 15 | **最短测试时长** |
| `topology` | `star` | 星型拓扑，最简单 |
| `aggregator_port` | 5005 | 标准端口 |

### 2. 最小节点配置

```yaml
nodes:
  - role: coordinator
    node_id: 0
    scenario: 0
    channel: 6
    edge_tier: 1

  - role: sensor
    node_id: 1
    scenario: 1
    channel: 6
    tdm_slot: 1
```

**最小有效 Swarm**:

| 组件 | 数量 | 说明 |
|------|------|------|
| Coordinator | 1 | 必需，数据汇聚点 |
| Sensor | 1 | 最小数据生产者 |
| 总节点 | 2 | 理论最小值 |

**场景选择**:
- `scenario: 0` (Empty): 协调器运行空房间场景，无数据处理负担
- `scenario: 1` (Static): 传感器运行静态人物场景，产生基础数据

### 3. 最小断言集

```yaml
assertions:
  - all_nodes_boot
  - no_crashes
  - max_boot_time_s: 10
```

**断言精简原则**:

| 断言 | 包含 | 原因 |
|------|------|------|
| `all_nodes_boot` | ✓ | 最基本功能 |
| `no_crashes` | ✓ | 稳定性底线 |
| `max_boot_time_s` | ✓ | 性能底线 |
| `tdm_no_collision` | ✗ | 仅 2 节点，时隙冲突概率极低 |
| `all_nodes_produce_frames` | ✗ | 15s 可能不足以稳定产出 |
| `coordinator_receives_from_all` | ✗ | 数据流验证非必需 |

---

## 具体技术实现

### 1. 启动时间优化

**15 秒时间分配**:

```
0s    : 开始
0-3s  : 配置验证、网络设置
3-8s  : 固件启动 (2 个 QEMU 实例并行)
8-10s : 启动完成检查
10-15s: 稳定运行观察
15s   : 测试结束，收集日志
```

**快速启动依赖**:
- 跳过不必要的初始化
- 使用预编译固件
- 最小网络配置 (1 个 bridge)

### 2. 资源消耗分析

| 资源 | smoke (2节点) | standard (3节点) | 节省比例 |
|------|---------------|------------------|----------|
| RAM | ~300MB | ~450MB | 33% |
| 磁盘 I/O | ~1MB 日志 | ~1.5MB 日志 | 33% |
| CPU 时间 | ~15s | ~60s | 75% |
| 网络接口 | 2 TAP + 1 bridge | 3 TAP + 2 bridge | 40% |

### 3. Star 拓扑简化

**2 节点 Star 拓扑**:

```
┌─────────────────────────────────────────┐
│           qemu-br0 (bridge)             │
│  ┌─────────┐      ┌─────────────────┐  │
│  │tap-s1   │      │tap-c0-b0        │  │
│  │(sensor) │◄────►│(coordinator)    │  │
│  └─────────┘      └─────────────────┘  │
└─────────────────────────────────────────┘
```

**与 3 节点 Star 对比**:
- 仅需 1 个 bridge (vs 2 个)
- Coordinator 只需 1 个 TAP (vs 2 个)
- 配置复杂度 O(1) (vs O(n))

---

## 关键代码路径与文件引用

### 快速测试路径

```
qemu_swarm.py --preset smoke
    ├── load_preset("smoke")
    │   └── 最小 YAML 解析
    ├── validate_config()
    │   └── 仅 2 节点验证
    ├── SwarmOrchestrator.run()
    │   ├── provision_node() × 2
    │   ├── setup_network()
    │   │   └── 1 个 bridge, 2 个 TAP
    │   ├── launch_node() × 2
    │   ├── sleep(15)  # 最短等待
    │   └── run_assertions()
    │       └── 仅 3 个断言
    └── _write_summary()
```

### 关键代码引用

| 代码位置 | 作用 |
|----------|------|
| `scripts/qemu_swarm.py:134-136` | 最短时长检查 (minimum is 5) |
| `scripts/qemu_swarm.py:390-421` | Star 拓扑实现 |
| `scripts/qemu_swarm.py:591-600` | all_nodes_boot 断言 |
| `scripts/qemu_swarm.py:602-613` | no_crashes 断言 |

---

## 依赖与外部交互

### 1. 最小依赖集

| 依赖 | 必需 | 说明 |
|------|------|------|
| qemu-system-xtensa | ✓ | 核心模拟器 |
| python3-yaml | ✓ | 配置解析 |
| iproute2 | ✓ | 网络设置 |
| cargo/rust | ✗ | 跳过聚合器 (可选) |
| esptool | ✓ | 固件处理 |

### 2. 固件最小配置

```
CONFIG_CSI_MOCK_ENABLED=y
CONFIG_MOCK_SCENARIO=0/1  # 简单场景
```

---

## 风险、边界与改进建议

### 1. 风险分析

| 风险 | 描述 | 概率 | 缓解 |
|------|------|------|------|
| 测试不充分 | 15s 可能遗漏间歇性问题 | 中 | 明确文档说明范围 |
| 启动时间波动 | 10s 启动限制可能过紧 | 低 | 监控历史数据 |
| 假阴性 | 正常功能被误判为失败 | 低 | 重试机制 |

### 2. 边界条件

- **最小节点数**: 2 (当前配置已达最小)
- **最短时长**: 5 秒 (代码限制)，15 秒是 practical 最小
- **单节点测试**: 当前不支持 (需要至少 1 coordinator + 1 sensor)

### 3. 改进建议

1. **单节点模式** (可选):
```yaml
# smoke_single.yaml
nodes:
  - role: coordinator
    node_id: 0
    self_test: true  # 协调器自环测试
```

2. **渐进式测试**:
```bash
# 建议的测试层级
qemu-cli.sh swarm --preset smoke      # 15s，基础检查
qemu-cli.sh swarm --preset ci_matrix  # 30s，CI 检查
qemu-cli.sh swarm --preset standard   # 60s，完整功能
qemu-cli.sh swarm --preset large_mesh # 90s，压力测试
```

3. **快速失败优化**:
```python
# 在 SwarmOrchestrator 中添加
if cfg.name == "smoke":
    # 更早检查启动失败
    boot_check_interval = 1  # 每秒检查
    early_exit_on_failure = True
```

### 4. 与其他预设对比

| 预设 | 节点 | 时长 | 断言数 | 用途 |
|------|------|------|--------|------|
| `smoke` | 2 | 15s | 3 | **最快验证** |
| `ci_matrix` | 3 | 30s | 4 | CI 快速检查 |
| `standard` | 3 | 60s | 8 | 功能验证 |
| `heterogeneous` | 5 | 90s | 9 | 异构测试 |
| `large_mesh` | 6 | 90s | 8 | 压力测试 |

---

## 附录: 冒烟测试最佳实践

### 在 CI 中的使用

```yaml
# .github/workflows/firmware.yml
jobs:
  smoke-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Quick Smoke Test
        run: |
          ./scripts/qemu-cli.sh swarm --preset smoke
        timeout-minutes: 2  # 严格超时
      
  full-test:
    needs: smoke-test  # 依赖冒烟测试通过
    runs-on: ubuntu-latest
    steps:
      - name: Full Test Suite
        run: |
          ./scripts/qemu-cli.sh swarm --preset standard
          ./scripts/qemu-cli.sh swarm --preset heterogeneous
```

### 本地开发使用

```bash
# 快速验证修改
$ ./scripts/qemu-cli.sh swarm --preset smoke
[INFO]  Swarm: smoke
[INFO]  Topology: star
[INFO]  Nodes: 2
[INFO]  Duration: 15s
...
  [PASS] all_nodes_boot: All 2 nodes booted
  [PASS] no_crashes: No crashes detected
  [PASS] max_boot_time_s(10): All nodes booted within 10s
  
  Verdict: PASS

# 通过后运行完整测试
$ ./scripts/qemu-cli.sh swarm --preset standard
```
