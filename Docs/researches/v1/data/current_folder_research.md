# v1/data 目录深度研究文档

**研究范围**: `/home/sansha/Github/RuView/v1/data`  
**研究时间**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 核心定位

`v1/data` 是 WiFi-DensePose 系统的**数据持久化与验证中心**，承担以下核心职责：

1. **SQLite 数据库持久化**: 存储设备、会话、CSI数据、姿态检测结果、系统指标和审计日志
2. **信任验证机制**: 通过确定性参考信号验证信号处理管道的真实性（Trust Kill Switch）
3. **系统降级支持**: 当 PostgreSQL 不可用时提供 SQLite 降级数据库

### 1.2 架构位置

```
┌─────────────────────────────────────────────────────────────────┐
│                     WiFi-DensePose v1                           │
├─────────────────────────────────────────────────────────────────┤
│  Hardware Layer        │  ESP32 CSI Node / Router               │
│  ├─ csi_extractor.py   │  CSI 数据提取器                        │
│  ├─ router_interface.py│  路由器接口                            │
│  └─ esp32_interface.py │  ESP32 接口                            │
├─────────────────────────────────────────────────────────────────┤
│  Core Processing       │                                        │
│  ├─ csi_processor.py   │  CSI 特征提取与处理                    │
│  ├─ pose_estimator.py  │ 姿态估计                               │
│  └─ signal_filters.py  │ 信号滤波                               │
├─────────────────────────────────────────────────────────────────┤
│  Data Layer            │  ← v1/data/ 所在位置                   │
│  ├─ proof/             │  信任验证包（参考信号+验证脚本）       │
│  ├─ *.db               │  SQLite 数据库文件                     │
│  └─ (runtime data)     │  运行时数据存储                        │
├─────────────────────────────────────────────────────────────────┤
│  API Layer             │  FastAPI 接口                          │
│  ├─ devices/           │  设备管理                              │
│  ├─ sessions/          │  会话管理                              │
│  └─ csi/               │  CSI 数据接口                          │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 目录结构

```
v1/data/
├── proof/                          # 信任验证包
│   ├── generate_reference_signal.py  # 参考信号生成器 (324 lines)
│   ├── verify.py                     # 验证脚本 (533 lines)
│   ├── sample_csi_data.json          # 1000帧合成CSI数据 (~10MB)
│   ├── sample_csi_meta.json          # 生成参数元数据 (85 lines)
│   └── expected_features.sha256      # 期望哈希值 (64 hex chars)
├── test_wifi_densepose.db          # 空测试数据库 (0 bytes)
└── wifi_densepose_fallback.db      # SQLite降级数据库 (192KB)
```

---

## 2. 功能点目的

### 2.1 Proof Bundle (v1/data/proof/)

**核心目标**: 提供可验证的、确定性的信号处理管道证明机制，解决 "it is mocked" 质疑。

**关键组件**:

| 组件 | 目的 | 技术特性 |
|------|------|----------|
| `generate_reference_signal.py` | 生成确定性合成CSI信号 | numpy seed=42, 5-path multipath, 人体运动调制 |
| `verify.py` | 验证管道输出与期望哈希匹配 | SHA-256 哈希比较, 生产代码路径 |
| `sample_csi_data.json` | 1000帧参考CSI数据 | 3天线×56子载波, 100Hz采样率 |
| `expected_features.sha256` | 已发布的期望哈希锚点 | `8c0680d7d285739ea9597715e84959d9c356c87ee3ad35b5f1e69a4ca41151c6` |

**验证流程**:

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│ 参考信号加载    │───→│ 生产管道处理     │───→│ 特征哈希计算    │
│ (1000 frames)   │    │ (CSIProcessor)   │    │ (SHA-256)       │
└─────────────────┘    └──────────────────┘    └────────┬────────┘
                                                        │
                                                        ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   PASS/FAIL     │←───│   哈希比较       │←───│ 期望哈希加载    │
│   判定输出      │    │   (== / !=)      │    │ (sha256文件)    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

### 2.2 SQLite 数据库

**核心目标**: 提供本地数据持久化和系统降级能力。

**数据库文件**:

| 文件 | 大小 | 用途 | 表结构 |
|------|------|------|--------|
| `wifi_densepose_fallback.db` | 192KB | PostgreSQL 降级数据库 | 6表: devices, sessions, csi_data, pose_detections, system_metrics, audit_logs |
| `test_wifi_densepose.db` | 0 bytes | 空测试数据库占位符 | 无 |

**表结构详情**:

```sql
-- devices: 设备管理
CREATE TABLE devices (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    device_type VARCHAR(50) NOT NULL,
    mac_address VARCHAR(17) NOT NULL UNIQUE,
    ip_address VARCHAR(45),
    status VARCHAR(20) CHECK (status IN ('active', 'inactive', 'maintenance', 'error')),
    location_name VARCHAR(255),
    coordinates_x/y/z FLOAT,
    config JSON,
    capabilities JSON,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- csi_data: CSI 原始数据存储
CREATE TABLE csi_data (
    id UUID PRIMARY KEY,
    sequence_number INTEGER NOT NULL,
    timestamp_ns INTEGER NOT NULL,
    device_id UUID NOT NULL REFERENCES devices(id),
    session_id UUID REFERENCES sessions(id),
    amplitude JSON NOT NULL,        -- 幅度数据 (JSON数组)
    phase JSON NOT NULL,            -- 相位数据 (JSON数组)
    frequency FLOAT NOT NULL CHECK (frequency > 0),
    bandwidth FLOAT NOT NULL CHECK (bandwidth > 0),
    rssi FLOAT,
    snr FLOAT,
    noise_floor FLOAT,
    tx_antenna INTEGER,
    rx_antenna INTEGER,
    num_subcarriers INTEGER NOT NULL CHECK (num_subcarriers > 0),
    processing_status VARCHAR(20) CHECK (processing_status IN ('pending', 'processing', 'completed', 'failed')),
    quality_score FLOAT,
    is_valid BOOLEAN NOT NULL,
    meta_data JSON,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(device_id, sequence_number, timestamp_ns)
);

-- pose_detections: 姿态检测结果
CREATE TABLE pose_detections (
    id UUID PRIMARY KEY,
    frame_number INTEGER NOT NULL,
    timestamp_ns INTEGER NOT NULL,
    session_id UUID NOT NULL REFERENCES sessions(id),
    person_count INTEGER NOT NULL CHECK (person_count >= 0),
    keypoints JSON,                 -- 关键点数据
    bounding_boxes JSON,            -- 边界框
    detection_confidence FLOAT CHECK (detection_confidence BETWEEN 0 AND 1),
    pose_confidence FLOAT CHECK (pose_confidence BETWEEN 0 AND 1),
    overall_confidence FLOAT CHECK (overall_confidence BETWEEN 0 AND 1),
    processing_time_ms FLOAT,
    model_version VARCHAR(50),
    algorithm VARCHAR(100),
    is_valid BOOLEAN NOT NULL,
    meta_data JSON,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- sessions: 会话管理
CREATE TABLE sessions (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    device_id UUID NOT NULL REFERENCES devices(id),
    status VARCHAR(20) CHECK (status IN ('active', 'completed', 'failed', 'cancelled')),
    total_frames INTEGER NOT NULL DEFAULT 0 CHECK (total_frames >= 0),
    processed_frames INTEGER NOT NULL DEFAULT 0 CHECK (processed_frames >= 0),
    error_count INTEGER NOT NULL DEFAULT 0 CHECK (error_count >= 0),
    config JSON,
    tags JSON,
    meta_data JSON,
    started_at DATETIME,
    ended_at DATETIME,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- system_metrics: 系统指标
CREATE TABLE system_metrics (
    id UUID PRIMARY KEY,
    metric_name VARCHAR(255) NOT NULL,
    metric_type VARCHAR(50) NOT NULL,
    value FLOAT NOT NULL,
    unit VARCHAR(50),
    labels JSON,
    tags JSON,
    source VARCHAR(255),
    component VARCHAR(100),
    description TEXT,
    meta_data JSON,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- audit_logs: 审计日志
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    event_name VARCHAR(255) NOT NULL,
    description TEXT,
    user_id VARCHAR(255),
    session_id VARCHAR(255),
    ip_address VARCHAR(45),
    user_agent TEXT,
    resource_type VARCHAR(100),
    resource_id VARCHAR(255),
    before_state JSON,
    after_state JSON,
    changes JSON,
    success BOOLEAN NOT NULL,
    error_message TEXT,
    meta_data JSON,
    tags JSON,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

## 3. 具体技术实现

### 3.1 参考信号生成 (generate_reference_signal.py)

**信号模型**:

```
CSI[antenna_a, subcarrier_k] = Σ_p {
    A_p * exp(j * (2π*f_k*τ_p + φ_{p,a}))
    * (1 + α_breathe * sin(2π*0.3*t + ψ_breathe_a))
    * (1 + α_walk * sin(2π*1.2*t + ψ_walk_a))
}
```

**参数配置**:

| 参数 | 值 | 说明 |
|------|-----|------|
| `num_antennas` | 3 | 天线数量 |
| `num_subcarriers` | 56 | 子载波数量 |
| `sampling_rate_hz` | 100 | 采样率 |
| `duration_s` | 10.0 | 持续时间 |
| `center_freq_hz` | 5.21e9 | 中心频率 (WiFi 5GHz Ch42) |
| `subcarrier_spacing_hz` | 312.5e3 | 子载波间隔 (802.11n/ac) |
| `num_paths` | 5 | 多径路径数 |
| `path_delays_ns` | [0, 15, 42, 78, 120] | 路径延迟 |
| `path_amplitudes` | [1.0, 0.6, 0.35, 0.18, 0.08] | 路径幅度 |
| `breathing_freq_hz` | 0.3 | 呼吸频率 (~18 breaths/min) |
| `breathing_depth` | 0.02 | 呼吸调制深度 (2%) |
| `walking_freq_hz` | 1.2 | 行走频率 (~72 strides/min) |
| `walking_depth` | 0.08 | 行走调制深度 (8%) |
| `numpy_seed` | 42 | 随机种子 (仅用于参数初始化) |

**生成流程**:

```python
def generate_deterministic_parameters():
    rng = np.random.RandomState(42)  # 仅在此处使用随机
    # ... 生成固定参数

def generate_csi_frames(params):
    # 确定性循环，无随机性
    for frame_idx in range(num_frames):
        t = frame_idx / sampling_rate
        # 计算多径叠加 + 运动调制
        # ...
```

### 3.2 验证脚本 (verify.py)

**核心验证流程**:

```python
# 1. 导入生产代码 (非测试替身)
from src.hardware.csi_extractor import CSIData
from src.core.csi_processor import CSIProcessor, CSIFeatures

# 2. 配置处理器
PROCESSOR_CONFIG = {
    "sampling_rate": 100,
    "window_size": 56,
    "overlap": 0.5,
    "noise_threshold": -60,
    "human_detection_threshold": 0.8,
    "smoothing_factor": 0.9,
    "max_history_size": 500,
    "enable_preprocessing": True,
    "enable_feature_extraction": True,
    "enable_human_detection": True,
}

# 3. 处理参考信号并计算哈希
def compute_pipeline_hash(data_path, verbose=False):
    signal_data = load_reference_signal(data_path)
    frames = signal_data["frames"][:VERIFICATION_FRAME_COUNT]  # 前100帧
    
    processor = CSIProcessor(PROCESSOR_CONFIG)
    hasher = hashlib.sha256()
    
    for frame in frames:
        csi_data = frame_to_csi_data(frame, signal_data)
        preprocessed = processor.preprocess_csi_data(csi_data)
        features = processor.extract_features(preprocessed)
        
        if features is not None:
            feature_bytes = features_to_bytes(features)
            hasher.update(feature_bytes)
        
        processor.add_to_history(csi_data)  # 用于Doppler计算
    
    return hasher.hexdigest()

# 4. 特征序列化为字节 (小端float64)
def features_to_bytes(features):
    parts = []
    for array in [
        features.amplitude_mean,
        features.amplitude_variance,
        features.phase_difference,
        features.correlation_matrix,
        features.doppler_shift,
        features.power_spectral_density,
    ]:
        flat = np.asarray(array, dtype=np.float64).ravel()
        parts.append(struct.pack(f"<{len(flat)}d", *flat))
    return b"".join(parts)
```

**代码审计功能**:

```python
def audit_codebase(base_dir=None):
    """扫描生产代码中的 mock/random 模式"""
    suspicious_patterns = [
        ("np.random.rand", "RANDOM_GENERATOR"),
        ("np.random.randn", "RANDOM_GENERATOR"),
        ("from unittest.mock import", "MOCK_IMPORT"),
        ("MagicMock", "MOCK_USAGE"),
        ("@patch(", "MOCK_USAGE"),
    ]
    excluded_dirs = {"testing", "tests", "test", "__pycache__", ".git"}
    # ... 扫描实现
```

### 3.3 CSI 处理器 (csi_processor.py)

**预处理流程**:

```python
def preprocess_csi_data(self, csi_data: CSIData) -> CSIData:
    # 1. 噪声移除 (基于阈值)
    cleaned_data = self._remove_noise(csi_data)
    # 2. Hamming 窗函数 (减少频谱泄漏)
    windowed_data = self._apply_windowing(cleaned_data)
    # 3. 幅度归一化 (单位方差)
    normalized_data = self._normalize_amplitude(windowed_data)
    return normalized_data
```

**特征提取**:

```python
def extract_features(self, csi_data: CSIData) -> CSIFeatures:
    # 1. 幅度特征 (均值、方差)
    amplitude_mean, amplitude_variance = self._extract_amplitude_features(csi_data)
    # 2. 相位特征 (相邻子载波相位差)
    phase_difference = self._extract_phase_features(csi_data)
    # 3. 相关性特征 (天线间相关矩阵)
    correlation_matrix = self._extract_correlation_features(csi_data)
    # 4. Doppler 特征 (时域相位差FFT)
    doppler_shift, power_spectral_density = self._extract_doppler_features(csi_data)
    
    return CSIFeatures(
        amplitude_mean=amplitude_mean,
        amplitude_variance=amplitude_variance,
        phase_difference=phase_difference,
        correlation_matrix=correlation_matrix,
        doppler_shift=doppler_shift,
        power_spectral_density=power_spectral_density,
        timestamp=datetime.now(timezone.utc),
        metadata={'processing_params': self.config}
    )
```

**Doppler 特征提取优化**:

```python
def _extract_doppler_features(self, csi_data: CSIData) -> tuple:
    n_doppler_bins = 64
    
    if len(self._phase_cache) >= 2:
        # 使用缓存的相位值 (O(1) 访问)
        window = min(len(self._phase_cache), self._doppler_window)
        cache_list = list(self._phase_cache)
        phase_matrix = np.array(cache_list[-window:])
        
        # 时域相位差
        phase_diffs = np.diff(phase_matrix, axis=0)
        mean_phase_diff = np.mean(phase_diffs, axis=1)
        
        # FFT 计算 Doppler 谱
        doppler_spectrum = np.abs(scipy.fft.fft(mean_phase_diff, n=n_doppler_bins)) ** 2
        doppler_spectrum = doppler_spectrum / np.max(doppler_spectrum)  # 归一化
        doppler_shift = doppler_spectrum
    else:
        doppler_shift = np.zeros(n_doppler_bins)
    
    # 功率谱密度
    psd = np.abs(scipy.fft.fft(csi_data.amplitude.flatten(), n=128)) ** 2
    
    return doppler_shift, psd
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件清单

| 文件路径 | 行数 | 类型 | 核心功能 |
|----------|------|------|----------|
| `v1/data/proof/generate_reference_signal.py` | 324 | Python | 确定性CSI参考信号生成器 |
| `v1/data/proof/verify.py` | 533 | Python | 管道验证与哈希比较 |
| `v1/data/proof/sample_csi_data.json` | ~10MB | JSON | 1000帧参考CSI数据 |
| `v1/data/proof/sample_csi_meta.json` | 85 | JSON | 生成参数文档 |
| `v1/data/proof/expected_features.sha256` | 1 | Text | 期望哈希锚点 |
| `v1/data/wifi_densepose_fallback.db` | 192KB | SQLite | 降级数据库 |
| `v1/data/test_wifi_densepose.db` | 0 | SQLite | 空测试数据库 |

### 4.2 依赖的生产代码

**验证脚本依赖**:

```python
# v1/data/proof/verify.py:48-57
V1_DIR = os.path.abspath(os.path.join(SCRIPT_DIR, "..", ".."))  # v1/data/proof -> v1/
if V1_DIR not in sys.path:
    sys.path.insert(0, V1_DIR)

# 导入生产代码 (非测试替身)
from src.hardware.csi_extractor import CSIData
from src.core.csi_processor import CSIProcessor, CSIFeatures
```

**被依赖的生产文件**:

| 文件 | 用途 | 关键类/函数 |
|------|------|-------------|
| `v1/src/hardware/csi_extractor.py` | CSI数据提取 | `CSIData` dataclass |
| `v1/src/core/csi_processor.py` | CSI处理管道 | `CSIProcessor`, `CSIFeatures` |

### 4.3 配置引用

**settings.py 中的数据库配置**:

```python
# v1/src/config/settings.py:72-74, 260-278
class Settings(BaseSettings):
    enable_database_failsafe: bool = True
    sqlite_fallback_path: str = "./data/wifi_densepose_fallback.db"
    
    def get_database_url(self) -> str:
        if self.database_url:
            return self.database_url
        # ... PostgreSQL 配置
        if self.enable_database_failsafe:
            return f"sqlite:///{self.sqlite_fallback_path}"
```

**alembic 迁移配置**:

```python
# v1/src/database/migrations/env.py:42-49
def get_database_url():
    try:
        settings = get_settings()
        return settings.get_database_url()
    except Exception:
        # Fallback to SQLite if settings can't be loaded
        return "sqlite:///./data/wifi_densepose_fallback.db"
```

### 4.4 调用方引用

**根目录验证脚本**:

```bash
# verify (根目录):22
PROOF_DIR="${SCRIPT_DIR}/v1/data/proof"
VERIFY_PY="${PROOF_DIR}/verify.py"
```

**见证包生成脚本**:

```bash
# scripts/generate-witness-bundle.sh:42-44
cp "$REPO_ROOT/v1/data/proof/verify.py" "$BUNDLE_DIR/proof/"
cp "$REPO_ROOT/v1/data/proof/expected_features.sha256" "$BUNDLE_DIR/proof/"
cp "$REPO_ROOT/v1/data/proof/generate_reference_signal.py" "$BUNDLE_DIR/proof/"
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

**验证脚本依赖**:

```python
# 标准库
import hashlib
import json
import os
import struct
import sys
import argparse
import time
from datetime import datetime, timezone

# 第三方库
import numpy as np

# 项目内部 (生产代码)
from src.hardware.csi_extractor import CSIData
from src.core.csi_processor import CSIProcessor, CSIFeatures
```

**CSI 处理器依赖**:

```python
import numpy as np
import scipy.signal
import scipy.fft
```

### 5.2 数据库依赖

**SQLite 版本**: 3.31.1 (从文件头推断)

**表关系**:

```
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│   devices   │◄──────│   sessions  │◄──────│  csi_data   │
│  (设备)     │  1:N  │  (会话)     │  1:N  │ (CSI数据)   │
└─────────────┘       └─────────────┘       └─────────────┘
                              ▲
                              │ 1:N
                       ┌─────────────┐
                       │pose_detections│
                       │ (姿态检测)   │
                       └─────────────┘
```

### 5.3 外部集成点

| 集成点 | 类型 | 说明 |
|--------|------|------|
| `verify` (根脚本) | Shell | 用户入口，调用 Python 验证 |
| `generate-witness-bundle.sh` | Shell | 见证包生成，包含 proof 目录 |
| `v1/src/config/settings.py` | Python | 数据库路径配置 |
| `v1/src/database/migrations/env.py` | Python | Alembic 迁移配置 |

---

## 6. 风险、边界与改进建议

### 6.1 风险分析

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| 哈希漂移 | 中 | numpy/scipy 版本变化导致哈希不匹配 | requirements-lock.txt 固定版本 |
| 浮点精度 | 低 | 跨平台 IEEE 754 差异 | 使用 float64 和小端字节序 |
| 数据库并发 | 中 | SQLite 不支持高并发写入 | 生产环境使用 PostgreSQL |
| 参考信号过期 | 低 | 算法变更导致旧信号不适用 | 定期重新生成哈希 |
| 测试数据库为空 | 低 | test_wifi_densepose.db 为空文件 | 测试时动态创建内存数据库 |

### 6.2 边界条件

**验证脚本边界**:

```python
# 仅处理前 100 帧 (1秒数据)
VERIFICATION_FRAME_COUNT = 100

# 需要至少 2 帧历史数据计算 Doppler
if len(self._phase_cache) >= 2:
    # ... Doppler 计算
else:
    doppler_shift = np.zeros(n_doppler_bins)
```

**数据库约束**:

```sql
-- 唯一约束: 设备+序列号+时间戳
CONSTRAINT uq_csi_device_seq_time UNIQUE (device_id, sequence_number, timestamp_ns)

-- 检查约束: 置信度范围
CONSTRAINT check_detection_confidence_range CHECK (detection_confidence BETWEEN 0 AND 1)

-- 外键约束: 级联行为
FOREIGN KEY(device_id) REFERENCES devices (id)
FOREIGN KEY(session_id) REFERENCES sessions (id)
```

### 6.3 改进建议

#### 6.3.1 验证机制增强

```python
# 建议: 添加版本化的哈希锚点
# expected_features.sha256 -> expected_features_v1.sha256
# 支持多版本共存，平滑升级

# 建议: 添加性能基准测试
# 在验证时同时检查处理速度是否达标
```

#### 6.3.2 数据库优化

```python
# 建议: 添加索引优化查询
# CREATE INDEX idx_csi_data_device_time ON csi_data(device_id, timestamp_ns);
# CREATE INDEX idx_csi_data_session ON csi_data(session_id);
# CREATE INDEX idx_pose_detections_session ON pose_detections(session_id);

# 建议: 分区表支持大数据量
# 按时间分区 csi_data 和 pose_detections
```

#### 6.3.3 监控与可观测性

```python
# 建议: 添加验证指标收集
verification_metrics = {
    "hash_match": True/False,
    "processing_time_ms": 123.45,
    "frames_processed": 100,
    "features_extracted": 100,
    "numpy_version": np.__version__,
    "scipy_version": scipy.__version__,
}
```

#### 6.3.4 安全加固

```python
# 建议: 参考信号完整性校验
# 在 sample_csi_data.json 中添加 SHA-256 校验和
# 防止参考信号被篡改

# 建议: 审计日志记录验证事件
# 每次验证结果写入 audit_logs 表
```

### 6.4 测试覆盖建议

| 测试类型 | 覆盖点 | 优先级 |
|----------|--------|--------|
| 单元测试 | `generate_reference_signal.py` 各函数 | 中 |
| 集成测试 | 验证脚本完整流程 | 高 |
| 回归测试 | 哈希稳定性跨版本 | 高 |
| 性能测试 | 100帧处理时间 < 1s | 中 |
| 边界测试 | 空数据、单帧数据 | 中 |

---

## 7. 附录

### 7.1 期望哈希值

```
8c0680d7d285739ea9597715e84959d9c356c87ee3ad35b5f1e69a4ca41151c6
```

### 7.2 常用命令

```bash
# 运行验证
python v1/data/proof/verify.py

# 详细输出
python v1/data/proof/verify.py --verbose

# 代码审计
python v1/data/proof/verify.py --audit

# 重新生成哈希
python v1/data/proof/verify.py --generate-hash

# 一键验证 (根目录)
./verify

# 生成见证包
bash scripts/generate-witness-bundle.sh
```

### 7.3 参考文档

- `docs/adr/ADR-011-python-proof-of-reality-mock-elimination.md` - 信任验证设计
- `docs/adr/ADR-028-esp32-capability-audit.md` - ESP32 能力审计
- `docs/build-guide.md` - 构建指南

---

*研究完成。本文档涵盖了 v1/data 目录的全部实现细节、依赖关系和改进建议。*
