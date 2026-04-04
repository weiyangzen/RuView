# v1/tests 目录深度研究文档

> 研究范围：/home/sansha/Github/RuView/v1/tests
> 执行器：kimi (k2p5)
> 研究日期：2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests` 是 WiFi-DensePose 系统的**测试基础设施层**，承担以下核心职责：

| 职责层级 | 说明 |
|---------|------|
| **质量保障** | 通过单元测试、集成测试、E2E测试确保代码正确性 |
| **驱动开发** | 采用 London School TDD（行为驱动），测试先行 |
| **契约定义** | 测试定义了组件间的预期行为和接口契约 |
| **文档补充** | 测试用例作为可执行的使用文档 |
| **回归防护** | 防止代码变更引入回归缺陷 |

### 1.2 测试策略

```
┌─────────────────────────────────────────────────────────────┐
│                      测试金字塔                              │
├─────────────────────────────────────────────────────────────┤
│  ▲ E2E (3)     │ test_healthcare_scenario.py                 │
│  │             │ - 完整业务流程验证                          │
│  ├─────────────┼─────────────────────────────────────────────┤
│  │ Integration │ test_csi_pipeline.py                        │
│  │ (13)        │ test_api_endpoints.py                       │
│  │             │ test_full_system_integration.py             │
│  │             │ test_hardware_integration.py                │
│  │             │ ...                                         │
│  ├─────────────┼─────────────────────────────────────────────┤
│  │ Unit (16)   │ test_csi_extractor.py                       │
│  │             │ test_csi_processor.py                       │
│  │             │ test_phase_sanitizer.py                     │
│  │             │ test_sensing.py                             │
│  │             │ ...                                         │
│  ├─────────────┼─────────────────────────────────────────────┤
│  │ Performance │ test_inference_speed.py                     │
│  │ (2)         │ test_api_throughput.py                      │
│  └─────────────┴─────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 单元测试 (Unit Tests)

| 测试文件 | 被测组件 | 核心目的 |
|---------|---------|---------|
| `test_csi_extractor.py` | `CSIExtractor` | CSI数据提取器的配置管理、提取流程、异常处理、张量转换 |
| `test_csi_processor.py` | `CSIProcessor` | CSI数据预处理、特征提取、人体检测、性能要求(<10ms) |
| `test_phase_sanitizer.py` | `PhaseSanitizer` | 相位解卷绕、异常值移除、平滑处理、噪声过滤 |
| `test_sensing.py` | 感知模块全链路 | RSSI采集、特征提取、分类器、后端能力验证 |
| `test_densepose_head.py` | `DensePoseHead` | DensePose头部网络的前向传播、损失计算、训练/推理模式 |
| `test_router_interface.py` | `RouterInterface` | SSH连接管理、命令执行、监控模式配置 |
| `test_esp32_binary_parser.py` | `ESP32BinaryParser` | 二进制CSI帧解析(ADR-018) |

### 2.2 集成测试 (Integration Tests)

| 测试文件 | 集成范围 | 核心目的 |
|---------|---------|---------|
| `test_csi_pipeline.py` | CSI处理流水线 | 端到端CSI数据处理：提取→处理→相位清洗 |
| `test_api_endpoints.py` | REST API | 健康检查、姿态检测、区域占用等端点验证 |
| `test_full_system_integration.py` | 全系统 | 应用启动/关闭、数据库、后台任务、监控指标 |
| `test_hardware_integration.py` | 硬件层 | 路由器连接、CSI流、多路由器管理、配置验证 |
| `test_pose_pipeline.py` | 姿态流水线 | CSI→特征→姿态估计→区域分配完整流程 |
| `test_streaming_pipeline.py` | 流处理 | WebSocket流、实时数据处理 |
| `test_websocket_streaming.py` | WebSocket | 连接管理、消息流、并发客户端 |

### 2.3 E2E测试

| 测试文件 | 场景 | 核心目的 |
|---------|------|---------|
| `test_healthcare_scenario.py` | 医疗健康跌倒检测 | 患者监控、跌倒检测、警报生成、多患者并发 |

### 2.4 性能测试

| 测试文件 | 测试目标 | 核心指标 |
|---------|---------|---------|
| `test_inference_speed.py` | 模型推理 | 单帧<100ms、批量处理效率、内存稳定性 |
| `test_api_throughput.py` | API吞吐量 | 并发请求处理、响应时间分布 |

---

## 3. 具体技术实现

### 3.1 测试框架与工具链

```python
# 核心依赖 (从测试文件推断)
pytest              # 测试框架
pytest-asyncio      # 异步测试支持
unittest.mock       # 模拟对象 (Mock, MagicMock, AsyncMock, patch)
numpy               # 数值计算验证
torch               # 深度学习模型测试
scipy               # 信号处理验证
```

### 3.2 TDD实现模式 (London School)

测试采用 **"should_fail_initially"** 模式，体现 TDD 的红-绿-重构循环：

```python
# 示例：test_healthcare_scenario.py
@pytest.mark.asyncio
async def test_fall_detection_workflow_should_fail_initially(self, patient_monitor, ...):
    """Test fall detection workflow - should fail initially."""
    # Start monitoring
    result = await patient_monitor.start_monitoring()
    
    # This will fail initially
    assert result is True  # 先写测试，后实现功能
    ...
```

### 3.3 Fixtures 基础设施

#### 3.3.1 数据生成器 (fixtures/csi_data.py)

```python
class CSIDataGenerator:
    """生成真实istic CSI数据用于测试"""
    
    # 预定义场景模式
    - empty_room_pattern          # 空房间基线
    - single_person_patterns      # 单人活动(站立/行走/坐下/跌倒)
    - multi_person_patterns       # 多人场景(2-4人)
    
    # 核心方法
    - generate_empty_room_sample()
    - generate_single_person_sample(activity: str)
    - generate_multi_person_sample(num_persons: int)
    - generate_time_series(duration_seconds, scenario)
    - add_noise(sample, noise_level)
    - simulate_hardware_artifacts(sample)
```

#### 3.3.2 API测试客户端 (fixtures/api_client.py)

```python
class MockAPIClient:
    """模拟API客户端用于测试"""
    
    # 功能特性
    - JWT认证模拟 (jwt.encode)
    - 速率限制模拟 (_check_rate_limit)
    - 网络延迟模拟 (_simulate_network_delay)
    - 错误注入 (_check_error_simulation)
    
    # 支持的端点
    - GET  /health
    - POST /auth/login
    - POST /auth/refresh
    - POST /pose/detect
    - GET  /config

class MockWebSocketClient:
    """模拟WebSocket客户端"""
    
    # 消息类型支持
    - subscribe → subscription_confirmed
    - pose_request → pose_data
    - ping → pong
```

#### 3.3.3 硬件模拟 (mocks/hardware_mocks.py)

```python
class MockWiFiRouter:
    """模拟WiFi路由器CSI能力"""
    
    # 状态管理
    - status: RouterStatus (OFFLINE/CONNECTING/ONLINE/ERROR)
    - signal_quality: SignalQuality
    - is_streaming: bool
    - csi_data_buffer: List[Dict]
    
    # 核心循环
    - _csi_streaming_loop()     # CSI数据生成
    - _heartbeat_loop()         # 心跳维护
    - _generate_csi_sample()    # 数据生成

class MockRouterNetwork:
    """多路由器网络模拟"""
    
    # 网络级功能
    - add_router() / remove_router()
    - connect_all_routers() / disconnect_all_routers()
    - start_all_streaming() / stop_all_streaming()
    - simulate_network_partition()  # 网络分区故障注入
    - add_interference_source()     # 干扰源模拟

class MockSensorArray:
    """环境传感器阵列模拟"""
    
    # 传感器类型
    - temperature, humidity, pressure
    - light, motion, sound
```

### 3.4 关键测试模式

#### 3.4.1 感知模块测试 (test_sensing.py)

```python
# 测试分层结构
class TestRingBuffer:           # 线程安全环形缓冲区
class TestSimulatedCollector:   # 确定性信号生成
class TestFeatureExtractor:     # 时域/频域特征提取
class TestCusum:                # CUSUM变点检测
class TestPresenceClassifier:   # 存在/运动分类
class TestCommodityBackend:     # 后端能力验证
class TestLinuxWifiCollectorAvailability:  # 硬件可用性检查
class TestCreateCollector:      # 工厂模式

# 关键算法验证
- 正弦信号 → 频域特征匹配
- 阶跃信号 → CUSUM变点检测
- 频带功率 → 呼吸带(0.1-0.5Hz) vs 运动带(0.5-3.0Hz)
```

#### 3.4.2 CSI流水线测试 (test_csi_pipeline.py)

```python
# 流水线组件
router = RouterInterface(mock_router_config)
extractor = CSIExtractor(mock_extractor_config)
processor = CSIProcessor(mock_processor_config)
sanitizer = PhaseSanitizer(mock_sanitizer_config)

# 测试场景
- test_end_to_end_csi_pipeline_processes_data_correctly
- test_pipeline_handles_hardware_connection_failure
- test_pipeline_handles_csi_extraction_timeout
- test_pipeline_handles_invalid_csi_data_format
- test_pipeline_maintains_data_consistency_across_stages
- test_pipeline_performance_meets_real_time_requirements  # <100ms
- test_pipeline_supports_concurrent_processing
```

### 3.5 配置验证模式

所有组件测试均包含配置验证：

```python
def _validate_config(self, config: Dict[str, Any]) -> None:
    """统一配置验证模式"""
    required_fields = ['sampling_rate', 'window_size', 'overlap', 'noise_threshold']
    missing_fields = [field for field in required_fields if field not in config]
    
    if missing_fields:
        raise ValueError(f"Missing required configuration: {missing_fields}")
    
    # 数值范围验证
    if config['sampling_rate'] <= 0:
        raise ValueError("sampling_rate must be positive")
    
    if not 0 <= config['overlap'] < 1:
        raise ValueError("overlap must be between 0 and 1")
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试目录结构

```
v1/tests/
├── fixtures/                    # 测试夹具/数据生成器
│   ├── api_client.py           # Mock API/WebSocket客户端
│   └── csi_data.py             # CSI数据生成器
├── mocks/                       # 模拟对象
│   └── hardware_mocks.py       # 硬件模拟(路由器/传感器)
├── unit/                        # 单元测试
│   ├── test_csi_extractor.py
│   ├── test_csi_processor.py
│   ├── test_phase_sanitizer.py
│   ├── test_sensing.py         # 感知模块全链路
│   ├── test_densepose_head.py
│   ├── test_router_interface.py
│   └── ...
├── integration/                 # 集成测试
│   ├── test_csi_pipeline.py
│   ├── test_api_endpoints.py
│   ├── test_full_system_integration.py
│   ├── test_hardware_integration.py
│   ├── test_pose_pipeline.py
│   └── ...
├── e2e/                         # 端到端测试
│   └── test_healthcare_scenario.py
└── performance/                 # 性能测试
    ├── test_inference_speed.py
    └── test_api_throughput.py
```

### 4.2 被测源代码映射

| 测试文件 | 被测源文件 | 关键类/函数 |
|---------|-----------|------------|
| `test_csi_extractor.py` | `v1/src/hardware/csi_extractor.py` | `CSIExtractor`, `ESP32CSIParser`, `ESP32BinaryParser` |
| `test_csi_processor.py` | `v1/src/core/csi_processor.py` | `CSIProcessor`, `CSIFeatures`, `HumanDetectionResult` |
| `test_phase_sanitizer.py` | `v1/src/core/phase_sanitizer.py` | `PhaseSanitizer`, `PhaseSanitizationError` |
| `test_sensing.py` | `v1/src/sensing/*.py` | `RssiCollector`, `FeatureExtractor`, `Classifier`, `Backend` |
| `test_densepose_head.py` | `v1/src/models/densepose_head.py` | `DensePoseHead` |
| `test_router_interface.py` | `v1/src/hardware/router_interface.py` | `RouterInterface` |
| `test_esp32_binary_parser.py` | `v1/src/hardware/csi_extractor.py` | `ESP32BinaryParser` |

### 4.3 核心数据流路径

```
# 感知模块数据流 (test_sensing.py 验证)
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  RSSI Collector │───▶│ Feature Extractor│───▶│   Classifier    │───▶│     Backend     │
│                 │    │                  │    │                 │    │                 │
│ - LinuxWifi     │    │ - 时域统计        │    │ - 存在检测      │    │ - 能力查询      │
│ - WindowsWifi   │    │ - 频域分析        │    │ - 运动分级      │    │ - 结果获取      │
│ - Simulated     │    │ - CUSUM变点      │    │ - 置信度计算    │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘    └─────────────────┘

# CSI流水线数据流 (test_csi_pipeline.py 验证)
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  RouterInterface│───▶│  CSIExtractor    │───▶│  CSIProcessor   │───▶│ PhaseSanitizer  │
│                 │    │                  │    │                 │    │                 │
│ - SSH连接       │    │ - 原始数据读取    │    │ - 噪声移除      │    │ - 相位解卷绕    │
│ - 监控模式      │    │ - 协议解析        │    │ - 特征提取      │    │ - 异常值移除    │
│                 │    │ (文本/二进制)     │    │ - 人体检测      │    │ - 平滑处理      │
└─────────────────┘    └──────────────────┘    └─────────────────┘    └─────────────────┘
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```python
# 核心测试依赖
pytest>=7.0.0
pytest-asyncio>=0.21.0

# 数值计算
numpy>=1.24.0
scipy>=1.10.0

# 深度学习
torch>=2.0.0

# 网络/通信
aiohttp>=3.8.0
websockets>=11.0.0

# 数据验证
pydantic>=2.0.0

# 性能测试
psutil>=5.9.0
```

### 5.2 内部模块依赖

```python
# 感知模块依赖链
v1.tests.unit.test_sensing
    ├── v1.src.sensing.rssi_collector
    │       ├── LinuxWifiCollector    → /proc/net/wireless, iw
    │       ├── WindowsWifiCollector  → netsh wlan
    │       └── SimulatedCollector    → numpy RNG
    ├── v1.src.sensing.feature_extractor
    │       └── scipy.fft, scipy.stats
    ├── v1.src.sensing.classifier
    └── v1.src.sensing.backend

# CSI流水线依赖链
v1.tests.integration.test_csi_pipeline
    ├── v1.src.hardware.router_interface  → paramiko (SSH)
    ├── v1.src.hardware.csi_extractor
    ├── v1.src.core.csi_processor
    └── v1.src.core.phase_sanitizer
```

### 5.3 系统级依赖

| 组件 | 系统依赖 | 说明 |
|-----|---------|------|
| `LinuxWifiCollector` | `/proc/net/wireless` | Linux无线子系统 |
| | `iw` 命令 | 站点信息获取 |
| `WindowsWifiCollector` | `netsh wlan` | Windows WiFi管理 |
| `RouterInterface` | SSH服务 | 路由器远程管理 |
| `ESP32BinaryParser` | UDP端口5005 | 二进制CSI数据接收 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试覆盖率风险

| 风险项 | 严重程度 | 说明 |
|-------|---------|------|
| 硬件依赖测试 | 高 | 大量测试依赖模拟硬件，真实硬件测试不足 |
| 时序敏感测试 | 中 | 部分异步测试可能存在竞态条件 |
| 性能基线缺失 | 中 | 性能测试缺少明确的性能基线定义 |

#### 6.1.2 维护性风险

```python
# 风险示例：重复的配置定义
# test_csi_processor.py 和 test_csi_pipeline.py 各自定义了类似的配置
_PROCESSOR_CONFIG = {
    "sampling_rate": 100,
    "window_size": 56,
    # ... 重复配置
}
```

#### 6.1.3 环境依赖风险

- **Linux特定测试**：`test_sensing.py` 中的 `LinuxWifiCollector` 测试在非Linux环境会回退到模拟模式
- **Windows特定测试**：`test_windows_live_sensing.py` 需要 Windows + netsh

### 6.2 边界情况

#### 6.2.1 已处理的边界

| 边界情况 | 处理方式 | 测试覆盖 |
|---------|---------|---------|
| CSI数据为空 | `PhaseSanitizationError` | `test_sanitize_raises_for_empty_2d_input` |
| 相位数据1D | 强制要求2D | `test_sanitize_raises_for_1d_input` |
| 常量信号 | 方差=0，跳过频域分析 | `test_constant_signal_features` |
| 样本不足(<4) | 返回空特征 | `test_too_few_samples` |
| 缓冲区溢出 | 环形缓冲区自动淘汰 | `test_ring_buffer_overflow` |

#### 6.2.2 潜在边界风险

- **大缓冲区处理**：`max_history_size=500` 可能不足以处理高频采样
- **相位范围溢出**：`[-π, π]` 范围假设可能在某些硬件上不成立
- **网络超时**：UDP读取超时处理依赖配置 `timeout` 参数

### 6.3 改进建议

#### 6.3.1 测试基础设施改进

```python
# 建议1：统一配置管理
# 创建 tests/configs/ 目录，集中管理测试配置
class TestConfig:
    """统一测试配置"""
    CSI_PROCESSOR = {...}
    PHASE_SANITIZER = {...}
    ROUTER_INTERFACE = {...}
```

#### 6.3.2 覆盖率提升

| 优先级 | 改进项 | 目标 |
|-------|-------|------|
| P0 | 真实硬件集成测试 | 在CI中添加硬件模拟器 |
| P1 | 错误路径覆盖 | 增加异常处理测试 |
| P1 | 并发测试强化 | 多线程/多进程压力测试 |
| P2 | 性能回归测试 | 建立性能基线并监控 |

#### 6.3.3 测试数据管理

```python
# 建议2：测试数据版本控制
# 当前 CSI_DATA_GENERATOR 使用硬编码模式
# 建议：支持从外部文件加载测试场景

class CSIScenarioLoader:
    """从YAML/JSON加载测试场景"""
    def load_scenario(self, path: str) -> CSIScenario:
        ...
```

#### 6.3.4 持续集成优化

```yaml
# 建议3：CI测试矩阵
# .github/workflows/test.yml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest, macos-latest]
    python: ["3.10", "3.11", "3.12"]
    test-type: [unit, integration]
```

#### 6.3.5 测试文档化

```python
# 建议4：测试用例元数据
@pytest.mark.critical_path
@pytest.mark.requirement("REQ-001")
@pytest.mark.owner("team-csi")
def test_csi_extraction_pipeline():
    """CSI提取流水线核心测试
    
    关联需求: REQ-001 CSI数据采集
    关联模块: hardware/csi_extractor
    最后更新: 2026-04-05
    """
    ...
```

### 6.4 技术债务追踪

| 债务项 | 位置 | 影响 | 建议解决方式 |
|-------|------|------|-------------|
| 重复Mock定义 | 多个测试文件 | 维护成本 | 提取到共享fixtures |
| 硬编码数值 | 测试断言 | 可读性 | 使用命名常量 |
| 缺少类型注解 | 部分测试函数 | IDE支持 | 添加完整类型注解 |
| 测试间依赖 | 隐式状态共享 | 稳定性 | 确保测试隔离 |

---

## 7. 附录

### 7.1 关键测试指标

```
当前测试统计 (估算):
- 单元测试: ~200+ 测试用例
- 集成测试: ~100+ 测试用例
- E2E测试: ~20+ 测试用例
- 性能测试: ~15+ 测试用例
- 总代码行数: ~8000+ 行测试代码
```

### 7.2 测试执行命令

```bash
# 运行所有测试
cd /home/sansha/Github/RuView/v1 && python -m pytest tests/

# 运行特定类型测试
python -m pytest tests/unit/           # 单元测试
python -m pytest tests/integration/    # 集成测试
python -m pytest tests/e2e/            # E2E测试
python -m pytest tests/performance/    # 性能测试

# 带覆盖率报告
python -m pytest --cov=src --cov-report=html tests/
```

### 7.3 参考文档

- ADR-013: Commodity Sensing 架构决策
- ADR-018: ESP32 Binary CSI Frame 格式
- ADR-049: WiFi Collector 工厂模式
- London School TDD 方法论
