# provision.py 深度研究文档

## 文件信息
- **路径**: `scripts/provision.py` (指向 `firmware/esp32-csi-node/provision.py`)
- **大小**: 11,852 bytes
- **类型**: Python 3 配置工具
- **关联 ADR**: ADR-039 (Edge Intelligence), ADR-040 (WASM Security)

---

## 一、场景与职责

### 1.1 应用场景
`provision.py` 是 ESP32-S3 CSI 节点的**配置烧录工具**，允许用户在不重新编译固件的情况下，将 WiFi 凭证、聚合器目标地址和边缘智能参数写入 ESP32 的 NVS (Non-Volatile Storage) 分区。

**核心应用场景包括：**
- **生产环境部署**: 批量配置多个节点的网络参数
- **现场调试**: 快速修改目标 IP 或节点 ID
- **边缘智能调参**: 调整检测阈值、窗口大小等运行参数
- **安全策略配置**: 启用/禁用 WASM 签名验证

### 1.2 系统职责
1. **NVS CSV 生成**: 将配置参数转换为 ESP-IDF NVS 格式
2. **二进制分区生成**: 使用 `nvs_partition_gen` 工具生成 .bin 文件
3. **固件烧录**: 通过 esptool 将 NVS 分区写入 ESP32
4. **多源工具适配**: 支持多种 NVS 生成工具链

---

## 二、功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 关键函数 |
|---------|------|---------|
| **NVS CSV 构建** | 生成符合 ESP-IDF 格式的 CSV | `build_nvs_csv()` |
| **二进制生成** | 将 CSV 转换为 NVS 分区二进制 | `generate_nvs_binary()` |
| **固件烧录** | 通过串口写入 ESP32 | `flash_nvs()` |
| **参数验证** | 验证用户输入的有效性 | `argparse` + 自定义校验 |

### 2.2 支持的配置参数

#### 2.2.1 基础网络配置
| 参数 | 类型 | 说明 |
|-----|------|------|
| `ssid` | string | WiFi 网络名称 |
| `password` | string | WiFi 密码 |
| `target_ip` | string | 聚合器/服务器 IP 地址 |
| `target_port` | u16 | 聚合器 UDP 端口 (默认 5005) |
| `node_id` | u8 | 节点标识符 (0-255) |

#### 2.2.2 边缘智能配置 (ADR-039)
| 参数 | 类型 | 说明 |
|-----|------|------|
| `edge_tier` | u8 | 边缘处理层级: 0=原始, 1=基础, 2=完整 |
| `pres_thresh` | u16 | 存在检测阈值 (×1000 存储) |
| `fall_thresh` | u16 | 跌倒检测阈值 (rad/s² ×1000) |
| `vital_win` | u16 | 生命体征窗口大小 (32-256) |
| `vital_int` | u16 | 生命体征发送间隔 (ms) |
| `subk_count` | u8 | 跟踪的子载波数量 (1-32) |

#### 2.2.3 WASM 安全配置 (ADR-040)
| 参数 | 类型 | 说明 |
|-----|------|------|
| `wasm_verify` | u8 | 启用 Ed25519 签名验证: 1=启用, 0=禁用 |
| `wasm_pubkey` | hex2bin | 32 字节 Ed25519 公钥 (64 字符十六进制) |

---

## 三、具体技术实现

### 3.1 NVS 分区布局

```python
# NVS 分区偏移和大小 (来自 partitions_display.csv)
NVS_PARTITION_OFFSET = 0x9000    # 36864 字节偏移
NVS_PARTITION_SIZE = 0x6000      # 24576 字节 (24 KiB)

# 命名空间: csi_cfg
# 所有配置项存储在 csi_cfg 命名空间下
```

### 3.2 CSV 格式生成

```python
def build_nvs_csv(ssid, password, target_ip, ...):
    # CSV 头部
    writer.writerow(["key", "type", "encoding", "value"])
    
    # 命名空间声明
    writer.writerow(["csi_cfg", "namespace", "", ""])
    
    # 数据项 (仅当值非 None 时写入)
    if ssid:
        writer.writerow(["ssid", "data", "string", ssid])
    if target_port is not None:
        writer.writerow(["target_port", "data", "u16", str(target_port)])
    if wasm_pubkey is not None:
        writer.writerow(["wasm_pubkey", "data", "hex2bin", wasm_pubkey])
```

### 3.3 多工具链适配

脚本实现了**四层降级策略**来适配不同的 NVS 生成工具：

```python
def generate_nvs_binary(csv_content, size):
    # 方法 1: pip 安装的 esp_idf_nvs_partition_gen
    try:
        from esp_idf_nvs_partition_gen import nvs_partition_gen
        nvs_partition_gen.generate(csv_path, bin_path, size)
    except ImportError:
        pass
    
    # 方法 2: 旧版 nvs_partition_gen
    try:
        import nvs_partition_gen
        nvs_partition_gen.generate(csv_path, bin_path, size)
    except ImportError:
        pass
    
    # 方法 3: ESP-IDF  bundled 脚本
    idf_path = os.environ.get("IDF_PATH", "")
    gen_script = os.path.join(idf_path, "components", "nvs_flash", ...)
    subprocess.check_call([sys.executable, gen_script, "generate", ...])
    
    # 方法 4: 作为模块调用
    subprocess.check_call([
        sys.executable, "-m", "nvs_partition_gen", "generate", ...
    ])
```

### 3.4 烧录流程

```python
def flash_nvs(port, baud, nvs_bin):
    cmd = [
        sys.executable, "-m", "esptool",
        "--chip", "esp32s3",
        "--port", port,
        "--baud", str(baud),
        "write_flash",
        hex(NVS_PARTITION_OFFSET), bin_path,
    ]
    subprocess.check_call(cmd)
```

---

## 四、关键代码路径与文件引用

### 4.1 代码结构

```
provision.py
├── 常量定义
│   ├── NVS_PARTITION_OFFSET = 0x9000
│   └── NVS_PARTITION_SIZE = 0x6000
├── build_nvs_csv() - 生成 NVS CSV
├── generate_nvs_binary() - 生成二进制
├── flash_nvs() - 烧录到设备
└── main() - CLI 入口
    ├── 参数解析 (argparse)
    ├── 输入验证
    ├── CSV 生成
    ├── 二进制生成
    └── 烧录 (或 dry-run)
```

### 4.2 外部依赖

| 依赖 | 用途 | 安装方式 |
|-----|------|---------|
| `esptool` | ESP32 烧录工具 | `pip install esptool` |
| `esp_idf_nvs_partition_gen` | NVS 分区生成 (首选) | `pip install esp-idf-nvs-partition-gen` |
| `nvs_partition_gen` | NVS 分区生成 (旧版) | `pip install nvs-partition-gen` |
| ESP-IDF | NVS 生成备选 | 设置 `IDF_PATH` 环境变量 |

### 4.3 相关文件

| 文件 | 关系 | 说明 |
|-----|------|------|
| `firmware/esp32-csi-node/partitions_display.csv` | 定义分区表 | 指定 NVS 分区偏移和大小 |
| `firmware/esp32-csi-node/sdkconfig.defaults` | 默认配置 | 固件默认 Kconfig 值 |
| `scripts/generate_nvs_matrix.py` | 调用方 | 批量生成测试配置 |
| `scripts/qemu-mesh-test.sh` | 调用方 | 为 QEMU 测试生成节点配置 |
| `scripts/qemu_swarm.py` | 调用方 | 为 Swarm 测试配置节点 |

---

## 五、依赖与外部交互

### 5.1 命令行接口

```bash
# 基础用法
python provision.py --port COM7 --ssid "MyWiFi" --password "secret" --target-ip 192.168.1.20

# 边缘智能配置
python provision.py --port /dev/ttyUSB0 --edge-tier 2 --pres-thresh 0.05 --fall-thresh 2.0

# WASM 安全配置
python provision.py --port COM7 --wasm-verify --wasm-pubkey "0123...abcd"

# 仅生成二进制 (不烧录)
python provision.py --port /dev/null --dry-run --node-id 1 --target-ip 10.0.0.1
```

### 5.2 参数验证规则

```python
# wasm_pubkey 验证
if len(pk) != 64 or not all(c in '0123456789abcdefABCDEF' for c in pk):
    parser.error("--wasm-pubkey must be exactly 64 hex characters (32 bytes)")

# 至少一个配置值
if not any([args.ssid, args.password is not None, args.target_ip, ...]):
    parser.error("At least one config value must be specified")
```

### 5.3 与固件的交互

```
┌─────────────┐     write_flash      ┌─────────────┐
│ provision.py│ ───────────────────> │  ESP32-S3   │
│             │   NVS partition      │             │
│  generates  │   @ 0x9000           │  reads NVS  │
│  nvs.bin    │                      │  at boot    │
└─────────────┘                      └──────┬──────┘
                                            │
                                            ▼
                                    ┌───────────────┐
                                    │  nvs_config   │
                                    │  (csi_cfg ns) │
                                    │  - ssid       │
                                    │  - password   │
                                    │  - target_ip  │
                                    │  - edge_tier  │
                                    │  - ...        │
                                    └───────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 工具链依赖风险
| 风险 | 描述 | 影响 |
|-----|------|------|
| **工具链缺失** | 用户未安装任何 NVS 生成工具 | 脚本失败，需手动安装 |
| **API 不兼容** | 不同版本 nvs_partition_gen API 差异 | 可能产生错误二进制 |
| **esptool 缺失** | 未安装 esptool | 无法烧录 |

#### 6.1.2 配置风险
| 风险 | 描述 | 缓解措施 |
|-----|------|---------|
| **密码明文** | WiFi 密码以明文存储在 NVS | 使用 NVS 加密功能 |
| **公钥硬编码** | Ed25519 公钥固定 | 支持从文件读取 |
| **值范围未校验** | 不验证数值是否在固件有效范围内 | 依赖固件校验 |

### 6.2 边界条件

```python
# 数值类型边界
node_id: u8      # 0-255
target_port: u16 # 0-65535
edge_tier: u8    # 0-2 (choices)
pres_thresh: u16 # 存储为 ×1000
fall_thresh: u16 # 存储为 ×1000
vital_win: u16   # 32-256 (固件验证)
vital_int: u16   # 100-10000
subk_count: u8   # 1-32

# 字符串边界
ssid: 最大长度受 NVS 限制 (约 1984 字节)
password: 同上
wasm_pubkey: 必须恰好 64 字符十六进制
```

### 6.3 改进建议

#### 6.3.1 功能增强
1. **批量配置**: 支持从 YAML/JSON 文件批量配置多个节点
2. **配置验证**: 在烧录前验证固件兼容性
3. **NVS 加密**: 支持 NVS 加密分区生成
4. **回读功能**: 支持从设备回读当前配置

#### 6.3.2 用户体验
1. **交互式配置**: 提供向导式交互界面
2. **配置模板**: 预定义常用配置模板
3. **进度显示**: 烧录进度条和 ETA
4. **自动端口检测**: 自动发现可用串口

#### 6.3.3 安全改进
```python
# 建议: 支持从环境变量读取敏感信息
ssid = args.ssid or os.environ.get('WIFI_SSID')
password = args.password or os.environ.get('WIFI_PASSWORD')

# 建议: 支持 NVS 加密密钥注入
parser.add_argument("--nvs-encryption-key", help="NVS encryption key file")
```

### 6.4 测试建议

```bash
# 基础功能测试
python provision.py --port /dev/null --dry-run --ssid Test --password test123

# 边缘智能配置测试
python provision.py --port /dev/null --dry-run \
    --edge-tier 2 --pres-thresh 0.1 --fall-thresh 3.0 \
    --vital-window 128 --vital-interval 500 --subk-count 16

# WASM 配置测试
python provision.py --port /dev/null --dry-run \
    --wasm-verify \
    --wasm-pubkey "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"

# 验证生成的二进制
xxd nvs_provision.bin | head -20
```

---

## 七、调用关系图

```
┌─────────────────────────────────────────────────────────────┐
│                      provision.py                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │   main()    │--->│  argparse   │--->│  validate   │     │
│  └──────┬──────┘    └─────────────┘    └─────────────┘     │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              build_nvs_csv()                         │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐   │   │
│  │  │  WiFi   │ │ Network │ │  Edge   │ │  WASM   │   │   │
│  │  │ Config  │ │ Config  │ │ Config  │ │ Config  │   │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘   │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │           generate_nvs_binary()                      │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐  │   │
│  │  │ pip pkg  │ │ legacy   │ │ IDF_PATH │ │ module │  │   │
│  │  │(preferred)│ │  pkg     │ │  script  │ │   -m   │  │   │
│  │  └──────────┘ └──────────┘ └──────────┘ └────────┘  │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│              ┌────────────┴────────────┐                    │
│              ▼                         ▼                    │
│  ┌─────────────────────┐   ┌─────────────────────┐         │
│  │     dry-run         │   │     flash_nvs()     │         │
│  │  (save to file)     │   │  (esptool write)    │         │
│  └─────────────────────┘   └──────────┬──────────┘         │
│                                       │                      │
│                                       ▼                      │
│                              ┌─────────────────┐            │
│                              │   ESP32-S3      │            │
│                              │  (NVS @ 0x9000) │            │
│                              └─────────────────┘            │
└─────────────────────────────────────────────────────────────┘
```

---

## 八、总结

`provision.py` 是 RuView 项目中 ESP32 固件配置的关键工具，实现了：

1. **零编译配置**: 无需重新编译即可修改设备参数
2. **多工具链支持**: 四层降级策略确保兼容性
3. **边缘智能配置**: 支持 ADR-039 和 ADR-040 的高级功能
4. **生产就绪**: 支持批量配置和自动化测试集成

该工具与 QEMU 测试框架 (`qemu-mesh-test.sh`, `qemu_swarm.py`) 紧密集成，是 CI/CD 流水线的重要组成部分。
