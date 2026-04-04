# WiFi DensePose DensePose-RCNN 架构研究文档

## 场景与职责

`script_6.py` 是 WiFi DensePose 项目的 DensePose-RCNN 架构 NumPy 模拟实现，提供了人体姿态估计核心网络的纯 Python 原型。该文件服务于以下场景：

1. **DensePose 架构理解**：帮助理解 DensePose-RCNN 的网络结构和数据流
2. **算法原型验证**：在实现 PyTorch 版本前验证网络设计
3. **教学演示**：作为计算机视觉和姿态估计的教学材料
4. **模块测试**：独立测试 DensePose 模块的功能

该文件实现了完整的 DensePose-RCNN 流水线，包括主干网络、区域提议、ROI 对齐、DensePose 头和关键点头。

## 功能点目的

### 1. ResNet-FPN 主干网络 (`ResNetFPN`)
- **目的**：提取多尺度图像特征
- **输出**：P2-P5 四级特征金字塔
- **模拟方式**：随机生成符合尺寸要求的特征图

### 2. 区域提议网络 (`RegionProposalNetwork`)
- **目的**：生成候选目标区域
- **参数**：
  - Anchor scales: [8, 16, 32]
  - Anchor ratios: [0.5, 1, 2]
- **输出**：带置信度的边界框提议

### 3. ROI 对齐 (`ROIAlign`)
- **目的**：从特征图中提取固定大小的 ROI 特征
- **输出尺寸**：7×7
- **模拟方式**：为每个提议随机生成特征

### 4. DensePose 头 (`DensePoseHead`)
- **目的**：预测人体部位标签和 UV 坐标
- **输出**：
  - 部位分类（24 个部位 + 背景）
  - U 坐标映射
  - V 坐标映射
- **输出尺寸**：112×112

### 5. 关键点头 (`KeypointHead`)
- **目的**：预测人体关键点位置
- **输出**：17 个关键点的热力图
- **输出尺寸**：56×56

### 6. 完整 DensePose-RCNN (`DensePoseRCNN`)
- **目的**：整合所有模块的端到端网络
- **处理流程**：主干特征提取 → 区域提议生成 → ROI 特征提取 → DensePose 预测 → 关键点预测

## 具体技术实现

### 网络架构详情

```python
class ResNetFPN:
    """模拟 ResNet-FPN 主干网络"""
    def __init__(self, input_channels=3, output_channels=256):
        self.input_channels = input_channels
        self.output_channels = output_channels
    
    def extract_features(self, input_tensor):
        """提取多尺度特征"""
        input_shape = input_tensor.shape
        
        # 模拟 FPN 输出（P2-P5）
        P2 = np.random.rand(input_shape[0], 256, input_shape[1]//4, input_shape[2]//4)
        P3 = np.random.rand(input_shape[0], 256, input_shape[1]//8, input_shape[2]//8)
        P4 = np.random.rand(input_shape[0], 256, input_shape[1]//16, input_shape[2]//16)
        P5 = np.random.rand(input_shape[0], 256, input_shape[1]//32, input_shape[2]//32)
        
        return {'P2': P2, 'P3': P3, 'P4': P4, 'P5': P5}
```

```python
class RegionProposalNetwork:
    """模拟区域提议网络"""
    def __init__(self, feature_channels=256, 
                 anchor_scales=[8, 16, 32], 
                 anchor_ratios=[0.5, 1, 2]):
        self.feature_channels = feature_channels
        self.anchor_scales = anchor_scales
        self.anchor_ratios = anchor_ratios
    
    def propose_regions(self, feature_maps, num_proposals=100):
        """生成区域提议"""
        proposals = []
        
        for i in range(num_proposals):
            # 随机边界框 [x, y, w, h]
            x = np.random.uniform(0, 1)
            y = np.random.uniform(0, 1)
            w = np.random.uniform(0.05, 0.3)
            h = np.random.uniform(0.1, 0.5)
            
            # Beta 分布偏向高置信度
            confidence = np.random.beta(5, 2)
            
            proposals.append({
                'bbox': [x, y, w, h],
                'confidence': confidence
            })
        
        # 按置信度排序
        proposals.sort(key=lambda x: x['confidence'], reverse=True)
        return proposals
```

```python
class DensePoseHead:
    """DensePose 预测头"""
    def __init__(self, input_channels=256, num_parts=24, output_size=(112, 112)):
        self.input_channels = input_channels
        self.num_parts = num_parts
        self.output_size = output_size
    
    def predict(self, roi_features):
        """预测部位和 UV 坐标"""
        batch_size = roi_features.shape[0]
        
        # 部位分类（24 部位 + 背景）
        part_pred = np.random.rand(batch_size, 25, 112, 112)
        part_pred = np.exp(part_pred) / np.sum(np.exp(part_pred), axis=1, keepdims=True)
        
        # UV 坐标（每个部位）
        u_pred = np.random.rand(batch_size, 24, 112, 112)
        v_pred = np.random.rand(batch_size, 24, 112, 112)
        
        return {'part_pred': part_pred, 'u_pred': u_pred, 'v_pred': v_pred}
```

```python
class KeypointHead:
    """关键点预测头"""
    def __init__(self, input_channels=256, num_keypoints=17, output_size=(56, 56)):
        self.input_channels = input_channels
        self.num_keypoints = num_keypoints
        self.output_size = output_size
    
    def predict(self, roi_features):
        """预测关键点热力图"""
        batch_size = roi_features.shape[0]
        
        # 生成热力图
        keypoint_heatmaps = np.random.rand(batch_size, 17, 56, 56)
        
        # Softmax 归一化
        keypoint_heatmaps = np.exp(keypoint_heatmaps) / np.sum(
            np.exp(keypoint_heatmaps), axis=(2, 3), keepdims=True
        )
        
        return keypoint_heatmaps
```

### 完整前向传播

```python
class DensePoseRCNN:
    """完整 DensePose-RCNN 网络"""
    def __init__(self):
        self.backbone = ResNetFPN(input_channels=3, output_channels=256)
        self.rpn = RegionProposalNetwork()
        self.roi_align = ROIAlign(output_size=(7, 7))
        self.densepose_head = DensePoseHead()
        self.keypoint_head = KeypointHead()
    
    def forward(self, input_tensor):
        # 1. 主干特征提取
        feature_maps = self.backbone.extract_features(input_tensor)
        
        # 2. 生成区域提议
        proposals = self.rpn.propose_regions(feature_maps)
        
        # 3. 保留 top-K 提议
        top_proposals = proposals[:10]
        
        # 4. ROI 特征提取
        roi_features = self.roi_align.extract_features(feature_maps, top_proposals)
        
        # 5. DensePose 预测
        densepose_outputs = self.densepose_head.predict(roi_features)
        
        # 6. 关键点预测
        keypoint_heatmaps = self.keypoint_head.predict(roi_features)
        
        # 7. 后处理结果
        results = []
        for i, proposal in enumerate(top_proposals):
            # 提取部位标签
            part_probs = densepose_outputs['part_pred'][i]
            part_labels = np.argmax(part_probs, axis=0)
            
            # 提取关键点坐标
            keypoints = []
            for k in range(17):
                heatmap = keypoint_heatmaps[i, k]
                max_idx = np.argmax(heatmap)
                y, x = np.unravel_index(max_idx, heatmap.shape)
                confidence = np.max(heatmap)
                keypoints.append([x, y, confidence])
            
            results.append({
                'bbox': proposal['bbox'],
                'confidence': proposal['confidence'],
                'part_labels': part_labels,
                'u_coords': densepose_outputs['u_pred'][i],
                'v_coords': densepose_outputs['v_pred'][i],
                'keypoints': keypoints
            })
        
        return results
```

### DensePose UV 映射说明

DensePose 将人体表面参数化为 24 个部位，每个部位有独立的 UV 坐标系：

| 部位 ID | 部位名称 | UV 范围 |
|---------|----------|---------|
| 0 | 背景 | N/A |
| 1-24 | 身体部位 | U: [0,1], V: [0,1] |

UV 坐标含义：
- **U**: 沿部位的水平坐标
- **V**: 沿部位的垂直坐标
- 组合可唯一确定人体表面的 3D 位置

### COCO 关键点定义（17 个）

| ID | 关键点 | ID | 关键点 |
|----|--------|----|--------|
| 0 | 鼻子 | 9 | 右髋 |
| 1 | 左眼 | 10 | 左膝 |
| 2 | 右眼 | 11 | 右膝 |
| 3 | 左耳 | 12 | 左脚踝 |
| 4 | 右耳 | 13 | 右脚踝 |
| 5 | 左肩 | 14 | 左眼 |
| 6 | 右肩 | 15 | 右眼 |
| 7 | 左肘 | 16 | 左耳 |
| 8 | 右肘 | | |

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/references/script_6.py` - DensePose-RCNN NumPy 实现

### 相关实现文件
- `/home/sansha/Github/RuView/references/wifi_densepose_pytorch.py` - PyTorch 实现
  - `DensePoseHead` 类（第 215-260 行）
  - `KeypointHead` 类（第 262-290 行）
  - `WiFiDensePoseRCNN` 类（第 292-353 行）
- `/home/sansha/Github/RuView/references/script_5.py` - 完整系统（含 DensePose 模拟）

### 调用关系
```
wifi_densepose_pytorch.py:WiFiDensePoseRCNN
    ↓ 包含
DensePoseHead (PyTorch 实现)
KeypointHead (PyTorch 实现)
    ↓ 对应 NumPy 模拟
script_6.py:DensePoseHead
script_6.py:KeypointHead
```

## 依赖与外部交互

### Python 依赖
| 包名 | 用途 |
|------|------|
| `numpy` | 数值计算、随机数生成 |
| `typing` | 类型注解 |
| `collections.OrderedDict` | 有序字典 |

### 外部依赖
```python
import numpy as np
from typing import Dict, List, Tuple, Optional
from collections import OrderedDict
```

### 输入输出规格

**输入**：
```python
input_tensor: np.ndarray  # shape: (batch, 3, 720, 1280)
# 3 通道 RGB 图像，720p 分辨率
```

**输出**：
```python
[
    {
        'bbox': [x, y, w, h],           # 归一化边界框
        'confidence': float,             # 检测置信度
        'part_labels': np.ndarray,       # shape: (112, 112)，部位标签
        'u_coords': np.ndarray,          # shape: (24, 112, 112)，U 坐标
        'v_coords': np.ndarray,          # shape: (24, 112, 112)，V 坐标
        'keypoints': [[x, y, conf], ...] # 17 个关键点
    }
]
```

## 风险、边界与改进建议

### 当前限制与风险

1. **纯随机模拟**
   - 所有输出均为随机生成
   - **风险**：无实际检测能力，仅用于演示
   - **边界**：无法处理真实图像

2. **简化 ROI 对齐**
   - 未实现真正的双线性插值
   - **风险**：与真实 ROI Align 行为差异大
   - **边界**：仅模拟输出形状

3. **无 NMS**
   - 未实现非极大值抑制
   - **风险**：会产生重叠检测框
   - **边界**：输出提议未过滤

4. **固定输出尺寸**
   - 输入尺寸固定为 720×1280
   - **风险**：无法处理其他分辨率
   - **边界**：缺乏灵活性

### 改进建议

#### 短期优化
1. **真实 ROI Align 实现**
   ```python
   def roi_align_real(self, feature_map, roi, output_size):
       """真实 ROI Align 实现"""
       x, y, w, h = roi
       # 双线性插值采样
       from scipy.ndimage import map_coordinates
       # ... 实现插值逻辑
   ```

2. **添加 NMS**
   ```python
   def nms(self, proposals, threshold=0.5):
       """非极大值抑制"""
       # 按置信度排序
       proposals = sorted(proposals, key=lambda x: x['confidence'], reverse=True)
       keep = []
       
       while proposals:
           current = proposals.pop(0)
           keep.append(current)
           
           # 计算 IoU 并过滤
           proposals = [p for p in proposals 
                       if self.compute_iou(current['bbox'], p['bbox']) < threshold]
       
       return keep
   ```

3. **多尺度输入支持**
   ```python
   def forward(self, input_tensor):
       """支持任意输入尺寸"""
       # 动态计算特征图尺寸
       h, w = input_tensor.shape[2:]
       # 根据输入尺寸调整网络
   ```

#### 中期改进
1. **预训练权重加载**
   ```python
   def load_pretrained(self, weights_path):
       """加载预训练权重"""
       weights = np.load(weights_path)
       # 初始化网络参数
   ```

2. **批量推理优化**
   ```python
   def forward_batch(self, input_batch):
       """批量处理"""
       # 向量化实现提高吞吐量
   ```

3. **后处理优化**
   ```python
   def refine_keypoints(self, heatmaps):
       """使用高斯拟合精修关键点位置"""
       from scipy.optimize import curve_fit
       # 拟合高斯分布获取亚像素精度
   ```

#### 长期规划
1. **ONNX 导出支持**
   ```python
   def export_onnx(self, output_path):
       """导出为 ONNX 格式"""
       # 转换为标准格式便于部署
   ```

2. **TensorRT 加速**
   ```python
   def optimize_tensorrt(self):
       """TensorRT 优化"""
       # GPU 推理加速
   ```

---

**文档版本**: 1.0  
**研究日期**: 2026-04-05  
**文件大小**: 9,688 bytes  
**代码行数**: 261 lines
