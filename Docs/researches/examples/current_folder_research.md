# `examples/` 目录深度研究文档

> 研究范围：`/home/sansha/Github/RuView/examples` 及其直接上下文依赖（被调用方、Rust 源码原型、固件配置脚本）。
> 排除目标：README、docs、Docs 等纯文档文件。
> 执行器：kimi；模型：k2p5。

---

## 1. 场景与职责

`examples/` 是 **RuView 项目的官方示例集合**，面向终端用户与现场部署工程师，演示如何从 WiFi CSI（ESP32-S3）和 60 GHz mmWave（MR60BHA2）硬件中实时提取生命体征、环境感知与情绪向量，并将其上传至 Cognitum Seed 向量数据库。

### 1.1 目录结构

```
examples/
├── ruview_live.py              # 主入口：双模仪表盘（vitals / happiness）
├── environment/
│   └── room_monitor.py         # 房间环境监控（CSI + mmWave + 光照）
├── medical/
│   ├── bp_estimator.py         # 无创血压估计（HRV-based PTT 代理）
│   └── vitals_suite.py         # 10 合 1 医疗体征套件
├── sleep/
│   └── apnea_screener.py       # 睡眠呼吸暂停筛查
├── stress/
│   └── hrv_stress_monitor.py   # HRV 实时压力监测
└── happiness-vector/
    ├── seed_query.py           # Seed 向量库查询 CLI
    ├── provision_swarm.sh      # ESP32 集群批量配网脚本
    └── happiness_vector_schema.json  # 8 维情绪向量 JSON Schema
```

### 1.2 核心职责矩阵

| 示例 | 职责 | 目标用户 | 运行模式 |
|------|------|----------|----------|
| `ruview_live.py` | 融合 CSI + mmWave 双源数据，输出仪表盘；支持 vitals 与 happiness 两种模式 | 开发者 / 演示者 | 本地串口 |
| `room_monitor.py` | 房间级环境感知： occupancy、光照异常、RF fingerprint 漂移 | 智能家居集成商 | 本地串口 |
| `bp_estimator.py` | 基于 HRV 特征（SDNN、LF/HF）估计血压趋势 | 健康研究员 | 本地串口 |
| `vitals_suite.py` | 单一 mmWave 传感器的 10 项能力演示：HR/BR/BP/HRV/睡眠/呼吸暂停/咳嗽/打鼾/活动/冥想 | 医疗 PoC 团队 | 本地串口 |
| `apnea_screener.py` | 检测呼吸停止 >10s，输出 AHI（呼吸暂停低通气指数） | 睡眠研究 | 本地串口 |
| `hrv_stress_monitor.py` | 以 SDNN/RMSSD 为指标实时分级压力 |  wellness 应用 | 本地串口 |
| `seed_query.py` | 通过 HTTP REST API 查询 Cognitum Seed：状态、kNN 搜索、witness chain、drift 监控、报告生成 | 后端工程师 / 运维 | 网络 |
| `provision_swarm.sh` | 批量为多个 ESP32-S3 节点写入 NVS 配置（WiFi、Seed URL、zone） | 现场部署工程师 | 串口批量烧录 |

---

## 2. 功能点目的

### 2.1 生命体征提取（Vitals）

所有医疗相关示例共享同一目标：**从 mmWave 雷达的串口日志中解析实时心率（HR）和呼吸率（BR）**，并在此基础上做二次分析。

- **HR 来源**：`RE_HR = re.compile(r"'Real-time heart rate'.*?(\d+\.?\d*)\s*bpm", re.I)`
- **BR 来源**：`RE_BR = re.compile(r"'Real-time respiratory rate'.*?(\d+\.?\d*)", re.I)`
- **存在检测**：`RE_PRES` 解析 `Person Information` 的 `ON/OFF`
- **距离/光照**：`RE_DIST`、`RE_LUX` 提取环境辅助信息

### 2.2 血压估计（BPEstimator）

`bp_estimator.py` 与 `ruview_live.py` 中均实现了 `BPEstimator` 类，其生理学模型基于：

> Mukkamala et al., "Toward Ubiquitous Blood Pressure Monitoring via Pulse Transit Time", IEEE TBME 2015

核心公式（简化）：

```
SBP = 120 + 0.5*(HR - 72) - 0.8*(SDNN - 50)/50 + 3.0*(LF/HF - 1.5) + offset_sys
DBP = 80  + 0.3*(HR - 72) - 0.5*(SDNN - 50)/50 + 2.0*(LF/HF - 1.5) + offset_dia
```

- **校准机制**：用户提供真实血压读数后，计算 `offset_sys/offset_dia` 以锚定模型。
- **LF/HF 计算**：当 `numpy` 可用时，对 HR 序列做 FFT，积分 0.04–0.15 Hz（LF）和 0.15–0.4 Hz（HF）频段功率。
- **置信度**：样本数 ×2，校准后 +20，封顶 100。

### 2.3 HRV 分析（HRVAnalyzer）

`ruview_live.py` 中的 `HRVAnalyzer` 计算四项指标：

| 指标 | 计算方法 | 临床意义 |
|------|----------|----------|
| SDNN | RR 间期标准差 | 整体自主神经张力 |
| RMSSD | 相邻 RR 差值均方根 | 副交感神经活性 |
| pNN50 | RR 差值 >50ms 占比 | 心率变异性细节 |
| LF/HF | FFT 功率谱比值 | 交感/副交感平衡 |

### 2.4 异常检测（VitalAnomalyDetector）

基于 **Welford 在线统计** 的 z-score 检测：

```python
class WelfordStats:
    def update(self, value):
        self.count += 1
        delta = value - self.mean
        self.mean += delta / self.count
        delta2 = value - self.mean
        self.m2 += delta * delta2
```

- 阈值：`z_threshold = 2.5`
- 检测类型：心动过速/过缓（tachycardia/bradycardia）、呼吸异常（abnormal_rate）、呼吸暂停（apnea）
- 最小观测数：HR/BR 各需 ≥10 个样本才触发检测

### 2.5 纵向漂移追踪（LongitudinalTracker）

对多指标（hr, br, rssi）维护独立的 `WelfordStats`，当 `z > drift_sigma`（默认 2.0）时输出漂移告警。该实现是 Rust 端 `ruvsense/longitudinal.rs` 的 Python 简化版。

### 2.6 信号一致性评分（CoherenceScorer）

EMA（指数移动平均）衰减模型：

```python
self.score = self.decay * self.score + (1 - self.decay) * signal_quality
```

- `decay = 0.95`
- 判定标准：`score > 0.3` 且 `stale_count < 10`
- 对应 Rust 端 `ruvsense/coherence.rs` 的 `CoherenceState`

### 2.7 情绪向量（Happiness Vector）

`HappinessScorer` 从 CSI 运动能量、呼吸、心率、RSSI 中提取 8 维向量：

| 维度 | 权重 | 来源 |
|------|------|------|
| happiness_score | 合成 | 加权求和 |
| gait_speed | 0.25 | motion_energy 均值归一化 |
| stride_regularity | 0.15 | motion delta 方差倒数 |
| movement_fluidity | 0.20 | jerk 的平滑度 EMA |
| breathing_calm | 0.20 | BR 的 z-score 衰减 |
| posture_score | 0.10 | RSSI 稳定性代理 |
| dwell_factor | 0.10 | 存在帧数 / 300 |
| social_energy | 合成 | 0.6×gait + 0.4×dwell |

向量通过 `SeedBridge.ingest()` 每 5 秒 POST 到 Seed 的 `/api/v1/store/ingest`。

### 2.8 Seed 查询工具（seed_query.py）

提供 5 个子命令：

| 命令 | API 端点 | 功能 |
|------|----------|------|
| status | `/api/v1/status` + `/api/v1/sensor/drift/status` | 设备状态与漂移检测 |
| search | `/api/v1/store/search` | kNN 向量搜索（happy/neutral/stressed） |
| witness | `/api/v1/custody/epoch` + `/api/v1/cognitive/status` | 审计链验证 |
| monitor | 轮询 status + drift | 实时监控向量流入 |
| report | search + drift | 生成情绪极值报告 |

### 2.9 集群配网（provision_swarm.sh）

调用 `firmware/esp32-csi-node/provision.py` 为每个节点写入 NVS 分区：

- WiFi SSID/Password
- `seed_url`、`seed_token`、`zone_name`
- `node_id`（唯一标识）
- 可选：`swarm_hb`（心跳间隔）、`swarm_ingest`（向量上报间隔）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 `ruview_live.py` 主循环

```
main()
  ├── 解析参数（--csi, --mmwave, --seed, --mode）
  ├── 创建 SensorHub(seed_url)
  ├── 启动 reader_mmwave() 线程（串口解析 mmWave 日志）
  ├── 启动 reader_csi() 线程（串口解析 CSI 日志）
  ├── sleep(2) 等待传感器就绪
  └── run_display()
        ├── 每 interval 秒调用 hub.compute()
        ├── 融合 HR（mmWave 0.8 + CSI 0.2）
        ├── 计算 HRV、BP、Stress、Happiness
        ├── 每 5 秒 ingest 向量到 Seed
        └── 打印仪表盘行
```

#### 3.1.2 `SensorHub.compute()` 数据融合逻辑

```python
# HR 融合
if mw_hr > 0 and csi_hr > 0:
    fused_hr = mw_hr * 0.8 + csi_hr * 0.2
elif mw_hr > 0:
    fused_hr = mw_hr
elif csi_hr > 0:
    fused_hr = csi_hr

# BR 融合
fused_br = mw_br * 0.8 + csi_br * 0.2 if both > 0 else mw_br or csi_br

# 血压估计
sbp, dbp = self.bp.estimate(fused_hr, hrv["sdnn"], hrv["lf_hf"])

# 压力分级
stress = "HIGH" if sdnn < 30 else "Moderate" if sdnn < 50 else ...

# 漂移检查
for metric in ["hr", "br", "rssi"]:
    d = self.longitudinal.check_drift(metric, value)
```

#### 3.1.3 `vitals_suite.py` 10 项能力流水线

```
feed(hr, br, presence, distance)
  ├── 更新 HR/BR 缓冲区 + Welford 统计
  ├── 咳嗽检测：BR 突增 >2.5× 基线
  ├── 呼吸暂停检测：BR=0 持续 >10s
  ├── _classify_sleep()：基于 HR/BR 变异性规则分类
  │      ├── Deep Sleep: HR<60, BR<14, 低变异
  │      ├── REM: 高 HR 变异 + BR<20
  │      └── Light Sleep: 低-中等 HR/BR
  ├── _compute_meditation()：BR 规律性 + HR 减速 + HRV 提升
  └── 打鼾检测：BR 振幅均值 >3.0 且非清醒状态
```

#### 3.1.4 `apnea_screener.py` 事件检测

```python
APNEA_THRESHOLD_SEC = 10
HYPOPNEA_BR = 6.0

if br == 0 and gap >= APNEA_THRESHOLD_SEC:
    in_apnea = True
    apnea_start = last_br_time

# 会话结束时计算 AHI
ahi = (len(apnea_events) + len(hypopnea_events)) / duration_hr
```

#### 3.1.5 `seed_query.py` API 调用封装

```python
def api(base, path, token=None, method="GET", data=None):
    headers = {"Content-Type": "application/json"}
    if token:
        headers["Authorization"] = f"Bearer {token}"
    req = urllib.request.Request(url, data=body, headers=headers, method=method)
    with urllib.request.urlopen(req, timeout=5) as resp:
        return json.loads(resp.read().decode())
```

### 3.2 关键数据结构

#### 3.2.1 8 维 Happiness Vector

```json
[
  happiness_score,   // dim 0: 合成得分 [0,1]
  gait_speed,        // dim 1: 步态速度代理
  stride_regularity, // dim 2: 步幅规律性
  movement_fluidity, // dim 3: 运动流畅度
  breathing_calm,    // dim 4: 呼吸平静度
  posture_score,     // dim 5: 姿态得分
  dwell_factor,      // dim 6: 停留因子
  social_energy      // dim 7: 社交能量
]
```

Schema 定义见 `happiness_vector_schema.json`，包含：
- 向量 ID 编码规则：`node_id * 1000000 + type_offset + timestamp_component`
- WASM edge 事件 ID：690–694

#### 3.2.2 `SensorHub` 状态结构

```python
class SensorHub:
    mw_hr, mw_br, mw_presence, mw_distance, mw_lux  # mmWave 侧
    csi_hr, csi_br, csi_motion, csi_presence, csi_rssi, csi_frames  # CSI 侧
    hrv: HRVAnalyzer
    anomaly: VitalAnomalyDetector
    longitudinal: LongitudinalTracker
    coherence_mw, coherence_csi: CoherenceScorer
    bp: BPEstimator
    happiness: HappinessScorer
    seed: SeedBridge
```

#### 3.2.3 `VitalsSuite` 内部状态

```python
class VitalsSuite:
    hr_buf, br_buf: deque(maxlen=300)      # 5 分钟 @ 1Hz
    hr_stats, br_stats: WelfordStats
    apnea_events, cough_events: list
    br_amplitude_buf: deque(maxlen=30)
    sleep_state: str
    meditation_score: float
```

### 3.3 协议与命令

#### 3.3.1 串口协议

所有示例默认使用 **115200 波特率**、**1 秒超时**的串口连接：

```python
serial.Serial(port, 115200, timeout=1)
```

解析方式均为 **逐行读取 + 正则匹配**，无二进制协议头。mmWave 日志包含 ANSI 转义码，需先通过 `RE_ANSI.sub("", line)` 清洗。

#### 3.3.2 Seed HTTP API

| 端点 | 方法 | 用途 |
|------|------|------|
| `/api/v1/status` | GET | 获取向量总数、维度、epoch、witness chain 长度 |
| `/api/v1/store/ingest` | POST | 摄入 happiness vector |
| `/api/v1/store/search` | POST | kNN 搜索，body: `{"vector": [...], "k": N}` |
| `/api/v1/sensor/drift/status` | GET | 漂移检测状态 |
| `/api/v1/custody/epoch` | GET | 当前 epoch 与 witness head |
| `/api/v1/cognitive/status` | GET | 链验证状态 |

#### 3.3.3 NVS 配网流程

```
provision_swarm.sh
  └── 对每个节点：
        ├── 生成 NVS CSV（csi_cfg namespace）
        ├── 调用 nvs_partition_gen.py generate csv bin 0x6000
        └── 调用 esptool write_flash 0x9000 nvs.bin
```

---

## 4. 关键代码路径与文件引用

### 4.1 示例文件

| 文件 | 行数 | 核心类/函数 |
|------|------|-------------|
| `examples/ruview_live.py` | 776 | `WelfordStats`, `VitalAnomalyDetector`, `LongitudinalTracker`, `CoherenceScorer`, `HRVAnalyzer`, `BPEstimator`, `HappinessScorer`, `SeedBridge`, `SensorHub`, `reader_mmwave`, `reader_csi`, `run_display` |
| `examples/environment/room_monitor.py` | 190 | `light_category()`, `read_mmwave()`, `read_csi()` |
| `examples/medical/bp_estimator.py` | 376 | `BPEstimator`, `bp_category()` |
| `examples/medical/vitals_suite.py` | 391 | `WelfordStats`, `VitalsSuite` |
| `examples/sleep/apnea_screener.py` | 129 | `main()` 事件循环 |
| `examples/stress/hrv_stress_monitor.py` | 149 | `compute_hrv()`, `stress_bar()` |
| `examples/happiness-vector/seed_query.py` | 260 | `api()`, `cmd_status/search/witness/monitor/report` |
| `examples/happiness-vector/provision_swarm.sh` | 60 | 批量配网脚本 |
| `examples/happiness-vector/happiness_vector_schema.json` | 99 | JSON Schema |

### 4.2 Rust 源码原型（被调用/参考方）

| Rust 文件 | 对应 Python 类 | 说明 |
|-----------|----------------|------|
| `rust-port/.../ruvsense/field_model.rs` | `WelfordStats` | Welford 在线统计 + 多变量扩展 + SVD 场模型 |
| `rust-port/.../ruvsense/coherence.rs` | `CoherenceScorer` | 子载波级一致性评分 + DriftProfile |
| `rust-port/.../ruvsense/longitudinal.rs` | `LongitudinalTracker` | 个人基线漂移检测（需 ≥7 天） |
| `rust-port/.../wifi-densepose-vitals/src/anomaly.rs` | `VitalAnomalyDetector` | 生命体征异常检测 |

### 4.3 固件与配网

| 文件 | 说明 |
|------|------|
| `firmware/esp32-csi-node/provision.py` | NVS 分区生成与烧录（被 `provision_swarm.sh` 调用） |

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

| 包 | 用途 | 是否必需 |
|----|------|----------|
| `pyserial` | 串口通信 | 是 |
| `numpy` | FFT 谱分析（LF/HF）、标准差计算 | 否（ graceful fallback） |
| `urllib` (stdlib) | Seed HTTP API | 是 |
| `argparse`, `collections`, `math`, `re`, `threading`, `time`, `json` | 标准库 | 是 |

### 5.2 外部系统

| 系统 | 交互方式 | 示例文件 |
|------|----------|----------|
| ESP32-S3 (WiFi CSI) | 串口 115200 | `ruview_live.py`, `room_monitor.py` |
| MR60BHA2 (60GHz mmWave) | 串口 115200 | 全部医疗/环境示例 |
| Cognitum Seed | HTTP REST (默认 `169.254.42.1`) | `seed_query.py`, `ruview_live.py` |
| ESP-IDF / esptool | 子进程调用 | `provision.py`, `provision_swarm.sh` |

### 5.3 环境变量（配网脚本）

```bash
SWARM_WIFI_SSID       # 必需
SWARM_WIFI_PASSWORD   # 必需
SWARM_SEED_URL        # 必需
SWARM_SEED_TOKEN      # 必需
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 位置 |
|------|------|------|
| **串口日志解析脆弱** | mmWave 固件日志格式变更会导致所有正则失效 | 全部示例的 `RE_HR/RE_BR/RE_PRES` |
| **无数据校验** | 未验证串口数据完整性（无 CRC/校验和） | `reader_mmwave()`, `reader_csi()` |
| **静默吞异常** | `SeedBridge.ingest()` 中 `except Exception: pass` 会丢失网络故障信息 | `ruview_live.py:346` |
| **线程安全盲区** | `SensorHub` 虽用 `threading.Lock`，但 `events` deque 在 `compute()` 中返回的是浅拷贝 | `ruview_live.py:518` |
| **血压非医疗级** | 文档已声明 ±15-20 mmHg 误差，但代码中无使用限制 | `bp_estimator.py` docstring |
| **AHI 计算不精确** | `apnea_screener.py` 未区分阻塞型/中枢型，且睡眠阶段未知 | `apnea_screener.py:109` |
| **NVS 生成依赖外部工具** | `nvs_partition_gen.py` 可能不在 PATH 中，fallback 为手动 CSV | `provision.py:96-134` |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| HR ≤ 0 或 > 220 | `BPEstimator.add_hr()` 直接丢弃 |
| BR = 0 持续 <10s | 不触发 apnea |
| numpy 未安装 | LF/HF 回退到默认值 1.5；SDNN 用纯 Python 计算 |
| Seed 不可达 | `ingest()` 静默失败；`get_drift()` 返回 None |
| 观测数 < 5 | HRV 指标全部返回 0；异常检测不激活 |
| 校准缺失 | 血压显示相对趋势，置信度降低 |

### 6.3 改进建议

1. **协议层加固**
   - 建议迁移到二进制帧协议（如 protobuf/cbor），替代脆弱的日志正则解析。
   - 为串口数据添加简单的帧头+长度+CRC 校验。

2. **错误可见性**
   - `SeedBridge` 应暴露连接失败计数或最后错误信息，而非完全静默。
   - 建议增加 `--verbose` 全局参数控制异常输出。

3. **测试覆盖**
   - 当前 `examples/` 无任何单元测试。建议为 `WelfordStats`、`BPEstimator`、`HappinessScorer` 等纯计算类添加 `pytest` 用例（可参考 Rust 端已有的测试）。
   - 建议添加 mock 串口 fixture，用于 CI 中回归测试正则解析逻辑。

4. **配置管理**
   - `provision_swarm.sh` 的节点列表硬编码在脚本中，建议改为外部 JSON/YAML 配置。
   - 串口端口（COM4/COM5/COM7）在不同平台差异大，建议支持自动发现或配置文件。

5. **性能优化**
   - `ruview_live.py` 的 `run_display()` 使用 `time.sleep(0.5)` 轮询，可考虑条件变量或队列驱动。
   - `seed_query.py` 的 `cmd_monitor` 每次轮询发起两次 HTTP 请求，建议合并为单个聚合端点。

6. **安全**
   - `provision.py` 生成的 NVS CSV 包含明文 WiFi 密码，建议支持加密存储或临时文件权限限制。
   - Seed token 通过命令行参数传递，可能在进程列表中暴露，建议支持从文件或环境变量读取。

---

## 附录：代码行数统计

```
examples/ruview_live.py                    776
examples/medical/vitals_suite.py           391
examples/medical/bp_estimator.py           376
examples/environment/room_monitor.py       190
examples/stress/hrv_stress_monitor.py      149
examples/sleep/apnea_screener.py           129
examples/happiness-vector/seed_query.py    260
examples/happiness-vector/happiness_vector_schema.json   99
examples/happiness-vector/provision_swarm.sh             60
firmware/esp32-csi-node/provision.py       308
```

**总计：约 2,738 行（含 JSON/Shell）**
