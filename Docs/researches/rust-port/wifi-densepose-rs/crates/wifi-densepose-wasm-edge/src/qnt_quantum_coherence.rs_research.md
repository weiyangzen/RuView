# qnt_quantum_coherence.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/qnt_quantum_coherence.rs`
- **大小**: 13,996 bytes
- **所属模块**: wifi-densepose-wasm-edge (WASM Edge 量子启发式算法)
- **事件ID范围**: 850-852 (Quantum-inspired 系列)

---

## 一、场景与职责

### 1.1 功能定位
本模块实现了一个**量子启发的相干性度量监控器**，使用Bloch球表示法将每个子载波的相位映射到3D空间，并计算聚合相干性度量。它借鉴量子力学中的概念（Bloch矢量、冯诺依曼熵、退相干）来分析CSI信号的一致性和稳定性。

### 1.2 应用场景
- **信号质量监控**: 检测CSI信号的相干性变化
- **环境变化检测**: 通过退相干事件检测环境突变（如人员进入/离开）
- **信号完整性验证**: 识别信号是否处于"纯态"（高相干）或"混合态"（低相干）
- **边缘设备信号处理**: 在ESP32-S3等资源受限设备上运行

### 1.3 架构角色
- 属于ADR-041 Category 7: Quantum-Inspired (事件ID 850-879)
- 与 `qnt_interference_search.rs` 协同工作，提供量子启发的信号分析能力
- 预算等级: H (Heavy, < 10ms per frame)

---

## 二、功能点目的

### 2.1 核心功能

| 功能 | 描述 | 事件ID |
|------|------|--------|
| 纠缠熵计算 | 基于Bloch矢量幅度计算冯诺依曼熵 | 850 (ENTANGLEMENT_ENTROPY) |
| 退相干检测 | 检测熵的突然增加（>0.3/帧） | 851 (DECOHERENCE_EVENT) |
| Bloch漂移监控 | 监控Bloch矢量的变化率 | 852 (BLOCH_DRIFT) |

### 2.2 量子类比概念

| 概念 | 物理意义 | 在本模块中的实现 |
|------|----------|------------------|
| **Bloch矢量** | 量子态在Bloch球上的表示 | 子载波相位映射到3D单位矢量 |
| **冯诺依曼熵** | 量子态的混合程度 | S = -p*log(p) - (1-p)*log(1-p) |
| **退相干** | 量子态失去相干性 | 熵突增>0.3的事件 |
| **纯态** | 完全相干 (S=0) | 所有子载波相位对齐 |
| **最大混合态** | 完全不相干 (S=ln2) | 子载波相位随机分布 |

---

## 三、具体技术实现

### 3.1 Bloch球映射

#### 3.1.1 数学映射
```
输入: phase (子载波相位)
输出: Bloch矢量 [x, y, z]

theta = |phase|           (极角)
phi   = sign(phase) * π/2 (方位角)

bloch = (sin(theta)*cos(phi), sin(theta)*sin(phi), cos(theta))
```

#### 3.1.2 性能优化
由于phi始终为±π/2，实现了关键优化:
- `cos(phi) = 0` → x分量始终为0，完全跳过计算
- `sin(phi) = ±1` → y分量简化为`±sin(theta)`
- **节省**: 每帧消除2*n_sc次三角函数调用（32-64次cosf/sinf）

```rust
fn compute_mean_bloch(&self, phases: &[f32], n_sc: usize) -> [f32; 3] {
    let mut sum_y = 0.0f32;
    let mut sum_z = 0.0f32;
    // sum_x 始终为0，跳过

    for i in 0..n_sc {
        let theta = fabsf(phases[i]);
        let sin_theta = sinf(theta);
        let cos_theta = cosf(theta);
        
        if phases[i] >= 0.0 {
            sum_y += sin_theta;
        } else {
            sum_y -= sin_theta;
        }
        sum_z += cos_theta;
    }
    
    let inv_n = 1.0 / (n_sc as f32);
    [0.0, sum_y * inv_n, sum_z * inv_n]  // x=0
}
```

### 3.2 冯诺依曼熵计算

```rust
// p = (1 + |bloch|) / 2, 钳位到(eps, 1-eps)避免log(0)
let p = clamp((1.0 + bloch_mag) * 0.5, EPS, 1.0 - EPS);
let q = 1.0 - p;
let raw_entropy = -(p * logf(p) + q * logf(q));

// EMA平滑
smoothed_entropy = ALPHA * raw_entropy + (1.0 - ALPHA) * prev_entropy;
```

### 3.3 退相干检测

```rust
let entropy_jump = raw_entropy - prev_entropy;
if entropy_jump > DECOHERENCE_THRESHOLD {  // 0.3
    emit EVENT_DECOHERENCE_EVENT
}
```

### 3.4 关键数据结构

```rust
pub struct QuantumCoherenceMonitor {
    prev_bloch: [f32; 3],        // 上一帧的Bloch矢量
    smoothed_entropy: f32,       // EMA平滑后的熵
    prev_entropy: f32,           // 上一帧原始熵(用于退相干检测)
    frame_count: u32,            // 帧计数器
    initialized: bool,           // 是否已初始化
}
```

### 3.5 核心常量

| 常量 | 值 | 说明 |
|------|-----|------|
| MAX_SC | 32 | 最大子载波数 |
| ALPHA | 0.15 | EMA平滑因子 |
| DECOHERENCE_THRESHOLD | 0.3 | 退相干检测阈值(熵跳变) |
| ENTROPY_EMIT_INTERVAL | 10 | 熵发射间隔(帧) |
| DRIFT_EMIT_INTERVAL | 5 | 漂移发射间隔(帧) |
| LN2 | 0.6931472 | ln(2)，最大二元熵 |
| EPS | 1e-7 | 避免log(0)的小量 |

---

## 四、关键代码路径与文件引用

### 4.1 模块依赖图

```
qnt_quantum_coherence.rs
├── libm::{cosf, fabsf, logf, sinf, sqrtf} (外部依赖)
└── (无内部模块依赖，完全自包含)
```

### 4.2 关键函数调用链

```
process_frame(phases: &[f32]) -> &[(i32, f32)]
├── 检查n_sc >= 2 (否则返回空)
├── compute_mean_bloch(phases, n_sc)
│   ├── fabsf (求绝对相位)
│   ├── sinf, cosf (计算Bloch分量)
│   └── 返回平均Bloch矢量 [0, y, z]
├── vec3_magnitude(&bloch) (计算|bloch|)
├── 计算冯诺依曼熵
│   ├── clamp (钳位p值)
│   └── logf (计算对数)
├── EMA平滑
├── 退相干检测 (entropy_jump > 0.3)
├── 计算Bloch漂移 (vec3_distance)
└── 事件生成
    ├── 周期性发射ENTANGLEMENT_ENTROPY
    ├── 即时发射DECOHERENCE_EVENT
    └── 周期性发射BLOCH_DRIFT
```

### 4.3 辅助函数

```rust
// 3D矢量幅度
fn vec3_magnitude(v: &[f32; 3]) -> f32 {
    sqrtf(v[0]*v[0] + v[1]*v[1] + v[2]*v[2])
}

// 3D矢量欧氏距离
fn vec3_distance(a: &[f32; 3], b: &[f32; 3]) -> f32 {
    let dx = a[0] - b[0];
    let dy = a[1] - b[1];
    let dz = a[2] - b[2];
    sqrtf(dx*dx + dy*dy + dz*dz)
}

// 钳位函数
fn clamp(x: f32, lo: f32, hi: f32) -> f32
```

---

## 五、依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 特性 |
|------|------|------|
| libm::sinf | Bloch矢量y分量计算 | no_std兼容 |
| libm::cosf | Bloch矢量z分量计算 | no_std兼容 |
| libm::fabsf | 相位绝对值 | no_std兼容 |
| libm::logf | 熵计算 | no_std兼容 |
| libm::sqrtf | 矢量幅度/距离 | no_std兼容 |

### 5.2 与Host的交互

本模块通过`process_frame`返回事件数组，由调用方处理:

| 事件ID | 触发条件 | 值含义 |
|--------|----------|--------|
| 850 | 每10帧 | 平滑后的熵值 [0, ln2] |
| 851 | 熵跳变>0.3 | 跳变幅度 |
| 852 | 每5帧 | Bloch矢量漂移率 |

### 5.3 输入数据要求

| 参数 | 类型 | 要求 | 说明 |
|------|------|------|------|
| phases | &[f32] | 长度>=2 | 子载波相位数组(unwrap后的) |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 unsafe静态变量
```rust
static mut EVENTS: [(i32, f32); 3] = [(0, 0.0); 3];
```
- **风险**: 与interference_search相同，存在潜在的并发安全问题
- **缓解**: 确保单线程顺序调用

#### 6.1.2 初始化帧丢弃
```rust
if !self.initialized {
    // ...初始化...
    return &[];  // 第一帧总是返回空
}
```
- 第一帧数据被用于初始化，不输出任何事件

#### 6.1.3 相位范围假设
- 代码假设输入相位已unwrap（无2π跳变）
- 如果输入是原始wrap相位，Bloch映射会出错

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| phases.len() < 2 | 返回空切片，不处理 |
| phases.len() > 32 | 只处理前32个子载波 |
| 所有相位为0 | Bloch矢量 = [0, 0, 1]，相干性=1 |
| 相位均匀分布 | Bloch矢量幅度≈0，熵≈ln2 |
| 单个子载波 | 返回空，需要至少2个用于统计意义 |

### 6.3 改进建议

#### 6.3.1 性能优化
1. **查表法**: sinf/cosf在小角度范围可使用查表近似
2. **增量计算**: Bloch矢量可增量更新而非全量重算
3. **SIMD**: 32个子载波的循环可向量化

#### 6.3.2 功能增强
1. **多频段支持**: 当前只处理单频段，可扩展到多频段聚合
2. **自适应阈值**: DECOHERENCE_THRESHOLD可根据历史自适应
3. **频域分析**: 除了Bloch矢量，可增加频域相干性分析

#### 6.3.3 数值稳定性
```rust
// 当前: 简单的钳位
let p = clamp((1.0 + bloch_mag) * 0.5, EPS, 1.0 - EPS);

// 建议: 使用更稳定的熵计算
fn stable_entropy(p: f32) -> f32 {
    if p < EPS || p > 1.0 - EPS {
        0.0
    } else {
        -(p * p.ln() + (1.0-p) * (1.0-p).ln())
    }
}
```

#### 6.3.4 API改进
```rust
// 当前: 返回事件切片
pub fn process_frame(&mut self, phases: &[f32]) -> &[(i32, f32)]

// 建议: 显式输出缓冲区 + 详细元数据
pub struct CoherenceResult {
    pub entropy: f32,
    pub coherence: f32,  // Bloch幅度
    pub bloch_vector: [f32; 3],
    pub decoherence_detected: bool,
}
```

### 6.4 测试覆盖分析

当前测试包含:
- ✅ 初始化状态验证
- ✅ 均匀相位高相干性
- ✅ 随机相位低相干性
- ✅ 退相干检测
- ✅ Bloch漂移发射
- ✅ 熵边界检查 [0, ln2]
- ✅ 小输入处理
- ✅ 零相位完美相干性

缺失测试:
- ❌ 极端相位值 (±π, ±2π)
- ❌ 长时间运行EMA稳定性
- ❌ 退相干阈值边界 (正好0.3)

---

## 七、物理意义与解释

### 7.1 相干性分数解释

| coherence值 | 物理意义 | 典型场景 |
|-------------|----------|----------|
| ~1.0 | 所有子载波相位对齐 | 静态环境，无人员 |
| ~0.7 | 较高相干性 | 人员静止 |
| ~0.3 | 中等相干性 | 人员移动 |
| ~0.0 | 相位随机分布 | 多径干扰，多人活动 |

### 7.2 熵值解释

| entropy值 | 状态 |
|-----------|------|
| 0 | 纯态（最大相干） |
| ln2/2 ≈ 0.35 | 中等混合 |
| ln2 ≈ 0.69 | 最大混合态 |

### 7.3 退相干事件的意义

退相干事件（熵突增>0.3）通常表示:
- 人员进入/离开感知区域
- 环境突变（开门/窗）
- 设备移动

---

## 八、相关文件引用

| 文件 | 关系 | 说明 |
|------|------|------|
| `lib.rs` | 调用方 | 可能集成到combined pipeline |
| `qnt_interference_search.rs` | 同级模块 | 同属Quantum-Inspired类别 |
| `sig_coherence_gate.rs` | 相关模块 | 信号相干性门控 |
| `Cargo.toml` | 配置 | libm依赖声明 |

---

## 九、版本历史

- **当前版本**: 基于wifi-densepose-wasm-edge v0.3.0
- **ADR参考**: ADR-041 (Vendor-integrated modules)
- **事件ID分配**: 850-852 (Quantum-Inspired系列)
