# v1/src/sensing/ws_server.py 研究文档

## 场景与职责

该文件实现 WiFi-DensePose 项目的**实时感知数据服务器**，通过 WebSocket 协议将感知结果推送到浏览器 UI。核心职责：

1. **多数据源支持**：
   - ESP32 CSI 数据（UDP 端口 5005，ADR-018 二进制格式）
   - 平台原生 WiFi RSSI（Linux/Windows/macOS）
   - 模拟数据（回退）

2. **实时感知管道**：
   - 500ms 周期执行：采集 → 特征提取 → 分类
   - JSON 格式广播到所有连接的 WebSocket 客户端

3. **信号场可视化**：
   - 生成 2D 信号强度场（高斯 splat 可视化）
   - 支持 CSI 子载rier 数据叠加

4. **WebSocket 服务**：
   - 基于 `websockets` 库的异步服务器
   - 支持多客户端并发连接
   - 自动客户端管理和断开清理

该模块是连接底层感知硬件与上层用户界面的桥梁，提供实时数据流服务。

## 功能点目的

### 1. Esp32UdpCollector

ESP32 CSI 数据采集器，实现 ADR-018 二进制协议：

**协议格式**：
```
Header (20 bytes):
  - magic: uint32 (0xC5110001)
  - node_id: uint8
  - n_antennas: uint8
  - n_subcarriers: uint16
  - freq_mhz: uint32
  - sequence: uint32
  - rssi: int8
  - noise: int8
  - reserved: 2 bytes

Payload: I/Q data (n_antennas * n_subcarriers * 2 bytes)
```

**功能**：
- UDP 套接字监听
- 二进制帧解析
- I/Q 数据转幅度
- 增强 CSI 信息存储（供 UI 使用）

### 2. SensingWebSocketServer

核心 WebSocket 服务器类：

| 组件 | 说明 |
|-----|------|
| `clients` | 连接的 WebSocket 客户端集合 |
| `collector` | 数据源（ESP32/平台 WiFi/模拟） |
| `extractor` | 特征提取器（10秒窗口） |
| `classifier` | 分类器 |
| `source` | 当前数据源标识 |

### 3. 信号场生成

`generate_signal_field()` 函数创建 2D 可视化数据：
- 基础噪声场（随机）
- 路由器衰减（径向）
- CSI 子载rier 调制（如有）
- 人体存在 blob（高斯分布）
- 呼吸环（正弦调制）

### 4. 数据源自动探测

`_create_collector()` 方法按优先级选择数据源：
1. ESP32 UDP 探测（2秒超时）
2. 平台原生 WiFi（`create_collector()` 工厂）
3. 模拟采集器（保底）

## 具体技术实现

### ESP32 UDP 采集实现

#### 二进制帧解析

```python
# ADR-018 头部格式
MAGIC = 0xC5110001
HEADER_SIZE = 20
HEADER_FMT = '<IBBHIIBB2x'  # 小端字节序

def _parse_and_store(self, raw: bytes, addr) -> None:
    if len(raw) < self.HEADER_SIZE:
        return
    
    # 解包头部
    magic, node_id, n_ant, n_sc, freq_mhz, seq, rssi_u8, noise_u8 = \
        struct.unpack_from(self.HEADER_FMT, raw, 0)
    
    if magic != self.MAGIC:
        return  # 魔术数字不匹配
    
    # 有符号转换
    rssi = rssi_u8 if rssi_u8 < 128 else rssi_u8 - 256
    noise = noise_u8 if noise_u8 < 128 else noise_u8 - 256
    
    # 解析 I/Q 数据
    iq_count = n_ant * n_sc
    iq_bytes_needed = self.HEADER_SIZE + iq_count * 2
    
    if len(raw) >= iq_bytes_needed and iq_count > 0:
        iq_raw = struct.unpack_from(f'<{iq_count * 2}b', raw, self.HEADER_SIZE)
        i_vals = np.array(iq_raw[0::2], dtype=np.float64)
        q_vals = np.array(iq_raw[1::2], dtype=np.float64)
        amplitudes = np.sqrt(i_vals ** 2 + q_vals ** 2)
        mean_amp = float(np.mean(amplitudes))
    
    # 存储增强 CSI 信息
    self.last_csi = {
        "node_id": node_id,
        "n_antennas": n_ant,
        "n_subcarriers": n_sc,
        "freq_mhz": freq_mhz,
        "sequence": seq,
        "rssi_dbm": rssi,
        "mean_amplitude": mean_amp,
        "amplitude": amplitudes.tolist()[:56],  # 限制 JSON 大小
        "source_addr": f"{addr[0]}:{addr[1]}",
    }
```

#### RSSI 回退机制

```python
# ESP32 帧头 RSSI 可能是默认值 -80
effective_rssi = float(rssi)
if rssi == -80 and mean_amp > 0:
    # 从幅度映射到伪 RSSI：幅度 1-20 映射到 -70 到 -30 dBm
    effective_rssi = -70.0 + min(mean_amp, 20.0) * 2.0
```

### WebSocket 服务器实现

#### 异步架构

```python
async def run(self) -> None:
    self.collector = self._create_collector()
    self.collector.start()
    self._running = True
    
    async with websockets.serve(self._handler, HOST, PORT):
        await self._tick_loop()  # 主循环

async def _tick_loop(self) -> None:
    while self._running:
        try:
            # 1. 获取样本
            n_needed = int(self.extractor.window_seconds * self.collector.sample_rate_hz)
            samples = self.collector.get_samples(n=n_needed)
            
            if len(samples) >= 4:
                # 2. 提取特征
                features = self.extractor.extract(samples)
                # 3. 分类
                result = self.classifier.classify(features)
                # 4. 构建消息
                message = self._build_message(features, result)
                # 5. 广播
                await self._broadcast(message)
        
        await asyncio.sleep(TICK_INTERVAL)  # 500ms
```

#### 客户端管理

```python
async def _handler(self, websocket):
    """处理单个客户端连接。"""
    self.clients.add(websocket)
    try:
        async for _ in websocket:  # 保持连接
            pass
    finally:
        self.clients.discard(websocket)  # 清理断开连接

async def _broadcast(self, message: str) -> None:
    """广播到所有客户端，处理断开。"""
    disconnected = set()
    for ws in self.clients:
        try:
            await ws.send(message)
        except Exception:
            disconnected.add(ws)
    self.clients -= disconnected
```

### 消息格式

```json
{
    "type": "sensing_update",
    "timestamp": 1712304567.89,
    "source": "esp32",
    "nodes": [{
        "node_id": 1,
        "rssi_dbm": -50.0,
        "position": [2.0, 0.0, 1.5],
        "amplitude": [1.2, 2.3, ...],
        "subcarrier_count": 56
    }],
    "features": {
        "mean_rssi": -50.2,
        "variance": 2.34,
        "std": 1.53,
        "motion_band_power": 0.15,
        "breathing_band_power": 0.08,
        "dominant_freq_hz": 0.32,
        "change_points": 2
    },
    "classification": {
        "motion_level": "present_still",
        "presence": true,
        "confidence": 0.87
    },
    "signal_field": {
        "grid_size": [20, 1, 20],
        "values": [0.1, 0.2, ...]
    }
}
```

### 信号场生成算法

```python
def generate_signal_field(features, result, grid_size=20, csi_data=None):
    field = np.zeros((grid_size, grid_size))
    
    # 1. 基础噪声
    rng = np.random.default_rng(int(abs(features.mean * 100)) % (2**31))
    field += rng.uniform(0.02, 0.08, size=(grid_size, grid_size))
    
    cx, cy = grid_size // 2, grid_size // 2
    
    # 2. 路由器径向衰减
    for y in range(grid_size):
        for x in range(grid_size):
            dist = math.sqrt((x - cx) ** 2 + (y - cy) ** 2)
            attenuation = max(0.0, 1.0 - dist / (grid_size * 0.7))
            field[y, x] += attenuation * 0.3
    
    # 3. CSI 子载rier 调制
    if csi_data and csi_data.get("amplitude"):
        amps = np.array(csi_data["amplitude"][:grid_size])
        norm_amps = amps / np.max(amps)
        for ix, a in enumerate(norm_amps):
            col = min(int(ix * grid_size / len(norm_amps)), grid_size - 1)
            field[:, col] += a * 0.4
    
    # 4. 人体存在 blob
    if result.presence_detected:
        body_x = cx + int(3 * math.sin(time.time() * 0.2))
        body_y = cy + int(2 * math.cos(time.time() * 0.15))
        sigma = 2.0 + features.variance * 0.5
        
        for y in range(grid_size):
            for x in range(grid_size):
                dx, dy = x - body_x, y - body_y
                blob = math.exp(-(dx * dx + dy * dy) / (2.0 * sigma * sigma))
                intensity = 0.3 + 0.7 * min(1.0, features.motion_band_power * 5)
                field[y, x] += blob * intensity
        
        # 5. 呼吸环
        if features.breathing_band_power > 0.01:
            breath_phase = math.sin(2 * math.pi * 0.3 * time.time())
            breath_radius = 3.0 + breath_phase * 0.8
            for y in range(grid_size):
                for x in range(grid_size):
                    dist_body = math.sqrt((x - body_x) ** 2 + (y - body_y) ** 2)
                    ring = math.exp(-((dist_body - breath_radius) ** 2) / 1.5)
                    field[y, x] += ring * features.breathing_band_power * 2
    
    return {"grid_size": [grid_size, 1, grid_size], "values": field.flatten().tolist()}
```

**可视化原理**：
- 路由器在中心，信号向外衰减
- CSI 子载rier 数据作为垂直条纹叠加
- 人体位置用动态高斯 blob 表示
- 呼吸用周期性扩张/收缩的环表示

## 关键代码路径与文件引用

### 内部依赖

```
ws_server.py
├── rssi_collector.py
│   ├── WifiSample
│   ├── RingBuffer
│   └── create_collector (用于平台 WiFi)
├── feature_extractor.py
│   ├── RssiFeatureExtractor
│   └── RssiFeatures
└── classifier.py
    ├── PresenceClassifier
    ├── SensingResult
    └── MotionLevel
```

### 外部依赖

| 包 | 用途 |
|---|------|
| `websockets` | WebSocket 服务器实现 |
| `numpy` | 数值计算 |
| `asyncio` | 异步 I/O |

### 无其他调用方

该文件为顶层应用脚本，直接被用户执行：
```bash
python -m v1.src.sensing.ws_server
# 或
python v1/src/sensing/ws_server.py
```

## 依赖与外部交互

### 网络依赖

| 端口 | 协议 | 用途 |
|-----|------|------|
| 8765 | WebSocket | 客户端连接 |
| 5005 | UDP | ESP32 CSI 数据接收 |

### Python 包依赖

```
websockets>=10.0
numpy>=1.20.0
```

### 系统依赖

- 与 `rssi_collector.py` 相同（平台 WiFi 依赖）
- ESP32 采集需要网络访问权限

## 风险、边界与改进建议

### 风险

1. **性能瓶颈**
   ```python
   # 信号场生成使用双重循环，O(n²)
   for y in range(grid_size):
       for x in range(grid_size):
           # ...计算...
   ```
   - grid_size=20 时 400 次迭代，可接受
   - 但高频 tick（500ms）累积可能影响响应

2. **内存泄漏**
   ```python
   self.clients: Set = set()  # 未限制大小
   ```
   - 大量并发连接可能耗尽内存
   - 建议添加连接数限制

3. **异常处理不足**
   ```python
   try:
       # ...
   except Exception:
       logger.exception("Error in sensing tick")  # 仅记录，继续运行
   ```
   - 持续异常可能导致无限错误循环

4. **数据源切换**
   - 运行时无法切换数据源
   - 需要重启服务器更换采集器类型

5. **时间同步**
   - `time.time()` 在系统时间跳变时可能异常
   - 建议使用 `time.monotonic()` 进行间隔计算

### 边界条件

1. **无客户端连接**
   ```python
   async def _broadcast(self, message: str) -> None:
       if not self.clients:
           return  # 直接返回，不浪费计算
   ```

2. **样本不足**
   ```python
   if len(samples) >= 4:
       # 处理
   else:
       logger.debug("Waiting for samples (%d/%d)", len(samples), n_needed)
   ```

3. **ESP32 数据缺失**
   - UDP 不保证送达
   - 序列号跳变可用于检测丢包

### 改进建议

1. **连接数限制**
   ```python
   MAX_CLIENTS = 100
   
   async def _handler(self, websocket):
       if len(self.clients) >= MAX_CLIENTS:
           await websocket.close(1013, "Too many connections")
           return
       # ...
   ```

2. **性能优化**
   ```python
   # 使用 NumPy 向量化替代双重循环
   def generate_signal_field_vectorized(features, result, grid_size=20):
       y, x = np.ogrid[:grid_size, :grid_size]
       cx, cy = grid_size // 2, grid_size // 2
       dist = np.sqrt((x - cx)**2 + (y - cy)**2)
       attenuation = np.maximum(0.0, 1.0 - dist / (grid_size * 0.7))
       field = attenuation * 0.3 + np.random.uniform(0.02, 0.08, (grid_size, grid_size))
       # ...向量化人体 blob 计算...
       return field
   ```

3. **数据源热切换**
   ```python
   async def switch_collector(self, collector_type: str):
       """运行时切换数据源。"""
       self.collector.stop()
       if collector_type == "esp32":
           self.collector = Esp32UdpCollector()
       elif collector_type == "simulated":
           self.collector = SimulatedCollector()
       # ...
       self.collector.start()
   ```

4. **速率限制**
   ```python
   class RateLimitedBroadcast:
       """客户端速率限制，防止恶意客户端。"""
       def __init__(self, max_messages_per_sec=10):
           self._timestamps = defaultdict(deque)
       
       async def send(self, websocket, message):
           now = time.time()
           timestamps = self._timestamps[websocket]
           # 清理旧记录
           while timestamps and timestamps[0] < now - 1:
               timestamps.popleft()
           if len(timestamps) >= self.max_messages_per_sec:
               return  # 跳过
           timestamps.append(now)
           await websocket.send(message)
   ```

5. **数据持久化**
   ```python
   async def _tick_loop(self):
       while self._running:
           # ...现有处理...
           if result.presence_detected:
               await self._persist_detection(features, result)
   
   async def _persist_detection(self, features, result):
       """保存检测到的事件到数据库。"""
       async with self._db_pool.acquire() as conn:
           await conn.execute(
               "INSERT INTO detections (timestamp, motion_level, confidence) VALUES ($1, $2, $3)",
               time.time(), result.motion_level.value, result.confidence
           )
   ```

6. **健康检查端点**
   ```python
   async def _handler(self, websocket):
       async for message in websocket:
           if message == "ping":
               await websocket.send("pong")
           elif message == "status":
               status = {
                   "source": self.source,
                   "clients": len(self.clients),
                   "buffer_samples": len(self.collector.get_samples()),
               }
               await websocket.send(json.dumps(status))
   ```
