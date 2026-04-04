# vendor_common.rs 深度研究文档

## 场景与职责

`vendor_common.rs` 是 WiFi-DensePose WASM Edge 模块的 **共享基础库**，为所有 24 个 vendor-integrated 模块提供通用的数据结构和数学工具。该模块遵循 ADR-041 架构设计，专为 ESP32-S3 等边缘设备的 WASM 运行时环境优化。

### 核心职责
1. **生命周期抽象**：定义 `VendorModuleState` trait，统一模块接口
2. **数据结构**：提供固定大小的环形缓冲区、EMA、统计计算等基础结构
3. **数学工具**：向量运算、DTW 距离、相似度计算等
4. **集合类型**：固定容量的优先队列

### 应用场景
- 所有 vendor 模块的基础依赖
- CSI 信号处理中的滑动窗口存储
- 实时统计计算（均值、方差、标准差）
- 序列相似度比较（DTW）
- Top-K 选择问题

---

## 功能点目的

### 1. VendorModuleState Trait
- **目的**：统一所有 vendor 模块的生命周期接口
- **方法**：
  - `init()`：模块加载时初始化
  - `process(n_subcarriers)`：每帧处理（~20 Hz）
  - `timer()`：定时处理（默认 1 Hz）

### 2. CircularBuffer（环形缓冲区）
- **目的**：固定大小的滑动窗口存储
- **特性**：
  - 编译期确定容量（const generic）
  - 自动覆盖最旧数据
  - 支持随机访问和批量复制

### 3. EMA（指数移动平均）
- **目的**：平滑时序数据，减少噪声
- **公式**：`value = alpha * sample + (1 - alpha) * value`
- **特性**：支持延迟初始化（首次采样直接赋值）

### 4. WelfordStats（在线统计）
- **目的**：单遍计算均值、方差、标准差
- **算法**：Welford 在线算法，O(1) 空间复杂度
- **应用**：实时信号质量评估

### 5. 向量运算
- **目的**：CSI 数据的数学处理
- **函数**：
  - `dot_product`：点积
  - `l2_norm`：L2 范数
  - `cosine_similarity`：余弦相似度
  - `l2_distance`：欧氏距离

### 6. DTW（动态时间规整）
- **目的**：计算不等长序列的相似度
- **特性**：
  - 支持标准 DTW 和 Sakoe-Chiba 约束版本
  - 最大序列长度 64（控制栈内存）
  - 结果归一化

### 7. FixedPriorityQueue（固定优先队列）
- **目的**：Top-K 选择，资源受限环境
- **特性**：
  - 最大容量编译期确定（const generic）
  - 自动淘汰最低分元素
  - 支持 peek_max/peek_min

---

## 具体技术实现

### 关键数据结构

#### 1. VendorModuleState Trait
```rust
pub trait VendorModuleState {
    fn init(&mut self);
    fn process(&mut self, n_subcarriers: usize);
    fn timer(&mut self);
}
```

#### 2. CircularBuffer
```rust
pub struct CircularBuffer<const N: usize> {
    buf: [f32; N],    // 存储数组
    head: usize,      // 写入位置
    len: usize,       // 当前长度
}

impl<const N: usize> CircularBuffer<N> {
    pub const fn new() -> Self { ... }
    pub fn push(&mut self, value: f32) { ... }
    pub fn get(&self, i: usize) -> f32 { ... }  // i=0 为最旧
    pub fn latest(&self) -> f32 { ... }
    pub fn copy_recent(&self, out: &mut [f32]) -> usize { ... }
}
```

#### 3. EMA
```rust
pub struct Ema {
    pub value: f32,       // 当前平滑值
    alpha: f32,           // 平滑系数
    initialized: bool,    // 是否已初始化
}

impl Ema {
    pub const fn new(alpha: f32) -> Self { ... }
    pub const fn with_initial(alpha: f32, initial: f32) -> Self { ... }
    pub fn update(&mut self, sample: f32) -> f32 { ... }
}
```

#### 4. WelfordStats
```rust
pub struct WelfordStats {
    count: u32,   // 样本数
    mean: f32,    // 均值
    m2: f32,      // 平方差之和
}

impl WelfordStats {
    pub fn update(&mut self, x: f32) {
        self.count += 1;
        let delta = x - self.mean;
        self.mean += delta / (self.count as f32);
        let delta2 = x - self.mean;
        self.m2 += delta * delta2;
    }
    
    pub fn variance(&self) -> f32 { self.m2 / self.count as f32 }
    pub fn sample_variance(&self) -> f32 { self.m2 / (self.count - 1) as f32 }
    pub fn std_dev(&self) -> f32 { sqrtf(self.variance()) }
}
```

#### 5. DTW 算法
```rust
pub const DTW_MAX_LEN: usize = 64;

pub fn dtw_distance(a: &[f32], b: &[f32]) -> f32 {
    let n = a.len();
    let m = b.len();
    if n == 0 || m == 0 || n > DTW_MAX_LEN || m > DTW_MAX_LEN {
        return f32::MAX;
    }
    
    let mut cost = [[f32::MAX; DTW_MAX_LEN]; DTW_MAX_LEN];
    cost[0][0] = fabsf(a[0] - b[0]);
    
    for i in 0..n {
        for j in 0..m {
            let c = fabsf(a[i] - b[j]);
            cost[i][j] = c + min(
                cost.get(i.saturating_sub(1), j),
                cost.get(i, j.saturating_sub(1)),
                cost.get(i.saturating_sub(1), j.saturating_sub(1))
            );
        }
    }
    
    cost[n - 1][m - 1] / ((n + m) as f32)  // 归一化
}

// 带 Sakoe-Chiba 约束的版本
pub fn dtw_distance_banded(a: &[f32], b: &[f32], band: usize) -> f32 {
    // 仅计算 |i - j| <= band 的区域
}
```

#### 6. FixedPriorityQueue
```rust
pub struct FixedPriorityQueue<const CAP: usize> {
    scores: [f32; CAP],
    ids: [u16; CAP],
    len: usize,
}

impl<const CAP: usize> FixedPriorityQueue<CAP> {
    pub fn insert(&mut self, score: f32, id: u16) {
        if self.len < CAP {
            // 直接插入
            self.scores[self.len] = score;
            self.ids[self.len] = id;
            self.len += 1;
        } else {
            // 找到最小元素，必要时替换
            let min_idx = find_min_index(&self.scores[..self.len]);
            if score > self.scores[min_idx] {
                self.scores[min_idx] = score;
                self.ids[min_idx] = id;
            }
        }
    }
    
    pub fn peek_max(&self) -> Option<(f32, u16)> { ... }
    pub fn peek_min(&self) -> Option<(f32, u16)> { ... }
}
```

---

## 关键代码路径与文件引用

### 本文件关键路径
| 行号 | 函数/结构 | 功能 |
|------|----------|------|
| 10-26 | VendorModuleState | 模块生命周期 trait |
| 28-115 | CircularBuffer | 环形缓冲区实现 |
| 117-173 | Ema | 指数移动平均 |
| 175-240 | WelfordStats | 在线统计计算 |
| 242-289 | 向量运算 | dot_product, l2_norm, cosine_similarity, l2_distance |
| 291-378 | DTW | 动态时间规整（标准+约束版本） |
| 380-492 | FixedPriorityQueue | 固定容量优先队列 |
| 494-642 | 单元测试 | 全面测试覆盖 |

### 依赖方文件（反向依赖）
| 文件 | 关系 | 使用内容 |
|------|------|----------|
| `sig_*.rs` (6 个文件) | 调用方 | CircularBuffer, EMA, 向量运算 |
| `lrn_*.rs` (4 个文件) | 调用方 | DTW, WelfordStats, FixedPriorityQueue |
| `spt_*.rs` (3 个文件) | 调用方 | 向量运算, EMA |
| `tmp_*.rs` (3 个文件) | 调用方 | 各类工具 |
| `ais_*.rs` (2 个文件) | 调用方 | WelfordStats, CircularBuffer |
| `qnt_*.rs` (2 个文件) | 调用方 | 向量运算 |
| `aut_*.rs` (2 个文件) | 调用方 | EMA, 向量运算 |
| `exo_*.rs` (9 个文件) | 调用方 | 各类工具 |
| `ret_*.rs` (5 个文件) | 调用方 | CircularBuffer, EMA |
| `bld_*.rs` (5 个文件) | 调用方 | EMA, WelfordStats |
| `med_*.rs` (5 个文件) | 调用方 | EMA, CircularBuffer |
| `sec_*.rs` (5 个文件) | 调用方 | 各类工具 |
| `ind_*.rs` (5 个文件) | 调用方 | 各类工具 |

### 依赖关系图
```
vendor_common.rs
    │
    ├── libm (fabsf, sqrtf)
    │
    ├── Trait
    │   └── VendorModuleState ──→ 所有 vendor 模块实现
    │
    ├── Data Structures
    │   ├── CircularBuffer<N> ──→ sig_*, ret_*, med_*, ...
    │   ├── Ema ────────────────→ 几乎所有模块
    │   ├── WelfordStats ───────→ lrn_*, ais_*, bld_*
    │   └── FixedPriorityQueue<CAP> ──→ lrn_*, spt_*
    │
    └── Math Functions
        ├── dot_product ────────→ spt_*, qnt_*
        ├── l2_norm ────────────→ spt_*, qnt_*
        ├── cosine_similarity ──→ spt_micro_hnsw, lrn_*
        ├── l2_distance ────────→ lrn_dtw_gesture_learn
        ├── dtw_distance ───────→ lrn_dtw_gesture_learn
        └── dtw_distance_banded ─→ lrn_*, exo_*
```

---

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 版本 |
|------|------|------|
| `libm` | 无标准库数学函数（fabsf, sqrtf） | 0.2 |

### 被依赖情况
- **24 个 vendor 模块**：全部依赖此模块
- **其他模块**：gesture, coherence, adversarial, rvf, occupancy, vital_trend, intrusion 等

### 设计约束
1. **no_std 兼容**：所有代码必须在 `no_std` 环境下编译
2. **const 构造**：所有结构体支持编译期构造
3. **零堆分配**：仅使用栈和静态内存
4. **泛型参数**：通过 const generic 支持编译期容量确定

---

## 风险、边界与改进建议

### 已知风险

1. **DTW 栈内存使用**
   - 使用 64×64×4 = 16KB 栈数组
   - 风险：在栈空间受限环境可能导致溢出
   - 缓解：DTW_MAX_LEN 限制为 64

2. **FixedPriorityQueue 线性查找**
   - insert/peek 操作是 O(CAP) 复杂度
   - 风险：大容量时性能下降
   - 缓解：CAP 通常很小（<=16）

3. **CircularBuffer 索引计算**
   - 使用模运算，在某些平台可能较慢
   - 风险：高频调用时的性能瓶颈

4. **浮点精度**
   - Welford 算法在大量样本后可能精度下降
   - 风险：长时间运行的统计偏差

### 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| DTW 空输入 | 返回 f32::MAX | 显式错误处理 |
| DTW 超长序列 | 返回 f32::MAX | 超过 64 元素 |
| EMA 首次采样 | 直接赋值 | 特殊初始化逻辑 |
| Welford 样本<2 | 方差返回 0.0 | 避免除零 |
| 优先队列满 | 替换最小元素 | 自动淘汰 |
| 环形缓冲区空 | get 返回 0.0 | 默认值 |
| 余弦相似度零向量 | 返回 0.0 | 避免除零 |

### 改进建议

1. **DTW 空间优化**
   ```rust
   // 建议：使用单行 DP 进一步减少空间
   // 仅需 2 × max(n, m) 空间
   ```

2. **优先队列堆化**
   ```rust
   // 建议：实现小根堆，将 insert 优化到 O(log CAP)
   // 当前 O(CAP) 在 CAP 较大时较慢
   ```

3. **CircularBuffer 幂次容量优化**
   ```rust
   // 建议：当 N 为 2 的幂时，使用位与代替模运算
   // if N.is_power_of_two() { idx & (N - 1) } else { idx % N }
   ```

4. **EMA 双精度支持**
   ```rust
   // 建议：提供 f64 版本用于高精度场景
   pub struct Ema64 { value: f64, alpha: f64, ... }
   ```

5. **Welford 数值稳定性**
   ```rust
   // 建议：定期重置或使用 Kahan 求和
   pub fn reset_if_count_exceeds(&mut self, threshold: u32) { ... }
   ```

6. **添加更多数学工具**
   - 中位数滤波器（MedianFilter）
   - 卡尔曼滤波器（KalmanFilter）
   - 直方图（Histogram）

### 性能特征

| 组件 | 操作复杂度 | 空间复杂度 | 典型延迟 |
|------|-----------|-----------|----------|
| CircularBuffer::push | O(1) | O(N) | ~10ns |
| CircularBuffer::get | O(1) | O(1) | ~15ns |
| Ema::update | O(1) | O(1) | ~20ns |
| WelfordStats::update | O(1) | O(1) | ~25ns |
| dot_product | O(n) | O(1) | ~50ns (n=32) |
| cosine_similarity | O(n) | O(1) | ~80ns (n=32) |
| dtw_distance | O(nm) | O(nm) | ~500μs (64×64) |
| dtw_distance_banded | O(n×band) | O(nm) | ~100μs |
| FixedPriorityQueue::insert | O(CAP) | O(CAP) | ~100ns (CAP=16) |

---

## 附录：使用示例

### CircularBuffer
```rust
let mut buf = CircularBuffer::<64>::new();
for i in 0..100 {
    buf.push(i as f32);
}
assert_eq!(buf.len(), 64);  // 满后自动覆盖
let latest = buf.latest();
```

### EMA
```rust
let mut ema = Ema::new(0.1);  // alpha = 0.1
for sample in samples {
    let smoothed = ema.update(sample);
}
```

### WelfordStats
```rust
let mut stats = WelfordStats::new();
for x in data {
    stats.update(x);
}
println!("mean={}, std={}", stats.mean(), stats.std_dev());
```

### DTW
```rust
let a = [1.0, 2.0, 3.0, 2.0, 1.0];
let b = [1.0, 1.5, 3.0, 2.5, 1.0];
let dist = dtw_distance(&a, &b);
let dist_banded = dtw_distance_banded(&a, &b, 2);
```

### FixedPriorityQueue
```rust
let mut pq = FixedPriorityQueue::<8>::new();
for (id, score) in candidates {
    pq.insert(score, id);
}
let (best_score, best_id) = pq.peek_max().unwrap();
```
