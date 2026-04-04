# v1/src/models 深度研究文档

> **研究范围**: `v1/src/models/` 目录下的神经网络模型实现
> **研究时间**: 2026-04-05
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/models/` 是 WiFi-DensePose 系统的**核心神经网络模型层**，负责实现从 WiFi CSI (Channel State Information) 数据到人体姿态估计的端到端深度学习推理。该模块位于系统架构的"AI 推理层"，承接上游 CSI 数据处理结果，输出下游姿态估计服务所需的视觉特征和 DensePose 预测。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **模态转换** | 将 WiFi CSI 数据（射频信号）转换为视觉特征空间表示 |
| **人体部位分割** | 预测人体 24 个部位的像素级分割掩码 |
| **UV 坐标回归** | 回归人体表面 UV 坐标，实现密集姿态估计 |
| **特征提取** | 提取多尺度特征用于下游姿态分析 |

### 1.3 业务场景

1. **实时姿态估计**: 从 WiFi 信号实时估计室内人员姿态
2. **多目标跟踪**: 支持最多 10 人同时检测 (`pose_max_persons`)
3. **活动识别**: 基于姿态特征识别站立、行走、坐下、躺下等活动
4. **区域监控**: 支持多区域 (zone) 的独立姿态监控

---

## 2. 功能点目的

### 2.1 ModalityTranslationNetwork (模态转换网络)

**文件**: `v1/src/models/modality_translation.py` (301 行)

#### 目的
解决 WiFi CSI 数据与视觉数据之间的**模态鸿沟**问题。CSI 数据是射频域的复数信道状态信息，而 DensePose 模型期望视觉特征输入。该网络实现跨模态特征对齐。

#### 核心功能

| 功能 | 描述 |
|------|------|
| `encode()` | 编码器将 CSI 数据压缩为层次化特征表示 |
| `decode()` | 解码器将特征映射到视觉特征空间 |
| `compute_translation_loss()` | 计算模态转换损失 (MSE/L1/Smooth L1) |
| `get_intermediate_features()` | 提取中间特征用于可视化分析 |

#### 配置参数

```python
{
    'input_channels': 6,        # 3 天线 × (实部+虚部)
    'hidden_channels': [64, 128, 256],  # 编码器通道数
    'output_channels': 256,     # 输出视觉特征通道数
    'use_attention': True,      # 启用 MultiheadAttention
    'attention_heads': 8,       # 注意力头数
    'normalization': 'batch',   # 归一化类型: batch/instance/layer
    'activation': 'relu'        # 激活函数: relu/leaky_relu/gelu
}
```

### 2.2 DensePoseHead (DensePose 预测头)

**文件**: `v1/src/models/densepose_head.py` (279 行)

#### 目的
实现 Facebook Research DensePose 算法的核心预测头，输出人体部位分割和 UV 坐标回归，实现"从像素到 3D 人体表面"的映射。

#### 核心功能

| 功能 | 描述 |
|------|------|
| `forward()` | 前向传播，输出分割 logits 和 UV 坐标 |
| `compute_segmentation_loss()` | 人体部位分割的交叉熵损失 |
| `compute_uv_loss()` | UV 坐标回归的 L1 损失 |
| `get_prediction_confidence()` | 预测置信度估计 |
| `post_process_predictions()` | 后处理输出为可用格式 |

#### 配置参数

```python
{
    'input_channels': 256,      # 输入特征通道数
    'num_body_parts': 24,       # 人体部位数 (DensePose 标准)
    'num_uv_coordinates': 2,    # UV 坐标维度
    'hidden_channels': [128, 64],  # 共享卷积层通道
    'use_fpn': True,            # 启用特征金字塔网络
    'fpn_levels': [2, 3, 4, 5], # FPN 层级
    'dropout_rate': 0.1         # Dropout 比率
}
```

---

## 3. 具体技术实现

### 3.1 网络架构详解

#### 3.1.1 ModalityTranslationNetwork 架构

```
输入: CSI 数据 (B, C_in, H, W)
    │
    ▼
[Encoder Layer 1] Conv2d(C_in, 64, k=3, s=1) → BN → ReLU → Dropout
    │
    ▼ (stride=2 downsample)
[Encoder Layer 2] Conv2d(64, 128, k=3, s=2) → BN → ReLU → Dropout
    │
    ▼ (stride=2 downsample)
[Encoder Layer 3] Conv2d(128, 256, k=3, s=2) → BN → ReLU → Dropout
    │
    ▼
[Attention] MultiheadAttention(embed_dim=256, num_heads=8) [可选]
    │
    ▼
[Decoder Layer 1] ConvTranspose2d(256, 128, k=3, s=2) → BN → ReLU
    │
    ▼
[Decoder Layer 2] ConvTranspose2d(128, 64, k=3, s=2) → BN → ReLU
    │
    ▼
[Output Layer] Conv2d(64, C_out, k=3) → Tanh
    │
输出: 视觉特征 (B, C_out, H, W)
```

**关键技术点**:
- **编码器-解码器结构**: 类似 U-Net 但无 skip connection
- **注意力机制**: 在 bottleneck 处使用自注意力增强全局建模能力
- **输出归一化**: Tanh 将输出限制在 [-1, 1] 范围

#### 3.1.2 DensePoseHead 架构

```
输入: 视觉特征 (B, 256, H, W)
    │
    ▼
[FPN Level 2] Conv2d(256, 256, k=1) [可选]
    │
    ▼
[Shared Conv] Sequential(
    Conv2d(256, 128) → BN → ReLU → Dropout
    Conv2d(128, 64) → BN → ReLU → Dropout
)
    │
    ├──► [Segmentation Head]
    │       Conv2d(64, 32) → BN → ReLU → Dropout
    │       ConvTranspose2d(32, 16, k=4, s=2) → BN → ReLU
    │       Conv2d(16, 25, k=1)  # 24 parts + background
    │
    └──► [UV Regression Head]
            Conv2d(64, 32) → BN → ReLU → Dropout
            ConvTranspose2d(32, 16, k=4, s=2) → BN → ReLU
            Conv2d(16, 2, k=1)  # U, V coordinates
            Sigmoid()  # 归一化到 [0, 1]

输出: {
    'segmentation': (B, 25, H', W'),
    'uv_coordinates': (B, 2, H', W')
}
```

**关键技术点**:
- **双分支结构**: 分割分支和 UV 回归分支共享底层特征
- **上采样**: 使用 ConvTranspose2d 恢复空间分辨率
- **UV 归一化**: Sigmoid 确保 UV 坐标在有效范围内

### 3.2 数据流与关键流程

#### 3.2.1 推理流程 (Inference Pipeline)

```python
# v1/tests/integration/test_inference_pipeline.py 中的完整流程

1. CSI 数据预处理
   raw_csi (complex64) → CSIProcessor.process_csi_batch() → processed_csi

2. 相位清洗
   processed_csi → PhaseSanitizer.sanitize_phase_batch() → sanitized_csi

3. 模态转换
   sanitized_csi → ModalityTranslationNetwork.forward() → visual_features

4. DensePose 预测
   visual_features → DensePoseHead.forward() → {
       segmentation: (B, 25, H, W),
       uv_coordinates: (B, 2, H, W)
   }

5. 后处理
   → DensePoseHead.post_process_predictions() → {
       body_parts: (B, H, W),      # 类别索引
       uv_coordinates: (B, 2, H, W),
       confidence_scores: dict
   }
```

#### 3.2.2 训练流程

```python
# 前向传播
visual_features = modality_translator(csi_input)
predictions = densepose_head(visual_features)

# 损失计算
seg_loss = densepose_head.compute_segmentation_loss(
    predictions['segmentation'], 
    target_masks
)
uv_loss = densepose_head.compute_uv_loss(
    predictions['uv_coordinates'], 
    target_uv
)
total_loss = seg_weight * seg_loss + uv_weight * uv_loss

# 反向传播
total_loss.backward()
optimizer.step()
```

### 3.3 数据结构

#### 3.3.1 输入数据结构

**CSI 数据** (来自 `v1/src/hardware/csi_extractor.py`):
```python
@dataclass
class CSIData:
    timestamp: datetime
    amplitude: np.ndarray      # Shape: (num_antennas, num_subcarriers)
    phase: np.ndarray          # Shape: (num_antennas, num_subcarriers)
    frequency: float           # GHz
    bandwidth: float           # MHz
    num_subcarriers: int       # 默认 56
    num_antennas: int          # 默认 3
    snr: float                 # dB
    metadata: Dict[str, Any]
```

**模型输入张量**:
```python
# ModalityTranslationNetwork 输入
csi_tensor: torch.Tensor     # Shape: (B, 6, 56, T)
#   B: batch size
#   6: 3 antennas × (real + imaginary)
#   56: subcarriers
#   T: time samples

# DensePoseHead 输入
visual_features: torch.Tensor  # Shape: (B, 256, H, W)
```

#### 3.3.2 输出数据结构

```python
# DensePoseHead 输出
{
    'segmentation': torch.Tensor,      # (B, 25, H, W) - logits
    'uv_coordinates': torch.Tensor     # (B, 2, H, W) - [0, 1]
}

# 后处理输出
{
    'body_parts': torch.Tensor,        # (B, H, W) - class indices
    'uv_coordinates': torch.Tensor,    # (B, 2, H, W)
    'confidence_scores': {
        'segmentation_confidence': torch.Tensor,  # (B, H, W)
        'uv_confidence': torch.Tensor             # (B, H, W)
    }
}
```

### 3.4 关键算法与协议

#### 3.4.1 权重初始化

```python
# v1/src/models/densepose_head.py:140-149
# v1/src/models/modality_translation.py:155-164

for m in self.modules():
    if isinstance(m, nn.Conv2d):
        nn.init.kaiming_normal_(m.weight, mode='fan_out', nonlinearity='relu')
        if m.bias is not None:
            nn.init.constant_(m.bias, 0)
    elif isinstance(m, nn.BatchNorm2d):
        nn.init.constant_(m.weight, 1)
        nn.init.constant_(m.bias, 0)
```

#### 3.4.2 置信度计算

**分割置信度**: Softmax 最大概率
```python
seg_probs = F.softmax(seg_logits, dim=1)
seg_confidence = torch.max(seg_probs, dim=1)[0]
```

**UV 置信度**: 预测方差的倒数
```python
uv_variance = torch.var(uv_coords, dim=1, keepdim=True)
uv_confidence = 1.0 / (1.0 + uv_variance)
```

---

## 4. 关键代码路径与文件引用

### 4.1 模型定义文件

| 文件 | 行数 | 核心类 | 职责 |
|------|------|--------|------|
| `v1/src/models/modality_translation.py` | 301 | `ModalityTranslationNetwork` | CSI 到视觉特征的模态转换 |
| `v1/src/models/densepose_head.py` | 279 | `DensePoseHead` | DensePose 预测头 |
| `v1/src/models/__init__.py` | 0 | - | 空文件，无导出 |

### 4.2 调用方 (上游依赖)

| 文件 | 引用方式 | 使用场景 |
|------|----------|----------|
| `v1/src/services/pose_service.py:21-22` | `from src.models.densepose_head import DensePoseHead`<br>`from src.models.modality_translation import ModalityTranslationNetwork` | 姿态估计服务，模型初始化和推理 |
| `v1/tests/unit/test_modality_translation.py:6` | `from src.models.modality_translation import ModalityTranslationNetwork` | 单元测试 |
| `v1/tests/unit/test_densepose_head.py:6` | `from src.models.densepose_head import DensePoseHead, DensePoseError` | 单元测试 |
| `v1/tests/integration/test_inference_pipeline.py:7-8` | 同上 | 集成测试 |

### 4.3 被调用方 (下游依赖)

模型模块本身不直接依赖其他业务模块，但依赖以下 PyTorch 和系统库：

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from typing import Dict, Any, Tuple, List
```

### 4.4 关键代码路径

#### 4.4.1 模型初始化路径

```
PoseService.__init__()
    └── PoseService.initialize()
            └── PoseService._initialize_models()
                    ├── DensePoseHead(config)          # v1/src/models/densepose_head.py:14
                    │       ├── _validate_config()     # 配置验证
                    │       ├── _build_fpn()           # 构建 FPN
                    │       ├── _build_shared_layers() # 构建共享层
                    │       ├── _build_segmentation_head()
                    │       ├── _build_uv_regression_head()
                    │       └── _initialize_weights()  # Kaiming 初始化
                    │
                    └── ModalityTranslationNetwork(config)  # v1/src/models/modality_translation.py:14
                            ├── _validate_config()
                            ├── _build_encoder()
                            ├── _build_decoder()
                            ├── _build_attention()     # 可选
                            └── _initialize_weights()
```

#### 4.4.2 推理路径

```
PoseService.process_csi_data()
    └── PoseService._estimate_poses()
            ├── ModalityTranslationNetwork.forward()   # v1/src/models/modality_translation.py:166
            │       ├── encode()
            │       └── decode()
            │
            └── DensePoseHead.forward()                # v1/src/models/densepose_head.py:151
                    ├── FPN 处理 (可选)
                    ├── shared_conv()
                    ├── segmentation_head()
                    ├── uv_regression_head()
                    └── Sigmoid 归一化
```

### 4.5 配置引用

#### 4.5.1 模型配置 (来自 `v1/src/services/pose_service.py:121-127`)

```python
modality_translation_config = {
    'input_channels': 64,           # CSI 数据通道
    'hidden_channels': [128, 256, 512],
    'output_channels': 256,         # 视觉特征通道
    'use_attention': True
}
```

#### 4.5.2 应用配置 (来自 `v1/src/config/settings.py`)

```python
# 姿态估计相关配置
pose_model_path: Optional[str] = None
pose_confidence_threshold: float = 0.5
pose_processing_batch_size: int = 32
pose_max_persons: int = 10
mock_pose_data: bool = False        # 开发模式：使用模拟数据
```

#### 4.5.3 域配置 (来自 `v1/src/config/domains.py:152-184`)

```python
class PoseModelConfig(BaseModel):
    model_name: str
    model_path: str
    model_type: str = "densepose"
    input_width: int = 256
    input_height: int = 256
    confidence_threshold: float = 0.5
    nms_threshold: float = 0.4
    max_detections: int = 10
    keypoint_count: int = 17
    use_gpu: bool = True
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖类型 | 包名 | 用途 |
|----------|------|------|
| 深度学习框架 | `torch` | 神经网络基础 |
| 深度学习框架 | `torch.nn` | 网络层定义 |
| 深度学习框架 | `torch.nn.functional` | 函数式 API (F.cross_entropy, F.l1_loss 等) |
| 数值计算 | `numpy` | CSI 数据预处理 |
| 信号处理 | `scipy.signal` | CSI 特征提取 (在 CSIProcessor 中) |

### 5.2 内部依赖

```
v1/src/models/
    ├── densepose_head.py
    │       └── (无内部依赖)
    └── modality_translation.py
            └── (无内部依赖)

调用方依赖:
v1/src/services/pose_service.py
    ├── src.models.densepose_head
    ├── src.models.modality_translation
    ├── src.core.csi_processor (CSIProcessor)
    └── src.core.phase_sanitizer (PhaseSanitizer)
```

### 5.3 数据流交互

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              WiFi-DensePose 系统                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────────────┐ │
│  │  Hardware Layer │    │   Core Layer    │    │      Model Layer        │ │
│  │                 │    │                 │    │                         │ │
│  │  CSI Extractor  │───▶│  CSI Processor  │───▶│  ModalityTranslation    │ │
│  │                 │    │                 │    │       Network           │ │
│  │  - 射频信号采集  │    │  - 噪声过滤      │    │                         │ │
│  │  - 原始 CSI 数据 │    │  - 特征提取      │    │  CSI → 视觉特征转换      │ │
│  │                 │    │  - 人体检测      │    │                         │ │
│  └─────────────────┘    └─────────────────┘    └──────────┬──────────────┘ │
│                                                           │                 │
│  ┌─────────────────┐    ┌─────────────────┐              │                 │
│  │   API Layer     │    │ Service Layer   │              │                 │
│  │                 │    │                 │              ▼                 │
│  │  REST API       │◀───│  Pose Service   │◀────  DensePose Head          │
│  │  WebSocket      │    │                 │       - 部位分割              │
│  │                 │    │  - 姿态估计      │       - UV 回归               │
│  └─────────────────┘    │  - 活动识别      │                             │
│                         │  - 区域管理      │                             │
│                         └─────────────────┘                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 代码级风险

| 风险 | 位置 | 影响 | 建议 |
|------|------|------|------|
| **硬编码配置** | `pose_service.py:122-127` | 模型参数无法通过配置动态调整 | 将配置提取到 `domains.py` 或配置文件 |
| **未加载预训练权重** | `pose_service.py:111-119` | DensePoseHead 始终使用随机初始化 | 实现权重加载逻辑，或提供默认预训练模型 |
| **FPN 简化实现** | `densepose_head.py:167-169` | 仅使用 level_2，未实现完整 FPN | 完善多尺度特征融合逻辑 |
| **输入维度检查** | `densepose_head.py:163-164` | 仅检查通道数，未检查空间维度 | 增加对 H/W 维度的验证 |

#### 6.1.2 架构级风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| **模态转换精度** | CSI 到视觉的转换可能丢失关键信息 | 增加对抗训练或循环一致性约束 |
| **实时性能** | 未进行推理优化 (ONNX/TensorRT) | 添加模型导出和加速支持 |
| **内存占用** | 无模型量化/剪枝 | 实现 INT8 量化或通道剪枝 |

### 6.2 边界条件

#### 6.2.1 输入边界

```python
# ModalityTranslationNetwork
- input_channels: 必须 > 0
- hidden_channels: 必须是非空列表
- output_channels: 必须 > 0

# DensePoseHead
- input_channels: 必须 > 0
- num_body_parts: 必须 > 0 (默认 24，DensePose 标准)
- num_uv_coordinates: 必须 > 0 (默认 2)
```

#### 6.2.2 运行时边界

| 边界 | 限制 | 来源 |
|------|------|------|
| Batch Size | 受 GPU 内存限制 | 未显式限制，实际由硬件决定 |
| 输入分辨率 | 无硬性限制，但影响推理速度 | 网络设计支持任意分辨率 |
| 时间序列长度 | 无限制 | Conv2d 处理单帧，时序需外部处理 |
| 检测人数 | `pose_max_persons` (默认 10) | `settings.py:96` |

### 6.3 改进建议

#### 6.3.1 短期改进 (高优先级)

1. **配置外部化**
   ```python
   # 建议: 在 domains.py 添加模型配置
   class ModalityTranslationConfig(BaseModel):
       input_channels: int = 6
       hidden_channels: List[int] = [64, 128, 256]
       output_channels: int = 256
       use_attention: bool = True
   ```

2. **模型权重管理**
   ```python
   # 建议: 实现权重加载
   def load_pretrained(self, path: str):
       state_dict = torch.load(path, map_location='cpu')
       self.load_state_dict(state_dict)
   ```

3. **输入验证增强**
   ```python
   # 建议: 增加更多维度检查
   if x.dim() != 4:
       raise DensePoseError(f"Expected 4D input, got {x.dim()}D")
   ```

#### 6.3.2 中期改进 (中优先级)

1. **推理优化**
   - 支持 ONNX 导出
   - TensorRT 加速支持
   - 动态 batch 处理

2. **模型压缩**
   - 通道剪枝 (Channel Pruning)
   - INT8 量化
   - 知识蒸馏

3. **多尺度改进**
   - 完善 FPN 实现
   - 添加特征金字塔融合
   - 支持多分辨率输入

#### 6.3.3 长期改进 (低优先级)

1. **架构升级**
   - 迁移到 Transformer-based 架构 (如 DETR)
   - 引入时序建模 (LSTM/GRU 或 Transformer)
   - 多模态融合 (结合视觉传感器)

2. **训练增强**
   - 对抗训练提升模态转换质量
   - 自监督预训练
   - 域适应 (Domain Adaptation)

### 6.4 测试覆盖分析

| 测试文件 | 测试用例数 | 覆盖范围 |
|----------|-----------|----------|
| `test_modality_translation.py` | 16 | 初始化、前向传播、损失计算、梯度流、状态保存/加载 |
| `test_densepose_head.py` | 18 | 架构验证、输出形状、损失函数、FPN、置信度、后处理 |
| `test_inference_pipeline.py` | 12 | 端到端流程、性能基准、边界情况、内存效率 |

**测试覆盖率**: 单元测试覆盖主要功能路径，但缺少：
- 大规模数据压力测试
- 长时间运行稳定性测试
- 多 GPU 分布式训练测试

---

## 7. 附录

### 7.1 术语表

| 术语 | 解释 |
|------|------|
| CSI | Channel State Information，信道状态信息，WiFi 物理层数据 |
| DensePose | Facebook Research 提出的密集人体姿态估计方法 |
| UV 坐标 | 人体表面的二维参数化坐标 (U, V) |
| FPN | Feature Pyramid Network，特征金字塔网络 |
| Modality Translation | 跨模态转换，此处指 CSI 到视觉特征的映射 |

### 7.2 参考链接

- DensePose 论文: https://arxiv.org/abs/1802.00434
- PyTorch 文档: https://pytorch.org/docs/stable/

---

*文档结束*
