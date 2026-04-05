# v1/src/services/pose_service.py 研究文档

## 场景与职责

`PoseService` 是 WiFi-DensePose 系统的核心姿态估计服务，负责将 WiFi CSI（Channel State Information）数据转换为人体姿态估计结果。它是系统的核心算法层，实现了从无线信号到人体姿态的端到端处理流程。

**核心职责：**
1. **CSI 数据处理** - 接收并预处理原始 CSI 数据
2. **模态转换** - 将 CSI 数据转换为视觉特征空间
3. **姿态估计** - 使用 DensePose 模型进行姿态估计
4. **结果解析** - 解析模型输出，提取关键点、边界框、活动分类
5. **区域管理** - 支持多区域（zone）的姿态检测和统计
6. **校准管理** - 提供 CSI 校准功能

## 功能点目的

### 1. 姿态估计流程

```
Raw CSI Data
    │
    ▼
┌─────────────────┐
│ CSI Processor   │ → 预处理、特征提取
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Phase Sanitizer │ → 相位解缠绕、去噪
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Modality        │ → CSI → 视觉特征转换
│ Translation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ DensePose Model │ → 姿态估计
└────────┬────────┘
         │
         ▼
    Pose Results (keypoints, bbox, activity)
```

### 2. 关键点定义

支持 17 个标准人体关键点：

```python
keypoint_names = [
    "nose", "left_eye", "right_eye", "left_ear", "right_ear",
    "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
    "left_wrist", "right_wrist", "left_hip", "right_hip",
    "left_knee", "right_knee", "left_ankle", "right_ankle",
]
```

### 3. 活动分类

基于特征向量范数进行简单活动分类：

| 特征范数范围 | 活动分类 |
|--------------|----------|
| > 2.0 | walking |
| > 1.0 | standing |
| > 0.5 | sitting |
| > 0.1 | lying |
| ≤ 0.1 | unknown |

### 4. 生产/开发模式

- **生产模式** (`mock_pose_data=False`): 需要真实 CSI 数据和训练好的模型
- **开发模式** (`mock_pose_data=True`): 使用模拟姿态数据，无需硬件

## 具体技术实现

### 核心数据结构

```python
class PoseService:
    def __init__(self, settings: Settings, domain_config: DomainConfig):
        # 核心组件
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
        
        # 统计信息
        self.stats = {
            "total_processed": 0,
            "successful_detections": 0,
            "failed_detections": 0,
            "average_confidence": 0.0,
            "processing_time_ms": 0.0
        }
```

### 初始化流程

```python
async def initialize(self):
    # 1. 初始化 CSI 处理器
    csi_config = {
        'buffer_size': self.settings.csi_buffer_size,
        'sampling_rate': getattr(self.settings, 'csi_sampling_rate', 1000),
        'window_size': getattr(self.settings, 'csi_window_size', 512),
        'overlap': getattr(self.settings, 'csi_overlap', 0.5),
        'noise_threshold': getattr(self.settings, 'csi_noise_threshold', 0.1),
        'human_detection_threshold': getattr(self.settings, 'csi_human_detection_threshold', 0.8),
        'smoothing_factor': getattr(self.settings, 'csi_smoothing_factor', 0.9),
        'max_history_size': getattr(self.settings, 'csi_max_history_size', 500),
        'num_subcarriers': 56,
        'num_antennas': 3
    }
    self.csi_processor = CSIProcessor(config=csi_config)
    
    # 2. 初始化相位消毒器
    phase_config = {
        'unwrapping_method': 'numpy',
        'outlier_threshold': 3.0,
        'smoothing_window': 5,
        'enable_outlier_removal': True,
        'enable_smoothing': True,
        'enable_noise_filtering': True,
        'noise_threshold': getattr(self.settings, 'csi_noise_threshold', 0.1)
    }
    self.phase_sanitizer = PhaseSanitizer(config=phase_config)
    
    # 3. 初始化神经网络模型（非模拟模式）
    if not self.settings.mock_pose_data:
        await self._initialize_models()
```

### 姿态估计处理流程

```python
async def process_csi_data(self, csi_data: np.ndarray, metadata: Dict[str, Any]) -> Dict[str, Any]:
    start_time = datetime.now()
    
    # 1. 处理 CSI 数据
    processed_csi = await self._process_csi(csi_data, metadata)
    
    # 2. 估计姿态
    poses = await self._estimate_poses(processed_csi, metadata)
    
    # 3. 更新统计
    processing_time = (datetime.now() - start_time).total_seconds() * 1000
    self._update_stats(poses, processing_time)
    
    return {
        "timestamp": start_time.isoformat(),
        "poses": poses,
        "metadata": metadata,
        "processing_time_ms": processing_time,
        "confidence_scores": [pose.get("confidence", 0.0) for pose in poses]
    }
```

### CSI 处理细节

```python
async def _process_csi(self, csi_data: np.ndarray, metadata: Dict[str, Any]) -> np.ndarray:
    # 创建 CSIData 对象
    from src.hardware.csi_extractor import CSIData
    
    # 处理不同维度的输入
    if csi_data.ndim == 1:
        amplitude = np.abs(csi_data)
        phase = np.angle(csi_data) if np.iscomplexobj(csi_data) else np.zeros_like(csi_data)
    else:
        amplitude = csi_data
        phase = np.zeros_like(csi_data)
    
    csi_data_obj = CSIData(
        timestamp=metadata.get("timestamp", datetime.now()),
        amplitude=amplitude,
        phase=phase,
        frequency=metadata.get("frequency", 5.0),
        bandwidth=metadata.get("bandwidth", 20.0),
        num_subcarriers=metadata.get("num_subcarriers", 56),
        num_antennas=metadata.get("num_antennas", 3),
        snr=metadata.get("snr", 20.0),
        metadata=metadata
    )
    
    # 处理 CSI 数据
    detection_result = await self.csi_processor.process_csi_data(csi_data_obj)
    
    # 提取特征
    if detection_result and detection_result.features:
        amplitude_data = detection_result.features.amplitude_mean
        
        # 相位消毒
        if hasattr(detection_result.features, 'phase_difference'):
            phase_data = detection_result.features.phase_difference
            sanitized_phase = self.phase_sanitizer.sanitize(phase_data)
            return np.concatenate([amplitude_data, sanitized_phase])
        
        return amplitude_data
    
    return csi_data
```

### 姿态估计（神经网络推理）

```python
async def _estimate_poses(self, csi_data: np.ndarray, metadata: Dict[str, Any]) -> List[Dict[str, Any]]:
    if self.settings.mock_pose_data:
        return self._generate_mock_poses()
    
    # 转换为张量
    csi_tensor = torch.from_numpy(csi_data).float()
    if len(csi_tensor.shape) == 2:
        csi_tensor = csi_tensor.unsqueeze(0)
    
    # 推理
    with torch.no_grad():
        visual_features = self.modality_translator(csi_tensor)
        pose_outputs = self.densepose_model(visual_features)
    
    # 解析输出
    poses = self._parse_pose_outputs(pose_outputs)
    
    # 过滤低置信度
    filtered_poses = [
        pose for pose in poses 
        if pose.get("confidence", 0.0) >= self.settings.pose_confidence_threshold
    ]
    
    # 限制人数
    if len(filtered_poses) > self.settings.pose_max_persons:
        filtered_poses = sorted(
            filtered_poses, 
            key=lambda x: x.get("confidence", 0.0), 
            reverse=True
        )[:self.settings.pose_max_persons]
    
    return filtered_poses
```

### 输出解析

```python
def _parse_pose_outputs(self, outputs: torch.Tensor) -> List[Dict[str, Any]]:
    poses = []
    batch_size = outputs.shape[0]
    
    for i in range(batch_size):
        output_i = outputs[i] if len(outputs.shape) > 1 else outputs
        
        # 提取置信度
        confidence = float(torch.sigmoid(output_i[0]).item()) if output_i.shape[0] > 0 else 0.0
        
        # 提取关键点
        keypoints = self._extract_keypoints_from_output(output_i)
        
        # 提取边界框
        bounding_box = self._extract_bbox_from_output(output_i)
        
        # 活动分类
        activity = self._classify_activity(output_i)
        
        poses.append({
            "person_id": i,
            "confidence": confidence,
            "keypoints": keypoints,
            "bounding_box": bounding_box,
            "activity": activity,
            "timestamp": datetime.now().isoformat(),
        })
    
    return poses
```

## 关键代码路径与文件引用

### 依赖导入

```python
import numpy as np
import torch
from src.config.settings import Settings
from src.config.domains import DomainConfig
from src.core.csi_processor import CSIProcessor
from src.core.phase_sanitizer import PhaseSanitizer
from src.models.densepose_head import DensePoseHead
from src.models.modality_translation import ModalityTranslationNetwork
```

### 被调用方

| 调用方 | 调用方式 | 用途 |
|--------|----------|------|
| `ServiceOrchestrator` | 直接实例化 | 服务编排管理 |
| `api/dependencies.py` | `get_pose_service()` | API 依赖注入 |
| `api/routes/poses.py` | 依赖注入 | 姿态估计端点 |
| `api/websocket/pose_stream.py` | 直接调用 | 实时姿态流 |
| `health_check.py` | 健康检查接口 | 服务健康状态 |

### 调用下游

| 被调用模块 | 用途 |
|------------|------|
| `CSIProcessor` | CSI 数据预处理和特征提取 |
| `PhaseSanitizer` | 相位数据消毒处理 |
| `DensePoseHead` | 姿态估计神经网络 |
| `ModalityTranslationNetwork` | CSI 到视觉特征转换 |
| `mock_pose_generator` | 开发模式下的模拟数据生成 |

## 依赖与外部交互

### 核心依赖

1. **PyTorch** - 神经网络推理框架
2. **NumPy** - 数值计算
3. **CSIProcessor** - CSI 数据处理
4. **PhaseSanitizer** - 相位数据处理
5. **DensePoseHead** - 姿态估计模型
6. **ModalityTranslationNetwork** - 模态转换网络

### 外部交互

```
┌─────────────────┐
│   PoseService   │
└────────┬────────┘
         │
    ┌────┴────┬────────┬────────┬────────┐
    ▼         ▼        ▼        ▼        ▼
┌───────┐ ┌──────┐ ┌────────┐ ┌──────┐ ┌────────┐
│CSI    │ │Phase │ │Modality│ │Dense │ │Mock    │
│Process│ │Sanit │ │Trans   │ │Pose  │ │Generator│
└───────┘ └──────┘ └────────┘ └──────┘ └────────┘
```

## 风险、边界与改进建议

### 潜在风险

1. **模型加载失败**
   - 风险：模型文件不存在或格式不兼容时服务无法启动
   - 当前处理：未加载权重时使用默认初始化
   - 代码：
     ```python
     if self.settings.pose_model_path:
         self.densepose_model = DensePoseHead()
         # model_state = torch.load(self.settings.pose_model_path)
         # self.densepose_model.load_state_dict(model_state)
     ```
   - 建议：添加模型验证和回退机制

2. **内存泄漏**
   - 风险：CSI 处理器历史缓冲区可能无限增长
   - 当前处理：`deque(maxlen=self.max_history_size)` 限制大小
   - 风险：如果 `max_history_size` 配置过大，仍可能占用大量内存

3. **CUDA/设备管理**
   - 风险：当前代码未显式管理 GPU/CPU 设备
   - 代码：`csi_tensor = torch.from_numpy(csi_data).float()`
   - 建议：添加设备管理 `csi_tensor = csi_tensor.to(self.device)`

4. **并发安全**
   - 风险：`stats` 字典在多任务环境下可能被并发修改
   - 当前：asyncio 单线程，相对安全
   - 建议：添加锁保护或原子操作

### 边界情况

1. **空 CSI 数据**
   - 处理：`_process_csi` 中返回原始数据
   - 后续：可能导致模型推理失败

2. **模型输出维度不匹配**
   - 处理：`_extract_keypoints_from_output` 检查输出维度
   - 代码：
     ```python
     if output.shape[0] >= kp_start + total_kp_values:
         # 正常提取
     else:
         # 返回零值关键点
     ```

3. **模拟模式与生产模式切换**
   - 风险：`mock_pose_data` 运行时切换可能导致不一致
   - 当前：仅在初始化时检查

4. **校准状态管理**
   - 校准流程：
     ```python
     async def start_calibration(self):
         self._calibration_in_progress = True
         self._calibration_id = str(uuid.uuid4())
         self._calibration_start = datetime.now()
     
     async def run_calibration(self, calibration_id):
         await asyncio.sleep(5)  # 模拟 5 秒校准
         self._calibration_in_progress = False
     ```

### 改进建议

1. **模型权重加载**
   ```python
   async def _initialize_models(self):
       try:
           if self.settings.pose_model_path and os.path.exists(self.settings.pose_model_path):
               state_dict = torch.load(self.settings.pose_model_path, map_location=self.device)
               self.densepose_model.load_state_dict(state_dict)
               self.logger.info("Model weights loaded successfully")
           else:
               self.logger.warning("Model path not provided or file not found, using default initialization")
       except Exception as e:
           self.logger.error(f"Failed to load model weights: {e}")
           # 使用默认初始化继续
   ```

2. **批处理优化**
   ```python
   # 当前：单样本处理
   # 建议：支持批处理以提高吞吐量
   async def process_csi_batch(self, csi_batch: List[np.ndarray]) -> List[Dict[str, Any]]:
       batch_tensor = torch.stack([self._preprocess(csi) for csi in csi_batch])
       with torch.no_grad():
           features = self.modality_translator(batch_tensor)
           outputs = self.densepose_model(features)
       return [self._parse_output(out) for out in outputs]
   ```

3. **推理优化**
   ```python
   # TorchScript 编译
   def optimize_models(self):
       self.modality_translator = torch.jit.script(self.modality_translator)
       self.densepose_model = torch.jit.script(self.densepose_model)
   
   # TensorRT/ONNX 转换
   def export_to_onnx(self, path: str):
       torch.onnx.export(self.densepose_model, dummy_input, path)
   ```

4. **结果缓存**
   ```python
   # 对相似 CSI 模式缓存结果
   @lru_cache(maxsize=128)
   def _get_cached_pose(self, csi_hash: str) -> Optional[Dict]:
       return self._pose_cache.get(csi_hash)
   ```

5. **动态置信度阈值**
   ```python
   # 根据历史表现动态调整阈值
   def _adaptive_threshold(self) -> float:
       if self.stats["total_processed"] > 100:
           return max(0.3, self.stats["average_confidence"] * 0.8)
       return self.settings.pose_confidence_threshold
   ```

6. **性能监控**
   ```python
   # 添加详细的性能指标
   async def process_csi_data(self, csi_data: np.ndarray, metadata: Dict[str, Any]):
       timings = {}
       
       start = time.time()
       processed_csi = await self._process_csi(csi_data, metadata)
       timings['csi_processing'] = time.time() - start
       
       start = time.time()
       poses = await self._estimate_poses(processed_csi, metadata)
       timings['inference'] = time.time() - start
       
       # 记录详细时序
       self.logger.debug(f"Processing timings: {timings}")
   ```

7. **错误恢复机制**
   ```python
   async def _estimate_poses(self, csi_data: np.ndarray, metadata: Dict[str, Any]):
       max_retries = 3
       for attempt in range(max_retries):
           try:
               return await self._do_estimate(csi_data, metadata)
           except torch.cuda.OutOfMemoryError:
               torch.cuda.empty_cache()
               await asyncio.sleep(0.1)
           except Exception as e:
               if attempt == max_retries - 1:
                   raise
               await asyncio.sleep(0.1)
   ```
