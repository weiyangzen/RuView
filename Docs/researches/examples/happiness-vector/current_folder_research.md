# Happiness Vector 示例深度研究文档

> **研究范围**: `examples/happiness-vector/`  
> **研究执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05  
> **关联 ADR**: ADR-065, ADR-066, ADR-069, ADR-041

---

## 1. 场景与职责

### 1.1 整体定位

`examples/happiness-vector/` 是 **Cognitum Seed 生态系统** 的完整示例实现，展示了从 ESP32-S3 边缘节点采集 WiFi CSI 数据、提取"幸福感"特征向量、通过 Swarm Bridge 协议上传到 Cognitum Seed 向量数据库，并使用 Python 客户端进行查询分析的端到端流程。

该示例服务于以下场景：
- **酒店/商场情绪感知**: 通过 WiFi 信号分析客人行走姿态、呼吸频率等生理指标，推断满意度
- **多节点 Swarm 部署**: 支持多个 ESP32 节点（lobby, hallway, restaurant, pool, conference）协同工作
- **实时情绪监控**: 提供命令行工具实时监控 happiness vector 的流入和漂移检测

### 1.2 核心职责

| 组件 | 职责 |
|------|------|
| `happiness_vector_schema.json` | 定义 8 维 happiness vector 的 JSON Schema 规范 |
| `seed_query.py` | Python CLI 工具，提供 Seed 状态查询、kNN 搜索、实时监控、报告生成 |
| `provision_swarm.sh` | Bash 脚本，批量配置多个 ESP32 节点的 WiFi、Seed URL、Zone 信息 |

---

## 2. 功能点目的

### 2.1 Happiness Vector 定义 (8 维向量)

根据 `happiness_vector_schema.json` 和 Rust 实现 `exo_happiness_score.rs`:

| 维度 | 名称 | 物理意义 | 数据源 | 权重 |
|------|------|----------|--------|------|
| dim_0 | happiness_score | 综合幸福分数 [0=sad, 0.5=neutral, 1=happy] | dims 1-6 的加权平均 | 综合 |
| dim_1 | gait_speed | 步态速度 | CSI 相位变化率 (Doppler) | 0.25 |
| dim_2 | stride_regularity | 步幅规律性 | 步间间隔方差系数倒数 | 0.15 |
| dim_3 | movement_fluidity | 动作流畅度 | 相位二阶导数 (加速度) | 0.20 |
| dim_4 | breathing_calm | 呼吸平静度 | 0.15-0.5 Hz 相位振荡 | 0.20 |
| dim_5 | posture_score | 姿态分数 | 子载波幅度分布方差 | 0.10 |
| dim_6 | dwell_factor | 停留因子 | 检测区域停留时间占比 | 0.10 |
| dim_7 | social_energy | 社交能量 | 运动能量+停留+心率代理 | 辅助 |

### 2.2 Vector ID 编码方案

```
format: node_id * 1000000 + type_offset + timestamp_component

- Registration: offset 0      (e.g., node 1 = 1000000)
- Heartbeat:    offset 100000 (e.g., 1100042 = node 1, uptime 42s)
- Happiness:    offset 200000 (e.g., 1212345 = node 1, timestamp 12345)
```

### 2.3 seed_query.py 功能矩阵

| 命令 | 功能 | API 端点 |
|------|------|----------|
| `status` | 显示 Seed 状态、向量数量、漂移检测 | `/api/v1/status`, `/api/v1/sensor/drift/status` |
| `search` | kNN 搜索相似情绪向量 | `/api/v1/store/search` |
| `witness` | 显示见证链审计日志 | `/api/v1/custody/epoch`, `/api/v1/cognitive/status` |
| `monitor` | 实时监控向量流入和漂移 | `/api/v1/status` (轮询) |
| `report` | 生成幸福报告（最快乐/最压力时刻） | `/api/v1/store/search` |

---

## 3. 具体技术实现

### 3.1 关键数据流

```
┌─────────────────┐     CSI 帧      ┌──────────────────┐
│  ESP32-S3 Node  │ ───────────────> │  Edge Processing │
│  (WiFi CSI)     │   (Core 0)       │  (Core 1 DSP)    │
└─────────────────┘                  └────────┬─────────┘
                                              │
                                              v
                                    ┌──────────────────┐
                                    │ WASM Runtime     │
                                    │ (ADR-040)        │
                                    │ happiness_score  │
                                    │ 模块计算 8-dim   │
                                    └────────┬─────────┘
                                              │
                                              v
                                    ┌──────────────────┐
                                    │ Swarm Bridge     │
                                    │ (FreeRTOS Task)  │
                                    │ HTTP POST JSON   │
                                    └────────┬─────────┘
                                              │
                                              v
                                    ┌──────────────────┐
                                    │ Cognitum Seed    │
                                    │ /api/v1/store/   │
                                    │ ingest           │
                                    └──────────────────┘
```

### 3.2 ESP32 固件关键实现

**文件**: `firmware/esp32-csi-node/main/swarm_bridge.c`

```c
// 核心配置参数
#define SWARM_VECTOR_DIM    8
#define SWARM_TASK_STACK    3072    // 3KB 栈空间
#define SWARM_HTTP_TIMEOUT  3000    // 3秒超时
#define SWARM_INGEST_PATH   "/api/v1/store/ingest"

// 任务优先级和核心绑定
#define SWARM_TASK_PRIO     3
#define SWARM_TASK_CORE     0       // 绑定到 Core 0

// 默认轮询间隔
heartbeat_sec = 30   // 每30秒心跳
ingest_sec = 5       // 每5秒上传 happiness vector（仅当检测到存在时）
```

**HTTP 请求格式**:
```json
{
  "vectors": [
    [1234567, [0.82, 0.65, 0.71, 0.88, 0.75, 0.60, 0.90, 0.45]]
  ]
}
```

### 3.3 Happiness Score 算法实现

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/exo_happiness_score.rs`

核心算法流程:

```rust
// 1. 特征提取
let gait_speed = compute_phase_roc_mean();           // 相位变化率
let stride_regularity = 1.0 - step_interval_cv;      // 步间间隔变异系数倒数
let fluidity = 1.0 - mean_phase_acceleration;        // 相位加速度倒数
let breath_calm = compute_breathing_calm(bpm);       // 呼吸频率映射
let posture = compute_amplitude_spread(amplitudes);  // 幅度分布
let dwell = presence_frames / total_frames;          // 停留比例

// 2. 加权合成 (权重总和 = 1.0)
let happiness = 0.25 * gait_speed
              + 0.15 * stride_regularity
              + 0.20 * fluidity
              + 0.20 * breath_calm
              + 0.10 * posture
              + 0.10 * dwell;

// 3. EMA 平滑 (alpha = 0.10)
self.happiness = happiness_ema.update(happiness);

// 4. 事件发射 (每4帧发射一次完整事件集，减少带宽)
// EVENT_DECIMATION = 4
// 每帧都发射: HAPPINESS_SCORE (690)
// 每4帧发射: GAIT_ENERGY (691), AFFECT_VALENCE (692), SOCIAL_ENERGY (693), TRANSIT_DIRECTION (694)
```

### 3.4 Seed API 协议

**文件**: `examples/happiness-vector/seed_query.py`

| 端点 | 方法 | 功能 |
|------|------|------|
| `/api/v1/status` | GET | 获取设备ID、向量数、epoch、存储大小 |
| `/api/v1/store/search` | POST | kNN 搜索，参数: `{"vector": [...], "k": 5}` |
| `/api/v1/store/ingest` | POST | 向量入库，参数: `{"vectors": [[id, [...]]]}` |
| `/api/v1/sensor/drift/status` | GET | 漂移检测状态 |
| `/api/v1/custody/epoch` | GET | 当前 epoch 和见证链头 |
| `/api/v1/cognitive/status` | GET | 链验证状态 |

**认证方式**:
- USB 连接 (link-local 169.254.42.1): 无需认证
- WiFi 连接: Bearer Token (`Authorization: Bearer <token>`)

### 3.5 批量配置脚本

**文件**: `examples/happiness-vector/provision_swarm.sh`

```bash
# 环境变量要求
SWARM_WIFI_SSID      # WiFi SSID
SWARM_WIFI_PASSWORD  # WiFi 密码
SWARM_SEED_URL       # Seed 基础 URL (e.g., http://10.1.10.236)
SWARM_SEED_TOKEN     # Seed Bearer Token

# 节点定义格式: "PORT NODE_ID ZONE"
NODES=(
    "COM5  1  lobby"
    "COM6  2  hallway"
    "COM8  3  restaurant"
    "COM9  4  pool"
    "COM10 5  conference"
)

# 调用 provision.py 写入 NVS
python "$PROVISION" \
    --port "$port" \
    --ssid "$SSID" \
    --password "$PASSWORD" \
    --node-id "$node_id" \
    --seed-url "$SEED_URL" \
    --seed-token "$SEED_TOKEN" \
    --zone "$zone"
```

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件

| 文件 | 行数 | 核心功能 |
|------|------|----------|
| `seed_query.py` | 260 | Python CLI 客户端，实现 Seed API 调用 |
| `happiness_vector_schema.json` | 99 | JSON Schema 定义 8-dim vector 结构 |
| `provision_swarm.sh` | 60 | Bash 脚本，批量配置 ESP32 Swarm |

### 4.2 依赖文件（被调用方）

| 文件路径 | 与本示例关系 |
|----------|-------------|
| `firmware/esp32-csi-node/provision.py` | 被 `provision_swarm.sh` 调用，生成并烧录 NVS 配置 |
| `firmware/esp32-csi-node/main/swarm_bridge.c` | ESP32 端 Seed 通信实现 |
| `firmware/esp32-csi-node/main/swarm_bridge.h` | Swarm Bridge API 头文件 |
| `firmware/esp32-csi-node/main/edge_processing.h` | 定义 `edge_vitals_pkt_t` 和 `edge_feature_pkt_t` |
| `firmware/esp32-csi-node/main/nvs_config.h` | NVS 配置结构体，包含 seed_url, seed_token, zone_name |
| `firmware/esp32-csi-node/main/main.c` | 初始化 swarm_bridge，调用 `swarm_bridge_init()` |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/exo_happiness_score.rs` | Happiness Score WASM 模块实现 |
| `scripts/seed_csi_bridge.py` | 参考实现，展示 UDP 到 Seed 的桥接 |

### 4.3 关键代码片段

**seed_query.py API 调用核心**:
```python
def api(base, path, token=None, method="GET", data=None):
    url = f"{base}{path}"
    headers = {"Content-Type": "application/json"}
    if token:
        headers["Authorization"] = f"Bearer {token}"
    body = json.dumps(data).encode() if data else None
    req = urllib.request.Request(url, data=body, headers=headers, method=method)
    # ... 错误处理
```

**swarm_bridge.c 向量上传**:
```c
// Happiness ID: node_id * 1000000 + 200000 + timestamp_component
uint32_t h_id = (uint32_t)s_node_id * 1000000U + 200000U + (ts / 1000U % 100000U);
char json[256];
int len = snprintf(json, sizeof(json),
    "{\"vectors\":[[%lu,[%.4f,%.4f,%.4f,%.4f,%.4f,%.4f,%.4f,%.4f]]]}",
    (unsigned long)h_id,
    hv[0], hv[1], hv[2], hv[3], hv[4], hv[5], hv[6], hv[7]);
swarm_post_json(client, json, len);
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

**seed_query.py**:
- Python 3.7+
- 仅使用标准库: `argparse`, `json`, `sys`, `time`, `urllib.request`, `urllib.error`
- 无第三方依赖（设计用于嵌入式环境）

### 5.2 ESP32 固件依赖

**编译依赖**:
- ESP-IDF 4.4+
- FreeRTOS
- ESP HTTP Client
- NVS Flash

**运行时依赖**:
- WiFi STA 连接
- Cognitum Seed 可达性（HTTP 端口）
- Bearer Token（WiFi 模式下）

### 5.3 外部系统交互

```
┌─────────────────────────────────────────────────────────────────┐
│                        Cognitum Seed                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │ Vector Store│  │ kNN Search  │  │ Witness Chain (ADR-057) │  │
│  │ (RVF)       │  │ (HNSW)      │  │                         │  │
│  └──────┬──────┘  └─────────────┘  └─────────────────────────┘  │
└─────────┼───────────────────────────────────────────────────────┘
          │ HTTP POST /api/v1/store/ingest
          │ HTTP GET  /api/v1/store/search
┌─────────┴───────────────────────────────────────────────────────┐
│                     ESP32 Swarm (1-5 nodes)                     │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐   │
│  │ Node 1  │ │ Node 2  │ │ Node 3  │ │ Node 4  │ │ Node 5  │   │
│  │ (lobby) │ │(hallway)│ │(restaurant)│ │ (pool) │ │(conference)│
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘   │
└───────┼───────────┼───────────┼───────────┼───────────┼────────┘
        │           │           │           │           │
        └───────────┴───────────┴───────────┴───────────┘
                              │
                    WiFi CSI Sensing
```

### 5.4 数据包格式

**Vitals Packet (ADR-039)**: 32 bytes
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;          // 0xC5110002
    uint8_t  node_id;
    uint8_t  flags;          // Bit0=presence, Bit1=fall, Bit2=motion
    uint16_t breathing_rate; // BPM * 100
    uint32_t heartrate;      // BPM * 10000
    int8_t   rssi;
    uint8_t  n_persons;
    uint8_t  reserved[2];
    float    motion_energy;
    float    presence_score;
    uint32_t timestamp_ms;
    uint32_t reserved2;
} edge_vitals_pkt_t;
```

**Feature Packet (ADR-069)**: 48 bytes
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;          // 0xC5110003
    uint8_t  node_id;
    uint8_t  reserved;
    uint16_t seq;
    int64_t  timestamp_us;
    float    features[8];    // 8-dim happiness vector
} edge_feature_pkt_t;
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 |
|------|----------|------|
| **NaN/Inf 污染** | 高 | CSI 数据异常可能导致 happiness vector 包含 NaN，污染整个向量库 |
| **WiFi 断连** | 中 | ESP32 与 Seed 断开期间向量丢失，无本地缓存机制 |
| **时间同步** | 中 | 各节点使用本地时间戳，跨节点时序分析可能存在偏差 |
| **Token 泄露** | 中 | `provision_swarm.sh` 通过命令行传递 token，可能被 shell history 记录 |
| **漂移误报** | 低 | 环境变化（如家具移动）可能触发误报的漂移检测 |

### 6.2 边界条件

**向量维度约束**:
- 固定 8 维，不可扩展
- 所有值必须归一化到 [0, 1]

**ID 范围约束**:
- node_id: 0-255 (uint8)
- Vector ID: 32-bit unsigned，使用 `node_id * 1000000` 编码方案
- 最大支持约 4294 个不同节点（实际受限于 32-bit hash 空间）

**网络约束**:
- HTTP 超时: 3 秒（ESP32 端）
- 心跳间隔: 最小 1 秒（默认 30 秒）
- 上传间隔: 最小 1 秒（默认 5 秒，仅当检测到存在时）

**资源约束**:
- ESP32 栈空间: 3KB (SWARM_TASK_STACK)
- JSON 缓冲区: 256 bytes (SWARM_JSON_BUF)
- 同时处理向量: 每次 HTTP 请求 1 个（无批量上传）

### 6.3 改进建议

#### 短期改进

1. **批量上传支持**
   - 当前: 每个 happiness vector 单独 HTTP POST
   - 建议: 实现缓冲区，每 5-10 个向量批量上传，减少网络开销

2. **本地缓存机制**
   - 当前: WiFi 断连期间向量直接丢失
   - 建议: 使用 ESP32 NVS 或 SPIFFS 缓存，恢复后重传

3. **Token 安全**
   - 当前: 通过环境变量和命令行传递
   - 建议: 支持从文件读取，避免 shell history 泄露

4. **输入验证增强**
   - 当前: Rust 端有 NaN 检查，ESP32 C 端无显式检查
   - 建议: 在 `swarm_bridge_update_happiness()` 中添加 NaN/Inf 过滤

#### 中期改进

5. **时间同步协议**
   - 当前: 各节点独立使用 `esp_timer_get_time()`
   - 建议: 实现简单的 NTP 或 Seed 同步机制，支持跨节点时序分析

6. **动态权重调整**
   - 当前: happiness score 权重固定
   - 建议: 根据场景（酒店 vs 医院）支持动态权重配置

7. **压缩传输**
   - 当前: JSON 文本传输，每个向量约 120 bytes
   - 建议: 支持二进制协议（如 CBOR 或自定义 binary），减少 50%+ 带宽

#### 长期改进

8. **联邦学习支持**
   - 当前: 所有原始向量上传到 Seed
   - 建议: 在 ESP32 上实现边缘聚合，只上传聚合统计信息

9. **多模态融合**
   - 当前: 仅 WiFi CSI
   - 建议: 融合 mmWave (ADR-063)、PIR 传感器数据，提高准确性

10. **自适应阈值**
    - 当前: presence 检测阈值固定或仅支持简单自动校准
    - 建议: 实现在线学习，根据历史数据自适应调整阈值

### 6.4 测试建议

| 测试类型 | 方法 |
|----------|------|
| 单元测试 | 使用 `exo_happiness_score.rs` 中的现有测试 (`cargo test`) |
| 集成测试 | 使用 `seed_query.py` 的 `monitor` 命令验证端到端数据流 |
| 压力测试 | 模拟 5 个节点同时上传，监控 Seed 响应时间和丢包率 |
| 异常测试 | 注入 NaN/Inf 值，验证系统鲁棒性 |
| 网络测试 | 模拟 WiFi 断连/重连，验证缓存和重传机制 |

---

## 7. 参考文档

- ADR-065: Happiness Scoring Seed Bridge
- ADR-066: ESP32 Swarm Seed Coordinator
- ADR-069: Cognitum Seed CSI Pipeline
- ADR-041: Exotic Module (Happiness Score)
- ADR-039: Edge Intelligence
- ADR-040: WASM Programmable Sensing

---

*文档结束*
