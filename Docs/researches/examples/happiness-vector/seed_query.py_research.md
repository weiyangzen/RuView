# seed_query.py 研究文档

## 场景与职责

该 Python 脚本是 **Cognitum Seed 幸福向量的查询和监控工具**，提供命令行界面用于与 Seed 的向量存储交互。支持实时状态监控、kNN 相似性搜索、见证链审计、漂移检测和幸福感报告生成。

**核心职责：**
1. 查询 Seed 状态和 Swarm 节点健康度
2. 执行 kNN 搜索查找相似的幸福模式
3. 实时监控流入 Seed 的幸福向量
4. 验证见证链完整性（审计追踪）
5. 生成幸福感分析报告

## 功能点目的

### 1. 命令子系统

| 命令 | 功能 | 典型用途 |
|------|------|----------|
| `status` | 显示 Seed 和 Swarm 状态 | 快速健康检查 |
| `search` | kNN 搜索情绪模式 | 查找相似情绪状态 |
| `monitor` | 实时监控流入向量 | 实时观察情绪变化 |
| `report` | 生成幸福感报告 | 定期分析汇报 |
| `witness` | 显示见证链审计追踪 | 数据完整性验证 |

### 2. 参考情绪向量

```python
refs = {
    "happy":    [0.8, 0.7, 0.9, 0.8, 0.6, 0.7, 0.9, 0.5],
    "neutral":  [0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5, 0.5],
    "stressed": [0.2, 0.3, 0.2, 0.2, 0.3, 0.3, 0.2, 0.7],
}
```

### 3. 监控指标

| 指标 | 来源 API | 说明 |
|------|----------|------|
| total_vectors | `/api/v1/status` | 存储向量总数 |
| epoch | `/api/v1/status` | 当前时代（单调递增）|
| witness_chain_length | `/api/v1/status` | 见证链长度 |
| current_drift_score | `/api/v1/sensor/drift/status` | 当前漂移分数 |
| drifting | `/api/v1/sensor/drift/status` | 是否检测到漂移 |

## 具体技术实现

### API 客户端实现

```python
def api(base, path, token=None, method="GET", data=None):
    """Make an API request to the Seed."""
    url = f"{base}{path}"
    headers = {"Content-Type": "application/json"}
    if token:
        headers["Authorization"] = f"Bearer {token}"
    body = json.dumps(data).encode() if data else None
    req = urllib.request.Request(url, data=body, headers=headers, method=method)
    try:
        with urllib.request.urlopen(req, timeout=5) as resp:
            return json.loads(resp.read().decode())
    except urllib.error.HTTPError as e:
        return {"error": f"HTTP {e.code}", "detail": e.read().decode()[:200]}
    except Exception as e:
        return {"error": str(e)}
```

**设计特点：**
- 仅使用 Python 标准库（`urllib`、`json`、`argparse`），无外部依赖
- 5 秒超时防止阻塞
- Bearer Token 认证支持
- 统一的错误处理

### kNN 搜索实现

```python
def cmd_search(args):
    query = refs.get(args.mood, refs["happy"])
    result = api(args.seed, "/api/v1/store/search", args.token,
                 method="POST", data={"vector": query, "k": args.k})
    
    neighbors = result.get("neighbors", result.get("results", []))
    for n in neighbors:
        vid = n.get("id", "?")
        dist = n.get("distance", n.get("dist", 0))
        vec = n.get("vector", n.get("values", []))
```

**响应格式适配：**
- 支持 `neighbors` 和 `results` 两种响应键名
- 支持 `distance` 和 `dist` 两种距离键名
- 支持 `vector` 和 `values` 两种向量键名

### 实时监控实现

```python
def cmd_monitor(args):
    prev_epoch = 0
    prev_vectors = 0
    
    while True:
        s = api(args.seed, "/api/v1/status", args.token)
        epoch = s["epoch"]
        vectors = s["total_vectors"]
        new_v = vectors - prev_vectors if prev_vectors > 0 else 0
        new_e = epoch - prev_epoch if prev_epoch > 0 else 0
        
        d = api(args.seed, "/api/v1/sensor/drift/status", args.token)
        drift = d.get("current_drift_score", 0) if "error" not in d else 0
        drifting = d.get("drifting", False) if "error" not in d else False
        
        print(f"[{ts}] epoch={epoch} vectors={vectors} (+{new_v}) "
              f"drift={drift:.4f} chain={s['witness_chain_length']}{drift_str}")
        
        time.sleep(args.interval)
```

**监控输出示例：**
```
[14:32:10] epoch=316 vectors=398 (+5) drift=0.0234 chain=193
[14:32:15] epoch=317 vectors=403 (+5) drift=0.0241 chain=194
[14:32:20] epoch=318 vectors=408 (+5) drift=0.0312 chain=195  DRIFT!
```

### 见证链验证

```python
def cmd_witness(args):
    # 获取当前时代和链头
    epoch = api(args.seed, "/api/v1/custody/epoch", args.token)
    head = epoch.get("witness_head", "?")
    
    # 获取链验证状态
    chain = api(args.seed, "/api/v1/cognitive/status", args.token)
    cv = chain.get("chain_valid", {})
    print(f"Chain valid: {cv.get('valid', '?')}")
    print(f"Chain length: {cv.get('chain_length', '?')}")
    print(f"Epoch range: {cv.get('first_epoch', '?')} - {cv.get('last_epoch', '?')}")
```

## 关键代码路径与文件引用

### 核心调用链

```
seed_query.py
    ├── api() ──HTTP──→ Cognitum Seed
    │                     ├── /api/v1/status
    │                     ├── /api/v1/store/search
    │                     ├── /api/v1/sensor/drift/status
    │                     ├── /api/v1/custody/epoch
    │                     └── /api/v1/cognitive/status
    ├── cmd_status()
    ├── cmd_search()
    ├── cmd_monitor()
    ├── cmd_witness()
    └── cmd_happiness_report()
```

### Seed API 端点详解

| 端点 | 方法 | 请求体 | 响应 |
|------|------|--------|------|
| `/api/v1/status` | GET | - | device_id, total_vectors, dimension, epoch, file_size_bytes, uptime_secs, witness_chain_length |
| `/api/v1/store/search` | POST | `{"vector": [...], "k": 5}` | neighbors: [{id, distance, vector}] |
| `/api/v1/sensor/drift/status` | GET | - | drifting, current_drift_score, detectors_active, detections_total |
| `/api/v1/custody/epoch` | GET | - | epoch, witness_head |
| `/api/v1/cognitive/status` | GET | - | chain_valid: {valid, chain_length, first_epoch, last_epoch} |

### 与 ADR-069 的关系

```
ADR-069 Pipeline:
ESP32-S3 ──UDP──→ seed_csi_bridge.py ──HTTPS──→ Seed ──API──→ seed_query.py
                      (host laptop)                         (查询工具)
```

## 依赖与外部交互

### Python 依赖

| 模块 | 来源 | 用途 |
|------|------|------|
| `argparse` | stdlib | 命令行参数解析 |
| `json` | stdlib | JSON 序列化/反序列化 |
| `sys` | stdlib | 系统交互 |
| `time` | stdlib | 时间格式化、睡眠 |
| `urllib.request` | stdlib | HTTP 请求 |
| `urllib.error` | stdlib | HTTP 错误处理 |

**零外部依赖设计**：脚本明确声明 "Python 3.7+ (stdlib only, no dependencies)"，确保在最小化环境中可直接运行。

### 网络依赖

| 目标 | 协议 | 端口 | 说明 |
|------|------|------|------|
| Cognitum Seed | HTTP | 80/443 | 默认 REST API |
| Cognitum Seed | HTTPS | 8443 | 安全 REST API（ADR-069）|
| Seed (USB) | HTTP | 80 | 链路本地地址 169.254.42.1 |

### 认证机制

```
USB 连接（链路本地）:
    169.254.42.1 ──→ 无需 Token
    
WiFi 连接:
    http://10.1.10.236 ──→ Bearer Token 必需
    
Token 获取:
    curl -X POST http://169.254.42.1/api/v1/pair
```

## 风险、边界与改进建议

### 风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| Seed 离线 | 查询失败 | 脚本已处理，显示错误信息 |
| Token 过期 | 认证失败 | 重新配对获取新 Token |
| 网络超时 | 监控中断 | 5 秒超时，自动重试 |
| 大数据量 kNN | 响应缓慢 | 限制 k <= 100 |
| 漂移误报 | 不必要的警报 | 结合人工判断 |

### 边界条件

1. **最大 k 值**: Seed 端限制，建议 <= 100
2. **监控间隔**: 最小 1 秒，默认 5 秒
3. **向量维度**: 严格 8 维，与 Seed 存储绑定
4. **响应截断**: 错误详情限制 200 字符

### 改进建议

1. **输出格式化**: 支持 JSON/CSV/表格多种输出格式
   ```python
   parser.add_argument("--format", choices=["table", "json", "csv"], default="table")
   ```

2. **历史趋势**: 添加时间范围查询支持
   ```python
   parser.add_argument("--since", help="Start time (ISO 8601)")
   parser.add_argument("--until", help="End time (ISO 8601)")
   ```

3. **批量导出**: 支持向量数据导出
   ```python
   def cmd_export(args):
       # 分页获取所有向量并保存为 CSV/Parquet
   ```

4. **可视化集成**: 生成 matplotlib 图表
   ```python
   def cmd_plot(args):
       # 绘制情绪向量雷达图、时间序列图
   ```

5. **告警阈值**: 可配置的漂移告警
   ```python
   parser.add_argument("--drift-threshold", type=float, default=0.3)
   ```

6. **节点过滤**: 按 node_id 或 zone 过滤
   ```python
   parser.add_argument("--node-id", type=int, help="Filter by node ID")
   parser.add_argument("--zone", help="Filter by zone name")
   ```

7. **配置文件**: 支持 `.seed_queryrc` 配置文件保存常用参数
   ```yaml
   default:
     seed: http://10.1.10.236
     token: <saved_token>
   ```

8. **WebSocket 支持**: 实时推送模式替代轮询
   ```python
   # 使用 Seed 的 WebSocket 端点（如果可用）
   ws://seed/api/v1/stream
   ```

### 性能优化建议

| 优化点 | 当前实现 | 建议改进 |
|--------|----------|----------|
| 监控轮询 | 固定间隔 HTTP | 长轮询或 WebSocket |
| kNN 查询 | 同步阻塞 | 异步并发 |
| 状态获取 | 多次 API 调用 | 批量查询端点 |
| 错误重试 | 无 | 指数退避重试 |
