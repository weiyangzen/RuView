# field_bridge.rs 深度研究文档

## 1. 场景与职责

`field_bridge.rs` 是 WiFi-DensePose sensing-server 与底层信号处理 crate（`wifi-densepose-signal`）之间的关键桥接层。它实现了基于特征值分解（SVD）的物理感知人员计数方法，作为传统启发式计数的补充和增强。

### 核心职责

1. **场模型集成**：将 sensing-server 的帧数据转换为 `FieldModel` 可处理的格式
2. **多层级人数估计**：
   - 首选：基于特征值的物理模型估计（`estimate_occupancy`）
   - 次选：微扰能量阈值法（`extract_perturbation`）
   - 后备：基于分数的启发式方法（`score_to_person_count`）
3. **单链路配置管理**：适配单 ESP32 节点场景（n_links=1）
4. **节点位置解析**：解析多静态融合配置中的节点坐标

### 在系统架构中的位置

```
sensing-server (main.rs)
    ├── field_bridge.rs (本模块)
    │   └── wifi-densepose-signal::field_model (外部 crate)
    ├── multistatic_bridge.rs (多静态融合桥接)
    └── tracker_bridge.rs (追踪器桥接)
```

## 2. 功能点目的

### 2.1 occupancy_or_fallback - 分层人数估计

**目的**：提供鲁棒的人数估计，优先使用物理模型，降级时无缝切换

**决策层级**：
```
FieldModel 状态
├── Fresh/Stale (已校准)
│   ├── estimate_occupancy() 成功 → 返回计数
│   └── 失败 → 微扰能量阈值法
│       ├── energy > ENERGY_THRESH_3 → 3人
│       ├── energy > ENERGY_THRESH_2 → 2人
│       ├── energy > 1.0 → 1人
│       └── 否则 → 0人
└── 其他状态 (未校准/收集中)
    └── score_to_person_count() (启发式方法)
```

### 2.2 maybe_feed_calibration - 校准数据收集

**目的**：在空房间状态下收集基线数据，用于构建环境场模型

**触发条件**：
- FieldModel 状态为 `Collecting`
- 有最新的帧数据可用

### 2.3 parse_node_positions - 节点位置解析

**目的**：解析用户配置的多静态节点坐标，用于空间定位和多链路融合

**输入格式**：`"x,y,z;x,y,z;..."`（分号分隔的三元组）

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
// 模块级常量
const OCCUPANCY_WINDOW: usize = 50;    // 用于微扰提取的帧窗口大小
const ENERGY_THRESH_2: f64 = 12.0;     // 检测第2人的能量阈值
const ENERGY_THRESH_3: f64 = 25.0;     // 检测第3人的能量阈值

// FieldModel 配置（单链路模式）
pub fn single_link_config() -> FieldModelConfig {
    FieldModelConfig {
        n_links: 1,  // 关键：避免 DimensionMismatch 错误
        ..FieldModelConfig::default()
    }
}
```

### 3.2 关键算法流程

#### 3.2.1 分层人数估计流程

```rust
pub fn occupancy_or_fallback(
    field: &FieldModel,
    frame_history: &VecDeque<Vec<f64>>,
    smoothed_score: f64,
    prev_count: usize,
) -> usize {
    match field.status() {
        CalibrationStatus::Fresh | CalibrationStatus::Stale => {
            // 1. 收集最近 50 帧
            let frames = frame_history.iter().rev().take(50).cloned().collect();
            
            // 2. 尝试特征值方法
            match field.estimate_occupancy(&frames) {
                Ok(count) => return count,
                Err(_) => {} // 降级到微扰能量
            }
            
            // 3. 微扰能量阈值法
            let observation = vec![frames[0].clone()]; // [n_links=1][n_subcarriers]
            match field.extract_perturbation(&observation) {
                Ok(perturbation) => {
                    match perturbation.total_energy {
                        e if e > 25.0 => 3,
                        e if e > 12.0 => 2,
                        e if e > 1.0 => 1,
                        _ => 0,
                    }
                }
                Err(_) => score_to_person_count(smoothed_score, prev_count)
            }
        }
        _ => score_to_person_count(smoothed_score, prev_count)
    }
}
```

#### 3.2.2 校准数据喂养流程

```rust
pub fn maybe_feed_calibration(
    field: &mut FieldModel,
    frame_history: &VecDeque<Vec<f64>>
) {
    // 仅在收集状态执行
    if field.status() != CalibrationStatus::Collecting {
        return;
    }
    
    if let Some(latest) = frame_history.back() {
        // 包装为单链路观测格式
        let observations = vec![latest.clone()]; // [1][n_subcarriers]
        if let Err(e) = field.feed_calibration(&observations) {
            tracing::debug!("FieldModel calibration feed: {e}");
        }
    }
}
```

### 3.3 物理模型原理

#### SVD 特征值分解基础

```
FieldModel 核心算法（在 wifi-densepose-signal crate 中实现）：

1. 校准阶段（空房间）：
   - 收集 M 帧 CSI 数据，每帧 N 个子载波
   - 构建协方差矩阵 C = X^T X / M，其中 X ∈ R^(M×N)
   - SVD 分解：C = U Σ V^T
   - 前 K 个特征向量构成环境基（environmental modes）

2. 运行时分解：
   - 新观测 x ∈ R^N
   - 投影到环境基：x_proj = Σ (x·u_i) u_i
   - 微扰残差：x_pert = x - x_proj
   - 微扰能量：E = ||x_pert||²

3. 人数估计：
   - 微扰能量与人体数量正相关
   - 使用阈值或回归模型映射能量→人数
```

#### 能量阈值设定依据

```rust
const ENERGY_THRESH_2: f64 = 12.0;
const ENERGY_THRESH_3: f64 = 25.0;
```

这些阈值基于经验校准：
- **空房间**：微扰能量 ≈ 0（仅有环境噪声）
- **1人**：微扰能量 1-12（身体对信号的中等程度扰动）
- **2人**：微扰能量 12-25（多个身体产生的叠加扰动）
- **3人+**：微扰能量 > 25（显著的信号扰动）

## 4. 关键代码路径与文件引用

### 4.1 模块依赖

```
field_bridge.rs
├── wifi-densepose-signal::ruvsense::field_model
│   ├── FieldModel          (核心场模型)
│   ├── FieldModelConfig    (配置结构)
│   ├── CalibrationStatus   (校准状态枚举)
│   └── Perturbation        (微扰结果)
└── main.rs
    └── score_to_person_count  (启发式人数估计)
```

### 4.2 调用链分析

#### 人数估计调用链（来自 main.rs）
```rust
// AppStateInner::person_count()
fn person_count(&self) -> usize {
    match self.field_model.as_ref() {
        Some(fm) => {
            // 选择帧历史（全局或最近节点）
            let history = if !self.frame_history.is_empty() {
                &self.frame_history
            } else {
                // 从 node_states 获取最近节点的历史
                self.node_states.values()
                    .max_by_key(|ns| ns.last_frame_time)
                    .map(|ns| &ns.frame_history)
                    .unwrap_or(&self.frame_history)
            };
            
            // 调用桥接层
            field_bridge::occupancy_or_fallback(
                fm, history, 
                self.smoothed_person_score, 
                self.prev_person_count
            )
        }
        None => score_to_person_count(self.smoothed_person_score, self.prev_person_count)
    }
}
```

#### 校准喂养调用链
```rust
// ESP32 UDP 帧处理流程
parse_esp32_frame() → 
    extract_features_from_frame() →
        maybe_feed_calibration(&mut field_model, &frame_history)
```

### 4.3 配置解析流程

```rust
// CLI 参数解析
--node-positions "0,0,1.5;3,0,1.5;1.5,3,1.5"
    ↓
parse_node_positions(input)
    ↓
vec![
    [0.0, 0.0, 1.5],   // 节点 0 坐标
    [3.0, 0.0, 1.5],   // 节点 1 坐标
    [1.5, 3.0, 1.5],   // 节点 2 坐标
]
```

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 模块 | 用途 |
|-------|------|------|
| wifi-densepose-signal | `ruvsense::field_model` | 核心场模型实现 |
| tracing | `debug!`, `warn!` | 日志记录 |

### 5.2 FieldModel API 详解

```rust
// 来自 wifi-densepose-signal crate

pub struct FieldModel {
    // 内部状态
}

impl FieldModel {
    /// 获取当前校准状态
    pub fn status(&self) -> CalibrationStatus;
    
    /// 喂养校准数据
    /// observations: [n_links][n_subcarriers]
    pub fn feed_calibration(&mut self, observations: &[Vec<f64>]) 
        -> Result<(), FieldModelError>;
    
    /// 估计人数（使用特征值方法）
    /// frames: 时间窗口内的帧序列
    pub fn estimate_occupancy(&self, frames: &[Vec<f64>]) 
        -> Result<usize, FieldModelError>;
    
    /// 提取微扰能量
    /// observation: [n_links][n_subcarriers]
    pub fn extract_perturbation(&self, observation: &[Vec<f64>]) 
        -> Result<Perturbation, FieldModelError>;
}

pub enum CalibrationStatus {
    Uninitialized,  // 未初始化
    Collecting,     // 正在收集校准数据
    Fresh,          // 刚校准完成
    Stale,          // 校准数据已过期
}

pub struct Perturbation {
    pub total_energy: f64,
    pub mode_energies: Vec<f64>,  // 各特征模式的能量分布
}
```

### 5.3 与主程序的状态同步

```rust
// main.rs 中的 FieldModel 生命周期

// 1. 初始化（--calibrate 标志）
if args.calibrate {
    let config = field_bridge::single_link_config();
    state.field_model = Some(FieldModel::new(config));
    // 状态自动变为 Collecting
}

// 2. 运行时更新
// 每帧调用 maybe_feed_calibration() 喂养数据
// 当收集足够数据后，状态自动变为 Fresh

// 3. 使用
// person_count() 根据状态选择估计方法

// 4. 过期处理
// 校准数据随时间过期（Stale），需要重新校准
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 单链路假设限制 | 中 | 当前 `single_link_config()` 固定 n_links=1，多节点部署时可能丢失信息 |
| 硬编码阈值 | 中 | ENERGY_THRESH_2/3 是经验值，不同环境可能需要调整 |
| 校准依赖 | 高 | 需要空房间状态进行校准，实际部署中可能难以满足 |
| 维度不匹配 | 低 | 子载波数量变化会导致 DimensionMismatch 错误 |

### 6.2 边界条件

```rust
// 1. 空帧历史
occupancy_or_fallback(field, &VecDeque::new(), score, prev) 
    → 返回 score_to_person_count(score, prev)

// 2. 校准中状态
field.status() == CalibrationStatus::Collecting
    → 直接返回启发式结果

// 3. 微扰提取失败
extract_perturbation() 返回 Err
    → 降级到启发式方法

// 4. 节点位置解析失败
parse_node_positions("abc;1,2,3") 
    → 跳过无效条目，返回 vec![[1.0, 2.0, 3.0]]

// 5. 能量阈值边界
perturbation.total_energy == 12.0 
    → 判定为 2 人（使用 > 而非 >=）
```

### 6.3 改进建议

#### 短期（高优先级）

1. **自适应阈值**：
   ```rust
   // 当前：硬编码阈值
   const ENERGY_THRESH_2: f64 = 12.0;
   
   // 改进：基于校准数据动态计算
   pub fn compute_thresholds(&self, calibration_data: &[Vec<f64>]) -> Thresholds {
       let mean_energy = compute_mean_perturbation(calibration_data);
       Thresholds {
           one_person: mean_energy * 2.0,
           two_person: mean_energy * 5.0,
           three_person: mean_energy * 10.0,
       }
   }
   ```

2. **多链路支持**：
   ```rust
   // 当前：固定单链路
   pub fn single_link_config() -> FieldModelConfig
   
   // 改进：根据节点数量动态配置
   pub fn multi_link_config(n_nodes: usize) -> FieldModelConfig {
       FieldModelConfig {
           n_links: n_nodes,
           // ...
       }
   }
   ```

3. **校准质量评估**：
   ```rust
   pub fn calibration_quality(&self) -> f64 {
       // 基于校准数据的方差、信噪比等指标
       // 返回质量分数，低于阈值时提示重新校准
   }
   ```

#### 中期（中优先级）

4. **在线自适应**：
   - 当前：校准后阈值固定
   - 改进：运行时根据环境变化自动调整阈值
   - 使用滑动窗口统计更新基线

5. **不确定性量化**：
   ```rust
   pub struct OccupancyEstimate {
       pub count: usize,
       pub confidence: f64,      // 估计置信度
       pub alternative: Vec<(usize, f64)>, // 备选假设及概率
   }
   ```

6. **多模型融合**：
   - 结合场模型、启发式方法和 ML 模型的输出
   - 使用贝叶斯融合或简单投票机制

#### 长期（低优先级）

7. **无校准初始化**：
   - 研究无需空房间校准的初始化方法
   - 可能方向：迁移学习、元学习

8. **物理模型增强**：
   - 引入 Fresnel 区模型提高定位精度
   - 结合多静态几何进行 3D 定位

### 6.4 测试覆盖分析

当前测试覆盖：
```rust
#[cfg(test)]
mod tests {
    fn test_parse_node_positions()           // ✓ 正常解析
    fn test_parse_node_positions_empty()     // ✓ 空输入
    fn test_parse_node_positions_invalid()   // ✓ 无效条目
    fn test_parse_node_positions_partial_triplet() // ✓ 部分三元组
}
```

缺失测试场景：
```rust
#[test]
fn test_occupancy_or_fallback_fresh() {
    // 测试 Fresh 状态下的完整流程
}

#[test]
fn test_occupancy_or_fallback_estimate_failure() {
    // 测试 estimate_occupancy 失败时的降级
}

#[test]
fn test_perturbation_threshold_boundary() {
    // 测试能量阈值边界条件
    // energy = 1.0, 1.0001, 11.999, 12.0, 12.001, etc.
}

#[test]
fn test_calibration_feed_while_not_collecting() {
    // 测试非 Collecting 状态下喂养被忽略
}
```

### 6.5 性能特征

| 操作 | 时间复杂度 | 估计延迟 |
|------|-----------|---------|
| occupancy_or_fallback（特征值路径） | O(N² × M) | ~5-10 ms |
| occupancy_or_fallback（微扰路径） | O(N) | ~0.1 ms |
| occupancy_or_fallback（启发式路径） | O(1) | ~0.01 ms |
| parse_node_positions | O(L) | ~1 μs |

其中：
- N = 子载波数量（通常 56）
- M = 帧窗口大小（50）
- L = 输入字符串长度

**注**：特征值路径的延迟主要来自 SVD 分解，在大规模部署时可能需要优化。
