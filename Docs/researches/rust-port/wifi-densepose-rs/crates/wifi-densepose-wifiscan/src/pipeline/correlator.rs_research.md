# correlator.rs 深度研究文档

## 场景与职责

`BssidCorrelator` 是 WiFi DensePose 信号智能管道的第三阶段（Stage 3），负责构建 BSSID 之间的空间相关性图。通过计算多个 BSSID 信号的时间交叉相关性，识别哪些 AP 受到同一人体运动的共同影响，从而将 BSSID 分组为空间聚类。

### 应用场景

- **空间感知**：识别受同一人体运动影响的 AP 组
- **噪声过滤**：不相关的 BSSID 可能是噪声或远离目标区域
- **信号增强**：相关 BSSID 的协同响应可用于增强检测
- **多目标区分**：不同聚类可能对应不同位置的运动源

### 设计约束

- 使用 Pearson 相关系数衡量 BSSID 间的线性相关性
- 基于相关性阈值进行简单聚类（BFS 算法）
- 当前为轻量级实现，预留升级到完整 GNN 的接口

## 功能点目的

1. **相关性矩阵计算**：计算所有 BSSID 对之间的 Pearson 相关系数
2. **空间聚类**：基于相关性阈值将 BSSID 分组为协同响应簇
3. **多样性评分**：计算每个 BSSID 与其他 BSSID 的相关程度
4. **历史管理**：维护滑动窗口的历史数据用于相关性计算

## 具体技术实现

### 核心数据结构

```rust
pub struct BssidCorrelator {
    histories: Vec<Vec<f32>>,    // 每 BSSID 的历史缓冲区
    window: usize,               // 相关性窗口大小（帧数）
    n_bssids: usize,             // 追踪的 BSSID 数量
    correlation_threshold: f32,  // 共变分类阈值（默认 0.7）
}

#[derive(Debug, Clone)]
pub struct CorrelationResult {
    pub matrix: Vec<Vec<f32>>,   // n x n Pearson 相关矩阵
    pub clusters: Vec<usize>,    // 每 BSSID 的聚类分配
    pub diversity: Vec<f32>,     // 每 BSSID 空间多样性评分 [0, 1]
    pub n_active: usize,         // 当前活跃 BSSID 数
}
```

### 关键算法流程

**1. 主更新流程（update）**

```rust
pub fn update(&mut self, amplitudes: &[f32]) -> CorrelationResult
```

处理步骤：
1. 更新历史缓冲区（滑动窗口）
2. 计算 n x n Pearson 相关矩阵
3. 基于阈值查找聚类（BFS）
4. 计算每 BSSID 多样性评分
5. 返回相关性结果

**2. Pearson 相关系数计算（pearson_r）**

```rust
fn pearson_r(x: &[f32], y: &[f32]) -> f32
```

计算公式：
```
r = cov(X, Y) / (σ_X * σ_Y)

where:
  cov(X, Y) = Σ((x_i - μ_x) * (y_i - μ_y))
  σ_X = sqrt(Σ(x_i - μ_x)^2)
  σ_Y = sqrt(Σ(y_i - μ_y)^2)
```

实现优化：
- 单次遍历计算均值、协方差和方差
- 处理分母接近零的情况（返回 0.0）

**3. 聚类查找（find_clusters）**

使用 BFS（广度优先搜索）进行简单聚类：

```rust
fn find_clusters(&self, corr: &[Vec<f32>], n: usize) -> Vec<usize>
```

算法步骤：
1. 初始化所有 BSSID 为未分配
2. 对于每个未分配的 BSSID：
   - 创建新聚类
   - BFS 遍历所有相关性超过阈值的邻居
   - 将邻居分配到同一聚类
3. 返回聚类 ID 向量

**4. 多样性评分计算**

```rust
let diversity: Vec<f32> = (0..n)
    .map(|i| {
        let count = (0..n)
            .filter(|&j| j != i && corr_matrix[i][j].abs() > threshold)
            .count();
        count as f32 / (n.max(1) - 1) as f32
    })
    .collect();
```

含义：每个 BSSID 与其他 BSSID 的相关比例，高多样性表示该 BSSID 与许多其他 AP 协同响应。

### CorrelationResult 辅助方法

```rust
impl CorrelationResult {
    pub fn n_clusters(&self) -> usize;      // 聚类数量
    pub fn mean_correlation(&self) -> f32;  // 平均绝对相关性
}
```

## 关键代码路径与文件引用

### 文件内关键路径

| 行号 | 代码 | 说明 |
|------|------|------|
| 14-23 | `BssidCorrelator` 结构体 | 主结构体定义 |
| 32-39 | `new()` 构造函数 | 创建相关器实例 |
| 45-90 | `update()` 主方法 | 核心更新逻辑 |
| 93-119 | `find_clusters()` | BFS 聚类算法 |
| 129-140 | `CorrelationResult` 结构体 | 结果类型定义 |
| 142-167 | `CorrelationResult` 方法 | n_clusters, mean_correlation |
| 170-199 | `pearson_r()` | Pearson 相关系数计算 |

### 调用关系

**被调用方：**
- `orchestrator.rs` (Stage 8): 行 170
  ```rust
  let corr = self.correlator.update(&amps_f32);
  ```
  每帧调用以更新相关性分析

- `orchestrator.rs`: 行 173
  ```rust
  let motion = self.motion.estimate(&residuals, &weights, &corr.diversity);
  ```
  将多样性评分传递给运动估计器

- `orchestrator.rs`: 行 186
  ```rust
  f64::from(corr.mean_correlation())
  ```
  平均相关性用于质量门评估

**依赖类型（来自 domain/result.rs）：**
- 无直接依赖

## 依赖与外部交互

### 内部依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `pipeline/mod.rs` | 模块 | 通过 `pub mod correlator` 暴露 |

### 外部 crate 依赖

- 纯 Rust 标准库实现
- 无外部数学库依赖

### 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| window | 30 | 相关性计算窗口（帧） |
| correlation_threshold | 0.7 | 共变分类阈值 |

### 复杂度分析

- **时间复杂度**: O(n² * w) 每帧，其中 n=BSSID 数，w=窗口大小
  - 计算 n x n 相关矩阵：O(n² * w)
  - BFS 聚类：O(n²)
- **空间复杂度**: O(n * w) 用于历史缓冲区

## 风险、边界与改进建议

### 已知风险

1. **计算复杂度**：
   - O(n²) 的相关矩阵计算在大规模 BSSID（>50）时可能成为瓶颈
   - 当前实现未使用并行计算

2. **聚类质量**：
   - 简单阈值+BFS 聚类可能产生不自然的边界
   - 未考虑相关性强度差异

3. **历史窗口**：
   - 固定窗口大小可能不适应不同运动速度
   - 快速运动需要短窗口，慢速运动需要长窗口

### 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 历史不足 | 使用可用数据计算（可能不准确） |
| 单 BSSID | 自相关性为 1.0，单独聚类 |
| 全零信号 | Pearson 返回 0.0（分母检查） |
| 空输入 | 通过 min() 处理，返回零矩阵 |

### 测试覆盖

测试文件位置：本文件底部 `#[cfg(test)]` 模块（行 201-267）

| 测试用例 | 目的 |
|----------|------|
| `pearson_perfect_correlation` | 验证完全正相关（r=1.0） |
| `pearson_negative_correlation` | 验证完全负相关（r=-1.0） |
| `pearson_no_correlation` | 验证低相关性 |
| `correlator_basic_update` | 验证基本更新功能 |
| `correlator_detects_covarying_bssids` | 验证共变 BSSID 聚类 |
| `mean_correlation_zero_for_one_bssid` | 验证单 BSSID 边界 |

### 改进建议

1. **算法升级（注释中已提及）**：
   - 实现完整的 `RuvectorLayer` GNN
   - 使用消息传递网络替代简单相关性
   - 需要 CSI 数据训练的维度权重

2. **性能优化**：
   - 使用 SIMD 加速 Pearson 计算
   - 实现增量相关性更新（而非全量重算）
   - 使用稀疏矩阵表示（大多数 BSSID 不相关）

3. **聚类改进**：
   - 使用谱聚类（Spectral Clustering）替代 BFS
   - 实现 DBSCAN 密度聚类
   - 添加时序一致性约束（聚类不应频繁变化）

4. **自适应窗口**：
   - 根据运动速度动态调整窗口大小
   - 实现指数加权相关性（近期数据权重更高）

5. **可视化支持**：
   - 输出相关性矩阵用于调试
   - 添加聚类可视化接口

### 与架构文档的对应

本模块对应 ADR-022 Phase 2 中的 Stage 3:
> "BSSID spatial correlation via GNN message passing" - 构建交叉相关性图，节点为 BSSID，边表示 RSSI 历史的时间交叉相关性

注释明确说明当前为轻量级实现：
> "Note: The full `RuvectorLayer` GNN requires matching dimension weights trained on CSI data. For Phase 2 we use a lightweight correlation-based approach that can be upgraded to GNN later."
