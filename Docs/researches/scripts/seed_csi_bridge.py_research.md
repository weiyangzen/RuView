# seed_csi_bridge.py 深度研究文档

## 文件基本信息

| 属性 | 值 |
|------|-----|
| **文件路径** | `scripts/seed_csi_bridge.py` |
| **文件大小** | 24,594 bytes |
| **语言** | Python 3 |
| **依赖ADR** | ADR-069 (Cognitum Seed CSI 管道) |
| **相关脚本** | `provision.py`, `check_health.py` |

---

## 一、场景与职责

### 1.1 核心场景

`seed_csi_bridge.py` 是 **ESP32 CSI 到 Cognitum Seed RVF 向存储的桥接器**，负责将 ESP32 节点通过 UDP 发送的 CSI 特征向量接收、批处理，并通过 HTTPS REST API 注入到 Cognitum Seed 的 RVF (Random Vector Field) 向量存储中。

**核心能力**：
1. **协议转换** - UDP 二进制数据 → HTTPS JSON API
2. **数据验证** - 过滤 NaN/Inf，验证特征范围
3. **批处理** - 批量注入减少 HTTP 开销
4. **验证模式** - kNN 查询 + PIR 传感器对比验证
5. **管理功能** - 状态查询、存储压缩、见证链验证

### 1.2 部署架构

```
┌─────────────────────────────────────────────────────────────────────┐
│                          部署架构                                    │
│                                                                     │
│  ┌──────────────────┐                                               │
│  │  ESP32-S3 节点    │  192.168.1.105                               │
│  │  - 100Hz CSI 采集 │                                               │
│  │  - 边缘 DSP 处理  │                                               │
│  │  - 1Hz 特征提取   │                                               │
│  └────────┬─────────┘                                               │
│           │ UDP Port 5006                                            │
│           ▼                                                         │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │              Host Laptop (192.168.1.20)                        │  │
│  │                                                                │  │
│  │  ┌─────────────────────────────────────────────────────────┐  │  │
│  │  │           seed_csi_bridge.py (本脚本)                    │  │  │
│  │  │                                                          │  │  │
│  │  │  Stage 1: UDP 接收                                        │  │  │
│  │  │  - 监听 5006 端口                                         │  │  │
│  │  │  - 解析 0xC5110001/0002/0003 包                           │  │  │
│  │  │  - 源 IP 过滤 (防欺骗)                                    │  │  │
│  │  │                                                          │  │  │
│  │  │  Stage 2: 批处理                                          │  │  │
│  │  │  - 累积向量 (默认 10 个)                                  │  │  │
│  │  │  - 时间触发刷新 (默认 10s)                                │  │  │
│  │  │  - 生成唯一向量 ID (SHA-256)                              │  │  │
│  │  │                                                          │  │  │
│  │  │  Stage 3: HTTPS 注入                                      │  │  │
│  │  │  - POST /api/v1/store/ingest                              │  │  │
│  │  │  - Bearer Token 认证                                      │  │  │
│  │  │  - TLS (自签名证书)                                       │  │  │
│  │  │                                                          │  │  │
│  │  │  Stage 4: 验证 (可选)                                     │  │  │
│  │  │  - kNN 查询验证                                           │  │  │
│  │  │  - PIR 传感器对比                                         │  │  │
│  │  │                                                          │  │  │
│  │  └─────────────────────────────────────────────────────────┘  │  │
│  │                                                                │  │
│  └───────────────────────────────────────────────────────────────┘  │
│           │ HTTPS Port 8443                                         │
│           ▼                                                         │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │           Cognitum Seed (Pi Zero 2 W)                          │  │
│  │           169.254.42.1 / 192.168.1.109                         │  │
│  │                                                                │  │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌────────────────┐ │  │
│  │  │ RVF Vector Store│  │ Witness Chain   │  │ Sensors        │ │  │
│  │  │ - kNN 搜索      │  │ - SHA-256 链    │  │ - BME280       │ │  │
│  │  │ - 边界分析      │  │ - 防篡改        │  │ - PIR          │ │  │
│  │  │ - 时序相干      │  │ - 见证验证      │  │ - Reed Switch  │ │  │
│  │  └─────────────────┘  └─────────────────┘  └────────────────┘ │  │
│  │                                                                │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.3 数据流速率

| 路径 | 速率 | 大小 | 带宽 |
|------|------|------|------|
| CSI 采集 → 环形缓冲区 | 100 Hz | ~400 B | 40 KB/s (内部) |
| 边缘 DSP → 感知服务器 | 100 Hz | ~200 B | 20 KB/s (现有) |
| 边缘 DSP → Seed 特征 | 1 Hz | 48 B | 48 B/s (新) |
| Seed 注入 (批量) | 0.1 Hz | ~500 B | 50 B/s (HTTP) |
| Seed 见证链 | 每批次 | 32 B hash | — |

---

## 二、功能点目的

### 2.1 功能清单

| 功能编号 | 功能名称 | 目的 | 实现 |
|---------|---------|------|------|
| F1 | 多格式包解析 | 支持 ADR-018/039/069 三种包 | `parse_packet()` |
| F2 | NaN/Inf 过滤 | 防止无效数据污染存储 | `_validate_features()` |
| F3 | 向量 ID 生成 | 避免内容寻址去重问题 | `_make_vector_id()` |
| F4 | 批量注入 | 减少 HTTP 开销 | `_flush_batch()` |
| F5 | 时间触发刷新 | 防止低流量时延迟 | `flush-interval` |
| F6 | kNN 验证 | 验证注入成功 | `_run_validation()` |
| F7 | PIR 对比 | 传感器融合验证 | `read_pir()` |
| F8 | 状态查询 | 监控 Seed 健康 | `run_stats()` |
| F9 | 存储压缩 | 管理存储空间 | `run_compact()` |
| F10 | 见证验证 | 数据完整性检查 | `verify_witness()` |

### 2.2 核心算法目的

#### 2.2.1 唯一向量 ID 生成

**问题**：Cognitum Seed 使用内容寻址，相似特征向量会生成相同 ID 导致静默丢弃。

**解决方案**：
```python
def _make_vector_id(node_id: int, timestamp_us: int, seq_counter: int) -> int:
    """Generate a unique vector ID from node_id + timestamp + sequence counter."""
    key = f"{node_id}:{timestamp_us}:{seq_counter}".encode()
    digest = hashlib.sha256(key).digest()
    # Take first 4 bytes as unsigned 32-bit int
    return struct.unpack("<I", digest[:4])[0]
```

**目的**：
- 确保每个向量有唯一 ID
- 避免内容相似导致的去重
- 可重现（相同输入产生相同 ID）

#### 2.2.2 批量刷新策略

```python
# 大小触发
if len(batch) >= args.batch_size:
    _flush_batch(seed, batch, stats, ...)
    batch = []
    last_flush = time.time()

# 时间触发
if batch and (time.time() - last_flush) >= args.flush_interval:
    _flush_batch(seed, batch, stats, ...)
    batch = []
    last_flush = time.time()
```

**目的**：
- 大小触发：高流量时及时刷新
- 时间触发：低流量时不延迟
- 双重保障确保数据不丢失

#### 2.2.3 重试机制

```python
max_attempts = 2
for attempt in range(max_attempts):
    try:
        result = seed.ingest(batch)
        # 成功，跳出循环
        break
    except Exception as e:
        if attempt == 0:
            log.warning("Ingest failed (attempt 1/2), retrying in 2s: %s", e)
            time.sleep(2.0)
        else:
            # 最终失败
            stats["errors"] += 1
            log.error("Ingest failed after retry: %s", e)
```

**目的**：
- 处理临时网络故障
- 避免单点失败导致数据丢失
- 指数退避减少服务器压力

---

## 三、具体技术实现

### 3.1 数据包解析

#### 3.1.1 Feature 包 (ADR-069)

```python
FEATURE_PKT_FMT = "<IBBHq8f"
FEATURE_PKT_SIZE = struct.calcsize(FEATURE_PKT_FMT)  # 48 bytes

def parse_feature_packet(data: bytes) -> dict | None:
    if len(data) < FEATURE_PKT_SIZE:
        return None
    magic, node_id, _, seq, ts, *features = struct.unpack_from(FEATURE_PKT_FMT, data)
    if magic != MAGIC_FEATURES:
        return None
    
    # 拒绝 NaN/Inf
    for i, f in enumerate(features):
        if math.isnan(f) or math.isinf(f):
            log.warning("Dropping feature packet: features[%d]=%s (NaN/inf)", i, f)
            return None
    
    return {
        "node_id": node_id,
        "seq": seq,
        "timestamp_us": ts,
        "features": features,
    }
```

#### 3.1.2 Vitals 包 (ADR-039)

```python
VITALS_PKT_FMT = "<IBBHIbBxxffII"
VITALS_PKT_SIZE = 32

def parse_vitals_packet(data: bytes) -> dict | None:
    if len(data) < VITALS_PKT_SIZE:
        return None
    fields = struct.unpack_from(VITALS_PKT_FMT, data)
    magic = fields[0]
    if magic != MAGIC_VITALS:
        return None
    
    # 提取字段...
    breathing_rate_raw = fields[3]  # BPM * 100
    heartrate_raw = fields[4]       # BPM * 10000
    motion_energy = fields[7]       # float
    presence_score = fields[8]      # float
    
    # 转换为 8 维特征向量
    features = [
        max(0.0, min(1.0, presence_score / 15.0)),    # dim 0: presence
        max(0.0, min(1.0, motion_energy / 10.0)),     # dim 1: motion
        max(0.0, min(1.0, br_bpm / 30.0)),            # dim 2: breathing
        max(0.0, min(1.0, hr_bpm / 120.0)),           # dim 3: heart rate
        0.5,                                           # dim 4: phase variance
        float(n_persons) / 4.0,                        # dim 5: person count
        1.0 if fall else 0.0,                          # dim 6: fall
        max(0.0, min(1.0, (rssi + 100) / 100.0)),     # dim 7: RSSI
    ]
    
    return {...}
```

#### 3.1.3 Raw CSI 包 (ADR-018)

```python
def parse_raw_csi_packet(data: bytes) -> dict | None:
    if len(data) < 8:
        return None
    magic = struct.unpack_from("<I", data)[0]
    if magic != MAGIC_CSI_RAW:
        return None
    
    node_id = data[4] if len(data) > 4 else 0
    rssi = struct.unpack_from("b", data, 5)[0] if len(data) > 5 else -70
    
    # 最小特征向量（占位符）
    features = [0.5, 0.5, 0.0, 0.0, 0.5, 0.5, 0.0, 
                max(0.0, min(1.0, (rssi + 100) / 100.0))]
    
    return {...}
```

### 3.2 SeedClient 类

```python
class SeedClient:
    """HTTPS client for Cognitum Seed REST API."""
    
    def __init__(self, base_url: str, token: str):
        self.base_url = base_url.rstrip("/")
        self.token = token
        # 跳过自签名证书验证
        self.ctx = ssl.create_default_context()
        self.ctx.check_hostname = False
        self.ctx.verify_mode = ssl.CERT_NONE
    
    def _request(self, method: str, path: str, body: dict | None = None,
                 timeout: int = 10, auth: bool = True) -> dict:
        url = f"{self.base_url}{path}"
        data = json.dumps(body).encode() if body is not None else None
        headers = {"Content-Type": "application/json"}
        if auth:
            headers["Authorization"] = f"Bearer {self.token}"
        
        req = urllib.request.Request(url, data=data, headers=headers, method=method)
        with urllib.request.urlopen(req, context=self.ctx, timeout=timeout) as resp:
            return json.loads(resp.read())
    
    def ingest(self, vectors: list[tuple[int, list[float]]]) -> dict:
        """Ingest vectors into the RVF store."""
        return self._request("POST", "/api/v1/store/ingest", {"vectors": vectors})
    
    def query(self, vector: list[float], k: int = 5) -> dict:
        """Query kNN for a vector."""
        return self._request("POST", "/api/v1/store/query", {"vector": vector, "k": k})
    
    def compact(self) -> dict:
        """Trigger store compaction."""
        return self._request("POST", "/api/v1/store/compact")
    
    def status(self) -> dict:
        """Get device status."""
        return self._request("GET", "/api/v1/status", auth=False, timeout=5)
    
    def verify_witness(self) -> dict:
        """Verify witness chain integrity."""
        return self._request("POST", "/api/v1/witness/verify", timeout=10)
```

### 3.3 主桥接循环

```python
def run_bridge(args):
    seed = SeedClient(args.seed_url, args.token)
    
    # 验证连接
    status = seed.status()
    log.info("Connected to Seed %s — %d vectors, epoch %d",
             status["device_id"][:8], status["total_vectors"], status["epoch"])
    
    # 源 IP 过滤
    allowed_sources: set[str] | None = None
    if args.allowed_sources:
        allowed_sources = set(ip.strip() for ip in args.allowed_sources.split(","))
    
    # 创建 UDP 套接字
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    sock.bind((bind_addr, args.udp_port))
    sock.settimeout(1.0)  # 1s 超时用于响应式刷新
    
    batch: list[tuple[int, list[float]]] = []
    stats = {"received": 0, "ingested": 0, "errors": 0, "batches": 0}
    seq_counter = 0
    
    while True:
        try:
            data, addr = sock.recvfrom(2048)
        except socket.timeout:
            # 时间触发刷新
            if batch and (time.time() - last_flush) >= args.flush_interval:
                _flush_batch(seed, batch, stats, args.validate, ...)
                batch = []
                last_flush = time.time()
            continue
        
        # 源 IP 过滤
        if allowed_sources and addr[0] not in allowed_sources:
            log.debug("Dropping packet from unauthorized source %s", addr[0])
            continue
        
        # 解析数据包
        parsed = parse_packet(data)
        if parsed is None:
            continue
        
        # 生成唯一向量 ID
        vec_id = _make_vector_id(parsed["node_id"], parsed["timestamp_us"], seq_counter)
        batch.append((vec_id, parsed["features"]))
        
        # 大小触发刷新
        if len(batch) >= args.batch_size:
            _flush_batch(seed, batch, stats, args.validate, ...)
            batch = []
            last_flush = time.time()
```

### 3.4 CLI 参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--seed-url` | https://169.254.42.1:8443 | Seed HTTPS URL |
| `--token` | $SEED_TOKEN | Bearer Token |
| `--udp-port` | 5006 | UDP 监听端口 |
| `--bind-addr` | auto | 绑定地址 |
| `--batch-size` | 10 | 每批向量数 |
| `--flush-interval` | 10.0 | 最大刷新间隔（秒） |
| `--validate` | false | 启用验证模式 |
| `--stats` | false | 打印状态并退出 |
| `--compact` | false | 触发压缩并退出 |
| `--allowed-sources` | null | 允许的源 IP 列表 |
| `-v, --verbose` | false | 详细日志 |

---

## 四、关键代码路径与文件引用

### 4.1 核心代码路径

| 代码路径 | 行号 | 功能 |
|---------|------|------|
| `parse_feature_packet()` | 73-90 | Feature 包解析 |
| `parse_vitals_packet()` | 93-147 | Vitals 包解析 |
| `parse_raw_csi_packet()` | 150-167 | Raw CSI 包解析 |
| `_make_vector_id()` | 198-207 | 唯一向量 ID 生成 |
| `SeedClient._request()` | 221-243 | HTTPS 请求封装 |
| `SeedClient.ingest()` | 245-247 | 向量注入 |
| `_flush_batch()` | 290-316 | 批量刷新 |
| `_run_validation()` | 323-364 | kNN + PIR 验证 |
| `run_bridge()` | 367-518 | 主桥接循环 |
| `run_stats()` | 520-575 | 状态查询 |

### 4.2 外部文件引用

| 引用 | 类型 | 说明 |
|------|------|------|
| `docs/adr/ADR-069-cognitum-seed-csi-pipeline.md` | ADR | 架构设计文档 |
| `firmware/esp32-csi-node/provision.py` | 脚本 | ESP32 配置工具 |
| `scripts/check_health.py` | 脚本 | 健康检查工具 |

### 4.3 Seed API 端点

| 端点 | 方法 | 用途 |
|------|------|------|
| `/api/v1/store/ingest` | POST | 向量注入 |
| `/api/v1/store/query` | POST | kNN 查询 |
| `/api/v1/store/compact` | POST | 存储压缩 |
| `/api/v1/store/graph/stats` | GET | 图统计 |
| `/api/v1/status` | GET | 设备状态 |
| `/api/v1/boundary` | GET | 边界分析 |
| `/api/v1/coherence/profile` | GET | 相干分析 |
| `/api/v1/witness/verify` | POST | 见证链验证 |
| `/api/v1/sensor/gpio/read` | GET | PIR 读取 |

---

## 五、依赖与外部交互

### 5.1 运行时依赖

```python
# Python 标准库
import argparse      # CLI 参数解析
import hashlib       # SHA-256 哈希
import json          # JSON 处理
import logging       # 日志
import os            # 环境变量
import socket        # UDP 通信
import struct        # 二进制解析
import sys           # 系统
import time          # 时间
import urllib.error  # HTTP 错误
import urllib.request # HTTP 请求
import math          # 数学
import ssl           # TLS/SSL
```

**无外部 PyPI 依赖** - 纯 Python 标准库实现

### 5.2 输入依赖

| 来源 | 协议 | 端口 | 数据格式 |
|------|------|------|---------|
| ESP32-S3 节点 | UDP | 5006 | ADR-018/039/069 二进制 |

### 5.3 输出依赖

| 目标 | 协议 | 认证 | 数据格式 |
|------|------|------|---------|
| Cognitum Seed | HTTPS | Bearer Token | JSON |

### 5.4 8维特征向量映射

| 维度 | 特征 | 来源 | 归一化 |
|------|------|------|--------|
| 0 | Presence score | vitals: presence_score / 15.0 | 0-1 |
| 1 | Motion energy | vitals: motion_energy / 10.0 | 0-1 |
| 2 | Breathing rate | vitals: breathing_bpm / 30.0 | 0-1 |
| 3 | Heart rate | vitals: heartrate_bpm / 120.0 | 0-1 |
| 4 | Phase variance | 占位符 (0.5) | 0-1 |
| 5 | Person count | vitals: n_persons / 4.0 | 0-1 |
| 6 | Fall detected | vitals: fall ? 1.0 : 0.0 | 0/1 |
| 7 | RSSI | (rssi + 100) / 100 | 0-1 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 | 缓解措施 |
|------|---------|------|---------|
| R1 - 自签名证书 | 中 | TLS 验证被禁用 | 仅用于内网部署 |
| R2 - Token 泄露 | 中 | Bearer Token 在命令行可见 | 使用环境变量 |
| R3 - UDP 欺骗 | 低 | 无加密，可被欺骗 | 源 IP 过滤 |
| R4 - 存储溢出 | 中 | 向量存储可能超限 | 每日压缩策略 |
| R5 - PIR 404 | 低 | PIR 端点可能不存在 | 优雅降级 |

### 6.2 边界条件

| 边界 | 限制值 | 说明 |
|------|--------|------|
| 最大包大小 | 2048 bytes | `recvfrom` 缓冲区 |
| 批大小 | 默认 10 | 可配置 |
| 刷新间隔 | 默认 10s | 可配置 |
| 重试次数 | 2 | 固定 |
| 超时 | 10s | HTTP 请求 |

### 6.3 改进建议

#### 6.3.1 安全改进

1. **证书固定**
   ```python
   # 当前：禁用所有验证
   # 建议：固定 Seed 证书指纹
   ctx.load_verify_locations(cadata=seed_cert_pem)
   ```

2. **Token 刷新**
   ```python
   # 当前：固定 Token
   # 建议：支持 OAuth2 刷新令牌
   ```

3. **UDP 加密**
   ```python
   # 当前：明文 UDP
   # 建议：添加 AES-GCM 加密层
   ```

#### 6.3.2 功能改进

1. **断线缓冲**
   ```python
   # 当前：重试失败则丢弃
   # 建议：磁盘缓冲，恢复后重传
   ```

2. **压缩传输**
   ```python
   # 当前：JSON 明文
   # 建议：MessagePack + gzip
   ```

3. **多 Seed 支持**
   ```python
   # 当前：单 Seed
   # 建议：轮询/哈希到多个 Seed
   ```

#### 6.3.3 监控改进

1. **Prometheus 指标**
   ```python
   # 导出指标：
   # - csi_packets_received_total
   # - csi_ingest_latency_seconds
   # - csi_validation_agreement_ratio
   ```

2. **健康检查端点**
   ```python
   # 内置 HTTP 健康检查
   # 供 Kubernetes 使用
   ```

### 6.4 性能优化

```python
# 当前：单线程同步处理
# 建议：异步 IO

import asyncio
import aiohttp

async def run_bridge_async(args):
    async with aiohttp.ClientSession() as session:
        # 并发处理 UDP 接收和 HTTP 发送
        await asyncio.gather(
            udp_receiver(session),
            batch_flusher(session),
        )
```

---

## 七、附录

### 7.1 存储预算

| 时间范围 | 向量数/节点 | 4 节点 | RVF 大小 | RAM |
|---------|------------|--------|---------|-----|
| 1 小时 | 3,600 | 14,400 | ~580 KB | ~6 MB |
| 24 小时 | 86,400 | 345,600 | ~14 MB | ~140 MB |
| 7 天 | 604,800 | 2,419,200 | ~97 MB | 超限 |

**压缩策略**：
- 每日 03:00 运行压缩
- 保留最近 24 小时
- 导出旧数据到 USB

### 7.2 验证结果摘要

来自 ADR-069 的验证数据：

| 指标 | 观察值 | 预期 | 状态 |
|------|--------|------|------|
| UDP 包捕获 | 211 包/15s | — | ✓ |
| Vitals 解析 | 20 包 | — | ✓ |
| RVF 注入 | 20/20 向量 | 100% | ✓ |
| 见证链验证 | 有效 | 有效 | ✓ |
| Presence score | 1.41-14.92 | 0-1 | ⚠ 需归一化 |
| Heart rate | 75-99 BPM | 60-100 | ✓ |

### 7.3 术语表

| 术语 | 说明 |
|------|------|
| RVF | Random Vector Field，随机向量场 |
| kNN | k-Nearest Neighbors，k 近邻 |
| Witness Chain | 见证链，防篡改审计日志 |
| EMA | Exponential Moving Average |
| PIR | Passive Infrared，被动红外传感器 |
| Bearer Token | HTTP 认证令牌 |
