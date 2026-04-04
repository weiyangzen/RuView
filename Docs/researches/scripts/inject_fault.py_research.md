# QEMU Fault Injector 研究文档

## 文件信息
- **路径**: `scripts/inject_fault.py`
- **大小**: 9,179 bytes
- **类型**: Python 故障注入工具
- **关联 ADR**: ADR-061 (QEMU ESP32-S3 Firmware Testing) Layer 9

---

## 1. 场景与职责

### 1.1 使用场景

`inject_fault.py` 是一个 QEMU 故障注入工具，用于在模拟环境中测试 ESP32 固件的容错能力。主要应用场景：

1. **混沌工程测试**: 模拟各种故障场景验证系统弹性
2. **固件鲁棒性验证**: 测试固件在异常情况下的行为
3. **边界条件测试**: 验证极端情况下的错误处理
4. **回归测试**: 确保修复的漏洞不会重现
5. **安全测试**: 模拟攻击向量（如 NVS 损坏）

### 1.2 核心职责

- 通过 QEMU Monitor Unix Domain Socket 连接
- 注入 6 种预定义故障类型
- 支持直接闪存文件操作（NVS 损坏）
- 提供详细的故障注入日志
- 与 `qemu-chaos-test.sh` 集成使用

---

## 2. 功能点目的

### 2.1 故障类型定义

| 故障名 | 描述 | 实现方式 | 测试目标 |
|--------|------|----------|----------|
| `wifi_kill` | WiFi 断连模拟 | VM 暂停 2 秒后恢复 | 连接恢复逻辑 |
| `ring_flood` | 环形缓冲区压力 | 1000 次快速 NMI 注入 | 缓冲区溢出处理 |
| `heap_exhaust` | 堆内存压力 | 探测堆区域 + 3 秒暂停 | 内存管理/看门狗 |
| `timer_starvation` | 定时器饥饿 | VM 暂停 500 毫秒 | FreeRTOS 定时器恢复 |
| `corrupt_frame` | CSI 帧损坏模拟 | 探测帧缓冲区 + 1 秒暂停 | 帧处理鲁棒性 |
| `nvs_corrupt` | NVS 分区损坏 | 直接写入随机字节到闪存 | 配置恢复/默认值 |

### 2.2 故障注入层次

```
Layer 1-8: 正常功能测试
Layer 9:   故障注入（本脚本）
Layer 10:  混沌测试编排（qemu-chaos-test.sh）
```

### 2.3 内存区域定义

```python
# ESP32-S3 内存映射（用于探测）
HEAP_BASE = 0x3FC88000        # 堆起始地址
FRAME_BUF_ADDR = 0x3FCA0000   # CSI 帧缓冲区
NVS_FLASH_OFFSET = 0x3C009000 # NVS 闪存区域（QEMU 内存视图）
NVS_FILE_OFFSET = 0x9000      # NVS 在闪存文件中的偏移
```

---

## 3. 具体技术实现

### 3.1 QEMU Monitor 协议

```python
# Unix Domain Socket 连接
s = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
s.connect("/path/to/qemu.sock")

# 命令格式（文本协议）
s.sendall(b"stop\n")      # 暂停 VM
s.sendall(b"cont\n")      # 恢复 VM
s.sendall(b"nmi\n")       # 触发非屏蔽中断

# 内存探测
s.sendall(b"xp /4xw 0x3FC88000\n")  # 检查 4 个 32 位字
```

### 3.2 故障实现细节

#### wifi_kill
```python
def fault_wifi_kill(s):
    send_cmd(s, "stop")    # 暂停 VM
    time.sleep(2.0)        # 等待 2 秒
    send_cmd(s, "cont")    # 恢复 VM
```

#### ring_flood
```python
def fault_ring_flood(s):
    for i in range(1000):
        s.sendall(b"nmi\n")  # 快速触发 NMI
    # 消耗响应缓冲区
```

#### nvs_corrupt
```python
def fault_nvs_corrupt(s, flash_path):
    if flash_path:
        garbage = bytes(random.randint(0, 255) for _ in range(16))
        with open(flash_path, "r+b") as f:
            f.seek(0x9000)   # NVS 分区偏移
            f.write(garbage)  # 写入随机数据
```

### 3.3 响应处理

```python
def send_cmd(s, cmd):
    s.sendall((cmd + "\n").encode())
    
    # 读取直到 QEMU 提示符
    response = ""
    while True:
        chunk = s.recv(4096).decode()
        response += chunk
        if "(qemu)" in chunk:  # QEMU monitor 提示符
            break
    return response
```

---

## 4. 关键代码路径与文件引用

### 4.1 脚本内部结构

```
inject_fault.py
├── 常量定义 (lines 28-32)
│   ├── CMD_TIMEOUT = 5.0
│   └── RECV_BUFSIZE = 4096
├── connect_monitor() (lines 35-58)
│   └── Unix socket 连接
├── send_cmd() (lines 61-84)
│   └── QEMU 命令发送和响应读取
├── 故障函数 (lines 87-198)
│   ├── fault_wifi_kill()
│   ├── fault_ring_flood()
│   ├── fault_heap_exhaust()
│   ├── fault_timer_starvation()
│   ├── fault_corrupt_frame()
│   └── fault_nvs_corrupt()
├── FAULT_MAP (lines 201-208)
│   └── 故障名到函数的映射
└── main() (lines 211-258)
    ├── 参数解析
    ├── 连接 QEMU
    ├── 注入故障
    └── 清理
```

### 4.2 依赖的外部文件

| 文件 | 用途 |
|------|------|
| `firmware/esp32-csi-node/main/mock_csi.c` | NMI 处理的 CSI 模拟 |
| `firmware/esp32-csi-node/main/nvs_config.c` | NVS 配置读取逻辑 |
| QEMU 闪存镜像 | NVS 损坏的目标文件 |

### 4.3 调用方

```
qemu-chaos-test.sh (ADR-061 Layer 10)
    └── inject_fault.py --socket /tmp/qemu.sock --fault wifi_kill
        └── 注入故障到运行中的 QEMU 实例
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

```python
import argparse   # CLI 参数
import os         # 文件操作
import random     # 随机数据生成
import socket     # Unix socket
import sys        # 系统退出
import time       # 延时
import inspect    # 函数签名检查
```

### 5.2 QEMU 依赖

| 组件 | 要求 | 用途 |
|------|------|------|
| QEMU Monitor | `-monitor unix:/path/to/qemu.sock,server,nowait` | 控制接口 |
| NMI 支持 | 必须 | ring_flood 故障 |
| GDB stub (可选) | `-gdb tcp::1234` | 高级内存操作 |

### 5.3 故障注入架构

```
┌─────────────────┐
│ qemu-chaos-test │  (测试编排)
└────────┬────────┘
         │ 调用
         ▼
┌─────────────────┐
│ inject_fault.py │  (故障注入)
└────────┬────────┘
         │ Unix Socket
         ▼
┌─────────────────┐
│  QEMU Monitor   │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌───────┐  ┌────────┐
│  VM   │  │ Flash  │
│ Control│  │  File  │
└───────┘  └────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| QEMU 未运行 | 连接失败 | 清晰的错误消息 |
| Socket 路径错误 | 连接失败 | 参数验证 |
| 权限不足 | 闪存文件写入失败 | 文件权限检查 |
| VM 状态不一致 | 故障注入失败 | 超时处理 |

### 6.2 边界条件

1. **连接超时**: 默认 5 秒
2. **ring_flood 命令数**: 固定 1000 次
3. **暂停时长**:
   - wifi_kill: 2 秒
   - heap_exhaust: 3 秒
   - timer_starvation: 0.5 秒
   - corrupt_frame: 1 秒
4. **NVS 损坏大小**: 16 字节随机数据

### 6.3 限制

1. **内存写入限制**: 大多数故障仅通过暂停模拟，实际内存写入需要 GDB stub
2. **单故障注入**: 每次调用仅注入一种故障
3. **无自动恢复验证**: 不检查固件是否正确恢复
4. **闪存路径依赖**: NVS 损坏需要知道闪存文件路径

### 6.4 改进建议

1. **组合故障**:
   ```python
   # 支持故障序列
   --fault-sequence wifi_kill,timer_starvation,nvs_corrupt
   ```

2. **随机故障**:
   ```python
   # 随机选择故障类型和参数
   --fault random --random-count 10
   ```

3. **自动恢复检测**:
   ```python
   # 添加恢复验证
   --verify-recovery --recovery-timeout 30
   ```

4. **内存操作增强**:
   ```python
   # 集成 GDB 进行真实内存操作
   --gdb-port 1234 --fault heap_corrupt --address 0x3FC88000
   ```

5. **日志增强**:
   ```python
   # 结构化日志输出
   --json-output fault_injection.json
   ```

6. **压力测试模式**:
   ```python
   # 连续注入故障
   --stress-mode --duration 300 --interval 5
   ```

7. **固件响应检测**:
   ```python
   # 通过串口检测固件响应
   --serial-log /tmp/esp32.log --expect "WiFi reconnected"
   ```

8. **快照支持**:
   ```python
   # 注入前创建快照，失败后恢复
   --snapshot-before --snapshot-name pre_fault
   ```

### 6.5 使用示例

```bash
# WiFi 断连模拟
python3 scripts/inject_fault.py \
    --socket /tmp/qemu.sock \
    --fault wifi_kill

# 环形缓冲区压力测试
python3 scripts/inject_fault.py \
    --socket /tmp/qemu.sock \
    --fault ring_flood

# NVS 损坏（需要闪存文件路径）
python3 scripts/inject_fault.py \
    --socket /tmp/qemu.sock \
    --fault nvs_corrupt \
    --flash build/flash_image.bin

# 定时器饥饿测试
python3 scripts/inject_fault.py \
    --socket /tmp/qemu.sock \
    --fault timer_starvation \
    --timeout 10.0
```

---

## 附录: 故障注入测试矩阵

| 故障 | 固件组件 | 预期行为 | 验证方法 |
|------|----------|----------|----------|
| wifi_kill | WiFi 管理器 | 重新连接 | 检查连接状态日志 |
| ring_flood | CSI 环形缓冲区 | 不溢出/正确处理 | 检查帧处理计数 |
| heap_exhaust | 内存分配器 | 优雅降级/重启 | 检查错误日志 |
| timer_starvation | FreeRTOS | 定时器恢复 | 检查任务调度 |
| corrupt_frame | CSI 处理器 | 丢弃损坏帧 | 检查错误计数 |
| nvs_corrupt | 配置管理器 | 使用默认值 | 检查配置回退 |

---

## 附录: QEMU 启动参数

```bash
# 启用 Monitor socket 的 QEMU 启动命令
qemu-system-xtensa \
    -machine esp32s3 \
    -drive file=build/firmware.bin,if=mtd,format=raw \
    -drive file=build/nvs.bin,if=mtd,format=raw,offset=0x9000 \
    -serial mon:stdio \
    -monitor unix:/tmp/qemu.sock,server,nowait \
    -gdb tcp::1234  # 可选，用于高级内存操作
```
