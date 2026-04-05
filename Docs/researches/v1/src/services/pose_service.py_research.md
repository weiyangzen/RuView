# v1/src/services/pose_service.py 研究文档

## 场景与职责

`PoseService` 是 WiFi-DensePose 系统的核心姿态估计服务，负责从 CSI（Channel State Information）数据中估计人体姿态。该服务实现了从 CSI 数据到人体姿态的完整处理流程，包括 CSI 预处理、模态转换（CSI 到视觉特征）、姿态估计和后处理。

**核心职责：**
- CSI 数据预处理：噪声去除、相位解缠绕、特征提取
- 模态转换：将 CSI 数据转换为视觉特征空间
- 姿态估计：使用 DensePose 模型估计人体姿态
- 人体检测：检测场景中的人数和位置
- 活动分类：识别人体活动（站立、行走、坐下等）
- 校准管理：支持系统校准流程
- API 接口：为 REST API 和 WebSocket 提供姿态数据

**适用场景：**
- 实时姿态估计：处理来自硬件服务的 CSI 数据流
- API 查询：响应姿态估计请求
- 区域监控：提供区域人数统计和活动检测
- 历史数据分析：存储和查询历史姿态数据

## 功能点目的

| 功能点 | 目的 | 实现细节 |
|--------|------|----------|
| CSIProcessor | 处理原始 CSI 数据 | 噪声过滤、窗口化、归一化、特征提取 |
| PhaseSanitizer | 相位数据清洗 | 解缠绕、异常值去除、平滑、噪声过滤 |
| DensePoseHead | 姿态估计模型 | 身体部位分割、UV 坐标回归 |
| ModalityTranslationNetwork | 模态转换网络 | CSI 特征到视觉特征的转换 |
| 姿态解析 | 从模型输出提取姿态信息 | 关键点、边界框、置信度、活动分类 |
| Mock 数据支持 | 开发和测试支持 | `mock_pose_data` 模式生成模拟姿态 |
| 校准流程 | 系统校准 | 5 秒基线噪声收集 |
| WebSocket 流支持 | 实时数据流 | `get_current_pose_data()` 方法 |

## 具体技术实现

### 关键数据结构

```python
# 行 52-58: 处理统计
self.stats = {
    "total_processed": 0,
    "successful_detections": 0,
    "failed_detections": 0,
    "average_confidence": 0.0,
    "processing_time_ms": 0.0
}

# 行 43-49: 校准状态
self._calibration_in_progress: bool = False
self._calibration_id: Optional[str] = None
self._calibration_start: Optional[datetime] = None
```

### 初始化流程

```
initialize()
├── 初始化 CSIProcessor
│   ├── buffer_size: settings.csi_buffer_size
│   ├── sampling_rate: settings.csi_sampling_rate (默认 1000)
│   ├── window_size: settings.csi_window_size (默认 512)
│   ├── overlap: settings.csi_overlap (默认 0.5)
│   ├── noise_threshold: settings.csi_noise_threshold (默认 0.1)
│   ├── human_detection_threshold: settings.csi_human_detection_threshold (默认 0.8)
│   ├── smoothing_factor: settings.csi_smoothing_factor (默认 0.9)
│   ├── max_history_size: settings.csi_max_history_size (默认 500)
│   ├── num_subcarriers: 56
│   └── num_antennas: 3
├── 初始化 PhaseSanitizer
│   ├── unwrapping_method: 'numpy'
│   ├── outlier_threshold: 3.0
│   ├── smoothing_window: 5
│   ├── enable_outlier_removal: True
│   ├── enable_smoothing: True
│   ├── enable_noise_filtering: True
│   └── noise_threshold: settings.csi_noise_threshold
└── 初始化模型（非 mock 模式）
    ├── DensePoseHead (姿态估计)
    └── ModalityTranslationNetwork (模态转换)
```

### CSI 数据处理流程

```
process_csi_data(csi_data, metadata)
├── _process_csi(csi_data, metadata)
│   ├── 创建 CSIData 对象
│   │   ├── amplitude: 从输入提取或计算
│   │   ├── phase: 从输入提取或归零
│   │   └── 元数据：频率、带宽、子载波数等
│   ├── 调用 csi_processor.process_csi_data()
│   ├── 添加到历史记录
│   └── 提取特征（幅度 + 相位）
├── _estimate_poses(processed_csi, metadata)
│   ├── Mock 模式: 生成模拟姿态
│   └── 生产模式:
│       ├── 转换为 PyTorch 张量
│       ├── 模态转换: modality_translator(csi_tensor)
│       ├── 姿态估计: densepose_model(visual_features)
│       └── 解析输出: _parse_pose_outputs()
└── _update_stats() - 更新统计信息
```

### 姿态输出解析

```python
# 行 277-319: 解析模型输出
def _parse_pose_outputs(self, outputs: torch.Tensor) -> List[Dict[str, Any]]:
    poses = []
    batch_size = outputs.shape[0]
    
    for i in range(batch_size):
        output_i = outputs[i]
        
        # 提取置信度（第一个通道）
        confidence = float(torch.sigmoid(output_i[0]).item())
        
        # 提取关键点（17 个关键点 × 3 值：x, y, confidence）
        keypoints = self._extract_keypoints_from_output(output_i)
        
        # 提取边界框（4 值：x, y, width, height）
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

### 关键点提取

```python
# 行 321-362: 提取 17 个关键点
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

### 活动分类

```python
# 行 406-424: 基于特征范数的活动分类
def _classify_activity(self, features: torch.Tensor) -> str:
    feature_norm = float(torch.norm(features).item())
    # 基于特征幅度的阈值分类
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

### 校准流程

```python
# 行 696-714: 校准管理
async def start_calibration(self):
    calibration_id = str(uuid.uuid4())
    self._calibration_id = calibration_id
    self._calibration_in_progress = True
    self._calibration_start = datetime.now()
    return calibration_id

async def run_calibration(self, calibration_id):
    # 收集 5 秒基线噪声
    await asyncio.sleep(5)
    self._calibration_in_progress = False
    self._calibration_id = None

async def get_calibration_status(self):
    if self._calibration_in_progress:
        elapsed = (datetime.now() - self._calibration_start).total_seconds()
        progress = min(100.0, (elapsed / 5.0) * 100.0)
        return {
            "is_calibrating": True,
            "progress_percent": round(progress, 1),
            "estimated_remaining_minutes": max(0.0, (5.0 - elapsed) / 60.0),
        }
    return {"is_calibrating": False, "progress_percent": 100}
```

## 关键代码路径与文件引用

### 依赖的模块

| 模块路径 | 用途 | 导入位置 |
|----------|------|----------|
| `src.config.settings.Settings` | 应用配置 | 行 17 |
| `src.config.domains.DomainConfig` | 域配置 | 行 18 |
| `src.core.csi_processor.CSIProcessor` | CSI 数据处理 | 行 19 |
| `src.core.phase_sanitizer.PhaseSanitizer` | 相位数据清洗 | 行 20 |
| `src.models.densepose_head.DensePoseHead` | 姿态估计模型 | 行 21 |
| `src.models.modality_translation.ModalityTranslationNetwork` | 模态转换网络 | 行 22 |
| `src.hardware.csi_extractor.CSIData` | CSI 数据结构 | 行 186（延迟导入） |
| `src.testing.mock_pose_generator` | Mock 数据生成 | 行 403（条件导入） |

### 调用方

| 文件路径 | 调用方法 | 用途 |
|----------|----------|------|
| `v1/src/services/orchestrator.py:88-90` | `initialize()`, `start()` | 编排器管理生命周期 |
| `v1/src/api/dependencies.py:26-34` | `PoseService()` | 依赖注入获取实例 |
| `v1/src/api/routers/pose.py` | `estimate_poses()`, `get_zone_occupancy()` | REST API 端点 |
| `v1/src/api/websocket/pose_stream.py:88` | `get_current_pose_data()` | WebSocket 流 |
| `v1/src/services/health_check.py:282-321` | `get_status()` | 健康检查 |

### 配置项依赖

| 配置项 | 类型 | 默认值 | 用途 |
|--------|------|--------|------|
| `mock_pose_data` | bool | False | 是否使用模拟姿态数据 |
| `pose_model_path` | Optional[str] | None | 姿态模型权重路径 |
| `pose_confidence_threshold` | float | 0.5 | 姿态检测置信度阈值 |
| `pose_max_persons` | int | 10 | 最大检测人数 |
| `pose_processing_batch_size` | int | 32 | 批处理大小 |
| `csi_buffer_size` | int | 1000 | CSI 缓冲区大小 |
| `csi_sampling_rate` | int | 1000 | CSI 采样率 |
| `csi_window_size` | int | 512 | 处理窗口大小 |
| `csi_overlap` | float | 0.5 | 窗口重叠率 |
| `csi_noise_threshold` | float | 0.1 | 噪声阈值 |
| `csi_human_detection_threshold` | float | 0.8 | 人体检测阈值 |
| `csi_smoothing_factor` | float | 0.9 | 平滑因子 |
| `csi_max_history_size` | int | 500 | 最大历史记录数 |

## 依赖与外部交互

### 模型架构

```
Input CSI Data (batch, channels, height, width)
    ↓
ModalityTranslationNetwork
├── Encoder (Conv2d layers)
│   └── 输入: 64 channels
│   └── 隐藏: [128, 256, 512] channels
│   └── 输出: 512 channels
├── Attention (可选 MultiheadAttention)
└── Decoder (ConvTranspose2d layers)
    └── 输出: 256 channels (视觉特征)
    ↓
DensePoseHead
├── Shared Conv (特征处理)
├── Segmentation Head (身体部位分类)
│   └── 输出: num_body_parts + 1 (含背景)
└── UV Regression Head (UV 坐标回归)
    └── 输出: 2 channels (U, V)
    ↓
Post-processing
├── _parse_pose_outputs() - 解析检测框和置信度
├── _extract_keypoints_from_output() - 提取 17 个关键点
├── _extract_bbox_from_output() - 提取边界框
└── _classify_activity() - 活动分类
```

### Mock 模式与生产模式差异

| 特性 | Mock 模式 (`mock_pose_data=True`) | 生产模式 |
|------|-----------------------------------|----------|
| 姿态数据来源 | `generate_mock_poses()` | 模型推理 |
| CSI 数据处理 | 完整流程 | 完整流程 |
| 模型加载 | 跳过 | 加载 DensePose + ModalityTranslation |
| 历史数据 | `generate_mock_historical_data()` | 返回空/实际统计 |
| 区域统计 | `generate_mock_zone_occupancy()` | 基于实时数据 |

### API 方法映射

| API 方法 | 内部调用 | 说明 |
|----------|----------|------|
| `estimate_poses()` | `_estimate_poses()` | 主要姿态估计接口 |
| `get_zone_occupancy()` | `estimate_poses()` 或 mock | 区域人数统计 |
| `get_zones_summary()` | `estimate_poses()` 或 mock | 所有区域汇总 |
| `get_historical_data()` | mock 或空数据 | 历史数据查询 |
| `get_recent_activities()` | mock 或空列表 | 最近活动 |
| `get_statistics()` | `self.stats` 或 mock | 处理统计 |

## 风险、边界与改进建议

### 潜在风险

1. **模型未实际加载权重**
   - 行 111-119: DensePose 模型初始化但未加载预训练权重
   - 注释显示加载代码被注释掉：`# model_state = torch.load(...)`
   - 生产环境需要实现权重加载机制

2. **Mock 数据误用风险**
   - 行 4-6: 文档强调生产路径不使用随机数据
   - 但 `mock_pose_data` 配置错误可能导致生产环境使用模拟数据
   - 建议添加环境检查，禁止生产环境启用 mock

3. **活动分类过于简单**
   - 行 406-424: 仅基于特征范数的阈值分类
   - 没有使用训练好的分类器
   - 分类准确性可能较低

4. **关键点坐标归一化**
   - 行 353-355: 使用 `sigmoid` 将坐标归一化到 [0, 1]
   - 但注释没有说明坐标系的定义（相对于图像还是边界框）

5. **内存使用**
   - CSI 处理器维护 500 条历史记录
   - 每个记录包含完整的 CSI 数据
   - 高频率采集时可能占用大量内存

### 边界情况

1. **CSI 数据维度不匹配**
   - 行 190-195: 处理 1D 和 2D 输入的不同逻辑
   - 如果输入维度不符合预期，可能导致错误

2. **模型输出维度不足**
   - 行 349-360: 如果模型输出维度不足以包含所有关键点，返回零值
   - 这可能导致姿态检测失败但无错误提示

3. **校准状态竞争**
   - 校准状态使用实例变量存储
   - 并发调用 `start_calibration()` 可能导致状态混乱

4. **空姿态结果处理**
   - 行 430-440: 统计更新时处理空姿态列表
   - 但 API 层可能期望至少返回空列表

### 改进建议

1. **实现模型权重加载**
   ```python
   async def _initialize_models(self):
       if self.settings.pose_model_path:
           self.densepose_model = DensePoseHead(self._get_model_config())
           if os.path.exists(self.settings.pose_model_path):
               state_dict = torch.load(self.settings.pose_model_path, map_location='cpu')
               self.densepose_model.load_state_dict(state_dict)
               self.logger.info(f"Loaded DensePose model from {self.settings.pose_model_path}")
           else:
               self.logger.warning(f"Model file not found: {self.settings.pose_model_path}")
       # ...
   ```

2. **添加生产环境 Mock 保护**
   ```python
   async def initialize(self):
       if self.settings.is_production and self.settings.mock_pose_data:
           raise RuntimeError(
               "mock_pose_data cannot be enabled in production environment. "
               "Set mock_pose_data=False or use development/staging environment."
           )
       # ... 现有代码
   ```

3. **实现真正的活动分类器**
   ```python
   class ActivityClassifier(nn.Module):
       """基于时序 CSI 特征的活动分类器"""
       
       def __init__(self, input_dim: int, num_classes: int):
           super().__init__()
           self.lstm = nn.LSTM(input_dim, 128, num_layers=2, batch_first=True)
           self.classifier = nn.Linear(128, num_classes)
       
       def forward(self, x: torch.Tensor) -> torch.Tensor:
           lstm_out, _ = self.lstm(x)
           return self.classifier(lstm_out[:, -1, :])
   ```

4. **添加坐标系文档和验证**
   ```python
   def _extract_keypoints_from_output(self, output: torch.Tensor) -> List[Dict[str, Any]]:
       """
       Extract keypoints in normalized coordinates [0, 1].
       
       Coordinates are relative to the bounding box:
       - (0, 0) = top-left of bounding box
       - (1, 1) = bottom-right of bounding box
       """
       # ... 现有代码
   ```

5. **实现 CSI 历史记录的 LRU 缓存**
   ```python
   from collections import OrderedDict
   
   class CSIHISTORY:
       def __init__(self, max_size: int):
           self._cache = OrderedDict()
           self._max_size = max_size
       
       def add(self, key: str, data: CSIData):
           if key in self._cache:
               self._cache.move_to_end(key)
           else:
               if len(self._cache) >= self._max_size:
                   self._cache.popitem(last=False)
               self._cache[key] = data
   ```

6. **添加校准互斥锁**
   ```python
   import asyncio
   
   def __init__(self, settings: Settings, domain_config: DomainConfig):
       # ... 现有代码
       self._calibration_lock = asyncio.Lock()
   
   async def start_calibration(self):
       async with self._calibration_lock:
           if self._calibration_in_progress:
               raise RuntimeError("Calibration already in progress")
           # ... 现有代码
   ```

7. **实现批量姿态估计**
   ```python
   async def batch_estimate_poses(self, csi_batch: List[np.ndarray]) -> List[Dict[str, Any]]:
       """批量处理 CSI 数据，提高吞吐量"""
       # 堆叠批次
       batch_tensor = torch.stack([self._preprocess(csi) for csi in csi_batch])
       
       with torch.no_grad():
           visual_features = self.modality_translator(batch_tensor)
           pose_outputs = self.densepose_model(visual_features)
       
       # 解析批次结果
       return [self._parse_pose_outputs(output.unsqueeze(0)) for output in pose_outputs]
   ```

8. **添加姿态追踪**
   ```python
   class PoseTracker:
       """跨帧追踪同一人"""
       
       def __init__(self, max_age: int = 5):
           self.tracks = {}
           self.next_id = 0
           self.max_age = max_age
       
       def update(self, detections: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
           # 使用匈牙利算法匹配检测和轨迹
           # 更新轨迹或创建新轨迹
           pass
   ```
