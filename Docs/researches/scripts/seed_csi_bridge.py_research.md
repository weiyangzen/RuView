# seed_csi_bridge.py 深度研究文档

## 文件信息
- **路径**: `scripts/seed_csi_bridge.py`
- **大小**: 24,594 bytes
- **类型**: Python 脚本 (ESP32 CSI → Cognitum Seed 桥接器)
- **关联 ADR**: ADR-018, ADR-039, ADR-069

---

## 一、场景与职责

### 1.1 核心场景
`seed_csi_bridge.py` 实现 ESP32 CSI 数据到 Cognitum Seed RVF (Random Vector Field) 向量存储的桥接管道。它监听来自 ESP32 节点的 UDP 数据包，解析多种包格式，批量摄取特征向量到 Seed 的 HTTPS REST API，支持验证模式和统计查询。

**系统角色**: 作为 ESP32 感知网络与 Cognitum Seed 边缘智能设备之间的数据管道，实现：
- CSI 特征持久化存储
- kNN 相似性搜索
- 加密见证链完整性
- 传感器融合 (PIR 验证)

### 1.2 系统定位
```
┌─────────────────────────────────────────────────────────────────┐
│              ADR-069: ESP32 CSI → Seed 摄取管道                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────┐                                                │
│   │ ESP32-S3    │  100 Hz CSI 采集                                │
│   │ (COM9)      │  边缘 DSP (ADR-039)                             │
│   │ 192.168.1.105│                                                │
│   └──────┬──────┘                                                │
│          │ UDP/5006                                               │
│          ↓                                                       │
│   ┌─────────────────────────────────────────────────────┐       │
│   │ seed_csi_bridge.py (本脚本)                          │       │
│   │ ├── UDP 监听 (端口 5006)                             │       │
│   │ ├── 多包格式解析 (0xC5110001/0002/0003)              │       │
│   │ ├── 特征提取/归一化                                  │       │
│   │ ├── 批量摄取 (默认 10 向量/批次)                      │       │
│   │ ├── 时间/大小双触发刷新                              │       │
│   │ ├── 可选验证 (kNN + PIR 对比)                        │       │
│   │ └── 统计查询模式                                     │       │
│   └──────────────────┬──────────────────────────────────┘       │
│                      │ HTTPS/8443                               │
│                      ↓                                           │
│   ┌─────────────────────────────────────────────────────┐       │
│   │ Cognitum Seed (Pi Zero 2 W)                          │       │
│   │ ├── RVF 向量存储 (8维)                               │       │
│   │ ├── kNN 图重建                                       │       │
│   │ ├── 边界分析 (脆弱性评分)                             │       │
│   │ ├── 见证链 (SHA-256)                                 │       │
│   │ └── 传感器融合 (BME280, PIR)                         │       │
│   └─────────────────────────────────────────────────────┘       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 运行模式
1. **桥接模式** (默认): `python scripts/seed_csi_bridge.py --token $SEED_TOKEN`
2. **验证模式**: `--validate` (kNN 查询 + PIR 对比)
3. **统计模式**: `--stats` (查询 Seed 状态并退出)
4. **压缩模式**: `--compact` (触发存储压缩)

---

## 二、功能点目的

### 2.1 功能清单

| 功能 | 目的 | 实现 |
|------|------|------|
| 多包解析 | 支持 CSI/Vitals/Feature 三种格式 | struct.unpack |
| 特征归一化 | 将原始值映射到 0-1 范围 | min-max 缩放 |
| 批量摄取 | 减少 HTTP 开销 | 大小/时间双触发 |
| 唯一向量 ID | 避免内容寻址去重 | SHA-256 哈希 |
| TLS 客户端 | 安全通信 | ssl.CERT_NONE (自签名证书) |
| 验证模式 | 数据质量检查 | kNN + PIR 对比 |
| 统计查询 | 系统健康监控 | 多 API 端点查询 |
| 源 IP 过滤 | 防欺骗 | 白名单检查 |

### 2.2 8维特征向量定义

| 维度 | 特征 | 来源 | 归一化 |
|------|------|------|--------|
| 0 | 存在分数 | presence_score / 15.0 | clamp(0,1) |
| 1 | 运动能量 | motion_energy / 10.0 | clamp(0,1) |
| 2 | 呼吸率 | breathing_bpm / 30.0 | 0 if ≤0 |
| 3 | 心率 | heartrate_bpm / 120.0 | 0 if ≤0 |
| 4 | 相位方差 | 占位 (0.5) | 固定值 |
| 5 | 人数 | n_persons / 4.0 | clamp(0,1) |
| 6 | 跌倒检测 | 1.0 if fall else 0.0 | 二进制 |
| 7 | RSSI | (rssi + 100) / 100.0 | clamp(0,1) |

---

## 三、具体技术实现

### 3.1 包格式定义

**Feature 包 (0xC5110003)**
```python
FEATURE_PKT_FMT = "<IBBHq8f"  # 小端序
# I: magic (4 bytes)
# B: node_id (1 byte)
# B: reserved (1 byte)
# H: seq (2 bytes)
# q: timestamp_us (8 bytes)
# 8f: features[8] (32 bytes)
# Total: 48 bytes
```

**Vitals 包 (0xC5110002)**
```python
VITALS_PKT_FMT = "<IBBHIbBxxffII"  # 32 bytes
# I: magic (4 bytes)
# B: node_id (1 byte)
# B: flags (1 byte)
# H: breathing_rate (BPM × 100)
# I: heartrate (BPM × 10000)
# b: rssi (1 byte signed)
# B: n_persons (1 byte)
# xx: reserved (2 bytes)
# f: motion_energy (4 bytes float)
# f: presence_score (4 bytes float)
# I: timestamp_ms (4 bytes)
# I: reserved (4 bytes)
```

**原始 CSI 包 (0xC5110001)**
```python
# 最小实现: 仅提取 node_id 和 RSSI
# 生成占位特征向量
```

### 3.2 SeedClient 类

```python
class SeedClient:
    """Cognitum Seed REST API 的 HTTPS 客户端"""
    
    def __init__(self, base_url: str, token: str):
        self.base_url = base_url.rstrip("/")
        self.token = token
        # 跳过自签名证书验证
        self.ctx = ssl.create_default_context()
        self.ctx.check_hostname = False
        self.ctx.verify_mode = ssl.CERT_NONE
    
    def _request(self, method: str, path: str, body: dict = None,
                 timeout: int = 10, auth: bool = True) -> dict:
        """发送 HTTP 请求并返回 JSON 响应"""
        url = f"{self.base_url}{path}"
        data = json.dumps(body).encode() if body else None
        headers = {"Content-Type": "application/json"}
        if auth:
            headers["Authorization"] = f"Bearer {self.token}"
        
        req = urllib.request.Request(url, data=data, 
                                     headers=headers, method=method)
        with urllib.request.urlopen(req, context=self.ctx, 
                                    timeout=timeout) as resp:
            return json.loads(resp.read())
```

### 3.3 向量 ID 生成

```python
def _make_vector_id(node_id: int, timestamp_us: int, 
                    seq_counter: int) -> int:
    """生成唯一向量 ID，避免内容寻址去重
    
    使用 SHA-256 哈希 node_id:timestamp:seq，
    产生非负 32 位整数 ID。
    """
    key = f"{node_id}:{timestamp_us}:{seq_counter}".encode()
    digest = hashlib.sha256(key).digest()
    return struct.unpack("<I", digest[:4])[0]
```

### 3.4 Vitals 到特征转换

```python
def parse_vitals_packet(data: bytes) -> dict | None:
    """解析 Vitals 包并提取 8 维特征向量"""
    fields = struct.unpack_from(VITALS_PKT_FMT, data)
    magic = fields[0]
    if magic != MAGIC_VITALS:
        return None
    
    # 解包字段
    node_id = fields[1]
    flags = fields[2]
    breathing_rate_raw = fields[3]  # BPM × 100
    heartrate_raw = fields[4]       # BPM × 10000
    rssi = fields[5]
    n_persons = fields[6]
    motion_energy = fields[7]
    presence_score = fields[8]
    
    # 转换为实际值
    br_bpm = breathing_rate_raw / 100.0
    hr_bpm = heartrate_raw / 10000.0
    presence = (flags & 0x01) != 0
    fall = (flags & 0x02) != 0
    
    # 归一化到 0-1 范围
    features = [
        max(0.0, min(1.0, presence_score / 15.0)),      # dim 0
        max(0.0, min(1.0, motion_energy / 10.0)),       # dim 1
        max(0.0, min(1.0, br_bpm / 30.0)) if br_bpm > 0 else 0.0,  # dim 2
        max(0.0, min(1.0, hr_bpm / 120.0)) if hr_bpm > 0 else 0.0, # dim 3
        0.5,                                             # dim 4 (占位)
        float(n_persons) / 4.0 if n_persons <= 4 else 1.0,  # dim 5
        1.0 if fall else 0.0,                            # dim 6
        max(0.0, min(1.0, (rssi + 100) / 100.0)),       # dim 7
    ]
    
    return {
        "node_id": node_id,
        "seq": timestamp_ms,
        "timestamp_us": int(time.time() * 1_000_000),
        "features": features,
    }
```

### 3.5 批量摄取与刷新

```python
def run_bridge(args):
    seed = SeedClient(args.seed_url, args.token)
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    sock.bind((bind_addr, args.udp_port))
    sock.settimeout(1.0)  # 1秒超时用于响应式刷新
    
    batch: list[tuple[int, list[float]]] = []
    last_flush = time.time()
    
    while True:
        try:
            data, addr = sock.recvfrom(2048)
        except socket.timeout:
            # 时间触发刷新
            now = time.time()
            if batch and (now - last_flush) >= args.flush_interval:
                _flush_batch(seed, batch, stats, args.validate)
                batch = []
                last_flush = now
            continue
        
        # 源 IP 过滤 (防欺骗)
        if allowed_sources and addr[0] not in allowed_sources:
            continue
        
        parsed = parse_packet(data)
        if parsed is None:
            continue
        
        # 生成唯一向量 ID
        vec_id = _make_vector_id(parsed["node_id"], 
                                 parsed["timestamp_us"], 
                                 seq_counter)
        batch.append((vec_id, parsed["features"]))
        
        # 大小触发刷新
        if len(batch) >= args.batch_size:
            _flush_batch(seed, batch, stats, args.validate)
            batch = []
            last_flush = time.time()
```

### 3.6 验证模式

```python
def _run_validation(seed: SeedClient, features: list[float],
                    validation_stats: dict) -> None:
    """kNN 查询 + PIR 对比验证"""
    
    # 1. kNN 查询
    try:
        qr = seed.query(features, k=1)
        results = qr.get("results", [])
        if results:
            dist = results[0].get("distance", -1)
            validation_stats["queries"] += 1
            if dist <= 0.01:
                validation_stats["exact_matches"] += 1
    except Exception as e:
        log.warning("Validation query failed: %s", e)
    
    # 2. PIR 地面真值对比
    csi_presence = features[0]  # dim 0 是存在分数
    csi_present = csi_presence > 0.3
    
    try:
        pir = seed.read_pir(pin=6)
        if pir is not None:
            pir_state = bool(pir.get("value", 0))
            validation_stats["pir_readings"] += 1
            if csi_present == pir_state:
                validation_stats["pir_agreements"] += 1
    except Exception:
        pass  # PIR 不可用，优雅处理
```

### 3.7 关键代码路径

```
main()
├── 参数解析 (argparse)
│   ├── --seed-url (默认: https://169.254.42.1:8443)
│   ├── --token (或 SEED_TOKEN 环境变量)
│   ├── --udp-port (默认: 5006)
│   ├── --batch-size (默认: 10)
│   ├── --flush-interval (默认: 10.0s)
│   └── --validate / --stats / --compact
│
├── run_stats() / run_compact() / run_bridge()
│
└── run_bridge()
    ├── SeedClient 初始化 + 连接验证
    ├── UDP 套接字绑定
    └── 主循环
        ├── sock.recvfrom() (1秒超时)
        ├── parse_packet() (尝试三种格式)
        ├── _make_vector_id() (SHA-256 哈希)
        ├── 批量累积
        └── _flush_batch() (大小/时间触发)
            ├── seed.ingest() (HTTPS POST)
            └── _run_validation() (如果 --validate)
```

---

## 四、关键代码路径与文件引用

### 4.1 内部文件引用

| 引用 | 说明 | 行号 |
|------|------|------|
| `parse_feature_packet` | Feature 包解析 | 73-90 |
| `parse_vitals_packet` | Vitals 包解析 | 93-147 |
| `parse_raw_csi_packet` | 原始 CSI 包解析 | 150-167 |
| `parse_packet` | 统一包解析入口 | 184-195 |
| `_make_vector_id` | 唯一向量 ID 生成 | 198-207 |
| `SeedClient` | Seed API 客户端 | 210-288 |
| `_flush_batch` | 批量摄取 | 290-320 |
| `_run_validation` | 验证逻辑 | 323-364 |
| `run_bridge` | 主桥接循环 | 367-518 |
| `run_stats` | 统计查询 | 520-575 |
| `run_compact` | 存储压缩 | 577-587 |

### 4.2 Seed API 端点

| 端点 | 方法 | 用途 |
|------|------|------|
| /api/v1/store/ingest | POST | 向量摄取 |
| /api/v1/store/query | POST | kNN 查询 |
| /api/v1/store/compact | POST | 存储压缩 |
| /api/v1/status | GET | 设备状态 |
| /api/v1/boundary | GET | 边界分析 |
| /api/v1/coherence/profile | GET | 相干轮廓 |
| /api/v1/store/graph/stats | GET | kNN 图统计 |
| /api/v1/sensor/gpio/read | GET | PIR 读取 |
| /api/v1/witness/verify | POST | 见证链验证 |

### 4.3 配置参数

```python
# 命令行参数
--seed-url          默认: https://169.254.42.1:8443  Seed URL
--token             默认: SEED_TOKEN 环境变量        认证令牌
--udp-port          默认: 5006                       UDP 监听端口
--bind-addr         默认: auto                       绑定地址
--batch-size        默认: 10                         批次大小
--flush-interval    默认: 10.0                       刷新间隔(秒)
--validate          默认: False                      验证模式
--stats             默认: False                      统计模式
--compact           默认: False                      压缩模式
--allowed-sources   默认: None                       允许源 IP 白名单
-v, --verbose       默认: False                      详细日志
```

---

## 五、依赖与外部交互

### 5.1 上游依赖

```
ESP32-S3 固件 (ADR-039)
├── CSI 采集 (100 Hz)
├── 边缘 DSP (相位提取、生命体征)
├── Feature 包发送 (1 Hz, 0xC5110003)
├── Vitals 包发送 (1 Hz, 0xC5110002)
└── UDP 目标: 主机 IP:5006

主机环境
├── Python 3.8+
├── 网络连接 (WiFi/Ethernet)
└── 防火墙允许 UDP 5006
```

### 5.2 下游依赖

```
Cognitum Seed (Pi Zero 2 W)
├── 固件 v0.8.1+
├── HTTPS 端口 8443
├── RVF 向量存储 (8维)
├── kNN 图引擎
├── 见证链 (SHA-256)
└── 传感器 (BME280, PIR 等)
```

### 5.3 协议交互

```
┌─────────────────────────────────────────────────────────────────┐
│                    Seed CSI Bridge 数据流                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────┐                                                │
│   │ ESP32-S3    │  Feature: 0xC5110003 (48 bytes, 1 Hz)          │
│   │ 192.168.1.105│ Vitals:  0xC5110002 (32 bytes, 1 Hz)          │
│   └──────┬──────┘                                                │
│          │ UDP/5006                                               │
│          ↓                                                       │
│   ┌─────────────────────────────┐                                │
│   │ seed_csi_bridge.py          │                                │
│   │  - 包解析 (struct.unpack)   │                                │
│   │  - 特征归一化 (0-1)         │                                │
│   │  - 批量缓冲 (默认 10 向量)   │                                │
│   │  - 唯一 ID (SHA-256)        │                                │
│   └──────────┬──────────────────┘                                │
│              │ HTTPS/8443                                         │
│              ↓                                                   │
│   ┌─────────────────────────────┐                                │
│   │ Cognitum Seed               │                                │
│   │  - POST /api/v1/store/ingest│                                │
│   │  - RVF 存储                 │                                │
│   │  - 见证链追加               │                                │
│   │  - kNN 图重建               │                                │
│   └─────────────────────────────┘                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| TLS 证书验证禁用 | 中 | `ssl.CERT_NONE` 允许中间人攻击，仅适用于受控网络 |
| 向量存储容量 | 中 | 100K 向量工作集，7×24 运行可能超限 |
| PIR 端点 404 | 低 | 验证模式可能无法读取 PIR (已知问题 #5) |
| 单点故障 | 低 | 桥接器在主机运行，主机故障则管道中断 |
| 时间同步 | 低 | ESP32 和 Seed 时间戳可能不同步 |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| 令牌缺失 | 解析器错误退出 |
| Seed 连接失败 | 记录错误并退出 |
| 摄取失败 | 重试一次，然后记录错误 |
| 批次为空 | 跳过刷新 |
| 特征 NaN/inf | 丢弃包并记录警告 |
| PIR 不可用 | 优雅跳过 PIR 验证 |
| 源 IP 不在白名单 | 静默丢弃 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **TLS 证书固定**
   ```python
   # 当前: ssl.CERT_NONE
   # 建议: 固定 Seed 证书指纹
   ctx.load_verify_locations(cadata=seed_cert_pem)
   ```

2. **断线重连**
   ```python
   # 当前: 连接失败即退出
   # 建议: 指数退避重连
   for attempt in range(max_retries):
       try:
           seed.status()
           break
       except:
           time.sleep(2 ** attempt)
   ```

3. **数据持久化**
   ```python
   # 当前: 摄取失败即丢失
   # 建议: 本地 SQLite 缓冲
   import sqlite3
   # 失败时写入本地，恢复后重传
   ```

#### 6.3.2 中优先级

4. **多 Seed 支持**
   ```python
   # 轮询或一致性哈希分发到多个 Seed
   seeds = [SeedClient(url1, token1), SeedClient(url2, token2)]
   seed = seeds[hash(vec_id) % len(seeds)]
   ```

5. **指标导出**
   ```python
   # Prometheus 指标端点
   from prometheus_client import Counter, Histogram
   ingest_counter = Counter('seed_ingest_total', ...)
   ```

6. **配置热加载**
   ```python
   # SIGHUP 重新加载配置
   import signal
   signal.signal(signal.SIGHUP, reload_config)
   ```

#### 6.3.3 低优先级

7. **gRPC 替代 HTTPS**
   - 更低延迟，更高吞吐
   - 需要 Seed 端支持

8. **边缘计算**
   - 桥接器运行在 Seed 本地
   - 消除主机依赖

### 6.4 存储预算

| 时间范围 | 向量数/节点 | 4 节点 | RVF 大小 | RAM |
|----------|------------|--------|----------|-----|
| 1 小时 | 3,600 | 14,400 | ~580 KB | ~6 MB |
| 24 小时 | 86,400 | 345,600 | ~14 MB | ~140 MB |
| 7 天 | 604,800 | 2,419,200 | ~97 MB | 超出 |

**建议**: 每日 03:00 运行压缩，保留最近 24 小时。

### 6.5 测试建议

```bash
# 单元测试
1. 包解析正确性 (三种格式)
2. 特征归一化边界
3. 向量 ID 唯一性
4. SeedClient API 调用

# 集成测试
1. 与 ESP32 固件端到端
2. 与 Seed 设备联调
3. 长时间运行稳定性
4. 网络中断恢复

# 性能测试
1. 最大摄取速率
2. 内存使用增长
3. 延迟分布 (P50/P99)
```

---

## 七、附录

### 7.1 运行示例

```bash
# 基本桥接
$ python scripts/seed_csi_bridge.py --token "$SEED_TOKEN"

# 指定 Seed URL
$ python scripts/seed_csi_bridge.py \
    --seed-url https://192.168.1.109:8443 \
    --token "$SEED_TOKEN"

# 验证模式
$ python scripts/seed_csi_bridge.py --token "$SEED_TOKEN" --validate

# 查询统计
$ python scripts/seed_csi_bridge.py --token "$SEED_TOKEN" --stats

# 触发压缩
$ python scripts/seed_csi_bridge.py --token "$SEED_TOKEN" --compact

# 源 IP 白名单
$ python scripts/seed_csi_bridge.py \
    --token "$SEED_TOKEN" \
    --allowed-sources "192.168.1.105,192.168.1.106"
```

### 7.2 输出示例

**桥接模式:**
```
2026-04-05 07:35:40 [INFO] Connected to Seed ecaf97dd — 1605 vectors, epoch 25, dim 8
2026-04-05 07:35:40 [INFO] Listening on UDP port 5006 (batch size: 10, flush interval: 10s)
2026-04-05 07:35:50 [INFO] Ingested 10 vectors (epoch=26, witness=a3f2b1c...)
2026-04-05 07:36:00 [INFO] Ingested 10 vectors (epoch=27, witness=8e7d6c5...)
```

**统计模式:**
```
=== Seed Status ===
  Device ID:      ecaf97dd-fc90-4b0e-b0e7-e9f896b9fbb6
  Total vectors:  1605
  Epoch:          25
  Dimension:      8
  Uptime:         86400s

=== Witness Chain ===
  Valid:          True
  Chain length:   193
  Head:           a3f2b1c8d4e5f607...

=== Boundary Analysis ===
  Fragility score: 0.23
  Boundary count:  5
```

### 7.3 相关文档

- ADR-018: ESP32 CSI 二进制帧格式
- ADR-039: ESP32 边缘智能管道
- ADR-069: Cognitum Seed CSI 摄取管道
- ADR-066: ESP32 集群 + Seed 协调器
