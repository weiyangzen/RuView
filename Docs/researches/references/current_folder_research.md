# References 目录深度研究文档

## 1. 场景与职责

### 1.1 目录定位

`references/` 目录是 WiFi-DensePose 项目的**参考实现与演示代码库**，包含基于卡内基梅隆大学论文 "DensePose From WiFi" 的完整概念验证（PoC）实现。该目录与主项目 `wifi_densepose/` 形成互补关系：

- **`wifi_densepose/`**: 生产级系统实现，提供服务化架构
- **`references/`**: 研究级参考实现，提供算法原型、可视化演示和教学示例

### 1.2 核心职责

1. **算法原型验证**: 提供 WiFi-DensePose 核心算法的 NumPy/PyTorch 实现
2. **交互式演示**: 提供基于 Web 的实时演示界面
3. **性能基准**: 记录论文中的性能指标和消融实验结果
4. **教学文档**: 作为理解系统工作原理的学习材料

### 1.3 使用场景

| 场景 | 用途 |
|------|------|
| 算法研究 | 理解 CSI 相位净化、模态转换等核心算法 |
| 快速演示 | 通过 `index.html` 展示系统功能 |
| 性能对比 | 参考 `wifi_densepose_results.csv` 中的基准数据 |
| 模型训练 | 基于 `wifi_densepose_pytorch.py` 进行实验 |

---

## 2. 功能点目的

### 2.1 文件功能矩阵

| 文件 | 类型 | 功能目的 |
|------|------|----------|
| `wifi_densepose_pytorch.py` | PyTorch 实现 | 完整的 WiFi-DensePose RCNN 神经网络实现，包含 CSI 处理、模态转换、DensePose 预测头 |
| `script.py` | NumPy 实现 | CSI 相位净化模块的独立实现（基于 NumPy） |
| `script_1.py` | 环境脚本 | 依赖包安装脚本 |
| `script_2.py` | PyTorch 实现 | 模态转换网络（ModalityTranslationNetwork）的 PyTorch 实现 |
| `script_3.py` | 环境脚本 | 带错误处理的依赖安装脚本 |
| `script_4.py` | NumPy 实现 | 完整的 WiFi-DensePose 系统配置和数据模拟器 |
| `script_5.py` | NumPy 实现 | 修复版的完整系统实现，包含端到端处理流程 |
| `script_6.py` | NumPy 实现 | DensePose-RCNN 架构的 NumPy 模拟实现 |
| `script_7.py` | NumPy 实现 | 迁移学习系统（Transfer Learning）实现 |
| `script_8.py` | 数据脚本 | 生成性能指标 CSV 和系统摘要 |
| `chart_script.py` | 可视化 | 使用 Plotly 生成性能对比图表 |
| `app.js` | JavaScript | Web 演示界面的交互逻辑 |
| `index.html` | HTML | Web 演示界面的页面结构 |
| `style.css` | CSS | Web 演示界面的样式定义 |

### 2.2 核心功能模块

#### 2.2.1 CSI 相位净化 (CSIPhaseProcessor)

**目的**: 消除原始 CSI 相位数据中的噪声和系统误差

**处理流程**:
1. **相位解卷绕 (Unwrap)**: 处理相位跳变（>π 或 <-π）
2. **滤波处理**: 应用中值滤波和均匀滤波消除异常值
3. **线性拟合**: 移除系统性相位漂移

**输入**: `(150, 3, 3)` - 150 个频率采样点（5 个连续样本 × 30 个子载波），3×3 天线阵列
**输出**: 净化后的相位数据

#### 2.2.2 模态转换网络 (ModalityTranslationNetwork)

**目的**: 将 CSI 域特征转换为空间域（图像）特征

**架构**:
- 输入: `150×3×3` 幅度 + 相位张量
- 编码器: 双分支 MLP（幅度编码器 + 相位编码器）
- 融合: 特征拼接 + 融合 MLP
- 空间卷积: 2D 卷积处理
- 上采样: 转置卷积 + 双线性插值
- 输出: `3×720×1280` 特征图

#### 2.2.3 DensePose-RCNN 架构

**目的**: 从空间特征中检测人体姿态和密集对应关系

**组件**:
- **ResNet-FPN**: 多尺度特征提取
- **RPN**: 区域提议网络
- **ROI Align**: 兴趣区域对齐
- **DensePose Head**: 24 个身体部位分类 + UV 坐标回归
- **Keypoint Head**: 17 个 COCO 关键点检测

#### 2.2.4 迁移学习系统

**目的**: 利用图像预训练模型加速 WiFi 模型训练

**机制**:
- 教师网络: 基于图像的 DensePose 模型
- 学生网络: WiFi-based DensePose 模型
- 损失函数: MSE 对齐多层级特征（P2-P5）
- 权重: λ_tr = 0.1

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CSI 数据处理流程

```
原始 CSI 数据 (150×3×3)
    ↓
[CSIPhaseProcessor]
    ├── unwrap_phase(): 解卷绕相位
    ├── apply_filters(): 中值+均匀滤波
    └── linear_fitting(): 线性趋势去除
    ↓
净化后的相位数据
    ↓
[ModalityTranslationNetwork]
    ├── 幅度/相位编码 (MLP)
    ├── 特征融合
    ├── 空间卷积
    └── 上采样到 720×1280
    ↓
空间特征图 (3×720×1280)
    ↓
[DensePose-RCNN]
    ├── ResNet-FPN 特征提取
    ├── RPN 区域提议
    ├── ROI Align
    ├── DensePose Head → 24 部位 + UV
    └── Keypoint Head → 17 关键点
    ↓
姿态估计结果
```

#### 3.1.2 Web 演示流程

```
index.html
    ├── Dashboard Tab: 系统概览和关键指标
    ├── Hardware Tab: 3×3 天线阵列可视化
    ├── Demo Tab: 实时信号动画 + 姿态动画
    ├── Architecture Tab: 系统架构流程图
    ├── Performance Tab: 性能指标对比
    └── Applications Tab: 应用场景展示
```

### 3.2 数据结构

#### 3.2.1 CSI 数据格式

```python
# 输入数据结构
{
    "amplitude": np.ndarray,  # shape: (150, 3, 3)
    "phase": np.ndarray       # shape: (150, 3, 3)
}

# 150 = 5 consecutive samples × 30 subcarriers
# 3×3 = transmitter antennas × receiver antennas
```

#### 3.2.2 DensePose 输出格式

```python
{
    "part_logits": torch.Tensor,   # shape: (B, 25, 112, 112) - 24 parts + background
    "u_coords": torch.Tensor,      # shape: (B, 24, 112, 112) - U 坐标
    "v_coords": torch.Tensor       # shape: (B, 24, 112, 112) - V 坐标
}
```

#### 3.2.3 关键点输出格式

```python
{
    "keypoints": torch.Tensor      # shape: (B, 17, 56, 56) - COCO 格式 17 关键点
}
```

### 3.3 关键算法实现

#### 3.3.1 相位解卷绕算法

```python
def unwrap_phase(self, phase_data: np.ndarray) -> np.ndarray:
    unwrapped = np.copy(phase_data)
    
    for sample_group in range(5):  # 5 个连续样本组
        start_idx = sample_group * 30
        end_idx = start_idx + 30
        
        for tx in range(3):
            for rx in range(3):
                for i in range(start_idx + 1, end_idx):
                    diff = unwrapped[i, tx, rx] - unwrapped[i-1, tx, rx]
                    
                    if diff > np.pi:
                        unwrapped[i, tx, rx] -= 2*np.pi
                    elif diff < -np.pi:
                        unwrapped[i, tx, rx] += 2*np.pi
    
    return unwrapped
```

#### 3.3.2 线性拟合算法

```python
def linear_fitting(self, phase_data: np.ndarray) -> np.ndarray:
    fitted_data = np.copy(phase_data)
    F = self.num_subcarriers  # 30
    
    for sample_group in range(5):
        start_idx = sample_group * 30
        end_idx = start_idx + 30
        
        for tx in range(3):
            for rx in range(3):
                phase_seq = phase_data[start_idx:end_idx, tx, rx]
                
                # 计算线性系数
                alpha1 = (phase_seq[-1] - phase_seq[0]) / (2 * np.pi * F)
                alpha0 = np.mean(phase_seq)
                
                # 应用线性拟合
                frequencies = np.arange(1, len(phase_seq) + 1)
                linear_trend = alpha1 * frequencies + alpha0
                fitted_data[start_idx:end_idx, tx, rx] = phase_seq - linear_trend
    
    return fitted_data
```

### 3.4 训练配置

```python
# 超参数配置
{
    "learning_rate": 1e-3,
    "batch_size": 16,
    "num_epochs": 145000,
    "lambda_dp": 0.6,    # DensePose 损失权重
    "lambda_kp": 0.3,    # 关键点损失权重
    "lambda_tr": 0.1     # 迁移学习损失权重
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 功能模块 | 主要实现文件 | 辅助文件 |
|----------|--------------|----------|
| CSI 相位净化 | `wifi_densepose_pytorch.py` (CSIPhaseProcessor) | `script.py`, `script_4.py`, `script_5.py` |
| 模态转换网络 | `wifi_densepose_pytorch.py` (ModalityTranslationNetwork) | `script_2.py`, `script_5.py` |
| DensePose-RCNN | `wifi_densepose_pytorch.py` (WiFiDensePoseRCNN) | `script_6.py` |
| 迁移学习 | `script_7.py` (TransferLearningSystem) | `wifi_densepose_pytorch.py` (WiFiDensePoseLoss) |
| 数据模拟 | `script_4.py` (WiFiDataSimulator) | `script_5.py` |
| 性能评估 | `script_8.py` | `chart_script.py` |

### 4.2 Web 演示文件结构

```
references/
├── index.html          # 页面结构
├── style.css           # 样式定义 (1300+ 行)
└── app.js              # 交互逻辑 (380+ 行)
```

### 4.3 关键类层次结构

```
CSIPhaseProcessor
├── unwrap_phase()
├── apply_filters()
├── linear_fitting()
└── sanitize_phase()

ModalityTranslationNetwork (nn.Module)
├── amplitude_encoder (Sequential)
├── phase_encoder (Sequential)
├── fusion_mlp (Sequential)
├── spatial_conv (Sequential)
├── upsample (Sequential)
└── final_conv (Conv2d)

WiFiDensePoseRCNN (nn.Module)
├── phase_processor (CSIPhaseProcessor)
├── modality_translation (ModalityTranslationNetwork)
├── backbone (Sequential)
├── densepose_head (DensePoseHead)
├── keypoint_head (KeypointHead)
└── global_pool (AdaptiveAvgPool2d)

DensePoseHead (nn.Module)
├── shared_conv (Sequential)
├── part_classifier (Conv2d)
├── u_regressor (Conv2d)
└── v_regressor (Conv2d)

WiFiDensePoseLoss (nn.Module)
├── cross_entropy
├── mse_loss
├── smooth_l1
└── forward() - 计算组合损失
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

| 依赖包 | 用途 | 相关文件 |
|--------|------|----------|
| `torch` | 神经网络实现 | `wifi_densepose_pytorch.py`, `script_2.py` |
| `torchvision` | 计算机视觉工具 | `wifi_densepose_pytorch.py` |
| `numpy` | 数值计算 | 所有 Python 脚本 |
| `scipy` | 科学计算（zoom） | `script_5.py`, `script_6.py` |
| `plotly` | 图表生成 | `chart_script.py` |
| `matplotlib` | 可视化 | `script_1.py`（安装列表） |

### 5.2 Web 依赖

| 资源 | 用途 | 来源 |
|------|------|------|
| FKGroteskNeue 字体 | 界面字体 | Perplexity CDN |
| 架构图 | 系统架构展示 | Cloudinary CDN |
| 性能图表 | 性能对比 | Cloudinary CDN |

### 5.3 与主项目的关系

```
references/                          wifi_densepose/
    │                                    │
    ├── 算法原型                          ├── 生产实现
    │   ├── CSIPhaseProcessor            │   ├── 实际 CSI 采集
    │   ├── ModalityTranslationNetwork   │   ├── 实时处理管道
    │   └── DensePose-RCNN               │   └── 服务化部署
    │                                    │
    ├── 演示/教学                         ├── API 接口
    │   ├── index.html                   │   ├── REST API
    │   ├── app.js                       │   └── WebSocket
    │   └── style.css                    │
    └── 基准数据                          └── 实际应用
        └── wifi_densepose_results.csv       └── 部署在硬件上
```

### 5.4 数据流交互

**无直接代码依赖**: `references/` 目录与 `wifi_densepose/` 目录之间没有直接的 import 关系。它们是平行实现：

- `references/`: 研究/教学用途，可独立运行
- `wifi_densepose/`: 生产系统，依赖 `v1/src/` 下的服务化架构

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 代码质量风险

| 风险 | 描述 | 影响 |
|------|------|------|
| 重复实现 | 相同功能在多个文件中重复实现（如 CSIPhaseProcessor 在 4 个文件中） | 维护困难，不一致性风险 |
| 硬编码参数 | 大量硬编码的维度参数（150, 3, 3, 30 等） | 可配置性差 |
| 模拟数据 | 部分实现使用随机数模拟（如 `script_6.py` 中的 ResNet-FPN） | 无法实际运行 |
| 缺少测试 | 无单元测试或集成测试 | 可靠性未知 |

#### 6.1.2 性能风险

| 风险 | 描述 | 影响 |
|------|------|------|
| 计算效率 | NumPy 实现使用多层嵌套循环 | 处理延迟高 |
| 内存占用 | 720×1280 特征图在嵌入式设备上可能过大 | 部署困难 |
| 实时性 | 无性能基准测试 | 无法满足 100Hz 采样要求 |

#### 6.1.3 兼容性风险

| 风险 | 描述 | 影响 |
|------|------|------|
| PyTorch 版本 | 未指定 PyTorch 版本要求 | 可能不兼容新版本 |
| 浏览器兼容 | CSS 使用较新特性 | 旧浏览器显示异常 |
| 依赖缺失 | 部分脚本依赖 scipy 但未声明 | 运行时错误 |

### 6.2 边界限制

#### 6.2.1 硬件限制

- **天线阵列**: 固定 3×3 配置，不支持动态调整
- **频率范围**: 仅支持 2.4GHz，不支持 5GHz
- **子载波数**: 固定 30 个，无法适配不同 WiFi 标准

#### 6.2.2 算法限制

- **多人场景**: 未实现人员分割，多人重叠时性能下降
- **动态环境**: 未考虑环境变化（如家具移动）的影响
- **跨域泛化**: 不同房间布局下性能显著下降（27.3% vs 43.5% AP）

#### 6.2.3 数据限制

- **同步要求**: 训练需要同步的 WiFi+图像数据，采集成本高
- **标注依赖**: 依赖图像 DensePose 标注作为监督信号

### 6.3 改进建议

#### 6.3.1 代码结构改进

```python
# 建议：统一配置管理
# 当前：硬编码在各文件中
# 改进：创建统一的 config.py

@dataclass
class WiFiDensePoseConfig:
    # 硬件配置
    num_transmitters: int = 3
    num_receivers: int = 3
    num_subcarriers: int = 30
    sampling_rate: int = 100
    
    # 网络配置
    input_shape: Tuple[int, ...] = (150, 3, 3)
    output_shape: Tuple[int, ...] = (3, 720, 1280)
    
    # 训练配置
    learning_rate: float = 1e-3
    loss_weights: Dict[str, float] = field(default_factory=lambda: {
        "densepose": 0.6,
        "keypoint": 0.3,
        "transfer": 0.1
    })
```

#### 6.3.2 性能优化建议

| 优化方向 | 具体措施 | 预期收益 |
|----------|----------|----------|
| 向量化计算 | 使用 NumPy/PyTorch 向量化操作替代循环 | 10-100x 加速 |
| 模型量化 | 对训练好的模型进行 INT8 量化 | 4x 内存减少 |
| 特征压缩 | 降低中间特征图分辨率 | 内存和计算减少 |
| 异步处理 | CSI 采集和推理并行化 | 提高吞吐量 |

#### 6.3.3 工程化建议

1. **统一实现**: 合并重复的 CSIPhaseProcessor 实现，建立单一可信源
2. **类型注解**: 添加完整的类型提示，提高代码可维护性
3. **单元测试**: 为核心算法添加测试用例
4. **文档完善**: 添加 API 文档和使用示例
5. **配置化**: 将硬编码参数提取到配置文件中

#### 6.3.4 功能扩展建议

1. **多频段支持**: 扩展支持 5GHz 和 6GHz WiFi
2. **自适应校准**: 添加在线环境自适应机制
3. **多模态融合**: 结合雷达、蓝牙等其他信号源
4. **边缘部署**: 优化模型以适应 ESP32 等边缘设备

### 6.4 与生产系统的整合建议

```
建议整合路径：

references/                    wifi_densepose/
    │                              │
    ├── 核心算法提取                ├── 算法接口定义
    │   └── 提取 CSIPhaseProcessor  │   └── ABC 基类
    │       的 PyTorch 实现          │
    │                              │
    └── 测试基准                    └── 集成测试
        └── 使用 references/            └── 使用 references/
            作为 golden reference           验证生产实现
```

---

## 7. 附录

### 7.1 性能基准数据

| 指标 | WiFi Same | Image Same | WiFi Diff |
|------|-----------|------------|-----------|
| AP | 43.5% | 84.7% | 27.3% |
| AP@50 | 87.2% | 94.4% | 51.8% |
| AP@75 | 44.6% | 77.1% | 24.2% |
| AP-m | 38.1% | 70.3% | 22.1% |
| AP-l | 46.4% | 83.8% | 28.6% |

### 7.2 消融实验结果

| 配置 | AP | AP@50 | dpAP_GPS | dpAP_GPS@50 |
|------|-----|-------|----------|-------------|
| Amplitude Only | 39.5% | 85.4% | 40.6% | 76.6% |
| + Phase | 40.3% | 85.9% | 41.2% | 77.4% |
| + Keypoints | 42.9% | 86.8% | 44.6% | 78.8% |
| + Transfer (Final) | 43.5% | 87.2% | 45.3% | 79.3% |

### 7.3 文件清单

```
references/
├── app.js                          # Web 演示交互逻辑
├── chart_script.py                 # 性能图表生成
├── index.html                      # Web 演示页面
├── script.py                       # CSI 相位净化 (NumPy)
├── script_1.py                     # 依赖安装脚本
├── script_2.py                     # 模态转换网络 (PyTorch)
├── script_3.py                     # 依赖安装脚本（带错误处理）
├── script_4.py                     # 完整系统 + 数据模拟器
├── script_5.py                     # 修复版完整系统
├── script_6.py                     # DensePose-RCNN (NumPy)
├── script_7.py                     # 迁移学习系统
├── script_8.py                     # 结果 CSV 生成
├── style.css                       # Web 演示样式
├── wifi_densepose_pytorch.py       # 完整 PyTorch 实现
├── wifi_densepose_results.csv      # 性能基准数据
├── LICENSE                         # 许可证
├── README.md                       # 说明文档
└── WiFi-DensePose-README.md        # 详细技术文档
```

---

*文档生成时间: 2026-04-05*
*研究范围: references/ 目录下所有代码、脚本、配置文件*
*模型: k2p5*
