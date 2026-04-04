# multi_node_test.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/tests/multi_node_test.rs`
- **类型**: 集成测试文件（Integration Test）
- **关联 ADR**: ADR-068 (多节点状态隔离), ADR-018 (ESP32 CSI 帧格式)
- **关联 Issue**: #249 (多节点支持)

### 1.2 核心职责
本测试文件验证 WiFi-DensePose 感知服务器的**多节点部署场景**下的核心能力：

1. **每节点状态隔离**: 确保不同 ESP32 节点的数据在服务器端保持独立，避免交叉污染
2. **人数统计聚合**: 验证跨多个活动节点的人数检测能正确聚合
3. **陈旧节点排除**: 确保离线/超时节点不会参与聚合计算

### 1.3 测试特点
- **无需 QEMU**: 直接通过 UDP 发送原始数据包，不依赖硬件模拟
- **纯软件测试**: 使用模拟的 ESP32 CSI 帧格式进行端到端验证
- **边界测试**: 覆盖 1-255 个节点的规模测试

---

## 2. 功能点目的

### 2.1 CSI 帧构建器 (`build_csi_frame`)

**目的**: 生成符合 ADR-018 规范的 ESP32 CSI 二进制帧，用于模拟多节点数据流。

**帧格式** (20 bytes header + I/Q payload):
```
[0..3]   magic: 0xC511_0001 (LE u32)      - 帧标识
[4]      node_id: u8                       - 节点标识 (1-255)
[5]      n_antennas: u8                    - 天线数量 (通常为 1)
[6]      n_subcarriers: u8                 - 子载波数量 (如 32)
[7]      reserved: u8                      - 保留字节
[8..9]   freq_mhz: u16 LE                 - 频率 (如 2437 MHz = Channel 6)
[10..13] sequence: u32 LE                 - 序列号
[14]     rssi: i8                         - 信号强度 (dBm)
[15]     noise_floor: i8                  - 噪声基底
[16..19] reserved                         - 保留
[20..]   I/Q pairs: n_antennas * n_subcarriers * 2 bytes
```

**节点特异性模式**: 
- 每个节点的 I/Q 数据根据 `node_id` 生成不同的幅度模式
- 确保服务器能区分不同节点的特征

### 2.2 生命体征数据包构建器 (`build_vitals_packet`)

**目的**: 生成符合 ADR-039 规范的 ESP32 边缘生命体征数据包 (magic 0xC511_0002)。

**包格式** (32 bytes):
```
[0..3]   magic: 0xC511_0002 (LE u32)
[4]      node_id: u8
[5]      flags: u8                        - presence(0x01), fall(0x02), motion(0x04)
[6..7]   breathing_rate: u16 LE (x100)   - 呼吸率 (BPM * 100)
[8..11]  heartrate: u32 LE (x10000)      - 心率 (BPM * 10000)
[12]     rssi: i8
[13]     n_persons: u8                   - 检测到的人数
[14..15] reserved
[16..19] motion_energy: f32 LE
[20..23] presence_score: f32 LE
[24..27] timestamp_ms: u32 LE
[28..31] reserved
```

### 2.3 测试用例矩阵

| 测试函数 | 目的 | 覆盖场景 |
|---------|------|---------|
| `test_csi_frame_builder_valid` | 验证帧构建器正确性 | 基础帧格式验证 |
| `test_vitals_packet_builder_valid` | 验证生命体征包构建器 | 边缘数据包格式 |
| `test_different_nodes_produce_different_frames` | 节点特异性验证 | 确保不同 node_id 产生不同 I/Q 模式 |
| `test_multi_node_udp_send` | UDP 发送冒烟测试 | 5 个节点各发送 10 帧 CSI + 1 帧 vitals |
| `test_frame_sizes` | 边界测试 | 1, 16, 32, 52, 56, 64, 128 子载波 |
| `test_mesh_simulation_pattern` | 真实场景模拟 | 不同发送频率模式 (1-3: 每 tick, 4: 隔 tick, 5: 5 tick 后停止) |
| `test_large_mesh_100_nodes` | 规模测试 | 100 节点 × 10 帧 = 1000 帧 |
| `test_max_nodes_255` | 极限测试 | 255 节点 (u8 node_id 最大值) |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CSI 帧生成流程
```rust
fn build_csi_frame(node_id, seq, rssi, n_sub) -> Vec<u8>
1. 计算 I/Q 对数: n_pairs = n_sub
2. 分配缓冲区: 20 + n_pairs * 2 字节
3. 写入 magic: 0xC511_0001 (LE)
4. 写入 header 字段 (node_id, n_antennas, n_subcarriers, freq_mhz, seq, rssi, noise_floor)
5. 生成节点特异性 I/Q 数据:
   - phase = (i + node_id * 0.5) * 0.3
   - amplitude = 20.0 + node_id * 5.0 + sin(phase) * 10.0
   - i_val = amplitude * cos(phase)
   - q_val = amplitude * sin(phase)
6. 返回完整帧
```

#### 3.1.2 多节点 UDP 发送流程
```rust
fn test_multi_node_udp_send()
1. 绑定 UDP socket: "0.0.0.0:0" (随机端口)
2. 设置写超时: 100ms
3. 对 node_ids [1,2,3,5,7]:
   - 每个节点发送 10 帧 CSI (seq 0-9)
   - 目标地址: "127.0.0.1:5005" (服务器默认端口)
4. 发送 vitals 包 (每个节点 1 个)
5. 断言成功完成
```

#### 3.1.3 Mesh 模拟模式
```rust
fn test_mesh_simulation_pattern()
for tick in 0..20:
    // 节点 1-3: 每 tick 发送 (高频节点)
    for nid in 1..=3:
        send_csi_frame(nid, tick)
    
    // 节点 4: 隔 tick 发送 (中频节点)
    if tick % 2 == 0:
        send_csi_frame(4, tick/2)
    
    // 节点 5: 前 5 tick 发送，之后停止 (模拟离线)
    if tick < 5:
        send_csi_frame(5, tick)

// 期望: 3*20 + 10 + 5 = 75 帧
```

### 3.2 数据结构

#### 3.2.1 CSI 帧内存布局
```
Offset  Size  Field
0x00    4     magic (0xC511_0001 LE)
0x04    1     node_id
0x05    1     n_antennas
0x06    1     n_subcarriers
0x07    1     reserved
0x08    2     freq_mhz (2437 LE)
0x0A    4     sequence (LE)
0x0E    1     rssi
0x0F    1     noise_floor
0x10    4     reserved
0x14    2*n   I/Q pairs (i8, i8)
```

#### 3.2.2 Vitals 包内存布局
```
Offset  Size  Field
0x00    4     magic (0xC511_0002 LE)
0x04    1     node_id
0x05    1     flags
0x06    2     breathing_rate (x100)
0x08    4     heartrate (x10000)
0x0C    1     rssi
0x0D    1     n_persons
0x0E    2     reserved
0x10    4     motion_energy (f32 LE)
0x14    4     presence_score (f32 LE)
0x18    4     timestamp_ms
0x1C    4     reserved
```

### 3.3 协议与命令

#### 3.3.1 服务器端多节点处理协议
服务器在 `main.rs` 中使用 `HashMap<u8, NodeState>` 管理多节点状态：

```rust
// AppStateInner 中的节点状态管理
node_states: HashMap<u8, NodeState>,  // Key: node_id, Value: 节点状态
```

每个 `NodeState` 包含独立的：
- `frame_history`: 帧历史缓冲区
- `vital_detector`: 生命体征检测器实例
- `smoothed_*`: 平滑后的各类指标
- `last_frame_time`: 最后帧时间戳 (用于陈旧检测)

#### 3.3.2 帧解析流程 (服务器端)
```rust
fn parse_esp32_frame(buf: &[u8]) -> Option<Esp32Frame>
1. 验证 buf.len() >= 20
2. 验证 magic == 0xC511_0001
3. 解析 header 字段
4. 计算 n_pairs = n_antennas * n_subcarriers
5. 验证 buf.len() >= 20 + n_pairs * 2
6. 解析 I/Q 数据为 amplitudes 和 phases
7. 返回 Esp32Frame
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件内部调用图
```
multi_node_test.rs
├── build_csi_frame() ──────────────────────────┐
├── build_vitals_packet() ──────────────────────┤
│                                               │
├── test_csi_frame_builder_valid() ─────────────┤
├── test_vitals_packet_builder_valid() ─────────┤
├── test_different_nodes_produce_different_frames()
├── test_multi_node_udp_send() ─────────────────┼──► UdpSocket::send_to("127.0.0.1:5005")
├── test_frame_sizes() ─────────────────────────┤
├── test_mesh_simulation_pattern() ─────────────┤
├── test_large_mesh_100_nodes() ────────────────┤
└── test_max_nodes_255() ───────────────────────┘
```

### 4.2 服务器端关联代码路径
```
src/main.rs
├── parse_esp32_frame() @ line 684-745
│   └── 解析 ADR-018 CSI 帧
├── parse_esp32_vitals() @ line 596-628
│   └── 解析 ADR-039 Vitals 包
├── NodeState @ line 301-331
│   └── 每节点独立状态
├── AppStateInner.node_states @ line 515
│   └── HashMap<u8, NodeState> 多节点管理
├── smooth_and_classify_node() @ line 1220-1254
│   └── 每节点分类平滑
└── smooth_vitals_node() @ line 1357-1403
    └── 每节点生命体征平滑
```

### 4.3 相关文件引用

| 文件 | 关联内容 |
|------|---------|
| `src/main.rs` | 多节点状态管理、帧解析、UDP 服务器 (port 5005) |
| `src/vital_signs.rs` | VitalSignDetector 实现 |
| `src/rvf_container.rs` | 配置持久化 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 |
|------|------|
| `std::net::UdpSocket` | UDP 客户端发送测试帧 |
| `std::time::Duration` | 设置 socket 超时 |

### 5.2 服务器依赖

测试需要服务器在 `127.0.0.1:5005` 监听 UDP 数据包。服务器通过 `tokio::net::UdpSocket` 实现：

```rust
// src/main.rs 中的 UDP 服务器初始化
let udp_socket = UdpSocket::bind(format!("{}:{}", bind_addr, udp_port)).await?;
```

### 5.3 协议版本依赖

| Magic | 协议 | 用途 |
|-------|------|------|
| 0xC511_0001 | ADR-018 | CSI 数据帧 |
| 0xC511_0002 | ADR-039 | 边缘生命体征 |
| 0xC511_0004 | ADR-040 | WASM 输出 (本测试未使用) |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试局限性
- **无服务器断言**: 测试仅验证帧能发送不 panic，不验证服务器正确处理
- **无状态验证**: 无法验证服务器内部节点状态是否正确隔离
- **硬编码端口**: 使用 5005 端口，如果服务器未运行或端口被占用，测试仍通过

#### 6.1.2 边界条件
- **最大节点数**: 255 (u8 限制)，但实际服务器内存可能成为瓶颈
- **帧大小**: 20 + 2*n_subcarriers，最大约 276 bytes (128 subcarriers)
- **UDP 包大小**: 未测试超过 MTU (1500 bytes) 的大包场景

### 6.2 改进建议

#### 6.2.1 测试增强
```rust
// 建议: 添加服务器响应验证
#[test]
fn test_server_acknowledges_frames() {
    // 1. 启动测试服务器
    // 2. 发送帧并等待确认
    // 3. 验证服务器返回的节点状态
}
```

#### 6.2.2 边界测试扩展
- 添加 **0 节点**测试 (空 HashMap 处理)
- 添加 **重复 node_id**测试 (节点重启场景)
- 添加 **乱序序列号**测试 (网络抖动场景)
- 添加 **超时陈旧节点**测试 (验证 5 秒超时逻辑)

#### 6.2.3 性能测试
- 添加 **持续压力测试** (1000 帧/秒 × 10 分钟)
- 添加 **内存泄漏检测** (验证 NodeState 正确清理)

### 6.3 架构改进建议

#### 6.3.1 节点状态清理
当前服务器使用 `last_frame_time` 检测陈旧节点，但从不清理 `node_states` HashMap：

```rust
// 建议: 定期清理离线节点
fn cleanup_stale_nodes(&mut self, timeout: Duration) {
    let now = Instant::now();
    self.node_states.retain(|_, ns| {
        ns.last_frame_time.map(|t| t.elapsed() < timeout).unwrap_or(false)
    });
}
```

#### 6.3.2 节点发现协议
当前 node_id 由 ESP32 硬编码，建议添加自动发现协议：
- 节点广播 Hello 包
- 服务器分配/确认 node_id
- 支持动态节点加入/离开

### 6.4 监控与可观测性

建议添加以下指标：
- `node_frames_received_total{node_id}`: 每节点接收帧数
- `node_last_seen_timestamp{node_id}`: 每节点最后活跃时间
- `node_state_size_bytes`: 每节点状态内存占用
- `person_count_per_node{node_id}`: 每节点检测到的人数

---

## 7. 总结

`multi_node_test.rs` 是 WiFi-DensePose 多节点部署场景的基础集成测试，主要验证：

1. **协议兼容性**: 确保客户端能正确生成 ADR-018/ADR-039 格式的数据包
2. **规模可行性**: 验证系统能处理 1-255 个节点的数据流
3. **网络鲁棒性**: 验证 UDP 发送在各种场景下不 panic

测试采用**黑盒冒烟测试**策略，适合 CI 快速验证，但需要配合服务器端单元测试和端到端测试才能获得完整覆盖。
