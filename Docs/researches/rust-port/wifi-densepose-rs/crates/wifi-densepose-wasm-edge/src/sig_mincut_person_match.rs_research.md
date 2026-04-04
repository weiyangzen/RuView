# sig_mincut_person_match.rs 深度研究文档

## 场景与职责

`sig_mincut_person_match.rs` 是 WiFi-DensePose WASM Edge 模块中的信号智能组件，实现了**基于 Min-Cut 图割算法的多人体身份跟踪**。该模块维护最多 4 个人的 CSI 特征签名，通过二分图匹配（Hungarian-lite）算法在帧间保持人员 ID 的一致性，解决多人场景中的身份交换（ID Swap）问题。

### 核心应用场景

1. **多人身份跟踪**：在 2-4 人场景中保持稳定的个人身份标识
2. **ID 交换检测**：检测并报告人员位置交换事件
3. **特征签名学习**：通过 EMA（指数移动平均）更新每个人的 CSI 特征签名
4. **人员进出管理**：处理人员进入/离开场景的跟踪生命周期

### 部署环境

- **目标平台**：ESP32-S3 微控制器（WASM3 解释器）
- **编译目标**：`wasm32-unknown-unknown`
- **性能预算**：Heavy（< 10ms 每帧）
- **来源**：从 `ruvector-mincut` 的 `DynamicPersonMatcher` 概念移植

---

## 功能点目的

### 1. 特征提取（Feature Extraction）

从 CSI 方差数据中提取每人的 8 维特征向量：
- 将子载波按人数分段
- 每段取方差最大的 8 个值（降序排列）
- 形成区分性特征签名

### 2. 贪婪二分匹配（Greedy Bipartite Matching）

实现轻量级 Hungarian-lite 算法：
- 构建代价矩阵（L2 距离）
- 贪婪选择最小代价匹配对
- 处理未匹配检测（新人员进入）

### 3. EMA 签名更新

匹配成功后，使用 EMA 平滑更新签名：
```
signature_new = α * current_features + (1-α) * signature_old
```

### 4. ID 交换检测

比较当前帧和上一帧的分配结果：
- 检测同一检测位置是否分配到不同 slot
- 报告 ID 交换事件（编码为 prev_id * 16 + curr_id）

### 5. 超时释放机制

- 人员消失超过 `ABSENT_TIMEOUT`（100 帧）后释放 slot
- 防止死 slot 累积

### 6. 事件输出

| 事件 ID | 名称 | 含义 |
|---------|------|------|
| 720 | PERSON_ID_ASSIGNED | 人员 ID 分配（编码 ID + 置信度） |
| 721 | PERSON_ID_SWAP | ID 交换检测（编码 prev + curr） |
| 722 | MATCH_CONFIDENCE | 平均匹配置信度（每 10 帧） |

---

## 具体技术实现

### 关键数据结构

```rust
/// 每个人员的跟踪状态
struct PersonSlot {
    signature: [f32; FEAT_DIM],     // EMA 平滑的方差特征
    active: bool,                    // 是否激活
    tracked_frames: u16,             // 连续跟踪帧数
    absent_frames: u16,              // 连续缺席帧数
    person_id: u8,                   // 人员 ID (0-3)
}

/// Min-Cut 人员身份匹配器
pub struct PersonMatcher {
    slots: [PersonSlot; MAX_PERSONS],       // 4 个跟踪 slot
    active_count: u8,                        // 当前激活人数
    prev_assignment: [u8; MAX_PERSONS],      // 上一帧分配结果
    frame_count: u32,                        // 帧计数
    swap_count: u32,                         // 交换事件计数
}

/// 常量定义
const MAX_PERSONS: usize = 4;        // 最大跟踪人数
const FEAT_DIM: usize = 8;           // 特征维度
const MAX_SC: usize = 32;            // 最大子载波数
const SIG_ALPHA: f32 = 0.15;         // EMA 更新因子
const MAX_MATCH_DISTANCE: f32 = 5.0; // 最大匹配距离阈值
const STABLE_FRAMES: u16 = 10;       // 稳定跟踪所需帧数
const ABSENT_TIMEOUT: u16 = 100;     // 缺席超时帧数
const UNASSIGNED: u8 = 255;          // 未分配标记
```

### 核心算法流程

#### 1. 特征提取（选择排序）

```rust
fn extract_features(&self, variances: &[f32], start: usize, end: usize, out: &mut [f32; FEAT_DIM]) {
    // 复制方差值
    let mut vals = [0.0f32; MAX_SC];
    for i in 0..count.min(MAX_SC) {
        vals[i] = variances[start + i];
    }
    
    // 选择排序：取前 FEAT_DIM 个最大值
    let n = count.min(MAX_SC);
    let pick = FEAT_DIM.min(n);
    for i in 0..pick {
        let mut max_idx = i;
        for j in (i + 1)..n {
            if vals[j] > vals[max_idx] { max_idx = j; }
        }
        // 交换到前面
        let tmp = vals[i];
        vals[i] = vals[max_idx];
        vals[max_idx] = tmp;
        out[i] = vals[i];
    }
}
```

#### 2. 贪婪匹配算法

```rust
fn greedy_assign(&self, current: &[[f32; FEAT_DIM]; MAX_PERSONS], n_det: usize,
                 assignment: &mut [u8; MAX_PERSONS], costs: &mut [f32; MAX_PERSONS]) {
    // 构建代价矩阵
    let mut cost_matrix = [[f32::MAX; MAX_PERSONS]; MAX_PERSONS];
    for s in 0..MAX_PERSONS {
        if self.slots[s].active {
            for d in 0..n_det {
                cost_matrix[d][s] = self.l2_distance(&current[d], &self.slots[s].signature);
            }
        }
    }
    
    // 贪婪选择：每次选全局最小代价
    let passes = n_det.min(n_active);
    for _ in 0..passes {
        let mut min_cost = f32::MAX;
        let mut best_d = 0usize;
        let mut best_s = 0usize;
        
        for d in 0..n_det {
            if det_used[d] { continue; }
            for s in 0..MAX_PERSONS {
                if slot_used[s] || !active_slots[s] { continue; }
                if cost_matrix[d][s] < min_cost {
                    min_cost = cost_matrix[d][s];
                    best_d = d;
                    best_s = s;
                }
            }
        }
        
        if min_cost > MAX_MATCH_DISTANCE { break; }
        assignment[best_d] = best_s as u8;
        costs[best_d] = min_cost;
        det_used[best_d] = true;
        slot_used[best_s] = true;
    }
    
    // 处理未匹配检测：分配到空闲 slot
    for d in 0..n_det {
        if assignment[d] != UNASSIGNED { continue; }
        // 优先分配到 inactive slot
        for s in 0..MAX_PERSONS {
            if !slot_used[s] && !self.slots[s].active {
                assignment[d] = s as u8;
                costs[d] = MAX_MATCH_DISTANCE;
                slot_used[s] = true;
                break;
            }
        }
    }
}
```

#### 3. L2 距离计算

```rust
#[inline]
fn l2_distance(&self, a: &[f32; FEAT_DIM], b: &[f32; FEAT_DIM]) -> f32 {
    let mut sum = 0.0f32;
    for i in 0..FEAT_DIM {
        let d = a[i] - b[i];
        sum += d * d;
    }
    sqrtf(sum)
}
```

#### 4. EMA 签名更新

```rust
if slot.active {
    // 已激活：EMA 更新
    for f in 0..FEAT_DIM {
        slot.signature[f] = SIG_ALPHA * current_features[p][f]
            + (1.0 - SIG_ALPHA) * slot.signature[f];
    }
    slot.tracked_frames = slot.tracked_frames.saturating_add(1);
} else {
    // 新激活：直接赋值
    slot.signature = current_features[p];
    slot.active = true;
    slot.tracked_frames = 1;
}
slot.absent_frames = 0;
```

#### 5. ID 交换检测

```rust
for p in 0..n_det {
    let curr = assignment[p];
    let prev = self.prev_assignment[p];
    
    if prev != UNASSIGNED && curr != UNASSIGNED && curr != prev {
        self.swap_count += 1;
        let swap_val = (prev as f32) * 16.0 + (curr as f32);
        EVENTS[n_events] = (EVENT_PERSON_ID_SWAP, swap_val);
    }
}
```

---

## 关键代码路径与文件引用

### 当前文件

- `/home/sansha/Github/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/sig_mincut_person_match.rs`

### 依赖关系

#### 外部依赖

- `libm::sqrtf`：无标准库平方根函数

#### 模块注册

在 `lib.rs` 中注册：
```rust
// Signal Intelligence (wdp-sig-*, event IDs 680-727)
pub mod sig_mincut_person_match;
```

事件类型定义在 `lib.rs` 的 `event_types` 模块：
```rust
// sig_mincut_person_match (720-722)
pub const PERSON_ID_ASSIGNED: i32 = 720;
pub const PERSON_ID_SWAP: i32 = 721;
pub const MATCH_CONFIDENCE: i32 = 722;
```

### 调用路径

```
Host (ESP32) -> WASM3 Interpreter -> on_frame() -> 
    PersonMatcher::process_frame(amplitudes, variances, n_persons) -> 
        - extract_features()
        - greedy_assign()
        - swap detection
        - signature EMA update
        - slot timeout management
        - Event emission
```

---

## 依赖与外部交互

### 输入接口

| 输入 | 类型 | 说明 |
|------|------|------|
| amplitudes | `&[f32]` | 子载波幅度数据 |
| variances | `&[f32]` | 子载波方差数据 |
| n_persons | `usize` | 检测到的人数（来自上游检测） |

### 输出接口

| 输出 | 类型 | 说明 |
|------|------|------|
| 返回值 | `&[(i32, f32)]` | 事件元组数组 |

### 事件输出格式

```rust
// 典型输出
[(720, 0.98),   // PERSON_ID_ASSIGNED: ID=0, confidence=0.98
 (720, 1.95),   // PERSON_ID_ASSIGNED: ID=1, confidence=0.95
 (721, 17.0)]   // PERSON_ID_SWAP: prev=1, curr=0 (编码: 1*16+1=17)
```

### 置信度编码

```rust
// value = person_id + confidence * 0.01
// 例如：0.98 表示 ID=0, confidence=0.98
let confidence = if costs[p] < MAX_MATCH_DISTANCE {
    1.0 - costs[p] / MAX_MATCH_DISTANCE
} else { 0.0 };
let val = slot.person_id as f32 + confidence.min(0.99) * 0.01;
```

---

## 风险、边界与改进建议

### 已知风险

1. **贪婪匹配的次优性**
   - 贪婪算法时间复杂度 O(n³) 但可能非全局最优
   - 4x4 矩阵规模小，实际影响有限
   - 极端情况下可能产生错误匹配

2. **特征区分度依赖**
   - 依赖不同人员有不同的方差分布
   - 人员特征相似时（如并排站立）容易混淆

3. **静态事件缓冲区**
   ```rust
   static mut EVENTS: [(i32, f32); 8] = [(0, 0.0); 8];
   ```
   - 与之前模块相同的 unsafe 问题

4. **硬编码阈值**
   - MAX_MATCH_DISTANCE = 5.0 为固定值
   - 不同环境可能需要不同阈值

### 边界条件

| 边界 | 行为 |
|------|------|
| `n_sc < FEAT_DIM` | 返回空事件数组 |
| `n_persons = 0` | 仅更新缺席计数，可能触发超时释放 |
| `n_persons > MAX_PERSONS` | 截断到 4 人 |
| 所有 slot 占用且有新人员 | 强制分配到某个 slot（可能覆盖） |

### 改进建议

1. **使用完整 Hungarian 算法**
   - 对于 4x4 矩阵，完整 Hungarian 算法开销可接受
   - 保证全局最优匹配

2. **自适应阈值**
   - 根据历史匹配距离分布动态调整 MAX_MATCH_DISTANCE
   - 使用百分位数而非固定值

3. **特征增强**
   - 结合相位信息而不仅是方差
   - 使用时序特征（如移动模式）

4. **多假设跟踪（MHT）**
   - 维护多个可能的分配假设
   - 延迟决策直到有足够信息

5. **外观模型学习**
   - 使用在线学习更新特征提取器
   - 适应环境变化和人员姿态变化

### 性能特征

- **时间复杂度**：
  - 特征提取：O(n_sc * FEAT_DIM) ≈ O(256)
  - 贪婪匹配：O(MAX_PERSONS³) = O(64)
  - 总计：O(1) 固定开销
- **空间复杂度**：~1KB（结构体 + 临时数组）
- **典型执行时间**：5-8ms（ESP32-S3 @ 240MHz）

### 与其他模块的关系

- **上游**：
  - 接收来自人体检测模块的 `n_persons`
  - 需要预处理后的 `variances`（可能来自 `sig_coherence_gate`）
- **下游**：
  - 输出的稳定 ID 可用于 `spt_pagerank_influence` 进行影响力分析
  - 可与 `sig_flash_attention` 配合进行人员定位
- **协同**：ID 交换事件可触发 `lrn_meta_adapt` 进行参数调整

### 算法对比

| 特性 | 本实现 | 标准 Hungarian | DeepSORT |
|------|--------|----------------|----------|
| 复杂度 | O(n³) | O(n³) | O(n) |
| 最优性 | 贪婪（次优） | 最优 | 近似 |
| 外观特征 | 简单方差 | 任意 | 深度特征 |
| 时序模型 | 无 | 无 | Kalman |
| 适用平台 | 嵌入式 | 嵌入式/服务器 | 服务器 |
