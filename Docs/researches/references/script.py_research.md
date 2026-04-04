# WiFi DensePose CSI 相位处理模块研究文档

## 场景与职责

`script.py` 是 WiFi DensePose 项目的核心预处理模块，实现了 CSI（Channel State Information）相位数据的清洗和预处理管道。该文件服务于以下场景：

1. **原始 CSI 数据预处理**：处理从 WiFi 设备采集的原始相位数据，消除硬件和环境噪声
2. **相位解缠绕**：处理相位跳变（wrap-around）问题，恢复连续相位信号
3. **信号滤波**：使用中值滤波和均匀滤波消除异常值
4. **线性趋势去除**：消除系统性相位漂移，保留人体运动引起的有效信号

该模块是整个 WiFi DensePose 系统的数据入口，其输出质量直接影响后续模态转换网络和姿态估计的准确性。

## 功能点目的

### 1. CSI 相位处理器 (`CSIPhaseProcessor`)
- **目的**：提供完整的 CSI 相位数据预处理流程
- **核心功能**：
  - **相位解缠绕 (`unwrap_phase`)**：处理 ±π 跳变，恢复连续相位
  - **滤波处理 (`apply_filters`)**：消除脉冲噪声和随机噪声
  - **线性拟合 (`linear_fitting`)**：去除系统性频率漂移
  - **完整管道 (`sanitize_phase`)**：串联上述步骤的一站式处理

### 2. 相位解缠绕算法
- **目的**：解决相位测量中的 2π 跳变问题
- **算法原理**：
  - 计算相邻频率点的相位差
  - 当差值 > π 时，减去 2π
  - 当差值 < -π 时，加上 2π
- **数学表达**：
  ```
  if diff > π:  phase[i] = phase[i-1] + diff - 2π
  if diff < -π: phase[i] = phase[i-1] + diff + 2π
  ```

### 3. 滤波处理
- **目的**：消除 CSI 数据中的异常值和噪声
- **实现方式**：
  - **时域中值滤波**：`median_filter(size=(3, 1, 1, 1))`
  - **频域均匀滤波**：`uniform_filter(size=(1, 3, 1, 1))`
- **依赖库**：`scipy.ndimage`

### 4. 线性拟合去趋势
- **目的**：消除由载波频率偏移（CFO）和采样频率偏移（SFO）引起的线性相位漂移
- **数学模型**：
  ```
  α₁ = (phase[F] - phase[1]) / (2π × F)
  α₀ = mean(phase)
  linear_trend = α₁ × f + α₀
  sanitized = phase - linear_trend
  ```

## 具体技术实现

### 关键数据结构

```python
# CSI 数据维度说明
# 输入形状: (samples, frequencies, tx_antennas, rx_antennas)
# 示例: (N, 30, 3, 3) - N 个样本，30 个子载波，3x3 MIMO

class CSIPhaseProcessor:
    def __init__(self, num_subcarriers: int = 30):
        self.num_subcarriers = num_subcarriers  # 子载波数量（默认 30）
```

### 关键流程

#### 1. 相位解缠绕流程
```python
def unwrap_phase(self, phase_data: np.ndarray) -> np.ndarray:
    unwrapped = np.copy(phase_data)
    
    # 沿频率维度遍历
    for i in range(1, phase_data.shape[1]):
        diff = unwrapped[:, i] - unwrapped[:, i-1]
        
        # 应用解缠绕逻辑
        unwrapped[:, i] = np.where(diff > np.pi, 
                                 unwrapped[:, i-1] + diff - 2*np.pi,
                                 unwrapped[:, i])
        unwrapped[:, i] = np.where(diff < -np.pi,
                                 unwrapped[:, i-1] + diff + 2*np.pi,
                                 unwrapped[:, i])
    
    return unwrapped
```

#### 2. 滤波处理流程
```python
def apply_filters(self, phase_data: np.ndarray) -> np.ndarray:
    from scipy.ndimage import median_filter, uniform_filter
    
    # 时域中值滤波（沿样本维度）
    filtered = median_filter(phase_data, size=(3, 1, 1, 1))
    
    # 频域均匀滤波（沿频率维度）
    filtered = uniform_filter(filtered, size=(1, 3, 1, 1))
    
    return filtered
```

#### 3. 线性拟合流程
```python
def linear_fitting(self, phase_data: np.ndarray) -> np.ndarray:
    fitted_data = np.copy(phase_data)
    F = self.num_subcarriers
    
    # 遍历所有样本和天线对
    for sample_idx in range(phase_data.shape[0]):
        for ant_i in range(phase_data.shape[2]):
            for ant_j in range(phase_data.shape[3]):
                phase_seq = phase_data[sample_idx, :, ant_i, ant_j]
                
                # 计算线性系数
                alpha1 = (phase_seq[-1] - phase_seq[0]) / (2 * np.pi * F)
                alpha0 = np.mean(phase_seq)
                
                # 应用线性拟合
                frequencies = np.arange(1, F + 1)
                linear_trend = alpha1 * frequencies + alpha0
                fitted_data[sample_idx, :, ant_i, ant_j] = phase_seq - linear_trend
    
    return fitted_data
```

#### 4. 完整处理管道
```python
def sanitize_phase(self, raw_phase: np.ndarray) -> np.ndarray:
    # Step 1: 解缠绕
    unwrapped = self.unwrap_phase(raw_phase)
    
    # Step 2: 滤波
    filtered = self.apply_filters(unwrapped)
    
    # Step 3: 线性拟合去趋势
    sanitized = self.linear_fitting(filtered)
    
    return sanitized
```

### 算法复杂度分析

| 步骤 | 时间复杂度 | 空间复杂度 | 说明 |
|------|-----------|-----------|------|
| 解缠绕 | O(S × F × T × R) | O(S × F × T × R) | S=样本数, F=频率数, T=Tx天线, R=Rx天线 |
| 滤波 | O(S × F × T × R × log(K)) | O(S × F × T × R) | K 为滤波核大小 |
| 线性拟合 | O(S × F × T × R) | O(S × F × T × R) | 每个序列独立处理 |
| 完整管道 | O(S × F × T × R × log(K)) | O(S × F × T × R) | 三次遍历数据 |

### 物理意义说明

| 处理步骤 | 消除的噪声源 | 保留的有效信号 |
|----------|-------------|---------------|
| 解缠绕 | 相位跳变伪影 | 真实相位变化 |
| 中值滤波 | 脉冲噪声、异常值 | 局部相位趋势 |
| 均匀滤波 | 高频噪声 | 低频人体运动 |
| 线性拟合 | CFO、SFO 漂移 | 人体引起的相位扰动 |

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/references/script.py` - NumPy 实现版本

### 相关实现文件
- `/home/sansha/Github/RuView/references/wifi_densepose_pytorch.py` - PyTorch 张量实现版本（第 13-103 行）
- `/home/sansha/Github/RuView/references/script_2.py` - 简化版实现（第 12-98 行）
- `/home/sansha/Github/RuView/references/script_4.py` - 完整 NumPy 原型（第 10-97 行）
- `/home/sansha/Github/RuView/references/script_5.py` - 修复版实现（第 10-103 行）

### 调用关系
```
wifi_densepose_pytorch.py:WiFiDensePoseRCNN.forward()
    ↓ 调用
CSIPhaseProcessor.sanitize_phase()
    ↓ 依次调用
    ├── unwrap_phase()
    ├── apply_filters()
    └── linear_fitting()
```

## 依赖与外部交互

### Python 依赖
| 包名 | 用途 |
|------|------|
| `numpy` | 数值计算、数组操作 |
| `scipy.ndimage` | 中值滤波、均匀滤波 |
| `typing` | 类型注解 |

### 外部依赖
```python
import numpy as np
from scipy.ndimage import median_filter, uniform_filter
from typing import Dict, List, Tuple, Optional
```

### 输入输出规格

**输入**：
```python
# 原始 CSI 相位数据
raw_phase: np.ndarray  # shape: (samples, frequencies, tx_antennas, rx_antennas)
# 示例: (100, 30, 3, 3) - 100 个时间样本，30 个子载波，3x3 MIMO
```

**输出**：
```python
# 清洗后的相位数据
sanitized_phase: np.ndarray  # shape: 与输入相同
# 数值范围: 通常归一化到 [-π, π] 或接近 0 的小范围
```

## 风险、边界与改进建议

### 当前限制与风险

1. **scipy 依赖**
   - 依赖外部库 `scipy.ndimage` 进行滤波
   - **风险**：在资源受限环境（嵌入式设备）中可能无法安装
   - **边界**：需要预装 scipy，增加部署复杂度

2. **硬编码参数**
   - 滤波核大小、子载波数量等参数固定
   - **风险**：无法适配不同 WiFi 标准（802.11ac 有 56/114 子载波）
   - **边界**：仅适用于 802.11n 20MHz 模式（30 子载波）

3. **批处理能力**
   - 当前实现未针对大批量数据优化
   - **风险**：处理长序列时内存占用高
   - **边界**：未实现流式处理

4. **数值稳定性**
   - 线性拟合使用简单差分，对噪声敏感
   - **风险**：极端噪声情况下可能产生异常输出
   - **边界**：缺少异常值检测机制

### 改进建议

#### 短期优化
1. **纯 NumPy 滤波实现**
   ```python
   def apply_filters_numpy(self, phase_data: np.ndarray) -> np.ndarray:
       """不依赖 scipy 的滤波实现"""
       filtered = np.copy(phase_data)
       # 简单移动平均作为替代
       for i in range(1, phase_data.shape[0]-1):
           filtered[i] = (phase_data[i-1] + phase_data[i] + phase_data[i+1]) / 3
       return filtered
   ```

2. **参数配置化**
   ```python
   @dataclass
   class CSIPhaseConfig:
       num_subcarriers: int = 30
       median_filter_size: int = 3
       uniform_filter_size: int = 3
       unwrap_threshold: float = np.pi
   ```

3. **批处理优化**
   ```python
   def sanitize_phase_batch(self, raw_phase: np.ndarray, batch_size: int = 100) -> np.ndarray:
       """分批处理以减少内存占用"""
       results = []
       for i in range(0, raw_phase.shape[0], batch_size):
           batch = raw_phase[i:i+batch_size]
           results.append(self.sanitize_phase(batch))
       return np.concatenate(results, axis=0)
   ```

#### 中期改进
1. **鲁棒线性拟合**
   ```python
   def robust_linear_fitting(self, phase_data: np.ndarray) -> np.ndarray:
       """使用 RANSAC 或 Theil-Sen 估计器提高鲁棒性"""
       from sklearn.linear_model import RANSACRegressor
       # 实现鲁棒线性回归
   ```

2. **自适应滤波**
   ```python
   def adaptive_filter(self, phase_data: np.ndarray, noise_level: float) -> np.ndarray:
       """根据估计的噪声水平自适应调整滤波强度"""
       # 动态调整滤波核大小
   ```

3. **GPU 加速**
   ```python
   # 迁移到 PyTorch 实现（已存在于 wifi_densepose_pytorch.py）
   # 支持 CUDA 加速处理
   ```

#### 长期规划
1. **端到端学习**
   - 用神经网络替代手工设计的预处理管道
   - 直接从原始 CSI 学习特征表示
   - 参考论文："Learning to Extract Robust Phase Information"

2. **实时流处理**
   ```python
   class StreamingCSIPhaseProcessor:
       """支持实时流式 CSI 数据处理"""
       def __init__(self, buffer_size: int = 100):
           self.buffer = CircularBuffer(buffer_size)
       
       def process_chunk(self, chunk: np.ndarray) -> np.ndarray:
           # 滑动窗口处理
           pass
   ```

3. **质量评估指标**
   ```python
   def compute_sanitization_quality(self, raw: np.ndarray, sanitized: np.ndarray) -> dict:
       """评估预处理质量"""
       return {
           'variance_reduction': np.var(raw) / np.var(sanitized),
           'continuity_score': self._check_phase_continuity(sanitized),
           'outlier_ratio': self._compute_outlier_ratio(sanitized)
       }
   ```

### 测试建议

```python
import unittest

class TestCSIPhaseProcessor(unittest.TestCase):
    def setUp(self):
        self.processor = CSIPhaseProcessor(num_subcarriers=30)
        # 生成测试数据：包含 2π 跳变的相位序列
        self.test_phase = np.random.randn(10, 30, 3, 3)
        self.test_phase[:, 15:, 0, 0] += 2 * np.pi  # 添加跳变
    
    def test_unwrap_phase(self):
        unwrapped = self.processor.unwrap_phase(self.test_phase)
        # 验证跳变已被消除
        diffs = np.diff(unwrapped[:, :, 0, 0], axis=1)
        self.assertTrue(np.all(np.abs(diffs) < np.pi))
    
    def test_sanitize_preserves_shape(self):
        sanitized = self.processor.sanitize_phase(self.test_phase)
        self.assertEqual(sanitized.shape, self.test_phase.shape)
```

---

**文档版本**: 1.0  
**研究日期**: 2026-04-05  
**文件大小**: 3,540 bytes  
**代码行数**: 97 lines
