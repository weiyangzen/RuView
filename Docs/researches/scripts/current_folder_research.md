# scripts/ 目录深度研究文档

> 研究范围：scripts/ 目录下的所有代码、脚本、配置及测试文件
> 执行器：kimi (k2p5)
> 生成时间：2026-04-05

---

## 1. 场景与职责

### 1.1 总体定位

`scripts/` 目录是 RuView 项目的**核心工具脚本集合**，涵盖以下主要职责：

| 职责域 | 说明 |
|--------|------|
| **固件配置与烧录** | ESP32-S3 节点的 NVS 分区配置、WiFi 凭证注入、固件烧录 |
| **QEMU 仿真测试** | 多节点 Mesh 网络仿真、故障注入测试、混沌测试 |
| **数据收集与训练** | CSI 数据采集、WiFlow 姿态估计训练、模型基准测试 |
| **实时分析工具** | RF 频谱扫描、房间指纹、被动雷达等可视化工具 |
| **发布与部署** | HuggingFace 模型发布、发布包生成 |

### 1.2 使用场景

1. **开发阶段**：使用 `provision.py` 配置 ESP32 节点，使用 QEMU 脚本进行无硬件测试
2. **测试阶段**：运行 chaos 测试验证固件韧性，使用 mesh 测试验证多节点通信
3. **数据采集**：使用 `collect-training-data.py` 收集 CSI 数据用于模型训练
4. **模型训练**：使用 `train-wiflow.js` 训练 WiFlow 姿态估计模型
5. **生产部署**：使用发布脚本将模型发布到 HuggingFace

---

## 2. 功能点目的

### 2.1 固件配置类脚本

#### `provision.py` - ESP32 NVS 配置工具
- **目的**：无需重新编译固件即可配置 ESP32 的 WiFi 凭证和聚合器目标
- **关键功能**：
  - 生成 NVS CSV 配置（支持 ADR-039 边缘智能配置、ADR-040 WASM 签名验证）
  - 通过 `esptool` 烧录 NVS 分区到 0x9000 偏移地址
  - 支持边缘层级配置（tier 0/1/2）、跌倒检测阈值、生命体征窗口等参数

#### `generate_nvs_matrix.py` - NVS 测试矩阵生成器
- **目的**：为 QEMU 固件测试生成 14 种不同的 NVS 配置
- **配置覆盖**：
  - `default`：无 NVS 条目（使用 Kconfig 默认值）
  - `wifi-only`：仅 WiFi 凭证
  - `full-adr060`：完整 ADR-060 配置（信道覆盖 + MAC 过滤）
  - `edge-tier0/1/2`：不同边缘处理层级
  - `wasm-signed/unsigned`：WASM 运行时配置
  - `boundary-max/min`：边界值测试
  - `tdm-3node`：TDM Mesh 时隙配置

### 2.2 QEMU 测试类脚本

#### `qemu_swarm.py` - QEMU 集群编排器 (ADR-062)
- **目的**：从 YAML 配置编排多节点 QEMU ESP32-S3 实例
- **核心能力**：
  - 支持 star/mesh/line/ring 四种网络拓扑
  - 角色区分：sensor/coordinator/gateway
  - 每节点 NVS 自动配置（TDM 时隙、节点 ID）
  - Linux TAP/Bridge 网络设置（需 root）
  - 集群级健康断言（all_nodes_boot, tdm_no_collision 等）
- **退出码**：0=PASS, 1=WARN, 2=FAIL, 3=FATAL

#### `qemu-mesh-test.sh` - 多节点 Mesh 测试 (ADR-061 Layer 3)
- **目的**：启动 N 个 QEMU 实例并通过 Linux Bridge 连接
- **执行流程**：
  1. 使用 `idf.py` 构建固件（mock CSI + QEMU overlay）
  2. 使用 `esptool merge_bin` 创建基础 flash 镜像
  3. 为每个节点生成独立 NVS 并注入到 flash 镜像
  4. 创建 Linux Bridge 和 TAP 接口
  5. 启动 Rust 聚合器和 N 个 QEMU 实例
  6. 超时后清理并运行 `validate_mesh_test.py`

#### `qemu-chaos-test.sh` - 混沌/故障注入测试 (ADR-061 Layer 9)
- **目的**：验证固件在故障条件下的韧性
- **故障类型**：
  - `wifi_kill`：暂停/恢复 VM 模拟 WiFi 重连
  - `ring_flood`：1000 次快速 NMI 触发（环形缓冲区压力测试）
  - `heap_exhaust`：模拟内存压力
  - `timer_starvation`：500ms VM 暂停饿死 FreeRTOS 定时器
  - `corrupt_frame`：注入损坏的 CSI 帧
  - `nvs_corrupt`：直接写入垃圾数据到 NVS 分区
- **健康检查**：每次故障后调用 `check_health.py` 验证

#### `qemu-cli.sh` - 统一 QEMU 测试 CLI
- **目的**：提供单一入口点执行所有 QEMU 测试操作
- **子命令**：install, test, mesh, swarm, snapshot, chaos, fuzz, nvs, health, status

### 2.3 验证与监控类脚本

#### `check_health.py` - 故障后健康检查器 (ADR-061 Layer 9)
- **检查项**：
  - 崩溃检测（Guru Meditation, assert, panic, abort）
  - 堆错误检测（OOM, heap corruption, alloc failure）
  - 栈溢出检测（FreeRTOS stack overflow hook）
  - 帧活动检测（CSI frame activity）
- **退出码**：0=HEALTHY, 1=DEGRADED, 2=UNHEALTHY

#### `validate_qemu_output.py` - 单节点 QEMU 输出验证 (ADR-061)
- **16 项检查**：
  - Boot, NVS load, Mock CSI init, Frame generation
  - Edge pipeline, Vitals output, Presence/Fall detection
  - MAC filter, ADR-018 serialize, No crash/Heap/Stack
  - Clean exit, Scenario completion, Frame rate sanity

#### `validate_mesh_test.py` - 多节点 Mesh 验证 (ADR-061 Layer 3)
- **6 项检查**：
  - All nodes booted, TDM ordering, No slot collision
  - Frame count balance (±10%), ADR-018 compliance, Vitals per node

#### `swarm_health.py` - 集群健康预言机 (ADR-062)
- **断言类型**：
  - `all_nodes_boot`：所有节点启动检查
  - `no_crashes`：崩溃检测
  - `tdm_no_collision`：TDM 时隙冲突检查
  - `all_nodes_produce_frames`：传感器节点帧产出检查
  - `coordinator_receives_from_all`：协调器接收检查
  - `fall_detected_by_node_N`：特定节点跌倒检测
  - `frame_rate_above`：帧率阈值检查
  - `max_boot_time_s`：启动时间检查

### 2.4 数据采集与训练类脚本

#### `collect-training-data.py` - CSI 训练数据收集器
- **数据格式支持**：
  - ADR-069 特征向量（magic 0xC5110003, 48 字节）
  - ADR-018 原始 CSI 帧（magic 0xC5110001, 可变长度）
- **输出格式**：`.csi.jsonl` 文件 + `.csi.meta.json` 元数据
- **模式**：交互式标签输入、固定标签、多场景顺序采集、双节点采集

#### `train-wiflow.js` - WiFlow 姿态估计训练管道
- **训练阶段**：
  - Phase 0：CSI 数据加载 + 幅度提取 + 20 帧窗口
  - Phase 1：对比预训练（时间一致性损失）
  - Phase 2：监督姿态训练（SmoothL1 + 骨骼约束损失）
  - Phase 3：LoRA 房间特定适配
  - Phase 4：量化（TurboQuant INT8 目标 ~2.5 MB）
  - Phase 5：导出（SafeTensors + ONNX-compatible + RVF）

#### `benchmark-model.py` - ONNX 模型基准测试
- **指标**：延迟（mean/p50/p95/p99）、吞吐量（FPS）、PCK@0.2、模型大小、FLOPs
- **数据支持**：真实 `.csi.jsonl` 数据或合成数据

### 2.5 实时分析类脚本 (Node.js)

#### `rf-scan.js` - RF 房间扫描器
- **功能**：实时 CSI 频谱分析，构建房间 RF 地图
- **分类能力**：
  - Null zones（金属）：振幅 < 2.0
  - Dynamic（人员）：方差 > 0.15
  - Strong reflectors：归一化振幅 > 0.85
  - Walls：静态反射
- **跨节点分析**：Pearson 相关性、相位相干性、共享 Null 检测

### 2.6 桥接与集成类脚本

#### `seed_csi_bridge.py` - ESP32 → Cognitum Seed RVF 桥接 (ADR-069)
- **协议支持**：ADR-018 原始 CSI、ADR-039 生命体征、ADR-069 特征向量
- **功能**：UDP 监听 → HTTPS 批量摄入到 Seed 向量存储
- **验证模式**：kNN 查询 + PIR 传感器对比

#### `mmwave_fusion_bridge.py` - mmWave + WiFi CSI 融合 (ADR-063)
- **输入**：ESP32-S3 CSI（串口）+ ESP32-C6 + MR60BHA2 60GHz mmWave（串口）
- **融合策略**：卡尔曼风格加权平均（mmWave 80% + CSI 20%）
- **输出**：融合后的心率、呼吸率、存在检测

### 2.7 发布类脚本

#### `publish-huggingface.py` - HuggingFace 模型发布
- **凭证获取**：从 Google Cloud Secret Manager 获取 HuggingFace API Token
- **发布内容**：pretrained-encoder.onnx、pretrained-heads.onnx、pretrained.rvf、room-profiles.json 等
- **版本管理**：支持 git describe 自动版本检测

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### NVS CSV 格式（provision.py）
```csv
key,type,encoding,value
csi_cfg,namespace,,
ssid,data,string,MyWiFi
password,data,string,secret
target_ip,data,string,192.168.1.20
target_port,data,u16,5005
node_id,data,u8,1
edge_tier,data,u8,2
wasm_verify,data,u8,1
wasm_pubkey,data,hex2bin,<64-hex-chars>
```

#### Swarm YAML 配置格式
```yaml
swarm:
  name: standard
  duration_s: 60
  topology: star  # mesh/line/ring/star
  aggregator_port: 5005

nodes:
  - role: coordinator  # sensor/coordinator/gateway
    node_id: 0
    scenario: 0
    channel: 6
    edge_tier: 2
    tdm_slot: 0
    is_gateway: true

assertions:
  - all_nodes_boot
  - no_crashes
  - tdm_no_collision
  - frame_rate_above: 15
```

#### CSI 数据包格式（collect-training-data.py）
```c
// ADR-018 Raw CSI Frame Header (16 bytes)
struct {
  uint32_t magic;      // 0xC5110001
  uint8_t  node_id;
  uint8_t  antenna_cfg;
  uint16_t n_sub;
  int8_t   rssi;
  int8_t   noise;
  uint8_t  channel;
  uint8_t  reserved;
  uint32_t timestamp_ms;
} __attribute__((packed));

// ADR-069 Feature Vector (48 bytes)
struct {
  uint32_t magic;      // 0xC5110003
  uint8_t  node_id;
  uint8_t  reserved;
  uint16_t seq;
  int64_t  timestamp_us;
  float    features[8];
} __attribute__((packed));
```

### 3.2 关键流程

#### QEMU 集群启动流程（qemu_swarm.py）
```
1. 验证 QEMU 二进制和固件构建产物
2. 对每个节点：
   a. 调用 provision.py --dry-run 生成 NVS 二进制
   b. 复制基础 flash 镜像并注入 NVS 到 0x9000
3. 根据拓扑创建网络：
   - mesh: 单 Bridge，所有 TAP 连接
   - star: 每传感器一个 Bridge，协调器多 TAP
   - line/ring: 链式 Bridge 连接相邻节点
4. 启动 Rust 聚合器（如需要）
5. 启动所有 QEMU 实例
6. 等待测试时长
7. 停止所有进程，清理网络
8. 运行断言验证
```

#### 故障注入流程（inject_fault.py）
```python
# 通过 QEMU Monitor Unix Socket 连接
s = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
s.connect("/path/to/qemu.sock")

# 发送 monitor 命令
s.sendall(b"stop\n")  # 暂停 VM
time.sleep(2)
s.sendall(b"cont\n")  # 恢复 VM

# 或发送 NMI 触发 mock CSI 处理
s.sendall(b"nmi\n")
```

#### CSI 数据采集流程
```
1. 绑定 UDP 端口（默认 5006）
2. 解析数据包 magic 识别格式
3. 提取子载波幅度（从 I/Q 数据）
4. 写入 .csi.jsonl（每行一个 JSON 对象）
5. 会话结束时写入 .csi.meta.json
6. 可选：生成 manifest.json 汇总所有会话
```

### 3.3 协议与命令

#### QEMU Monitor 命令
| 命令 | 用途 |
|------|------|
| `stop` | 暂停 VM 执行 |
| `cont` | 恢复 VM 执行 |
| `nmi` | 触发非屏蔽中断（模拟 CSI 帧） |
| `xp /4xw 0x3FC88000` | 检查堆区域 |

#### ESP32 烧录命令
```bash
# 合并固件
esptool.py --chip esp32s3 merge_bin -o qemu_flash.bin \
  --flash_mode dio --flash_freq 80m --flash_size 8MB \
  0x0     bootloader/bootloader.bin \
  0x8000  partition_table/partition-table.bin \
  0x20000 esp32-csi-node.bin

# 注入 NVS
dd if=nvs_node.bin of=qemu_flash_node.bin \
  bs=1 seek=$((0x9000)) conv=notrunc
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心脚本依赖关系

```
provision.py
  └── 被调用：qemu_swarm.py, qemu-mesh-test.sh, generate_nvs_matrix.py

generate_nvs_matrix.py
  └── 生成：nvs_*.bin → 用于 QEMU 测试

qemu_swarm.py
  ├── 调用：provision.py（NVS 生成）
  ├── 调用：qemu-system-xtensa（QEMU 启动）
  ├── 调用：cargo run（Rust 聚合器）
  └── 读取：swarm_presets/*.yaml

qemu-mesh-test.sh
  ├── 调用：provision.py
  ├── 调用：validate_mesh_test.py
  └── 调用：cargo run（聚合器）

qemu-chaos-test.sh
  ├── 调用：inject_fault.py
  └── 调用：check_health.py

collect-training-data.py
  └── 输出：data/recordings/*.csi.jsonl

train-wiflow.js
  ├── 依赖：vendor/ruvector/npm/packages/ruvllm/src/*.js
  ├── 依赖：wiflow-model.js
  └── 输入：data/recordings/*.csi.jsonl
```

### 4.2 配置文件路径

| 配置类型 | 路径 |
|----------|------|
| Swarm Presets | `scripts/swarm_presets/*.yaml` |
| 训练超参数 | `scripts/training-config-sweep.json` |
| 默认固件 | `firmware/esp32-csi-node/` |
| Rust 聚合器 | `rust-port/wifi-densepose-rs/` |

### 4.3 关键常量定义

```python
# provision.py
NVS_PARTITION_OFFSET = 0x9000  # 36864
NVS_PARTITION_SIZE = 0x6000    # 24576 bytes (24 KiB)

# collect-training-data.py
MAGIC_CSI_RAW = 0xC5110001
MAGIC_FEATURES = 0xC5110003
FEATURE_PKT_SIZE = 48  # bytes

# validate_qemu_output.py
Severity = IntEnum('Severity', ['PASS', 'SKIP', 'WARN', 'ERROR', 'FATAL'])
```

---

## 5. 依赖与外部交互

### 5.1 外部工具依赖

| 工具 | 用途 | 安装方式 |
|------|------|----------|
| `qemu-system-xtensa` | ESP32-S3 仿真 | `scripts/install-qemu.sh` |
| `esptool.py` | 固件合并/烧录 | `pip install esptool` |
| `idf.py` | ESP-IDF 构建 | ESP-IDF 安装 |
| `cargo` | Rust 构建 | rustup |
| `socat` | QEMU Monitor 通信 | `apt install socat` |
| `ip` / `brctl` | Linux 网络配置 | iproute2, bridge-utils |

### 5.2 Python 依赖

```python
# provision.py, generate_nvs_matrix.py
esp_idf_nvs_partition_gen  # 或 ESP-IDF 内置 nvs_partition_gen.py
esptool

# benchmark-model.py
onnxruntime
numpy
onnx  # 可选，用于 FLOPs 估计

# swarm_health.py, qemu_swarm.py
pyyaml  # 可选

# mmwave_fusion_bridge.py
pyserial
```

### 5.3 Node.js 依赖

```javascript
// train-wiflow.js, train-ruvllm.js 等
vendor/ruvector/npm/packages/ruvllm/src/*.js

// rf-scan.js 等 UDP 工具
Node.js 内置: dgram, util
```

### 5.4 硬件交互

| 脚本 | 硬件接口 | 协议 |
|------|----------|------|
| `provision.py` | ESP32 USB 串口 | UART + esptool |
| `collect-training-data.py` | ESP32 WiFi | UDP 端口 5005/5006 |
| `mmwave_fusion_bridge.py` | ESP32-S3 + ESP32-C6 | 双串口 |
| `esp32_wasm_test.py` | ESP32 HTTP | HTTP 端口 8032 |
| `seed_csi_bridge.py` | Seed 设备 | HTTPS 端口 8443 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 高风险
| 风险 | 影响 | 位置 |
|------|------|------|
| **NVS 分区硬编码偏移** | 如果分区表变更，烧录位置错误 | `provision.py:29`, `qemu_swarm.py:60` |
| **QEMU 版本兼容性** | 不同 QEMU 版本 monitor 协议可能不兼容 | `inject_fault.py` |
| **Root 权限要求** | mesh/swarm 测试需要 root 创建 TAP/Bridge | `qemu-mesh-test.sh`, `qemu_swarm.py` |
| **NaN/Inf 数据传播** | CSI 特征中的 NaN/Inf 可能导致模型训练失败 | `collect-training-data.py`, `seed_csi_bridge.py` |

#### 中风险
| 风险 | 影响 | 位置 |
|------|------|------|
| **YAML 可选依赖** | 未安装 PyYAML 时 `--config` 参数失败 | `swarm_health.py:21-24` |
| **硬编码魔法数字** | 协议变更时需要多处修改 | 多个文件中的 `0xC5110001` 等 |
| **临时文件清理** | 异常退出时可能残留临时文件 | `generate_nvs_binary()` 函数 |

### 6.2 边界条件

1. **节点数量限制**：
   - TDM 时隙使用 u8 存储，理论最大 256 节点
   - 实际受限于 TAP 接口创建和系统资源

2. **CSI 数据包大小**：
   - UDP 接收缓冲区 4096 字节
   - 原始 CSI 帧最大子载波数受限于 MTU

3. **训练数据**：
   - `train-wiflow.js` 默认 20 帧窗口，需要至少 20 个连续帧
   - 对比学习 triplet 数量上限 5000（硬编码）

### 6.3 改进建议

#### 架构改进
1. **统一协议定义**：将 magic number、包格式定义提取到共享头文件或 JSON Schema，避免多处硬编码
2. **配置验证增强**：为 YAML 配置添加 JSON Schema 验证，提供更清晰的错误信息
3. **日志结构化**：当前日志解析依赖正则表达式，建议输出结构化 JSON 日志

#### 代码改进
1. **异常处理**：`qemu_swarm.py` 中的网络清理逻辑可以加强，确保异常退出时 TAP/Bridge 被清理
2. **类型注解**：部分 Python 脚本缺少类型注解，建议补全以提高可维护性
3. **单元测试**：核心工具函数（如 `parse_packet`, `quantizeWeights`）缺乏单元测试

#### 安全改进
1. **凭证安全**：`provision.py` 接受明文密码，建议支持从环境变量或密钥管理服务读取
2. **TLS 验证**：`seed_csi_bridge.py` 当前禁用 TLS 验证（`verify_mode = CERT_NONE`），生产环境应可配置
3. **输入验证**：增加对 CSI 数据包的更严格验证，防止畸形数据导致崩溃

#### 性能改进
1. **批处理优化**：`collect-training-data.py` 的 JSONL 写入可以添加缓冲批处理
2. **并行处理**：`benchmark-model.py` 的模型比较可以并行执行
3. **内存使用**：`train-wiflow.js` 的大数据集加载可以改为流式处理

---

## 7. 附录：文件清单

### Python 脚本 (12)
- `provision.py` - NVS 配置与烧录
- `check_health.py` - 故障后健康检查
- `swarm_health.py` - 集群健康断言
- `inject_fault.py` - QEMU 故障注入
- `collect-training-data.py` - CSI 数据采集
- `benchmark-model.py` - 模型基准测试
- `qemu_swarm.py` - 集群编排器
- `validate_mesh_test.py` - Mesh 测试验证
- `validate_qemu_output.py` - QEMU 输出验证
- `esp32_wasm_test.py` - WASM 模块测试
- `generate_nvs_matrix.py` - NVS 矩阵生成
- `publish-huggingface.py` - 模型发布
- `seed_csi_bridge.py` - Seed 桥接
- `mmwave_fusion_bridge.py` - mmWave 融合

### Shell 脚本 (10)
- `qemu-cli.sh` - 统一 CLI
- `qemu-chaos-test.sh` - 混沌测试
- `qemu-esp32s3-test.sh` - 单节点测试
- `qemu-mesh-test.sh` - Mesh 测试
- `qemu-snapshot-test.sh` - 快照测试
- `install-qemu.sh` - QEMU 安装
- `gcloud-train.sh` - GCP 训练
- `mac-mini-train.sh` - Mac Mini 训练
- `publish-huggingface.sh` - 发布脚本
- `generate-witness-bundle.sh` - 见证包生成
- `release-v0.5.4.sh` - 版本发布

### Node.js 脚本 (27)
- `rf-scan.js` - RF 扫描器
- `train-wiflow.js` - WiFlow 训练
- `train-ruvllm.js` - RuvLLM 训练
- `wiflow-model.js` - WiFlow 模型定义
- 以及其他 23 个分析工具脚本

### 配置文件 (7)
- `swarm_presets/standard.yaml`
- `swarm_presets/smoke.yaml`
- `swarm_presets/large_mesh.yaml`
- `swarm_presets/heterogeneous.yaml`
- `swarm_presets/ring_fault.yaml`
- `swarm_presets/line_relay.yaml`
- `swarm_presets/ci_matrix.yaml`
- `training-config-sweep.json`

---

*文档结束*
