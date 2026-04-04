# WiFi-DensePose v1/data 目录深度研究文档

> **研究范围**: `/home/sansha/Github/RuView/v1/data`  
> **研究时间**: 2026-04-05  
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 目录定位

`v1/data` 是 WiFi-DensePose 系统的**数据存储与验证中心**，承担以下核心职责：

1. **信任验证中心** (`proof/` 子目录): 提供可验证的、确定性的信号处理管道证明机制，解决"是否被 mock"的可证伪性问题
2. **数据库降级存储**: 当 PostgreSQL 不可用时，提供 SQLite 降级存储能力
3. **测试数据管理**: 为测试环境提供空数据库模板

### 1.2 解决的问题

| 问题 | 解决方案 |
|------|----------|
| 如何证明信号处理管道是真实的而非 mock | `proof/verify.py` 信任终止开关 |
| 如何确保管道输出可重现 | 确定性参考信号 + SHA-256 哈希验证 |
| PostgreSQL 故障时的数据存储 | `wifi_densepose_fallback.db` SQLite 降级 |
| 测试环境数据库初始化 | `test_wifi_densepose.db` 空模板 |

---

## 2. 功能点目的

### 2.1 信任验证系统 (proof/)

#### 2.1.1 参考信号生成器 (`generate_reference_signal.py`)

**目的**: 生成合成但确定性的 CSI (Channel State Information) 参考信号，用于验证信号处理管道的正确性。

**核心特性**:
- **合成而非真实**: 信号是数学生成的，不是真实 WiFi 捕获
- **完全确定性**: 使用 numpy seed=42，确保跨平台、跨运行的一致性
- **物理合理性**: 模拟 3 天线、56 子载波 WiFi 系统，包含呼吸(0.3Hz)和行走(1.2Hz)调制

**信号模型**:
```
CSI[a,k,t] = Σ_p { A_p * exp(j*(2π*f_k*τ_p + φ_{p,a})) 
             * (1 + d_breathe * sin(2π*0.3*t + ψ_breathe_a)) 
             * (1 + d_walk * sin(2π*1.2*t + ψ_walk_a)) }
```

**输出**:
- `sample_csi_data.json`: 1000 帧 CSI 数据 (10秒 @ 100Hz)
- `sample_csi_meta.json`: 生成参数文档

#### 2.1.2 验证脚本 (`verify.py`)

**目的**: 执行"信任终止开关"验证，证明信号处理管道是真实的。

**验证流程**:
1. 加载参考信号 (`sample_csi_data.json`)
2. 通过 **实际生产代码** (`CSIProcessor`) 处理每一帧
3. 提取特征向量 (`CSIFeatures`)
4. 计算 SHA-256 哈希
5. 与预期哈希 (`expected_features.sha256`) 比较

**关键设计**:
- 导入的是生产模块，而非测试替身
- 使用 `inspect.getfile()` 打印源码路径，确保透明度
- 支持 `--audit` 模式扫描代码库中的 mock/random 模式

#### 2.1.3 预期哈希 (`expected_features.sha256`)

**当前值**: `8c0680d7d285739ea9597715e84959d9c356c87ee3ad35b5f1e69a4ca41151c6`

**作用**: 作为"锚点"，任何对信号处理管道的修改都会改变哈希值，从而被检测到。

### 2.2 数据库降级存储

#### 2.2.1 SQLite 降级数据库 (`wifi_densepose_fallback.db`)

**目的**: 当 PostgreSQL 不可用时，自动降级到 SQLite 存储。

**配置** (来自 `v1/src/config/settings.py`):
```python
enable_database_failsafe: bool = True
sqlite_fallback_path: str = "./data/wifi_densepose_fallback.db"
```

**触发条件**:
1. PostgreSQL 连接失败
2. `enable_database_failsafe=True`

**实现** (`v1/src/database/connection.py`):
```python
async def _initialize_postgresql(self):
    try:
        await self._initialize_postgresql_primary()
    except Exception as e:
        if self.settings.enable_database_failsafe:
            await self._initialize_sqlite_fallback()
```

#### 2.2.2 测试数据库模板 (`test_wifi_densepose.db`)

**目的**: 为测试环境提供空数据库模板。

**状态**: 当前为空文件 (0 bytes)，作为占位符存在。

---

## 3. 具体技术实现

### 3.1 参考信号生成算法

#### 3.1.1 参数生成 (`generate_deterministic_parameters()`)

```python
def generate_deterministic_parameters():
    rng = np.random.RandomState(42)  # 固定种子
    
    # 系统参数 (固定)
    num_antennas = 3
    num_subcarriers = 56
    sampling_rate_hz = 100
    duration_s = 10.0
    center_freq_hz = 5.21e9  # WiFi 5GHz channel 42
    subcarrier_spacing_hz = 312.5e3  # 802.11n/ac 标准
    
    # 多径信道 (5条路径)
    path_delays_ns = np.array([0.0, 15.0, 42.0, 78.0, 120.0])
    path_amplitudes = np.array([1.0, 0.6, 0.35, 0.18, 0.08])
    path_phase_offsets = rng.uniform(-np.pi, np.pi, size=(5, 3))
    
    # 人体运动调制
    breathing_freq_hz = 0.3   # 18 次/分钟
    walking_freq_hz = 1.2     # 典型步频
    breathing_depth = 0.02    # 2% 幅度调制
    walking_depth = 0.08      # 8% 幅度调制
```

#### 3.1.2 帧生成 (`generate_csi_frames()`)

```python
def generate_csi_frames(params):
    for frame_idx in range(num_frames):
        t = frame_idx / sampling_rate
        
        # 计算人体运动调制因子
        breathing_mod = 1.0 + breathing_depth * sin(2π * 0.3 * t + phase)
        walking_mod = 1.0 + walking_depth * sin(2π * 1.2 * t + phase)
        motion_factor = breathing_mod * walking_mod
        
        # 累加多径贡献
        for each path:
            phase_from_delay = 2π * subcarrier_freqs * path_delay
            csi_complex += amplitude * motion_factor * exp(j * total_phase)
```

### 3.2 验证流程技术细节

#### 3.2.1 生产代码导入

```python
# v1/data/proof/verify.py:54-57
SCRIPT_DIR = os.path.dirname(os.path.abspath(__file__))
V1_DIR = os.path.abspath(os.path.join(SCRIPT_DIR, "..", ".."))
sys.path.insert(0, V1_DIR)

from src.hardware.csi_extractor import CSIData
from src.core.csi_processor import CSIProcessor, CSIFeatures
```

#### 3.2.2 处理器配置

```python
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
```

#### 3.2.3 特征序列化

```python
def features_to_bytes(features):
    """将 CSIFeatures 转换为确定性字节表示"""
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

#### 3.2.4 代码审计功能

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
    # ... 扫描逻辑
```

### 3.3 数据库降级机制

#### 3.3.1 初始化流程

```python
# v1/src/database/connection.py:67-88
async def _initialize_postgresql(self):
    postgresql_failed = False
    
    try:
        await self._initialize_postgresql_primary()
    except Exception as e:
        postgresql_failed = True
        if not self.settings.enable_database_failsafe:
            raise
    
    if postgresql_failed and self.settings.enable_database_failsafe:
        await self._initialize_sqlite_fallback()
```

#### 3.3.2 SQLite 初始化

```python
async def _initialize_sqlite_fallback(self):
    sqlite_path = self.settings.sqlite_fallback_path
    os.makedirs(os.path.dirname(sqlite_path), exist_ok=True)
    
    db_url = f"sqlite:///{sqlite_path}"
    async_db_url = f"sqlite+aiosqlite:///{sqlite_path}"
    
    self._async_engine = create_async_engine(async_db_url, ...)
    self._sync_engine = create_engine(db_url, poolclass=NullPool, ...)
```

#### 3.3.3 健康检查

```python
def is_using_sqlite_fallback(self) -> bool:
    if not self._async_engine:
        return False
    return "sqlite" in str(self._async_engine.url)
```

---

## 4. 关键代码路径与文件引用

### 4.1 目录结构

```
v1/data/
├── proof/                          # 信任验证系统
│   ├── generate_reference_signal.py   # 参考信号生成器 (324 lines)
│   ├── verify.py                      # 验证脚本 (533 lines)
│   ├── sample_csi_data.json           # 1000帧CSI数据 (~2MB)
│   ├── sample_csi_meta.json           # 生成参数文档
│   └── expected_features.sha256       # 预期哈希锚点
├── wifi_densepose_fallback.db      # SQLite降级数据库 (192KB)
└── test_wifi_densepose.db          # 测试用空模板 (0 bytes)
```

### 4.2 关键代码路径

| 功能 | 文件路径 | 行号范围 |
|------|----------|----------|
| 参考信号生成 | `v1/data/proof/generate_reference_signal.py` | 1-324 |
| 参数生成 | `v1/data/proof/generate_reference_signal.py` | 51-107 |
| 帧生成 | `v1/data/proof/generate_reference_signal.py` | 110-183 |
| 数据保存 | `v1/data/proof/generate_reference_signal.py` | 186-284 |
| 验证主流程 | `v1/data/proof/verify.py` | 387-533 |
| 哈希计算 | `v1/data/proof/verify.py` | 198-324 |
| 特征序列化 | `v1/data/proof/verify.py` | 167-196 |
| 代码审计 | `v1/data/proof/verify.py` | 327-384 |
| CSI处理器 | `v1/src/core/csi_processor.py` | 49-467 |
| 特征提取 | `v1/src/core/csi_processor.py` | 148-188 |
| 多普勒特征 | `v1/src/core/csi_processor.py` | 397-437 |
| CSI数据模型 | `v1/src/hardware/csi_extractor.py` | 31-43 |
| 数据库连接 | `v1/src/database/connection.py` | 30-640 |
| SQLite降级 | `v1/src/database/connection.py` | 151-195 |
| 配置设置 | `v1/src/config/settings.py` | 13-437 |

### 4.3 数据文件规格

#### 4.3.1 sample_csi_data.json

```json
{
  "description": "SYNTHETIC deterministic CSI reference signal...",
  "generator": "generate_reference_signal.py",
  "generator_version": "1.0.0",
  "numpy_seed": 42,
  "num_frames": 1000,
  "num_antennas": 3,
  "num_subcarriers": 56,
  "sampling_rate_hz": 100,
  "frequency_hz": 5210000000.0,
  "bandwidth_hz": 17500000.0,
  "frames": [
    {
      "frame_index": 0,
      "timestamp_s": 0.0,
      "amplitude": [[...56 values...], [...56...], [...56...]],  // 3 antennas
      "phase": [[...56 values...], [...56...], [...56...]]
    },
    // ... 999 more frames
  ]
}
```

#### 4.3.2 sample_csi_meta.json

```json
{
  "is_synthetic": true,
  "is_real_capture": false,
  "system_parameters": {
    "num_antennas": 3,
    "num_subcarriers": 56,
    "sampling_rate_hz": 100,
    "duration_s": 10.0,
    "center_frequency_hz": 5210000000.0
  },
  "multipath_channel": {
    "num_paths": 5,
    "path_delays_ns": [0.0, 15.0, 42.0, 78.0, 120.0],
    "path_amplitudes": [1.0, 0.6, 0.35, 0.18, 0.08]
  },
  "human_motion_signals": {
    "breathing": {"frequency_hz": 0.3, "modulation_depth": 0.02},
    "walking": {"frequency_hz": 1.2, "modulation_depth": 0.08}
  }
}
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| 依赖 | 用途 | 版本要求 |
|------|------|----------|
| numpy | 数值计算、信号生成 | 精确版本 (哈希敏感) |
| scipy | FFT、信号处理 | 精确版本 (哈希敏感) |
| struct | 字节序列化 | 标准库 |
| hashlib | SHA-256 计算 | 标准库 |
| json | 数据序列化 | 标准库 |
| inspect | 源码路径验证 | 标准库 |

### 5.2 内部依赖

| 模块 | 路径 | 用途 |
|------|------|------|
| CSIData | `v1/src/hardware/csi_extractor.py` | CSI数据结构 |
| CSIProcessor | `v1/src/core/csi_processor.py` | 信号处理管道 |
| CSIFeatures | `v1/src/core/csi_processor.py` | 特征数据结构 |
| Settings | `v1/src/config/settings.py` | 配置管理 |
| DatabaseManager | `v1/src/database/connection.py` | 数据库连接 |

### 5.3 调用关系

```
v1/data/proof/verify.py
    ├── imports: v1/src/core/csi_processor.CSIProcessor
    ├── imports: v1/src/hardware/csi_extractor.CSIData
    ├── reads: v1/data/proof/sample_csi_data.json
    ├── reads: v1/data/proof/expected_features.sha256
    └── calls: CSIProcessor.preprocess_csi_data()
        └── calls: CSIProcessor.extract_features()
            └── calls: _extract_doppler_features()
                └── uses: scipy.fft.fft()

v1/src/database/connection.py
    ├── writes: v1/data/wifi_densepose_fallback.db (降级时)
    └── reads: v1/data/wifi_densepose_fallback.db
```

### 5.4 被调用方

| 调用方 | 路径 | 用途 |
|--------|------|------|
| verify 脚本 | `./verify` | 用户入口，调用 verify.py |
| 生成脚本 | `./scripts/generate-witness-bundle.sh` | 打包验证材料 |
| CI/CD | `.github/workflows/*.yml` | 自动化验证 |

---

## 6. 风险、边界与改进建议

### 6.1 风险分析

#### 6.1.1 哈希脆弱性

**风险**: numpy/scipy 版本升级可能导致哈希变化，即使算法逻辑未变。

**证据**: `v1/requirements-lock.txt` 明确说明:
```
# The proof bundle (v1/data/proof/) depends on exact numerical behavior
# from numpy and scipy. Version changes will alter the SHA-256 hash.
```

**缓解**: 使用 `requirements-lock.txt` 锁定精确版本。

#### 6.1.2 浮点数平台差异

**风险**: 不同 CPU 架构 (x86 vs ARM) 的浮点数计算可能有微小差异。

**现状**: 使用 IEEE 754 double precision，跨平台一致性较好但未完全验证。

#### 6.1.3 SQLite 降级数据丢失

**风险**: `wifi_densepose_fallback.db` 是本地文件，容器重启可能丢失。

**现状**: 文件位于项目目录，非 Docker 卷挂载时数据不持久。

#### 6.1.4 空测试数据库

**风险**: `test_wifi_densepose.db` 当前为空，测试可能需要额外初始化。

### 6.2 边界条件

| 边界 | 描述 |
|------|------|
| 参考信号帧数 | 1000 帧 (10秒 @ 100Hz) |
| 验证帧数 | 100 帧 (前1秒) |
| 多普勒窗口 | 64 帧 |
| FFT 长度 | 128 (PSD), 64 (Doppler) |
| 天线数 | 3 |
| 子载波数 | 56 |
| 噪声阈值 | -60 dB |
| 检测阈值 | 0.8 |

### 6.3 改进建议

#### 6.3.1 哈希版本管理

**建议**: 添加哈希版本标签，支持多版本哈希验证。

```python
# expected_features.sha256 格式改进
v1.0.0:8c0680d7d285739ea9597715e84959d9c356c87ee3ad35b5f1e69a4ca41151c6
v1.1.0:xxxx...  # 未来版本
```

#### 6.3.2 跨平台验证

**建议**: 在 CI/CD 中添加多平台 (x86, ARM) 验证，确保哈希一致性。

```yaml
# .github/workflows/verify.yml
strategy:
  matrix:
    platform: [ubuntu-latest, macos-latest, self-hosted-arm64]
```

#### 6.3.3 SQLite 数据持久化

**建议**: 添加 Docker 卷挂载文档，确保降级数据持久化。

```yaml
# docker-compose.yml
volumes:
  - ./v1/data:/app/data:rw
```

#### 6.3.4 测试数据库初始化

**建议**: 为 `test_wifi_densepose.db` 添加 schema 初始化脚本。

```python
# v1/data/init_test_db.py
from src.database.models import Base
from sqlalchemy import create_engine

engine = create_engine(f"sqlite:///v1/data/test_wifi_densepose.db")
Base.metadata.create_all(engine)
```

#### 6.3.5 验证性能优化

**建议**: 当前验证处理 100 帧，可考虑并行处理加速。

```python
# verify.py 潜在优化
from concurrent.futures import ProcessPoolExecutor

with ProcessPoolExecutor() as executor:
    features = list(executor.map(process_frame, frames))
```

#### 6.3.6 元数据增强

**建议**: `sample_csi_meta.json` 添加更多验证信息。

```json
{
  "verification": {
    "expected_hash": "8c0680d7...",
    "hash_algorithm": "SHA-256",
    "frames_verified": 100,
    "numpy_version": "1.24.3",
    "scipy_version": "1.11.0"
  }
}
```

---

## 7. 附录

### 7.1 验证命令参考

```bash
# 运行验证
python v1/data/proof/verify.py

# 生成新哈希
python v1/data/proof/verify.py --generate-hash

# 详细输出
python v1/data/proof/verify.py --verbose

# 代码审计
python v1/data/proof/verify.py --audit

# 生成参考信号
python v1/data/proof/generate_reference_signal.py
```

### 7.2 相关 ADR

| ADR | 标题 | 相关性 |
|-----|------|--------|
| ADR-011 | Python Proof of Reality / Mock Elimination | 核心设计文档 |
| ADR-013 | Feature-Level Sensing on Commodity Gear | 硬件兼容性 |
| ADR-028 | ESP32 Capability Audit | 参考信号规格 |

### 7.3 文件清单

| 文件 | 大小 | 类型 | 描述 |
|------|------|------|------|
| `v1/data/proof/generate_reference_signal.py` | 11KB | Python | 信号生成器 |
| `v1/data/proof/verify.py` | 18KB | Python | 验证脚本 |
| `v1/data/proof/sample_csi_data.json` | ~2MB | JSON | 参考CSI数据 |
| `v1/data/proof/sample_csi_meta.json` | 3KB | JSON | 元数据 |
| `v1/data/proof/expected_features.sha256` | 64B | Text | 预期哈希 |
| `v1/data/wifi_densepose_fallback.db` | 192KB | SQLite | 降级数据库 |
| `v1/data/test_wifi_densepose.db` | 0B | SQLite | 测试模板 |

---

*研究完成。本文档涵盖了 v1/data 目录的全部实现细节、依赖关系和改进建议。*
