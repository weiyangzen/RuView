# WiFi DensePose NumPy 原型系统研究文档

## 场景与职责

`script_4.py` 是 WiFi DensePose 项目的完整 NumPy 原型实现，提供了不依赖 PyTorch 的纯 Python 实现方案。该文件服务于以下场景：

1. **算法原型验证**：在无需 GPU 和深度学习框架的环境中快速验证算法逻辑
2. **教育演示**：帮助学生理解 WiFi DensePose 的核心原理，无需深度学习背景
3. **嵌入式部署**：为资源受限设备（如树莓派）提供轻量级参考实现
4. **调试工具**：作为 PyTorch 实现的参考对照，便于定位问题

该文件是一个完整的端到端原型系统，包含 CSI 处理、数据模拟、配置管理等功能模块。

## 功能点目的

### 1. CSI 相位处理器 (`CSIPhaseProcessor`)
- **目的**：纯 NumPy 实现的 CSI 相位数据预处理
- **功能**：
  - 相位解缠绕（unwrap_phase）
  - 简单平滑滤波（apply_filters）- 使用移动平均替代 scipy
  - 线性趋势去除（linear_fitting）
  - 完整处理管道（sanitize_phase）带进度打印
- **特点**：不依赖 scipy，纯 NumPy 实现

### 2. 系统配置管理 (`WiFiDensePoseConfig`)
- **目的**：集中管理所有系统参数
- **配置类别**：
  - **硬件配置**：发射/接收天线数量、子载波数、采样率
  - **网络配置**：输入/输出张量形状
  - **DensePose 配置**：身体部位数、关键点数、热力图尺寸
  - **训练配置**：学习率、批次大小、训练轮数、损失权重

### 3. WiFi 数据模拟器 (`WiFiDataSimulator`)
- **目的**：生成逼真的合成 CSI 数据用于测试和演示
- **功能**：
  - **CSI 数据生成**：模拟幅度和相位数据，包含人体运动影响
  - **姿态真值生成**：生成模拟的人体边界框和关键点标注
- **物理模型**：
  - 距离衰减：`attenuation = exp(-distance * 2)`
  - 频率效应：`sin(2π * freq / 30 + person * π/2)`
  - 多径叠加：多个人体的信号叠加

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
        # 150 = 5 consecutive samples × 30 subcarriers
        self.input_amplitude_shape = (150, 3, 3)
        self.input_phase_shape = (150, 3, 3)
        self.output_feature_shape = (3, 720, 1280)
        
        # DensePose 配置
        self.num_body_parts = 24
        self.num_keypoints = 17  # COCO 格式
        self.keypoint_heatmap_size = (56, 56)
        self.uv_map_size = (112, 112)
        
        # 训练配置
        self.learning_rate = 1e-3
        self.batch_size = 16
        self.num_epochs = 145000
        self.lambda_dp = 0.6  # DensePose 损失权重
        self.lambda_kp = 0.3  # 关键点损失权重
        self.lambda_tr = 0.1  # 迁移学习损失权重
```

### CSI 数据处理流程

```python
class CSIPhaseProcessor:
    def unwrap_phase(self, phase_data):
        """相位解缠绕处理 π 跳变"""
        unwrapped = np.copy(phase_data)
        
        for i in range(1, phase_data.shape[1]):
            diff = unwrapped[:, i] - unwrapped[:, i-1]
            
            # 解缠绕逻辑
            unwrapped[:, i] = np.where(diff > np.pi, 
                                     unwrapped[:, i-1] + diff - 2*np.pi,
                                     unwrapped[:, i])
            unwrapped[:, i] = np.where(diff < -np.pi,
                                     unwrapped[:, i-1] + diff + 2*np.pi,
                                     unwrapped[:, i])
        
        return unwrapped
    
    def apply_filters(self, phase_data):
        """简单移动平均滤波（无 scipy 依赖）"""
        filtered = np.copy(phase_data)
        
        # 时域平滑
        for i in range(1, phase_data.shape[0]-1):
            filtered[i] = (phase_data[i-1] + phase_data[i] + phase_data[i+1]) / 3
        
        # 频域平滑
        for i in range(1, phase_data.shape[1]-1):
            filtered[:, i] = (filtered[:, i-1] + filtered[:, i] + filtered[:, i+1]) / 3
        
        return filtered
    
    def linear_fitting(self, phase_data):
        """线性拟合去除系统性漂移"""
        fitted_data = np.copy(phase_data)
        F = self.num_subcarriers
        
        for sample_idx in range(phase_data.shape[0]):
            for ant_i in range(phase_data.shape[2]):
                for ant_j in range(phase_data.shape[3]):
                    phase_seq = phase_data[sample_idx, :, ant_i, ant_j]
                    
                    # 线性系数
                    alpha1 = (phase_seq[-1] - phase_seq[0]) / (2 * np.pi * F)
                    alpha0 = np.mean(phase_seq)
                    
                    # 去除线性趋势
                    frequencies = np.arange(1, F + 1)
                    linear_trend = alpha1 * frequencies + alpha0
                    fitted_data[sample_idx, :, ant_i, ant_j] = phase_seq - linear_trend
        
        return fitted_data
```

### WiFi 数据模拟器

```python
class WiFiDataSimulator:
    def generate_csi_sample(self, num_people=1, movement_intensity=1.0):
        """生成合成 CSI 数据"""
        # 基础信号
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
                    # 距离衰减
                    distance = np.sqrt((tx/2 - pos_x)**2 + (rx/2 - pos_y)**2)
                    attenuation = movement_intensity * np.exp(-distance * 2)
                    
                    # 频率相关效应
                    for freq in range(30):
                        freq_effect = np.sin(2 * np.pi * freq / 30 + person * np.pi/2)
                        
                        for sample in range(5):
                            sample_idx = sample * 30 + freq
                            amplitude[sample_idx, tx, rx] *= (1 - attenuation * 0.3 * freq_effect)
                            phase[sample_idx, tx, rx] += attenuation * freq_effect * movement_intensity
        
        return amplitude, phase
    
    def generate_ground_truth_poses(self, num_people=1):
        """生成模拟姿态真值"""
        poses = []
        for person in range(num_people):
            # 随机边界框
            x = np.random.uniform(100, 620)
            y = np.random.uniform(100, 1180)
            w = np.random.uniform(80, 200)
            h = np.random.uniform(150, 400)
            
            # 17 个 COCO 关键点
            keypoints = []
            for kp in range(17):
                kp_x = x + np.random.uniform(-w/4, w/4)
                kp_y = y + np.random.uniform(-h/4, h/4)
                confidence = np.random.uniform(0.7, 1.0)
                keypoints.extend([kp_x, kp_y, confidence])
            
            poses.append({
                'bbox': [x, y, w, h],
                'keypoints': keypoints,
                'person_id': person
            })
        
        return {'poses': poses, 'num_people': num_people}
```

### 演示流程

```python
# 初始化系统
config = WiFiDensePoseConfig()
phase_processor = CSIPhaseProcessor(config.num_subcarriers)
data_simulator = WiFiDataSimulator(config)

# 生成并处理数据
amplitude_data, phase_data = data_simulator.generate_csi_sample(num_people=2, movement_intensity=1.5)
sanitized_phase = phase_processor.sanitize_phase(phase_data)
ground_truth = data_simulator.generate_ground_truth_poses(num_people=2)
```

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/references/script_4.py` - NumPy 原型系统

### 相关实现文件
- `/home/sansha/Github/RuView/references/script.py` - 简化版 CSI 处理器
- `/home/sansha/Github/RuView/references/script_5.py` - 完整系统（含模态转换）
- `/home/sansha/Github/RuView/references/wifi_densepose_pytorch.py` - PyTorch 完整实现

### 配置复用
- `WiFiDensePoseConfig` 类被多个文件复用：
  - `script_5.py`（第 246-265 行）
  - `script_8.py`（第 6-36 行的字典形式）

## 依赖与外部交互

### Python 依赖
| 包名 | 用途 |
|------|------|
| `numpy` | 数值计算、数组操作 |
| `typing` | 类型注解 |
| `collections.OrderedDict` | 有序字典 |
| `json` | JSON 序列化 |

### 外部依赖
```python
import numpy as np
from typing import Dict, List, Tuple, Optional
from collections import OrderedDict
import json
```

### 输入输出规格

**CSI 数据生成**：
```python
# 输入
num_people: int           # 模拟人数
movement_intensity: float # 运动强度

# 输出
amplitude: np.ndarray  # shape: (150, 3, 3)
phase: np.ndarray      # shape: (150, 3, 3)
```

**姿态真值生成**：
```python
# 输出
{
    'poses': [
        {
            'bbox': [x, y, w, h],
            'keypoints': [x1, y1, c1, x2, y2, c2, ...],  # 17 个关键点 × 3
            'person_id': int
        }
    ],
    'num_people': int
}
```

## 风险、边界与改进建议

### 当前限制与风险

1. **无深度学习实现**
   - 仅提供数据预处理和模拟功能
   - **风险**：无法执行真正的姿态估计
   - **边界**：需要配合 PyTorch 实现使用

2. **简单滤波器**
   - 使用移动平均替代专业滤波器
   - **风险**：滤波效果不如 scipy 实现
   - **边界**：噪声抑制能力有限

3. **模拟数据简化**
   - 使用简化的物理模型
   - **风险**：合成数据与真实 CSI 差异较大
   - **边界**：无法替代真实数据采集

4. **性能问题**
   - 嵌套循环处理（linear_fitting）
   - **风险**：大数据量时性能较差
   - **边界**：未优化向量化操作

### 改进建议

#### 短期优化
1. **向量化优化**
   ```python
   def linear_fitting_vectorized(self, phase_data):
       """向量化线性拟合"""
       F = self.num_subcarriers
       # 使用广播避免嵌套循环
       phase_start = phase_data[:, 0, :, :]
       phase_end = phase_data[:, -1, :, :]
       alpha1 = (phase_end - phase_start) / (2 * np.pi * F)
       alpha0 = np.mean(phase_data, axis=1, keepdims=True)
       
       frequencies = np.arange(1, F + 1).reshape(1, -1, 1, 1)
       linear_trend = alpha1[:, np.newaxis, :, :] * frequencies + alpha0
       
       return phase_data - linear_trend
   ```

2. **更真实的模拟**
   ```python
   def generate_realistic_csi(self, num_people=1):
       """更真实的 CSI 模拟"""
       # 添加多径效应
       # 添加环境噪声
       # 添加人体遮挡模型
       pass
   ```

3. **数据导出功能**
   ```python
   def export_to_numpy(self, filename):
       """导出为 .npy 文件"""
       np.savez(filename, 
                amplitude=self.amplitude,
                phase=self.phase,
                ground_truth=self.ground_truth)
   ```

#### 中期改进
1. **真实数据加载**
   ```python
   class CSIDataLoader:
       """加载真实 CSI 数据（如从 PicoScenes 导出）"""
       def load_from_picosenses(self, filename):
           # 解析 PicoScenes 数据格式
           pass
       
       def load_from_csi_tool(self, filename):
           # 解析 Linux 802.11n CSI Tool 数据
           pass
   ```

2. **数据增强**
   ```python
   class CSIDataAugmentation:
       """CSI 数据增强"""
       def add_noise(self, csi_data, snr_db):
           """添加高斯噪声"""
           pass
       
       def time_shift(self, csi_data, max_shift):
           """时间平移"""
           pass
       
       def scale_amplitude(self, csi_data, scale_range):
           """幅度缩放"""
           pass
   ```

3. **可视化工具**
   ```python
   import matplotlib.pyplot as plt
   
   def visualize_csi(amplitude, phase):
       """可视化 CSI 数据"""
       fig, axes = plt.subplots(2, 1, figsize=(12, 8))
       
       # 幅度热力图
       im1 = axes[0].imshow(amplitude[:, :, 0, 0], aspect='auto', cmap='viridis')
       axes[0].set_title('Amplitude')
       plt.colorbar(im1, ax=axes[0])
       
       # 相位热力图
       im2 = axes[1].imshow(phase[:, :, 0, 0], aspect='auto', cmap='hsv')
       axes[1].set_title('Phase')
       plt.colorbar(im2, ax=axes[1])
       
       plt.tight_layout()
       plt.show()
   ```

#### 长期规划
1. **ONNX 导出**
   ```python
   def export_to_onnx(self, model, filename):
       """导出为 ONNX 格式用于部署"""
       import torch.onnx
       torch.onnx.export(model, dummy_input, filename)
   ```

2. **TensorFlow Lite 转换**
   ```python
   def convert_to_tflite(self, model, filename):
       """转换为 TFLite 用于移动端"""
       import tensorflow as tf
       converter = tf.lite.TFLiteConverter.from_saved_model(model)
       tflite_model = converter.convert()
       with open(filename, 'wb') as f:
           f.write(tflite_model)
   ```

3. **实时处理管道**
   ```python
   class RealtimeCSIPipeline:
       """实时 CSI 处理管道"""
       def __init__(self, buffer_size=100):
           self.buffer = CircularBuffer(buffer_size)
       
       def process_stream(self, csi_stream):
           for csi_frame in csi_stream:
               self.buffer.push(csi_frame)
               if self.buffer.is_full():
                   yield self.process_batch(self.buffer.get_data())
   ```

---

**文档版本**: 1.0  
**研究日期**: 2026-04-05  
**文件大小**: 9,641 bytes  
**代码行数**: 245 lines
