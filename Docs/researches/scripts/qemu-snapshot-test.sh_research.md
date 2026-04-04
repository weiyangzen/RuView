# qemu-snapshot-test.sh 研究文档

## 场景与职责

`qemu-snapshot-test.sh` 是 RuView 项目中基于 QEMU 快照的 ESP32-S3 固件测试运行器，实现 **ADR-061 Layer 8** 规范。该脚本通过利用 QEMU 虚拟机快照技术，将重复测试的运行时间从约 15 秒（完整启动）大幅缩短至约 2 秒（快照恢复 + 执行）。

**核心职责：**
- 在 QEMU 中启动 ESP32-S3 固件并创建关键状态快照
- 基于快照快速执行多组测试场景
- 对比快照模式与完整启动模式的性能差异
- 输出测试验证结果和性能统计

---

## 功能点目的

### 1. 快照加速测试
传统测试每次都需要完整启动固件（约 15 秒），该脚本通过在启动后和首帧 CSI 数据后创建快照，实现测试间的快速状态恢复。

### 2. 多阶段测试执行
支持三个预定义测试：
- `test_presence` - 存在检测测试
- `test_fall` - 跌倒检测测试  
- `test_multi_person` - 多人检测测试

### 3. 性能对比分析
自动计算并输出快照模式 vs 传统模式的加速比。

### 4. 测试结果验证
调用 `validate_qemu_output.py` 对测试输出进行自动化验证。

---

## 具体技术实现

### 关键流程

```
┌─────────────────────────────────────────────────────────────┐
│  Phase 1: Boot and Snapshot Creation                        │
│  ─────────────────────────────────                          │
│  1. 启动 QEMU ESP32-S3 模拟器                               │
│  2. 等待固件启动 (检测 app_main/main_task/ESP32-S3 标志)    │
│  3. 创建 post_boot 快照                                     │
│  4. 等待首帧 CSI 数据 (检测 frame/CSI/mock_csi 标志)        │
│  5. 创建 post_first_frame 快照                              │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  Phase 2: Run Tests from Snapshot                           │
│  ────────────────────────────────                           │
│  For each test in [test_presence, test_fall, test_multi]:   │
│   1. 恢复 post_first_frame 快照                             │
│   2. 记录当前日志行数                                       │
│   3. 运行测试 (sleep TIMEOUT_SEC)                           │
│   4. 提取新增日志行到测试专属日志                           │
│   5. 调用 validate_qemu_output.py 验证                      │
│   6. 记录测试结果和耗时                                     │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  Phase 3: Timing Comparison & Summary                       │
│  ───────────────────────────────────                        │
│  - 计算快照模式总耗时和单测试平均耗时                         │
│  - 估算传统模式耗时 (10s boot + 10s frame + timeout)         │
│  - 计算加速比 (speedup = baseline * 100 / snapshot)         │
│  - 输出测试通过/失败统计                                    │
└─────────────────────────────────────────────────────────────┘
```

### 数据结构

**环境变量配置：**
| 变量名 | 默认值 | 说明 |
|--------|--------|------|
| `QEMU_PATH` | `qemu-system-xtensa` | QEMU 可执行文件路径 |
| `QEMU_TIMEOUT` | `10` | 单测试超时时间（秒） |
| `FLASH_IMAGE` | `build/qemu_flash.bin` | 合并后的固件镜像路径 |
| `SKIP_SNAPSHOT` | 未设置 | 设为 `1` 时禁用快照（用于基线计时） |

**退出码定义：**
| 码值 | 含义 | 说明 |
|------|------|------|
| 0 | PASS | 所有检查通过 |
| 1 | WARN | 非关键检查失败 |
| 2 | FAIL | 关键检查失败 |
| 3 | FATAL | 构建错误、崩溃或基础设施故障 |

**关键路径变量：**
```bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"
FIRMWARE_DIR="$PROJECT_ROOT/firmware/esp32-csi-node"
BUILD_DIR="$FIRMWARE_DIR/build"
LOG_DIR="$BUILD_DIR/snapshot-tests"
MONITOR_SOCK="$BUILD_DIR/qemu-monitor.sock"
```

### 协议与命令

**QEMU 启动参数：**
```bash
qemu-system-xtensa \
    -machine esp32s3 \
    -nographic \
    -drive "file=$FLASH_IMAGE,if=mtd,format=raw" \
    -serial "file:$LOG_DIR/qemu_uart.log" \
    -no-reboot \
    -monitor "unix:$MONITOR_SOCK,server,nowait"
```

**QEMU Monitor 命令（通过 socat 发送）：**
- `savevm <name>` - 保存快照
- `loadvm <name>` - 恢复快照

**时间戳获取（跨平台兼容）：**
```bash
now_ms() {
    local ns=$(date +%s%N 2>/dev/null)
    if [[ "$ns" =~ ^[0-9]+$ ]]; then
        echo $(( ns / 1000000 ))  # Linux: 纳秒转毫秒
    else
        perl -MTime::HiRes=time -e 'printf "%d\n", time()*1000'
    fi
}
```

---

## 关键代码路径与文件引用

### 本脚本内部函数

| 函数名 | 行号 | 功能 |
|--------|------|------|
| `usage()` | 25-54 | 显示帮助信息 |
| `cleanup()` | 83-92 | 清理 QEMU 进程和 socket |
| `now_ms()` | 99-109 | 获取毫秒级时间戳 |
| `monitor_cmd()` | 111-120 | 通过 socat 发送 QEMU monitor 命令 |
| `wait_for_pattern()` | 122-136 | 等待日志中出现指定模式 |
| `start_qemu()` | 138-176 | 启动 QEMU 实例 |
| `save_snapshot()` | 178-183 | 保存快照 |
| `restore_snapshot()` | 185-190 | 恢复快照 |

### 依赖的外部脚本

| 脚本路径 | 用途 |
|----------|------|
| `scripts/validate_qemu_output.py` | 验证 QEMU UART 输出（行 308） |

### 依赖的固件构建产物

| 文件路径 | 用途 |
|----------|------|
| `firmware/esp32-csi-node/build/qemu_flash.bin` | 合并后的固件镜像 |

---

## 依赖与外部交互

### 系统依赖

| 依赖 | 用途 | 安装命令 |
|------|------|----------|
| `qemu-system-xtensa` | ESP32-S3 模拟 | `apt install qemu-system-misc` / `brew install qemu` |
| `qemu-img` | 快照磁盘管理 | `apt install qemu-utils` |
| `socat` | QEMU monitor 通信 | `apt install socat` / `brew install socat` |

### 外部调用关系

```
qemu-snapshot-test.sh
    ├── qemu-system-xtensa (启动模拟器)
    ├── socat (发送 monitor 命令)
    └── validate_qemu_output.py (验证输出)
```

### 前置条件

1. 固件必须已通过 `qemu-esp32s3-test.sh` 构建完成
2. `build/qemu_flash.bin` 必须存在
3. 系统必须安装 QEMU、socat 工具

---

## 风险、边界与改进建议

### 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| QEMU monitor socket 未就绪 | 测试失败 | 等待最多 10 秒检查 socket 存在 |
| socat 未安装 | 无法发送 monitor 命令 | 前置检查并输出安装指引 |
| 固件启动超时 | 快照创建失败 | 5 秒启动等待，超时继续执行 |
| 首帧 CSI 检测超时 | post_first_frame 快照可能不完整 | 5 秒等待，超时继续执行 |

### 边界条件

1. **单测试时间精度**：`TIMEOUT_SEC` 为整数秒，无法支持亚秒级精度
2. **日志截断**：使用 `tail -n +$((pre_lines + 1))` 提取新增日志，若日志被轮转会丢失数据
3. **并行执行**：当前实现不支持多实例并行（socket 路径固定）
4. **平台限制**：时间戳获取依赖 Linux `date +%s%N` 或 Perl 回退

### 改进建议

1. **支持更多测试场景**：当前硬编码 3 个测试，建议通过配置文件扩展
2. **并行测试执行**：考虑使用 QEMU 多实例并行运行独立测试
3. **更细粒度计时**：支持毫秒级超时配置
4. **日志轮转处理**：检测日志文件变化，避免数据丢失
5. **快照压缩**：对大内存 VM 考虑压缩快照以节省磁盘
6. **集成 CI**：添加 JUnit XML 输出格式便于 CI 集成
7. **健康检查**：在恢复快照后添加 VM 健康检查，确保状态正确
