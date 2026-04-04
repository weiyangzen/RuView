# v1/src/models 深度研究文档

> **研究范围**: `v1/src/models/` 目录下的所有代码文件
> **研究时间**: 2026-04-05
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/models/` 是 WiFi-DensePose 系统的**核心神经网络模型模块**，负责实现从 WiFi CSI (Channel State Information) 数据到人体姿态估计的端到端深度学习推理。

### 1.2 系统架构位置

```
CSI 数据采集 (hardware/csi_extractor.py)
    ↓
CSI 数据预处理 (core/csi_processor.py)
    ↓
相位数据清洗 (core/phase_sanitizer.py)
    ↓
【模态转换网络】ModalityTranslationNetwork ← 本模块
    ↓ 将 CSI 特征转换为视觉特征空间
【DensePose 头部网络】DensePoseHead ← 本模块
    ↓ 输出人体部位分割 + UV 坐标
姿态估计服务 (services/pose_service.py)
    ↓
API 响应 (api/endpoints)
```

### 1.3 核心职责

| 组件 | 职责 |
|------|------|
| `ModalityTranslationNetwork` | 将 CSI 数据（射频模态）转换为类视觉特征表示，弥合 WiFi 信号与视觉图像之间的模态鸿沟 |
| `DensePoseHead` | 接收视觉特征，输出人体部位分割图和 UV 坐标图，实现密集姿态估计 |

---

## 2. 功能点目的

### 2.1 ModalityTranslationNetwork - 模态转换网络

**核心目标**: 解决 WiFi CSI 数据与视觉图像之间的**跨模态映射问题**。

**功能特性**:
- **编码器-解码器架构**: 将 CSI 数据编码到潜在特征空间，再解码为视觉特征
- **注意力机制**: 支持 MultiheadAttention 增强特征表示
- **灵活配置**: 支持多种归一化方式 (BatchNorm/InstanceNorm/LayerNorm) 和激活函数
- **多尺度特征**: 通过下采样/上采样捕获多尺度信息

**输入输出**:
- 输入: CSI 张量 `(batch_size, input_channels, height, width)`
  - 典型配置: 6 通道 (3 天线 × 实部/虚部), 56 子载波, 100 时间采样点
- 输出: 视觉特征 `(batch_size, output_channels, height, width)`
  - 典型配置: 256 通道视觉特征

### 2.2 DensePoseHead - 密集姿态估计头

**核心目标**: 实现**密集人体姿态估计** (Dense Pose Estimation)，即预测图像中每个像素对应的人体部位和表面坐标。

**功能特性**:
- **双分支架构**: 
  - 分割分支: 预测人体部位类别 (24 个部位 + 背景)
  - UV 回归分支: 预测表面坐标 (U, V) ∈ [0, 1]²
- **FPN 支持**: 可选的特征金字塔网络增强多尺度处理
- **上采样恢复**: 通过 ConvTranspose2d 恢复空间分辨率
- **置信度估计**: 提供分割和 UV 预测的置信度分数

**输入输出**:
- 输入: 视觉特征 `(batch_size, input_channels, height, width)`
  - 典型配置: 256 通道
- 输出: Dictionary
  - `segmentation`: `(batch_size, num_parts+1, H, W)` - 部位分割 logits
  - `uv_coordinates`: `(batch_size, 2, H, W)` - UV 坐标 (经 sigmoid 归一化)

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 ModalityTranslationNetwork 前向流程

```python
# 文件: v1/src/models/modality_translation.py:166-185

def forward(self, x: torch.Tensor) -> torch.Tensor:
    # 1. 输入验证 - 检查通道数匹配
    if x.shape[1] != self.input_channels:
        raise ModalityTranslationError(...)
    
    # 2. 编码阶段 - 分层下采样
    encoded_features = self.encode(x)  # 返回每层特征列表
    
    # 3. 解码阶段 - 上采样 + 注意力
    decoded = self.decode(encoded_features)
    
    return decoded  # 输出范围 [-1, 1] (Tanh)
```

**编码器细节** (`_build_encoder`, 行 69-89):
```python
# 分层卷积编码，除第一层外 stride=2 进行下采样
for i, out_channels in enumerate(self.hidden_channels):
    layer_block = nn.Sequential(
        nn.Conv2d(in_channels, out_channels,
                 kernel_size=self.kernel_size,
                 stride=self.stride if i == 0 else 2,  # 下采样
                 padding=self.padding),
        self._get_normalization(out_channels),  # 可配置归一化
        self._get_activation(),                  # 可配置激活
        nn.Dropout2d(self.dropout_rate)
    )
```

**解码器细节** (`_build_decoder`, 行 91-122):
```python
# 逆序上采样，使用 ConvTranspose2d
for i, out_channels in enumerate(reversed(self.hidden_channels[:-1])):
    layer_block = nn.Sequential(
        nn.ConvTranspose2d(in_channels, out_channels,
                         kernel_size=self.kernel_size,
                         stride=2,           # 上采样
                         padding=self.padding,
                         output_padding=1),
        ...
    )
# 最终层使用 Tanh 将输出归一化到 [-1, 1]
final_layer = nn.Sequential(
    nn.Conv2d(in_channels, self.output_channels, ...),
    nn.Tanh()
)
```

**注意力机制** (`decode` 方法, 行 205-229):
```python
if self.use_attention:
    batch_size, channels, height, width = current.shape
    # 将空间维度展平为序列: (batch, channels, H, W) -> (batch, H*W, channels)
    current_flat = current.view(batch_size, channels, -1).transpose(1, 2)
    # 自注意力计算
    attended, _ = self.attention(current_flat, current_flat, current_flat)
    # 恢复空间形状
    current = attended.transpose(1, 2).view(batch_size, channels, height, width)
```

#### 3.1.2 DensePoseHead 前向流程

```python
# 文件: v1/src/models/densepose_head.py:151-184

def forward(self, x: torch.Tensor) -> Dict[str, torch.Tensor]:
    # 1. 输入验证
    if x.shape[1] != self.input_channels:
        raise DensePoseError(...)
    
    # 2. 可选 FPN 处理
    if self.use_fpn:
        x = self.fpn['level_2'](x)
    
    # 3. 共享特征提取
    shared_features = self.shared_conv(x)
    
    # 4. 双分支预测
    segmentation_logits = self.segmentation_head(shared_features)
    uv_coordinates = self.uv_regression_head(shared_features)
    uv_coordinates = torch.sigmoid(uv_coordinates)  # 归一化到 [0, 1]
    
    return {
        'segmentation': segmentation_logits,
        'uv_coordinates': uv_coordinates
    }
```

**分割头架构** (`_build_segmentation_head`, 行 97-117):
```python
nn.Sequential(
    # 特征压缩
    nn.Conv2d(final_hidden, final_hidden // 2, ...),
    nn.BatchNorm2d(final_hidden // 2),
    nn.ReLU(inplace=True),
    nn.Dropout2d(self.dropout_rate),
    
    # 2× 上采样恢复分辨率
    nn.ConvTranspose2d(final_hidden // 2, final_hidden // 4,
                     kernel_size=4, stride=2, padding=1),
    nn.BatchNorm2d(final_hidden // 4),
    nn.ReLU(inplace=True),
    
    # 输出层: num_body_parts + 1 (背景)
    nn.Conv2d(final_hidden // 4, self.num_body_parts + 1, kernel_size=1),
)
```

### 3.2 数据结构

#### 3.2.1 配置字典结构

**ModalityTranslationNetwork 配置** (来自测试文件 `test_modality_translation.py:13-27`):
```python
{
    'input_channels': 6,        # 3 天线 × 2 (实部/虚部)
    'hidden_channels': [64, 128, 256],  # 编码器每层输出通道
    'output_channels': 256,     # 视觉特征通道数
    'kernel_size': 3,
    'stride': 1,
    'padding': 1,
    'dropout_rate': 0.1,
    'activation': 'relu',       # 可选: relu, leaky_relu, gelu
    'normalization': 'batch',   # 可选: batch, instance, layer
    'use_attention': True,
    'attention_heads': 8
}
```

**DensePoseHead 配置** (来自测试文件 `test_densepose_head.py:13-27`):
```python
{
    'input_channels': 256,      # 来自模态转换网络的输出
    'num_body_parts': 24,       # 人体部位数量 (DensePose 标准)
    'num_uv_coordinates': 2,    # U, V 坐标
    'hidden_channels': [128, 64],
    'kernel_size': 3,
    'padding': 1,
    'dropout_rate': 0.1,
    'use_deformable_conv': False,  # 预留扩展
    'use_fpn': True,            # 启用特征金字塔
    'fpn_levels': [2, 3, 4, 5],
    'output_stride': 4
}
```

#### 3.2.2 输出数据结构

**DensePoseHead 输出**:
```python
{
    'segmentation': torch.Tensor,      # (B, 25, H, W) - 部位分割 logits
    'uv_coordinates': torch.Tensor     # (B, 2, H, W) - UV 坐标 [0, 1]
}
```

**后处理输出** (`post_process_predictions`, 行 257-279):
```python
{
    'body_parts': torch.Tensor,        # (B, H, W) - 部位类别索引
    'uv_coordinates': torch.Tensor,    # (B, 2, H, W) - UV 坐标
    'confidence_scores': {
        'segmentation_confidence': torch.Tensor,  # (B, H, W)
        'uv_confidence': torch.Tensor             # (B, H, W)
    }
}
```

### 3.3 损失函数实现

#### 3.3.1 DensePoseHead 损失计算

**分割损失** - 交叉熵 (`compute_segmentation_loss`, 行 186-196):
```python
def compute_segmentation_loss(self, pred_logits: torch.Tensor, target: torch.Tensor) -> torch.Tensor:
    return F.cross_entropy(pred_logits, target, ignore_index=-1)
```

**UV 回归损失** - L1 (`compute_uv_loss`, 行 198-208):
```python
def compute_uv_loss(self, pred_uv: torch.Tensor, target_uv: torch.Tensor) -> torch.Tensor:
    return F.l1_loss(pred_uv, target_uv)
```

**联合损失** (`compute_total_loss`, 行 210-230):
```python
def compute_total_loss(self, predictions, seg_target, uv_target, 
                      seg_weight: float = 1.0, uv_weight: float = 1.0) -> torch.Tensor:
    seg_loss = self.compute_segmentation_loss(predictions['segmentation'], seg_target)
    uv_loss = self.compute_uv_loss(predictions['uv_coordinates'], uv_target)
    return seg_weight * seg_loss + uv_weight * uv_loss
```

#### 3.3.2 ModalityTranslationNetwork 损失

**转换损失** (`compute_translation_loss`, 行 231-249):
```python
def compute_translation_loss(self, predicted: torch.Tensor, target: torch.Tensor, 
                            loss_type: str = 'mse') -> torch.Tensor:
    if loss_type == 'mse':
        return F.mse_loss(predicted, target)
    elif loss_type == 'l1':
        return F.l1_loss(predicted, target)
    elif loss_type == 'smooth_l1':
        return F.smooth_l1_loss(predicted, target)
```

### 3.4 权重初始化

**Kaiming 初始化** (ModalityTranslationNetwork, 行 155-164):
```python
def _initialize_weights(self):
    for m in self.modules():
        if isinstance(m, (nn.Conv2d, nn.ConvTranspose2d)):
            nn.init.kaiming_normal_(m.weight, mode='fan_out', nonlinearity='relu')
            if m.bias is not None:
                nn.init.constant_(m.bias, 0)
        elif isinstance(m, nn.BatchNorm2d):
            nn.init.constant_(m.weight, 1)
            nn.init.constant_(m.bias, 0)
```

DensePoseHead 使用相同的初始化策略 (行 140-149)。

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 核心类 | 职责 |
|------|------|--------|------|
| `v1/src/models/modality_translation.py` | 301 | `ModalityTranslationNetwork` | CSI → 视觉特征转换 |
| `v1/src/models/densepose_head.py` | 279 | `DensePoseHead` | 视觉特征 → 密集姿态 |
| `v1/src/models/__init__.py` | 0 | - | 空文件，无导出 |

### 4.2 关键方法索引

**ModalityTranslationNetwork**:
- `__init__()` (行 17-51): 初始化网络，解析配置
- `_validate_config()` (行 53-67): 配置验证
- `_build_encoder()` (行 69-89): 构建编码器
- `_build_decoder()` (行 91-122): 构建解码器
- `_build_attention()` (行 146-153): 构建注意力模块
- `forward()` (行 166-185): 前向传播
- `encode()` (行 187-203): 编码接口
- `decode()` (行 205-229): 解码接口
- `compute_translation_loss()` (行 231-249): 损失计算
- `get_feature_statistics()` (行 251-267): 特征统计
- `get_intermediate_features()` (行 269-301): 获取中间特征（可视化支持）

**DensePoseHead**:
- `__init__()` (行 17-54): 初始化头部网络
- `_validate_config()` (行 56-70): 配置验证
- `_build_fpn()` (行 72-77): 构建 FPN
- `_build_shared_layers()` (行 79-95): 构建共享层
- `_build_segmentation_head()` (行 97-117): 构建分割头
- `_build_uv_regression_head()` (行 119-138): 构建 UV 头
- `forward()` (行 151-184): 前向传播
- `compute_segmentation_loss()` (行 186-196): 分割损失
- `compute_uv_loss()` (行 198-208): UV 损失
- `compute_total_loss()` (行 210-230): 联合损失
- `get_prediction_confidence()` (行 232-255): 置信度计算
- `post_process_predictions()` (行 257-279): 后处理

### 4.3 测试文件

| 文件 | 行数 | 测试类 | 覆盖功能 |
|------|------|--------|----------|
| `v1/tests/unit/test_modality_translation.py` | 293 | `TestModalityTranslationNetwork` | 单元测试 |
| `v1/tests/unit/test_densepose_head.py` | 367 | `TestDensePoseHead` | 单元测试 |
| `v1/tests/integration/test_inference_pipeline.py` | 459 | `TestInferencePipeline` | 集成测试 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
v1/src/models/
    ├── __init__.py (空)
    ├── densepose_head.py
    │   └── 依赖: torch, torch.nn, torch.nn.functional
    └── modality_translation.py
        └── 依赖: torch, torch.nn, torch.nn.functional
```

### 5.2 调用方（上游依赖）

**主要调用方**: `v1/src/services/pose_service.py`

```python
# 行 21-22
from src.models.densepose_head import DensePoseHead
from src.models.modality_translation import ModalityTranslationNetwork

# 行 107-136: 模型初始化
async def _initialize_models(self):
    # DensePose 模型初始化
    if self.settings.pose_model_path:
        self.densepose_model = DensePoseHead()
        # ... 加载权重
    else:
        self.densepose_model = DensePoseHead()  # 使用默认配置
    
    # 模态转换网络初始化
    config = {
        'input_channels': 64,
        'hidden_channels': [128, 256, 512],
        'output_channels': 256,
        'use_attention': True
    }
    self.modality_translator = ModalityTranslationNetwork(config)

# 行 239-275: 推理流程
async def _estimate_poses(self, csi_data: np.ndarray, ...):
    # 1. CSI 转张量
    csi_tensor = torch.from_numpy(csi_data).float()
    
    # 2. 模态转换
    with torch.no_grad():
        visual_features = self.modality_translator(csi_tensor)
        
        # 3. DensePose 估计
        pose_outputs = self.densepose_model(visual_features)
    
    # 4. 解析输出
    poses = self._parse_pose_outputs(pose_outputs)
```

**测试调用方**:
- `v1/tests/unit/test_modality_translation.py`
- `v1/tests/unit/test_densepose_head.py`
- `v1/tests/integration/test_inference_pipeline.py`

### 5.3 被调用方（下游依赖）

本模块为顶层模型模块，无下游 Python 代码依赖。输出通过 `pose_service.py` 传递给 API 层。

### 5.4 配置依赖

**配置来源**: `v1/src/config/settings.py` 和 `v1/src/config/domains.py`

相关配置项:
```python
# settings.py:93-96
pose_model_path: Optional[str] = Field(default=None)
pose_confidence_threshold: float = Field(default=0.5)
pose_processing_batch_size: int = Field(default=32)
pose_max_persons: int = Field(default=10)
mock_pose_data: bool = Field(default=False)

# domains.py:152-184 - PoseModelConfig
class PoseModelConfig(BaseModel):
    model_name: str
    model_path: str
    model_type: str = "densepose"
    input_width: int = 256
    input_height: int = 256
    input_channels: int = 3
    confidence_threshold: float = 0.5
    max_detections: int = 10
```

### 5.5 外部库依赖

| 库 | 用途 |
|----|------|
| `torch` | 深度学习框架 |
| `torch.nn` | 神经网络层 |
| `torch.nn.functional` | 函数式 API (损失函数、激活函数) |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 配置验证风险

**问题**: `DensePoseHead` 和 `ModalityTranslationNetwork` 的 `__init__` 方法在初始化时**缺少对配置中关键字段的类型检查**。

```python
# 当前实现 (densepose_head.py:112-119)
if self.settings.pose_model_path:
    self.densepose_model = DensePoseHead()  # 传入空配置！
else:
    self.densepose_model = DensePoseHead()  # 传入空配置！
```

**风险**: `pose_service.py` 中初始化 `DensePoseHead` 时**未传递配置字典**，会导致 `DensePoseHead._validate_config()` 抛出异常。

**代码路径**:
- `pose_service.py:112`: `self.densepose_model = DensePoseHead()` - 缺少必需的 `config` 参数

#### 6.1.2 维度不匹配风险

**问题**: `pose_service.py` 中模态转换网络的配置与实际 CSI 数据维度可能不匹配。

```python
# pose_service.py:122-128
config = {
    'input_channels': 64,  # 但实际 CSI 数据可能是 6 通道
    'hidden_channels': [128, 256, 512],
    'output_channels': 256,
    'use_attention': True
}
```

**风险**: 实际 CSI 数据通常是 6 通道 (3 天线 × 2)，但配置指定 64 通道，会导致运行时错误。

#### 6.1.3 FPN 实现不完整

**问题**: `DensePoseHead` 的 FPN 实现过于简化。

```python
# densepose_head.py:167-169
if self.use_fpn:
    # Simple FPN processing - in practice this would be more sophisticated
    x = self.fpn['level_2'](x)  # 仅使用 level_2
```

**风险**: 仅使用单层 FPN，未实现真正的多尺度特征融合。

#### 6.1.4 注意力机制形状限制

**问题**: `ModalityTranslationNetwork` 的注意力机制要求输入特征图尺寸固定。

```python
# modality_translation.py:219-223
batch_size, channels, height, width = current.shape
current_flat = current.view(batch_size, channels, -1).transpose(1, 2)
attended, _ = self.attention(current_flat, current_flat, current_flat)
```

**风险**: 如果输入尺寸变化，注意力模块的 `embed_dim` 可能不匹配。

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| 输入通道数不匹配 | 抛出 `DensePoseError` / `ModalityTranslationError` | 正确行为 |
| Batch size = 1 | 支持 | 正常 |
| 空配置初始化 | 抛出 `ValueError` | 正常 |
| 零输入 | 通过，输出零或噪声 | 无异常处理 |
| 极大输入值 | 未做数值稳定性处理 | 可能溢出 |
| GPU 内存不足 | 抛出 PyTorch OOM | 无 graceful 降级 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **修复 pose_service.py 中的模型初始化**
   ```python
   # 建议修改 pose_service.py:107-136
   async def _initialize_models(self):
       # DensePose 配置
       densepose_config = {
           'input_channels': 256,
           'num_body_parts': 24,
           'num_uv_coordinates': 2,
           'hidden_channels': [128, 64],
           'use_fpn': True
       }
       self.densepose_model = DensePoseHead(densepose_config)
       
       # 模态转换配置 - 应与实际 CSI 数据匹配
       translation_config = {
           'input_channels': 6,  # 修正为 6 通道
           'hidden_channels': [64, 128, 256],
           'output_channels': 256,
           'use_attention': True
       }
       self.modality_translator = ModalityTranslationNetwork(translation_config)
   ```

2. **添加设备管理支持**
   ```python
   # 建议添加到两个模型类
   def to_device(self, device: torch.device):
       self.to(device)
       return self
   ```

3. **添加模型权重加载/保存方法**
   ```python
   def save_checkpoint(self, path: str):
       torch.save({
           'config': self.config,
           'state_dict': self.state_dict()
       }, path)
   
   @classmethod
   def load_checkpoint(cls, path: str):
       checkpoint = torch.load(path)
       model = cls(checkpoint['config'])
       model.load_state_dict(checkpoint['state_dict'])
       return model
   ```

#### 6.3.2 中优先级

4. **完善 FPN 实现**
   - 实现真正的多尺度特征金字塔融合
   - 参考 Detectron2 的 FPN 实现

5. **添加推理优化**
   ```python
   # 支持 TorchScript 导出
   def export_torchscript(self, example_input: torch.Tensor, path: str):
       traced = torch.jit.trace(self, example_input)
       traced.save(path)
   ```

6. **添加输入预处理标准化**
   ```python
   # 在 forward 中添加
   def forward(self, x):
       x = (x - self.input_mean) / self.input_std  # 标准化
       ...
   ```

#### 6.3.3 低优先级

7. **添加更多损失函数选项**
   - 分割: Dice Loss, Focal Loss
   - UV: Smooth L1 with reduction options

8. **添加模型可解释性接口**
   ```python
   def get_attention_maps(self, x: torch.Tensor) -> torch.Tensor:
       """返回注意力权重热力图用于可视化"""
       ...
   ```

9. **支持混合精度训练**
   ```python
   from torch.cuda.amp import autocast
   
   def forward(self, x):
       with autocast():
           ...
   ```

### 6.4 性能优化建议

| 优化点 | 当前状态 | 建议 |
|--------|----------|------|
| 推理速度 | 未优化 | 支持 TensorRT/ONNX 导出 |
| 内存使用 | 标准 PyTorch | 支持梯度检查点 |
| 批处理 | 支持 | 添加动态 batching |
| 多 GPU | 不支持 | 添加 DataParallel/DistributedDataParallel 支持 |

---

## 7. 附录

### 7.1 文件清单

```
v1/src/models/
├── __init__.py                    # 空文件
├── densepose_head.py              # DensePose 头部网络 (279 行)
└── modality_translation.py        # 模态转换网络 (301 行)

v1/tests/unit/
├── test_densepose_head.py         # DensePose 单元测试 (367 行)
└── test_modality_translation.py   # 模态转换单元测试 (293 行)

v1/tests/integration/
└── test_inference_pipeline.py     # 推理流水线集成测试 (459 行)

v1/src/services/
└── pose_service.py                # 姿态估计服务 (856 行)
```

### 7.2 相关配置

- `v1/src/config/settings.py`: 应用级配置
- `v1/src/config/domains.py`: 领域配置（含 PoseModelConfig）

### 7.3 研究限制

本研究仅基于代码静态分析，未包含:
- 实际模型权重文件分析
- 运行时性能分析
- 训练数据分布分析
- 模型精度评估

---

*文档生成时间: 2026-04-05*
*研究者: kimi (k2p5)*
