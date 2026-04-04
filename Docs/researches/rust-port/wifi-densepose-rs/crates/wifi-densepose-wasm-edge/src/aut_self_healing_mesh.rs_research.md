# aut_self_healing_mesh.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`aut_self_healing_mesh.rs` 是 ADR-041 Autonomous Systems 类别的自愈合网格监控组件，实现基于 Stoer-Wagner 最小割算法的网格拓扑分析。该模块在 ESP32-S3 的 WASM3 解释器上运行，用于监控多节点 CSI 相干性并检测脆弱拓扑。

### 1.2 核心职责
- **节点质量监控**: EMA 平滑各节点相干性评分
- **拓扑脆弱性检测**: 使用 Stoer-Wagner 算法计算最小割
- **自愈决策支持**: 识别需要重新配置的脆弱节点
- **覆盖度评估**: 计算整体网格覆盖质量

### 1.3 应用场景
| 场景 | 监控目标 |
|------|----------|
| 大规模智能家居 | 多路由器/传感器节点健康 |
| 工业物联网 | 设备网格网络稳定性 |
| 智能建筑 | 楼层/区域间连接质量 |
| 应急响应 | 临时网格网络可靠性 |

### 1.4 核心概念
- **节点质量 (Node Quality)**: 单个节点的 CSI 相干性评分 [0, 1]
- **边权重 (Edge Weight)**: 两节点间连接质量 = min(quality_i, quality_j)
- **最小割 (Min-Cut)**: 将图分割为两部分的最小边权和
- **脆弱性阈值**: min-cut < 0.3 视为脆弱拓扑

---

## 2. 功能点目的

### 2.1 节点质量跟踪
- **目的**: 平滑各节点的瞬时相干性测量
- **机制**: EMA (指数移动平均) 平滑
- **公式**: `Q_new = α * coherence + (1-α) * Q_old`
- **α 值**: 0.15（约 6 帧时间常数）

### 2.2 最小割计算
- **目的**: 检测网格中的瓶颈连接
- **算法**: Stoer-Wagner 全局最小割
- **复杂度**: O(n³) = 512 操作 (n ≤ 8)
- **输出**: 最小割值 + 最弱节点标识

### 2.3 自愈状态机
- **目的**: 管理网格从脆弱到健康的转换
- **状态**: 
  - `healing = false`: 健康状态
  - `healing = true`: 脆弱状态，需要干预
- **阈值**: 
  - 脆弱: min-cut < 0.3
  - 恢复: min-cut > 0.6

### 2.4 事件系统
| 事件 ID | 事件名称 | 触发条件 | 值含义 |
|---------|----------|----------|--------|
| 885 | NODE_DEGRADED | min-cut < 0.3 | 最弱节点 ID |
| 886 | MESH_RECONFIGURE | 脆弱状态 | 最小割值 |
| 887 | COVERAGE_SCORE | 每帧 | 平均质量 [0,1] |
| 888 | HEALING_COMPLETE | 恢复状态 | 最小割值 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
pub struct SelfHealingMesh {
    // 节点状态
    node_quality: [f32; MAX_NODES],      // EMA 平滑质量
    node_init: [bool; MAX_NODES],        // 初始化标志
    
    // 拓扑结构
    adj: [[f32; MAX_NODES]; MAX_NODES],  // 加权邻接矩阵
    n_active: usize,                     // 活跃节点数
    
    // 分析状态
    prev_mincut: f32,                    // 上一帧最小割
    healing: bool,                       // 自愈状态
    weakest: u8,                         // 最弱节点索引
    
    frame_count: u32,                    // 帧计数
}
```

### 3.2 关键常量
```rust
const MAX_NODES: usize = 8;           // 最大节点数
const QUALITY_ALPHA: f32 = 0.15;      // EMA 平滑因子
const MINCUT_FRAGILE: f32 = 0.3;      // 脆弱阈值
const MINCUT_HEALTHY: f32 = 0.6;      // 健康阈值
const NO_NODE: u8 = 0xFF;             // 无效节点标记
const MAX_EVENTS: usize = 6;          // 最大事件数
```

### 3.3 关键流程

#### 3.3.1 节点质量更新
```rust
pub fn update_node_quality(&mut self, id: usize, coherence: f32) {
    if id >= MAX_NODES { return; }
    if !self.node_init[id] {
        self.node_quality[id] = coherence;  // 首次直接赋值
        self.node_init[id] = true;
    } else {
        // EMA 平滑
        self.node_quality[id] = 
            QUALITY_ALPHA * coherence + (1.0 - QUALITY_ALPHA) * self.node_quality[id];
    }
}
```

#### 3.3.2 主处理流程
```rust
pub fn process_frame(&mut self, node_qualities: &[f32]) -> &[(i32, f32)] {
    // 1. 更新各节点质量
    for i in 0..n { self.update_node_quality(i, node_qualities[i]); }
    
    // 2. 构建邻接矩阵
    for i in 0..n {
        for j in (i+1)..n {
            let w = min_f32(self.node_quality[i], self.node_quality[j]);
            self.adj[i][j] = w;
            self.adj[j][i] = w;  // 对称
        }
    }
    
    // 3. 计算覆盖度
    let coverage = sum(node_quality) / n;
    emit EVENT_COVERAGE_SCORE(coverage);
    
    // 4. Stoer-Wagner 最小割
    let (mincut, cut_node) = self.stoer_wagner(n);
    
    // 5. 状态机转换
    if mincut < MINCUT_FRAGILE {
        if !self.healing { self.healing = true; }
        self.weakest = cut_node;
        emit EVENT_NODE_DEGRADED(cut_node);
        emit EVENT_MESH_RECONFIGURE(mincut);
    } else if self.healing && mincut >= MINCUT_HEALTHY {
        self.healing = false;
        self.weakest = NO_NODE;
        emit EVENT_HEALING_COMPLETE(mincut);
    }
    
    self.prev_mincut = mincut;
}
```

#### 3.3.3 Stoer-Wagner 算法
```rust
fn stoer_wagner(&self, n: usize) -> (f32, u8) {
    // 复制邻接矩阵（算法会修改）
    let mut adj = self.adj.clone();
    let mut merged = [false; MAX_NODES];
    let mut global_min = f32::MAX;
    let mut global_node: u8 = 0;
    
    // 主循环: n-1 次合并
    for _phase in 0..(n - 1) {
        // 初始化: 找到起始节点
        let mut in_a = [false; MAX_NODES];
        let mut w = [0.0f32; MAX_NODES];
        let mut start = 0;
        for i in 0..n { if !merged[i] { start = i; break; } }
        
        in_a[start] = true;
        for j in 0..n {
            if !merged[j] && j != start { w[j] = adj[start][j]; }
        }
        
        let mut prev = start;
        let mut last = start;
        let mut cut_of_phase = 0.0f32;
        
        // 扩展集合 A，每次加入权重最大的节点
        let active = count(!merged);
        for _step in 1..active {
            // 找到不在 A 中且权重最大的节点
            let mut best = n;
            let mut best_w = -1.0f32;
            for j in 0..n {
                if !merged[j] && !in_a[j] && w[j] > best_w {
                    best_w = w[j]; best = j;
                }
            }
            if best >= n { break; }
            
            prev = last; last = best;
            in_a[best] = true;
            cut_of_phase = best_w;
            
            // 更新权重
            for j in 0..n {
                if !merged[j] && !in_a[j] { w[j] += adj[best][j]; }
            }
        }
        
        // 更新全局最小割
        if cut_of_phase < global_min {
            global_min = cut_of_phase;
            global_node = last as u8;
        }
        
        // 合并 last 到 prev
        if prev != last {
            for j in 0..n {
                if j != prev && j != last && !merged[j] {
                    adj[prev][j] += adj[last][j];
                    adj[j][prev] += adj[j][last];
                }
            }
            merged[last] = true;
        }
    }
    
    (global_min, global_node)
}
```

### 3.4 算法详解

#### 3.4.1 Stoer-Wagner 算法原理
Stoer-Wagner 是一种全局最小割算法：

1. **阶段 (Phase)**: 每次迭代找到一个最小 s-t 割
2. **合并 (Merge)**: 将割的两侧合并为一个节点
3. **重复**: 重复 n-1 次直到只剩一个节点
4. **最小值**: 所有阶段割值的最小值即为全局最小割

#### 3.4.2 时间复杂度分析
- **单次阶段**: O(n²) 查找最大权重节点
- **总复杂度**: O(n³) = 512 (n=8)
- **实际性能**: 远 < 5ms 预算

#### 3.4.3 EMA 平滑特性
```
时间常数 τ ≈ 1/α = 6.67 帧
半衰期 t_50 ≈ τ * ln(2) ≈ 4.6 帧
稳态响应: 对阶跃输入，Q_final = coherence
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/
├── src/
│   ├── aut_self_healing_mesh.rs  # 本模块
│   ├── aut_psycho_symbolic.rs    # 相关自主系统模块
│   ├── lib.rs                     # 模块导出和事件定义
│   └── ...
└── tests/
    └── vendor_modules_test.rs     # 集成测试
```

### 4.2 关键代码路径

#### 4.2.1 初始化路径
```rust
// aut_self_healing_mesh.rs:50-61
pub const fn new() -> Self {
    Self {
        node_quality: [0.0; MAX_NODES],
        node_init: [false; MAX_NODES],
        adj: [[0.0; MAX_NODES]; MAX_NODES],
        n_active: 0,
        prev_mincut: 1.0,
        healing: false,
        weakest: NO_NODE,
        frame_count: 0,
    }
}
```

#### 4.2.2 主处理路径
```rust
// aut_self_healing_mesh.rs:78-133
pub fn process_frame(&mut self, node_qualities: &[f32]) -> &[(i32, f32)]
```

#### 4.2.3 在 lib.rs 中的事件定义
```rust
// lib.rs:544-548
pub const NODE_DEGRADED: i32 = 885;
pub const MESH_RECONFIGURE: i32 = 886;
pub const COVERAGE_SCORE: i32 = 887;
pub const HEALING_COMPLETE: i32 = 888;
```

### 4.3 测试覆盖
```rust
// aut_self_healing_mesh.rs:234-373
#[cfg(test)]
mod tests {
    #[test]
    fn test_const_constructor() { ... }
    #[test]
    fn test_healthy_mesh() { ... }
    #[test]
    fn test_fragile_mesh() { ... }
    #[test]
    fn test_healing_recovery() { ... }
    #[test]
    fn test_two_nodes() { ... }
    #[test]
    fn test_single_node_skipped() { ... }
    #[test]
    fn test_eight_nodes() { ... }
    #[test]
    fn test_adjacency_symmetry() { ... }
    #[test]
    fn test_stoer_wagner_k3() { ... }
    #[test]
    fn test_stoer_wagner_bottleneck() { ... }
    #[test]
    fn test_ema_smoothing() { ... }
    #[test]
    fn test_reset() { ... }
}
```

### 4.4 集成测试
```rust
// tests/vendor_modules_test.rs:56-62
use wifi_densepose_wasm_edge::aut_self_healing_mesh::{
    SelfHealingMesh, EVENT_COVERAGE_SCORE, EVENT_NODE_DEGRADED,
};
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 版本 |
|------|------|------|
| 无 | 纯 Rust 实现 | - |

### 5.2 宿主 API 交互
通过上层模块获取输入:
- 多节点的 `csi_get_coherence()` 结果
- 节点数量由输入切片长度决定

### 5.3 与其他模块关系
```
aut_self_healing_mesh.rs
├── 输入: node_qualities[] (多节点相干性)
├── 相关: aut_psycho_symbolic.rs (同属 Autonomous Systems)
├── 相关: sig_coherence_gate.rs (单节点相干性)
└── 输出: 885-888 系列事件
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 静态可变事件缓冲区
```rust
static mut EVENTS: [(i32, f32); MAX_EVENTS] = [(0, 0.0); MAX_EVENTS];
```
- **风险**: 使用 `unsafe` 和 `static mut`
- **缓解**: 单线程 WASM 环境相对安全

#### 6.1.2 节点数限制
- **风险**: 最大 8 节点，可能不适应大规模部署
- **影响**: 需要分层网格架构
- **缓解**: 考虑增加 MAX_NODES 或实现分层

#### 6.1.3 阈值固定
- **风险**: 0.3/0.6 阈值可能不适应所有网络拓扑
- **影响**: 误报或漏报脆弱性
- **缓解**: 引入自适应阈值

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| n < 2 | 返回空事件列表 |
| 节点质量 = 0 | 边权重 = 0，影响最小割 |
| 所有节点质量相同 | 最小割 = (n-1) * quality |
| 单个节点故障 | 最小割 ≈ 故障节点质量 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **自适应阈值**: 根据网络规模动态调整
2. **节点权重**: 考虑节点重要性差异
3. **历史趋势**: 跟踪最小割变化趋势

#### 6.3.2 长期改进
1. **分层网格**: 支持子网格聚合
2. **预测性维护**: 基于趋势预测故障
3. **分布式算法**: 节点间协作计算

#### 6.3.3 代码优化
```rust
// 建议: 使用 const generic 参数化节点数
pub struct SelfHealingMesh<const N: usize = 8> {
    node_quality: [f32; N],
    adj: [[f32; N]; N],
    // ...
}

// 建议: 添加配置结构体
pub struct MeshConfig {
    pub fragile_threshold: f32,
    pub healthy_threshold: f32,
    pub ema_alpha: f32,
}
```

### 6.4 性能特征
- **时间复杂度**: O(n³) = 512 (n=8)
- **空间复杂度**: O(n²) = 64 浮点数
- **WASM 预算**: < 5ms (S 级预算)
- **EMA 响应**: 约 5 帧达到 50% 响应

### 6.5 图论分析

#### 6.5.1 最小割意义
- **瓶颈识别**: 最小割边即为网络瓶颈
- **脆弱性度量**: 割值越小，网络越脆弱
- **恢复指导**: 增强割边可提升整体鲁棒性

#### 6.5.2 邻接矩阵设计
- **对称性**: adj[i][j] = adj[j][i]
- **边权重**: min(quality_i, quality_j)
- **物理意义**: 连接质量受限于较弱端点

#### 6.5.3 扩展性分析
| 节点数 | 时间复杂度 | 空间复杂度 | 适用场景 |
|--------|------------|------------|----------|
| 4 | 64 | 16 | 小型家庭 |
| 8 | 512 | 64 | 中型建筑 |
| 16 | 4096 | 256 | 大型建筑 |
| 32 | 32768 | 1024 | 园区级 |

---

## 7. 参考文档

- [ADR-041] Autonomous Systems Module Specification
- Stoer, M., & Wagner, F. (1997). "A simple min-cut algorithm"
- Graph Theory (Bondy & Murty)
- ESP32-S3 Technical Reference Manual
