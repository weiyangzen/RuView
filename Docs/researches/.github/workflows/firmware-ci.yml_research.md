# GitHub Actions Workflow: firmware-ci.yml - Firmware CI

## 场景与职责

本工作流是**ESP32-S3固件持续集成流水线**，负责在固件代码变更时自动构建、验证和打包ESP32-CSI-Node固件。它是硬件层软件质量保障的核心组件，确保固件在真实硬件部署前通过所有质量门控。

**核心职责：**
1. ESP32-S3固件自动构建（ESP-IDF v5.4）
2. 固件二进制大小检查（1100KB门控）
3. 闪存镜像完整性验证
4. 固件产物归档（90天保留）

## 功能点目的

### 1. 固件构建
- **ESP-IDF容器化构建**：使用官方espressif/idf:v5.4容器
- **目标芯片设置**：自动配置esp32s3目标
- **完整构建流程**：编译bootloader、partition table和应用程序

### 2. 二进制大小验证
- **门控检查**：确保固件不超过1100KB（包含WASM运行时+HTTP客户端）
- **详细报告**：输出实际大小和限制对比
- **失败阻断**：超限时阻止CI通过

### 3. 闪存镜像完整性验证
- **分区表魔法值检查**：验证0xAA50魔法值
- **Bootloader存在性检查**：确保bootloader.bin非空
- **非零数据验证**：检测是否全为0xFF填充
- **错误统计**：汇总警告数量

### 4. QEMU支持状态提示
- 提示ESP32-S3 QEMU支持状态（实验性）
- 指向官方文档链接

### 5. 产物归档
- 收集所有固件二进制文件
- 90天保留期
- 支持后续QEMU测试和OTA部署

## 具体技术实现

### 关键流程

```
固件代码变更触发
    ↓
ESP-IDF容器初始化
    ↓
固件构建（idf.py build）
    ↓
二进制大小检查（< 1100KB）
    ↓
闪存镜像完整性验证
    ↓
产物上传（90天保留）
```

### 数据结构

**构建产物：**
| 文件 | 偏移地址 | 说明 |
|------|----------|------|
| bootloader.bin | 0x0 | 启动加载器 |
| partition-table.bin | 0x8000 | 分区表 |
| ota_data_initial.bin | 0xf000 | OTA初始数据（可选） |
| esp32-csi-node.bin | 0x20000 | 主应用程序 |

**大小门控：**
```bash
MAX=$((1100 * 1024))  # 1126400 bytes
```

**分区表魔法值：**
```bash
MAGIC=$(od -A n -t x1 -N 2 "$PT" | tr -d ' ')
# 期望值: aa50
```

### 关键命令

**固件构建：**
```bash
. $IDF_PATH/export.sh
idf.py set-target esp32s3
idf.py build
```

**大小检查：**
```bash
BIN=build/esp32-csi-node.bin
SIZE=$(stat -c%s "$BIN")
MAX=$((1100 * 1024))
if [ "$SIZE" -gt "$MAX" ]; then
    echo "::error::Firmware binary exceeds 1100 KB size gate"
    exit 1
fi
```

**分区表验证：**
```bash
PT=build/partition_table/partition-table.bin
MAGIC=$(od -A n -t x1 -N 2 "$PT" | tr -d ' ')
if [ "$MAGIC" != "aa50" ]; then
    echo "::warning::Partition table magic mismatch"
fi
```

**非零数据验证：**
```bash
NONZERO=$(od -A n -t x1 -N 1024 "$BIN" | tr -d ' f\n' | wc -c)
if [ "$NONZERO" -lt 100 ]; then
    echo "::error::Binary appears to be mostly padding"
fi
```

**产物上传：**
```yaml
- uses: actions/upload-artifact@v4
  with:
    name: esp32-csi-node-firmware
    path: |
      firmware/esp32-csi-node/build/esp32-csi-node.bin
      firmware/esp32-csi-node/build/bootloader/bootloader.bin
      firmware/esp32-csi-node/build/partition_table/partition-table.bin
      firmware/esp32-csi-node/build/ota_data_initial.bin
    retention-days: 90
```

## 关键代码路径与文件引用

### 工作流文件
- `.github/workflows/firmware-ci.yml` - 本工作流定义（102行）

### 固件源码
- `firmware/esp32-csi-node/` - ESP32-S3固件主目录
- `firmware/esp32-csi-node/sdkconfig.defaults` - 默认SDK配置
- `firmware/esp32-csi-node/partitions_display.csv` - 分区表定义

### 构建配置
- `firmware/esp32-csi-node/CMakeLists.txt` - CMake构建配置
- `firmware/esp32-csi-node/main/CMakeLists.txt` - 主组件配置

### 使用的GitHub Actions
- `actions/checkout@v4` - 代码检出
- `actions/upload-artifact@v4` - 固件产物上传

### 容器镜像
- `espressif/idf:v5.4` - ESP-IDF v5.4官方容器

## 依赖与外部交互

### 触发条件
| 事件 | 路径过滤 |
|------|----------|
| push | firmware/**, .github/workflows/firmware-ci.yml |
| pull_request | firmware/**, .github/workflows/firmware-ci.yml |

### 环境变量
| 变量 | 值 | 说明 |
|------|-----|------|
| IDF_PATH | /opt/esp/idf | ESP-IDF安装路径 |

### 外部依赖
- **ESP-IDF v5.4** - Espressif官方开发框架
- **espressif/idf容器** - 预配置构建环境
- **od/stat命令** - 容器内标准工具

### 下游依赖
- `.github/workflows/firmware-qemu.yml` - 使用本工作流产出的固件进行QEMU测试

## 风险、边界与改进建议

### 当前风险

1. **容器镜像版本锁定**
   - 使用固定版本v5.4，可能错过安全更新
   - 建议：建立版本升级流程，定期评估新版本

2. **大小门控静态**
   - 1100KB是硬编码值，可能随功能增加而不够
   - 建议：从分区表动态计算可用空间

3. **验证工具简单**
   - 使用od/stat等基础工具，可能遗漏复杂问题
   - 建议：集成esptool.py进行更全面的验证

4. **无单元测试**
   - 当前仅构建和基础验证，无固件单元测试
   - 建议：集成Unity测试框架或cmocka

5. **产物保留期**
   - 90天保留期可能不足以追溯历史版本
   - 建议：重要版本自动归档到长期存储

### 边界条件

1. **容器资源限制**：GitHub Actions runner资源限制可能影响大型固件构建
2. **网络依赖**：构建过程中需要从Espressif服务器下载组件
3. **分区表格式**：验证逻辑假设标准分区表格式
4. **芯片特定**：仅支持ESP32-S3，不支持其他ESP32变种

### 改进建议

1. **测试增强**：
   - 集成Unity单元测试框架
   - 添加静态分析（Cppcheck, clang-static-analyzer）
   - 添加代码覆盖率检查

2. **构建优化**：
   - 启用ccache缓存编译产物
   - 使用self-hosted runner加速构建
   - 分离组件级并行构建

3. **验证增强**：
   - 使用esptool.py验证镜像完整性
   - 添加ELF文件分析（检查符号表、段大小）
   - 添加内存使用报告（RAM/Flash breakdown）

4. **安全扫描**：
   - 集成固件安全扫描（如CHIPSEC）
   - 检查硬编码密钥或敏感信息
   - 验证签名机制

5. **版本管理**：
   - 自动版本号生成（基于git describe）
   - 产物元数据生成（构建时间、git commit、SDK版本）
   - 与OTA系统集成的版本清单

6. **多目标支持**：
   - 扩展支持ESP32-C3、ESP32-S2等其他芯片
   - 条件编译支持不同硬件配置
