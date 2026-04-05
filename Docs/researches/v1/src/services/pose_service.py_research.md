# v1/src/services/pose_service.py 研究文档

## 场景与职责

`PoseService` 是 WiFi-DensePose 系统的核心 AI 推理服务，负责从 CSI（Channel State Information）数据估计人体姿态。该服务实现了从原始 CSI 数据到人体关键点、姿态检测的完整处理流程，包括数据预处理、模态转换、神经网络推理和结果后处理。

**核心职责：**
- CSI 数据预处理与特征提取
- 模态转换（CSI → 视觉特征）
- 姿态估计神经网络推理
- 关键点提取与活动分类
- 校准流程管理
- 区域占用统计

## 功能点目的

### 1. CSI 数据处理流程

```
Raw CSI Data
    ↓
_process_csi()           # CSI 数据预处理
├── CSIData 对象创建
├── CSIProcessor 处理
├── PhaseSanitizer 相位清洗
└── 特征提取
    ↓
_estimate_poses()        # 姿态估计
├── 模态转换 (ModalityTranslationNetwork)
├── DensePose 推理
└── 结果解析
    ↓
Pose Detections
```

### 2. 神经网络模型

**模态转换网络 (ModalityTranslationNetwork):**
- 将 CSI 数据转换为视觉特征空间
- 编码器-解码器架构
- 支持注意力机制

**DensePose 头部网络 (DensePoseHead):**
- 从视觉特征估计人体姿态
- 输出关键点坐标和置信度
- 支持多人检测

### 3. 模拟模式支持

通过 `settings.mock_pose_data` 控制：
- `True`: 使用 `MockPoseGenerator` 生成模拟姿态数据
- `False`: 执行真实神经网络推理

### 4. 校准流程

支持 5 秒 CSI 基线采集校准：
```python
async def start_calibration(self):
    calibration_id = str(uuid.uuid4())
    self._calibration_in_progress = True
    self._calibration_start = datetime.now()
    return calibration_id

async def run_calibration(self, calibration_id):
    await asyncio.sleep(5)  # 采集 5 秒基线数据
    self._calibration_in_progress = False
```

## 具体技术实现

### 核心数据结构

```python
class PoseService:
    def __init__(self, settings: Settings, domain_config: DomainConfig):
        # 处理组件
        self.csi_processor: CSIProcessor = None
        self.phase_sanitizer: PhaseSanitizer = None
        self.densepose_model: DensePoseHead = None
        self.modality_translator: ModalityTranslationNetwork = None
        
        # 状态管理
        self.is_initialized = False
        self.is_running = False
        self.last_error = None
        
        # 校准状态
        self._calibration_in_progress = False
        self._calibration_id = None
        self._calibration_start = None
        
        # 统计信息
        self.stats = {
            "total_processed": 0,
            "successful_detections": 0,
            "failed_detections": 0,
            "average_confidence": 0.0,
            "processing_time_ms": 0.0
        }
```

### CSI 处理配置

```python
# CSI Processor 配置
csi_config = {
    'buffer_size': self.settings.csi_buffer_size,           # 缓冲区大小
    'sampling_rate': getattr(self.settings, 'csi_sampling_rate', 1000),
    'window_size': getattr(self.settings, 'csi_window_size', 512),
    'overlap': getattr(self.settings, 'csi_overlap', 0.5),
    'noise_threshold': getattr(self.settings, 'csi_noise_threshold', 0.1),
    'human_detection_threshold': getattr(self.settings, 'csi_human_detection_threshold', 0.8),
    'smoothing_factor': getattr(self.settings, 'csi_smoothing_factor', 0.9),
    'max_history_size': getattr(self.settings, 'csi_max_history_size', 500),
    'num_subcarriers': 56,    # 子载波数量
    'num_antennas': 3         # 天线数量
}

# Phase Sanitizer 配置
phase_config = {
    'unwrapping_method': 'numpy',
    'outlier_threshold': 3.0,
    'smoothing_window': 5,
    'enable_outlier_removal': True,
    'enable_smoothing': True,
    'enable_noise_filtering': True,
    'noise_threshold': getattr(self.settings, 'csi_noise_threshold', 0.1)
}
```

### 关键流程

#### 1. 初始化流程

```
initialize()
├── 初始化 CSI Processor
│   └── CSIProcessor(config=csi_config)
├── 初始化 Phase Sanitizer
│   └── PhaseSanitizer(config=phase_config)
├── 初始化模型（非模拟模式）
│   ├── DensePoseHead() 加载
│   └── ModalityTranslationNetwork(config) 创建
└── 设置评估模式
    ├── densepose_model.eval()
    └── modality_translator.eval()
```

#### 2. CSI 数据处理流程

```
_process_csi(csi_data, metadata)
├── 创建 CSIData 对象
│   ├── amplitude = np.abs(csi_data)
│   ├── phase = np.angle(csi_data)
│   └── metadata 填充
├── CSIProcessor 处理
│   └── detection_result = await self.csi_processor.process_csi_data(csi_data_obj)
├── 添加到历史记录
│   └── self.csi_processor.add_to_history(csi_data_obj)
├── 特征提取
│   ├── amplitude_data = detection_result.features.amplitude_mean
│   ├── phase_data = detection_result.features.phase_difference
│   └── sanitized_phase = self.phase_sanitizer.sanitize(phase_data)
└── 返回合并特征
    └── np.concatenate([amplitude_data, sanitized_phase])
```

#### 3. 姿态估计流程

```
_estimate_poses(processed_csi, metadata)
├── 检查模拟模式
│   └── if self.settings.mock_pose_data: return _generate_mock_poses()
├── 转换为 PyTorch Tensor
│   └── csi_tensor = torch.from_numpy(csi_data).float()
├── 模态转换
│   └── visual_features = self.modality_translator(csi_tensor)
├── DensePose 推理
│   └── pose_outputs = self.densepose_model(visual_features)
├── 解析输出
│   └── poses = self._parse_pose_outputs(pose_outputs)
├── 置信度过滤
│   └── filtered_poses = [p for p in poses if p["confidence"] >= threshold]
└── 人数限制
    └── return filtered_poses[:self.settings.pose_max_persons]
```

#### 4. 输出解析流程

```
_parse_pose_outputs(outputs)
├── 遍历 batch
│   └── for i in range(batch_size):
├── 提取置信度
│   └── confidence = torch.sigmoid(output_i[0])
├── 提取关键点 (17个)
│   └── keypoints = self._extract_keypoints_from_output(output_i)
│       ├── 17 个关键点名称
│       └── 每个点: x, y, confidence
├── 提取边界框
│   └── bounding_box = self._extract_bbox_from_output(output_i)
├── 活动分类
│   └── activity = self._classify_activity(output_i)
└── 组装姿态数据
    └── pose = {
        "person_id": i,
        "confidence": confidence,
        "keypoints": keypoints,
        "bounding_box": bounding_box,
        "activity": activity,
        "timestamp": datetime.now().isoformat()
    }
```

### 关键点定义

```python
keypoint_names = [
    "nose", "left_eye", "right_eye", "left_ear", "right_ear",
    "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
    "left_wrist", "right_wrist", "left_hip", "right_hip",
    "left_knee", "right_knee", "left_ankle", "right_ankle",
]
```

### 活动分类逻辑

```python
def _classify_activity(self, features: torch.Tensor) -> str:
    feature_norm = float(torch.norm(features).item())
    if feature_norm > 2.0:
        return "walking"
    elif feature_norm > 1.0:
        return "standing"
    elif feature_norm > 0.5:
        return "sitting"
    elif feature_norm > 0.1:
        return "lying"
    else:
        return "unknown"
```

## 关键代码路径与文件引用

### 依赖关系

```
pose_service.py
├── src.config.settings.Settings
├── src.config.domains.DomainConfig
├── src.core.csi_processor.CSIProcessor
├── src.core.phase_sanitizer.PhaseSanitizer
├── src.models.densepose_head.DensePoseHead
├── src.models.modality_translation.ModalityTranslationNetwork
├── src.hardware.csi_extractor.CSIData
└── numpy, torch
```

### 被调用方

| 模块 | 用途 |
|------|------|
| `src/services/orchestrator.py` | 服务编排器管理 |
| `src/api/dependencies.py` | FastAPI 依赖注入 |
| `src/api/routes/poses.py` | 姿态估计 API 端点 |
| `src/api/websocket/pose_stream.py` | 姿态流处理 |

### 关键方法清单

| 方法 | 行号 | 职责 |
|------|------|------|
| `__init__` | 30 | 初始化组件引用和状态 |
| `initialize` | 60 | 初始化处理器和模型 |
| `_initialize_models` | 107 | 加载神经网络模型 |
| `process_csi_data` | 151 | 主处理入口 |
| `_process_csi` | 183 | CSI 数据预处理 |
| `_estimate_poses` | 234 | 姿态估计推理 |
| `_parse_pose_outputs` | 277 | 解析模型输出 |
| `_extract_keypoints_from_output` | 321 | 提取关键点 |
| `_extract_bbox_from_output` | 364 | 提取边界框 |
| `_classify_activity` | 406 | 活动分类 |
| `estimate_poses` | 491 | API 入口方法 |
| `start_calibration` | 696 | 启动校准 |
| `run_calibration` | 706 | 执行校准 |
| `get_calibration_status` | 715 | 获取校准状态 |
| `get_current_pose_data` | 783 | 获取当前姿态数据（WebSocket） |

## 依赖与外部交互

### CSIProcessor 交互

```python
from src.core.csi_processor import CSIProcessor

# 初始化
csi_config = {...}
self.csi_processor = CSIProcessor(config=csi_config)

# 处理 CSI 数据
detection_result = await self.csi_processor.process_csi_data(csi_data_obj)

# 添加到历史
self.csi_processor.add_to_history(csi_data_obj)
```

### PhaseSanitizer 交互

```python
from src.core.phase_sanitizer import PhaseSanitizer

# 初始化
phase_config = {...}
self.phase_sanitizer = PhaseSanitizer(config=phase_config)

# 清洗相位数据
sanitized_phase = self.phase_sanitizer.sanitize(phase_data)
```

### 神经网络模型交互

```python
import torch

# 模态转换
with torch.no_grad():
    visual_features = self.modality_translator(csi_tensor)
    pose_outputs = self.densepose_model(visual_features)
```

### 模拟数据生成

```python
# 仅在 mock_pose_data=True 时调用
from src.testing.mock_pose_generator import generate_mock_poses

mock_poses = generate_mock_poses(max_persons=self.settings.pose_max_persons)
```

## 风险、边界与改进建议

### 潜在风险

1. **模型未加载检查不足**
   ```python
   if not self.settings.mock_pose_data:
       await self._initialize_models()
   ```
   - 如果模型加载失败，后续推理会报错
   - 建议：添加模型加载状态检查和重试机制

2. **GPU 内存管理**
   - 代码中未显式管理 GPU 内存
   - 长时间运行可能导致 OOM
   - 建议：添加显存监控和清理机制

3. **批处理缺失**
   - 当前实现单条处理 CSI 数据
   - 无法利用 GPU 批处理加速
   - 建议：实现批处理推理

4. **关键点解析硬编码**
   ```python
   bbox_start = 52  # 1 + 17*3
   ```
   - 依赖特定模型输出格式
   - 模型变更时容易出错
   - 建议：从模型配置动态获取

5. **活动分类过于简单**
   - 仅基于特征范数阈值判断
   - 准确率有限
   - 建议：使用专门的活动分类模型

### 边界条件

| 场景 | 处理逻辑 |
|------|----------|
| 服务未运行 | 抛出 RuntimeError |
| CSI 处理失败 | 使用原始数据，记录警告 |
| 模型输出维度不足 | 返回零值关键点 |
| 模拟模式 | 调用 MockPoseGenerator |
| 置信度过滤后无结果 | 返回空列表 |
| 超出最大人数 | 按置信度排序截取 |

### 性能瓶颈

1. **同步 NumPy 操作**
   ```python
   amplitude = np.abs(csi_data)
   phase = np.angle(csi_data)
   ```
   - 大数据量时可能成为瓶颈
   - 建议：考虑使用 Numba 加速

2. **模型推理未优化**
   - 未使用 TensorRT/ONNX 等加速
   - 建议：根据部署环境选择优化方案

3. **频繁的张量创建**
   ```python
   csi_tensor = torch.from_numpy(csi_data).float()
   ```
   - 每次推理都创建新张量
   - 建议：使用张量池复用内存

### 改进建议

1. **批处理推理**
   ```python
   async def _estimate_poses_batch(self, csi_batch: List[np.ndarray]):
       """批量姿态估计"""
       batch_tensor = torch.stack([
           torch.from_numpy(c).float() for c in csi_batch
       ])
       with torch.no_grad():
           visual_features = self.modality_translator(batch_tensor)
           pose_outputs = self.densepose_model(visual_features)
       return [self._parse_pose_outputs(o) for o in pose_outputs]
   ```

2. **模型版本管理**
   ```python
   class ModelVersionManager:
       def __init__(self):
           self.versions = {}
       
       def load_model(self, version: str, path: str):
           """支持多版本模型切换"""
           self.versions[version] = torch.load(path)
       
       def switch_version(self, version: str):
           self.current_model = self.versions[version]
   ```

3. **推理结果缓存**
   ```python
   class PoseCache:
       def __init__(self, ttl=1.0):
           self.cache = {}
           self.ttl = ttl
       
       def get(self, csi_hash: str) -> Optional[List[dict]]:
           if csi_hash in self.cache:
               result, timestamp = self.cache[csi_hash]
               if time.time() - timestamp < self.ttl:
                   return result
           return None
   ```

4. **动态置信度阈值**
   ```python
   def _adaptive_confidence_threshold(self, poses: List[dict]) -> float:
       """根据场景动态调整阈值"""
       if len(poses) > 5:  # 拥挤场景
           return self.settings.pose_confidence_threshold * 0.8
       return self.settings.pose_confidence_threshold
   ```

5. **关键点平滑**
   ```python
   class KeypointSmoother:
       """时序关键点平滑，减少抖动"""
       def __init__(self, alpha=0.7):
           self.alpha = alpha
           self.prev_keypoints = None
       
       def smooth(self, keypoints: List[dict]) -> List[dict]:
           if self.prev_keypoints is None:
               self.prev_keypoints = keypoints
               return keypoints
           
           smoothed = []
           for prev, curr in zip(self.prev_keypoints, keypoints):
               smoothed.append({
                   "x": self.alpha * prev["x"] + (1 - self.alpha) * curr["x"],
                   "y": self.alpha * prev["y"] + (1 - self.alpha) * curr["y"],
                   "confidence": curr["confidence"]
               })
           self.prev_keypoints = smoothed
           return smoothed
   ```

6. **模型量化**
   ```python
   def quantize_model(self):
       """INT8 量化减少推理延迟"""
       self.modality_translator = torch.quantization.quantize_dynamic(
           self.modality_translator, {torch.nn.Linear}, dtype=torch.qint8
       )
   ```

---

**文档生成时间**: 2026-04-05  
**对应代码版本**: v1/src/services/pose_service.py (856 lines)
