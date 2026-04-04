# tracker_bridge.rs 研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/tracker_bridge.rs`
- **大小**: 14,794 bytes
- **所属模块**: wifi-densepose-sensing-server

---

## 1. 场景与职责

### 1.1 核心定位
`tracker_bridge.rs` 是 **sensing-server** 与 **signal crate** 之间的关键桥梁模块，负责将服务器端的 `PersonDetection` 类型（使用 f64 精度）与 signal crate 的 `PoseTracker`（使用 f32 Kalman 状态）进行无缝转换和协调。

### 1.2 架构位置
```
┌─────────────────────────────────────────────────────────────────┐
│                    Sensing Server (f64)                         │
│  ┌─────────────┐    ┌──────────────┐    ┌─────────────────┐    │
│  │  Detection  │───▶│ tracker_bridge│───▶│  PoseTracker    │    │
│  │   Input     │    │   (Bridge)    │    │  (f32 Kalman)   │    │
│  └─────────────┘    └──────────────┘    └─────────────────┘    │
│                              │                                   │
│                              ▼                                   │
│                       ┌──────────────┐                          │
│                       │ Smoothed     │                          │
│                       │ Detections   │                          │
│                       └──────────────┘                          │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 主要职责
1. **类型转换**: f64 ↔ f32 精度转换，确保数值稳定性
2. **关键点映射**: 将命名关键点映射到 COCO-17 标准索引
3. **跟踪生命周期管理**: 协调检测与跟踪状态转换
4. **时序平滑**: 通过 Kalman 滤波提供时序一致的姿态估计

---

## 2. 功能点目的

### 2.1 COCO-17 关键点标准支持
```rust
const COCO_NAMES: [&str; 17] = [
    "nose", "left_eye", "right_eye", "left_ear", "right_ear",
    "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
    "left_wrist", "right_wrist", "left_hip", "right_hip",
    "left_knee", "right_knee", "left_ankle", "right_ankle",
];
```

**设计目的**:
- 遵循业界标准 COCO 人体姿态数据集格式
- 支持 17 个关键点的人体骨骼表示
- 提供大小写不敏感的关键点名称匹配

### 2.2 检测-跟踪转换

#### `detections_to_tracker_keypoints()`
**功能**: 将服务器端的 `PersonDetection` 转换为跟踪器兼容的关键点数组

**关键算法**:
1. **两阶段填充策略**:
   - 第一阶段: 映射已知名称的关键点到 COCO-17 位置
   - 第二阶段: 使用已映射关键点的质心填充未映射槽位

**目的**: 确保 Kalman 滤波器获得合理的初始值，而非零值，提高跟踪稳定性

```rust
// 质心计算用于填充未映射关键点
let centroid = if mapped_count > 0 {
    let n = mapped_count as f32;
    [cx / n, cy / n, cz / n]
} else {
    [0.0, 0.0, 0.0]
};
```

#### `tracker_to_person_detections()`
**功能**: 将跟踪器的活跃轨迹转换回服务器端的 `PersonDetection`

**置信度映射策略**:
```rust
let confidence = match track.lifecycle {
    TrackLifecycleState::Active => 0.9,
    TrackLifecycleState::Tentative => 0.5,
    TrackLifecycleState::Lost => 0.3,
    TrackLifecycleState::Terminated => 0.0,
};
```

### 2.3 主跟踪循环 `tracker_update()`

**核心流程**:
```
1. 计算时间增量 dt (从上次调用)
2. 预测所有现有轨迹向前推进
3. 贪婪分配: 按 Mahalanobis 成本将检测分配给轨迹
4. 更新匹配的轨迹，为未匹配的检测创建新轨迹
5. 剪枝已终止的轨迹
6. 返回平滑后的 PersonDetection 值
```

**Mahalanobis 门控**:
- 默认阈值: 9.0 (对应 3-sigma 的卡方分布)
- 用于判断检测是否属于现有轨迹

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 输入类型 (来自 sensing-server)
```rust
// 简化表示
struct PersonDetection {
    id: u32,
    confidence: f64,
    keypoints: Vec<PoseKeypoint>,  // 命名关键点
    bbox: BoundingBox,
    zone: String,
}

struct PoseKeypoint {
    name: String,
    x: f64, y: f64, z: f64,
    confidence: f64,
}
```

#### 输出类型 (来自 signal crate)
```rust
// 来自 wifi_densepose_signal::ruvsense::pose_tracker
struct PoseTrack {
    id: TrackId,
    keypoints: [KeypointState; NUM_KEYPOINTS],  // 17个关键点
    lifecycle: TrackLifecycleState,
    // ...
}

struct KeypointState {
    state: [f32; 6],      // [x, y, z, vx, vy, vz]
    covariance: [f32; 21], // 6x6 协方差矩阵上三角
    confidence: f32,
}
```

### 3.2 贪婪分配算法

```rust
// 伪代码表示
for each detection {
    best_cost = infinity
    best_track = None
    
    for each active_track {
        cost = tracker.assignment_cost(track, detection_centroid, &[])
        if cost < best_cost {
            best_cost = cost
            best_track = track_id
        }
    }
    
    // Mahalanobis 门控检查
    if best_cost < 9.0 {
        matched[detection] = best_track
        mark_track_used(best_track)
    }
}
```

**复杂度**: O(N_detections × N_tracks)

### 3.3 时间戳处理

```rust
let timestamp_us = std::time::SystemTime::now()
    .duration_since(std::time::UNIX_EPOCH)
    .map(|d| d.as_micros() as u64)
    .unwrap_or(0);
```

**用途**: 为跟踪更新提供统一的时间基准

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 路径 | 用途 |
|------|------|
| `super::{BoundingBox, PersonDetection, PoseKeypoint}` | 服务器端检测类型定义 |

### 4.2 外部依赖
| Crate | 模块 | 用途 |
|-------|------|------|
| `wifi_densepose_signal` | `ruvsense` | COCO-17 常量、TrackId、关键状态类型 |
| `wifi_densepose_signal` | `ruvsense::pose_tracker` | PoseTracker 核心跟踪器 |

### 4.3 关键函数调用链
```
tracker_update()
├── detections_to_tracker_keypoints()
│   └── keypoint_name_to_coco_index()  // 名称→索引映射
├── tracker.predict_all(dt)
├── tracker.assignment_cost()           // Mahalanobis 距离计算
├── track.update_keypoints()            // Kalman 更新
├── tracker.create_track()              // 新轨迹创建
├── tracker.prune_terminated()
└── tracker_to_person_detections()
    └── 生命周期→置信度映射
```

---

## 5. 依赖与外部交互

### 5.1 上游调用方
- **sensing-server 主循环**: 每帧调用 `tracker_update()` 进行跟踪更新
- **检测管道**: 提供 `PersonDetection` 输入

### 5.2 下游依赖
- **PoseTracker** (`wifi_densepose_signal::ruvsense::pose_tracker`):
  - 6D Kalman 状态管理 (位置+速度)
  - 跟踪生命周期状态机
  - Mahalanobis 距离计算

### 5.3 类型转换边界
```
┌─────────────────┐         ┌─────────────────┐
│   f64 (Server)  │ ◄─────► │   f32 (Tracker) │
│  PersonDetection│         │   PoseTrack     │
└─────────────────┘         └─────────────────┘
      转换方向:
      - 输入: as f32 (截断)
      - 输出: as f64 (扩展)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 精度损失
**问题**: f64 → f32 转换可能导致精度损失
```rust
kps[idx] = [kp.x as f32, kp.y as f32, kp.z as f32];  // 截断
```
**影响**: 对于大范围坐标值，精度损失可能影响跟踪精度
**缓解**: 当前设计假设人体尺度坐标（米级），f32 精度足够

#### 风险 2: 贪婪分配局限性
**问题**: 贪婪分配非全局最优，可能导致 ID 切换
```rust
// 当前实现: 每个检测独立找最佳匹配
for det_idx in 0..persons.len() {
    // 可能多个检测竞争同一轨迹
}
```
**建议**: 考虑实现匈牙利算法进行全局最优分配

#### 风险 3: 硬编码 Mahalanobis 门控
```rust
if best_cost < 9.0  // 硬编码阈值
```
**问题**: 无法适应不同场景的运动特性
**建议**: 通过配置参数暴露该阈值

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 空检测输入 | 仅执行预测和剪枝，返回当前活跃轨迹 |
| 所有轨迹丢失 | 为每个检测创建新轨迹 |
| 关键点名称不匹配 | 使用质心填充，可能导致跟踪初始化质量下降 |
| 时间戳回退 | 使用默认 dt=0.1s |

### 6.3 改进建议

#### 建议 1: 可配置门控阈值
```rust
pub struct TrackerBridgeConfig {
    pub mahalanobis_gate: f32,  // 默认 9.0
    pub birth_hits: u64,        // 默认 2
    pub loss_misses: u64,       // 默认 5
}
```

#### 建议 2: 全局最优分配
考虑集成匈牙利算法 (Kuhn-Munkres) 替代贪婪分配:
```rust
// 潜在实现
use hungarian::Assignment;
let assignment = Assignment::new(cost_matrix);
```

#### 建议 3: 批量坐标转换
当前逐点转换，可考虑 SIMD 优化批量转换

#### 建议 4: 跟踪质量指标
暴露更多跟踪质量指标供上层决策:
```rust
pub struct TrackingQuality {
    pub mean_mahalanobis: f32,
    pub id_switch_count: u32,
    pub track_fragmentation: f32,
}
```

### 6.4 测试覆盖
当前测试覆盖:
- ✅ COCO 索引映射
- ✅ 检测→跟踪转换
- ✅ 跟踪 ID 稳定性

建议补充:
- 大规模多目标场景测试
- 边界条件测试（空输入、异常时间戳）
- 性能基准测试

---

## 7. 相关 ADR 引用

- **ADR-023**: WiFi DensePose 训练管道
- **ADR-029**: Project RuvSense (多静态感知)
- **ADR-026**: 跟踪生命周期状态机

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
