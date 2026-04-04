# tracker_bridge.rs 深度研究文档

## 1. 场景与职责

`tracker_bridge.rs` 是 **WiFi DensePose Sensing Server** 的关键桥接模块，负责在服务器端的 `PersonDetection` 类型与信号处理 crate 中的 `PoseTracker` 之间建立连接。该模块解决了两个核心问题：

1. **类型系统桥接**：服务器使用 `f64` 类型（`PersonDetection`、`PoseKeypoint`、`BoundingBox`），而信号 crate 的 `PoseTracker` 使用 `f32` Kalman 状态
2. **跟踪生命周期管理**：提供单一的 `tracker_update` 入口点，将检测输入转换为跟踪平滑输出

该模块在 ADR-029 (RuvSense) 架构中位于第 6 阶段（Pose Tracking）的边界，是多静态感知管道的最终输出处理层。

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 |
|------|------|
| `keypoint_name_to_coco_index` | 将小写关键点名称映射到 COCO-17 索引（0-16） |
| `detections_to_tracker_keypoints` | 将检测转换为跟踪器兼容的 17x3 f32 数组，未映射槽位用质心填充 |
| `tracker_to_person_detections` | 将活跃跟踪转换回服务器端 `PersonDetection`，包含置信度映射和边界框计算 |
| `tracker_update` | 主入口：预测→匹配→更新→剪枝→返回平滑结果 |

### 2.2 跟踪置信度映射

跟踪生命周期状态到检测置信度的映射：
- `Active` → 0.9
- `Tentative` → 0.5  
- `Lost` → 0.3
- `Terminated` → 0.0（不返回）

### 2.3 边界框计算策略

- 优先使用置信度 > 0 的观测关键点
- 无观测时使用质心 + 默认尺寸 (0.6x1.0m)
- 最小尺寸约束：0.01m

---

## 3. 具体技术实现

### 3.1 关键流程：tracker_update

```
1. 计算 dt（距上次调用的秒数，默认 0.1s）
2. tracker.predict_all(dt) - 预测所有跟踪
3. 如果无检测：剪枝并返回
4. 转换检测为 f32 关键点数组
5. 计算每个检测的质心（17 点平均）
6. 收集活跃跟踪及其质心
7. 贪婪分配：为每个检测找最佳匹配跟踪（Mahalanobis 成本）
8. 门控阈值：9.0（默认 TrackerConfig）
9. 更新匹配跟踪：update_keypoints()
10. 为未匹配检测创建新跟踪
11. 剪枝终止跟踪
12. 返回转换后的 PersonDetection 列表
```

### 3.2 数据结构

**COCO_NAMES 常量**（17 个关键点）：
```rust
["nose", "left_eye", "right_eye", "left_ear", "right_ear",
 "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
 "left_wrist", "right_wrist", "left_hip", "right_hip",
 "left_knee", "right_knee", "left_ankle", "right_ankle"]
```

**关键点数组布局**：`[[f32; 3]; 17]` - 每个关键点 [x, y, z]

### 3.3 匹配算法

使用贪婪最近邻而非匈牙利算法，原因：
- 实时性能优先
- 典型场景跟踪数 < 10
- Mahalanobis 门控已过滤不可能匹配

成本计算：
```rust
cost = tracker.assignment_cost(track, &centroids[det_idx], &[])
// 内部：60% Mahalanobis + 40% 嵌入余弦相似度
```

### 3.4 时间戳处理

使用微秒级 UNIX 时间戳：
```rust
let timestamp_us = std::time::SystemTime::now()
    .duration_since(std::time::UNIX_EPOCH)
    .map(|d| d.as_micros() as u64)
    .unwrap_or(0);
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

| 路径 | 用途 |
|------|------|
| `super::{BoundingBox, PersonDetection, PoseKeypoint}` | 服务器端检测类型定义 |

### 4.2 外部依赖（wifi_densepose_signal crate）

| 路径 | 用途 |
|------|------|
| `wifi_densepose_signal::ruvsense::{KeypointState, PoseTrack, TrackLifecycleState, TrackId, NUM_KEYPOINTS}` | 跟踪核心类型 |
| `wifi_densepose_signal::ruvsense::pose_tracker::PoseTracker` | 多目标跟踪器 |

### 4.3 关键代码行

- **行 177-282**: `tracker_update` 主函数
- **行 47-93**: `detections_to_tracker_keypoints` 转换
- **行 98-166**: `tracker_to_person_detections` 反向转换
- **行 233-256**: 贪婪匹配循环
- **行 313-408**: 单元测试（含稳定 ID 测试）

---

## 5. 依赖与外部交互

### 5.1 PoseTracker 接口使用

```rust
// 预测
tracker.predict_all(dt);

// 获取活跃跟踪
let active: Vec<&PoseTrack> = tracker.active_tracks();

// 成本计算
let cost = tracker.assignment_cost(track, centroid, embedding);

// 更新
track.update_keypoints(&keypoints, measurement_noise, noise_multiplier, timestamp_us);

// 创建新跟踪
tracker.create_track(&keypoints, timestamp_us);

// 剪枝
tracker.prune_terminated();
```

### 5.2 TrackLifecycleState 状态机

```
Tentative --(2 consecutive hits)--> Active --> Lost --> Terminated
          <--(re-acquired)--------/
```

### 5.3 与主程序的集成

在 `main.rs` 中，该桥接器被调用的典型模式：
```rust
// 伪代码示意
let detections = run_inference(csi_data);
let smoothed = tracker_update(&mut tracker, &mut last_instant, detections);
// smoothed 用于下游（可视化、记录、API 响应）
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 描述 | 严重程度 |
|------|------|----------|
| **贪婪匹配局限** | 拥挤场景可能产生次优分配 | 中 |
| **硬编码门控** | Mahalanobis 门控 9.0 可能不适合所有环境 | 中 |
| **质心填充偏差** | 未映射关键点用质心填充，可能引入系统性偏差 | 低 |
| **时间戳回退** | 系统时间获取失败时回退到 0，可能影响跟踪生命周期 | 低 |
| **f64/f32 转换** | 精度损失在关键应用中可能累积 | 低 |

### 6.2 边界条件

1. **空检测输入**：直接返回当前活跃跟踪（经过预测和剪枝）
2. **无活跃跟踪**：所有检测创建新 Tentative 跟踪
3. **单帧噪声**：Tentative 状态需 2 帧确认，过滤单帧假阳性
4. **长时间遮挡**：Lost 状态保持 100 帧（5秒@20Hz）后终止

### 6.3 改进建议

1. **匈牙利算法选项**：为拥挤场景提供可选的匈牙利分配实现
   ```rust
   pub enum AssignmentAlgorithm { Greedy, Hungarian }
   ```

2. **自适应门控**：根据场景复杂度动态调整 Mahalanobis 门控
   ```rust
   let gate = base_gate * scene_complexity_factor;
   ```

3. **批量转换优化**：当前逐点转换可 SIMD 优化

4. **嵌入特征利用**：当前传递空嵌入 `&[]`，应集成 AETHER 嵌入
   ```rust
   // 当前
   let cost = tracker.assignment_cost(track, &centroids[det_idx], &[]);
   // 改进
   let cost = tracker.assignment_cost(track, &centroids[det_idx], &detection.embedding);
   ```

5. **配置化参数**：将硬编码值（如门控 9.0）移至配置结构

### 6.4 测试覆盖

当前测试覆盖：
- ✅ COCO 名称到索引映射（大小写不敏感）
- ✅ 检测转换（映射/未映射关键点处理）
- ✅ 跟踪 ID 稳定性（跨帧一致性）

建议增加：
- 多目标遮挡场景测试
- 高速运动跟踪测试
- 边界框计算边界条件测试
