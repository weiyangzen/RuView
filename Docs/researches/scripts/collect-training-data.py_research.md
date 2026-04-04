# collect-training-data.py 深度研究文档

## 1. 场景与职责

### 1.1 定位

`collect-training-data.py` 是 WiFi-DensePose 项目的**训练数据收集器**，位于 ESP32 CSI 感知节点与 Rust 训练管道 (MmFiDataset/CsiDataset) 之间的数据入口层。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| UDP 数据接收 | 监听 ESP32 节点发送的 CSI 数据包 |
| 双格式解析 | 支持 ADR-069 特征向量 (48字节) 和 ADR-018 原始 CSI 帧 |
| 数据记录 | 将解析后的帧写入 `.csi.jsonl` 文件 |
| 元数据管理 | 生成会话元数据 (`.csi.meta.json`) 和数据集清单 (`manifest.json`) |
| 多场景支持 | 支持交互式、脚本化、多场景序列化采集 |
| 双节点采集 | 支持同时从两个 ESP32 节点采集数据 |

### 1.3 使用场景

```bash
# 交互式采集 — 提示输入场景标签
python scripts/collect-training-data.py --port 5006

# 脚本化采集 — 固定标签，60秒
python scripts/collect-training-data.py --port 5006 --label walking --duration 60

# 多场景序列
python scripts/collect-training-data.py --port 5006 --scenarios walking,standing,sitting --duration 30

# 双节点采集
python scripts/collect-training-data.py --port 5005 --port2 5006 --label walking

# 仅从现有记录生成清单
python scripts/collect-training-data.py --manifest-only --output-dir data/recordings
```

---

## 2. 功能点目的

### 2.1 双格式数据包支持

| Magic | 格式 | 大小 | 用途 |
|-------|------|------|------|
| `0xC5110003` | ADR-069 特征向量 | 48 字节 | 8维预提取特征，用于快速训练 |
| `0xC5110001` | ADR-018 原始 CSI | 可变 | 完整子载波数据，用于精细训练 |

### 2.2 会话管理

- **文件命名**: `{safe_name}-{timestamp}.csi.jsonl`
- **元数据跟踪**: 记录开始/结束时间、帧数、文件大小、FPS
- **清单生成**: 聚合所有会话的统计信息

### 2.3 数据质量保障

- NaN/Inf 值过滤（特征向量）
- 包大小验证
- 序列号跟踪（用于丢包检测）

---

## 3. 具体技术实现

### 3.1 数据包解析流程

```python
def parse_packet(data: bytes) -> Optional[dict]:
    """Parse a UDP packet into a frame dict, or None if unrecognized."""
    if len(data) < 4:
        return None

    magic = struct.unpack_from("<I", data)[0]

    if magic == MAGIC_FEATURES and len(data) >= FEATURE_PKT_SIZE:
        return _parse_feature_packet(data)
    elif magic == MAGIC_CSI_RAW and len(data) >= RAW_CSI_HDR_SIZE:
        return _parse_raw_csi_packet(data)
    else:
        return None
```

### 3.2 ADR-069 特征向量解析

```
特征向量包结构 (48 bytes, little-endian):
┌─────────┬─────────┬─────────┬─────────┬─────────┬─────────────────┐
│ Magic   │ Node ID │ Reserved│ Seq     │ Timestamp (us) │ Features[8]    │
│ 4 bytes │ 1 byte  │ 1 byte  │ 2 bytes │ 8 bytes        │ 32 bytes       │
│0xC5110003│       │         │         │                │ 8 x float32    │
└─────────┴─────────┴─────────┴─────────┴───────────────────────────────────┘
```

```python
FEATURE_PKT_FMT = "<IBBHq8f"  # 48 bytes
# <  = little-endian
# I  = uint32 (magic)
# B  = uint8 (node_id)
# B  = uint8 (reserved)
# H  = uint16 (seq)
# q  = int64 (timestamp_us)
# 8f = 8 x float32 (features)
```

### 3.3 ADR-018 原始 CSI 解析

```
原始 CSI 帧头 (16 bytes):
┌─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┐
│ Magic   │ Node ID │ Ant CFG │ N_Sub   │ RSSI    │ Noise   │ Channel │ Reserved│
│ 4 bytes │ 1 byte  │ 1 byte  │ 2 bytes │ 1 byte  │ 1 byte  │ 1 byte  │ 1 byte  │
│0xC5110001│        │         │         │ (int8)  │ (int8)  │         │         │
└─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┘

Payload: N_Sub * 2 * 2 bytes (I/Q pairs as int16)
```

I/Q 到幅度转换:
```python
iq_data = struct.unpack_from(f"<{n_sub * 2}h", data, payload_offset)
for i in range(0, len(iq_data), 2):
    real, imag = iq_data[i], iq_data[i + 1]
    amplitude = (real ** 2 + imag ** 2) ** 0.5
    subcarriers.append(amplitude)
```

### 3.4 JSONL 记录格式

```json
{
  "timestamp": 1775182186.123,
  "subcarriers": [12.3, 15.7, ...],
  "rssi": -45.0,
  "noise_floor": -95.0,
  "features": {
    "node_id": 1,
    "seq": 1234,
    "timestamp_us": 1775182186123000,
    "type": "features"
  }
}
```

### 3.5 CsiRecorder 类

```python
class CsiRecorder:
    def __init__(self, output_dir: str, session_name: str, label: Optional[str] = None)
    def open(self)  # 打开 .csi.jsonl 文件
    def write_frame(self, frame: dict)  # 写入单帧
    def close(self) -> dict  # 关闭文件并写入元数据
```

元数据输出示例:
```json
{
  "id": "walking_r01-20260405_072944",
  "name": "walking_r01-20260405_072944",
  "label": "walking",
  "started_at": "2026-04-05T07:29:44+00:00",
  "ended_at": "2026-04-05T07:30:14+00:00",
  "duration_secs": 30.0,
  "frame_count": 1500,
  "file_size_bytes": 245760,
  "file_path": "data/recordings/walking_r01-20260405_072944.csi.jsonl",
  "fps": 50.0
}
```

### 3.6 双节点采集实现

```python
def collect_session(port: int, port2: Optional[int], ...):
    # 绑定主 socket
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    sock.bind(("0.0.0.0", port))
    sockets = [sock]
    
    # 绑定次 socket（如果指定）
    if port2:
        sock2 = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        sock2.bind(("0.0.0.0", port2))
        sockets.append(sock2)
    
    # 轮询接收
    while time.time() - start < duration:
        for s in sockets:
            try:
                data, addr = s.recvfrom(4096)
                frame = parse_packet(data)
                if frame:
                    recorder.write_frame(frame)
            except socket.timeout:
                continue
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 关键功能 |
|------|------|----------|
| `scripts/collect-training-data.py` | 483 | 主脚本 |
| `firmware/esp32-csi-node/` | - | ESP32 固件（数据源） |

### 4.2 关键函数路径

```
main()
├── parseArgs()                    # 命令行解析
├── generate_manifest()            # 清单生成模式
└── collect_session()              # 采集会话
    ├── CsiRecorder.open()
    ├── socket.recvfrom()          # UDP 接收
    ├── parse_packet()             # 包解析
    │   ├── _parse_feature_packet()
    │   └── _parse_raw_csi_packet()
    ├── recorder.write_frame()     # JSONL 写入
    └── recorder.close()           # 元数据写入
```

### 4.3 输出文件结构

```
data/recordings/
├── {session_id}.csi.jsonl         # 原始 CSI/特征数据
├── {session_id}.csi.meta.json     # 会话元数据
└── manifest.json                  # 数据集清单
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 类型 |
|------|------|------|
| ESP32 节点 | CSI 数据源 | 硬件/固件 |
| `firmware/esp32-csi-node` | 固件源码 | 内部项目 |
| Python 3.9+ | 运行时 | 系统 |

### 5.2 协议依赖

| 协议/格式 | 来源 | 说明 |
|-----------|------|------|
| ADR-018 | `docs/adr/ADR-018-esp32-dev-implementation.md` | 原始 CSI 二进制帧格式 |
| ADR-069 | `docs/adr/ADR-069-cognitum-seed-csi-pipeline.md` | 特征向量包格式 |
| JSONL | 内部约定 | 训练数据格式 |

### 5.3 下游消费者

| 消费者 | 接口 | 说明 |
|--------|------|------|
| Rust 训练管道 | `.csi.jsonl` 文件 | MmFiDataset/CsiDataset |
| `scripts/csi-spectrogram.js` | `.csi.jsonl` 文件 | 语谱图可视化 |
| `scripts/csi-graph-visualizer.js` | `.csi.jsonl` 文件 | 图可视化 |

### 5.4 网络交互

```
ESP32 Node 1 ──UDP 5006──┐
                          ├──> collect-training-data.py
ESP32 Node 2 ──UDP 5005───┘
                                  │
                                  v
                          data/recordings/*.csi.jsonl
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| UDP 丢包 | 数据不完整 | 序列号跟踪，元数据记录 FPS |
| 磁盘空间不足 | 采集失败 | 定期清理，监控磁盘空间 |
| 时间同步问题 | 多节点数据错位 | 使用 UTC 时间戳，NTP 同步 |
| NaN/Inf 特征值 | 训练不稳定 | 解析时过滤 |

### 6.2 边界条件

| 边界 | 当前行为 | 建议 |
|------|----------|------|
| 单文件大小 | 无限制 | 添加分卷机制 (>1GB 自动新建) |
| 帧率波动 | 简单记录 | 添加帧率监控和告警 |
| 网络中断 | 静默超时 | 添加重连和恢复机制 |
| 多标签场景 | 顺序执行 | 支持并行采集（多进程） |

### 6.3 改进建议

1. **实时预览**: 添加 `--preview` 模式，显示当前采集的 CSI 波形
2. **数据验证**: 采集后自动验证 JSONL 完整性
3. **压缩存储**: 支持 gzip 压缩减少存储空间
4. **云端同步**: 自动上传到远程存储（S3/MinIO）
5. **标签管理**: 集成标签数据库，避免重复输入
6. **质量评分**: 基于 RSSI、丢包率计算数据质量分数

### 6.4 与相关 ADR 的关系

| ADR | 关系 |
|-----|------|
| ADR-018 | 原始 CSI 帧格式定义 |
| ADR-069 | 特征向量格式定义 |
| ADR-076 | 语谱图嵌入（使用本脚本输出） |
| ADR-075 | Min-Cut 人数统计（使用本脚本输出） |

### 6.5 测试建议

```bash
# 单元测试：解析测试帧
python -c "
from collect_training_data import parse_packet, MAGIC_FEATURES
import struct
# 构造测试包
data = struct.pack('<IBBHq8f', MAGIC_FEATURES, 1, 0, 1, 1000000, 
                   0.5, 0.3, 0.7, 0.6, 0.4, 0.8, 0.2, 0.1)
result = parse_packet(data)
assert result['type'] == 'features'
assert len(result['features']) == 8
print('Parse test passed')
"

# 集成测试：完整采集流程
python scripts/collect-training-data.py --port 5006 --label test --duration 5
```
