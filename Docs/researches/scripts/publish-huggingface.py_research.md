# publish-huggingface.py 深度研究文档

## 文件信息
- **路径**: `scripts/publish-huggingface.py`
- **大小**: 7,963 bytes
- **类型**: Python 3 发布工具
- **关联组件**: WiFi-DensePose 模型发布

---

## 一、场景与职责

### 1.1 应用场景
`publish-huggingface.py` 是 WiFi-DensePose 预训练模型的**HuggingFace Hub 发布工具**，用于将训练好的模型文件自动上传到 HuggingFace 模型仓库。

**核心应用场景包括：**
- **模型版本发布**: 将新训练的模型发布到 HuggingFace Hub
- **CI/CD 集成**: 在训练完成后自动发布模型
- **多环境部署**: 支持从 Google Cloud Secrets 获取认证令牌
- **版本管理**: 自动从 git tags 检测版本号

### 1.2 系统职责
1. **安全令牌获取**: 从 Google Cloud Secret Manager 获取 HuggingFace API 令牌
2. **模型验证**: 检查必需模型文件是否存在
3. **仓库管理**: 创建 HuggingFace 仓库（如不存在）
4. **文件上传**: 上传模型文件夹到 Hub
5. **版本标记**: 为发布创建 git tag

---

## 二、功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 关键函数 |
|---------|------|---------|
| **GCloud 认证** | 从 GCP Secret Manager 获取 HF 令牌 | `get_token_from_gcloud()` |
| **版本检测** | 自动检测 git 版本标签 | `auto_version()` |
| **模型验证** | 验证必需文件完整性 | `validate_model_dir()` |
| **Hub 发布** | 上传模型到 HuggingFace | `publish()` |

### 2.2 预期模型文件清单

```python
EXPECTED_FILES = [
    "pretrained-encoder.onnx",    # ONNX 编码器模型
    "pretrained-heads.onnx",      # ONNX 检测头模型
    "pretrained.rvf",             # RuVector 格式模型
    "room-profiles.json",         # 房间配置文件
    "collection-witness.json",    # 见证链数据
    "config.json",                # 模型配置
    "README.md",                  # 模型文档
]
```

---

## 三、具体技术实现

### 3.1 Google Cloud 认证流程

```python
def get_token_from_gcloud(
    project: str = "cognitum-20260110",
    secret: str = "HUGGINGFACE_API_KEY",
) -> str:
    # 方法 1: gcloud CLI (无需额外依赖)
    result = subprocess.run([
        "gcloud", "secrets", "versions", "access", "latest",
        f"--secret={secret}",
        f"--project={project}",
    ], capture_output=True, text=True, timeout=30)
    
    # 方法 2: Python SDK (gcloud 不可用时)
    from google.cloud import secretmanager
    client = secretmanager.SecretManagerServiceClient()
    name = f"projects/{project}/secrets/{secret}/versions/latest"
    response = client.access_secret_version(request={"name": name})
    return response.payload.data.decode("utf-8").strip()
```

### 3.2 版本自动检测

```python
def auto_version() -> str:
    """Detect version from git describe."""
    result = subprocess.run(
        ["git", "describe", "--tags", "--always"],
        capture_output=True, text=True, timeout=10
    )
    if result.returncode == 0:
        return result.stdout.strip()
    return "dev"
```

**版本格式:**
- 有标签: `v0.5.4`
- 无标签: `abc1234` (commit hash)
- 失败: `dev`

### 3.3 HuggingFace Hub 发布流程

```python
def publish(repo_id, model_dir, version, token, dry_run=False):
    # 1. 安装/导入 huggingface_hub
    from huggingface_hub import HfApi, login
    
    # 2. 认证
    login(token=token, add_to_git_credential=False)
    api = HfApi()
    
    # 3. 创建仓库 (如不存在)
    api.create_repo(
        repo_id=repo_id,
        repo_type="model",
        exist_ok=True,
        private=False,
    )
    
    # 4. 上传文件夹
    commit_info = api.upload_folder(
        folder_path=str(model_dir),
        repo_id=repo_id,
        repo_type="model",
        commit_message=f"Upload WiFi-DensePose pretrained models ({version})",
    )
    
    # 5. 创建版本标签
    api.create_tag(
        repo_id=repo_id,
        repo_type="model",
        tag=version,
        tag_message=f"WiFi-DensePose pretrained models {version}",
    )
```

### 3.4 模型验证逻辑

```python
def validate_model_dir(model_dir: Path) -> list[Path]:
    found = []
    missing = []
    
    # 检查必需文件
    for fname in EXPECTED_FILES:
        path = model_dir / fname
        if path.is_file():
            found.append(path)
        else:
            missing.append(fname)
    
    # 收集额外文件
    for path in sorted(model_dir.iterdir()):
        if path.is_file() and path.name not in EXPECTED_FILES:
            found.append(path)
    
    return found
```

---

## 四、关键代码路径与文件引用

### 4.1 代码结构

```
publish-huggingface.py
├── 常量定义
│   └── EXPECTED_FILES - 必需模型文件列表
├── get_token_from_gcloud() - GCP 认证
├── auto_version() - 版本检测
├── validate_model_dir() - 模型验证
├── publish() - Hub 发布
└── main() - CLI 入口
    ├── 参数解析
    ├── 目录验证
    ├── 令牌获取
    └── 发布执行
```

### 4.2 外部依赖

| 依赖 | 用途 | 安装方式 |
|-----|------|---------|
| `huggingface_hub` | HuggingFace API 客户端 | `pip install huggingface_hub` |
| `google-cloud-secret-manager` | GCP Secret Manager (备选) | `pip install google-cloud-secret-manager` |
| `gcloud` CLI | GCP 认证 (首选) | Google Cloud SDK |
| `git` | 版本检测 | 系统包管理器 |

### 4.3 相关文件

| 文件 | 关系 | 说明 |
|-----|------|------|
| `scripts/publish-huggingface.sh` | Bash 等价实现 | 相同功能的 shell 脚本 |
| `dist/models/` | 默认输入目录 | 模型文件存放位置 |
| `.git/` | 版本检测 | 用于 `git describe` |

---

## 五、依赖与外部交互

### 5.1 命令行接口

```bash
# 基础用法
python scripts/publish-huggingface.py

# 指定仓库和版本
python scripts/publish-huggingface.py \
    --repo ruvnet/wifi-densepose-pretrained \
    --version v0.5.4

# 指定模型目录
python scripts/publish-huggingface.py --model-dir ./my-models

# 直接提供令牌 (跳过 GCloud)
python scripts/publish-huggingface.py --token hf_xxxxx

# 预览模式 (不上传)
python scripts/publish-huggingface.py --dry-run

# 指定 GCP 项目
python scripts/publish-huggingface.py \
    --project my-project \
    --secret MY_HF_TOKEN
```

### 5.2 环境变量

| 变量 | 说明 | 优先级 |
|-----|------|-------|
| `HF_TOKEN` | HuggingFace 令牌 | 命令行 > 环境变量 > GCloud |
| `GOOGLE_APPLICATION_CREDENTIALS` | GCP 服务账号密钥 | 用于 Python SDK 认证 |

### 5.3 与 HuggingFace Hub 的交互

```
┌─────────────────────┐
│ publish-huggingface │
│       .py           │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐     ┌─────────────────────┐
│  Google Cloud       │     │  HuggingFace Hub    │
│  Secret Manager     │     │                     │
│  (cognitum-20260110)│     │  ┌───────────────┐  │
│                     │     │  │ ruvnet/       │  │
│  HUGGINGFACE_API_KEY│────>│  │ wifi-densepose│  │
│                     │     │  │ -pretrained   │  │
└─────────────────────┘     │  └───────────────┘  │
                            │                     │
                            │  - Model files      │
                            │  - Version tags     │
                            │  - Public access    │
                            └─────────────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 认证风险
| 风险 | 描述 | 影响 |
|-----|------|------|
| **令牌泄露** | 令牌可能在日志中暴露 | 仓库被恶意访问 |
| **GCloud 未认证** | 用户未登录 gcloud | 脚本失败 |
| **权限不足** | 令牌无写权限 | 上传失败 |

#### 6.1.2 发布风险
| 风险 | 描述 | 缓解措施 |
|-----|------|---------|
| **版本冲突** | Tag 已存在 | 捕获异常并继续 |
| **大文件上传** | 模型文件过大 | Hub 自动处理分片 |
| **网络中断** | 上传中途失败 | 重新运行脚本 |

### 6.2 边界条件

```python
# 超时设置
GCLOUD_TIMEOUT = 30  # 秒
GIT_TIMEOUT = 10     # 秒

# 默认配置
DEFAULT_REPO = "ruvnet/wifi-densepose-pretrained"
DEFAULT_PROJECT = "cognitum-20260110"
DEFAULT_SECRET = "HUGGINGFACE_API_KEY"
DEFAULT_MODEL_DIR = "dist/models"

# 仓库类型
repo_type = "model"  # 固定为模型仓库
private = False      # 公开仓库
```

### 6.3 改进建议

#### 6.3.1 功能增强
1. **模型卡生成**: 自动从训练元数据生成 README.md
2. **多仓库支持**: 同时发布到多个 Hub (HuggingFace, ModelScope)
3. **签名验证**: 上传前对模型进行签名
4. **回滚机制**: 支持撤销发布

#### 6.3.2 安全改进
```python
# 建议: 支持从环境变量读取令牌
token = args.token or os.environ.get('HF_TOKEN')

# 建议: 令牌权限检查
def check_token_permissions(token):
    api = HfApi(token=token)
    # 验证写权限
```

#### 6.3.3 用户体验
1. **上传进度条**: 显示文件上传进度
2. **差异检测**: 仅上传变更的文件
3. **并行上传**: 多文件同时上传
4. **发布检查清单**: 强制完成检查项后才允许发布

### 6.4 测试建议

```bash
# 基础测试
python scripts/publish-huggingface.py --dry-run

# 指定目录测试
python scripts/publish-huggingface.py \
    --model-dir ./test-models \
    --dry-run

# 直接令牌测试
python scripts/publish-huggingface.py \
    --token $HF_TOKEN \
    --repo myuser/test-model \
    --dry-run
```

---

## 七、调用关系图

```
┌─────────────────────────────────────────────────────────────┐
│              publish-huggingface.py                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │   main()    │--->│  argparse   │--->│  validate   │     │
│  └──────┬──────┘    └─────────────┘    └─────────────┘     │
│         │                                                    │
│         ├────────────────┬────────────────┐                 │
│         ▼                ▼                ▼                 │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐        │
│  │ auto_version │ │ validate_    │ │ get_token_   │        │
│  │              │ │ model_dir    │ │ from_gcloud  │        │
│  └──────┬───────┘ └──────┬───────┘ └──────┬───────┘        │
│         │                │                │                 │
│         └────────────────┴────────────────┘                 │
│                          │                                  │
│                          ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    publish()                         │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐   │   │
│  │  │  login  │ │ create  │ │ upload  │ │ create  │   │   │
│  │  │         │ │  _repo  │ │ _folder │ │  _tag   │   │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘   │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│                  ┌─────────────────┐                        │
│                  │  HuggingFace    │                        │
│                  │     Hub         │                        │
│                  └─────────────────┘                        │
└─────────────────────────────────────────────────────────────┘
```

---

## 八、总结

`publish-huggingface.py` 是 RuView 项目中模型发布的核心工具，实现了：

1. **安全认证**: 从 Google Cloud Secret Manager 获取令牌
2. **自动版本**: 从 git tags 自动检测版本号
3. **完整性检查**: 验证必需模型文件
4. **一键发布**: 简化 HuggingFace Hub 发布流程

该工具与 `publish-huggingface.sh` 功能等价，提供了 Python 实现的选择，便于在 Python 生态系统中集成。
