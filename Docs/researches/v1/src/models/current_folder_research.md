# v1/src/models 深度研究文档

> **研究范围**: `v1/src/models/` 目录下的神经网络模型实现
> **研究时间**: 2026-04-05
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/models/` 是 WiFi-DensePose 系统的**核心神经网络模型层**，负责实现从 CSI (Channel State Information) 数据到人体姿态估计的深度学习推理 pipeline。该模块处于系统架构的"智能核心"位置，承接特征提取层的输出，输出可用于业务层的人体姿态预测结果。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **模态转换** | 将 WiFi CSI 数据（射频信号）转换为视觉特征空间表示 |
| **姿态估计** | 基于 DensePose 架构预测人体部位分割和 UV 坐标 |
| **多任务学习** | 同时输出人体部位分类和密集姿态坐标回归 |
| **可配置架构** | 支持 FPN、注意力机制、不同归一化/激活函数的可插拔配置 |

### 1.3 在系统中的位置

```
硬件层 (ESP32/路由器 CSI 采集)
    ↓
CSI 提取层 (v1/src/hardware/csi_extractor.py)
    ↓
CSI 处理层 (v1/src/core/csi_processor.py)
    ↓
相位清洗层 (v1/src/core/phase_sanitizer.py)
    ↓
【模型层】v1/src/models/  ← 当前研究目标
    ├─ ModalityTranslationNetwork: CSI → 视觉特征
    └─ DensePoseHead: 视觉特征 → 姿态估计
    ↓
服务层 (v1/src/services/pose_service.py)
    ↓
API 层 (v1/src/api/routers/pose.py)
```

---

## 2. 功能点目的

### 2.1 ModalityTranslationNetwork - 模态转换网络

**目的**: 解决 WiFi 信号与视觉图像之间的**跨模态映射问题**。CSI 数据是射频域的复数矩阵，而 DensePose 需要类似图像的特征表示。该网络作为"翻译器"，将 CSI 的时频特征转换为 DensePose 可处理的视觉特征。

**核心功能**:
- **编码器-解码器架构**: 编码器提取 CSI 层次化特征，解码器上采样至视觉特征空间
- **注意力增强**: 可选 MultiheadAttention 机制增强特征表示
- **灵活配置**: 支持 BatchNorm/InstanceNorm/LayerNorm 切换，ReLU/LeakyReLU/GELU 激活函数切换

**输入输出**:
```python
输入: (batch_size, input_channels, height, width)  # CSI 数据，如 (4, 6, 56, 100)
输出: (batch_size, output_channels, height, width)  # 视觉特征，如 (4, 256, 56, 100)
```

### 2.2 DensePoseHead - 密集姿态估计头

**目的**: 实现 Facebook DensePose 论文中的核心思想，在像素级别预测人体部位和 UV 坐标（将人体表面参数化为 2D 平面）。

**核心功能**:
- **双分支结构**: 
  - 分割分支: 预测 24 个人体部位 + 1 背景 = 25 类像素分类
  - UV 回归分支: 预测每个像素的 U、V 坐标（人体表面参数化坐标）
- **FPN 支持**: 可选 Feature Pyramid Network 增强多尺度特征
- **上采样**: 通过 ConvTranspose2d 将低分辨率特征恢复至高分辨率输出

**输入输出**:
```python
输入: (batch_size, input_channels, height, width)  # 视觉特征，如 (4, 256, 56, 56)
输出: {
    'segmentation': (batch_size, 25, H, W),     # 部位分割 logits
    'uv_coordinates': (batch_size, 2, H, W)     # UV 坐标 (已 sigmoid 归一化到 [0,1])
}
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 模态转换网络前向流程

```
输入 CSI 张量
    ↓
[Encoder Layer 1] Conv2d + Norm + Activation + Dropout
    ↓ (stride=1)
[Encoder Layer 2] Conv2d + Norm + Activation + Dropout  
    ↓ (stride=2, 下采样)
[Encoder Layer N] ...
    ↓
[Optional Attention] MultiheadAttention (batch_first=True)
    ↓
[Decoder Layer 1] ConvTranspose2d + Norm + Activation + Dropout
    ↓ (stride=2, 上采样)
[Decoder Layer 2] ConvTranspose2d + Norm + Activation + Dropout
    ↓
[Final Layer] Conv2d + Tanh
    ↓
输出视觉特征张量
```

**关键代码路径** (`v1/src/models/modality_translation.py`):
- 编码器构建: `_build_encoder()` (lines 69-89)
- 解码器构建: `_build_decoder()` (lines 91-122)
- 注意力机制: `_build_attention()` (lines 146-153)
- 前向传播: `forward()` → `encode()` → `decode()` (lines 166-229)

#### 3.1.2 DensePose Head 前向流程

```
输入视觉特征
    ↓
[Optional FPN] 多尺度特征融合
    ↓
[Shared Conv] 共享特征提取层 (多层 Conv+BN+ReLU+Dropout)
    ↓
┌──────────────────┬──────────────────┐
↓                  ↓                  ↓
[Seg Head]      [UV Head]         (并行分支)
Conv+BN+ReLU    Conv+BN+ReLU
    ↓               ↓
ConvTranspose     ConvTranspose  (2x 上采样)
    ↓               ↓
Conv2d(25)      Conv2d(2)       (输出层)
    ↓               ↓
Softmax(隐含)   Sigmoid(显式)
    ↓               ↓
分割 logits     UV 坐标 [0,1]
```

**关键代码路径** (`v1/src/models/densepose_head.py`):
- 共享层构建: `_build_shared_layers()` (lines 79-95)
- 分割头构建: `_build_segmentation_head()` (lines 97-117)
- UV 头构建: `_build_uv_regression_head()` (lines 119-138)
- FPN 构建: `_build_fpn()` (lines 72-77)
- 前向传播: `forward()` (lines 151-184)

### 3.2 数据结构

#### 3.2.1 配置字典结构

**ModalityTranslationNetwork 配置**:
```python
{
    'input_channels': int,      # 必需: 输入通道数 (如 6 = 3天线×2[实部/虚部])
    'hidden_channels': List[int], # 必需: 隐藏层通道列表 (如 [64, 128, 256])
    'output_channels': int,     # 必需: 输出通道数 (如 256)
    'kernel_size': int,         # 可选: 卷积核大小 (默认 3)
    'stride': int,              # 可选: 步幅 (默认 1)
    'padding': int,             # 可选: 填充 (默认 1)
    'dropout_rate': float,      # 可选: Dropout 率 (默认 0.1)
    'activation': str,          # 可选: 'relu'|'leaky_relu'|'gelu' (默认 'relu')
    'normalization': str,       # 可选: 'batch'|'instance'|'layer' (默认 'batch')
    'use_attention': bool,      # 可选: 是否使用注意力 (默认 False)
    'attention_heads': int,     # 可选: 注意力头数 (默认 8)
}
```

**DensePoseHead 配置**:
```python
{
    'input_channels': int,      # 必需: 输入通道数
    'num_body_parts': int,      # 必需: 人体部位数 (如 24)
    'num_uv_coordinates': int,  # 必需: UV 坐标维度 (通常为 2)
    'hidden_channels': List[int], # 可选: 隐藏层通道 (默认 [128, 64])
    'kernel_size': int,         # 可选: 卷积核大小 (默认 3)
    'padding': int,             # 可选: 填充 (默认 1)
    'dropout_rate': float,      # 可选: Dropout 率 (默认 0.1)
    'use_deformable_conv': bool, # 可选: 可变形卷积 (默认 False, 未实现)
    'use_fpn': bool,            # 可选: 是否使用 FPN (默认 False)
    'fpn_levels': List[int],    # 可选: FPN 层级 (默认 [2,3,4,5])
    'output_stride': int,       # 可选: 输出步幅 (默认 4)
}
```

### 3.3 协议与接口

#### 3.3.1 异常类型

```python
# v1/src/models/modality_translation.py
class ModalityTranslationError(Exception):
    """模态转换错误，如输入通道不匹配"""

# v1/src/models/densepose_head.py  
class DensePoseError(Exception):
    """DensePose 头错误，如输入维度验证失败"""
```

#### 3.3.2 公共方法接口

**ModalityTranslationNetwork**:
| 方法 | 签名 | 说明 |
|------|------|------|
| `forward` | `(x: torch.Tensor) -> torch.Tensor` | 前向传播 |
| `encode` | `(x) -> List[torch.Tensor]` | 编码器输出各层特征 |
| `decode` | `(features) -> torch.Tensor` | 解码器重建 |
| `compute_translation_loss` | `(pred, target, loss_type) -> torch.Tensor` | 计算转换损失 |
| `get_feature_statistics` | `(features) -> Dict[str, float]` | 特征统计分析 |
| `get_intermediate_features` | `(x) -> Dict[str, Any]` | 获取中间特征（可视化用） |

**DensePoseHead**:
| 方法 | 签名 | 说明 |
|------|------|------|
| `forward` | `(x) -> Dict[str, torch.Tensor]` | 前向传播，返回分割和 UV |
| `compute_segmentation_loss` | `(pred_logits, target) -> torch.Tensor` | 分割交叉熵损失 |
| `compute_uv_loss` | `(pred_uv, target_uv) -> torch.Tensor` | UV L1 损失 |
| `compute_total_loss` | `(predictions, seg_target, uv_target, ...) -> torch.Tensor` | 联合损失 |
| `get_prediction_confidence` | `(predictions) -> Dict[str, torch.Tensor]` | 预测置信度 |
| `post_process_predictions` | `(predictions) -> Dict[str, torch.Tensor]` | 后处理（argmax 等） |

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 行数 | 核心内容 |
|----------|------|----------|
| `v1/src/models/__init__.py` | 0 | 空文件，仅作为包标记 |
| `v1/src/models/densepose_head.py` | 279 | DensePoseHead 类完整实现 |
| `v1/src/models/modality_translation.py` | 301 | ModalityTranslationNetwork 类完整实现 |

### 4.2 测试文件

| 文件路径 | 行数 | 覆盖内容 |
|----------|------|----------|
| `v1/tests/unit/test_densepose_head.py` | 367 | DensePoseHead 单元测试（21 个测试用例） |
| `v1/tests/unit/test_modality_translation.py` | 293 | ModalityTranslationNetwork 单元测试（20 个测试用例） |
| `v1/tests/integration/test_inference_pipeline.py` | 459 | 端到端推理 pipeline 集成测试 |

### 4.3 调用方文件

| 文件路径 | 引用行号 | 使用方式 |
|----------|----------|----------|
| `v1/src/services/pose_service.py` | 21-22, 112-128 | 初始化模型，执行推理 |
| `v1/src/config/settings.py` | - | 提供 pose_model_path 等配置 |
| `v1/src/config/domains.py` | 271-275 | 默认 DensePose 模型配置 |

### 4.4 关键代码片段

**DensePoseHead 权重初始化** (`v1/src/models/densepose_head.py:140-149`):
```python
def _initialize_weights(self):
    for m in self.modules():
        if isinstance(m, nn.Conv2d):
            nn.init.kaiming_normal_(m.weight, mode='fan_out', nonlinearity='relu')
            if m.bias is not None:
                nn.init.constant_(m.bias, 0)
        elif isinstance(m, nn.BatchNorm2d):
            nn.init.constant_(m.weight, 1)
            nn.init.constant_(m.bias, 0)
```

**ModalityTranslationNetwork 注意力机制** (`v1/src/models/modality_translation.py:217-223`):
```python
if self.use_attention:
    batch_size, channels, height, width = current.shape
    # Reshape for attention: (batch, seq_len, embed_dim)
    current_flat = current.view(batch_size, channels, -1).transpose(1, 2)
    attended, _ = self.attention(current_flat, current_flat, current_flat)
    current = attended.transpose(1, 2).view(batch_size, channels, height, width)
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```python
# PyTorch 核心
import torch
import torch.nn as nn
import torch.nn.functional as F

# 类型注解
from typing import Dict, Any, Tuple, List
```

### 5.2 内部依赖

```
v1/src/models/
    └─ 无内部依赖（独立模块）

v1/src/services/pose_service.py (调用方)
    ├─ from src.models.densepose_head import DensePoseHead
    ├─ from src.models.modality_translation import ModalityTranslationNetwork
    └─ 依赖 src.config.settings, src.config.domains
    └─ 依赖 src.core.csi_processor, src.core.phase_sanitizer
```

### 5.3 配置依赖

**Settings 相关配置** (`v1/src/config/settings.py`):
- `pose_model_path`: 模型权重加载路径
- `pose_confidence_threshold`: 置信度阈值 (默认 0.5)
- `pose_processing_batch_size`: 批处理大小 (默认 32)
- `pose_max_persons`: 最大检测人数 (默认 10)
- `mock_pose_data`: 是否使用模拟数据 (开发模式)

**DomainConfig 相关配置** (`v1/src/config/domains.py`):
- `pose_models`: 模型配置字典，包含 `densepose_rcnn_R_50_FPN_s1x` 默认配置

### 5.4 数据流交互

```
CSI 数据 (numpy array)
    ↓ (由 pose_service.py 转换)
torch.Tensor (batch_size, channels, height, width)
    ↓
ModalityTranslationNetwork.forward()
    ↓
视觉特征 torch.Tensor (batch_size, 256, H, W)
    ↓
DensePoseHead.forward()
    ↓
{
    'segmentation': torch.Tensor (batch_size, 25, H, W),
    'uv_coordinates': torch.Tensor (batch_size, 2, H, W)
}
    ↓
pose_service.py _parse_pose_outputs()
    ↓
姿态检测结果 List[Dict[str, Any]]
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 具体风险 | 影响 | 代码位置 |
|----------|----------|------|----------|
| **未实现功能** | `use_deformable_conv` 配置项存在但**未实现**可变形卷积 | 配置误导，功能缺失 | `densepose_head.py:35` |
| **FPN 简化** | FPN 仅实现单层处理 (`level_2`)，非完整 FPN | 多尺度特征融合能力受限 | `densepose_head.py:167-169` |
| **硬编码参数** | pose_service.py 中模型配置硬编码，未从 settings 读取 | 配置不灵活 | `pose_service.py:122-127` |
| **输入验证** | 仅验证通道数，未验证空间尺寸 | 潜在运行时错误 | `densepose_head.py:163-164` |

### 6.2 边界条件

| 边界条件 | 行为 | 测试覆盖 |
|----------|------|----------|
| 输入通道不匹配 | 抛出 `DensePoseError` / `ModalityTranslationError` | ✅ 已覆盖 |
| 空配置字段 | 抛出 `ValueError` | ✅ 已覆盖 |
| 零/负值配置 | 抛出 `ValueError` | ✅ 已覆盖 |
| 不同输入尺寸 | 自动适应，输出尺寸与输入成比例 | ✅ 已覆盖 |
| batch_size=1 | 支持单样本推理 | ✅ 已覆盖 |
| eval/training 模式 | Dropout 行为差异 | ✅ 已覆盖 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **移除或实现 `use_deformable_conv`**
   - 当前代码中该配置项被读取但从未使用
   - 建议: 实现可变形卷积或移除该配置项避免误导

2. **完善 FPN 实现**
   - 当前仅使用单层 (`level_2`)，应实现完整的多尺度融合
   - 建议: 参考 Detectron2 FPN 实现，添加自顶向下和横向连接

3. **配置外部化**
   - `pose_service.py` 中硬编码的模型配置应移至 `settings.py` 或配置文件
   - 建议: 添加 `model_config` 配置项，支持从 YAML/JSON 加载

#### 6.3.2 中优先级

4. **添加模型权重加载/保存**
   - 当前 `pose_service.py` 中模型权重加载被注释掉
   - 建议: 实现完整的模型加载逻辑，支持断点续训

5. **优化注意力机制位置**
   - 当前注意力在解码器开始处，可考虑在编码器末端添加
   - 建议: 实验不同注意力位置对性能的影响

6. **添加模型量化支持**
   - 为边缘部署添加 INT8 量化支持
   - 建议: 使用 PyTorch 量化 API 添加 `quantize()` 方法

#### 6.3.3 低优先级

7. **添加 ONNX 导出支持**
   - 便于部署到不同推理框架
   - 建议: 添加 `export_onnx()` 方法

8. **支持动态输入尺寸**
   - 当前架构支持但需显式验证
   - 建议: 添加 `supports_dynamic_input` 属性

### 6.4 测试覆盖分析

| 测试文件 | 测试数 | 覆盖率评估 |
|----------|--------|------------|
| `test_densepose_head.py` | 21 | 高：初始化、前向、损失、置信度、后处理、训练/评估模式、梯度、保存/加载 |
| `test_modality_translation.py` | 20 | 高：初始化、前向、编解码、注意力、损失、统计、特征可视化 |
| `test_inference_pipeline.py` | 10+ | 高：端到端 pipeline、性能基准、边缘 case、内存效率 |

**测试缺口**:
- 缺乏多 GPU 训练测试
- 缺乏混合精度训练测试
- 缺乏长时间运行稳定性测试

---

## 7. 附录

### 7.1 术语表

| 术语 | 说明 |
|------|------|
| CSI | Channel State Information，信道状态信息，WiFi 物理层测量数据 |
| DensePose | Facebook Research 提出的密集人体姿态估计方法 |
| UV 坐标 | 人体表面参数化坐标，将 3D 人体表面映射到 2D 平面 |
| FPN | Feature Pyramid Network，特征金字塔网络，用于多尺度特征融合 |
| 模态转换 | 将一种数据表示（如 CSI）转换为另一种（如视觉特征） |

### 7.2 参考文档

- DensePose 论文: https://arxiv.org/abs/1802.00434
- PyTorch nn.Module 文档: https://pytorch.org/docs/stable/nn.html
- 项目配置: `v1/src/config/settings.py`, `v1/src/config/domains.py`
