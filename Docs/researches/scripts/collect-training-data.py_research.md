# 研究文档: collect-training-data.py

## 场景与职责

`collect-training-data.py` 是 WiFi-DensePose 项目的训练数据收集器，负责从 ESP32 CSI 传感器节点接收 UDP 数据包，解析 CSI（Channel State Information）帧，并将数据记录为与 Rust 训练管道兼容的 `.csi.jsonl` 格式文件。该脚本是连接硬件传感器（ESP32）与机器学习训练管道的关键桥梁。

### 核心职责
1. **实时数据接收**: 监听 UDP 端口接收 ESP32 发送的 CSI 数据包
2. **双格式解析**: 支持 ADR-069 特征向量（magic 0xC5110003）和 ADR-018 原始 CSI 帧（magic 0xC5110001）
3. **数据持久化**: 将解析后的帧写入 JSONL 文件，附带元数据文件
4. **数据集管理**: 生成 manifest.json 汇总所有录制会话
5. **多场景支持**: 支持交互式、脚本化和多场景序列录制模式

## 功能点目的

### 1. 双格式数据包解析
脚本实现了两种数据包格式的解析，以适应不同的 ESP32 固件配置：

- **ADR-069 特征向量（48字节）**: 预提取的 8 维特征，适用于轻量级传输
- **ADR-018 原始 CSI 帧（可变长度）**: 完整的子载波 I/Q 数据，保留最丰富的信号信息

### 2. 灵活的录制模式
- **交互式模式**: 提示用户输入标签和持续时间
- **脚本化模式**: 通过命令行参数固定标签和时长
- **多场景序列**: 自动按顺序录制多个场景（如 walking, standing, sitting）
- **双节点采集**: 支持同时从两个 ESP32 节点收集数据（不同端口）

### 3. 数据质量控制
- NaN/Inf 值过滤
- 数据包完整性校验（magic number、长度检查）
- 未识别数据包统计和警告

### 4. 元数据追踪
每个录制会话生成 `.csi.meta.json` 文件，包含：
- 会话 ID、标签、起止时间
- 帧数、文件大小、平均 FPS
- 文件路径引用

## 具体技术实现

### 关键数据结构

```python
# ADR-069 特征向量包头格式 (48 bytes)
FEATURE_PKT_FMT = "<IBBHq8f"
# <  : 小端序
# I  : magic (4 bytes) - 0xC5110003
# B  : node_id (1 byte)
# B  : reserved (1 byte)  
# H  : seq (2 bytes)
# q  : timestamp_us (8 bytes)
# 8f : 8个float特征值 (32 bytes)

# ADR-018 原始 CSI 帧头 (16 bytes)
RAW_CSI_HDR_FMT = "<IBBHbbBxI"
# I  : magic (4 bytes) - 0xC5110001
# B  : node_id (1 byte)
# B  : antenna_cfg (1 byte)
# H  : n_sub (2 bytes) - 子载波数量
# b  : rssi (1 byte)
# b  : noise (1 byte)
# B  : channel (1 byte)
# x  : reserved (1 byte)
# I  : timestamp_ms (4 bytes)
```

### 核心流程

```
1. 命令行参数解析
   ├── --port: 主 UDP 端口 (默认 5006)
   ├── --port2: 次 UDP 端口 (双节点模式)
   ├── --output-dir: 输出目录 (默认 data/recordings)
   ├── --label: 活动标签
   ├── --duration: 录制时长 (默认 30s)
   ├── --scenarios: 多场景列表
   └── --manifest-only: 仅生成 manifest

2. 数据包接收循环
   ├── 绑定 UDP socket (SO_REUSEADDR)
   ├── 设置 1 秒超时
   ├── 循环接收直到达到 duration
   │   ├── recvfrom(4096) 接收数据
   │   ├── parse_packet() 解析
   │   └── write_frame() 写入文件
   └── 每 500 帧 flush 一次

3. 数据解析流程
   ├── 读取前 4 字节 magic
   ├── 根据 magic 选择解析器
   │   ├── 0xC5110003 → _parse_feature_packet()
   │   └── 0xC5110001 → _parse_raw_csi_packet()
   └── 返回标准化 frame dict

4. 原始 CSI 解析细节
   ├── 解包 16 字节头部
   ├── 计算 payload 偏移和期望大小
   ├── 解包 I/Q 对 (int16)
   └── 计算幅度: sqrt(I² + Q²)
```

### 输出文件格式

**`.csi.jsonl`** (每行一个 JSON 对象):
```json
{
  "timestamp": 1775182186.123,
  "subcarriers": [12.3, 15.7, ...],
  "rssi": -45.0,
  "noise_floor": -95.0,
  "features": {
    "node_id": 1,
    "seq": 1234,
    "timestamp_us": 1775182186123456
  }
}
```

**`.csi.meta.json`**:
```json
{
  "id": "walking-20260405_072300",
  "name": "walking-20260405_072300",
  "label": "walking",
  "started_at": "2026-04-05T07:23:00+00:00",
  "ended_at": "2026-04-05T07:23:30+00:00",
  "duration_secs": 30.0,
  "frame_count": 1500,
  "file_size_bytes": 245760,
  "file_path": "data/recordings/walking-20260405_072300.csi.jsonl",
  "fps": 50.0
}
```

## 关键代码路径与文件引用

### 本文件关键函数

| 函数/类 | 行号 | 职责 |
|---------|------|------|
| `parse_packet()` | 71-83 | 入口解析函数，根据 magic 分发 |
| `_parse_feature_packet()` | 86-111 | ADR-069 特征向量解析 |
| `_parse_raw_csi_packet()` | 114-150 | ADR-018 原始 CSI 解析 |
| `CsiRecorder` | 155-231 | JSONL 录制和元数据管理 |
| `collect_session()` | 280-348 | 单次录制会话主循环 |
| `generate_manifest()` | 236-275 | 生成数据集 manifest |
| `main()` | 353-480 | CLI 入口和模式分发 |

### 相关协议定义

- **ADR-018**: `docs/adr/ADR-018-esp32-dev-implementation.md` - 原始 CSI 帧格式规范
- **ADR-069**: `docs/adr/ADR-069-cognitum-seed-csi-pipeline.md` - 特征向量格式规范

### 下游消费

- **Rust 训练管道**: `wifi-densepose-train/src/dataset/` - 加载 `.csi.jsonl` 文件
- **MmFiDataset/CsiDataset**: Rust 端数据集实现

## 依赖与外部交互

### Python 标准库依赖
```python
import argparse    # CLI 参数解析
import json        # JSONL 序列化
import logging     # 日志输出
import os          # 文件系统操作
import socket      # UDP 网络通信
import struct      # 二进制数据解包
import sys         # 系统接口
import time        # 时间戳和计时
import signal      # 信号处理 (KeyboardInterrupt)
from datetime import datetime, timezone  # ISO 格式时间戳
from pathlib import Path                 # 跨平台路径操作
from typing import Optional              # 类型注解
```

### 外部系统交互

```
┌─────────────────┐      UDP      ┌──────────────────┐
│   ESP32 Node    │ ─────────────> │  collect-training │
│  (192.168.x.x)  │   Port 5006    │    -data.py      │
│  Magic: 0xC511  │                │                  │
└─────────────────┘                └────────┬─────────┘
                                            │
                                            v
                              ┌─────────────────────────┐
                              │  data/recordings/       │
                              │  ├── *.csi.jsonl        │
                              │  ├── *.csi.meta.json    │
                              │  └── manifest.json      │
                              └─────────────────────────┘
                                            │
                                            v
                              ┌─────────────────────────┐
                              │  Rust Training Pipeline │
                              │  (MmFiDataset)          │
                              └─────────────────────────┘
```

### 硬件依赖
- ESP32-S3 开发板（固件需支持 ADR-018 或 ADR-069 格式）
- WiFi 网络连接（UDP 传输）

## 风险、边界与改进建议

### 已知风险

1. **数据包丢失**
   - UDP 不保证可靠传输，高负载下可能丢包
   - 缓解: 序列号检测（可通过 seq 字段识别间隙）

2. **时钟同步问题**
   - ESP32 使用微秒级启动时间戳，与主机时钟可能不同步
   - 缓解: 使用相对时间差而非绝对时间

3. **磁盘空间耗尽**
   - 长时间录制可能填满磁盘
   - 缓解: 每 500 帧 flush，但未实现自动清理

4. **单线程瓶颈**
   - 解析和写入在同一线程，高帧率时可能丢包
   - 当前设计目标 50-100 fps，未实现异步 I/O

### 边界条件

| 边界 | 限制 | 说明 |
|------|------|------|
| 单帧最大大小 | 4096 bytes | recvfrom 缓冲区大小 |
| 子载波数量 | ≤ 512 | ADR-018 协议限制 |
| 录制时长 | 无上限 | 受磁盘空间限制 |
| 双节点延迟差 | 无补偿 | 两个端口的帧时间戳独立 |
| 文件句柄 | 每会话 2 个 | .jsonl + .meta.json |

### 改进建议

1. **增加数据验证层**
   ```python
   # 建议: 添加校验和验证
   def verify_frame_checksum(frame: dict) -> bool:
       # 验证 I/Q 数据完整性
       pass
   ```

2. **实现异步 I/O**
   - 使用 `asyncio` 替换同步 socket
   - 分离接收线程和写入线程

3. **添加实时监控**
   - 集成 Prometheus 指标导出
   - 帧率、丢包率、延迟直方图

4. **支持压缩输出**
   - 可选 gzip 压缩减少磁盘占用
   - 对训练管道透明（自动检测 .jsonl.gz）

5. **增强错误恢复**
   - 网络中断后自动重连
   - 部分写入文件的完整性修复

6. **多节点时间同步**
   - 实现 NTP 或 PTP 时间同步
   - 添加跨节点帧对齐功能

### 测试建议

```bash
# 单元测试: 解析器
python -c "
from scripts.collect_training_data import parse_packet, MAGIC_FEATURES, MAGIC_CSI_RAW
import struct

# 测试特征包解析
feature_pkt = struct.pack('<IBBHq8f', MAGIC_FEATURES, 1, 0, 1, 1234567890, 
                          *[0.1]*8)
result = parse_packet(feature_pkt)
assert result['type'] == 'features'
assert len(result['features']) == 8

# 测试原始 CSI 解析
raw_header = struct.pack('<IBBHbbBxI', MAGIC_CSI_RAW, 1, 0, 64, -50, -95, 5, 0, 1234)
raw_iq = bytes([i % 256 for i in range(128)])  # 64 subcarriers * 2 bytes
result = parse_packet(raw_header + raw_iq)
assert result['type'] == 'raw_csi'
assert len(result['subcarriers']) == 64
"

# 集成测试: 完整录制流程
python scripts/collect-training-data.py --port 5006 --label test --duration 5
```

---

**研究日期**: 2026-04-05  
**文件版本**: 基于仓库 HEAD  
**相关 ADR**: ADR-018, ADR-069
