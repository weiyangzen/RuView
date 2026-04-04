# v1/data 目录深度研究文档

**研究范围**: `/home/sansha/Github/RuView/v1/data`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 目录定位

`v1/data` 是 WiFi-DensePose 系统的**数据持久化与验证中心**，承担以下核心职责：

1. **Proof Bundle (证明包)**: 提供可验证的 CSI 信号处理管道正确性证明机制
2. **数据库文件存储**: 存放 SQLite 回退数据库文件，用于 PostgreSQL 不可用时降级运行
3. **参考信号数据**: 存储合成但确定性的 CSI 参考信号，用于 CI/CD 和回归测试
4. **测试数据支持**: 为单元测试和集成测试提供标准化的数据 fixture

### 1.2 在项目架构中的位置

```
v1/
├── data/                    # 本目录 - 数据持久化与验证
│   ├── proof/              # 证明包 - 可验证的管道正确性
│   ├── *.db                # SQLite 回退数据库
├── src/
│   ├── hardware/           # CSI 提取器 (被 verify.py 调用)
│   ├── core/               # CSI 处理器 (被 verify.py 调用)
│   ├── database/           # 数据库模型与连接管理
│   └── config/             # 配置管理 (引用 data 目录路径)
└── tests/                  # 测试套件 (使用 proof 数据)
```

---

## 2. 功能点目的

### 2.1 Proof Bundle (v1/data/proof/)

#### 2.1.1 核心目的

Proof Bundle 是一个**"信任终止开关"(Trust Kill Switch)**，解决以下问题：

> **问题**: 如何证明 WiFi-DensePose 的信号处理管道不是 Mock/伪造的？

> **解决方案**: 提供一个可复现的验证流程，任何人都可以运行 `verify.py` 来验证：
> 1. 相同的输入信号始终产生相同的 SHA-256 哈希输出
> 2. 处理代码路径包含真实的信号处理（FFT、Doppler、PSD）
> 3. 没有引入随机性

#### 2.1.2 组件说明

| 文件 | 用途 | 格式 |
|------|------|------|
| `generate_reference_signal.py` | 生成确定性合成 CSI 信号 | Python 脚本 |
| `sample_csi_data.json` | 1000 帧 CSI 数据 (10秒 @ 100Hz) | JSON |
| `sample_csi_meta.json` | 信号生成参数元数据 | JSON |
| `expected_features.sha256` | 预期特征哈希值 | 十六进制字符串 |
| `verify.py` | 验证脚本 - Trust Kill Switch | Python 脚本 |

### 2.2 SQLite 回退数据库

#### 2.2.1 设计目的

当 PostgreSQL 不可用时，系统自动降级到 SQLite，确保服务可用性：

| 文件 | 大小 | 用途 |
|------|------|------|
| `wifi_densepose_fallback.db` | ~188KB | 生产回退数据库 (已初始化) |
| `test_wifi_densepose.db` | 0 bytes | 测试用空数据库 |

#### 2.2.2 触发条件

```python
# src/config/settings.py:74
sqlite_fallback_path: str = Field(default="./data/wifi_densepose_fallback.db")

# src/database/connection.py:86-88
if postgresql_failed and self.settings.enable_database_failsafe:
    await self._initialize_sqlite_fallback()
```

---

## 3. 具体技术实现

### 3.1 参考信号生成 (generate_reference_signal.py)

#### 3.1.1 信号模型

合成 CSI 信号基于**5 路径室内多径信道模型**：

```
CSI[a,k,t] = Σ_p { A_p * exp(j*(2π*f_k*τ_p + φ_{p,a})) 
             * (1 + d_breathe * sin(2π*0.3*t + ψ_breathe_a)) 
             * (1 + d_walk * sin(2π*1.2*t + ψ_walk_a)) }
```

**参数说明**:
- `a`: 天线索引 (0-2, 共 3 天线)
- `k`: 子载波索引 (0-55, 共 56 子载波)
- `t`: 时间 (0-9.99s, 1000 帧 @ 100Hz)
- `p`: 路径索引 (0-4, 共 5 条路径)
- `A_p`: 路径幅度 [1.0, 0.6, 0.35, 0.18, 0.08]
- `τ_p`: 路径延迟 [0, 15, 42, 78, 120] ns
- `f_k`: 子载波频率 (5.21GHz ± 子载波间隔)
- `d_breathe`: 呼吸调制深度 0.02 (2%)
- `d_walk`: 行走调制深度 0.08 (8%)

#### 3.1.2 确定性保证

```python
# 使用固定种子初始化参数，但生成循环本身无随机性
rng = np.random.RandomState(42)
path_phase_offsets = rng.uniform(-np.pi, np.pi, size=(num_paths, num_antennas))
# ... 之后所有计算都是确定性的
```

### 3.2 验证流程 (verify.py)

#### 3.2.1 验证步骤

```
[0/4] SOURCE PROVENANCE     # 打印导入模块的实际路径
[1/4] LOADING REFERENCE     # 加载 sample_csi_data.json
[2/4] PROCESSING            # 通过 CSIProcessor 处理前 100 帧
[3/4] HASH COMPARISON       # 计算 SHA-256 并与预期值比较
[4/4] CODEBASE AUDIT        # 扫描生产代码中的 mock/random 模式
```

#### 3.2.2 特征提取流程

```python
# 每帧处理流程
for frame in frames[:100]:
    csi_data = frame_to_csi_data(frame, signal_meta)  # JSON -> CSIData
    preprocessed = processor.preprocess_csi_data(csi_data)  # 预处理
    features = processor.extract_features(preprocessed)     # 特征提取
    feature_bytes = features_to_bytes(features)             # 序列化
    hasher.update(feature_bytes)                            # 哈希更新
```

#### 3.2.3 特征序列化格式

```python
def features_to_bytes(features):
    """将 CSIFeatures 转换为确定性字节表示"""
    parts = []
    for array in [
        features.amplitude_mean,           # shape: (56,)
        features.amplitude_variance,       # shape: (56,)
        features.phase_difference,         # shape: (55,)
        features.correlation_matrix,       # shape: (3, 3)
        features.doppler_shift,            # shape: (64,)
        features.power_spectral_density,   # shape: (128,)
    ]:
        flat = np.asarray(array, dtype=np.float64).ravel()
        parts.append(struct.pack(f"<{len(flat)}d", *flat))  # 小端 float64
    return b"".join(parts)
```

#### 3.2.4 代码审计机制

```python
suspicious_patterns = [
    ("np.random.rand", "RANDOM_GENERATOR"),
    ("np.random.randn", "RANDOM_GENERATOR"),
    ("from unittest.mock import", "MOCK_IMPORT"),
    ("MagicMock", "MOCK_USAGE"),
    ("@patch(", "MOCK_USAGE"),
]
# 排除测试目录，只扫描 src/ 生产代码
```

### 3.3 CSI 处理器配置 (verify.py 中使用)

```python
PROCESSOR_CONFIG = {
    "sampling_rate": 100,           # Hz
    "window_size": 56,              # 样本数
    "overlap": 0.5,                 # 50% 重叠
    "noise_threshold": -60,         # dB
    "human_detection_threshold": 0.8,
    "smoothing_factor": 0.9,
    "max_history_size": 500,
    "enable_preprocessing": True,
    "enable_feature_extraction": True,
    "enable_human_detection": True,
}
```

### 3.4 SQLite 回退数据库结构

#### 3.4.1 表结构

| 表名 | 用途 | 记录数 (典型) |
|------|------|--------------|
| `devices` | WiFi 设备信息 | 1+ |
| `sessions` | 数据采集会话 | 1+ |
| `csi_data` | CSI 原始数据 | 可变 |
| `pose_detections` | 姿态检测结果 | 可变 |
| `system_metrics` | 系统指标 | 5+ |
| `audit_logs` | 审计日志 | 1+ |

#### 3.4.2 初始化数据

回退数据库已预置：
- 1 个演示设备 (MAC: 00:11:22:33:44:55)
- 1 个演示会话
- 5 个初始系统指标
- 1 条数据库迁移审计日志

---

## 4. 关键代码路径与文件引用

### 4.1 验证流程调用链

```
verify.py
├── 导入 src.hardware.csi_extractor.CSIData
├── 导入 src.core.csi_processor.CSIProcessor, CSIFeatures
├── 加载 sample_csi_data.json
├── 循环处理 100 帧
│   ├── frame_to_csi_data()           # JSON -> CSIData
│   ├── processor.preprocess_csi_data()  # src/core/csi_processor.py:118
│   │   ├── _remove_noise()           # 噪声过滤
│   │   ├── _apply_windowing()        # Hamming 窗
│   │   └── _normalize_amplitude()    # 幅度归一化
│   ├── processor.extract_features()     # src/core/csi_processor.py:148
│   │   ├── _extract_amplitude_features()
│   │   ├── _extract_phase_features()
│   │   ├── _extract_correlation_features()
│   │   └── _extract_doppler_features()  # 使用 scipy.fft
│   └── features_to_bytes()           # 序列化
├── 计算 SHA-256
└── 与 expected_features.sha256 比较
```

### 4.2 数据库回退调用链

```
src/database/connection.py:DatabaseManager
├── _initialize_postgresql()          # 尝试 PostgreSQL
│   └── 失败时检查 enable_database_failsafe
└── _initialize_sqlite_fallback()     # 回退到 SQLite
    └── 使用 sqlite_fallback_path = "./data/wifi_densepose_fallback.db"
```

### 4.3 关键文件引用汇总

| 本目录文件 | 被引用位置 | 引用目的 |
|-----------|-----------|---------|
| `proof/sample_csi_data.json` | `verify.py:412` | 验证输入数据 |
| `proof/expected_features.sha256` | `verify.py:413` | 哈希比较基准 |
| `wifi_densepose_fallback.db` | `settings.py:74` | SQLite 回退路径 |
| `test_wifi_densepose.db` | 测试配置 | 测试用空数据库 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 Python 依赖

```python
# verify.py, generate_reference_signal.py
import numpy as np        # 信号生成与处理
import scipy.signal       # Hamming 窗
import scipy.fft          # FFT 计算
import json               # 数据序列化
import hashlib            # SHA-256 计算
import struct             # 字节打包
```

#### 5.1.2 项目内部依赖

```python
# verify.py 导入的生产模块
from src.hardware.csi_extractor import CSIData      # v1/src/hardware/csi_extractor.py:31
from src.core.csi_processor import CSIProcessor     # v1/src/core/csi_processor.py:49
from src.core.csi_processor import CSIFeatures      # v1/src/core/csi_processor.py:25
```

### 5.2 配置依赖

| 配置项 | 默认值 | 配置位置 |
|--------|--------|---------|
| `sqlite_fallback_path` | `./data/wifi_densepose_fallback.db` | `settings.py:74` |
| `enable_database_failsafe` | `True` | `settings.py:72` |
| `data_storage_path` | `./data` | `settings.py:124` |

### 5.3 数据流图

```
┌─────────────────────────────────────────────────────────────────┐
│                         v1/data/                                │
│  ┌─────────────────┐  ┌──────────────────┐  ┌────────────────┐  │
│  │ proof/          │  │ *.db             │  │ 被引用配置      │  │
│  │ ├── verify.py   │  │ ├── fallback.db  │  │ └── settings.py│  │
│  │ ├── generate.py │  │ └── test.db      │  │                │  │
│  │ ├── *.json      │  │                  │  │                │  │
│  │ └── *.sha256    │  │                  │  │                │  │
│  └────────┬────────┘  └────────┬─────────┘  └───────┬────────┘  │
└───────────┼────────────────────┼────────────────────┼───────────┘
            │                    │                    │
            ▼                    ▼                    ▼
┌──────────────────┐   ┌──────────────────┐  ┌──────────────────┐
│  src/core/        │   │  src/database/   │  │  src/config/     │
│  csi_processor.py │   │  connection.py   │  │  settings.py     │
└──────────────────┘   └──────────────────┘  └──────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 验证系统风险

| 风险 | 严重性 | 说明 |
|------|--------|------|
| 哈希值过时 | 中 | 如果 CSIProcessor 实现改变，expected_features.sha256 需要更新 |
| NumPy 版本差异 | 低 | 不同 NumPy/SciPy 版本可能导致微小浮点差异 |
| 平台差异 | 低 | IEEE 754 标准应保证跨平台一致性，但存在理论风险 |

#### 6.1.2 数据库风险

| 风险 | 严重性 | 说明 |
|------|--------|------|
| SQLite 并发限制 | 中 | SQLite 不适合高并发写入，回退时性能受限 |
| 数据丢失 | 低 | 回退数据库与主 PostgreSQL 数据不同步 |
| 存储位置 | 低 | 默认路径 `./data/` 可能不适合容器化部署 |

### 6.2 边界条件

#### 6.2.1 验证脚本边界

```python
# verify.py 边界参数
VERIFICATION_FRAME_COUNT = 100  # 只处理前 100 帧 (1秒数据)
# 完整数据是 1000 帧 (10秒)，但验证只需要代表性子集

# Doppler 计算需要历史数据
doppler_window = 64  # 最多使用 64 帧历史数据
```

#### 6.2.2 数据库边界

```python
# SQLite 回退仅在 PostgreSQL 完全不可用时触发
# 健康检查状态：
# - healthy: PostgreSQL + Redis 正常
# - degraded: SQLite 回退或 Redis 不可用
# - unhealthy: 数据库完全不可用
```

### 6.3 改进建议

#### 6.3.1 短期改进 (高优先级)

1. **版本化哈希值**
   ```python
   # 建议：将 expected_features.sha256 改为版本化格式
   # expected_features_v1.sha256
   # expected_features_v2.sha256
   # 便于 CI/CD 管理不同版本的预期值
   ```

2. **验证脚本 CI 集成**
   ```yaml
   # 建议添加到 GitHub Actions
   - name: Verify CSI Pipeline
     run: cd v1/data/proof && python verify.py --verbose --audit
   ```

3. **SQLite 路径配置化**
   ```python
   # 当前：硬编码相对路径
   # 建议：支持环境变量覆盖
   sqlite_fallback_path: str = Field(
       default_factory=lambda: os.getenv(
           "WIFI_DENSEPOSE_SQLITE_PATH", 
           "./data/wifi_densepose_fallback.db"
       )
   )
   ```

#### 6.3.2 中期改进 (中优先级)

4. **参考信号扩展**
   - 添加更多场景：多人、不同活动模式、噪声环境
   - 添加真实捕获数据（脱敏后）作为对比

5. **验证指标增强**
   ```python
   # 当前：仅 SHA-256 哈希比较
   # 建议：添加统计指标比较
   - 特征分布相似度 (KL 散度)
   - 频谱相关性
   - Doppler 峰值位置
   ```

6. **数据库迁移工具**
   ```python
   # 当前：回退数据库是静态文件
   # 建议：添加从 PostgreSQL 到 SQLite 的数据同步工具
   # 用于灾难恢复时保留尽可能多的数据
   ```

#### 6.3.3 长期改进 (低优先级)

7. **分布式验证**
   - 支持在多个节点上并行验证
   - 用于大规模回归测试

8. **实时验证模式**
   ```python
   # 建议：添加实时监控模式
   # python verify.py --watch
   # 持续监控生产数据流，验证处理一致性
   ```

---

## 7. 附录

### 7.1 文件清单

```
v1/data/
├── proof/
│   ├── expected_features.sha256     # 64字符 SHA-256 哈希值
│   ├── generate_reference_signal.py # 324行，信号生成器
│   ├── sample_csi_data.json         # ~1.5MB，1000帧CSI数据
│   ├── sample_csi_meta.json         # 85行，信号元数据
│   └── verify.py                    # 533行，验证脚本
├── test_wifi_densepose.db           # 0字节，空测试数据库
└── wifi_densepose_fallback.db       # 188KB，预初始化SQLite数据库
```

### 7.2 验证命令参考

```bash
# 基本验证
cd v1/data/proof && python verify.py

# 详细输出（显示 Doppler 频谱）
python verify.py --verbose

# 代码审计（扫描 mock/random 模式）
python verify.py --audit

# 重新生成预期哈希（开发用途）
python verify.py --generate-hash

# 生成新的参考信号
python generate_reference_signal.py
```

### 7.3 预期输出示例

```
========================================================================
  WiFi-DensePose: Trust Kill Switch -- Pipeline Proof Replay
========================================================================

  "If the public demo is a one-command replay that produces a matching
   hash from a published real capture, 'it is mocked' becomes a
   measurable claim that fails."

  SOURCE PROVENANCE (verify these are production modules):
    CSIProcessor : /home/sansha/Github/RuView/v1/src/core/csi_processor.py
    CSIData      : /home/sansha/Github/RuView/v1/src/hardware/csi_extractor.py
    CSIFeatures  : /home/sansha/Github/RuView/v1/src/core/csi_processor.py
    numpy        : .../numpy/__init__.py
    numpy version: 1.24.3

[0/4] SOURCE PROVENANCE
...
[3/4] SHA-256 HASH COMPARISON
    Computed: 8c0680d7d285739ea9597715e84959d9c356c87ee3ad35b5f1e69a4ca41151c6
    Expected: 8c0680d7d285739ea9597715e84959d9c356c87ee3ad35b5f1e69a4ca41151c6
    Status:   MATCH

========================================================================
  VERDICT: PASS
========================================================================
```

---

*文档结束*
