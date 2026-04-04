# ESP32 WASM On-Device Test Suite 研究文档

## 场景与职责

`esp32_wasm_test.py` 是 ADR-040 (WASM Programmable Sensing Runtime) 的端到端测试工具，用于验证 ESP32-S3 设备上 WASM3 运行时的功能完整性。该脚本通过 HTTP 接口与 ESP32 设备通信，上传合成 WASM 模块并验证其执行结果。

**核心职责：**
1. 自动发现局域网内的 ESP32 WASM 运行时设备
2. 生成符合 MVP 规范的合成 WASM 测试模块
3. 批量测试 12 个不同类别的感知算法模块
4. 捕获执行证明（帧数、事件数、延迟统计）
5. 生成 JSON 格式的测试报告

**适用场景：**
- 固件发布前的 WASM 运行时回归测试
- 边缘模块部署前的兼容性验证
- CI/CD 流水线中的硬件在环测试
- 多类别模块并发加载压力测试

---

## 功能点目的

### 1. WASM 模块生成器

脚本内置完整的 WASM MVP 二进制生成器，无需外部工具链即可生成有效模块：

| 组件 | 实现 | 目的 |
|------|------|------|
| LEB128 编码 | `leb128_u()`, `leb128_s()` | WASM 变长整数编码 |
| Section 封装 | `section()` | WASM 段结构组装 |
| Type Section | `func_type()` | 函数签名定义 |
| Import Section | `import_entry()` | CSI Host API 导入 |
| Export Section | `export_entry()` | `on_frame` 导出 |
| Code Section | 字节码生成 | `csi_emit_event` 调用 |

### 2. 类别覆盖测试

脚本测试 12 个预定义类别的 WASM 模块，覆盖项目全部边缘感知领域：

```python
CATEGORY_MODULES = [
    {"name": "core_gesture", "category": "Core", "event_id": 1},
    {"name": "med_fall_detect", "category": "Medical & Health", "event_id": 100},
    {"name": "sec_intrusion", "category": "Security & Safety", "event_id": 200},
    {"name": "bld_zone_occupied", "category": "Smart Building", "event_id": 300},
    {"name": "ret_queue_len", "category": "Retail & Hospitality", "event_id": 400},
    {"name": "ind_proximity", "category": "Industrial", "event_id": 500},
    {"name": "exo_sleep_stage", "category": "Exotic & Research", "event_id": 600},
    {"name": "sig_coherence", "category": "Signal Intelligence", "event_id": 700},
    {"name": "lrn_gesture_learned", "category": "Adaptive Learning", "event_id": 730},
    {"name": "spt_influence", "category": "Spatial & Temporal", "event_id": 760},
    {"name": "ais_replay_attack", "category": "AI Security", "event_id": 820},
    {"name": "qnt_entanglement", "category": "Quantum & Autonomous", "event_id": 850},
]
```

### 3. 执行证明捕获

每个模块上传后，脚本收集以下指标作为执行证明：
- `frames`: 处理的 CSI 帧数
- `events`: 发出的感知事件数
- `errors`: 运行时错误计数
- `mean_us`: 平均帧处理延迟
- `max_us`: 最大帧处理延迟

---

## 具体技术实现

### WASM 二进制生成流程

```
build_module(name, event_id, event_value)
├── Type Section (2 types)
│   ├── Type 0: (i32, f32) -> void  [csi_emit_event]
│   └── Type 1: () -> i32           [on_frame]
├── Import Section
│   └── csi.csi_emit_event -> Type 0
├── Function Section
│   └── Function 0 -> Type 1 (on_frame)
├── Memory Section
│   └── 1 page (64KB), max 2 pages
├── Export Section
│   ├── "on_frame" -> Function 0
│   └── "memory" -> Memory 0
└── Code Section
    ├── local_count = 0
    ├── i32.const event_id
    ├── f32.const event_value
    ├── call 0 (csi_emit_event)
    ├── i32.const 1 (return success)
    └── end
```

**生成的 WASM 模块约束：**
- 大小：200-800 字节
- 内存：≤2 页 (128 KB)
- 无 bulk-memory 操作 (MVP 规范)
- 仅使用 `csi` 命名空间导入

### ESP32 通信协议

| 端点 | 方法 | 功能 |
|------|------|------|
| `/wasm/status` | GET | 获取运行时状态和槽位信息 |
| `/wasm/upload?slot={n}` | POST | 上传 WASM 到指定槽位 |
| `/wasm/{slot}` | DELETE | 重置/卸载指定槽位 |

**状态响应格式：**
```json
{
  "slots": [
    {"state": "running", "frames": 100, "events": 50, "mean_us": 500}
  ]
}
```

### 测试执行流程

```
run_test_suite(host, port, wasm_binary_path)
├── Phase 1: 完整 Rust WASM 库测试 (可选)
│   ├── 读取 wasm_binary_path
│   ├── 上传到 slot 0
│   └── 验证运行状态
└── Phase 2: 类别模块批量测试
    ├── 每批次 4 个模块 (max slots)
    ├── 上传每个模块到对应槽位
    ├── 等待 3 秒执行
    ├── 收集 slot_proof
    └── 验证: frames>0 && events>0 && errors==0
```

---

## 关键代码路径与文件引用

### 核心函数

| 函数 | 行号 | 职责 |
|------|------|------|
| `leb128_u()` | 35-46 | 无符号 LEB128 编码 |
| `leb128_s()` | 49-60 | 有符号 LEB128 编码 |
| `build_module()` | 107-196 | 构建完整 WASM 二进制 |
| `discover_esp32()` | 291-314 | 子网扫描发现设备 |
| `upload_module()` | 324-340 | HTTP 上传 WASM |
| `run_test_suite()` | 364-543 | 主测试流程 |

### 依赖文件

| 文件 | 路径 | 关系 |
|------|------|------|
| `wasm_runtime.h` | `firmware/esp32-csi-node/main/wasm_runtime.h` | Host API 定义 |
| `wasm_runtime.c` | `firmware/esp32-csi-node/main/wasm_runtime.c` | 运行时实现 |
| `wasm_upload.c` | `firmware/esp32-csi-node/main/wasm_upload.c` | HTTP 端点实现 |
| `rvf_parser.h` | `firmware/esp32-csi-node/main/rvf_parser.h` | RVF 容器格式 |

### 输出文件

```
docs/edge-modules/esp32_test_proof_{timestamp}.json
├── timestamp: ISO 格式时间戳
├── host: ESP32 地址
├── results: 每个模块的详细结果
└── summary: 通过/失败统计
```

---

## 依赖与外部交互

### Python 依赖

| 模块 | 用途 |
|------|------|
| `urllib.request` | HTTP 通信 |
| `socket` | 子网扫描 |
| `struct` | WASM 字节序处理 |
| `json` | 报告序列化 |
| `datetime` | 时间戳生成 |

### 外部系统交互

```
┌─────────────────┐     HTTP      ┌─────────────────┐
│   Test Script   │ ────────────> │   ESP32-S3      │
│  (This File)    │   Port 8032   │  WASM Runtime   │
└─────────────────┘               └─────────────────┘
        │                                 │
        │ 1. Upload WASM                  │ 2. Execute
        │ 3. Query Status <───────────────┘ 4. Return metrics
```

### ESP32 固件依赖

脚本要求 ESP32 运行支持以下功能的固件：
- `CONFIG_WASM_ENABLE=y` (WASM3 运行时启用)
- HTTP 服务器在端口 8032
- 至少 4 个 WASM 槽位 (`WASM_MAX_MODULES`)

---

## 风险、边界与改进建议

### 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 网络超时 | 测试失败 | 默认 10s 上传超时，可配置 |
| 槽位竞争 | 模块覆盖 | 测试前重置槽位 |
| 内存不足 | 上传失败 | 检查 WASM 大小 ≤128KB |
| 固件版本不匹配 | API 不兼容 | 检查 `/wasm/status` 响应格式 |

### 边界条件

1. **模块大小限制**：合成模块 ≤800 字节，但实际 Rust 编译模块可达 128KB
2. **槽位数量**：假设 4 槽位，实际取决于 `CONFIG_WASM_MAX_MODULES`
3. **事件验证**：仅验证事件数量，不验证事件内容正确性
4. **时间精度**：3 秒等待时间可能不足以捕获慢速模块的执行

### 改进建议

1. **增强验证**
   - 添加事件值范围验证
   - 验证事件 ID 与模块声明一致
   - 检查内存使用是否超标

2. **并发优化**
   - 支持并行上传多个模块
   - 异步轮询槽位状态

3. **覆盖率扩展**
   - 添加 `on_init` 和 `on_timer` 导出测试
   - 测试错误处理路径（无效 WASM）
   - 测试预算超支行为

4. **CI 集成**
   - 添加 `--ci-mode` 标志，输出 JUnit XML
   - 支持测试固件自动刷写
   - 集成 QEMU 测试模式

5. **安全加固**
   - 添加固件签名验证
   - 支持 TLS 通信
   - 测试签名验证绕过防护
