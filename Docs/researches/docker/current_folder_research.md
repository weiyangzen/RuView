# Docker 目录研究文档

> 研究执行器：kimi (k2p5)  
> 研究范围：`/home/sansha/Github/RuView/docker/` 目录及其上下文依赖  
> 研究日期：2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`docker/` 目录是 WiFi-DensePose 项目的容器化部署配置中心，负责定义和构建两个核心服务的容器镜像：

1. **Python 感知管道 (Python Sensing Pipeline)** - 基于 Python 的 RSSI 数据采集与 WebSocket 服务
2. **Rust 感知服务器 (Rust Sensing Server)** - 基于 Rust 的高性能 CSI 数据处理与多源融合服务

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 镜像构建 | 定义多阶段构建流程，优化最终镜像体积 |
| 服务编排 | 通过 docker-compose 协调多服务部署 |
| 环境隔离 | 提供一致的运行环境，消除宿主机依赖差异 |
| 部署标准化 | 支持开发、测试、生产环境的一致性部署 |

### 1.3 使用场景

- **开发环境**：快速启动完整服务栈进行功能验证
- **CI/CD 集成**：通过 `deploy.sh` 构建并推送镜像到 ECR
- **边缘部署**：在 IoT 网关或边缘服务器上运行 Rust 感知服务
- **无硬件测试**：使用模拟数据模式验证算法逻辑

---

## 2. 功能点目的

### 2.1 Dockerfile.python

**目的**：打包 Python 感知管道为可独立运行的容器服务

**核心功能**：
- 基于 `python:3.11-slim-bookworm` 构建，平衡体积与功能
- 安装 `websockets`, `uvicorn`, `fastapi` 等 Web 服务依赖
- 复制 `v1/` 和 `ui/` 目录，包含感知算法和前端资源
- 暴露 WebSocket (8765) 和 HTTP (8080) 端口
- 设置 `PYTHONUNBUFFERED=1` 和 `PYTHONDONTWRITEBYTECODE=1` 优化运行时行为

**启动命令**：
```bash
python -m v1.src.sensing.ws_server
```

### 2.2 Dockerfile.rust

**目的**：构建高性能 Rust 感知服务器，支持 CSI 数据实时处理

**核心功能**：
- **多阶段构建**：
  - Stage 1 (builder): 使用 `rust:1.85-bookworm` 编译 release 二进制
  - Stage 2 (runtime): 使用 `debian:bookworm-slim` 运行，大幅减小镜像体积
- 集成 RuVector 信号处理库 (`vendor/ruvector/`)
- 暴露 HTTP API (3000)、WebSocket (3001)、ESP32 UDP (5005/udp) 端口
- 支持 `CSI_SOURCE` 环境变量控制数据源：
  - `auto`: 自动探测 ESP32，否则回退到模拟数据
  - `esp32`: 接收真实 CSI 帧
  - `wifi`: 使用主机 WiFi RSSI (容器内不可用)
  - `simulated`: 生成合成 CSI 帧

**启动命令**：
```bash
/app/sensing-server --source ${CSI_SOURCE} --tick-ms 100 --ui-path /app/ui --http-port 3000 --ws-port 3001
```

### 2.3 docker-compose.yml

**目的**：定义多服务编排配置，支持一键启动完整感知栈

**服务定义**：

| 服务 | 镜像 | 端口映射 | 环境变量 |
|------|------|----------|----------|
| sensing-server | ruvnet/wifi-densepose:latest | 3000, 3001, 5005/udp | RUST_LOG, CSI_SOURCE |
| python-sensing | ruvnet/wifi-densepose:python | 8765, 8080 | PYTHONUNBUFFERED |

**关键配置**：
- 构建上下文设置为 `..` (项目根目录)，确保 Dockerfile 能访问所需资源
- `CSI_SOURCE` 默认值为 `auto`，支持运行时动态切换数据源

### 2.4 .dockerignore

**目的**：减少构建上下文大小，排除不必要的文件

**排除项**：
- `target/` - Rust 构建产物
- `.git/` - 版本控制数据
- `*.md`, `*.log` - 文档和日志
- `__pycache__/`, `*.pyc` - Python 缓存
- `.env` - 敏感环境变量
- `node_modules/` - Node.js 依赖
- `.claude/` - AI 助手相关文件

---

## 3. 具体技术实现

### 3.1 Python 感知管道技术实现

#### 3.1.1 数据流架构

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Data Source   │────▶│  RSSI Collector  │────▶│ Feature Extractor│
│  (ESP32/WiFi/   │     │  (rssi_collector)│     │(feature_extractor)│
│   Simulated)    │     │                  │     │                 │
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                          │
┌─────────────────┐     ┌──────────────────┐              │
│   WebSocket     │◀────│   Classifier     │◀─────────────┘
│   Broadcast     │     │  (classifier)    │
│  (ws_server)    │     │                  │
└────────┬────────┘     └──────────────────┘
         │
         ▼
┌─────────────────┐
│   UI Clients    │
│ (Browser/Mobile)│
└─────────────────┘
```

#### 3.1.2 关键数据结构

**WifiSample** (`v1/src/sensing/rssi_collector.py:35-45`):
```python
@dataclass(frozen=True)
class WifiSample:
    timestamp: float          # UNIX epoch seconds
    rssi_dbm: float           # Received signal strength in dBm
    noise_dbm: float          # Noise floor in dBm
    link_quality: float       # Link quality 0-1 (normalised)
    tx_bytes: int             # Cumulative TX bytes
    rx_bytes: int             # Cumulative RX bytes
    retry_count: int          # Cumulative retry count
    interface: str            # WiFi interface name
```

**RssiFeatures** (`v1/src/sensing/feature_extractor.py:30-55`):
```python
@dataclass
class RssiFeatures:
    # Time-domain
    mean: float = 0.0
    variance: float = 0.0
    std: float = 0.0
    skewness: float = 0.0
    kurtosis: float = 0.0
    range: float = 0.0
    iqr: float = 0.0
    
    # Frequency-domain
    dominant_freq_hz: float = 0.0
    breathing_band_power: float = 0.0   # 0.1 - 0.5 Hz
    motion_band_power: float = 0.0      # 0.5 - 3.0 Hz
    total_spectral_power: float = 0.0
    
    # Change-point
    change_points: List[int] = field(default_factory=list)
    n_change_points: int = 0
```

#### 3.1.3 协议实现

**ADR-018 ESP32 CSI 二进制帧格式** (`v1/src/sensing/ws_server.py:75-76`):
```
Header (20 bytes):
  [0..3]   magic (u32 LE) = 0xC5110001
  [4]      node_id (u8)
  [5]      n_antennas (u8)
  [6..7]   n_subcarriers (u16 LE)
  [8..11]  freq_mhz (u32 LE)
  [12..15] sequence (u32 LE)
  [16]     rssi (i8)
  [17]     noise_floor (i8)
  [18..19] reserved (2 bytes)
  
Payload:
  [20..]   I/Q data (2 bytes per pair)
```

**WebSocket 消息格式** (`v1/src/sensing/ws_server.py:346-400`):
```json
{
  "type": "sensing_update",
  "timestamp": 1234567890.123,
  "source": "esp32",
  "nodes": [...],
  "features": {
    "mean_rssi": -45.2,
    "variance": 12.3,
    "motion_band_power": 0.8,
    "breathing_band_power": 0.3
  },
  "classification": {
    "motion_level": "active",
    "presence": true,
    "confidence": 0.85
  },
  "signal_field": {
    "grid_size": [20, 1, 20],
    "values": [...]
  }
}
```

#### 3.1.4 信号处理算法

**特征提取流程** (`v1/src/sensing/feature_extractor.py:91-131`):
1. 时间窗口裁剪：保留最近 `window_seconds` 的数据
2. 采样率估计：从时间戳差分计算实际采样率
3. 时域特征：均值、方差、标准差、偏度、峰度、极差、四分位距
4. 频域特征：
   - 应用 Hann 窗减少频谱泄漏
   - 使用 `scipy.fft.rfft` 计算单边 FFT
   - 提取主导频率、呼吸带功率 (0.1-0.5 Hz)、运动带功率 (0.5-3.0 Hz)
5. 变点检测：CUSUM 算法检测信号均值突变

**分类逻辑** (`v1/src/sensing/classifier.py:95-151`):
```python
# Presence decision
presence = variance >= presence_variance_threshold (default 0.5)

# Motion level
if not presence:
    level = MotionLevel.ABSENT
elif motion_energy >= motion_energy_threshold (default 0.1):
    level = MotionLevel.ACTIVE
else:
    level = MotionLevel.PRESENT_STILL

# Confidence computation
confidence = 0.6 * base + 0.2 * spectral + 0.2 * agreement
```

### 3.2 Rust 感知服务器技术实现

#### 3.2.1 系统架构

```
┌─────────────────────────────────────────────────────────────────┐
│                     Sensing Server (Rust)                        │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │  HTTP API   │  │  WebSocket  │  │      UDP Receiver       │  │
│  │   (Axum)    │  │   Server    │  │    (ESP32 CSI Frames)   │  │
│  │   :3000     │  │   :3001     │  │        :5005/udp        │  │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘  │
│         │                │                      │                │
│         └────────────────┼──────────────────────┘                │
│                          ▼                                       │
│              ┌───────────────────────┐                           │
│              │    AppStateInner      │                           │
│              │  (Shared State +      │                           │
│              │   Broadcast Channel)  │                           │
│              └───────────┬───────────┘                           │
│                          │                                       │
│         ┌────────────────┼────────────────┐                      │
│         ▼                ▼                ▼                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │   VitalSign │  │   Feature   │  │   Pose      │              │
│  │   Detector  │  │   Extractor │  │   Tracker   │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
│                                                                  │
│  External Libraries:                                             │
│  - wifi-densepose-signal: CSI 信号处理                           │
│  - wifi-densepose-wifiscan: 多 BSSID WiFi 扫描                   │
│  - ruvector-mincut: 图割算法                                     │
└─────────────────────────────────────────────────────────────────┘
```

#### 3.2.2 关键数据结构

**Esp32Frame** (`rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs:169-182`):
```rust
struct Esp32Frame {
    magic: u32,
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
```

**SensingUpdate** (`main.rs:185-235`):
```rust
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
    enhanced_motion: Option<serde_json::Value>,
    enhanced_breathing: Option<serde_json::Value>,
    posture: Option<String>,
    signal_quality_score: Option<f64>,
    quality_verdict: Option<String>,
    bssid_count: Option<usize>,
    pose_keypoints: Option<Vec<[f64; 4]>>,
    model_status: Option<serde_json::Value>,
    persons: Option<Vec<PersonDetection>>,
    estimated_persons: Option<usize>,
    node_features: Option<Vec<PerNodeFeatureInfo>>,
}
```

#### 3.2.3 数据源探测与切换

**自动探测逻辑** (`main.rs:1822-1834`):
```rust
async fn probe_esp32(port: u16) -> bool {
    let addr = format!("0.0.0.0:{port}");
    match UdpSocket::bind(&addr).await {
        Ok(sock) => {
            let mut buf = [0u8; 256];
            match tokio::time::timeout(
                Duration::from_secs(2), 
                sock.recv_from(&mut buf)
            ).await {
                Ok(Ok((len, _))) => parse_esp32_frame(&buf[..len]).is_some(),
                _ => false,
            }
        }
        Err(_) => false,
    }
}
```

**Windows WiFi 多 BSSID 管道** (`main.rs:1456-1674`):
1. 使用 `netsh wlan show networks mode=bssid` 扫描多 AP 环境
2. 通过 `BssidRegistry` 维护 BSSID 观测历史
3. `WindowsWifiPipeline` 处理多 AP 帧，提取增强运动/呼吸估计
4. 回退到单接口 RSSI 采集（当多 BSSID 扫描失败时）

#### 3.2.4 信号处理算法

**子载波重要性加权** (`main.rs:940-966`):
```rust
fn compute_subcarrier_importance_weights(sensitivity: &[f64]) -> Vec<f64> {
    let max_sens = sensitivity.iter().cloned()
        .fold(f64::NEG_INFINITY, f64::max)
        .max(1e-9);
    
    // Compute median
    let mut sorted = sensitivity.to_vec();
    sorted.sort_by(|a, b| a.partial_cmp(b).unwrap_or(std::cmp::Ordering::Equal));
    let median = sorted[n / 2];
    
    sensitivity.iter().map(|&s| {
        if s >= median {
            1.0 + (s / max_sens).min(1.0)  // 1.0 - 2.0
        } else {
            0.5
        }
    }).collect()
}
```

**呼吸率估计 (Goertzel 算法)** (`main.rs:858-927`):
```rust
fn estimate_breathing_rate_hz(
    frame_history: &VecDeque<Vec<f64>>, 
    sample_rate_hz: f64
) -> f64 {
    // Build scalar time series: mean amplitude per frame
    let series: Vec<f64> = frame_history.iter()
        .map(|amps| amps.iter().sum::<f64>() / amps.len() as f64)
        .collect();
    
    // Goertzel power at candidate frequencies [0.1, 0.5] Hz
    let n_candidates = 9usize;
    for i in 0..n_candidates {
        let freq = f_low + (f_high - f_low) * i as f64 / (n_candidates - 1).max(1) as f64;
        let omega = 2.0 * PI * freq / sample_rate_hz;
        let coeff = 2.0 * omega.cos();
        
        // Goertzel iteration
        for &x in &detrended {
            let s = x + coeff * s_prev1 - s_prev2;
            s_prev2 = s_prev1;
            s_prev1 = s;
        }
        
        // Power = s_prev2² + s_prev1² - coeff * s_prev1 * s_prev2
        let power = s_prev2 * s_prev2 + s_prev1 * s_prev1 - coeff * s_prev1 * s_prev2;
        // Select frequency with max power
    }
}
```

**EMA 平滑与自适应基线** (`main.rs:1170-1216`):
```rust
fn smooth_and_classify(state: &mut AppStateInner, raw: &mut ClassificationInfo, raw_motion: f64) {
    // 1. Adaptive baseline tracking
    if state.baseline_frames < BASELINE_WARMUP {
        state.baseline_motion = state.baseline_motion * 0.9 + raw_motion * 0.1;
    } else if raw_motion < state.smoothed_motion + 0.05 {
        state.baseline_motion = state.baseline_motion * (1.0 - BASELINE_EMA_ALPHA)
                              + raw_motion * BASELINE_EMA_ALPHA;
    }
    
    // 2. Baseline subtraction
    let adjusted = (raw_motion - state.baseline_motion * 0.7).max(0.0);
    
    // 3. EMA smoothing
    state.smoothed_motion = state.smoothed_motion * (1.0 - MOTION_EMA_ALPHA)
                          + adjusted * MOTION_EMA_ALPHA;
    
    // 4. Hysteresis debounce (4 frames at ~10 FPS = ~0.4s)
    if candidate == state.current_motion_level {
        state.debounce_counter = 0;
    } else if candidate == state.debounce_candidate {
        state.debounce_counter += 1;
        if state.debounce_counter >= DEBOUNCE_FRAMES {
            state.current_motion_level = candidate;
        }
    }
}
```

### 3.3 构建与部署命令

#### 3.3.1 本地构建

```bash
# Python 服务
docker build -f docker/Dockerfile.python -t ruvnet/wifi-densepose:python ..

# Rust 服务
docker build -f docker/Dockerfile.rust -t ruvnet/wifi-densepose:latest ..
```

#### 3.3.2 Docker Compose 启动

```bash
# 启动完整栈
cd docker && docker-compose up -d

# 指定数据源 (ESP32)
CSI_SOURCE=esp32 docker-compose up -d

# 仅启动 Rust 服务
docker-compose up -d sensing-server
```

#### 3.3.3 部署脚本集成

`deploy.sh` 中的镜像构建与推送 (`deploy.sh:163-183`):
```bash
build_and_push_images() {
    # ECR 登录
    aws ecr get-login-password --region "${AWS_REGION}" | \
        docker login --username AWS --password-stdin "${ECR_REPO}"
    
    # 构建镜像
    docker build -t "${PROJECT_NAME}:latest" .
    
    # 打标签并推送
    docker tag "${PROJECT_NAME}:latest" "${ecr_repo}:latest"
    docker tag "${PROJECT_NAME}:latest" "${ecr_repo}:$(git rev-parse --short HEAD)"
    
    docker push "${ecr_repo}:latest"
    docker push "${ecr_repo}:$(git rev-parse --short HEAD)"
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 Docker 配置

| 文件 | 路径 | 用途 |
|------|------|------|
| Dockerfile.python | `docker/Dockerfile.python` | Python 感知服务镜像定义 |
| Dockerfile.rust | `docker/Dockerfile.rust` | Rust 感知服务镜像定义 |
| docker-compose.yml | `docker/docker-compose.yml` | 多服务编排配置 |
| .dockerignore | `docker/.dockerignore` | 构建上下文排除规则 |

### 4.2 Python 感知管道

| 文件 | 路径 | 核心功能 |
|------|------|----------|
| ws_server.py | `v1/src/sensing/ws_server.py` | WebSocket 服务器、ESP32 UDP 采集、信号场生成 |
| rssi_collector.py | `v1/src/sensing/rssi_collector.py` | 多平台 RSSI 采集器 (Linux/Windows/macOS/模拟) |
| feature_extractor.py | `v1/src/sensing/feature_extractor.py` | 时域/频域特征提取、CUSUM 变点检测 |
| classifier.py | `v1/src/sensing/classifier.py` | 基于规则的存在/运动分类器 |
| requirements-lock.txt | `v1/requirements-lock.txt` | 锁定依赖版本 (numpy==1.26.4, scipy==1.14.1) |

### 4.3 Rust 感知服务器

| 文件 | 路径 | 核心功能 |
|------|------|----------|
| main.rs | `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs` | 服务器入口、UDP 接收、WebSocket 广播 |
| lib.rs | `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/lib.rs` | 库模块导出 |
| Cargo.toml | `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/Cargo.toml` | 依赖定义 (axum, tokio, wifi-densepose-signal) |
| Cargo.toml (workspace) | `rust-port/wifi-densepose-rs/Cargo.toml` | 工作空间配置、16 个成员 crate |

### 4.4 部署脚本

| 文件 | 路径 | 功能 |
|------|------|------|
| deploy.sh | `deploy.sh` | 完整部署编排 (Terraform + K8s + Helm + Docker) |
| install.sh | `install.sh` | 交互式安装器 (硬件检测、环境检查) |
| install-qemu.sh | `scripts/install-qemu.sh` | QEMU ESP32-S3 模拟器安装 |

---

## 5. 依赖与外部交互

### 5.1 构建依赖

#### Python 服务
| 依赖 | 版本 | 用途 |
|------|------|------|
| python | 3.11-slim | 基础运行时 |
| numpy | 1.26.4 | 数值计算 |
| scipy | 1.14.1 | FFT、统计函数 |
| websockets | latest | WebSocket 服务器 |
| uvicorn | latest | ASGI 服务器 |
| fastapi | latest | HTTP API 框架 |

#### Rust 服务
| 依赖 | 版本 | 用途 |
|------|------|------|
| rust | 1.85 | 编译器 |
| axum | 0.7 | Web 框架 |
| tokio | 1.35 | 异步运行时 |
| serde | 1.0 | 序列化 |
| wifi-densepose-signal | 0.3.0 | CSI 信号处理 |
| wifi-densepose-wifiscan | 0.3.0 | WiFi 扫描管道 |
| ruvector-mincut | 2.0.4 | 图割算法 |

### 5.2 运行时依赖

#### 外部服务
| 服务 | 协议/端口 | 说明 |
|------|-----------|------|
| ESP32 CSI 节点 | UDP 5005 | 真实 CSI 数据源 |
| WiFi 接口 | netsh/iw | Windows/Linux RSSI 采集 |
| ECR (AWS) | HTTPS 443 | 镜像仓库 |
| EKS (AWS) | HTTPS 443 | Kubernetes 集群 |

#### 内部服务间通信
| 通信方向 | 协议 | 数据 |
|----------|------|------|
| ESP32 → Rust Server | UDP | CSI 二进制帧 (ADR-018) |
| Rust Server → UI | WebSocket | JSON 感知更新 |
| Rust Server → UI | HTTP | REST API、静态文件 |
| Python Server → UI | WebSocket | JSON 感知更新 |

### 5.3 项目内部依赖关系

```
docker/
├── Dockerfile.python ──────┐
│                           ▼
│                    v1/src/sensing/
│                    ├── ws_server.py
│                    ├── rssi_collector.py
│                    ├── feature_extractor.py
│                    └── classifier.py
│                           ▲
│                    v1/requirements-lock.txt
│
├── Dockerfile.rust ────────┐
│                           ▼
│                    rust-port/wifi-densepose-rs/
│                    ├── Cargo.toml (workspace)
│                    └── crates/
│                        └── wifi-densepose-sensing-server/
│                            ├── src/main.rs
│                            └── Cargo.toml
│                           ▲
│                    vendor/ruvector/ (RuVector 库)
│
└── docker-compose.yml ◄────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 容器内 WiFi 访问限制

**风险描述**：
- Docker 容器默认无法访问宿主机的 WiFi 接口 (`/proc/net/wireless`)
- `rssi_collector.py:191-196` 明确检测到容器环境时会回退到模拟数据

**代码引用**：
```python
if not os.path.exists("/proc/net/wireless"):
    return False, (
        "/proc/net/wireless not found. "
        "This environment has no Linux wireless subsystem "
        "(common in Docker, WSL, or headless servers)."
    )
```

**缓解措施**：
- 使用 `--network host` 模式（Linux  only，安全性降低）
- 优先使用 ESP32 UDP 数据源（容器内完全支持）
- 使用模拟数据进行算法验证

#### 6.1.2 CSI_SOURCE=wifi 在容器内无效

**风险描述**：
- `Dockerfile.rust:48` 注释明确说明 `wifi` 选项在容器内不可用
- Windows netsh 依赖仅在 Windows 宿主机上有效

**代码引用**：
```dockerfile
# wifi      — use host Wi-Fi RSSI/scan data (Windows netsh; not available in containers)
```

#### 6.1.3 多架构构建缺失

**风险描述**：
- 当前 Dockerfile 未配置多架构构建 (linux/amd64, linux/arm64)
- 在 ARM 边缘设备（如 Raspberry Pi）上需要额外配置

#### 6.1.4 镜像体积优化空间

**当前状态**：
- Python 镜像基于 `slim` 版本，但仍包含完整 Python 运行时
- Rust 镜像使用多阶段构建已优化，但未启用 LTO 和 strip

### 6.2 边界条件

| 边界条件 | 限制 | 代码位置 |
|----------|------|----------|
| ESP32 离线超时 | 5 秒无数据标记为 offline | `main.rs:528` |
| 帧历史容量 | 100 帧 (~10s @ 100ms tick) | `main.rs:573` |
| 去抖动帧数 | 4 帧 (~0.4s @ 10 FPS) | `main.rs:1160` |
| 中值滤波窗口 | 21 帧（生命体征） | `main.rs:1285` |
| 相干性窗口 | 20 帧 | `main.rs:344` |
| 基线预热帧数 | 50 帧 | `main.rs:1166` |
| 最大骨长变化率 | 20% | `main.rs:342` |

### 6.3 改进建议

#### 6.3.1 增加健康检查

**建议**：在 Dockerfile 中添加 HEALTHCHECK 指令

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:3000/health || exit 1
```

#### 6.3.2 多架构构建支持

**建议**：添加 `docker-bake.hcl` 或更新 Dockerfile 支持多架构

```dockerfile
# 在 Dockerfile.rust 中添加
FROM --platform=$BUILDPLATFORM rust:1.85-bookworm AS builder
# ...
FROM --platform=$TARGETPLATFORM debian:bookworm-slim
```

#### 6.3.3 非 root 用户运行

**建议**：在运行时镜像中创建非特权用户

```dockerfile
RUN groupadd -r appuser && useradd -r -g appuser appuser
USER appuser
```

#### 6.3.4 资源限制配置

**建议**：在 docker-compose.yml 中添加资源限制

```yaml
services:
  sensing-server:
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 512M
        reservations:
          cpus: '0.5'
          memory: 128M
```

#### 6.3.5 日志轮转配置

**建议**：添加日志驱动配置

```yaml
services:
  sensing-server:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

#### 6.3.6 环境变量验证

**建议**：在容器启动时验证必需环境变量

```rust
// 在 main.rs 中添加
fn validate_env() -> Result<(), String> {
    if let Ok(source) = std::env::var("CSI_SOURCE") {
        match source.as_str() {
            "auto" | "esp32" | "wifi" | "simulated" => Ok(()),
            _ => Err(format!("Invalid CSI_SOURCE: {}", source)),
        }
    } else {
        Ok(()) // 使用默认值
    }
}
```

#### 6.3.7 监控指标暴露

**建议**：添加 Prometheus 指标端点

```rust
// 使用 metrics-exporter-prometheus
use metrics_exporter_prometheus::PrometheusBuilder;

PrometheusBuilder::new()
    .install_recorder()
    .expect("failed to install Prometheus recorder");
```

---

## 7. 附录

### 7.1 文件清单

```
docker/
├── .dockerignore           # 9 行，定义构建排除规则
├── Dockerfile.python       # 34 行，Python 服务镜像
├── Dockerfile.rust         # 56 行，Rust 服务镜像 (多阶段构建)
├── docker-compose.yml      # 33 行，服务编排配置
└── wifi-densepose-v1.rvf   # 13KB，预训练模型容器 (RVF 格式)
```

### 7.2 端口映射表

| 服务 | 容器端口 | 宿主机端口 | 协议 | 用途 |
|------|----------|------------|------|------|
| sensing-server | 3000 | 3000 | TCP | HTTP API |
| sensing-server | 3001 | 3001 | TCP | WebSocket |
| sensing-server | 5005 | 5005 | UDP | ESP32 CSI 数据 |
| python-sensing | 8765 | 8765 | TCP | WebSocket |
| python-sensing | 8080 | 8080 | TCP | HTTP UI |

### 7.3 环境变量参考

| 变量 | 默认值 | 说明 | 适用镜像 |
|------|--------|------|----------|
| CSI_SOURCE | auto | 数据源选择 | rust |
| RUST_LOG | info | 日志级别 | rust |
| PYTHONUNBUFFERED | 1 | Python 无缓冲输出 | python |
| SENSING_BIND_ADDR | 127.0.0.1 | 绑定地址 | rust |

---

*文档结束*
