# Witness Bundle Generator (ADR-028) 研究文档

## 场景与职责

`generate-witness-bundle.sh` 是 ADR-028 (ESP32 Capability Audit & Repository Witness Record) 的实现工具，用于创建自包含的见证包（Witness Bundle）。该包作为代码库在特定提交点的可信快照，包含审计日志、测试结果、固件清单和验证脚本，供第三方验证代码库状态。

**核心职责：**
1. 收集见证文档（WITNESS-LOG、ADR-028）
2. 复制证明系统（验证脚本、预期哈希）
3. 运行 Rust 测试套件并捕获输出
4. 运行 Python 证明验证
5. 生成固件和 crate 清单
6. 创建接收方可运行的 VERIFY.sh 脚本
7. 打包为带 SHA-256 清单的 tar.gz 归档

**适用场景：**
- 代码库审计和合规验证
- 发布前的完整性检查
- 第三方安全评估
- 法律/合规证据保存

---

## 功能点目的

### 1. 见证包结构

```
witness-bundle-ADR028-{commit}.tar.gz
├── WITNESS-LOG-028.md              # 见证日志
├── ADR-028-esp32-capability-audit.md  # 审计 ADR
├── proof/                          # 证明系统
│   ├── verify.py                   # Python 验证脚本
│   ├── expected_features.sha256    # 预期哈希
│   ├── generate_reference_signal.py
│   ├── verification-output.log     # 验证输出
│   └── reference_signal_metadata.json
├── test-results/                   # 测试结果
│   ├── rust-workspace-tests.log    # 完整测试输出
│   └── summary.txt                 # 测试摘要
├── firmware-manifest/              # 固件清单
│   ├── source-line-counts.txt      # 代码行统计
│   └── source-hashes.txt           # 源文件 SHA-256
├── crate-manifest/                 # Crate 清单
│   └── versions.txt                # 版本列表
├── VERIFY.sh                       # 接收方验证脚本
└── MANIFEST.sha256                 # 包内所有文件哈希
```

### 2. 验证检查点

VERIFY.sh 执行以下检查：

| 检查项 | 验证内容 |
|--------|----------|
| 文档存在 | WITNESS-LOG-028.md 和 ADR-028 存在 |
| 证明哈希 | expected_features.sha256 文件存在 |
| 测试结果 | Rust 测试全部通过（0 failed） |
| 固件清单 | 固件源文件哈希存在 |
| Crate 清单 | Crate 版本清单存在 |
| 证明验证 | Python 验证输出包含 "VERDICT: PASS" |

---

## 具体技术实现

### 构建流程

```bash
generate-witness-bundle.sh
├── [1/7] 复制见证文档
│   ├── cp docs/WITNESS-LOG-028.md
│   └── cp docs/adr/ADR-028-esp32-capability-audit.md
├── [2/7] 复制证明系统
│   ├── cp v1/data/proof/verify.py
│   ├── cp v1/data/proof/expected_features.sha256
│   ├── cp v1/data/proof/generate_reference_signal.py
│   └── 提取 reference_signal_metadata.json
├── [3/7] 运行 Rust 测试
│   ├── cargo test --workspace --no-default-features
│   └── 提取摘要: "TOTAL: X passed, Y failed, Z ignored"
├── [4/7] 运行 Python 证明验证
│   └── python3 v1/data/proof/verify.py
├── [5/7] 生成固件清单
│   ├── wc -l firmware/esp32-csi-node/main/*.{c,h}
│   └── sha256sum firmware/esp32-csi-node/main/*.{c,h}
├── [6/7] 生成 crate 清单
│   └── 提取 rust-port/wifi-densepose-rs/crates/*/Cargo.toml 版本
├── [7/7] 创建 VERIFY.sh
└── 生成 MANIFEST.sha256 并打包
```

### 参考信号元数据提取

由于完整参考信号文件较大（~10MB），脚本仅提取元数据：

```python
python3 -c "
import json, os
with open('v1/data/proof/sample_csi_data.json') as f:
    d = json.load(f)
meta = {k: v for k, v in d.items() if k != 'frames'}
meta['frame_count'] = len(d['frames'])
meta['first_frame_keys'] = list(d['frames'][0].keys())
meta['file_size_bytes'] = os.path.getsize('v1/data/proof/sample_csi_data.json')
with open('reference_signal_metadata.json', 'w') as f:
    json.dump(meta, f, indent=2)
"
```

### VERIFY.sh 实现

验证脚本使用简单的 PASS/FAIL 计数机制：

```bash
PASS_COUNT=0
FAIL_COUNT=0

check() {
  local desc="$1" result="$2"
  if [ "$result" = "PASS" ]; then
    echo "  [PASS] $desc"
    PASS_COUNT=$((PASS_COUNT + 1))
  else
    echo "  [FAIL] $desc"
    FAIL_COUNT=$((FAIL_COUNT + 1))
  fi
}

# 最终裁决
if [ "$FAIL_COUNT" -eq 0 ]; then
  echo "  VERDICT: ALL CHECKS PASSED"
else
  echo "  VERDICT: ${FAIL_COUNT} CHECK(S) FAILED"
fi
```

---

## 关键代码路径与文件引用

### 核心变量

| 变量 | 定义 | 用途 |
|------|------|------|
| `COMMIT_SHA` | `git rev-parse HEAD` | 完整提交哈希 |
| `SHORT_SHA` | `${COMMIT_SHA:0:8}` | 短哈希用于命名 |
| `BUNDLE_NAME` | `witness-bundle-ADR028-${SHORT_SHA}` | 包名称 |
| `BUNDLE_DIR` | `dist/${BUNDLE_NAME}` | 构建目录 |
| `TIMESTAMP` | `date -u +"%Y-%m-%dT%H:%M:%SZ"` | UTC 时间戳 |

### 依赖文件

| 文件 | 路径 | 关系 |
|------|------|------|
| 见证日志 | `docs/WITNESS-LOG-028.md` | 审计记录 |
| ADR-028 | `docs/adr/ADR-028-esp32-capability-audit.md` | 审计规范 |
| 验证脚本 | `v1/data/proof/verify.py` | 证明验证 |
| 预期哈希 | `v1/data/proof/expected_features.sha256` | 参考哈希 |
| 参考信号 | `v1/data/proof/sample_csi_data.json` | 测试数据 |

### 固件清单生成

```bash
# 代码行统计
wc -l "$REPO_ROOT/firmware/esp32-csi-node/main/"*.c \
    "$REPO_ROOT/firmware/esp32-csi-node/main/"*.h \
    > "$BUNDLE_DIR/firmware-manifest/source-line-counts.txt"

# 源文件哈希
sha256sum "$REPO_ROOT/firmware/esp32-csi-node/main/"*.c \
    "$REPO_ROOT/firmware/esp32-csi-node/main/"*.h \
    > "$BUNDLE_DIR/firmware-manifest/source-hashes.txt"
```

### Crate 清单生成

```bash
for crate_dir in "$REPO_ROOT/rust-port/wifi-densepose-rs/crates/"*/; do
  crate_name="$(basename "$crate_dir")"
  if [ -f "$crate_dir/Cargo.toml" ]; then
    version=$(grep '^version' "$crate_dir/Cargo.toml" | head -1 | sed 's/.*"\(.*\)".*/\1/')
    echo "${crate_name} = ${version}" >> "$BUNDLE_DIR/crate-manifest/versions.txt"
  fi
done
```

---

## 依赖与外部交互

### 外部依赖

| 工具 | 用途 | 必需 |
|------|------|------|
| git | 获取提交哈希 | 是 |
| cargo | 运行 Rust 测试 | 是 |
| python3 | 运行证明验证 | 是 |
| sha256sum | 生成文件哈希 | 是 |
| tar | 打包归档 | 是 |
| wc | 代码行统计 | 是 |

### 外部系统交互

```
┌─────────────────┐     git     ┌─────────────────┐
│  witness-bundle │ ──────────> │   Git Repo      │
│    generator    │  rev-parse  │  (当前提交)      │
└─────────────────┘             └─────────────────┘
        │
        │ cargo test
        ▼
┌─────────────────┐
│  Rust Workspace │
│  Test Results   │
└─────────────────┘
        │
        │ python3 verify.py
        ▼
┌─────────────────┐
│  Proof System   │
│  Verification   │
└─────────────────┘
```

---

## 风险、边界与改进建议

### 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 未提交更改 | 见证包与代码不匹配 | 检查 `git status` 警告 |
| 测试失败 | 无效见证包 | 构建失败退出 |
| 工具缺失 | 部分清单缺失 | 使用 `|| true` 继续 |
| Python 不可用 | 元数据提取跳过 | 非致命警告 |

### 边界条件

1. **Git 仓库依赖**：必须在 Git 仓库内运行
2. **Rust 工具链**：需要完整的 Rust 环境运行测试
3. **测试时间**：完整测试套件可能需要数分钟
4. **固件目录**：如果固件目录不存在，跳过相关清单

### 改进建议

1. **增强验证**
   - 添加 Docker 镜像哈希记录
   - 包含 CI/CD 运行记录
   - 记录系统环境信息（OS、内核版本）

2. **数字签名**
   - 使用 GPG 对见证包签名
   - 添加签名验证到 VERIFY.sh
   - 支持硬件安全模块 (HSM)

3. **自动化集成**
   - 在发布流程中自动调用
   - 上传到安全存储（如 GCS/S3）
   - 生成区块链锚定哈希

4. **扩展覆盖**
   - 添加 Python 测试套件结果
   - 包含固件构建产物
   - 记录基准测试结果

5. **可追溯性**
   - 链接到 CI/CD 运行 ID
   - 记录使用的 Docker 镜像版本
   - 包含依赖项锁定文件

6. **合规增强**
   - 支持 SBOM（软件物料清单）生成
   - 添加许可证合规检查
   - 包含安全扫描结果
