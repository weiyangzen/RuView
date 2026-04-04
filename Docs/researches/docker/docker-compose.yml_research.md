# docker-compose.yml 深度研究文档

**研究对象**: `/home/sansha/Github/RuView/docker/docker-compose.yml`  
**研究范围**: 代码、脚本、配置、测试及必要实现上下文  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 部署场景

`docker-compose.yml` 是 WiFi-DensePose 项目的容器编排配置，定义了两个核心服务的部署拓扑：

| 服务 | 用途 | 目标场景 |
|------|------|----------|
| `sensing-server` | Rust 实现的感知服务器 | 生产环境、高性能信号处理 |
| `python-sensing` | Python 实现的感知服务器 | 开发测试、快速原型验证 |

### 1.2 核心职责

1. **双栈部署支持**: 同时支持 Rust (高性能) 和 Python (快速迭代) 两种感知服务实现
2. **端口映射管理**: 统一暴露 REST API、WebSocket 和 ESP32 UDP 数据接收端口
3. **环境配置注入**: 通过 `CSI_SOURCE` 环境变量控制数据源选择逻辑
4. **镜像版本管理**: 定义标准镜像标签 `ruvnet/wifi-densepose:latest` 和 `:python`

---

## 2. 功能点目的

### 2.1 服务定义详解

#### 2.1.1 sensing-server (Rust)

```yaml
sensing-server:
  build:
    context: ..
    dockerfile: docker/Dockerfile.rust
  image: ruvnet/wifi-densepose:latest
  ports:
    - "3000:3000"   # REST API
    - "3001:3001"   # WebSocket
    - "5005:5005/udp"  # ESP32 UDP
  environment:
    - RUST_LOG=info
    - CSI_SOURCE=${CSI_SOURCE:-auto}
  command: ["/app/sensing-server --source ${CSI_SOURCE:-auto} --tick-ms 100 --ui-path /app/ui --http-port 3000 --ws-port 3001"]
```

**功能目的**:
- **多阶段构建**: 使用 `docker/Dockerfile.rust` 进行多阶段构建，减小最终镜像体积
- **三端口暴露**: 
  - 3000: HTTP REST API (与 Dockerfile.rust 中 EXPOSE 3000 对应)
  - 3001: WebSocket 实时数据流 (与 Dockerfile.rust 中 EXPOSE 3001 对应)
  - 5005/udp: ESP32 CSI 数据包接收 (与 Dockerfile.rust 中 EXPOSE 5005/udp 对应)
- **CSI_SOURCE 控制**: 支持四种数据源模式，通过环境变量注入容器

#### 2.1.2 python-sensing (Python)

```yaml
python-sensing:
  build:
    context: ..
    dockerfile: docker/Dockerfile.python
  image: ruvnet/wifi-densepose:python
  ports:
    - "8765:8765"   # WebSocket
    - "8080:8080"   # UI
  environment:
    - PYTHONUNBUFFERED=1
```

**功能目的**:
- **开发友好**: Python 版本便于快速修改和调试
- **端口差异化**: 使用 8765/8080 避免与 Rust 服务端口冲突
- **无缓冲输出**: `PYTHONUNBUFFERED=1` 确保日志实时输出

### 2.2 CSI_SOURCE 数据源控制

| 模式 | 说明 | 实现位置 |
|------|------|----------|
| `auto` | 自动探测 ESP32 UDP，否则回退到模拟数据 | `main.rs:4512-4526` |
| `esp32` | 接收 ESP32 的 UDP CSI 帧 (端口 5005) | `main.rs:3504-3926` (udp_receiver_task) |
| `wifi` | 使用主机 Wi-Fi RSSI/扫描数据 | `main.rs:1456-1674` (windows_wifi_task) |
| `simulated` | 生成合成 CSI 数据 | `main.rs:3930-4045` (simulated_data_task) |

---

## 3. 具体技术实现

### 3.1 构建上下文与 Dockerfile 关联

#### Dockerfile.rust (多阶段构建)

**路径**: `/home/sansha/Github/RuView/docker/Dockerfile.rust`

```dockerfile
# Stage 1: Build
FROM rust:1.85-bookworm AS builder
WORKDIR /build
COPY rust-port/wifi-densepose-rs/Cargo.toml rust-port/wifi-densepose-rs/Cargo.lock ./
COPY rust-port/wifi-densepose-rs/crates/ ./crates/
COPY vendor/ruvector/ /build/vendor/ruvector/
RUN cargo build --release -p wifi-densepose-sensing-server

# Stage 2: Runtime
FROM debian:bookworm-slim
COPY --from=builder /build/target/release/sensing-server /app/sensing-server
COPY ui/ /app/ui/
EXPOSE 3000 3001 5005/udp
ENV CSI_SOURCE=auto
ENTRYPOINT ["/bin/sh", "-c"]
CMD ["/app/sensing-server --source ${CSI_SOURCE} ..."]
```

**关键技术点**:
- **Rust 1.85**: 使用最新稳定版 Rust 编译器
- **Workspace 构建**: 构建目标为 `-p wifi-densepose-sensing-server` crate
- **RuVector 依赖**: 从 `vendor/ruvector/` 复制信号处理库
- **UI 静态文件**: 将 `ui/` 目录复制到容器 `/app/ui/`

#### Dockerfile.python

**路径**: `/home/sansha/Github/RuView/docker/Dockerfile.python`

```dockerfile
FROM python:3.11-slim-bookworm
COPY v1/requirements-lock.txt /app/requirements.txt
RUN pip install --no-cache-dir -r requirements.txt websockets uvicorn fastapi
COPY v1/ /app/v1/
COPY ui/ /app/ui/
EXPOSE 8765 8080
CMD ["python", "-m", "v1.src.sensing.ws_server"]
```

### 3.2 核心服务实现 (Rust)

**文件**: `/home/sansha/Github/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs` (4846 行)

#### 3.2.1 数据类型定义

```rust
// ESP32 CSI 帧结构 (ADR-018)
#[derive(Debug, Clone)]
struct Esp32Frame {
    magic: u32,           // 0xC511_0001
    node_id: u8,
    n_antennas: u8,
    n_subcarriers: u8,
    freq_mhz: u16,
    sequence: u32,
    rssi: i8,
    noise_floor: i8,
    amplitudes: Vec<f64>,
    phases: Vec<f64>,
}

// WebSocket 广播更新
#[derive(Debug, Clone, Serialize, Deserialize)]
struct SensingUpdate {
    msg_type: String,
    timestamp: f64,
    source: String,
    tick: u64,
    nodes: Vec<NodeInfo>,
    features: FeatureInfo,
    classification: ClassificationInfo,
    signal_field: SignalField,
    vital_signs: Option<VitalSigns>,
    // ... 多人体检测、姿态估计等字段
}
```

#### 3.2.2 UDP 接收任务

```rust
async fn udp_receiver_task(state: SharedState, udp_port: u16) {
    let socket = UdpSocket::bind(format!("0.0.0.0:{udp_port}")).await?;
    let mut buf = [0u8; 2048];
    loop {
        match socket.recv_from(&mut buf).await {
            Ok((len, src)) => {
                // 尝试解析边缘生命体征包 (ADR-039)
                if let Some(vitals) = parse_esp32_vitals(&buf[..len]) {
                    // 处理边缘计算数据
                }
                // 尝试解析 WASM 输出包 (ADR-040)
                if let Some(wasm) = parse_wasm_output(&buf[..len]) {
                    // 处理 WASM 模块输出
                }
                // 解析标准 CSI 帧
                if let Some(frame) = parse_esp32_frame(&buf[..len]) {
                    // 特征提取、分类、广播
                }
            }
        }
    }
}
```

#### 3.2.3 特征提取算法

```rust
fn extract_features_from_frame(
    frame: &Esp32Frame,
    frame_history: &VecDeque<Vec<f64>>,
    sample_rate_hz: f64,
) -> (FeatureInfo, ClassificationInfo, f64, Vec<f64>, f64) {
    // 1. 子载波重要性加权 (RuVector Phase 1)
    let sub_sensitivity: Vec<f64> = frame.amplitudes.iter().map(|a| a.abs()).collect();
    let importance_weights = compute_subcarrier_importance_weights(&sub_sensitivity);
    
    // 2. 时序方差计算
    let sub_variances = compute_subcarrier_variances(frame_history, n_sub);
    
    // 3. 运动评分 (融合时序差分、方差、运动频带功率)
    let motion_score = (temporal_motion_score * 0.4 + variance_motion * 0.2 + ...).clamp(0.0, 1.0);
    
    // 4. 呼吸率估计 (Goertzel 滤波器组)
    let breathing_rate_hz = estimate_breathing_rate_hz(frame_history, sample_rate_hz);
    
    // 5. 信号质量评估 (基于 SNR 和稳定性)
    let signal_quality = (snr_quality * 0.6 + stability * 0.4).clamp(0.0, 1.0);
}
```

#### 3.2.4 多人体检测算法

```rust
// 基于子载波相关图的 DynamicMinCut 人数估计
fn estimate_persons_from_correlation(frame_history: &VecDeque<Vec<f64>>) -> usize {
    // 构建相关图: 节点=活跃子载波, 边=Pearson 相关系数
    let mut edges: Vec<(u64, u64, f64)> = Vec::new();
    // ... 计算相关系数
    
    // 运行最小割
    let mc: DynamicMinCut = MinCutBuilder::new().exact().with_edges(edges).build()?;
    let cut_ratio = mc.min_cut_value() / total_edge_weight;
    
    // 根据割比率判断人数
    match cut_ratio {
        > 0.4 => 1,      // 紧耦合 -> 1人
        > 0.15 => 2,     // 中等分离 -> 2人
        _ => 3,          // 高度分离 -> 3+人
    }
}
```

### 3.3 Python 服务实现

**文件**: `/home/sansha/Github/RuView/v1/src/sensing/ws_server.py` (519 行)

```python
class SensingWebSocketServer:
    def _create_collector(self):
        # 1. 探测 ESP32 UDP
        if probe_esp32_udp(ESP32_UDP_PORT, timeout=2.0):
            return Esp32UdpCollector(port=ESP32_UDP_PORT)
        
        # 2. 平台特定 WiFi 采集
        collector = create_collector(preferred="auto")
        return collector
    
    async def _tick_loop(self):
        while self._running:
            samples = self.collector.get_samples(n=n_needed)
            features = self.extractor.extract(samples)
            result = self.classifier.classify(features)
            message = self._build_message(features, result)
            await self._broadcast(message)
            await asyncio.sleep(TICK_INTERVAL)  # 0.5s
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件依赖图

```
docker-compose.yml
├── sensing-server (Rust)
│   ├── docker/Dockerfile.rust
│   │   └── rust-port/wifi-densepose-rs/
│   │       ├── Cargo.toml
│   │       └── crates/
│   │           ├── wifi-densepose-sensing-server/src/main.rs (4846行)
│   │           ├── wifi-densepose-signal/src/ (信号处理)
│   │           ├── wifi-densepose-wifiscan/src/ (WiFi扫描)
│   │           └── ruv-neural/ (RuVector神经网络)
│   └── ui/ (静态前端)
│
└── python-sensing (Python)
    ├── docker/Dockerfile.python
    │   └── v1/src/sensing/ws_server.py (519行)
    │       ├── v1/src/sensing/rssi_collector.py
    │       ├── v1/src/sensing/feature_extractor.py
    │       └── v1/src/sensing/classifier.py
    └── ui/
```

### 4.2 REST API 端点映射

**Rust 服务** (`main.rs:4724-4785`):

| 端点 | 处理器 | 功能 |
|------|--------|------|
| `GET /health` | `health` | 服务健康检查 |
| `GET /api/v1/sensing/latest` | `latest` | 最新感知数据 |
| `GET /api/v1/vital-signs` | `vital_signs_endpoint` | 生命体征 (HR/RR) |
| `GET /api/v1/pose/current` | `pose_current` | 当前姿态估计 |
| `GET /api/v1/nodes` | `nodes_endpoint` | 多节点健康状态 |
| `WS /ws/sensing` | `ws_sensing_handler` | 实时数据流 |
| `WS /api/v1/stream/pose` | `ws_pose_handler` | 姿态数据流 |

### 4.3 关键配置常量

```rust
// main.rs 中的关键常量
const FRAME_HISTORY_CAPACITY: usize = 100;        // 帧历史容量
const ESP32_OFFLINE_TIMEOUT: Duration = Duration::from_secs(5);  // 离线检测超时
const DEBOUNCE_FRAMES: u32 = 4;                   // 状态去抖帧数
const MOTION_EMA_ALPHA: f64 = 0.15;              // 运动平滑系数
const VITAL_MEDIAN_WINDOW: usize = 21;           // 生命体征中值滤波窗口
const COHERENCE_WINDOW: usize = 20;              // 相干性评分窗口
```

---

## 5. 依赖与外部交互

### 5.1 外部系统交互

```
┌─────────────────┐     UDP 5005      ┌─────────────────┐
│   ESP32 节点    │ ─────────────────> │  sensing-server │
│  (CSI 数据流)   │                    │  (Rust/Pyhton)  │
└─────────────────┘                    └────────┬────────┘
                                                │
                       ┌───────────────────────┼───────────────────────┐
                       │                       │                       │
                       v                       v                       v
                ┌─────────────┐        ┌─────────────┐        ┌─────────────┐
                │  WebSocket  │        │  REST API   │        │  静态UI服务  │
                │  ws://:3001 │        │  http://:3000│       │  /ui/index.html│
                └─────────────┘        └─────────────┘        └─────────────┘
```

### 5.2 内部 Crate 依赖

**wifi-densepose-sensing-server/Cargo.toml**:

```toml
[dependencies]
axum = { workspace = true }                    # Web 框架
tower-http = { version = "0.5", features = ["fs", "cors"] }
tokio = { workspace = true, features = ["full"] }
serde = { workspace = true }                   # 序列化
tracing = { workspace = true }                 # 日志

# 内部 crates
wifi-densepose-wifiscan = { path = "../wifi-densepose-wifiscan" }
wifi-densepose-signal = { path = "../wifi-densepose-signal" }
```

### 5.3 部署脚本集成

**install.sh** (第20行定义 docker profile):
```bash
Profiles:
  docker   - Docker-based deployment
```

**Makefile** (第26-27行):
```makefile
install-docker:
	@./install.sh --profile docker --yes

run-docker:
	docker compose up
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 | 相关代码 |
|------|----------|------|----------|
| **端口冲突** | 中 | 3000/3001/5005 被占用时服务启动失败 | `main.rs:4714-4720` |
| **UDP 数据丢失** | 中 | 高并发 CSI 帧可能导致缓冲区溢出 | `main.rs:3517` (buf[2048]) |
| **时序漂移** | 低 | 模拟数据源的 tick 间隔可能漂移 | `main.rs:3931` |
| **内存泄漏** | 低 | node_states 长期运行可能累积 | `main.rs:3907-3917` (已处理) |
| **CSI_SOURCE 注入** | 低 | 命令行注入风险 (通过 `${CSI_SOURCE}`) | `docker-compose.yml:22` |

### 6.2 边界条件

1. **单节点限制**: 当前单人检测优化，3+ 人检测需要 ≥3 个 ESP32 节点
2. **采样率依赖**: 生命体征检测依赖 10-100 Hz 的 CSI 采样率
3. **网络隔离**: Docker 容器内无法直接访问主机 WiFi 接口 (netsh 不可用)
4. **平台限制**: `wifi` 模式在 Windows 主机上运行，但容器内不可用

### 6.3 改进建议

#### 6.3.1 配置管理优化

当前 `CSI_SOURCE` 通过 shell 变量注入，建议改为：

```yaml
# 建议改进
environment:
  - CSI_SOURCE=${CSI_SOURCE:-auto}
command: ["/app/sensing-server"]
args:
  - "--source"
  - "${CSI_SOURCE:-auto}"
  # 避免 shell 注入，使用数组形式
```

#### 6.3.2 健康检查增强

```yaml
# 建议添加
services:
  sensing-server:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
```

#### 6.3.3 资源限制

```yaml
# 建议添加
deploy:
  resources:
    limits:
      cpus: '2'
      memory: 1G
    reservations:
      cpus: '0.5'
      memory: 256M
```

#### 6.3.4 网络模式优化

对于 ESP32 UDP 接收，建议明确使用 host 网络模式或端口映射：

```yaml
# 对于需要接收广播包的场景
network_mode: host  # Linux only
# 或
ports:
  - "0.0.0.0:5005:5005/udp"  # 明确绑定所有接口
```

#### 6.3.5 日志管理

```yaml
# 建议添加
logging:
  driver: "json-file"
  options:
    max-size: "100m"
    max-file: "3"
```

### 6.4 监控指标建议

基于代码分析，建议监控以下指标：

| 指标 | 来源 | 告警阈值 |
|------|------|----------|
| `tick` 计数 | `AppStateInner.tick` | 5秒内无增长 |
| `receiver_count` | `broadcast::Sender.receiver_count()` | > 100 (连接过多) |
| `node_states` 大小 | `HashMap<u8, NodeState>.len()` | > 50 (异常节点) |
| ESP32 离线检测 | `last_esp32_frame.elapsed()` | > 5s |
| 帧处理延迟 | `tick_ms` 对比实际间隔 | > 200ms |

---

## 7. 总结

`docker-compose.yml` 是 WiFi-DensePose 项目的核心部署配置，通过定义 Rust 和 Python 双栈服务，实现了：

1. **灵活的部署选项**: 生产环境使用 Rust 高性能服务，开发环境使用 Python 快速迭代
2. **统一的数据接口**: 两个服务暴露兼容的 WebSocket 和 REST API
3. **可配置的数据源**: 通过 `CSI_SOURCE` 环境变量支持 ESP32、WiFi、模拟三种数据源
4. **完整的信号处理链路**: 从 UDP 数据接收、特征提取、多人体检测到姿态估计

该配置与 `install.sh`、`Makefile` 形成完整的部署工具链，支持从开发到生产的全生命周期管理。
