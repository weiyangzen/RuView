# field_model.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位

`field_model.rs` 是 RuvSense 系统的核心信号处理模块，实现**持久化电磁场世界模型**（Persistent Electromagnetic World Model）。该模块负责：

- **环境基线学习**：在无人状态下学习房间电磁环境的本征结构
- **人体扰动提取**：从 CSI 观测中分离环境漂移与人体引起的结构化扰动
- **房间占用估计**：基于特征值分析估计房间内人数
- **校准生命周期管理**：维护校准状态（新鲜/陈旧/过期）

### 1.2 技术背景

该模块基于**电磁场本征模态理论**：房间的电磁环境可以用一组正交的本征模态（eigenmodes）描述。当房间空置时，系统通过 SVD 分解学习这些模态；当有人进入时，其身体作为散射体会产生与模态正交的扰动信号。

### 1.3 应用场景

- **穿墙感知**：通过 WiFi CSI 信号检测墙壁后的人体存在
- **隐私保护监控**：无需摄像头即可感知房间内活动
- **多目标跟踪**：为后续的姿态估计和人员跟踪提供纯净的扰动信号

---

## 2. 功能点目的

### 2.1 核心功能列表

| 功能 | 目的 | 技术方法 |
|------|------|----------|
| 在线统计累积 | 无人状态下学习 CSI 基线 | Welford 在线算法 |
| 环境模态提取 | 识别房间电磁本征结构 | SVD/特征值分解 |
| 人体扰动提取 | 分离人体信号与环境漂移 | 投影到环境模态的正交补空间 |
| 占用估计 | 估计房间内人数 | Marcenko-Pastur 阈值 |
| 校准管理 | 确保模型时效性 | 时间戳+状态机 |

### 2.2 关键设计决策

1. **Welford 在线算法**：避免存储所有校准帧，内存复杂度 O(1)
2. **对角回退机制**：当 BLAS 不可用时使用对角近似
3. **Marcenko-Pastur 阈值**：区分信号特征值与噪声特征值
4. **Bessel 校正**：使用样本协方差而非总体协方差

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// 场模型配置
pub struct FieldModelConfig {
    pub n_links: usize,              // 网格链路数（默认 6）
    pub n_subcarriers: usize,        // 每链路子载波数（默认 56）
    pub n_modes: usize,              // 保留的环境模态数（默认 3，最大 5）
    pub min_calibration_frames: usize, // 最小校准帧数（默认 12000 = 10分钟@20Hz）
    pub baseline_expiry_s: f64,      // 基线过期时间（默认 86400s = 24小时）
}

/// Welford 在线统计
pub struct WelfordStats {
    pub count: u64,      // 观测计数
    pub mean: f64,       // 运行均值
    pub m2: f64,         // 平方偏差累积（用于计算方差）
}

/// 场正规模态（校准结果）
pub struct FieldNormalMode {
    pub baseline: Vec<Vec<f64>>,           // 每链路基线均值 [n_links][n_subcarriers]
    pub environmental_modes: Vec<Vec<f64>>, // 环境模态 [n_modes][n_subcarriers]
    pub mode_energies: Vec<f64>,           // 模态能量（特征值）
    pub variance_explained: f64,           // 保留模态解释的方差比例
    pub calibrated_at_us: u64,             // 校准时间戳
    pub geometry_hash: u64,                // 网格几何哈希
    pub baseline_eigenvalue_count: usize,  // 基线特征值计数（用于占用估计）
}

/// 人体扰动提取结果
pub struct BodyPerturbation {
    pub residuals: Vec<Vec<f64>>,      // 每链路残差 [n_links][n_subcarriers]
    pub energies: Vec<f64>,            // 每链路扰动能量（L2范数）
    pub total_energy: f64,             // 总扰动能量
    pub environmental_projections: Vec<f64>, // 环境投影幅度
}
```

### 3.2 核心算法流程

#### 3.2.1 校准阶段（Calibration）

```
feed_calibration(observations: [n_links][n_subcarriers]):
    1. 验证维度匹配
    2. 更新每链路的 LinkBaselineStats（Welford 更新）
    3. 累积外积和到 covariance_sum（用于后续 SVD）
    4. 增加 covariance_count

finalize_calibration(timestamp_us, geometry_hash):
    1. 检查最小帧数要求
    2. 收集每链路基线均值
    3. 计算中心协方差矩阵：
       cov = sum_xx / (N * n_links) - mean * mean^T
       cov *= N / (N - 1)  // Bessel 校正
    4. 特征值分解（或回退到对角近似）
    5. 提取前 n_modes 个特征向量作为环境模态
    6. 计算 Marcenko-Pastur 阈值，统计基线特征值数
    7. 计算方差解释比例
    8. 返回 FieldNormalMode
```

#### 3.2.2 人体扰动提取

```
extract_perturbation(observations: [n_links][n_subcarriers]):
    1. 验证已校准且维度匹配
    2. 对每个链路：
       a. 减去基线：residual = obs - baseline
       b. 投影到每个环境模态：proj = dot(residual, mode)
       c. 从残差中减去投影：residual -= proj * mode
       d. 计算残差 L2 范数作为能量
    3. 汇总总能量和投影幅度
    4. 返回 BodyPerturbation
```

#### 3.2.3 占用估计（Occupancy Estimation）

```
estimate_occupancy(recent_frames: [n_frames][n_subcarriers]):
    1. 检查特征值功能是否启用
    2. 计算滑动窗口的均值和协方差
    3. 特征值分解
    4. 估计噪声方差（底部一半正特征值的中位数）
    5. 计算 Marcenko-Pastur 阈值：
       MP_threshold = noise_var * (1 + sqrt(p/n))^2
    6. 统计超过阈值的特征值数（significant）
    7. 占用人数 = significant - baseline_eigenvalue_count
    8. 返回 min(occupancy, 10)
```

### 3.3 数学原理

#### 3.3.1 Welford 在线算法

```
更新：
    count += 1
    delta = value - mean
    mean += delta / count
    delta2 = value - mean
    m2 += delta * delta2

方差：
    variance = m2 / count          // 总体方差
    sample_variance = m2 / (count - 1)  // 样本方差
```

#### 3.3.2 Marcenko-Pastur 分布

用于区分信号特征值与噪声特征值：

```
λ_max / λ_min = (1 ± √(p/n))^2

其中：
- p = 维度（子载波数）
- n = 样本数（帧数 × 链路数）

阈值 = noise_variance × (1 + √(p/n))^2
```

### 3.4 条件编译

模块使用 `eigenvalue` feature flag 控制 BLAS 依赖：

```rust
#[cfg(feature = "eigenvalue")]
// 使用 ndarray_linalg 进行特征值分解

#[cfg(not(feature = "eigenvalue"))]
// 回退到对角近似（无需 BLAS）
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块内调用关系

```
FieldModel::new()
    └── 验证配置，初始化 link_stats

FieldModel::feed_calibration()
    └── LinkBaselineStats::update()
        └── WelfordStats::update()

FieldModel::finalize_calibration()
    ├── diagonal_fallback() 或
    └── covariance.eigh() [eigenvalue feature]
        └── 排序特征值/特征向量

FieldModel::extract_perturbation()
    └── 逐链路投影消除

FieldModel::estimate_occupancy()
    └── 滑动窗口协方差 + 特征值分解
```

### 4.2 外部调用方

| 调用方 | 用途 |
|--------|------|
| `adversarial.rs` | 使用 perturbation energy 进行多链路一致性检查 |
| `longitudinal.rs` | 导入 `WelfordStats` 用于个人基线统计 |
| `pose_tracker.rs` | 可能使用 BodyPerturbation 进行姿态估计 |

### 4.3 关键代码行号

| 功能 | 行号范围 |
|------|----------|
| WelfordStats 实现 | 78-166 |
| LinkBaselineStats 实现 | 176-224 |
| FieldModelConfig | 231-255 |
| FieldNormalMode | 262-279 |
| BodyPerturbation | 286-296 |
| diagonal_fallback | 338-383 |
| FieldModel::new | 385-415 |
| FieldModel::feed_calibration | 437-475 |
| FieldModel::finalize_calibration | 482-642 |
| FieldModel::extract_perturbation | 648-715 |
| FieldModel::estimate_occupancy | 724-803 |
| 单元测试 | 842-1346 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```toml
[dependencies]
ndarray = "0.15"
ndarray-linalg = { version = "0.16", optional = true }  # eigenvalue feature
theseerror = "1.0"
```

### 5.2 模块依赖

```rust
// 无内部模块依赖，但被以下模块使用：
use crate::ruvsense::field_model::WelfordStats;  // longitudinal.rs
```

### 5.3 外部 crate 使用

| Crate | 用途 |
|-------|------|
| `ndarray::Array2` | 协方差矩阵存储和运算 |
| `ndarray_linalg::Eigh` | 对称矩阵特征值分解 |
| `ndarray_linalg::UPLO` | 指定矩阵上/下三角 |
| `thiserror::Error` | 错误类型派生宏 |

### 5.4 配置参数来源

- `n_links`, `n_subcarriers`: 硬件配置（ESP32 网格拓扑）
- `n_modes`: 经验值（默认 3，最大 5 防止过拟合）
- `min_calibration_frames`: 10 分钟 @ 20Hz = 12000 帧
- `baseline_expiry_s`: 24 小时（环境漂移周期）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 特征值分解失败 | 回退到对角近似，损失精度 | 已在代码中实现 |
| 校准期间有人进入 | 基线被污染，后续检测失效 | 需确保空置期校准 |
| 环境剧烈变化 | 基线过期，检测精度下降 | 24 小时过期机制 |
| 链路故障 | 维度不匹配错误 | 输入验证返回错误 |
| 内存溢出 | covariance_sum 较大 (n_sc × n_sc) | n_sc=56 时约 25KB |

### 6.2 边界条件

1. **最小校准帧数**：默认 12000 帧（10 分钟 @ 20Hz）
2. **最大模态数**：5（防止过拟合）
3. **最大占用人数**：10（硬编码上限）
4. **协方差矩阵维度**：n_subcarriers × n_subcarriers
5. **时间戳单位**：微秒（u64）

### 6.3 改进建议

#### 6.3.1 性能优化

```rust
// 当前：O(n_sc^2) 外积累积
for i in 0..n {
    for j in i..n {
        cov[[i, j]] += obs[i] * obs[j];
    }
}

// 建议：使用 BLAS syrk 进行秩-1 更新
// 或使用 ndarray 的矩阵乘法
```

#### 6.3.2 功能增强

1. **自适应模态数选择**：根据特征值能量自动选择 n_modes
2. **增量校准**：支持在线更新基线而非完全重置
3. **多房间支持**：当前每个 FieldModel 实例对应一个房间
4. **持久化存储**：将校准结果序列化到磁盘

#### 6.3.3 代码改进

1. **并行 Welford 合并**：利用 `WelfordStats::merge()` 进行多线程校准
2. **特征值缓存**：避免重复计算相同的协方差矩阵
3. **更精确的 MP 估计**：使用 Tracy-Widom 分布改进阈值

### 6.4 测试覆盖

当前测试覆盖：
- ✅ Welford 统计基础功能
- ✅ 链路基线统计
- ✅ 场模型创建和配置验证
- ✅ 校准流程（足够/不足帧数）
- ✅ 扰动提取
- ✅ 校准新鲜度检查
- ✅ 特征值分解（正交性验证）
- ✅ 占用估计

建议增加：
- 大规模数据压力测试
- 并发校准测试
- 数值稳定性边界测试

---

## 7. 相关文档与参考

### 7.1 代码内引用

- ADR-030: RuvSense Persistent Field Model
- Welford (1962): 在线统计算法

### 7.2 相关文件

- `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/mod.rs`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/adversarial.rs`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/longitudinal.rs`

---

*文档生成时间：2026-04-05*
*研究范围：field_model.rs (1346 行)*
