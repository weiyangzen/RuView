# v1/src/core/__init__.py 研究文档

## 场景与职责

`v1/src/core/__init__.py` 是 WiFi-DensePose 系统核心处理模块的包初始化文件。该模块位于系统架构的核心层，负责 CSI（Channel State Information）数据的处理流程编排。作为 core 包的入口点，它统一暴露三个核心组件：CSI 处理器、相位消毒器和路由器接口。

该模块在系统中的定位：
- **所属层级**：核心业务逻辑层（Core Layer）
- **上游调用方**：`pose_service.py`（姿态估计服务）、`hardware_service.py`（硬件服务）
- **下游依赖**：`csi_processor.py`、`phase_sanitizer.py`、`router_interface.py`
- **设计模式**：外观模式（Facade Pattern），为复杂子系统提供统一接口

## 功能点目的

该文件的核心目的是实现模块的**统一暴露与命名空间管理**：

1. **组件聚合**：将分散的三个核心处理组件聚合到统一的 `core` 命名空间下
2. **接口简化**：调用方只需 `from src.core import CSIProcessor` 即可使用，无需了解内部文件结构
3. **版本兼容性**：通过 `__all__` 显式声明公共 API，控制模块的公开接口范围
4. **文档自描述**：模块级 docstring 说明该包的整体职责

## 具体技术实现

### 关键流程

```
导入流程：
1. 从 csi_processor 模块导入 CSIProcessor 类
2. 从 phase_sanitizer 模块导入 PhaseSanitizer 类  
3. 从 router_interface 模块导入 RouterInterface 类
4. 将三者加入 __all__ 列表，声明为公共 API
```

### 数据结构

| 名称 | 类型 | 说明 |
|------|------|------|
| `__all__` | `List[str]` | 公共 API 列表，控制 `from src.core import *` 的行为 |
| `CSIProcessor` | Class | CSI 数据处理器类（来自 csi_processor 模块） |
| `PhaseSanitizer` | Class | 相位数据消毒器类（来自 phase_sanitizer 模块） |
| `RouterInterface` | Class | 路由器接口类（来自 router_interface 模块） |

### 代码实现

```python
"""
Core package for WiFi-DensePose API
"""

from .csi_processor import CSIProcessor
from .phase_sanitizer import PhaseSanitizer
from .router_interface import RouterInterface

__all__ = [
    'CSIProcessor',
    'PhaseSanitizer',
    'RouterInterface'
]
```

## 关键代码路径与文件引用

### 内部文件引用

| 引用路径 | 类型 | 说明 |
|----------|------|------|
| `.csi_processor` | 相对导入 | CSI 处理器模块，实现 CSI 数据的特征提取与人体检测 |
| `.phase_sanitizer` | 相对导入 | 相位消毒模块，处理相位解卷绕、异常值移除等 |
| `.router_interface` | 相对导入 | 路由器接口模块，提供 CSI 数据采集的硬件抽象 |

### 被引用位置

| 引用方 | 文件路径 | 引用方式 |
|--------|----------|----------|
| PoseService | `v1/src/services/pose_service.py` | `from src.core.csi_processor import CSIProcessor` |
| PoseService | `v1/src/services/pose_service.py` | `from src.core.phase_sanitizer import PhaseSanitizer` |
| HardwareService | `v1/src/services/hardware_service.py` | `from src.core.router_interface import RouterInterface` |
| 单元测试 | `v1/tests/unit/test_csi_processor.py` | `from src.core.csi_processor import CSIProcessor` |
| 单元测试 | `v1/tests/unit/test_phase_sanitizer.py` | `from src.core.phase_sanitizer import PhaseSanitizer` |

## 依赖与外部交互

### 直接依赖

该文件本身无外部依赖，仅进行相对导入。被导入的三个模块依赖如下：

| 模块 | 外部依赖 |
|------|----------|
| `csi_processor.py` | `numpy`, `scipy.signal`, `scipy.fft`, `datetime` |
| `phase_sanitizer.py` | `numpy`, `scipy.signal`, `datetime` |
| `router_interface.py` | `asyncssh`, `numpy`, `datetime` |

### 数据流交互

```
硬件层 (RouterInterface)
    ↓ 提供原始 CSI 数据
核心处理层 (CSIProcessor + PhaseSanitizer)
    ↓ 输出处理后的特征
服务层 (PoseService)
    ↓ 生成姿态估计结果
API 层
```

## 风险、边界与改进建议

### 潜在风险

1. **循环导入风险**：虽然当前实现简单，但如果三个模块之间产生交叉引用，可能导致循环导入问题
2. **接口暴露过度**：`__all__` 列表控制了公开接口，但直接子模块导入（如 `from src.core.csi_processor import X`）仍可绕过此限制
3. **版本兼容性**：如果未来需要重命名或重构内部模块，需要保持 `__init__.py` 的兼容性

### 边界条件

- 该文件仅作为包入口，**不包含任何业务逻辑**
- 不处理任何运行时异常
- 不维护任何状态

### 改进建议

1. **类型提示增强**：考虑添加 `TYPE_CHECKING` 块以支持静态类型检查器

```python
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from .csi_processor import CSIProcessor as _CSIProcessor
    # ... 类型别名定义
```

2. **版本信息暴露**：建议添加 `__version__` 信息，便于调用方检查核心模块版本

```python
__version__ = "1.0.0"
__all__.append('__version__')
```

3. **延迟导入优化**：对于重型依赖（如 `asyncssh`），可考虑使用 `importlib` 实现延迟导入，减少启动时间

4. **子模块版本兼容性检查**：在初始化时添加版本兼容性检查

```python
def _check_compatibility():
    """检查各子模块版本兼容性"""
    # 实现版本检查逻辑
    pass

# 在首次导入时执行检查
_check_compatibility()
```

5. **文档字符串增强**：建议为每个导出类添加简短的文档说明，便于 IDE 智能提示

```python
__all__ = [
    'CSIProcessor',  # CSI数据处理器，负责特征提取和人体检测
    'PhaseSanitizer',  # 相位数据消毒器，处理相位解卷绕和滤波
    'RouterInterface'  # 路由器接口，提供CSI数据采集能力
]
```
