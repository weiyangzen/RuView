# ascii.rs 研究报告

## 场景与职责

`ascii.rs` 是 `ruv-neural-viz` crate 的终端可视化模块，提供纯文本环境下的脑网络拓扑渲染能力。主要应用场景包括：

1. **终端调试与开发**：无需图形界面即可快速查看脑图结构
2. **日志记录**：在文本日志中嵌入网络拓扑快照
3. **远程服务器分析**：在 SSH/无 GUI 环境中可视化结果
4. **快速原型验证**：CLI 工具中即时反馈分析结果
5. **报告生成**：纯文本格式的分析报告

## 功能点目的

### 1. 脑图 ASCII 渲染 (`render_ascii_graph`)

将 `BrainGraph` 渲染为字符画：
- 节点用 `O` 标记，附带数字标签
- 边用 `.` 字符绘制连接线
- 使用网格布局自动计算节点位置

### 2. 最小割结果渲染 (`render_ascii_mincut`)

以文本形式展示图割结果：
- 显示两个分区（Partition A/B）的节点列表
- 列出割边及其权重
- 显示分割平衡比例

### 3. Sparkline 迷你图 (`render_sparkline`)

使用 Unicode 方块字符绘制趋势图：
- 支持 8 级高度（`\u{2581}` 到 `\u{2588}`）
- 自动重采样以适应目标宽度
- 自动归一化数值范围

### 4. 状态仪表板 (`render_dashboard`)

综合展示脑状态信息：
- 认知状态标签（Rest/Focused/Motor Planning 等）
- 关键拓扑指标（Mincut、Modularity、Efficiency）
- 水平条形图可视化

## 具体技术实现

### 1. 网格布局算法

```rust
fn render_ascii_graph(graph: &BrainGraph, width: usize, height: usize) -> String {
    // 计算网格列数
    let cols = (n as f64).sqrt().ceil() as usize;
    
    // 计算行列间距
    let row_spacing = height.saturating_sub(1).max(1) / cols.max(1);
    let col_spacing = width.saturating_sub(1).max(1) / cols.max(1);
    
    // 节点位置计算
    for i in 0..n {
        let r = i / cols;
        let c = i % cols;
        let y = (r * row_spacing).min(height.saturating_sub(1));
        let x = (c * col_spacing).min(width.saturating_sub(1));
    }
}
```

### 2. Bresenham-like 线段绘制

```rust
fn draw_line(canvas: &mut [Vec<char>], x1: usize, y1: usize, x2: usize, y2: usize, ...) {
    let dx = (x2 as isize - x1 as isize).abs();
    let dy = (y2 as isize - y1 as isize).abs();
    let steps = dx.max(dy);
    
    for step in 1..steps {
        let t = step as f64 / steps as f64;
        let x = (x1 as f64 + t * (x2 as f64 - x1 as f64)).round() as usize;
        let y = (y1 as f64 + t * (y2 as f64 - y1 as f64)).round() as usize;
        if canvas[y][x] == ' ' {
            canvas[y][x] = '.';  // 边字符
        }
    }
}
```

### 3. Sparkline 渲染

```rust
pub fn render_sparkline(values: &[f64], width: usize) -> String {
    let blocks = ['\u{2581}', '\u{2582}', '\u{2583}', '\u{2584}',
                  '\u{2585}', '\u{2586}', '\u{2587}', '\u{2588}'];
    
    // 数值归一化
    let min = values.iter().cloned().fold(f64::INFINITY, f64::min);
    let max = values.iter().cloned().fold(f64::NEG_INFINITY, f64::max);
    let range = max - min;
    
    // 重采样到目标宽度
    let resampled: Vec<f64> = if values.len() <= width {
        values.to_vec()
    } else {
        (0..width)
            .map(|i| values[(i as f64 / width as f64 * values.len() as f64) as usize])
            .collect()
    };
    
    // 映射到方块字符
    resampled.iter().map(|&v| {
        let normalized = ((v - min) / range).clamp(0.0, 1.0);
        let idx = (normalized * 7.0).round() as usize;
        blocks[idx.min(7)]
    }).collect()
}
```

### 4. 仪表板布局

```rust
pub fn render_dashboard(metrics: &TopologyMetrics, state: &CognitiveState) -> String {
    // 状态标签映射
    let state_label = match state {
        CognitiveState::Rest => "Rest",
        CognitiveState::Focused => "Focused",
        // ... 其他状态
    };
    
    // 水平条形图
    fn bar(value: f64, max_val: f64, width: usize) -> String {
        let filled = ((value / max_val).clamp(0.0, 1.0) * width as f64).round() as usize;
        format!("[{}{}]", "#".repeat(filled), " ".repeat(width - filled))
    }
}
```

## 关键代码路径与文件引用

### 外部依赖

| Crate | 类型 | 用途 |
|-------|------|------|
| `ruv-neural-core` | `graph::BrainGraph` | 输入脑图数据 |
| `ruv-neural-core` | `topology::{CognitiveState, MincutResult, TopologyMetrics}` | 状态和指标 |

### 数据结构引用

```rust
// 来自 ruv-neural-core/src/graph.rs
pub struct BrainGraph {
    pub num_nodes: usize,
    pub edges: Vec<BrainEdge>,
    // ...
}

pub struct BrainEdge {
    pub source: usize,
    pub target: usize,
    pub weight: f64,
    // ...
}

// 来自 ruv-neural-core/src/topology.rs
pub struct MincutResult {
    pub cut_value: f64,
    pub partition_a: Vec<usize>,
    pub partition_b: Vec<usize>,
    pub cut_edges: Vec<(usize, usize, f64)>,
    pub timestamp: f64,
}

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

pub enum CognitiveState {
    Rest, Focused, MotorPlanning, SpeechProcessing,
    MemoryEncoding, MemoryRetrieval, Creative,
    Stressed, Fatigued, Sleep(SleepStage), Unknown,
}
```

### 方法调用链

```
render_ascii_graph()
  ├── BrainGraph::num_nodes
  ├── BrainGraph::edges.iter()
  └── draw_line() [内部函数]

render_ascii_mincut()
  ├── MincutResult::cut_value
  ├── MincutResult::partition_a/b
  ├── MincutResult::cut_edges
  └── MincutResult::balance_ratio()

render_dashboard()
  ├── CognitiveState 匹配
  └── TopologyMetrics 字段访问
```

## 依赖与外部交互

### 输入接口

| 函数 | 输入类型 | 说明 |
|------|----------|------|
| `render_ascii_graph` | `&BrainGraph, width, height` | 脑图 + 画布尺寸 |
| `render_ascii_mincut` | `&MincutResult, &BrainGraph` | 割结果 + 原图 |
| `render_sparkline` | `&[f64], width` | 数值序列 + 宽度 |
| `render_dashboard` | `&TopologyMetrics, &CognitiveState` | 指标 + 状态 |

### 输出格式

- **ASCII Graph**: 多行字符串，包含节点标记 `O` 和边线 `.`
- **Mincut**: 格式化文本，包含分区列表和统计信息
- **Sparkline**: Unicode 方块字符序列
- **Dashboard**: 带边框的表格形式文本

### 测试覆盖

| 测试函数 | 验证内容 |
|----------|----------|
| `sparkline_renders_known_values` | 已知值的 sparkline 渲染 |
| `sparkline_empty` | 空输入处理 |
| `sparkline_zero_width` | 零宽度处理 |
| `sparkline_constant_values` | 常数值处理 |
| `dashboard_renders` | 仪表板完整渲染 |
| `mincut_renders` | 割结果渲染 |
| `ascii_graph_renders` | 脑图渲染 |
| `ascii_graph_empty` | 空图处理 |

## 风险、边界与改进建议

### 当前风险

1. **节点标签截断**：长数字标签可能超出画布边界
   ```rust
   // 当前实现：简单截断
   for (di, ch) in label.chars().enumerate() {
       if x + 1 + di < width {
           canvas[y][x + 1 + di] = ch;
       }
   }
   ```

2. **边线覆盖**：边线使用 `.` 字符，可能与节点标签冲突
   - 当前处理：重绘节点时覆盖边线

3. **布局密度**：网格布局在节点数多时可能过于密集
   - 例如：100 个节点在 40x10 画布上会非常拥挤

4. **Unicode 支持**：Sparkline 依赖 Unicode 方块字符，部分终端可能不支持

### 边界条件

1. **空图处理**：`num_nodes == 0` 时返回 `"(empty graph)"`
2. **尺寸限制**：使用 `saturating_sub` 和 `min` 防止溢出
3. **数值范围**：Sparkline 处理常数值时返回中间级别方块

### 改进建议

1. **自适应布局**：根据节点数动态调整画布尺寸建议
   ```rust
   // 建议：计算最小推荐尺寸
   pub fn recommend_size(num_nodes: usize) -> (usize, usize) {
       let cols = (num_nodes as f64).sqrt().ceil() as usize;
       (cols * 4, cols * 2)  // 每个节点 4x2 空间
   }
   ```

2. **颜色支持**：添加 ANSI 颜色代码支持
   ```rust
   // 建议：彩色节点和边
   pub fn render_colored_graph(graph: &BrainGraph, ...) -> String;
   ```

3. **交互式导航**：支持可滚动的超大图查看

4. **更多图表类型**：
   - 热力图（连接矩阵）
   - 直方图（度分布）
   - 时序图（指标变化）

5. **性能优化**：对大型图使用更高效的渲染算法

6. **导出格式**：支持保存为纯文本文件或 Markdown

7. **布局算法选择**：除了网格布局，支持力导向的 ASCII 近似
