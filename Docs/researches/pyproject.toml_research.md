# pyproject.toml 深度研究文档

## 文件信息
- **路径**: `/home/sansha/Github/RuView/pyproject.toml`
- **大小**: 8,640 bytes
- **类型**: Python 项目配置（PEP 518/621 标准）
- **用途**: WiFi-DensePose Python 包的完整构建、依赖和工具配置

---

## 一、场景与职责

### 1.1 核心定位
`pyproject.toml` 是 WiFi-DensePose Python 组件的**单一事实来源（Single Source of Truth）**，遵循现代 Python 打包标准（PEP 518、PEP 621）。它集中管理：
- 项目元数据（名称、版本、作者、许可证）
- 依赖声明（核心依赖、可选依赖组）
- 构建系统配置（setuptools）
- 开发工具配置（black、isort、mypy、pytest、coverage 等）
- 入口点定义（CLI 命令）

### 1.2 配置目标场景
| 场景 | 配置节 | 工具 |
|------|--------|------|
| 包构建与分发 | `[build-system]`, `[project]` | pip, build, twine |
| 开发环境搭建 | `[project.optional-dependencies]` | pip install -e ".[dev]" |
| 代码格式化 | `[tool.black]`, `[tool.isort]` | black, isort |
| 类型检查 | `[tool.mypy]` | mypy |
| 测试执行 | `[tool.pytest.ini_options]` | pytest |
| 覆盖率报告 | `[tool.coverage.*]` | coverage |
| 安全扫描 | `[tool.bandit]` | bandit |
| 代码风格 | `[tool.flake8]`, `[tool.ruff]` | flake8, ruff |
| 数据库迁移 | `[tool.alembic]` | alembic |
| 版本管理 | `[tool.semantic_release]` | semantic-release |

### 1.3 使用模式
```bash
# 基础安装
pip install .

# 开发模式安装（可编辑）
pip install -e ".[dev]"

# 带文档工具安装
pip install -e ".[docs]"

# GPU 支持安装
pip install -e ".[gpu]"

# 生产部署安装
pip install -e ".[deployment]"

# 完整安装
pip install -e ".[dev,docs,gpu,monitoring,deployment]"
```

---

## 二、功能点目的

### 2.1 构建系统配置 (`[build-system]`)

```toml
[build-system]
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"
```

**目的**: 声明构建依赖和后端
- **setuptools>=61.0**: 支持 PEP 621 元数据标准
- **wheel**: 构建 wheel 分发包
- **build-backend**: 指定构建入口

### 2.2 项目元数据 (`[project]`)

#### 2.2.1 基本信息
```toml
name = "wifi-densepose"
version = "1.2.0"
description = "WiFi-based human pose estimation using CSI data and DensePose neural networks"
readme = "README.md"
license = "MIT"
```

#### 2.2.2 作者与维护者
```toml
authors = [
    {name = "rUv", email = "ruv@ruv.net"}
]
maintainers = [
    {name = "rUv", email = "ruv@ruv.net"}
]
```

#### 2.2.3 分类与关键词
```toml
keywords = [
    "wifi", "csi", "pose-estimation", "densepose",
    "neural-networks", "computer-vision", "machine-learning",
    "iot", "wireless-sensing"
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
    # ...
]
```

**目的**: PyPI 展示、搜索引擎优化、用户发现

### 2.3 核心依赖 (`[project].dependencies`)

#### 2.3.1 依赖分类矩阵

| 类别 | 依赖 | 用途 |
|------|------|------|
| **Web 框架** | fastapi>=0.104.0, uvicorn[standard]>=0.24.0 | REST API 服务器 |
| **数据验证** | pydantic>=2.5.0, pydantic-settings>=2.1.0 | 配置和请求验证 |
| **数据库** | sqlalchemy>=2.0.0, alembic>=1.13.0 | ORM 和迁移 |
| **PostgreSQL** | asyncpg>=0.29.0, psycopg2-binary>=2.9.0 | 异步/同步驱动 |
| **缓存** | redis>=5.0.0, aioredis>=2.0.0 | 分布式缓存 |
| **深度学习** | torch>=2.1.0, torchvision>=0.16.0 | DensePose 推理 |
| **数值计算** | numpy>=1.24.0, scipy>=1.11.0 | 信号处理 |
| **计算机视觉** | opencv-python>=4.8.0, pillow>=10.0.0 | 图像处理 |
| **机器学习** | scikit-learn>=1.3.0 | 辅助 ML 任务 |
| **数据科学** | matplotlib>=3.7.0, pandas>=2.1.0 | 可视化和分析 |
| **网络** | scapy>=2.5.0, pyserial>=3.5 | CSI 采集、串口 |
| **安全** | python-jose[cryptography]>=3.3.0, passlib[bcrypt]>=1.7.4 | JWT、密码哈希 |
| **任务队列** | celery>=5.3.0, kombu>=5.3.0 | 后台任务 |
| **监控** | prometheus-client>=0.19.0, psutil>=5.9.0 | 指标采集 |
| **日志** | structlog>=23.2.0 | 结构化日志 |
| **CLI** | click>=8.1.0, rich>=13.6.0, typer>=0.9.0 | 命令行界面 |
| **测试** | pytest>=7.4.0, pytest-asyncio>=0.21.0, ... | 测试框架 |
| **代码质量** | black>=23.9.0, isort>=5.12.0, flake8>=6.1.0, mypy>=1.6.0 | 格式化、检查 |

### 2.4 可选依赖组 (`[project.optional-dependencies]`)

```toml
[project.optional-dependencies]
dev = ["pytest>=7.4.0", "black>=23.9.0", ...]      # 开发工具
docs = ["sphinx>=7.2.0", "sphinx-rtd-theme>=1.3.0", ...]  # 文档构建
gpu = ["torch>=2.1.0", "nvidia-ml-py>=12.535.0"]   # GPU 支持
monitoring = ["grafana-api>=1.0.3", "influxdb-client>=1.38.0", ...]  # 监控集成
deployment = ["gunicorn>=21.2.0", "docker>=6.1.0", "kubernetes>=28.1.0"]  # 部署工具
```

### 2.5 入口点 (`[project.scripts]`)

```toml
[project.scripts]
wifi-densepose = "src.cli:cli"
wdp = "src.cli:cli"
```

**目的**: 安装后创建系统命令
```bash
# 安装后可直接执行
wifi-densepose --help
wdp --help
```

### 2.6 工具配置 (`[tool.*]`)

#### 2.6.1 Black（代码格式化）
```toml
[tool.black]
line-length = 88
target-version = ['py39', 'py310', 'py311', 'py312']
include = '\.pyi?$'
extend-exclude = '''
/(
  \.eggs
  | \.git
  | \.mypy_cache
  | \.tox
  | \.venv
  | build
  | dist
  | migrations
)/
'''
```

#### 2.6.2 isort（导入排序）
```toml
[tool.isort]
profile = "black"  # 与 Black 兼容
multi_line_output = 3
line_length = 88
known_first_party = ["src"]
known_third_party = ["fastapi", "pydantic", "sqlalchemy", ...]
```

#### 2.6.3 mypy（类型检查）
```toml
[tool.mypy]
python_version = "3.9"
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true
disallow_incomplete_defs = true
check_untyped_defs = true
strict_equality = true
# ... 严格模式配置

[[tool.mypy.overrides]]
module = ["scapy.*", "cv2.*", "torch.*", ...]
ignore_missing_imports = true  # 第三方库无类型存根
```

#### 2.6.4 pytest（测试框架）
```toml
[tool.pytest.ini_options]
minversion = "7.0"
addopts = [
    "-ra",
    "--strict-markers",
    "--strict-config",
    "--cov=src",
    "--cov-report=term-missing",
    "--cov-report=html",
    "--cov-report=xml",
    "--cov-fail-under=100",  # 100% 覆盖率要求
    "--cov-branch",
    "-v",
]
testpaths = ["tests"]
python_files = ["test_*.py", "*_test.py"]
python_classes = ["Test*", "Describe*", "When*"]
python_functions = ["test_*", "it_*", "should_*"]
markers = [
    "slow: marks tests as slow",
    "integration: marks tests as integration tests",
    "unit: marks tests as unit tests",
    "gpu: marks tests that require GPU",
    "hardware: marks tests that require hardware",
    "network: marks tests that require network access",
    "tdd: marks tests following TDD approach",
    "london: marks tests using London School TDD style",
]
asyncio_mode = "auto"
```

#### 2.6.5 Coverage（覆盖率）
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
show_missing = true
skip_covered = false
exclude_lines = [
    "pragma: no cover",
    "def __repr__",
    "if self.debug:",
    "if settings.DEBUG",
    "raise AssertionError",
    "raise NotImplementedError",
    "if 0:",
    "if __name__ == .__main__.:",
    "class .*\bProtocol\):",
    "@(abc\.)?abstractmethod",
]
```

#### 2.6.6 Bandit（安全扫描）
```toml
[tool.bandit]
exclude_dirs = ["tests", "migrations"]
skips = ["B101", "B601"]  # 跳过特定规则
```

#### 2.6.7 Flake8（代码风格）
```toml
[tool.flake8]
max-line-length = 88
extend-ignore = [
    "E203",  # whitespace before ':'
    "E501",  # line too long (handled by black)
    "W503",  # line break before binary operator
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
    "__init__.py:F401",  # 允许未使用的导入
    "tests/*:S101",      # 允许测试中使用 assert
]
```

#### 2.6.8 Ruff（快速 Python linter）
```toml
[tool.ruff]
line-length = 88
target-version = "py39"
select = [
    "E",  # pycodestyle errors
    "W",  # pycodestyle warnings
    "F",  # pyflakes
    "I",  # isort
    "B",  # flake8-bugbear
    "C4", # flake8-comprehensions
    "UP", # pyupgrade
]
ignore = [
    "E501",  # line too long
    "B008",  # do not perform function calls in argument defaults
    "C901",  # too complex
]
```

#### 2.6.9 Alembic（数据库迁移）
```toml
[tool.alembic]
script_location = "src/database/migrations"
prepend_sys_path = ["."]
version_path_separator = "os"
sqlalchemy.url = "postgresql://localhost/wifi_densepose"
```

#### 2.6.10 Semantic Release（自动化版本管理）
```toml
[tool.semantic_release]
version_variable = "src/__init__.py:__version__"
version_pattern = "pyproject.toml:version = \"{version}\""
build_command = "pip install build && python -m build"
```

---

## 三、具体技术实现

### 3.1 包发现配置

```toml
[tool.setuptools]
package-dir = {"" = "."}

[tool.setuptools.packages.find]
where = ["."]
include = ["wifi_densepose*", "src*"]
exclude = ["tests*", "docs*", "scripts*"]

[tool.setuptools.package-data]
"src" = ["*.yaml", "*.yml", "*.json", "*.toml", "*.cfg", "*.ini"]
"src.models" = ["*.pth", "*.onnx", "*.pt"]
"src.config" = ["*.yaml", "*.yml", "*.json"]
```

**目的**: 
- 指定包根目录
- 包含 `src` 和 `wifi_densepose` 命名空间
- 排除测试和文档
- 包含非 Python 数据文件（配置、模型权重）

### 3.2 依赖版本策略

| 策略 | 示例 | 说明 |
|------|------|------|
| 最低版本 | `>=0.104.0` | 保证功能可用 |
| 主版本锁定 | `>=2.1.0,<3.0.0` | 防止破坏性变更 |
| 功能标记 | `uvicorn[standard]` | 安装额外依赖 |
| 环境特定 | `nvidia-ml-py>=12.535.0` | GPU 环境 |

### 3.3 Python 版本支持矩阵

```
┌─────────────┬────────┬────────┬────────┬────────┐
│ Python 版本 │  3.9   │  3.10  │  3.11  │  3.12  │
├─────────────┼────────┼────────┼────────┼────────┤
│ 支持状态    │   ✅   │   ✅   │   ✅   │   ✅   │
│ 测试覆盖    │   ✅   │   ✅   │   ✅   │   ✅   │
│ 类型检查    │   ✅   │   ✅   │   ✅   │   ✅   │
└─────────────┴────────┴────────┴────────┴────────┘
```

---

## 四、关键代码路径与文件引用

### 4.1 项目结构关联

```
pyproject.toml
├── src/
│   ├── __init__.py          # 版本定义 (semantic_release)
│   ├── cli.py               # CLI 入口 (project.scripts)
│   ├── config/
│   │   └── *.yaml           # 包数据 (package-data)
│   ├── models/
│   │   └── *.pth            # 模型权重 (package-data)
│   └── database/migrations/ # Alembic 脚本位置
├── tests/                   # pytest testpaths
├── docs/                    # Sphinx 文档源
├── requirements.txt         # 备用依赖列表
└── README.md                # 项目 readme
```

### 4.2 工具链调用链

```
pyproject.toml
├── pip install
│   └── 解析 dependencies + optional-dependencies
├── black src/
│   └── 读取 [tool.black]
├── isort src/
│   └── 读取 [tool.isort]
├── mypy src/
│   └── 读取 [tool.mypy]
├── pytest
│   └── 读取 [tool.pytest.ini_options]
├── coverage run
│   └── 读取 [tool.coverage.*]
├── bandit -r src/
│   └── 读取 [tool.bandit]
├── flake8 src/
│   └── 读取 [tool.flake8]
├── ruff check src/
│   └── 读取 [tool.ruff]
├── alembic
│   └── 读取 [tool.alembic]
└── semantic-release
    └── 读取 [tool.semantic_release]
```

---

## 五、依赖与外部交互

### 5.1 PyPI 依赖网络

| 依赖类别 | 数量 | 主要提供者 |
|---------|------|-----------|
| 核心运行时 | 30+ | PyTorch、FastAPI、SQLAlchemy |
| 开发工具 | 15+ | pytest、black、mypy |
| 文档构建 | 4 | Sphinx、Read the Docs |
| 监控集成 | 3 | Grafana、InfluxDB、Elasticsearch |

### 5.2 版本冲突解决策略

1. **最低版本优先**: 使用 `>=` 允许兼容更新
2. **主版本锁定**: 关键依赖限制主版本
3. **锁定文件**: `requirements-lock.txt` 用于可复现构建
4. **虚拟环境**: 强制使用隔离环境

### 5.3 外部服务集成

| 服务 | 用途 | 配置位置 |
|------|------|---------|
| PyPI | 包分发 | 构建时 |
| Read the Docs | 文档托管 | `.readthedocs.yml` |
| Codecov | 覆盖率报告 | CI 配置 |
| PyUp/Snyk | 依赖安全扫描 | 第三方集成 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 高风险
| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| 依赖供应链攻击 | 恶意包注入 | 锁定版本、使用私有镜像、Snyk 扫描 |
| 版本冲突 | 安装失败 | 定期更新依赖、CI 矩阵测试 |
| 弃用警告累积 | 技术债务 | 启用 DeprecationWarning、定期升级 |

#### 中风险
| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| 100% 覆盖率要求过严 | 开发效率降低 | 允许特定文件豁免、关注关键路径 |
| 可选依赖组过多 | 用户困惑 | 提供清晰的安装指南 |
| 类型检查严格模式 | 第三方库兼容问题 | 使用 `ignore_missing_imports` |

### 6.2 边界限制

1. **Python 版本**: 最低 3.9，不支持 3.8 及以下
2. **平台支持**: 主要 Linux/macOS，Windows 有限支持
3. **GPU 依赖**: PyTorch GPU 版本需要 CUDA 环境
4. **构建时间**: 完整依赖安装可能需要 10+ 分钟

### 6.3 改进建议

#### 短期（1-2 周）
1. **增加依赖分组**: 
   ```toml
   [project.optional-dependencies]
   minimal = ["numpy", "scipy"]  # 最小运行依赖
   ```

2. **锁定文件自动化**:
   ```bash
   pip-compile pyproject.toml -o requirements-lock.txt
   ```

3. **增加 pre-commit 配置**:
   ```toml
   [tool.pre-commit]
   # 与现有工具配置保持一致
   ```

#### 中期（1-2 月）
1. **迁移到 Poetry**:
   - 更好的依赖解析
   - 内置锁定文件
   - 更简洁的配置

2. **增加性能基准测试**:
   ```toml
   [tool.pytest.ini_options]
   addopts = ["--benchmark-only"]
   ```

3. **类型存根包**:
   ```toml
   [project.optional-dependencies]
   types = ["types-requests", "types-PyYAML", ...]
   ```

#### 长期（3-6 月）
1. **PEP 723 单文件脚本支持**:
   ```toml
   # 允许脚本内联依赖声明
   ```

2. **Conda 打包**:
   ```yaml
   # meta.yaml 用于 conda-forge
   ```

3. **WebAssembly 构建目标**:
   ```toml
   [tool.setuptools]
   # 配置 pyodide 兼容构建
   ```

### 6.4 代码质量建议

```toml
# 当前: 硬编码的 exclude 列表
# 建议: 使用通配符和更清晰的组织
[tool.coverage.run]
omit = [
    "**/tests/**",
    "**/test_*.py",
    "**/migrations/**",
    "**/venv*/**",
]

# 当前: 100% 覆盖率硬性要求
# 建议: 分层覆盖率要求
[tool.coverage.report]
fail_under = 95  # 整体
[tool.coverage.report.paths]
"src/core/**" = { fail_under = 100 }  # 核心代码
"src/api/**" = { fail_under = 90 }    # API 层

# 当前: 缺少依赖冲突检测
# 建议: 增加 pip-audit 配置
[tool.pip-audit]
ignore-vulns = ["GHSA-xxxx-xxxx-xxxx"]  # 已知可接受的风险
```

---

## 七、相关文档链接

- [PEP 518 - Build System Requirements](https://peps.python.org/pep-0518/)
- [PEP 621 - Storing Project Metadata](https://peps.python.org/pep-0621/)
- [setuptools 文档](https://setuptools.pypa.io/)
- [Black 配置参考](https://black.readthedocs.io/)
- [pytest 配置文档](https://docs.pytest.org/)
- [mypy 配置文档](https://mypy.readthedocs.io/)
- [Bandit 文档](https://bandit.readthedocs.io/)
- [Ruff 文档](https://docs.astral.sh/ruff/)
