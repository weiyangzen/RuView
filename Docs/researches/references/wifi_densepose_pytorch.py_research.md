# WiFi DensePose PyTorch 完整实现研究文档

## 场景与职责

`wifi_densepose_pytorch.py` 是 WiFi DensePose 项目的完整 PyTorch 实现，提供了生产级的深度学习模型代码。该文件服务于以下场景：

1. **生产部署**：提供可直接训练和推理的完整神经网络实现
2. **研究复现**：完整复现论文 "DensePose From WiFi" 的算法
3. **算法开发**：作为进一步研究和改进的基础代码
4. **教学参考**：展示如何用 PyTorch 实现复杂的跨模态感知系统

该文件是整个项目的核心实现，包含 CSI 处理、模态转换、DensePose 预测、关键点检测等完整模块。

## 功能点目的

### 1. CSI 相位处理器 (`CSIPhaseProcessor`)
- **目的**：PyTorch 张量版本的 CSI 相位预处理
- **改进点**：
  - 支持 GPU 加速（CUDA）
  - 批处理支持
  - 自动梯度追踪
- **处理流程**：解缠绕 → 滤波 → 线性拟合

### 2. 模态转换网络 (`ModalityTranslationNetwork`)
- **目的**：将 CSI 张量转换为图像特征图
- **架构**：
  - 双分支编码器（幅度 + 相位）
  - 特征融合 MLP
  - 空间卷积 + 转置卷积上采样
- **增强**：BatchNorm、Dropout 正则化

### 3. DensePose 头 (`DensePoseHead`)
- **目的**：预测人体部位标签和 UV 坐标
- **架构**：
  - 共享卷积层提取特征
  - 部位分类分支（25 类：24 部位 + 背景）
  - UV 回归分支（U 和 V 各 24 通道）
- **输出尺寸**：112×112

### 4. 关键点头 (`KeypointHead`)
- **目的**：预测人体关键点热力图
- **架构**：4 层卷积 + 上采样
- **输出**：17 个关键点的 56×56 热力图

### 5. WiFi DensePose RCNN (`WiFiDensePoseRCNN`)
- **目的**：整合所有模块的端到端网络
- **处理流程**：
  1. CSI 相位清洗
  2. 模态转换（CSI → 图像）
  3. 主干特征提取
  4. DensePose 预测
  5. 关键点预测

### 6. 损失函数 (`WiFiDensePoseLoss`)
- **目的**：多任务联合训练
- **损失组合**：
  - DensePose：部位分类（CrossEntropy）+ UV 回归（SmoothL1）
  - 关键点：MSE Loss
  - 迁移学习：MSE Loss（可选）
- **权重**：lambda_dp=0.6, lambda_kp=0.3, lambda_tr=0.1

### 7. 训练器 (`WiFiDensePoseTrainer`)
- **目的**：封装训练流程
- **功能**：
  - 自动设备检测（CUDA/CPU）
  - Adam 优化器
  - 多步学习率调度
  - 模型保存/加载

## 具体技术实现

### CSI 相位处理器（PyTorch 版）

```python
class CSIPhaseProcessor:
    def __init__(self, num_subcarriers: int = 30):
        self.num_subcarriers = num_subcarriers
    
    def unwrap_phase(self, phase_data: torch.Tensor) -> torch.Tensor:
        """PyTorch 相位解缠绕"""
        unwrapped = phase_data.clone()
        
        # 处理 5 个样本组
        for sample_group in range(5):
            start_idx = sample_group * 30
            end_idx = start_idx + 30
            
            for i in range(start_idx + 1, end_idx):
                diff = unwrapped[:, i] - unwrapped[:, i-1]
                
                # PyTorch where 操作
                unwrapped[:, i] = torch.where(
                    diff > math.pi,
                    unwrapped[:, i-1] + diff - 2*math.pi,
                    unwrapped[:, i]
                )
                unwrapped[:, i] = torch.where(
                    diff < -math.pi,
                    unwrapped[:, i-1] + diff + 2*math.pi,
                    unwrapped[:, i]
                )
        
        return unwrapped
    
    def linear_fitting(self, phase_data: torch.Tensor) -> torch.Tensor:
        """PyTorch 线性拟合"""
        fitted_data = phase_data.clone()
        F = self.num_subcarriers
        
        for sample_group in range(5):
            start_idx = sample_group * 30
            end_idx = start_idx + 30
            
            for batch_idx in range(phase_data.shape[0]):
                for tx in range(phase_data.shape[2]):
                    for rx in range(phase_data.shape[3]):
                        phase_seq = phase_data[batch_idx, start_idx:end_idx, tx, rx]
                        
                        if len(phase_seq) > 1:
                            alpha1 = (phase_seq[-1] - phase_seq[0]) / (2 * math.pi * F)
                            alpha0 = torch.mean(phase_seq)
                            
                            frequencies = torch.arange(1, len(phase_seq) + 1, 
                                                      dtype=phase_seq.dtype, 
                                                      device=phase_seq.device)
                            linear_trend = alpha1 * frequencies + alpha0
                            fitted_data[batch_idx, start_idx:end_idx, tx, rx] = phase_seq - linear_trend
        
        return fitted_data
```

### 模态转换网络（完整版）

```python
class ModalityTranslationNetwork(nn.Module):
    def __init__(self, input_dim=1350, hidden_dim=512, output_height=720, output_width=1280):
        super().__init__()
        
        # 幅度编码器（带 BatchNorm 和 Dropout）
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
        
        # 相位编码器
        self.phase_encoder = nn.Sequential(
            nn.Linear(input_dim, hidden_dim),
            nn.ReLU(),
            nn.Dropout(0.2),
            nn.Linear(hidden_dim, hidden_dim//2),
            nn.ReLU(),
            nn.Dropout(0.2),
            nn.Linear(hidden_dim//2, hidden_dim//4),
            nn.ReLU()
        )
        
        # 融合 MLP
        self.fusion_mlp = nn.Sequential(
            nn.Linear(hidden_dim//2, hidden_dim//4),
            nn.ReLU(),
            nn.Dropout(0.2),
            nn.Linear(hidden_dim//4, 24*24),
            nn.ReLU()
        )
        
        # 空间卷积（带 BatchNorm）
        self.spatial_conv = nn.Sequential(
            nn.Conv2d(1, 64, kernel_size=3, padding=1),
            nn.BatchNorm2d(64),
            nn.ReLU(),
            nn.Conv2d(64, 128, kernel_size=3, padding=1),
            nn.BatchNorm2d(128),
            nn.ReLU(),
            nn.AdaptiveAvgPool2d((6, 6))
        )
        
        # 上采样（带 BatchNorm）
        self.upsample = nn.Sequential(
            nn.ConvTranspose2d(128, 64, kernel_size=4, stride=2, padding=1),
            nn.BatchNorm2d(64),
            nn.ReLU(),
            nn.ConvTranspose2d(64, 32, kernel_size=4, stride=2, padding=1),
            nn.BatchNorm2d(32),
            nn.ReLU(),
            nn.ConvTranspose2d(32, 16, kernel_size=4, stride=2, padding=1),
            nn.BatchNorm2d(16),
            nn.ReLU(),
            nn.ConvTranspose2d(16, 8, kernel_size=4, stride=2, padding=1),
            nn.BatchNorm2d(8),
            nn.ReLU(),
        )
        
        # 最终卷积
        self.final_conv = nn.Conv2d(8, 3, kernel_size=1)
    
    def forward(self, amplitude_tensor, phase_tensor):
        batch_size = amplitude_tensor.shape[0]
        
        # 展平
        amplitude_flat = amplitude_tensor.view(batch_size, -1)
        phase_flat = phase_tensor.view(batch_size, -1)
        
        # 编码
        amp_features = self.amplitude_encoder(amplitude_flat)
        phase_features = self.phase_encoder(phase_flat)
        
        # 融合
        fused_features = torch.cat([amp_features, phase_features], dim=1)
        spatial_features = self.fusion_mlp(fused_features)
        
        # 重塑并卷积
        spatial_map = spatial_features.view(batch_size, 1, 24, 24)
        conv_features = self.spatial_conv(spatial_map)
        
        # 上采样
        upsampled = self.upsample(conv_features)
        final_features = self.final_conv(upsampled)
        
        # 插值到目标尺寸
        output = F.interpolate(final_features, 
                              size=(self.output_height, self.output_width),
                              mode='bilinear', align_corners=False)
        
        return output
```

### DensePose 头

```python
class DensePoseHead(nn.Module):
    def __init__(self, input_channels=256, num_parts=24, output_size=(112, 112)):
        super().__init__()
        self.num_parts = num_parts
        self.output_size = output_size
        
        # 共享卷积
        self.shared_conv = nn.Sequential(
            nn.Conv2d(input_channels, 512, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.Conv2d(512, 512, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.Conv2d(512, 512, kernel_size=3, padding=1),
            nn.ReLU(),
        )
        
        # 部位分类（25 类：24 部位 + 背景）
        self.part_classifier = nn.Conv2d(512, num_parts + 1, kernel_size=1)
        
        # UV 回归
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

### 关键点头

```python
class KeypointHead(nn.Module):
    def __init__(self, input_channels=256, num_keypoints=17, output_size=(56, 56)):
        super().__init__()
        self.num_keypoints = num_keypoints
        self.output_size = output_size
        
        self.conv_layers = nn.Sequential(
            nn.Conv2d(input_channels, 512, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.Conv2d(512, 512, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.Conv2d(512, 512, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.Conv2d(512, num_keypoints, kernel_size=1)
        )
    
    def forward(self, x):
        heatmaps = self.conv_layers(x)
        heatmaps = F.interpolate(heatmaps, size=self.output_size,
                                mode='bilinear', align_corners=False)
        return heatmaps
```

### 完整 WiFi DensePose RCNN

```python
class WiFiDensePoseRCNN(nn.Module):
    def __init__(self):
        super().__init__()
        
        # CSI 处理
        self.phase_processor = CSIPhaseProcessor()
        
        # 模态转换
        self.modality_translation = ModalityTranslationNetwork()
        
        # 简化主干（实际使用 ResNet-FPN）
        self.backbone = nn.Sequential(
            nn.Conv2d(3, 64, kernel_size=7, stride=2, padding=3),
            nn.BatchNorm2d(64),
            nn.ReLU(),
            nn.MaxPool2d(kernel_size=3, stride=2, padding=1),
            nn.Conv2d(64, 128, kernel_size=3, padding=1),
            nn.BatchNorm2d(128),
            nn.ReLU(),
            nn.Conv2d(128, 256, kernel_size=3, padding=1),
            nn.BatchNorm2d(256),
            nn.ReLU(),
        )
        
        # 预测头
        self.densepose_head = DensePoseHead(input_channels=256)
        self.keypoint_head = KeypointHead(input_channels=256)
        self.global_pool = nn.AdaptiveAvgPool2d((7, 7))
    
    def forward(self, amplitude_data, phase_data):
        batch_size = amplitude_data.shape[0]
        
        # 1. CSI 相位清洗
        sanitized_phase = self.phase_processor.sanitize_phase(phase_data)
        
        # 2. 模态转换
        spatial_features = self.modality_translation(amplitude_data, sanitized_phase)
        
        # 3. 主干特征
        backbone_features = self.backbone(spatial_features)
        
        # 4. 全局池化
        pooled_features = self.global_pool(backbone_features)
        
        # 5. 预测
        densepose_output = self.densepose_head(pooled_features)
        keypoint_heatmaps = self.keypoint_head(pooled_features)
        
        return {
            'spatial_features': spatial_features,
            'densepose': densepose_output,
            'keypoints': keypoint_heatmaps
        }
```

### 损失函数

```python
class WiFiDensePoseLoss(nn.Module):
    def __init__(self, lambda_dp=0.6, lambda_kp=0.3, lambda_tr=0.1):
        super().__init__()
        self.lambda_dp = lambda_dp
        self.lambda_kp = lambda_kp
        self.lambda_tr = lambda_tr
        
        self.cross_entropy = nn.CrossEntropyLoss()
        self.mse_loss = nn.MSELoss()
        self.smooth_l1 = nn.SmoothL1Loss()
    
    def forward(self, predictions, targets, teacher_features=None):
        total_loss = 0.0
        loss_dict = {}
        
        # DensePose 损失
        if 'densepose' in predictions and 'densepose' in targets:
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
            loss_dict['densepose'] = dp_loss
        
        # 关键点损失
        if 'keypoints' in predictions and 'keypoints' in targets:
            kp_loss = self.mse_loss(predictions['keypoints'], targets['keypoints'])
            total_loss += self.lambda_kp * kp_loss
            loss_dict['keypoint'] = kp_loss
        
        # 迁移学习损失
        if teacher_features is not None and 'backbone_features' in predictions:
            tr_loss = self.mse_loss(predictions['backbone_features'], teacher_features)
            total_loss += self.lambda_tr * tr_loss
            loss_dict['transfer'] = tr_loss
        
        loss_dict['total'] = total_loss
        return total_loss, loss_dict
```

### 训练器

```python
class WiFiDensePoseTrainer:
    def __init__(self, model, device='cuda' if torch.cuda.is_available() else 'cpu'):
        self.model = model.to(device)
        self.device = device
        self.criterion = WiFiDensePoseLoss()
        self.optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)
        self.scheduler = torch.optim.lr_scheduler.MultiStepLR(
            self.optimizer, milestones=[48000, 96000], gamma=0.1
        )
    
    def train_step(self, amplitude_data, phase_data, targets):
        self.model.train()
        self.optimizer.zero_grad()
        
        # 前向传播
        outputs = self.model(amplitude_data, phase_data)
        
        # 计算损失
        loss, loss_dict = self.criterion(outputs, targets)
        
        # 反向传播
        loss.backward()
        self.optimizer.step()
        self.scheduler.step()
        
        return loss.item(), loss_dict
    
    def save_model(self, path):
        torch.save({
            'model_state_dict': self.model.state_dict(),
            'optimizer_state_dict': self.optimizer.state_dict(),
        }, path)
    
    def load_model(self, path):
        checkpoint = torch.load(path, map_location=self.device, weights_only=True)
        self.model.load_state_dict(checkpoint['model_state_dict'])
        self.optimizer.load_state_dict(checkpoint['optimizer_state_dict'])
```

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/references/wifi_densepose_pytorch.py` - 完整 PyTorch 实现

### 相关 NumPy 原型文件
- `/home/sansha/Github/RuView/references/script.py` - CSI 处理器原型
- `/home/sansha/Github/RuView/references/script_2.py` - 模态转换网络原型
- `/home/sansha/Github/RuView/references/script_5.py` - 完整 NumPy 系统
- `/home/sansha/Github/RuView/references/script_6.py` - DensePose-RCNN 原型

### 调用关系
```
WiFiDensePoseRCNN
├── CSIPhaseProcessor.sanitize_phase()
├── ModalityTranslationNetwork.forward()
├── backbone (ResNet)
├── DensePoseHead.forward()
└── KeypointHead.forward()
```

## 依赖与外部交互

### Python 依赖
| 包名 | 用途 |
|------|------|
| `torch` | 深度学习框架 |
| `torch.nn` | 神经网络层 |
| `torch.nn.functional` | 函数式操作 |
| `numpy` | 数值计算 |
| `math` | 数学函数 |
| `typing` | 类型注解 |

### 外部依赖
```python
import torch
import torch.nn as nn
import torch.nn.functional as F
import numpy as np
import math
from typing import Dict, List, Tuple, Optional
from collections import OrderedDict
```

### 输入输出规格

**输入**：
```python
# CSI 幅度
amplitude_data: torch.Tensor  # shape: (batch, 150, 3, 3)
# CSI 相位
phase_data: torch.Tensor      # shape: (batch, 150, 3, 3)
```

**输出**：
```python
{
    'spatial_features': torch.Tensor,  # (batch, 3, 720, 1280)
    'densepose': {
        'part_logits': torch.Tensor,   # (batch, 25, 112, 112)
        'u_coords': torch.Tensor,      # (batch, 24, 112, 112)
        'v_coords': torch.Tensor       # (batch, 24, 112, 112)
    },
    'keypoints': torch.Tensor          # (batch, 17, 56, 56)
}
```

## 风险、边界与改进建议

### 当前限制与风险

1. **简化主干网络**
   - 使用简单卷积替代 ResNet-FPN
   - **风险**：特征提取能力有限
   - **边界**：实际部署应使用预训练 ResNet

2. **无区域提议**
   - 缺少 RPN 模块
   - **风险**：无法处理多目标检测
   - **边界**：假设单目标或已知 ROI

3. **固定输入尺寸**
   - 输出分辨率固定为 720×1280
   - **风险**：无法适应不同分辨率输入
   - **边界**：需要预处理调整尺寸

4. **训练稳定性**
   - 多任务损失可能难以平衡
   - **风险**：某些任务可能主导梯度
   - **边界**：需要仔细调整损失权重

### 改进建议

#### 短期优化
1. **预训练主干**
   ```python
   import torchvision.models as models
   
   class ResNetFPNBackbone(nn.Module):
       def __init__(self):
           resnet = models.resnet50(pretrained=True)
           # 提取各层特征构建 FPN
   ```

2. **动态输入尺寸**
   ```python
   def forward(self, amplitude, phase, target_size=None):
       if target_size is None:
           target_size = (720, 1280)
       # 使用 target_size 进行插值
   ```

3. **梯度裁剪**
   ```python
   def train_step(self, ...):
       loss.backward()
       torch.nn.utils.clip_grad_norm_(self.model.parameters(), max_norm=1.0)
       self.optimizer.step()
   ```

#### 中期改进
1. **添加 RPN**
   ```python
   class RegionProposalNetwork(nn.Module):
       def __init__(self, in_channels, num_anchors):
           self.conv = nn.Conv2d(in_channels, in_channels, 3, padding=1)
           self.cls_logits = nn.Conv2d(in_channels, num_anchors, 1)
           self.bbox_pred = nn.Conv2d(in_channels, num_anchors * 4, 1)
   ```

2. **ROI Align**
   ```python
   from torchvision.ops import roi_align
   
   class ROIPooler(nn.Module):
       def forward(self, features, proposals):
           return roi_align(features, proposals, output_size=(7, 7))
   ```

3. **混合精度训练**
   ```python
   from torch.cuda.amp import autocast, GradScaler
   
   scaler = GradScaler()
   
   with autocast():
       outputs = model(amplitude, phase)
       loss, _ = criterion(outputs, targets)
   ```

#### 长期规划
1. **模型导出**
   ```python
   def export_to_onnx(model, dummy_input, output_path):
       torch.onnx.export(model, dummy_input, output_path,
                        input_names=['amplitude', 'phase'],
                        output_names=['densepose', 'keypoints'])
   ```

2. **TensorRT 优化**
   ```python
   import torch_tensorrt
   
   trt_model = torch_tensorrt.compile(model, 
                                      inputs=[amplitude_example, phase_example],
                                      enabled_precisions={torch.float16})
   ```

3. **分布式训练**
   ```python
   import torch.distributed as dist
   from torch.nn.parallel import DistributedDataParallel
   
   model = DistributedDataParallel(model)
   ```

---

**文档版本**: 1.0  
**研究日期**: 2026-04-05  
**文件大小**: 18,136 bytes  
**代码行数**: 489 lines
