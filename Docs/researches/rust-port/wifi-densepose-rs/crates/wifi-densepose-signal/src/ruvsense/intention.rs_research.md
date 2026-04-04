# intention.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位

`intention.rs` 实现 RuvSense 系统的**预移动意图领先信号检测器**（Pre-movement Intention Lead Signal Detector），属于 ADR-030 Tier 3 组件。该模块通过分析 AETHER 嵌入向量在嵌入空间中的轨迹动力学，检测人体可见动作开始前 200-500ms 的**预期姿势调整**（Anticipatory Postural Adjustments, APAs）。

### 1.2 核心职责

- **轨迹动力学分析**：计算嵌入空间中的速度和加速度
- **预移动检测**：识别高加速度+低速度的运动准备特征
- **领先时间估计**：预测距离实际动作发生的时间
- **方向提示**：提供加速度的主导方向（前 3 维）

### 1.3 应用场景

- **预测性交互**：在用户实际抬手前预加载界面
- **辅助机器人**：提前准备协助动作
- **游戏控制**：降低输入延迟感知
- **健康监测**：检测跌倒前的平衡调整异常

### 1.4 科学原理

基于 Massion (1992) 的研究：人体在发起步态或伸手动作前，会产生**预期姿势调整**（APAs）——身体重心的微秒级前置位移。这些调整在 WiFi CSI 信号中表现为嵌入空间中的特征轨迹变化。

---

## 2. 功能点目的

### 2.1 核心功能列表

| 功能 | 目的 | 技术方法 |
|------|------|----------|
| 嵌入轨迹跟踪 | 维护近期嵌入历史 | 滚动窗口 VecDeque |
| 速度计算 | 检测运动趋势 | 一阶差分 / dt |
| 加速度计算 | 检测运动准备 | 二阶差分 / dt² |
| 预移动检测 | 识别 APA 特征 | 加速度阈值 + 速度上限 |
| 领先时间估计 | 预测动作发生时间 | 运动学外推 |
| 持续帧计数 | 减少误触发 | 最小持续帧数检查 |

### 2.2 预移动特征定义

```
预移动状态 = 加速度 > acceleration_threshold 
             AND 
             速度 < max_pre_movement_velocity
```

这对应于：身体正在加载/调整（高加速度），但尚未实际移动（低速度）。

### 2.3 关键设计决策

1. **嵌入空间而非原始 CSI**：AETHER 嵌入已压缩无关环境变化
2. **二阶导数检测**：加速度比速度更能反映运动准备
3. **持续帧阈值**：避免瞬时噪声触发
4. **方向提示**：前 3 维对应主要运动方向

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// 意图检测器配置
pub struct IntentionConfig {
    pub embedding_dim: usize,           // 嵌入维度（默认 128）
    pub window_size: usize,             // 窗口大小（默认 40 = 2s @ 20Hz）
    pub sample_rate_hz: f64,            // 采样率（默认 20.0）
    pub acceleration_threshold: f64,    // 加速度阈值（默认 0.5）
    pub max_pre_movement_velocity: f64, // 最大预移动速度（默认 2.0）
    pub min_sustained_frames: usize,    // 最小持续帧数（默认 4）
    pub max_lead_time_s: f64,           // 最大领先时间（默认 0.5s）
}

/// 领先信号检测结果
pub struct LeadSignal {
    pub detected: bool,                 // 是否检测到预移动
    pub confidence: f64,                // 置信度（0.0-1.0）
    pub estimated_lead_time_s: f64,     // 估计领先时间（秒）
    pub velocity_magnitude: f64,        // 当前速度大小
    pub acceleration_magnitude: f64,    // 当前加速度大小
    pub sustained_frames: usize,        // 持续帧数
    pub timestamp_us: u64,              // 时间戳
    pub direction_hint: [f64; 3],       // 方向提示（前 3 维）
}

/// 轨迹点（内部使用）
struct TrajectoryPoint {
    embedding: Vec<f64>,                // 嵌入向量
    timestamp_us: u64,                  // 时间戳
}

/// 意图检测器
pub struct IntentionDetector {
    config: IntentionConfig,
    history: VecDeque<TrajectoryPoint>, // 滚动历史窗口
    sustained_count: usize,             // 当前持续计数
    total_frames: u64,                  // 总处理帧数
}
```

### 3.2 核心算法流程

#### 3.2.1 检测器初始化

```
new(config):
    1. 验证 embedding_dim > 0
    2. 验证 window_size >= 3（二阶导数需要至少 3 点）
    3. 初始化空历史队列
```

#### 3.2.2 更新与检测

```
update(embedding, timestamp_us):
    1. 验证嵌入维度匹配
    2. 将 f32 嵌入转换为 f64 以提高精度
    3. 添加到历史队列（FIFO，最大 window_size）
    4. 如果历史长度 < 3：返回空结果
    5. 计算速度：
       velocity = (emb[n-1] - emb[n-2]) / dt
       velocity_mag = L2_norm(velocity)
    6. 计算加速度：
       acceleration = (emb[n-1] - 2*emb[n-2] + emb[n-3]) / dt²
       accel_mag = L2_norm(acceleration)
    7. 检测预移动状态：
       is_pre_movement = accel_mag > threshold && velocity_mag < max_velocity
    8. 更新 sustained_count
    9. 检测确认：detected = sustained_count >= min_sustained_frames
    10. 估计领先时间：
        t_lead = (max_velocity - velocity_mag) / accel_mag
    11. 计算置信度：
        confidence = (accel_mag/threshold - 1) * (sustained_count/min_frames)
    12. 提取方向提示（加速度前 3 维）
    13. 返回 LeadSignal
```

#### 3.2.3 重置

```
reset():
    1. 清空历史队列
    2. 重置 sustained_count
```

### 3.3 数学原理

#### 3.3.1 数值微分

```rust
// 一阶差分（速度）
fn embedding_diff(a, b, dt):
    return (a - b) / dt

// 二阶差分（加速度）
fn embedding_second_diff(a, b, c, dt):
    return (a - 2*b + c) / (dt * dt)
```

#### 3.3.2 L2 范数

```rust
fn l2_norm_f64(v):
    return sqrt(sum(v[i] * v[i]))
```

#### 3.3.3 领先时间估计

基于匀加速运动模型：

```
v_final = v_current + a * t
当 v_final = max_pre_movement_velocity 时：
t = (max_pre_movement_velocity - v_current) / a
```

#### 3.3.4 置信度计算

```rust
confidence = if detected {
    let ratio = accel_mag / acceleration_threshold;
    let sustained_ratio = sustained_count as f64 / min_sustained_frames as f64;
    (ratio - 1.0).clamp(0.0, 1.0) * sustained_ratio.min(1.0)
} else {
    0.0
}
```

### 3.4 采样率处理

```rust
let dt = 1.0 / config.sample_rate_hz;  // 默认 0.05s = 50ms @ 20Hz
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块内调用关系

```
IntentionDetector::new(config)
    └── 配置验证，初始化历史队列

IntentionDetector::update(embedding, timestamp)
    ├── 维度验证
    ├── 历史管理（push/pop）
    ├── embedding_diff()          // 速度计算
    ├── embedding_second_diff()   // 加速度计算
    ├── l2_norm_f64()             // 范数计算
    └── 构建 LeadSignal

IntentionDetector::reset()
    └── 清空状态
```

### 4.2 外部调用方

| 调用方 | 用途 |
|--------|------|
| 上层应用 | 获取预移动信号进行预测性响应 |
| 姿态跟踪器 | 结合意图检测优化跟踪质量 |

### 4.3 关键代码行号

| 功能 | 行号范围 |
|------|----------|
| IntentionError 定义 | 28-42 |
| IntentionConfig | 49-79 |
| LeadSignal | 85-104 |
| TrajectoryPoint | 106-111 |
| IntentionDetector | 122-285 |
| embedding_diff | 292-297 |
| embedding_second_diff | 299-307 |
| l2_norm_f64 | 310-312 |
| 单元测试 | 318-509 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```toml
[dependencies]
thiserror = "1.0"
std = { features = ["collections"] }  // VecDeque
```

### 5.2 模块依赖

该模块是独立的，不依赖其他 ruvsense 模块，但被上层系统使用。

### 5.3 输入数据来源

| 输入 | 来源 | 说明 |
|------|------|------|
| embedding | AETHER 编码器 | f32 向量，默认 128 维 |
| timestamp_us | 系统时钟 | 微秒级时间戳 |

### 5.4 配置参数来源

| 参数 | 默认值 | 物理意义 |
|------|--------|----------|
| embedding_dim | 128 | AETHER 嵌入维度 |
| window_size | 40 | 2 秒历史 @ 20Hz |
| sample_rate_hz | 20.0 | CSI 采样率 |
| acceleration_threshold | 0.5 | 嵌入空间单位/s² |
| max_pre_movement_velocity | 2.0 | 预移动速度上限 |
| min_sustained_frames | 4 | 约 200ms @ 20Hz |
| max_lead_time_s | 0.5 | 生理上限 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 历史不足 | 无法计算二阶导数 | 返回空结果，等待积累 |
| 维度不匹配 | 运行时错误 | 输入验证返回错误 |
| 高频噪声 | 误触发 | 持续帧阈值过滤 |
| 缓慢移动 | 无法区分预移动和实际移动 | 速度上限约束 |
| 嵌入漂移 | 基线变化导致误检 | 依赖 AETHER 的稳定性 |

### 6.2 边界条件

1. **最小窗口大小**：3 帧（二阶导数要求）
2. **最大窗口大小**：40 帧（约 2 秒）
3. **嵌入维度**：默认 128，可配置
4. **领先时间范围**：0 到 max_lead_time_s（默认 0.5s）
5. **置信度范围**：0.0 到 1.0

### 6.3 性能特征

```
时间复杂度：O(window_size × embedding_dim)
- 每帧需要计算速度和加速度（各一次向量差分）

空间复杂度：O(window_size × embedding_dim)
- 存储历史嵌入向量
- 默认：40 × 128 × 8 bytes = 40KB
```

### 6.4 改进建议

#### 6.4.1 算法优化

```rust
// 当前：固定阈值
if accel_mag > config.acceleration_threshold { ... }

// 建议：自适应阈值
let adaptive_threshold = baseline_accel + k * std_dev_accel;
if accel_mag > adaptive_threshold { ... }
```

#### 6.4.2 功能增强

1. **多阶段意图识别**：区分"准备站立"、"准备坐下"、"准备行走"
2. **个性化校准**：根据用户历史调整阈值
3. **多模态融合**：结合姿态跟踪器输出提高精度
4. **意图分类**：不仅检测"要动"，还检测"向哪动"
5. **长期趋势分析**：检测运动启动能力的退化（健康监测）

#### 6.4.3 代码改进

1. **滑动窗口优化**：使用循环缓冲区避免频繁内存分配
2. **SIMD 加速**：使用 packed_simd 加速向量运算
3. **低通滤波**：对速度和加速度进行平滑处理
4. **卡尔曼滤波**：更精确地估计嵌入空间速度/加速度

### 6.5 与相关模块的关系

```
field_model.rs
    └── 提取 BodyPerturbation
        └── AETHER 编码器
            └── 生成 embedding
                └── intention.rs (检测预移动)
                    └── 触发上层应用响应
```

### 6.6 测试覆盖

当前测试覆盖：
- ✅ 检测器创建
- ✅ 无效配置检测（零维度、小窗口）
- ✅ 维度不匹配错误
- ✅ 静态场景无检测
- ✅ 渐增加速度检测
- ✅ 恒定速度无检测
- ✅ 重置功能
- ✅ 领先信号字段验证
- ✅ 窗口大小限制
- ✅ 数值微分函数

建议增加：
- 真实 APA 数据测试（需生理数据集）
- 噪声鲁棒性测试
- 多用户场景测试
- 实时性基准测试

---

## 7. 相关文档与参考

### 7.1 代码内引用

- ADR-030 Tier 3: Intention Lead Signals
- Massion (1992): "Movement, posture and equilibrium: Interaction and coordination"

### 7.2 相关文件

- `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/mod.rs`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/field_model.rs`

### 7.3 参考文献

1. Massion, J. (1992). Movement, posture and equilibrium: Interaction and coordination. Progress in Neurobiology, 38(1), 35-56.
2. Mouchnino, L., et al. (2002). Anticipatory postural adjustments in dynamic self-balanced perturbations. Experimental Brain Research.

### 7.4 生理背景

预期姿势调整（APAs）的典型参数：
- **提前时间**：100-500ms（取决于动作类型）
- **持续时间**：50-150ms
- **幅度**：重心位移 1-5mm
- **方向**：与预期动作相反（准备性调整）

---

*文档生成时间：2026-04-05*
*研究范围：intention.rs (509 行)*
