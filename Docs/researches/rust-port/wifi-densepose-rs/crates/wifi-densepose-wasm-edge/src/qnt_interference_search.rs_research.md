# qnt_interference_search.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/qnt_interference_search.rs`
- **大小**: 19,965 bytes
- **所属模块**: wifi-densepose-wasm-edge (WASM Edge 量子启发式算法)
- **事件ID范围**: 855-857 (Quantum-inspired 系列)

---

## 一、场景与职责

### 1.1 功能定位
本模块实现了一个**受Grover量子搜索算法启发的多假设房间状态搜索引擎**。它维护16个振幅加权的假设（hypotheses），对每个CSI帧应用量子启发的Oracle+扩散迭代，最终收敛到最可能的房间状态。

### 1.2 应用场景
- **智能空间感知**: 在ESP32-S3等边缘设备上实时推断房间状态
- **多状态竞争解决**: 当CSI证据支持多种解释时，通过迭代放大找到最优解
- **隐私保护感知**: 无需摄像头，仅通过WiFi CSI信号推断室内活动

### 1.3 架构角色
- 属于ADR-041 Category 7: Quantum-Inspired (事件ID 850-879)
- 与 `qnt_quantum_coherence.rs` 协同工作，提供量子启发的信号分析能力
- 预算等级: H (Heavy, < 10ms per frame)

---

## 二、功能点目的

### 2.1 核心功能

| 功能 | 描述 | 事件ID |
|------|------|--------|
| 假设搜索 | 维护16个房间状态假设，通过Grover迭代收敛 | - |
| 获胜者检测 | 输出概率最高的假设索引 | 855 (HYPOTHESIS_WINNER) |
| 振幅监控 | 周期性输出获胜假设的概率 | 856 (HYPOTHESIS_AMPLITUDE) |
| 迭代计数 | 周期性输出总迭代次数 | 857 (SEARCH_ITERATIONS) |

### 2.2 16种房间状态假设 (Hypothesis Enum)

```rust
pub enum Hypothesis {
    Empty           = 0,   // 空房间
    PersonZoneA     = 1,   // 人员在A区域
    PersonZoneB     = 2,   // 人员在B区域
    PersonZoneC     = 3,   // 人员在C区域
    PersonZoneD     = 4,   // 人员在D区域
    TwoPersons      = 5,   // 两人
    ThreePersons    = 6,   // 三人
    MovingLeft      = 7,   // 向左移动
    MovingRight     = 8,   // 向右移动
    Sitting         = 9,   // 坐着
    Standing        = 10,  // 站立
    Falling         = 11,  // 摔倒
    Exercising      = 12,  // 锻炼
    Sleeping        = 13,  // 睡觉
    Cooking         = 14,  // 烹饪
    Working         = 15,  // 工作
}
```

---

## 三、具体技术实现

### 3.1 核心算法: Grover-inspired Search

#### 3.1.1 算法流程 (每帧执行)

```
输入: presence (i32), motion_energy (f32), n_persons (i32)
输出: 事件数组 &[(event_type, value)]

1. Oracle阶段: 根据CSI证据标记支持/矛盾的假设
   - 对每个假设应用 boost (1.3x) 或 dampen (0.7x) 因子
   
2. Grover扩散阶段: 关于均值反射振幅
   - a_i = 2 * mean(a) - a_i
   - 负振幅钳位到0
   
3. 归一化: 确保概率和为1 (sum of squares = 1)
   
4. 查找获胜者: 概率最高的假设
   
5. 事件生成: 根据间隔/变化发射事件
```

#### 3.1.2 Oracle逻辑详解

| 证据条件 | 被Boost的假设 | 被Dampen的假设 |
|----------|---------------|----------------|
| presence == 0 (空房间) | Empty | 所有非Empty |
| n_persons >= 3 | ThreePersons | Empty |
| n_persons == 2 | TwoPersons | ThreePersons, Empty |
| n_persons <= 1 | (单人类型) | TwoPersons, ThreePersons, Empty |
| motion_energy > 0.5 (高运动) | Exercising, MovingLeft, MovingRight, Falling | Sitting, Sleeping, Working |
| motion_energy < 0.15 (低运动) | Sitting, Sleeping, Working, Standing | Exercising, MovingLeft, MovingRight |
| is_moving && 0.3 < motion < 0.7 | Cooking | - |

### 3.2 关键数据结构

```rust
pub struct InterferenceSearch {
    amplitudes: [f32; 16],      // 16个假设的振幅
    iteration_count: u32,        // 总迭代次数
    converged: bool,             // 是否收敛
    prev_winner: u8,             // 上一帧获胜者(变化检测)
    frame_count: u32,            // 帧计数器
}
```

### 3.3 核心常量

| 常量 | 值 | 说明 |
|------|-----|------|
| N_HYPO | 16 | 假设数量 |
| CONVERGENCE_PROB | 0.5 | 收敛阈值(获胜概率>0.5) |
| ORACLE_BOOST | 1.3 | Oracle boost因子 |
| ORACLE_DAMPEN | 0.7 | Oracle dampen因子 |
| WINNER_EMIT_INTERVAL | 10 | 获胜者发射间隔(帧) |
| AMPLITUDE_EMIT_INTERVAL | 20 | 振幅发射间隔(帧) |
| ITERATION_EMIT_INTERVAL | 50 | 迭代计数发射间隔(帧) |
| MOTION_HIGH_THRESH | 0.5 | 高运动阈值 |
| MOTION_LOW_THRESH | 0.15 | 低运动阈值 |

### 3.4 数学实现

#### 3.4.1 Grover扩散操作
```rust
fn grover_diffusion(&mut self) {
    let mean = sum(amplitudes) / 16.0;
    for i in 0..16 {
        self.amplitudes[i] = 2.0 * mean - self.amplitudes[i];
        if self.amplitudes[i] < 0.0 {
            self.amplitudes[i] = 0.0;  // 钳位
        }
    }
}
```

#### 3.4.2 归一化
```rust
fn normalize(&mut self) {
    let sum_sq = sum(amplitudes[i] * amplitudes[i]);
    if sum_sq < 1e-10 {
        // 退化情况: 重置为均匀分布
        uniform = 1.0 / sqrt(16.0) = 0.25;
    } else {
        inv_norm = 1.0 / sqrt(sum_sq);
        amplitudes[i] *= inv_norm;
    }
}
```

---

## 四、关键代码路径与文件引用

### 4.1 模块依赖图

```
qnt_interference_search.rs
├── libm::sqrtf (外部依赖: no_std数学库)
└── (无内部模块依赖，完全自包含)
```

### 4.2 关键函数调用链

```
process_frame(presence, motion_energy, n_persons)
├── apply_oracle(mask, presence, motion_energy, n_persons)
│   └── 根据证据设置16个假设的boost/dampen因子
├── grover_diffusion()
│   └── 关于均值反射振幅
├── normalize()
│   └── 使用libm::sqrtf归一化
├── find_winner()
│   └── 返回(max_idx, max_prob)
└── 事件生成逻辑
    └── 使用unsafe static EVENTS数组返回切片
```

### 4.3 事件输出机制

```rust
// 使用unsafe static避免堆分配
static mut EVENTS: [(i32, f32); 3] = [(0, 0.0); 3];

// 返回切片引用
unsafe { &EVENTS[..n_events] }
```

---

## 五、依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 特性 |
|------|------|------|
| libm::sqrtf | 归一化时的平方根计算 | no_std兼容 |

### 5.2 与Host的交互 (通过lib.rs)

本模块本身不直接调用Host API，而是通过`process_frame`返回事件数组，由调用方(如lib.rs中的pipeline)通过`host_emit_event`发送到Host。

### 5.3 输入数据要求

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| presence | i32 | Tier 2 DSP | 0=空, 1=静止, 2=移动 |
| motion_energy | f32 | Tier 2 DSP | 聚合运动能量 [0, 1+] |
| n_persons | i32 | Tier 2 DSP | 估计人数 (0-8) |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 并发安全风险
```rust
static mut EVENTS: [(i32, f32); 3] = ...;
// 使用unsafe返回引用，在多线程/重入场景下可能有问题
```
- **风险**: 如果Host在单帧内多次调用或并发调用，可能产生数据竞争
- **缓解**: 当前设计假设单线程顺序执行

#### 6.1.2 收敛速度问题
- 测试显示需要500次迭代才能使Empty假设主导
- 在20Hz帧率下，这意味着25秒才能收敛到空房间状态

#### 6.1.3 负振幅钳位
```rust
if self.amplitudes[i] < 0.0 {
    self.amplitudes[i] = 0.0;
}
```
- 这破坏了纯量子力学的物理意义，是经典近似的一部分

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| n_persons < 0 | 按0处理 |
| motion_energy < 0 | 正常处理(比较逻辑不受影响) |
| 所有假设振幅为0 | normalize()会重置为均匀分布 |
| 单帧处理时间 | 预算<10ms，实际通常<1ms |

### 6.3 改进建议

#### 6.3.1 性能优化
1. **SIMD优化**: 16个假设的振幅运算可以使用SIMD并行化
2. **预计算**: Oracle掩码可以基于presence/motion组合预计算查找表

#### 6.3.2 功能增强
1. **动态假设数量**: 当前固定16个，可根据场景动态调整
2. **假设置信度阈值**: 除了0.5的硬阈值，可引入自适应阈值
3. **历史平滑**: 获胜者切换可加入EMA平滑避免抖动

#### 6.3.3 代码质量
1. **消除unsafe**: 考虑使用`core::cell::RefCell`或传递输出缓冲区
2. **单元测试覆盖**: 当前测试覆盖良好，但可增加边界条件测试
3. **文档**: 添加更多关于Grover算法近似程度的注释

#### 6.3.4 架构改进
```rust
// 建议: 将事件输出改为显式缓冲区参数
pub fn process_frame(
    &mut self,
    presence: i32,
    motion_energy: f32,
    n_persons: i32,
    out_events: &mut [(i32, f32)],  // 显式输出缓冲区
) -> usize  // 返回事件数量
```

### 6.4 测试覆盖分析

当前测试包含:
- ✅ 初始化均匀分布验证
- ✅ 空房间收敛测试
- ✅ 高运动/低运动场景
- ✅ 多人检测
- ✅ 归一化保持
- ✅ 重置功能
- ✅ 事件发射周期
- ✅ 获胜者变化检测

缺失测试:
- ❌ 极端输入边界 (n_persons = i32::MAX)
- ❌ 所有假设同时被dampen的退化场景
- ❌ 长时间运行稳定性 (>1M帧)

---

## 七、相关文件引用

| 文件 | 关系 | 说明 |
|------|------|------|
| `lib.rs` | 调用方 | 可能集成到combined pipeline |
| `vendor_common.rs` | 无直接依赖 | 本模块完全自包含 |
| `qnt_quantum_coherence.rs` | 同级模块 | 同属Quantum-Inspired类别 |
| `Cargo.toml` | 配置 | libm依赖声明 |

---

## 八、版本历史

- **当前版本**: 基于wifi-densepose-wasm-edge v0.3.0
- **ADR参考**: ADR-041 (Vendor-integrated modules)
- **事件ID分配**: 850-879 (Quantum-Inspired系列)
