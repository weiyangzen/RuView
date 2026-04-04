# temporal_gesture.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/temporal_gesture.rs`
- **大小**: 17,584 bytes
- **所属模块**: `ruvsense` - RuvSense Sensing-First RF Mode
- **ADR参考**: ADR-032a Section 6.4, ADR-030 Tier 6

---

## 1. 场景与职责

### 1.1 核心定位
`temporal_gesture.rs` 是 **ADR-032a** 中定义的增强型手势分类器，基于 `midstreamer-temporal-compare` crate 提供优化的时序比较算法。它扩展了基础 `gesture.rs` 中的 DTW 分类器，增加了缓存机制、多算法支持和模式检测能力。

### 1.2 设计目标
- **性能优化**: 通过结果缓存避免重复计算
- **算法多样性**: 支持 DTW、LCS、Edit Distance 三种匹配算法
- **精度提升**: 利用外部优化 crate 的成熟实现
- **向后兼容**: 保持与 `gesture.rs` 相同的接口语义

### 1.3 应用场景
- **Invisible Interaction Layer**: 通过墙壁和黑暗环境的隔空手势控制
- **实时手势识别**: 20Hz 感知管道中的低延迟分类
- **多手势库**: 支持用户自定义手势模板
- **鲁棒匹配**: 对速度变化和时间扭曲具有适应性

### 1.4 架构位置
```
RuvSense Gesture Pipeline:
1. Pose Tracking (pose_tracker.rs) 
   └── 提供稳定的单人姿态序列
2. Base Gesture (gesture.rs)
   └── 基础 DTW 分类器 (纯 Rust 实现)
3. Temporal Gesture (temporal_gesture.rs) <-- 本文件
   └── 增强型分类器 (midstreamer-temporal-compare 集成)
```

---

## 2. 功能点目的

### 2.1 功能对比

| 特性 | gesture.rs (基础) | temporal_gesture.rs (增强) |
|-----|------------------|---------------------------|
| 算法 | DTW  only | DTW, LCS, Edit Distance |
| 缓存 | 无 | LRU 缓存 (256 条目) |
| 序列表示 | Vec<Vec<f64>> | midstreamer::Sequence<i64> |
| 性能 | 基础 | 缓存加速 |
| 依赖 | 纯 Rust | midstreamer-temporal-compare |
| 适用场景 | 嵌入式/受限环境 | 标准部署 |

### 2.2 核心功能模块

| 模块 | 目的 |
|-----|------|
| `GestureAlgorithm` | 算法选择枚举 (DTW/LCS/EditDistance) |
| `TemporalGestureConfig` | 增强配置 (缓存、算法、距离阈值) |
| `TemporalGestureClassifier` | 主分类器结构体 |
| `to_sequence` | f64 向量到 i64 序列的量化转换 |

### 2.3 算法选择指南

| 算法 | 最佳场景 | 特点 |
|-----|---------|------|
| **DTW** | 连续运动手势 (wave, circle) | 处理时间扭曲，经典选择 |
| **LCS** | 稀疏离散手势 | 忽略噪声帧，关注关键动作 |
| **EditDistance** | 阶段性手势 (push, beckon) | 对离散阶段敏感 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 算法选择枚举
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum GestureAlgorithm {
    Dtw,           // Dynamic Time Warping
    Lcs,           // Longest Common Subsequence
    EditDistance,  // Levenshtein-like edit distance
}

impl GestureAlgorithm {
    pub fn to_comparison_algorithm(&self) -> ComparisonAlgorithm {
        match self {
            GestureAlgorithm::Dtw => ComparisonAlgorithm::DTW,
            GestureAlgorithm::Lcs => ComparisonAlgorithm::LCS,
            GestureAlgorithm::EditDistance => ComparisonAlgorithm::EditDistance,
        }
    }
}
```

#### 3.1.2 增强配置结构
```rust
#[derive(Debug, Clone)]
pub struct TemporalGestureConfig {
    pub base: GestureConfig,           // 基础配置 (feature_dim, min_sequence_len)
    pub algorithm: GestureAlgorithm,   // 主算法选择
    pub enable_cache: bool,            // 缓存开关
    pub cache_capacity: usize,         // 缓存容量 (默认 256)
    pub max_distance: f64,             // 匹配阈值 (默认 50.0)
    pub max_sequence_length: usize,    // 最大序列长度 (默认 1024)
}

impl Default for TemporalGestureConfig {
    fn default() -> Self {
        Self {
            base: GestureConfig::default(),
            algorithm: GestureAlgorithm::Dtw,
            enable_cache: true,
            cache_capacity: 256,
            max_distance: 50.0,
            max_sequence_length: 1024,
        }
    }
}
```

#### 3.1.3 分类器结构
```rust
pub struct TemporalGestureClassifier {
    config: TemporalGestureConfig,
    templates: Vec<GestureTemplate>,           // 原始模板
    template_sequences: Vec<Sequence<i64>>,    // 预转换的 midstreamer 序列
    comparator: TemporalComparator<i64>,       // 外部比较器实例
}
```

### 3.2 核心算法实现

#### 3.2.1 序列量化转换
```rust
fn to_sequence(frames: &[Vec<f64>]) -> Sequence<i64> {
    let mut seq = Sequence::new();
    for (i, frame) in frames.iter().enumerate() {
        // 计算每帧的 L2 范数
        let norm = frame.iter().map(|x| x * x).sum::<f64>().sqrt();
        // 量化为 i64 (乘以 1000 保留 3 位小数精度)
        let quantized = (norm * 1000.0) as i64;
        seq.push(quantized, i as u64);
    }
    seq
}
```

**量化策略分析**:
- 将多维特征压缩为标量范数
- 保留 3 位小数精度 (×1000)
- 使用 i64 确保足够动态范围
- 时间戳使用帧索引 (i as u64)

#### 3.2.2 模板注册流程
```rust
pub fn add_template(&mut self, template: GestureTemplate) -> Result<(), GestureError> {
    // 1. 验证模板名称
    if template.name.is_empty() {
        return Err(GestureError::InvalidTemplateName(...));
    }
    
    // 2. 验证特征维度
    if template.feature_dim != self.config.base.feature_dim {
        return Err(GestureError::DimensionMismatch { ... });
    }
    
    // 3. 验证序列长度
    if template.sequence.len() < self.config.base.min_sequence_len {
        return Err(GestureError::SequenceTooShort { ... });
    }
    
    // 4. 转换为 midstreamer 序列并存储
    let seq = Self::to_sequence(&template.sequence);
    self.template_sequences.push(seq);
    self.templates.push(template);
    Ok(())
}
```

#### 3.2.3 分类主流程
```rust
pub fn classify(&self, sequence: &[Vec<f64>], person_id: u64, timestamp_us: u64) 
    -> Result<GestureResult, GestureError> 
{
    // 1. 前置检查
    if self.templates.is_empty() { return Err(GestureError::NoTemplates); }
    if sequence.len() < self.config.base.min_sequence_len { ... }
    
    // 2. 转换查询序列
    let query_seq = Self::to_sequence(sequence);
    let algo = self.config.algorithm.to_comparison_algorithm();
    
    // 3. 与所有模板比较
    let mut best_distance = f64::INFINITY;
    let mut second_best = f64::INFINITY;
    let mut best_idx: Option<usize> = None;
    
    for (idx, template_seq) in self.template_sequences.iter().enumerate() {
        let result = self.comparator.compare(&query_seq, template_seq, algo);
        let distance = match result {
            Ok(cr) => cr.distance,
            Err(_) => f64::INFINITY,
        };
        
        // 维护最佳和次佳匹配
        if distance < best_distance {
            second_best = best_distance;
            best_distance = distance;
            best_idx = Some(idx);
        } else if distance < second_best {
            second_best = distance;
        }
    }
    
    // 4. 判断是否识别
    let recognized = best_distance <= self.config.max_distance;
    
    // 5. 计算置信度 (基于最佳 vs 次佳的 margin)
    let confidence = if recognized && second_best.is_finite() && second_best > 1e-10 {
        (1.0 - best_distance / second_best).clamp(0.0, 1.0)
    } else if recognized {
        (1.0 - best_distance / self.config.max_distance).clamp(0.0, 1.0)
    } else {
        0.0
    };
    
    // 6. 构造结果
    Ok(GestureResult { recognized, gesture_type, template_name, 
                       distance: best_distance, confidence, person_id, timestamp_us })
}
```

### 3.3 缓存机制

```rust
pub fn cache_stats(&self) -> midstreamer_temporal_compare::CacheStats {
    self.comparator.cache_stats()
}
```

缓存统计信息:
- `hits`: 缓存命中次数
- `misses`: 缓存未命中次数
- 命中率 = hits / (hits + misses)

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图

```
temporal_gesture.rs
├── gesture.rs (GestureConfig, GestureError, GestureResult, GestureTemplate, GestureType)
├── midstreamer_temporal_compare (外部 crate)
│   ├── ComparisonAlgorithm
│   ├── Sequence<i64>
│   ├── TemporalComparator<i64>
│   └── CacheStats
└── std (标准库)
```

### 4.2 类型复用 (来自 gesture.rs)

| 类型 | 来源 | 用途 |
|-----|------|------|
| `GestureConfig` | gesture.rs | 基础配置嵌套 |
| `GestureError` | gesture.rs | 错误类型统一 |
| `GestureResult` | gesture.rs | 分类结果结构 |
| `GestureTemplate` | gesture.rs | 模板定义 |
| `GestureType` | gesture.rs | 手势类别枚举 |

### 4.3 测试覆盖

| 测试函数 | 目的 |
|---------|------|
| `test_temporal_classifier_creation` | 构造器验证 |
| `test_temporal_add_template` | 模板注册 |
| `test_temporal_add_template_empty_name` | 名称验证错误 |
| `test_temporal_add_template_wrong_dim` | 维度验证错误 |
| `test_temporal_classify_no_templates` | 无模板错误 |
| `test_temporal_classify_too_short` | 序列过短错误 |
| `test_temporal_classify_exact_match` | 精确匹配 |
| `test_temporal_classify_best_of_two` | 多模板选择 |
| `test_temporal_algorithm_selection` | 算法枚举映射 |
| `test_temporal_lcs_algorithm` | LCS 算法验证 |
| `test_temporal_edit_distance_algorithm` | EditDistance 验证 |
| `test_temporal_default_config` | 默认配置值 |
| `test_temporal_cache_stats` | 缓存统计 |
| `test_to_sequence_conversion` | 序列转换 |
| `test_debug_impl` | Debug 格式化 |

**总计**: 15 个单元测试

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```rust
use super::gesture::{GestureConfig, GestureError, GestureResult, GestureTemplate};
```

### 5.2 外部 Crate 依赖

```rust
use midstreamer_temporal_compare::{
    ComparisonAlgorithm, Sequence, TemporalComparator,
};
```

**midstreamer-temporal-compare 功能**:
- 优化的 DTW 实现 (可能使用 SIMD)
- LCS (最长公共子序列) 算法
- Edit Distance 计算
- 内置 LRU 缓存
- 通用序列类型支持

### 5.3 调用方

1. **RuvSensePipeline** (`mod.rs`): 通过 `temporal_gesture` 模块公开
2. **应用层**: 手势控制界面、智能家居触发器

### 5.4 与 gesture.rs 的关系

```
┌─────────────────────────────────────────────────────────┐
│                    应用层调用                            │
└──────────────────┬──────────────────────────────────────┘
                   │
         ┌─────────┴──────────┐
         │                    │
         ▼                    ▼
┌─────────────────┐   ┌──────────────────────┐
│   gesture.rs    │   │ temporal_gesture.rs  │
│   (基础 DTW)     │   │ (增强多算法)          │
│                 │   │                      │
│ • 纯 Rust       │   │ • midstreamer 集成   │
│ • 无外部依赖    │   │ • 缓存支持           │
│ • 嵌入式友好    │   │ • 算法选择           │
└─────────────────┘   └──────────────────────┘
         │                    │
         └─────────┬──────────┘
                   ▼
         ┌─────────────────┐
         │  GestureResult  │
         │  (统一输出)      │
         └─────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 量化精度损失
**问题**: L2 范数量化到 i64 可能丢失细节
```rust
let quantized = (norm * 1000.0) as i64;  // 截断小数
```
**影响**: 微弱手势变化可能被忽略
**缓解**: 当前 ×1000 因子对典型 CSI 扰动足够

#### 6.1.2 外部 Crate 依赖
**问题**: 依赖 `midstreamer-temporal-compare` 的可用性
**风险**: 
- 版本不兼容
- 编译目标不支持
- 许可证冲突
**缓解**: `gesture.rs` 提供纯 Rust 回退方案

#### 6.1.3 缓存内存占用
**问题**: 每个模板-查询对缓存结果
**默认容量**: 256 条目
**估算内存**: 256 × (seq_hash + distance) ≈ 几 KB

### 6.2 边界条件

| 边界 | 行为 | 测试覆盖 |
|-----|------|---------|
| 空序列 | SequenceTooShort 错误 | ✅ |
| 空模板名 | InvalidTemplateName 错误 | ✅ |
| 维度不匹配 | DimensionMismatch 错误 | ✅ |
| 无模板 | NoTemplates 错误 | ✅ |
| 比较器错误 | 返回 INFINITY 距离 | ✅ |
| 零次最佳距离 | 使用 max_distance 计算置信度 | ✅ |

### 6.3 改进建议

#### 6.3.1 短期优化
1. **自适应量化因子**: 根据输入范围动态调整
   ```rust
   let scale = estimate_dynamic_scale(frames);
   ```
2. **多特征序列**: 保留更多特征维度 (当前仅 L2 范数)
3. **置信度阈值**: 添加可配置的置信度截止

#### 6.3.2 中期增强
1. **模板聚类**: 相似模板自动合并
2. **在线学习**: 用户反馈驱动的模板更新
3. **多尺度匹配**: 不同时间分辨率的同时比较

#### 6.3.3 长期架构
1. **神经网络分类器**: 与基于模板的方法混合
2. **实时自适应**: 根据环境噪声调整阈值
3. **跨模态融合**: 结合姿态关键点进行手势验证

### 6.4 性能特征

| 操作 | 时间复杂度 | 典型耗时 | 备注 |
|-----|-----------|---------|------|
| add_template | O(n) | < 1ms | n = 序列长度 |
| classify (无缓存) | O(m × n × k) | 1-10ms | m=模板数, n=查询长, k=模板长 |
| classify (有缓存) | O(1) | < 100μs | 缓存命中时 |
| to_sequence | O(n × d) | < 500μs | d = feature_dim |

**20Hz 目标**: 单帧分类 < 50ms，支持 10+ 模板

### 6.5 与 gesture.rs 的选择建议

| 场景 | 推荐 | 理由 |
|-----|------|------|
| 嵌入式/资源受限 | gesture.rs | 无外部依赖，代码可控 |
| 标准部署 | temporal_gesture.rs | 性能更好，功能更丰富 |
| 需要 LCS/EditDistance | temporal_gesture.rs | 基础版仅支持 DTW |
| 高吞吐量 | temporal_gesture.rs | 缓存加速 |
| 安全关键 | gesture.rs | 纯 Rust，审计友好 |

---

## 7. 参考文档

- ADR-032a: Midstreamer Integration
- ADR-030 Tier 6: Invisible Interaction Layer
- Sakoe & Chiba (1978): "Dynamic programming algorithm optimization for spoken word recognition"
- midstreamer-temporal-compare crate documentation
