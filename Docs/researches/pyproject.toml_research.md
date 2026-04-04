# pyproject.toml 深度研究文档

## 1. 场景与职责

### 1.1 定位与目标
`pyproject.toml` 是 WiFi-DensePose 项目的 **Python 包核心配置文件**，遵循 PEP 517/518 标准，定义了项目的元数据、依赖、构建系统、工具配置等。它是现代 Python 项目的标准配置入口，替代了传统的 `setup.py` + `setup.cfg` + 多个工具配置文件的分散模式。

### 1.2 使用场景
- **包安装**: `pip install -e .` 开发模式安装
- **依赖管理**: `pip install .` 或 `pip install -r requirements.txt`
- **构建分发**: `python -m build` 生成 wheel/sdist
- **工具配置**: Black、isort、mypy、pytest 等工具的统一配置
- **CI/CD**: 自动化测试、构建、发布的配置基础

### 1.3 核心职责
1. **项目元数据**: 名称、版本、作者、许可证、分类器等
2. **依赖声明**: 运行时依赖和可选依赖组
3. **构建系统**: 定义构建后端 (setuptools)
4. **入口点**: CLI 命令和插件入口
5. **工具配置**: 代码格式化、类型检查、测试等工具配置

---

## 2. 功能点目的

### 2.1 配置区块概览

| 区块 | 标准 | 用途 |
|------|------|------|
| `[build-system]` | PEP 517/518 | 定义构建系统要求 |
| `[project]` | PEP 621 | 项目元数据和核心依赖 |
| `[project.optional-dependencies]` | PEP 621 | 可选依赖组 |
| `[project.urls]` | PEP 621 | 项目相关 URL |
| `[project.scripts]` | PEP 621 | CLI 入口点 |
| `[project.entry-points]` | PEP 621 | 插件入口点 |
| `[tool.setuptools.*]` | setuptools | setuptools 特定配置 |
| `[tool.black]` | Black | 代码格式化配置 |
| `[tool.isort]` | isort | 导入排序配置 |
| `[tool.mypy]` | mypy | 类型检查配置 |
| `[tool.pytest.ini_options]` | pytest | 测试框架配置 |
| `[tool.coverage.*]` | coverage.py | 覆盖率工具配置 |
| `[tool.bandit]` | bandit | 安全扫描配置 |
| `[tool.flake8]` | flake8 | 代码风格检查配置 |
| `[tool.ruff]` | Ruff | 快速 Python linter 配置 |
| `[tool.alembic]` | Alembic | 数据库迁移配置 |
| `[tool.semantic_release]` | semantic-release | 自动化版本管理 |

### 2.2 可选依赖组设计

| 组名 | 用途 | 典型使用场景 |
|------|------|-------------|
| `dev` | 开发工具 | 本地开发、IDE 支持 |
| `docs` | 文档构建 | 生成 Sphinx 文档 |
| `gpu` | GPU 支持 | NVIDIA GPU 加速 |
| `monitoring` | 监控集成 | Grafana/InfluxDB/ES |
| `deployment` | 部署工具 | 生产环境部署 |

---

## 3. 具体技术实现

### 3.1 构建系统配置 (`[build-system]`)

```toml
[build-system]
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"
```

**技术细节**:
- **requires**: 构建时需要的包，在安装包之前先安装这些工具
- **setuptools>=61.0**: 支持 PEP 621 元数据的最低版本
- **wheel**: 构建 wheel 分发格式所需
- **build-backend**: 指定使用 setuptools 作为构建后端

### 3.2 项目元数据 (`[project]`)

**基本信息**:
```toml
[project]
name = "wifi-densepose"
version = "1.2.0"
description = "WiFi-based human pose estimation using CSI data and DensePose neural networks"
readme = "README.md"
license = "MIT"
requires-python = ">=3.9"
```

**人员信息**:
```toml
authors = [
    {name = "rUv", email = "ruv@ruv.net"}
]
maintainers = [
    {name = "rUv", email = "ruv@ruv.net"}
]
```

**关键词与分类**:
```toml
keywords = [
    "wifi",
    "csi",
    "pose-estimation",
    "densepose",
    "neural-networks",
    "computer-vision",
    "machine-learning",
    "iot",
    "wireless-sensing"
]

classifiers = [
    "Development Status :: 4 - Beta",
    "Intended Audience :: Developers",
    "Intended Audience :: Science/Research",
    "Operating System :: OS Independent",
    "Programming Language :: Python :: 3",
    "Programming Language :: Python :: 3.9",
    "Programming Language :: Python :: 3.10",
    "Programming Language :: Python :: 3.11",
    "Programming Language :: Python :: 3.12",
    "Topic :: Scientific/Engineering :: Artificial Intelligence",
    "Topic :: Scientific/Engineering :: Image Processing",
    "Topic :: System :: Networking",
    "Topic :: Software Development :: Libraries :: Python Modules",
]
```

### 3.3 核心依赖分析 (`[project.dependencies]`)

#### 3.3.1 依赖分类

**Web 框架 (API 服务)**:
```toml
"fastapi>=0.104.0",           # 现代异步 Web 框架
"uvicorn[standard]>=0.24.0",  # ASGI 服务器，带标准依赖
"pydantic>=2.5.0",            # 数据验证 (v2 大版本)
"pydantic-settings>=2.1.0",   # 配置管理
```

**数据库**:
```toml
"sqlalchemy>=2.0.0",          # ORM (v2 大版本)
"alembic>=1.13.0",            # 数据库迁移
"asyncpg>=0.29.0",            # 异步 PostgreSQL 驱动
"psycopg2-binary>=2.9.0",     # 同步 PostgreSQL 驱动
```

**缓存**:
```toml
"redis>=5.0.0",               # Redis 客户端
"aioredis>=2.0.0",            # 异步 Redis (已合并到 redis)
```

**神经网络与 ML**:
```toml
"torch>=2.1.0",               # PyTorch 深度学习框架
"torchvision>=0.16.0",        # PyTorch 视觉工具
"numpy>=1.24.0",              # 数值计算
"opencv-python>=4.8.0",       # 计算机视觉
"pillow>=10.0.0",             # 图像处理
"scikit-learn>=1.3.0",        # 机器学习工具
```

**信号处理**:
```toml
"scipy>=1.11.0",              # 科学计算
"matplotlib>=3.7.0",          # 绘图
"pandas>=2.1.0",              # 数据处理
```

**网络与硬件**:
```toml
"scapy>=2.5.0",               # 网络包处理
"pyserial>=3.5",              # 串口通信 (ESP32)
"paramiko>=3.3.0",            # SSH 客户端
```

**工具与 CLI**:
```toml
"click>=8.1.0",               # CLI 框架
"rich>=13.6.0",               # 终端富文本
"typer>=0.9.0",               # 基于类型提示的 CLI
```

**认证与安全**:
```toml
"python-multipart>=0.0.6",    # 表单/文件上传解析
"python-jose[cryptography]>=3.3.0",  # JWT 处理
"passlib[bcrypt]>=1.7.4",     # 密码哈希
```

**监控与日志**:
```toml
"prometheus-client>=0.19.0",  # Prometheus 指标
"structlog>=23.2.0",          # 结构化日志
"psutil>=5.9.0",              # 系统监控
```

**异步与 HTTP**:
```toml
"httpx>=0.25.0",              # 现代 HTTP 客户端
"aiofiles>=23.2.0",           # 异步文件操作
```

**任务队列**:
```toml
"celery>=5.3.0",              # 分布式任务队列
"kombu>=5.3.0",               # 消息抽象层
```

**测试 (包含在核心依赖中)**:
```toml
"pytest>=7.4.0",
"pytest-asyncio>=0.21.0",
"pytest-cov>=4.1.0",
"pytest-mock>=3.12.0",
"pytest-xdist>=3.3.0",
"pytest-bdd>=7.0.0",
"black>=23.9.0",
"isort>=5.12.0",
"flake8>=6.1.0",
"mypy>=1.6.0",
```

### 3.4 可选依赖组详解

#### 3.4.1 开发依赖 (`[project.optional-dependencies].dev`)

```toml
dev = [
    "pytest>=7.4.0",
    "pytest-asyncio>=0.21.0",
    "pytest-cov>=4.1.0",
    "pytest-mock>=3.12.0",
    "pytest-xdist>=3.3.0",
    "pytest-bdd>=7.0.0",
    "pytest-spec>=3.2.0",       # 规格化测试输出
    "pytest-clarity>=1.0.1",    # 清晰的测试失败信息
    "pytest-sugar>=0.9.7",      # 美观的测试进度
    "coverage[toml]>=7.3.0",
    "black>=23.9.0",
    "isort>=5.12.0",
    "flake8>=6.1.0",
    "mypy>=1.6.0",
    "pre-commit>=3.5.0",        # Git 钩子
    "bandit>=1.7.0",            # 安全扫描
    "safety>=2.3.0",            # 依赖安全检查
    "factory-boy>=3.3.0",       # 测试数据工厂
    "freezegun>=1.2.0",         # 时间冻结测试
    "responses>=0.23.0",        # HTTP 请求 mock
]
```

#### 3.4.2 文档依赖 (`docs`)

```toml
docs = [
    "sphinx>=7.2.0",            # 文档生成
    "sphinx-rtd-theme>=1.3.0",  # Read the Docs 主题
    "sphinx-autodoc-typehints>=1.25.0",  # 类型提示文档
    "myst-parser>=2.0.0",       # Markdown 支持
]
```

#### 3.4.3 GPU 依赖 (`gpu`)

```toml
gpu = [
    "torch>=2.1.0",
    "torchvision>=0.16.0",
    "nvidia-ml-py>=12.535.0",   # NVIDIA 管理库 Python 绑定
]
```

#### 3.4.4 监控依赖 (`monitoring`)

```toml
monitoring = [
    "grafana-api>=1.0.3",       # Grafana API 客户端
    "influxdb-client>=1.38.0",  # InfluxDB 客户端
    "elasticsearch>=8.10.0",    # Elasticsearch 客户端
]
```

#### 3.4.5 部署依赖 (`deployment`)

```toml
deployment = [
    "gunicorn>=21.2.0",         # WSGI HTTP 服务器
    "docker>=6.1.0",            # Docker SDK
    "kubernetes>=28.1.0",       # Kubernetes Python 客户端
]
```

### 3.5 入口点配置

#### 3.5.1 CLI 命令 (`[project.scripts]`)

```toml
[project.scripts]
wifi-densepose = "src.cli:cli"
wdp = "src.cli:cli"
```

**效果**:
- 安装后可在命令行使用 `wifi-densepose` 和 `wdp` 命令
- 调用 `src/cli.py` 中的 `cli` 函数

#### 3.5.2 插件入口 (`[project.entry-points]`)

```toml
[project.entry-points."wifi_densepose.plugins"]
# Plugin entry points for extensibility
```

**设计意图**: 预留插件扩展机制，允许第三方扩展功能

### 3.6 setuptools 配置 (`[tool.setuptools.*]`)

#### 3.6.1 包发现

```toml
[tool.setuptools]
package-dir = {"" = "."}

[tool.setuptools.packages.find]
where = ["."]
include = ["wifi_densepose*", "src*"]
exclude = ["tests*", "docs*", "scripts*"]
```

**说明**:
- 从当前目录 (`.`) 查找包
- 包含 `wifi_densepose*` 和 `src*` 开头的包
- 排除测试、文档和脚本目录

#### 3.6.2 包数据文件

```toml
[tool.setuptools.package-data]
"src" = [
    "*.yaml",
    "*.yml",
    "*.json",
    "*.toml",
    "*.cfg",
    "*.ini",
]
"src.models" = ["*.pth", "*.onnx", "*.pt"]  # 模型权重文件
"src.config" = ["*.yaml", "*.yml", "*.json"]  # 配置文件
```

### 3.7 代码质量工具配置

#### 3.7.1 Black 配置 (`[tool.black]`)

```toml
[tool.black]
line-length = 88                    # 行长度限制 (PEP 8 建议 79，Black 默认 88)
target-version = ['py39', 'py310', 'py311', 'py312']  # 目标 Python 版本
include = '\.pyi?$'                 # 包含 .py 和 .pyi 文件
extend-exclude = '''
/(
  \.eggs
  | \.git
  | \.hg
  | \.mypy_cache
  | \.tox
  | \.venv
  | build
  | dist
  | migrations
)/
'''
```

#### 3.7.2 isort 配置 (`[tool.isort]`)

```toml
[tool.isort]
profile = "black"                   # 与 Black 兼容的配置
multi_line_output = 3               # 多行导入格式
line_length = 88
known_first_party = ["src"]         # 识别项目内部包
known_third_party = [               # 已知第三方包列表
    "fastapi",
    "pydantic",
    "sqlalchemy",
    "torch",
    "numpy",
    "opencv",
    "scipy",
    "matplotlib",
    "pandas",
    "redis",
    "celery",
    "pytest",
]
```

#### 3.7.3 mypy 配置 (`[tool.mypy]`)

```toml
[tool.mypy]
python_version = "3.9"
warn_return_any = true              # 返回 Any 时警告
disallow_untyped_defs = true        # 要求函数类型注解
disallow_incomplete_defs = true     # 要求完整类型注解
check_untyped_defs = true           # 检查未注解的函数
disallow_untyped_decorators = true  # 装饰器要求类型注解
no_implicit_optional = true         # 禁止隐式 Optional
strict_equality = true              # 严格相等检查

# 忽略缺失导入的模块 (C 扩展库)
[[tool.mypy.overrides]]
module = [
    "scapy.*",
    "cv2.*",
    "torch.*",
    "torchvision.*",
    "matplotlib.*",
    "scipy.*",
    "sklearn.*",
    "paramiko.*",
    "serial.*",
]
ignore_missing_imports = true
```

#### 3.7.4 pytest 配置 (`[tool.pytest.ini_options]`)

```toml
[tool.pytest.ini_options]
minversion = "7.0"
addopts = [
    "-ra",                          # 显示所有非通过测试的摘要
    "--strict-markers",             # 严格标记检查
    "--strict-config",              # 严格配置检查
    "--cov=src",                    # 覆盖率检测 src 目录
    "--cov-report=term-missing",    # 终端显示缺失行
    "--cov-report=html",            # HTML 覆盖率报告
    "--cov-report=xml",             # XML 覆盖率报告
    "--cov-fail-under=100",         # 覆盖率低于 100% 失败
    "--cov-branch",                 # 分支覆盖率
    "-v",                           # 详细输出
]
testpaths = ["tests"]
python_files = ["test_*.py", "*_test.py"]
python_classes = ["Test*", "Describe*", "When*"]  # BDD 风格支持
python_functions = ["test_*", "it_*", "should_*"]  # BDD 风格支持
markers = [
    "slow: marks tests as slow (deselect with '-m \"not slow\"')",
    "integration: marks tests as integration tests",
    "unit: marks tests as unit tests",
    "gpu: marks tests that require GPU",
    "hardware: marks tests that require hardware",
    "network: marks tests that require network access",
    "tdd: marks tests following TDD approach",
    "london: marks tests using London School TDD style",
]
asyncio_mode = "auto"               # 自动处理异步测试
```

#### 3.7.5 coverage.py 配置 (`[tool.coverage.*]`)

```toml
[tool.coverage.run]
source = ["src"]
branch = true
omit = [
    "*/tests/*",
    "*/test_*",
    "*/__pycache__/*",
    "*/migrations/*",
    "*/venv/*",
    "*/.venv/*",
]

[tool.coverage.report]
precision = 2
show_missing = true                 # 显示未覆盖行号
skip_covered = false                # 不跳过已覆盖文件
exclude_lines = [                   # 排除不计入覆盖率的代码
    "pragma: no cover",
    "def __repr__",
    "if self.debug:",
    "if settings.DEBUG",
    "raise AssertionError",
    "raise NotImplementedError",
    "if 0:",
    "if __name__ == .__main__.:",
    "class .*\\bProtocol\\):",
    "@(abc\\.)?abstractmethod",
]

[tool.coverage.html]
directory = "htmlcov"

[tool.coverage.xml]
output = "coverage.xml"
```

#### 3.7.6 bandit 配置 (`[tool.bandit]`)

```toml
[tool.bandit]
exclude_dirs = ["tests", "migrations"]
skips = ["B101", "B601"]            # B101: assert_used, B601: paramiko_call
```

#### 3.7.7 flake8 配置 (`[tool.flake8]`)

```toml
[tool.flake8]
max-line-length = 88
extend-ignore = [
    "E203",  # whitespace before ':' (与 Black 冲突)
    "E501",  # line too long (Black 处理)
    "W503",  # line break before binary operator (与 Black 冲突)
]
exclude = [
    ".git",
    "__pycache__",
    "build",
    "dist",
    ".venv",
    "venv",
    "migrations",
]
per-file-ignores = [
    "__init__.py:F401",             # 允许未使用的导入
    "tests/*:S101",                 # 允许测试中使用 assert
]
```

#### 3.7.8 Ruff 配置 (`[tool.ruff]`)

```toml
[tool.ruff]
line-length = 88
target-version = "py39"
select = [
    "E",   # pycodestyle errors
    "W",   # pycodestyle warnings
    "F",   # pyflakes
    "I",   # isort
    "B",   # flake8-bugbear
    "C4",  # flake8-comprehensions
    "UP",  # pyupgrade
]
ignore = [
    "E501",  # line too long, handled by black
    "B008",  # do not perform function calls in argument defaults
    "C901",  # too complex
]

[tool.ruff.per-file-ignores]
"__init__.py" = ["F401"]
"tests/*" = ["S101"]

[tool.ruff.isort]
known-first-party = ["src"]
```

#### 3.7.9 Alembic 配置 (`[tool.alembic]`)

```toml
[tool.alembic]
script_location = "src/database/migrations"
prepend_sys_path = ["."]
version_path_separator = "os"
sqlalchemy.url = "postgresql://localhost/wifi_densepose"
```

#### 3.7.10 semantic-release 配置 (`[tool.semantic_release]`)

```toml
[tool.semantic_release]
version_variable = "src/__init__.py:__version__"
version_pattern = "pyproject.toml:version = \"{version}\""
build_command = "pip install build && python -m build"
```

---

## 4. 关键代码路径与文件引用

### 4.1 配置文件结构

```
pyproject.toml (396 lines)
├── [build-system] (行 1-3)
├── [project] (行 5-118)
│   ├── 元数据 (行 5-42)
│   ├── dependencies (行 44-118)
├── [project.optional-dependencies] (行 120-167)
│   ├── dev (行 121-142)
│   ├── docs (行 144-149)
│   ├── gpu (行 151-155)
│   ├── monitoring (行 157-161)
│   └── deployment (行 163-167)
├── [project.urls] (行 169-174)
├── [project.scripts] (行 176-178)
├── [project.entry-points] (行 180-181)
├── [tool.setuptools.*] (行 183-202)
├── [tool.black] (行 203-220)
├── [tool.isort] (行 222-240)
├── [tool.mypy] (行 242-269)
├── [tool.pytest.ini_options] (行 271-299)
├── [tool.coverage.*] (行 301-334)
├── [tool.bandit] (行 336-338)
├── [tool.flake8] (行 340-359)
├── [tool.ruff] (行 361-381)
├── [tool.alembic] (行 386-391)
└── [tool.semantic_release] (行 393-396)
```

### 4.2 相关文件引用

| 引用路径 | 用途 |
|---------|------|
| `README.md` | 项目说明文档 |
| `src/cli.py` | CLI 入口点 |
| `src/__init__.py:__version__` | 版本号变量 |
| `src/database/migrations` | Alembic 迁移脚本目录 |

### 4.3 版本号同步机制

```toml
# pyproject.toml
version = "1.2.0"

# semantic_release 配置
version_variable = "src/__init__.py:__version__"
version_pattern = "pyproject.toml:version = \"{version}\""
```

**同步流程**:
1. semantic-release 读取 `src/__init__.py` 中的 `__version__`
2. 根据 commit message 计算新版本号
3. 更新 `src/__init__.py` 中的 `__version__`
4. 更新 `pyproject.toml` 中的 `version`

---

## 5. 依赖与外部交互

### 5.1 构建系统依赖

| 包 | 版本要求 | 用途 |
|---|---------|------|
| setuptools | >=61.0 | 构建后端 |
| wheel | 任意 | Wheel 格式构建 |

### 5.2 核心运行时依赖统计

| 类别 | 数量 | 主要包 |
|------|------|--------|
| Web 框架 | 4 | fastapi, uvicorn, pydantic, pydantic-settings |
| 数据库 | 4 | sqlalchemy, alembic, asyncpg, psycopg2-binary |
| 缓存 | 2 | redis, aioredis |
| ML/DL | 5 | torch, torchvision, numpy, opencv-python, scikit-learn |
| 信号处理 | 3 | scipy, matplotlib, pandas |
| 网络/硬件 | 3 | scapy, pyserial, paramiko |
| 工具/CLI | 3 | click, rich, typer |
| 安全 | 3 | python-multipart, python-jose, passlib |
| 监控 | 3 | prometheus-client, structlog, psutil |
| 异步 | 2 | httpx, aiofiles |
| 任务队列 | 2 | celery, kombu |
| 测试/质量 | 10 | pytest 系列, black, isort, flake8, mypy |
| **总计** | **~44** | |

### 5.3 可选依赖统计

| 组 | 包数量 | 总包数 (含传递依赖) |
|---|-------|-------------------|
| dev | 20 | ~50+ |
| docs | 4 | ~15+ |
| gpu | 3 | ~5+ |
| monitoring | 3 | ~10+ |
| deployment | 3 | ~15+ |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 依赖版本冲突
**描述**: PyTorch 和 CUDA 版本需要严格匹配
**影响**: GPU 功能可能无法正常工作
**缓解措施**: 
- 添加 `constraints.txt` 锁定 CUDA 兼容版本
- 在文档中明确 CUDA 版本要求

#### 风险 2: 核心依赖包含测试工具
**描述**: pytest, black, mypy 等在核心依赖中，生产环境不需要
**影响**: 生产镜像体积增大
**缓解措施**:
- 将测试工具移至 `dev` 组
- 使用 `pip install --no-deps` 在生产环境安装

#### 风险 3: 100% 覆盖率要求过于严格
**描述**: `cov-fail-under=100` 可能导致开发效率降低
**影响**: 开发者可能编写无意义的测试来满足覆盖率
**缓解措施**:
- 降低至 80-90%
- 允许特定文件豁免

#### 风险 4: aioredis 已弃用
**描述**: `aioredis>=2.0.0` 已合并到 `redis` 主包
**影响**: 冗余依赖
**缓解措施**: 移除 aioredis，仅保留 redis

#### 风险 5: 版本号硬编码
**描述**: `version = "1.2.0"` 需要手动维护
**影响**: 容易忘记更新
**缓解措施**: 完全依赖 semantic-release 自动生成

### 6.2 边界条件

| 边界条件 | 当前处理 | 潜在问题 |
|---------|---------|---------|
| Python < 3.9 | 拒绝安装 | 无 |
| 缺少可选依赖组 | 跳过相关功能 | 用户可能困惑 |
| 平台特定依赖 | 未区分 | Windows 安装可能失败 |
| GPU 不可用 | 无检查 | torch 会安装 CPU 版本 |

### 6.3 改进建议

#### 建议 1: 分离测试依赖
```toml
[project.dependencies]
# 移除所有测试相关包

[project.optional-dependencies]
test = [
    "pytest>=7.4.0",
    # ... 测试包
]
dev = [
    "wifi-densepose[test]",  # 引用 test 组
    "black>=23.9.0",
    # ... 其他开发工具
]
```

#### 建议 2: 添加平台特定依赖
```toml
[project.dependencies]
# 通用依赖

[project.optional-dependencies]
windows = [
    "pywin32>=306",
]
linux = [
    "python-prctl>=1.8",  # Linux 特定功能
]
```

#### 建议 3: 使用依赖组引用
```toml
[project.optional-dependencies]
dev = [
    "wifi-densepose[test,lint,docs]",  # 组合引用
]
lint = [
    "black>=23.9.0",
    "isort>=5.12.0",
    "flake8>=6.1.0",
    "mypy>=1.6.0",
    "ruff>=0.1.0",
]
```

#### 建议 4: 添加依赖验证脚本
```bash
# scripts/verify-deps.sh
#!/bin/bash
# 验证关键依赖的兼容性

# 检查 PyTorch CUDA 版本
python -c "import torch; print(f'PyTorch: {torch.__version__}')"
python -c "import torch; print(f'CUDA available: {torch.cuda.is_available()}')"

# 检查 OpenCV 编译选项
python -c "import cv2; print(f'OpenCV: {cv2.__version__}')"
```

#### 建议 5: 锁定文件策略
```toml
# 开发使用 requirements-dev.txt (完整锁定)
# 生产使用 pyproject.toml (宽松约束)

# 生成锁定文件
# pip-compile pyproject.toml -o requirements.txt
# pip-compile --extra dev pyproject.toml -o requirements-dev.txt
```

#### 建议 6: 优化覆盖率配置
```toml
[tool.pytest.ini_options]
addopts = [
    "--cov-fail-under=85",  # 降低至 85%
    # ...
]

[tool.coverage.report]
# 添加豁免文件
omit = [
    "*/migrations/*",
    "*/tests/*",
    "src/cli.py",  # CLI 主要调用外部代码
]
```

### 6.4 安全建议

1. **依赖扫描**: 在 CI 中运行 `safety check` 和 `bandit`
2. **最小依赖**: 审查核心依赖，移除未使用的包
3. **版本锁定**: 生产环境使用 `requirements-lock.txt`
4. **私有依赖**: 如有私有包，使用 `--index-url` 配置

---

## 7. 相关文件索引

### 7.1 调用方
- `pip` - 包安装器读取
- `python -m build` - 构建工具读取
- `pytest` - 测试框架读取
- `black`, `isort`, `mypy` 等 - 代码工具读取
- `install.sh` - 安装脚本引用

### 7.2 被调用方/依赖
- `src/cli.py` - CLI 入口
- `src/__init__.py` - 版本号定义
- `src/database/migrations/` - Alembic 迁移目录
- `README.md` - 项目说明

### 7.3 相关文件
- `requirements.txt` - 备用依赖文件
- `v1/requirements-lock.txt` - 锁定依赖版本
- `setup.py` (v1 目录) - 旧版配置 (应迁移到 pyproject.toml)

---

*文档生成时间: 2026-04-05*
*研究对象版本: pyproject.toml (8640 bytes)*
