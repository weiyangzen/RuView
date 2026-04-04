# dynamics.rs 研究文档

## 场景与职责

`dynamics.rs` 是 `ruv-neural-graph` crate 的时间动态分析模块，负责追踪脑连接图拓扑指标随时间的变化。该模块实现了 `TopologyTracker` 结构，用于检测脑网络状态转换、计算拓扑变化率，为认知状态监测和神经动力学研究提供量化工具。

**核心职责：**
1. 累积时序脑图并计算拓扑指标快照
2. 追踪全局效率、聚类系数、Fiedler 值等关键指标
3. 检测显著的拓扑状态转换
4. 计算拓扑指标的变化率
5. 提供时间序列数据导出功能

## 功能点目的

### 1. TopologySnapshot 结构
存储单个时间点的完整拓扑指标快照：
- `timestamp`: 图的时间戳
- `global_efficiency`: 全局效率（信息传输能力）
- `clustering`: 聚类系数（局部连接紧密程度）
- `fiedler`: Fiedler 值（代数连通性）
- `density`: 图密度
- `total_weight`: 总边权重（最小割代理指标）

### 2. TopologyTracker 结构
时序拓扑追踪器，维护历史快照序列：
- 累积 `BrainGraph` 并计算指标
- 提供历史数据查询接口
- 实现状态转换检测算法

### 3. track 方法
核心追踪方法，对输入脑图：
- 调用 `global_efficiency()` 计算全局效率
- 调用 `clustering_coefficient()` 计算聚类系数
- 调用 `fiedler_value()` 计算 Fiedler 值
- 提取图的密度和总权重
- 存储为新的 `TopologySnapshot`

### 4. detect_transitions 方法
基于全局效率变化检测状态转换：
- 计算相邻快照间全局效率的绝对变化
- 变化超过阈值时标记为转换点
- 返回转换发生的时间戳列表

### 5. rate_of_change 方法
计算全局效率的变化率（导数）：
- 使用相邻快照计算差分
- 返回 (timestamp, d_efficiency/dt) 序列
- 处理时间间隔异常（dt 接近零时返回 0）

### 6. 时间序列导出方法
提供多种指标的时间序列导出：
- `mincut_timeseries()`: 总权重时间序列
- `fiedler_timeseries()`: Fiedler 值时间序列
- `efficiency_timeseries()`: 全局效率时间序列
- `clustering_timeseries()`: 聚类系数时间序列

## 具体技术实现

### 数据结构

```rust
#[derive(Debug, Clone)]
pub struct TopologySnapshot {
    pub timestamp: f64,
    pub global_efficiency: f64,
    pub clustering: f64,
    pub fiedler: f64,
    pub density: f64,
    pub total_weight: f64,
}

pub struct TopologyTracker {
    history: Vec<TopologySnapshot>,
}
```

### 关键流程

**追踪流程：**
```
BrainGraph 输入
    ↓
计算全局效率: global_efficiency(graph)
计算聚类系数: clustering_coefficient(graph)
计算 Fiedler 值: fiedler_value(graph)
提取密度: graph.density()
提取总权重: graph.total_weight()
    ↓
创建 TopologySnapshot
    ↓
推入 history Vec
```

**状态转换检测流程：**
```
遍历 history[i=1..n]
    ↓
计算 delta = |efficiency[i] - efficiency[i-1]|
    ↓
if delta > threshold:
    记录 history[i].timestamp 为转换点
    ↓
返回转换时间戳列表
```

**变化率计算流程：**
```
使用 history.windows(2) 获取相邻对
    ↓
对于每对 (prev, curr):
    dt = curr.timestamp - prev.timestamp
    de = curr.global_efficiency - prev.global_efficiency
    rate = if dt > 1e-15 { de / dt } else { 0.0 }
    ↓
返回 (curr.timestamp, rate) 列表
```

### 数值稳定性

1. **除零保护**: `rate_of_change` 中检查 `dt.abs() > 1e-15`
2. **空序列处理**: 所有方法在 `history.len() < 2` 时返回空 Vec
3. **浮点比较**: 使用标准浮点运算，未使用 epsilon 容差

## 关键代码路径与文件引用

### 内部依赖
- `metrics.rs`: `clustering_coefficient()`, `global_efficiency()`
- `spectral.rs`: `fiedler_value()`

### 外部依赖
- `ruv_neural_core::graph::BrainGraph`: 输入图类型

### 关键代码位置
- 行 12-27: `TopologySnapshot` 结构定义
- 行 30-33: `TopologyTracker` 结构定义
- 行 44-54: `track` 方法实现
- 行 74-79: `mincut_timeseries` 实现
- 行 81-89: `fiedler_timeseries` 实现
- 行 107-127: `detect_transitions` 实现
- 行 129-146: `rate_of_change` 实现
- 行 155-262: 单元测试

## 依赖与外部交互

### 上游调用方
- 脑网络分析管道：累积时序图并追踪拓扑演化
- 认知状态检测：基于转换检测识别状态变化
- 实时监控：使用变化率指标进行动态评估

### 下游依赖
- `metrics.rs`: 
  - `global_efficiency()`: 计算全局效率
  - `clustering_coefficient()`: 计算聚类系数
- `spectral.rs`:
  - `fiedler_value()`: 计算代数连通性
- `ruv-neural-core/src/graph.rs`:
  - `BrainGraph::density()`: 图密度
  - `BrainGraph::total_weight()`: 总边权重

### 测试覆盖
- `tracker_stores_history`: 验证历史累积功能
- `mincut_timeseries_correct_length`: 验证时间序列长度
- `detect_transitions_returns_correct_timestamps`: 验证转换检测
- `rate_of_change_correct_length`: 验证变化率计算

## 风险、边界与改进建议

### 当前限制

1. **单一转换指标**: 仅基于全局效率检测转换，未使用多指标联合判断
2. **固定阈值**: `detect_transitions` 使用绝对阈值，未考虑基线变化
3. **无滑动窗口**: 未实现移动平均或平滑处理
4. **内存累积**: `history` 无限增长，长时间运行可能内存溢出
5. **无异常检测**: 未识别离群值或异常拓扑状态

### 边界条件

1. **空追踪器**: `is_empty()` 和 `len()` 正确处理空状态
2. **单点历史**: 转换检测和变化率计算在单点时返回空
3. **时间戳重复**: 未处理相同时间戳的情况（可能导致 dt=0）
4. **阈值选择**: 转换检测对阈值敏感，需领域知识调参

### 改进建议

1. **多指标转换检测**
   ```rust
   pub fn detect_transitions_multi(&self, thresholds: &TopologyThresholds) -> Vec<f64> {
       // 综合效率、聚类、Fiedler 变化
       let eff_changes = self.efficiency_changes();
       let clust_changes = self.clustering_changes();
       let fiedler_changes = self.fiedler_changes();
       // 多数投票或加权组合
   }
   ```

2. **自适应阈值**
   ```rust
   pub fn detect_transitions_adaptive(&self, n_sigma: f64) -> Vec<f64> {
       let mean = self.mean_efficiency_change();
       let std = self.std_efficiency_change();
       let threshold = mean + n_sigma * std;
       self.detect_transitions(threshold)
   }
   ```

3. **滑动窗口平滑**
   ```rust
   pub fn smoothed_efficiency(&self, window_size: usize) -> Vec<(f64, f64)> {
       // 移动平均或指数平滑
   }
   ```

4. **内存管理**
   ```rust
   pub fn with_max_history(mut self, max_size: usize) -> Self {
       self.max_history = max_size;
       self
   }
   
   fn prune_if_needed(&mut self) {
       if self.history.len() > self.max_history {
           let to_remove = self.history.len() - self.max_history;
           self.history.drain(0..to_remove);
       }
   }
   ```

5. **统计摘要**
   ```rust
   pub fn summary_statistics(&self) -> TopologyStats {
       TopologyStats {
           mean_efficiency: self.history.iter().map(|s| s.global_efficiency).sum() / self.len() as f64,
           std_efficiency: /* ... */,
           trend: self.compute_trend(),
           // ...
       }
   }
   ```

6. **异常检测**
   ```rust
   pub fn detect_outliers(&self, method: OutlierMethod) -> Vec<usize> {
       // 使用 IQR、Z-score 或孤立森林检测异常快照
   }
   ```

7. **持久化支持**
   ```rust
   impl TopologyTracker {
       pub fn save_to_file(&self, path: &Path) -> Result<()>;
       pub fn load_from_file(path: &Path) -> Result<Self>;
   }
   ```
