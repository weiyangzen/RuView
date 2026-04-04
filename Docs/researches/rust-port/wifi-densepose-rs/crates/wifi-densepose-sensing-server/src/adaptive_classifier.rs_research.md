# adaptive_classifier.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`adaptive_classifier.rs` 是 WiFi-DensePose Rust 传感服务器 (`wifi-densepose-sensing-server`) 的核心模块之一，位于 `src/` 目录下，负责实现**自适应 CSI (Channel State Information) 活动分类器**。

### 1.2 核心职责
该模块实现了一个轻量级的机器学习分类系统，用于：
- **环境特定的分类阈值学习**：从标记的 JSONL 录音中学习特定环境的分类阈值
- **实时活动分类**：将 CSI 数据分类为预定义的活动类别（如 "absent", "present_still", "present_moving", "active"）
- **模型持久化**：支持模型的 JSON 序列化/反序列化，实现热加载
- **动态类别发现**：从训练数据文件名中动态发现类别，无需硬编码

### 1.3 在系统中的位置
```
main.rs (调用方)
    └── adaptive_classifier.rs (本模块)
        ├── 特征提取 (features_from_frame, features_from_runtime)
        ├── 模型训练 (train_from_recordings)
        ├── 分类推理 (AdaptiveModel::classify)
        └── 模型持久化 (save/load)
```

---

## 2. 功能点目的

### 2.1 特征向量提取
| 功能 | 目的 | 关键方法 |
|------|------|----------|
| JSONL 帧特征提取 | 从训练数据中提取15维特征向量 | `features_from_frame()` |
| 运行时特征提取 | 从实时 CSI 数据提取特征 | `features_from_runtime()` |
| 子载波统计 | 计算幅度数据的8维统计特征 | `subcarrier_stats()` |

**15维特征构成**：
- 0-6: 服务器计算特征（方差、运动频带功率、呼吸频带功率、频谱功率、主导频率、变化点、平均 RSSI）
- 7-14: 子载波派生特征（均值、标准差、偏度、峰度、四分位距、熵、最大值、范围）

### 2.2 模型训练
| 功能 | 目的 | 关键方法 |
|------|------|----------|
| 动态类别发现 | 从文件名自动识别活动类别 | `classify_recording_name()` |
| 全局归一化 | 计算训练数据的全局均值/标准差 | `train_from_recordings()` |
| 类统计计算 | 计算每个类别的质心和散布 | 同上 |
| 逻辑回归训练 | 使用 mini-batch SGD 训练分类器 | 同上 |

### 2.3 分类推理
| 功能 | 目的 | 关键方法 |
|------|------|----------|
| 特征归一化 | 使用全局统计标准化输入 | `AdaptiveModel::classify()` |
| Softmax 分类 | 计算类别概率分布 | 同上 |
| 置信度输出 | 返回分类标签和置信度 | 同上 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// 扩展特征向量维度
const N_FEATURES: usize = 15;

/// 默认类别（向后兼容）
const DEFAULT_CLASSES: &[&str] = &["absent", "present_still", "present_moving", "active"];

/// 类别统计信息
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ClassStats {
    pub label: String,
    pub count: usize,
    pub mean: [f64; N_FEATURES],
    pub stddev: [f64; N_FEATURES],
}

/// 训练好的自适应模型
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AdaptiveModel {
    pub class_stats: Vec<ClassStats>,          // 每类特征统计
    pub weights: Vec<Vec<f64>>,                // 逻辑回归权重 [n_classes x (N_FEATURES + 1)]
    pub global_mean: [f64; N_FEATURES],        // 全局均值
    pub global_std: [f64; N_FEATURES],         // 全局标准差
    pub trained_frames: usize,
    pub training_accuracy: f64,
    pub version: u32,
    pub class_names: Vec<String>,              // 动态发现的类别名
}
```

### 3.2 子载波统计计算流程

```rust
fn subcarrier_stats(amps: &[f64]) -> (f64, f64, f64, f64, f64, f64, f64, f64) {
    // 1. 基础统计
    let mean = amps.iter().sum::<f64>() / n;
    let var = amps.iter().map(|a| (a - mean).powi(2)).sum::<f64>() / n;
    let std = var.sqrt().max(1e-9);
    
    // 2. 高阶矩
    let skew = amps.iter().map(|a| ((a - mean) / std).powi(3)).sum::<f64>() / n;
    let kurt = amps.iter().map(|a| ((a - mean) / std).powi(4)).sum::<f64>() / n - 3.0;
    
    // 3. 四分位距 (IQR)
    let mut sorted = amps.to_vec();
    sorted.sort_by(|a, b| a.partial_cmp(b).unwrap());
    let q1 = sorted[sorted.len() / 4];
    let q3 = sorted[3 * sorted.len() / 4];
    let iqr = q3 - q1;
    
    // 4. 谱熵
    let total_power = amps.iter().map(|a| a * a).sum::<f64>().max(1e-9);
    let entropy = amps.iter()
        .map(|a| {
            let p = (a * a) / total_power;
            if p > 1e-12 { -p * p.ln() } else { 0.0 }
        })
        .sum::<f64>() / n.ln().max(1e-9);
    
    // 5. 极值
    let max_val = sorted.last().copied().unwrap_or(0.0);
    let range = max_val - sorted.first().copied().unwrap_or(0.0);
    
    (mean, std, skew, kurt, iqr, entropy, max_val, range)
}
```

### 3.3 训练流程

```rust
pub fn train_from_recordings(recordings_dir: &Path) -> Result<AdaptiveModel, String> {
    // Phase 1: 扫描文件名，动态发现类别
    // - 支持模式: *empty*/*absent* → absent
    // - 支持模式: *still*/*sitting* → present_still
    // - 支持模式: *walking*/*moving* → present_moving
    // - 支持模式: *active*/*exercise* → active
    // - 回退: train_<class>_*.jsonl → <class>
    
    // Phase 2: 加载 JSONL 录音数据
    // - 每行解析为 serde_json::Value
    // - 提取15维特征向量
    
    // Phase 3: 计算全局归一化统计
    // - 全局均值: global_mean[i] = sum(features[i]) / n
    // - 全局标准差: global_std[i] = sqrt(variance)
    
    // Phase 4: 计算每类统计
    // - 类均值: class_sums[c][i] / count
    // - 类标准差: sqrt(sq_mean - mean^2)
    
    // Phase 5: Mini-batch SGD 训练逻辑回归
    // - 超参数: lr=0.1, epochs=200, batch_size=32
    // - 学习率衰减: linear decay
    // - 使用 LCG (Linear Congruential Generator) 进行确定性打乱
    
    // Phase 6: 评估准确率
    // - 计算整体训练准确率
    // - 计算每类准确率
}
```

### 3.4 分类推理流程

```rust
pub fn classify(&self, raw_features: &[f64; N_FEATURES]) -> (String, f64) {
    // 1. 归一化特征
    // x[i] = (raw_features[i] - global_mean[i]) / (global_std[i] + 1e-9)
    
    // 2. 计算 logits
    // logits[c] = bias[c] + sum(weights[c][i] * x[i])
    
    // 3. 数值稳定的 Softmax
    // max_logit = max(logits)
    // probs[c] = exp(logits[c] - max_logit) / sum(exp(logits - max_logit))
    
    // 4. 选择最大概率类别
    // (best_c, best_p) = argmax(probs)
    
    // 5. 返回 (class_names[best_c], best_p)
}
```

### 3.5 文件名类别映射协议

| 文件名模式 | 映射类别 | 优先级 |
|-----------|---------|--------|
| `*empty*` / `*absent*` | absent | 高 |
| `*still*` / `*sitting*` / `*standing*` | present_still | 高 |
| `*walking*` / `*moving*` | present_moving | 高 |
| `*active*` / `*exercise*` / `*running*` | active | 高 |
| `train_<class>_*.jsonl` | <class> | 回退 |

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| serde | 外部 crate | JSON 序列化/反序列化 |
| serde_json | 外部 crate | JSON 解析 |
| std::collections::HashMap | 标准库 | 类别映射存储 |

### 4.2 调用方引用
| 调用方 | 引用方式 | 用途 |
|--------|----------|------|
| `main.rs` | `mod adaptive_classifier;` | 模块声明 |
| `main.rs` | `adaptive_classifier::AdaptiveModel` | 模型加载/分类 |
| `main.rs` | `adaptive_classifier::train_from_recordings` | 训练触发 |
| `main.rs` | `adaptive_classifier::model_path()` | 获取默认模型路径 |

### 4.3 关键代码行号
| 功能 | 行号范围 | 说明 |
|------|----------|------|
| 特征提取 | 31-112 | `features_from_frame`, `features_from_runtime`, `subcarrier_stats` |
| 数据结构定义 | 116-164 | `ClassStats`, `AdaptiveModel`, `Default` 实现 |
| 分类推理 | 166-224 | `classify`, `save`, `load` 方法 |
| 训练数据加载 | 228-273 | `Sample`, `load_recording`, `classify_recording_name` |
| 主训练函数 | 275-516 | `train_from_recordings` |
| 工具函数 | 518-521 | `model_path` |

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖
```toml
[dependencies]
serde = { workspace = true }      # 用于模型序列化
serde_json = { workspace = true } # 用于 JSONL 解析
```

### 5.2 文件系统交互
| 操作 | 路径 | 说明 |
|------|------|------|
| 读取训练数据 | `recordings_dir/*.jsonl` | 扫描目录加载训练文件 |
| 模型保存 | `data/adaptive_model.json` | 默认模型保存路径 |
| 模型加载 | 用户指定路径 | 运行时热加载 |

### 5.3 JSONL 数据格式
训练数据期望的 JSON 格式：
```json
{
  "features": {
    "variance": 0.5,
    "motion_band_power": 0.3,
    "breathing_band_power": 0.1,
    "spectral_power": 0.8,
    "dominant_freq_hz": 2.5,
    "change_points": 3,
    "mean_rssi": -45.0
  },
  "nodes": [{
    "amplitude": [1.0, 2.0, 3.0, ...]  // 子载波幅度数组
  }]
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 浮点数比较 | 中 | `sorted.sort_by(|a, b| a.partial_cmp(b).unwrap())` 在 NaN 时 panic |
| 确定性 RNG | 低 | 使用简单 LCG，统计质量不如标准 RNG |
| 内存使用 | 低 | 大训练集时所有样本加载到内存 |
| 类别不平衡 | 中 | 未实现类别权重平衡 |

### 6.2 边界条件

| 边界 | 行为 | 代码位置 |
|------|------|----------|
| 空训练集 | 返回错误 "No training samples found" | L312-314 |
| 单类别 | 支持，但分类无意义 | L311 |
| 空幅度数组 | 返回全零统计 | L79-81 |
| 模型未训练 | 返回默认 "present_still" | L171-172 |
| 权重维度不匹配 | 回退到默认类别名 | L203-207 |

### 6.3 改进建议

#### 高优先级
1. **添加 NaN 处理**
   ```rust
   // 在 subcarrier_stats 中添加
   if amps.iter().any(|a| a.is_nan()) {
       return (0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0);
   }
   ```

2. **类别权重平衡**
   ```rust
   // 在 SGD 中添加类别权重
   let class_weights = compute_class_weights(&samples);
   ```

3. **增量训练支持**
   - 当前实现每次从头训练
   - 建议添加 `incremental_train()` 方法支持在线学习

#### 中优先级
4. **超参数配置化**
   - 当前 lr=0.1, epochs=200 等硬编码
   - 建议通过 `TrainingConfig` 结构体配置

5. **交叉验证**
   - 当前使用全量数据训练
   - 建议添加 train/val 分割

#### 低优先级
6. **模型压缩**
   - 使用 f32 替代 f64 减少模型大小
   - 量化权重到 int8

7. **并行化**
   - 特征提取可并行化
   - mini-batch 处理可并行化

### 6.4 测试覆盖建议
当前模块无内联测试，建议添加：
- `subcarrier_stats` 边界测试（空数组、单元素、NaN）
- `classify_recording_name` 文件名解析测试
- `classify` 方法测试（归一化、softmax 数值稳定性）
- `train_from_recordings` 集成测试（需要临时文件）
