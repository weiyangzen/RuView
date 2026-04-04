# v1/src/testing 目录深度研究报告

## 执行摘要

本报告对 `v1/src/testing` 目录进行全面技术调研。该目录是 WiFi-DensePose 项目的测试数据生成模块，专门用于开发和测试环境的模拟数据生成。核心设计原则是：**严格隔离模拟数据生成与生产代码路径**，通过显式的 `mock_mode` 标志控制模拟数据的使用。

---

## 1. 场景与职责

### 1.1 核心定位

`v1/src/testing` 模块是 WiFi-DensePose 系统的**测试数据基础设施**，承担以下关键职责：

| 职责领域 | 具体描述 |
|---------|---------|
| **CSI 数据模拟** | 生成合成 Channel State Information (CSI) 数据，模拟 WiFi 信号特征 |
| **姿态数据模拟** | 生成合成人体姿态检测数据，包括关键点、边界框、活动分类 |
| **开发环境支持** | 在无硬件环境下支持系统开发和功能验证 |
| **测试数据供给** | 为单元测试、集成测试、性能测试提供可复现的测试数据 |

### 1.2 使用场景

```
┌─────────────────────────────────────────────────────────────────┐
│                      使用场景分层                                │
├─────────────────────────────────────────────────────────────────┤
│  Layer 1: 开发环境 (Development)                                │
│  - 无硬件路由器的开发调试                                        │
│  - 前端/后端 API 联调                                           │
│  - 配置: mock_hardware=True, mock_pose_data=True                │
├─────────────────────────────────────────────────────────────────┤
│  Layer 2: 测试环境 (Testing)                                    │
│  - 单元测试、集成测试                                           │
│  - CI/CD 流水线验证                                             │
│  - 使用 get_test_settings() 自动启用 mock                       │
├─────────────────────────────────────────────────────────────────┤
│  Layer 3: 生产环境 (Production)                                 │
│  - 必须使用真实 CSI 硬件数据                                    │
│  - mock 功能被显式禁用                                          │
│  - 尝试使用 mock 会抛出异常                                     │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 安全隔离设计

模块通过以下机制确保模拟数据不会意外进入生产路径：

1. **显式标志控制**: 必须通过 `mock_mode=True` 或 `mock_pose_data=True` 显式启用
2. **警告横幅**: 首次使用模拟数据时输出醒目的警告日志
3. **异常保护**: 生产代码路径在未启用 mock 时抛出 `NotImplementedError`
4. **代码审计**: `verify.py` 脚本可扫描生产代码中的随机数使用模式

---

## 2. 功能点目的

### 2.1 MockCSIGenerator 类

**文件**: `v1/src/testing/mock_csi_generator.py`

#### 功能目的
生成合成 CSI 数据，模拟真实 WiFi 信道状态信息，包括：
- 多天线、多子载波的幅度/相位变化
- 模拟人体运动引起的信号变化
- 可配置的高斯噪声
- 时序一致性（temporal coherence）

#### 核心参数

```python
{
    "num_subcarriers": 64,      # OFDM 子载波数量
    "num_antennas": 4,          # 天线元素数量
    "num_samples": 100,         # 每帧时间样本数
    "noise_level": 0.1,         # 高斯噪声标准差
    "movement_freq": 0.5,       # 模拟人体运动频率 (Hz)
    "movement_amplitude": 0.3   # 运动引起的 CSI 变化幅度
}
```

#### 输出数据结构

```python
np.ndarray  # 形状: (num_antennas, num_subcarriers, num_samples)
            # 类型: complex64 (复数数组)
```

### 2.2 Mock Pose Generator 模块

**文件**: `v1/src/testing/mock_pose_generator.py`

#### 功能函数矩阵

| 函数名 | 目的 | 输出格式 |
|-------|------|---------|
| `generate_mock_keypoints()` | 生成 17 个 COCO 格式关键点 | `List[Dict[name, x, y, confidence]]` |
| `generate_mock_bounding_box()` | 生成人体边界框 | `Dict[x, y, width, height]` |
| `generate_mock_poses()` | 生成完整姿态检测数据 | `List[Dict[person_id, confidence, keypoints, bbox, activity]]` |
| `generate_mock_zone_occupancy()` | 生成区域 occupancy 数据 | `Dict[count, max_occupancy, persons]` |
| `generate_mock_zones_summary()` | 多区域汇总数据 | `Dict[total_persons, zones, active_zones]` |
| `generate_mock_historical_data()` | 历史数据时间序列 | `Dict[aggregated_data, raw_data, total_records]` |
| `generate_mock_recent_activities()` | 近期活动记录 | `List[activity_id, person_id, zone_id, activity, confidence]` |
| `generate_mock_statistics()` | 统计指标数据 | `Dict[detections, success_rate, avg_confidence, activity_distribution]` |

#### COCO 关键点定义 (17点)

```python
[
    "nose", "left_eye", "right_eye", "left_ear", "right_ear",
    "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
    "left_wrist", "right_wrist", "left_hip", "right_hip",
    "left_knee", "right_knee", "left_ankle", "right_ankle"
]
```

#### 活动类型枚举

```python
["standing", "sitting", "walking", "lying"]
```

---

## 3. 具体技术实现

### 3.1 CSI 数据生成算法

#### 信号模型

```python
# 基础幅度 (随子载波和天线变化)
amplitude = base_amplitude 
    * (1 + 0.2 * sin(2π * subcarrier / num_subcarriers))  # 频率变化
    * (1 + 0.1 * antenna)                                  # 空间变化

# 相位偏移
phase_offset = (
    internal_phase                                    # 时序相位
    + 2π * subcarrier / num_subcarriers              # 子载波相位
    + π * antenna / num_antennas                     # 天线间相位差
)

# 人体运动调制
movement = movement_amplitude * sin(2π * movement_freq * time_axis)
signal_amplitude = amplitude * (1 + movement)
signal_phase = phase_offset + movement * 0.5

# 复数信号 + 高斯噪声
csi_signal = signal_amplitude * exp(1j * signal_phase) + complex_noise
```

#### 时序一致性机制

```python
class MockCSIGenerator:
    def __init__(self, ...):
        self._phase = 0.0        # 内部相位状态
        self._frequency = 0.1    # 相位递增速率
        
    def generate(self):
        self._phase += self._frequency  # 每次生成推进相位
        # 使用 _phase 确保连续帧之间的相关性
```

### 3.2 Pose 数据生成算法

#### 关键点生成

```python
def generate_mock_keypoints():
    for name in keypoint_names:  # 17 个 COCO 关键点
        keypoints.append({
            "name": name,
            "x": random.uniform(0.1, 0.9),      # 归一化坐标
            "y": random.uniform(0.1, 0.9),
            "confidence": random.uniform(0.5, 0.95)
        })
```

#### 边界框生成

```python
def generate_mock_bounding_box():
    x = random.uniform(0.1, 0.6)      # 左上角 x
    y = random.uniform(0.1, 0.6)      # 左上角 y
    width = random.uniform(0.2, 0.4)  # 宽度
    height = random.uniform(0.3, 0.5) # 高度
    # 确保 box 在 [0,1] 范围内
```

### 3.3 警告横幅机制

#### CSI Mock 横幅

```python
MOCK_MODE_BANNER = """
================================================================================
  WARNING: MOCK MODE ACTIVE - Using synthetic CSI data

  All CSI data is randomly generated and does NOT represent real WiFi signals.
  For real pose estimation, configure hardware per docs/hardware-setup.md.
================================================================================
"""
```

#### Pose Mock 横幅

```python
MOCK_POSE_BANNER = """
================================================================================
  WARNING: MOCK POSE MODE ACTIVE - Using synthetic pose data

  All pose detections are randomly generated and do NOT represent real humans.
  For real pose estimation, provide trained model weights and real CSI data.
  See docs/hardware-setup.md for configuration instructions.
================================================================================
"""
```

#### 横幅显示控制

```python
# 模块级状态确保只显示一次
_banner_shown = False

def _show_banner():
    global _banner_shown
    if not _banner_shown:
        logger.warning(MOCK_POSE_BANNER)
        _banner_shown = True
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块导出接口

**文件**: `v1/src/testing/__init__.py`

```python
__all__ = [
    "MockCSIGenerator",           # CSI 数据生成器类
    "generate_mock_poses",        # 姿态数据生成函数
    "generate_mock_keypoints",    # 关键点生成函数
    "generate_mock_bounding_box", # 边界框生成函数
]
```

### 4.2 调用方引用路径

#### 4.2.1 RouterInterface (核心调用方)

**文件**: `v1/src/core/router_interface.py`

```python
# 第 67 行: 延迟导入测试模块
def _initialize_mock_generator(self):
    from src.testing.mock_csi_generator import MockCSIGenerator
    self._mock_csi_generator = MockCSIGenerator()
    self._mock_csi_generator.show_banner()

# 第 148-150 行: Mock 数据生成
def _generate_mock_csi_data(self) -> np.ndarray:
    if self._mock_csi_generator is None:
        self._initialize_mock_generator()
    return self._mock_csi_generator.generate()
```

**关键调用链**:
```
RouterInterface.__init__(mock_mode=True)
    → _initialize_mock_generator()
        → import MockCSIGenerator
        → MockCSIGenerator.generate() [CSI 数据流]
```

#### 4.2.2 PoseService (姿态服务调用方)

**文件**: `v1/src/services/pose_service.py`

```python
# 第 403-404 行: Mock 姿态生成
def _generate_mock_poses(self) -> List[Dict[str, Any]]:
    if not self.settings.mock_pose_data:
        raise NotImplementedError("Mock pose generation is disabled...")
    from src.testing.mock_pose_generator import generate_mock_poses
    return generate_mock_poses(max_persons=self.settings.pose_max_persons)

# 第 528-540 行: API 层直接调用
from src.testing.mock_pose_generator import generate_mock_poses
mock_poses = generate_mock_poses(max_persons=max_persons)
```

**多函数调用矩阵**:

| PoseService 方法 | 调用的 mock_pose_generator 函数 |
|-----------------|--------------------------------|
| `estimate_poses()` | `generate_mock_poses()` |
| `get_zone_occupancy()` | `generate_mock_zone_occupancy()` |
| `get_zones_summary()` | `generate_mock_zones_summary()` |
| `get_historical_data()` | `generate_mock_historical_data()` |
| `get_recent_activities()` | `generate_mock_recent_activities()` |
| `get_statistics()` | `generate_mock_statistics()` |

#### 4.2.3 HardwareService (硬件服务调用方)

**文件**: `v1/src/services/hardware_service.py`

```python
# 第 121-129 行: 初始化 RouterInterface 时传递 mock_mode
router_interface = RouterInterface(
    router_id=router_id,
    host=router_config.ip_address,
    ...
    mock_mode=self.settings.mock_hardware  # 从 settings 传递
)
```

### 4.3 配置设置路径

**文件**: `v1/src/config/settings.py`

```python
# 第 146-148 行: Mock 相关配置项
mock_hardware: bool = Field(default=False, description="Use mock hardware for development")
mock_pose_data: bool = Field(default=False, description="Use mock pose data for development")

# 第 391-402 行: 测试设置工厂函数
def get_test_settings() -> Settings:
    return Settings(
        environment="testing",
        mock_hardware=True,       # 测试环境自动启用
        mock_pose_data=True,      # 测试环境自动启用
        enable_test_endpoints=True,
        ...
    )
```

### 4.4 验证脚本引用

**文件**: `v1/data/proof/verify.py`

```python
# 第 361-362 行: 代码审计排除 testing 目录
excluded_dirs = {"testing", "tests", "test", "__pycache__", ".git"}

# 审计逻辑: 扫描生产代码中的随机数使用模式
suspicious_patterns = [
    ("np.random.rand", "RANDOM_GENERATOR"),
    ("random.random(", "RANDOM_GENERATOR"),
    ("from unittest.mock import", "MOCK_IMPORT"),
    ...
]
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖关系

```
v1/src/testing/
├── __init__.py
│   └── exports: MockCSIGenerator, generate_mock_poses, ...
│
├── mock_csi_generator.py
│   └── imports: numpy, logging, typing
│
└── mock_pose_generator.py
    └── imports: random, logging, datetime, typing

Upstream Callers (按依赖强度排序):
1. v1/src/core/router_interface.py      [强依赖: CSI 数据流]
2. v1/src/services/pose_service.py      [强依赖: Pose 数据流]
3. v1/src/services/hardware_service.py  [间接依赖: 通过 RouterInterface]
4. v1/data/proof/verify.py              [审计依赖: 排除扫描]
```

### 5.2 外部库依赖

| 库 | 用途 | 版本约束 |
|---|------|---------|
| `numpy` | CSI 复数数组计算、信号生成 | >=1.20.0 |
| `random` (stdlib) | Pose 数据随机生成 | - |
| `logging` (stdlib) | 警告横幅输出 | - |
| `datetime` (stdlib) | 时间戳生成 | - |

### 5.3 被依赖模块详情

#### CSI Processor (数据消费方)

**文件**: `v1/src/core/csi_processor.py`

```python
# 输入数据契约 (CSIData dataclass)
@dataclass
class CSIData:
    timestamp: datetime
    amplitude: np.ndarray    # 形状: (num_antennas, num_subcarriers)
    phase: np.ndarray        # 形状: (num_antennas, num_subcarriers)
    frequency: float
    bandwidth: float
    num_subcarriers: int
    num_antennas: int
    snr: float
    metadata: Dict[str, Any]
```

#### CSI Extractor (数据提供方)

**文件**: `v1/src/hardware/csi_extractor.py`

```python
# 与 MockCSIGenerator 输出格式兼容
class CSIExtractor:
    def extract_csi(self) -> CSIData:
        # 真实硬件数据提取
        # 输出格式与 MockCSIGenerator.generate() 一致
```

---

## 6. 风险、边界与改进建议

### 6.1 风险评估

#### 高风险项

| 风险 | 描述 | 缓解措施 |
|-----|------|---------|
| **生产环境误用** | mock 数据被意外用于生产 | 1. 显式标志检查<br>2. 警告横幅<br>3. 代码审计脚本 |
| **随机数种子未固定** | 测试结果不可复现 | 建议添加可选 seed 参数 |
| **时序数据漂移** | 长期运行的 mock 数据可能偏离合理范围 | 内部相位状态可能溢出 |

#### 中风险项

| 风险 | 描述 | 建议 |
|-----|------|------|
| **性能瓶颈** | `generate()` 使用 Python 循环 | 可优化为纯 NumPy 向量化操作 |
| **内存占用** | 大数组生成时内存消耗 | 考虑生成器模式支持流式输出 |

### 6.2 边界条件

#### MockCSIGenerator 边界

```python
# 参数边界
num_subcarriers:  建议范围 [16, 256]      # OFDM 子载波典型范围
num_antennas:     建议范围 [1, 8]         # WiFi 设备常见天线数
num_samples:      建议范围 [10, 1000]     # 时间样本数
noise_level:      建议范围 [0.0, 1.0]     # 噪声水平
movement_freq:    建议范围 [0.01, 5.0]    # 人体运动频率范围

# 内部状态边界
_phase: 无显式边界，长期运行可能溢出
```

#### Pose Generator 边界

```python
# 坐标范围
x, y: [0.0, 1.0]  (归一化坐标)

# 置信度范围
confidence: [0.0, 1.0]

# 人员数量
max_persons: 建议 [1, 10]  (API 层限制)
```

### 6.3 改进建议

#### 建议 1: 添加随机种子控制 (高优先级)

```python
class MockCSIGenerator:
    def __init__(self, ..., seed: Optional[int] = None):
        if seed is not None:
            np.random.seed(seed)
        self._rng = np.random.default_rng(seed)  # 使用 Generator API
```

#### 建议 2: 向量化优化 (中优先级)

当前实现使用嵌套循环:
```python
for antenna in range(self.num_antennas):
    for subcarrier in range(self.num_subcarriers):
        # 逐元素计算
```

建议改为向量化:
```python
antenna_grid, subcarrier_grid = np.meshgrid(
    np.arange(self.num_antennas),
    np.arange(self.num_subcarriers),
    indexing='ij'
)
# 批量计算所有元素
```

#### 建议 3: 添加数据验证模式 (中优先级)

```python
def generate(self, validate: bool = False) -> np.ndarray:
    data = self._generate_internal()
    if validate:
        self._validate_output(data)  # 检查 NaN, Inf, 异常值
    return data
```

#### 建议 4: 扩展场景模式 (低优先级)

当前仅支持单一运动模式 (正弦波)。建议添加:
- 多径衰落模型 (Rician/Rayleigh)
- 不同活动类型的特征模式 (跌倒、奔跑)
- 环境干扰模拟 (微波炉、蓝牙)

#### 建议 5: 流式生成支持 (低优先级)

```python
async def generate_stream(self) -> AsyncGenerator[np.ndarray, None]:
    """异步流式生成，支持长时间模拟"""
    while True:
        yield self.generate()
        await asyncio.sleep(1.0 / self.sample_rate)
```

### 6.4 测试覆盖建议

```python
# 建议添加的测试用例

class TestMockCSIGenerator:
    """MockCSIGenerator 边界测试"""
    
    def test_reproducibility_with_seed(self):
        """相同种子应产生相同输出"""
        gen1 = MockCSIGenerator(seed=42)
        gen2 = MockCSIGenerator(seed=42)
        assert np.allclose(gen1.generate(), gen2.generate())
    
    def test_temporal_coherence(self):
        """连续帧应保持相关性"""
        gen = MockCSIGenerator()
        frame1 = gen.generate()
        frame2 = gen.generate()
        # 计算帧间相关性，应高于随机阈值
        correlation = np.corrcoef(frame1.flat, frame2.flat)[0,1]
        assert correlation > 0.5  # 相关性阈值
    
    def test_output_shape(self):
        """输出形状应符合配置"""
        gen = MockCSIGenerator(
            num_antennas=3,
            num_subcarriers=56,
            num_samples=100
        )
        data = gen.generate()
        assert data.shape == (3, 56, 100)
```

---

## 7. 附录

### 7.1 文件清单

| 文件路径 | 行数 | 核心功能 |
|---------|------|---------|
| `v1/src/testing/__init__.py` | 21 | 模块导出定义 |
| `v1/src/testing/mock_csi_generator.py` | 178 | CSI 数据生成器 |
| `v1/src/testing/mock_pose_generator.py` | 301 | Pose 数据生成函数 |

### 7.2 相关配置文件

| 文件路径 | 相关配置项 |
|---------|-----------|
| `v1/src/config/settings.py` | `mock_hardware`, `mock_pose_data` |
| `v1/data/proof/verify.py` | 代码审计排除规则 |

### 7.3 调用关系图

```
┌────────────────────────────────────────────────────────────────────┐
│                         调用关系拓扑                                │
└────────────────────────────────────────────────────────────────────┘

  ┌──────────────────┐         ┌──────────────────┐
  │  Settings        │         │  get_test_settings│
  │  (mock_hardware) │         │  (自动启用 mock)  │
  └────────┬─────────┘         └────────┬─────────┘
           │                            │
           ▼                            ▼
  ┌──────────────────┐         ┌──────────────────┐
  │ HardwareService  │         │  Test Environment │
  │                  │         │                   │
  │  _initialize_    │         │  (CI/CD, 单元测试) │
 │     routers()    │         └──────────────────┘
  └────────┬─────────┘
           │ mock_mode=True
           ▼
  ┌──────────────────┐
  │ RouterInterface  │◄────────────────────────────┐
  │                  │                             │
  │  _generate_mock_ │                             │
  │     csi_data()   │                             │
  └────────┬─────────┘                             │
           │                                        │
           ▼                                        │
  ┌──────────────────┐         ┌──────────────────┐│
  │ MockCSIGenerator │         │ PoseService      ││
  │                  │         │                  ││
  │  generate()      │         │  _generate_mock_ ││
  │  show_banner()   │         │     poses()      ││
  │  get_router_info │         │                  ││
  └──────────────────┘         └────────┬─────────┘│
                                        │          │
                                        ▼          │
                          ┌──────────────────┐     │
                          │ mock_pose_       │─────┘
                          │   generator      │
                          │                  │
                          │  generate_mock_  │
                          │    poses()       │
                          │  generate_mock_  │
                          │    zone_occupancy│
                          │  ...             │
                          └──────────────────┘
```

---

*报告生成时间: 2026-04-05*  
*研究范围: v1/src/testing 目录及其上下游依赖*  
*执行器: kimi (k2p5)*
