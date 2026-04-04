# qemu-mesh-test.sh 深度研究文档

## 文件信息
- **路径**: `scripts/qemu-mesh-test.sh`
- **大小**: 13,917 bytes
- **类型**: Bash 测试脚本
- **关联 ADR**: ADR-061 (Layer 3 - Multi-Node Mesh)

---

## 一、场景与职责

### 1.1 应用场景
`qemu-mesh-test.sh` 是 **QEMU 多节点网格模拟测试脚本**，用于在虚拟环境中测试 ESP32-S3 CSI 节点的网格网络功能。这是 ADR-061 架构中的 Layer 3 测试层。

**核心应用场景包括：**
- **网格协议验证**: 测试多节点间的 TDM (时分复用) 协调
- **数据聚合测试**: 验证 Rust 聚合器对多节点数据的处理
- **网络拓扑测试**: 测试不同节点数量下的网络行为
- **CI/CD 集成**: 自动化网格功能回归测试

### 1.2 系统职责
1. **多节点配置**: 为每个节点生成独立的 NVS 配置
2. **网络拓扑**: 创建 Linux bridge 和 TAP 接口连接节点
3. **聚合器启动**: 启动 Rust 聚合器收集所有节点数据
4. **QEMU 集群**: 启动多个 QEMU 实例模拟节点集群
5. **结果验证**: 验证网格测试结果的正确性

---

## 二、功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 关键实现 |
|---------|------|---------|
| **固件构建** | 构建支持网格的固件 | `idf.py build` |
| **NVS 生成** | 为每个节点生成配置 | `provision.py --dry-run` |
| **网络设置** | 创建 bridge 和 TAP | `ip link`, `ip tuntap` |
| **聚合器启动** | 启动数据收集服务 | `cargo run --bin aggregator` |
| **节点启动** | 启动多个 QEMU 实例 | `qemu-system-xtensa` |
| **结果验证** | 验证测试输出 | `validate_mesh_test.py` |

### 2.2 节点配置参数

每个节点有独立的配置：
| 参数 | 说明 | 示例 |
|-----|------|------|
| `node_id` | 节点标识 | 0, 1, 2, ... |
| `tdm_slot` | TDM 时隙 | 与 node_id 相同 |
| `tdm_total` | 总节点数 | N |
| `target_ip` | 聚合器 IP | 10.0.0.1 |
| `target_port` | 聚合器端口 | 5005 |

---

## 三、具体技术实现

### 3.1 网络拓扑架构

```
┌─────────────────────────────────────────────────────────────┐
│                      Linux Bridge                            │
│                      (qemu-br0)                              │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐       ┌─────────┐   │
│  │  tap0   │  │  tap1   │  │  tap2   │  ...  │ tapN-1  │   │
│  └───┬─────┘  └────┬────┘  └────┬────┘       └────┬────┘   │
│      │             │            │                 │         │
└──────┼─────────────┼────────────┼─────────────────┼─────────┘
       │             │            │                 │
  ┌────┴────┐  ┌────┴────┐ ┌────┴────┐       ┌────┴────┐
  │ QEMU    │  │ QEMU    │ │ QEMU    │       │ QEMU    │
  │ Node 0  │  │ Node 1  │ │ Node 2  │  ...  │ Node N-1│
  │(ESP32-S3)│  │(ESP32-S3)│ │(ESP32-S3)│       │(ESP32-S3)│
  └────┬────┘  └────┬────┘ └────┬────┘       └────┬────┘
       │            │           │                 │
       └────────────┴───────────┴─────────────────┘
                         UDP CSI Frames
                              │
                              ▼
                    ┌─────────────────┐
                    │ Rust Aggregator │
                    │  0.0.0.0:5005   │
                    └─────────────────┘
```

### 3.2 Bridge 和 TAP 创建

```bash
# 创建 bridge
ip link add name "$BRIDGE" type bridge
ip addr add "$BRIDGE_IP" dev "$BRIDGE"
ip link set "$BRIDGE" up

# 为每个节点创建 TAP 并附加到 bridge
for i in $(seq 0 $((N_NODES - 1))); do
    TAP="tap${i}"
    ip tuntap add dev "$TAP" mode tap
    ip link set "$TAP" master "$BRIDGE"
    ip link set "$TAP" up
done
```

### 3.3 节点 Flash 镜像生成

```bash
for i in $(seq 0 $((N_NODES - 1))); do
    NVS_BIN="$BUILD_DIR/nvs_node${i}.bin"
    NODE_FLASH="$BUILD_DIR/qemu_flash_node${i}.bin"

    # 生成 NVS 配置
    python3 "$PROVISION_SCRIPT" \
        --port /dev/null \
        --dry-run \
        --node-id "$i" \
        --tdm-slot "$i" \
        --tdm-total "$N_NODES" \
        --target-ip "$AGG_IP" \
        --target-port "$AGG_PORT"

    # 移动生成的 NVS 文件
    mv "nvs_provision.bin" "$NVS_BIN"

    # 复制基础镜像并注入 NVS
    cp "$FLASH_IMAGE_BASE" "$NODE_FLASH"
    dd if="$NVS_BIN" of="$NODE_FLASH" \
        bs=1 seek=$((0x9000)) conv=notrunc 2>/dev/null
done
```

### 3.4 聚合器启动

```bash
# 启动 Rust 聚合器
cargo run --manifest-path "$RUST_DIR/Cargo.toml" \
    -p wifi-densepose-hardware --bin aggregator -- \
    --listen "0.0.0.0:$AGG_PORT" \
    --expect-nodes "$N_NODES" \
    --output "$RESULTS_FILE" \
    > "$BUILD_DIR/aggregator.log" 2>&1 &
AGG_PID=$!

# 检查启动状态
sleep 1
if ! kill -0 "$AGG_PID" 2>/dev/null; then
    echo "ERROR: Aggregator failed to start"
    exit 3
fi
```

### 3.5 QEMU 节点启动

```bash
for i in $(seq 0 $((N_NODES - 1))); do
    TAP="tap${i}"
    NODE_FLASH="$BUILD_DIR/qemu_flash_node${i}.bin"
    NODE_LOG="$BUILD_DIR/qemu_node${i}.log"
    # 生成唯一 MAC 地址
    NODE_MAC=$(printf "52:54:00:00:00:%02x" "$i")

    "$QEMU_BIN" \
        -machine esp32s3 \
        -nographic \
        -drive "file=$NODE_FLASH,if=mtd,format=raw" \
        -serial "file:$NODE_LOG" \
        -no-reboot \
        -nic "tap,ifname=$TAP,script=no,downscript=no,mac=$NODE_MAC" \
        > /dev/null 2>&1 &

    QEMU_PIDS+=($!)
done
```

### 3.6 Cleanup 陷阱

```bash
cleanup() {
    # 终止 QEMU 实例
    for pid in "${QEMU_PIDS[@]}"; do
        if kill -0 "$pid" 2>/dev/null; then
            kill "$pid" 2>/dev/null || true
            wait "$pid" 2>/dev/null || true
        fi
    done

    # 终止聚合器
    if [ -n "$AGG_PID" ] && kill -0 "$AGG_PID" 2>/dev/null; then
        kill "$AGG_PID" 2>/dev/null || true
    fi

    # 删除 TAP 和 bridge
    for i in $(seq 0 $((N_NODES - 1))); do
        ip link delete "tap${i}" 2>/dev/null || true
    done
    ip link delete "$BRIDGE" type bridge 2>/dev/null || true
}
trap cleanup EXIT
```

---

## 四、关键代码路径与文件引用

### 4.1 代码结构

```
qemu-mesh-test.sh
├── Help 函数 (usage)
├── 路径定义
│   ├── SCRIPT_DIR, PROJECT_ROOT
│   ├── FIRMWARE_DIR, BUILD_DIR
│   ├── RUST_DIR, PROVISION_SCRIPT
│   └── VALIDATE_SCRIPT
├── 配置变量
│   ├── N_NODES (默认 3)
│   ├── TIMEOUT, BRIDGE, BRIDGE_IP
│   └── AGG_PORT, RESULTS_FILE
├── 前置检查
│   ├── QEMU, Python, ip, brctl
│   ├── cargo (Rust)
│   └── root 权限检查
├── Cleanup 陷阱
├── 固件构建 (可选)
├── 镜像合并
├── 节点 NVS 生成循环
├── 网络设置 (bridge + TAP)
├── 聚合器启动
├── QEMU 节点启动循环
├── 等待超时
├── 清理
└── 结果验证
```

### 4.2 外部依赖

| 依赖 | 用途 | 安装方式 |
|-----|------|---------|
| `qemu-system-xtensa` | ESP32-S3 模拟器 | 源码编译 |
| `python3` | NVS 生成 | 系统内置 |
| `ip` (iproute2) | 网络配置 | `apt install iproute2` |
| `brctl` (可选) | Bridge 管理 | `apt install bridge-utils` |
| `cargo` | Rust 构建 | rustup |
| `provision.py` | NVS 生成 | 项目脚本 |
| `validate_mesh_test.py` | 结果验证 | 项目脚本 |

### 4.3 相关文件

| 文件 | 关系 | 说明 |
|-----|------|------|
| `scripts/validate_mesh_test.py` | 调用 | 网格测试验证 |
| `scripts/provision.py` | 调用 | NVS 配置生成 |
| `rust-port/wifi-densepose-rs/` | 依赖 | Rust 聚合器代码 |
| `firmware/esp32-csi-node/` | 依赖 | ESP32 固件源码 |
| `build/qemu_flash_base.bin` | 输入 | 基础 flash 镜像 |
| `build/qemu_node*.log` | 输出 | 节点 UART 日志 |
| `build/mesh_test_results.json` | 输出 | 聚合器结果 |

---

## 五、依赖与外部交互

### 5.1 命令行接口

```bash
# 基础用法 (默认 3 节点)
sudo ./qemu-mesh-test.sh

# 指定节点数量
sudo ./qemu-mesh-test.sh 5

# 自定义超时
sudo QEMU_TIMEOUT=90 ./qemu-mesh-test.sh 5

# 跳过构建
sudo SKIP_BUILD=1 ./qemu-mesh-test.sh 4

# 自定义网络
sudo BRIDGE_NAME=br-mesh BRIDGE_SUBNET=192.168.1.1/24 ./qemu-mesh-test.sh

# 自定义聚合器端口
sudo AGGREGATOR_PORT=6006 ./qemu-mesh-test.sh

# 显示帮助
./qemu-mesh-test.sh --help
```

### 5.2 环境变量

| 变量 | 默认值 | 说明 |
|-----|-------|------|
| `QEMU_PATH` | `qemu-system-xtensa` | QEMU 二进制路径 |
| `QEMU_TIMEOUT` | 45 | 测试超时（秒） |
| `MESH_TIMEOUT` | - | QEMU_TIMEOUT 的别名（已弃用） |
| `SKIP_BUILD` | - | 设置非空则跳过构建 |
| `BRIDGE_NAME` | `qemu-br0` | Bridge 接口名 |
| `BRIDGE_SUBNET` | `10.0.0.1/24` | Bridge IP/掩码 |
| `AGGREGATOR_PORT` | 5005 | 聚合器 UDP 端口 |

### 5.3 退出码

| 退出码 | 含义 |
|-------|------|
| 0 | PASS - 所有检查通过 |
| 1 | WARN - 非关键检查失败 |
| 2 | FAIL - 关键检查失败 |
| 3 | FATAL - 构建错误或基础设施故障 |

### 5.4 数据流

```
┌─────────────────────────────────────────────────────────────┐
│              qemu-mesh-test.sh                               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  输入                                                        │
│  ├── firmware/esp32-csi-node/ (源码)                        │
│  └── rust-port/wifi-densepose-rs/ (聚合器)                  │
│                                                              │
│  处理流程                                                    │
│  1. 构建固件                                                │
│     └── build/esp32-csi-node.bin                            │
│  2. 合并基础镜像                                            │
│     └── build/qemu_flash_base.bin                           │
│  3. 生成 N 个节点配置                                       │
│     └── build/nvs_node{i}.bin                               │
│     └── build/qemu_flash_node{i}.bin                        │
│  4. 创建网络拓扑                                            │
│     └── qemu-br0 + tap0..tapN-1                             │
│  5. 启动聚合器                                              │
│     └── cargo run aggregator                                │
│  6. 启动 N 个 QEMU 节点                                     │
│     └── 每个节点有自己的 TAP 和日志                         │
│  7. 等待超时                                                │
│  8. 清理资源                                                │
│  9. 验证结果                                                │
│     └── validate_mesh_test.py                               │
│                                                              │
│  输出                                                        │
│  ├── build/qemu_node{i}.log (UART 日志)                     │
│  ├── build/mesh_test_results.json (聚合器数据)              │
│  └── 退出码 (0/1/2/3)                                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 网络配置风险
| 风险 | 描述 | 影响 |
|-----|------|------|
| **root 权限** | 需要 root 创建 TAP/bridge | 普通用户无法运行 |
| **网络冲突** | bridge IP 可能与现有网络冲突 | 连接问题 |
| **MAC 冲突** | 生成的 MAC 地址可能冲突 | 网络异常 |

#### 6.1.2 资源风险
| 风险 | 描述 | 缓解措施 |
|-----|------|---------|
| **资源泄漏** | 崩溃时可能残留 TAP/bridge | cleanup 陷阱 |
| **内存不足** | 多个 QEMU 实例消耗内存 | 限制节点数量 |
| **端口冲突** | 聚合器端口被占用 | 可配置端口 |

### 6.2 边界条件

```bash
# 最小节点数
if [ "$N_NODES" -lt 2 ]; then
    echo "ERROR: Need at least 2 nodes"
    exit 3
fi

# 超时边界
TIMEOUT="${QEMU_TIMEOUT:-${MESH_TIMEOUT:-45}}"

# MAC 地址生成
NODE_MAC=$(printf "52:54:00:00:00:%02x" "$i")
# 限制: node_id 必须 < 256 (两位十六进制)

# 聚合器等待
sleep 1  # 给聚合器时间绑定端口
```

### 6.3 改进建议

#### 6.3.1 网络增强
1. **非 root 模式**: 支持 SLIRP 用户模式网络
2. **VLAN 隔离**: 支持多组独立测试网络
3. **带宽限制**: 模拟不同网络条件
4. **延迟注入**: 测试网络延迟对协议的影响

#### 6.3.2 拓扑扩展
```bash
# 建议: 支持更多拓扑
TOPOLOGY=star ./qemu-mesh-test.sh      # 星型
TOPOLOGY=line ./qemu-mesh-test.sh      # 链型
TOPOLOGY=ring ./qemu-mesh-test.sh      # 环型
TOPOLOGY=tree DEPTH=3 ./qemu-mesh-test.sh  # 树型
```

#### 6.3.3 可观测性
1. **实时监控**: Web 界面显示节点状态
2. **网络抓包**: 自动捕获和分析流量
3. **性能指标**: 收集延迟、吞吐量数据
4. **可视化拓扑**: 图形化显示网络结构

### 6.4 测试建议

```bash
# 基础网格测试
sudo ./qemu-mesh-test.sh

# 大规模测试
sudo ./qemu-mesh-test.sh 10

# 自定义超时
sudo QEMU_TIMEOUT=120 ./qemu-mesh-test.sh 5

# 跳过构建 (快速迭代)
sudo SKIP_BUILD=1 ./qemu-mesh-test.sh 3

# 自定义网络
sudo BRIDGE_NAME=test-br BRIDGE_SUBNET=172.16.0.1/24 ./qemu-mesh-test.sh
```

---

## 七、调用关系图

```
┌─────────────────────────────────────────────────────────────┐
│              qemu-mesh-test.sh                               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              前置检查 (需要 root)                     │   │
│  │  - qemu-system-xtensa                               │   │
│  │  - python3, ip, cargo                               │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              固件构建 (可选)                          │   │
│  │  idf.py -D SDKCONFIG_DEFAULTS=... build             │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              镜像合并                                 │   │
│  │  esptool merge_bin -> qemu_flash_base.bin           │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              节点配置生成 (循环 N 次)                 │   │
│  │  provision.py --dry-run                             │   │
│  │  ├── nvs_node{i}.bin                                │   │
│  │  └── qemu_flash_node{i}.bin (dd 注入 NVS)           │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              网络拓扑设置                             │   │
│  │  ip link add qemu-br0 type bridge                   │   │
│  │  for i in 0..N-1:                                   │   │
│  │    ip tuntap add tap{i} mode tap                    │   │
│  │    ip link set tap{i} master qemu-br0               │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              启动聚合器                               │   │
│  │  cargo run --bin aggregator                           │   │
│  │  --listen 0.0.0.0:5005 --expect-nodes N             │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              启动 QEMU 节点 (循环 N 次)               │   │
│  │  for i in 0..N-1:                                   │   │
│  │    qemu-system-xtensa                               │   │
│  │      -drive file=qemu_flash_node{i}.bin             │   │
│  │      -nic tap,ifname=tap{i},mac=52:54:00:00:00:i    │   │
│  │      -serial file:qemu_node{i}.log                  │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              等待超时 + 清理                          │   │
│  │  sleep TIMEOUT                                      │   │
│  │  kill QEMU processes                                │   │
│  │  teardown_network (bridge + TAP)                    │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              结果验证                                 │   │
│  │  validate_mesh_test.py                                │   │
│  │  --nodes N --results mesh_test_results.json         │   │
│  │  --log qemu_node0.log --log qemu_node1.log ...      │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 八、总结

`qemu-mesh-test.sh` 是 RuView 项目中多节点网格测试的核心工具，实现了：

1. **多节点模拟**: 支持任意数量的 ESP32-S3 节点模拟
2. **网络拓扑**: 使用 Linux bridge 和 TAP 创建虚拟网络
3. **数据聚合**: 集成 Rust 聚合器收集所有节点数据
4. **自动化验证**: 使用 Python 脚本验证测试结果

该脚本是 ADR-061 Layer 3 测试规范的具体实现，与 `qemu-cli.sh` 和 `qemu_swarm.py` 紧密配合，构成了完整的网格测试解决方案。需要 root 权限运行是其主要限制，但这是创建 TAP 接口的必要条件。
