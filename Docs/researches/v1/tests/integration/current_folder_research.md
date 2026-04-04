# WiFi-DensePose v1/tests/integration 研究文档

**研究范围**: `v1/tests/integration` 目录下的集成测试代码  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/integration` 是 WiFi-DensePose 项目的集成测试套件，负责验证系统各组件间的协同工作能力。该目录位于测试金字塔的中间层，介于单元测试（`v1/tests/unit/`）和端到端测试（`v1/tests/e2e/`）之间。

### 1.2 核心职责

| 职责维度 | 说明 |
|---------|------|
| **组件集成验证** | 验证 CSI 处理器、相位消毒器、路由器接口、姿态估计器等核心组件的协同工作 |
| **API 契约测试** | 测试 REST API 端点的请求/响应契约，包括健康检查、姿态估计、流管理 |
| **数据流验证** | 验证从 CSI 数据采集到姿态估计结果的完整数据流水线 |
| **外部依赖集成** | 测试与数据库、Redis、WebSocket、硬件路由器的集成 |
| **认证授权流程** | 验证 JWT 认证、权限检查、区域访问控制的完整流程 |

### 1.3 测试策略

该目录采用 **London School TDD**（行为驱动开发）风格，测试用例设计为"初始应该失败"（should_fail_initially），驱动实现代码的编写。这种模式体现在：

```python
# test_api_endpoints.py 中的典型模式
def test_health_check_endpoint_should_fail_initially(self, client):
    response = client.get("/health/health")
    # This assertion will fail initially, driving us to implement the endpoint
    assert response.status_code == 200
```

---

## 2. 功能点目的

### 2.1 测试文件功能矩阵

| 文件 | 功能目的 | 测试对象 |
|------|---------|---------|
| `test_api_endpoints.py` | REST API 端点集成测试 | `/health/*`, `/pose/*`, `/stream/*` 端点 |
| `test_authentication.py` | JWT 认证与授权测试 | Token 创建/验证/刷新、权限检查、区域访问控制 |
| `test_csi_pipeline.py` | CSI 数据处理流水线测试 | CSIProcessor、PhaseSanitizer、RouterInterface、CSIExtractor |
| `test_full_system_integration.py` | 全系统集成测试 | 应用启动/关闭、数据库集成、后台任务、并发操作 |
| `test_hardware_integration.py` | 硬件集成测试 | 路由器连接、CSI 数据采集、多路由器管理 |
| `test_inference_pipeline.py` | 推理流水线测试 | CSI→视觉特征→DensePose 的端到端推理 |
| `test_pose_pipeline.py` | 姿态估计流水线测试 | CSI 处理→姿态估计→区域分配的完整流程 |
| `test_rate_limiting.py` | 限流功能测试 | 限流器、滑动窗口、令牌桶、中间件 |
| `test_streaming_pipeline.py` | 流式处理测试 | 流缓冲区、处理器、WebSocket 广播 |
| `test_websocket_streaming.py` | WebSocket 流测试 | WebSocket 连接、消息处理、并发连接 |
| `test_windows_live_sensing.py` | Windows 实时感知测试 | WindowsWifiCollector、FeatureExtractor、Classifier 实时流水线 |
| `live_sense_monitor.py` | 实时感知监控脚本 | 可执行的实时感知监控工具 |

### 2.2 关键功能场景

#### 2.2.1 CSI 数据采集与处理

```
RouterInterface (SSH) → CSIExtractor → CSIProcessor → PhaseSanitizer
```

- **目的**: 验证从 WiFi 路由器获取 CSI 数据并处理成可用特征的流程
- **关键验证点**: 
  - 硬件连接失败处理
  - CSI 数据格式验证
  - 处理超时处理
  - 数据一致性维护

#### 2.2.2 姿态估计流水线

```
CSI Data → CSIProcessor → PhaseSanitizer → ModalityTranslationNetwork → DensePoseHead → PoseResult
```

- **目的**: 验证从 CSI 数据到人体姿态估计的端到端流程
- **关键验证点**:
  - 不同批次大小的处理
  - 梯度流维护（训练模式）
  - 推理性能（< 50ms 要求）
  - 边缘情况处理（零输入、噪声输入）

#### 2.2.3 实时流处理

```
CSI Source → StreamBuffer → StreamProcessor → WebSocketManager → Clients
```

- **目的**: 验证实时数据流的缓冲、处理和广播
- **关键验证点**:
  - 缓冲区溢出处理
  - 帧丢失统计
  - 多客户端广播
  - 延迟控制（< 100ms）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 API 端点测试流程 (`test_api_endpoints.py`)

```python
# 测试夹具设置
@pytest.fixture
def client(self, app, mock_pose_service, mock_stream_service, ...):
    # 使用依赖覆盖注入 Mock 服务
    app.dependency_overrides[get_pose_service] = lambda: mock_pose_service
    app.dependency_overrides[get_stream_service] = lambda: mock_stream_service
    ...
    with TestClient(app) as client:
        yield client

# 测试执行流程
1. 创建 FastAPI 应用实例
2. 注册路由器（health, pose, stream）
3. 注入 Mock 服务依赖
4. 发送 HTTP 请求
5. 验证响应状态码和数据结构
```

#### 3.1.2 CSI 流水线测试流程 (`test_csi_pipeline.py`)

```python
# 流水线组件配置
mock_router_config = {
    'router_ip': '192.168.1.1',
    'username': 'admin',
    'password': 'password',
    'ssh_port': 22,
    'timeout': 30,
    'max_retries': 3
}

mock_extractor_config = {
    'interface': 'wlan0',
    'channel': 6,
    'bandwidth': 20,
    'antenna_count': 3,
    'subcarrier_count': 56,
    'sample_rate': 1000,
    'buffer_size': 1024
}

mock_processor_config = {
    'window_size': 100,
    'overlap': 0.5,
    'filter_type': 'butterworth',
    'filter_order': 4,
    'cutoff_frequency': 50,
    'normalization': 'minmax',
    'outlier_threshold': 3.0
}

# 测试流程
1. 使用 patch 模拟硬件提取
2. 连接路由器并配置监听模式
3. 提取 CSI 数据
4. 批量处理 CSI 数据
5. 消毒相位信息
6. 验证输出数据类型和形状
```

#### 3.1.3 推理流水线测试流程 (`test_inference_pipeline.py`)

```python
# 推理流程（评估模式）
with torch.no_grad():
    processed_csi = csi_processor.process_csi_batch(mock_raw_csi_input)
    sanitized_csi = phase_sanitizer.sanitize_phase_batch(processed_csi)
    visual_features = translation_network(sanitized_csi)
    densepose_output = densepose_head(visual_features)

# 验证输出
assert densepose_output['segmentation'].shape[1] == 25  # 24 body parts + 1 background
assert densepose_output['uv_coordinates'].shape[1] == 2  # U and V coordinates
assert torch.all(uv_output >= 0) and torch.all(uv_output <= 1)  # UV in [0, 1]
```

#### 3.1.4 限流测试流程 (`test_rate_limiting.py`)

```python
# MockRateLimiter 核心逻辑
def check_rate_limit(self, client_id: str, endpoint: str = None) -> Dict[str, Any]:
    client_key = self._get_client_key(client_id, endpoint)
    
    # 清理过期请求记录
    self._cleanup_old_requests(client_key)
    
    # 检查每分钟限制
    recent_requests = [req for req in self.request_history[client_key] 
                      if req_time > minute_ago]
    if len(recent_requests) >= self.requests_per_minute:
        return {"allowed": False, "reason": "Rate limit exceeded (per minute)"}
    
    # 检查每小时限制
    hour_requests = len(self.request_history[client_key])
    if hour_requests >= self.requests_per_hour:
        return {"allowed": False, "reason": "Rate limit exceeded (per hour)"}
    
    # 记录请求并返回允许
    self.request_history[client_key].append(now)
    return {"allowed": True, "remaining_minute": ..., "remaining_hour": ...}
```

### 3.2 数据结构

#### 3.2.1 CSI 数据结构

```python
# src/hardware/csi_extractor.py
@dataclass
class CSIData:
    timestamp: datetime
    amplitude: np.ndarray  # Shape: (antennas, subcarriers)
    phase: np.ndarray      # Shape: (antennas, subcarriers)
    frequency: float       # Hz
    bandwidth: float       # Hz
    num_subcarriers: int
    num_antennas: int
    snr: float
    metadata: Dict[str, Any]
```

#### 3.2.2 姿态估计结果结构

```python
# test_pose_pipeline.py
@dataclass
class PoseResult:
    timestamp: datetime
    frame_id: str
    persons: List[Dict[str, Any]]  # 包含 person_id, confidence, bounding_box, keypoints
    zone_summary: Dict[str, int]   # 每个区域的人数统计
    processing_time_ms: float
    confidence_scores: List[float]
    metadata: Dict[str, Any]
```

#### 3.2.3 流帧数据结构

```python
# test_streaming_pipeline.py
@dataclass
class StreamFrame:
    frame_id: str
    timestamp: datetime
    router_id: str
    pose_data: Dict[str, Any]
    processing_time_ms: float
    quality_score: float
```

### 3.3 协议与接口

#### 3.3.1 WebSocket 消息协议

```python
# 连接建立消息
{
    "type": "connection_established",
    "client_id": "client-001",
    "timestamp": "2026-04-05T05:48:36.189876",
    "config": {
        "zone_ids": ["zone1", "zone2"],
        "min_confidence": 0.7,
        "max_fps": 30
    }
}

# Ping/Pong 消息
{"type": "ping"} → {"type": "pong", "timestamp": "..."}

# 配置更新消息
{
    "type": "update_config",
    "config": {"min_confidence": 0.8, "max_fps": 15}
}
```

#### 3.3.2 REST API 端点

| 端点 | 方法 | 描述 |
|------|------|------|
| `/health/health` | GET | 系统健康检查 |
| `/health/ready` | GET | 就绪检查 |
| `/health/live` | GET | 存活检查 |
| `/health/version` | GET | 版本信息 |
| `/pose/current` | GET | 当前姿态估计 |
| `/pose/analyze` | POST | 触发姿态分析 |
| `/pose/zones/{zone_id}/occupancy` | GET | 区域占用情况 |
| `/pose/zones/summary` | GET | 所有区域摘要 |
| `/stream/status` | GET | 流状态 |
| `/stream/start` | POST | 启动流 |
| `/stream/stop` | POST | 停止流 |
| `/ws/pose` | WebSocket | 实时姿态流 |
| `/ws/events` | WebSocket | 实时事件流 |

### 3.4 命令与工具

#### 3.4.1 测试执行命令

```bash
# 运行所有集成测试
pytest v1/tests/integration/ -v

# 运行特定测试文件
pytest v1/tests/integration/test_csi_pipeline.py -v

# 运行 Windows 实时感知测试（需要 Windows + WiFi）
python -m pytest v1/tests/integration/test_windows_live_sensing.py -v -s

# 运行实时感知监控
python v1/tests/integration/live_sense_monitor.py
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件依赖图

```
v1/tests/integration/
├── test_api_endpoints.py
│   └── 依赖: src/api/dependencies.py
│   └── 依赖: src/api/routers/health.py
│   └── 依赖: src/api/routers/pose.py
│   └── 依赖: src/api/routers/stream.py
│
├── test_authentication.py
│   └── 依赖: src/api/dependencies.py (get_current_user, require_permission)
│   └── 依赖: src/config/settings.py
│
├── test_csi_pipeline.py
│   └── 依赖: src/core/csi_processor.py
│   └── 依赖: src/core/phase_sanitizer.py
│   └── 依赖: src/hardware/router_interface.py
│   └── 依赖: src/hardware/csi_extractor.py
│
├── test_full_system_integration.py
│   └── 依赖: src/app.py
│   └── 依赖: src/services/orchestrator.py
│   └── 依赖: src/database/connection.py
│   └── 依赖: src/tasks/cleanup.py, monitoring.py, backup.py
│
├── test_hardware_integration.py
│   └── 依赖: src/hardware/router_interface.py
│   └── 依赖: src/hardware/csi_extractor.py
│
├── test_inference_pipeline.py
│   └── 依赖: src/core/csi_processor.py
│   └── 依赖: src/core/phase_sanitizer.py
│   └── 依赖: src/models/modality_translation.py
│   └── 依赖: src/models/densepose_head.py
│
├── test_pose_pipeline.py
│   └── 依赖: src/services/pose_service.py
│   └── 依赖: src/core/csi_processor.py
│
├── test_rate_limiting.py
│   └── 依赖: src/api/middleware/rate_limit.py
│   └── 依赖: src/middleware/rate_limit.py
│
├── test_streaming_pipeline.py
│   └── 依赖: src/services/stream_service.py
│   └── 依赖: src/api/websocket/connection_manager.py
│
├── test_websocket_streaming.py
│   └── 依赖: src/api/websocket/connection_manager.py
│   └── 依赖: src/api/websocket/pose_stream.py
│
├── test_windows_live_sensing.py
│   └── 依赖: v1/src/sensing/rssi_collector.py
│   └── 依赖: v1/src/sensing/feature_extractor.py
│   └── 依赖: v1/src/sensing/classifier.py
│   └── 依赖: v1/src/sensing/backend.py
│
└── live_sense_monitor.py
    └── 依赖: v1/src/sensing/rssi_collector.py
    └── 依赖: v1/src/sensing/feature_extractor.py
    └── 依赖: v1/src/sensing/classifier.py
```

### 4.2 核心实现文件引用

| 测试文件 | 被测试的核心实现文件 |
|---------|---------------------|
| `test_api_endpoints.py` | `v1/src/api/routers/*.py`, `v1/src/api/dependencies.py` |
| `test_csi_pipeline.py` | `v1/src/core/csi_processor.py`, `v1/src/core/phase_sanitizer.py` |
| `test_hardware_integration.py` | `v1/src/hardware/router_interface.py`, `v1/src/hardware/csi_extractor.py` |
| `test_inference_pipeline.py` | `v1/src/models/modality_translation.py`, `v1/src/models/densepose_head.py` |
| `test_full_system_integration.py` | `v1/src/app.py`, `v1/src/services/orchestrator.py` |
| `test_windows_live_sensing.py` | `v1/src/sensing/rssi_collector.py`, `v1/src/sensing/feature_extractor.py`, `v1/src/sensing/classifier.py` |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖类型 | 具体依赖 | 用途 |
|---------|---------|------|
| **测试框架** | pytest, pytest-asyncio | 测试执行和异步支持 |
| **Web 框架** | fastapi, starlette | API 测试客户端 |
| **HTTP 客户端** | httpx | 异步 HTTP 请求 |
| **WebSocket** | websockets | WebSocket 测试 |
| **认证** | PyJWT | JWT Token 测试 |
| **数值计算** | numpy, scipy, torch | CSI 数据处理和推理 |
| **系统监控** | psutil | 内存和性能测试 |
| **硬件接口** | asyncssh | 路由器 SSH 连接 |

### 5.2 内部服务依赖

```python
# 服务依赖关系（来自 test_full_system_integration.py）
ServiceOrchestrator
├── HealthCheckService
├── MetricsService
├── HardwareService (get_hardware_service)
├── PoseService (get_pose_service)
├── StreamService (get_stream_service)
├── PoseStreamHandler
└── ConnectionManager
```

### 5.3 数据库依赖

```python
# 来自 test_full_system_integration.py
settings.database_url = "sqlite+aiosqlite:///test_integration.db"

# 预期表结构
expected_tables = ["devices", "sessions", "csi_data", "pose_detections"]
```

### 5.4 硬件依赖

| 硬件 | 接口 | 用途 |
|------|------|------|
| WiFi 路由器 | SSH (asyncssh) | CSI 数据采集 |
| Windows WiFi | netsh wlan | RSSI 数据采集 |
| Linux WiFi | /proc/net/wireless, iw | RSSI 数据采集 |
| macOS WiFi | CoreWLAN (Swift) | RSSI 数据采集 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 测试失败风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **TDD 初始失败** | 大量测试设计为"初始应该失败"，需要实现代码才能通过 | 高 - 需要配套实现 |
| **硬件依赖** | `test_windows_live_sensing.py` 需要 Windows + WiFi | 中 - 跨平台测试受限 |
| **Mock 依赖** | 大量测试依赖 Mock 对象，可能与真实实现不符 | 中 - 集成测试价值降低 |
| **并发测试不稳定** | 涉及线程和异步的测试可能存在竞态条件 | 中 - 测试不稳定 |

#### 6.1.2 代码风险

```python
# 风险示例 1: RouterInterface 中的未实现 CSI 解析
# src/hardware/router_interface.py:201-222
def _parse_csi_response(self, response: str) -> CSIData:
    raise RouterConnectionError(
        "Real CSI data parsing from router responses is not yet implemented."
    )

# 风险示例 2: 测试中的硬编码值
# test_hardware_integration.py:36-61
class MockRouterInterface:
    async def start_csi_streaming(self, config: Dict[str, Any]) -> bool:
        # This should fail initially to test proper error handling
        return False  # 硬编码返回 False，需要实现
```

### 6.2 边界条件

#### 6.2.1 性能边界

| 指标 | 要求 | 测试位置 |
|------|------|---------|
| 推理延迟 | < 50ms (batch=4) | `test_inference_pipeline.py:test_inference_pipeline_performance_benchmarking` |
| 处理延迟 | < 100ms | `test_csi_pipeline.py:test_pipeline_performance_meets_real_time_requirements` |
| 流吞吐率 | > 10 FPS | `test_streaming_pipeline.py:test_pipeline_performance_should_fail_initially` |
| API 响应 | < 1s | `test_full_system_integration.py:test_api_response_times` |
| 内存增长 | < 200MB (50 frames) | `test_pose_pipeline.py:test_memory_usage_stability_should_fail_initially` |

#### 6.2.2 数据边界

```python
# CSI 数据形状边界
test_data_shapes = [
    (1, 3, 56, 50),    # 小批次
    (4, 3, 56, 100),   # 标准批次
    (8, 3, 56, 100),   # 大批次
    (16, 3, 56, 100),  # 超大批次（需要分块）
    (100, 3, 56, 1000) # 极限测试（需要分块处理）
]

# 限流边界
rate_limit_configs = [
    {"requests_per_minute": 5, "requests_per_hour": 100},   # 严格限流
    {"requests_per_minute": 60, "requests_per_hour": 1000}, # 标准限流
    {"requests_per_minute": 100, "requests_per_hour": 10000} # 宽松限流
]
```

### 6.3 改进建议

#### 6.3.1 测试改进

1. **减少 Mock 使用**
   - 当前大量测试使用 Mock 对象，建议增加与真实服务的集成测试
   - 使用 TestContainers 提供真实的数据库和 Redis 实例

2. **增加测试稳定性**
   ```python
   # 建议: 为异步测试添加重试机制
   @pytest.mark.flaky(reruns=3, reruns_delay=1)
   @pytest.mark.asyncio
   async def test_concurrent_operations_integration(self, ...):
       ...
   ```

3. **完善硬件测试**
   - 当前 `test_windows_live_sensing.py` 仅在 Windows 上运行
   - 建议增加 Linux 和 macOS 的实时感知测试
   - 添加 ESP32 硬件在环测试

4. **增加性能基准测试**
   ```python
   # 建议: 添加持续性能监控
   @pytest.mark.benchmark
   def test_inference_performance_regression(self, benchmark):
       result = benchmark(inference_pipeline, test_input)
       assert result.stats.mean < 0.05  # 50ms
   ```

#### 6.3.2 代码改进

1. **实现 CSI 解析**
   ```python
   # src/hardware/router_interface.py
   # TODO: 实现真实的 CSI 数据解析
   def _parse_csi_response(self, response: str) -> CSIData:
       # 支持 Atheros CSI Tool 格式
       # 支持 Nexmon 格式
       # 支持自定义固件格式
   ```

2. **完善错误处理**
   ```python
   # 建议: 增加更详细的错误分类
   class CSIParsingError(RouterConnectionError):
       pass
   
   class CSITimeoutError(RouterConnectionError):
       pass
   ```

3. **优化内存使用**
   ```python
   # test_csi_pipeline.py 中的分块处理建议推广到生产代码
   chunk_size = 10
   for i in range(0, large_data.shape[0], chunk_size):
       chunk = large_data[i:i+chunk_size]
       processed_chunk = processor.process_csi_batch(chunk)
       ...
   ```

#### 6.3.3 架构改进

1. **测试数据工厂**
   ```python
   # 建议: 创建统一的测试数据工厂
   class CSIDataFactory:
       @staticmethod
       def create_valid(batch_size=4, time_samples=100):
           ...
       
       @staticmethod
       def create_noisy(noise_level=0.1):
           ...
       
       @staticmethod
       def create_corrupted():
           ...
   ```

2. **测试配置管理**
   ```python
   # 建议: 使用 Pydantic 管理测试配置
   class TestConfig(BaseSettings):
       mock_hardware: bool = True
       mock_pose_data: bool = True
       performance_threshold_ms: float = 50.0
   ```

3. **增加契约测试**
   ```python
   # 建议: 使用 Pact 或类似工具进行服务间契约测试
   @pytest.mark.pact
   def test_pose_service_contract():
       # 验证 PoseService 的输入/输出契约
       ...
   ```

### 6.4 技术债务

| 债务项 | 位置 | 优先级 |
|--------|------|--------|
| CSI 解析未实现 | `src/hardware/router_interface.py:_parse_csi_response` | 高 |
| Mock 返回值硬编码 | `test_hardware_integration.py:MockRouterInterface` | 中 |
| 测试依赖全局状态 | 多处使用 `app.state` | 中 |
| 缺少性能回归测试 | 无自动化性能监控 | 中 |
| Windows 专属测试 | `test_windows_live_sensing.py` | 低 |

---

## 附录 A: 文件清单

### A.1 测试文件

```
v1/tests/integration/
├── __init__.py                           # 包初始化（不存在）
├── test_api_endpoints.py                 # 338 行 - API 端点测试
├── test_authentication.py                # 571 行 - 认证授权测试
├── test_csi_pipeline.py                  # 353 行 - CSI 流水线测试
├── test_full_system_integration.py       # 447 行 - 全系统集成测试
├── test_hardware_integration.py          # 663 行 - 硬件集成测试
├── test_inference_pipeline.py            # 459 行 - 推理流水线测试
├── test_pose_pipeline.py                 # 577 行 - 姿态流水线测试
├── test_rate_limiting.py                 # 565 行 - 限流测试
├── test_streaming_pipeline.py            # 729 行 - 流处理测试
├── test_websocket_streaming.py           # 419 行 - WebSocket 测试
├── test_windows_live_sensing.py          # 156 行 - Windows 实时感知测试
└── live_sense_monitor.py                 # 113 行 - 实时监控脚本
```

### A.2 依赖的核心实现文件

```
v1/src/
├── api/
│   ├── dependencies.py                   # 依赖注入
│   └── routers/
│       ├── health.py                     # 健康检查端点
│       ├── pose.py                       # 姿态估计端点
│       └── stream.py                     # 流管理端点
├── core/
│   ├── csi_processor.py                  # CSI 处理器
│   └── phase_sanitizer.py                # 相位消毒器
├── hardware/
│   ├── router_interface.py               # 路由器接口
│   └── csi_extractor.py                  # CSI 提取器
├── models/
│   ├── modality_translation.py           # 模态转换网络
│   └── densepose_head.py                 # DensePose 头
├── services/
│   ├── orchestrator.py                   # 服务编排器
│   ├── pose_service.py                   # 姿态服务
│   ├── stream_service.py                 # 流服务
│   └── hardware_service.py               # 硬件服务
└── sensing/
    ├── rssi_collector.py                 # RSSI 收集器
    ├── feature_extractor.py              # 特征提取器
    ├── classifier.py                     # 分类器
    └── backend.py                        # 后端抽象
```

---

*文档结束*
