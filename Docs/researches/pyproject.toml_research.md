# pyproject.toml 研究文档

## 场景与职责

`pyproject.toml` 是 WiFi-DensePose Python 组件的标准项目配置文件，遵循 PEP 518/621 规范。该文件定义了项目的元数据、依赖管理、构建配置和开发工具设置，是 Python 包生态系统的核心配置文件。

**核心职责：**
- 项目元数据定义（名称、版本、作者、许可证）
- 依赖声明与管理（运行时 + 可选依赖）
- 构建系统配置（setuptools）
- 开发工具配置（black、isort、mypy、pytest、ruff 等）
- 入口点定义（CLI 命令）
- 包数据包含规则

## 功能点目的

### 1. 构建系统配置 (`[build-system]`)
**目的：** 定义项目构建工具链
```toml
[build-system]
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"
```
- 使用 setuptools 作为构建后端
- 要求 setuptools 61.0+ 以支持 PEP 621 元数据
- wheel 用于二进制分发

### 2. 项目元数据 (`[project]`)
**目的：** 定义 PyPI 包的标准元数据
- **基本信息：** 名称、版本、描述、README、许可证
- **作者/维护者：** 联系信息
- **关键词与分类器：** PyPI 搜索和分类
- **Python 版本要求：** >=3.9
- **依赖列表：** 核心运行时依赖

### 3. 运行时依赖 (`[project].dependencies`)
**目的：** 声明 Python 流水线的核心依赖

**依赖分类：**
| 类别 | 关键包 | 用途 |
|------|--------|------|
| Web 框架 | fastapi, uvicorn, pydantic | REST API 服务 |
| 数据库 | sqlalchemy, alembic, asyncpg, psycopg2-binary, redis | 数据持久化 |
| 神经网络 | torch, torchvision, scikit-learn | DensePose 推理 |
| 信号处理 | numpy, scipy, matplotlib, pandas | CSI 数据处理 |
| 网络/硬件 | scapy, pyserial, paramiko | WiFi 数据捕获 |
| 安全 | python-jose, passlib | JWT 认证、密码哈希 |
| 监控 | prometheus-client, structlog, psutil | 可观测性 |
| 任务队列 | celery, kombu | 后台任务 |

### 4. 可选依赖 (`[project.optional-dependencies]`)
**目的：** 支持按需安装特定功能集

```toml
[project.optional-dependencies]
dev = [...]         # 开发工具（测试、lint、格式化）
docs = [...]        # 文档构建（Sphinx）
gpu = [...]         # GPU 支持（CUDA）
monitoring = [...]  # 高级监控（Grafana API、InfluxDB、ES）
deployment = [...]  # 部署工具（gunicorn、docker、k8s）
```

### 5. 脚本入口点 (`[project.scripts]`)
**目的：** 定义 CLI 命令
```toml
[project.scripts]
wifi-densepose = "src.cli:cli"
wdp = "src.cli:cli"
```
安装后可通过 `wifi-densepose` 或 `wdp` 调用 CLI。

### 6. 包发现配置 (`[tool.setuptools]`)
**目的：** 控制 setuptools 的包发现和包含规则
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

### 7. 代码格式化配置 (`[tool.black]`)
**目的：** 配置 Black 代码格式化器
```toml
[tool.black]
line-length = 88
target-version = ['py39', 'py310', 'py311', 'py312']
include = '\.pyi?$'
extend-exclude = '''
/(\.eggs|\.git|\.hg|\.mypy_cache|\.tox|\.venv|build|dist|migrations)/
'''
```

### 8. 导入排序配置 (`[tool.isort]`)
**目的：** 配置 isort 导入排序
```toml
[tool.isort]
profile = "black"  # 与 Black 兼容
multi_line_output = 3
line_length = 88
known_first_party = ["src"]
known_third_party = ["fastapi", "pydantic", "sqlalchemy", ...]
```

### 9. 类型检查配置 (`[tool.mypy]`)
**目的：** 配置 mypy 静态类型检查
```toml
[tool.mypy]
python_version = "3.9"
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true
# ... 严格的类型检查选项

[[tool.mypy.overrides]]
module = ["scapy.*", "cv2.*", "torch.*", ...]
ignore_missing_imports = true  # 第三方库无类型存根
```

### 10. 测试配置 (`[tool.pytest.ini_options]`)
**目的：** 配置 pytest 测试框架
```toml
[tool.pytest.ini_options]
minversion = "7.0"
addopts = [
    "-ra", "--strict-markers", "--strict-config",
    "--cov=src", "--cov-report=term-missing",
    "--cov-report=html", "--cov-report=xml",
    "--cov-fail-under=100",  # 100% 覆盖率要求
    "--cov-branch", "-v",
]
testpaths = ["tests"]
markers = [
    "slow", "integration", "unit", "gpu", "hardware",
    "network", "tdd", "london",
]
asyncio_mode = "auto"
```

### 11. 覆盖率配置 (`[tool.coverage.*]`)
**目的：** 配置 coverage.py 代码覆盖率
```toml
[tool.coverage.run]
source = ["src"]
branch = true
omit = ["*/tests/*", "*/test_*", "*/__pycache__/*", ...]

[tool.coverage.report]
precision = 2
show_missing = true
exclude_lines = ["pragma: no cover", "def __repr__", ...]
```

### 12. 安全扫描配置 (`[tool.bandit]`)
**目的：** 配置 Bandit 安全扫描
```toml
[tool.bandit]
exclude_dirs = ["tests", "migrations"]
skips = ["B101", "B601"]  # 跳过特定检查
```

### 13. 代码风格配置 (`[tool.flake8]`)
**目的：** 配置 Flake8 代码风格检查
```toml
[tool.flake8]
max-line-length = 88
extend-ignore = ["E203", "E501", "W503"]
exclude = [".git", "__pycache__", "build", "dist", ...]
per-file-ignores = ["__init__.py:F401", "tests/*:S101"]
```

### 14. 现代 Linter 配置 (`[tool.ruff]`)
**目的：** 配置 Ruff 高性能 Python linter
```toml
[tool.ruff]
line-length = 88
target-version = "py39"
select = ["E", "W", "F", "I", "B", "C4", "UP"]
ignore = ["E501", "B008", "C901"]
```

### 15. 数据库迁移配置 (`[tool.alembic]`)
**目的：** 配置 Alembic 数据库迁移
```toml
[tool.alembic]
script_location = "src/database/migrations"
prepend_sys_path = ["."]
version_path_separator = "os"
sqlalchemy.url = "postgresql://localhost/wifi_densepose"
```

### 16. 语义化发布配置 (`[tool.semantic_release]`)
**目的：** 配置 Python Semantic Release 自动化版本管理
```toml
[tool.semantic_release]
version_variable = "src/__init__.py:__version__"
version_pattern = "pyproject.toml:version = \"{version}\""
build_command = "pip install build && python -m build"
```

## 具体技术实现

### 依赖版本策略

**核心依赖版本约束：**
```toml
# 使用 >= 允许小版本更新
"fastapi>=0.104.0"
"uvicorn[standard]>=0.24.0"
"torch>=2.1.0"

# 开发依赖使用更宽松的约束
"pytest>=7.4.0"
"black>=23.9.0"
```

**版本兼容性考虑：**
- Python 3.9-3.12 支持
- PyTorch 2.1+（支持 CUDA 12.x）
- FastAPI 0.104+（Pydantic v2 支持）
- SQLAlchemy 2.0+（现代 ORM API）

### 包结构映射

```
wifi-densepose (包名)
├── src/                    # 主代码目录
│   ├── cli.py             # CLI 入口
│   ├── api/               # FastAPI 应用
│   ├── core/              # 核心逻辑
│   ├── hardware/          # 硬件接口
│   └── models/            # ML 模型文件
├── tests/                 # 测试目录（被排除）
└── docs/                  # 文档（被排除）
```

### 构建流程

```
pip install build
python -m build
├── 生成 sdist (.tar.gz)
└── 生成 wheel (.whl)
```

## 关键代码路径与文件引用

### 配置文件引用关系
| 配置项 | 引用的文件/目录 |
|--------|-----------------|
| `package-data` | `src/**/*.yaml`, `src/models/*.pth` |
| `alembic.script_location` | `src/database/migrations/` |
| `semantic_release.version_variable` | `src/__init__.py` |
| `pytest.testpaths` | `tests/` |

### 相关文件清单
```
/home/sansha/Github/RuView/
├── pyproject.toml              # 本配置文件
├── requirements.txt            # 备用依赖文件（用于旧版 pip）
├── src/                        # Python 源代码
│   ├── __init__.py            # 版本号定义
│   ├── cli.py                 # CLI 入口点
│   ├── api/                   # FastAPI 应用
│   ├── core/                  # 核心处理逻辑
│   ├── hardware/              # CSI 提取器
│   ├── models/                # 神经网络模型
│   └── database/migrations/   # Alembic 迁移
├── tests/                     # 测试目录
└── v1/                        # v1 版本代码（与 src 关系待明确）
```

## 依赖与外部交互

### PyPI 依赖生态

**核心框架：**
| 包 | 版本 | 用途 |
|----|------|------|
| fastapi | >=0.104.0 | 现代 Web 框架 |
| uvicorn | >=0.24.0 | ASGI 服务器 |
| pydantic | >=2.5.0 | 数据验证 |
| pydantic-settings | >=2.1.0 | 配置管理 |

**数据科学：**
| 包 | 版本 | 用途 |
|----|------|------|
| torch | >=2.1.0 | 深度学习框架 |
| torchvision | >=0.16.0 | 计算机视觉 |
| numpy | >=1.24.0 | 数值计算 |
| scipy | >=1.11.0 | 科学计算 |
| scikit-learn | >=1.3.0 | 机器学习工具 |

**数据库：**
| 包 | 版本 | 用途 |
|----|------|------|
| sqlalchemy | >=2.0.0 | ORM |
| alembic | >=1.13.0 | 数据库迁移 |
| asyncpg | >=0.29.0 | 异步 PostgreSQL |
| redis | >=5.0.0 | 缓存 |

### 开发工具链

| 工具 | 用途 | 配置位置 |
|------|------|----------|
| Black | 代码格式化 | `[tool.black]` |
| isort | 导入排序 | `[tool.isort]` |
| mypy | 类型检查 | `[tool.mypy]` |
| pytest | 测试框架 | `[tool.pytest.ini_options]` |
| coverage.py | 覆盖率 | `[tool.coverage.*]` |
| flake8 | 代码风格 | `[tool.flake8]` |
| ruff | 快速 linter | `[tool.ruff]` |
| bandit | 安全扫描 | `[tool.bandit]` |

## 风险、边界与改进建议

### 已知风险

1. **100% 覆盖率要求过于严格**
   ```toml
   "--cov-fail-under=100"
   ```
   - 可能导致开发人员编写无意义的测试以满足要求
   - 某些代码路径（如错误处理）难以覆盖
   - **建议：** 降低到 80-90%，或允许特定模块豁免

2. **依赖版本冲突风险**
   - PyTorch 和 CUDA 版本需要严格匹配
   - `requirements.txt` 和 `pyproject.toml` 可能不同步
   - **建议：** 使用 `pip-compile` 生成锁定文件

3. **类型检查严格性**
   ```toml
   disallow_untyped_defs = true
   ```
   - 第三方库（scapy, torch, cv2）缺乏类型存根
   - 需要大量 `# type: ignore` 注释
   - **建议：** 为核心模块添加类型存根

4. **包发现配置潜在问题**
   ```toml
   include = ["wifi_densepose*", "src*"]
   ```
   - `wifi_densepose` 和 `src` 同时存在可能导致命名冲突
   - **建议：** 统一包结构，使用单一入口

### 边界条件

1. **Python 版本边界**
   - 最低要求 Python 3.9（2020-10 发布）
   - 不支持 Python 3.8 及更早版本
   - 某些企业环境可能仍在使用旧版本

2. **平台边界**
   - `pyserial`、`scapy` 在 Windows 上可能需要额外驱动
   - `psycopg2-binary` 在某些 ARM 平台不可用

3. **硬件边界**
   - `torch` 需要 CPU 或 CUDA 支持
   - `opencv-python` 在 headless 环境需要 `opencv-python-headless`

### 改进建议

1. **添加依赖组细分**
   ```toml
   [project.optional-dependencies]
   sensing = ["scapy", "pyserial"]      # 仅数据采集
   inference = ["torch", "torchvision"]  # 仅推理
   server = ["fastapi", "uvicorn"]       # 仅 API 服务
   ```

2. **改进版本约束**
   ```toml
   # 使用 ~= 允许兼容更新
   "fastapi~=0.104.0"  # >=0.104.0,<0.105.0
   "pydantic~=2.5.0"   # >=2.5.0,<2.6.0
   ```

3. **添加环境标记**
   ```toml
   dependencies = [
       "uvloop>=0.19.0; sys_platform != 'win32'",
       "pywin32>=306; sys_platform == 'win32'",
   ]
   ```

4. **统一包结构**
   - 将 `src/` 重命名为 `wifi_densepose/`
   - 更新所有导入语句
   - 移除 `package-dir` 配置

5. **添加预提交钩子配置**
   ```toml
   [tool.pre-commit]
   repos = [
       { repo = "https://github.com/psf/black", rev = "23.9.0", hooks = [{ id = "black" }] },
       { repo = "https://github.com/charliermarsh/ruff-pre-commit", rev = "v0.1.0", hooks = [{ id = "ruff" }] },
   ]
   ```

6. **文档构建优化**
   ```toml
   [tool.sphinx]
   source-dir = "docs"
   build-dir = "docs/_build"
   ```
