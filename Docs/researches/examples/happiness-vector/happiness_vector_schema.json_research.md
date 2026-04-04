# happiness_vector_schema.json 研究文档

## 场景与职责

该 JSON Schema 文件定义了 **Happiness Vector（幸福向量）** 的数据格式规范，用于 Cognitum Seed 向量数据库的 ingestion（数据摄取）。这是 ADR-065（Hotel Guest Happiness Scoring）和 ADR-066（ESP32 CSI Swarm）的核心数据契约。

**核心职责：**
1. 定义 8 维幸福特征向量的标准化格式
2. 规范向量 ID 编码方案，支持多节点、多类型数据区分
3. 为 ESP32 Swarm 节点与 Cognitum Seed 之间的数据交换提供 schema 验证基础
4. 支持酒店客人满意度实时监测系统的数据标准化

## 功能点目的

### 1. 8维幸福向量定义

| 维度 | 名称 | 物理意义 | 数据来源 |
|------|------|----------|----------|
| dim_0 | happiness_score | 综合幸福分数 [0=悲伤, 0.5=中性, 1=快乐] | dims 1-6 的加权和 |
| dim_1 | gait_speed | 步态速度（快乐的人步行速度快约12%） | CSI 相位多普勒频移 |
| dim_2 | stride_regularity | 步幅规律性（规律=自信/积极情绪） | 步间间隔方差系数（取反） |
| dim_3 | movement_fluidity | 动作流畅度（平滑=放松，急促=焦虑） | 相位二阶导数（取反） |
| dim_4 | breathing_calm | 呼吸平静度（慢深呼吸=放松） | 0.15-0.5 Hz 相位振荡 |
| dim_5 | posture_score | 姿势分数（直立 vs 驼背） | 子载波组幅度变异系数 |
| dim_6 | dwell_factor | 停留因子（在感应区停留时间） | 近期帧存在检测比例 |
| dim_7 | social_energy | 社交能量（群体互动水平） | 运动能量 + 停留 + 心率代理 |

### 2. 向量 ID 编码方案

```
vector_id = node_id * 1000000 + type_offset + timestamp_component
```

| 类型 | Offset | 示例 (node_id=1) | 说明 |
|------|--------|------------------|------|
| registration | 0 | 1000000 | 节点注册 |
| heartbeat | 100000 | 1100042 | 心跳（+uptime_sec % 100000）|
| happiness | 200000 | 1212345 | 幸福向量（+ms_timestamp/1000 % 100000）|

### 3. WASM Edge Module 事件 ID

| Event ID | 名称 | 描述 | 发射频率 |
|----------|------|------|----------|
| 690 | HAPPINESS_SCORE | 综合幸福分数 [0,1] | 每帧 |
| 691 | GAIT_ENERGY | 步态能量合成值 | 每4帧 |
| 692 | AFFECT_VALENCE | 情感效价（呼吸+流畅+姿势）| 每4帧 |
| 693 | SOCIAL_ENERGY | 群体动画水平 | 每4帧 |
| 694 | TRANSIT_DIRECTION | 进出方向（1.0=进入, 0.0=离开）| 每4帧 |

## 具体技术实现

### Schema 结构

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "vectors": {
      "type": "array",
      "items": {
        "type": "array",
        "prefixItems": [
          { "type": "integer", "description": "Vector ID" },
          { 
            "type": "array", 
            "items": { "type": "number", "minimum": 0, "maximum": 1 },
            "minItems": 8,
            "maxItems": 8
          }
        ]
      }
    }
  },
  "required": ["vectors"]
}
```

### 数据流向

```
ESP32-S3 (CSI 100Hz)
    ↓
WASM Edge Module (exo_happiness_score.rs)
    ↓ 事件 690-694
swarm_bridge.c (FreeRTOS Task on Core 0)
    ↓ HTTP POST /api/v1/store/ingest
Cognitum Seed (RVF Vector Store)
    ↓ kNN Search / Drift Detection
Happiness Analytics Dashboard
```

### 关键权重配置

```rust
// 综合幸福分数权重（来自 exo_happiness_score.rs）
W_GAIT_SPEED:   0.25  // 步态速度
W_STRIDE_REG:   0.15  // 步幅规律
W_FLUIDITY:     0.20  // 动作流畅
W_BREATH_CALM:  0.20  // 呼吸平静
W_POSTURE:      0.10  // 姿势分数
W_DWELL:        0.10  // 停留因子
```

## 关键代码路径与文件引用

### 核心实现文件

| 文件路径 | 职责 |
|----------|------|
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/exo_happiness_score.rs` | WASM 边缘模块，计算 8 维幸福向量 |
| `firmware/esp32-csi-node/main/swarm_bridge.c` | ESP32 端 HTTP 客户端，发送向量到 Seed |
| `firmware/esp32-csi-node/main/swarm_bridge.h` | Swarm Bridge 接口定义 |
| `examples/happiness-vector/seed_query.py` | Seed 端查询工具，kNN 搜索和监控 |

### 数据摄取格式示例

```json
{
  "vectors": [
    [1212345, [0.72, 0.65, 0.80, 0.71, 0.55, 0.60, 0.85, 0.45]]
  ]
}
```

### Seed API 端点

| 端点 | 方法 | 用途 |
|------|------|------|
| `/api/v1/store/ingest` | POST | 摄取幸福向量 |
| `/api/v1/store/search` | POST | kNN 相似性搜索 |
| `/api/v1/sensor/drift/status` | GET | 漂移检测状态 |
| `/api/v1/custody/epoch` | GET | 见证链状态 |

## 依赖与外部交互

### 上游依赖

1. **ESP32-S3 固件**: 提供 CSI 数据、生命体征检测、存在检测
2. **WASM Runtime**: 运行 `exo_happiness_score.rs` 模块
3. **Tier 2 DSP**: 提供呼吸率、心率、步态分析数据

### 下游消费者

1. **Cognitum Seed**: RVF 向量存储、漂移检测、见证链
2. **seed_query.py**: 查询工具，支持监控、搜索、报告生成
3. **Hotel Management System**: 酒店管理系统集成

### 网络协议栈

```
ESP32-S3 ──WiFi──→ Cognitum Seed
     HTTP/1.1 POST /api/v1/store/ingest
     Content-Type: application/json
     Authorization: Bearer <token>
     Timeout: 3000ms
```

## 风险、边界与改进建议

### 风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 向量 ID 冲突 | 数据覆盖 | 严格的 node_id + offset + timestamp 编码 |
| 数值溢出 | 维度值越界 | Schema 约束 [0,1] 范围，固件端 clamp |
| 时钟漂移 | 时间戳不一致 | Seed 端使用接收时间作为权威时间 |
| WiFi 中断 | 数据丢失 | ESP32 本地缓冲，重连后批量发送 |

### 边界条件

1. **最小向量数**: 1 个向量 per ingest
2. **最大向量数**: 受 Seed 内存限制（典型 100K 向量）
3. **维度约束**: 严格 8 维，不可扩展（与 Seed 存储维度绑定）
4. **采样率**: 默认 5 秒间隔（presence 检测时）

### 改进建议

1. **Schema 版本控制**: 添加 `version` 字段支持未来扩展
2. **压缩传输**: 考虑 MessagePack 替代 JSON 减少带宽
3. **批量优化**: 支持 10-100 向量批量摄取减少 HTTP 开销
4. **元数据扩展**: 添加 RSSI、固件版本、电池电量等诊断信息
5. **校验和**: 添加 CRC32 校验确保传输完整性
