# publish-huggingface.sh 深度研究文档

## 文件信息
- **路径**: `scripts/publish-huggingface.sh`
- **大小**: 5,577 bytes
- **类型**: Bash 发布工具
- **关联组件**: WiFi-DensePose 模型发布

---

## 一、场景与职责

### 1.1 应用场景
`publish-huggingface.sh` 是 `publish-huggingface.py` 的 Bash 等价实现，用于将 WiFi-DensePose 预训练模型发布到 HuggingFace Hub。适用于：

- **纯 shell 环境**: 无 Python 或希望减少依赖的场景
- **CI/CD 流水线**: 在 shell-based 流水线中执行发布
- **快速脚本**: 作为其他 shell 脚本的一部分调用
- **Docker 容器**: 最小化容器环境中的发布操作

### 1.2 系统职责
1. **参数解析**: 处理命令行参数和环境变量
2. **版本检测**: 通过 `git describe` 自动检测版本
3. **文件验证**: 检查必需模型文件是否存在
4. **令牌获取**: 从 Google Cloud Secrets 获取 HuggingFace API 令牌
5. **Hub 发布**: 通过内嵌 Python 代码上传模型

---

## 二、功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 实现方式 |
|---------|------|---------|
| **参数解析** | 处理 CLI 参数 | Bash `case` 语句 |
| **版本检测** | 自动检测 git 版本 | `git describe --tags --always` |
| **文件验证** | 验证模型文件完整性 | `stat` + 循环检查 |
| **GCloud 认证** | 获取 HF 令牌 | `gcloud secrets versions access` |
| **Hub 发布** | 上传模型 | 内嵌 Python 代码 |

### 2.2 预期模型文件清单

```bash
EXPECTED_FILES=(
  "pretrained-encoder.onnx"
  "pretrained-heads.onnx"
  "pretrained.rvf"
  "room-profiles.json"
  "collection-witness.json"
  "config.json"
  "README.md"
)
```

---

## 三、具体技术实现

### 3.1 参数解析实现

```bash
# 默认值设置
REPO="ruvnet/wifi-densepose-pretrained"
VERSION=""
GCLOUD_PROJECT="cognitum-20260110"
SECRET_NAME="HUGGINGFACE_API_KEY"
MODEL_DIR="dist/models"
DRY_RUN=false

# 参数解析循环
while [[ $# -gt 0 ]]; do
  case "$1" in
    --repo)       REPO="$2";       shift 2 ;;
    --version)    VERSION="$2";    shift 2 ;;
    --model-dir)  MODEL_DIR="$2";  shift 2 ;;
    --project)    GCLOUD_PROJECT="$2"; shift 2 ;;
    --secret)     SECRET_NAME="$2"; shift 2 ;;
    --dry-run)    DRY_RUN=true;    shift ;;
    -h|--help)    usage; exit 0 ;;
    *) echo "Unknown option: $1"; exit 1 ;;
  esac
done
```

### 3.2 版本自动检测

```bash
if [ -z "$VERSION" ]; then
  VERSION=$(git describe --tags --always 2>/dev/null || echo "dev")
  echo "Auto-detected version: ${VERSION}"
fi
```

### 3.3 跨平台文件大小检测

```bash
# 兼容 Linux (stat --printf) 和 macOS (stat -f)
SIZE=$(stat --printf="%s" "${MODEL_DIR}/${f}" 2>/dev/null \
    || stat -f "%z" "${MODEL_DIR}/${f}" 2>/dev/null \
    || echo "?")
```

### 3.4 Google Cloud 令牌获取

```bash
echo "Retrieving HuggingFace token from GCloud Secrets..."
HF_TOKEN=$(gcloud secrets versions access latest \
  --secret="${SECRET_NAME}" \
  --project="${GCLOUD_PROJECT}" 2>/dev/null)

if [ -z "$HF_TOKEN" ]; then
  echo "ERROR: Failed to retrieve secret..."
  exit 1
fi
```

### 3.5 内嵌 Python 发布逻辑

脚本使用 **here-document** 将 Python 代码嵌入 shell：

```bash
python3 - <<PYEOF
import os
from huggingface_hub import HfApi, login

token = os.environ.get("HF_TOKEN_OVERRIDE") or """${HF_TOKEN}"""
repo_id = "${REPO}"
model_dir = "${MODEL_DIR}"
version = "${VERSION}"

# 认证
login(token=token, add_to_git_credential=False)
api = HfApi()

# 创建仓库
api.create_repo(
    repo_id=repo_id,
    repo_type="model",
    exist_ok=True,
    private=False,
)

# 上传文件夹
commit_info = api.upload_folder(
    folder_path=model_dir,
    repo_id=repo_id,
    repo_type="model",
    commit_message=f"Upload WiFi-DensePose pretrained models ({version})",
)

# 创建标签
try:
    api.create_tag(
        repo_id=repo_id,
        repo_type="model",
        tag=version,
        tag_message=f"WiFi-DensePose pretrained models {version}",
    )
except Exception as e:
    print(f"Tag may already exist: {e}")
PYEOF
```

---

## 四、关键代码路径与文件引用

### 4.1 代码结构

```
publish-huggingface.sh
├── Shebang 和注释头
├── 默认值定义
├── 参数解析 (while/case)
├── 版本自动检测
├── 文件验证循环
├── Dry-run 处理
├── GCloud 令牌获取
├── huggingface_hub 安装检查
├── 内嵌 Python 发布代码
└── 完成提示
```

### 4.2 外部依赖

| 依赖 | 用途 | 安装方式 |
|-----|------|---------|
| `gcloud` | GCP 认证和 Secret 获取 | Google Cloud SDK |
| `python3` | 执行 Hub 上传代码 | 系统包管理器 |
| `huggingface_hub` | HuggingFace API | `pip install huggingface_hub` |
| `git` | 版本检测 | 系统包管理器 |
| `stat` | 文件大小检测 | 系统内置 |

### 4.3 相关文件

| 文件 | 关系 | 说明 |
|-----|------|------|
| `scripts/publish-huggingface.py` | Python 等价实现 | 功能完全相同的 Python 版本 |
| `dist/models/` | 默认输入目录 | 模型文件存放位置 |
| `.git/` | 版本检测 | 用于 `git describe` |

---

## 五、依赖与外部交互

### 5.1 命令行接口

```bash
# 基础用法
bash scripts/publish-huggingface.sh

# 指定仓库和版本
bash scripts/publish-huggingface.sh \
    --repo ruvnet/wifi-densepose-pretrained \
    --version v0.5.4

# 指定模型目录
bash scripts/publish-huggingface.sh --model-dir ./my-models

# 预览模式 (不上传)
bash scripts/publish-huggingface.sh --dry-run

# 指定 GCP 项目
bash scripts/publish-huggingface.sh \
    --project my-project \
    --secret MY_HF_TOKEN

# 显示帮助
bash scripts/publish-huggingface.sh --help
```

### 5.2 退出码

| 退出码 | 含义 |
|-------|------|
| 0 | 成功 |
| 1 | 未知选项或错误 |

### 5.3 与外部系统的交互

```
┌─────────────────────────┐
│ publish-huggingface.sh  │
└───────────┬─────────────┘
            │
    ┌───────┼───────┐
    ▼       ▼       ▼
┌───────┐ ┌─────┐ ┌─────────────┐
│gcloud │ │ git │ │  python3    │
│       │ │     │ │  (embedded) │
└───┬───┘ └──┬──┘ └──────┬──────┘
    │        │           │
    ▼        ▼           ▼
┌─────────────────┐ ┌─────────────────┐
│  Google Cloud   │ │  HuggingFace    │
│  Secret Manager │ │     Hub         │
└─────────────────┘ └─────────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 Shell 特定风险
| 风险 | 描述 | 影响 |
|-----|------|------|
| **空格处理** | 路径含空格可能出错 | 需要引号包裹 |
| **跨平台差异** | stat 命令语法不同 | 已实现兼容处理 |
| **Python 版本** | 系统 Python 版本不确定 | 使用 python3 命令 |

#### 6.1.2 认证风险
| 风险 | 描述 | 缓解措施 |
|-----|------|---------|
| **令牌泄露** | 令牌在 shell 历史中 | 使用环境变量覆盖 |
| **GCloud 未登录** | 用户未认证 | 错误提示和退出 |

### 6.2 边界条件

```bash
# 文件计数限制
FILE_COUNT=$(find "${MODEL_DIR}" -maxdepth 1 -type f | wc -l)
if [ "$FILE_COUNT" -eq 0 ]; then
  echo "ERROR: No files found..."
  exit 1
fi

# 版本回退
git describe --tags --always 2>/dev/null || echo "dev"

# 跨平台 stat
stat --printf="%s" ... 2>/dev/null || stat -f "%z" ... 2>/dev/null || echo "?"
```

### 6.3 改进建议

#### 6.3.1 功能增强
1. **配置文件支持**: 从 YAML/JSON 读取配置
2. **批量发布**: 支持多模型同时发布
3. **发布前钩子**: 执行测试或验证脚本
4. **通知集成**: 发布成功后发送通知

#### 6.3.2 健壮性改进
```bash
# 建议: 更严格的错误处理
set -euo pipefail

# 建议: 路径引号处理
MODEL_DIR="${MODEL_DIR:-dist/models}"
if [[ ! -d "$MODEL_DIR" ]]; then
    echo "ERROR: Model directory not found: $MODEL_DIR"
    exit 1
fi
```

### 6.4 与 Python 版本的对比

| 特性 | Bash 版本 | Python 版本 |
|-----|----------|------------|
| 依赖 | gcloud, python3 | python3 + 包 |
| 启动速度 | 快 | 稍慢 |
| 错误处理 | 有限 | 完善 |
| 可维护性 | 一般 | 好 |
| 功能扩展 | 困难 | 容易 |
| 跨平台 | 需适配 | 更好 |

### 6.5 测试建议

```bash
# 基础测试
bash scripts/publish-huggingface.sh --dry-run

# 帮助测试
bash scripts/publish-huggingface.sh --help

# 指定目录测试
bash scripts/publish-huggingface.sh --model-dir ./test-models --dry-run

# 验证文件检查
mkdir -p /tmp/test-models
touch /tmp/test-models/config.json
bash scripts/publish-huggingface.sh --model-dir /tmp/test-models --dry-run
```

---

## 七、调用关系图

```
┌─────────────────────────────────────────────────────────────┐
│              publish-huggingface.sh                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              参数解析 (while/case)                   │   │
│  │  --repo, --version, --model-dir, --project, etc.    │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│              ┌────────────┼────────────┐                   │
│              ▼            ▼            ▼                   │
│  ┌────────────────┐ ┌──────────┐ ┌──────────────┐          │
│  │ 版本检测 (git) │ │文件验证  │ │ GCloud 认证  │          │
│  └────────────────┘ └────┬─────┘ └──────┬───────┘          │
│                          │              │                   │
│                          ▼              ▼                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Dry-run 检查                            │   │
│  │  true  -> 显示预览并退出                             │   │
│  │  false -> 继续发布                                   │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              内嵌 Python 代码                        │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐   │   │
│  │  │  login  │ │ create  │ │ upload  │ │ create  │   │   │
│  │  │         │ │  _repo  │ │ _folder │ │  _tag   │   │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 八、总结

`publish-huggingface.sh` 是 RuView 项目中模型发布的 Bash 实现，与 Python 版本功能等价：

1. **轻量级**: 仅依赖 gcloud 和 python3
2. **跨平台**: 兼容 Linux 和 macOS
3. **自动化**: 自动版本检测和文件验证
4. **安全**: 从 Google Cloud Secret Manager 获取令牌

该脚本适用于 shell-based CI/CD 环境或偏好 shell 脚本的用户，与 `publish-huggingface.py` 提供了实现选择。
