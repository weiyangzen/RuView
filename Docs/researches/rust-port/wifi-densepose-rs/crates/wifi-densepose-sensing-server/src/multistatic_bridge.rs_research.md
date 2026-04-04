# multistatic_bridge.rs 深度研究文档

## 1. 场景与职责

`multistatic_bridge.rs` 是 WiFi-DensePose 感知服务器的多静态融合桥接模块，负责将多个 ESP32 节点的 CSI (Channel State Information) 数据转换为统一的融合信号帧。该模块是 Accuracy Sprint 阶段引入的核心组件，实现了跨节点的注意力加权 CSI 融合，解决单节点感知的空间模糊性问题。

### 核心职责
- **节点状态转换**: 将 `NodeState` (f64 幅度历史) 转换为 `MultiBandCsiFrame` (信号 crate 期望的格式)
- **多节点数据收集**: 从所有活跃节点收集 CSI 帧，过滤过期数据
- **多静态融合**: 驱动 `MultistaticFuser::fuse` 执行注意力加权融合
- **优雅降级**: 当融合失败时 (节点不足或时间戳分散)，回退到单节点最大人数估计
- **人体存在评分**: 从融合后的幅度数据计算人体存在概率

### 适用场景
- 多 ESP32 节点部署 (issue #249)
- 需要空间定位精度的场景
- 多人检测和追踪
- 大空间覆盖 (单节点无法覆盖)

## 2. 功能点目的

### 2.1 节点帧转换 (`node_frame_from_state`)
**目的**: 将内部 `NodeState` 转换为信号处理 crate 可理解的 `MultiBandCsiFrame`。

**转换逻辑**:
- 提取 `frame_history` 最新的幅度数据
- 将 f64 转换为 f32
- 生成零相位向量 (当前硬件不支持相位测量)
- 使用共享进程本地 epoch 生成单调时间戳 (避免 NTP 跳变问题)

### 2.2 多节点帧收集 (`node_frames_from_states`)
**目的**: 从所有活跃节点收集有效的 CSI 帧。

**过滤条件**:
- 节点必须有 `last_frame_time` 记录
- 最后帧时间必须在 `STALE_THRESHOLD` (10秒) 内
- 帧历史不能为空

### 2.3 融合或回退 (`fuse_or_fallback`)
**目的**: 尝试多静态融合，失败时使用启发式方法估计人数。

**融合成功**: 返回融合后的 `FusedSensingFrame`，调用者从融合幅度计算人数
**融合失败**: 返回所有活跃节点的 `prev_person_count` 最大值 (避免重复计数)

### 2.4 人体存在评分 (`compute_person_score_from_amplitudes`)
**目的**: 从融合后的幅度数据计算人体存在概率。

**算法**: 使用变异系数的平方 (variance / mean²) 作为 CSI 扰动的轻量级代理指标
- 平坦幅度 (无人) → 评分接近 0
- 高方差相对均值 (有人活动) → 评分接近 1.0

## 3. 具体技术实现

### 3.1 常量定义

```rust
/// 节点帧过期阈值: 10秒
const STALE_THRESHOLD: Duration = Duration::from_secs(10);

/// 默认 WiFi 信道频率: 2437 MHz (Channel 6)
const DEFAULT_FREQ_MHZ: u32 = 2437;

/// 共享进程本地 epoch，用于生成单调时间戳
static EPOCH: LazyLock<Instant> = LazyLock::new(Instant::now);
```

### 3.2 核心数据结构

```rust
// 来自 wifi_densepose_signal crate
use wifi_densepose_signal::hardware_norm::{CanonicalCsiFrame, HardwareType};
use wifi_densepose_signal::ruvsense::multiband::MultiBandCsiFrame;
use wifi_densepose_signal::ruvsense::multistatic::{FusedSensingFrame, MultistaticFuser};

// 来自 main.rs
use super::NodeState;  // 包含 frame_history, last_frame_time, prev_person_count
```

### 3.3 关键函数实现

#### 3.3.1 节点帧转换
```rust
pub fn node_frame_from_state(node_id: u8, ns: &NodeState) -> Option<MultiBandCsiFrame> {
    // 1. 获取最后帧时间
    let last_time = ns.last_frame_time.as_ref()?;
    
    // 2. 获取最新幅度数据
    let latest = ns.frame_history.back()?;
    if latest.is_empty() { return None; }
    
    // 3. 类型转换 f64 -> f32
    let amplitude: Vec<f32> = latest.iter().map(|&v| v as f32).collect();
    let n_sub = amplitude.len();
    let phase = vec![0.0_f32; n_sub];  // 零相位
    
    // 4. 生成单调时间戳 (微秒 since EPOCH)
    let timestamp_us = last_time.duration_since(*EPOCH).as_micros() as u64;
    
    // 5. 构建 CanonicalCsiFrame
    let canonical = CanonicalCsiFrame {
        amplitude,
        phase,
        hardware_type: HardwareType::Esp32S3,
    };
    
    // 6. 构建 MultiBandCsiFrame
    Some(MultiBandCsiFrame {
        node_id,
        timestamp_us,
        channel_frames: vec![canonical],  // 单信道
        frequencies_mhz: vec![DEFAULT_FREQ_MHZ],
        coherence: 1.0,  // 单信道完美自相干
    })
}
```

#### 3.3.2 融合或回退
```rust
pub fn fuse_or_fallback(
    fuser: &MultistaticFuser,
    node_states: &HashMap<u8, NodeState>,
) -> (Option<FusedSensingFrame>, Option<usize>) {
    // 1. 收集所有活跃节点帧
    let frames = node_frames_from_states(node_states);
    if frames.is_empty() {
        return (None, Some(0));
    }
    
    // 2. 尝试融合
    match fuser.fuse(&frames) {
        Ok(fused) => {
            // 融合成功，返回融合帧，人数由调用者计算
            (Some(fused), None)
        }
        Err(e) => {
            // 3. 融合失败，使用回退策略
            tracing::debug!("Multistatic fusion failed ({e}), using per-node max fallback");
            
            // 取所有活跃节点的 prev_person_count 最大值
            // (使用 max 而非 sum 避免重叠覆盖区域的重复计数)
            let max_count: usize = node_states
                .values()
                .filter(|ns| /* 活跃节点过滤 */)
                .map(|ns| ns.prev_person_count)
                .max()
                .unwrap_or(0);
            
            (None, Some(max_count))
        }
    }
}
```

#### 3.3.3 人体存在评分
```rust
pub fn compute_person_score_from_amplitudes(amplitudes: &[f32]) -> f64 {
    if amplitudes.is_empty() { return 0.0; }
    
    let n = amplitudes.len() as f64;
    let sum: f64 = amplitudes.iter().map(|&a| a as f64).sum();
    let mean = sum / n;
    
    // 计算方差
    let variance: f64 = amplitudes.iter()
        .map(|&a| { let diff = (a as f64) - mean; diff * diff })
        .sum::<f64>() / n;
    
    // 变异系数平方 (CV²) = variance / mean²
    let score = variance / (mean * mean + 1e-10);
    score.clamp(0.0, 1.0)
}
```

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `NodeState` | `super::NodeState` (main.rs:301-331) | 节点状态数据结构 |
| `NodeState::new()` | main.rs:347 | 测试辅助函数 |

### 4.2 外部依赖 (wifi-densepose-signal crate)
| 类型/函数 | 模块路径 | 用途 |
|-----------|----------|------|
| `CanonicalCsiFrame` | `hardware_norm` | 标准化 CSI 帧 |
| `HardwareType::Esp32S3` | `hardware_norm` | 硬件类型标识 |
| `MultiBandCsiFrame` | `ruvsense::multiband` | 多频段 CSI 帧 |
| `FusedSensingFrame` | `ruvsense::multistatic` | 融合后感知帧 |
| `MultistaticFuser` | `ruvsense::multistatic` | 融合引擎 |
| `MultistaticFuser::fuse` | - | 执行融合计算 |

### 4.3 代码位置
- **节点帧转换**: 行 34-63 (`node_frame_from_state`)
- **多节点收集**: 行 69-89 (`node_frames_from_states`)
- **融合或回退**: 行 97-127 (`fuse_or_fallback`)
- **人体评分**: 行 135-151 (`compute_person_score_from_amplitudes`)
- **单元测试**: 行 153-264

## 5. 依赖与外部交互

### 5.1 与 main.rs 的交互

#### 5.1.1 NodeState 结构依赖
```rust
// main.rs 中 NodeState 的定义 (简化)
struct NodeState {
    pub(crate) frame_history: VecDeque<Vec<f64>>,  // 幅度历史
    pub(crate) prev_person_count: usize,           // 上次估计人数
    pub(crate) last_frame_time: Option<Instant>,   // 最后帧时间
    // ... 其他字段
}
```

#### 5.1.2 在 main.rs 中的使用
```rust
// main.rs 中使用 multistatic_bridge
use multistatic_bridge::{fuse_or_fallback, compute_person_score_from_amplitudes};

// AppStateInner 包含融合器实例
struct AppStateInner {
    multistatic_fuser: MultistaticFuser,  // 行 522
    // ...
}

// 在 tick 循环中调用
let (fused, fallback_count) = fuse_or_fallback(&s.multistatic_fuser, &s.node_states);
```

### 5.2 与 wifi-densepose-signal crate 的交互

```rust
// 融合器初始化 (main.rs)
use wifi_densepose_signal::ruvsense::multistatic::{MultistaticFuser, MultistaticConfig};

let fuser = MultistaticFuser::new();  // 或使用 MultistaticConfig 配置
```

### 5.3 数据流
```
┌─────────────┐     ┌─────────────────────┐     ┌──────────────────┐
│ ESP32 Nodes │────→│ NodeState (main.rs) │────→│ multistatic_     │
│ (UDP CSI)   │     │ (frame_history)     │     │ bridge.rs        │
└─────────────┘     └─────────────────────┘     └──────────────────┘
                                                          │
                              ┌───────────────────────────┘
                              ▼
                    ┌─────────────────────┐
                    │ MultiBandCsiFrame   │
                    │ (信号 crate 格式)    │
                    └─────────────────────┘
                              │
                              ▼
                    ┌─────────────────────┐
                    │ MultistaticFuser    │
                    │ ::fuse()            │
                    └─────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
    ┌─────────────────────┐       ┌─────────────────────┐
    │ FusedSensingFrame   │       │ Fallback: max count │
    │ (融合成功)          │       │ (融合失败)          │
    └─────────────────────┘       └─────────────────────┘
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 时间戳同步问题
**问题**: 当前使用进程本地 `EPOCH` 生成时间戳，不同服务器实例的 epoch 不同。如果节点连接到不同服务器，时间戳无法比较。

**当前缓解**: 单服务器部署场景下工作正常。

**建议**: 使用 NTP 同步的 wall-clock 时间，或实现节点间时钟同步协议。

#### 风险 2: 零相位假设
**问题**: 当前所有相位设为 0.0，因为 ESP32 硬件当前不提供相位信息。这限制了融合算法的效果。

**影响**: 融合算法只能利用幅度信息，无法利用相位差进行精确定位。

#### 风险 3: 单信道限制
**问题**: 当前 `channel_frames` 和 `frequencies_mhz` 都只包含单个元素。

**影响**: 无法利用多频段融合提升鲁棒性。

### 6.2 边界条件

| 边界条件 | 当前行为 | 评估 |
|----------|----------|------|
| 无活跃节点 | 返回 (None, Some(0)) | 正确 |
| 单节点 | 融合可能失败 (时间戳分散不足)，回退到单节点计数 | 可接受 |
| 所有节点过期 | 返回空帧列表，导致融合失败 | 正确 |
| 幅度向量为空 | 返回 None，不参与融合 | 正确 |
| 融合器内部错误 | 记录 debug 日志，使用回退 | 合理 |

### 6.3 改进建议

#### 建议 1: 添加节点位置配置
当前融合器使用默认节点位置。建议:
- 从配置文件或 API 接收节点物理位置
- 在 `MultiBandCsiFrame` 中包含节点位置信息

```rust
// 可能的扩展
pub struct MultiBandCsiFrame {
    pub node_id: u8,
    pub node_position: [f64; 3],  // 新增: 节点物理位置
    // ...
}
```

#### 建议 2: 支持真正的多信道
当 ESP32 支持信道切换时:
- 收集多个信道的 CSI
- 填充 `channel_frames` 和 `frequencies_mhz` 向量

#### 建议 3: 融合质量反馈
当前融合失败只返回回退值。建议:
- 返回融合质量评分
- 在 WebSocket 广播中包含融合状态

#### 建议 4: 动态 stale 阈值
当前 `STALE_THRESHOLD` 是固定的 10 秒。建议:
- 根据帧率动态调整
- 或根据节点历史性能自适应调整

#### 建议 5: 融合算法选择
当前使用单一的 `MultistaticFuser`。建议:
- 支持多种融合算法 (加权平均、卡尔曼滤波、粒子滤波)
- 根据场景自动选择或手动配置

### 6.4 测试覆盖分析
当前测试覆盖 (行 153-264):
- ✅ 空状态处理
- ✅ 无时间戳处理
- ✅ 帧转换正确性
- ✅ 过期节点过滤
- ✅ 人体评分计算 (空、平坦、变化、截断)
- ✅ 融合回退 (空输入)

**建议补充测试**:
- 多节点融合成功场景 (需要 mock MultistaticFuser)
- 时间戳单调性验证
- 并发节点状态访问
- 大帧历史性能测试
