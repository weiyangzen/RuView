# field_bridge.rs 深度研究文档

## 1. 场景与职责

`field_bridge.rs` 作为 **sensing-server 与 signal crate FieldModel 之间的桥梁**，负责将感知服务器的帧数据与基于特征值的人员计数算法连接起来。

### 核心职责

1. **物理场模型集成**：将 CSI 观测数据传递给 `FieldModel` 进行环境漂移和人体扰动分解
2. **占用估计**：利用 SVD 特征模态提供基于物理的人员计数，补充基于分数的启发式方法
3. **校准管理**：在收集阶段向 FieldModel 提供校准数据
4. **节点位置解析**：解析多静态融合所需的节点位置配置

### 架构定位

```
sensing-server (main.rs)
    ↓ CSI 帧数据
field_bridge.rs
    ↓ 转换/桥接
wifi-densepose-signal::FieldModel
    ↓ SVD 分解
环境漂移 + 人体扰动能量
    ↓
占用估计 (人数)
```

## 2. 功能点目的

### 2.1 occupancy_or_fallback - 占用估计主入口

**目的**：在 FieldModel 校准时使用特征值方法估计人数，否则回退到基于分数的启发式方法

**决策层级**：
1. **首选**：`FieldModel::estimate_occupancy()` - 基于特征值的精确估计（需 eigenvalue 特性）
2. **次选**：`FieldModel::extract_perturbation()` - 基于扰动能量阈值
3. **回退**：`score_to_person_count()` - 基于分数的启发式方法

**能量阈值**：
```rust
const ENERGY_THRESH_2: f64 = 12.0;  // 检测第二人
const ENERGY_THRESH_3: f64 = 25.0;  // 检测第三人
```

### 2.2 maybe_feed_calibration - 校准数据供给

**目的**：在收集阶段持续向 FieldModel 提供 CSI 帧用于基线学习

**触发条件**：仅当 `field.status() == CalibrationStatus::Collecting` 时执行

**数据格式**：单链路观测 `[1][n_subcarriers]` - 适配单 ESP32 节点场景

### 2.3 single_link_config - 单链路配置

**目的**：为单 ESP32 节点（单链路）场景创建 FieldModelConfig

**重要性**：避免 `DimensionMismatch` 错误 - FieldModel 默认期望多链路输入

### 2.4 parse_node_positions - 节点位置解析

**目的**：解析多静态融合所需的节点三维坐标

**输入格式**：`"x,y,z;x,y,z;..."`（分号分隔的三元组）

**容错设计**：格式错误的条目被跳过并记录警告，不中断解析

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
// 占用估计窗口大小
const OCCUPANCY_WINDOW: usize = 50;  // ~2.5s at 20Hz

// 能量阈值（基于经验调优）
const ENERGY_THRESH_2: f64 = 12.0;
const ENERGY_THRESH_3: f64 = 25.0;
```

### 3.2 关键流程

#### 3.2.1 占用估计流程

```rust
pub fn occupancy_or_fallback(
    field: &FieldModel,
    frame_history: &VecDeque<Vec<f64>>,  // 最近帧历史
    smoothed_score: f64,                  // 平滑后的检测分数
    prev_count: usize,                    // 上一帧人数
) -> usize {
    match field.status() {
        CalibrationStatus::Fresh | CalibrationStatus::Stale => {
            // 1. 收集最近 OCCUPANCY_WINDOW 帧
            let frames: Vec<Vec<f64>> = frame_history
                .iter().rev().take(OCCUPANCY_WINDOW).cloned().collect();
            
            if frames.is_empty() {
                return score_to_person_count(smoothed_score, prev_count);
            }
            
            // 2. 尝试特征值方法（最准确）
            match field.estimate_occupancy(&frames) {
                Ok(count) => return count,
                Err(_) => {} // 失败则继续
            }
            
            // 3. 回退到扰动能量阈值
            let observation = vec![frames[0].clone()];  // [n_links=1][n_sc]
            match field.extract_perturbation(&observation) {
                Ok(perturbation) => {
                    // 根据总能量判断人数
                    if perturbation.total_energy > ENERGY_THRESH_3 { 3 }
                    else if perturbation.total_energy > ENERGY_THRESH_2 { 2 }
                    else if perturbation.total_energy > 1.0 { 1 }
                    else { 0 }
                }
                Err(_) => score_to_person_count(smoothed_score, prev_count)
            }
        }
        _ => score_to_person_count(smoothed_score, prev_count)
    }
}
```

#### 3.2.2 校准数据供给流程

```rust
pub fn maybe_feed_calibration(
    field: &mut FieldModel,
    frame_history: &VecDeque<Vec<f64>>
) {
    // 仅在收集阶段执行
    if field.status() != CalibrationStatus::Collecting {
        return;
    }
    
    if let Some(latest) = frame_history.back() {
        // 包装为单链路观测
        let observations = vec![latest.clone()];  // [1][n_subcarriers]
        if let Err(e) = field.feed_calibration(&observations) {
            tracing::debug!("FieldModel calibration feed: {e}");
        }
    }
}
```

#### 3.2.3 节点位置解析流程

```rust
pub fn parse_node_positions(input: &str) -> Vec<[f32; 3]> {
    if input.is_empty() { return Vec::new(); }
    
    input
        .split(';')  // 分号分隔多个节点
        .enumerate()
        .filter_map(|(idx, triplet)| {
            let parts: Vec<&str> = triplet.split(',').collect();
            if parts.len() != 3 {
                tracing::warn!("Skipping malformed entry {idx}: '{triplet}'");
                return None;
            }
            // 尝试解析三个坐标
            match (parts[0].parse::<f32>(), 
                   parts[1].parse::<f32>(), 
                   parts[2].parse::<f32>()) {
                (Ok(x), Ok(y), Ok(z)) => Some([x, y, z]),
                _ => {
                    tracing::warn!("Skipping unparseable entry {idx}: '{triplet}'");
                    None
                }
            }
        })
        .collect()
}
```

### 3.3 FieldModel 状态机交互

```
CalibrationStatus::Uncalibrated
        ↓ feed_calibration()
CalibrationStatus::Collecting
        ↓ finalize_calibration()
CalibrationStatus::Fresh ──→ CalibrationStatus::Stale ──→ CalibrationStatus::Expired
        (0-12h)                    (12-24h)                    (>24h)
```

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

```
field_bridge.rs
├── field_model.rs (wifi-densepose-signal)  # FieldModel, CalibrationStatus
└── main.rs (sensing-server)                # score_to_person_count
```

### 4.2 外部调用方

```
main.rs
├── field_bridge::occupancy_or_fallback()   # 每帧调用估计人数
├── field_bridge::maybe_feed_calibration()  # 校准期间调用
└── field_bridge::parse_node_positions()    # 启动时解析配置
```

### 4.3 调用链详情

**主循环中的占用估计**：
```
main.rs:tokio::spawn(async move { ... })  // 主处理循环
    └── process_csi_frame()
        ├── field_bridge::occupancy_or_fallback()
        │   ├── field.status() 检查
        │   ├── field.estimate_occupancy()  [field_model.rs]
        │   │   └── 特征值分解 (需 eigenvalue 特性)
        │   ├── field.extract_perturbation()  [field_model.rs]
        │   │   └── SVD 投影计算
        │   └── score_to_person_count()  [main.rs]
        └── 更新 SensingUpdate.person_count
```

**校准流程**：
```
main.rs:handle_calibration_command()
    └── field_bridge::maybe_feed_calibration()
        └── field.feed_calibration()  [field_model.rs]
            └── WelfordStats::update()  # 在线统计更新
```

## 5. 依赖与外部交互

### 5.1 模块依赖

| 依赖模块 | 使用内容 | 用途 |
|---------|---------|------|
| `wifi-densepose-signal::field_model` | `FieldModel`, `FieldModelConfig`, `CalibrationStatus`, `BodyPerturbation` | 物理场模型核心 |
| `main.rs` | `score_to_person_count()` | 回退计数方法 |

### 5.2 数据流

```
ESP32 CSI 帧
    ↓ UDP 接收
main.rs:frame_history (VecDeque<Vec<f64>>)
    ↓ 每 100ms tick
field_bridge::occupancy_or_fallback()
    ├─→ FieldModel::estimate_occupancy()
    │       ↓ 特征值分析
    │   人数估计 (0-N)
    │
    ├─→ FieldModel::extract_perturbation()
    │       ↓ 扰动能量计算
    │   total_energy → 阈值判断
    │
    └─→ score_to_person_count()
            ↓ 启发式规则
        人数估计
```

### 5.3 配置接口

**环境变量**：
```bash
SENSING_NODE_POSITIONS="0,0,1.5;3,0,1.5;1.5,3,1.5"  # 三个节点位置
```

**CLI 参数**（main.rs）：
```bash
sensing-server --calibrate  # 启动校准模式
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|-----|------|---------|
| **硬编码能量阈值** | 不同环境下准确性差异 | 阈值应基于校准数据自适应 |
| **单链路限制** | 多 ESP32 场景下精度下降 | 需扩展支持多链路配置 |
| **特征值特性依赖** | 无 BLAS 时 estimate_occupancy 不可用 | 提供清晰的回退路径 |
| **帧历史内存** | 长期运行内存增长 | VecDeque 有界，但 50 帧可能不足 |
| **空输入处理** | parse_node_positions 返回空 Vec | 调用方需检查长度 |

### 6.2 边界条件

1. **空帧历史**：`occupancy_or_fallback()` 在 `frames.is_empty()` 时立即回退
2. **FieldModel 未校准**：所有方法回退到 `score_to_person_count()`
3. **解析错误**：`parse_node_positions()` 跳过错误条目，可能返回空或部分结果
4. **能量阈值边界**：`total_energy > 1.0` 区分 0/1 人，阈值以下可能误判

### 6.3 改进建议

#### 短期（高优先级）

1. **自适应能量阈值**：
   ```rust
   // 当前：硬编码常量
   const ENERGY_THRESH_2: f64 = 12.0;
   
   // 建议：基于校准数据动态计算
   pub fn compute_adaptive_thresholds(field: &FieldModel) -> (f64, f64) {
       let baseline_energy = field.get_baseline_energy();
       (baseline_energy * 3.0, baseline_energy * 6.0)
   }
   ```

2. **多链路支持**：
   ```rust
   // 当前：强制单链路
   pub fn single_link_config() -> FieldModelConfig
   
   // 建议：根据实际节点数配置
   pub fn multi_link_config(n_links: usize) -> FieldModelConfig
   ```

3. **配置化窗口大小**：
   ```rust
   // 当前：硬编码 50 帧
   const OCCUPANCY_WINDOW: usize = 50;
   
   // 建议：基于帧率动态调整
   pub struct OccupancyConfig {
       window_duration_ms: u64,  // 默认 2500ms
       sample_rate_hz: u64,      // 默认 20Hz
   }
   ```

#### 中期（中优先级）

4. **置信度输出**：
   ```rust
   pub struct OccupancyEstimate {
       pub count: usize,
       pub confidence: f32,      // 基于能量与阈值的距离
       pub method: OccupancyMethod,  // Eigenvalue | Perturbation | Heuristic
   }
   ```

5. **历史平滑**：
   - 实现滑动窗口中值滤波避免瞬时跳变
   - 考虑运动趋势预测

6. **校准进度报告**：
   ```rust
   pub fn calibration_progress(field: &FieldModel) -> f32 {
       field.calibration_frame_count() as f32 / 
       field.config().min_calibration_frames as f32
   }
   ```

#### 长期（低优先级）

7. **机器学习增强**：
   - 用轻量级分类器（如决策树）替代固定阈值
   - 在线学习适应特定环境

8. **多模态融合**：
   - 结合 RSSI、相位信息提高精度
   - 与其他传感器（PIR、摄像头）融合

### 6.4 测试覆盖

当前测试覆盖：
- ✅ `parse_node_positions` 正常解析
- ✅ 空输入处理
- ✅ 无效条目跳过
- ✅ 部分有效输入

**建议补充**：
- `occupancy_or_fallback` 各分支覆盖（需 mock FieldModel）
- 能量阈值边界测试
- 多链路场景测试
- 长时间运行稳定性测试

### 6.5 性能考虑

| 操作 | 复杂度 | 优化建议 |
|-----|-------|---------|
| `occupancy_or_fallback` | O(OCCUPANCY_WINDOW × n_subcarriers) | 预分配 Vec 避免重复分配 |
| `maybe_feed_calibration` | O(n_subcarriers) | 无显著瓶颈 |
| `parse_node_positions` | O(n_nodes) | 仅在启动调用，无需优化 |

**内存占用**：
- `frame_history`：50 帧 × 56 子载波 × 8 字节 ≈ 22KB（单链路）
- 建议监控实际使用，必要时调整窗口大小
