# exo_hyperbolic_space.rs 研究文档

## 场景与职责

本模块实现**双曲空间嵌入（Poincare Ball Embedding）**算法，用于室内位置的层次化分类。作为 ADR-041 规范下的"异域/研究"类别模块（事件 ID 685-687），它将 WiFi CSI 指纹映射到双曲几何空间，利用双曲空间"边界附近面积指数增长"的特性来表示室内空间的自然层次结构（房间包含区域）。

### 核心应用场景
- **室内定位与分层区域识别**：区分房间级别（room-level）和区域级别（zone-level）位置
- **层次化位置分类**：4个房间（浴室、厨房、客厅、卧室）各包含3个子区域，共16个参考点
- **CSI指纹嵌入**：将高维CSI特征压缩到2D双曲空间进行高效匹配

---

## 功能点目的

### 1. 双曲空间嵌入（Poincare Disk Embedding）
- **目的**：将CSI幅度特征映射到曲率c=1的Poincare圆盘
- **优势**：双曲空间在边界附近提供指数级增长的"面积"，适合表示树状层次结构
- **输出**：2D坐标点，其到原点的距离表示层次深度

### 2. 层次级别检测（Hierarchy Level Detection）
- **目的**：根据嵌入点半径判断当前处于房间级还是区域级
- **阈值**：`LEVEL_RADIUS_THRESHOLD = 0.5`
  - `||p|| < 0.5` → 房间级别（room-level）
  - `||p|| >= 0.5` → 区域级别（zone-level）

### 3. 最近参考点匹配
- **目的**：通过双曲距离找到最匹配的预定义位置标签
- **参考布局**：16个预配置参考点
  - 4个房间级参考点：半径0.3，角度均匀分布（0, π/2, π, 3π/2）
  - 12个区域级参考点：半径0.7，每个房间周围聚集3个

### 4. EMA平滑与滞后处理
- **目的**：减少位置抖动，避免标签频繁切换
- **机制**：
  - 位置EMA平滑（`POS_ALPHA = 0.3`）
  - 标签切换滞后（`LABEL_HYSTERESIS = 0.2`）：新标签必须显著更接近才切换

---

## 具体技术实现

### 关键数据结构

```rust
pub struct HyperbolicEmbedder {
    references: [[f32; DIM]; N_REFS],      // 16个参考点坐标 [N_REFS][2]
    projection_w: [[f32; FEAT_DIM]; DIM],  // 投影矩阵 W: [2][8]
    prev_label: u8,                        // 上一个最佳标签
    prev_dist: f32,                        // 上一个最佳距离
    smooth_pos: [f32; DIM],                // EMA平滑后的位置
    pos_ema_x: Ema,                        // X坐标EMA
    pos_ema_y: Ema,                        // Y坐标EMA
    initialized: bool,
    frame_count: u32,
}
```

### 核心算法流程

#### 1. 特征提取（8D特征向量）
```rust
// 将最多32个子载波分成8组，计算每组平均幅度
let n_sc = min(amplitudes.len(), MAX_SC);  // MAX_SC = 32
let subs_per = n_sc / FEAT_DIM;            // FEAT_DIM = 8
for g in 0..FEAT_DIM {
    features[g] = mean(amplitudes[g*subs_per .. (g+1)*subs_per]);
}
```

#### 2. 线性投影（8D → 2D）
```rust
// p = W * features，其中 W 是 2x8 投影矩阵
for d in 0..DIM {  // DIM = 2
    point[d] = sum(projection_w[d][f] * features[f] for f in 0..FEAT_DIM);
}
```

#### 3. Poincare圆盘归一化
```rust
let norm = sqrt(point[0]^2 + point[1]^2);
if norm >= 1.0 {
    // 强制缩放到单位圆盘内（MAX_NORM = 0.95）
    point *= MAX_NORM / norm;
}
```

#### 4. 双曲距离计算
Poincare距离公式：
```
d(x,y) = acosh(1 + 2*||x-y||^2 / ((1-||x||^2)*(1-||y||^2)))
```

实现代码：
```rust
fn poincare_distance(x: &[f32; 2], y: &[f32; 2]) -> f32 {
    let diff_sq = ||x - y||^2;
    let x_sq = ||x||^2;
    let y_sq = ||y||^2;
    let denom = (1 - x_sq) * (1 - y_sq);
    if denom < EPSILON { return f32::MAX; }
    let arg = 1.0 + 2.0 * diff_sq / denom;
    acoshf(arg)
}
```

#### 5. 标签选择与滞后
```rust
// 找到最近参考点
for r in 0..N_REFS {
    let d = poincare_distance(&smooth_pos, &references[r]);
    if d < best_dist { best_label = r; best_dist = d; }
}

// 滞后检查：仅当新标签显著更接近时才切换
if best_label != prev_label {
    let prev_d = poincare_distance(&smooth_pos, &references[prev_label]);
    if prev_d - best_dist < LABEL_HYSTERESIS {
        best_label = prev_label;  // 保持原标签
    }
}
```

### 事件输出

| 事件ID | 名称 | 值范围 | 说明 |
|--------|------|--------|------|
| 685 | HIERARCHY_LEVEL | 0-1 | 0=房间级, 1=区域级 |
| 686 | HYPERBOLIC_RADIUS | [0, 1) | Poincare圆盘嵌入半径 |
| 687 | LOCATION_LABEL | 0-15 | 最近参考点标签 |

---

## 关键代码路径与文件引用

### 文件内关键路径

```
process_frame() [line 168]
├── 特征提取 [line 178-194]
│   └── 8组子载波平均幅度计算
├── 线性投影 [line 196-204]
│   └── 2x8矩阵乘法
├── Poincare归一化 [line 206-212]
│   └── 强制限制在单位圆盘内
├── EMA平滑 [line 214-216]
├── 最近参考点搜索 [line 218-243]
│   └── poincare_distance() [line 309-331]
├── 层次级别判定 [line 245-250]
└── 事件发射 [line 252-268]

set_reference() [line 272-276]      // 运行时更新参考点
set_projection_row() [line 279-283] // 运行时更新投影矩阵
reset() [line 301-303]              // 状态重置
```

### 预配置参考点布局 [line 127-153]

```rust
// 房间级参考点（半径0.3）
Room 0 (浴室):    [0.3, 0.0]
Room 1 (厨房):    [0.0, 0.3]
Room 2 (客厅):    [-0.3, 0.0]
Room 3 (卧室):    [0.0, -0.3]

// 区域级参考点（半径0.7，每个房间3个）
Room 0 zones: [0.6687, -0.2069], [0.7, 0.0], [0.6687, 0.2069]
Room 1 zones: [0.2069, 0.6687], [0.0, 0.7], [-0.2069, 0.6687]
Room 2 zones: [-0.6687, 0.2069], [-0.7, 0.0], [-0.6687, -0.2069]
Room 3 zones: [-0.2069, -0.6687], [0.0, -0.7], [0.2069, -0.6687]
```

### 默认投影矩阵 [line 156-161]

```rust
projection_w = [
    [0.04, 0.03, 0.02, 0.01, -0.01, -0.02, -0.03, -0.04],  // 行0
    [-0.02, -0.01, 0.01, 0.02, 0.04, 0.03, 0.01, -0.01],   // 行1
]
```

---

## 依赖与外部交互

### 内部依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `Ema` | `crate::vendor_common::Ema` | 位置坐标指数移动平均平滑 |
| `acoshf`, `sqrtf` | `libm` | 双曲距离计算数学函数 |

### 外部输入

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| `amplitudes` | `&[f32]` | CSI帧数据 | 每子载波幅度值（最多32个） |

### 外部输出

通过返回值 `&[(i32, f32)]` 返回事件元组数组，由调用方通过 `csi_emit_event` 发送到主机。

---

## 风险、边界与改进建议

### 已知风险

1. **静态缓冲区不安全使用** [line 169]
   - 使用 `static mut EVENTS` 存储事件结果
   - 在多线程/并发环境下可能导致数据竞争
   - **建议**：使用线程局部存储或要求调用方提供输出缓冲区

2. **投影矩阵固定** [line 156-161]
   - 使用硬编码的投影矩阵，未针对具体环境校准
   - 不同房间布局可能需要不同的投影参数
   - **建议**：提供运行时校准接口或自适应学习

3. **双曲距离数值稳定性** [line 321-324]
   - 当点接近边界时（||x||→1），分母趋近于0
   - 已实现EPSILON保护，但极端情况下仍可能溢出
   - **建议**：增加更多数值边界检查

### 边界条件

| 边界 | 处理 | 代码位置 |
|------|------|----------|
| 输入子载波不足 | 返回空数组 | line 172-174 |
| 投影点超出单位圆 | 强制缩放到0.95 | line 207-212 |
| 分母接近零 | 返回MAX距离 | line 322-324 |
| acosh参数<1 | 返回0距离 | line 327-329 |

### 性能特征

- **时间复杂度**：O(N_REFS) = O(16) 每帧，计算16个双曲距离
- **空间复杂度**：O(1)，所有存储静态分配
- **预算等级**：S（标准，< 5ms）

### 改进建议

1. **自适应投影矩阵**
   - 实现在线学习，根据用户标注自动调整投影矩阵
   - 使用梯度下降最小化分类错误

2. **多尺度层次**
   - 当前仅支持2级层次（房间/区域）
   - 可扩展为3级或更多（建筑→楼层→房间→区域→子区域）

3. **不确定性量化**
   - 输出位置估计的置信度
   - 当嵌入点接近分类边界时发出警告

4. **动态参考点更新**
   - 允许运行时添加/删除参考点
   - 支持自定义房间布局配置

### 测试覆盖

模块包含18个单元测试，覆盖：
- Poincare距离数学性质（对称性、单调性、边界行为）
- 特征提取和事件生成
- 归一化和标签范围验证
- 状态重置功能

测试文件位置：内联测试模块 `[line 335-468]`
