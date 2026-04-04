# release-v0.5.4.sh 研究文档

## 场景与职责

`release-v0.5.4.sh` 是 RuView 项目中 ESP32-S3 CSI 固件的发布脚本，专门用于 **v0.5.4-esp32** 版本的发布流程。该脚本在固件构建完成且所有测试通过后执行，负责收集构建产物、生成校验和、准备分发目录，并提供后续发布步骤的指导。

**核心职责：**
- 验证固件构建产物完整性
- 创建版本化的分发目录结构
- 生成 SHA-256 校验和文件
- 输出构建产物大小统计
- 提供完整的发布操作指引（刷写、标签、推送、GitHub Release）

---

## 功能点目的

### 1. 构建产物验证
确保所有必需的固件二进制文件已正确生成，避免发布不完整或损坏的固件。

### 2. 版本化分发
创建 `dist/v0.5.4-esp32/` 目录，将构建产物按版本隔离，便于历史版本管理和回滚。

### 3. 完整性校验
生成 `SHA256SUMS.txt` 文件，用户可验证下载的固件未被篡改。

### 4. 发布流程标准化
脚本内嵌完整的发布步骤说明，确保团队成员遵循一致的发布流程。

---

## 具体技术实现

### 关键流程

```
┌─────────────────────────────────────────────────────────────┐
│  1. 前置检查                                                 │
│     ────────────                                             │
│     验证以下构建产物存在：                                   │
│     - esp32-csi-node.bin (主固件)                           │
│     - bootloader/bootloader.bin (引导加载程序)              │
│     - partition_table/partition-table.bin (分区表)          │
│     - ota_data_initial.bin (OTA 初始数据)                   │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  2. 创建分发目录                                             │
│     ────────────────                                         │
│     mkdir -p dist/v0.5.4-esp32                               │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  3. 复制构建产物                                             │
│     ────────────────                                         │
│     复制所有 .bin 文件到分发目录                             │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  4. 生成 SHA-256 校验和                                      │
│     ─────────────────────                                    │
│     cd dist/v0.5.4-esp32                                     │
│     sha256sum *.bin > SHA256SUMS.txt                         │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  5. 输出统计信息                                             │
│     ────────────────                                         │
│     - 显示 SHA256SUMS.txt 内容                              │
│     - 显示各二进制文件大小 (ls -lh)                         │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  6. 发布指引                                                 │
│     ────────────                                             │
│     输出后续步骤：                                           │
│     1. 刷写命令 (esptool.py)                                │
│     2. Git 标签创建                                         │
│     3. 标签推送到远程                                       │
│     4. GitHub Release 创建                                  │
└─────────────────────────────────────────────────────────────┘
```

### 关键变量

```bash
TAG="v0.5.4-esp32"                                          # 版本标签
BUILD_DIR="firmware/esp32-csi-node/build"                   # 构建目录
DIST_DIR="dist/${TAG}"                                      # 分发目录
```

### 构建产物清单

| 文件 | 路径 | 刷写偏移 | 说明 |
|------|------|----------|------|
| bootloader.bin | `build/bootloader/bootloader.bin` | 0x0 | ESP32-S3 引导加载程序 |
| partition-table.bin | `build/partition_table/partition-table.bin` | 0x8000 | 分区表定义 |
| ota_data_initial.bin | `build/ota_data_initial.bin` | 0xd000 | OTA 初始数据区 |
| esp32-csi-node.bin | `build/esp32-csi-node.bin` | 0x10000 | 主应用程序固件 |

### 刷写命令

脚本输出的 esptool.py 刷写命令：
```bash
esptool.py --chip esp32s3 --port COM9 write_flash \
    0x0      bootloader.bin \
    0x8000   partition-table.bin \
    0xd000   ota_data_initial.bin \
    0x10000  esp32-csi-node.bin
```

### GitHub Release 命令

```bash
gh release create v0.5.4-esp32 \
    dist/v0.5.4-esp32/*.bin \
    dist/v0.5.4-esp32/SHA256SUMS.txt \
    --title 'ESP32-S3 CSI Firmware v0.5.4-esp32 — Cognitum Seed Integration' \
    --notes-file -
```

---

## 关键代码路径与文件引用

### 本脚本结构

| 部分 | 行号 | 功能 |
|------|------|------|
| Shebang & 注释 | 1-10 | 脚本说明和前置条件 |
| 安全设置 | 12 | `set -euo pipefail` |
| 变量定义 | 14-16 | TAG, BUILD_DIR, DIST_DIR |
| 构建产物验证 | 20-31 | for 循环检查 4 个必需文件 |
| 创建分发目录 | 34 | `mkdir -p` |
| 复制二进制 | 37-40 | `cp` 命令 |
| 生成校验和 | 43-47 | `sha256sum` 和 `cat` |
| 输出大小 | 50-52 | `ls -lh` |
| 发布指引 | 55-61 | echo 后续步骤 |

### 依赖的构建产物

| 文件路径 | 生成来源 |
|----------|----------|
| `firmware/esp32-csi-node/build/esp32-csi-node.bin` | `idf.py build` |
| `firmware/esp32-csi-node/build/bootloader/bootloader.bin` | ESP-IDF 引导程序构建 |
| `firmware/esp32-csi-node/build/partition_table/partition-table.bin` | 分区表生成 |
| `firmware/esp32-csi-node/build/ota_data_initial.bin` | OTA 数据初始化 |

---

## 依赖与外部交互

### 系统依赖

| 依赖 | 用途 | 安装 |
|------|------|------|
| `sha256sum` | 生成文件校验和 | coreutils (Linux) / 内置 (macOS) |
| `ls` | 显示文件大小 | coreutils |
| `esptool.py` | 固件刷写（输出指引中） | `pip install esptool` |
| `gh` | GitHub CLI（输出指引中） | GitHub 官方安装 |

### 前置条件

脚本头部注释明确的前置条件：
1. 固件构建已完成：`firmware/esp32-csi-node/build/esp32-csi-node.bin` (8MB build)
2. 所有 Rust 测试通过：1,031+
3. Python proof VERDICT: PASS

### 外部调用关系

```
release-v0.5.4.sh
    ├── sha256sum (生成校验和)
    ├── ls (显示文件信息)
    └── 输出指引:
        ├── esptool.py (刷写固件)
        ├── git tag (创建标签)
        ├── git push (推送标签)
        └── gh release create (GitHub Release)
```

---

## 风险、边界与改进建议

### 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 构建产物缺失 | 发布不完整 | 前置检查，缺失时退出并提示 |
| 版本号硬编码 | 复用困难 | 需为每个版本创建新脚本 |
| 刷写端口硬编码 | 用户可能使用不同端口 | 输出示例命令，用户自行调整 |
| 无自动签名 | 安全性依赖 SHA256 | 建议添加 GPG 签名步骤 |

### 边界条件

1. **版本特异性**：脚本硬编码 `v0.5.4-esp32`，不能通用于其他版本
2. **平台假设**：刷写命令示例使用 Windows 风格端口 `COM9`
3. **单平台构建**：假设构建产物来自单平台（ESP32-S3）
4. **无回滚机制**：发布后无内置回滚流程

### 改进建议

1. **版本参数化**：接受版本号作为参数，支持任意版本发布
   ```bash
   ./release.sh --version v0.5.5-esp32
   ```

2. **自动检测端口**：检测常见串口并提供选择

3. **添加 GPG 签名**：
   ```bash
   gpg --armor --detach-sign SHA256SUMS.txt
   ```

4. **集成 CI**：与 GitHub Actions 集成，自动触发 Release

5. **生成 Release Notes**：从 CHANGELOG 自动提取版本说明

6. **多平台支持**：支持生成 Windows/macOS/Linux 的刷写脚本

7. **版本冲突检查**：检查 Git tag 是否已存在，避免重复发布

8. **产物压缩**：提供 `.zip` / `.tar.gz` 打包选项

9. **自动上传**：集成 `gh release create` 的自动执行选项

10. **回滚脚本**：配套创建 `rollback-v0.5.4.sh` 用于紧急回滚
