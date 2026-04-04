# topology.rs 研究报告

## 场景与职责

`topology.rs` 是 `ruv-neural-core` crate 中定义拓扑分析结果类型的模块。该模块封装了图论分析在大脑连接网络上的应用结果，包括最小割（mincut）、模块检测（modularity）和认知状态分类，是连接脑网络拓扑与认知功能解释的关键桥梁。

**核心职责：**
1. 定义最小割计算结果（MincutResult），量化网络分离程度
2. 支持多路分割（MultiPartition），用于模块检测
3. 定义认知状态枚举（CognitiveState），将拓扑特征映射到功能解释
4. 提供拓扑度量集合（TopologyMetrics），综合描述网络特性

## 功能点目的

### 1. MincutResult 结构体
全局最小割计算结果，反映网络的最弱连接点：
- `cut_value`: 割的权重值（跨越割的边权重之和）
- `partition_a`, `partition_b`: 分割后的两个节点集合
- `cut_edges`: 跨越割的边列表（源, 目标, 权重）
- `timestamp`: 源图的时间戳

应用：识别大脑网络的"瓶颈"，评估信息整合能力。

### 2. MultiPartition 结构体
多路图分割结果，用于模块检测：
- `partitions`: 各模块的节点集合
- `cut_value`: 总割值
- `modularity`: Newman-Girvan 模块度分数

应用：识别大脑的功能模块（如默认模式网络、视觉网络）。

### 3. CognitiveState 枚举
从拓扑分析推断的认知状态：
- **Rest**: 静息状态
- **Focused**: 专注状态
- **MotorPlanning**: 运动规划
- **SpeechProcessing**: 语言处理
- **MemoryEncoding**: 记忆编码
- **MemoryRetrieval**: 记忆提取
- **Creative**: 创造性思维
- **Stressed**: 应激状态
- **Fatigued**: 疲劳状态
- **Sleep(SleepStage)**: 睡眠状态（含分期）
- **Unknown**: 未知状态

### 4. SleepStage 枚举
睡眠分期（基于 AASM 标准）：
- **Wake**: 清醒
- **N1**: N1 期（入睡期）
- **N2**: N2 期（浅睡眠）
- **N3**: N3 期（深睡眠）
- **Rem**: REM 期（快速眼动睡眠）

### 5. TopologyMetrics 结构体
综合拓扑度量集合：
- `global_mincut`: 全局最小割
- `modularity`: 模块度
- `global_efficiency`: 全局效率（逆路径长度）
- `local_efficiency`: 局部效率
- `graph_entropy`: 图熵（边权重分布熵）
- `fiedler_value`: Fiedler 值（代数连通性）
- `num_modules`: 检测到的模块数
- `timestamp`: 时间戳

## 具体技术实现

### 关键数据结构

```rust
// 最小割结果（行 6-18）
pub struct MincutResult {
    pub cut_value: f64,
    pub partition_a: Vec<usize>,
    pub partition_b: Vec<usize>,
    pub cut_edges: Vec<(usize, usize, f64)>,
    pub timestamp: f64,
}

// 多路分割（行 43-51）
pub struct MultiPartition {
    pub partitions: Vec<Vec<usize>>,
    pub cut_value: f64,
    pub modularity: f64,
}

// 认知状态（行 66-79）
pub enum CognitiveState {
    Rest, Focused, MotorPlanning, SpeechProcessing,
    MemoryEncoding, MemoryRetrieval, Creative, Stressed, Fatigued,
    Sleep(SleepStage),
    Unknown,
}

// 睡眠分期（行 82-89）
pub enum SleepStage {
    Wake, N1, N2, N3, Rem,
}

// 拓扑度量（行 92-110）
pub struct TopologyMetrics {
    pub global_mincut: f64,
    pub modularity: f64,
    pub global_efficiency: f64,
    pub local_efficiency: f64,
    pub graph_entropy: f64,
    pub fiedler_value: f64,
    pub num_modules: usize,
    pub timestamp: f64,
}
```

### 核心算法实现

**MincutResult 节点计数**（行 22-24）：
```rust
pub fn num_nodes(&self) -> usize {
    self.partition_a.len() + self.partition_b.len()
}
```
注意：此方法假设分割是完备的（所有节点被分配），无验证。

**割边数量**（行 27-29）：
```rust
pub fn num_cut_edges(&self) -> usize {
    self.cut_edges.len()
}
```

**分割平衡度**（行 32-39）：
```rust
pub fn balance_ratio(&self) -> f64 {
    let a = self.partition_a.len() as f64;
    let b = self.partition_b.len() as f64;
    if a == 0.0 || b == 0.0 {
        return 0.0;
    }
    a.min(b) / a.max(b)
}
```
返回 [0, 1] 范围内的值，1.0 表示完美平衡，0.0 表示完全不平衡。

**MultiPartition 统计**（行 54-62）：
```rust
pub fn num_partitions(&self) -> usize {
    self.partitions.len()
}

pub fn num_nodes(&self) -> usize {
    self.partitions.iter().map(|p| p.len()).sum()
}
```

## 关键代码路径与文件引用

| 功能 | 代码位置 | 说明 |
|------|----------|------|
| MincutResult | 行 6-40 | 最小割结果及方法 |
| MultiPartition | 行 43-63 | 多路分割及方法 |
| CognitiveState | 行 66-79 | 认知状态枚举 |
| SleepStage | 行 82-89 | 睡眠分期枚举 |
| TopologyMetrics | 行 92-110 | 拓扑度量结构体 |

**测试覆盖**（位于 `lib.rs` 行 415-454）：
- `mincut_result_properties`: 验证节点计数、割边数、平衡度计算
- `multi_partition_properties`: 验证分区数和节点数统计
- `cognitive_state_serialize_roundtrip`: 验证所有认知状态变体的序列化

## 依赖与外部交互

### 内部依赖
- 无（本模块为纯数据定义）

### 外部依赖
- `serde`（行 3）: 序列化支持

### 被依赖情况
- `embedding.rs`: `EmbeddingMetadata` 使用 `CognitiveState`
- `traits.rs`: `TopologyAnalyzer` trait 返回 `MincutResult` 和 `TopologyMetrics`
- `traits.rs`: `StateDecoder` trait 返回 `CognitiveState`
- `lib.rs`: 重新导出所有公共类型

## 风险、边界与改进建议

### 潜在风险
1. **分割完备性假设**: `MincutResult::num_nodes()` 假设所有节点被分配，可能有遗漏
2. **平衡度除零**: 已处理空分割情况，但返回 0.0 可能误导（实际应为未定义）
3. **模块度范围**: 未验证 `modularity` 是否在 [-0.5, 1] 的理论范围内
4. **认知状态主观性**: 状态分类基于拓扑特征推断，存在误判风险

### 边界情况
1. **空分割**: `partition_a` 或 `partition_b` 为空时，`balance_ratio()` 返回 0.0
2. **单节点分割**: 一个分区只有一个节点时，平衡度为 `1.0 / (N-1)`
3. **重复节点**: `partition_a` 和 `partition_b` 可能有重叠节点（无验证）
4. **负割值**: `cut_value` 可能为负（如果边权重为负）
5. **空多分割**: `MultiPartition::partitions` 为空时，`num_nodes()` 返回 0

### 改进建议

1. **分割验证**: 
   ```rust
   impl MincutResult {
       pub fn validate(&self, total_nodes: usize) -> Result<()> {
           let covered: HashSet<usize> = self.partition_a.iter()
               .chain(&self.partition_b).copied().collect();
           if covered.len() != total_nodes { ... }
           if !self.partition_a.iter().any(|n| self.partition_b.contains(n)) { ... }
           Ok(())
       }
   }
   ```

2. **模块度验证**: 
   ```rust
   impl MultiPartition {
       pub fn validate(&self) -> Result<()> {
           if self.modularity < -0.5 || self.modularity > 1.0 { ... }
           Ok(())
       }
   }
   ```

3. **认知状态置信度**: 
   ```rust
   pub struct CognitiveStatePrediction {
       pub state: CognitiveState,
       pub confidence: f64,  // [0, 1]
       pub alternatives: Vec<(CognitiveState, f64)>,
   }
   ```

4. **时序一致性**: 添加 `MincutSequence` 和 `TopologyMetricsSequence` 支持动态分析

5. **图同构检查**: 添加方法验证分割结果是否与原始图一致

6. **可视化支持**: 添加 `to_dot()` 方法生成 Graphviz 格式的分割可视化

7. **统计摘要**: 为 `TopologyMetrics` 添加 `compare(&self, other: &Self)` 方法计算差异

8. **睡眠分期转换**: 添加 `SleepStage::duration_to_next_stage()` 预测停留时间
