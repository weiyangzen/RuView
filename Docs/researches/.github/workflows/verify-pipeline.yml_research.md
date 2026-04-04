# GitHub Actions Workflow: verify-pipeline.yml - Verify Pipeline Determinism

## 场景与职责

本工作流是项目的**流水线确定性验证机制**，确保信号处理流水线产生可重现、确定性的输出。这是WiFi-DensePose项目"信任终止开关（Trust Kill Switch）"的核心组件，用于证明流水线代码的真实性（非mock）。

**核心职责：**
1. 验证参考信号的可重现性
2. 运行流水线确定性验证
3. 多次运行确认确定性
4. 扫描未种子化的随机数使用

## 功能点目的

### 1. 参考信号可重现性验证
- **重新生成参考信号**：执行`generate_reference_signal.py`
- **元数据验证**：验证信号元数据符合预期
  - `is_synthetic`必须为true
  - `numpy_seed`必须为42
- **确定性保证**：相同种子产生相同信号

### 2. 流水线确定性验证
- **执行verify.py**：运行完整流水线验证
- **哈希比较**：计算并比较特征输出SHA-256哈希
- **通过标准**：计算哈希与预期哈希匹配

### 3. 多次运行确认
- **两次独立运行**：验证多次执行结果一致
- **回归检测**：捕获非确定性行为

### 4. 未种子化随机数扫描
- **生产代码扫描**：检查`src/`目录
- **违规模式检测**：查找`np.random.*`调用
- **白名单机制**：排除测试文件和已知placeholder
- **警告输出**：发现潜在问题但允许通过

## 具体技术实现

### 关键流程

```
v1/核心代码变更触发
    ↓
安装固定版本依赖
    ↓
重新生成参考信号
    ↓
验证元数据（seed=42, synthetic=true）
    ↓
运行流水线验证（verify.py）
    ↓
第二次运行验证确定性
    ↓
扫描未种子化np.random使用
```

### 数据结构

**触发路径过滤：**
```yaml
paths:
  - 'v1/src/core/**'
  - 'v1/src/hardware/**'
  - 'v1/data/proof/**'
  - '.github/workflows/verify-pipeline.yml'
```

**依赖锁定：**
```bash
pip install -r v1/requirements-lock.txt
```

**元数据验证：**
```python
assert meta['is_synthetic'] == True
assert meta['numpy_seed'] == 42
```

**随机数扫描模式：**
```bash
grep -rn "np\.random\." v1/src/ \
  --include="*.py" \
  --exclude-dir="__pycache__" \
  | grep -v "np\.random\.RandomState" \
  | grep -v "np\.random\.seed" \
  | grep -v "np\.random\.default_rng" \
  | grep -v "# placeholder" \
  | grep -v "# mock" \
  | grep -v "# test"
```

### 关键命令

**参考信号生成：**
```bash
python v1/data/proof/generate_reference_signal.py
```

**元数据验证：**
```bash
python -c "
import json, hashlib
with open('v1/data/proof/sample_csi_meta.json') as f:
    meta = json.load(f)
assert meta['is_synthetic'] == True, 'Metadata must mark signal as synthetic'
assert meta['numpy_seed'] == 42, 'Seed must be 42'
print('Reference signal metadata validated.')
"
```

**流水线验证：**
```bash
cd v1
python data/proof/verify.py
```

**随机数扫描：**
```bash
grep -rn "np\.random\." v1/src/ \
  --include="*.py" \
  --exclude-dir="__pycache__" \
  | grep -v "np\.random\.RandomState" \
  | grep -v "np\.random\.seed" \
  | grep -v "np\.random\.default_rng" \
  | grep -v "# placeholder" \
  | grep -v "# mock" \
  | grep -v "# test" \
  || true
```

## 关键代码路径与文件引用

### 工作流文件
- `.github/workflows/verify-pipeline.yml` - 本工作流定义（105行）

### 验证脚本
- `v1/data/proof/verify.py` - 流水线验证主脚本（533行）
- `v1/data/proof/generate_reference_signal.py` - 参考信号生成器

### 参考数据
- `v1/data/proof/sample_csi_data.json` - 参考CSI信号数据
- `v1/data/proof/sample_csi_meta.json` - 信号元数据
- `v1/data/proof/expected_features.sha256` - 预期哈希值

### 依赖锁定
- `v1/requirements-lock.txt` - 固定版本依赖

### 流水线源码
- `v1/src/hardware/csi_extractor.py` - CSI数据提取器
- `v1/src/core/csi_processor.py` - CSI处理器

### 使用的GitHub Actions
- `actions/checkout@v4` - 代码检出
- `actions/setup-python@v5` - Python环境

## 依赖与外部交互

### 触发条件
| 事件 | 分支 | 路径过滤 |
|------|------|----------|
| push | main, master, claude/** | v1/src/core/**, v1/src/hardware/**, v1/data/proof/**, .github/workflows/verify-pipeline.yml |
| pull_request | main, master | 同上 |
| workflow_dispatch | - | 手动触发 |

### Python依赖
- `numpy` - 信号处理
- `scipy` - FFT等科学计算
- 其他依赖见`v1/requirements-lock.txt`

### 验证机制

**Trust Kill Switch原理：**
1. 使用固定种子（42）生成合成CSI信号
2. 通过生产级流水线处理信号
3. 计算输出特征的SHA-256哈希
4. 与已发布的预期哈希比较
5. 匹配则证明流水线代码未变（非mock）

**确定性要求：**
- 所有随机操作必须使用固定种子
- 禁止未种子化的`np.random`调用
- 浮点运算需保证平台一致性（IEEE 754）

## 风险、边界与改进建议

### 当前风险

1. **哈希碰撞风险**
   - 虽然极低概率，但SHA-256碰撞理论存在
   - 建议：增加多重验证（如多帧哈希、特征统计）

2. **浮点一致性**
   - 不同平台/CPU可能产生微小浮点差异
   - 建议：增加容差范围或规范化处理

3. **依赖版本敏感**
   - numpy/scipy版本变化可能影响输出
   - 建议：严格锁定版本，升级时重新校准哈希

4. **扫描误报**
   - 随机数扫描可能误报合法使用
   - 建议：维护更精确的白名单

5. **验证范围有限**
   - 仅验证合成信号，非真实硬件数据
   - 建议：增加真实CSI录制数据的验证

### 边界条件

1. **信号长度**：验证使用100帧（1秒数据）
2. **处理器配置**：固定参数（window_size=56, overlap=0.5等）
3. **Python版本**：使用3.11（矩阵配置）
4. **硬件依赖**：验证脚本显式排除硬件相关代码

### 改进建议

1. **验证增强**：
   - 增加多帧哈希验证（不同时间段）
   - 添加特征统计验证（均值、方差范围）
   - 集成真实CSI数据验证

2. **可观测性**：
   - 生成详细的验证报告
   - 记录每次验证的元数据
   - 建立验证历史趋势

3. **自动化校准**：
   - 依赖升级时自动重新生成预期哈希
   - PR中显示哈希差异分析
   - 集成到发布流程

4. **安全增强**：
   - 对预期哈希进行签名
   - 验证脚本本身完整性
   - 防止哈希被篡改

5. **扩展覆盖**：
   - 验证更多流水线组件
   - 增加端到端系统验证
   - 集成硬件在环验证

6. **文档完善**：
   - 详细说明Trust Kill Switch原理
   - 提供手动验证指南
   - 建立故障排查手册
