# WiFi DensePose 完整 NumPy 系统研究文档

## 场景与职责

`script_5.py` 是 WiFi DensePose 项目的完整 NumPy 实现版本，提供了端到端的系统原型，包括 CSI 处理、模态转换、姿态估计等核心模块的纯 NumPy 模拟实现。该文件服务于以下场景：

1. **完整系统原型**：无需 PyTorch 即可运行完整的 WiFi DensePose 流程
2. **算法理解**：帮助研究者理解各模块之间的数据流和交互关系
3. **快速验证**：在部署到 GPU 之前快速验证算法逻辑
4. **教学演示**：作为教学材料展示 WiFi 感知系统的完整架构

该文件是 `script_4.py` 的增强版本，添加了模态转换网络和完整的系统管道。

## 功能点目的

### 1. CSI 相位处理器 (`CSIPhaseProcessor`)
- **目的**：修复版 CSI 相位预处理
- **改进点**（相比 `script_4.py`）：
  - 正确处理 150 维频率维度（5 samples × 30 subcarriers）
  - 按样本组（sample_group）分别处理相位序列
  - 更精确的解缠绕逻辑

### 2. 模态转换网络 (`ModalityTranslationNetwork`)
- **目的**：NumPy 模拟的模态转换网络
- **功能**：
  - 模拟幅度/相位特征编码
  - 模拟特征融合
  - 使用 scipy.zoom 模拟空间上采样
- **特点**：使用随机权重模拟神经网络行为

### 3. WiFi DensePose 系统 (`WiFiDensePoseSystem`)
- **目的**：整合所有模块的完整系统
- **处理流程**：
  1. CSI 相位清洗
  2. 模态转换（CSI → 图像域）
  3. DensePose 预测模拟
- **输出**：模拟的姿态估计结果

### 4. 系统配置 (`WiFiDensePoseConfig`)
- **目的**：系统参数集中管理
- **配置项**：硬件、网络、DensePose、训练参数

### 5. WiFi 数据模拟器 (`WiFiDataSimulator`)
- **目的**：生成合成数据用于演示
- **增强点**：修复了样本索引计算逻辑

## 具体技术实现

### 关键数据结构

```python
class WiFiDensePoseConfig:
    def __init__(self):
        # 硬件配置
        self.num_transmitters = 3
        self.num_receivers = 3
        self.num_subcarriers = 30
        self.sampling_rate = 100  # Hz
        self.consecutive_samples = 5
        
        # 网络配置
        self.input_amplitude_shape = (150, 3, 3)      # 5×30, 3×3
        self.input_phase_shape = (150, 3, 3)
        self.output_feature_shape = (3, 720, 1280)    # 720p RGB
        
        # DensePose 配置
        self.num_body_parts = 24
        self.num_keypoints = 17
        self.keypoint_heatmap_size = (56, 56)
        self.uv_map_size = (112, 112)
```

### 修复版 CSI 相位处理

```python
class CSIPhaseProcessor:
    def unwrap_phase(self, phase_data):
        """修复版：正确处理 5 个连续样本组"""
        unwrapped = np.copy(phase_data)
        
        # 遍历 5 个样本组
        for sample_group in range(5):
            start_idx = sample_group * 30
            end_idx = start_idx + 30
            
            for tx in range(3):
                for rx in range(3):
                    # 在每个样本组内解缠绕
                    for i in range(start_idx + 1, end_idx):
                        diff = unwrapped[i, tx, rx] - unwrapped[i-1, tx, rx]
                        
                        if diff > np.pi:
                            unwrapped[i, tx, rx] = unwrapped[i-1, tx, rx] + diff - 2*np.pi
                        elif diff < -np.pi:
                            unwrapped[i, tx, rx] = unwrapped[i-1, tx, rx] + diff + 2*np.pi
        
        return unwrapped
    
    def linear_fitting(self, phase_data):
        """修复版：按样本组分别拟合"""
        fitted_data = np.copy(phase_data)
        F = self.num_subcarriers
        
        for sample_group in range(5):
            start_idx = sample_group * 30
            end_idx = start_idx + 30
            
            for tx in range(3):
                for rx in range(3):
                    phase_seq = phase_data[start_idx:end_idx, tx, rx]
                    
                    if len(phase_seq) > 1:
                        alpha1 = (phase_seq[-1] - phase_seq[0]) / (2 * np.pi * F)
                        alpha0 = np.mean(phase_seq)
                        
                        frequencies = np.arange(1, len(phase_seq) + 1)
                        linear_trend = alpha1 * frequencies + alpha0
                        fitted_data[start_idx:end_idx, tx, rx] = phase_seq - linear_trend
        
        return fitted_data
```

### 模态转换网络（NumPy 模拟）

```python
class ModalityTranslationNetwork:
    def __init__(self, input_shape=(150, 3, 3), output_shape=(3, 720, 1280)):
        self.input_shape = input_shape
        self.output_shape = output_shape
        self.hidden_dim = 512
        
        # 随机初始化权重（模拟训练后的网络）
        np.random.seed(42)
        input_dim = np.prod(input_shape)  # 1350
        
        self.amp_weights = np.random.normal(0, 0.1, (input_dim, self.hidden_dim//4))    # 1350 × 128
        self.phase_weights = np.random.normal(0, 0.1, (input_dim, self.hidden_dim//4))  # 1350 × 128
        self.fusion_weights = np.random.normal(0, 0.1, (self.hidden_dim//2, 24*24))     # 256 × 576
    
    def encode_features(self, amplitude_data, phase_data):
        """模拟 MLP 编码"""
        # 展平输入
        amp_flat = amplitude_data.flatten()    # (1350,)
        phase_flat = phase_data.flatten()      # (1350,)
        
        # 线性变换 + tanh 激活
        amp_features = np.tanh(np.dot(amp_flat, self.amp_weights))      # (128,)
        phase_features = np.tanh(np.dot(phase_flat, self.phase_weights)) # (128,)
        
        return amp_features, phase_features
    
    def fuse_and_translate(self, amp_features, phase_features):
        """特征融合和空间转换"""
        # 拼接特征
        fused = np.concatenate([amp_features, phase_features])  # (256,)
        
        # 融合变换
        spatial_features = np.tanh(np.dot(fused, self.fusion_weights))  # (576,)
        
        # 重塑为空间图
        spatial_map = spatial_features.reshape(24, 24)
        
        # 使用 scipy.zoom 模拟上采样
        from scipy.ndimage import zoom
        upsampled = zoom(spatial_map, 
                        (self.output_shape[1]/24, self.output_shape[2]/24), 
                        order=1)  # 双线性插值
        
        # 创建 3 通道输出
        output = np.stack([upsampled, upsampled * 0.8, upsampled * 0.6])
        
        return output
    
    def forward(self, amplitude_data, phase_data):
        """完整前向传播"""
        amp_features, phase_features = self.encode_features(amplitude_data, phase_data)
        spatial_output = self.fuse_and_translate(amp_features, phase_features)
        return spatial_output
```

### 完整 WiFi DensePose 系统

```python
class WiFiDensePoseSystem:
    def __init__(self):
        self.config = WiFiDensePoseConfig()
        self.phase_processor = CSIPhaseProcessor(self.config.num_subcarriers)
        self.modality_network = ModalityTranslationNetwork()
    
    def process_csi_data(self, amplitude_data, phase_data):
        """完整处理管道"""
        # Step 1: 相位清洗
        sanitized_phase = self.phase_processor.sanitize_phase(phase_data)
        
        # Step 2: 模态转换
        spatial_features = self.modality_network.forward(amplitude_data, sanitized_phase)
        
        # Step 3: 模拟 DensePose 预测
        pose_prediction = self.simulate_densepose_prediction(spatial_features)
        
        return {
            'sanitized_phase': sanitized_phase,
            'spatial_features': spatial_features,
            'pose_prediction': pose_prediction
        }
    
    def simulate_densepose_prediction(self, spatial_features):
        """模拟 DensePose-RCNN 输出"""
        num_detected = np.random.randint(1, 4)  # 1-3 人
        
        predictions = []
        for i in range(num_detected):
            # 模拟边界框
            x = np.random.uniform(50, spatial_features.shape[1] - 150)
            y = np.random.uniform(50, spatial_features.shape[2] - 300)
            w = np.random.uniform(80, 150)
            h = np.random.uniform(200, 300)
            
            # 模拟置信度
            confidence = np.random.uniform(0.7, 0.95)
            
            # 模拟 17 个关键点
            keypoints = []
            for kp in range(17):
                kp_x = x + np.random.uniform(-w/4, w/4)
                kp_y = y + np.random.uniform(-h/4, h/4)
                kp_conf = np.random.uniform(0.6, 0.9)
                keypoints.extend([kp_x, kp_y, kp_conf])
            
            # 模拟 UV 映射
            uv_map = np.random.uniform(0, 1, (24, 112, 112))
            
            predictions.append({
                'bbox': [x, y, w, h],
                'confidence': confidence,
                'keypoints': keypoints,
                'uv_map': uv_map
            })
        
        return predictions
```

### 数据模拟器（修复版）

```python
class WiFiDataSimulator:
    def generate_csi_sample(self, num_people=1, movement_intensity=1.0):
        """修复版：正确的样本索引计算"""
        amplitude = np.ones(self.config.input_amplitude_shape) * 50
        phase = np.zeros(self.config.input_phase_shape)
        
        # 添加噪声
        amplitude += np.random.normal(0, 5, self.config.input_amplitude_shape)
        phase += np.random.normal(0, 0.1, self.config.input_phase_shape)
        
        # 模拟人体影响
        for person in range(num_people):
            pos_x = np.random.uniform(0.2, 0.8)
            pos_y = np.random.uniform(0.2, 0.8)
            
            for tx in range(3):
                for rx in range(3):
                    distance = np.sqrt((tx/2 - pos_x)**2 + (rx/2 - pos_y)**2)
                    attenuation = movement_intensity * np.exp(-distance * 2)
                    
                    for freq in range(30):
                        freq_effect = np.sin(2 * np.pi * freq / 30 + person * np.pi/2)
                        
                        # 修复：正确应用到所有 5 个样本
                        for sample in range(5):
                            sample_idx = sample * 30 + freq
                            amplitude[sample_idx, tx, rx] *= (1 - attenuation * 0.3 * freq_effect)
                            phase[sample_idx, tx, rx] += attenuation * freq_effect * movement_intensity
        
        return amplitude, phase
```

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/references/script_5.py` - 完整 NumPy 系统

### 相关实现文件
- `/home/sansha/Github/RuView/references/script_4.py` - 基础 NumPy 原型（无模态转换）
- `/home/sansha/Github/RuView/references/script_2.py` - PyTorch 模态转换网络
- `/home/sansha/Github/RuView/references/wifi_densepose_pytorch.py` - 完整 PyTorch 实现
- `/home/sansha/Github/RuView/references/script_6.py` - DensePose-RCNN 模拟

### 修复对比

| 问题 | `script_4.py` | `script_5.py` |
|------|---------------|---------------|
| 相位处理维度 | 沿整个 150 维处理 | 按 5 个样本组分别处理 |
| 样本索引 | 仅应用到 sample 0 | 正确应用到所有 5 个样本 |
| 模态转换 | 无 | NumPy 模拟实现 |
| 完整管道 | 仅数据生成 | 端到端系统 |

## 依赖与外部交互

### Python 依赖
| 包名 | 用途 |
|------|------|
| `numpy` | 数值计算 |
| `scipy.ndimage.zoom` | 图像上采样 |
| `typing` | 类型注解 |
| `collections.OrderedDict` | 有序字典 |
| `json` | JSON 序列化 |
| `subprocess` | 自动安装 scipy |

### 外部依赖
```python
import numpy as np
from typing import Dict, List, Tuple, Optional
from collections import OrderedDict
import json
import subprocess
import sys
```

### 自动安装逻辑
```python
try:
    from scipy.ndimage import zoom
except ImportError:
    print("Installing scipy...")
    subprocess.check_call([sys.executable, "-m", "pip", "install", "scipy"])
    from scipy.ndimage import zoom
```

## 风险、边界与改进建议

### 当前限制与风险

1. **模拟网络权重**
   - 使用随机权重模拟神经网络
   - **风险**：输出无实际意义，仅用于演示
   - **边界**：无法执行真实推理

2. **scipy 依赖**
   - 依赖 scipy.zoom 进行上采样
   - **风险**：嵌入式环境可能无法安装
   - **边界**：增加了部署复杂度

3. **性能瓶颈**
   - 嵌套循环处理 CSI 数据
   - **风险**：大数据量时速度慢
   - **边界**：未优化向量化

4. **简化物理模型**
   - 使用指数衰减模拟人体影响
   - **风险**：与真实 CSI 差异较大
   - **边界**：无法替代真实数据

### 改进建议

#### 短期优化
1. **纯 NumPy 上采样**
   ```python
   def upsample_numpy(self, spatial_map, target_shape):
       """使用纯 NumPy 实现上采样"""
       from numpy import kron
       # 使用 Kronecker 积进行最近邻上采样
       scale_h = target_shape[0] // spatial_map.shape[0]
       scale_w = target_shape[1] // spatial_map.shape[1]
       upsampled = kron(spatial_map, np.ones((scale_h, scale_w)))
       return upsampled[:target_shape[0], :target_shape[1]]
   ```

2. **向量化 CSI 处理**
   ```python
   def sanitize_phase_vectorized(self, phase_data):
       """向量化相位处理"""
       # 使用广播避免循环
       # 批量处理所有天线对
       pass
   ```

3. **预训练权重加载**
   ```python
   def load_weights(self, weights_file):
       """从文件加载模拟权重"""
       weights = np.load(weights_file)
       self.amp_weights = weights['amp_weights']
       self.phase_weights = weights['phase_weights']
       self.fusion_weights = weights['fusion_weights']
   ```

#### 中期改进
1. **ONNX Runtime 推理**
   ```python
   import onnxruntime as ort
   
   class WiFiDensePoseSystemONNX:
       def __init__(self, onnx_model_path):
           self.session = ort.InferenceSession(onnx_model_path)
       
       def predict(self, amplitude, phase):
           inputs = {
               'amplitude': amplitude,
               'phase': phase
           }
           return self.session.run(None, inputs)
   ```

2. **实时可视化**
   ```python
   import matplotlib.pyplot as plt
   from matplotlib.animation import FuncAnimation
   
   def visualize_realtime():
       """实时可视化 CSI 处理和姿态估计"""
       fig, axes = plt.subplots(2, 2, figsize=(12, 10))
       # 实现动画更新
   ```

3. **性能基准测试**
   ```python
   import time
   
   def benchmark():
       """系统性能基准测试"""
       times = []
       for _ in range(100):
           start = time.time()
           system.process_csi_data(amplitude, phase)
           times.append(time.time() - start)
       
       print(f"平均处理时间: {np.mean(times):.3f}s")
       print(f"FPS: {1/np.mean(times):.1f}")
   ```

#### 长期规划
1. **JIT 编译优化**
   ```python
   from numba import jit
   
   @jit(nopython=True)
   def unwrap_phase_fast(phase_data):
       """使用 Numba 加速相位解缠绕"""
       # JIT 编译版本
       pass
   ```

2. **并行处理**
   ```python
   from multiprocessing import Pool
   
   def process_batch_parallel(self, csi_batch):
       """并行处理批量 CSI 数据"""
       with Pool() as pool:
           results = pool.map(self.process_csi_data, csi_batch)
       return results
   ```

3. **Cython 扩展**
   ```cython
   # csi_processor.pyx
   cimport numpy as np
   
   def sanitize_phase_cython(np.ndarray phase_data):
       """Cython 加速版本"""
       # C 级别实现
       pass
   ```

---

**文档版本**: 1.0  
**研究日期**: 2026-04-05  
**文件大小**: 13,669 bytes  
**代码行数**: 354 lines
