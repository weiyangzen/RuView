# heterogeneous.yaml 深度研究文档

## 文件基本信息

- **文件路径**: `scripts/swarm_presets/heterogeneous.yaml`
- **文件大小**: 825 bytes
- **所属模块**: QEMU Swarm Configurator (ADR-062)
- **用途**: 异构场景混合测试预设

---

## 场景与职责

### 核心场景
`heterogeneous.yaml` 设计用于测试 **异构节点场景** —— 即 Swarm 中不同节点运行不同的 CSI 模拟场景，模拟真实部署环境中多传感器监测不同活动类型的情况。这是 RuView 系统的一个关键测试场景，验证系统在多目标、多活动类型同时发生时的正确性。

### 具体职责
1. **多场景并发验证**: 5 个节点分别运行 5 种不同的 CSI 场景
2. **异构角色测试**: 包含 coordinator、sensor、gateway 多种角色
3. **跨信道测试**: 节点 4 使用信道 11，其余使用信道 6
4. **边缘智能验证**: coordinator 启用 edge_tier=2 (完整边缘处理)
5. **跌倒检测验证**: 专门验证节点 3 的跌倒检测功能

---

## 功能点目的

### 1. Swarm 全局配置

```yaml
swarm:
  name: heterogeneous
  duration_s: 90
  topology: star
  aggregator_port: 5005
```

| 字段 | 值 | 目的 |
|------|-----|------|
| `name` | `heterogeneous` | 异构场景测试标识 |
| `duration_s` | 90 | 充足时间让所有场景充分运行 |
| `topology` | `star` | 星型拓扑，适合多传感器汇聚到协调器 |
| `aggregator_port` | 5005 | 标准聚合器端口 |

### 2. 节点异构配置详解

| 节点 | role | node_id | scenario | channel | tdm_slot | edge_tier | is_gateway | 场景描述 |
|------|------|---------|----------|---------|----------|-----------|------------|----------|
| 0 | coordinator | 0 | 0 | 6 | 0 | 2 | true | 空房间 + 完整边缘处理 + 网关 |
| 1 | sensor | 1 | 1 | 6 | 1 | - | - | 静态人物 |
| 2 | sensor | 2 | 2 | 6 | 2 | - | - | 行走人物 |
| 3 | sensor | 3 | 3 | 6 | 3 | - | - | **跌倒事件** |
| 4 | sensor | 4 | 5 | 11 | 4 | - | - | 信道扫描 |

**scenario 值详细说明**:

| scenario | 枚举值 | 场景名称 | 信号特征 | 测试目的 |
|----------|--------|----------|----------|----------|
| 0 | MOCK_SCENARIO_EMPTY | 空房间 | 低幅度噪声 | 基线/校准 |
| 1 | MOCK_SCENARIO_STATIC_PERSON | 静态人物 | 固定位置 + 呼吸调制 | 存在检测 |
| 2 | MOCK_SCENARIO_WALKING | 行走人物 | 移动反射体 | 运动检测 |
| 3 | MOCK_SCENARIO_FALL | 跌倒事件 | 突然相位加速 | **跌倒检测** |
| 5 | MOCK_SCENARIO_CHANNEL_SWEEP | 信道扫描 | 循环信道 1,6,11,36 | 多信道支持 |

### 3. 完整断言矩阵

```yaml
assertions:
  - all_nodes_boot              # 基础启动验证
  - no_crashes                  # 稳定性验证
  - tdm_no_collision            # 时隙冲突验证
  - all_nodes_produce_frames    # 数据生产验证
  - coordinator_receives_from_all  # 数据汇聚验证
  - fall_detected_by_node_3     # 跌倒检测验证 (关键)
  - no_heap_errors              # 内存健康验证
  - frame_rate_above: 12        # 性能验证
  - max_boot_time_s: 12         # 启动性能验证
```

**断言优先级分析**:

| 断言 | 严重程度 | 失败影响 | 实现复杂度 |
|------|----------|----------|------------|
| `all_nodes_boot` | FATAL | 测试无法继续 | 低 |
| `no_crashes` | FATAL | 系统不稳定 | 低 |
| `tdm_no_collision` | FAIL | 数据冲突 | 中 |
| `fall_detected_by_node_3` | WARN | 功能缺陷 | 高 |
| `frame_rate_above: 12` | WARN | 性能不足 | 中 |

---

## 具体技术实现

### 1. 跌倒检测场景实现 (Scenario 3)

**信号模型** (`firmware/esp32-csi-node/main/mock_csi.c:286-330`):

```c
// 跌倒发生在场景持续时间的 70% 处
uint32_t fall_start = (duration * 70) / 100;
uint32_t fall_end   = fall_start + (FALL_FRAME_COUNT * MOCK_CSI_INTERVAL_MS);

// 突然相位跳跃模拟快速向下运动
if (elapsed >= fall_start && elapsed < fall_end) {
    extra_phase = FALL_PHASE_JUMP;  // 3.14 弧度
}
```

**跌倒检测断言实现** (`scripts/qemu_swarm.py:660-668`):

```python
elif assert_name.startswith("fall_detected_by_node_"):
    target_id = int(assert_name.split("_")[-1])
    log_text = logs.get(target_id, "")
    found = bool(re.search(r"fall[_ ]?detect|fall[_ ]?event", log_text, re.IGNORECASE))
```

### 2. 信道扫描场景实现 (Scenario 5)

**信道切换逻辑** (`firmware/esp32-csi-node/main/mock_csi.c:385-398`):

```c
static const uint8_t s_sweep_channels[] = {1, 6, 11, 36};

// 每 20 帧 (1秒) 切换信道
if ((s_state.frame_count % 20) == 0 && s_state.frame_count > 0) {
    s_state.channel_idx = (s_state.channel_idx + 1) % SWEEP_CHANNEL_COUNT;
}
```

**节点 4 跨信道影响**:
- 节点 4 在信道 11 上运行扫描场景
- 其他节点固定在信道 6
- 验证系统在多信道环境下的隔离性

### 3. 边缘智能层级 (edge_tier)

**层级定义** (来自 ADR-039):

| tier | 名称 | 处理能力 |
|------|------|----------|
| 0 | raw | 原始 CSI 数据直传 |
| 1 | basic | 基础滤波 + 存在检测 |
| 2 | full | 完整处理: 双二阶滤波 + 生命体征 + 跌倒检测 |

**Coordinator 配置**:
```yaml
edge_tier: 2      # 完整边缘处理
is_gateway: true  # 同时作为网关转发到主机
```

### 4. 帧率断言实现

**正则匹配模式** (`scripts/qemu_swarm.py:670-692`):

```python
fps_pat = re.compile(r"(?:fps|frame.?rate)[=: ]+([0-9.]+)", re.IGNORECASE)
count_pat = re.compile(r"(?:frame[_ ]?count|frames)[=: ]+(\d+)", re.IGNORECASE)

# 优先匹配显式 FPS，否则从帧数估算
if best_fps is None and len(counts) >= 2:
    best_fps = float(counts[-1] - counts[0]) / max(len(counts) - 1, 1)
```

---

## 关键代码路径与文件引用

### 跌倒检测完整调用链

```
mock_csi.c:gen_fall()
    └── 生成跌倒信号 (70%时间点相位跳跃)
        └── edge_enqueue_csi() 
            └── edge_processing.c:edge_enqueue_csi()
                └── 信号处理流水线
                    ├── biquad_filter()      # ADR-039 双二阶滤波
                    ├── phase_unwrap()       # 相位解卷绕
                    ├── detect_fall()        # 跌倒检测算法
                    │   └── 检测相位加速度阈值
                    └── ESP_LOGI("fall detected")
                        └── qemu_node3.log
                            └── qemu_swarm.py:run_assertions()
                                └── 正则匹配 "fall[_ ]?detect"
```

### 异构场景数据流

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Sensor 1   │     │  Sensor 2   │     │  Sensor 3   │
│ Scenario 1  │     │ Scenario 2  │     │ Scenario 3  │
│ Static      │     │ Walking     │     │ Fall        │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           ▼
              ┌─────────────────────┐
              │   Coordinator 0     │
              │  Scenario 0 (Empty) │
              │  edge_tier=2        │
              │  is_gateway=true    │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │   Host Aggregator   │
              │     Port 5005       │
              └─────────────────────┘
```

### 关键文件引用

| 文件 | 作用 |
|------|------|
| `firmware/esp32-csi-node/main/mock_csi.c` | 10 种 CSI 场景生成实现 |
| `firmware/esp32-csi-node/main/edge_processing.c` | 边缘智能处理流水线 |
| `firmware/esp32-csi-node/main/fall_detector.c` | 跌倒检测算法 |
| `scripts/qemu_swarm.py` | Swarm 编排与断言执行 |
| `rust-port/wifi-densepose-rs/src/aggregator.rs` | 数据聚合器 |

---

## 依赖与外部交互

### 1. 跨节点依赖

| 依赖类型 | 描述 | 验证断言 |
|----------|------|----------|
| TDM 同步 | 节点 1-4 使用 TDM slot 1-4 | `tdm_no_collision` |
| 数据汇聚 | Coordinator 接收所有传感器数据 | `coordinator_receives_from_all` |
| 时序协调 | 跌倒事件在 70% 时间点触发 | `fall_detected_by_node_3` |

### 2. 固件配置依赖

```
CONFIG_CSI_MOCK_ENABLED=y
CONFIG_CSI_MOCK_SCENARIO_DURATION_MS=5000  # 5秒/场景
CONFIG_EDGE_TIER_FULL=y                     # edge_tier=2
CONFIG_FALL_DETECTION_ENABLED=y
```

### 3. 网络拓扑依赖

**Star 拓扑的 4 个 bridge**:
- `qemu-br0`: coordinator <-> sensor 1
- `qemu-br1`: coordinator <-> sensor 2
- `qemu-br2`: coordinator <-> sensor 3
- `qemu-br3`: coordinator <-> sensor 4

---

## 风险、边界与改进建议

### 1. 关键风险

| 风险 | 描述 | 概率 | 影响 |
|------|------|------|------|
| 跌倒检测假阴性 | 相位跳跃未被检测算法识别 | 中 | 功能测试失败 |
| 跨信道干扰 | 信道 11 与 6 的虚拟干扰 | 低 | 测试不稳定 |
| 帧率波动 | 90秒内帧率可能低于 12Hz | 中 | 性能断言失败 |
| TDM 延迟累积 | 4 个传感器时隙累积延迟 | 低 | 时序问题 |

### 2. 边界条件

- **最大节点数**: 5 个 (接近 star 拓扑的 practical 上限)
- **场景切换**: 若 `SCENARIO_ALL` 模式，5秒自动切换场景
- **信道切换**: 节点 4 每 1 秒切换一次信道
- **内存压力**: 5 个 QEMU 实例约 1GB RAM

### 3. 改进建议

1. **动态阈值跌倒检测**: 当前固定阈值，可改为自适应
2. **多跌倒源验证**: 扩展为 `fall_detected_by_any` 断言
3. **信道切换同步**: 添加跨信道协调机制
4. **性能基线**: 记录帧率历史数据用于趋势分析
5. **资源监控**: 添加 per-node 内存使用断言

### 4. 测试矩阵扩展建议

```yaml
# 建议添加的变体配置
heterogeneous_extended:
  nodes:
    - role: coordinator
      scenario: 0
      edge_tier: 2
    - role: sensor
      scenario: 3  # fall
    - role: sensor
      scenario: 4  # multi-person
    - role: sensor
      scenario: 6  # MAC filter
  assertions:
    - fall_detected_by_node_1
    - fall_detected_by_node_2  # 多人场景中的跌倒
```

---

## 附录: 信号处理流水线

```
┌─────────────────────────────────────────────────────────────┐
│                    Mock CSI Generator                       │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        │
│  │Scenario │→ │  I/Q    │→ │  RSSI   │→ │ Channel │        │
│  │Generator│  │ Generate│  │  Sim    │  │  Sim    │        │
│  └─────────┘  └────┬────┘  └─────────┘  └─────────┘        │
└────────────────────┼────────────────────────────────────────┘
                     │ edge_enqueue_csi()
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                  Edge Processing Pipeline                   │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        │
│  │  Ring   │→ │ Biquad  │→ │ Phase   │→ │ Feature │        │
│  │ Buffer  │  │ Filter  │  │ Unwrap  │  │ Extract │        │
│  └────┬────┘  └─────────┘  └─────────┘  └────┬────┘        │
│       │                                       │             │
│       │    ┌─────────┐  ┌─────────┐          │             │
│       └───→│ Presence│  │  Fall   │←─────────┘             │
│            │ Detect  │  │ Detect  │                        │
│            └────┬────┘  └────┬────┘                        │
│                 │            │                              │
│                 └────────────┼──────────────────────────────┘
│                              ▼
│                        ┌─────────┐
│                        │  UDP    │
│                        │ Output  │
│                        └────┬────┘
└─────────────────────────────┼─────────────────────────────────┘
                              ▼
                    Aggregator (Rust)
```
