# 研究报告: scripts/benchmark-model.py

## 场景与职责

`benchmark-model.py` 是 WiFi-DensePose 项目的模型性能基准测试工具，用于对训练好的 ONNX 模型进行全面的性能评估。该脚本支持单模型测试和多模型对比（超参数扫描结果），测量指标包括推理延迟、吞吐量、模型大小、参数量估算、FLOPs 估算以及关键点检测精度（PCK@0.2）。

该工具主要用于：
1. **模型选型**: 比较不同架构或超参数配置的模型性能
2. **部署评估**: 评估模型在目标硬件上的推理性能
3. **优化验证**: 验证量化、剪枝等优化技术的效果
4. **回归测试**: 跟踪模型性能随版本的变化

## 功能点目的

### 1. 模型加载与执行提供者选择
- 自动选择最佳可用的执行提供者（CUDA > CPU）
- 配置 ONNX Runtime 图优化和线程数
- 支持强制 GPU 模式

### 2. 模型元数据提取
- **模型大小**: 文件系统大小（MB）
- **参数量**: 通过解析 ONNX 模型计算总参数数量
- **FLOPs 估算**: 基于参数量的粗略估算（~2 × 参数量）

### 3. 延迟基准测试
- **Warmup**: 10 次预热迭代（消除冷启动效应）
- **基准测试**: 100 次正式测量
- **统计指标**: 均值、标准差、P50、P95、P99
- **吞吐量**: FPS（每秒推理次数）

### 4. 精度评估（PCK@0.2）
- **PCK**（Percentage of Correct Keypoints）: 预测关键点与真实值距离小于阈值的比例
- 支持从测试数据加载真实标注
- 计算 MPJPE（Mean Per Joint Position Error）

### 5. 多模型对比
- 支持扫描目录中的多个 ONNX 模型
- 生成格式化的对比表格
- 自动识别最快、最准确、最小的模型

### 6. 数据加载
- **真实数据**: 从 `.csi.jsonl` 文件加载 CSI 帧
- **合成数据**: 生成符合模型输入分布的随机数据
- 支持滑动窗口采样

## 具体技术实现

### 核心配置常量

```python
NUM_SUBCARRIERS = 56      # 子载波数量
NUM_ANTENNAS_TX = 3       # 发射天线数
NUM_ANTENNAS_RX = 3       # 接收天线数
WINDOW_FRAMES = 100       # 时间窗口帧数
NUM_KEYPOINTS = 17        # COCO 关键点数量
HEATMAP_SIZE = 56         # 热图尺寸
PCK_THRESHOLD = 0.2       # PCK 阈值
```

### 模型加载与优化

```python
def load_model(model_path: str) -> ort.InferenceSession:
    providers = []
    if "CUDAExecutionProvider" in ort.get_available_providers():
        providers.append("CUDAExecutionProvider")
    providers.append("CPUExecutionProvider")
    
    sess_opts = ort.SessionOptions()
    sess_opts.graph_optimization_level = ort.GraphOptimizationLevel.ORT_ENABLE_ALL
    sess_opts.intra_op_num_threads = os.cpu_count() or 4
    
    return ort.InferenceSession(model_path, sess_opts, providers=providers)
```

### 延迟测量算法

```python
def benchmark_latency(session, input_data, warmup=10, runs=100):
    input_name = session.get_inputs()[0].name
    
    # Warmup phase
    for _ in range(warmup):
        session.run(None, {input_name: input_data[:1]})
    
    # Timed runs
    latencies = []
    for _ in range(runs):
        start = time.perf_counter()
        session.run(None, {input_name: input_data[:1]})
        end = time.perf_counter()
        latencies.append((end - start) * 1000)  # Convert to ms
    
    return {
        "mean_ms": float(np.mean(latencies)),
        "std_ms": float(np.std(latencies)),
        "p50_ms": float(np.percentile(latencies, 50)),
        "p95_ms": float(np.percentile(latencies, 95)),
        "p99_ms": float(np.percentile(latencies, 99)),
        "throughput_fps": 1000.0 / float(np.mean(latencies)),
    }
```

### PCK 计算

```python
def compute_pck(predictions, ground_truth, threshold=0.2, normalize_by=56):
    """
    PCK@t = 预测关键点与真实值距离小于 t * normalize_by 的比例
    """
    distances = np.linalg.norm(predictions - ground_truth, axis=-1)
    threshold_pixels = threshold * normalize_by
    correct = (distances < threshold_pixels).astype(float)
    return float(np.mean(correct))
```

### 热图到关键点转换

```python
def extract_keypoints_from_heatmaps(heatmaps: np.ndarray) -> np.ndarray:
    """
    将热图输出 [N, K, H, W] 转换为关键点坐标 [N, K, 2]
    使用 argmax 找到每个热图中的最大值位置
    """
    n, k, h, w = heatmaps.shape
    flat = heatmaps.reshape(n, k, -1)
    max_idx = np.argmax(flat, axis=-1)
    y = max_idx // w
    x = max_idx % w
    return np.stack([x, y], axis=-1).astype(np.float32)
```

### 数据加载与预处理

```python
def load_test_data(jsonl_path: str, window_frames: int = 100, max_samples: int = 500):
    """
    从 CSI JSONL 文件加载数据并创建滑动窗口样本
    
    处理流程:
    1. 解析 JSONL，提取子载波数据
    2. 归一化子载波数量（插值或截断）
    3. 创建滑动窗口（步长 = window_frames // 2）
    4. 扩展单流到 9 通道（MIMO 模拟）
    
    输出形状: [N, 9, window_frames, num_subcarriers]
    """
```

### CLI 参数

| 参数 | 说明 | 示例 |
|------|------|------|
| `--model` | 单个 ONNX 模型路径 | `checkpoints/best.onnx` |
| `--sweep-dir` | 多模型扫描目录 | `training-results/wdp-train-a100-*/checkpoints/` |
| `--test-data` | 测试数据文件 | `data/recordings/test.csi.jsonl` |
| `--synthetic` | 使用合成数据 | - |
| `--num-samples` | 合成样本数 | 200 |
| `--warmup` | 预热迭代次数 | 10 |
| `--runs` | 基准测试迭代次数 | 100 |
| `--output` | JSON 结果输出路径 | `results.json` |
| `--gpu` | 强制使用 GPU | - |

## 关键代码路径与文件引用

### 入口点
```
benchmark-model.py:452-550 (main 函数)
```

### 核心基准测试
```
benchmark-model.py:305-401 (benchmark_model)
benchmark-model.py:243-272 (benchmark_latency)
```

### 精度评估
```
benchmark-model.py:275-293 (compute_pck)
benchmark-model.py:295-302 (extract_keypoints_from_heatmaps)
```

### 数据加载
```
benchmark-model.py:144-163 (generate_synthetic_input)
benchmark-model.py:166-174 (generate_synthetic_keypoints)
benchmark-model.py:177-238 (load_test_data)
```

### 模型信息提取
```
benchmark-model.py:112-141 (get_model_info)
```

### 对比表格
```
benchmark-model.py:406-447 (print_comparison_table)
```

## 依赖与外部交互

### Python 依赖
```
numpy - 数值计算
onnxruntime - 模型推理（必需）
onnx - 模型解析（可选，用于参数量统计）
```

### 输入文件格式

1. **ONNX 模型**:
   - 输入: `[batch, channels, height, width]`
   - channels = num_tx × num_rx = 9 (MIMO 流)
   - height = window_frames (时间步)
   - width = num_subcarriers (子载波)
   - 输出: 关键点热图 `[batch, num_keypoints, heatmap_size, heatmap_size]`

2. **CSI JSONL**:
   ```json
   {"type": "csi", "timestamp": 1234567890, "subcarriers": [0.1, 0.2, ...]}
   ```

### 输出格式

1. **控制台输出**: 格式化的性能指标和对比表格
2. **JSON 输出**:
   ```json
   {
     "benchmark_results": [...],
     "timestamp": "2024-01-01T00:00:00Z",
     "num_models": 3
   }
   ```

### 调用方
- 训练流程后自动执行
- CI/CD 中的性能回归测试
- 手动模型选型

## 风险、边界与改进建议

### 已知风险

1. **FLOPs 估算不准确**: 使用 2×参数量估算，未考虑具体算子类型
   - 实际 FLOPs 可能因激活函数、池化等操作而差异较大

2. **合成数据代表性不足**: 合成数据使用正态分布，可能与真实 CSI 分布不同
   - 建议在真实数据上评估以获得准确 PCK

3. **热图解析简化**: 使用 argmax 而非 soft-argmax，可能引入量化误差

4. **MIMO 模拟简化**: 将单流数据重复 9 次模拟 MIMO，与真实 MIMO 数据不同

### 边界条件

1. **最小帧数要求**: 数据加载需要至少 window_frames 帧，否则填充零
2. **子载波数量不匹配**: 自动插值或截断，可能引入失真
3. **CUDA 内存限制**: 大批量测试可能 OOM

### 改进建议

1. **更准确的 FLOPs 计算**:
   ```python
   # 使用 onnx-tool 或类似工具精确计算
   from onnx_tool import calculate_flops
   ```

2. **支持更多精度指标**:
   - 添加 OKS（Object Keypoint Similarity）
   - 支持按关键点类型的详细分析

3. **批量推理测试**:
   ```python
   # 当前仅测试 batch=1，应添加 batch 大小对比
   for batch_size in [1, 4, 8, 16]:
       benchmark_batch(session, batch_size)
   ```

4. **内存分析**:
   ```python
   # 添加峰值内存使用测量
   import tracemalloc
   tracemalloc.start()
   # ... benchmark ...
   peak = tracemalloc.get_traced_memory()[1]
   ```

5. **动态形状支持**:
   - 当前假设固定输入形状
   - 应支持动态 batch 和序列长度

6. **多线程扩展**:
   ```python
   # 添加 inter_op_num_threads 配置
   sess_opts.inter_op_num_threads = 4
   ```

7. **TensorRT 支持**:
   ```python
   # 添加 TensorRT 执行提供者
   if "TensorrtExecutionProvider" in providers:
       providers.insert(0, "TensorrtExecutionProvider")
   ```

### 测试建议

1. 使用已知性能的参考模型验证测量准确性
2. 测试不同输入形状下的性能变化
3. 对比 CPU 和 GPU 结果的一致性
4. 长时间运行测试检查内存泄漏
