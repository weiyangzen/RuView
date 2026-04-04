# fingerprint_matcher.rs 深度研究文档

## 场景与职责

`FingerprintMatcher` 是 WiFi DensePose 信号智能管道的第七阶段（Stage 7），负责基于余弦相似度进行姿势指纹匹配。通过存储已知姿势（站立、坐下、行走、空）的参考 BSSID 幅度模式，将新的观测分类为最接近的已知姿势。

### 应用场景

- **姿势识别**：识别目标人物当前的身体姿势
- **存在检测**：区分"空房间"和"有人"
- **行为分析**：跟踪姿势变化（站立→坐下→行走）
- **参考模板管理**：动态学习并更新姿势模板

### 设计约束

- 使用余弦相似度进行模式匹配
- 支持运行时添加新的参考模板
- 提供默认模板生成（基于基线信号）
- 预留升级到 `ModernHopfield` 网络的接口

## 功能点目的

1. **模板存储**：存储带标签的参考幅度模式
2. **余弦相似度匹配**：将观测与存储模板进行比对
3. **姿势分类**：返回最佳匹配的姿势类别和置信度
4. **默认模板生成**：从基线信号生成启发式模板

## 具体技术实现

### 核心数据结构

```rust
/// 存储的姿势指纹模板
#[derive(Debug, Clone)]
struct PostureTemplate {
    pattern: Vec<f32>,           // 归一化参考幅度模式
    label: PostureClass,         // 姿势标签
}

pub struct FingerprintMatcher {
    templates: Vec<PostureTemplate>,  // 存储的参考模板
    confidence_threshold: f32,        // 最小余弦相似度阈值
    n_bssids: usize,                  // 期望维度（BSSID 槽位数）
}

/// 匹配结果
#[derive(Debug, Clone)]
pub struct MatchResult {
    pub posture: Option<PostureClass>,  // 匹配的姿势（无匹配为 None）
    pub confidence: f32,                 // 最佳匹配的余弦相似度
    pub matched: bool,                   // 是否找到超过阈值的匹配
}
```

### 姿势类别（来自 domain/result.rs）

```rust
pub enum PostureClass {
    Empty,       // 房间空
    Standing,    // 站立
    Sitting,     // 坐下
    LyingDown,   // 躺下
    Walking,     // 行走
    Unknown,     // 未知（置信度不足）
}
```

### 关键算法流程

**1. 模板存储（store_pattern）**

```rust
pub fn store_pattern(
    &mut self,
    pattern: Vec<f32>,
    label: PostureClass,
) -> Result<(), String>
```

- 验证模式维度与 `n_bssids` 匹配
- 将模板添加到内部存储

**2. 分类（classify）**

```rust
pub fn classify(&self, observation: &[f32]) -> Option<(PostureClass, f32)>
```

算法步骤：
1. 检查是否有存储模板
2. 验证观测维度
3. 对每个模板计算余弦相似度
4. 找到最佳匹配
5. 如果相似度 ≥ 阈值，返回（姿势，相似度）
6. 否则返回 None

**3. 余弦相似度计算**

```rust
fn cosine_similarity(a: &[f32], b: &[f32]) -> f32
```

计算公式：
```
similarity = (A · B) / (||A|| * ||B||)

where:
  A · B = Σ(a_i * b_i)           // 点积
  ||A|| = sqrt(Σ(a_i^2))        // L2 范数
```

实现特点：
- 处理零向量（返回 0.0）
- 处理维度不匹配（取最小长度）

**4. 默认模板生成（generate_defaults）**

```rust
pub fn generate_defaults(&mut self, baseline: &[f32])
```

生成三种默认模板：

| 模板 | 生成方式 | 物理意义 |
|------|----------|----------|
| Empty | `baseline * 0.1` | 极低幅度（仅背景噪声） |
| Standing | `baseline * 1.3`（每第3个BSSID） | 部分BSSID受显著影响 |
| Sitting | `baseline * 1.2`（偶数）或 `* 0.9`（奇数） | 不同的影响模式 |

### 辅助方法

```rust
pub fn match_posture(&self, observation: &[f32]) -> MatchResult;
pub fn num_patterns(&self) -> usize;
pub fn clear(&mut self);
pub fn set_confidence_threshold(&mut self, threshold: f32);
```

## 关键代码路径与文件引用

### 文件内关键路径

| 行号 | 代码 | 说明 |
|------|------|------|
| 11 | `use crate::domain::result::PostureClass;` | 导入姿势类别枚举 |
| 14-20 | `PostureTemplate` 结构体 | 内部模板存储结构 |
| 23-30 | `FingerprintMatcher` 结构体 | 主结构体定义 |
| 38-44 | `new()` 构造函数 | 创建匹配器实例 |
| 51-65 | `store_pattern()` | 存储参考模板 |
| 72-92 | `classify()` | 分类主方法 |
| 95-109 | `match_posture()` | 返回结构化结果 |
| 112-139 | `generate_defaults()` | 生成默认模板 |
| 170-192 | `cosine_similarity()` | 余弦相似度计算 |
| 158-167 | `MatchResult` 结构体 | 匹配结果类型 |

### 调用关系

**被调用方：**
- `orchestrator.rs` (Stage 8):
  - 行 145: `self.fingerprint.generate_defaults(&amps_f32);` - 初始化默认模板
  - 行 191-193: `self.fingerprint.classify(&amps_f32)` - 姿势分类
  - 行 266: `self.fingerprint.store_pattern()` - 存储指纹（公共 API）

**依赖类型（来自 domain/result.rs）：**
- `PostureClass` 枚举（行 11）

## 依赖与外部交互

### 内部依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `domain::result::PostureClass` | 枚举 | 姿势类别定义 |
| `pipeline/mod.rs` | 模块 | 通过 `pub mod fingerprint_matcher` 暴露 |

### 外部 crate 依赖

- 纯 Rust 标准库实现
- 无外部数学库依赖

### 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| confidence_threshold | 0.5 | 最小匹配相似度 |
| n_bssids | 构造时指定 | 模式维度 |

### 复杂度分析

- **时间复杂度**: O(m * n) 每次分类，其中 m=模板数，n=BSSID 数
- **空间复杂度**: O(m * n) 用于存储模板

## 风险、边界与改进建议

### 已知风险

1. **模板质量依赖**：
   - 默认模板为启发式生成，可能不适用于所有环境
   - 需要实际校准才能达到最佳性能

2. **维度敏感性**：
   - 严格要求观测维度与模板匹配
   - BSSID 数量变化会导致匹配失败

3. **线性假设**：
   - 余弦相似度假设线性关系
   - 实际 WiFi 信号可能存在非线性效应

### 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 无存储模板 | 返回 None |
| 维度不匹配 | 返回 None（classify）或 Err（store_pattern）|
| 零向量输入 | 余弦相似度 = 0.0 |
| 相似度 < 阈值 | 返回 None |

### 测试覆盖

测试文件位置：本文件底部 `#[cfg(test)]` 模块（行 194-288）

| 测试用例 | 目的 |
|----------|------|
| `empty_matcher_returns_none` | 验证空匹配器行为 |
| `wrong_dimension_returns_none` | 验证维度检查 |
| `store_and_recall` | 验证存储和召回 |
| `wrong_dim_store_rejected` | 验证存储维度验证 |
| `clear_removes_all` | 验证清除功能 |
| `cosine_similarity_identical` | 验证相同向量相似度=1.0 |
| `cosine_similarity_orthogonal` | 验证正交向量相似度=0.0 |
| `match_posture_result` | 验证结构化结果 |
| `generate_defaults_creates_templates` | 验证默认模板生成 |

### 改进建议

1. **算法升级（注释中已提及）**：
   - 实现 `ModernHopfield` 联想记忆网络
   - Hopfield 网络可存储更多模式且容错性更强
   - 支持部分输入的完整模式恢复

2. **模板学习**：
   - 实现在线模板学习（增量更新）
   - 添加模板老化机制（遗忘旧模板）
   - 实现聚类自动发现新姿势

3. **特征增强**：
   - 使用不仅仅是幅度，还包括方差、相关性特征
   - 添加时序特征（姿势转换模式）
   - 实现多尺度特征融合

4. **鲁棒性改进**：
   - 实现维度无关的匹配（使用插值或 PCA）
   - 添加对缺失 BSSID 的容错处理
   - 实现集成匹配（多个弱分类器投票）

5. **置信度校准**：
   - 使用 Platt Scaling 校准置信度分数
   - 添加不确定性估计
   - 实现拒绝选项（当所有匹配都不确定时返回 Unknown）

### 与架构文档的对应

本模块对应 ADR-022 Phase 2 中的 Stage 7:
> "BSSID fingerprint matching via cosine similarity" - 存储已知姿势的参考 BSSID 幅度模式，通过检索最近存储模板分类新观测

注释明确说明未来升级路径：
> "When `ruvector-nervous-system` becomes available, the inner store can be replaced with `ModernHopfield` for richer associative memory."
