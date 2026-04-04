# adaptive_model.json 深度研究文档

> **研究对象**: `rust-port/wifi-densepose-rs/data/adaptive_model.json`  
> **研究范围**: 代码、配置、测试、脚本及必要实现上下文  
> **执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 文件定位

`adaptive_model.json` 是 **WiFi-DensePose Sensing Server** 的自适应分类器模型持久化文件，位于 `data/` 目录下，与 `recordings/`（训练数据录制目录）和 `models/`（RVF模型目录）并列。

### 1.2 核心职责

该文件存储**环境特定的CSI（Channel State Information）活动分类模型**，用于将WiFi信号特征分类为四种人体活动状态：

| 类别 | 描述 | 典型场景 |
|------|------|----------|
| `absent` | 无人存在 | 空房间 |
| `present_still` | 有人静止 | 坐着、站立不动 |
| `present_moving` | 有人移动 | 行走、踱步 |
| `active` | 剧烈活动 | 锻炼、跑步、大幅度动作 |

### 1.3 运行时角色

在 `sensing-server` 运行时，该模型通过 `adaptive_override()` 函数（位于 `main.rs:1258-1282`）介入分类流程：

1. 接收从CSI帧提取的15维特征向量
2. 使用训练好的Logistic Regression权重计算分类概率
3. 输出分类标签和置信度，覆盖默认的阈值分类逻辑
4. 支持热加载（hot-load），无需重启服务器即可更新模型

---

## 2. 功能点目的

### 2.1 环境自适应

传统的基于固定阈值的分类方法在不同房间、不同ESP32部署位置下表现差异大。自适应模型的目的是：

- **学习特定环境的信号特征**：通过录制带标签的训练数据，学习该环境下各类活动的CSI特征分布
- **消除部署差异**：同一套代码在不同房间部署时，只需录制新数据重新训练即可适应
- **动态类别发现**：支持通过文件名约定动态发现新类别（`train_<class>_*.jsonl`）

### 2.2 轻量级设计

相比深度学习模型，该自适应模型设计为**轻量级、无外部依赖**：

- 不使用PyTorch/TensorFlow等框架
- 纯Rust实现，使用基本的线性代数运算
- 模型文件为纯JSON，便于版本控制和人工检查
- 推理过程仅需矩阵乘法和softmax，延迟<1ms

### 2.3 训练数据闭环

模型训练数据来源于系统的录制功能：

```
用户录制CSI数据 → 保存为 .jsonl 文件 → 按文件名标注类别 → 训练生成 adaptive_model.json
```

---

## 3. 具体技术实现

### 3.1 数据结构定义

模型核心结构定义于 `adaptive_classifier.rs:116-143`：

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AdaptiveModel {
    /// 每个类别的特征统计（质心+散布）
    pub class_stats: Vec<ClassStats>,
    /// Logistic Regression权重: [n_classes x (N_FEATURES + 1)]，最后一列为偏置
    pub weights: Vec<Vec<f64>>,
    /// 全局特征归一化参数
    pub global_mean: [f64; N_FEATURES],
    pub global_std: [f64; N_FEATURES],
    /// 训练元数据
    pub trained_frames: usize,
    pub training_accuracy: f64,
    pub version: u32,
    /// 动态发现的类别名称（按索引顺序）
    pub class_names: Vec<String>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ClassStats {
    pub label: String,
    pub count: usize,
    pub mean: [f64; N_FEATURES],
    pub stddev: [f64; N_FEATURES],
}
```

### 3.2 特征向量（15维）

特征提取函数 `features_from_runtime()`（`adaptive_classifier.rs:61-75`）生成15维特征：

| 索引 | 特征名称 | 来源 | 说明 |
|------|----------|------|------|
| 0 | `variance` | CSI帧 | 子载波幅度方差 |
| 1 | `motion_band_power` | CSI帧 | 高频子载波功率（运动敏感） |
| 2 | `breathing_band_power` | CSI帧 | 低频子载波功率（呼吸敏感） |
| 3 | `spectral_power` | CSI帧 | 总频谱功率 |
| 4 | `dominant_freq_hz` | CSI帧 | 主导频率估计 |
| 5 | `change_points` | CSI帧 | 阈值穿越次数（变化检测） |
| 6 | `mean_rssi` | CSI帧 | 平均RSSI |
| 7 | `amp_mean` | 子载波统计 | 幅度均值 |
| 8 | `amp_std` | 子载波统计 | 幅度标准差 |
| 9 | `amp_skew` | 子载波统计 | 幅度偏度（不对称性） |
| 10 | `amp_kurt` | 子载波统计 | 幅度峰度（尖锐程度） |
| 11 | `amp_iqr` | 子载波统计 | 四分位距 |
| 12 | `amp_entropy` | 子载波统计 | 谱熵（归一化） |
| 13 | `amp_max` | 子载波统计 | 最大幅度 |
| 14 | `amp_range` | 子载波统计 | 幅度范围 |

### 3.3 推理流程

分类函数 `AdaptiveModel::classify()`（`adaptive_classifier.rs:168-209`）执行以下步骤：

1. **特征归一化**：使用全局均值和标准差进行z-score归一化
   ```rust
   x[i] = (raw_features[i] - global_mean[i]) / (global_std[i] + 1e-9)
   ```

2. **计算Logits**：对每个类别计算线性组合
   ```rust
   z_c = bias_c + Σ(w_{c,i} * x_i)
   ```

3. **Softmax概率**：
   ```rust
   p_c = exp(z_c - max(z)) / Σ(exp(z_i - max(z)))
   ```

4. **选择最大概率类别**：返回标签和置信度

### 3.4 训练流程

训练函数 `train_from_recordings()`（`adaptive_classifier.rs:284-516`）执行：

1. **数据扫描**：扫描 `data/recordings/` 目录，识别 `train_*.jsonl` 文件
2. **类别发现**：通过文件名解析类别（`classify_recording_name()`）
3. **特征提取**：从每个JSONL帧提取15维特征
4. **统计计算**：
   - 全局均值和标准差（用于归一化）
   - 每类均值和标准差（用于分析）
5. **Logistic Regression训练**：
   - Mini-batch SGD（batch_size=32）
   - 200 epochs
   - 学习率线性衰减（0.1 → 0）
   - 交叉熵损失
6. **准确率评估**：在训练集上计算分类准确率
7. **模型保存**：序列化为JSON到 `data/adaptive_model.json`

### 3.5 文件格式示例

当前 `adaptive_model.json` 内容概览：

```json
{
  "class_stats": [
    {
      "label": "absent",
      "count": 862,
      "mean": [66.68, 67.24, 65.03, ...],
      "stddev": [64.05, 90.28, 40.16, ...]
    },
    ...
  ],
  "weights": [
    [0.992, -0.460, -0.392, ...],  // absent 类权重
    [0.046, 0.797, 0.395, ...],    // present_still 类权重
    [-0.529, 0.147, 0.161, ...],   // present_moving 类权重
    [-0.509, -0.484, -0.164, ...]  // active 类权重
  ],
  "global_mean": [65.08, 64.89, 64.97, ...],
  "global_std": [60.38, 85.49, 38.81, ...],
  "trained_frames": 3316,
  "training_accuracy": 0.4149577804583836,
  "version": 1
}
```

**注意**：当前训练准确率约41.5%，表明模型可能需要更多训练数据或特征工程优化。

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件路径 | 功能 | 关键函数/结构 |
|----------|------|---------------|
| `crates/wifi-densepose-sensing-server/src/adaptive_classifier.rs` | 自适应分类器完整实现 | `AdaptiveModel`, `classify()`, `train_from_recordings()` |
| `crates/wifi-densepose-sensing-server/src/main.rs` | 运行时集成 | `adaptive_override()`, `AppStateInner.adaptive_model` |

### 4.2 API端点

位于 `main.rs` 的REST API：

| 端点 | 方法 | 功能 |
|------|------|------|
| `/api/v1/adaptive/train` | POST | 从录制数据训练模型 |
| `/api/v1/adaptive/status` | GET | 查询模型状态 |
| `/api/v1/adaptive/unload` | POST | 卸载模型（恢复阈值分类） |

### 4.3 调用链

```
CSI帧处理流程:
  parse_esp32_frame() 
    → extract_features_from_frame()
    → smooth_and_classify()  [默认阈值分类]
    → adaptive_override()    [如有自适应模型，覆盖分类结果]
      → adaptive_classifier::features_from_runtime()
      → AdaptiveModel::classify()
    → 生成 SensingUpdate
```

### 4.4 训练数据流

```
训练流程:
  POST /api/v1/adaptive/train
    → adaptive_train() [main.rs:3162]
      → train_from_recordings("data/recordings")
        → 扫描 train_*.jsonl 文件
        → 提取特征 → SGD训练
        → 保存到 data/adaptive_model.json
        → 加载到 AppStateInner.adaptive_model
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 |
|----------|------|
| `serde` / `serde_json` | 模型序列化/反序列化 |
| `std::path::Path` | 文件路径处理 |
| `std::collections::HashMap` | 类别映射 |

### 5.2 数据依赖

| 数据来源 | 路径 | 格式 |
|----------|------|------|
| 训练数据 | `data/recordings/train_*.jsonl` | JSON Lines，每行一个CSI帧 |
| 模型存储 | `data/adaptive_model.json` | JSON |

### 5.3 训练数据文件名约定

文件名解析逻辑 `classify_recording_name()`（`adaptive_classifier.rs:252-273`）：

```rust
// 支持的命名模式（不区分大小写）
*empty* / *absent*     → "absent"
*still* / *sitting*    → "present_still"
*walking* / *moving*   → "present_moving"
*active* / *exercise*  → "active"

// 通用模式: train_<class>_*.jsonl → <class>
```

### 5.4 与RVF模型的关系

| 模型类型 | 文件 | 用途 | 复杂度 |
|----------|------|------|--------|
| Adaptive Model | `adaptive_model.json` | 活动分类（4类） | 轻量级（15维特征，线性模型） |
| RVF Model | `data/models/*.rvf` | 姿态估计（17关键点） | 重量级（神经网络，f32权重） |

两者独立运行：
- Adaptive Model：分类活动级别（absent/still/moving/active）
- RVF Model：推断人体姿态关键点（COCO 17 keypoints）

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 训练准确率偏低
- **现状**：当前模型训练准确率仅41.5%
- **风险**：分类可靠性差，可能导致误报或漏报
- **根因可能**：
  - 训练数据不足（3316帧，4个类别分布不均）
  - 特征区分度不够
  - 类别定义边界模糊

#### 6.1.2 特征工程局限
- 15维特征可能不足以捕捉复杂活动模式
- 缺少时序建模（仅使用单帧统计特征）
- 子载波统计特征（偏度、峰度）对噪声敏感

#### 6.1.3 类别不平衡
```json
{
  "absent": 862,
  "present_still": 852,
  "present_moving": 808,
  "active": 794
}
```
虽然分布相对均衡，但`active`类样本略少。

#### 6.1.4 无正则化
- 训练过程无L1/L2正则化
- 可能导致过拟合（尽管当前欠拟合更明显）

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| 模型文件不存在 | 回退到阈值分类（`raw_classify()`） |
| 模型加载失败 | 忽略错误，继续使用阈值分类 |
| 特征全为零 | 归一化后仍为零，softmax输出均匀分布 |
| 单类别训练数据 | 训练失败，返回错误信息 |
| 空录制目录 | 返回错误："No training samples found" |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **增加训练数据**
   - 每个类别建议至少2000+帧
   - 确保覆盖不同时间段、不同人员

2. **添加数据增强**
   - 添加高斯噪声
   - 时间偏移（帧移位）
   - 幅度缩放

3. **特征工程优化**
   - 添加时序特征（帧间差分、滑动窗口统计）
   - 频域特征（FFT系数）
   - 子载波间相关性特征

4. **添加正则化**
   ```rust
   // 在梯度更新时添加L2正则
   grad[c][i] += lambda * weights[c][i];
   ```

#### 6.3.2 中期改进

1. **集成时序模型**
   - 使用简单的HMM或RNN捕捉状态转移
   - 利用活动状态的持续性（如：不会瞬间从absent→active）

2. **在线学习**
   - 支持运行时增量更新模型
   - 用户反馈闭环（确认/纠正分类结果）

3. **多模态融合**
   - 结合RSSI变化模式
   - 融合多个ESP32节点的信号

#### 6.3.3 长期改进

1. **迁移学习**
   - 预训练通用CSI特征提取器
   - 新环境只需微调分类层

2. **自动超参调优**
   - 网格搜索学习率、batch size
   - 交叉验证选择最佳epoch

3. **模型压缩**
   - 量化权重（f64→f32→int8）
   - 特征选择（降维到最关键的5-10维）

### 6.4 监控建议

建议添加以下监控指标：

```rust
// 在 adaptive_override() 中添加
pub struct AdaptiveMetrics {
    pub inference_count: u64,
    pub confidence_histogram: [u64; 10], // 0.0-0.1, 0.1-0.2, ...
    pub class_distribution: HashMap<String, u64>,
    pub fallback_to_threshold_count: u64, // 置信度太低时回退
}
```

---

## 7. 附录

### 7.1 相关文件清单

```
rust-port/wifi-densepose-rs/
├── data/
│   ├── adaptive_model.json          # 本研究对象
│   ├── recordings/                  # 训练数据源
│   │   ├── rec_*.csi.jsonl
│   │   └── rec_*.csi.meta.json
│   └── models/                      # RVF模型目录
│       └── *.rvf
├── crates/wifi-densepose-sensing-server/src/
│   ├── adaptive_classifier.rs       # 核心实现
│   ├── main.rs                      # 运行时集成
│   ├── training_api.rs              # 训练API
│   ├── recording.rs                 # 录制数据格式
│   └── lib.rs                       # 模块导出
```

### 7.2 关键常量

```rust
// adaptive_classifier.rs
const N_FEATURES: usize = 15;           // 特征维度
const DEFAULT_CLASSES: &[&str] = &[     // 默认类别
    "absent", "present_still", 
    "present_moving", "active"
];

// 训练超参
const LR: f64 = 0.1;                    // 初始学习率
const EPOCHS: usize = 200;              // 训练轮数
const BATCH_SIZE: usize = 32;           // 批次大小
```

### 7.3 版本历史

| 版本 | 说明 |
|------|------|
| 1 | 当前版本，基础Logistic Regression实现 |

---

*文档结束*
