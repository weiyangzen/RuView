# v1/src/testing 目录深度研究文档

**研究执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05  
**研究范围**: v1/src/testing 模块及其上下文依赖

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/testing` 是 WiFi-DensePose 项目的**测试数据生成模块**，专门用于开发和测试环境的模拟数据生成。该模块是 ADR-011 (Python Proof-of-Reality and Mock Elimination) 架构决策的产物，旨在将模拟代码与生产代码严格分离。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **CSI 模拟数据生成** | 生成合成 WiFi CSI (Channel State Information) 数据，模拟真实信号特征 |
| **姿态模拟数据生成** | 生成合成人姿态检测数据，包括关键点、边界框、活动状态 |
| **测试环境支持** | 为单元测试、集成测试、端到端测试提供可复现的测试数据 |
| **开发环境支持** | 在无硬件环境下支持开发调试 |

### 1.3 使用场景

1. **开发阶段**: 开发者无 WiFi 硬件时，启用 mock 模式进行功能开发
2. **单元测试**: 测试组件使用模拟数据验证逻辑正确性
3. **集成测试**: 验证系统各模块间的数据流转
4. **演示环境**: 无硬件环境下的系统演示

### 1.4 重要警告

模块内所有代码均包含明确的 **MOCK MODE** 警告横幅，通过日志系统输出，提醒用户当前使用的是合成数据而非真实信号：

```
================================================================================
  WARNING: MOCK MODE ACTIVE - Using synthetic CSI data

  All CSI data is randomly generated and does NOT represent real WiFi signals.
  For real pose estimation, configure hardware per docs/hardware-setup.md.
================================================================================
```

---

## 2. 功能点目的

### 2.1 MockCSIGenerator 类

**文件**: `mock_csi_generator.py`

**目的**: 生成模拟 WiFi CSI 数据，用于替代真实硬件采集。

**模拟的信号特征**:
- 每子载波/每天线幅度和相位变化
- 模拟人体运动引起的信号变化
- 可配置噪声水平
- 时间相干性（连续帧之间的连续性）

**配置参数**:

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `num_subcarriers` | 64 | OFDM 子载波数量 |
| `num_antennas` | 4 | 天线元素数量 |
| `num_samples` | 100 | 每帧时间样本数 |
| `noise_level` | 0.1 | 高斯噪声标准差 |
| `movement_freq` | 0.5 Hz | 模拟人体运动频率 |
| `movement_amplitude` | 0.3 | 运动引起的 CSI 变化幅度 |

### 2.2 mock_pose_generator 模块

**文件**: `mock_pose_generator.py`

**目的**: 生成模拟人姿态检测数据，支持多种测试场景。

**功能函数**:

| 函数 | 用途 |
|------|------|
| `generate_mock_keypoints()` | 生成 17 个 COCO 格式关键点 |
| `generate_mock_bounding_box()` | 生成归一化边界框坐标 |
| `generate_mock_poses()` | 生成完整姿态检测数据（1-3人） |
| `generate_mock_zone_occupancy()` | 生成区域占用统计数据 |
| `generate_mock_zones_summary()` | 生成多区域汇总数据 |
| `generate_mock_historical_data()` | 生成历史时间序列数据 |
| `generate_mock_recent_activities()` | 生成近期活动记录 |
| `generate_mock_statistics()` | 生成姿态估计统计信息 |

**COCO 关键点名称** (17个):
```python
["nose", "left_eye", "right_eye", "left_ear", "right_ear",
 "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
 "left_wrist", "right_wrist", "left_hip", "right_hip",
 "left_knee", "right_knee", "left_ankle", "right_ankle"]
```

**活动类型**: `standing`, `sitting`, `walking`, `lying`

---

## 3. 具体技术实现

### 3.1 CSI 数据生成算法

**核心算法** (`MockCSIGenerator.generate()`):

```python
def generate(self) -> np.ndarray:
    """生成单帧模拟 CSI 数据"""
    # 更新内部相位以保持时间相干性
    self._phase += self._frequency
    
    time_axis = np.linspace(0, 1, self.num_samples)
    csi_data = np.zeros(
        (self.num_antennas, self.num_subcarriers, self.num_samples),
        dtype=complex
    )
    
    for antenna in range(self.num_antennas):
        for subcarrier in range(self.num_subcarriers):
            # 基础幅度（随子载波和天线变化）
            amplitude = (
                self._amplitude_base
                * (1 + 0.2 * np.sin(2 * π * subcarrier / num_subcarriers))
                * (1 + 0.1 * antenna)
            )
            
            # 相位偏移（空间+频率变化）
            phase_offset = (
                self._phase
                + 2 * π * subcarrier / num_subcarriers
                + π * antenna / num_antennas
            )
            
            # 模拟人体运动信号
            movement = self.movement_amplitude * np.sin(
                2 * π * self.movement_freq * time_axis
            )
            
            signal_amplitude = amplitude * (1 + movement)
            signal_phase = phase_offset + movement * 0.5
            
            # 添加复高斯噪声
            noise = np.random.normal(0, self.noise_level, num_samples) + \
                    1j * np.random.normal(0, self.noise_level, num_samples)
            
            csi_data[antenna, subcarrier, :] = (
                signal_amplitude * np.exp(1j * signal_phase) + noise
            )
    
    return csi_data
```

**输出数据格式**:
- Shape: `(num_antennas, num_subcarriers, num_samples)`
- Dtype: `complex64`
- 值域: 复数值，幅度归一化

### 3.2 姿态数据生成算法

**关键点生成** (`generate_mock_keypoints()`):

```python
def generate_mock_keypoints() -> List[Dict[str, Any]]:
    keypoint_names = [...]  # 17 COCO keypoints
    keypoints = []
    for name in keypoint_names:
        keypoints.append({
            "name": name,
            "x": random.uniform(0.1, 0.9),      # 归一化 x 坐标
            "y": random.uniform(0.1, 0.9),      # 归一化 y 坐标
            "confidence": random.uniform(0.5, 0.95),  # 置信度
        })
    return keypoints
```

**姿态数据结构**:
```python
{
    "person_id": int,           # 人员 ID
    "confidence": float,        # 检测置信度 (0.3-0.95)
    "keypoints": [...],         # 17 个关键点
    "bounding_box": {           # 边界框
        "x": float, "y": float,
        "width": float, "height": float
    },
    "activity": str,            # 活动类型
    "timestamp": str,           # ISO 格式时间戳
}
```

### 3.3 配置接口

**MockCSIGenerator.configure()** 支持动态参数更新:

```python
def configure(self, config: Dict[str, Any]) -> None:
    if "sampling_rate" in config:
        self._frequency = config["sampling_rate"] / 1000.0
    if "noise_level" in config:
        self.noise_level = config["noise_level"]
    # ... 其他参数
```

### 3.4 横幅显示机制

**单次显示控制**:
```python
def show_banner(self) -> None:
    if not self._banner_shown:
        logger.warning(MOCK_MODE_BANNER)
        self._banner_shown = True
```

使用实例变量 `_banner_shown` 确保每个会话只显示一次警告，避免日志过度重复。

---

## 4. 关键代码路径与文件引用

### 4.1 模块文件结构

```
v1/src/testing/
├── __init__.py              # 模块导出接口
├── mock_csi_generator.py    # CSI 模拟生成器 (178 行)
└── mock_pose_generator.py   # 姿态模拟生成器 (301 行)
```

### 4.2 导出接口

**`__init__.py`** 导出的公共 API:
```python
__all__ = [
    "MockCSIGenerator",           # 类
    "generate_mock_poses",        # 函数
    "generate_mock_keypoints",    # 函数
    "generate_mock_bounding_box", # 函数
]
```

### 4.3 调用方代码路径

#### 4.3.1 RouterInterface (核心路由器接口)

**文件**: `v1/src/core/router_interface.py`

**调用点**:
- 第 67-69 行: `_initialize_mock_generator()` 方法导入并初始化 `MockCSIGenerator`
- 第 148-150 行: `_generate_mock_csi_data()` 调用 `MockCSIGenerator.generate()`
- 第 222-224 行: `get_router_info()` 调用 `MockCSIGenerator.get_router_info()`
- 第 251-253 行: `configure_csi_collection()` 调用 `MockCSIGenerator.configure()`

**调用条件**:
```python
if mock_mode:
    from src.testing.mock_csi_generator import MockCSIGenerator
    self._mock_csi_generator = MockCSIGenerator()
```

#### 4.3.2 PoseService (姿态估计服务)

**文件**: `v1/src/services/pose_service.py`

**调用点**:
- 第 403-404 行: `_generate_mock_poses()` 调用 `generate_mock_poses()`
- 第 528-532 行: `estimate_poses()` 调用 `generate_mock_poses()`
- 第 596-597 行: `get_zone_occupancy()` 调用 `generate_mock_zone_occupancy()`
- 第 620-621 行: `get_zones_summary()` 调用 `generate_mock_zones_summary()`
- 第 653-660 行: `get_historical_data()` 调用 `generate_mock_historical_data()`
- 第 682-683 行: `get_recent_activities()` 调用 `generate_mock_recent_activities()`
- 第 745-746 行: `get_statistics()` 调用 `generate_mock_statistics()`

**调用条件**:
```python
if self.settings.mock_pose_data:
    from src.testing.mock_pose_generator import generate_mock_poses
    return generate_mock_poses(max_persons=self.settings.pose_max_persons)
```

### 4.4 测试代码引用

**文件**: `v1/tests/fixtures/csi_data.py`

该文件包含独立的 `CSIDataGenerator` 类，与 `MockCSIGenerator` 功能类似但用于测试 fixtures，不直接依赖 `v1/src/testing` 模块。

**文件**: `v1/tests/mocks/hardware_mocks.py`

包含更复杂的硬件模拟（`MockWiFiRouter`, `MockRouterNetwork`, `MockSensorArray`），用于集成测试，不直接依赖 `v1/src/testing` 模块。

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 |
|----------|------|
| `numpy` | CSI 数据数组操作、复数运算 |
| `random` | 姿态数据随机生成 |
| `datetime` | 时间戳生成 |
| `logging` | 警告横幅输出 |

### 5.2 外部依赖（调用方）

| 调用模块 | 依赖类型 | 说明 |
|----------|----------|------|
| `v1/src/core/router_interface.py` | 运行时依赖 | mock_mode=True 时导入 |
| `v1/src/services/pose_service.py` | 运行时依赖 | mock_pose_data=True 时导入 |
| `v1/tests/fixtures/csi_data.py` | 无依赖 | 独立实现 |
| `v1/tests/mocks/hardware_mocks.py` | 无依赖 | 独立实现 |

### 5.3 配置依赖

**Settings 配置** (`v1/src/config/settings.py`):

```python
# 第 146-147 行
mock_hardware: bool = Field(default=False, description="Use mock hardware for development")
mock_pose_data: bool = Field(default=False, description="Use mock pose data for development")
```

**测试配置** (`get_test_settings()`):
```python
def get_test_settings() -> Settings:
    return Settings(
        environment="testing",
        mock_hardware=True,      # 测试环境默认启用
        mock_pose_data=True,     # 测试环境默认启用
        # ...
    )
```

### 5.4 数据流向

```
┌─────────────────────────────────────────────────────────────┐
│                        配置层                                │
│  Settings (mock_hardware=False, mock_pose_data=False)       │
└───────────────────────┬─────────────────────────────────────┘
                        │
        ┌───────────────┴───────────────┐
        ▼                               ▼
┌───────────────┐               ┌───────────────┐
│  RouterInterface│               │  PoseService  │
│  (mock_mode)   │               │(mock_pose_data)│
└───────┬───────┘               └───────┬───────┘
        │                               │
        ▼                               ▼
┌───────────────┐               ┌───────────────┐
│MockCSIGenerator│              │mock_pose_generator│
│  (CSI 数据)    │               │  (姿态数据)     │
└───────────────┘               └───────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 风险 1: 随机数据误用风险

**描述**: 虽然模块明确标记为测试用途，但生产代码在特定配置下仍会导入和使用。

**缓解措施**:
- 显式的 `mock_mode` / `mock_pose_data` 标志控制
- 警告横幅日志输出
- ADR-011 规定 CI 检查禁止生产代码使用 `np.random`

#### 风险 2: 数据真实性不足

**描述**: 模拟数据无法完全复现真实 CSI 的复杂物理特性（多径效应、干扰、硬件噪声等）。

**影响**: 基于模拟数据训练的模型可能在真实环境表现不佳。

#### 风险 3: 维护负担

**描述**: 模拟数据生成逻辑需要与真实硬件数据格式保持一致，接口变更时需要同步更新。

### 6.2 边界限制

| 边界 | 限制 |
|------|------|
| **物理准确性** | 模拟数据基于简化数学模型，非真实电磁波传播 |
| **时间精度** | 模拟数据生成速率取决于 CPU，非真实采样率 |
| **数据格式** | 仅支持特定 CSI 格式（振幅+相位），不支持原始 IQ 数据 |
| **并发能力** | 无并发控制，不适合高并发压力测试 |
| **确定性** | 使用 `np.random` 和 `random`，结果非确定性（未设置随机种子） |

### 6.3 改进建议

#### 建议 1: 增加确定性模式

**实现**: 支持设置随机种子，使模拟数据可复现。

```python
class MockCSIGenerator:
    def __init__(self, ..., seed: Optional[int] = None):
        if seed is not None:
            np.random.seed(seed)
            random.seed(seed)
```

**价值**: 便于回归测试和调试。

#### 建议 2: 真实 CSI 样本录制/回放

**实现**: 添加从真实硬件录制 CSI 数据并保存为 fixture 的功能。

```python
class CSIDataRecorder:
    def record(self, duration: float) -> CSISample:
        # 从真实硬件录制
        
    def save(self, path: str):
        # 保存为文件
        
    def replay(self) -> Iterator[CSISample]:
        # 回放录制数据
```

**价值**: 使用真实数据子集进行测试，提高测试可信度。

#### 建议 3: 更真实的信号模型

**实现**: 引入更复杂的信道模型（如 Saleh-Valenzuela 多径模型）。

```python
class RealisticCSIChannel:
    """基于物理的信道模拟"""
    def __init__(self, num_paths: int = 5):
        self.paths = self._generate_multipath(num_paths)
    
    def generate(self, person_position: Tuple[float, float]) -> np.ndarray:
        # 考虑人体位置对多径的影响
```

**价值**: 提高模拟数据与真实数据的一致性。

#### 建议 4: 性能基准测试支持

**实现**: 添加生成大规模数据集的功能，用于性能测试。

```python
def generate_benchmark_dataset(
    num_samples: int = 10000,
    num_persons: int = 5,
    duration_hours: float = 1.0
) -> Dataset:
    # 生成大规模测试数据集
```

**价值**: 支持系统性能评估和优化。

#### 建议 5: 与 ADR-011 完全对齐

根据 ADR-011 建议，当前模块已正确隔离，但可进一步：

1. **添加验证脚本**: 在 `v1/data/proof/` 目录添加真实 CSI 样本和验证脚本
2. **CI 检查**: 确保生产代码路径不包含 `np.random` 调用
3. **文档完善**: 添加 `docs/hardware-setup.md` 说明真实硬件配置

### 6.4 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| **功能完整性** | ⭐⭐⭐⭐☆ | 覆盖 CSI 和姿态模拟基本需求 |
| **代码清晰度** | ⭐⭐⭐⭐⭐ | 文档完善，警告明确 |
| **隔离性** | ⭐⭐⭐⭐⭐ | 完全隔离于 testing 目录 |
| **可测试性** | ⭐⭐⭐⭐☆ | 易于测试，但缺少确定性模式 |
| **扩展性** | ⭐⭐⭐☆☆ | 模型较简单，扩展空间有限 |

---

## 7. 附录

### 7.1 相关 ADR

- **ADR-011**: Python Proof-of-Reality and Mock Elimination - 定义了模拟代码隔离的架构决策

### 7.2 相关文件索引

| 文件路径 | 行数 | 说明 |
|----------|------|------|
| `v1/src/testing/__init__.py` | 21 | 模块接口定义 |
| `v1/src/testing/mock_csi_generator.py` | 178 | CSI 模拟生成器 |
| `v1/src/testing/mock_pose_generator.py` | 301 | 姿态模拟生成器 |
| `v1/src/core/router_interface.py` | 294 | 调用方：路由器接口 |
| `v1/src/services/pose_service.py` | 856 | 调用方：姿态服务 |
| `v1/src/config/settings.py` | 437 | 配置定义 |
| `v1/tests/fixtures/csi_data.py` | 487 | 独立测试 fixtures |
| `v1/tests/mocks/hardware_mocks.py` | 712 | 独立硬件模拟 |

### 7.3 导入关系图

```
v1/src/testing/
    ├── __init__.py
    │   └── exports: MockCSIGenerator, generate_mock_poses, 
    │                generate_mock_keypoints, generate_mock_bounding_box
    │
    ├── mock_csi_generator.py
    │   ├── imports: numpy, logging, typing
    │   └── called by: v1/src/core/router_interface.py
    │
    └── mock_pose_generator.py
        ├── imports: random, logging, datetime, typing
        └── called by: v1/src/services/pose_service.py
```

---

*文档结束*
