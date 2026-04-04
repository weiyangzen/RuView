# spt_pagerank_influence.rs 深度研究文档

## 场景与职责

`spt_pagerank_influence.rs` 是 WiFi-DensePose WASM Edge 模块中的空间推理（Spatial Reasoning）组件，实现了**基于 PageRank 算法的多人体影响力分析**。该模块将最多 4 个人建模为图节点，通过 CSI 子载波相位数据的互相关构建加权邻接矩阵，运行 PageRank 幂迭代识别人群中的主导人物（最具影响力的人）。

### 核心应用场景

1. **主导人物识别**：在多人场景中识别主要活动者
2. **群体动力学分析**：分析人与人之间的相互影响
3. **注意力焦点检测**：识别人群中引起关注的人物
4. **社交互动分析**：量化人与人之间的关联强度

### 部署环境

- **目标平台**：ESP32-S3 微控制器（WASM3 解释器）
- **编译目标**：`wasm32-unknown-unknown`
- **性能预算**：Standard（< 5ms 每帧）
- **算法来源**：Google PageRank 算法（用于图节点重要性排序）

---

## 功能点目的

### 1. 互相关图构建

将 CSI 相位数据按人数分段，计算每对人之间的归一化互相关：
```
corr(i,j) = |sum(phase_i * phase_j)| / (norm_i * norm_j)
```

### 2. PageRank 幂迭代

标准 PageRank 算法：
```
r_{k+1} = d * M * r_k + (1-d)/N
```

其中：
- d：阻尼因子（0.85）
- M：列归一化的转移矩阵
- N：人数
- r：PageRank 向量（重要性分数）

### 3. 影响力变化检测

比较当前帧和上一帧的 PageRank 值：
- 如果某人的排名变化超过阈值（0.05），发出变化事件
- 编码格式：`person_id + delta`（delta 限制在 ±0.49）

### 4. EMA 平滑（外部可选）

虽然模块本身不使用 EMA，但建议调用者对输出进行平滑。

### 5. 事件输出

| 事件 ID | 名称 | 含义 |
|---------|------|------|
| 760 | DOMINANT_PERSON | 主导人物索引（0-3） |
| 761 | INFLUENCE_SCORE | 主导人物的 PageRank 分数 |
| 762 | INFLUENCE_CHANGE | 影响力变化事件（编码格式） |

---

## 具体技术实现

### 关键数据结构

```rust
/// PageRank 影响力跟踪器
pub struct PageRankInfluence {
    /// 加权邻接矩阵（行优先，adj[i][j] = 人 i 与人 j 的相关性）
    adj: [[f32; MAX_PERSONS]; MAX_PERSONS],
    /// 当前 PageRank 向量
    rank: [f32; MAX_PERSONS],
    /// 上一帧 PageRank（用于变化检测）
    prev_rank: [f32; MAX_PERSONS],
    /// 当前跟踪人数
    n_persons: usize,
    /// 帧计数
    frame_count: u32,
}

/// 常量定义
const MAX_PERSONS: usize = 4;      // 最大人数
const SC_PER_PERSON: usize = 8;    // 每人分配的子载波数
const MAX_SC: usize = MAX_PERSONS * SC_PER_PERSON;  // 最大子载波数（32）
const DAMPING: f32 = 0.85;         // PageRank 阻尼因子
const PR_ITERS: usize = 10;        // 幂迭代次数
const ALPHA: f32 = 0.15;           // EMA 平滑因子（注释中提及，未实际使用）
const CHANGE_THRESHOLD: f32 = 0.05; // 变化检测阈值
```

### 核心算法流程

#### 1. 互相关计算

```rust
fn cross_correlation(&self, phases: &[f32], n_sc: usize, a: usize, b: usize) -> f32 {
    let a_start = a * SC_PER_PERSON;
    let b_start = b * SC_PER_PERSON;
    let a_end = (a_start + SC_PER_PERSON).min(n_sc);
    let b_end = (b_start + SC_PER_PERSON).min(n_sc);
    let len = (a_end - a_start).min(b_end - b_start);
    
    if len == 0 { return 0.0; }
    
    let mut dot = 0.0f32;
    let mut norm_a = 0.0f32;
    let mut norm_b = 0.0f32;
    
    for k in 0..len {
        let pa = phases[a_start + k];
        let pb = phases[b_start + k];
        dot += pa * pb;
        norm_a += pa * pa;
        norm_b += pb * pb;
    }
    
    let denom = sqrtf(norm_a) * sqrtf(norm_b);
    if denom < 1e-9 { return 0.0; }
    
    fabsf(dot) / denom  // 归一化互相关 [0, 1]
}
```

#### 2. 邻接矩阵构建

```rust
fn build_adjacency(&mut self, phases: &[f32], n_sc: usize, np: usize) {
    for i in 0..np {
        for j in (i + 1)..np {
            let corr = self.cross_correlation(phases, n_sc, i, j);
            self.adj[i][j] = corr;
            self.adj[j][i] = corr;  // 对称矩阵
        }
        self.adj[i][i] = 0.0;  // 无自环
    }
}
```

#### 3. PageRank 幂迭代

```rust
fn power_iteration(&mut self, np: usize) {
    // 保存上一帧排名
    for i in 0..np {
        self.prev_rank[i] = self.rank[i];
    }
    
    // 列归一化邻接矩阵 -> 转移矩阵 M
    let mut col_sum = [0.0f32; MAX_PERSONS];
    for j in 0..np {
        let mut s = 0.0f32;
        for i in 0..np {
            s += self.adj[i][j];
        }
        col_sum[j] = s;
    }
    
    let base = (1.0 - DAMPING) / (np as f32);  // 随机跳转概率
    
    // 幂迭代
    for _iter in 0..PR_ITERS {
        let mut new_rank = [0.0f32; MAX_PERSONS];
        
        for i in 0..np {
            let mut weighted = 0.0f32;
            for j in 0..np {
                if col_sum[j] > 1e-9 {
                    weighted += (self.adj[i][j] / col_sum[j]) * self.rank[j];
                }
            }
            new_rank[i] = DAMPING * weighted + base;
        }
        
        // 归一化（使排名和为 1）
        let mut total = 0.0f32;
        for i in 0..np { total += new_rank[i]; }
        if total > 1e-9 {
            for i in 0..np { new_rank[i] /= total; }
        }
        
        // 更新排名
        for i in 0..np {
            self.rank[i] = new_rank[i];
        }
    }
}
```

#### 4. 事件构建

```rust
fn build_events(&self, np: usize) -> &[(i32, f32)] {
    static mut EVENTS: [(i32, f32); 8] = [(0, 0.0); 8];
    let mut n = 0usize;
    
    // 找主导人物（排名最高）
    let mut best_idx = 0usize;
    let mut best_rank = self.rank[0];
    for i in 1..np {
        if self.rank[i] > best_rank {
            best_rank = self.rank[i];
            best_idx = i;
        }
    }
    
    // 发出主导人物事件
    EVENTS[n] = (EVENT_DOMINANT_PERSON, best_idx as f32);
    n += 1;
    
    // 发出影响力分数事件
    EVENTS[n] = (EVENT_INFLUENCE_SCORE, best_rank);
    n += 1;
    
    // 检测并发出变化事件
    for i in 0..np {
        let delta = self.rank[i] - self.prev_rank[i];
        if fabsf(delta) > CHANGE_THRESHOLD && n < 8 {
            // 编码：整数部分 = person_id，小数部分 = delta（限制在 ±0.49）
            let encoded = i as f32 + delta.clamp(-0.49, 0.49);
            EVENTS[n] = (EVENT_INFLUENCE_CHANGE, encoded);
            n += 1;
        }
    }
    
    &EVENTS[..n]
}
```

#### 5. 主处理流程

```rust
pub fn process_frame(&mut self, phases: &[f32], n_persons: usize) -> &[(i32, f32)] {
    // 人数限制在 1-4
    let np = if n_persons < 1 { 1 } 
             else if n_persons > MAX_PERSONS { MAX_PERSONS } 
             else { n_persons };
    self.n_persons = np;
    self.frame_count += 1;
    
    let n_sc = phases.len().min(MAX_SC);
    if n_sc < SC_PER_PERSON {
        return &[];  // 子载波不足
    }
    
    // 1. 从互相关构建邻接矩阵
    self.build_adjacency(phases, n_sc, np);
    
    // 2. 运行 PageRank 幂迭代
    self.power_iteration(np);
    
    // 3. 构建并返回事件
    self.build_events(np)
}
```

---

## 关键代码路径与文件引用

### 当前文件

- `/home/sansha/Github/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/spt_pagerank_influence.rs`

### 依赖关系

#### 外部依赖

- `libm::{fabsf, sqrtf}`：无标准库数学函数

#### 模块注册

在 `lib.rs` 中注册：
```rust
// Spatial Reasoning (wdp-spt-*, event IDs 760-773)
pub mod spt_pagerank_influence;
```

事件类型定义在 `lib.rs` 的 `event_types` 模块：
```rust
// spt_pagerank_influence (760-762)
pub const DOMINANT_PERSON: i32 = 760;
pub const INFLUENCE_SCORE: i32 = 761;
pub const INFLUENCE_CHANGE: i32 = 762;
```

### 调用路径

```
Host (ESP32) -> WASM3 Interpreter -> on_frame() -> 
    PageRankInfluence::process_frame(phases, n_persons) -> 
        - build_adjacency() -> cross_correlation()
        - power_iteration()
        - build_events()
        - Event emission
```

---

## 依赖与外部交互

### 输入接口

| 输入 | 类型 | 说明 |
|------|------|------|
| phases | `&[f32]` | 子载波相位数据（最多 32 个） |
| n_persons | `usize` | 检测到的人数 |

### 输出接口

| 输出 | 类型 | 说明 |
|------|------|------|
| 返回值 | `&[(i32, f32)]` | 事件元组数组 |
| rank() | `f32` | 指定人物的 PageRank 分数 |
| dominant_person() | `usize` | 主导人物索引 |

### 事件输出格式

```rust
// 典型输出（2人场景）
[(760, 0.0),    // DOMINANT_PERSON: 人物 0 是主导
 (761, 0.65),   // INFLUENCE_SCORE: 影响力分数 0.65
 (762, 0.12),   // INFLUENCE_CHANGE: 人物 0 变化 +0.12
 (762, 1.08)]   // INFLUENCE_CHANGE: 人物 1 变化 +0.08
```

### 变化事件编码

```rust
// value = person_id + delta
// 例如：0.12 表示 person 0 增加了 0.12
//       1.08 表示 person 1 增加了 0.08
let person_id = value as i32;  // 整数部分
let delta = value - person_id as f32;  // 小数部分
```

---

## 风险、边界与改进建议

### 已知风险

1. **固定子载波分配**
   - 假设每人分配 8 个子载波（SC_PER_PERSON）
   - 实际 CSI 子载波分布可能不均匀
   - 人员位置变化时，固定分配可能不准确

2. **互相关局限性**
   - 仅使用相位数据的互相关
   - 未考虑幅度信息
   - 归一化互相关对线性缩放不变，但可能对非线性变换敏感

3. **PageRank 参数固定**
   - DAMPING = 0.85 为标准值，但可能不适合所有场景
   - PR_ITERS = 10 可能不足或过度

4. **静态事件缓冲区**
   ```rust
   static mut EVENTS: [(i32, f32); 8] = [(0, 0.0); 8];
   ```

5. **对称邻接矩阵**
   - 假设影响是对称的（A 影响 B 等于 B 影响 A）
   - 实际社交互动可能不对称

### 边界条件

| 边界 | 行为 |
|------|------|
| `n_persons < 1` | 设为 1 |
| `n_persons > 4` | 截断到 4 |
| `phases.len() < 8` | 返回空事件数组 |
| `phases.len() > 32` | 截断到 32 |
| 所有人相位为零 | 互相关为 0，PageRank 均匀分布 |

### 改进建议

1. **自适应子载波分配**
   - 根据人员实际位置动态分配子载波
   - 使用 `sig_flash_attention` 的注意力权重指导分配

2. **非对称影响模型**
   - 使用有向图代替无向图
   - 例如：运动检测可作为影响方向指标

3. **时序 PageRank**
   - 引入时间衰减因子
   - 近期互动比远期互动权重更高

4. **多模态相关性**
   - 结合相位和幅度信息
   - 或使用更复杂的相似度度量（如相干性）

5. **自适应迭代次数**
   - 根据收敛速度动态调整 PR_ITERS
   - 设置收敛阈值，提前退出

6. **群体结构检测**
   - 使用谱聚类识别子群体
   - 分析群体间的交互模式

### 性能特征

- **时间复杂度**：
  - 互相关计算：O(MAX_PERSONS² × SC_PER_PERSON) = O(128)
  - PageRank 迭代：O(PR_ITERS × MAX_PERSONS²) = O(160)
  - 总计：O(1) 固定开销
- **空间复杂度**：~200 字节
- **典型执行时间**：< 3ms（ESP32-S3 @ 240MHz）

### 与其他模块的关系

- **上游**：
  - 接收来自 `sig_mincut_person_match` 的 `n_persons`
  - 接收预处理后的相位数据
- **下游**：
  - 主导人物信息可用于聚焦其他分析模块
  - 影响力变化可触发 `lrn_meta_adapt` 进行参数调整
- **协同**：
  - 与 `sig_flash_attention` 配合：空间焦点 + 社交影响力
  - 与 `spt_micro_hnsw` 配合：人群识别 + 个体分类

### 算法理论基础

**PageRank 原理**：
```
PR(u) = (1-d)/N + d * sum(PR(v)/L(v)) for v in links_to(u)
```

其中：
- PR(u)：节点 u 的 PageRank 值
- d：阻尼因子（随机跳转概率）
- N：总节点数
- L(v)：节点 v 的出链数

**在本模块中的应用**：
- 节点 = 人
- 边权重 = CSI 互相关（活动相似度）
- 高 PageRank = 与他人活动高度相关的人

### 使用示例

```rust
// 创建跟踪器
let mut pr = PageRankInfluence::new();

// 实时处理
loop {
    let phases = get_csi_phases();  // 获取 CSI 相位
    let n_persons = detect_persons();  // 检测人数
    
    let events = pr.process_frame(&phases, n_persons);
    
    // 解析事件
    for (event_id, value) in events {
        match event_id {
            760 => println!("主导人物: {}", value as i32),
            761 => println!("影响力分数: {:.2}", value),
            762 => {
                let person = value as i32;
                let delta = value - person as f32;
                println!("人物 {} 影响力变化: {:+.2}", person, delta);
            }
            _ => {}
        }
    }
}
```
