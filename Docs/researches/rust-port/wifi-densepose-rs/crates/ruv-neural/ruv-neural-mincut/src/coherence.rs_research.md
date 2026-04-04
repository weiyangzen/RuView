# coherence.rs 深入研究

## 场景与职责

`coherence.rs` 是 `ruv-neural-mincut` crate 的神经相干性检测模块，专门用于检测脑网络在时间序列上的相干性变化事件。该模块基于动态最小割追踪技术，将图拓扑变化转化为可解释的神经网络事件。

### 核心职责

1. **相干性事件检测**：识别脑网络的形成（Formation）、解散（Dissolution）、合并（Merger）和分裂（Split）四种基本事件类型
2. **时间序列分析**：处理最小割值的时间序列，检测显著变化点
3. **事件分类与标注**：根据变化模式自动分类事件类型，并计算峰值相干性强度
4. **基线管理**：支持从静息态数据设置基线，用于相对变化计算

### 应用场景

- **认知状态转换检测**：识别大脑从静息态到任务态的转换
- **网络动态监测**：实时追踪功能连接网络的形成与解散
- **神经疾病诊断**：检测异常的网络同步模式
- **脑机接口**：作为神经反馈的信号源

## 功能点目的

### 1. CoherenceEventType 枚举

**四种事件类型定义**：

| 事件类型 | 描述 | 最小割变化模式 |
|----------|------|----------------|
| `NetworkFormation` | 新的相干模块形成（整合事件） | 最小割显著下降 |
| `NetworkDissolution` | 相干模块解体（分离事件） | 最小割显著上升 |
| `NetworkMerger` | 两个模块合并为一个 | 先降后升的"V"型 |
| `NetworkSplit` | 一个模块分裂为两个 | 先升后降的"倒V"型 |

**设计原理**：
- 最小割值反映网络分离难度
- 最小割下降 → 网络间连接增强 → 整合/形成
- 最小割上升 → 网络间连接减弱 → 分离/解散

### 2. CoherenceEvent 结构体

**事件记录结构**：
```rust
pub struct CoherenceEvent {
    pub start_time: f64,           // 事件开始时间戳
    pub end_time: f64,             // 事件结束时间戳
    pub event_type: CoherenceEventType,  // 事件类型
    pub involved_regions: Vec<usize>,    // 涉及的脑区索引（当前未填充）
    pub peak_coherence: f64,       // 峰值相干性强度（相对于基线的变化比例）
}
```

### 3. CoherenceDetector 结构体

**检测器配置与状态**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `tracker` | `DynamicMincutTracker` | 内部最小割追踪器 |
| `threshold_integration` | `f64` | 整合检测阈值（如 0.3 表示 30% 下降触发） |
| `threshold_segregation` | `f64` | 分离检测阈值（如 0.3 表示 30% 上升触发） |

**阈值解释**：
- `threshold_integration`: 当最小割下降超过 `baseline * threshold` 时触发 NetworkFormation
- `threshold_segregation`: 当最小割上升超过 `baseline * threshold` 时触发 NetworkDissolution

### 4. detect_from_timeseries 方法

**核心检测算法流程**：

```
输入: mincut_series = [(t0, v0), (t1, v1), ..., (tn, vn)]
输出: Vec<CoherenceEvent>

1. 计算基线（如未设置）：baseline = mean(v_i)
2. 计算变化阈值：change_threshold = min(threshold_integration, threshold_segregation) * baseline
3. 遍历时间序列，检测相邻点变化：
   - 若 |v_curr - v_prev| > change_threshold:
     a. 计算变化幅度：magnitude = |delta| / baseline
     b. 若 delta < 0 且 magnitude >= threshold_integration:
        → 生成 NetworkFormation 事件
     c. 若 delta > 0 且 magnitude >= threshold_segregation:
        → 生成 NetworkDissolution 事件
     d. 检查下一个点（2秒内）是否反向变化：
        - 若是，生成 Merger 或 Split 事件
4. 返回所有检测到的事件
```

### 5. detect_coherence_events 方法

**图序列处理流程**：
1. 遍历 `BrainGraphSequence` 中的每个图
2. 调用 `tracker.update(graph)` 更新最小割历史
3. 获取时间序列并调用 `detect_from_timeseries`
4. 返回检测到的事件列表

### 6. find_recovery_time_in_series 辅助函数

**目的**：确定事件恢复时间（最小割回到原始值附近的时间点）

**算法**：
- 恢复阈值 = 0.1 * baseline
- 从事件起点向后搜索，找到第一个满足 `|v - original| < recovery_threshold` 的时间点
- 如未找到，返回序列最后一个时间点

## 具体技术实现

### 事件检测的数学原理

**基线归一化变化检测**：
```
令 baseline = μ(v) 或用户指定值
变化检测阈值 = threshold * baseline

对于相邻时间点 (t_prev, v_prev) 和 (t_curr, v_curr):
    delta = v_curr - v_prev
    magnitude = |delta| / baseline
    
    若 delta < 0 且 magnitude >= threshold_integration:
        事件类型 = NetworkFormation
        强度 = magnitude
        
    若 delta > 0 且 magnitude >= threshold_segregation:
        事件类型 = NetworkDissolution
        强度 = magnitude
```

**合并/分裂模式识别**：
```
对于检测到的变化点 i，检查 i+1:
    若 t_{i+1} - t_i < 2.0 秒 且 |v_{i+1} - v_i| > threshold:
        若 delta_i < 0 且 delta_{i+1} > 0:
            → NetworkSplit（先整合后分离）
        若 delta_i > 0 且 delta_{i+1} < 0:
            → NetworkMerger（先分离后整合）
```

### 序列化支持

使用 `serde` 实现事件类型的序列化/反序列化：
- 支持 JSON 格式的事件持久化
- 便于事件日志存储和后续分析

## 关键代码路径与文件引用

### 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `DynamicMincutTracker` | `crate::dynamic` | 最小割历史追踪 |

### 外部依赖（ruv-neural-core）
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `BrainGraphSequence` | `ruv_neural_core::graph` | 时序图序列输入 |
| `Result` | `ruv_neural_core` | 错误处理类型 |

### 调用关系图
```
CoherenceDetector::new
    └── DynamicMincutTracker::new

CoherenceDetector::detect_coherence_events
    ├── DynamicMincutTracker::update (循环)
    │       └── stoer_wagner_mincut
    ├── DynamicMincutTracker::mincut_timeseries
    └── detect_from_timeseries
            └── find_recovery_time_in_series
```

## 依赖与外部交互

### Crate 依赖
- **ruv-neural-core**: 提供图序列类型和错误处理
- **serde**: 事件类型的序列化支持

### 与 dynamic.rs 的交互
- 内部持有 `DynamicMincutTracker` 实例
- 依赖其追踪功能和基线管理

### 测试覆盖

| 测试用例 | 目的 |
|----------|------|
| `test_coherence_event_types_serialization` | 验证事件类型可序列化 |
| `test_coherence_event_serialization` | 验证完整事件结构可序列化 |
| `test_detect_no_events_for_constant_series` | 验证恒定序列无事件 |
| `test_detect_formation_event` | 验证整合事件检测 |
| `test_detect_dissolution_event` | 验证分离事件检测 |
| `test_detector_empty_series` | 边界：空序列处理 |
| `test_detector_single_point` | 边界：单点序列处理 |

## 风险、边界与改进建议

### 当前风险

1. **involved_regions 未填充**
   - 当前所有事件的 `involved_regions` 字段为空
   - 影响：无法精确定位事件涉及的脑区
   - 建议：从 tracker 获取分区信息，映射到具体脑区

2. **固定 2 秒时间窗口**
   - Merger/Split 检测使用硬编码的 2 秒窗口
   - 影响：可能错过快速连续事件或慢速转换
   - 建议：参数化时间窗口，支持自适应调整

3. **基线计算简单平均**
   - 使用算术平均计算基线
   - 影响：对异常值敏感
   - 建议：支持中位数、截断平均等鲁棒统计量

4. **无方向性信息**
   - 事件只记录时间范围，无方向性信息
   - 影响：无法区分网络间的因果影响方向
   - 建议：结合 Granger 因果分析添加方向性

### 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| baseline <= 0 | 返回空事件列表 | 可能掩盖数据问题 |
| 单点序列 | 返回空列表 | 符合预期 |
| 两点序列 | 仅检测一次变化 | 可能误判为完整事件 |
| 频繁波动 | 可能产生大量事件 | 需要防抖机制 |

### 改进建议

1. **增强事件定位精度**
   ```rust
   // 建议添加
   pub fn involved_regions(&self) -> Vec<usize> {
       // 从 tracker 的历史分区中提取变化最大的区域
       self.tracker.get_partition_changes()
   }
   ```

2. **自适应阈值**
   ```rust
   // 基于历史变化率动态调整阈值
   pub fn adapt_thresholds(&mut self, history_window: usize) {
       let volatility = self.tracker.compute_volatility(history_window);
       self.threshold_integration *= (1.0 + volatility);
       self.threshold_segregation *= (1.0 + volatility);
   }
   ```

3. **事件合并与去噪**
   ```rust
   // 合并时间接近的同类事件
   pub fn merge_nearby_events(events: &[CoherenceEvent], min_gap_s: f64) -> Vec<CoherenceEvent>
   ```

4. **因果方向推断**
   - 结合 `ConnectivityMetric::GrangerCausality` 分析
   - 为事件添加 `source_regions` 和 `target_regions` 字段

5. **实时流处理优化**
   - 当前实现需要完整序列，不支持在线检测
   - 建议添加 `process_single_update` 方法支持流式处理

6. **事件置信度评分**
   ```rust
   pub struct CoherenceEvent {
       // ... 现有字段
       pub confidence: f64,  // 基于变化幅度和持续时间的置信度
       pub signal_to_noise: f64,  // 信噪比估计
   }
   ```
