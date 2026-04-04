# spt_micro_hnsw.rs 深度研究文档

## 场景与职责

`spt_micro_hnsw.rs` 是 WiFi-DensePose WASM Edge 模块中的空间推理（Spatial Reasoning）组件，实现了**微型的 HNSW（Hierarchical Navigable Small World）向量搜索索引**。该模块在设备上提供近似最近邻（ANN）搜索功能，用于 CSI 指纹匹配，支持最多 64 个 8 维参考向量的存储和查询，适用于无堆、no_std 的嵌入式环境。

### 核心应用场景

1. **CSI 指纹匹配**：将当前 CSI 特征与已知指纹库匹配
2. **位置识别**：通过向量搜索识别当前所在位置/区域
3. **姿态分类**：将 CSI 特征分类为预定义的姿态类别
4. **异常检测**：通过距离阈值识别未知/异常模式

### 部署环境

- **目标平台**：ESP32-S3 微控制器（WASM3 解释器）
- **编译目标**：`wasm32-unknown-unknown`
- **内存约束**：无堆（no_std）、固定大小数组
- **容量限制**：最多 64 个向量，8 维，每向量最多 4 个邻居

---

## 功能点目的

### 1. 单层 NSW 图结构

简化版 HNSW（仅单层）：
- 每个节点存储 8 维向量
- 最多 4 个邻居连接
- 使用入口点（entry point）开始搜索

### 2. 近似最近邻搜索

使用束搜索（beam search）策略：
- 束宽（BEAM_WIDTH）：4
- 最大跳数（MAX_HOPS）：8
- 贪婪扩展邻居，保留最近节点

### 3. 动态图构建

插入时动态构建邻居连接：
- 线性扫描找最近 MAX_NEIGHBORS 个节点
- 双向边连接
- 邻居满时替换最远邻居

### 4. 分类标签支持

每个向量可关联一个分类标签（u8）：
- 匹配距离小于阈值时返回标签
- 否则返回 CLASS_UNKNOWN (255)

### 5. 事件输出

| 事件 ID | 名称 | 含义 |
|---------|------|------|
| 765 | NEAREST_MATCH_ID | 最近匹配向量索引 |
| 766 | MATCH_DISTANCE | 匹配距离 |
| 767 | CLASSIFICATION | 分类标签（或 255=未知） |
| 768 | LIBRARY_SIZE | 库中向量数量 |

---

## 具体技术实现

### 关键数据结构

```rust
/// HNSW 节点
struct HnswNode {
    vec: [f32; DIM],              // 8 维向量
    neighbors: [u8; MAX_NEIGHBORS], // 邻居索引（u8 存储，最大 255）
    n_neighbors: u8,              // 实际邻居数
    label: u8,                    // 分类标签
}

impl HnswNode {
    const fn empty() -> Self {
        Self { 
            vec: [0.0; DIM], 
            neighbors: [0xFF; MAX_NEIGHBORS],  // 0xFF 表示无效
            n_neighbors: 0, 
            label: CLASS_UNKNOWN 
        }
    }
}

/// 微型 HNSW 索引
pub struct MicroHnsw {
    nodes: [HnswNode; MAX_VECTORS],  // 64 个节点
    n_vectors: usize,                 // 当前向量数
    entry_point: usize,               // 入口点索引
    frame_count: u32,                 // 帧计数
    last_nearest: usize,              // 最后最近邻索引
    last_distance: f32,               // 最后匹配距离
}

/// 常量定义
const MAX_VECTORS: usize = 64;     // 最大向量数
const DIM: usize = 8;              // 向量维度
const MAX_NEIGHBORS: usize = 4;    // 最大邻居数
const BEAM_WIDTH: usize = 4;       // 束搜索宽度
const MAX_HOPS: usize = 8;         // 最大搜索跳数
const CLASS_UNKNOWN: u8 = 255;     // 未知类别标记
const MATCH_THRESHOLD: f32 = 2.0;  // 匹配距离阈值

// 编译期断言：确保邻居索引可用 u8 存储
const _: () = assert!(MAX_VECTORS <= 255, "MAX_VECTORS must fit in u8");
```

### 核心算法流程

#### 1. L2 距离计算

```rust
/// 存储向量间的平方 L2 距离
fn l2_sq(a: &[f32; DIM], b: &[f32; DIM]) -> f32 {
    let mut s = 0.0f32;
    let mut i = 0;
    while i < DIM { 
        let d = a[i] - b[i]; 
        s += d * d; 
        i += 1; 
    }
    s
}

/// 存储向量与查询向量的 L2 距离
fn l2_query(stored: &[f32; DIM], query: &[f32]) -> f32 {
    let mut s = 0.0f32;
    let len = if query.len() < DIM { query.len() } else { DIM };
    let mut i = 0;
    while i < len { 
        let d = stored[i] - query[i]; 
        s += d * d; 
        i += 1; 
    }
    sqrtf(s)
}
```

#### 2. 向量插入

```rust
pub fn insert(&mut self, vec: &[f32], label: u8) -> Option<usize> {
    if self.n_vectors >= MAX_VECTORS { return None; }
    
    let idx = self.n_vectors;
    let dim = vec.len().min(DIM);
    
    // 复制向量数据
    let mut i = 0;
    while i < dim { self.nodes[idx].vec[i] = vec[i]; i += 1; }
    self.nodes[idx].label = label;
    self.nodes[idx].n_neighbors = 0;
    self.n_vectors += 1;
    
    // 第一个向量设为入口点
    if self.entry_point == usize::MAX {
        self.entry_point = idx;
        return Some(idx);
    }
    
    // 找最近 MAX_NEIGHBORS 个现有节点（线性扫描）
    let mut nearest = [(f32::MAX, 0usize); MAX_NEIGHBORS];
    let mut i = 0;
    while i < idx {
        let d = sqrtf(l2_sq(&self.nodes[idx].vec, &self.nodes[i].vec));
        let mut slot = 0;
        while slot < MAX_NEIGHBORS {
            if d < nearest[slot].0 {
                // 插入排序
                let mut k = MAX_NEIGHBORS - 1;
                while k > slot { nearest[k] = nearest[k - 1]; k -= 1; }
                nearest[slot] = (d, i);
                break;
            }
            slot += 1;
        }
        i += 1;
    }
    
    // 添加双向边
    let mut slot = 0;
    while slot < MAX_NEIGHBORS {
        if nearest[slot].0 >= f32::MAX { break; }
        let ni = nearest[slot].1;
        self.add_edge(idx, ni);
        self.add_edge(ni, idx);
        slot += 1;
    }
    
    Some(idx)
}
```

#### 3. 边添加（带替换策略）

```rust
fn add_edge(&mut self, from: usize, to: usize) {
    let nn = self.nodes[from].n_neighbors as usize;
    
    if nn >= MAX_NEIGHBORS {
        // 邻居已满，替换最远邻居
        let new_d = l2_sq(&self.nodes[from].vec, &self.nodes[to].vec);
        let mut worst_slot = 0usize;
        let mut worst_d = 0.0f32;
        
        let mut i = 0;
        while i < MAX_NEIGHBORS {
            let ni = self.nodes[from].neighbors[i] as usize;
            if ni < MAX_VECTORS {
                let d = l2_sq(&self.nodes[from].vec, &self.nodes[ni].vec);
                if d > worst_d { worst_d = d; worst_slot = i; }
            }
            i += 1;
        }
        
        if new_d < worst_d { 
            self.nodes[from].neighbors[worst_slot] = to as u8; 
        }
    } else {
        // 检查是否已存在
        let mut i = 0;
        while i < nn {
            if self.nodes[from].neighbors[i] as usize == to { return; }
            i += 1;
        }
        // 添加新邻居
        self.nodes[from].neighbors[nn] = to as u8;
        self.nodes[from].n_neighbors += 1;
    }
}
```

#### 4. 近似最近邻搜索（束搜索）

```rust
pub fn search(&self, query: &[f32]) -> (usize, f32) {
    if self.n_vectors == 0 { return (usize::MAX, f32::MAX); }
    
    // 初始化束：从入口点开始
    let mut beam = [(f32::MAX, 0usize); BEAM_WIDTH];
    beam[0] = (l2_query(&self.nodes[self.entry_point].vec, query), self.entry_point);
    
    // 访问标记
    let mut visited = [false; MAX_VECTORS];
    visited[self.entry_point] = true;
    
    // 束搜索
    let mut hop = 0;
    while hop < MAX_HOPS {
        let mut improved = false;
        let mut b = 0;
        
        while b < BEAM_WIDTH {
            if beam[b].0 >= f32::MAX { break; }
            let node = &self.nodes[beam[b].1];
            
            // 扩展所有邻居
            let mut n = 0;
            while n < node.n_neighbors as usize {
                let ni = node.neighbors[n] as usize;
                if ni < self.n_vectors && !visited[ni] {
                    visited[ni] = true;
                    let d = l2_query(&self.nodes[ni].vec, query);
                    
                    // 插入束（保持有序）
                    let mut slot = 0;
                    while slot < BEAM_WIDTH {
                        if d < beam[slot].0 {
                            let mut k = BEAM_WIDTH - 1;
                            while k > slot { beam[k] = beam[k - 1]; k -= 1; }
                            beam[slot] = (d, ni);
                            improved = true;
                            break;
                        }
                        slot += 1;
                    }
                }
                n += 1;
            }
            b += 1;
        }
        
        if !improved { break; }
        hop += 1;
    }
    
    (beam[0].1, beam[0].0)  // 返回最近邻
}
```

#### 5. 帧处理与分类

```rust
pub fn process_frame(&mut self, features: &[f32]) -> &[(i32, f32)] {
    self.frame_count += 1;
    
    if self.n_vectors == 0 {
        EMPTY[0] = (EVENT_LIBRARY_SIZE, 0.0);
        return &EMPTY[..1];
    }
    
    // 搜索最近邻
    let (nearest_id, distance) = self.search(features);
    self.last_nearest = nearest_id;
    self.last_distance = distance;
    
    // 分类决策
    let label = if nearest_id < self.n_vectors && distance < MATCH_THRESHOLD {
        self.nodes[nearest_id].label
    } else { 
        CLASS_UNKNOWN 
    };
    
    // 发出事件
    EVENTS[0] = (EVENT_NEAREST_MATCH_ID, nearest_id as f32);
    EVENTS[1] = (EVENT_MATCH_DISTANCE, distance);
    EVENTS[2] = (EVENT_CLASSIFICATION, label as f32);
    EVENTS[3] = (EVENT_LIBRARY_SIZE, self.n_vectors as f32);
    
    &EVENTS[..4]
}
```

---

## 关键代码路径与文件引用

### 当前文件

- `/home/sansha/Github/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/spt_micro_hnsw.rs`

### 依赖关系

#### 外部依赖

- `libm::sqrtf`：无标准库平方根函数

#### 模块注册

在 `lib.rs` 中注册：
```rust
// Spatial Reasoning (wdp-spt-*, event IDs 760-773)
pub mod spt_micro_hnsw;
```

事件类型定义在 `lib.rs` 的 `event_types` 模块：
```rust
// spt_micro_hnsw (765-768)
pub const NEAREST_MATCH_ID: i32 = 765;
pub const HNSW_MATCH_DISTANCE: i32 = 766;
pub const CLASSIFICATION: i32 = 767;
pub const LIBRARY_SIZE: i32 = 768;
```

### 调用路径

```
Host (ESP32) -> WASM3 Interpreter -> on_frame() -> 
    MicroHnsw::process_frame(features) -> 
        - search() -> beam search
        - classification
        - Event emission

// 或用于库构建阶段
MicroHnsw::insert(vec, label) -> 
    - linear scan for nearest
    - add_edge() for graph construction
```

---

## 依赖与外部交互

### 输入接口

| 输入 | 类型 | 说明 |
|------|------|------|
| features（process_frame） | `&[f32]` | 查询特征向量 |
| vec（insert） | `&[f32]` | 待插入向量 |
| label（insert） | `u8` | 分类标签 |

### 输出接口

| 输出 | 类型 | 说明 |
|------|------|------|
| search 返回值 | `(usize, f32)` | （最近邻索引，距离） |
| process_frame 返回值 | `&[(i32, f32)]` | 事件数组 |
| insert 返回值 | `Option<usize>` | 插入索引或 None（已满） |

### 事件输出格式

```rust
// 典型输出
[(765, 5.0),    // NEAREST_MATCH_ID: 最近邻是索引 5
 (766, 0.85),   // MATCH_DISTANCE: 距离 0.85
 (767, 3.0),    // CLASSIFICATION: 标签 3（或 255=未知）
 (768, 32.0)]   // LIBRARY_SIZE: 库中有 32 个向量
```

---

## 风险、边界与改进建议

### 已知风险

1. **单层结构限制**
   - 标准 HNSW 有多层结构，本实现仅单层
   - 搜索复杂度 O(log N) 退化为 O(N) 最坏情况
   - 64 个向量规模小，实际影响有限

2. **线性扫描构建**
   - 插入时线性扫描所有现有节点找最近邻
   - 插入第 N 个向量需要 O(N) 距离计算
   - 构建 64 向量库需要约 2000 次距离计算

3. **入口点固定**
   - 入口点固定为第一个插入的向量
   - 如果入口点远离查询区域，搜索效率降低

4. **邻居替换策略简单**
   - 仅基于距离替换最远邻居
   - 未考虑图的连通性和导航性

5. **静态事件缓冲区**
   ```rust
   static mut EVENTS: [(i32, f32); 4] = [(0, 0.0); 4];
   static mut EMPTY: [(i32, f32); 1] = [(0, 0.0); 1];
   ```

### 边界条件

| 边界 | 行为 |
|------|------|
| `n_vectors = 0` | search 返回 (MAX, MAX)，process_frame 仅返回 LIBRARY_SIZE |
| `n_vectors >= MAX_VECTORS` | insert 返回 None |
| `query.len() < DIM` | 仅计算前 query.len() 维的距离 |
| `distance >= MATCH_THRESHOLD` | 分类返回 CLASS_UNKNOWN (255) |
| 邻居已满 | 替换距离最远的现有邻居 |

### 改进建议

1. **多层 HNSW**
   - 实现 2-3 层结构
   - 顶层稀疏，底层密集
   - 提高大规模数据的搜索效率

2. **动态入口点选择**
   - 定期重新计算中心点作为入口点
   - 或使用多个入口点

3. **增量式库构建优化**
   - 批量插入时优化邻居选择
   - 使用近似最近邻加速构建

4. **距离度量选择**
   - 当前使用 L2 距离
   - 可考虑余弦相似度（如果方向比幅度重要）
   - 或马氏距离（如果考虑特征相关性）

5. **邻居质量优化**
   - 实现 HNSW 的启发式邻居选择（heuristic）
   - 考虑邻居的多样性，避免局部聚集

6. **量化压缩**
   - 向量使用 8-bit 或 16-bit 量化
   - 减少内存占用，可能提高缓存效率

### 性能特征

- **插入复杂度**：
  - 距离计算：O(N)（N = 当前向量数）
  - 邻居连接：O(MAX_NEIGHBORS²)
  - 总计：O(N)
- **搜索复杂度**：
  - 最坏情况：O(N)（遍历所有节点）
  - 典型情况：O(log N)（通过图导航）
- **空间复杂度**：~3KB（64 × (32 + 4 + 开销)）
- **典型执行时间**：
  - 搜索：< 1ms
  - 插入：< 2ms（当库满时）

### 与其他模块的关系

- **上游**：
  - 接收来自 `sig_mincut_person_match` 或 `sig_flash_attention` 的特征
  - 特征通常是 8 维 CSI 统计量
- **下游**：
  - 分类结果可用于触发特定应用逻辑
  - 距离可用于 `lrn_anomaly_attractor` 进行异常检测
- **协同**：
  - 与 `spt_pagerank_influence` 配合：识别人体后再分类姿态
  - 与 `lrn_dtw_gesture_learn` 配合：学习新的指纹模式

### 算法对比

| 特性 | MicroHNSW | 标准 HNSW | 线性扫描 | KD-Tree |
|------|-----------|-----------|----------|---------|
| 内存 | 3KB | 10KB+ | 2KB | 4KB |
| 搜索 | O(log N) | O(log N) | O(N) | O(log N) |
| 构建 | O(N²) | O(N log N) | O(1) | O(N log N) |
| 动态 | 是 | 是 | 是 | 难 |
| 维度 | 低维 | 中高维 | 任意 | 低维 |
| 平台 | 嵌入式 | 服务器 | 嵌入式 | 嵌入式/服务器 |

### 使用示例

```rust
// 创建索引
let mut hnsw = MicroHnsw::new();

// 插入训练样本
hnsw.insert(&[1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], 1);  // 类别 1
hnsw.insert(&[0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], 2);  // 类别 2
// ... 更多样本

// 实时分类
loop {
    let features = extract_csi_features();  // 从 CSI 提取特征
    let events = hnsw.process_frame(&features);
    // events[2].1 是分类标签
}
```
