# NVS Test Matrix Generator 研究文档

## 文件信息
- **路径**: `scripts/generate_nvs_matrix.py`
- **大小**: 16,242 bytes
- **类型**: Python 配置生成工具
- **关联 ADR**: ADR-061 (QEMU ESP32-S3 Firmware Testing)

---

## 1. 场景与职责

### 1.1 使用场景

`generate_nvs_matrix.py` 是一个非易失性存储 (NVS) 分区配置生成工具，用于为 ESP32 固件测试创建多样化的配置矩阵。主要应用场景：

1. **QEMU 固件测试**: 生成用于模拟器的 NVS 分区镜像
2. **配置回归测试**: 验证固件在不同配置下的行为
3. **边界值测试**: 测试配置参数的极限值
4. **功能开关测试**: 验证不同功能组合的正确性

### 1.2 核心职责

- 定义 14 种不同的 NVS 测试配置
- 生成 CSV 格式的 NVS 配置表
- 调用 `nvs_partition_gen` 工具生成二进制分区镜像
- 支持仅生成 CSV 或同时生成二进制文件
- 提供配置列表和筛选功能

---

## 2. 功能点目的

### 2.1 14 种测试配置

| 配置名 | 描述 | 关键参数 |
|--------|------|----------|
| `default` | 无 NVS 条目，使用 Kconfig 默认值 | - |
| `wifi-only` | 仅 WiFi 凭据 | ssid, password |
| `full-adr060` | ADR-060 完整配置 | channel, MAC filter |
| `edge-tier0` | 原始 CSI 透传 | edge_tier=0 |
| `edge-tier1` | 基础存在/运动检测 | edge_tier=1, pres_thresh |
| `edge-tier2-custom` | 完整管道自定义阈值 | edge_tier=2, 多个阈值 |
| `tdm-3node` | TDM 网状网络 3 节点 | tdm_slot, tdm_nodes |
| `wasm-signed` | WASM 带签名验证 | wasm_verify=1, Ed25519 公钥 |
| `wasm-unsigned` | WASM 无签名验证 | wasm_verify=0 |
| `5ghz-channel` | 5GHz 信道覆盖 | csi_channel=36 |
| `boundary-max` | 最大有效值边界测试 | 所有数值参数取最大 |
| `boundary-min` | 最小有效值边界测试 | 所有数值参数取最小 |
| `power-save` | 省电模式 | power_duty=10 |
| `empty-strings` | 空字符串回退测试 | ssid="", password="" |

### 2.2 NVS 条目类型

| 类型 | 编码 | 用途 |
|------|------|------|
| `namespace` | - | 配置命名空间 (csi_cfg) |
| `string` | - | WiFi SSID、密码、IP 地址 |
| `u8` | 无符号 8 位 | 节点 ID、层级、信道 |
| `u16` | 无符号 16 位 | 端口、阈值、窗口大小 |
| `hex2bin` | 十六进制转二进制 | MAC 地址、Ed25519 公钥 |

### 2.3 边界值定义

```python
# 固件验证范围内的最大值
boundary-max:
  target_port: 65535      # u16 max
  node_id: 255            # u8 max
  edge_tier: 2            # 功能最大层级
  pres_thresh: 65535      # u16 max
  fall_thresh: 65535
  vital_win: 256          # 固件验证最大
  subk_count: 32          # 固件验证最大
  power_duty: 100         # 百分比最大

# 固件验证范围内的最小值
boundary-min:
  target_port: 1024       # 保留端口以上
  node_id: 0
  edge_tier: 0
  pres_thresh: 1
  fall_thresh: 100        # 0.1 rad/s²
  vital_win: 32           # 固件验证最小
  subk_count: 1
  power_duty: 10          # 百分比最小
```

---

## 3. 具体技术实现

### 3.1 数据类定义

```python
@dataclass
class NvsEntry:
    key: str        # 键名
    type: str       # "data" 或 "namespace"
    encoding: str   # "string", "u8", "u16", "hex2bin"
    value: str      # 值（字符串形式）

@dataclass
class NvsConfig:
    name: str
    description: str
    entries: List[NvsEntry]
    
    def to_csv(self) -> str:
        # 生成 NVS CSV 格式
        # key,type,encoding,value
```

### 3.2 NVS CSV 格式

```csv
key,type,encoding,value
ssi_cfg,namespace,,
ssid,data,string,TestNetwork
password,data,string,testpass123
node_id,data,u8,1
...
```

### 3.3 二进制生成方法

脚本尝试多种方法生成 NVS 二进制分区：

```python
def generate_nvs_binary(csv_content: str, size: int) -> bytes:
    # 方法 1: 子进程调用（最可靠）
    python -m esp_idf_nvs_partition_gen generate input.csv output.bin 0x6000
    
    # 方法 2: 直接导入（处理 API 变化）
    import esp_idf_nvs_partition_gen.nvs_partition_gen as nvs_gen
    nvs_gen.generate(csv_path, bin_path, size)
    
    # 方法 3: ESP-IDF 捆绑脚本
    $IDF_PATH/components/nvs_flash/nvs_partition_generator/nvs_partition_gen.py
```

### 3.4 分区大小

```python
NVS_PARTITION_SIZE = 0x6000  # 24576 bytes
# 必须与 partitions_display.csv 中的定义匹配
```

---

## 4. 关键代码路径与文件引用

### 4.1 脚本内部结构

```
generate_nvs_matrix.py
├── 常量定义 (lines 31-32)
│   └── NVS_PARTITION_SIZE = 0x6000
├── NvsEntry 数据类 (lines 35-42)
├── NvsConfig 数据类 (lines 44-59)
│   └── to_csv() 方法
├── define_configs() (lines 62-262)
│   └── 14 种配置定义
├── generate_nvs_binary() (lines 265-338)
│   └── 3 种生成方法
└── main() (lines 341-432)
    ├── 参数解析
    ├── 配置筛选 (--only)
    ├── CSV 生成
    └── 二进制生成
```

### 4.2 依赖的外部文件

| 文件 | 用途 |
|------|------|
| `partitions_display.csv` | NVS 分区大小定义（0x6000）|
| `esp_idf_nvs_partition_gen` | NVS 分区生成工具（pip）|
| `$IDF_PATH/nvs_partition_gen.py` | ESP-IDF 捆绑脚本 |

### 4.3 输出文件

```
build/nvs_matrix/
├── nvs_default.csv          # CSV 配置表
├── nvs_default.bin          # 二进制分区镜像（0xFF 填充）
├── nvs_wifi-only.csv
├── nvs_wifi-only.bin
├── nvs_full-adr060.csv
├── nvs_full-adr060.bin
... (共 14 组)
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

```python
import argparse    # CLI 参数
import csv         # CSV 生成
import io          # 字符串缓冲
import os          # 文件操作
import sys         # 系统交互
import subprocess  # 外部命令
import tempfile    # 临时文件
from dataclasses import dataclass, field
from pathlib import Path
from typing import Dict, List, Optional, Tuple
```

### 5.2 外部工具依赖

| 工具 | 安装方式 | 用途 |
|------|----------|------|
| `esp_idf_nvs_partition_gen` | `pip install esp-idf-nvs-partition-gen` | NVS 分区生成 |
| `nvs_partition_gen` | `pip install nvs_partition_gen` | 旧版工具 |
| ESP-IDF | 官方安装器 | 捆绑脚本 |

### 5.3 配置与固件交互

```
generate_nvs_matrix.py
    ↓ 生成
build/nvs_matrix/nvs_*.bin
    ↓ 注入 QEMU
qemu-system-xtensa -drive file=firmware.bin,if=mtd,format=raw
                   -drive file=nvs_*.bin,if=mtd,format=raw,offset=0x9000
    ↓ 固件读取
ESP32 firmware (nvs_config.c)
    ↓ 行为变化
根据配置执行不同功能
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| nvs_partition_gen 未安装 | 无法生成二进制 | 清晰的错误消息和安装指导 |
| API 版本变化 | 生成失败 | 尝试多种调用方式 |
| 分区大小不匹配 | 固件无法读取 | 硬编码 0x6000，需与分区表同步 |
| 编码错误 | 十六进制解析失败 | hex2bin 格式验证 |

### 6.2 边界条件

1. **字符串长度**: NVS 字符串值有最大长度限制（约 4000 字节）
2. **数值范围**: u8 (0-255), u16 (0-65535)
3. **hex2bin 格式**: 必须是偶数长度的十六进制字符串
4. **命名空间**: 每个配置必须有一个 namespace 条目

### 6.3 固件验证范围

脚本中的 `boundary-max` 和 `boundary-min` 配置使用固件验证的范围，而非原始数据类型最大值：

```c
// firmware/esp32-csi-node/main/nvs_config.c 中的验证
#define VITAL_WIN_MIN 32
#define VITAL_WIN_MAX 256
#define SUBK_COUNT_MIN 1
#define SUBK_COUNT_MAX 32
#define POWER_DUTY_MIN 10
#define POWER_DUTY_MAX 100
```

### 6.4 改进建议

1. **配置验证**:
   ```python
   # 添加值范围验证
   def validate_entry(entry: NvsEntry) -> bool:
       if entry.encoding == "u8":
           return 0 <= int(entry.value) <= 255
       ...
   ```

2. **JSON Schema**:
   ```python
   # 支持 JSON 配置定义
   --config-json configs/nvs_definitions.json
   ```

3. **差异对比**:
   ```python
   # 生成配置差异报告
   --diff-configs full-adr060,edge-tier2-custom
   ```

4. **固件版本跟踪**:
   ```python
   # 记录生成时使用的固件版本
   --firmware-version v2.1.0
   ```

5. **批量 QEMU 测试集成**:
   ```python
   # 自动生成测试脚本
   --generate-test-script qemu_test_matrix.sh
   ```

6. **加密支持**:
   ```python
   # 支持加密的 NVS 分区
   --encrypt --key-file nvs_encryption_key.bin
   ```

7. **配置文档生成**:
   ```python
   # 自动生成 Markdown 配置文档
   --generate-docs
   ```

### 6.5 使用示例

```bash
# 生成所有配置
python3 scripts/generate_nvs_matrix.py --output-dir build/nvs_matrix

# 仅生成特定配置
python3 scripts/generate_nvs_matrix.py \
    --output-dir build/nvs_matrix \
    --only default,full-adr060,wasm-signed

# 仅生成 CSV（跳过二进制）
python3 scripts/generate_nvs_matrix.py \
    --output-dir build/nvs_matrix \
    --csv-only

# 列出所有可用配置
python3 scripts/generate_nvs_matrix.py --list

# QEMU 测试使用
qemu-system-xtensa \
    -machine esp32s3 \
    -drive file=build/firmware.bin,if=mtd,format=raw \
    -drive file=build/nvs_matrix/nvs_wasm-signed.bin,if=mtd,format=raw,offset=0x9000
```

---

## 附录: 配置详细说明

### WiFi 配置
- `ssid`: WiFi 网络名称
- `password`: WiFi 密码
- `target_ip`: 目标服务器 IP
- `target_port`: 目标服务器端口（1024-65535）

### 节点配置
- `node_id`: 节点标识符（0-255）
- `csi_channel`: WiFi 信道（1-14 或 36-165）
- `filter_mac`: 要过滤的 MAC 地址（hex2bin）

### 边缘处理配置
- `edge_tier`: 处理层级（0=透传, 1=基础, 2=完整）
- `pres_thresh`: 存在检测阈值
- `fall_thresh`: 跌倒检测阈值
- `vital_win`: 生命体征窗口大小（32-256）
- `vital_int`: 生命体征检测间隔
- `subk_count`: 子载波数量（1-32）

### WASM 配置
- `wasm_verify`: 签名验证开关（0/1）
- `wasm_pubkey`: Ed25519 公钥（64 字符 hex）
- `wasm_max`: 最大 WASM 模块数

### 电源管理
- `power_duty`: 占空比百分比（10-100）

### TDM 配置
- `tdm_slot`: 当前节点时隙
- `tdm_nodes`: 网络节点总数
