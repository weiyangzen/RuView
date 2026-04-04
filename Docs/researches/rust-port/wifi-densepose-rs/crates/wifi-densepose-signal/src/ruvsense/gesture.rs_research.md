# gesture.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位

`gesture.rs` 实现 RuvSense 系统的**手势识别层**（Invisible Interaction Layer），属于 ADR-030 Tier 6 组件。该模块通过分析 WiFi CSI 扰动信号的时间序列模式，识别用户手势动作，实现无需穿戴设备、无需摄像头的隔空交互。

### 1.2 核心职责

- **手势模板管理**：维护预定义手势模板库（Wave, Point, Beckon, Push, Circle）
- **时序模式匹配**：使用 DTW（动态时间规整）算法匹配输入序列与模板
- **置信度计算**：基于最佳/次佳匹配距离比计算识别置信度
- **跨模态感知**：通过墙壁和黑暗环境工作（基于 RF 信号而非视觉）

### 1.3 应用场景

- **智能家居控制**：挥手开关灯、画圈调节音量
- **无接触交互**：厨房/浴室等潮湿环境下的设备控制
- **隐私敏感场景**：卧室/浴室等不适合摄像头的环境
- **辅助功能**：视障人士的空间交互

---

## 2. 功能点目的

### 2.1 核心功能列表

| 功能 | 目的 | 技术方法 |
|------|------|----------|
| 手势模板注册 | 支持自定义手势扩展 | 模板库管理 |
| DTW 时序匹配 | 处理不同速度的手势 | Sakoe-Chiba 约束 |
| 多模板竞争 | 选择最匹配的手势 | 最近邻分类 |
| 置信度评估 | 量化识别可靠性 | 距离比率计算 |
| 阈值过滤 | 减少误识别 | 最大距离阈值 |

### 2.2 支持的手势类型

```rust
pub enum GestureType {
    Wave,      // 挥手（左右摆动）
    Point,     // 指向目标
    Beckon,    // 招手（过来）
    Push,      // 向前推
    Circle,    // 画圈
    Custom,    // 用户自定义
}
```

### 2.3 关键设计决策

1. **DTW 而非欧氏距离**：允许时间轴伸缩，适应不同速度的手势
2. **Sakoe-Chiba 约束**：限制 warping 范围，防止过度变形
3. **双距离置信度**：利用最佳/次佳匹配距离差评估唯一性
4. **L2 范数量化**：将多维特征压缩为标量进行 DTW 比较

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// 手势分类器配置
pub struct GestureConfig {
    pub feature_dim: usize,        // 扰动向量特征维度（默认 8）
    pub min_sequence_len: usize,   // 最小序列长度（默认 10 帧）
    pub max_distance: f64,         // 最大匹配距离阈值（默认 50.0）
    pub band_width: usize,         // DTW Sakoe-Chiba 带宽（默认 5）
}

/// 手势模板
pub struct GestureTemplate {
    pub name: String,              // 模板名称（如 "wave_right"）
    pub gesture_type: GestureType, // 手势类别
    pub sequence: Vec<Vec<f64>>,   // 模板序列 [n_frames][feature_dim]
    pub feature_dim: usize,        // 特征维度
}

/// 手势识别结果
pub struct GestureResult {
    pub recognized: bool,               // 是否识别成功
    pub gesture_type: Option<GestureType>, // 识别到的手势类型
    pub template_name: Option<String>,  // 匹配的模板名称
    pub distance: f64,                  // DTW 距离
    pub confidence: f64,                // 置信度（0.0-1.0）
    pub person_id: u64,                 // 关联的人员 ID
    pub timestamp_us: u64,              // 时间戳
}

/// 手势分类器
pub struct GestureClassifier {
    config: GestureConfig,
    templates: Vec<GestureTemplate>,
}
```

### 3.2 核心算法流程

#### 3.2.1 模板注册

```
add_template(template):
    1. 验证模板名称非空
    2. 验证特征维度匹配 config.feature_dim
    3. 验证序列长度 >= min_sequence_len
    4. 添加到 templates 向量
```

#### 3.2.2 DTW 距离计算

```
dtw_distance(seq_a: [n][d], seq_b: [m][d], band_width: usize) -> f64:
    1. 初始化成本矩阵（仅保留 2 行以节省内存）
    2. 对每个 i in 1..=n:
       - 计算 Sakoe-Chiba 约束范围 [j_start, j_end]
       - 对每个 j 在约束范围内：
         cost = euclidean_distance(seq_a[i-1], seq_b[j-1])
         curr[j] = cost + min(prev[j], curr[j-1], prev[j-1])
    3. 返回 prev[m]
```

#### 3.2.3 手势分类

```
classify(sequence, person_id, timestamp_us):
    1. 验证模板库非空
    2. 验证序列长度和特征维度
    3. 对每个模板计算 DTW 距离
    4. 记录最佳和次佳匹配距离
    5. 判断是否识别：best_distance <= max_distance
    6. 计算置信度：
       - 如果次佳距离有效：confidence = 1 - best/second
       - 否则：confidence = 1 - best/max_distance
    7. 返回 GestureResult
```

### 3.3 数学原理

#### 3.3.1 欧氏距离

```
d(a, b) = sqrt(Σ(a_i - b_i)^2)
```

#### 3.3.2 DTW 递推公式

```
D[i,j] = d(a_i, b_j) + min(D[i-1,j], D[i,j-1], D[i-1,j-1])

其中 d(a_i, b_j) 是第 i 帧和第 j 帧的欧氏距离
```

#### 3.3.3 Sakoe-Chiba 约束

```
|i - j| <= band_width

这限制了 warping 路径偏离对角线的程度
```

#### 3.3.4 置信度计算

```
if recognized and second_best > 1e-10:
    confidence = (1 - best/second_best).clamp(0, 1)
elif recognized:
    confidence = (1 - best/max_distance).clamp(0, 1)
else:
    confidence = 0
```

### 3.4 内存优化

DTW 算法使用**滚动数组**优化，仅需 O(m) 内存而非 O(n×m)：

```rust
let mut prev = vec![f64::INFINITY; m + 1];
let mut curr = vec![f64::INFINITY; m + 1];
// ... 计算后交换 ...
std::mem::swap(&mut prev, &mut curr);
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块内调用关系

```
GestureClassifier::new(config)
    └── 初始化空模板库

GestureClassifier::add_template(template)
    └── 验证并添加模板

GestureClassifier::classify(sequence, person_id, timestamp)
    ├── 输入验证
    ├── 对每个模板：
    │   └── dtw_distance(seq, template_seq, band_width)
    │       └── euclidean_distance(frame_a, frame_b)
    └── 计算置信度，返回结果
```

### 4.2 外部调用方

| 调用方 | 用途 |
|--------|------|
| `temporal_gesture.rs` | 扩展实现，使用 midstreamer-temporal-compare crate |
| 上层应用 | 手势控制智能家居设备 |

### 4.3 关键代码行号

| 功能 | 行号范围 |
|------|----------|
| GestureError 定义 | 26-44 |
| GestureType 定义 | 51-79 |
| GestureTemplate | 81-92 |
| GestureResult | 94-111 |
| GestureConfig | 117-139 |
| GestureClassifier | 145-278 |
| dtw_distance | 288-328 |
| euclidean_distance | 331-337 |
| 单元测试 | 343-579 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```toml
[dependencies]
thiserror = "1.0"
```

### 5.2 模块依赖

```rust
// 被 temporal_gesture.rs 使用：
use super::gesture::{GestureConfig, GestureError, GestureResult, GestureTemplate};
```

### 5.3 无外部 crate 依赖

该模块是纯算法实现，不依赖 ndarray 或其他数学库，使用标准库的向量操作。

### 5.4 配置参数来源

| 参数 | 默认值 | 说明 |
|------|--------|------|
| feature_dim | 8 | 与 field_model 的 n_modes 相关 |
| min_sequence_len | 10 | 约 500ms @ 20Hz |
| max_distance | 50.0 | 经验阈值 |
| band_width | 5 | 允许 25% 的时间伸缩 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 模板不足 | 无法分类 | 返回 NoTemplates 错误 |
| 序列过短 | 信息不足 | min_sequence_len 检查 |
| 维度不匹配 | 运行时错误 | 输入验证 |
| 计算复杂度高 | 实时性差 | O(n×m) 复杂度，需控制序列长度 |
| 相似手势混淆 | 误识别 | 双距离置信度机制 |

### 6.2 边界条件

1. **最小序列长度**：10 帧（约 500ms @ 20Hz）
2. **DTW 带宽**：5（限制 warping 程度）
3. **最大距离阈值**：50.0（可配置）
4. **特征维度**：默认 8，必须与模板一致
5. **模板数量**：无硬性限制（内存限制）

### 6.3 性能特征

```
时间复杂度：O(T × N × M × D)
- T: 模板数量
- N: 输入序列长度
- M: 模板序列长度
- D: 特征维度

空间复杂度：O(M)（滚动数组优化）
```

### 6.4 改进建议

#### 6.4.1 算法优化

```rust
// 当前：线性搜索所有模板
for template in &self.templates {
    let dist = dtw_distance(seq, &template.sequence, band_width);
}

// 建议：使用 KD-Tree 或 HNSW 索引加速
// 或使用 LSH（局部敏感哈希）进行近似最近邻搜索
```

#### 6.4.2 功能增强

1. **在线学习**：支持用户自定义手势模板录制
2. **手势分割**：自动检测手势起始/结束点
3. **多手势连续识别**：支持手势序列（如"画圈后推"）
4. **自适应阈值**：根据噪声水平动态调整 max_distance
5. **多尺度 DTW**：处理不同速度范围的手势

#### 6.4.3 代码改进

1. **并行模板匹配**：使用 rayon 并行计算多模板距离
2. **提前终止**：当当前距离已超过最佳距离时提前退出
3. **模板压缩**：使用 PCA 降维减少特征维度
4. **缓存机制**：缓存常用序列的 DTW 结果

### 6.5 与 temporal_gesture.rs 的关系

`temporal_gesture.rs` 是本模块的增强版本：

| 特性 | gesture.rs | temporal_gesture.rs |
|------|------------|---------------------|
| 算法 | 纯 DTW | DTW/LCS/Edit Distance |
| 缓存 | 无 | 有（midstreamer-temporal-compare） |
| 依赖 | 无 | midstreamer-temporal-compare |
| 性能 | 基础 | 优化 |

建议：新项目直接使用 `temporal_gesture.rs`，`gesture.rs` 作为 fallback 或无外部依赖场景使用。

### 6.6 测试覆盖

当前测试覆盖：
- ✅ 分类器创建
- ✅ 模板添加（正常/空名/错误维度/过短）
- ✅ 无模板分类错误
- ✅ 精确匹配
- ✅ 多模板选择最佳
- ✅ 高距离拒绝
- ✅ DTW 基础功能
- ✅ 时间 warping 处理
- ✅ 欧氏距离计算
- ✅ 手势类型名称

建议增加：
- 大规模模板库性能测试
- 噪声鲁棒性测试
- 实时性基准测试

---

## 7. 相关文档与参考

### 7.1 代码内引用

- ADR-030 Tier 6: Invisible Interaction Layer
- Sakoe & Chiba (1978): DTW 算法原始论文

### 7.2 相关文件

- `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/temporal_gesture.rs`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/mod.rs`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/field_model.rs`（提供扰动输入）

### 7.3 参考文献

1. Sakoe, H., & Chiba, S. (1978). Dynamic programming algorithm optimization for spoken word recognition. IEEE TASSP.
2. Salvador, S., & Chan, P. (2007). Toward accurate dynamic time warping in linear time and space. Intelligent Data Analysis.

---

*文档生成时间：2026-04-05*
*研究范围：gesture.rs (579 行)*
