# DIR Research: references/

> **研究范围**: `references/` 目录包含 WiFi-DensePose 项目的参考实现与演示代码
> **研究执行器**: executor=kimi; model=k2p5
> **研究时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`references/` 目录是 WiFi-DensePose 项目的**参考实现与演示代码库**，包含基于卡内基梅隆大学论文 "DensePose From WiFi" 的完整概念验证（PoC）实现。该目录与主项目 `wifi_densepose/` 形成互补关系：

- **`wifi_densepose/`**: 生产级实现，包含完整的服务架构、API、硬件接口
- **`references/`**: 研究级参考实现，提供算法原型、可视化演示和教学示例

### 1.2 核心职责

1. **算法原型验证**: 提供 CSI 相位处理、模态转换网络、DensePose-RCNN 的核心算法实现
2. **教学演示**: 通过交互式 Web 界面展示 WiFi 信号到人体姿态的转换过程
3. **性能基准**: 记录论文中的性能指标，为生产实现提供对比基准
4. **数据生成**: 生成模拟 CSI 数据和性能图表用于演示

### 1.3 使用场景

| 场景 | 用途 |
|------|------|
| 算法研究 | 理解 WiFi-DensePose 核心算法原理 |
| 教学演示 | 通过 Web 界面展示系统工作流程 |
| 性能对比 | 对比论文指标与实际实现 |
| 原型验证 | 快速验证新算法思路 |

---

## 2. 功能点目的

### 2.1 功能模块概览

```
references/
├── script.py              # CSI 相位处理器实现 (核心算法)
├── script_1.py            # 依赖安装脚本
├── script_2.py            # 模态转换网络 + CSI 处理器 (NumPy 原型)
├── script_3.py            # 依赖检查与安装
├── script_4.py            # 完整 WiFi-DensePose 系统 (NumPy 模拟)
├── script_5.py            # 完整系统演示 (含 DensePose-RCNN)
├── script_6.py            # DensePose-RCNN 架构实现
├── script_7.py            # 迁移学习系统实现
├── script_8.py            # 结果汇总与 CSV 生成
├── wifi_densepose_pytorch.py  # PyTorch 完整实现
├── chart_script.py        # 性能图表生成
├── app.js                 # Web 演示应用
├── index.html             # Web 界面
├── style.css              # 样式表
└── wifi_densepose_results.csv  # 性能数据
```

### 2.2 各功能点详细说明

#### 2.2.1 CSI 相位处理 (script.py / script_2.py / wifi_densepose_pytorch.py)

**目的**: 处理原始 CSI 相位数据，消除硬件噪声和相位缠绕

**核心功能**:
- **相位解缠绕 (unwrap_phase)**: 处理相位值的不连续性，修正 2π 跳变
- **滤波处理 (apply_filters)**: 应用中值滤波和均匀滤波消除异常值
- **线性拟合 (linear_fitting)**: 去除系统性相位漂移

**输入输出**:
```python
# 输入: 原始相位数据 (samples, frequencies, antennas, antennas)
# 输出: 净化后的相位数据
```

#### 2.2.2 模态转换网络 (ModalityTranslationNetwork)

**目的**: 将 CSI 域特征转换为空间域特征（类似图像表示）

**网络架构**:
```
输入: 150×3×3 幅度 + 相位张量
    ↓
幅度编码器 (MLP: 1350 → 512 → 256 → 128)
相位编码器 (MLP: 1350 → 512 → 256 → 128)
    ↓
特征融合 (拼接 + MLP: 256 → 128 → 576)
    ↓
空间卷积 (1 → 64 → 128 通道)
    ↓
上采样 (转置卷积: 6×6 → 96×96)
    ↓
插值到目标分辨率: 3×720×1280
```

#### 2.2.3 DensePose-RCNN (script_6.py / wifi_densepose_pytorch.py)

**目的**: 从空间特征中提取人体姿态和 DensePose 标注

**组件**:
- **ResNet-FPN 骨干网**: 多尺度特征提取 (P2-P5)
- **RPN (区域提议网络)**: 生成候选人体区域
- **ROI Align**: 提取固定大小的区域特征
- **DensePose Head**: 预测 24 个身体部位 + UV 坐标
- **Keypoint Head**: 预测 17 个 COCO 关键点

#### 2.2.4 迁移学习系统 (script_7.py)

**目的**: 利用图像-based DensePose 模型作为教师网络，加速 WiFi-based 模型训练

**机制**:
- 教师网络: 图像-based DensePose (预训练)
- 学生网络: WiFi-based DensePose (待训练)
- 损失函数: MSE(教师特征, 学生特征) 在多尺度 (P2-P5)
- 训练时间减少: ~28% (80小时 → 58小时)

#### 2.2.5 Web 演示应用 (app.js / index.html / style.css)

**目的**: 提供交互式可视化演示

**功能**:
- **Dashboard**: 系统概览和关键指标
- **Hardware**: 3×3 天线阵列可视化，实时 CSI 数据显示
- **Live Demo**: 信号波形动画 + 人体姿态检测动画
- **Architecture**: 系统架构流程图
- **Performance**: 性能对比图表
- **Applications**: 应用场景展示

---

## 3. 具体技术实现

### 3.1 CSI 相位处理算法

#### 3.1.1 相位解缠绕算法

```python
def unwrap_phase(self, phase_data: np.ndarray) -> np.ndarray:
    """
    处理相位不连续性，修正 2π 跳变
    
    算法逻辑:
    1. 计算相邻频率点的相位差
    2. 如果差值 > π，减去 2π
    3. 如果差值 < -π，加上 2π
    """
    unwrapped = np.copy(phase_data)
    
    for i in range(1, phase_data.shape[1]):
        diff = unwrapped[:, i] - unwrapped[:, i-1]
        
        unwrapped[:, i] = np.where(diff > np.pi, 
                                 unwrapped[:, i-1] + diff - 2*np.pi,
                                 unwrapped[:, i])
        unwrapped[:, i] = np.where(diff < -np.pi,
                                 unwrapped[:, i-1] + diff + 2*np.pi,
                                 unwrapped[:, i])
    
    return unwrapped
```

#### 3.1.2 线性拟合去漂移

```python
def linear_fitting(self, phase_data: np.ndarray) -> np.ndarray:
    """
    去除系统性相位漂移
    
    线性模型: φ(f) = α₁·f + α₀
    α₁ = (φ(F) - φ(1)) / (2π·F)
    α₀ = mean(φ)
    """
    F = self.num_subcarriers  # 30
    
    for sample_idx in range(phase_data.shape[0]):
        for ant_i in range(phase_data.shape[2]):
            for ant_j in range(phase_data.shape[3]):
                phase_seq = phase_data[sample_idx, :, ant_i, ant_j]
                
                alpha1 = (phase_seq[-1] - phase_seq[0]) / (2 * np.pi * F)
                alpha0 = np.mean(phase_seq)
                
                frequencies = np.arange(1, F + 1)
                linear_trend = alpha1 * frequencies + alpha0
                fitted_data[sample_idx, :, ant_i, ant_j] = phase_seq - linear_trend
    
    return fitted_data
```

### 3.2 模态转换网络架构

#### 3.2.1 PyTorch 实现 (wifi_densepose_pytorch.py)

```python
class ModalityTranslationNetwork(nn.Module):
    def __init__(self, input_dim=1350, hidden_dim=512, 
                 output_height=720, output_width=1280):
        
        # 幅度编码器: 1350 → 512 → 256 → 128
        self.amplitude_encoder = nn.Sequential(
            nn.Linear(input_dim, hidden_dim),
            nn.ReLU(),
            nn.Dropout(0.2),
            nn.Linear(hidden_dim, hidden_dim//2),
            nn.ReLU(),
            nn.Dropout(0.2),
            nn.Linear(hidden_dim//2, hidden_dim//4),
            nn.ReLU()
        )
        
        # 相位编码器 (相同结构)
        self.phase_encoder = nn.Sequential(...)
        
        # 特征融合: 256 → 128 → 576 (24×24)
        self.fusion_mlp = nn.Sequential(
            nn.Linear(hidden_dim//2, hidden_dim//4),
            nn.ReLU(),
            nn.Dropout(0.2),
            nn.Linear(hidden_dim//4, 24*24),
            nn.ReLU()
        )
        
        # 空间卷积: 1 → 64 → 128
        self.spatial_conv = nn.Sequential(
            nn.Conv2d(1, 64, kernel_size=3, padding=1),
            nn.BatchNorm2d(64),
            nn.ReLU(),
            nn.Conv2d(64, 128, kernel_size=3, padding=1),
            nn.BatchNorm2d(128),
            nn.ReLU(),
            nn.AdaptiveAvgPool2d((6, 6))
        )
        
        # 上采样: 6×6 → 12×12 → 24×24 → 48×48 → 96×96
        self.upsample = nn.Sequential(
            nn.ConvTranspose2d(128, 64, kernel_size=4, stride=2, padding=1),
            nn.BatchNorm2d(64),
            nn.ReLU(),
            # ... 更多上采样层
        )
```

### 3.3 DensePose Head 实现

```python
class DensePoseHead(nn.Module):
    def __init__(self, input_channels=256, num_parts=24, output_size=(112, 112)):
        
        # 共享卷积层
        self.shared_conv = nn.Sequential(
            nn.Conv2d(input_channels, 512, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.Conv2d(512, 512, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.Conv2d(512, 512, kernel_size=3, padding=1),
            nn.ReLU(),
        )
        
        # 部位分类分支 (24部位 + 背景)
        self.part_classifier = nn.Conv2d(512, num_parts + 1, kernel_size=1)
        
        # UV 坐标回归分支
        self.u_regressor = nn.Conv2d(512, num_parts, kernel_size=1)
        self.v_regressor = nn.Conv2d(512, num_parts, kernel_size=1)
    
    def forward(self, x):
        features = self.shared_conv(x)
        features = F.interpolate(features, size=self.output_size, 
                                mode='bilinear', align_corners=False)
        
        part_logits = self.part_classifier(features)
        u_coords = torch.sigmoid(self.u_regressor(features))
        v_coords = torch.sigmoid(self.v_regressor(features))
        
        return {'part_logits': part_logits, 'u_coords': u_coords, 'v_coords': v_coords}
```

### 3.4 训练损失函数

```python
class WiFiDensePoseLoss(nn.Module):
    def __init__(self, lambda_dp=0.6, lambda_kp=0.3, lambda_tr=0.1):
        self.lambda_dp = lambda_dp  # DensePose 损失权重
        self.lambda_kp = lambda_kp  # 关键点损失权重
        self.lambda_tr = lambda_tr  # 迁移学习损失权重
        
        self.cross_entropy = nn.CrossEntropyLoss()
        self.mse_loss = nn.MSELoss()
        self.smooth_l1 = nn.SmoothL1Loss()
    
    def forward(self, predictions, targets, teacher_features=None):
        total_loss = 0.0
        
        # DensePose 损失: 部位分类 + UV 回归
        if 'densepose' in predictions:
            part_loss = self.cross_entropy(
                predictions['densepose']['part_logits'],
                targets['densepose']['part_labels']
            )
            uv_loss = (self.smooth_l1(predictions['densepose']['u_coords'], 
                                      targets['densepose']['u_coords']) +
                      self.smooth_l1(predictions['densepose']['v_coords'], 
                                     targets['densepose']['v_coords'])) / 2
            dp_loss = part_loss + uv_loss
            total_loss += self.lambda_dp * dp_loss
        
        # 关键点损失
        if 'keypoints' in predictions:
            kp_loss = self.mse_loss(predictions['keypoints'], targets['keypoints'])
            total_loss += self.lambda_kp * kp_loss
        
        # 迁移学习损失
        if teacher_features is not None:
            tr_loss = self.mse_loss(predictions['backbone_features'], 
                                   teacher_features)
            total_loss += self.lambda_tr * tr_loss
        
        return total_loss, loss_dict
```

### 3.5 Web 演示 Canvas 动画

```javascript
// 信号波形动画 (app.js)
function startSignalAnimation() {
    let time = 0;
    const fps = 30;
    
    function animate() {
        // 清除画布
        signalCtx.clearRect(0, 0, signalCanvas.width, signalCanvas.height);
        
        // 绘制幅度信号 (青色)
        signalCtx.beginPath();
        signalCtx.strokeStyle = '#1FB8CD';
        for (let x = 0; x < signalCanvas.width; x++) {
            const y = signalCanvas.height / 2 + 
                Math.sin(x * 0.05 + time) * 30 +
                Math.sin(x * 0.02 + time * 1.5) * 15;
            // ...
        }
        signalCtx.stroke();
        
        // 绘制相位信号 (橙色)
        signalCtx.beginPath();
        signalCtx.strokeStyle = '#FFC185';
        // ...
        
        time += 0.05;
        animationFrameId = requestAnimationFrame(animate);
    }
    animate();
}

// 人体姿态动画
function startPoseAnimation() {
    // 15 个关键点定义
    const keyPoints = [
        { x: 200, y: 70 },   // 头部
        { x: 200, y: 100 },  // 颈部
        { x: 200, y: 150 },  // 躯干
        // ... 更多关键点
    ];
    
    // 14 条骨骼连接
    const connections = [
        [0, 1],   // 头部 → 颈部
        [1, 2],   // 颈部 → 躯干
        [1, 3],   // 颈部 → 左肩
        // ... 更多连接
    ];
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心算法文件

| 文件 | 职责 | 关键类/函数 |
|------|------|-------------|
| `script.py` | CSI 相位处理器原型 | `CSIPhaseProcessor` |
| `script_2.py` | NumPy 模态转换网络 | `ModalityTranslationNetwork` |
| `script_4.py` | 完整系统 (NumPy) | `WiFiDensePoseSystem` |
| `script_5.py` | 完整系统演示 | `WiFiDensePoseSystem` |
| `script_6.py` | DensePose-RCNN | `DensePoseRCNN`, `ResNetFPN`, `DensePoseHead` |
| `script_7.py` | 迁移学习 | `TransferLearningSystem`, `TrainingPipeline` |
| `script_8.py` | 结果汇总 | CSV 生成、性能报告 |
| `wifi_densepose_pytorch.py` | PyTorch 完整实现 | `WiFiDensePoseRCNN`, `WiFiDensePoseTrainer` |

### 4.2 可视化文件

| 文件 | 职责 | 关键功能 |
|------|------|----------|
| `index.html` | Web 界面结构 | 6 个标签页布局 |
| `app.js` | 交互逻辑 | Canvas 动画、标签切换 |
| `style.css` | 样式表 | CSS 变量、响应式设计 |
| `chart_script.py` | 图表生成 | Plotly 性能对比图 |

### 4.3 数据文件

| 文件 | 职责 | 内容 |
|------|------|------|
| `wifi_densepose_results.csv` | 性能数据 | 硬件规格、训练配置、性能指标 |

### 4.4 代码调用关系

```
references/
├── 核心算法层
│   ├── script.py ─────────────────┐
│   ├── script_2.py ───────────────┤
│   ├── script_4.py ───────────────┤
│   ├── script_5.py ───────────────┤
│   ├── script_6.py ───────────────┤
│   ├── script_7.py ───────────────┤
│   └── wifi_densepose_pytorch.py ─┘
│           ↓
├── 数据生成层
│   ├── script_8.py ───────────────→ wifi_densepose_results.csv
│   └── chart_script.py ───────────→ densepose_performance_chart.png
│
└── 可视化层
    ├── index.html
    ├── app.js
    └── style.css
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

```python
# 核心依赖
import torch           # PyTorch 深度学习框架
import torch.nn as nn  # 神经网络模块
import numpy as np     # 数值计算
import math            # 数学函数
from typing import Dict, List, Tuple, Optional  # 类型提示
from collections import OrderedDict

# 可选依赖 (script.py)
from scipy.ndimage import median_filter, uniform_filter  # 图像滤波
from scipy.ndimage import zoom  # 图像缩放

# 可视化依赖 (chart_script.py)
import plotly.graph_objects as go  # 交互式图表
import csv                          # CSV 处理
```

### 5.2 JavaScript/CSS 依赖

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<head>
    <!-- 无外部依赖，纯原生实现 -->
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <!-- 使用原生 Canvas API -->
    <canvas id="signalCanvas" width="400" height="200"></canvas>
    <canvas id="poseCanvas" width="400" height="300"></canvas>
    
    <script src="app.js"></script>
</body>
</html>
```

### 5.3 与主项目的关系

**无直接代码依赖**: `references/` 目录与 `wifi_densepose/` 目录之间没有直接的 import 关系。它们是平行实现：

- `references/`: 研究/教学用途，可独立运行
- `wifi_densepose/`: 生产用途，依赖 v1/src/ 下的完整服务架构

**概念依赖**:
```
references/                          wifi_densepose/
    ├── CSIPhaseProcessor  ─────────────→  v1/src/core/phase_sanitizer.py
    ├── ModalityTranslationNetwork ─────→  v1/src/core/csi_processor.py
    ├── DensePose-RCNN  ────────────────→  v1/src/services/pose_service.py
    └── WiFiDensePoseSystem ────────────→  wifi_densepose/__init__.py
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 代码质量风险

| 风险 | 描述 | 严重程度 |
|------|------|----------|
| 重复代码 | 多个 script_*.py 文件包含重复的 `CSIPhaseProcessor` 实现 | 中 |
| 硬编码参数 | 网络维度、学习率等参数分散在多个文件中 | 中 |
| 模拟数据 | 部分实现使用随机数据代替真实 CSI 数据 | 低 |
| 无单元测试 | 所有脚本缺乏自动化测试 | 中 |

#### 6.1.2 技术债务

```python
# script_4.py / script_5.py 中的模拟实现
class DensePoseRCNN:
    def forward(self, input_tensor):
        # 使用随机数模拟特征提取
        P2 = np.random.rand(...)
        P3 = np.random.rand(...)
        # ... 实际应该用真实网络前向传播
```

### 6.2 边界限制

#### 6.2.1 功能边界

- **非生产代码**: `references/` 中的代码仅供研究和演示，不适合直接部署
- **模拟限制**: NumPy 版本使用随机数模拟神经网络行为
- **硬件抽象**: 没有实际的 CSI 数据采集能力

#### 6.2.2 性能边界

| 指标 | 论文值 | references/ 实现 |
|------|--------|------------------|
| AP@50 (Same Layout) | 87.2% | 模拟值 |
| AP@50 (Different Layout) | 51.8% | 模拟值 |
| 训练时间 | 58小时 | N/A |
| 推理延迟 | ~12ms | N/A |

### 6.3 改进建议

#### 6.3.1 短期改进 (1-2 周)

1. **代码重构**
   ```python
   # 建议: 提取公共模块
   references/
   ├── core/
   │   ├── __init__.py
   │   ├── phase_processor.py    # 统一的 CSI 处理
   │   ├── modality_network.py   # 模态转换网络
   │   └── densepose_head.py     # DensePose 头
   ├── models/
   │   └── wifi_densepose.py     # 完整模型
   └── utils/
       └── visualization.py      # 可视化工具
   ```

2. **配置集中化**
   ```python
   # config.py
   @dataclass
   class WiFiDensePoseConfig:
       num_subcarriers: int = 30
       sampling_rate: int = 100
       learning_rate: float = 1e-3
       lambda_dp: float = 0.6
       lambda_kp: float = 0.3
       lambda_tr: float = 0.1
   ```

3. **添加单元测试**
   ```python
   # tests/test_phase_processor.py
   def test_unwrap_phase():
       processor = CSIPhaseProcessor()
       input_phase = np.array([0, np.pi - 0.1, -np.pi + 0.1])
       output = processor.unwrap_phase(input_phase)
       # 验证连续性
       assert np.all(np.diff(output) < np.pi)
   ```

#### 6.3.2 中期改进 (1-2 月)

1. **真实数据支持**
   - 添加 CSI 数据加载器，支持 `.csi` 文件格式
   - 实现与 ESP32 CSI 节点的数据接口

2. **模型权重保存/加载**
   ```python
   def save_checkpoint(model, optimizer, epoch, path):
       torch.save({
           'epoch': epoch,
           'model_state_dict': model.state_dict(),
           'optimizer_state_dict': optimizer.state_dict(),
       }, path)
   ```

3. **训练管道完善**
   - 实现完整的训练循环
   - 添加 TensorBoard 日志
   - 实现模型检查点保存

#### 6.3.3 长期改进 (3-6 月)

1. **与生产代码融合**
   - 将 `wifi_densepose_pytorch.py` 整合到 `wifi_densepose/` 包
   - 统一 API 接口

2. **实时演示**
   - 通过 WebSocket 连接真实的 CSI 数据源
   - 实现实时姿态估计演示

3. **文档完善**
   - 添加算法原理说明文档
   - 提供 Jupyter Notebook 教程

### 6.4 维护建议

```yaml
# 建议的目录结构优化
references/
├── README.md                    # 目录说明
├── requirements.txt             # 依赖列表
├── config.yaml                  # 配置文件
├── src/                         # 源代码
│   ├── __init__.py
│   ├── core/                    # 核心算法
│   ├── models/                  # 模型定义
│   └── utils/                   # 工具函数
├── tests/                       # 测试
├── notebooks/                   # Jupyter 教程
├── web/                         # Web 演示
│   ├── index.html
│   ├── app.js
│   └── style.css
└── data/                        # 示例数据
    └── sample_csi.npy
```

---

## 7. 附录

### 7.1 文件清单

```
references/
├── app.js                    (13,565 bytes)  Web 演示逻辑
├── chart_script.py           (1,876 bytes)   图表生成
├── densepose_performance_chart.png  (199,415 bytes) 性能图表
├── generated_image.png       (1,138,292 bytes) 生成图像
├── generated_image_1.png     (1,696,668 bytes) 生成图像
├── index.html                (18,564 bytes)  Web 界面
├── LICENSE                   (1,060 bytes)   许可证
├── README.md                 (21,580 bytes)  目录说明
├── script.py                 (3,540 bytes)   CSI 处理器
├── script_1.py               (123 bytes)     依赖安装
├── script_2.py               (7,702 bytes)   模态转换网络
├── script_3.py               (530 bytes)     依赖检查
├── script_4.py               (9,641 bytes)   完整系统 (NumPy)
├── script_5.py               (13,669 bytes)  完整系统演示
├── script_6.py               (9,688 bytes)   DensePose-RCNN
├── script_7.py               (11,524 bytes)  迁移学习
├── script_8.py               (8,905 bytes)   结果汇总
├── style.css                 (29,847 bytes)  样式表
├── wifi-densepose-arch.png   (1,138,292 bytes) 架构图
├── wifi_densepose_pytorch.py (18,136 bytes)  PyTorch 实现
├── wifi_densepose_results.csv (4,531 bytes)  性能数据
└── WiFi-DensePose-README.md  (9,631 bytes)   技术说明
```

### 7.2 关键配置参数

| 参数 | 值 | 说明 |
|------|-----|------|
| `num_subcarriers` | 30 | 子载波数量 |
| `sampling_rate` | 100 Hz | 采样率 |
| `input_shape` | (150, 3, 3) | CSI 输入维度 |
| `output_shape` | (3, 720, 1280) | 空间特征维度 |
| `num_body_parts` | 24 | 身体部位数 |
| `num_keypoints` | 17 | COCO 关键点数 |
| `learning_rate` | 1e-3 | 初始学习率 |
| `batch_size` | 16 | 批次大小 |
| `lambda_dp` | 0.6 | DensePose 损失权重 |
| `lambda_kp` | 0.3 | 关键点损失权重 |
| `lambda_tr` | 0.1 | 迁移学习损失权重 |

---

*文档结束*
