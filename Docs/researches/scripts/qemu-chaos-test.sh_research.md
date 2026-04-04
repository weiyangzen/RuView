# qemu-chaos-test.sh 深度研究文档

## 文件信息
- **路径**: `scripts/qemu-chaos-test.sh`
- **大小**: 14,784 bytes
- **类型**: Bash 测试框架
- **关联 ADR**: ADR-061 (Layer 9 - Chaos Testing)

---

## 一、场景与职责

### 1.1 应用场景
`qemu-chaos-test.sh` 是 **QEMU 混沌测试/故障注入框架**，用于验证 ESP32-S3 固件在异常情况下的恢复能力和稳定性。这是 ADR-061 架构中的 Layer 9 测试层。

**核心应用场景包括：**
- **故障恢复测试**: 验证固件在故障后的自恢复能力
- **压力测试**: 测试固件在极端负载下的表现
- **稳定性验证**: 确保固件在长期运行中不会崩溃
- **CI/CD 集成**: 自动化混沌测试作为发布门禁

### 1.2 系统职责
1. **QEMU 环境启动**: 启动 ESP32-S3 QEMU 模拟器
2. **故障注入**: 通过 QEMU monitor 注入 6 种故障类型
3. **健康检查**: 每次故障后验证固件状态
4. **结果汇总**: 生成测试报告和退出码

---

## 二、功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 关键函数 |
|---------|------|---------|
| **QEMU 启动** | 启动带 monitor socket 的 QEMU | 内联代码 |
| **故障注入** | 模拟各种故障场景 | `inject_*` 函数族 |
| **健康检查** | 验证故障后固件状态 | `check_health.py` |
| **结果报告** | 汇总测试结果 | 内联代码 |

### 2.2 故障类型定义

| 故障名称 | 类型 | 目的 |
|---------|------|------|
| `wifi_kill` | 网络中断 | 暂停/恢复 VM 模拟 WiFi 重连 |
| `ring_flood` | 缓冲区压力 | 注入 1000 个快速帧测试环形缓冲区 |
| `heap_exhaust` | 内存压力 | 模拟堆内存不足场景 |
| `timer_starvation` | 定时器饥饿 | 暂停 VM 500ms 测试看门狗恢复 |
| `corrupt_frame` | 数据损坏 | 注入损坏的 CSI 帧测试解析容错 |
| `nvs_corrupt` | 存储损坏 | 写入垃圾数据到 NVS 分区测试恢复 |

---

## 三、具体技术实现

### 3.1 QEMU 启动配置

```bash
QEMU_ARGS=(
    -machine esp32s3          # ESP32-S3 机器类型
    -nographic                # 无图形界面
    -drive "file=$FLASH_IMAGE,if=mtd,format=raw"  # Flash 镜像
    -serial "file:$UART_LOG"  # UART 输出到文件
    -no-reboot                # 崩溃时不自动重启
    -monitor "unix:$MONITOR_SOCK,server,nowait"  # Monitor socket
)

"$QEMU_BIN" "${QEMU_ARGS[@]}" &
QEMU_PID=$!
```

### 3.2 Monitor Socket 通信

```bash
monitor_cmd() {
    local cmd="$1"
    local timeout="${2:-5}"
    echo "$cmd" | socat - "UNIX-CONNECT:$MONITOR_SOCK,connect-timeout=$timeout" 2>/dev/null
}

# 使用示例
monitor_cmd "stop"   # 暂停 VM
monitor_cmd "cont"   # 恢复 VM
monitor_cmd "nmi"    # 触发非屏蔽中断
```

### 3.3 故障注入实现

#### 3.3.1 WiFi 断开模拟
```bash
inject_wifi_kill() {
    echo "  [inject] Pausing VM for 2s..."
    monitor_cmd "stop"
    sleep 2
    echo "  [inject] Resuming VM..."
    monitor_cmd "cont"
}
```

#### 3.3.2 环形缓冲区压力测试
```bash
inject_ring_flood() {
    echo "  [inject] Flooding ring buffer with 1000 rapid frames..."
    python3 "$SCRIPT_DIR/inject_fault.py" \
        --socket "$MONITOR_SOCK" \
        --fault ring_flood
}
```

#### 3.3.3 NVS 损坏注入
```bash
inject_nvs_corrupt() {
    echo "  [inject] Corrupting NVS flash region..."
    python3 "$SCRIPT_DIR/inject_fault.py" \
        --socket "$MONITOR_SOCK" \
        --fault nvs_corrupt \
        --flash "$FLASH_IMAGE"
}
```

### 3.4 健康检查流程

```bash
# 记录故障前日志行数
pre_lines=$(log_line_count)

# 注入故障
inject_$fault

# 等待恢复
sleep "$FAULT_WAIT"

# 提取故障后日志
post_lines=$(log_line_count)
new_lines=$((post_lines - pre_lines))
tail -n "$new_lines" "$UART_LOG" > "$fault_log"

# 运行健康检查
python3 "$SCRIPT_DIR/check_health.py" \
    --log "$fault_log" \
    --after-fault "$fault" || fault_exit=$?
```

### 3.5 退出码定义

```bash
# 退出码语义 (与 check_health.py 一致)
# 0 = PASS    - 所有检查通过
# 1 = WARN    - 非关键检查失败
# 2 = FAIL    - 关键检查失败
# 3 = FATAL   - 构建错误、崩溃或基础设施故障

MAX_EXIT=0
# ... 故障循环 ...
if [ "$fault_exit" -gt "$MAX_EXIT" ]; then
    MAX_EXIT=$fault_exit
fi

exit "$MAX_EXIT"
```

---

## 四、关键代码路径与文件引用

### 4.1 代码结构

```
qemu-chaos-test.sh
├── Help 函数 (usage)
├── 常量定义 (FAULTS 数组, 路径)
├── Cleanup 陷阱 (trap)
├── Helper 函数
│   ├── monitor_cmd() - Monitor 通信
│   ├── log_line_count() - 日志行数
│   └── wait_for_boot() - 启动等待
├── 故障注入函数
│   ├── inject_wifi_kill()
│   ├── inject_ring_flood()
│   ├── inject_heap_exhaust()
│   ├── inject_timer_starvation()
│   ├── inject_corrupt_frame()
│   └── inject_nvs_corrupt()
├── 前置检查 (依赖检查)
├── QEMU 启动
├── 故障注入循环
│   ├── 检查 QEMU 存活
│   ├── 注入故障
│   ├── 等待恢复
│   ├── 提取日志
│   └── 健康检查
└── 结果汇总
```

### 4.2 外部依赖

| 依赖 | 用途 | 安装方式 |
|-----|------|---------|
| `qemu-system-xtensa` | ESP32-S3 模拟器 | 源码编译或包管理器 |
| `socat` | Unix socket 通信 | `apt install socat` |
| `python3` | 故障注入和健康检查 | 系统内置 |
| `inject_fault.py` | 高级故障注入 | 项目脚本 |
| `check_health.py` | 健康状态验证 | 项目脚本 |

### 4.3 相关文件

| 文件 | 关系 | 说明 |
|-----|------|------|
| `scripts/inject_fault.py` | 调用 | 高级故障注入实现 |
| `scripts/check_health.py` | 调用 | 健康检查实现 |
| `firmware/esp32-csi-node/build/qemu_flash.bin` | 输入 | QEMU Flash 镜像 |
| `firmware/esp32-csi-node/build/chaos-tests/` | 输出 | 测试日志目录 |
| `docs/adr/ADR-061-qemu-testing.md` | 架构文档 | Layer 9 规范 |

---

## 五、依赖与外部交互

### 5.1 命令行接口

```bash
# 基础用法
./qemu-chaos-test.sh

# 自定义超时
QEMU_TIMEOUT=30 FAULT_WAIT=10 ./qemu-chaos-test.sh

# 指定 Flash 镜像
FLASH_IMAGE=/path/to/image.bin ./qemu-chaos-test.sh

# 显示帮助
./qemu-chaos-test.sh --help
```

### 5.2 环境变量

| 变量 | 默认值 | 说明 |
|-----|-------|------|
| `QEMU_PATH` | `qemu-system-xtensa` | QEMU 二进制路径 |
| `QEMU_TIMEOUT` | 15 | 启动超时（秒） |
| `FLASH_IMAGE` | `build/qemu_flash.bin` | Flash 镜像路径 |
| `FAULT_WAIT` | 5 | 故障后等待时间（秒） |

### 5.3 与辅助脚本的交互

```
┌─────────────────────────────────────────────────────────────┐
│                    qemu-chaos-test.sh                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────┐         ┌─────────────┐                   │
│  │   QEMU      │<------->│   Monitor   │                   │
│  │  (ESP32-S3) │  socket │   Socket    │                   │
│  └──────┬──────┘         └──────┬──────┘                   │
│         │                       │                           │
│         │ UART                  │ commands                  │
│         ▼                       ▼                           │
│  ┌─────────────┐         ┌─────────────┐                   │
│  │  UART Log   │         │ inject_fault│                   │
│  │   File      │         │    .py      │                   │
│  └──────┬──────┘         └─────────────┘                   │
│         │                                                   │
│         ▼                                                   │
│  ┌─────────────┐                                            │
│  │ check_health│                                            │
│  │    .py      │                                            │
│  └─────────────┘                                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 测试覆盖风险
| 风险 | 描述 | 影响 |
|-----|------|------|
| **模拟局限** | QEMU 无法完全模拟硬件行为 | 某些故障可能无法真实反映 |
| **时序差异** | QEMU 执行速度与实际硬件不同 | 时序相关测试可能不准确 |
| **NMI 模拟** | ring_flood 使用 NMI 替代真实 CSI | 测试路径可能与实际不同 |

#### 6.1.2 基础设施风险
| 风险 | 描述 | 缓解措施 |
|-----|------|---------|
| **QEMU 崩溃** | 故障注入导致 QEMU 崩溃 | 监控进程状态 |
| **Socket 丢失** | Monitor socket 连接失败 | 超时重试 |
| **日志丢失** | 日志文件写入失败 | 检查文件系统 |

### 6.2 边界条件

```bash
# 超时边界
BOOT_TIMEOUT=15      # 最小启动等待
FAULT_WAIT=5         # 故障后恢复等待
CMD_TIMEOUT=5        # Monitor 命令超时

# 故障序列
FAULTS=("wifi_kill" "ring_flood" "heap_exhaust" 
        "timer_starvation" "corrupt_frame" "nvs_corrupt")

# 日志处理
new_lines=$((post_lines - pre_lines))
if [ "$new_lines" -gt 0 ]; then
    tail -n "$new_lines" "$UART_LOG" > "$fault_log"
else
    tail -n 50 "$UART_LOG" > "$fault_log"  # 保底 50 行
fi
```

### 6.3 改进建议

#### 6.3.1 故障类型扩展
1. **时钟漂移**: 模拟晶振漂移对定时的影响
2. **电压跌落**: 模拟电源不稳定
3. **Flash 磨损**: 模拟 Flash 坏块
4. **温度变化**: 模拟温度对射频的影响

#### 6.3.2 测试框架增强
```bash
# 建议: 可配置故障序列
CHAOS_PROFILE=network ./qemu-chaos-test.sh  # 仅网络故障
CHAOS_PROFILE=memory ./qemu-chaos-test.sh   # 仅内存故障
CHAOS_PROFILE=full ./qemu-chaos-test.sh     # 全部故障

# 建议: 随机故障注入
RANDOM_FAULTS=5 ./qemu-chaos-test.sh  # 随机 5 个故障

# 建议: 故障强度调节
FAULT_INTENSITY=high ./qemu-chaos-test.sh
```

#### 6.3.3 报告改进
1. **JUnit XML**: 生成 CI 友好的测试报告
2. **趋势分析**: 对比历史测试结果
3. **覆盖率报告**: 统计故障路径覆盖率
4. **可视化**: 生成故障时间线图

### 6.4 测试建议

```bash
# 基础混沌测试
./qemu-chaos-test.sh

# 延长恢复等待
FAULT_WAIT=10 ./qemu-chaos-test.sh

# 自定义 QEMU 路径
QEMU_PATH=/opt/qemu/bin/qemu-system-xtensa ./qemu-chaos-test.sh

# 检查退出码
echo "Exit code: $?"
# 0=PASS, 1=WARN, 2=FAIL, 3=FATAL
```

---

## 七、调用关系图

```
┌─────────────────────────────────────────────────────────────┐
│                   qemu-chaos-test.sh                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              前置检查                                 │   │
│  │  - qemu-system-xtensa                               │   │
│  │  - socat                                            │   │
│  │  - python3                                          │   │
│  │  - flash image                                      │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              启动 QEMU                               │   │
│  │  -machine esp32s3                                   │   │
│  │  -monitor unix:$MONITOR_SOCK                        │   │
│  │  -serial file:$UART_LOG                             │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              故障注入循环 (6 种故障)                  │   │
│  │                                                      │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐            │   │
│  │  │wifi_kill │ │ring_flood│ │heap_     │            │   │
│  │  │          │ │          │ │ exhaust  │            │   │
│  │  └──────────┘ └──────────┘ └──────────┘            │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐            │   │
│  │  │timer_    │ │corrupt_  │ │nvs_      │            │   │
│  │  │starvation│ │ frame    │ │corrupt   │            │   │
│  │  └──────────┘ └──────────┘ └──────────┘            │   │
│  │                                                      │   │
│  │  每种故障:                                           │   │
│  │  1. 记录日志位置                                     │   │
│  │  2. 注入故障 (monitor / inject_fault.py)            │   │
│  │  3. 等待恢复 (FAULT_WAIT)                           │   │
│  │  4. 提取日志片段                                    │   │
│  │  5. 健康检查 (check_health.py)                      │   │
│  │                                                      │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              结果汇总                                │   │
│  │  - PASS / DEGRADED / FAIL 统计                      │   │
│  │  - 退出码 (0/1/2/3)                                 │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 八、总结

`qemu-chaos-test.sh` 是 RuView 项目中混沌测试的核心工具，实现了：

1. **6 种故障注入**: 覆盖网络、内存、定时器、数据、存储等多个维度
2. **自动化健康检查**: 每次故障后验证固件恢复能力
3. **标准化退出码**: 便于 CI/CD 集成和结果判定
4. **可扩展架构**: 易于添加新的故障类型

该脚本是 ADR-061 Layer 9 测试规范的具体实现，与 `inject_fault.py` 和 `check_health.py` 紧密配合，构成了完整的混沌测试解决方案。
