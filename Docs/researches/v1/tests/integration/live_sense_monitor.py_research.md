# live_sense_monitor.py 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`v1/tests/integration/live_sense_monitor.py` 是一个**实时WiFi感知监控脚本**，属于WiFi-DensePose项目的集成测试/演示工具。它实现了ADR-013（Commodity Sensing Pipeline）架构的端到端演示。

### 1.2 核心职责
- **实时RSSI数据采集**：通过Windows WiFi接口收集信号强度数据
- **实时特征提取**：计算时域和频域特征（方差、运动能量、呼吸能量等）
- **实时运动分类**：基于规则分类人体存在状态（无人/静止/活动）
- **可视化输出**：终端实时显示检测结果和运动强度条

### 1.3 使用场景
| 场景 | 描述 |
|------|------|
| 开发调试 | 验证感知流水线各组件集成 |
| 现场演示 | 展示WiFi感知能力 |
| 阈值调优 | 调整分类器阈值以适应环境 |
| 基线采集 | 收集环境基线数据 |

---

## 2. 功能点目的

### 2.1 流水线架构
```
┌─────────────────────┐     ┌─────────────────────┐     ┌─────────────────────┐
│  WindowsWifiCollector│ --> │ RssiFeatureExtractor│ --> │ PresenceClassifier  │
│  (RSSI采集)          │     │ (特征提取)           │     │ (运动分类)          │
└─────────────────────┘     └─────────────────────┘     └─────────────────────┘
        2.0 Hz                       15s窗口                    实时输出
```

### 2.2 关键配置参数
| 参数 | 默认值 | 说明 |
|------|--------|------|
| `SAMPLE_RATE` | 2.0 Hz | 采样率，受限于netsh命令执行速度 |
| `WINDOW_SEC` | 15.0 s | 分析窗口长度 |
| `REPORT_INTERVAL` | 3.0 s | 结果输出间隔 |
| `presence_variance_threshold` | 0.3 | 存在检测方差阈值（针对netsh量化调整） |
| `motion_energy_threshold` | 0.05 | 运动检测能量阈值 |

### 2.3 输出指标
- **RSSI均值**：信号强度基准
- **方差(var)**：信号波动程度，用于存在检测
- **motion_e**：0.5-3.0 Hz频段能量，用于运动检测
- **breath_e**：0.1-0.5 Hz频段能量，用于呼吸检测
- **motion_level**：分类结果（absent/present_still/active）
- **confidence**：置信度百分比

---

## 3. 具体技术实现

### 3.1 主循环流程
```python
def main():
    # 1. 初始化组件
    collector = WindowsWifiCollector(interface="Wi-Fi", sample_rate_hz=SAMPLE_RATE)
    extractor = RssiFeatureExtractor(window_seconds=WINDOW_SEC)
    classifier = PresenceClassifier(...)
    
    # 2. 启动采集
    collector.start()
    
    # 3. 主循环
    while True:
        time.sleep(0.5)
        if now - last_report < REPORT_INTERVAL:
            continue
        
        # 获取样本 -> 提取特征 -> 分类
        samples = collector.get_samples()
        features = extractor.extract(samples)
        result = classifier.classify(features)
        
        # 可视化输出
        print(f"RSSI: {features.mean:6.1f} | var: {features.variance:6.3f} | ...")
```

### 3.2 可视化实现
```python
# 运动强度条（40字符宽度）
bar_len = min(40, max(0, int(features.variance * 20)))
bar = "#" * bar_len + "." * (40 - bar_len)

# 状态图标
level_icon = {
    "absent": "  ",
    "present_still": "🧍",
    "active": "🏃",
}.get(result.motion_level.value, "??")
```

### 3.3 关键数据结构

#### WifiSample（来自rssi_collector）
```python
@dataclass(frozen=True)
class WifiSample:
    timestamp: float          # UNIX时间戳
    rssi_dbm: float           # 信号强度(dBm)
    noise_dbm: float          # 噪声底(dBm)
    link_quality: float       # 链路质量(0-1)
    tx_bytes: int             # 发送字节数
    rx_bytes: int             # 接收字节数
    retry_count: int          # 重试次数
    interface: str            # 接口名称
```

#### RssiFeatures（来自feature_extractor）
```python
@dataclass
class RssiFeatures:
    # 时域特征
    mean: float = 0.0
    variance: float = 0.0
    std: float = 0.0
    skewness: float = 0.0
    kurtosis: float = 0.0
    range: float = 0.0
    iqr: float = 0.0
    
    # 频域特征
    dominant_freq_hz: float = 0.0
    breathing_band_power: float = 0.0   # 0.1-0.5 Hz
    motion_band_power: float = 0.0      # 0.5-3.0 Hz
    total_spectral_power: float = 0.0
    
    # 变点检测
    change_points: List[int] = field(default_factory=list)
    n_change_points: int = 0
```

#### SensingResult（来自classifier）
```python
@dataclass
class SensingResult:
    motion_level: MotionLevel     # ABSENT/PRESENT_STILL/ACTIVE
    confidence: float             # 0.0-1.0
    presence_detected: bool
    rssi_variance: float
    motion_band_energy: float
    breathing_band_energy: float
    n_change_points: int
```

### 3.4 分类规则
```python
# PresenceClassifier.classify() 核心逻辑
presence = variance >= self._var_thresh

if not presence:
    level = MotionLevel.ABSENT
elif motion_energy >= self._motion_thresh:
    level = MotionLevel.ACTIVE
else:
    level = MotionLevel.PRESENT_STILL
```

---

## 4. 关键代码路径与文件引用

### 4.1 依赖关系图
```
live_sense_monitor.py
├── v1/src/sensing/rssi_collector.py
│   ├── WindowsWifiCollector      # Windows RSSI采集器
│   ├── LinuxWifiCollector        # Linux RSSI采集器（备选）
│   ├── MacosWifiCollector        # macOS RSSI采集器（备选）
│   └── SimulatedCollector        # 模拟采集器（测试用）
├── v1/src/sensing/feature_extractor.py
│   ├── RssiFeatureExtractor      # 特征提取器
│   ├── RssiFeatures              # 特征数据类
│   └── cusum_detect()            # CUSUM变点检测
└── v1/src/sensing/classifier.py
    ├── PresenceClassifier        # 存在/运动分类器
    ├── SensingResult             # 结果数据类
    └── MotionLevel               # 运动级别枚举
```

### 4.2 关键文件路径
| 文件 | 路径 | 用途 |
|------|------|------|
| 主脚本 | `v1/tests/integration/live_sense_monitor.py` | 实时监控入口 |
| RSSI采集器 | `v1/src/sensing/rssi_collector.py` | 多平台WiFi数据采集 |
| 特征提取 | `v1/src/sensing/feature_extractor.py` | 时域/频域特征计算 |
| 分类器 | `v1/src/sensing/classifier.py` | 运动状态分类 |

### 4.3 运行命令
```bash
# 直接运行
python v1/tests/integration/live_sense_monitor.py

# 带模块路径
python -m v1.tests.integration.live_sense_monitor
```

---

## 5. 依赖与外部交互

### 5.1 系统依赖
| 依赖 | 用途 | 平台 |
|------|------|------|
| `netsh wlan show interfaces` | Windows WiFi状态查询 | Windows |
| `/proc/net/wireless` | Linux WiFi状态查询 | Linux |
| `iw dev <iface> station dump` | Linux详细站点信息 | Linux |
| Swift CoreWLAN | macOS WiFi采集 | macOS |

### 5.2 Python依赖
```python
# 核心依赖
numpy          # 数值计算
scipy          # FFT和统计计算

# 项目内部依赖
v1.src.sensing.rssi_collector      # RSSI采集
v1.src.sensing.feature_extractor   # 特征提取
v1.src.sensing.classifier          # 分类器
```

### 5.3 外部交互流程
```
┌─────────────────────────────────────────────────────────────┐
│                    live_sense_monitor                        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              WindowsWifiCollector (netsh)                   │
│  subprocess.run(["netsh", "wlan", "show", "interfaces"])    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              RssiFeatureExtractor (scipy)                   │
│  - scipy.fft.rfft()      # FFT变换                          │
│  - scipy.stats.skew()    # 偏度计算                         │
│  - CUSUM变点检测                                            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              PresenceClassifier (规则引擎)                   │
│  基于阈值的简单规则分类                                       │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知限制

#### 6.1.1 平台限制
| 限制 | 说明 | 影响 |
|------|------|------|
| Windows采样率 | netsh命令执行慢，最大约2Hz | 高频运动检测受限 |
| 量化误差 | netsh返回的RSSI为整数dBm | 小信号变化检测受限 |
| 单接口采集 | 仅使用一个WiFi接口 | 多径信息丢失 |

#### 6.1.2 算法限制
- **阈值敏感**：固定阈值对环境变化敏感
- **无自适应**：无法自动适应环境变化
- **单接收器**：无多接收器融合

### 6.2 边界条件
```python
# 最小样本数检查
if n < 4:
    print(f"Buffering... ({n} samples)")
    continue

# 阈值边界
presence_variance_threshold = 0.3  # 针对netsh量化调整（正常0.5）
motion_energy_threshold = 0.05     # 较低阈值提高灵敏度
```

### 6.3 改进建议

#### 短期改进
1. **自适应阈值**：根据环境基线动态调整阈值
   ```python
   # 建议实现
   baseline_variance = np.mean(historical_variances)
   adaptive_threshold = baseline_variance * 1.5
   ```

2. **多接口支持**：同时采集多个AP的信号
   ```python
   collectors = [
       WindowsWifiCollector(interface="Wi-Fi"),
       WindowsWifiCollector(interface="Wi-Fi 2"),
   ]
   ```

3. **数据持久化**：保存采集数据用于离线分析
   ```python
   import json
   with open(f"sensing_{timestamp}.jsonl", "a") as f:
       f.write(json.dumps({"features": features.__dict__, "result": result.__dict__}) + "\n")
   ```

#### 长期改进
1. **机器学习分类器**：替换规则分类器为训练好的模型
2. **多模态融合**：结合CSI相位信息
3. **分布式部署**：支持多节点协同感知
4. **实时可视化**：Web界面替代终端输出

### 6.4 测试建议
```python
# 建议添加的测试用例
def test_collector_extractor_integration():
    """测试采集器与提取器集成"""
    collector = SimulatedCollector(seed=42)
    extractor = RssiFeatureExtractor(window_seconds=5)
    
    collector.start()
    time.sleep(1)
    samples = collector.get_samples()
    features = extractor.extract(samples)
    
    assert features.n_samples > 0
    assert features.variance >= 0

def test_extractor_classifier_integration():
    """测试提取器与分类器集成"""
    extractor = RssiFeatureExtractor(window_seconds=5)
    classifier = PresenceClassifier()
    
    # 使用模拟数据
    mock_samples = generate_mock_samples_with_presence()
    features = extractor.extract(mock_samples)
    result = classifier.classify(features)
    
    assert result.motion_level in MotionLevel
    assert 0 <= result.confidence <= 1
```

### 6.5 监控指标建议
| 指标 | 计算方式 | 告警阈值 |
|------|----------|----------|
| 样本丢失率 | (期望样本-实际样本)/期望样本 | >10% |
| 处理延迟 | 分类耗时 | >500ms |
| 分类置信度 | 平均confidence | <0.6 |
| 信号质量 | RSSI均值 | <-80dBm |
