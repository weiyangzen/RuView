# multi_node_test.rs 深入研究

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/tests/multi_node_test.rs`
- **大小**: 7,885 bytes
- **类型**: Rust 集成测试文件
- **关联 ADR**: ADR-068 (多节点状态隔离), ADR-018 (ESP32 CSI 帧格式)

---

## 场景与职责

### 测试目标
本测试文件验证 WiFi-DensePose 感知服务器的**多节点状态隔离**能力（ADR-068, #249）。核心场景是模拟多个 ESP32 设备（节点）同时向服务器发送 CSI（Channel State Information）数据，验证：

1. **节点状态隔离**: 每个节点拥有独立的状态，数据不交叉污染
2. **人员计数聚合**: 跨活跃节点的人员数量正确聚合
3. **过期节点剔除**: 离线的过期节点不参与聚合计算

### 测试特点
- **无需 QEMU**: 直接发送原始 UDP 数据包，不依赖硬件模拟
- **协议级测试**: 验证 ESP32 CSI 帧格式（ADR-018）和边缘生命体征数据包格式
- **规模测试**: 支持从单节点到 255 节点的全范围测试

---

## 功能点目的

### 1. CSI 帧构建器 (`build_csi_frame`)
构建符合 ADR-018 标准的 ESP32 CSI 帧，用于模拟设备发送的 WiFi 信道状态数据。

**帧格式** (20字节头部 + I/Q 数据):
```
[0..3]   magic: 0xC511_0001 (LE u32)      - 帧标识
[4]      node_id: u8                       - 节点标识 (1-255)
[5]      n_antennas: u8 = 1               - 天线数量
[6]      n_subcarriers: u8                - 子载波数量 (如 32)
[7]      reserved: u8 = 0                 - 保留
[8..9]   freq_mhz: u16 LE = 2437          - 信道频率 (Channel 6)
[10..13] sequence: u32 LE                 - 序列号
[14]     rssi: i8                         - 信号强度指示
[15]     noise_floor: i8 = -90            - 噪声基底
[16..19] reserved: u32 = 0                - 保留
[20..]   I/Q pairs: [i8, i8] * n_pairs    - I/Q 采样数据
```

**I/Q 数据生成算法**:
- 每个节点产生独特的幅度模式：`amplitude = 20.0 + node_id * 5.0 + sin(phase) * 10.0`
- 确保不同节点的 CSI 特征可区分，便于服务器计算差异化特征

### 2. 生命体征数据包构建器 (`build_vitals_packet`)
构建边缘设备上报的生命体征检测结果包（magic: 0xC511_0002）。

**包格式** (32字节):
```
[0..3]   magic: 0xC511_0002 (LE u32)
[4]      node_id: u8
[5]      flags: u8 (bit 0 = presence)
[6..7]   breathing_rate: u16 LE (15.0 * 100 = 1500)
[8..11]  heartrate: u32 LE (72.0 * 10000 = 720000)
[12]     rssi: i8
[13]     n_persons: u8                    - 检测到的人数
[14..15] reserved
[16..19] motion_energy: f32 LE
[20..23] presence_score: f32 LE
[24..27] timestamp_ms: u32 LE
[28..31] reserved
```

### 3. 多节点场景测试

| 测试函数 | 目的 | 规模 |
|---------|------|------|
| `test_csi_frame_builder_valid` | 验证帧构建器输出格式正确 | 单帧 |
| `test_vitals_packet_builder_valid` | 验证生命体征包格式 | 单包 |
| `test_different_nodes_produce_different_frames` | 验证节点间 I/Q 数据差异 | 2 节点 |
| `test_multi_node_udp_send` | 基础 UDP 发送冒烟测试 | 5 节点 × 10 帧 |
| `test_frame_sizes` | 边界测试：各种子载波数量 | 8 种配置 |
| `test_mesh_simulation_pattern` | 模拟真实网络：不同发送频率 + 节点离线 | 5 节点 × 20 tick |
| `test_large_mesh_100_nodes` | 大规模节点压力测试 | 100 节点 × 10 帧 |
| `test_max_nodes_255` | 最大节点数测试 (u8 上限) | 255 节点 |

---

## 具体技术实现

### 关键流程

#### 1. CSI 帧生成流程
```rust
fn build_csi_frame(node_id, seq, rssi, n_sub) -> Vec<u8>
├── 计算 I/Q 对数量: n_pairs = n_sub * n_antennas
├── 分配缓冲区: 20 + n_pairs * 2 字节
├── 写入头部 (20字节)
│   ├── Magic: 0xC511_0001 (LE)
│   ├── node_id, n_antennas=1, n_subcarriers
│   ├── freq_mhz = 2437 (Channel 6)
│   ├── sequence (LE u32)
│   ├── rssi, noise_floor=-90
│   └── reserved (zeroed)
└── 生成 I/Q 数据 (节点特异性)
    ├── phase = (i + node_id * 0.5) * 0.3
    ├── amplitude = 20.0 + node_id * 5.0 + sin(phase) * 10.0
    ├── i_val = amplitude * cos(phase)
    └── q_val = amplitude * sin(phase)
```

#### 2. Mesh 模拟模式 (`test_mesh_simulation_pattern`)
```rust
for tick in 0..20 {
    // 节点 1-3: 每个 tick 发送 (高频活跃)
    for nid in 1..=3 { send_csi(nid, tick); }
    
    // 节点 4: 每 2 个 tick 发送一次 (中频)
    if tick % 2 == 0 { send_csi(4, tick/2); }
    
    // 节点 5: tick < 5 时发送，之后离线 (模拟故障)
    if tick < 5 { send_csi(5, tick); }
}
// 预期: 3*20 + 10 + 5 = 75 帧
```

### 数据结构

#### ESP32 CSI 帧头部
```rust
// 内存布局（小端序）
struct CsiFrameHeader {
    magic: u32,           // 0xC511_0001
    node_id: u8,
    n_antennas: u8,
    n_subcarriers: u8,
    reserved: u8,
    freq_mhz: u16,        // 2437 = Channel 6
    sequence: u32,
    rssi: i8,
    noise_floor: i8,
    reserved2: [u8; 4],
}
```

#### 边缘生命体征包
```rust
struct VitalsPacket {
    magic: u32,           // 0xC511_0002
    node_id: u8,
    flags: u8,            // bit 0: presence
    breathing_rate: u16,  // 0.01 BPM 精度
    heartrate: u32,       // 0.0001 BPM 精度
    rssi: i8,
    n_persons: u8,
    // ... 填充至 32 字节
}
```

### 协议与命令

#### UDP 通信
- **目标地址**: `127.0.0.1:5005` (服务器默认端口)
- **发送方式**: 非阻塞，超时 50-100ms
- **容错**: 无监听者时不失败（`let _ = sock.send_to(...)`）

---

## 关键代码路径与文件引用

### 测试文件内部结构
```
multi_node_test.rs
├── 辅助函数
│   ├── build_csi_frame()       [行 28-64]
│   ├── build_vitals_packet()   [行 67-92]
│   └── 测试用例
│       ├── test_csi_frame_builder_valid      [行 94-102]
│       ├── test_vitals_packet_builder_valid  [行 104-112]
│       ├── test_different_nodes_produce_different_frames [行 114-120]
│       ├── test_multi_node_udp_send          [行 125-151]
│       ├── test_frame_sizes                  [行 155-162]
│       ├── test_mesh_simulation_pattern      [行 167-199]
│       ├── test_large_mesh_100_nodes         [行 203-218]
│       └── test_max_nodes_255                [行 221-233]
```

### 外部依赖
- **标准库**: `std::net::UdpSocket`, `std::time::Duration`
- **被测服务器**: 监听 UDP 5005 端口的服务（未在本文件实现）

### 相关实现文件
| 文件 | 关系 | 说明 |
|------|------|------|
| `src/main.rs` | 被测 | 服务器主入口，应处理 CSI 帧解析 |
| `src/lib.rs` | 被测 | 库导出，可能包含 CSI 处理模块 |

---

## 依赖与外部交互

### 运行时依赖
1. **UDP Socket**: 绑定随机端口 (`0.0.0.0:0`) 发送数据
2. **目标服务器**: `127.0.0.1:5005`（可选，测试不依赖响应）

### 协议依赖
- **ADR-018**: ESP32 CSI 帧格式规范
- **ADR-068**: 多节点状态隔离架构决策

### 测试矩阵覆盖

| 维度 | 覆盖范围 |
|------|----------|
| 节点数量 | 1, 2, 3, 5, 7, 100, 255 |
| 子载波数 | 1, 16, 32, 52, 56, 64, 128 |
| 发送频率 | 每 tick, 每 2 tick, 前 N tick |
| 帧类型 | CSI 帧 + Vitals 包 |

---

## 风险、边界与改进建议

### 当前风险

1. **无响应验证**
   - 测试仅验证发送不 panic，不验证服务器正确处理
   - `let _ = sock.send_to(...)` 忽略所有错误
   - **建议**: 添加服务器响应验证或至少验证端口可连接

2. **硬编码端口**
   - 服务器端口 5005 硬编码，若配置变更测试失效
   - **建议**: 从环境变量或配置文件读取端口

3. **时间敏感测试缺失**
   - 未测试节点过期检测（stale node exclusion）
   - **建议**: 添加延时测试验证过期节点被剔除

4. **数据内容验证不足**
   - I/Q 数据仅验证不同节点产生不同帧
   - **建议**: 添加 CRC 或校验和验证

### 边界情况

| 边界 | 当前处理 | 建议 |
|------|----------|------|
| node_id = 0 | 未测试 | 添加边界测试 |
| node_id = 255 | 已测试 (`test_max_nodes_255`) | 良好 |
| n_subcarriers = 0 | 未测试 | 添加异常处理测试 |
| 空 UDP 发送 | 已处理（忽略错误） | 良好 |
| 网络分区 | 未模拟 | 添加故障注入测试 |

### 改进建议

1. **添加集成验证端点**
   ```rust
   // 建议添加：查询服务器节点状态 API
   let nodes = query_server_nodes().await;
   assert_eq!(nodes.len(), 5); // 验证 5 个节点被识别
   ```

2. **并发发送测试**
   ```rust
   // 建议添加：并发 UDP 发送测试
   use std::thread;
   let handles: Vec<_> = (0..10).map(|i| {
       thread::spawn(move || send_from_node(i))
   }).collect();
   ```

3. **数据完整性验证**
   - 添加序列号追踪，验证服务器按序处理
   - 验证节点间数据隔离（A 节点数据不影响 B 节点状态）

4. **性能基准**
   - 当前 `test_large_mesh_100_nodes` 仅验证功能
   - 建议添加延迟和吞吐量基准断言

5. **协议版本兼容性**
   - 测试不同 magic 版本的处理
   - 验证向前/向后兼容性

### 代码质量评分
- **覆盖率**: ★★★★☆ (功能覆盖良好，但缺少响应验证)
- **可维护性**: ★★★★☆ (代码清晰，但硬编码较多)
- **文档**: ★★★★★ (详细注释和 ADR 引用)
- **边界测试**: ★★★☆☆ (缺少异常和错误路径测试)
