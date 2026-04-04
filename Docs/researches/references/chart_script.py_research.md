# WiFi DensePose 性能图表生成脚本研究文档

## 场景与职责

`chart_script.py` 是 WiFi DensePose 项目的可视化辅助脚本，专门用于生成性能对比图表。该脚本服务于以下场景：

1. **学术论文图表生成**：为研究论文生成高质量的 DensePose 性能对比柱状图
2. **实验结果可视化**：直观展示 WiFi-based 与 Image-based DensePose 的性能差异
3. **消融研究展示**：对比不同布局（Same/Different）下的模型表现
4. **报告自动化**：支持一键生成标准化性能图表

该文件是研究成果展示的关键工具，将数值型实验结果转换为直观的可视化图表，便于学术交流和结果解读。

## 功能点目的

### 1. 性能数据结构化 (`data` 字典)
- **目的**：定义三组实验结果数据
- **数据结构**：
  - `wifi_same`: WiFi 同布局场景性能（AP=43.5, AP@50=87.2 等）
  - `image_same`: 图像同布局场景性能（AP=84.7, AP@50=94.4 等）
  - `wifi_diff`: WiFi 跨布局场景性能（AP=27.3, AP@50=51.8 等）
- **意义**：提供标准化的评估指标对比

### 2. 分组柱状图生成
- **目的**：创建可发布的学术图表
- **功能**：
  - 三组数据并排对比
  - 品牌配色方案（青色 #1FB8CD、橙色 #FFC185、深青灰 #5D878F）
  - 交互式悬停提示（hovertemplate）
  - 专业图表布局（标题、坐标轴、图例）

### 3. 图表导出
- **目的**：生成 PNG 格式静态图像
- **输出**：`densepose_performance_chart.png`
- **用途**：可直接用于论文、演示文稿、技术报告

## 具体技术实现

### 关键数据结构

```python
# 性能指标数据（来自论文实验结果）
data = {
    "wifi_same": {
        "AP": 43.5,      # Average Precision
        "AP@50": 87.2,   # AP at IoU=0.50
        "AP@75": 44.6,   # AP at IoU=0.75
        "AP-m": 38.1,    # AP for medium objects
        "AP-l": 46.4     # AP for large objects
    },
    "image_same": {
        "AP": 84.7,
        "AP@50": 94.4,
        "AP@75": 77.1,
        "AP-m": 70.3,
        "AP-l": 83.8
    },
    "wifi_diff": {
        "AP": 27.3,
        "AP@50": 51.8,
        "AP@75": 24.2,
        "AP-m": 22.1,
        "AP-l": 28.6
    }
}

# 品牌配色方案
colors = ['#1FB8CD', '#FFC185', '#5D878F']
```

### 关键流程

#### 1. 数据提取流程
```python
# 提取指标名称和数值
metrics = list(data["wifi_same"].keys())  # ['AP', 'AP@50', 'AP@75', 'AP-m', 'AP-l']
wifi_same_values = list(data["wifi_same"].values())      # [43.5, 87.2, 44.6, 38.1, 46.4]
image_same_values = list(data["image_same"].values())    # [84.7, 94.4, 77.1, 70.3, 83.8]
wifi_diff_values = list(data["wifi_diff"].values())      # [27.3, 51.8, 24.2, 22.1, 28.6]
```

#### 2. 图表构建流程
```python
# 创建 Figure 对象
fig = go.Figure()

# 添加三组柱状图轨迹
for name, values, color in [
    ('WiFi Same', wifi_same_values, colors[0]),
    ('Image Same', image_same_values, colors[1]),
    ('WiFi Diff', wifi_diff_values, colors[2])
]:
    fig.add_trace(go.Bar(
        name=name,
        x=metrics,
        y=values,
        marker_color=color,
        hovertemplate='<b>{name}</b><br>Metric: %{{x}}<br>Score: %{{y}}<extra></extra>'
    ))

# 配置布局
fig.update_layout(
    title='DensePose Performance Comparison',
    xaxis_title='AP Metrics',
    yaxis_title='Score',
    barmode='group',  # 分组模式
    legend=dict(orientation='h', yanchor='bottom', y=1.05, xanchor='center', x=0.5),
    plot_bgcolor='rgba(0,0,0,0)',  # 透明背景
    paper_bgcolor='white'
)
```

### 图表配置参数

| 参数 | 值 | 说明 |
|------|-----|------|
| `barmode` | `'group'` | 分组柱状图模式 |
| `legend.orientation` | `'h'` | 水平图例 |
| `legend.y` | `1.05` | 图例位于图表上方 |
| `plot_bgcolor` | `'rgba(0,0,0,0)'` | 透明绘图区背景 |
| `yaxes.showgrid` | `True` | 显示 Y 轴网格线 |
| `xaxes.showgrid` | `False` | 隐藏 X 轴网格线 |

### 性能指标说明

| 指标 | 全称 | 说明 |
|------|------|------|
| AP | Average Precision | 平均精度，综合评估检测性能 |
| AP@50 | AP at IoU=0.50 | IoU 阈值为 0.50 时的 AP |
| AP@75 | AP at IoU=0.75 | IoU 阈值为 0.75 时的 AP（更严格） |
| AP-m | AP for medium objects | 中等尺寸目标的 AP |
| AP-l | AP for large objects | 大尺寸目标的 AP |

### 实验场景说明

| 场景 | 描述 | AP 表现 |
|------|------|---------|
| WiFi Same | WiFi 训练/测试同一场景布局 | 43.5% |
| Image Same | 图像训练/测试同一场景布局 | 84.7% |
| WiFi Diff | WiFi 跨场景布局测试 | 27.3% |

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/references/chart_script.py` - 图表生成脚本

### 输出文件
- `densepose_performance_chart.png` - 生成的图表文件（运行后生成）

### 数据来源
- 数据来源于论文 "DensePose From WiFi" 实验结果
- 与 `/home/sansha/Github/RuView/references/script_8.py` 中的性能数据一致

### 相关文件
- `/home/sansha/Github/RuView/references/script_8.py` - 包含相同性能数据的 CSV 生成脚本
- `/home/sansha/Github/RuView/references/script_7.py` - 迁移学习系统，包含评估指标定义

## 依赖与外部交互

### Python 依赖
| 包名 | 版本要求 | 用途 |
|------|----------|------|
| `plotly` | >=5.0.0 | 交互式图表生成 |
| `kaleido` | * | PNG 导出（plotly 依赖） |

### 外部依赖
```python
import plotly.graph_objects as go  # 图表对象
```

### 数据流
```
实验数据 (硬编码) 
    ↓
plotly.graph_objects.Figure
    ↓
HTML/JS 渲染 (plotly.js)
    ↓
kaleido 截图引擎
    ↓
densepose_performance_chart.png
```

## 风险、边界与改进建议

### 当前限制与风险

1. **硬编码数据**
   - 所有性能数据直接写在代码中
   - **风险**：数据更新需要修改源代码
   - **边界**：无法动态加载实验结果

2. **单一图表类型**
   - 仅支持分组柱状图
   - **风险**：无法满足多样化的可视化需求
   - **边界**：缺乏趋势图、散点图等其他类型

3. **静态输出**
   - 仅生成 PNG 静态图像
   - **风险**：失去 plotly 的交互功能
   - **边界**：无法缩放、筛选数据

4. **无错误处理**
   - 缺少文件写入异常处理
   - **风险**：权限问题或磁盘满时崩溃

### 改进建议

#### 短期优化
1. **配置文件化**
   ```python
   import json
   
   # 从 JSON 文件加载数据
   with open('performance_data.json') as f:
       data = json.load(f)
   ```

2. **命令行参数支持**
   ```python
   import argparse
   
   parser = argparse.ArgumentParser()
   parser.add_argument('--output', default='densepose_performance_chart.png')
   parser.add_argument('--format', choices=['png', 'svg', 'pdf'], default='png')
   args = parser.parse_args()
   ```

3. **异常处理**
   ```python
   try:
       fig.write_image('densepose_performance_chart.png')
   except Exception as e:
       print(f"Error saving chart: {e}")
       sys.exit(1)
   ```

#### 中期改进
1. **多图表类型支持**
   ```python
   def create_chart(chart_type='bar'):
       if chart_type == 'bar':
           return create_bar_chart()
       elif chart_type == 'line':
           return create_line_chart()
       elif chart_type == 'radar':
           return create_radar_chart()
   ```

2. **交互式 HTML 输出**
   ```python
   # 同时生成交互式 HTML
   fig.write_html('densepose_performance_chart.html')
   ```

3. **批量图表生成**
   ```python
   def generate_all_charts(data_dict):
       for name, data in data_dict.items():
           create_chart(data, output=f'{name}_chart.png')
   ```

#### 长期规划
1. **数据管道集成**
   - 从实验日志自动提取数据
   - 与 TensorBoard/WandB 集成
   - 实时图表更新

2. **可视化仪表板**
   ```python
   import dash
   
   app = dash.Dash(__name__)
   # 创建交互式仪表板
   ```

3. **统计显著性标注**
   - 添加误差条
   - 标注统计显著性标记 (*, **, ***)
   - 置信区间显示

### 扩展示例

```python
# 建议添加的对比分析功能
def analyze_performance_gap(wifi_data, image_data):
    """分析 WiFi 与图像方法的性能差距"""
    gaps = {}
    for metric in wifi_data.keys():
        gap = image_data[metric] - wifi_data[metric]
        gaps[metric] = {
            'absolute_gap': gap,
            'relative_gap': gap / image_data[metric] * 100
        }
    return gaps

# 性能差距分析结果示例
# AP: 绝对差距 41.2, 相对差距 48.6%
# AP@50: 绝对差距 7.2, 相对差距 7.6%
```

---

**文档版本**: 1.0  
**研究日期**: 2026-04-05  
**文件大小**: 1,876 bytes  
**代码行数**: 63 lines
