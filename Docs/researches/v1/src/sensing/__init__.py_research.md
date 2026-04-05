# v1/src/sensing/__init__.py 研究文档

## 场景与职责

该文件是 WiFi-DensePose 项目中 **ADR-013 商品级 WiFi 感知模块 (Commodity WiFi Sensing Module)** 的公共接口入口。它遵循 Python 包的标准 `__init__.py` 模式，负责：

1. **模块文档化**：提供模块级别的文档字符串，说明该模块的整体架构和能力
2. **组件聚合**：从子模块导入并暴露核心类，形成统一的公共 API
3. **能力声明**：明确说明该模块仅支持 RSSI 级别的感知（Presence/Motion），不支持 CSI 级别的高级功能（Respiration/Pose）

该模块是 WiFi-DensePose 项目的基础感知层，为上层服务（如 `pose_service.py`）提供原始信号采集和初步分析能力。

## 功能点目的

### 1. 模块文档与架构说明
- **目的**：向开发者说明该模块的设计意图和限制
- **关键信息**：
  - 使用标准 Linux WiFi 指标（RSSI）进行存在性和运动检测
  - 明确区分 RSSI-only 感知与 CSI-capable 硬件的全功能 DensePose 管道
  - 列出支持的两种能力：PRESENCE（存在检测）和 MOTION（运动分类）

### 2. 公共 API 暴露
- **目的**：提供简洁的导入接口，隐藏内部实现细节
- **暴露的组件**：
  - **数据采集**：`LinuxWifiCollector`, `SimulatedCollector`, `WindowsWifiCollector`, `WifiSample`
  - **特征提取**：`RssiFeatureExtractor`, `RssiFeatures`
  - **分类器**：`PresenceClassifier`, `SensingResult`, `MotionLevel`
  - **后端接口**：`SensingBackend`, `CommodityBackend`, `Capability`

## 具体技术实现

### 导入结构

```python
# 数据采集层
from v1.src.sensing.rssi_collector import (
    LinuxWifiCollector,      # Linux 真实硬件采集
    SimulatedCollector,      # 模拟信号生成（测试用）
    WindowsWifiCollector,    # Windows 真实硬件采集
    WifiSample,              # 数据样本结构
)

# 特征提取层
from v1.src.sensing.feature_extractor import (
    RssiFeatureExtractor,    # 时域/频域特征提取
    RssiFeatures,            # 特征数据容器
)

# 分类层
from v1.src.sensing.classifier import (
    PresenceClassifier,      # 存在/运动分类器
    SensingResult,           # 分类结果
    MotionLevel,             # 运动级别枚举
)

# 后端抽象层
from v1.src.sensing.backend import (
    SensingBackend,          # 后端协议接口
    CommodityBackend,        # 商品级后端实现
    Capability,              # 能力枚举
)
```

### __all__ 定义

使用 `__all__` 明确声明公共接口，控制 `from v1.src.sensing import *` 的行为：

```python
__all__ = [
    "LinuxWifiCollector", "SimulatedCollector", "WindowsWifiCollector", "WifiSample",
    "RssiFeatureExtractor", "RssiFeatures",
    "PresenceClassifier", "SensingResult", "MotionLevel",
    "SensingBackend", "CommodityBackend", "Capability",
]
```

## 关键代码路径与文件引用

### 内部依赖关系

```
v1/src/sensing/__init__.py
├── v1/src/sensing/rssi_collector.py      # 数据采集实现
├── v1/src/sensing/feature_extractor.py   # 特征提取实现
├── v1/src/sensing/classifier.py          # 分类器实现
└── v1/src/sensing/backend.py             # 后端接口实现
```

### 外部调用方

| 调用方文件 | 使用方式 | 用途 |
|-----------|---------|------|
| `v1/src/sensing/ws_server.py` | 直接导入 | WebSocket 服务器，提供实时感知数据流 |
| `v1/tests/unit/test_sensing.py` | 直接导入 | 单元测试，验证感知管道各组件 |
| `v1/tests/integration/test_windows_live_sensing.py` | 直接导入 | Windows 平台集成测试 |
| `v1/tests/integration/live_sense_monitor.py` | 直接导入 | 实时监控工具 |

## 依赖与外部交互

### 系统依赖

该文件本身无直接系统依赖，但其暴露的组件依赖：

| 依赖 | 用途 | 说明 |
|-----|------|------|
| `/proc/net/wireless` | Linux RSSI 采集 | 仅 LinuxWifiCollector 使用 |
| `iw` 命令 | Linux 站信息获取 | 可选，用于获取 TX/RX 字节和重试计数 |
| `netsh wlan` | Windows RSSI 采集 | 仅 WindowsWifiCollector 使用 |
| `numpy` | 数值计算 | 特征提取和分类器使用 |
| `scipy` | FFT 和统计 | 特征提取使用 |

### Python 包依赖

```
numpy>=1.20.0
scipy>=1.7.0
```

## 风险、边界与改进建议

### 风险

1. **平台限制**
   - Linux 采集依赖 `/proc/net/wireless`，在 Docker、WSL 或部分虚拟化环境中不可用
   - Windows 采集依赖 `netsh`，采样率受限（~2Hz 实际上限）
   - macOS 支持通过 Swift 工具实现，需要 Xcode Command Line Tools

2. **能力声明与实现差距**
   - 文档声明支持 PRESENCE 和 MOTION，但 RESPIRATION 检测精度受限于 RSSI 信号质量
   - 实际性能高度依赖 WiFi 硬件质量和环境干扰

3. **导入循环风险**
   - 各子模块间存在交叉导入（如 `backend.py` 导入 `classifier.py` 和 `feature_extractor.py`）
   - 当前实现通过延迟导入和协议设计避免了循环，但需维护注意

### 边界条件

1. **最小样本要求**
   - 特征提取需要至少 4 个样本才能产生有意义的特征
   - 分类器在样本不足时会返回默认结果

2. **采样率限制**
   - Linux：理论上可达 100Hz，实际受驱动限制
   - Windows：受 `netsh` 执行时间限制，实际 2Hz 左右
   - 模拟采集：可配置任意采样率

### 改进建议

1. **API 扩展**
   ```python
   # 建议添加版本信息
   __version__ = "1.0.0"
   
   # 建议添加能力查询函数
   def get_module_capabilities() -> Dict[str, bool]:
       return {
           "presence": True,
           "motion": True,
           "respiration": False,  # RSSI-only 限制
           "pose": False,
       }
   ```

2. **文档改进**
   - 添加使用示例代码
   - 明确说明各平台的安装要求
   - 添加性能基准数据

3. **类型提示增强**
   - 当前已使用 `from __future__ import annotations`
   - 建议添加 `py.typed` 标记文件以支持类型检查工具

4. **错误处理**
   - 建议在模块级别定义自定义异常类
   - 统一各组件的异常抛出行为
