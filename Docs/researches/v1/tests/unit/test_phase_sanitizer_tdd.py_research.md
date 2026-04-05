# test_phase_sanitizer_tdd.py 深度研究报告

## 1. 场景与职责

### 1.1 文件定位
本测试文件是 **PhaseSanitizer 的 TDD (Test-Driven Development) 风格完整测试套件**，采用 **London School TDD** 方法论编写，位于 `v1/tests/unit/test_phase_sanitizer_tdd.py`。

与 `test_phase_sanitizer.py` 相比，本文件提供更全面的测试覆盖，包括：
- 详细的初始化测试
- 多种解卷绕算法测试
- 完整的异常处理测试
- 统计和监控测试
- 配置验证测试
- 边界情况测试

### 1.2 核心职责
本测试套件全面验证 PhaseSanitizer 的所有功能：
- **配置管理**: 验证配置解析、默认值、验证规则
- **解卷绕算法**: 测试 numpy/scipy/custom 三种解卷绕方法
- **异常值处理**: 测试检测、插值、开关控制
- **平滑处理**: 测试移动平均、开关控制
- **噪声滤波**: 测试低通滤波、开关控制
- **完整管道**: 测试各阶段组合和错误传播
- **输入验证**: 测试维度、范围、空值检查
- **统计分析**: 测试处理统计和错误率

### 1.3 测试范围
| 测试类别 | 测试数量 | 覆盖内容 |
|---------|---------|---------|
| 初始化测试 | 5 | 有效配置、无效配置、必需字段、默认值、无日志器 |
| 解卷绕测试 | 3 | 成功解卷绕、多方法支持、错误处理 |
| 异常值测试 | 3 | 成功移除、禁用跳过、错误处理 |
| 平滑测试 | 3 | 成功平滑、禁用跳过、错误处理 |
| 噪声滤波测试 | 3 | 成功滤波、禁用跳过、错误处理 |
| 管道测试 | 2 | 完整管道、错误传播 |
| 验证测试 | 4 | 有效数据、无效形状、空数据、范围检查 |
| 统计测试 | 2 | 获取统计、重置统计 |
| 配置验证 | 3 | 解卷绕方法、阈值、窗口大小 |
| 边界测试 | 3 | 单天线、小数组、恒定数据 |

---

## 2. 功能点目的

### 2.1 TDD 测试方法论

#### London School TDD 特点
1. **行为驱动**: 测试描述组件的行为，而非实现细节
2. **隔离测试**: 使用 Mock 隔离被测单元
3. **快速反馈**: 测试运行快速，提供即时反馈
4. **可维护性**: 测试作为文档，描述系统行为

#### 本测试套件的 TDD 实践
```python
# 测试命名遵循 "Should...When..." 模式
def test_should_unwrap_phase_successfully(...)
def test_should_remove_outliers_successfully(...)
def test_should_handle_unwrapping_error(...)

# 使用 pytest.mark 标记测试类型
@pytest.mark.unit
@pytest.mark.tdd
@pytest.mark.london
```

### 2.2 配置系统

#### 目的
提供灵活的配置机制，支持不同场景下的相位清洗需求。

#### 配置层次
1. **必需字段**: unwrapping_method, outlier_threshold, smoothing_window
2. **可选字段**: enable_*, noise_threshold, phase_range
3. **默认值**: 为可选字段提供合理的默认值

### 2.3 多算法支持

#### 目的
允许用户根据数据特性和性能要求选择不同的算法实现。

#### 解卷绕方法对比
| 方法 | 优点 | 缺点 | 适用场景 |
|------|------|------|---------|
| numpy | 无需额外依赖 | 功能简单 | 一般场景 |
| scipy | 算法优化 | 需要 scipy | 大规模数据 |
| custom | 可定制 | 维护成本 | 特殊需求 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 测试初始化流程
```python
# 使用 pytest fixture 提供测试依赖
@pytest.fixture
def sanitizer_config():
    return {
        'unwrapping_method': 'numpy',
        'outlier_threshold': 3.0,
        'smoothing_window': 5,
        'enable_outlier_removal': True,
        'enable_smoothing': True,
        'enable_noise_filtering': True,
        'noise_threshold': 0.1,
        'phase_range': (-np.pi, np.pi)
    }

@pytest.fixture
def phase_sanitizer(sanitizer_config, mock_logger):
    return PhaseSanitizer(config=sanitizer_config, logger=mock_logger)
```

#### 3.1.2 解卷绕测试流程
```python
def test_should_unwrap_phase_successfully(phase_sanitizer, sample_wrapped_phase):
    1. 调用 phase_sanitizer.unwrap_phase(sample_wrapped_phase)
    2. 验证输出形状与输入一致
    3. 验证解卷绕后相位差 < π (无跳变)

def test_should_handle_different_unwrapping_methods(...):
    1. 遍历 ['numpy', 'scipy', 'custom']
    2. 使用 Mock 验证对应方法被调用
    3. 验证输出形状正确
```

#### 3.1.3 异常值处理测试流程
```python
def test_should_remove_outliers_successfully(...):
    1. Mock _detect_outliers 返回异常值掩码
    2. Mock _interpolate_outliers 返回清洗数据
    3. 验证方法调用顺序和参数
    4. 验证输出形状

def test_should_skip_outlier_removal_when_disabled(...):
    1. 设置 enable_outlier_removal = False
    2. 调用 remove_outliers
    3. 验证输出与输入相同 (np.array_equal)
```

#### 3.1.4 完整管道测试流程
```python
def test_should_sanitize_phase_pipeline_successfully(...):
    1. Mock unwrap_phase, remove_outliers, smooth_phase, filter_noise
    2. 调用 sanitize_phase
    3. 验证所有阶段被按顺序调用
    4. 验证输出形状

def test_should_handle_sanitization_pipeline_error(...):
    1. Mock unwrap_phase 抛出 PhaseSanitizationError
    2. 调用 sanitize_phase
    3. 验证异常向上传播
```

### 3.2 数据结构

#### 3.2.1 测试数据 Fixture
```python
@pytest.fixture
def sample_wrapped_phase():
    """创建包含 2π 跳变的相位数据"""
    phase = np.linspace(0, 4*np.pi, 100)
    wrapped_phase = np.angle(np.exp(1j * phase))  # 卷绕到 [-π, π]
    return wrapped_phase.reshape(1, -1)  # (1, 100)

@pytest.fixture
def sample_noisy_phase():
    """创建带噪声和异常值的相位数据"""
    clean_phase = np.linspace(-np.pi, np.pi, 50)
    noise = np.random.normal(0, 0.05, 50)
    outliers = np.random.choice(50, 5, replace=False)
    noisy_phase = clean_phase + noise
    noisy_phase[outliers] += np.random.uniform(-2, 2, 5)
    return noisy_phase.reshape(1, -1)
```

#### 3.2.2 Mock 策略
```python
# 使用 unittest.mock 隔离依赖
from unittest.mock import Mock, patch

@pytest.fixture
def mock_logger():
    return Mock()

# 在测试中使用 patch
with patch.object(phase_sanitizer, '_unwrap_numpy') as mock_unwrap:
    mock_unwrap.return_value = phase_data
    result = phase_sanitizer.unwrap_phase(phase_data)
    mock_unwrap.assert_called_once()
```

#### 3.2.3 统计数据结构
```python
# 内部统计变量
self._total_processed = 0      # 总处理次数
self._outliers_removed = 0     # 移除的异常值数量
self._sanitization_errors = 0  # 处理错误次数

# get_sanitization_statistics 返回值
{
    'total_processed': 50,
    'outliers_removed': 5,
    'sanitization_errors': 2,
    'outlier_rate': 0.1,      # outliers / total
    'error_rate': 0.04        # errors / total
}
```

### 3.3 测试标记系统

#### 3.3.1 Pytest 标记
```python
@pytest.mark.unit      # 标记为单元测试
@pytest.mark.tdd       # 标记为 TDD 风格测试
@pytest.mark.london    # 标记为 London School TDD
```

#### 3.3.2 标记用途
- **测试选择**: `pytest -m "tdd"` 只运行 TDD 测试
- **CI/CD 集成**: 不同阶段运行不同标记的测试
- **文档生成**: 根据标记生成测试文档

### 3.4 异常测试模式

#### 3.4.1 异常抛出测试
```python
def test_should_raise_error_with_invalid_config(mock_logger):
    invalid_config = {'invalid': 'config'}
    
    with pytest.raises(ValueError, match="Missing required configuration"):
        PhaseSanitizer(config=invalid_config, logger=mock_logger)
```

#### 3.4.2 异常传播测试
```python
def test_should_handle_sanitization_pipeline_error(...):
    with patch.object(phase_sanitizer, 'unwrap_phase') as mock_unwrap:
        mock_unwrap.side_effect = PhaseSanitizationError("Unwrapping failed")
        
        with pytest.raises(PhaseSanitizationError):
            phase_sanitizer.sanitize_phase(sample_wrapped_phase)
```

---

## 4. 关键代码路径与文件引用

### 4.1 源文件路径
| 文件路径 | 说明 |
|---------|------|
| `v1/src/core/phase_sanitizer.py` | PhaseSanitizer 主实现 |
| `v1/tests/unit/test_phase_sanitizer_tdd.py` | 本测试文件 |
| `v1/tests/unit/test_phase_sanitizer.py` | 基础测试文件 |

### 4.2 测试导入方式
```python
# 使用 importlib 动态导入，避免路径问题
import importlib.util
import sys
import os

_TESTS_DIR = os.path.dirname(os.path.abspath(__file__))
_V1_DIR = os.path.abspath(os.path.join(_TESTS_DIR, '..', '..'))
if _V1_DIR not in sys.path:
    sys.path.insert(0, _V1_DIR)

spec = importlib.util.spec_from_file_location(
    'phase_sanitizer',
    os.path.join(_V1_DIR, 'src', 'core', 'phase_sanitizer.py')
)
phase_sanitizer_module = importlib.util.module_from_spec(spec)
spec.loader.exec_module(phase_sanitizer_module)

PhaseSanitizer = phase_sanitizer_module.PhaseSanitizer
PhaseSanitizationError = phase_sanitizer_module.PhaseSanitizationError
```

### 4.3 测试类结构
```
TestPhaseSanitizer (pytest class)
├── Fixtures
│   ├── mock_logger()
│   ├── sanitizer_config()
│   ├── phase_sanitizer()
│   ├── sample_wrapped_phase()
│   └── sample_noisy_phase()
│
├── Initialization Tests
│   ├── test_should_initialize_with_valid_config
│   ├── test_should_raise_error_with_invalid_config
│   ├── test_should_validate_required_fields
│   ├── test_should_use_default_values
│   └── test_should_initialize_without_logger
│
├── Phase Unwrapping Tests
│   ├── test_should_unwrap_phase_successfully
│   ├── test_should_handle_different_unwrapping_methods
│   └── test_should_handle_unwrapping_error
│
├── Outlier Removal Tests
│   ├── test_should_remove_outliers_successfully
│   ├── test_should_skip_outlier_removal_when_disabled
│   └── test_should_handle_outlier_removal_error
│
├── Smoothing Tests
│   ├── test_should_smooth_phase_successfully
│   ├── test_should_skip_smoothing_when_disabled
│   └── test_should_handle_smoothing_error
│
├── Noise Filtering Tests
│   ├── test_should_filter_noise_successfully
│   ├── test_should_skip_noise_filtering_when_disabled
│   └── test_should_handle_noise_filtering_error
│
├── Pipeline Tests
│   ├── test_should_sanitize_phase_pipeline_successfully
│   └── test_should_handle_sanitization_pipeline_error
│
├── Validation Tests
│   ├── test_should_validate_phase_data_successfully
│   ├── test_should_reject_invalid_phase_shape
│   ├── test_should_reject_empty_phase_data
│   └── test_should_reject_phase_out_of_range
│
├── Statistics Tests
│   ├── test_should_get_sanitization_statistics
│   └── test_should_reset_statistics
│
├── Configuration Validation Tests
│   ├── test_should_validate_unwrapping_method
│   ├── test_should_validate_outlier_threshold
│   └── test_should_validate_smoothing_window
│
└── Edge Case Tests
    ├── test_should_handle_single_antenna_data
    ├── test_should_handle_small_phase_arrays
    └── test_should_handle_constant_phase_data
```

### 4.4 测试覆盖详情

#### 4.4.1 初始化测试 (5 个)
| 测试名 | 验证内容 |
|-------|---------|
| test_should_initialize_with_valid_config | 所有配置项正确设置 |
| test_should_raise_error_with_invalid_config | 无效配置抛出 ValueError |
| test_should_validate_required_fields | 必需字段缺失检测 |
| test_should_use_default_values | 可选字段默认值 |
| test_should_initialize_without_logger | 无日志器时自动创建 |

#### 4.4.2 解卷绕测试 (3 个)
| 测试名 | 验证内容 |
|-------|---------|
| test_should_unwrap_phase_successfully | 解卷绕消除 2π 跳变 |
| test_should_handle_different_unwrapping_methods | numpy/scipy/custom 三种方法 |
| test_should_handle_unwrapping_error | 错误包装为 PhaseSanitizationError |

#### 4.4.3 异常值测试 (3 个)
| 测试名 | 验证内容 |
|-------|---------|
| test_should_remove_outliers_successfully | 检测和插值流程 |
| test_should_skip_outlier_removal_when_disabled | 禁用开关 |
| test_should_handle_outlier_removal_error | 错误处理 |

#### 4.4.4 平滑测试 (3 个)
| 测试名 | 验证内容 |
|-------|---------|
| test_should_smooth_phase_successfully | 移动平均调用 |
| test_should_skip_smoothing_when_disabled | 禁用开关 |
| test_should_handle_smoothing_error | 错误处理 |

#### 4.4.5 噪声滤波测试 (3 个)
| 测试名 | 验证内容 |
|-------|---------|
| test_should_filter_noise_successfully | 低通滤波调用 |
| test_should_skip_noise_filtering_when_disabled | 禁用开关 |
| test_should_handle_noise_filtering_error | 错误处理 |

#### 4.4.6 管道测试 (2 个)
| 测试名 | 验证内容 |
|-------|---------|
| test_should_sanitize_phase_pipeline_successfully | 各阶段顺序调用 |
| test_should_handle_sanitization_pipeline_error | 错误传播 |

#### 4.4.7 验证测试 (4 个)
| 测试名 | 验证内容 |
|-------|---------|
| test_should_validate_phase_data_successfully | 有效数据通过 |
| test_should_reject_invalid_phase_shape | 1D 数组拒绝 |
| test_should_reject_empty_phase_data | 空数组拒绝 |
| test_should_reject_phase_out_of_range | 越界值拒绝 |

#### 4.4.8 统计测试 (2 个)
| 测试名 | 验证内容 |
|-------|---------|
| test_should_get_sanitization_statistics | 统计计算正确性 |
| test_should_reset_statistics | 重置功能 |

#### 4.4.9 配置验证测试 (3 个)
| 测试名 | 验证内容 |
|-------|---------|
| test_should_validate_unwrapping_method | 无效方法检测 |
| test_should_validate_outlier_threshold | 负值检测 |
| test_should_validate_smoothing_window | 零值检测 |

#### 4.4.10 边界测试 (3 个)
| 测试名 | 验证内容 |
|-------|---------|
| test_should_handle_single_antenna_data | (1, N) 形状 |
| test_should_handle_small_phase_arrays | (2, 5) 小数组 |
| test_should_handle_constant_phase_data | 恒定值处理 |

---

## 5. 依赖与外部交互

### 5.1 Python 标准库依赖
| 模块 | 用途 |
|------|------|
| `sys` | 路径修改 |
| `os` | 文件路径操作 |
| `importlib.util` | 动态模块导入 |
| `datetime` | 时间戳 (预留) |
| `unittest.mock` | Mock 对象创建 |

### 5.2 第三方库依赖
| 库 | 用途 |
|---|------|
| `numpy` | 数组操作、测试数据生成 |
| `pytest` | 测试框架、fixture、标记 |
| `scipy` | 信号处理 (被测代码依赖) |

### 5.3 内部模块依赖
```python
# 动态导入被测模块
from phase_sanitizer import PhaseSanitizer, PhaseSanitizationError
```

### 5.4 测试执行
```bash
# 运行所有 TDD 测试
pytest v1/tests/unit/test_phase_sanitizer_tdd.py -v

# 运行特定标记的测试
pytest -m "tdd" -v
pytest -m "london" -v

# 运行特定测试类
pytest v1/tests/unit/test_phase_sanitizer_tdd.py::TestPhaseSanitizer -v
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试风险
| 风险 | 严重程度 | 说明 |
|------|---------|------|
| 过度 Mock | 中 | 大量使用 Mock 可能掩盖真实集成问题 |
| 测试与实现耦合 | 低 | 测试依赖具体方法名，重构时需要同步更新 |
| 随机数据不可复现 | 低 | 使用 np.random 生成数据，失败时难以复现 |

#### 6.1.2 覆盖风险
| 风险 | 严重程度 | 说明 |
|------|---------|------|
| 无性能测试 | 中 | 未包含性能基准测试 |
| 无并发测试 | 低 | 未测试多线程/多进程场景 |
| 无内存测试 | 低 | 未测试内存泄漏 |

### 6.2 边界条件

#### 6.2.1 已测试的边界
- 单天线数据 (1, N)
- 小数组 (2, 5)
- 恒定相位数据
- 空数组
- 1D 数组
- 越界相位值

#### 6.2.2 未测试的边界
- **极大数组**: 未测试 (1000, 100000) 级别的大数据
- **NaN/Inf**: 未测试包含 NaN 或 Inf 的输入
- **非数值类型**: 未测试字符串、对象数组

### 6.3 改进建议

#### 6.3.1 测试改进
1. **使用确定性随机种子**
   ```python
   @pytest.fixture
def sample_noisy_phase():
       np.random.seed(42)  # 固定种子
       ...
   ```

2. **添加参数化测试**
   ```python
   @pytest.mark.parametrize("method", ['numpy', 'scipy', 'custom'])
   def test_unwrap_with_method(method):
       ...
   ```

3. **添加假设测试 (Hypothesis)**
   ```python
   from hypothesis import given, strategies as st
   
   @given(st.arrays(np.float64, (st.integers(1, 10), st.integers(10, 100))))
   def test_sanitize_with_random_data(data):
       ...
   ```

4. **添加快照测试**
   ```python
   # 使用 syrupy 或类似工具
   def test_output_snapshot(snapshot, phase_sanitizer):
       result = phase_sanitizer.sanitize_phase(sample_data)
       assert result == snapshot
   ```

#### 6.3.2 覆盖增强
1. **添加性能基准测试**
   ```python
   def test_performance_benchmark(benchmark, phase_sanitizer, large_data):
       result = benchmark(phase_sanitizer.sanitize_phase, large_data)
       assert result is not None
   ```

2. **添加内存分析测试**
   ```python
   import tracemalloc
   
   def test_memory_efficiency(phase_sanitizer):
       tracemalloc.start()
       for _ in range(1000):
           phase_sanitizer.sanitize_phase(sample_data)
       current, peak = tracemalloc.get_traced_memory()
       tracemalloc.stop()
       assert peak < 100 * 1024 * 1024  # < 100MB
   ```

3. **添加线程安全测试**
   ```python
   import threading
   
   def test_thread_safety(phase_sanitizer):
       results = []
       def worker():
           results.append(phase_sanitizer.sanitize_phase(sample_data))
       
       threads = [threading.Thread(target=worker) for _ in range(10)]
       for t in threads:
           t.start()
       for t in threads:
           t.join()
       
       assert len(results) == 10
   ```

#### 6.3.3 文档改进
1. **添加测试流程图**
   ```
   [Test Setup] → [Mock Creation] → [Action] → [Assertion] → [Cleanup]
   ```

2. **添加覆盖率报告**
   ```bash
   pytest --cov=src.core.phase_sanitizer --cov-report=html
   ```

3. **添加测试矩阵**
   | 功能 | 单元测试 | 集成测试 | 性能测试 |
   |------|---------|---------|---------|
   | 解卷绕 | ✅ | ❌ | ❌ |
   | 异常值 | ✅ | ❌ | ❌ |
   | 平滑 | ✅ | ❌ | ❌ |

---

## 7. 附录

### 7.1 TDD 测试命名规范
```python
# 推荐格式
test_should_<expected_behavior>_when_<condition>
test_should_<expected_behavior>_on_<event>

# 示例
test_should_unwrap_phase_successfully
test_should_raise_error_with_invalid_config
test_should_handle_single_antenna_data
```

### 7.2 Mock 使用最佳实践
```python
# 1. 使用 patch 作为上下文管理器
with patch.object(obj, 'method') as mock:
    mock.return_value = expected
    result = obj.other_method()
    mock.assert_called_once_with(expected_args)

# 2. 使用 patch 作为装饰器
@patch('module.ClassName.method')
def test_something(mock_method):
    mock_method.return_value = None
    ...

# 3. 使用 autospec 确保接口一致
with patch.object(obj, 'method', autospec=True) as mock:
    ...
```

### 7.3 Fixture 作用域
```python
@pytest.fixture(scope='function')  # 每个测试函数创建新实例 (默认)
def phase_sanitizer():
    return PhaseSanitizer(config)

@pytest.fixture(scope='class')     # 每个测试类创建一次
def shared_resource():
    return ExpensiveResource()

@pytest.fixture(scope='module')    # 每个模块创建一次
def module_data():
    return load_large_dataset()
```

### 7.4 相关测试文件对比
| 特性 | test_phase_sanitizer.py | test_phase_sanitizer_tdd.py |
|------|------------------------|----------------------------|
| 测试数量 | 7 | 33 |
| 风格 | 传统 | TDD/London School |
| Mock 使用 | 少量 | 大量 |
| 标记 | 无 | @pytest.mark.tdd |
| 覆盖范围 | 核心功能 | 完整功能 |
| 导入方式 | 直接导入 | 动态导入 |

### 7.5 执行时间估算
- **单测试平均**: ~10-50ms
- **完整套件**: ~1-2s
- **建议 CI 超时**: 30s
