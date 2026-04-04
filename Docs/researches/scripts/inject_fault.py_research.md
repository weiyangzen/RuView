# QEMU Fault Injector (ADR-061 Layer 9) 研究文档

## 场景与职责

`inject_fault.py` 是 ADR-061 (QEMU ESP32-S3 Emulation for Firmware Testing) 第 9 层（混沌测试）的核心组件，通过 QEMU Monitor 接口向运行的 ESP32 固件注入各种故障，验证固件的弹性和恢复能力。

**核心职责：**
1. 通过 Unix Domain Socket 连接到 QEMU Monitor
2. 实现 6 种故障注入类型
3. 模拟真实世界的故障场景（WiFi 断开、缓冲区溢出、内存压力等）
4. 支持直接 flash 文件操作（NVS 损坏）
5. 提供可脚本化的故障注入接口

**适用场景：**
- 固件弹性测试（chaos testing）
- 故障恢复机制验证
- 边界条件测试
- 长期稳定性验证

---

## 功能点目的

### 1. 故障类型

| 故障名称 | 注入方法 | 模拟场景 | 预期行为 |
|----------|----------|----------|----------|
| `wifi_kill` | pause/resume VM | WiFi 断开/重连 | 固件尝试重连，CSI 暂停恢复 |
| `ring_flood` | 1000 次 rapid NMI | 高并发 CSI 帧 | 环形缓冲区溢出，优雅丢帧 |
| `heap_exhaust` | probe + 3s pause | 内存压力 | 优雅降级，记录 OOM |
| `timer_starvation` | 500ms pause | FreeRTOS 定时器饥饿 | 帧丢弃，无死锁，恢复 |
| `corrupt_frame` | probe + 1s pause | CSI 帧损坏 | 边缘流水线拒绝，错误计数 |
| `nvs_corrupt` | 直接写 flash 文件 | NVS 分区损坏 | 回退到 Kconfig 默认值 |

### 2. QEMU Monitor 协议

脚本通过 QEMU Machine Protocol (QMP) 的文本模式与 QEMU 通信：

```python
# 连接 Monitor socket
s = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
s.connect(sock_path)

# 发送命令
s.sendall((cmd + "\n").encode("utf-8"))

# 读取响应（以 "(qemu)" 提示符结束）
while True:
    chunk = s.recv(RECV_BUFSIZE)
    if "(qemu)" in chunk:
        break
```

### 3. 故障注入函数签名

```python
FAULT_MAP = {
    "wifi_kill": fault_wifi_kill,           # (socket) -> None
    "ring_flood": fault_ring_flood,         # (socket) -> None
    "heap_exhaust": fault_heap_exhaust,     # (socket, flash_path) -> None
    "timer_starvation": fault_timer_starvation,  # (socket) -> None
    "corrupt_frame": fault_corrupt_frame,   # (socket, flash_path) -> None
    "nvs_corrupt": fault_nvs_corrupt,       # (socket, flash_path) -> None
}
```

---

## 具体技术实现

### WiFi 断开模拟

```python
def fault_wifi_kill(s: socket.socket) -> None:
    """Pause VM for 2s then resume — simulates WiFi disconnect/reconnect."""
    send_cmd(s, "stop")      # QEMU: 暂停 CPU
    time.sleep(2.0)
    send_cmd(s, "cont")      # QEMU: 恢复 CPU
```

**原理**：暂停 VM 导致 UDP 连接超时，模拟 WiFi 断开效果。

### 环形缓冲区压力测试

```python
def fault_ring_flood(s: socket.socket) -> None:
    """Send 1000 rapid NMI injections to stress the ring buffer."""
    for i in range(1000):
        s.sendall(b"nmi\n")   # 触发非屏蔽中断
    # 消耗所有响应
    s.settimeout(1.0)
    while True:
        chunk = s.recv(RECV_BUFSIZE)
        if not chunk: break
```

**原理**：NMI 触发 mock CSI 处理程序，模拟高并发 CSI 帧。

### NVS 损坏注入

```python
def fault_nvs_corrupt(s: socket.socket, flash_path: str = None) -> None:
    """Write garbage to the NVS flash region on disk."""
    if flash_path and os.path.isfile(flash_path):
        nvs_offset = 0x9000
        garbage = bytes(random.randint(0, 255) for _ in range(16))
        with open(flash_path, "r+b") as f:
            f.seek(nvs_offset)
            f.write(garbage)
```

**原理**：直接修改 flash 镜像文件，绕过 QEMU 模拟。

### 内存压力模拟

```python
def fault_heap_exhaust(s: socket.socket, flash_path: str = None) -> None:
    """Simulate memory pressure by pausing VM."""
    heap_base = 0x3FC88000
    # 探测堆区域
    resp = send_cmd(s, f"xp /4xw 0x{heap_base:08x}")
    # 暂停 3s 触发看门狗/堆检查
    send_cmd(s, "stop")
    time.sleep(3.0)
    send_cmd(s, "cont")
```

**注意**：实际的堆损坏需要 GDB stub (`-gdb tcp::1234`)。

---

## 关键代码路径与文件引用

### 核心函数

| 函数 | 行号 | 职责 |
|------|------|------|
| `connect_monitor()` | 35-58 | 连接 QEMU Monitor socket |
| `send_cmd()` | 61-84 | 发送命令并接收响应 |
| `fault_wifi_kill()` | 87-94 | WiFi 断开模拟 |
| `fault_ring_flood()` | 97-126 | 环形缓冲区压力测试 |
| `fault_heap_exhaust()` | 128-146 | 内存压力模拟 |
| `fault_timer_starvation()` | 148-155 | 定时器饥饿模拟 |
| `fault_corrupt_frame()` | 157-175 | CSI 帧损坏模拟 |
| `fault_nvs_corrupt()` | 177-198 | NVS 分区损坏注入 |
| `main()` | 211-258 | CLI 入口 |

### 常量定义

| 常量 | 值 | 用途 |
|------|-----|------|
| `CMD_TIMEOUT` | 5.0 | 命令超时（秒） |
| `RECV_BUFSIZE` | 4096 | 接收缓冲区大小 |
| `nvs_offset` | 0x9000 | NVS 分区偏移 |
| `heap_base` | 0x3FC88000 | ESP32-S3 堆基址 |
| `frame_buf_addr` | 0x3FCA0000 | CSI 帧缓冲区地址 |

### 依赖文件

| 文件 | 路径 | 关系 |
|------|------|------|
| ADR-061 | `docs/adr/ADR-061-qemu-esp32s3-firmware-testing.md` | 混沌测试规范 |
| QEMU 测试脚本 | `scripts/qemu-chaos-test.sh` | 调用方 |
| 健康检查 | `scripts/check_health.py` | 配套验证工具 |

### 相关脚本

| 脚本 | 功能 |
|------|------|
| `qemu-chaos-test.sh` | 混沌测试编排 |
| `check_health.py` | 故障后健康检查 |
| `qemu-esp32s3-test.sh` | 基础 QEMU 测试 |

---

## 依赖与外部交互

### Python 依赖

| 模块 | 用途 |
|------|------|
| `argparse` | CLI 参数解析 |
| `socket` | Unix Domain Socket 通信 |
| `random` | 生成随机损坏数据 |
| `time` | 延迟注入 |
| `inspect` | 函数签名检查 |

### QEMU Monitor 命令

| 命令 | 功能 | 使用场景 |
|------|------|----------|
| `stop` | 暂停 VM | wifi_kill, heap_exhaust |
| `cont` | 恢复 VM | wifi_kill, heap_exhaust |
| `nmi` | 触发 NMI | ring_flood |
| `xp` | 检查内存 | heap_exhaust, corrupt_frame |

### 外部系统交互

```
┌─────────────────┐     Unix Socket     ┌─────────────────┐
│  inject_fault   │ ──────────────────> │  QEMU Monitor   │
│    (Python)     │  /path/to/qemu.sock │   (QMP Text)    │
└─────────────────┘                     └─────────────────┘
        │                                        │
        │ --flash /path/to/flash.bin             │ stop/cont/nmi/xp
        ▼                                        ▼
┌─────────────────┐                     ┌─────────────────┐
│   Flash Image   │                     │  ESP32-S3       │
│   (Raw Binary)  │                     │  Emulation      │
└─────────────────┘                     └─────────────────┘
```

---

## 风险、边界与改进建议

### 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| Socket 连接失败 | 无法注入故障 | 清晰的错误退出码 (2) |
| 连接丢失 | 部分故障注入 | 捕获 BrokenPipeError |
| Flash 文件未提供 | NVS 损坏失败 | 回退到只读探测 |
| QEMU 未就绪 | 命令无响应 | 5 秒超时 |

### 边界条件

1. **Ring Flood 限制**：实际发送可能少于 1000 次（连接丢失时停止）
2. **NVS 偏移固定**：硬编码 0x9000，需与分区表匹配
3. **内存地址**：堆基址和帧缓冲区地址针对 ESP32-S3
4. **QEMU 版本**：需要支持 monitor socket 的 QEMU 版本

### 改进建议

1. **故障类型扩展**
   - 添加 CPU 负载注入（忙循环）
   - 实现看门狗超时触发
   - 添加中断风暴模拟
   - 支持多故障组合注入

2. **精确控制**
   - 支持 GDB stub 进行精确内存操作
   - 添加故障注入时间戳记录
   - 实现故障序列编排

3. **可观测性**
   - 集成固件日志解析
   - 添加故障影响指标收集
   - 生成故障注入报告

4. **自动化集成**
   - 支持故障注入场景定义文件（YAML）
   - 集成到 CI/CD 流水线
   - 添加故障恢复时间测量

5. **安全加固**
   - 添加故障注入授权检查
   - 实现故障注入审计日志
   - 支持只读模式（不实际注入）

6. **多平台支持**
   - 支持其他 ESP32 型号（C3, S2 等）
   - 适配不同内存布局
   - 支持其他模拟器（Renode）
