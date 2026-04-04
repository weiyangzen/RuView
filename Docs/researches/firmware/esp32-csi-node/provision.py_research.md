# provision.py 研究文档

## 场景与职责

`provision.py` 是 ESP32-S3 CSI Node 的配置烧录脚本，实现了**固件与配置的分离**。这是物联网部署的关键设计——允许使用统一的预编译固件二进制文件，通过独立的配置步骤为每个设备定制 WiFi 凭证、聚合器地址、边缘处理参数等，而无需重新编译固件。

### 核心职责

1. **NVS 分区生成**：将配置参数转换为 ESP-IDF NVS（Non-Volatile Storage）分区二进制格式
2. **配置验证**：对输入参数进行格式和范围校验
3. **固件烧录**：通过 esptool 将 NVS 分区写入设备 Flash
4. **多 ADR 支持**：支持 ADR-029/039/040/060/066/073 定义的配置项

---

## 功能点目的

### 1. NVS 分区架构（第 26-30 行）

```python
NVS_PARTITION_OFFSET = 0x9000    # 36864 字节
NVS_PARTITION_SIZE = 0x6000      # 24576 字节 (24 KiB)
```

**目的**：定义 NVS 分区的物理位置和大小，与 `partitions_4mb.csv` 中的定义保持一致：

```csv
nvs, data, nvs, 0x9000, 0x6000,
```

**NVS 分区布局**：
| 参数 | 值 | 说明 |
|------|-----|------|
| 起始地址 | 0x9000 | 标准 ESP-IDF 4MB Flash 布局 |
| 大小 | 0x6000 (24KB) | 足够存储数百个键值对 |
| 命名空间 | `csi_cfg` | 所有配置项在此命名空间下 |

### 2. CSV 配置生成（第 33-93 行）

`build_nvs_csv()` 函数将命令行参数转换为 NVS CSV 格式：

```csv
key,type,encoding,value
ssi_cfg,namespace,,
ssid,data,string,MyWiFi
password,data,string,secret
target_ip,data,string,192.168.1.20
...
```

**支持的配置类别**：

#### 基础连接配置
| 参数 | 类型 | 编码 | 说明 |
|------|------|------|------|
| `ssid` | string | - | WiFi SSID |
| `password` | string | - | WiFi 密码 |
| `target_ip` | string | - | 聚合器 IP 地址 |
| `target_port` | u16 | - | 聚合器 UDP 端口 |
| `node_id` | u8 | - | 节点 ID (0-255) |

#### ADR-029: TDM 网格配置
| 参数 | 类型 | 说明 |
|------|------|------|
| `tdm_slot` | u8 | 本节点时隙索引 (0-based) |
| `tdm_nodes` | u8 | TDM 网格总节点数 |

#### ADR-039: 边缘智能配置
| 参数 | 类型 | 说明 |
|------|------|------|
| `edge_tier` | u8 | 0=关闭, 1=统计, 2=生命体征 |
| `pres_thresh` | u16 | 存在检测阈值 (×1000 存储) |
| `fall_thresh` | u16 | 跌倒检测阈值 (×1000 存储) |
| `vital_win` | u16 | 相位历史窗口帧数 |
| `vital_int` | u16 | 生命体征包间隔 (ms) |
| `subk_count` | u8 | 跟踪的子载波数量 |

#### ADR-060: 信道与过滤配置
| 参数 | 类型 | 编码 | 说明 |
|------|------|------|------|
| `csi_channel` | u8 | - | CSI 信道覆盖 (1-14 或 36-177) |
| `filter_mac` | data | hex2bin | MAC 地址过滤 (6 字节) |

#### ADR-073: 多频信道跳变
| 参数 | 类型 | 编码 | 说明 |
|------|------|------|------|
| `hop_count` | u8 | - | 跳变信道数量 |
| `chan_list` | data | hex2bin | 信道列表 (uint8 blob) |
| `dwell_ms` | u32 | - | 每信道停留时间 (ms) |

#### ADR-066: Swarm 桥接配置
| 参数 | 类型 | 说明 |
|------|------|------|
| `seed_url` | string | Cognitum Seed 基础 URL |
| `seed_token` | string | Seed Bearer Token |
| `zone_name` | string | 区域名称 (如 lobby) |
| `swarm_hb` | u16 | Swarm 心跳间隔 (秒) |
| `swarm_ingest` | u16 | 向量摄取间隔 (秒) |

### 3. NVS 二进制生成（第 96-139 行）

`generate_nvs_binary()` 实现三种生成策略的容错机制：

```python
# 策略 1: pip 安装的 nvs_partition_gen 模块
for module_name in ["esp_idf_nvs_partition_gen", "nvs_partition_gen"]:
    subprocess.check_call([sys.executable, "-m", module_name, "generate", ...])

# 策略 2: ESP-IDF 捆绑脚本
idf_path = os.environ.get("IDF_PATH", "")
gen_script = os.path.join(idf_path, "components", "nvs_flash",
                          "nvs_partition_generator", "nvs_partition_gen.py")

# 策略 3: 失败时回退到 CSV 保存
fallback_path = "nvs_config.csv"
```

**目的**：最大化兼容性，支持不同安装方式的 ESP-IDF 环境。

### 4. Flash 烧录（第 141-160 行）

```python
cmd = [
    sys.executable, "-m", "esptool",
    "--chip", "esp32s3",
    "--port", port,
    "--baud", str(baud),
    "write_flash",
    hex(NVS_PARTITION_OFFSET), bin_path,
]
```

**烧录参数**：
| 参数 | 默认值 | 说明 |
|------|--------|------|
| 芯片型号 | esp32s3 | 目标 SoC |
| 波特率 | 460800 | 高速烧录 |
| 目标地址 | 0x9000 | NVS 分区起始 |

### 5. 参数验证（第 205-238 行）

**TDM 一致性检查**：
```python
if (args.tdm_slot is not None) != (args.tdm_total is not None):
    parser.error("--tdm-slot and --tdm-total must be specified together")
if args.tdm_slot is not None and args.tdm_slot >= args.tdm_total:
    parser.error(f"--tdm-slot ({args.tdm_slot}) must be less than --tdm-total")
```

**信道范围验证**：
```python
if not ((1 <= args.channel <= 14) or (36 <= args.channel <= 177)):
    parser.error(f"--channel must be 1-14 (2.4GHz) or 36-177 (5GHz)")
```

**MAC 地址格式验证**：
```python
parts = args.filter_mac.split(":")
if len(parts) != 6:
    parser.error(f"--filter-mac must be in AA:BB:CC:DD:EE:FF format")
```

---

## 具体技术实现

### 关键流程

```
┌─────────────────┐
│   解析命令行参数  │
└────────┬────────┘
         ▼
┌─────────────────┐
│   验证参数格式   │
│ (TDM/信道/MAC等) │
└────────┬────────┘
         ▼
┌─────────────────┐
│  构建 NVS CSV   │
│  (csi_cfg 命名空间)│
└────────┬────────┘
         ▼
┌─────────────────┐     ┌───────────┐
│ 生成 NVS 二进制  │────▶│ 成功?     │
│ (尝试多种方法)   │     └─────┬─────┘
└─────────────────┘           │
                    ┌─────────┴─────────┐
                    ▼                   ▼
              ┌─────────┐         ┌──────────┐
              │ 是      │         │ 否       │
              │ esptool │         │ 保存 CSV │
              │ write_  │         │ 手动处理 │
              │ flash   │         │          │
              └─────────┘         └──────────┘
```

### 数据结构

#### NVS CSV 格式
```python
# CSV 头部
["key", "type", "encoding", "value"]

# 命名空间声明
["csi_cfg", "namespace", "", ""]

# 数据项 (示例)
["ssid", "data", "string", "MyWiFi"]
["target_port", "data", "u16", "5005"]
["chan_list", "data", "hex2bin", "01060b"]
```

#### 类型编码映射
| Python 类型 | NVS 类型 | 编码 | 示例 |
|-------------|----------|------|------|
| `str` | data | string | `"MyWiFi"` |
| `int` (0-255) | data | u8 | `"42"` |
| `int` (0-65535) | data | u16 | `"5005"` |
| `int` (大整数) | data | u32 | `"200"` |
| `bytes` | data | hex2bin | `"aabbccdd"` |

### 关键算法

#### 信道列表编码（第 75-80 行）
```python
channels = [int(c.strip()) for c in args.hop_channels.split(",")]
chan_bytes = bytes(channels)  # [1, 6, 11] → b'\x01\x06\x0b'
writer.writerow(["chan_list", "data", "hex2bin", chan_bytes.hex()])  # "01060b"
```

#### MAC 地址编码（第 71-73 行）
```python
mac_bytes = bytes(int(b, 16) for b in args.filter_mac.split(":"))
# "AA:BB:CC:DD:EE:FF" → b'\xaa\xbb\xcc\xdd\xee\xff'
writer.writerow(["filter_mac", "data", "hex2bin", mac_bytes.hex()])
```

---

## 关键代码路径与文件引用

### 脚本内部函数

| 函数 | 行号 | 职责 |
|------|------|------|
| `build_nvs_csv()` | 33-93 | 生成 NVS CSV 内容 |
| `generate_nvs_binary()` | 96-139 | CSV → 二进制转换 |
| `flash_nvs()` | 141-160 | 烧录到设备 |
| `main()` | 163-308 | CLI 入口和流程编排 |

### 外部依赖

| 模块/工具 | 用途 | 安装方式 |
|-----------|------|----------|
| `esptool` | Flash 烧录 | `pip install esptool` |
| `esp_idf_nvs_partition_gen` | NVS 生成 (pip) | `pip install esp-idf-nvs-partition-gen` |
| `nvs_partition_gen` | NVS 生成 (备选) | 同上 |
| `$IDF_PATH/components/nvs_flash/.../nvs_partition_gen.py` | NVS 生成 (IDF 捆绑) | ESP-IDF 安装 |

### 与固件的交互

```
provision.py                    固件 (nvs_config.c)
      │                               │
      │  ┌───────────────────────┐    │
      ├──▶│ 生成 NVS 二进制      │    │
      │   │ (ssid, password等)   │    │
      │   └──────────┬──────────┘    │
      │              │               │
      │   ┌──────────▼──────────┐    │
      └──▶│ esptool write_flash │    │
          │ 0x9000 nvs.bin      │    │
          └──────────┬──────────┘    │
                     │               │
          ┌──────────▼──────────┐    │
          │    ESP32 Flash      │───▶│ nvs_open("csi_cfg")
          │    0x9000-0xF000    │    │ nvs_get_str("ssid")
          └─────────────────────┘    │ nvs_get_u16("target_port")
                                     │ ...
                                     ▼
                              ┌──────────────┐
                              │ 应用配置覆盖  │
                              │ Kconfig 默认值 │
                              └──────────────┘
```

### 相关源文件

| 文件 | 说明 |
|------|------|
| `firmware/esp32-csi-node/main/nvs_config.h` | NVS 配置结构体定义 |
| `firmware/esp32-csi-node/main/nvs_config.c` | NVS 读取和配置加载实现 |
| `firmware/esp32-csi-node/partitions_4mb.csv` | 分区表定义 |

---

## 依赖与外部交互

### Python 依赖

```python
import argparse   # CLI 参数解析
import csv        # CSV 生成
import io         # 字符串缓冲区
import os         # 环境变量和文件操作
import struct     # 二进制结构 (未直接使用，但预留)
import subprocess # 调用外部工具
import sys        # 系统交互
import tempfile   # 临时文件创建
```

### 外部工具调用

| 工具 | 命令示例 | 用途 |
|------|----------|------|
| esptool | `python -m esptool --chip esp32s3 --port COM7 write_flash 0x9000 nvs.bin` | 烧录 NVS |
| nvs_partition_gen | `python -m nvs_partition_gen generate input.csv output.bin 0x6000` | 生成二进制 |

### 与固件配置结构的对应

| provision.py 参数 | nvs_config.h 字段 | 类型 | 用途 |
|-------------------|-------------------|------|------|
| `--ssid` | `wifi_ssid[33]` | char[] | WiFi SSID |
| `--password` | `wifi_password[65]` | char[] | WiFi 密码 |
| `--target-ip` | `target_ip[16]` | char[] | 聚合器 IP |
| `--target-port` | `target_port` | uint16_t | UDP 端口 |
| `--node-id` | `node_id` | uint8_t | 节点标识 |
| `--tdm-slot` | `tdm_slot_index` | uint8_t | TDM 时隙 |
| `--tdm-total` | `tdm_node_count` | uint8_t | TDM 节点数 |
| `--edge-tier` | `edge_tier` | uint8_t | 边缘处理层级 |
| `--channel` | `csi_channel` | uint8_t | CSI 信道覆盖 |
| `--filter-mac` | `filter_mac[6]` | uint8_t[] | MAC 过滤 |
| `--hop-channels` | `channel_list[6]` | uint8_t[] | 跳变信道列表 |
| `--seed-url` | `seed_url[64]` | char[] | Seed URL |
| `--zone` | `zone_name[16]` | char[] | 区域名称 |

---

## 风险、边界与改进建议

### 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 明文密码存储 | 高 | WiFi 密码以明文形式存储在 NVS 中，虽然 Flash 读取需要物理访问，但仍存在风险 |
| 无加密传输 | 中 | esptool 烧录过程中数据以明文传输到串口 |
| 临时文件安全 | 低 | 使用 `tempfile.NamedTemporaryFile(delete=False)`，异常时可能残留 |
| 波特率硬编码 | 低 | 460800 可能不兼容所有 USB-串口转换器 |
| 无配置回读 | 中 | 无法验证设备上当前的 NVS 配置 |

### 边界条件

| 边界 | 行为 |
|------|------|
| 空密码 | 允许 (`--password ""`)，固件将使用开放认证 |
| 长 SSID | 截断至 32 字符 (NVS_CFG_SSID_MAX-1) |
| 无效信道 | 验证失败，脚本退出并显示错误 |
| 无效 MAC | 验证失败，脚本退出并显示错误 |
| 过多跳变信道 | 截断至 6 个 (NVS_CFG_HOP_MAX) |
| 设备未连接 | esptool 失败，显示连接错误 |

### 改进建议

#### 1. 配置加密（高优先级）

```python
# 使用设备唯一密钥加密敏感字段
from cryptography.fernet import Fernet

# 从设备的 efuse 或安全启动密钥派生加密密钥
key = derive_key_from_device(port)
cipher = Fernet(key)
encrypted_pass = cipher.encrypt(args.password.encode())
# 存储 encrypted_pass 到 NVS
```

#### 2. 配置验证和回读（中优先级）

```python
# 烧录后验证
def verify_nvs(port, expected_csv):
    # 使用 esptool read_flash 回读并验证
    subprocess.check_call([
        sys.executable, "-m", "esptool",
        "--port", port, "read_flash",
        hex(NVS_PARTITION_OFFSET), hex(NVS_PARTITION_SIZE), "verify.bin"
    ])
    # 解析并比对
```

#### 3. 批量配置支持（中优先级）

```python
# 支持 CSV 批量配置
parser.add_argument("--batch", help="批量配置文件 (CSV)")

# batch_config.csv:
# port,ssid,password,target_ip,node_id
# COM7,WiFi1,pass1,192.168.1.20,1
# COM8,WiFi2,pass2,192.168.1.20,2
```

#### 4. 交互式配置向导（低优先级）

```python
# 无参数时启动交互式向导
if len(sys.argv) == 1:
    ssid = input("WiFi SSID: ")
    password = getpass.getpass("WiFi Password: ")
    # ...
```

#### 5. 配置模板和预设（低优先级）

```python
parser.add_argument("--preset", choices=["home", "office", "lab"])

# 预设配置
PRESETS = {
    "home": {"target_port": 5005, "edge_tier": 2},
    "office": {"target_port": 5005, "edge_tier": 1, "tdm_total": 4},
}
```

### 相关 ADR 引用

- **ADR-029**: 多频信道跳变和 TDM 支持
- **ADR-039**: 边缘智能配置
- **ADR-040**: WASM 可编程感知配置
- **ADR-060**: 信道覆盖和 MAC 过滤
- **ADR-066**: Swarm 桥接配置
- **ADR-073**: 多频信道跳变配置
