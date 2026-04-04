# ESP32 WASM On-Device Test Suite 研究文档

## 文件信息
- **路径**: `scripts/esp32_wasm_test.py`
- **大小**: 19,164 bytes
- **类型**: Python 测试脚本
- **关联 ADR**: ADR-040 (WASM Edge Runtime)

---

## 1. 场景与职责

### 1.1 使用场景

`esp32_wasm_test.py` 是一个端到端的硬件在环测试工具，用于验证 ESP32-S3 设备上的 WebAssembly (WASM) 边缘计算运行时。主要应用场景包括：

1. **固件验证**: 在真实硬件上测试 WASM 模块加载和执行
2. **持续集成**: 自动化测试 12 个不同类别的边缘计算模块
3. **性能基准**: 测量 WASM 运行时延迟、帧处理速率和内存使用
4. **设备发现**: 自动扫描局域网发现 ESP32 设备

### 1.2 核心职责

- 生成符合 MVP (Minimum Viable Product) 规范的 WASM 二进制模块
- 通过 HTTP API 与 ESP32 WASM 运行时通信
- 上传测试模块到 4 个 WASM 槽位并验证执行
- 收集执行证明（帧数、事件数、延迟统计）
- 生成 JSON 格式的测试报告

---

## 2. 功能点目的

### 2.1 WASM 模块生成器

脚本内置了一个完整的 WASM 汇编器，能够生成有效的 MVP WASM 二进制文件：

| 组件 | 目的 |
|------|------|
| `leb128_u/s` | 编码无符号/有符号 LEB128 变长整数 |
| `section()` | 封装 WASM 段（Type/Import/Function/Memory/Export/Code）|
| `build_module()` | 构建调用 CSI (Channel State Information) 主机 API 的模块 |

生成的模块特征：
- 导入 "csi" 命名空间的 `csi_emit_event(event_id, value)` 函数
- 导出 `on_frame() -> i32` 入口点（必需）
- 使用 ≤2 内存页（128 KB）
- 无批量内存操作（MVP 兼容）
- 大小 200-800 字节

### 2.2 12 类别测试模块

| 模块名 | 类别 | Event ID | 用途 |
|--------|------|----------|------|
| `core_gesture` | Core | 1 | 手势检测 (coherence=0.85) |
| `med_fall_detect` | Medical & Health | 100 | 跌倒检测 (confidence=0.92) |
| `sec_intrusion` | Security & Safety | 200 | 入侵检测 (score=0.78) |
| `bld_zone_occupied` | Smart Building | 300 | 区域占用 (3人检测) |
| `ret_queue_len` | Retail & Hospitality | 400 | 队列长度估计 |
| `ind_proximity` | Industrial | 500 | 接近警告 (1.5m) |
| `exo_sleep_stage` | Exotic & Research | 600 | 睡眠阶段检测 |
| `sig_coherence` | Signal Intelligence | 700 | 相干性门控分数 |
| `lrn_gesture_learned` | Adaptive Learning | 730 | 手势学习 (DTW) |
| `spt_influence` | Spatial & Temporal | 760 | PageRank 影响分数 |
| `ais_replay_attack` | AI Security | 820 | 重放攻击检测 |
| `qnt_entanglement` | Quantum & Autonomous | 850 | 量子纠缠相干性 |

### 2.3 ESP32 通信协议

脚本通过 HTTP REST API 与 ESP32 交互：

```
GET  /wasm/status          # 获取运行时状态
POST /wasm/upload?slot=N   # 上传模块到槽位 N
DELETE /wasm/{slot}        # 重置/卸载槽位
```

---

## 3. 具体技术实现

### 3.1 WASM 二进制格式构造

```python
# WASM 头部
wasm = b"\x00asm" + struct.pack("<I", 1)  # magic + version

# 类型段 (Section 1)
# Type 0: (i32, f32) -> void  [csi_emit_event]
# Type 1: () -> i32  [on_frame]

# 导入段 (Section 2)
# Import 0: csi.csi_emit_event (type 0)

# 函数段 (Section 3)
# 1 个本地函数，类型索引 1

# 内存段 (Section 5)
# 1 页 (64KB)，最大 2 页

# 导出段 (Section 7)
# export "on_frame" (func)
# export "memory" (memory)

# 代码段 (Section 10)
# on_frame 函数体:
#   i32.const event_id
#   f32.const event_value
#   call 0  # csi_emit_event
#   i32.const 1  # return success
#   end
```

### 3.2 测试执行流程

```
Phase 1: 完整 Rust WASM 库上传（可选）
  └── 上传 edge_library_full 到 slot 0
      └── 等待 2 秒，收集 slot 状态

Phase 2: 分类别模块测试
  └── 12 个模块分 3 批执行（每批 4 个）
      ├── 上传模块到 slots 0-3
      ├── 等待 3 秒执行
      └── 收集执行证明
          ├── frames: 处理的帧数
          ├── events: 触发的事件数
          ├── errors: 错误计数
          ├── mean_us: 平均处理延迟
          └── max_us: 最大处理延迟
```

### 3.3 通过判定逻辑

```python
passed = frames > 0 and events > 0 and errors == 0
```

---

## 4. 关键代码路径与文件引用

### 4.1 脚本内部结构

```
esp32_wasm_test.py
├── WASM Module Generators (lines 35-196)
│   ├── leb128 encoding
│   ├── section construction
│   └── build_module()
├── Category Module Definitions (lines 199-286)
│   └── CATEGORY_MODULES list
├── ESP32 Communication (lines 289-359)
│   ├── discover_esp32()
│   ├── get_status()
│   ├── upload_module()
│   └── reset_slot()
├── Test Runner (lines 362-543)
│   └── run_test_suite()
└── Main Entry (lines 546-569)
```

### 4.2 依赖的外部文件

| 文件 | 用途 |
|------|------|
| `rust-port/wifi-densepose-rs/Cargo.toml` | Rust 训练 crate 配置 |
| `firmware/esp32-csi-node/main/wasm_runtime.c` | ESP32 WASM 运行时固件 |
| `firmware/esp32-csi-node/main/wasm_upload.c` | WASM 上传处理 |

### 4.3 输出文件

```
docs/edge-modules/esp32_test_proof_{timestamp}.json
```

包含：
- 测试时间戳
- ESP32 主机地址
- 每个模块的详细结果
- 执行证明（frames, events, latency）
- 通过/失败摘要

---

## 5. 依赖与外部交互

### 5.1 Python 标准库依赖

```python
import argparse  # CLI 参数解析
import json      # HTTP API 通信
import struct    # WASM 二进制编码
import socket    # 设备发现扫描
import urllib.request  # HTTP 客户端
import datetime  # 时间戳生成
```

### 5.2 外部系统依赖

| 系统 | 接口 | 用途 |
|------|------|------|
| ESP32-S3 | HTTP (port 8032) | WASM 运行时控制 |
| 局域网 | TCP socket scan | 设备发现 |

### 5.3 ESP32 HTTP API 规范

**Status Response Format:**
```json
{
  "slots": [
    {
      "occupied": true,
      "frames": 150,
      "events": 12,
      "errors": 0,
      "mean_us": 245,
      "max_us": 512
    }
  ]
}
```

**Upload Response Format:**
```json
{
  "started": true,
  "slot": 0,
  "module_size": 456
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 网络超时 | 测试失败 | 可配置 timeout 参数 |
| 槽位竞争 | 模块冲突 | 顺序执行，每批后重置 |
| 内存限制 | 大模块加载失败 | 限制 2 页内存 |
| 固件版本不匹配 | API 不兼容 | 检查 status 响应格式 |

### 6.2 边界条件

1. **设备发现**: 扫描 192.168.1.1-80，超时 0.3s 每主机
2. **模块大小**: 生成的 WASM 模块 200-800 字节
3. **执行时间**: 每批等待 3 秒收集执行数据
4. **槽位数量**: 假设 4 个 WASM 槽位

### 6.3 改进建议

1. **并发测试**: 当前顺序执行，可并行化不同 ESP32 设备的测试
2. **更详细的指标**: 添加 P50/P99 延迟百分位统计
3. **模块签名验证**: 集成 Ed25519 签名验证测试
4. **CI/CD 集成**: 添加 JUnit XML 输出格式
5. **配置化**: 将 CATEGORY_MODULES 移至外部 JSON 配置
6. **重试机制**: 添加失败模块的自动重试逻辑
7. **内存分析**: 添加 WASM 内存使用监控

### 6.4 测试覆盖率缺口

- 未测试 WASM 模块的 Ed25519 签名验证路径
- 未测试边界内存条件（接近 128KB 限制）
- 未测试异常输入处理（损坏的 WASM）
- 未测试长时间运行稳定性

---

## 附录: 命令行用法

```bash
# 基本测试
python scripts/esp32_wasm_test.py --host 192.168.1.71 --port 8032

# 自动发现设备
python scripts/esp32_wasm_test.py --discover

# 测试完整 Rust WASM 库
python scripts/esp32_wasm_test.py --wasm rust-port/wifi-densepose-rs/target/wasm32-unknown-unknown/release/edge_library.wasm

# 指定子网扫描
python scripts/esp32_wasm_test.py --discover --subnet 10.0.0
```
