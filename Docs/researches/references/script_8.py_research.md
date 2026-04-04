# WiFi DensePose 结果汇总与 CSV 生成研究文档

## 场景与职责

`script_8.py` 是 WiFi DensePose 项目的结果汇总和报告生成脚本，负责将实验数据整理为结构化的 CSV 格式并生成项目总结。该文件服务于以下场景：

1. **实验结果归档**：将性能指标整理为标准化 CSV 文件
2. **论文数据准备**：为学术论文提供表格数据
3. **项目总结报告**：生成全面的项目实现总结
4. **消融研究记录**：记录各组件对性能的贡献

该文件是项目文档化的重要组成部分，提供了从原始数据到结构化报告的自动化流程。

## 功能点目的

### 1. 系统规格定义 (`system_specs`)
- **目的**：集中定义硬件、网络架构、训练配置参数
- **分类**：
  - Hardware：WiFi 设备规格（3x3 天线、30 子载波、100Hz 采样）
  - Network_Architecture：输入/输出维度、检测参数
  - Training_Config：优化器设置、损失权重

### 2. 性能数据汇总 (`performance_data`)
- **目的**：记录三种实验场景的性能指标
- **场景**：
  - WiFi Same Layout：同场景 WiFi 测试
  - Image Same Layout：同场景图像测试（对比基线）
  - WiFi Different Layout：跨场景 WiFi 测试

### 3. 消融研究数据 (`ablation_data`)
- **目的**：记录各组件对最终性能的贡献
- **组件**：
  - Amplitude Only：仅使用幅度信息
  - Plus Phase：添加相位信息
  - Plus Keypoints：添加关键点监督
  - Plus Transfer：添加迁移学习（最终模型）

### 4. CSV 报告生成
- **目的**：生成标准化的结果文件
- **输出**：`wifi_densepose_results.csv`
- **内容分类**：Hardware、Architecture、Training、Performance、Ablation、Advantages

## 具体技术实现

### 系统规格数据结构

```python
system_specs = {
    'Hardware': {
        'WiFi_Transmitters': 3,
        'WiFi_Receivers': 3,
        'Antenna_Type': '3dB omnidirectional',
        'Frequency': '2.4GHz ± 20MHz',
        'Subcarriers': 30,
        'Sampling_Rate_Hz': 100,
        'Hardware_Cost_USD': 30,
        'Router_Model': 'TP-Link AC1750'
    },
    
    'Network_Architecture': {
        'Input_Shape_Amplitude': '150x3x3',
        'Input_Shape_Phase': '150x3x3',
        'Output_Feature_Shape': '3x720x1280',
        'Body_Parts_Detected': 24,
        'Keypoints_Tracked': 17,
        'Keypoint_Heatmap_Size': '56x56',
        'UV_Map_Size': '112x112'
    },
    
    'Training_Config': {
        'Learning_Rate': 0.001,
        'Batch_Size': 16,
        'Total_Iterations': 145000,
        'Lambda_DensePose': 0.6,
        'Lambda_Keypoint': 0.3,
        'Lambda_Transfer': 0.1
    }
}
```

### 性能指标数据

```python
performance_data = [
    # WiFi-based DensePose (Same Layout)
    ['WiFi_Same_Layout', 'AP', 43.5],
    ['WiFi_Same_Layout', 'AP@50', 87.2],
    ['WiFi_Same_Layout', 'AP@75', 44.6],
    ['WiFi_Same_Layout', 'AP-m', 38.1],
    ['WiFi_Same_Layout', 'AP-l', 46.4],
    ['WiFi_Same_Layout', 'dpAP_GPS', 45.3],
    ['WiFi_Same_Layout', 'dpAP_GPS@50', 79.3],
    ['WiFi_Same_Layout', 'dpAP_GPS@75', 47.7],
    ['WiFi_Same_Layout', 'dpAP_GPSm', 43.2],
    ['WiFi_Same_Layout', 'dpAP_GPSm@50', 77.4],
    ['WiFi_Same_Layout', 'dpAP_GPSm@75', 45.5],
    
    # Image-based DensePose (Same Layout) - 对比基线
    ['Image_Same_Layout', 'AP', 84.7],
    ['Image_Same_Layout', 'AP@50', 94.4],
    # ... 更多指标
    
    # WiFi-based DensePose (Different Layout)
    ['WiFi_Different_Layout', 'AP', 27.3],
    ['WiFi_Different_Layout', 'AP@50', 51.8],
    # ... 更多指标
]
```

### 消融研究数据

```python
ablation_data = [
    ['Amplitude_Only', 'AP', 39.5, 'AP@50', 85.4, 'dpAP_GPS', 40.6, 'dpAP_GPS@50', 76.6],
    ['Plus_Phase', 'AP', 40.3, 'AP@50', 85.9, 'dpAP_GPS', 41.2, 'dpAP_GPS@50', 77.4],
    ['Plus_Keypoints', 'AP', 42.9, 'AP@50', 86.8, 'dpAP_GPS', 44.6, 'dpAP_GPS@50', 78.8],
    ['Plus_Transfer', 'AP', 43.5, 'AP@50', 87.2, 'dpAP_GPS', 45.3, 'dpAP_GPS@50', 79.3],
]
```

### CSV 生成流程

```python
import csv

with open('wifi_densepose_results.csv', 'w', newline='') as csvfile:
    writer = csv.writer(csvfile)
    
    # 表头
    writer.writerow(['Category', 'Metric', 'Value', 'Unit', 'Description'])
    
    # Hardware 规格
    writer.writerow(['Hardware', 'WiFi_Transmitters', 3, 'count', 'Number of WiFi transmitter antennas'])
    writer.writerow(['Hardware', 'WiFi_Receivers', 3, 'count', 'Number of WiFi receiver antennas'])
    # ... 更多硬件参数
    
    # 架构参数
    writer.writerow(['Architecture', 'Input_Amplitude_Shape', '150x3x3', 'tensor', 'CSI amplitude input dimensions'])
    # ... 更多架构参数
    
    # 训练配置
    writer.writerow(['Training', 'Learning_Rate', 0.001, 'rate', 'Initial learning rate'])
    # ... 更多训练参数
    
    # 性能指标
    for method, metric, value in performance_data:
        writer.writerow(['Performance', f'{method}_{metric}', value, 'AP', f'{metric} for {method}'])
    
    # 消融研究
    writer.writerow(['Ablation', 'Amplitude_Only_AP', 39.5, 'AP', 'Performance with amplitude only'])
    # ... 更多消融结果
    
    # 优势特性
    writer.writerow(['Advantages', 'Through_Walls', 'Yes', 'boolean', 'Can detect through walls and obstacles'])
    # ... 更多优势
```

### 性能对比分析

| 场景 | AP | AP@50 | AP@75 | 相对图像基线 |
|------|-----|-------|-------|-------------|
| WiFi Same | 43.5 | 87.2 | 44.6 | -41.2 AP |
| Image Same | 84.7 | 94.4 | 77.1 | 基线 |
| WiFi Diff | 27.3 | 51.8 | 24.2 | -57.4 AP |

### 消融研究分析

| 配置 | AP | 提升 | 相对提升 |
|------|-----|------|----------|
| Amplitude Only | 39.5 | - | - |
| + Phase | 40.3 | +0.8 | +2.0% |
| + Keypoints | 42.9 | +2.6 | +6.5% |
| + Transfer | 43.5 | +0.6 | +1.4% |

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/references/script_8.py` - 结果汇总脚本

### 相关文件
- `/home/sansha/Github/RuView/references/chart_script.py` - 使用相同数据生成图表
- `/home/sansha/Github/RuView/references/script_7.py` - 迁移学习系统（性能来源）
- `/home/sansha/Github/RuView/references/script_5.py` - 完整系统（配置来源）

### 输出文件
- `wifi_densepose_results.csv` - 生成的 CSV 报告

## 依赖与外部交互

### Python 依赖
| 包名 | 用途 |
|------|------|
| `csv` | CSV 文件写入 |
| `numpy` | 数值数据（在数据定义中） |

### 外部依赖
```python
import csv
import numpy as np
```

### 数据一致性
该文件中的数据与其他文件保持一致：
- 性能数据与 `chart_script.py` 相同
- 配置参数与 `script_5.py` 的 `WiFiDensePoseConfig` 匹配
- 消融结果与 `script_7.py` 的训练配置一致

## 风险、边界与改进建议

### 当前限制与风险

1. **硬编码数据**
   - 所有数据直接写在代码中
   - **风险**：数据更新需要修改源代码
   - **边界**：无法动态加载实验结果

2. **单文件输出**
   - 仅生成 CSV 格式
   - **风险**：不适合直接用于论文图表
   - **边界**：需要额外转换

3. **无数据验证**
   - 缺少数据完整性检查
   - **风险**：可能写入不一致的数据
   - **边界**：无自动校验机制

4. **静态报告**
   - 仅生成固定格式的总结
   - **风险**：无法交互式探索数据
   - **边界**：缺乏可视化

### 改进建议

#### 短期优化
1. **数据配置文件化**
   ```python
   import json
   
   # 从 JSON 加载数据
   with open('experiment_results.json') as f:
       data = json.load(f)
   ```

2. **多格式输出**
   ```python
   import pandas as pd
   
   def export_results(df, formats=['csv', 'xlsx', 'md']):
       for fmt in formats:
           if fmt == 'csv':
               df.to_csv('results.csv', index=False)
           elif fmt == 'xlsx':
               df.to_excel('results.xlsx', index=False)
           elif fmt == 'md':
               df.to_markdown('results.md', index=False)
   ```

3. **数据验证**
   ```python
   def validate_data(performance_data):
       """验证数据完整性"""
       required_metrics = ['AP', 'AP@50', 'AP@75']
       for method, metric, value in performance_data:
           assert metric in required_metrics or metric.startswith('dpAP')
           assert 0 <= value <= 100, f"Invalid value: {value}"
   ```

#### 中期改进
1. **LaTeX 表格生成**
   ```python
   def generate_latex_table(performance_data):
       """生成论文用的 LaTeX 表格"""
       latex = "\\begin{tabular}{l|ccc}\n"
       latex += "Method & AP & AP@50 & AP@75 \\\\\n"
       # ... 生成表格内容
       latex += "\\end{tabular}"
       return latex
   ```

2. **交互式报告**
   ```python
   import plotly.express as px
   
   def create_interactive_dashboard():
       """创建交互式结果仪表板"""
       fig = px.bar(performance_df, x='Metric', y='Value', color='Method')
       fig.write_html('results_dashboard.html')
   ```

3. **自动对比分析**
   ```python
   def compare_methods(baseline, method):
       """自动计算性能对比"""
       improvements = {}
       for metric in ['AP', 'AP@50', 'AP@75']:
           base_val = baseline[metric]
           method_val = method[metric]
           improvements[metric] = {
               'absolute': method_val - base_val,
               'relative': (method_val - base_val) / base_val * 100
           }
       return improvements
   ```

#### 长期规划
1. **实验跟踪集成**
   ```python
   import mlflow
   
   def log_experiment_results(params, metrics):
       """集成 MLflow 实验跟踪"""
       with mlflow.start_run():
           mlflow.log_params(params)
           mlflow.log_metrics(metrics)
   ```

2. **数据库持久化**
   ```python
   import sqlite3
   
   def save_to_database(results):
       """保存到 SQLite 数据库"""
       conn = sqlite3.connect('experiments.db')
       results.to_sql('performance', conn, if_exists='append')
   ```

3. **版本控制集成**
   ```python
   import git
   
   def tag_results_with_git_commit():
       """将结果与 Git commit 关联"""
       repo = git.Repo('.')
       commit_hash = repo.head.commit.hexsha
       return commit_hash
   ```

---

**文档版本**: 1.0  
**研究日期**: 2026-04-05  
**文件大小**: 8,905 bytes  
**代码行数**: 197 lines
