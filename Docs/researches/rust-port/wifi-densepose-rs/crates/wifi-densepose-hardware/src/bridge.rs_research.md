# bridge.rs 深度研究文档

## 场景与职责

`bridge.rs` 实现 ADR-018 Layer 3 的 CSI 数据桥接层，负责将硬件层解析的 `CsiFrame`（I/Q 原始数据对）转换为检测管道可用的 `CsiData` 格式（幅度/相位向量）。这是 WiFi-DensePose 数据流中的关键转换节点，连接硬件抽象层与上层机器学习管道。

### 核心定位
- **输入**: `CsiFrame`（来自 ESP32 解析器或其他硬件源）
- **输出**: `CsiData`（供 DensePose 检测管道使用）
- **设计原则**: 无 `ndarray` 依赖，使用原生 `Vec<f64>` 保证轻量化和可移植性

---

## 功能点目的

### 1. CsiData 数据结构
定义管道就绪的 CSI 数据格式，包含：
- **时间戳**: Unix 毫秒级时间戳
- **节点标识**: 0-255 的节点 ID
- **天线配置**: 天线数量和子载波数量
- **信号特征**: 幅度向量（`sqrt(I² + Q²)`）和相位向量（`atan2(Q, I)`）
- **射频元数据**: RSSI、噪声底、信道频率、序列号

### 2. I/Q 到幅度/相位转换
- **数学运算**: 对每个子载波执行极坐标转换
  - 幅度: `sqrt(i² + q²)` —— 信号强度
  - 相位: `atan2(q, i)` —— 信号相位角
- **内存布局**: 天线优先（antenna-major）的扁平向量存储

### 3. SNR 计算
提供辅助方法计算信噪比: `SNR = RSSI - noise_floor`

---

## 具体技术实现

### 关键数据结构

```rust
#[derive(Debug, Clone)]
pub struct CsiData {
    pub timestamp_unix_ms: u64,
    pub node_id: u8,
    pub n_antennas: usize,
    pub n_subcarriers: usize,
    pub amplitude: Vec<f64>,      // 长度 = n_antennas * n_subcarriers
    pub phase: Vec<f64>,          // 长度 = n_antennas * n_subcarriers
    pub rssi_dbm: i8,
    pub noise_floor_dbm: i8,
    pub channel_freq_mhz: u32,
    pub sequence: u32,
}
```

### 核心转换流程

```rust
impl From<CsiFrame> for CsiData {
    fn from(frame: CsiFrame) -> Self {
        // 1. 提取维度信息
        let n_antennas = frame.metadata.n_antennas as usize;
        let n_subcarriers = frame.metadata.n_subcarriers as usize;
        let total = frame.subcarriers.len();

        // 2. 预分配输出向量
        let mut amplitude = Vec::with_capacity(total);
        let mut phase = Vec::with_capacity(total);

        // 3. 逐子载波 I/Q 转换
        for sc in &frame.subcarriers {
            let i = sc.i as f64;
            let q = sc.q as f64;
            amplitude.push((i * i + q * q).sqrt());  // 幅度计算
            phase.push(q.atan2(i));                  // 相位计算
        }

        // 4. 组装 CsiData
        CsiData { /* ... */ }
    }
}
```

### 数学计算细节

| 计算项 | 公式 | 说明 |
|--------|------|------|
| 幅度 | `√(I² + Q²)` | 欧几里得范数，表示信号强度 |
| 相位 | `atan2(Q, I)` | 四象限反正切，范围 [-π, π] |
| SNR | `RSSI - noise_floor` | 信噪比（dB）|

---

## 关键代码路径与文件引用

### 当前文件内路径
- **行 10-34**: `CsiData` 结构体定义
- **行 36-41**: SNR 计算方法
- **行 43-74**: `From<CsiFrame>` 转换实现
- **行 76-169**: 单元测试套件

### 上游依赖（输入）
- `crate::csi_frame::CsiFrame` —— 硬件解析后的原始帧数据
- `crate::csi_frame::CsiMetadata` —— 帧元数据
- `crate::csi_frame::SubcarrierData` —— 单个子载波 I/Q 数据

### 下游消费（输出）
- 被 `wifi-densepose-core` 或检测管道消费
- 通过 `lib.rs` 公开导出: `pub use bridge::CsiData`

### 测试覆盖
- `test_bridge_from_known_iq`: 验证已知 I/Q 值的转换准确性
- `test_bridge_multi_antenna`: 验证多天线场景（2 天线 × 3 子载波）
- `test_bridge_snr_computation`: 验证 SNR 计算（-45 - (-90) = 45dB）
- `test_bridge_preserves_metadata`: 验证元数据完整性

---

## 依赖与外部交互

### 内部依赖
| 模块 | 用途 |
|------|------|
| `csi_frame.rs` | `CsiFrame`, `CsiMetadata`, `SubcarrierData`, `AntennaConfig`, `Bandwidth` |
| `lib.rs` | 模块注册和公开导出 |

### 外部 crate 依赖
| Crate | 用途 |
|-------|------|
| `chrono::Utc` | 测试中的时间戳生成 |

### 无外部运行时依赖
- 纯计算模块，无 IO、无网络、无异步
- 可在 `no_std` 环境使用（需适配）

---

## 风险、边界与改进建议

### 已知风险

1. **精度损失风险**
   - I/Q 值从 `i16` 转换为 `f64` 时，小信号可能受浮点精度影响
   - 建议: 对极小值添加数值稳定性处理

2. **内存分配**
   - 每次转换分配两个 `Vec<f64>`，高频场景可能引发 GC 压力
   - 建议: 考虑使用对象池或预分配缓冲区

3. **无维度校验**
   - 转换时假设 `subcarriers.len() == n_antennas * n_subcarriers`
   - 若解析器输出不一致，可能导致数据错位

### 边界条件

| 场景 | 行为 |
|------|------|
| 空子载波列表 | 产生空幅度/相位向量，长度 0 |
| I=Q=0 | 幅度=0，相位=0（atan2(0,0) 定义为 0）|
| 单天线单载波 | 正常工作，向量长度 1 |
| 多天线（最多 4） | 正常工作，天线优先布局 |

### 改进建议

1. **性能优化**
   ```rust
   // 考虑使用 SIMD 批量计算
   #[cfg(target_arch = "x86_64")]
   use std::arch::x86_64::*;
   ```

2. **零拷贝优化**
   - 探索使用 `ArrayView` 或自定义缓冲区避免重复分配

3. **增强验证**
   - 添加 `debug_assert!` 验证维度一致性
   - 添加幅度/相位范围合理性检查

4. **扩展性**
   - 考虑支持可选的特征提取（如导频子载波提取）
   - 考虑添加校准数据应用接口

### 架构契合度
- ✅ 符合 ADR-018 Layer 3 规范
- ✅ 无 mock 数据，纯转换逻辑
- ✅ 无硬件编译时依赖
- ⚠️ 可考虑与 `csi_frame.rs` 的 `to_amplitude_phase()` 方法统一实现避免代码重复
