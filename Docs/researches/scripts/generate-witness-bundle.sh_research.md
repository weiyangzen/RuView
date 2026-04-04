# Witness Bundle Generator 研究文档

## 文件信息
- **路径**: `scripts/generate-witness-bundle.sh`
- **大小**: 9,170 bytes
- **类型**: Bash 打包脚本
- **关联 ADR**: ADR-028 (ESP32 Capability Audit)

---

## 1. 场景与职责

### 1.1 使用场景

`generate-witness-bundle.sh` 是一个审计追踪和证据打包工具，用于创建自包含的"见证包"（Witness Bundle）。主要应用场景：

1. **合规审计**: 为 ESP32 固件能力审计生成可验证的证据包
2. **版本发布**: 创建包含测试结果的发布工件
3. **第三方验证**: 允许独立验证者重现和验证项目状态
4. **法律证据**: 提供防篡改的技术证据链

### 1.2 核心职责

- 收集见证日志和架构决策记录 (ADR)
- 执行 Rust 测试套件并捕获结果
- 运行 Python 证明验证
- 生成固件和 crate 清单
- 创建可执行的验证脚本 (VERIFY.sh)
- 打包为带 SHA-256 清单的 tar.gz 归档

---

## 2. 功能点目的

### 2.1 见证包内容

| 组件 | 来源 | 用途 |
|------|------|------|
| `WITNESS-LOG-028.md` | `docs/` | 人工审计日志 |
| `ADR-028-esp32-capability-audit.md` | `docs/adr/` | 架构决策记录 |
| `proof/` | `v1/data/proof/` | 证明验证系统 |
| `test-results/` | 运行时生成 | Rust 测试结果 |
| `firmware-manifest/` | `firmware/` | 固件源代码清单 |
| `crate-manifest/` | `rust-port/` | Crate 版本清单 |
| `VERIFY.sh` | 脚本生成 | 验证脚本 |
| `MANIFEST.sha256` | 脚本生成 | 文件哈希清单 |

### 2.2 证明系统组件

```
proof/
├── verify.py                    # Python 证明验证脚本
├── expected_features.sha256     # 期望特征哈希
├── generate_reference_signal.py # 参考信号生成器
└── reference_signal_metadata.json # 信号元数据（提取）
```

### 2.3 VERIFY.sh 检查项

生成的验证脚本执行 6 项检查：

1. **见证文档存在性**: WITNESS-LOG-028.md, ADR-028
2. **证明哈希文件**: expected_features.sha256
3. **测试结果**: Rust 测试通过状态
4. **固件清单**: 源代码哈希数量
5. **Crate 清单**: crate 版本信息
6. **证明验证**: Python 验证输出 PASS

---

## 3. 具体技术实现

### 3.1 包生成流程

```bash
# 1. 初始化
COMMIT_SHA=$(git rev-parse HEAD)
BUNDLE_NAME="witness-bundle-ADR028-${SHORT_SHA}"

# 2. 复制见证文档
cp docs/WITNESS-LOG-028.md $BUNDLE_DIR/
cp docs/adr/ADR-028-esp32-capability-audit.md $BUNDLE_DIR/

# 3. 复制证明系统
cp v1/data/proof/verify.py $BUNDLE_DIR/proof/
cp v1/data/proof/expected_features.sha256 $BUNDLE_DIR/proof/

# 4. 执行 Rust 测试
cd rust-port/wifi-densepose-rs
cargo test --workspace --no-default-features 2>&1 | tee test-results/rust-workspace-tests.log

# 5. 执行 Python 验证
python3 v1/data/proof/verify.py 2>&1 | tee proof/verification-output.log

# 6. 生成固件清单
sha256sum firmware/esp32-csi-node/main/*.{c,h} > firmware-manifest/source-hashes.txt

# 7. 生成 crate 清单
for crate in rust-port/wifi-densepose-rs/crates/*/; do
    extract version from Cargo.toml
done

# 8. 创建 VERIFY.sh
# 9. 生成 MANIFEST.sha256
# 10. 打包 tar.gz
```

### 3.2 参考信号元数据提取

由于完整参考信号文件较大 (~10MB)，脚本仅提取元数据：

```python
import json, os
with open('v1/data/proof/sample_csi_data.json') as f:
    d = json.load(f)

meta = {k: v for k, v in d.items() if k != 'frames'}
meta['frame_count'] = len(d['frames'])
meta['first_frame_keys'] = list(d['frames'][0].keys())
meta['file_size_bytes'] = os.path.getsize(...)
```

### 3.3 测试摘要生成

```bash
# 从 cargo test 输出提取统计
grep "^test result" rust-workspace-tests.log | \
  awk '{p+=$4; f+=$6; i+=$8} END {printf "TOTAL: %d passed, %d failed, %d ignored\n", p, f, i}' \
  > test-results/summary.txt
```

---

## 4. 关键代码路径与文件引用

### 4.1 脚本内部结构

```
generate-witness-bundle.sh
├── 配置 (lines 10-17)
│   ├── REPO_ROOT
│   ├── COMMIT_SHA
│   └── BUNDLE_NAME/DIR
├── [1/7] 见证文档 (lines 31-35)
├── [2/7] 证明系统 (lines 38-56)
│   └── Python 元数据提取
├── [3/7] Rust 测试 (lines 59-70)
│   └── 摘要统计
├── [4/7] Python 验证 (lines 73-76)
├── [5/7] 固件清单 (lines 79-94)
│   └── 行数统计 + SHA256
├── [6/7] Crate 清单 (lines 97-108)
│   └── 版本提取
├── [7/7] VERIFY.sh (lines 111-199)
│   └── 验证逻辑
├── 清单生成 (lines 202-210)
└── 打包输出 (lines 213-227)
```

### 4.2 依赖的外部文件

| 文件 | 用途 |
|------|------|
| `docs/WITNESS-LOG-028.md` | 见证日志 |
| `docs/adr/ADR-028-esp32-capability-audit.md` | ADR 文档 |
| `v1/data/proof/verify.py` | 证明验证 |
| `v1/data/proof/expected_features.sha256` | 期望哈希 |
| `v1/data/proof/generate_reference_signal.py` | 信号生成器 |
| `v1/data/proof/sample_csi_data.json` | 参考信号 |
| `rust-port/wifi-densepose-rs/Cargo.toml` | 工作区配置 |
| `firmware/esp32-csi-node/main/*.{c,h}` | 固件源码 |

### 4.3 输出结构

```
dist/
└── witness-bundle-ADR028-{SHORT_SHA}.tar.gz
    └── witness-bundle-ADR028-{SHORT_SHA}/
        ├── WITNESS-LOG-028.md
        ├── ADR-028-esp32-capability-audit.md
        ├── MANIFEST.sha256
        ├── VERIFY.sh
        ├── proof/
        │   ├── verify.py
        │   ├── expected_features.sha256
        │   ├── generate_reference_signal.py
        │   ├── reference_signal_metadata.json
        │   └── verification-output.log
        ├── test-results/
        │   ├── rust-workspace-tests.log
        │   └── summary.txt
        ├── firmware-manifest/
        │   ├── source-line-counts.txt
        │   └── source-hashes.txt
        └── crate-manifest/
            └── versions.txt
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 工具 | 用途 |
|------|------|
| git | 获取 commit SHA |
| cargo | 执行 Rust 测试 |
| python3 | 执行证明验证和元数据提取 |
| sha256sum | 生成文件哈希 |
| tar | 打包归档 |
| wc | 统计代码行数 |

### 5.2 项目依赖

```
generate-witness-bundle.sh
    ├── docs/WITNESS-LOG-028.md
    ├── docs/adr/ADR-028-esp32-capability-audit.md
    ├── v1/data/proof/verify.py
    │   └── imports: src.hardware.csi_extractor
    │       └── src.core.csi_processor
    ├── rust-port/wifi-densepose-rs/
    │   └── cargo test --workspace
    └── firmware/esp32-csi-node/main/
        └── *.{c,h} source files
```

### 5.3 验证流程

```
接收者流程:
1. 解压 witness-bundle-ADR028-*.tar.gz
2. cd witness-bundle-ADR028-*/
3. bash VERIFY.sh
   ├── 检查文档存在性
   ├── 验证证明哈希
   ├── 检查测试结果
   ├── 验证固件清单
   ├── 检查 crate 版本
   └── 确认证明验证 PASS
4. 查看 VERDICT
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 未提交的更改 | 包与代码不匹配 | 在干净工作区运行 |
| 测试失败 | 包包含失败证据 | VERIFY.sh 会标记 |
| Python 依赖缺失 | 验证无法运行 | 记录依赖要求 |
| 固件目录不存在 | 清单不完整 | 条件检查 |

### 6.2 边界条件

1. **Git 状态**: 需要干净的 git 历史获取正确 commit SHA
2. **Rust 工具链**: 需要安装 cargo 和正确工具链
3. **Python 环境**: 需要 numpy 和项目依赖
4. **文件权限**: VERIFY.sh 需要可执行权限

### 6.3 改进建议

1. **数字签名**:
   ```bash
   # 添加 GPG 签名
   gpg --detach-sign -a witness-bundle-ADR028-${SHORT_SHA}.tar.gz
   ```

2. **时间戳服务**:
   ```bash
   # 集成 RFC 3161 时间戳
   curl -X POST https://timestamp.digicert.com ...
   ```

3. **SBOM 生成**:
   ```bash
   # 生成软件物料清单
   cargo sbom > crate-manifest/sbom.json
   ```

4. **自动化 CI**:
   ```yaml
   # GitHub Actions 集成
   - name: Generate Witness Bundle
     run: bash scripts/generate-witness-bundle.sh
   - name: Upload Artifact
     uses: actions/upload-artifact@v3
   ```

5. **增量更新**:
   ```bash
   # 支持差异包生成
   --diff-from PREVIOUS_BUNDLE
   ```

6. **多架构支持**:
   ```bash
   # 为不同目标生成验证脚本
   VERIFY.sh      # Linux/macOS
   VERIFY.ps1     # Windows PowerShell
   VERIFY.py      # 跨平台 Python
   ```

7. **区块链锚定**:
   ```bash
   # 将 MANIFEST.sha256 发布到区块链
   # 提供不可篡改的时间证明
   ```

8. **增强验证**:
   ```bash
   # 添加更多检查
   - 代码覆盖率阈值
   - 安全扫描结果
   - 性能基准对比
   ```

### 6.4 使用示例

```bash
# 生成见证包
bash scripts/generate-witness-bundle.sh

# 输出位置
dist/witness-bundle-ADR028-a1b2c3d4.tar.gz

# 验证包内容
tar tzf dist/witness-bundle-ADR028-*.tar.gz

# 第三方验证
tar xzf dist/witness-bundle-ADR028-*.tar.gz
cd witness-bundle-ADR028-*/
bash VERIFY.sh
```

---

## 附录: VERIFY.sh 输出示例

```
================================================================
  WiFi-DensePose Witness Bundle Verification
================================================================

  [PASS] Witness log present
  [PASS] ADR-028 present
  [PASS] Proof hash file present
  Expected hash: a1b2c3d4e5f6...
  Test summary: TOTAL: 156 passed, 0 failed, 3 ignored
  [PASS] All Rust tests passed
  [PASS] Firmware source hashes (24 files)
  [PASS] Crate manifest (15 crates)
  [PASS] Python proof verification PASS

================================================================
  Results: 6 passed, 0 failed
  VERDICT: ALL CHECKS PASSED
================================================================
```
