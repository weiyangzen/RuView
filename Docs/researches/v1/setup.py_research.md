# v1/setup.py 深度研究文档

## 场景与职责

`v1/setup.py` 是 WiFi-DensePose 项目的**向后兼容安装脚本**。虽然项目已迁移到现代的 `pyproject.toml` 配置，但该文件被保留以支持：

1. **遗留工具兼容**: 支持仍依赖 `setup.py` 的旧版 pip 和构建工具
2. **可编辑安装**: 支持 `pip install -e .` 开发模式安装
3. **动态版本获取**: 从 `src/__init__.py` 动态读取版本号
4. **入口点定义**: 定义 CLI 命令 `wifi-densepose` 和 `wdp`

该文件在项目的构建和分发流程中扮演**兼容层**角色，确保项目能在各种环境中正确安装。

## 功能点目的

### 1. 动态版本管理
- **目的**: 自动从 `src/__init__.py` 读取版本号，避免多处维护版本
- **实现**: 通过 `get_version()` 函数解析 `__version__` 变量
- **回退机制**: 如果版本文件不存在，默认返回 `"1.0.0"`

### 2. 依赖管理
- **目的**: 定义项目运行所需的 Python 包依赖
- **实现**: 
  - 优先从 `requirements.txt` 读取
  - 提供默认依赖列表（87 个核心包）
- **分类**: 核心依赖、开发依赖、可选依赖（docs/gpu/monitoring/deployment）

### 3. 包发现与包含
- **目的**: 自动发现源代码包并包含数据文件
- **实现**: 使用 `setuptools.find_packages()` 和 `package_data`
- **包含**: YAML/JSON 配置、模型文件（.pth/.onnx/.pt）

### 4. CLI 入口点
- **目的**: 提供命令行工具访问
- **实现**: 定义 `console_scripts` 入口点
- **命令**: 
  - `wifi-densepose` → `src.cli:cli`
  - `wdp` → `src.cli:cli`（快捷别名）

### 5. Python 版本检查
- **目的**: 确保运行时环境满足最低要求
- **实现**: 检查 `sys.version_info >= (3, 9)`
- **行为**: 不满足时调用 `sys.exit()` 终止安装

## 具体技术实现

### 核心函数实现

#### 版本获取
```python
def get_version():
    """Get version from src/__init__.py"""
    version_file = here / "src" / "__init__.py"
    if version_file.exists():
        with open(version_file, 'r') as f:
            for line in f:
                if line.startswith('__version__'):
                    return line.split('=')[1].strip().strip('"').strip("'")
    return "1.0.0"
```

#### 依赖读取
```python
def get_requirements():
    """Get requirements from requirements.txt or use defaults"""
    requirements_file = here / "requirements.txt"
    if requirements_file.exists():
        with open(requirements_file, 'r') as f:
            return [line.strip() for line in f if line.strip() and not line.startswith('#')]
    # 返回 87 个默认依赖...
```

### 依赖分类详情

#### 核心依赖（87 个包）
| 类别 | 关键包 | 版本要求 |
|-----|-------|---------|
| Web 框架 | fastapi, uvicorn | >=0.104.0, >=0.24.0 |
| 数据验证 | pydantic, pydantic-settings | >=2.5.0, >=2.1.0 |
| 数据库 | sqlalchemy, alembic, asyncpg, psycopg2-binary | >=2.0.0 |
| 缓存 | redis, aioredis | >=5.0.0, >=2.0.0 |
| 机器学习 | torch, torchvision | >=2.1.0, >=0.16.0 |
| 数据处理 | numpy, opencv-python, pillow, scikit-learn, scipy, pandas | 各 >= 指定版本 |
| 网络 | scapy, httpx | >=2.5.0, >=0.25.0 |
| 安全 | python-jose[cryptography], passlib[bcrypt] | >=3.3.0, >=1.7.4 |
| 任务队列 | celery, kombu | >=5.3.0 |

#### 开发依赖（13 个包）
- 测试: pytest, pytest-asyncio, pytest-cov, pytest-mock, pytest-xdist
- 代码质量: black, isort, flake8, mypy, pre-commit, bandit, safety

#### 可选依赖
- **docs**: sphinx, sphinx-rtd-theme, myst-parser
- **gpu**: nvidia-ml-py
- **monitoring**: grafana-api, influxdb-client, elasticsearch
- **deployment**: gunicorn, docker, kubernetes

### Setup 配置详解

```python
setup(
    name="wifi-densepose",
    version=get_version(),  # 动态获取: 1.1.0
    packages=find_packages(include=["src", "src.*"]),
    package_dir={"": "."},  # 包根目录为当前目录
    
    # 包含的数据文件
    package_data={
        "src": ["*.yaml", "*.yml", "*.json", "*.toml", "*.cfg", "*.ini"],
        "src.models": ["*.pth", "*.onnx", "*.pt"],  # ML 模型文件
        "src.config": ["*.yaml", "*.yml", "*.json"],
    },
    
    # Python 版本要求
    python_requires=">=3.9",
    
    # 依赖配置
    install_requires=get_requirements(),  # 87 个核心依赖
    extras_require={
        "dev": get_dev_requirements(),      # 13 个开发依赖
        "docs": [...],                       # 4 个文档依赖
        "gpu": [...],                        # 1 个 GPU 依赖
        "monitoring": [...],                 # 3 个监控依赖
        "deployment": [...],                 # 3 个部署依赖
    },
    
    # CLI 入口点
    entry_points={
        "console_scripts": [
            "wifi-densepose=src.cli:cli",
            "wdp=src.cli:cli",
        ],
    },
    
    # 元数据
    classifiers=[
        "Development Status :: 4 - Beta",
        "Programming Language :: Python :: 3.9",
        "Programming Language :: Python :: 3.10",
        "Programming Language :: Python :: 3.11",
        "Programming Language :: Python :: 3.12",
        # ... 更多分类器
    ],
)
```

## 关键代码路径与文件引用

### 文件依赖关系
```
v1/setup.py
├── 读取 ──> v1/src/__init__.py    (获取 __version__ = "1.1.0")
├── 读取 ──> v1/README.md          (获取 long_description)
├── 读取 ──> v1/requirements.txt   (获取依赖列表)
└── 引用 ──> v1/src/cli.py:cli     (CLI 入口点)
```

### 项目结构关联
```
/home/sansha/Github/RuView/
├── pyproject.toml          # 现代配置（主要）
├── requirements.txt        # 依赖列表
├── README.md              # 项目说明
└── v1/
    ├── setup.py           # 本文件（向后兼容）
    ├── __init__.py        # 包标记
    └── src/
        ├── __init__.py    # 版本定义 (1.1.0)
        ├── cli.py         # CLI 实现
        └── ...
```

## 依赖与外部交互

### 构建时依赖
| 工具/库 | 用途 | 来源 |
|--------|------|------|
| setuptools | 包构建和安装 | Python 标准工具 |
| Path (pathlib) | 路径操作 | Python 标准库 |
| os, sys | 系统操作 | Python 标准库 |

### 运行时依赖（通过 install_requires）
- **Web 服务**: FastAPI + Uvicorn 提供 ASGI 服务
- **数据库**: SQLAlchemy + Alembic + PostgreSQL 驱动
- **机器学习**: PyTorch + torchvision 用于 DensePose
- **缓存**: Redis 用于速率限制和会话
- **安全**: python-jose + passlib 用于 JWT 和密码哈希

### 外部文件交互
1. **读取 `src/__init__.py`**: 解析版本号
2. **读取 `README.md`**: 获取包描述
3. **读取 `requirements.txt`**: 获取依赖列表

## 风险、边界与改进建议

### 当前风险

#### 1. 配置重复风险
- **问题**: `setup.py` 和 `pyproject.toml` 可能包含重复或冲突的配置
- **影响**: 可能导致构建不一致
- **缓解**: 文件头部注释已说明 "The main configuration is in pyproject.toml"

#### 2. 版本解析脆弱性
- **问题**: `get_version()` 使用简单的字符串解析，如果 `src/__init__.py` 格式改变可能失败
- **当前代码**:
  ```python
  if line.startswith('__version__'):
      return line.split('=')[1].strip().strip('"').strip("'")
  ```
- **风险**: 无法处理多行赋值或复杂表达式

#### 3. 依赖列表维护
- **问题**: 默认依赖列表（87 个包）硬编码在文件中
- **风险**: 可能与 `pyproject.toml` 或 `requirements.txt` 不同步

### 边界情况

#### 1. 文件缺失处理
| 缺失文件 | 行为 | 回退值 |
|---------|------|-------|
| `src/__init__.py` | 返回默认版本 | `"1.0.0"` |
| `README.md` | 返回默认描述 | 硬编码字符串 |
| `requirements.txt` | 使用默认依赖 | 87 个包的硬编码列表 |

#### 2. Python 版本检查
```python
if sys.version_info < (3, 9):
    sys.exit("Python 3.9 or higher is required")
```
- 在 Python 3.8 或更早版本上安装时会直接退出

### 改进建议

#### 1. 版本解析增强
```python
def get_version():
    """更健壮的版本解析"""
    version_file = here / "src" / "__init__.py"
    if version_file.exists():
        content = version_file.read_text()
        # 使用正则表达式匹配
        import re
        match = re.search(r'^__version__\s*=\s*["\']([^"\']+)["\']', content, re.M)
        if match:
            return match.group(1)
    return "1.0.0"
```

#### 2. 配置单一来源
考虑完全迁移到 `pyproject.toml`，将 `setup.py` 简化为：
```python
from setuptools import setup
setup()  # 所有配置从 pyproject.toml 读取
```

#### 3. 依赖同步检查
添加 CI 检查确保 `setup.py`、 `pyproject.toml` 和 `requirements.txt` 的依赖一致：
```python
# 在 CI 中运行
python -c "from setup import get_requirements; print('\n'.join(get_requirements()))" > setup_reqs.txt
diff setup_reqs.txt requirements.txt
```

#### 4. 类型注解
为函数添加类型注解：
```python
from pathlib import Path
from typing import List

def get_version() -> str: ...
def get_requirements() -> List[str]: ...
def get_dev_requirements() -> List[str]: ...
```

### 维护优先级
- **中**: 该文件对向后兼容很重要，但主要配置已迁移到 `pyproject.toml`
- 建议定期验证与 `pyproject.toml` 的一致性
