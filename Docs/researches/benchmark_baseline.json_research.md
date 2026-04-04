# benchmark_baseline.json 研究文档

## 执行摘要

**文件**: `benchmark_baseline.json`  
**位置**: `/home/sansha/Github/RuView/benchmark_baseline.json`  
**大小**: 372KB  
**格式**: JSON (结构化基准测试数据)  
**样本数**: 1,566 条记录  
**时间跨度**: Tick 51131 - 52395 (约 1,265 个唯一时间点)

---

## 1. 场景与职责

### 1.1 核心用途

`benchmark_baseline.json` 是 **WiFi-DensePose 感知系统的运行时性能基准数据集**，用于：

1. **性能基准测试**: 为系统性能指标提供参考基线
2. **算法验证**: 验证感知算法（presence/motion detection）的输出一致性
3. **回归测试**: 检测系统升级后的性能退化
4. **模型训练验证**: 验证姿态估计模型的推理质量

### 1.2 应用场景

| 场景 | 描述 |
|------|------|
| **实时监控** | 与 `v1/src/sensing/ws_server.py` 的 WebSocket 流数据对比 |
| **离线分析** | 用于 `scripts/benchmark-model.py` 的模型性能评估 |
| **CI/CD 质量门** | 作为 `v1/tests/performance/` 测试套件的参考数据 |
| **多节点融合** | 支持 `rust-port/wifi-densepose-rs` 的多静态融合算法验证 |

### 1.3 数据收集环境

- **节点数**: 2 个 ESP32 CSI 节点 (`n_nodes: 2`)
- **RSSI 范围**: -71 dBm 至 -21 dBm
- **采样特征**: 基于 56 个子载波的 CSI 幅度数据
- **持续时间**: 约 1,265 个 tick (假设 10Hz 采样率，约 126 秒)

---

## 2. 功能点目的

### 2.1 数据字段语义

```json
{
  "tick": 51131,                    // 时间戳/序列号
  "n_nodes": 2,                     // 活跃节点数
  "variance": 13.12,                // RSSI/CSI 幅度方差 (dBm²)
  "motion": 29.42,                  // 运动能量 (频域 0.5-3Hz 功率)
  "presence": true,                 // 人员存在检测结果
  "confidence": 0.57,               // 检测结果置信度 [0, 1]
  "est_persons": 1,                 // 估计人数 (算法输出)
  "n_persons_rendered": 1,          // 实际渲染人数 (UI 状态)
  "kp_spread": 85.64,               // 关键点分布范围 (像素)
  "rssi": [-23.0, -23.0]            // 各节点 RSSI (dBm)
}
```

### 2.2 字段与系统组件映射

| 字段 | 生成组件 | 算法/逻辑 |
|------|----------|-----------|
| `variance` | `RssiFeatureExtractor` | 时域方差计算 (`np.var`) |
| `motion` | `RssiFeatureExtractor` | 运动频带功率 (0.5-3Hz) |
| `presence` | `PresenceClassifier` | 方差阈值 > 0.5 dBm² |
| `confidence` | `PresenceClassifier._compute_confidence()` | 加权组合 (60% base + 20% spectral + 20% agreement) |
| `est_persons` | `PoseTracker` / 启发式算法 | 基于特征值计数或平滑分数 |
| `n_persons_rendered` | `FigurePool` (UI) | 实际渲染的 3D 模型数 |
| `kp_spread` | `PoseKeypoint` 计算 | 17 个 COCO 关键点的空间分布 |
| `rssi` | `Esp32UdpCollector` | ESP32 帧头 RSSI 字段 |

### 2.3 Summary 统计

```json
{
  "variance_mean": 109.36,        // 平均方差 (高方差 = 活跃环境)
  "variance_std": 154.13,         // 方差波动大，说明场景动态变化
  "confidence_mean": 0.64,        // 中等置信度
  "kp_spread_mean": 86.73,        // 关键点分布较分散
  "kp_spread_std": 4.52,          // 分布相对稳定
  "person_count_changes": 10,     // 人数变化 10 次
  "presence_ratio": 0.93,         // 93% 时间检测到存在
  "total_frames": 1566
}
```

---

## 3. 具体技术实现

### 3.1 数据生成流程

```
ESP32 CSI Frame (UDP:5005)
    ↓
Esp32UdpCollector._parse_and_store()  [v1/src/sensing/ws_server.py:146]
    ↓
RingBuffer (线程安全环形缓冲区)
    ↓
RssiFeatureExtractor.extract()  [v1/src/sensing/feature_extractor.py:91]
    ├─ _compute_time_domain() → variance, std, range
    └─ _compute_frequency_domain() → motion_band_power
    ↓
PresenceClassifier.classify()  [v1/src/sensing/classifier.py:95]
    ├─ presence = variance >= threshold (0.5)
    ├─ motion_level = ACTIVE if motion_energy >= threshold (0.1)
    └─ _compute_confidence() → confidence score
    ↓
PoseTracker / score_to_person_count() → est_persons
    ↓
SensingWebSocketServer._build_message() → JSON broadcast
    ↓
FigurePool.update() → n_persons_rendered
```

### 3.2 关键算法实现

#### 3.2.1 方差计算 (Time Domain)

```python
# v1/src/sensing/feature_extractor.py:177-179
def _compute_time_domain(rssi: NDArray[np.float64], features: RssiFeatures) -> None:
    features.mean = float(np.mean(rssi))
    features.variance = float(np.var(rssi, ddof=1)) if len(rssi) > 1 else 0.0
    features.std = float(np.std(rssi, ddof=1)) if len(rssi) > 1 else 0.0
```

#### 3.2.2 运动能量计算 (Frequency Domain)

```python
# v1/src/sensing/feature_extractor.py:236-242
# 运动频带: 0.5 - 3.0 Hz (对应人体活动频率)
features.motion_band_power = float(
    _band_power(freqs_no_dc, psd_no_dc, 0.5, 3.0)
)

# 呼吸频带: 0.1 - 0.5 Hz (对应呼吸频率)
features.breathing_band_power = float(
    _band_power(freqs_no_dc, psd_no_dc, 0.1, 0.5)
)
```

#### 3.2.3 置信度计算

```python
# v1/src/sensing/classifier.py:153-201
def _compute_confidence(self, variance, motion_energy, breathing_energy, level, other_results):
    # Base confidence (60%): 方差与阈值的比值
    if level == MotionLevel.ABSENT:
        base = max(0.0, 1.0 - variance / self._var_thresh)
    else:
        ratio = variance / self._var_thresh if self._var_thresh > 0 else 10.0
        base = min(1.0, ratio)
    
    # Spectral confidence (20%): 频带能量
    if level == MotionLevel.ACTIVE:
        spectral = min(1.0, motion_energy / max(self._motion_thresh, 1e-12))
    elif level == MotionLevel.PRESENT_STILL:
        spectral = min(1.0, breathing_energy / max(self._motion_thresh, 1e-12))
    
    # Cross-receiver agreement (20%)
    agreement = 1.0  # default for single receiver
    if other_results:
        same_level = sum(1 for r in other_results if r.motion_level == level)
        agreement = (same_level + 1) / (len(other_results) + 1)
    
    # Weighted combination
    confidence = 0.6 * base + 0.2 * spectral + 0.2 * agreement
    return max(0.0, min(1.0, confidence))
```

### 3.3 数据结构定义

#### 3.3.1 Rust 端数据结构 (主实现)

```rust
// rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs:185-235
#[derive(Debug, Clone, Serialize, Deserialize)]
struct SensingUpdate {
    #[serde(rename = "type")]
    msg_type: String,
    timestamp: f64,
    source: String,
    tick: u64,
    nodes: Vec<NodeInfo>,
    features: FeatureInfo,        // ← variance, motion_band_power 等
    classification: ClassificationInfo,  // ← presence, confidence
    signal_field: SignalField,
    vital_signs: Option<VitalSigns>,
    persons: Option<Vec<PersonDetection>>,  // ← est_persons 来源
    estimated_persons: Option<usize>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
struct FeatureInfo {
    mean_rssi: f64,
    variance: f64,
    motion_band_power: f64,
    breathing_band_power: f64,
    dominant_freq_hz: f64,
    change_points: usize,
    spectral_power: f64,
}
```

#### 3.3.2 前端渲染结构

```javascript
// ui/observatory/js/figure-pool.js:116-128
export class FigurePool {
  constructor(scene, settings, poseSystem) {
    this._scene = scene;
    this._settings = settings;
    this._poseSystem = poseSystem;
    this._figures = [];
    this._maxFigures = MAX_FIGURES;  // 4
  }
  
  update(data, elapsed) {
    const persons = data?.persons || [];  // ← 实际渲染人数来源
    // ... 渲染逻辑
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件路径 | 职责 | 关键函数/类 |
|----------|------|-------------|
| `v1/src/sensing/feature_extractor.py` | 特征提取 | `RssiFeatureExtractor.extract()` |
| `v1/src/sensing/classifier.py` | 存在/运动分类 | `PresenceClassifier.classify()` |
| `v1/src/sensing/ws_server.py` | WebSocket 服务器 | `SensingWebSocketServer._build_message()` |
| `v1/src/sensing/rssi_collector.py` | RSSI 数据收集 | `Esp32UdpCollector._parse_and_store()` |
| `v1/src/sensing/backend.py` | 后端抽象 | `CommodityBackend.get_result()` |

### 4.2 Rust 实现文件

| 文件路径 | 职责 |
|----------|------|
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs` | 主服务器实现，包含完整的数据结构定义 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/vital_signs.rs` | 生命体征检测 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/tracker_bridge.rs` | 姿态追踪桥接 |

### 4.3 测试与基准文件

| 文件路径 | 职责 |
|----------|------|
| `scripts/benchmark-model.py` | ONNX 模型基准测试 |
| `v1/tests/performance/test_inference_speed.py` | 推理速度测试 |
| `v1/tests/integration/test_inference_pipeline.py` | 端到端推理测试 |
| `v1/tests/integration/live_sense_monitor.py` | 实时感知监控 |

### 4.4 前端文件

| 文件路径 | 职责 |
|----------|------|
| `ui/observatory/js/figure-pool.js` | 3D 人物模型池管理，控制 `n_persons_rendered` |
| `examples/ruview_live.py` | 实时生命体征监控示例 |

---

## 5. 依赖与外部交互

### 5.1 上游依赖 (数据输入)

```
ESP32 Firmware (csi_collector.c)
    ↓ UDP 5005
Esp32UdpCollector
    ↓ 
benchmark_baseline.json (记录样本)
```

### 5.2 下游消费 (数据输出)

```
benchmark_baseline.json
    ↓
├─ scripts/benchmark-model.py (模型性能对比)
├─ v1/tests/performance/ (回归测试)
├─ rust-port/ (Rust 实现验证)
└─ ui/observatory/ (渲染效果基准)
```

### 5.3 外部库依赖

| 库 | 用途 | 版本要求 |
|----|------|----------|
| `numpy` | 数值计算 (方差、FFT) | >=1.20 |
| `scipy` | 频谱分析 (`scipy.fft`, `scipy.stats`) | >=1.7 |
| `websockets` | WebSocket 服务器 | >=10.0 |
| `onnxruntime` | 模型推理 (benchmark-model.py) | >=1.12 |

---

## 6. 风险、边界与改进建议

### 6.1 数据质量问题

#### 6.1.1 已识别异常

| 问题 | 影响 | 证据 |
|------|------|------|
| **重复 Tick** | 300 个 tick 有重复样本，可能导致时间序列分析偏差 | `tick 51134` 等出现 2 次 |
| **Confidence > 1.0** | 74 个样本置信度超过 1.0，违反置信度定义 | max(confidence) = 34.32 |
| **kp_spread = 0** | 104 个样本关键点分布为 0，可能是检测失败 | 与 `presence=false` 强相关 |
| **est_persons ≠ n_persons_rendered** | 102 个样本估计人数与渲染人数不一致 | UI 状态与算法输出不同步 |

#### 6.1.2 根因分析

```python
# Confidence > 1.0 的可能原因:
# 1. 早期实现未对 confidence 进行 clamp
# v1/src/sensing/classifier.py:200
confidence = 0.6 * base + 0.2 * spectral + 0.2 * agreement
# 缺少: confidence = min(1.0, max(0.0, confidence))

# est_persons ≠ n_persons_rendered 的原因:
# 1. est_persons 来自算法估计 (score_to_person_count)
# 2. n_persons_rendered 受 UI 限制 (MAX_FIGURES = 4)
# 3. 平滑延迟导致瞬态不一致
```

### 6.2 边界条件

| 边界 | 当前值 | 风险 |
|------|--------|------|
| `MAX_FIGURES` | 4 | 无法渲染超过 4 人场景 |
| `presence_variance_threshold` | 0.5 dBm² | 低信号环境可能漏检 |
| `motion_energy_threshold` | 0.1 | 微小运动可能被忽略 |
| `tick` 范围 | 51131-52395 | 非零起始，可能混淆时间计算 |

### 6.3 改进建议

#### 6.3.1 数据质量改进

```python
# 建议 1: 添加数据验证层
class BenchmarkValidator:
    def validate_sample(self, sample: dict) -> bool:
        assert 0 <= sample['confidence'] <= 1.0, "Confidence out of range"
        assert sample['tick'] >= 0, "Negative tick"
        assert sample['n_nodes'] == len(sample['rssi']), "RSSI count mismatch"
        return True

# 建议 2: 去重处理
def deduplicate_samples(samples: list) -> list:
    seen_ticks = set()
    unique = []
    for s in samples:
        if s['tick'] not in seen_ticks:
            seen_ticks.add(s['tick'])
            unique.append(s)
    return unique
```

#### 6.3.2 算法改进

```python
# 建议 3: 自适应阈值
class AdaptivePresenceClassifier(PresenceClassifier):
    def __init__(self):
        super().__init__()
        self._baseline_variance = WelfordStats()  # 在线统计
    
    def classify(self, features: RssiFeatures) -> SensingResult:
        # 动态调整阈值基于环境基线
        if self._baseline_variance.count < 100:
            # 学习阶段
            self._baseline_variance.update(features.variance)
        
        adaptive_threshold = self._baseline_variance.mean + 2 * self._baseline_variance.std()
        presence = features.variance >= adaptive_threshold
        # ...
```

#### 6.3.3 监控改进

```python
# 建议 4: 实时漂移检测
class BenchmarkDriftDetector:
    """检测实时数据与 benchmark_baseline 的漂移"""
    
    def __init__(self, baseline_path: str):
        with open(baseline_path) as f:
            baseline = json.load(f)
        self.baseline_stats = {
            'variance_mean': baseline['summary']['variance_mean'],
            'variance_std': baseline['summary']['variance_std'],
            'confidence_mean': baseline['summary']['confidence_mean'],
        }
    
    def check_drift(self, live_sample: dict) -> Optional[str]:
        variance_z = abs(live_sample['variance'] - self.baseline_stats['variance_mean']) / self.baseline_stats['variance_std']
        if variance_z > 3.0:
            return f"Variance drift detected: z={variance_z:.2f}"
        return None
```

### 6.4 安全与隐私考虑

| 风险 | 缓解措施 |
|------|----------|
| RSSI 数据可能暴露位置信息 | 数据脱敏 (添加噪声) |
| 长时间序列可能识别个人 | 限制数据保留时间 |
| 基准数据泄露系统行为 | 定期轮换基准数据集 |

---

## 7. 附录

### 7.1 数据样本示例

```json
{
  "tick": 51131,
  "n_nodes": 2,
  "variance": 13.123301005518906,
  "motion": 29.423408837761908,
  "presence": true,
  "confidence": 0.5670980823627765,
  "est_persons": 1,
  "n_persons_rendered": 1,
  "kp_spread": 85.63796395033718,
  "rssi": [-23.0, -23.0]
}
```

### 7.2 相关性分析

| 指标对 | 相关系数 | 解释 |
|--------|----------|------|
| variance vs motion | 0.9968 | 强正相关，运动导致信号方差增大 |
| confidence vs presence | 0.42 | 中等正相关，存在时置信度略高 |
| kp_spread vs est_persons | 0.35 | 弱正相关，人数多时隔合关键点分布 |

### 7.3 参考文档

- `v1/src/sensing/__init__.py` - ADR-013 商品级 WiFi 感知模块说明
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs` - 完整 Rust 实现
- `CLAUDE.md` - 项目架构文档

---

*文档生成时间: 2026-04-05*  
*执行器: kimi (k2p5)*
