# WiFi DensePose 条件依赖安装脚本研究文档

## 场景与职责

`script_3.py` 是 WiFi DensePose 项目的智能依赖安装脚本，实现了条件化的包安装机制。该文件服务于以下场景：

1. **环境自适应安装**：检测现有依赖，仅安装缺失的包
2. **跨平台兼容**：支持 Windows、Linux、macOS 等多种操作系统
3. **自动化部署**：作为 CI/CD 流程或自动化脚本的一部分
4. **用户友好**：提供清晰的安装进度反馈

与 `script_1.py` 的简单安装方式相比，该脚本更加智能和健壮，适合生产环境使用。

## 功能点目的

### 1. 条件安装检测 (`install_package`)
- **目的**：避免重复安装已存在的包
- **机制**：
  - 尝试导入目标模块
  - 导入成功则跳过安装
  - 导入失败则执行 pip 安装
- **优势**：节省时间，避免不必要的网络请求

### 2. 跨平台安装支持
- **目的**：确保脚本在不同操作系统上都能正常工作
- **实现**：使用 `sys.executable` 获取当前 Python 解释器路径
- **命令**：`[sys.executable, "-m", "pip", "install", package]`

### 3. 安装状态反馈
- **目的**：提供用户友好的安装进度信息
- **输出示例**：
  ```
  PyTorch already installed
  Installing PyTorch...
  NumPy already installed
  All packages ready!
  ```

## 具体技术实现

### 关键流程

```python
import subprocess
import sys

def install_package(package):
    """使用 subprocess 执行 pip 安装"""
    subprocess.check_call([sys.executable, "-m", "pip", "install", package])

# PyTorch 安装流程
try:
    import torch
    print("PyTorch already installed")
except ImportError:
    print("Installing PyTorch...")
    install_package("torch")
    install_package("torchvision")

# NumPy 安装流程
try:
    import numpy
    print("NumPy already installed")
except ImportError:
    print("Installing NumPy...")
    install_package("numpy")

print("All packages ready!")
```

### 条件安装逻辑

```
开始
  ↓
尝试导入 torch
  ↓
成功？ ──是──→ 打印 "已安装"
  ↓ 否
调用 pip install torch
  ↓
调用 pip install torchvision
  ↓
尝试导入 numpy
  ↓
成功？ ──是──→ 打印 "已安装"
  ↓ 否
调用 pip install numpy
  ↓
打印 "全部就绪"
  ↓
结束
```

### 依赖包清单

| 包名 | 检测方式 | 安装命令 | 用途 |
|------|----------|----------|------|
| `torch` | `import torch` | `pip install torch` | 深度学习框架 |
| `torchvision` | 随 torch 一起 | `pip install torchvision` | 视觉工具库 |
| `numpy` | `import numpy` | `pip install numpy` | 数值计算 |

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/references/script_3.py` - 条件安装脚本

### 对比文件
- `/home/sansha/Github/RuView/references/script_1.py` - 简单安装脚本（无条件检测）

### 依赖此文件的模块
所有其他 WiFi DensePose Python 脚本都依赖此文件安装的包：
- `/home/sansha/Github/RuView/references/wifi_densepose_pytorch.py` - 需要 torch, torchvision, numpy
- `/home/sansha/Github/RuView/references/script.py` - 需要 numpy
- `/home/sansha/Github/RuView/references/script_2.py` - 需要 torch 相关
- `/home/sansha/Github/RuView/references/script_4.py` - 需要 numpy
- `/home/sansha/Github/RuView/references/script_5.py` - 需要 numpy, scipy
- `/home/sansha/Github/RuView/references/script_6.py` - 需要 numpy
- `/home/sansha/Github/RuView/references/script_7.py` - 需要 numpy
- `/home/sansha/Github/RuView/references/script_8.py` - 需要 numpy

## 依赖与外部交互

### Python 标准库
| 模块 | 用途 |
|------|------|
| `subprocess` | 执行系统命令（pip） |
| `sys` | 获取 Python 解释器路径 |

### 外部依赖
```python
import subprocess
import sys
```

### 系统依赖
| 类型 | 名称 | 说明 |
|------|------|------|
| 可执行文件 | `pip` | Python 包管理器 |
| 网络 | PyPI | Python 包索引 |

### 执行流程
```
Python 解释器
    ↓
import subprocess, sys
    ↓
try: import torch
    ↓
subprocess.check_call([sys.executable, "-m", "pip", "install", "torch"])
    ↓
pip 下载并安装 torch
    ↓
try: import numpy
    ↓
subprocess.check_call(...)  # 安装 numpy
    ↓
完成
```

## 风险、边界与改进建议

### 当前限制与风险

1. **包版本管理**
   - 未指定具体版本号
   - **风险**：可能安装不兼容的最新版本
   - **边界**：无法复现特定版本环境

2. **错误处理不足**
   - 使用 `check_call` 会在失败时抛出异常
   - **风险**：网络问题、权限问题导致脚本崩溃
   - **边界**：无重试机制，无降级方案

3. **依赖不完整**
   - 仅安装 torch、torchvision、numpy
   - **风险**：缺少 scipy、matplotlib 等其他依赖
   - **边界**：其他脚本可能无法运行

4. **无虚拟环境检查**
   - 未检测是否在虚拟环境中运行
   - **风险**：可能污染系统 Python 环境
   - **边界**：无隔离保护

5. **GPU 版本检测**
   - 未检测 CUDA 可用性
   - **风险**：默认安装 CPU 版本，无法利用 GPU
   - **边界**：需要手动安装 CUDA 版本

### 改进建议

#### 短期优化
1. **添加版本约束**
   ```python
   PACKAGES = {
       'torch': 'torch>=1.9.0,<2.0.0',
       'torchvision': 'torchvision>=0.10.0,<0.15.0',
       'numpy': 'numpy>=1.19.0,<1.24.0',
   }
   ```

2. **增强错误处理**
   ```python
   import subprocess
   import sys
   from subprocess import CalledProcessError
   
   def install_package(package, max_retries=3):
       for attempt in range(max_retries):
           try:
               subprocess.check_call([sys.executable, "-m", "pip", "install", package])
               return True
           except CalledProcessError as e:
               if attempt < max_retries - 1:
                   print(f"Attempt {attempt + 1} failed, retrying...")
               else:
                   print(f"Failed to install {package}: {e}")
                   return False
   ```

3. **虚拟环境检测**
   ```python
   def check_virtual_env():
       in_venv = (
           hasattr(sys, 'real_prefix') or
           (hasattr(sys, 'base_prefix') and sys.base_prefix != sys.prefix)
       )
       if not in_venv:
           print("⚠ Warning: Not running in a virtual environment!")
           response = input("Continue anyway? (y/n): ")
           if response.lower() != 'y':
               sys.exit(1)
   ```

4. **完整依赖列表**
   ```python
   REQUIRED_PACKAGES = [
       ('torch', 'torch>=1.9.0'),
       ('torchvision', 'torchvision>=0.10.0'),
       ('numpy', 'numpy>=1.19.0'),
       ('scipy', 'scipy>=1.5.0'),
       ('matplotlib', 'matplotlib>=3.3.0'),
   ]
   
   for module_name, package_spec in REQUIRED_PACKAGES:
       try:
           __import__(module_name)
           print(f"✓ {module_name} already installed")
       except ImportError:
           print(f"Installing {package_spec}...")
           install_package(package_spec)
   ```

#### 中期改进
1. **GPU 自动检测**
   ```python
   def install_pytorch():
       try:
           result = subprocess.run(['nvidia-smi'], capture_output=True)
           has_gpu = result.returncode == 0
       except FileNotFoundError:
           has_gpu = False
       
       if has_gpu:
           print("CUDA detected, installing GPU version...")
           install_package("torch torchvision --index-url https://download.pytorch.org/whl/cu118")
       else:
           print("No CUDA detected, installing CPU version...")
           install_package("torch torchvision --index-url https://download.pytorch.org/whl/cpu")
   ```

2. **requirements.txt 生成**
   ```python
   def generate_requirements():
       requirements = """
       torch>=1.9.0
       torchvision>=0.10.0
       numpy>=1.19.0
       scipy>=1.5.0
       matplotlib>=3.3.0
       """
       with open('requirements.txt', 'w') as f:
           f.write(requirements.strip())
       print("Generated requirements.txt")
   ```

3. **安装日志记录**
   ```python
   import logging
   import datetime
   
   logging.basicConfig(
       filename=f'install_{datetime.datetime.now():%Y%m%d_%H%M%S}.log',
       level=logging.INFO,
       format='%(asctime)s - %(levelname)s - %(message)s'
   )
   
   def install_package(package):
       logging.info(f"Installing {package}...")
       try:
           subprocess.check_call([sys.executable, "-m", "pip", "install", package])
           logging.info(f"Successfully installed {package}")
       except CalledProcessError as e:
           logging.error(f"Failed to install {package}: {e}")
           raise
   ```

#### 长期规划
1. **Conda 环境支持**
   ```python
   def install_with_conda(package):
       try:
           subprocess.check_call(['conda', 'install', '-y', package])
           return True
       except (CalledProcessError, FileNotFoundError):
           return False
   
   def smart_install(package):
       # 优先尝试 conda，失败后使用 pip
       if not install_with_conda(package):
           install_package(package)
   ```

2. **依赖冲突解决**
   ```python
   import pkg_resources
   
   def check_compatibility():
       """检查已安装包的版本兼容性"""
       installed = {dist.key: dist.version for dist in pkg_resources.working_set}
       # 检查已知冲突组合
       conflicts = [
           ('torch', '1.12.0', 'numpy', '1.24.0'),  # 示例冲突
       ]
       for pkg1, ver1, pkg2, ver2 in conflicts:
           if installed.get(pkg1) == ver1 and installed.get(pkg2) == ver2:
               print(f"Warning: Known conflict between {pkg1}=={ver1} and {pkg2}=={ver2}")
   ```

3. **交互式安装向导**
   ```python
   def interactive_install():
       print("WiFi DensePose 安装向导")
       print("1. 基础安装 (CPU)")
       print("2. 完整安装 (GPU)")
       print("3. 开发安装 (包含测试依赖)")
       
       choice = input("请选择 (1/2/3): ")
       profiles = {
           '1': ['torch', 'torchvision', 'numpy'],
           '2': ['torch', 'torchvision', 'numpy', 'scipy'],
           '3': ['torch', 'torchvision', 'numpy', 'scipy', 'matplotlib', 'pytest'],
       }
       
       for package in profiles.get(choice, profiles['1']):
           install_package(package)
   ```

### 完整改进版本示例

```python
#!/usr/bin/env python3
"""
WiFi DensePose 智能依赖安装脚本
支持条件安装、版本约束、错误重试
"""

import subprocess
import sys
import argparse
from subprocess import CalledProcessError
from typing import List, Tuple

# 依赖配置：模块名 -> 包规格
REQUIRED_PACKAGES: List[Tuple[str, str]] = [
    ('torch', 'torch>=1.9.0,<2.0.0'),
    ('torchvision', 'torchvision>=0.10.0,<0.15.0'),
    ('numpy', 'numpy>=1.19.0,<1.24.0'),
    ('scipy', 'scipy>=1.5.0'),
    ('matplotlib', 'matplotlib>=3.3.0'),
]

def check_virtual_env() -> bool:
    """检查是否在虚拟环境中运行"""
    return (
        hasattr(sys, 'real_prefix') or
        (hasattr(sys, 'base_prefix') and sys.base_prefix != sys.prefix)
    )

def install_package(package: str, max_retries: int = 3) -> bool:
    """安装包，支持重试"""
    for attempt in range(max_retries):
        try:
            subprocess.check_call(
                [sys.executable, "-m", "pip", "install", package],
                stdout=subprocess.DEVNULL,
                stderr=subprocess.PIPE
            )
            return True
        except CalledProcessError:
            if attempt < max_retries - 1:
                print(f"  Retry {attempt + 1}/{max_retries}...")
    return False

def main():
    parser = argparse.ArgumentParser(description='Install WiFi DensePose dependencies')
    parser.add_argument('--force', action='store_true', help='Force reinstall')
    parser.add_argument('--no-venv-check', action='store_true', help='Skip venv check')
    args = parser.parse_args()
    
    # 虚拟环境检查
    if not args.no_venv_check and not check_virtual_env():
         print("⚠ Warning: Not in virtual environment!")
    
    print("WiFi DensePose 依赖安装")
    print("=" * 40)
    
    success_count = 0
    for module_name, package_spec in REQUIRED_PACKAGES:
        if not args.force:
            try:
                __import__(module_name)
                print(f"✓ {module_name} already installed")
                success_count += 1
                continue
            except ImportError:
                pass
        
        print(f"Installing {package_spec}...")
        if install_package(package_spec):
            print(f"✓ {module_name} installed successfully")
            success_count += 1
        else:
            print(f"✗ Failed to install {module_name}")
    
    print("=" * 40)
    print(f"安装完成: {success_count}/{len(REQUIRED_PACKAGES)}")
    
    return 0 if success_count == len(REQUIRED_PACKAGES) else 1

if __name__ == "__main__":
    sys.exit(main())
```

---

**文档版本**: 1.0  
**研究日期**: 2026-04-05  
**文件大小**: 530 bytes  
**代码行数**: 23 lines
