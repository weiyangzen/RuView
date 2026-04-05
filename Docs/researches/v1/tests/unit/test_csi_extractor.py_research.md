# Research: test_csi_extractor.py

## 场景与职责

本测试文件是 **CSI Extractor 模块的基础单元测试套件**，遵循 London School TDD（测试驱动开发）原则。它负责验证 `CSIExtractor` 类的核心功能，包括初始化配置、CSI 数据采集、数据格式转换、缓冲区管理和统计信息获取等。

该测试文件定位于 WiFi-DensePose 系统的硬件抽象层，作为 CSI（Channel State Information）数据采集的入口点，确保从 WiFi 硬件（路由器或 ESP32）提取的 CSI 数据能够被正确解析和处理。

## 功能点目的

### 1. 初始化与配置验证
- **目的**: 确保 CSIExtractor 能够正确解析和存储配置参数
- **验证点**: 接口名称、信道、带宽、采样率、缓冲区大小、超时时间等参数的正确存储

### 2. 采集控制（开始/停止）
- **目的**: 验证 CSI 采集生命周期管理
- **验证点**: 
  - `start_extraction()` 正确配置监控模式
  - `stop_extraction()` 正确禁用监控模式
  - 监控模式失败时的错误处理

### 3. CSI 数据提取
- **目的**: 确保能够从硬件提取有效的 CSI 数据
- **验证点**:
  - 返回数据格式为 numpy 复数数组
  - 数据形状与预期一致
  - 未启动采集时抛出异常
  - 超时情况的处理

### 4. 数据格式转换
- **目的**: 将 CSI 数据转换为 PyTorch 张量以供深度学习模型使用
- **验证点**:
  - 输出为 `torch.Tensor` 类型
  - 数据类型为 `float32`
  - 实部和虚部分离后维度正确（行数翻倍）

### 5. 统计与监控
- **目的**: 提供采集过程的统计信息
- **验证点**: 样本数、采集率、缓冲区利用率、最后采集时间等字段存在

### 6. 信道配置
- **目的**: 支持动态 WiFi 信道切换
- **验证点**: 信道范围验证（1-14 合法）

### 7. 上下文管理器支持
- **目的**: 支持 Python `with` 语句确保资源正确释放
- **验证点**: 进入上下文时启动采集，退出时停止采集

### 8. 缓冲区管理
- **目的**: 防止缓冲区溢出导致的数据丢失
- **验证点**: 缓冲区利用率不超过 100%

## 具体技术实现

### 关键流程

```
测试初始化流程:
1. 创建 mock_config 配置字典
2. 创建 mock_router_interface Mock 对象
3. 实例化 CSIExtractor
4. 验证属性正确设置

CSI 采集流程:
1. 调用 start_extraction()
   - 启用监控模式 (enable_monitor_mode)
   - 执行采集命令
2. 调用 extract_csi_data()
   - 解析原始输出 (_parse_csi_output)
   - 返回 numpy 复数数组
3. 调用 stop_extraction()
   - 禁用监控模式 (disable_monitor_mode)

数据转换流程:
1. 输入: numpy 复数数组 (n_antennas, n_subcarriers)
2. 分离实部和虚部
3. 堆叠为 (n_antennas*2, n_subcarriers) 的 float32 张量
```

### 数据结构

```python
# 配置结构
mock_config = {
    'interface': 'wlan0',      # WiFi 接口名
    'channel': 6,               # WiFi 信道
    'bandwidth': 20,            # 带宽 (MHz)
    'sample_rate': 1000,        # 采样率 (Hz)
    'buffer_size': 1024,        # 缓冲区大小
    'extraction_timeout': 5.0   # 采集超时 (秒)
}

# CSI 数据结构 (复数 numpy 数组)
# shape: (num_antennas, num_subcarriers)
# dtype: complex128
amplitude = np.random.uniform(0.1, 2.0, (3, 56))
phase = np.random.uniform(-np.pi, np.pi, (3, 56))
csi_data = amplitude * np.exp(1j * phase)

# 统计信息结构
stats = {
    'samples_extracted': int,
    'extraction_rate': float,
    'buffer_utilization': float,  # 0.0 - 1.0
    'last_extraction_time': datetime
}
```

### 测试用例矩阵

| 测试方法 | 测试场景 | 期望结果 |
|---------|---------|---------|
| `test_extractor_initialization_creates_correct_configuration` | 正常初始化 | 所有配置属性正确设置 |
| `test_start_extraction_configures_monitor_mode` | 启动采集 | 监控模式启用，is_extracting=True |
| `test_start_extraction_handles_monitor_mode_failure` | 监控模式失败 | 抛出 CSIExtractionError |
| `test_stop_extraction_disables_monitor_mode` | 停止采集 | 监控模式禁用，is_extracting=False |
| `test_extract_csi_data_returns_valid_format` | 数据提取 | 返回 complex128 numpy 数组 |
| `test_extract_csi_data_requires_active_extraction` | 未启动时提取 | 抛出 CSIExtractionError |
| `test_extract_csi_data_handles_timeout` | 采集超时 | 抛出 CSIExtractionError |
| `test_convert_to_tensor_produces_correct_format` | 张量转换 | float32 张量，维度正确 |
| `test_convert_to_tensor_handles_invalid_input` | 无效输入转换 | 抛出 ValueError |
| `test_get_extraction_stats_returns_valid_statistics` | 获取统计 | 返回包含必需字段的字典 |
| `test_set_channel_configures_wifi_channel` | 设置信道 | 信道更新，命令执行 |
| `test_set_channel_validates_channel_range` | 信道范围验证 | 非法信道抛出 ValueError |
| `test_extractor_supports_context_manager` | 上下文管理器 | 正确进入/退出 |
| `test_extractor_validates_configuration` | 配置验证 | 无效配置抛出 ValueError |
| `test_parse_csi_output_processes_raw_data` | 解析原始数据 | 返回 numpy 数组 |
| `test_buffer_management_handles_overflow` | 缓冲区溢出 | 利用率不超过 100% |

## 关键代码路径与文件引用

### 被测文件
- **`v1/src/hardware/csi_extractor.py`**: 包含 `CSIExtractor` 类和 `CSIExtractionError` 异常

### 依赖文件
- **`v1/src/hardware/router_interface.py`**: 提供路由器接口，被 Mock 替换

### 测试文件内部引用
```python
# 第 5 行: 导入被测类
from src.hardware.csi_extractor import CSIExtractor, CSIExtractionError

# 第 12-21 行: mock_config fixture 定义配置结构
# 第 24-29 行: mock_router_interface fixture 定义 Mock 路由器接口
# 第 32-34 行: csi_extractor fixture 组合配置和接口创建实例
# 第 37-44 行: mock_csi_data fixture 生成合成 CSI 数据
```

### 关键测试路径
1. **初始化路径**: `__init__` → 属性验证 (行 46-61)
2. **采集启动路径**: `start_extraction` → `enable_monitor_mode` → 状态验证 (行 62-85)
3. **数据提取路径**: `extract_csi_data` → `_parse_csi_output` → 格式验证 (行 104-127)
4. **张量转换路径**: `convert_to_tensor` → 类型/形状验证 (行 144-162)

## 依赖与外部交互

### 直接依赖
| 依赖项 | 类型 | 用途 |
|-------|------|------|
| pytest | 测试框架 | 测试执行和 fixture 管理 |
| numpy | 数值计算 | CSI 数据生成和验证 |
| torch | 深度学习 | 张量转换验证 |
| unittest.mock | 模拟 | Mock 路由器接口 |

### 被测模块依赖
```python
# src.hardware.csi_extractor.CSIExtractor
# src.hardware.csi_extractor.CSIExtractionError
```

### Mock 的外部交互
- `router_interface.enable_monitor_mode()`: 启用 WiFi 监控模式
- `router_interface.disable_monitor_mode()`: 禁用 WiFi 监控模式
- `router_interface.execute_command()`: 执行 shell 命令

### 真实外部交互（生产环境）
- SSH 连接到路由器 (通过 asyncssh)
- 执行 `iwconfig`, `iwlist` 等 WiFi 工具命令
- 读取 CSI 数据流

## 风险、边界与改进建议

### 当前风险

1. **Mock 覆盖过度风险**
   - 测试大量依赖 Mock，可能与真实硬件行为不符
   - 特别是 `_parse_csi_output` 方法被完全 Mock，未测试真实解析逻辑

2. **路由器接口耦合**
   - 测试假设路由器接口有特定方法（`enable_monitor_mode` 等）
   - 如果真实接口变更，测试可能通过但实际功能失败

3. **异步代码测试缺失**
   - 本测试文件未测试异步方法（`extract_csi_async` 等）
   - 异步逻辑在 `test_csi_extractor_direct.py` 中补充测试

### 边界情况

1. **信道范围**: 测试仅验证 0 和 15 为非法，但不同地区信道范围不同（美国 1-11，欧洲 1-13，日本 1-14）
2. **缓冲区大小**: 测试使用 1024，但未测试极端值（如 1 或极大值）
3. **超时处理**: 仅测试异常抛出，未测试超时后的恢复行为

### 改进建议

1. **增加集成测试**
   ```python
   # 建议添加与真实路由器或 ESP32 的集成测试
   @pytest.mark.integration
   async def test_real_hardware_extraction():
       # 使用真实硬件验证
   ```

2. **补充异步测试覆盖**
   - 当前测试为同步测试，应补充 `test_csi_extractor_direct.py` 中的异步测试

3. **参数化测试**
   ```python
   @pytest.mark.parametrize("channel", [1, 6, 11, 13, 14])
   def test_set_channel_valid_values(self, csi_extractor, channel):
       # 测试多个合法信道
   ```

4. **性能基准测试**
   ```python
   def test_extraction_performance(self, csi_extractor):
       # 验证采集速率是否达到配置的 sample_rate
   ```

5. **错误恢复测试**
   ```python
   def test_recovery_from_timeout(self, csi_extractor):
       # 验证超时后能否正常恢复采集
   ```

6. **与实际解析器联调**
   - 当前 `_parse_csi_output` 被 Mock，应与 `ESP32CSIParser` 或 `RouterCSIParser` 联调

### 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★☆ | 测试名称清晰，遵循 TDD 命名规范 |
| 覆盖率 | ★★★☆☆ | 基础功能覆盖，但异步和边界情况不足 |
| 可维护性 | ★★★★☆ | fixture 结构良好，便于扩展 |
| 可靠性 | ★★★☆☆ | Mock 依赖较重，需配合集成测试 |
