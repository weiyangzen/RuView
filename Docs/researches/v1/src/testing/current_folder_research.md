# v1/src/testing 深度研究文档

## 研究范围

本研究覆盖 `/home/sansha/Github/RuView/v1/src/testing/` 目录及其所有依赖上下文，包括：
- 核心测试模块：`__init__.py`, `mock_csi_generator.py`, `mock_pose_generator.py`
- 调用方：`RouterInterface`, `PoseService`, `HardwareService`
- 被调用方：`numpy`, `random`, `datetime` 等标准库
- 配置：`Settings` 中的 mock 相关配置
- 相关测试：`tests/fixtures/csi_data.py`, `tests/mocks/hardware_mocks.py`

---

## 1. 场景与职责

### 1.1 核心定位

`v1/src/testing/` 是 WiFi-DensePose 系统的**模拟数据生成模块**，专门用于开发和测试环境。该模块遵循严格的隔离原则：

- **仅用于开发/测试**：所有生成的数据都是合成的，不代表真实 WiFi 信号或人体姿态
- **显式开关控制**：通过 `mock_mode` 和 `mock_pose_data` 配置显式启用
- **警告横幅机制**：首次使用时会输出醒目的警告日志

### 1.2 使用场景

| 场景 | 使用的生成器 | 调用方 | 目的 |
|------|-------------|--------|------|
| 无硬件开发 | `MockCSIGenerator` | `RouterInterface` | 在没有真实路由器的情况下开发 CSI 数据处理逻辑 |
| 姿态估计算法开发 | `generate_mock_poses` | `PoseService` | 在没有训练好的模型时开发姿态估计算法 |
| API 接口测试 | 全部 | 测试用例 | 验证 API 响应格式和业务逻辑 |
| 集成测试 | 全部 | `tests/` 目录 | 端到端系统测试 |
| 演示/原型 | 全部 | CLI/Web UI | 向用户展示系统功能 |

### 1.3 架构中的位置

```
┌─────────────────────────────────────────────────────────────────┐
│                         应用层 (App/CLI)                         │
├─────────────────────────────────────────────────────────────────┤
│  PoseService        │  HardwareService      │  其他服务          │
│  (mock_pose_data)   │  (mock_hardware)      │                   │
├─────────────────────────────────────────────────────────────────┤
│  RouterInterface    │  CSIProcessor         │  Model Inference   │
│  (mock_mode)        │                       │                   │
├─────────────────────────────────────────────────────────────────┤
│                    v1/src/testing/ (本模块)                      │
│  ┌─────────────────┐  ┌──────────────────────────────────────┐  │
│  │ MockCSIGenerator│  │ mock_pose_generator                  │  │
│  │ - generate()    │  │ - generate_mock_poses()              │  │
│  │ - configure()   │  │ - generate_mock_keypoints()          │  │
│  │ - get_router_info()│ │ - generate_mock_bounding_box()    │  │
│  └─────────────────┘  │ - generate_mock_zone_occupancy()     │  │
│                       │ - generate_mock_zones_summary()      │  │
│                       │ - generate_mock_historical_data()    │  │
│                       │ - generate_mock_recent_activities()  │  │
│                       │ - generate_mock_statistics()         │  │
│                       └──────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 MockCSIGenerator - CSI 数据模拟器

**目的**：生成合成 CSI（Channel State Information）数据，模拟 WiFi 信道状态信息。

**功能列表**：

| 方法 | 功能 | 数据格式 |
|------|------|----------|
| `generate()` | 生成单帧 CSI 数据 | `np.ndarray` shape: `(num_antennas, num_subcarriers, num_samples)` |
| `configure()` | 动态调整生成参数 | 支持采样率、噪声级别、子载波数等 |
| `get_router_info()` | 返回模拟硬件信息 | 字典包含型号、固件版本、天线数等 |
| `show_banner()` | 显示警告横幅 | 日志级别 WARNING |

**模拟的物理特性**：
- 每根天线和子载波的幅度/相位变化
- 模拟人体移动信号（正弦波调制）
- 可配置的高斯噪声
- 帧间时间相干性（通过 `_phase` 状态维护）

### 2.2 mock_pose_generator - 姿态数据模拟器

**目的**：生成合成人体姿态数据，模拟 DensePose 模型输出。

**功能列表**：

| 函数 | 功能 | 数据格式 |
|------|------|----------|
| `generate_mock_poses()` | 生成姿态检测结果列表 | `List[Dict]` 包含 person_id、confidence、keypoints、bbox、activity |
| `generate_mock_keypoints()` | 生成 17 个 COCO 格式关键点 | `List[Dict]` 每个点包含 name、x、y、confidence |
| `generate_mock_bounding_box()` | 生成边界框 | `Dict` 包含 x、y、width、height（归一化坐标） |
| `generate_mock_zone_occupancy()` | 生成区域占用数据 | 人数统计 + 人员详情 |
| `generate_mock_zones_summary()` | 生成多区域汇总 | 总人员数、各区域状态 |
| `generate_mock_historical_data()` | 生成历史数据 | 时间序列聚合数据 + 可选原始数据 |
| `generate_mock_recent_activities()` | 生成近期活动记录 | 活动类型、时间戳、持续时间 |
| `generate_mock_statistics()` | 生成统计信息 | 检测成功率、平均置信度、活动分布 |

**关键点名称（COCO 格式）**：
```python
["nose", "left_eye", "right_eye", "left_ear", "right_ear",
 "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
 "left_wrist", "right_wrist", "left_hip", "right_hip",
 "left_knee", "right_knee", "left_ankle", "right_ankle"]
```

**活动类型**：
- `standing` - 站立
- `sitting` - 坐着
- `walking` - 行走
- `lying` - 躺着

---

## 3. 具体技术实现

### 3.1 MockCSIGenerator 实现细节

#### 3.1.1 初始化参数

```python
MockCSIGenerator(
    num_subcarriers: int = 64,      # OFDM 子载波数量
    num_antennas: int = 4,          # 天线元素数量
    num_samples: int = 100,         # 每帧时间样本数
    noise_level: float = 0.1,       # 高斯噪声标准差
    movement_freq: float = 0.5,     # 模拟人体移动频率 (Hz)
    movement_amplitude: float = 0.3 # 移动引起的 CSI 变化幅度
)
```

#### 3.1.2 信号生成算法

```
对于每个天线 a 和子载波 s:
    
    # 基础幅度（随子载波和天线变化）
    amplitude = base_amplitude 
                * (1 + 0.2 * sin(2π * s / num_subcarriers))  # 子载波变化
                * (1 + 0.1 * a)                               # 天线变化
    
    # 相位（空间 + 频率变化 + 时间相干性）
    phase = _phase 
            + 2π * s / num_subcarriers  # 子载波相位
            + π * a / num_antennas      # 天线相位
    
    # 人体移动调制（正弦波）
    movement = movement_amplitude * sin(2π * movement_freq * time_axis)
    signal_amplitude = amplitude * (1 + movement)
    signal_phase = phase + movement * 0.5
    
    # 复高斯噪声
    noise = N(0, noise_level) + j * N(0, noise_level)
    
    csi_data[a, s, :] = signal_amplitude * exp(j * signal_phase) + noise
```

#### 3.1.3 时间相干性维护

```python
self._phase += self._frequency  # 每帧递增相位，确保时间连续性
```

### 3.2 mock_pose_generator 实现细节

#### 3.2.1 关键点生成

```python
def generate_mock_keypoints() -> List[Dict[str, Any]]:
    for name in keypoint_names:  # 17 个 COCO 关键点
        {
            "name": name,
            "x": random.uniform(0.1, 0.9),      # 归一化坐标 [0.1, 0.9]
            "y": random.uniform(0.1, 0.9),
            "confidence": random.uniform(0.5, 0.95)  # 置信度 [0.5, 0.95]
        }
```

#### 3.2.2 姿态数据结构

```python
{
    "person_id": int,           # 人员 ID (0, 1, 2...)
    "confidence": float,        # 整体置信度 [0.3, 0.95]
    "keypoints": List[Dict],    # 17 个关键点
    "bounding_box": {
        "x": float,             # 左上角 x [0.1, 0.6]
        "y": float,             # 左上角 y [0.1, 0.6]
        "width": float,         # 宽度 [0.2, 0.4]
        "height": float         # 高度 [0.3, 0.5]
    },
    "activity": str,            # 随机选择 ["standing", "sitting", "walking", "lying"]
    "timestamp": str            # ISO 格式时间戳
}
```

#### 3.2.3 历史数据生成

```python
def generate_mock_historical_data(
    start_time: datetime,
    end_time: datetime,
    zone_ids: Optional[List[str]] = None,
    aggregation_interval: int = 300,  # 5 分钟聚合
    include_raw_data: bool = False
) -> Dict[str, Any]:
    # 按时间间隔生成聚合数据点
    while current_time < end_time:
        data_point = {
            "timestamp": current_time,
            "total_persons": random.randint(0, 8),
            "zones": {zone_id: {"occupancy": random.randint(0, 3), ...}}
        }
        current_time += timedelta(seconds=aggregation_interval)
```

### 3.3 警告横幅机制

**目的**：确保开发人员和用户明确知道正在使用模拟数据。

**实现**：
```python
_banner_shown = False  # 模块级变量，确保只显示一次

def _show_banner() -> None:
    global _banner_shown
    if not _banner_shown:
        logger.warning(MOCK_POSE_BANNER)
        _banner_shown = True
```

**横幅内容**：
```
================================================================================
  WARNING: MOCK POSE MODE ACTIVE - Using synthetic pose data

  All pose detections are randomly generated and do NOT represent real humans.
  For real pose estimation, provide trained model weights and real CSI data.
  See docs/hardware-setup.md for configuration instructions.
================================================================================
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块导出接口

**文件**：`v1/src/testing/__init__.py`

```python
__all__ = [
    "MockCSIGenerator",           # CSI 生成器类
    "generate_mock_poses",        # 生成姿态列表
    "generate_mock_keypoints",    # 生成关键点
    "generate_mock_bounding_box", # 生成边界框
]
```

### 4.2 调用方代码路径

#### 4.2.1 RouterInterface 调用路径

**文件**：`v1/src/core/router_interface.py`

```python
# 第 61-69 行：初始化时导入
class RouterInterface:
    def __init__(self, ..., mock_mode: bool = False):
        self._mock_csi_generator = None
        if mock_mode:
            self._initialize_mock_generator()
    
    def _initialize_mock_generator(self):
        from src.testing.mock_csi_generator import MockCSIGenerator
        self._mock_csi_generator = MockCSIGenerator()
        self._mock_csi_generator.show_banner()

# 第 142-150 行：生成 mock CSI 数据
    def _generate_mock_csi_data(self) -> np.ndarray:
        if self._mock_csi_generator is None:
            self._initialize_mock_generator()
        return self._mock_csi_generator.generate()

# 第 221-224 行：获取路由器信息
    async def get_router_info(self) -> Dict[str, Any]:
        if self.mock_mode:
            if self._mock_csi_generator is None:
                self._initialize_mock_generator()
            return self._mock_csi_generator.get_router_info()

# 第 250-253 行：配置 CSI 采集
    async def configure_csi_collection(self, config: Dict[str, Any]) -> bool:
        if self.mock_mode:
            if self._mock_csi_generator is None:
                self._initialize_mock_generator()
            self._mock_csi_generator.configure(config)
```

#### 4.2.2 PoseService 调用路径

**文件**：`v1/src/services/pose_service.py`

```python
# 第 387-404 行：生成 mock 姿态
    def _generate_mock_poses(self) -> List[Dict[str, Any]]:
        if not self.settings.mock_pose_data:
            raise NotImplementedError("Mock pose generation is disabled...")
        from src.testing.mock_pose_generator import generate_mock_poses
        return generate_mock_poses(max_persons=self.settings.pose_max_persons)

# 第 528-540 行：API 端点使用
    async def estimate_poses(self, ...):
        if csi_data is None and not self.settings.mock_pose_data:
            raise NotImplementedError("Pose estimation requires real CSI data...")
        
        from src.testing.mock_pose_generator import generate_mock_poses
        mock_poses = generate_mock_poses(max_persons=...)

# 第 595-597 行：区域占用
    async def get_zone_occupancy(self, zone_id: str):
        if self.settings.mock_pose_data:
            from src.testing.mock_pose_generator import generate_mock_zone_occupancy
            return generate_mock_zone_occupancy(zone_id)

# 第 619-621 行：区域汇总
    async def get_zones_summary(self):
        if self.settings.mock_pose_data:
            from src.testing.mock_pose_generator import generate_mock_zones_summary
            return generate_mock_zones_summary()

# 第 652-660 行：历史数据
    async def get_historical_data(self, ...):
        if self.settings.mock_pose_data:
            from src.testing.mock_pose_generator import generate_mock_historical_data
            return generate_mock_historical_data(...)

# 第 681-683 行：近期活动
    async def get_recent_activities(self, zone_id=None, limit=10):
        if self.settings.mock_pose_data:
            from src.testing.mock_pose_generator import generate_mock_recent_activities
            return generate_mock_recent_activities(zone_id=zone_id, limit=limit)

# 第 744-746 行：统计信息
    async def get_statistics(self, start_time, end_time):
        if self.settings.mock_pose_data:
            from src.testing.mock_pose_generator import generate_mock_statistics
            return generate_mock_statistics(start_time=start_time, end_time=end_time)
```

#### 4.2.3 HardwareService 调用路径

**文件**：`v1/src/services/hardware_service.py`

```python
# 第 121-129 行：创建 RouterInterface 时传递 mock_mode
    router_interface = RouterInterface(
        router_id=router_id,
        host=router_config.ip_address,
        ...
        mock_mode=self.settings.mock_hardware  # 从 settings 传递
    )
```

### 4.3 配置开关

**文件**：`v1/src/config/settings.py`

```python
# 第 146-148 行：开发设置
mock_hardware: bool = Field(default=False, description="Use mock hardware for development")
mock_pose_data: bool = Field(default=False, description="Use mock pose data for development")

# 第 391-402 行：测试设置函数
def get_test_settings() -> Settings:
    return Settings(
        environment="testing",
        mock_hardware=True,      # 测试环境启用 mock
        mock_pose_data=True,     # 测试环境启用 mock
        enable_test_endpoints=True,
        ...
    )
```

### 4.4 相关测试基础设施

**文件**：`v1/tests/fixtures/csi_data.py`

- `CSIDataGenerator` 类：提供更真实的 CSI 数据生成
- 支持场景：`empty_room`, `single_person_*`, `multi_person_*`
- 支持噪声添加和硬件伪影模拟

**文件**：`v1/tests/mocks/hardware_mocks.py`

- `MockWiFiRouter` 类：模拟 WiFi 路由器行为
- `MockRouterNetwork` 类：模拟路由器网络
- `MockSensorArray` 类：模拟环境传感器

---

## 5. 依赖与外部交互

### 5.1 模块依赖图

```
v1/src/testing/
├── __init__.py
│   └── 导出: MockCSIGenerator, generate_mock_poses, ...
│
├── mock_csi_generator.py
│   ├── numpy (np.ndarray, np.sin, np.exp, np.random.normal)
│   └── typing (Dict, Any, Optional)
│
└── mock_pose_generator.py
    ├── random (random.uniform, random.randint, random.choice)
    ├── datetime (datetime, timedelta)
    └── typing (Dict, List, Any, Optional)

调用方:
├── v1/src/core/router_interface.py
│   └── 条件导入: from src.testing.mock_csi_generator import MockCSIGenerator
│
├── v1/src/services/pose_service.py
│   └── 多处条件导入: from src.testing.mock_pose_generator import ...
│
└── v1/src/services/hardware_service.py
    └── 通过 RouterInterface 间接使用
```

### 5.2 外部库依赖

| 库 | 用途 | 版本要求 |
|----|------|----------|
| `numpy` | CSI 数据数组操作、数学计算 | >=1.20 |
| `random` | 姿态数据随机生成 | 标准库 |
| `datetime` | 时间戳生成 | 标准库 |
| `typing` | 类型注解 | 标准库 |
| `logging` | 警告横幅输出 | 标准库 |

### 5.3 配置依赖

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `mock_hardware` | bool | False | 启用硬件模拟（CSI 数据） |
| `mock_pose_data` | bool | False | 启用姿态数据模拟 |
| `pose_max_persons` | int | 10 | 最大检测人数 |
| `pose_confidence_threshold` | float | 0.5 | 置信度阈值 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 生产环境误用风险

**风险描述**：
- 虽然模块有警告机制，但无法完全防止生产环境误用
- 随机数据可能被误认为是真实数据

**缓解措施**：
- 警告横幅机制（已实施）
- 配置显式开关（已实施）
- 文档明确说明（已实施）

**建议改进**：
```python
# 考虑添加运行时环境检查
import os

def _check_production_guard():
    """检查是否在生产环境使用 mock 数据"""
    if os.getenv('ENVIRONMENT') == 'production':
        raise RuntimeError(
            "Mock data generators cannot be used in production environment. "
            "Set ENVIRONMENT=development or testing to use mock data."
        )
```

#### 6.1.2 随机种子不可复现

**风险描述**：
- 当前使用 `random` 和 `np.random` 的默认种子
- 测试失败时难以复现相同的随机数据

**建议改进**：
```python
class MockCSIGenerator:
    def __init__(self, ..., seed: Optional[int] = None):
        self._rng = np.random.default_rng(seed)  # 使用可配置的 RNG
        
    def generate(self) -> np.ndarray:
        noise = self._rng.normal(0, self.noise_level, self.num_samples)
```

#### 6.1.3 数据分布不够真实

**风险描述**：
- 当前使用均匀分布和简单正弦波
- 与真实 CSI 数据的统计特性差异较大

**当前实现**：
```python
# 当前：简单均匀分布
x = random.uniform(0.1, 0.9)
confidence = random.uniform(0.5, 0.95)
```

**建议改进**：
```python
# 改进：基于真实数据分布
# 从真实 CSI 数据中学习分布参数
# 或使用预录的真实数据样本
```

### 6.2 边界条件

#### 6.2.1 MockCSIGenerator 边界

| 参数 | 最小值 | 最大值 | 边界行为 |
|------|--------|--------|----------|
| `num_subcarriers` | 1 | 无限制 | 内存限制 |
| `num_antennas` | 1 | 无限制 | 内存限制 |
| `num_samples` | 1 | 无限制 | 内存限制 |
| `noise_level` | 0.0 | 无限制 | 负值产生异常噪声 |
| `movement_freq` | 0.0 | 无限制 | 高频产生不自然信号 |

#### 6.2.2 mock_pose_generator 边界

| 参数 | 最小值 | 最大值 | 边界行为 |
|------|--------|--------|----------|
| `max_persons` | 1 | 无限制 | 实际限制为 3（代码硬编码） |
| `start_time` | - | - | 必须小于 `end_time` |
| `aggregation_interval` | 1 | - | 影响历史数据点数量 |

**代码中的硬编码限制**：
```python
# mock_pose_generator.py 第 91 行
num_persons = random.randint(1, min(3, max_persons))  # 硬编码上限 3
```

### 6.3 改进建议

#### 6.3.1 优先级：高

1. **添加可配置的随机种子**
   - 便于测试复现
   - 支持确定性测试

2. **统一配置接口**
   - 当前 `MockCSIGenerator` 使用 `configure()` 方法
   - `mock_pose_generator` 使用函数参数
   - 建议统一为类接口

3. **添加数据验证**
   ```python
   def validate_mock_csi_data(data: np.ndarray) -> bool:
       """验证生成的 CSI 数据格式正确"""
       assert data.dtype == complex
       assert data.ndim == 3
       assert data.shape[0] > 0  # 至少一个天线
       return True
   ```

#### 6.3.2 优先级：中

4. **支持从真实数据采样**
   - 添加 `from_real_data` 模式
   - 从预录的 CSI 数据集中采样
   - 更真实的测试数据

5. **添加数据导出功能**
   ```python
   def export_mock_data(self, filepath: str, format: str = "json"):
       """导出模拟数据用于外部分析"""
   ```

6. **性能优化**
   - 当前 `generate()` 使用 Python 循环
   - 可优化为纯 NumPy 向量化操作
   ```python
   # 当前：循环实现
   for antenna in range(self.num_antennas):
       for subcarrier in range(self.num_subcarriers):
           ...
   
   # 优化：向量化实现
   amplitude = self._amplitude_base * (
       1 + 0.2 * np.sin(2 * np.pi * np.arange(self.num_subcarriers) / self.num_subcarriers)
   )[None, :] * (1 + 0.1 * np.arange(self.num_antennas))[:, None]
   ```

#### 6.3.3 优先级：低

7. **添加更多场景模式**
   - 多人交互场景
   - 不同房间布局
   - 干扰源模拟

8. **可视化支持**
   ```python
   def plot_csi_heatmap(self, data: np.ndarray):
       """可视化 CSI 数据用于调试"""
   ```

### 6.4 测试覆盖建议

当前测试覆盖情况：
- `tests/fixtures/csi_data.py` - 提供更真实的 CSI 数据生成
- `tests/mocks/hardware_mocks.py` - 硬件模拟

建议添加：
1. **单元测试**：验证 mock 数据格式正确性
2. **边界测试**：测试极端参数值
3. **性能测试**：大数据量生成性能
4. **一致性测试**：验证随机种子可复现性

---

## 7. 总结

`v1/src/testing/` 是 WiFi-DensePose 系统的关键开发基础设施，提供了：

1. **MockCSIGenerator**：生成合成 CSI 数据，支持无硬件开发
2. **mock_pose_generator**：生成合成姿态数据，支持无模型开发
3. **安全机制**：警告横幅 + 显式配置开关

**核心设计原则**：
- 严格隔离：仅用于开发/测试
- 显式控制：必须通过配置启用
- 清晰警告：首次使用时明确告知

**主要调用方**：
- `RouterInterface` - CSI 数据采集
- `PoseService` - 姿态估计服务
- `HardwareService` - 硬件服务（间接）

**改进方向**：
- 添加可配置随机种子
- 支持从真实数据采样
- 统一配置接口
- 性能优化（向量化）
