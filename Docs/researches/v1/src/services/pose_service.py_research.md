# v1/src/services/pose_service.py 研究文档

## 场景与职责

`PoseService` 是 WiFi-DensePose 系统的核心算法服务，负责将 CSI（Channel State Information）数据转换为人体姿态估计结果。该服务实现了从 WiFi 信号到人体姿态的端到端处理流程，包括 CSI 数据预处理、模态转换、姿态估计、结果后处理等关键环节。

### 核心职责
1. **CSI 数据预处理**: 通过 `CSIProcessor` 处理原始 CSI 数据，提取有效特征
2. **相位数据清洗**: 通过 `PhaseSanitizer` 清洗相位数据，去除噪声和异常
3. **模态转换**: 通过 `ModalityTranslationNetwork` 将 CSI 特征转换为视觉特征空间
4. **姿态估计**: 通过 `DensePoseHead` 模型生成人体姿态检测结果
5. **结果后处理**: 解析模型输出，生成结构化姿态数据（关键点、边界框、活动分类）
6. **API 接口支持**: 为 REST API 和 WebSocket 提供姿态估计接口

## 功能点目的

### 1. 姿态估计流程
```
CSI Data → CSIProcessor → PhaseSanitizer → ModalityTranslationNetwork → DensePoseHead → Pose Detections
```

### 2. 处理模式
- **生产模式**: 使用真实 CSI 数据和训练好的神经网络模型
- **Mock 模式**: 使用模拟数据生成器，用于开发和测试

### 3. 核心组件
| 组件 | 类 | 功能 |
|-----|---|------|
| CSI 处理器 | `CSIProcessor` | 噪声去除、特征提取、人类检测 |
| 相位清洗器 | `PhaseSanitizer` | 相位解卷绕、异常值去除、平滑 |
| 模态转换网络 | `ModalityTranslationNetwork` | CSI → 视觉特征空间转换 |
| 姿态估计头 | `DensePoseHead` | 人体姿态估计 |

## 具体技术实现

### 关键数据结构

```python
# 行 52-58: 处理统计
self.stats = {
    "total_processed": 0,         # 总处理次数
    "successful_detections": 0,   # 成功检测次数
    "failed_detections": 0,       # 失败检测次数
    "average_confidence": 0.0,    # 平均置信度
    "processing_time_ms": 0.0     # 平均处理时间
}

# 行 42-49: 校准状态
self._calibration_in_progress: bool = False
self._calibration_id: Optional[str] = None
self._calibration_start: Optional[datetime] = None
```

### 核心流程

#### 1. 初始化流程（`initialize()`，行 60-105）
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
    
    # 2. 初始化相位清洗器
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
    
    # 3. 初始化神经网络模型（非 mock 模式）
    if not self.settings.mock_pose_data:
        await self._initialize_models()
```

#### 2. 模型初始化（`_initialize_models()`，行 107-136）
```python
async def _initialize_models(self):
    # 1. 初始化 DensePose 模型
    if self.settings.pose_model_path:
        self.densepose_model = DensePoseHead()
        # TODO: 加载模型权重
        # model_state = torch.load(self.settings.pose_model_path)
        # self.densepose_model.load_state_dict(model_state)
    else:
        self.logger.warning("No pose model path provided, using default model")
        self.densepose_model = DensePoseHead()
    
    # 2. 初始化模态转换网络
    config = {
        'input_channels': 64,      # CSI 数据通道
        'hidden_channels': [128, 256, 512],
        'output_channels': 256,    # 视觉特征通道
        'use_attention': True
    }
    self.modality_translator = ModalityTranslationNetwork(config)
    
    # 3. 设置评估模式
    self.densepose_model.eval()
    self.modality_translator.eval()
```

#### 3. CSI 数据处理（`_process_csi()`，行 183-232）
```python
async def _process_csi(self, csi_data: np.ndarray, metadata: Dict[str, Any]) -> np.ndarray:
    # 1. 创建 CSIData 对象
    from src.hardware.csi_extractor import CSIData
    
    csi_data_obj = CSIData(
        timestamp=metadata.get("timestamp", datetime.now()),
        amplitude=amplitude,
        phase=phase,
        frequency=metadata.get("frequency", 5.0),      # 5 GHz 默认
        bandwidth=metadata.get("bandwidth", 20.0),     # 20 MHz 默认
        num_subcarriers=metadata.get("num_subcarriers", 56),
        num_antennas=metadata.get("num_antennas", 3),
        snr=metadata.get("snr", 20.0),                 # 20 dB 默认
        metadata=metadata
    )
    
    # 2. 处理 CSI 数据
    detection_result = await self.csi_processor.process_csi_data(csi_data_obj)
    
    # 3. 添加到历史记录
    self.csi_processor.add_to_history(csi_data_obj)
    
    # 4. 提取特征并清洗相位
    if detection_result and detection_result.features:
        amplitude_data = detection_result.features.amplitude_mean
        
        if hasattr(detection_result.features, 'phase_difference'):
            phase_data = detection_result.features.phase_difference
            sanitized_phase = self.phase_sanitizer.sanitize(phase_data)
            return np.concatenate([amplitude_data, sanitized_phase])
        
        return amplitude_data
```

#### 4. 姿态估计（`_estimate_poses()`，行 234-275）
```python
async def _estimate_poses(self, csi_data: np.ndarray, metadata: Dict[str, Any]) -> List[Dict[str, Any]]:
    if self.settings.mock_pose_data:
        return self._generate_mock_poses()
    
    # 1. 转换为 PyTorch 张量
    csi_tensor = torch.from_numpy(csi_data).float()
    if len(csi_tensor.shape) == 2:
        csi_tensor = csi_tensor.unsqueeze(0)  # 添加 batch 维度
    
    # 2. 模态转换（CSI → 视觉特征）
    with torch.no_grad():
        visual_features = self.modality_translator(csi_tensor)
        
        # 3. 姿态估计
        pose_outputs = self.densepose_model(visual_features)
    
    # 4. 解析模型输出
    poses = self._parse_pose_outputs(pose_outputs)
    
    # 5. 按置信度过滤
    filtered_poses = [
        pose for pose in poses 
        if pose.get("confidence", 0.0) >= self.settings.pose_confidence_threshold
    ]
    
    # 6. 限制人数
    if len(filtered_poses) > self.settings.pose_max_persons:
        filtered_poses = sorted(
            filtered_poses, 
            key=lambda x: x.get("confidence", 0.0), 
            reverse=True
        )[:self.settings.pose_max_persons]
    
    return filtered_poses
```

#### 5. 模型输出解析（`_parse_pose_outputs()`，行 277-319）
```python
def _parse_pose_outputs(self, outputs: torch.Tensor) -> List[Dict[str, Any]]:
    poses = []
    batch_size = outputs.shape[0]
    
    for i in range(batch_size):
        output_i = outputs[i] if len(outputs.shape) > 1 else outputs
        
        # 提取置信度（第一个输出通道）
        confidence = float(torch.sigmoid(output_i[0]).item())
        
        # 提取关键点（17 个关键点 × 3 个值：x, y, confidence）
        keypoints = self._extract_keypoints_from_output(output_i)
        
        # 提取边界框（4 个值：x, y, width, height）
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

#### 6. 关键点提取（`_extract_keypoints_from_output()`，行 321-362）
```python
def _extract_keypoints_from_output(self, output: torch.Tensor) -> List[Dict[str, Any]]:
    keypoint_names = [
        "nose", "left_eye", "right_eye", "left_ear", "right_ear",
        "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
        "left_wrist", "right_wrist", "left_hip", "right_hip",
        "left_knee", "right_knee", "left_ankle", "right_ankle",
    ]
    
    keypoints = []
    kp_start = 1  # 跳过置信度
    values_per_kp = 3  # x, y, confidence
    total_kp_values = len(keypoint_names) * values_per_kp
    
    if output.shape[0] >= kp_start + total_kp_values:
        kp_data = output[kp_start:kp_start + total_kp_values]
        for j, name in enumerate(keypoint_names):
            offset = j * values_per_kp
            x = float(torch.sigmoid(kp_data[offset]).item())
            y = float(torch.sigmoid(kp_data[offset + 1]).item())
            conf = float(torch.sigmoid(kp_data[offset + 2]).item())
            keypoints.append({"name": name, "x": x, "y": y, "confidence": conf})
    else:
        # 输出维度不足，返回零值
        for name in keypoint_names:
            keypoints.append({"name": name, "x": 0.0, "y": 0.0, "confidence": 0.0})
    
    return keypoints
```

#### 7. 活动分类（`_classify_activity()`，行 406-424）
```python
def _classify_activity(self, features: torch.Tensor) -> str:
    """基于特征向量范数进行简单活动分类"""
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

### API 接口方法

#### 姿态估计 API（`estimate_poses()`，行 491-580）
```python
async def estimate_poses(self, zone_ids=None, confidence_threshold=None, 
                        max_persons=None, include_keypoints=True, 
                        include_segmentation=False, csi_data: Optional[np.ndarray] = None):
    """
    姿态估计主 API
    
    Args:
        zone_ids: 区域 ID 列表
        confidence_threshold: 置信度阈值
        max_persons: 最大检测人数
        include_keypoints: 是否包含关键点
        include_segmentation: 是否包含分割掩码
        csi_data: CSI 数据数组（生产模式必需）
    """
    if csi_data is None and not self.settings.mock_pose_data:
        raise NotImplementedError("生产模式需要提供 CSI 数据")
    
    if csi_data is not None:
        # 处理真实 CSI 数据
        result = await self.process_csi_data(csi_data, metadata)
    else:
        # Mock 模式：生成模拟姿态
        from src.testing.mock_pose_generator import generate_mock_poses
        mock_poses = generate_mock_poses(max_persons=max_persons)
        # ... 格式化结果
    
    return formatted_result
```

#### 区域占用查询（`get_zone_occupancy()`，行 588-610）
```python
async def get_zone_occupancy(self, zone_id: str):
    """获取指定区域的当前占用情况"""
    if self.settings.mock_pose_data:
        from src.testing.mock_pose_generator import generate_mock_zone_occupancy
        return generate_mock_zone_occupancy(zone_id)
    
    # 生产模式：无实时 CSI 数据时返回空结果
    return {
        "count": 0,
        "max_occupancy": 10,
        "persons": [],
        "timestamp": datetime.now(),
        "note": "No real-time CSI data available.",
    }
```

### 校准流程（行 692-735）
```python
async def start_calibration(self):
    """启动校准过程"""
    import uuid
    calibration_id = str(uuid.uuid4())
    self._calibration_id = calibration_id
    self._calibration_in_progress = True
    self._calibration_start = datetime.now()
    return calibration_id

async def run_calibration(self, calibration_id):
    """执行校准：收集 5 秒基线 CSI 统计"""
    await asyncio.sleep(5)  # 收集 5 秒数据
    self._calibration_in_progress = False
    self._calibration_id = None

async def get_calibration_status(self):
    """获取校准进度"""
    if self._calibration_in_progress:
        elapsed = (datetime.now() - self._calibration_start).total_seconds()
        progress = min(100.0, (elapsed / 5.0) * 100.0)
        return {
            "is_calibrating": True,
            "progress_percent": round(progress, 1),
            "current_step": "collecting_baseline",
        }
    return {"is_calibrating": False, "progress_percent": 100}
```

## 关键代码路径与文件引用

### 内部依赖
```
pose_service.py
├── src.config.settings.Settings
├── src.config.domains.DomainConfig
├── src.core.csi_processor.CSIProcessor
├── src.core.phase_sanitizer.PhaseSanitizer
├── src.models.densepose_head.DensePoseHead
├── src.models.modality_translation.ModalityTranslationNetwork
└── src.hardware.csi_extractor.CSIData (延迟导入)
```

### 被调用路径
```
src/services/orchestrator.py
└── _initialize_application_services() 中初始化

src/api/dependencies.py
└── get_pose_service() 工厂函数

src/api/websocket/pose_stream.py
└── PoseStreamHandler 依赖

src/services/health_check.py
└── _check_pose_health()
```

### Mock 数据生成器
```
src/testing/mock_pose_generator.py
├── generate_mock_poses()
├── generate_mock_zone_occupancy()
├── generate_mock_zones_summary()
├── generate_mock_historical_data()
├── generate_mock_recent_activities()
└── generate_mock_statistics()
```

## 依赖与外部交互

### 外部库依赖

| 库 | 用途 | 版本要求 |
|---|------|---------|
| `numpy` | 数值计算 | >= 1.20 |
| `torch` | 神经网络推理 | >= 1.9 |

### 配置依赖

| 配置项 | 来源 | 用途 |
|-------|------|------|
| `mock_pose_data` | `Settings` | 是否使用模拟数据 |
| `pose_model_path` | `Settings` | 模型权重文件路径 |
| `pose_confidence_threshold` | `Settings` | 检测置信度阈值 |
| `pose_max_persons` | `Settings` | 最大检测人数 |
| `pose_processing_batch_size` | `Settings` | 批处理大小 |
| `csi_buffer_size` | `Settings` | CSI 缓冲区大小 |
| `csi_sampling_rate` | `Settings` | CSI 采样率 |
| `csi_window_size` | `Settings` | 处理窗口大小 |
| `csi_noise_threshold` | `Settings` | 噪声阈值 |

### 延迟导入
```python
# 行 186: CSI 数据处理
from src.hardware.csi_extractor import CSIData

# 行 403: Mock 姿态生成
from src.testing.mock_pose_generator import generate_mock_poses

# 行 529: Mock 模式
from src.testing.mock_pose_generator import generate_mock_poses
```

## 风险、边界与改进建议

### 当前风险

#### 1. **模型权重未加载**
- **风险**: `_initialize_models()` 中模型权重加载代码被注释，实际使用随机初始化权重
- **影响**: 生产模式下姿态估计结果无意义
- **代码位置**: 行 114-115
- **建议**: 实现模型权重加载逻辑或明确抛出异常

#### 2. **活动分类过于简化**
- **风险**: `_classify_activity()` 仅基于特征范数阈值判断，准确性低
- **建议**: 训练专门的活动分类器或引入时序模型

#### 3. **Mock 模式与生产模式差异大**
- **风险**: 开发和测试使用 Mock 数据，可能与真实 CSI 数据分布差异大
- **缓解**: Mock 数据生成器独立在 `src/testing` 模块，代码中明确区分

#### 4. **GPU 内存管理缺失**
- **风险**: 未实现 GPU 内存清理，长时间运行可能导致 OOM
- **建议**: 添加 `torch.cuda.empty_cache()` 调用

#### 5. **无 CSI 数据时的行为不一致**
- **风险**: 不同 API 在无 CSI 数据时行为不一致（有的抛出异常，有的返回空结果）
- **建议**: 统一错误处理策略

### 边界条件

| 边界条件 | 处理方式 |
|---------|---------|
| CSI 数据为 None（生产模式） | 抛出 NotImplementedError |
| 模型输出维度不足 | 返回零值关键点（行 357-360）|
| 检测人数超过限制 | 按置信度排序截取（行 264-269）|
| 置信度低于阈值 | 过滤掉该检测结果 |
| 校准进行中 | 返回进度信息 |
| 服务未启动 | 抛出 RuntimeError（行 153-154）|

### 改进建议

#### 1. **模型权重管理**
```python
async def _initialize_models(self):
    if self.settings.pose_model_path:
        if not os.path.exists(self.settings.pose_model_path):
            raise FileNotFoundError(f"Model file not found: {self.settings.pose_model_path}")
        
        self.densepose_model = DensePoseHead()
        state_dict = torch.load(self.settings.pose_model_path, map_location='cpu')
        self.densepose_model.load_state_dict(state_dict)
        self.logger.info(f"Loaded model from {self.settings.pose_model_path}")
    else:
        raise ValueError("pose_model_path is required for production mode")
```

#### 2. **批处理优化**
```python
# 当前逐条处理，建议支持批处理
async def process_csi_batch(self, csi_batch: List[np.ndarray]) -> List[Dict]:
    """批量处理 CSI 数据，提高 GPU 利用率"""
    batch_tensor = torch.stack([self._preprocess(csi) for csi in csi_batch])
    with torch.no_grad():
        features = self.modality_translator(batch_tensor)
        outputs = self.densepose_model(features)
    return [self._parse_output(out) for out in outputs]
```

#### 3. **结果缓存**
```python
# 添加短期缓存避免重复计算
from functools import lru_cache

def _get_cache_key(csi_data: np.ndarray) -> str:
    return hash(csi_data.tobytes())

async def process_csi_data(self, csi_data: np.ndarray, ...):
    cache_key = self._get_cache_key(csi_data)
    if cache_key in self._result_cache:
        return self._result_cache[cache_key]
    # ... 处理逻辑
    self._result_cache[cache_key] = result
```

#### 4. **多帧融合**
```python
# 利用时序信息提高检测稳定性
async def _estimate_poses_with_temporal_fusion(self, csi_data: np.ndarray):
    # 获取最近 N 帧的检测结果
    recent_results = self._get_recent_results(n=5)
    
    # 当前帧检测
    current_result = await self._estimate_poses(csi_data)
    
    # 时序融合（如卡尔曼滤波）
    fused_result = self._temporal_fusion(current_result, recent_results)
    return fused_result
```

#### 5. **模型量化优化**
```python
# 生产环境使用量化模型提高推理速度
async def _initialize_models(self):
    # ... 加载模型后量化
    if self.settings.enable_model_quantization:
        self.densepose_model = torch.quantization.quantize_dynamic(
            self.densepose_model, {torch.nn.Linear}, dtype=torch.qint8
        )
```

#### 6. **A/B 测试支持**
```python
# 支持多模型版本并行运行
async def estimate_poses(self, ...):
    if self.settings.model_ab_test:
        # 同时运行新旧模型
        result_v1 = await self._estimate_with_model(self.densepose_model_v1, csi_data)
        result_v2 = await self._estimate_with_model(self.densepose_model_v2, csi_data)
        # 记录对比指标
        await self._log_ab_test_metrics(result_v1, result_v2)
        return result_v2  # 默认返回新版本
```

### 文件元数据
- **文件大小**: 35,886 bytes
- **行数**: 856 行
- **类数量**: 1（PoseService）
- **方法数量**: 35 个
- **复杂度**: 高（涉及神经网络推理、多阶段数据处理、API 接口）
- **维护优先级**: 极高（核心算法服务）
