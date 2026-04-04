# NVS Test Matrix Generator (ADR-061) 研究文档

## 场景与职责

`generate_nvs_matrix.py` 是 ADR-061 (QEMU ESP32-S3 Emulation for Firmware Testing) 的第 7 层实现，用于生成 14 种不同配置的 NVS（Non-Volatile Storage）分区二进制文件。这些配置覆盖了固件的各种运行模式，用于 QEMU 自动化测试矩阵。

**核心职责：**
1. 定义 14 种 NVS 测试配置，覆盖所有关键功能场景
2. 生成符合 ESP-IDF 格式的 NVS CSV 文件
3. 调用 NVS 分区生成器创建二进制文件
4. 支持仅生成 CSV 或完整二进制输出
5. 提供配置列表和筛选功能

**适用场景：**
- QEMU 固件测试矩阵（14 配置 × 10 场景）
- CI/CD 流水线中的固件回归测试
- NVS 配置验证和边界测试
- 固件发布前的配置兼容性检查

---

## 功能点目的

### 1. 14 种测试配置

| 配置名称 | 描述 | 关键参数 |
|----------|------|----------|
| `default` | 空 NVS，使用 Kconfig 默认值 | 无 |
| `wifi-only` | 仅 WiFi 凭证 | ssid, password |
| `full-adr060` | ADR-060 完整配置 | channel, filter_mac |
| `edge-tier0` | 原始 CSI 透传 | edge_tier=0 |
| `edge-tier1` | 基础感知检测 | edge_tier=1, pres_thresh |
| `edge-tier2-custom` | 完整流水线自定义阈值 | edge_tier=2, 多参数 |
| `tdm-3node` | TDM 3 节点网格 | tdm_slot, tdm_nodes |
| `wasm-signed` | WASM 带签名验证 | wasm_verify=1, wasm_pubkey |
| `wasm-unsigned` | WASM 无签名验证 | wasm_verify=0 |
| `5ghz-channel` | 5GHz 信道覆盖 | csi_channel=36 |
| `boundary-max` | 最大有效边界值 | 所有数值字段最大值 |
| `boundary-min` | 最小有效边界值 | 所有数值字段最小值 |
| `power-save` | 低功耗模式 | power_duty=10 |
| `empty-strings` | 空字符串回退测试 | ssid="", password="" |

### 2. NVS 数据类型支持

| 类型 | 编码 | 示例值 |
|------|------|--------|
| string | 字符串 | "TestNetwork" |
| u8 | 无符号 8 位 | 6 (信道号) |
| u16 | 无符号 16 位 | 5005 (端口) |
| hex2bin | 十六进制转二进制 | "aabbccddeeff" (MAC) |
| namespace | 命名空间 | "csi_cfg" |

### 3. 分区规格

- **分区大小**：0x6000 (24576 字节)
- **分区偏移**：0x9000（在 flash 镜像中）
- **命名空间**：`csi_cfg`

---

## 具体技术实现

### 配置定义结构

```python
@dataclass
class NvsEntry:
    key: str       # 键名
    type: str      # "data" 或 "namespace"
    encoding: str  # "string", "u8", "u16", "hex2bin"
    value: str     # 值

@dataclass
class NvsConfig:
    name: str
    description: str
    entries: List[NvsEntry]
    
    def to_csv(self) -> str:
        # 生成 NVS CSV 格式
        # key,type,encoding,value
```

### CSV 格式示例

```csv
key,type,encoding,value
csi_cfg,namespace,,
ssid,data,string,TestNetwork
password,data,string,testpass123
csi_channel,data,u8,6
filter_mac,data,hex2bin,aabbccddeeff
```

### 二进制生成方法

脚本尝试多种方法生成 NVS 二进制文件：

```python
def generate_nvs_binary(csv_content: str, size: int) -> bytes:
    # 方法 1: 子进程调用（最可靠）
    # python -m esp_idf_nvs_partition_gen generate csv bin hex(size)
    
    # 方法 2: 直接导入（处理 API 变化）
    # import esp_idf_nvs_partition_gen.nvs_partition_gen as nvs
    # nvs.generate(csv_path, bin_path, size)
    
    # 方法 3: ESP-IDF 捆绑脚本
    # $IDF_PATH/components/nvs_flash/nvs_partition_generator/nvs_partition_gen.py
```

### 特殊配置处理

**default 配置**：
```python
if cfg.name == "default" and not cfg.entries:
    # 写入全 0xFF（擦除状态）
    bin_path.write_bytes(b"\xff" * NVS_PARTITION_SIZE)
```

**boundary-max 配置**：
```python
# 使用固件验证的最大值（不是原始 u8/u16 最大值）
NvsEntry("vital_win", "data", "u16", "256"),    # max validated
NvsEntry("subk_count", "data", "u8", "32"),     # max validated
NvsEntry("power_duty", "data", "u8", "100"),    # max validated
```

---

## 关键代码路径与文件引用

### 核心类与函数

| 类/函数 | 行号 | 职责 |
|---------|------|------|
| `NvsEntry` | 35-41 | NVS 键值对数据类 |
| `NvsConfig` | 44-59 | NVS 配置数据类 |
| `define_configs()` | 62-262 | 定义所有 14 种配置 |
| `generate_nvs_binary()` | 265-338 | 生成 NVS 二进制 |
| `main()` | 341-432 | CLI 入口和主流程 |

### 配置定义详情

```python
# edge-tier2-custom 配置示例
NvsConfig(
    name="edge-tier2-custom",
    description="Edge tier 2: full pipeline with custom thresholds",
    entries=[
        NvsEntry("ssid", "data", "string", "TestNetwork"),
        NvsEntry("password", "data", "string", "testpass123"),
        NvsEntry("target_ip", "data", "string", "10.0.2.2"),
        NvsEntry("edge_tier", "data", "u8", "2"),
        NvsEntry("pres_thresh", "data", "u16", "100"),
        NvsEntry("fall_thresh", "data", "u16", "3000"),
        NvsEntry("vital_win", "data", "u16", "256"),
        NvsEntry("vital_int", "data", "u16", "500"),
        NvsEntry("subk_count", "data", "u8", "16"),
    ],
)
```

### 依赖文件

| 文件 | 路径 | 关系 |
|------|------|------|
| NVS 配置头 | `firmware/esp32-csi-node/main/nvs_config.h` | 定义支持的配置键 |
| 分区表 | `firmware/esp32-csi-node/partitions_display.csv` | 定义 NVS 分区大小 |
| ADR-061 | `docs/adr/ADR-061-qemu-esp32s3-firmware-testing.md` | 测试规范 |

### 输出文件

```
build/nvs_matrix/
├── nvs_default.csv
├── nvs_default.bin       # 全 0xFF
├── nvs_wifi-only.csv
├── nvs_wifi-only.bin
├── nvs_full-adr060.csv
├── nvs_full-adr060.bin
├── ... (共 14 套)
├── nvs_wasm-signed.csv
└── nvs_wasm-signed.bin
```

---

## 依赖与外部交互

### Python 依赖

| 模块 | 用途 | 必需 |
|------|------|------|
| `argparse` | CLI 参数解析 | 是 |
| `csv` | CSV 文件生成 | 是 |
| `io` | 字符串缓冲区 | 是 |
| `pathlib` | 路径操作 | 是 |
| `dataclasses` | 数据类定义 | 是 |
| `subprocess` | 调用 NVS 生成器 | 条件 |
| `esp_idf_nvs_partition_gen` | NVS 二进制生成 | 可选 |

### 外部工具依赖

| 工具 | 用途 | 安装方式 |
|------|------|----------|
| `esp_idf_nvs_partition_gen` | NVS 分区生成 | pip install |
| `nvs_partition_gen` | 旧版生成器 | pip install |
| ESP-IDF | 捆绑生成脚本 | 官方安装器 |

### 外部系统交互

```
┌─────────────────┐     CSV      ┌─────────────────┐
│  generate_nvs   │ ───────────> │  NVS Partition  │
│    _matrix.py   │              │   Generator     │
└─────────────────┘              └─────────────────┘
                                         │
                                         ▼
                                ┌─────────────────┐
                                │   NVS Binary    │
                                │   (.bin files)  │
                                └─────────────────┘
                                         │
                                         ▼
                                ┌─────────────────┐
                                │   QEMU Flash    │
                                │   Image (0x9000)│
                                └─────────────────┘
```

---

## 风险、边界与改进建议

### 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| NVS 生成器缺失 | 只能生成 CSV | 清晰的错误提示 |
| API 版本变化 | 生成失败 | 尝试多种调用方式 |
| 配置键无效 | 固件忽略 | 与固件头文件同步 |
| 分区大小不匹配 | 启动失败 | 硬编码 0x6000 检查 |

### 边界条件

1. **字符串长度**：NVS 字符串值有最大长度限制（取决于具体键）
2. **数值范围**：u8 (0-255), u16 (0-65535)，但固件可能进一步限制
3. **hex2bin 格式**：必须是偶数长度的十六进制字符串
4. **分区大小**：0x6000 字节必须与分区表一致

### 改进建议

1. **验证增强**
   - 添加配置键有效性验证（对照 nvs_config.h）
   - 检查数值范围是否符合固件约束
   - 验证生成的二进制文件结构

2. **功能扩展**
   - 支持自定义配置定义（JSON/YAML 输入）
   - 添加配置差异比较工具
   - 支持批量注入到完整 flash 镜像

3. **CI 集成**
   - 添加固件头文件同步检查
   - 自动生成配置文档
   - 集成到 QEMU 测试流水线

4. **用户体验**
   - 添加配置可视化工具
   - 提供交互式配置编辑器
   - 生成配置使用说明

5. **安全加固**
   - 支持加密 NVS 分区生成
   - 添加密钥管理集成
   - 实现配置签名验证

6. **性能优化**
   - 并行生成多个配置
   - 缓存已生成的二进制文件
   - 增量更新支持
