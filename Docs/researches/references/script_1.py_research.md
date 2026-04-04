# WiFi DensePose 依赖安装脚本研究文档

## 场景与职责

`script_1.py` 是 WiFi DensePose 项目的极简依赖安装脚本，专门用于快速配置开发和运行环境。该文件服务于以下场景：

1. **环境初始化**：在新环境中一键安装必要的 Python 包
2. **Jupyter Notebook 集成**：支持在 Notebook 单元格中直接执行安装
3. **快速原型验证**：确保基础依赖可用，便于快速测试代码片段
4. **教育演示**：简化学生或研究者的环境配置流程

该文件是项目入门的第一站，确保用户能够快速搭建起运行 WiFi DensePose 代码所需的基础环境。

## 功能点目的

### 1. PyTorch 生态安装
- **目的**：安装深度学习框架 PyTorch 及其计算机视觉库 torchvision
- **功能**：使用 `!pip install` 魔法命令（Jupyter 风格）
- **意义**：PyTorch 是神经网络实现的基础依赖

### 2. 科学计算库安装
- **目的**：安装 NumPy、SciPy、Matplotlib
- **功能**：
  - `numpy`: 数值计算基础
  - `scipy`: 科学计算（信号处理、优化等）
  - `matplotlib`: 数据可视化
- **意义**：支撑 CSI 数据处理和结果展示

### 3. 安装状态反馈
- **目的**：提供简单的安装完成确认
- **功能**：打印 "Packages installed successfully!"

## 具体技术实现

### 关键流程

```python
# 依赖安装命令
!pip install torch torchvision numpy scipy matplotlib

# 安装完成确认
print("Packages installed successfully!")
```

### 依赖包说明

| 包名 | 版本要求 | 用途 | 在项目中使用位置 |
|------|----------|------|-----------------|
| `torch` | >=1.9.0 | 深度学习框架 | `wifi_densepose_pytorch.py` |
| `torchvision` | >=0.10.0 | 计算机视觉工具 | 图像预处理、数据增强 |
| `numpy` | >=1.19.0 | 数值计算 | 所有 CSI 处理脚本 |
| `scipy` | >=1.5.0 | 科学计算 | `script.py` 中的滤波 |
| `matplotlib` | >=3.3.0 | 可视化 | 结果绘图、调试 |

### 安装方式说明

脚本使用 Jupyter Notebook 风格的 `!pip install` 命令：
- `!` 表示在 shell 中执行命令
- 适用于 Jupyter Notebook/Lab 环境
- 在普通 Python 脚本中需改为 `subprocess` 调用

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/references/script_1.py` - 依赖安装脚本

### 依赖此文件的模块
- `/home/sansha/Github/RuView/references/wifi_densepose_pytorch.py` - 需要 torch, torchvision
- `/home/sansha/Github/RuView/references/script.py` - 需要 numpy, scipy
- `/home/sansha/Github/RuView/references/script_2.py` - 需要 torch 相关
- `/home/sansha/Github/RuView/references/script_3.py` - 条件安装脚本（替代方案）
- `/home/sansha/Github/RuView/references/script_4.py` - 需要 numpy
- `/home/sansha/Github/RuView/references/script_5.py` - 需要 numpy, scipy
- `/home/sansha/Github/RuView/references/script_6.py` - 需要 numpy
- `/home/sansha/Github/RuView/references/script_7.py` - 需要 numpy
- `/home/sansha/Github/RuView/references/script_8.py` - 需要 numpy, csv

## 依赖与外部交互

### 外部依赖
| 类型 | 名称 | 说明 |
|------|------|------|
| Shell | `pip` | Python 包管理器 |
| Network | PyPI | Python 包索引服务器 |

### 执行环境
- **推荐环境**：Jupyter Notebook / Google Colab
- **替代环境**：IPython、标准 Python 解释器（需修改语法）

## 风险、边界与改进建议

### 当前限制与风险

1. **Jupyter 专用语法**
   - 使用 `!pip install` 魔法命令
   - **风险**：在标准 Python 环境中会报错
   - **边界**：仅适用于 Notebook 环境

2. **无版本约束**
   - 未指定具体版本号
   - **风险**：可能安装不兼容的新版本
   - **边界**：依赖最新版本，可能引入 breaking changes

3. **无错误处理**
   - 缺少安装失败检测
   - **风险**：网络问题或权限问题导致静默失败
   - **边界**：无法获知安装是否真正成功

4. **无 GPU 支持检测**
   - 未区分 CPU/GPU 版本的 PyTorch
   - **风险**：默认安装 CPU 版本，无法利用 GPU 加速
   - **边界**：需要手动安装 CUDA 版本

5. **依赖冲突**
   - 未检查现有已安装包
   - **风险**：可能覆盖或破坏现有环境
   - **边界**：无虚拟环境隔离建议

### 改进建议

#### 短期优化
1. **跨环境兼容版本**
   ```python
   import subprocess
   import sys
   
   def install_packages():
       packages = ['torch', 'torchvision', 'numpy', 'scipy', 'matplotlib']
       for package in packages:
           try:
               __import__(package)
               print(f"{package} already installed")
           except ImportError:
               print(f"Installing {package}...")
               subprocess.check_call([sys.executable, "-m", "pip", "install", package])
   
   if __name__ == "__main__":
       install_packages()
   ```

2. **requirements.txt 生成**
   ```python
   # 创建 requirements.txt
   requirements = """
   torch>=1.9.0
   torchvision>=0.10.0
   numpy>=1.19.0
   scipy>=1.5.0
   matplotlib>=3.3.0
   """
   with open('requirements.txt', 'w') as f:
       f.write(requirements.strip())
   ```

3. **版本锁定**
   ```python
   # 指定兼容版本
   !pip install torch==1.12.0 torchvision==0.13.0 numpy==1.21.0 scipy==1.7.0 matplotlib==3.5.0
   ```

#### 中期改进
1. **GPU 自动检测**
   ```python
   import torch
   
   def install_pytorch_with_cuda():
       if torch.cuda.is_available():
           print("CUDA detected, installing GPU version...")
           !pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
       else:
           print("No CUDA detected, installing CPU version...")
           !pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
   ```

2. **虚拟环境检查**
   ```python
   import sys
   
   def check_virtual_env():
       if hasattr(sys, 'real_prefix') or (hasattr(sys, 'base_prefix') and sys.base_prefix != sys.prefix):
           print("✓ Running in virtual environment")
       else:
           print("⚠ Warning: Not in virtual environment. Consider using venv/conda.")
   ```

3. **依赖树检查**
   ```python
   import pkg_resources
   
   def check_dependencies():
       """检查已安装包的版本兼容性"""
       installed = {dist.key: dist.version for dist in pkg_resources.working_set}
       for package in ['torch', 'torchvision', 'numpy']:
           if package in installed:
               print(f"{package}: {installed[package]}")
   ```

#### 长期规划
1. **Conda 环境配置**
   ```yaml
   # environment.yml
   name: wifi-densepose
   channels:
     - pytorch
     - conda-forge
   dependencies:
     - python=3.9
     - pytorch>=1.9.0
     - torchvision>=0.10.0
     - numpy>=1.19.0
     - scipy>=1.5.0
     - matplotlib>=3.3.0
   ```

2. **Docker 镜像**
   ```dockerfile
   FROM pytorch/pytorch:1.12.0-cuda11.3-cudnn8-runtime
   RUN pip install scipy matplotlib
   WORKDIR /workspace
   COPY . .
   ```

3. **自动安装脚本**
   ```python
   # setup.py 或 install.py
   from setuptools import setup, find_packages
   
   setup(
       name='wifi-densepose',
       version='0.1.0',
       packages=find_packages(),
       install_requires=[
           'torch>=1.9.0',
           'torchvision>=0.10.0',
           'numpy>=1.19.0',
           'scipy>=1.5.0',
           'matplotlib>=3.3.0',
       ],
   )
   ```

### 最佳实践建议

```python
# 推荐的跨平台安装脚本
"""
WiFi DensePose 依赖安装脚本
支持 Jupyter Notebook 和标准 Python 环境
"""

import sys
import subprocess

REQUIRED_PACKAGES = {
    'torch': 'torch>=1.9.0',
    'torchvision': 'torchvision>=0.10.0',
    'numpy': 'numpy>=1.19.0',
    'scipy': 'scipy>=1.5.0',
    'matplotlib': 'matplotlib>=3.3.0',
}

def is_notebook():
    """检测是否在 Jupyter Notebook 中运行"""
    try:
        shell = get_ipython().__class__.__name__
        return shell == 'ZMQInteractiveShell'
    except NameError:
        return False

def install_package(package_spec):
    """安装单个包"""
    if is_notebook():
        !pip install {package_spec}
    else:
        subprocess.check_call([sys.executable, "-m", "pip", "install", package_spec])

def main():
    print("WiFi DensePose 依赖安装")
    print("=" * 40)
    
    for module, spec in REQUIRED_PACKAGES.items():
        try:
             __import__(module)
            print(f"✓ {module} already installed")
        except ImportError:
            print(f"Installing {spec}...")
            install_package(spec)
    
    print("=" * 40)
    print("✓ All packages installed successfully!")

if __name__ == "__main__":
    main()
```

---

**文档版本**: 1.0  
**研究日期**: 2026-04-05  
**文件大小**: 123 bytes  
**代码行数**: 3 lines
