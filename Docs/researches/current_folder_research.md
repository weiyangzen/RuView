# WiFi-DensePose 项目深度研究文档

**研究执行器**: kimi (k2p5)  
**研究范围**: /home/sansha/Github/RuView  
**研究日期**: 2026-04-04  
**文档版本**: 1.0

---

## 1. 场景与职责

### 1.1 项目概述

WiFi-DensePose 是一个基于 WiFi 信道状态信息 (CSI, Channel State Information) 的人体姿态估计与活动识别系统。该项目利用 WiFi 信号在环境中传播时的多径效应，通过分析信号变化来推断人体位置、姿态和活动状态，无需依赖摄像头等视觉传感器。

### 1.2 核心应用场景

| 场景 | 描述 | 技术特点 |
|------|------|----------|
| **智能家居** | 人员存在检测、活动识别、跌倒检测 | 隐私保护、无摄像头 |
| **灾难救援 (WiFi-MAT)** | 废墟中幸存者检测、生命体征监测 | 穿透障碍物、多静态感知 |
| **医疗健康** | 呼吸监测、心率检测、睡眠质量分析 | 非接触式、长期监测 |
| **安防监控** | 入侵检测、区域监控、人员追踪 | 24/7 运行、低误报 |
| **工业安全** | 受限空间人员监测、叉车接近预警 | 恶劣环境适应 |

### 1.3 系统架构职责

```
┌─────────────────────────────────────────────────────────────────┐
│                        WiFi-DensePose 系统                       │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │  硬件采集层  │  │  信号处理层  │  │      AI/ML 推理层        │  │
│  │             │  │             │  │                         │  │
│  │ • ESP32-S3  │→ │ • CSI 预处理 │→ │ • 模态转换网络           │  │
│  │ • Intel 5300│  │ • 相位净化   │  │ • DensePose 头部         │  │
│  │ • Atheros   │  │ • 特征提取   │  │ • 生命体征分类器         │  │
│  │ • 路由器    │  │ • 运动检测   │  │ • 废墟穿透模型           │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
│         ↓                ↓                    ↓                 │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    API 服务层 (Python/Rust)              │    │
│  │  • FastAPI REST API  • WebSocket 流  • 实时监控          │    │
│  └─────────────────────────────────────────────────────────┘    │
│         ↓                                                       │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    应用与可视化层                        │    │
│  │  • Web UI  • 移动应用  • 3D 可视化  • 告警系统           │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 CSI 数据采集与解析

**目的**: 从 WiFi 硬件设备获取原始信道状态信息

**关键组件**:
- `ESP32CSIParser`: 解析 ESP32 文本格式 CSI 数据
- `ESP32BinaryParser`: 解析 ADR-018 二进制帧格式 (Magic: 0xC5110001)
- `RouterCSIParser`: 路由器 CSI 数据解析 (Atheros 格式预留)

**数据格式**:
```
ESP32 二进制帧结构 (20字节头部 + N*2字节 I/Q):
┌─────────┬────────┬─────────┬─────────────┬────────────┬────────┬───────────┬──────────┬─────────┐
│ Magic   │ NodeID │ n_ant   │ n_subcarr   │ freq_mhz   │ seq    │ RSSI      │ noise    │ reserved│
│ 4 bytes │ 1 byte │ 1 byte  │ 2 bytes     │ 4 bytes    │4 bytes │ 1 byte    │ 1 byte   │ 2 bytes │
└─────────┴────────┴─────────┴─────────────┴────────────┴────────┴───────────┴──────────┴─────────┘
```

#### 2.1.2 信号处理管道

**目的**: 清洗、预处理和特征提取 CSI 数据

**处理流程**:
1. **噪声过滤**: 基于幅度阈值 (dB) 的噪声门限
2. **加窗处理**: Hamming 窗减少频谱泄漏
3. **幅度归一化**: 单位方差归一化
4. **特征提取**:
   - 幅度特征 (均值、方差)
   - 相位特征 (差分)
   - 相关特征 (天线间相关性矩阵)
   - 多普勒特征 (FFT 频谱)
   - 功率谱密度 (PSD)

#### 2.1.3 姿态估计 (DensePose)

**目的**: 将 CSI 数据转换为人体姿态估计

**技术路径**:
```
CSI 数据 → 模态转换网络 → 视觉特征 → DensePose 头部 → 姿态估计
```

**输出**:
- 人体关键点 (17个 COCO 格式关键点)
- 边界框 (x, y, width, height)
- 身体部位分割 (UV 坐标)
- 活动分类 (站立/行走/坐下/躺下)

#### 2.1.4 生命体征检测 (MAT)

**目的**: 灾难救援场景下的幸存者检测

**检测维度**:
- **呼吸检测**: 0.1-0.5 Hz 频段分析
- **心跳检测**: 0.8-2.0 Hz 频段分析
- **运动分类**: 静止/微动/大幅运动

**分类器集成**:
- 传统信号处理检测器
- ML 增强检测 (可选)
- 集成投票机制

### 2.2 验证与信任机制

#### 2.2.1 Trust Kill Switch (`verify`)

**目的**: 证明信号处理管道是真实实现而非模拟

**机制**:
1. 加载预定义参考信号 (`sample_csi_data.json`)
2. 通过实际 CSIProcessor 处理
3. 计算特征输出的 SHA-256 哈希
4. 与预期哈希比对验证

**关键代码** (`v1/data/proof/verify.py`):
```python
# 生产级配置
PROCESSOR_CONFIG = {
    "sampling_rate": 100,
    "window_size": 56,
    "overlap": 0.5,
    "noise_threshold": -60,
    "human_detection_threshold": 0.8,
    "smoothing_factor": 0.9,
}

# 确定性字节序列化 → SHA-256 哈希
hasher.update(feature_bytes)
computed_hash = hasher.hexdigest()
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CSI 数据类型 (Python)

```python
@dataclass
class CSIData:
    timestamp: datetime          # 测量时间戳
    amplitude: np.ndarray        # 幅度值 (n_antennas × n_subcarriers)
    phase: np.ndarray           # 相位值 (弧度)
    frequency: float            # 中心频率 (Hz)
    bandwidth: float            # 带宽 (Hz)
    num_subcarriers: int        # 子载波数量
    num_antennas: int           # 天线数量
    snr: float                  # 信噪比 (dB)
    metadata: Dict[str, Any]    # 附加元数据
```

#### 3.1.2 CSI 数据类型 (Rust)

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CsiData {
    pub timestamp: DateTime<Utc>,
    pub amplitude: Array2<f64>,      // ndarray 2D 数组
    pub phase: Array2<f64>,
    pub frequency: f64,
    pub bandwidth: f64,
    pub num_subcarriers: usize,
    pub num_antennas: usize,
    pub snr: f64,
    pub metadata: CsiMetadata,
}
```

### 3.2 关键处理流程

#### 3.2.1 CSI 预处理流程

```
原始 CSI 数据
    ↓
噪声过滤 (基于幅度阈值)
    ↓
加窗处理 (Hamming 窗)
    ↓
幅度归一化 (单位方差)
    ↓
特征提取
    ├── 幅度特征: mean, variance
    ├── 相位特征: phase difference
    ├── 相关特征: correlation matrix
    ├── 多普勒特征: FFT-based Doppler spectrum
    └── 功率谱密度: PSD
```

#### 3.2.2 姿态估计推理流程

```
CSI 数据输入 (batch, channels, height, width)
    ↓
ModalityTranslationNetwork.encode()
    ├── Conv2d 编码器层
    ├── BatchNorm + ReLU
    └── Dropout
    ↓
[可选] MultiheadAttention
    ↓
ModalityTranslationNetwork.decode()
    ├── ConvTranspose2d 解码器层
    └── Tanh 输出归一化
    ↓
DensePoseHead
    ├── 共享卷积层
    ├── 分割头 (身体部位分类)
    └── UV 回归头 (坐标预测)
    ↓
输出: {segmentation, uv_coordinates, confidence}
```

### 3.3 协议与通信

#### 3.3.1 ESP32 到聚合器通信

**传输协议**: UDP (端口 5005)

**数据流**:
```
ESP32-S3 节点 → UDP 数据包 → 聚合器 → CSI 解析器 → 处理管道
```

**NVS 配置参数** (ADR-060/066/073):
```
• WiFi 凭证: ssid, password
• 聚合器目标: target_ip, target_port
• TDM 时隙: tdm_slot, tdm_nodes
• 边缘智能: edge_tier, pres_thresh, fall_thresh
• 信道配置: csi_channel, hop_channels, dwell_ms
• Swarm 桥接: seed_url, seed_token, zone_name
```

#### 3.3.2 API 接口

**REST API** (FastAPI):
```
GET  /api/v1/pose/current          # 当前姿态估计
POST /api/v1/pose/analyze          # 触发姿态分析
GET  /api/v1/pose/zones/{id}/occupancy  # 区域占用率
GET  /api/v1/pose/zones/summary    # 所有区域摘要
POST /api/v1/pose/historical       # 历史数据查询
POST /api/v1/pose/calibrate        # 系统校准
```

**WebSocket 流**:
```
ws://host:8000/ws/pose/stream      # 实时姿态流
```

### 3.4 命令与工具

#### 3.4.1 安装脚本 (`install.sh`)

**功能**: 硬件检测、环境配置、依赖安装

**检测项**:
- 操作系统 (Linux/macOS)
- 架构 (x86_64/aarch64)
- 工具链 (Python, Rust, Docker, ESP-IDF)
- WiFi 硬件 (接口检测)
- GPU (NVIDIA CUDA / Apple Metal)

**安装配置**:
```bash
./install.sh --profile verify    # 仅验证 (~5MB)
./install.sh --profile python    # Python 管道 (~500MB)
./install.sh --profile rust      # Rust 管道 (~200MB)
./install.sh --profile browser   # WASM 构建 (~10MB)
./install.sh --profile field     # WiFi-MAT 救援套件 (~62MB)
```

#### 3.4.2 Makefile 目标

```makefile
make verify          # 运行信任终止开关
make build-rust      # 构建 Rust 工作区
make build-wasm      # 构建 WASM 包
make test-rust       # 运行 Rust 测试
make bench           # 信号处理基准测试
make run-api         # 启动 API 服务器
```

---

## 4. 关键代码路径与文件引用

### 4.1 Python 代码结构

```
v1/src/
├── api/
│   ├── main.py              # FastAPI 应用入口
│   ├── routers/
│   │   ├── pose.py          # 姿态估计 API 端点
│   │   ├── stream.py        # 流式数据端点
│   │   └── health.py        # 健康检查端点
│   ├── middleware/
│   │   ├── auth.py          # 认证中间件
│   │   └── rate_limit.py    # 限流中间件
│   └── websocket/
│       ├── connection_manager.py
│       └── pose_stream.py
├── core/
│   ├── csi_processor.py     # CSI 处理核心 (467行)
│   └── phase_sanitizer.py   # 相位净化
├── hardware/
│   └── csi_extractor.py     # CSI 提取器 (516行)
├── models/
│   ├── densepose_head.py    # DensePose 头部 (279行)
│   └── modality_translation.py  # 模态转换网络 (301行)
├── services/
│   ├── pose_service.py      # 姿态服务 (856行)
│   ├── hardware_service.py
│   └── stream_service.py
└── config/
    └── settings.py          # Pydantic 配置 (437行)
```

### 4.2 Rust 代码结构

```
rust-port/wifi-densepose-rs/
├── crates/
│   ├── wifi-densepose-core/     # 核心类型与错误定义
│   ├── wifi-densepose-signal/   # 信号处理库
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── csi_processor.rs # CSI 处理器 (789行)
│   │       ├── features.rs      # 特征提取
│   │       ├── motion.rs        # 运动检测
│   │       └── phase_sanitizer.rs
│   ├── wifi-densepose-mat/      # 灾难救援模块
│   │   └── src/
│   │       ├── lib.rs           # MAT 库入口 (626行)
│   │       ├── detection/
│   │       │   └── pipeline.rs  # 检测管道 (471行)
│   │       ├── domain/          # 领域模型
│   │       └── ml/              # ML 模型
│   ├── wifi-densepose-hardware/ # 硬件适配
│   ├── wifi-densepose-api/      # Rust API 服务
│   └── wifi-densepose-wasm/     # WASM 绑定
└── Cargo.toml                   # 工作区配置
```

### 4.3 关键文件清单

| 文件路径 | 行数 | 职责 |
|----------|------|------|
| `v1/src/core/csi_processor.py` | 467 | CSI 数据预处理、特征提取、人体检测 |
| `v1/src/hardware/csi_extractor.py` | 516 | CSI 数据解析 (ESP32/路由器格式) |
| `v1/src/services/pose_service.py` | 856 | 姿态估计服务、模型推理、API 实现 |
| `v1/src/models/densepose_head.py` | 279 | DensePose 神经网络头部 |
| `v1/src/models/modality_translation.py` | 301 | CSI 到视觉特征模态转换 |
| `v1/data/proof/verify.py` | 533 | 信任终止开关验证脚本 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/csi_processor.rs` | 789 | Rust CSI 处理器 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/lib.rs` | 626 | MAT 灾难救援库 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/detection/pipeline.rs` | 471 | 生命体征检测管道 |
| `firmware/esp32-csi-node/provision.py` | 308 | ESP32 NVS 配置烧录 |

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

**核心框架**:
```toml
fastapi>=0.104.0
uvicorn[standard]>=0.24.0
pydantic>=2.5.0
pydantic-settings>=2.1.0
```

**神经网络与 ML**:
```toml
torch>=2.1.0
torchvision>=0.16.0
numpy>=1.24.0
opencv-python>=4.8.0
scikit-learn>=1.3.0
```

**信号处理**:
```toml
scipy>=1.11.0
matplotlib>=3.7.0
pandas>=2.1.0
```

**数据库与缓存**:
```toml
sqlalchemy>=2.0.0
alembic>=1.13.0
asyncpg>=0.29.0
redis>=5.0.0
```

### 5.2 Rust 依赖

**信号处理**:
```toml
ndarray = { version = "0.15", features = ["serde"] }
ndarray-linalg = { version = "0.16", features = ["openblas-static"] }
rustfft = "6.1"
num-complex = "0.4"
```

**神经网络**:
```toml
tch = "0.14"           # PyTorch 绑定
ort = "2.0.0-rc.11"    # ONNX Runtime
candle-core = "0.4"    # 轻量级 ML 框架
candle-nn = "0.4"
```

**Web 框架**:
```toml
axum = { version = "0.7", features = ["ws", "macros"] }
tower = { version = "0.4", features = ["full"] }
tower-http = { version = "0.5", features = ["cors", "trace", "compression-gzip"] }
```

**RuVector 生态**:
```toml
ruvector-mincut = "2.0.4"
ruvector-attn-mincut = "2.0.4"
ruvector-temporal-tensor = "2.0.4"
ruvector-solver = "2.0.4"
ruvector-attention = "2.0.4"
ruvector-crv = "0.1.1"
ruvector-gnn = "2.0.5"
```

### 5.3 硬件依赖

**支持的 CSI 采集硬件**:
| 硬件 | 接口 | 状态 |
|------|------|------|
| ESP32-S3 | USB/UDP | 完全支持 |
| Intel 5300 | PCIe | 计划中 |
| Atheros AR9580 | USB | 预留接口 |
| 商用路由器 | SSH/Telnet | 部分支持 |

### 5.4 外部服务交互

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   WiFi-DensePose │     │   PostgreSQL    │     │     Redis       │
│     API 服务     │◄───►│   (主数据库)     │     │   (缓存/队列)    │
└────────┬────────┘     └─────────────────┘     └─────────────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  ESP32-S3 节点   │     │  Prometheus     │     │    Grafana      │
│   (CSI 采集)     │     │   (指标采集)     │     │   (可视化)      │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 技术风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| **硬件依赖** | 高 | CSI 采集需要特定硬件 (ESP32/Intel 5300) | 提供模拟模式用于开发测试 |
| **信号干扰** | 中 | 多径效应、干扰源影响信号质量 | 多天线阵列、信号融合算法 |
| **隐私合规** | 中 | WiFi 感知可能涉及隐私法规 | 匿名化处理、本地推理 |
| **模型泛化** | 中 | 跨环境性能下降 | 领域自适应、持续学习 |

#### 6.1.2 代码质量风险

```python
# 风险示例: pose_service.py 中的 mock 数据依赖
if self.settings.mock_pose_data:
    return self._generate_mock_poses()  # 生产环境必须禁用

# 缓解: 强制检查
if not self.settings.mock_pose_data and csi_data is None:
    raise NotImplementedError("生产模式需要真实 CSI 数据")
```

### 6.2 系统边界

#### 6.2.1 性能边界

| 指标 | 当前值 | 限制因素 |
|------|--------|----------|
| CSI 采样率 | 100-1000 Hz | 硬件能力 |
| 姿态估计延迟 | ~100ms | 模型推理时间 |
| 并发连接数 | 1000+ | 服务器配置 |
| 检测距离 | 5-10m | 信号衰减 |
| 穿墙深度 | 1-3m (MAT) | 信号衰减 |

#### 6.2.2 功能边界

- **姿态估计**: 当前支持 2D 关键点，3D 姿态需要多节点部署
- **多人场景**: 支持最多 10 人同时检测
- **活动识别**: 基础分类 (站立/行走/坐下/躺下)
- **生命体征**: 呼吸检测较成熟，心跳检测仍在优化

### 6.3 改进建议

#### 6.3.1 短期改进 (1-3个月)

1. **完善测试覆盖**
   ```python
   # 建议: 增加端到端集成测试
   # tests/e2e/test_full_pipeline.py
   async def test_full_pipeline_with_real_csi():
       # 使用真实 CSI 数据验证完整管道
       pass
   ```

2. **优化信号处理性能**
   ```rust
   // 建议: 使用 SIMD 加速 FFT 计算
   #[cfg(target_arch = "x86_64")]
   use std::arch::x86_64::*;
   ```

3. **增强错误处理**
   ```python
   # 建议: 细化 CSI 解析错误类型
   class CSIParseError(Exception):
       def __init__(self, error_code, message, raw_data_sample):
           self.error_code = error_code
           self.raw_sample = raw_data_sample  # 用于调试
   ```

#### 6.3.2 中期改进 (3-6个月)

1. **多静态感知架构**
   - 部署多个 ESP32 节点形成感知网格
   - 实现节点间时间同步 (TDM)
   - 多视角数据融合

2. **模型优化**
   - 量化模型减少推理延迟
   - TensorRT/ONNX 运行时优化
   - 边缘部署支持

3. **数据持久化增强**
   ```python
   # 建议: 实现 CSI 数据压缩存储
   class CsiDataCompressor:
       def compress(self, csi_data: CSIData) -> bytes:
           # 使用差分编码 + zstd 压缩
           pass
   ```

#### 6.3.3 长期改进 (6-12个月)

1. **联邦学习支持**
   - 分布式模型训练
   - 隐私保护的数据共享

2. **自适应感知**
   - 动态调整采样率
   - 环境变化自适应

3. **多模态融合**
   - 结合毫米波雷达
   - 音频辅助检测

### 6.4 架构债务

| 债务项 | 影响 | 建议解决方案 |
|--------|------|--------------|
| Python/Rust 双实现 | 维护成本 | 逐步迁移至 Rust，Python 仅保留 API 层 |
| Mock 数据分散 | 测试可靠性 | 集中 Mock 生成器，统一数据源 |
| 配置分散 | 部署复杂 | 统一配置中心，支持动态更新 |
| 文档滞后 | 上手难度 | 自动生成 API 文档，完善示例 |

---

## 7. 附录

### 7.1 术语表

| 术语 | 解释 |
|------|------|
| CSI | Channel State Information，信道状态信息 |
| DensePose | Facebook 提出的人体密集姿态估计方法 |
| MAT | Mass Casualty Assessment Tool，大规模伤亡评估工具 |
| TDM | Time Division Multiplexing，时分复用 |
| NVS | Non-Volatile Storage，非易失性存储 |
| ADR | Architecture Decision Record，架构决策记录 |

### 7.2 参考文档

- `docs/adr/` - 架构决策记录 (78 个 ADR)
- `docs/ddd/` - 领域驱动设计模型
- `docs/research/` - 研究论文与技术调研
- `CLAUDE.md` - 项目概述与快速开始

### 7.3 性能基准

```json
// benchmark_baseline.json (部分)
{
  "signal_processing": {
    "python_fps": 45,
    "rust_fps": 810,
    "speedup": "18x"
  },
  "inference": {
    "cpu_latency_ms": 120,
    "gpu_latency_ms": 35
  }
}
```

---

*文档结束*
