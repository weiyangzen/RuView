# fingerprint.rs 深度研究文档

## 场景与职责

`fingerprint.rs` 实现了基于CSI（Channel State Information）的生物特征指纹系统，用于在信号丢失后重新识别幸存者。这是WiFi DensePose系统的核心组件之一，解决了灾难救援场景中的关键问题：当幸存者暂时离开检测范围或信号被遮挡后，如何在其再次出现时确认这是同一个个体而非新目标。

**核心职责：**
1. 从生命体征读数中提取稳定的生物特征指纹
2. 在信号间隙后重新识别同一幸存者（Re-identification）
3. 通过指数移动平均（EMA）持续更新指纹以适应生理变化
4. 提供加权归一化的距离度量用于匹配判断

---

## 功能点目的

### 1. CsiFingerprint 结构体

指纹包含四个维度的特征：

| 特征 | 权重 | 归一化范围 | 说明 |
|------|------|-----------|------|
| breathing_rate_bpm | 0.40 | 0-30 bpm | 呼吸频率，主要识别特征 |
| breathing_amplitude | 0.25 | 0-1 | 呼吸幅度，相对强度 |
| heartbeat_rate_bpm | 0.20 | 40-120 bpm | 心率（可选） |
| location_hint | 0.15 | 20米 | 最后已知位置 |

**设计 rationale：**
- 呼吸频率权重最高（40%）：在CSI信号中最稳定、最独特的特征
- 位置权重最低（15%）：人员在移动，位置会变化
- 心率为可选特征：并非总能检测到，缺失时权重会重新分配

### 2. 指纹创建与更新

**`from_vitals`** - 从单次读数创建初始指纹：
- 提取呼吸率和幅度（如可用）
- 提取心率（如可用）
- 使用提供的位置或默认原点
- sample_count 初始化为 1

**`update_from_vitals`** - EMA 更新机制：
```rust
const ALPHA: f32 = 0.3;  // 新观测值的权重
new_value = 0.7 * old + 0.3 * observation
```

- 历史数据保留 70% 权重，新观测占 30%
- 心率处理特殊：支持从无到有、更新、保持不变的多种情况
- sample_count 每次更新递增

### 3. 距离计算与匹配

**加权归一化欧氏距离：**

```
distance = Σ(w_i * Δ_feature_i / range_i) / Σ(w_i)
```

**权重重新分配机制：**
当任一指指纹缺少心率数据时，0.20 的心率权重按比例重新分配给其他三个特征，确保总权重始终为 1.0。

**匹配阈值：**
- 建议阈值：~0.35（典型室内环境）
- 需根据实际操作条件调整

---

## 具体技术实现

### 关键数据结构

```rust
pub struct CsiFingerprint {
    pub breathing_rate_bpm: f32,      // 呼吸频率
    pub breathing_amplitude: f32,     // 呼吸幅度 [0,1]
    pub heartbeat_rate_bpm: Option<f32>, // 心率（可选）
    pub location_hint: [f32; 3],      // 最后位置 [x,y,z]
    pub sample_count: u32,            // 采样计数
}
```

### 核心算法流程

**1. 距离计算流程：**
```
1. 计算各特征的归一化差值
   - d_breathing_rate = |a - b| / 30.0
   - d_breathing_amp = |a - b| / 1.0
   - d_location = euclidean_distance / 20.0
   
2. 处理心率（如两者都有）
   - d_heartbeat = |a - b| / 80.0
   - effective_w_heartbeat = 0.20
   
3. 权重重新分配（如需要）
   - total_weight = 0.40 + 0.25 + effective_w_heartbeat + 0.15
   - scale = 1.0 / total_weight
   
4. 计算加权距离
   - distance = (0.4*d_rate + 0.25*d_amp + heartbeat_term + 0.15*d_loc) * scale
```

**2. EMA 更新流程：**
```
对于每个特征：
  new = (1 - ALPHA) * old + ALPHA * observation
  其中 ALPHA = 0.3
```

### 关键代码路径

| 函数 | 行号 | 复杂度 | 说明 |
|------|------|--------|------|
| `from_vitals` | 59-79 | O(1) | 创建初始指纹 |
| `update_from_vitals` | 88-130 | O(1) | EMA 更新 |
| `distance` | 144-191 | O(1) | 加权距离计算 |
| `matches` | 194-196 | O(1) | 阈值判断 |

---

## 关键代码路径与文件引用

### 内部依赖

```
fingerprint.rs
├── domain::vital_signs::VitalSignsReading  (domain/vital_signs.rs)
│   ├── breathing: Option<BreathingPattern>
│   │   ├── rate_bpm: f32
│   │   └── amplitude: f32
│   └── heartbeat: Option<HeartbeatSignature>
│       └── rate_bpm: f32
└── domain::coordinates::Coordinates3D  (domain/coordinates.rs)
    ├── x: f64
    ├── y: f64
    └── z: f64
```

### 被调用方

指纹系统主要在 `tracker.rs` 中被使用：

```rust
// tracker.rs 中的使用场景

// 1. 创建新track时初始化指纹
let fingerprint = CsiFingerprint::from_vitals(&obs.vital_signs, obs.position.as_ref());

// 2. 更新匹配track的指纹
self.tracks[track_idx]
    .fingerprint
    .update_from_vitals(&obs.vital_signs, obs.position.as_ref());

// 3. Re-ID：计算Lost track与观测的指纹距离
let dist = self.tracks[track_idx].fingerprint.distance(&obs_fp);
if dist < self.config.reid_threshold { /* 匹配成功 */ }
```

---

## 依赖与外部交互

### 编译依赖

**Cargo.toml 依赖：**
- 无直接外部依赖（纯标准库实现）
- 测试依赖：`domain` 模块的测试辅助函数

### 运行时数据流

```
感知管道
    │
    ▼
VitalSignsReading ──► CsiFingerprint::from_vitals() ──► 初始指纹
    │
    │   后续观测
    ▼
    CsiFingerprint::update_from_vitals() ──► 更新指纹
    │
    ▼
Lost Track ◄──distance()──► 新观测 ──► Re-ID 决策
```

### 配置参数交互

指纹系统从 `TrackerConfig` 获取：
- `reid_threshold: f32` - 重识别距离阈值（默认 0.35）

---

## 风险、边界与改进建议

### 已知风险

**1. 心率缺失时的识别精度下降**
- **风险**：当心率不可用时，仅依赖呼吸和位置特征，可能增加误匹配率
- **缓解**：权重重新分配机制确保剩余特征权重和为1，但区分度降低

**2. 多人呼吸率相近时的混淆**
- **风险**：如果两名幸存者的呼吸频率相似（如都是15-16 bpm），仅靠呼吸特征难以区分
- **当前缓解**：位置特征（15%权重）提供空间区分

**3. 位置变化导致的匹配失败**
- **风险**：幸存者在Lost期间移动较远位置，location_hint可能过时
- **当前缓解**：位置权重仅15%，且EMA更新会逐渐适应新位置

### 边界条件

| 边界情况 | 处理方式 | 潜在问题 |
|---------|---------|---------|
| 呼吸数据缺失 | rate=0.0, amp=0.0 | 可能导致与真正呼吸率为0的幸存者混淆 |
| 位置为None | 使用原点[0,0,0] | 多个无位置观测会聚集在原点，增加误匹配 |
| 心率从无到有 | 直接采用新值 | 首次心率可能不稳定 |
| 样本数溢出 | u32 最大约42亿 | 实际运行中几乎不可能达到 |

### 改进建议

**1. 自适应权重机制（高优先级）**
```rust
// 根据信号质量动态调整权重
pub fn adaptive_distance(&self, other: &CsiFingerprint, signal_quality: f32) -> f32 {
    // 信号质量高时增加心率权重
    // 信号质量低时依赖呼吸和位置
}
```

**2. 指纹老化机制（中优先级）**
```rust
// 随着时间推移，逐渐降低旧指纹的置信度
pub fn confidence_decay(&self, elapsed_secs: f64) -> f32 {
    // 长时间未更新的指纹置信度下降
}
```

**3. 多模态特征扩展（低优先级）**
- 引入运动模式特征（MovementProfile）
- 考虑加入信号强度模式作为辅助特征

**4. 阈值自适应（中优先级）**
```rust
// 根据环境噪声动态调整阈值
pub fn adaptive_threshold(&self, ambient_noise: f32) -> f32 {
    // 嘈杂环境提高阈值，安静环境降低阈值
}
```

**5. 测试覆盖增强**
- 添加多人生物特征相似场景的测试
- 添加长时间跟踪后的指纹稳定性测试
- 添加极端边界条件测试（所有特征缺失）

### 性能特征

| 操作 | 时间复杂度 | 空间复杂度 | 备注 |
|------|-----------|-----------|------|
| from_vitals | O(1) | O(1) | 单次内存分配 |
| update_from_vitals | O(1) | O(1) | 无堆分配 |
| distance | O(1) | O(1) | 简单算术运算 |
| matches | O(1) | O(1) | 单次比较 |

**性能评估**：指纹系统为轻量级计算，在典型的10-100个track场景中，重识别阶段的指纹比较不会成为性能瓶颈。
