# verify.py 研究文档

## 场景与职责

`verify.py` 是 WiFi-DensePose 项目中 **Proof-of-Reality**（真实性证明）验证体系的核心脚本，被称为 "Trust Kill Switch"（信任终止开关）。其设计哲学是：通过一键式验证，将 "这是模拟的" 这一质疑转化为可证伪、可测量的声明。

### 核心职责

1. **管道确定性验证**：验证 CSI 处理管道对已知参考信号产生确定性、可重现的输出
2. **代码真实性证明**：证明处理管道使用的是真实生产代码，而非测试替身或模拟数据
3. **完整性校验**：通过 SHA-256 哈希比较，检测代码变更是否影响数值输出
4. **代码审计**：扫描生产代码库中的模拟/随机模式，确保没有隐藏的随机行为

### 使用场景

| 场景 | 说明 |
|------|------|
| **开发验证** | 开发者在修改 CSI 处理代码后运行，确保输出一致性 |
| **CI/CD 检查** | 集成到持续集成流程，防止回归 |
| **信任建立** | 向用户/审计者证明系统处理真实信号而非模拟数据 |
| **问题诊断** | 当输出异常时，区分是代码问题还是数据问题 |

### 验证对象

脚本验证以下生产模块：
- `v1/src/core/csi_processor.py` - CSI 处理器核心
- `v1/src/hardware/csi_extractor.py` - CSI 数据结构定义

---

## 功能点目的

### 1. 参考信号处理与哈希计算

**功能**：加载合成 CSI 参考信号，通过生产管道处理，计算特征哈希

**目的**：
- 确保管道代码路径包含：噪声去除、Hamming 窗、幅度归一化、FFT 多普勒提取、功率谱密度计算
- 生成可比较的确定性哈希值
- 提供详细的处理统计信息

**关键代码**：
```python
def compute_pipeline_hash(data_path, verbose=False):
    # 加载参考信号
    signal_data = load_reference_signal(data_path)
    frames = signal_data["frames"][:VERIFICATION_FRAME_COUNT]  # 前100帧
    
    # 创建生产配置处理器
    processor = CSIProcessor(PROCESSOR_CONFIG)
    
    # 处理所有帧并累积特征字节
    for frame in frames:
        csi_data = frame_to_csi_data(frame, signal_data)
        preprocessed = processor.preprocess_csi_data(csi_data)
        features = processor.extract_features(preprocessed)
        feature_bytes = features_to_bytes(features)
        hasher.update(feature_bytes)
```

### 2. 特征字节序列化

**功能**：将 `CSIFeatures` 对象转换为确定性字节表示

**目的**：
- 确保哈希计算跨平台一致
- 使用小端序 float64 表示，符合 IEEE 754 标准
- 按声明顺序序列化，避免字段顺序不确定性

**关键代码**：
```python
def features_to_bytes(features):
    parts = []
    for array in [
        features.amplitude_mean,
        features.amplitude_variance,
        features.phase_difference,
        features.correlation_matrix,
        features.doppler_shift,
        features.power_spectral_density,
    ]:
        flat = np.asarray(array, dtype=np.float64).ravel()
        parts.append(struct.pack(f"<{len(flat)}d", *flat))
    return b"".join(parts)
```

### 3. 源代码溯源

**功能**：打印实际使用的生产模块的源文件路径

**目的**：
- 允许任何人验证导入的是生产代码而非测试替身
- 提供 numpy/scipy 版本信息，帮助诊断版本相关问题
- 增强验证过程的透明度和可信度

**关键代码**：
```python
def print_source_provenance():
    csi_processor_file = inspect.getfile(CSIProcessor)
    csi_data_file = inspect.getfile(CSIData)
    print(f"CSIProcessor : {os.path.abspath(csi_processor_file)}")
    print(f"numpy version: {np.__version__}")
```

### 4. 代码库审计

**功能**：扫描生产代码库中的模拟/随机模式

**目的**：
- 检测生产代码中不当使用的随机数生成器
- 发现未移除的 mock/patch 代码
- 确保处理管道的确定性

**扫描模式**：
| 模式类型 | 检测内容 |
|---------|---------|
| `RANDOM_GENERATOR` | `np.random.rand`, `np.random.randn`, `random.random()` 等 |
| `MOCK_IMPORT` | `from unittest.mock import`, `import mock` |
| `MOCK_USAGE` | `MagicMock`, `@patch` 装饰器 |

**关键代码**：
```python
def audit_codebase(base_dir=None):
    suspicious_patterns = [
        ("np.random.rand", "RANDOM_GENERATOR"),
        ("from unittest.mock import", "MOCK_IMPORT"),
        ("MagicMock", "MOCK_USAGE"),
        ("@patch(", "MOCK_USAGE"),
    ]
    excluded_dirs = {"testing", "tests", "test", "__pycache__", ".git"}
    # 遍历扫描...
```

---

## 具体技术实现

### 验证流程（4 步骤）

```
[0/4] SOURCE PROVENANCE
    └── 打印生产模块源文件路径

[1/4] LOADING REFERENCE SIGNAL
    └── 加载 sample_csi_data.json（约 10MB，1000 帧）

[2/4] PROCESSING THROUGH PRODUCTION PIPELINE
    └── 使用 CSIProcessor 处理前 100 帧
    └── 提取 6 类特征：
        - amplitude_mean (56,)
        - amplitude_variance (56,)
        - phase_difference (55,)
        - correlation_matrix (3, 3)
        - doppler_shift (64,)
        - power_spectral_density (128,)

[3/4] SHA-256 HASH COMPARISON
    └── 计算特征字节流的 SHA-256 哈希
    └── 与 expected_features.sha256 中的预期值比较

[4/4] CODEBASE AUDIT (optional)
    └── 扫描生产代码中的随机/模拟模式
```

### 处理器配置

```python
PROCESSOR_CONFIG = {
    "sampling_rate": 100,
    "window_size": 56,
    "overlap": 0.5,
    "noise_threshold": -60,
    "human_detection_threshold": 0.8,
    "smoothing_factor": 0.9,
    "max_history_size": 500,
    "enable_preprocessing": True,
    "enable_feature_extraction": True,
    "enable_human_detection": True,
}
```

### 数据转换流程

```
sample_csi_data.json (JSON frame)
    └──> load_reference_signal()
            └──> frame_to_csi_data()
                    └──> CSIData dataclass
                            └──> CSIProcessor.preprocess_csi_data()
                                    ├──> _remove_noise()      [噪声去除]
                                    ├──> _apply_windowing()   [Hamming窗]
                                    ├──> _normalize_amplitude() [归一化]
                                    └──> CSIProcessor.extract_features()
                                            ├──> _extract_amplitude_features()
                                            ├──> _extract_phase_features()
                                            ├──> _extract_correlation_features()
                                            ├──> _extract_doppler_features() [FFT]
                                            └──> CSIFeatures dataclass
                                                    └──> features_to_bytes()
                                                            └──> SHA-256 hash
```

### 多普勒特征提取

多普勒特征提取是验证真实 FFT 计算的关键：

```python
def _extract_doppler_features(self, csi_data):
    n_doppler_bins = 64
    
    if len(self._phase_cache) >= 2:
        # 使用缓存的相位值（O(1)访问）
        window = min(len(self._phase_cache), self._doppler_window)
        cache_list = list(self._phase_cache)
        phase_matrix = np.array(cache_list[-window:])
        
        # 时间相位差分
        phase_diffs = np.diff(phase_matrix, axis=0)
        mean_phase_diff = np.mean(phase_diffs, axis=1)
        
        # FFT 计算多普勒频谱
        doppler_spectrum = np.abs(scipy.fft.fft(mean_phase_diff, n=n_doppler_bins)) ** 2
        doppler_spectrum = doppler_spectrum / np.max(doppler_spectrum)  # 归一化
```

---

## 关键代码路径与文件引用

### 本脚本依赖

| 文件路径 | 类型 | 说明 |
|---------|------|------|
| `sample_csi_data.json` | 输入 | 合成 CSI 参考信号（1000 帧） |
| `sample_csi_meta.json` | 输入 | 信号元数据（描述性） |
| `expected_features.sha256` | 输入 | 预期哈希值（65 字节） |

### 生产代码依赖

| 文件路径 | 类型 | 说明 |
|---------|------|------|
| `v1/src/core/csi_processor.py` | 模块 | CSIProcessor 类，核心处理逻辑 |
| `v1/src/hardware/csi_extractor.py` | 模块 | CSIData 数据类定义 |

### 外部库依赖

| 库 | 用途 |
|----|------|
| `numpy` | 数组操作、数值计算 |
| `scipy.signal` | Hamming 窗（在 CSIProcessor 中） |
| `scipy.fft` | FFT 计算（在 CSIProcessor 中） |
| `hashlib` | SHA-256 哈希计算 |
| `struct` | 字节打包（小端序 float64） |
| `inspect` | 获取模块源文件路径 |

### 代码调用图

```
verify.py:main()
    ├── print_source_provenance()
    │       └── inspect.getfile() ──> 模块路径
    ├── load_reference_signal()
    │       └── json.load()
    ├── compute_pipeline_hash()
    │       ├── frame_to_csi_data() ──> CSIData
    │       ├── CSIProcessor.preprocess_csi_data()
    │       │       ├── _remove_noise()
    │       │       ├── _apply_windowing()
    │       │       └── _normalize_amplitude()
    │       ├── CSIProcessor.extract_features()
    │       │       ├── _extract_amplitude_features()
    │       │       ├── _extract_phase_features()
    │       │       ├── _extract_correlation_features()
    │       │       └── _extract_doppler_features() ──> scipy.fft
    │       └── features_to_bytes() ──> struct.pack()
    ├── audit_codebase() (optional)
    │       └── os.walk() ──> 扫描 .py 文件
    └── 哈希比较与结果输出
```

---

## 依赖与外部交互

### 命令行接口

```bash
# 基本验证
python verify.py

# 详细输出（显示多普勒频谱等）
python verify.py --verbose

# 包含代码审计
python verify.py --audit

# 生成新的预期哈希（更新参考值）
python verify.py --generate-hash
```

### 输出格式

**PASS 状态**：
```
================================================================================
  VERDICT: PASS

  The pipeline produced a SHA-256 hash that matches the published
  expected hash. This proves:
    1. The SAME signal processing code ran on the reference signal
    2. The output is DETERMINISTIC (same input -> same output)
    3. No randomness was introduced (hash would differ)
    4. The code path includes: noise removal, Hamming windowing,
       amplitude normalization, FFT-based Doppler extraction,
       and power spectral density computation

  Pipeline hash: 8c0680d7d285739ea9597715e84959d9c356c87ee3ad35b5f1e69a4ca41151c6
================================================================================
```

**FAIL 状态**：
```
================================================================================
  VERDICT: FAIL

  The pipeline output does NOT match the expected hash.

  Possible causes:
    - Numpy/scipy version mismatch (check requirements)
    - Code change in CSI processor that alters numerical output
    - Platform floating-point differences (unlikely for IEEE 754)

  To update the expected hash after intentional changes:
    python verify.py --generate-hash
================================================================================
```

### 退出码

| 退出码 | 含义 |
|--------|------|
| 0 | 验证通过（PASS） |
| 1 | 验证失败（FAIL）或数据文件不存在 |
| 2 | 无预期哈希文件（SKIP） |

---

## 风险、边界与改进建议

### 风险识别

| 风险 | 严重性 | 说明 | 缓解措施 |
|------|--------|------|---------|
| numpy 版本差异 | 高 | 不同版本的 FFT 实现可能有微小差异 | 锁定 numpy 版本；记录版本信息 |
| scipy 版本差异 | 中 | scipy.fft 行为可能随版本变化 | 同上 |
| 浮点精度差异 | 低 | ARM vs x86 可能有微小差异 | 使用 IEEE 754 双精度；设置容差 |
| 代码变更未更新哈希 | 中 | 故意修改后未运行 `--generate-hash` | CI 检查；文档提醒 |
| 参考数据损坏 | 低 | JSON 文件损坏导致解析失败 | 添加文件校验和；版本控制 |
| 性能问题 | 低 | 1000 帧处理可能较慢 | 仅处理前 100 帧 |

### 边界条件

1. **验证帧数限制**：
   - `VERIFICATION_FRAME_COUNT = 100`（仅验证前 100 帧 = 1 秒数据）
   - 理由：平衡验证速度与时间动态覆盖（多普勒需要历史）

2. **特征维度**：
   - 幅度均值/方差：`(num_subcarriers,)` = (56,)
   - 相位差分：`(num_subcarriers - 1,)` = (55,)
   - 相关矩阵：`(num_antennas, num_antennas)` = (3, 3)
   - 多普勒频移：`(64,)`（FFT bins）
   - 功率谱密度：`(128,)`（FFT bins）

3. **历史窗口**：
   - `_doppler_window = 64`（多普勒计算使用的最大历史帧数）
   - `max_history_size = 500`（历史缓存上限）

4. **序列化精度**：
   - 使用 `<d` 格式（小端序双精度浮点）
   - 每个 float64 占 8 字节
   - 每帧特征字节数：`(56 + 56 + 55 + 9 + 64 + 128) * 8 = 2944 字节`

### 改进建议

1. **版本信息记录**：
   ```python
   # 在输出中添加
   print(f"    Python version: {sys.version}")
   print(f"    Platform: {sys.platform}")
   ```

2. **哈希容差模式**：
   ```python
   # 添加 --tolerance 选项
   if args.tolerance:
       # 允许微小差异（针对浮点精度差异）
       match = hash_similarity(computed_hash, expected_hash) > 0.99
   ```

3. **增量验证**：
   ```python
   # 添加 --incremental 选项，仅验证变更的模块
   if args.incremental:
       changed_modules = get_git_changed_files()
       selective_verify(changed_modules)
   ```

4. **性能优化**：
   ```python
   # 使用内存映射加载大 JSON 文件
   import mmap
   def load_reference_signal_fast(data_path):
       with open(data_path, "r") as f:
           with mmap.mmap(f.fileno(), 0, access=mmap.ACCESS_READ) as mm:
               return json.loads(mm)
   ```

5. **扩展审计规则**：
   ```python
   # 添加更多可疑模式
   suspicious_patterns.extend([
       ("time.random", "TIME_RANDOM"),
       ("os.urandom", "OS_RANDOM"),
       ("uuid.uuid4", "UUID_RANDOM"),
   ])
   ```

6. **可视化输出**：
   ```python
   # 添加 --visualize 选项，生成特征图表
   if args.visualize:
       plot_features(last_features, output_path="verification_features.png")
   ```

7. **并行验证**：
   ```python
   # 对多帧并行处理（如果处理器支持）
   from concurrent.futures import ProcessPoolExecutor
   with ProcessPoolExecutor() as executor:
       results = executor.map(process_frame, frames)
   ```

8. **哈希算法升级**：
   ```python
   # 支持多种哈希算法
   SUPPORTED_HASHES = ['sha256', 'sha3_256', 'blake2b']
   hasher = hashlib.new(args.hash_algorithm or 'sha256')
   ```

---

## 附录：验证数学原理

### 确定性保证

验证基于以下数学原理：

1. **函数确定性**：
   对于确定性函数 `f`，若输入 `x` 相同，则输出 `f(x)` 必然相同。
   ```
   x1 = x2  =>  f(x1) = f(x2)
   ```

2. **哈希敏感性**：
   SHA-256 具有雪崩效应，输入微小变化导致输出完全不同。
   ```
   ||x1 - x2|| = ε  =>  ||H(x1) - H(x2)|| ≈ 128 bits (random)
   ```

3. **跨平台一致性**：
   IEEE 754 双精度浮点标准保证基本运算跨平台一致。
   ```
   round(x, 53)  # 双精度有效位
   ```

### 特征字节布局

每帧特征的字节布局（小端序）：

| 特征 | 形状 | 元素数 | 字节数 | 偏移 |
|------|------|--------|--------|------|
| amplitude_mean | (56,) | 56 | 448 | 0 |
| amplitude_variance | (56,) | 56 | 448 | 448 |
| phase_difference | (55,) | 55 | 440 | 896 |
| correlation_matrix | (3, 3) | 9 | 72 | 1336 |
| doppler_shift | (64,) | 64 | 512 | 1408 |
| power_spectral_density | (128,) | 128 | 1024 | 1920 |
| **总计** | - | **368** | **2944** | - |

100 帧总字节数：`2944 * 100 = 294,400 字节`
