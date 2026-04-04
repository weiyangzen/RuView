# exo_hyperbolic_space.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/exo_hyperbolic_space.rs`
- **大小**: 15,668 bytes
- **所属模块**: WiFi-DensePose WASM Edge (Exotic/Research 类别)
- **ADR 参考**: ADR-041
- **事件 ID 范围**: 685-687

---

## 一、场景与职责

### 1.1 功能定位
`exo_hyperbolic_space` 是一个基于**双曲几何 (Hyperbolic Geometry)** 的层级位置分类器，属于 ADR-041 定义的"Exotic/Research"类别模块。该模块将 WiFi CSI (Channel State Information) 指纹嵌入到 2D Poincare 圆盘模型中，利用双曲空间"边界附近面积指数增长"的特性，对室内空间进行树状层级分类。

### 1.2 核心应用场景
- **室内定位**: 区分房间级别 (Room-level) 和区域级别 (Zone-level) 的位置
- **层级空间理解**: 利用双曲几何自然表达"房间包含区域"的层级关系
- **CSI 指纹分类**: 将 8D CSI 特征向量映射到 2D 双曲空间进行分类

### 1.3 设计哲学
双曲几何相比欧几里得几何更适合表示层级结构：
- 在 Poincare 圆盘中，越靠近边界"面积"越大
- 可以自然地将"房间"放在中心附近，"区域"放在外围
- 16 个参考点布局：4 个房间 (半径 0.3) + 12 个区域 (半径 0.7)

---

## 二、功能点目的

### 2.1 主要功能点

| 功能点 | 目的 | 输出事件 |
|--------|------|----------|
| CSI 特征提取 | 从原始 CSI 数据中提取 8D 特征向量 | - |
| Poincare 嵌入 | 将特征向量投影到 2D 双曲空间 | - |
| 层级分类 | 根据嵌入半径判断房间/区域级别 | HIERARCHY_LEVEL (685) |
| 位置标记 | 找到最近的参考点作为位置标签 | LOCATION_LABEL (687) |
| 半径计算 | 计算嵌入点到原点的双曲距离 | HYPERBOLIC_RADIUS (686) |

### 2.2 事件定义
```rust
pub const EVENT_HIERARCHY_LEVEL: i32 = 685;    // 0=房间级, 1=区域级
pub const EVENT_HYPERBOLIC_RADIUS: i32 = 686;  // Poincare 圆盘半径 [0, 1)
pub const EVENT_LOCATION_LABEL: i32 = 687;     // 最近参考点标签 0-15
```

---

## 三、具体技术实现

### 3.1 核心数据结构

```rust
pub struct HyperbolicEmbedder {
    references: [[f32; DIM]; N_REFS],        // 16 个参考点坐标 [16][2]
    projection_w: [[f32; FEAT_DIM]; DIM],    // 投影矩阵 W [2][8]
    prev_label: u8,                          // 上一个最佳标签 (滞后用)
    prev_dist: f32,                          // 上一个最佳距离
    smooth_pos: [f32; DIM],                  // EMA 平滑后的位置
    pos_ema_x: Ema,                          // X 坐标 EMA
    pos_ema_y: Ema,                          // Y 坐标 EMA
    initialized: bool,
    frame_count: u32,
}
```

### 3.2 关键常量定义

```rust
const DIM: usize = 2;                    // Poincare 磁盘维度
const FEAT_DIM: usize = 8;               // CSI 特征维度 (8 子载波组)
const N_REFS: usize = 16;                // 参考点数量
const MAX_SC: usize = 32;                // 最大子载波数
const MAX_NORM: f32 = 0.95;              // Poincare 磁盘最大范数 (<1)
const LEVEL_RADIUS_THRESHOLD: f32 = 0.5; // 层级阈值半径
const POS_ALPHA: f32 = 0.3;              // EMA 平滑因子
const LABEL_HYSTERESIS: f32 = 0.2;       // 标签切换滞后阈值
const ROOM_RADIUS: f32 = 0.3;            // 房间级参考点半径
const ZONE_RADIUS: f32 = 0.7;            // 区域级参考点半径
```

### 3.3 参考点布局算法

参考点按角度均匀分布，形成 4 房间 × 3 区域的层级结构：

```rust
const fn default_references() -> [[f32; DIM]; N_REFS] {
    let r = ROOM_RADIUS;  // 0.3
    let z = ZONE_RADIUS;  // 0.7
    [
        // 房间 0-3: 半径 0.3，角度 0, π/2, π, 3π/2
        [r * 1.0,  r * 0.0],   // Room 0: bathroom
        [r * 0.0,  r * 1.0],   // Room 1: kitchen
        [r * -1.0, r * 0.0],   // Room 2: living room
        [r * 0.0,  r * -1.0],  // Room 3: bedroom
        
        // 区域 4-15: 半径 0.7，每个房间周围 3 个区域
        // Room 0 区域 (4-6): 角度围绕 0
        [z * 0.9553, z * -0.2955],  // Zone 0a
        [z * 1.0,    z * 0.0],      // Zone 0b
        [z * 0.9553, z * 0.2955],   // Zone 0c
        // ... 类似布局其他房间
    ]
}
```

### 3.4 处理流程

#### Step 1: 8D 特征提取
```rust
// 将 32 个子载波分成 8 组，每组计算平均幅度
let n_sc = min(amplitudes.len(), MAX_SC);
let subs_per = n_sc / FEAT_DIM;  // 每组 4 个子载波
for g in 0..FEAT_DIM {
    let start = g * subs_per;
    let end = if g == FEAT_DIM - 1 { n_sc } else { start + subs_per };
    features[g] = mean(&amplitudes[start..end]);
}
```

#### Step 2: 线性投影到 2D
```rust
// p = W * features, W 是 2×8 矩阵
for d in 0..DIM {
    let mut val = 0.0f32;
    for f in 0..FEAT_DIM {
        val += self.projection_w[d][f] * features[f];
    }
    point[d] = val;
}
```

#### Step 3: Poincare 圆盘归一化
```rust
let norm = sqrtf(point[0] * point[0] + point[1] * point[1]);
if norm >= 1.0 {
    let scale = MAX_NORM / norm;
    point[0] *= scale;
    point[1] *= scale;
}
```

#### Step 4: EMA 平滑
```rust
self.smooth_pos[0] = self.pos_ema_x.update(point[0]);
self.smooth_pos[1] = self.pos_ema_y.update(point[1]);
```

#### Step 5: Poincare 距离计算与最近邻搜索
```rust
// d(x,y) = acosh(1 + 2*||x-y||² / ((1-||x||²)*(1-||y||²)))
fn poincare_distance(x: &[f32; 2], y: &[f32; 2]) -> f32 {
    let diff_sq = ||x - y||²;
    let x_sq = ||x||²;
    let y_sq = ||y||²;
    let denom = (1.0 - x_sq) * (1.0 - y_sq);
    let arg = 1.0 + 2.0 * diff_sq / denom;
    acoshf(arg)
}
```

#### Step 6: 滞后标签切换
```rust
if best_label != self.prev_label {
    let prev_d = poincare_distance(&self.smooth_pos, &self.references[self.prev_label as usize]);
    if prev_d - best_dist < LABEL_HYSTERESIS {
        best_label = self.prev_label;  // 保持原标签
    }
}
```

#### Step 7: 层级判定
```rust
let radius = sqrtf(self.smooth_pos[0]² + self.smooth_pos[1]²);
let level = if radius < LEVEL_RADIUS_THRESHOLD { 0 } else { 1 };
```

### 3.5 默认投影矩阵

```rust
const fn default_projection() -> [[f32; 8]; 2] {
    [
        [0.04, 0.03, 0.02, 0.01, -0.01, -0.02, -0.03, -0.04],
        [-0.02, -0.01, 0.01, 0.02, 0.04, 0.03, 0.01, -0.01],
    ]
}
```
该矩阵设计成递减/递增模式，模拟子载波频率响应的梯度特征。

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| Ema | `vendor_common.rs` | 指数移动平均平滑 |
| libm::acoshf | 外部 crate | 双曲余弦反函数 |
| libm::sqrtf | 外部 crate | 平方根计算 |

### 4.2 代码调用图
```
process_frame()
├── 特征提取 (8D CSI → 特征向量)
├── 线性投影 (W @ features → 2D 点)
├── Poincare 归一化 (确保 ||p|| < 1)
├── EMA 平滑 (pos_ema_x/y.update())
├── 最近邻搜索 (16 个参考点 Poincare 距离)
├── 滞后标签切换 (防止抖动)
├── 层级判定 (半径阈值)
└── 事件发射 (3 个事件)
```

### 4.3 关键函数清单

| 函数 | 行号 | 复杂度 | 说明 |
|------|------|--------|------|
| `HyperbolicEmbedder::new()` | 112 | O(1) | const 构造函数 |
| `process_frame()` | 168 | O(N_REFS) | 主处理流程 |
| `default_references()` | 127 | O(1) | const 参考点生成 |
| `default_projection()` | 156 | O(1) | const 投影矩阵 |
| `poincare_distance()` | 309 | O(1) | 双曲距离计算 |
| `set_reference()` | 272 | O(1) | 运行时校准 |
| `set_projection_row()` | 279 | O(1) | 运行时投影调整 |

---

## 五、依赖与外部交互

### 5.1 外部依赖
```toml
[dependencies]
libm = "0.2"  # no_std 数学函数
```

### 5.2 与 vendor_common 的交互
- **Ema**: 用于位置平滑 (`pos_ema_x`, `pos_ema_y`)
  - `Ema::new(alpha)` - 创建 EMA
  - `ema.update(sample)` - 更新并返回平滑值

### 5.3 与 libm 的交互
- `acoshf(x)`: 计算反双曲余弦，用于 Poincare 距离
- `sqrtf(x)`: 计算平方根，用于范数计算

### 5.4 宿主环境交互 (WASM)
该模块本身不直接调用宿主 API，由调用者传入 CSI 数据。事件通过返回值传递，由上层转换为 `csi_emit_event` 调用。

---

## 六、风险、边界与改进建议

### 6.1 潜在风险

#### 风险 1: 投影矩阵固定
- **问题**: `default_projection()` 使用硬编码矩阵，可能不适应不同环境
- **影响**: 分类精度受限
- **缓解**: 提供 `set_projection_row()` 允许运行时校准

#### 风险 2: 静态事件缓冲区 (unsafe)
```rust
static mut EVENTS: [(i32, f32); 3] = [(0, 0.0); 3];
```
- **问题**: 使用 mutable static，存在线程安全问题
- **影响**: 多线程环境下可能产生数据竞争
- **缓解**: WASM 单线程执行，当前设计可接受

#### 风险 3: Poincare 距离数值稳定性
```rust
let denom = (1.0 - x_sq) * (1.0 - y_sq);
if denom < EPSILON { return f32::MAX; }
```
- **问题**: 当点靠近边界时，denom 接近 0
- **影响**: 可能返回 f32::MAX 导致分类失效
- **缓解**: 已有 EPSILON 检查，但边界附近精度下降

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| amplitudes.len() < 8 | 返回空事件切片 |
| norm >= 1.0 | 缩放到 0.95 |
| denom < EPSILON | 返回 f32::MAX 距离 |
| 空房间 (no motion) | 仍可进行位置分类 |

### 6.3 性能特征
- **时间复杂度**: O(N_REFS) = O(16) 每帧
- **空间复杂度**: 固定栈分配，无堆分配
- **预算等级**: S (standard, < 5ms)
- **计算量**: 16 次 Poincare 距离 + 1 次投影

### 6.4 改进建议

#### 建议 1: 自适应投影矩阵学习
```rust
// 添加在线学习功能
pub fn calibrate_from_labeled_data(&mut self, samples: &[(CSI, Label)]) {
    // 使用梯度下降优化投影矩阵 W
}
```

#### 建议 2: 多尺度层级
当前仅支持 2 层 (房间/区域)，可扩展为 3 层：
```rust
const LEVEL_RADIUS_THRESHOLDS: [f32; 2] = [0.3, 0.6];  // 建筑/房间/区域
```

#### 建议 3: 不确定性量化
```rust
// 返回分类置信度
pub fn classification_confidence(&self) -> f32 {
    let best_dist = self.prev_dist;
    let second_best = /* find second nearest */;
    (second_best - best_dist) / second_best  // 距离差越大，置信度越高
}
```

#### 建议 4: 参考点在线调整
```rust
// 根据观测数据微调参考点位置
pub fn adapt_references(&mut self, learning_rate: f32) {
    // 使用竞争学习调整 reference 位置
}
```

### 6.5 测试覆盖分析

现有测试覆盖：
- ✅ const 构造函数
- ✅ Poincare 距离恒等性、对称性
- ✅ 距离随分离增加
- ✅ 边界发散行为
- ✅ 不足振幅处理
- ✅ 事件 ID 正确性
- ✅ 标签范围检查
- ✅ 半径范围检查
- ✅ 参考点在圆盘内
- ✅ 归一化限幅
- ✅ reset 功能

缺失测试：
- ❌ 投影矩阵校准
- ❌ 滞后切换行为
- ❌ 多帧 EMA 平滑效果
- ❌ 实际 CSI 数据分类精度

---

## 七、总结

`exo_hyperbolic_space` 是一个创新的位置分类模块，将双曲几何引入 WiFi 感知领域。其核心优势在于：

1. **数学优雅**: 利用 Poincare 圆盘的自然层级特性
2. **计算高效**: O(16) 复杂度，适合边缘设备
3. **无堆分配**: 完全 `no_std` 兼容，适合 WASM 部署
4. **可校准**: 提供运行时调整接口

主要限制在于固定投影矩阵和参考点布局，需要针对具体环境进行校准才能达到最佳性能。
