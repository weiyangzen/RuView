# distance.rs 深度研究文档

## 场景与职责

`distance.rs` 实现了**神经嵌入向量空间中的距离度量与相似性计算**，是神经嵌入管道的**度量层**。该模块为下游任务（如聚类、分类、异常检测、相似性搜索）提供数学基础，支持多种距离度量以适应不同的应用场景。

### 核心使用场景
1. **相似性搜索**：在嵌入数据库中查找与查询向量最相似的记录
2. **聚类分析**：基于距离度量对脑状态进行分组
3. **异常检测**：通过距离阈值识别异常脑活动模式
4. **轨迹比较**：使用 DTW 比较时间序列上的脑状态演变
5. **模型评估**：计算嵌入空间中的检索准确率

---

## 功能点目的

### 1. 余弦相似度 (cosine_similarity)
- **目的**：度量向量方向的一致性，忽略幅度
- **适用场景**：关注模式相似性而非强度差异
- **输出范围**：[-1, 1]，1 表示完全相同方向

### 2. 欧氏距离 (euclidean_distance)
- **目的**：度量向量空间的直线距离
- **适用场景**：关注绝对差异的几何距离
- **特性**：满足三角不等式，适用于 k-NN 算法

### 3. 曼哈顿距离 (manhattan_distance)
- **目的**：L1 范数距离，对异常值更鲁棒
- **适用场景**：高维稀疏向量，或需要鲁棒性的场景

### 4. k-近邻搜索 (k_nearest)
- **目的**：在候选集中找到与查询向量最近的 k 个
- **算法**：全量扫描 + 排序，O(n log n)
- **适用场景**：候选集较小的精确搜索

### 5. 动态时间规整距离 (trajectory_distance)
- **目的**：度量两个时间序列轨迹的相似性，允许时间轴非线性对齐
- **算法**：经典 DTW 动态规划
- **适用场景**：比较不同速度或时相偏移的脑状态序列

---

## 具体技术实现

### 核心算法详解

#### 1. 余弦相似度
```rust
pub fn cosine_similarity(a: &NeuralEmbedding, b: &NeuralEmbedding) -> f64 {
    let len = a.vector.len().min(b.vector.len());  // 处理不同维度
    // ... 点积计算
    let denom = norm_a.sqrt() * norm_b.sqrt();
    if denom < 1e-12 {  // 零向量保护
        return 0.0;
    }
    dot / denom
}
```

**关键设计决策**：
- 维度不匹配时取最小公共维度（而非报错）
- 零向量返回 0.0（而非 NaN）
- 使用 1e-12 作为数值稳定性阈值

#### 2. 欧氏距离
```rust
pub fn euclidean_distance(a: &NeuralEmbedding, b: &NeuralEmbedding) -> f64 {
    let len = a.vector.len().min(b.vector.len());
    let mut sum_sq = 0.0;
    for i in 0..len {
        let diff = a.vector[i] - b.vector[i];
        sum_sq += diff * diff;
    }
    sum_sq.sqrt()
}
```

**优化点**：
- 避免分配临时向量，直接累加
- 可考虑使用 SIMD 加速（未来优化）

#### 3. k-近邻搜索
```rust
pub fn k_nearest(
    query: &NeuralEmbedding,
    candidates: &[NeuralEmbedding],
    k: usize,
) -> Vec<(usize, f64)> {
    let mut distances: Vec<(usize, f64)> = candidates
        .iter()
        .enumerate()
        .map(|(i, c)| (i, euclidean_distance(query, c)))
        .collect();
    
    distances.sort_by(|a, b| a.1.partial_cmp(&b.1).unwrap_or(std::cmp::Ordering::Equal));
    distances.truncate(k);
    distances
}
```

**复杂度**：
- 时间：O(n * d + n log n)，d 为维度
- 空间：O(n)，存储距离列表

**改进空间**：
- 使用 `partial_cmp` 的 `unwrap_or` 处理 NaN，但排序结果可能不稳定
- 对于大 n，应使用堆优化为 O(n log k)

#### 4. DTW 距离
```rust
pub fn trajectory_distance(a: &EmbeddingTrajectory, b: &EmbeddingTrajectory) -> f64 {
    let n = a.embeddings.len();
    let m = b.embeddings.len();
    
    if n == 0 || m == 0 {
        return f64::INFINITY;
    }

    // DP 表初始化
    let mut dtw = vec![vec![f64::INFINITY; m + 1]; n + 1];
    dtw[0][0] = 0.0;

    // 经典 DTW 递推
    for i in 1..=n {
        for j in 1..=m {
            let cost = euclidean_distance(&a.embeddings[i - 1], &b.embeddings[j - 1]);
            dtw[i][j] = cost + dtw[i - 1][j]
                .min(dtw[i][j - 1])
                .min(dtw[i - 1][j - 1]);
        }
    }

    dtw[n][m]
}
```

**算法特性**：
- 标准 DTW 实现，支持 (i-1,j), (i,j-1), (i-1,j-1) 三种转移
- 空轨迹返回无穷大，明确标识无效比较
- 空间复杂度 O(n*m)，可优化为 O(min(n,m))

---

## 关键代码路径与文件引用

### 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| NeuralEmbedding | `ruv_neural_core::embedding::NeuralEmbedding` | 距离计算的基本单位 |
| EmbeddingTrajectory | `ruv_neural_core::embedding::EmbeddingTrajectory` | DTW 的输入类型 |
| default_metadata | `crate::default_metadata` | 测试辅助函数 |

### 数据结构关系
```
NeuralEmbedding
    ├── vector: Vec<f64>
    ├── dimension: usize
    └── timestamp: f64

EmbeddingTrajectory
    ├── embeddings: Vec<NeuralEmbedding>
    └── timestamps: Vec<f64>
```

### 调用关系图
```
k_nearest()
    └── euclidean_distance() [n times]

trajectory_distance()
    └── euclidean_distance() [n*m times]
```

---

## 依赖与外部交互

### 外部 crate 依赖
| Crate | 用途 |
|-------|------|
| `ruv-neural-core` | NeuralEmbedding, EmbeddingTrajectory 类型 |

### 跨模块使用
```rust
// 在 temporal.rs 中可能用于轨迹比较
// 在下游 crate 中用于相似性搜索
```

### 潜在集成点
- **近似最近邻 (ANN)**：与 HNSW、Annoy 等库集成
- **度量学习**：支持可学习的距离度量
- **GPU 加速**：CUDA/OpenCL 实现大规模距离计算

---

## 风险、边界与改进建议

### 已知风险

#### 1. 维度不匹配处理
- **当前行为**：取最小公共维度，静默截断
- **风险**：可能丢失重要信息而不被察觉
- **建议**：添加 `warn` 日志或提供严格模式选项

#### 2. NaN 传播
- **问题**：输入向量含 NaN 时，距离计算结果也为 NaN
- **k_nearest 处理**：`partial_cmp` 将 NaN 视为 Equal，可能导致不稳定排序
- **建议**：显式检查并处理 NaN

#### 3. DTW 内存消耗
- **问题**：O(n*m) 空间复杂度，长轨迹可能导致内存溢出
- **示例**：1000x1000 的轨迹需要 ~8MB（f64）
- **建议**：实现空间优化版 DTW（O(min(n,m))）

### 边界条件

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| 空向量 | 返回 0.0（余弦）/ 0.0（欧氏） | 余弦应返回 0.0 合理，欧氏可能应为 NaN |
| 零向量（余弦） | 返回 0.0 | 符合数学定义（未定义→0） |
| k > candidates.len() | 返回全部 | 合理，但应文档化 |
| k = 0 | 返回空 Vec | 合理 |
| 单元素轨迹 DTW | 正常工作 | 退化为单点距离 |

### 性能考量

#### 当前瓶颈
1. **k_nearest 全量排序**：O(n log n)，可优化为 O(n log k)
2. **DTW 空间分配**：每次调用分配大矩阵
3. **欧氏距离标量循环**：未使用 SIMD

#### 优化方案

##### 1. 堆优化 k-NN
```rust
use std::collections::BinaryHeap;

pub fn k_nearest_fast(
    query: &NeuralEmbedding,
    candidates: &[NeuralEmbedding],
    k: usize,
) -> Vec<(usize, f64)> {
    let mut heap = BinaryHeap::with_capacity(k + 1);
    for (i, c) in candidates.iter().enumerate() {
        let dist = euclidean_distance(query, c);
        heap.push((OrderedFloat(dist), i));
        if heap.len() > k {
            heap.pop(); // 移除最大元素
        }
    }
    heap.into_iter().map(|(d, i)| (i, d.0)).collect()
}
```

##### 2. 空间优化 DTW
```rust
pub fn trajectory_distance_optimized(a: &EmbeddingTrajectory, b: &EmbeddingTrajectory) -> f64 {
    // 仅保留两行，空间 O(min(n,m))
    let (n, m) = (a.embeddings.len(), b.embeddings.len());
    let mut prev = vec![f64::INFINITY; m + 1];
    let mut curr = vec![f64::INFINITY; m + 1];
    prev[0] = 0.0;
    
    for i in 1..=n {
        curr[0] = f64::INFINITY;
        for j in 1..=m {
            let cost = euclidean_distance(&a.embeddings[i-1], &b.embeddings[j-1]);
            curr[j] = cost + prev[j].min(curr[j-1]).min(prev[j-1]);
        }
        std::mem::swap(&mut prev, &mut curr);
    }
    prev[m]
}
```

##### 3. SIMD 加速欧氏距离
```rust
#[cfg(target_arch = "x86_64")]
use std::arch::x86_64::*;

pub fn euclidean_distance_simd(a: &[f64], b: &[f64]) -> f64 {
    // 使用 AVX2 的 _mm256_fmadd_pd 等指令
}
```

### 功能扩展建议

#### 1. 马氏距离 (Mahalanobis)
```rust
pub fn mahalanobis_distance(
    a: &NeuralEmbedding,
    b: &NeuralEmbedding,
    cov_inv: &ndarray::Array2<f64>,
) -> f64 {
    // 考虑特征相关性的距离
}
```

#### 2. 核函数支持
```rust
pub fn kernel_similarity(
    a: &NeuralEmbedding,
    b: &NeuralEmbedding,
    kernel: KernelType,
) -> f64 {
    match kernel {
        KernelType::RBF(sigma) => (-euclidean_distance(a, b).powi(2) / (2.0 * sigma.powi(2))).exp(),
        KernelType::Linear => cosine_similarity(a, b),
        KernelType::Polynomial(d, c) => (cosine_similarity(a, b) + c).powf(d),
    }
}
```

#### 3. 批量距离矩阵计算
```rust
pub fn pairwise_distance_matrix(
    embeddings: &[NeuralEmbedding],
    metric: DistanceMetric,
) -> ndarray::Array2<f64> {
    // 高效计算所有两两距离
}
```

### 测试覆盖分析

当前测试覆盖：
- ✅ 余弦相似度：相同、正交、反向向量
- ✅ 欧氏距离：相同向量、已知距离
- ✅ k-NN：基本功能、k 大于候选数
- ✅ DTW：相同轨迹、不同轨迹、空轨迹
- ❌ 大规模性能测试
- ❌ 数值稳定性边界（极大/极小值）
- ❌ 并发安全测试

---

## 总结

`distance.rs` 提供了基础但完整的距离度量实现，满足当前需求。主要改进方向包括：
1. **性能优化**：堆优化 k-NN、空间优化 DTW、SIMD 加速
2. **功能扩展**：马氏距离、核函数、批量计算
3. **健壮性**：更严格的边界检查、NaN 处理
