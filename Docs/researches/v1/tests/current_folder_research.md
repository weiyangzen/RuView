# v1/tests 目录研究文档

## 1. 场景与职责

### 1.1 目录定位
`v1/tests` 是 WiFi-DensePose 项目 v1 版本的测试代码主目录，负责验证系统的各个组件、集成点和性能指标。该目录采用分层测试架构，覆盖从单元测试到端到端测试的完整测试金字塔。

### 1.2 核心职责

| 职责域 | 描述 |
|--------|------|
| **功能验证** | 验证 CSI 处理、姿态估计、硬件接口等核心功能 |
| **集成测试** | 验证组件间协作（API、WebSocket、数据流管道） |
| **性能基准** | 测试推理速度、API 吞吐量、内存稳定性 |
| **场景测试** | 医疗跌倒检测、多患者监控等业务场景 |
| **TDD 驱动** | 遵循伦敦学派 TDD，测试先行驱动实现 |

### 1.3 测试层级架构

```
v1/tests/
├── unit/           # 单元测试 - 单个组件/函数
├── integration/    # 集成测试 - 组件间协作
├── e2e/            # 端到端测试 - 完整业务流程
├── performance/    # 性能测试 - 基准与负载
├── fixtures/       # 测试数据生成器
└── mocks/          # 模拟对象
```

---

## 2. 功能点目的

### 2.1 单元测试 (unit/)

#### CSI 处理组件测试
| 测试文件 | 目标组件 | 核心验证点 |
|----------|----------|------------|
| `test_csi_processor.py` | `CSIProcessor` | 预处理返回 CSIData、幅度归一化、NaN 处理、性能 <10ms |
| `test_csi_extractor.py` | `CSIExtractor` | 初始化配置、监控模式启停、数据提取格式、超时处理 |
| `test_phase_sanitizer.py` | `PhaseSanitizer` | 相位解缠绕、异常值移除、平滑处理、性能 <5ms |
| `test_router_interface.py` | `RouterInterface` | SSH 连接、命令执行、监控模式配置、重试逻辑 |

#### 模型组件测试
| 测试文件 | 目标组件 | 核心验证点 |
|----------|----------|------------|
| `test_densepose_head.py` | `DensePoseHead` | 架构初始化、前向传播输出格式、分割/UV 损失计算、FPN 集成 |
| `test_modality_translation.py` | `ModalityTranslationNetwork` | 编码器-解码器结构、注意力机制、特征对齐损失 |

#### 感知模块测试 (ADR-013)
| 测试文件 | 目标组件 | 核心验证点 |
|----------|----------|------------|
| `test_sensing.py` | 商品感知模块 | RingBuffer 循环缓冲、SimulatedCollector 确定性、特征提取、CUSUM 变点检测、分类器 |

### 2.2 集成测试 (integration/)

| 测试文件 | 测试场景 | 关键流程 |
|----------|----------|----------|
| `test_api_endpoints.py` | REST API 端点 | 健康检查、姿态检测、流控制、认证、验证 |
| `test_csi_pipeline.py` | CSI 处理管道 | 端到端数据流、硬件故障处理、数据一致性、实时性能 |
| `test_pose_pipeline.py` | 姿态估计管道 | CSI→特征→姿态→区域分配、并发处理、内存稳定性 |
| `test_inference_pipeline.py` | 推理管道 | CSI→DensePose 完整流程、梯度流、批处理、确定性输出 |
| `test_websocket_streaming.py` | WebSocket 流 | 连接管理、消息处理、事件流、断开处理 |
| `test_streaming_pipeline.py` | 实时流管道 | 缓冲管理、帧广播、客户端管理、延迟控制 |
| `test_hardware_integration.py` | 硬件集成 | 路由器连接、CSI 采集、错误恢复、配置管理 |
| `test_authentication.py` | 认证授权 | JWT 令牌、用户认证、权限检查、区域访问控制 |
| `test_rate_limiting.py` | 限流控制 | 固定窗口、滑动窗口、令牌桶、中间件集成 |
| `test_full_system_integration.py` | 全系统集成 | 应用启停、数据库、后台任务、错误处理 |

### 2.3 端到端测试 (e2e/)

| 测试文件 | 业务场景 | 测试目标 |
|----------|----------|----------|
| `test_healthcare_scenario.py` | 医疗跌倒检测 | 患者监控、跌倒检测、警报生成、多患者并发 |

### 2.4 性能测试 (performance/)

| 测试文件 | 测试维度 | 关键指标 |
|----------|----------|----------|
| `test_api_throughput.py` | API 吞吐量 | RPS、并发处理、响应时间 P95/P99、缓存效果 |
| `test_inference_speed.py` | 推理速度 | 单帧延迟、批处理效率、模型复杂度对比、内存使用 |

---

## 3. 具体技术实现

### 3.1 测试框架与工具链

```python
# 核心依赖
pytest           # 测试框架
pytest-asyncio  # 异步测试支持
unittest.mock   # 模拟对象（Mock, AsyncMock, MagicMock, patch）
fastapi.testclient.TestClient  # API 测试
httpx.AsyncClient              # 异步 HTTP 测试

# 数据生成
numpy           # 数值数据生成
torch           # 张量数据生成

# 性能测试
time / time.perf_counter()     # 时间测量
psutil                         # 内存/CPU 监控
```

### 3.2 关键数据结构

#### CSI 数据格式
```python
# v1/tests/fixtures/csi_data.py
CSIData = {
    "timestamp": str,          # ISO 格式时间戳
    "router_id": str,          # 路由器标识
    "amplitude": List[List[float]],  # [antennas, subcarriers]
    "phase": List[List[float]],      # [antennas, subcarriers]
    "frequency": float,        # 5.8e9 (5.8 GHz)
    "bandwidth": float,        # 80e6 (80 MHz)
    "num_antennas": int,       # 4
    "num_subcarriers": int,    # 64
    "signal_quality": float,   # 0.0-1.0
}
```

#### 姿态检测结果
```python
PoseResult = {
    "timestamp": datetime,
    "frame_id": str,
    "persons": [{
        "person_id": str,
        "confidence": float,     # 0.0-1.0
        "bounding_box": {"x", "y", "width", "height"},
        "keypoints": [[x, y, conf], ...],  # 17 个关键点
        "activity": str,         # standing/walking/sitting/fallen
    }],
    "zone_summary": Dict[str, int],  # 区域人员统计
    "processing_time_ms": float,
}
```

#### 感知特征 (ADR-013)
```python
RssiFeatures = {
    "mean": float,
    "variance": float,
    "std": float,
    "skewness": float,
    "kurtosis": float,
    "range": float,
    "iqr": float,
    "dominant_freq_hz": float,
    "breathing_band_power": float,   # 0.1-0.5 Hz
    "motion_band_power": float,      # 0.5-3.0 Hz
    "total_spectral_power": float,
    "n_change_points": int,
    "n_samples": int,
}
```

### 3.3 核心测试模式

#### TDD 伦敦学派模式
```python
# 测试先行，驱动实现
class TestCSIProcessor:
    @pytest.fixture
    def csi_processor(self):
        return CSIProcessor(config=_PROCESSOR_CONFIG)
    
    def test_preprocess_returns_csi_data(self, csi_processor, sample_csi):
        """Preprocess should return a CSIData instance"""
        result = csi_processor.preprocess_csi_data(sample_csi)
        assert isinstance(result, CSIData)  # 行为验证
```

#### 模拟对象模式
```python
# MockWiFiRouter - 硬件模拟
class MockWiFiRouter:
    def __init__(self, config: RouterConfig):
        self.status = RouterStatus.OFFLINE
        self.csi_data_buffer = []
        self.error_rate = 0.01
    
    async def connect(self) -> bool:
        self.status = RouterStatus.CONNECTING
        await asyncio.sleep(0.1)
        if random.random() < 0.05:  # 5% 失败率
            return False
        self.status = RouterStatus.ONLINE
        return True
```

#### 数据生成器模式
```python
# CSIDataGenerator - 场景化数据生成
class CSIDataGenerator:
    def generate_single_person_sample(self, activity: str = "standing"):
        pattern = self.single_person_patterns[activity]
        amplitude = np.random.normal(
            pattern["amplitude_mean"],
            pattern["amplitude_std"],
            (self.num_antennas, self.num_subcarriers)
        )
        # 添加运动调制
        movement_modulation = 0.1 * np.sin(2 * np.pi * pattern["movement_frequency"] * time_factor)
        return sample
```

### 3.4 关键测试协议

#### WebSocket 消息协议
```python
# 连接建立
{"type": "connection_established", "client_id": str, "config": {...}}

# 心跳
{"type": "ping"} -> {"type": "pong", "timestamp": str}

# 姿态数据
{"type": "pose_data", "data": PoseResult, "request_id": str}

# 配置更新
{"type": "update_config", "config": {...}} -> {"type": "config_updated"}
```

#### JWT 认证协议
```python
# 令牌结构
payload = {
    "sub": "user-001",
    "username": str,
    "is_admin": bool,
    "permissions": ["read", "write"],
    "exp": datetime + timedelta(hours=1),
    "iat": datetime,
}

# 验证流程
verify_token(token) -> payload | raise HTTPException(401)
refresh_token(token) -> new_token
```

#### 限流算法
```python
# 固定窗口
requests_per_minute = 60
requests_per_hour = 1000

# 滑动窗口
window_size_seconds = 60
max_requests = 10

# 令牌桶
capacity = 10
refill_rate = 1.0  # tokens/second
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试基础设施

| 文件 | 功能 | 关键类/函数 |
|------|------|-------------|
| `fixtures/api_client.py` | API 测试客户端 | `MockAPIClient`, `MockWebSocketClient`, `APITestClient` |
| `fixtures/csi_data.py` | CSI 数据生成 | `CSIDataGenerator`, `generate_fall_detection_sequence()` |
| `mocks/hardware_mocks.py` | 硬件模拟 | `MockWiFiRouter`, `MockRouterNetwork`, `MockSensorArray` |

### 4.2 被测系统入口

| 被测组件 | 实现路径 | 测试覆盖文件 |
|----------|----------|--------------|
| CSIProcessor | `v1/src/core/csi_processor.py` | `test_csi_processor.py`, `test_csi_pipeline.py` |
| PhaseSanitizer | `v1/src/core/phase_sanitizer.py` | `test_phase_sanitizer.py` |
| CSIExtractor | `v1/src/hardware/csi_extractor.py` | `test_csi_extractor.py` |
| RouterInterface | `v1/src/hardware/router_interface.py` | `test_router_interface.py` |
| DensePoseHead | `v1/src/models/densepose_head.py` | `test_densepose_head.py`, `test_inference_pipeline.py` |
| ModalityTranslationNetwork | `v1/src/models/modality_translation.py` | `test_modality_translation.py` |
| 商品感知模块 | `v1/src/sensing/*.py` | `test_sensing.py` |
| API Routers | `v1/src/api/routers/*.py` | `test_api_endpoints.py` |
| WebSocket | `v1/src/api/websocket/*.py` | `test_websocket_streaming.py` |

### 4.3 测试配置常量

```python
# CSI 处理配置
_PROCESSOR_CONFIG = {
    "sampling_rate": 100,
    "window_size": 56,
    "overlap": 0.5,
    "noise_threshold": -60,
    "human_detection_threshold": 0.8,
    "smoothing_factor": 0.9,
    "max_history_size": 500,
}

# 相位清理配置
_SANITIZER_CONFIG = {
    "unwrapping_method": "numpy",
    "outlier_threshold": 3.0,
    "smoothing_window": 5,
    "enable_outlier_removal": True,
    "enable_smoothing": True,
    "enable_noise_filtering": True,
}

# DensePose 配置
DENSEPOSE_CONFIG = {
    "input_channels": 256,
    "num_body_parts": 24,
    "num_uv_coordinates": 2,
    "hidden_channels": [128, 64],
    "use_fpn": True,
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖关系

```
test_full_system_integration.py
├── src.app (FastAPI app)
├── src.config.settings
├── src.database.connection
├── src.services.orchestrator
└── src.tasks.{cleanup,monitoring,backup}

test_inference_pipeline.py
├── src.core.csi_processor
├── src.core.phase_sanitizer
├── src.models.modality_translation
└── src.models.densepose_head

test_sensing.py (ADR-013)
├── v1.src.sensing.rssi_collector
├── v1.src.sensing.feature_extractor
├── v1.src.sensing.classifier
└── v1.src.sensing.backend
```

### 5.2 外部依赖

| 依赖包 | 用途 | 版本约束 |
|--------|------|----------|
| pytest | 测试框架 | >=7.0 |
| pytest-asyncio | 异步测试 | >=0.21 |
| fastapi | API 测试 | >=0.100 |
| httpx | HTTP 客户端 | >=0.24 |
| torch | 深度学习测试 | >=2.0 |
| numpy | 数值计算 | >=1.24 |
| scipy | 信号处理 | >=1.10 |
| psutil | 系统监控 | >=5.9 |
| jwt/PyJWT | 认证测试 | >=2.8 |
| websockets | WebSocket 测试 | >=11.0 |

### 5.3 测试数据流

```
[CSIDataGenerator] -> [MockWiFiRouter] -> [CSIExtractor] 
                                              |
                                              v
[DensePoseHead] <- [ModalityTranslation] <- [CSIProcessor]
                                              |
                                              v
                                    [PhaseSanitizer]
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险类别 | 描述 | 影响 |
|----------|------|------|
| **测试失败设计** | 大量测试使用 `should_fail_initially` 命名，预期失败驱动实现 | 可能掩盖真实失败，需要持续维护 |
| **模拟漂移** | Mock 实现与被测系统可能不同步 | 测试通过但生产环境失败 |
| **性能阈值硬编码** | 性能测试使用固定阈值（如 <10ms） | 环境差异导致 flaky tests |
| **外部依赖** | 部分测试依赖真实数据库/Redis | 测试环境配置复杂 |
| **并发测试** | asyncio 并发测试可能存在竞态条件 | 间歇性失败 |

### 6.2 边界情况

| 边界 | 当前处理 | 建议 |
|------|----------|------|
| 零输入 | `test_handles_edge_cases` 验证零输入 | 增加更多异常输入模式 |
| 大 batch | 分块处理（chunk_size=10） | 动态 chunk 大小 |
| 内存压力 | 缓冲区溢出测试 | 增加内存泄漏检测 |
| 网络超时 | 模拟超时异常 | 增加重试策略测试 |
| 高频数据 | 50 FPS 测试 | 增加 100+ FPS 压力测试 |

### 6.3 改进建议

#### 短期改进
1. **统一测试命名**：移除 `should_fail_initially` 后缀，改用 `@pytest.mark.xfail` 标记预期失败
2. **参数化测试**：使用 `@pytest.mark.parametrize` 减少重复代码
3. **性能基准分离**：将性能测试移至独立 CI job，避免阻塞单元测试
4. **测试数据工厂**：使用 `factory_boy` 或 `hypothesis` 生成更丰富的测试数据

#### 中期改进
1. **契约测试**：增加消费者驱动的契约测试，确保 API 兼容性
2. **混沌测试**：引入故障注入，测试系统韧性
3. **可视化测试报告**：集成 Allure 或 pytest-html 生成测试报告
4. **覆盖率监控**：设置代码覆盖率阈值（建议 >80%）

#### 长期改进
1. **端到端自动化**：使用 Selenium/Playwright 测试 Web UI
2. **性能回归测试**：建立性能基准数据库，检测性能退化
3. **安全测试**：集成 OWASP ZAP 进行安全扫描
4. **多平台测试**：在 Windows/Linux/macOS 上运行测试矩阵

### 6.4 关键指标建议

| 指标 | 当前状态 | 目标 |
|------|----------|------|
| 单元测试覆盖率 | 未知 | >80% |
| 集成测试覆盖率 | 未知 | >60% |
| 测试执行时间 | 未知 | <5 分钟 |
| Flaky Test 率 | 未知 | <1% |
| 性能测试稳定性 | 手动 | 自动化回归 |

---

## 7. 附录

### 7.1 测试执行命令

```bash
# 运行所有测试
cd v1 && pytest tests/ -v

# 运行特定层级
pytest tests/unit/ -v
pytest tests/integration/ -v
pytest tests/e2e/ -v
pytest tests/performance/ -v

# 运行特定模块
pytest tests/unit/test_csi_processor.py -v
pytest tests/integration/test_csi_pipeline.py -v

# 运行带标记的测试
pytest -m "asyncio" -v
pytest -m "benchmark" -v

# 生成覆盖率报告
pytest --cov=src --cov-report=html
```

### 7.2 测试文件统计

| 类别 | 文件数 | 主要文件 |
|------|--------|----------|
| fixtures | 2 | api_client.py, csi_data.py |
| mocks | 1 | hardware_mocks.py |
| unit | 11 | test_csi_processor.py, test_sensing.py 等 |
| integration | 13 | test_api_endpoints.py, test_csi_pipeline.py 等 |
| e2e | 1 | test_healthcare_scenario.py |
| performance | 2 | test_api_throughput.py, test_inference_speed.py |

**总计：30 个测试文件**

### 7.3 相关 ADR 引用

- ADR-013: 商品感知模块设计
- ADR-049: Linux WiFi 采集器可用性检测
- 伦敦学派 TDD: 测试先行方法论
