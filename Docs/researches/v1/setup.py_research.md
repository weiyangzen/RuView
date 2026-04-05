# v1/setup.py 深度研究文档

## 场景与职责

`v1/setup.py` 是 WiFi-DensePose 项目的传统 Python 包安装脚本，基于 `setuptools` 构建系统。该文件明确声明为**向后兼容**而维护，主配置已迁移至项目根目录的 `pyproject.toml`（符合 PEP 621 标准）。

**核心职责：**
1. **向后兼容支持**：为旧版 pip/setuptools 提供安装入口
2. **动态元数据生成**：从其他文件读取版本、依赖等信息
3. **包配置定义**：定义包结构、入口点、分类器等元数据

## 功能点目的

### 1. 动态版本获取 (`get_version`)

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

**目的**：避免版本号硬编码，实现单一数据源 (Single Source of Truth)
**实现**：通过正则式解析 `src/__init__.py` 中的 `__version__` 变量
**回退**：文件不存在时返回默认版本 "1.0.0"

### 2. 长描述获取 (`get_long_description`)

```python
def get_long_description():
    """Get long description from README.md"""
    readme_file = here / "README.md"
    if readme_file.exists():
        with open(readme_file, 'r', encoding='utf-8') as f:
            return f.read()
    return "WiFi-based human pose estimation..."
```

**目的**：为 PyPI 发布提供项目描述
**实现**：读取项目根目录 README.md

### 3. 依赖管理 (`get_requirements`)

```python
def get_requirements():
    """Get requirements from requirements.txt or use defaults"""
    requirements_file = here / "requirements.txt"
    if requirements_file.exists():
        with open(requirements_file, 'r') as f:
            return [line.strip() for line in f if line.strip() and not line.startswith('#')]
    # Default requirements (should match pyproject.toml)
    return ["fastapi>=0.104.0", "uvicorn[standard]>=0.24.0", ...]
```

**目的**：支持从 requirements.txt 动态读取依赖
**默认依赖列表**：包含 40+ 个核心依赖项，覆盖：
- Web 框架：FastAPI, Uvicorn, Pydantic
- 数据库：SQLAlchemy, Alembic, asyncpg, psycopg2-binary
- 缓存：Redis, aioredis
- 机器学习：PyTorch, torchvision, NumPy, OpenCV
- 信号处理：SciPy, Matplotlib, Pandas
- 网络：Scapy, PySerial, Paramiko
- 任务队列：Celery, Kombu
- 安全：python-jose, passlib

### 4. 开发依赖 (`get_dev_requirements`)

```python
def get_dev_requirements():
    """Get development requirements"""
    return [
        "pytest>=7.4.0",
        "pytest-asyncio>=0.21.0",
        "pytest-cov>=4.1.0",
        ...
    ]
```

**包含工具**：pytest 测试框架、black 格式化、isort 导入排序、flake8 代码检查、mypy 类型检查、pre-commit 钩子、bandit 安全扫描、safety 依赖安全检查

## 具体技术实现

### 核心 setup() 调用分析

```python
setup(
    name="wifi-densepose",
    version=get_version(),           # 动态获取: 1.1.0 (来自 src/__init__.py)
    description="WiFi-based human pose estimation...",
    long_description=get_long_description(),
    long_description_content_type="text/markdown",
    
    # 作者信息
    author="rUv",
    author_email="ruv@ruv.net",
    
    # URLs
    url="https://github.com/ruvnet/wifi-densepose",
    project_urls={
        "Documentation": "...",
        "Source": "...",
        "Tracker": "...",
    },
    
    # 包配置
    packages=find_packages(include=["src", "src.*"]),
    package_dir={"": "."},
    
    # 数据文件包含
    package_data={
        "src": ["*.yaml", "*.yml", "*.json", "*.toml", "*.cfg", "*.ini"],
        "src.models": ["*.pth", "*.onnx", "*.pt"],      # 模型权重文件
        "src.config": ["*.yaml", "*.yml", "*.json"],    # 配置文件
    },
    include_package_data=True,
    
    # Python 版本要求
    python_requires=">=3.9",
    
    # 依赖配置
    install_requires=get_requirements(),
    extras_require={
        "dev": get_dev_requirements(),
        "docs": ["sphinx>=7.2.0", ...],
        "gpu": ["torch>=2.1.0", "nvidia-ml-py>=12.535.0"],
        "monitoring": ["grafana-api", "influxdb-client", "elasticsearch"],
        "deployment": ["gunicorn", "docker", "kubernetes"],
    },
    
    # 入口点
    entry_points={
        "console_scripts": [
            "wifi-densepose=src.cli:cli",    # 主 CLI 命令
            "wdp=src.cli:cli",                # 短别名
        ],
        "wifi_densepose.plugins": [],        # 插件扩展点
    },
    
    # 分类器 (PyPI)
    classifiers=[
        "Development Status :: 4 - Beta",
        "Intended Audience :: Developers",
        "Intended Audience :: Science/Research",
        "License :: OSI Approved :: MIT License",
        "Programming Language :: Python :: 3.9",
        "Programming Language :: Python :: 3.10",
        "Programming Language :: Python :: 3.11",
        "Programming Language :: Python :: 3.12",
        "Topic :: Scientific/Engineering :: Artificial Intelligence",
        ...
    ],
    
    license="MIT",
    zip_safe=False,      # 包含数据文件，不安全压缩
    platforms=["any"],
)
```

### Python 版本检查

```python
if sys.version_info < (3, 9):
    sys.exit("Python 3.9 or higher is required")
```

**强制要求**：Python 3.9+（与 pyproject.toml 一致）

## 关键代码路径与文件引用

### 文件读取依赖

| 函数 | 读取文件 | 用途 | 回退值 |
|------|---------|------|--------|
| `get_version()` | `src/__init__.py` | 解析 `__version__` | "1.0.0" |
| `get_long_description()` | `README.md` | PyPI 描述 | 默认描述字符串 |
| `get_requirements()` | `requirements.txt` | 运行时依赖 | 硬编码默认列表 |

### 与 pyproject.toml 的对比

| 配置项 | setup.py | pyproject.toml | 状态 |
|--------|----------|----------------|------|
| 版本 | 动态读取 src/__init__.py | `version = "1.2.0"` | ⚠️ 不一致 |
| 依赖 | 40+ 项硬编码 | 类似列表 | ✅ 基本一致 |
| Python 要求 | >=3.9 | >=3.9 | ✅ 一致 |
| 入口点 | wifi-densepose, wdp | 相同 | ✅ 一致 |
| extras | dev, docs, gpu, monitoring, deployment | 相同 | ✅ 一致 |

### 版本号不一致问题

```
pyproject.toml:     version = "1.2.0"
src/__init__.py:    __version__ = "1.1.0"
setup.py 读取:      返回 "1.1.0"
```

**风险**：如果使用 setup.py 构建，发布的版本将是 1.1.0，而 pyproject.toml 声明为 1.2.0

## 依赖与外部交互

### 构建时依赖

```python
from setuptools import setup, find_packages
import os
import sys
from pathlib import Path
```

### 运行时依赖 (40+ 包)

**核心框架**：
- `fastapi>=0.104.0` - 现代 Web 框架
- `uvicorn[standard]>=0.24.0` - ASGI 服务器
- `pydantic>=2.5.0`, `pydantic-settings>=2.1.0` - 数据验证

**数据库**：
- `sqlalchemy>=2.0.0` - ORM
- `alembic>=1.13.0` - 数据库迁移
- `asyncpg>=0.29.0` - 异步 PostgreSQL
- `psycopg2-binary>=2.9.0` - 同步 PostgreSQL

**机器学习**：
- `torch>=2.1.0`, `torchvision>=0.16.0` - PyTorch 深度学习
- `numpy>=1.24.0` - 数值计算
- `opencv-python>=4.8.0` - 计算机视觉
- `scikit-learn>=1.3.0` - 机器学习工具

**网络与硬件**：
- `scapy>=2.5.0` - 网络包处理
- `pyserial>=3.5` - 串口通信
- `paramiko>=3.3.0` - SSH 连接

**任务队列**：
- `celery>=5.3.0`, `kombu>=5.3.0` - 分布式任务队列

### 可选依赖组

```python
extras_require = {
    "dev": [...],        # 开发工具
    "docs": [...],       # 文档构建
    "gpu": [...],        # GPU 支持
    "monitoring": [...], # 监控工具
    "deployment": [...], # 部署工具
}
```

## 风险、边界与改进建议

### 主要风险

1. **配置双轨制风险**：
   - setup.py 与 pyproject.toml 并存
   - 可能导致构建行为不一致
   - 维护成本增加

2. **版本号不一致**：
   - pyproject.toml: 1.2.0
   - src/__init__.py: 1.1.0
   - 可能发布错误版本

3. **路径依赖风险**：
   ```python
   here = Path(__file__).parent.absolute()
   os.chdir(here)
   ```
   - 修改工作目录可能影响其他操作

4. **动态执行风险**：
   - `get_version()` 通过字符串解析获取版本
   - 如果 `__init__.py` 格式变化，解析可能失败

### 边界情况

1. **文件缺失处理**：
   - `src/__init__.py` 不存在 → 返回 "1.0.0"
   - `README.md` 不存在 → 返回默认描述
   - `requirements.txt` 不存在 → 使用硬编码依赖

2. **编码问题**：
   - README.md 使用 utf-8 编码读取
   - 如果文件使用其他编码，可能出错

3. **构建环境**：
   - 需要 setuptools 支持
   - 旧版 pip 可能无法识别 pyproject.toml

### 改进建议

1. **统一版本管理**：
   ```python
   # 建议：使用 importlib.metadata
   from importlib.metadata import version
   __version__ = version("wifi-densepose")
   ```

2. **迁移至纯 pyproject.toml**：
   - 删除 setup.py
   - 使用 `pip install build` + `python -m build`

3. **保留 setup.py 的最小化**：
   ```python
   # 如果必须保留，简化为：
   from setuptools import setup
   setup()  # 所有配置从 pyproject.toml 读取
   ```

4. **版本同步检查**：
   ```python
   # 添加 CI 检查
   import tomllib
   with open("pyproject.toml", "rb") as f:
       pyproject_version = tomllib.load(f)["project"]["version"]
   # 与 src/__init__.py 中的版本比较
   ```

5. **移除工作目录修改**：
   ```python
   # 危险代码
   os.chdir(here)
   # 改为使用绝对路径，不修改全局状态
   ```

### 维护优先级

| 优先级 | 任务 | 影响 |
|--------|------|------|
| 高 | 同步版本号 | 避免发布错误版本 |
| 高 | 移除 os.chdir() | 避免副作用 |
| 中 | 添加 setup.py 弃用警告 | 引导用户使用现代方式 |
| 低 | 完全迁移至 pyproject.toml | 长期技术债务清理 |
