# depth.rs 深度估计模块研究文档

## 场景与职责

`depth.rs` 是 WiFi-DensePose MAT (Mass Casualty Assessment Tool) 的**深度估计模块**，负责通过废墟层估算幸存者的掩埋深度。这是灾难救援场景中的关键功能，能够帮助救援队伍：

1. **确定幸存者被掩埋的深度** - 通过分析 WiFi 信号在穿越废墟时的衰减特性
2. **评估废墟材料特性** - 根据信号特征推断废墟组成（混凝土、土壤、木材等）
3. **为救援决策提供数据支持** - 深度信息直接影响救援难度评估和资源调配

该模块属于 `wifi-densepose-mat` crate 的 localization 子模块，与三角定位（triangulation）和位置融合（fusion）协同工作，共同实现 3D 幸存者定位。

## 功能点目的

### 1. 深度估计 (Depth Estimation)
通过信号衰减计算幸存者被掩埋的深度：
- 区分自由空间路径损耗与废墟衰减
- 根据废墟材料特性计算衰减系数
- 综合多径信号信息提高估计精度

### 2. 废墟剖面估计 (Debris Profile Estimation)
从信号特征推断废墟材料组成：
- 信号方差 → 材料异质性
- 多径效应 → 反射面特性
- 湿度指标 → 含水状态

### 3. 多径深度估计 (Multipath Depth Estimation)
利用直射路径与反射路径的时间差辅助深度估计：
- 计算额外路径长度
- 结合衰减估计与路径长度估计
- 提供更鲁棒的深度估计

## 具体技术实现

### 关键数据结构

#### DepthEstimatorConfig - 深度估计器配置
```rust
pub struct DepthEstimatorConfig {
    pub max_depth: f64,           // 最大估计深度（米），默认 10.0
    pub min_attenuation: f64,     // 最小信号衰减阈值（dB），默认 3.0
    pub frequency_ghz: f64,       // WiFi 频率（GHz），默认 5.8
    pub free_space_loss_1m: f64,  // 1米自由空间路径损耗（dB），默认 47.0
}
```

**设计考量**：
- 使用 5.8GHz 作为默认频率，兼顾穿透能力和分辨率
- 47dB 的 1m FSPL 对应 5.8GHz 的理论值：$20\log_{10}(4\pi f/c) \approx 47.6$dB
- 3dB 最小衰减阈值用于区分地表幸存者（几乎无衰减）与掩埋幸存者

#### DepthEstimator - 深度估计器
```rust
pub struct DepthEstimator {
    config: DepthEstimatorConfig,
}
```

### 核心算法流程

#### 1. 深度估计主流程 (`estimate_depth`)

```
输入: signal_attenuation (总衰减 dB), distance_2d (水平距离), debris_profile
输出: Option<DepthEstimate>

流程:
1. 若 signal_attenuation < min_attenuation:
   - 返回 depth=0（地表幸存者），高置信度

2. 计算自由空间路径损耗:
   fspl = free_space_loss_1m + 20*log10(distance_2d)

3. 计算废墟引起的衰减:
   debris_attenuation = max(0, signal_attenuation - fspl)

4. 获取材料衰减系数:
   attenuation_per_meter = debris_profile.attenuation_factor()
   - 基础系数 × 湿度因子 × 空隙因子

5. 估计深度:
   depth = debris_attenuation / attenuation_per_meter

6. 边界检查:
   - 若 depth > max_depth: 返回 None（超出探测能力）
   - 若 attenuation_per_meter < 0.1: 返回 None（无效材料）

7. 计算不确定性:
   uncertainty = 0.3 + depth*0.15 + material_uncertainty
   confidence = max(0.3, 1.0 - depth/max_depth)
```

**关键公式**：
- 自由空间路径损耗：$FSPL(d) = FSPL(1m) + 20\log_{10}(d)$
- 深度估计：$d = \frac{A_{total} - FSPL(d_{2D})}{\alpha_{material}}$
- 不确定性随深度线性增长（15% 深度系数）

#### 2. 废墟剖面估计 (`estimate_debris_profile`)

```rust
pub fn estimate_debris_profile(
    &self,
    signal_variance: f64,      // 信号方差
    signal_multipath: f64,     // 多径指标 (0.0-1.0)
    moisture_indicator: f64,   // 湿度指标 (0.0-1.0)
) -> DebrisProfile
```

**材料推断逻辑**：
| 信号特征 | 推断材料 |
|---------|---------|
| variance > 0.5 | Mixed（混合材料）|
| multipath > 0.7 | HeavyConcrete（高反射）|
| multipath < 0.3 | Soil（高吸收）|
| 其他 | LightConcrete |

**湿度推断**：
| 湿度指标 | 湿度等级 |
|---------|---------|
| > 0.7 | Wet |
| > 0.4 | Damp |
| ≤ 0.4 | Dry |

#### 3. 多径深度估计 (`estimate_from_multipath`)

```
输入: direct_path_attenuation, reflected_paths [(attenuation, delay)]
输出: Option<DepthEstimate>

算法:
1. 计算平均额外路径长度:
   avg_extra_path = Σ(delay_i × c / 2) / n
   （c = 光速，除以2因为往返）

2. 路径长度转换为深度（经验因子）:
   estimated_depth = avg_extra_path / 4.0

3. 衰减法深度估计:
   attenuation_based_depth = direct_attenuation / attenuation_per_meter

4. 融合两种估计:
   depth = (estimated_depth + attenuation_based_depth) / 2
```

**经验因子 1/4 的物理意义**：
反射信号通常以一定角度从废墟层反射，额外路径长度约为实际深度的 4 倍（往返 + 倾斜路径）。

#### 4. 材料不确定性计算 (`material_uncertainty`)

```rust
fn material_uncertainty(&self, profile: &DebrisProfile) -> f64 {
    let material_factor = match profile.primary_material {
        DebrisMaterial::Mixed => 0.4,        // 最不确定
        DebrisMaterial::HeavyConcrete => 0.2,
        DebrisMaterial::LightConcrete => 0.2,
        DebrisMaterial::Soil => 0.3,
        DebrisMaterial::Wood => 0.15,
        DebrisMaterial::Snow => 0.1,         // 最确定
        DebrisMaterial::Metal => 0.5,        // 金属难以预测
    };
    
    let moisture_factor = match profile.moisture_content {
        MoistureLevel::Dry => 0.0,
        MoistureLevel::Damp => 0.1,
        MoistureLevel::Wet => 0.2,
        MoistureLevel::Saturated => 0.3,
    };
    
    material_factor + moisture_factor
}
```

### 依赖的材料属性（来自 domain/coordinates.rs）

```rust
// 材料基础衰减系数 (dB/m)
impl DebrisMaterial {
    pub fn attenuation_coefficient(&self) -> f64 {
        match self {
            DebrisMaterial::Snow => 0.5,           // 最易穿透
            DebrisMaterial::Wood => 1.5,
            DebrisMaterial::LightConcrete => 3.0,
            DebrisMaterial::Soil => 4.0,
            DebrisMaterial::Mixed => 4.5,
            DebrisMaterial::HeavyConcrete => 6.0,
            DebrisMaterial::Metal => 20.0,         // 几乎无法穿透
        }
    }
}

// 湿度衰减倍数
impl MoistureLevel {
    pub fn attenuation_multiplier(&self) -> f64 {
        match self {
            MoistureLevel::Dry => 1.0,
            MoistureLevel::Damp => 1.3,
            MoistureLevel::Wet => 1.8,
            MoistureLevel::Saturated => 2.5,       // 严重衰减
        }
    }
}
```

## 关键代码路径与文件引用

### 内部调用关系

```
depth.rs
├── estimate_depth() [主入口]
│   ├── free_space_path_loss() [私有]
│   └── material_uncertainty() [私有]
├── estimate_debris_profile() [材料推断]
└── estimate_from_multipath() [多径辅助]
```

### 外部依赖

| 类型 | 路径 | 用途 |
|-----|------|------|
| Domain 类型 | `crate::domain::{DebrisProfile, DepthEstimate, DebrisMaterial, MoistureLevel}` | 核心数据结构 |
| 材料属性 | `domain/coordinates.rs` | `attenuation_coefficient()`, `attenuation_multiplier()` |

### 被调用方

| 文件 | 调用点 | 用途 |
|-----|-------|------|
| `localization/fusion.rs` | `LocalizationService::estimate_position()` | 3D 位置估计中的深度计算 |
| `localization/fusion.rs` | `LocalizationService::estimate_debris_profile()` | 废墟剖面估计 |

## 依赖与外部交互

### 编译时依赖

```toml
# Cargo.toml 相关依赖
[dependencies]
# 无特定额外依赖，使用标准库数学函数
```

### 运行时数据流

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  HardwareAdapter │────→│  Signal Processing │────→│ DepthEstimator  │
│  (RSSI 测量值)   │     │  (信号特征提取)    │     │ (深度计算)      │
└─────────────────┘     └─────────────────┘     └────────┬────────┘
                                                         │
                              ┌──────────────────────────┘
                              ▼
                    ┌─────────────────┐
                    │ PositionFuser   │
                    │ (3D 位置融合)    │
                    └─────────────────┘
```

### 与硬件层的交互

当前实现中，`DepthEstimator` 接收的是已经处理过的信号特征：
- `signal_attenuation`: 总信号衰减（dB）
- `signal_variance`: 信号方差
- `signal_multipath`: 多径指标
- `moisture_indicator`: 湿度指标

这些特征由信号处理层（`wifi-densepose-signal` crate）从原始 CSI 数据中提取。

## 风险、边界与改进建议

### 已知限制与风险

#### 1. 信号衰减模型的简化
**当前实现**：
- 使用简单的对数距离路径损耗模型
- 假设废墟材料均匀分布

**风险**：
- 实际废墟结构复杂，可能存在多层不同材料
- 金属物体（钢筋、管道）会造成非均匀衰减

**建议**：
```rust
// 可考虑引入分层模型
pub struct LayeredDebrisProfile {
    layers: Vec<(DebrisMaterial, f64)>, // (材料, 厚度)
}

// 计算总衰减时逐层累加
fn calculate_layered_attenuation(layers: &LayeredDebrisProfile) -> f64 {
    layers.layers.iter()
        .map(|(material, thickness)| material.attenuation_coefficient() * thickness)
        .sum()
}
```

#### 2. 多径估计的经验因子
**当前实现**：
- `estimated_depth = avg_extra_path / 4.0` 使用固定经验因子

**风险**：
- 4 倍因子可能不适用于所有废墟类型
- 未考虑反射角度变化

**建议**：
- 通过机器学习从训练数据中学习最优因子
- 或根据材料类型使用不同因子（混凝土 vs 土壤）

#### 3. 湿度估计的准确性
**当前实现**：
- 湿度指标是外部输入，模块本身不计算

**风险**：
- 湿度对衰减影响显著（2.5 倍差异）
- 错误的湿度估计会导致深度估计偏差

**建议**：
- 从 CSI 相位变化中提取湿度特征
- 结合环境传感器数据（如果有）

#### 4. 频率硬编码
**当前实现**：
- 默认 5.8GHz，但部分计算未考虑频率变化

**风险**：
- 2.4GHz 设备穿透能力不同，但使用相同配置

**建议**：
```rust
impl DepthEstimatorConfig {
    pub fn for_frequency(frequency_ghz: f64) -> Self {
        let fspl_1m = 20.0 * (4.0 * PI * frequency_ghz * 1e9 / 3e8).log10();
        Self {
            frequency_ghz,
            free_space_loss_1m: fspl_1m,
            ..Default::default()
        }
    }
}
```

### 测试覆盖分析

当前测试覆盖：
- ✅ 低衰减场景（地表幸存者）
- ✅ 深度与衰减的单调性关系
- ✅ 置信度随深度递减
- ✅ 废墟剖面估计逻辑
- ✅ 自由空间路径损耗计算

**缺失测试**：
- 多径深度估计 (`estimate_from_multipath`)
- 边界条件（max_depth 恰好值）
- 不同材料组合的衰减计算
- 湿度对衰减的影响

### 性能特征

- **时间复杂度**: O(1) - 所有操作都是常数时间计算
- **空间复杂度**: O(1) - 无动态内存分配
- **适用场景**: 实时处理，可在嵌入式设备上运行

### 改进方向

1. **自适应材料识别**：使用机器学习从 CSI 特征自动识别材料类型
2. **多频率融合**：同时利用 2.4GHz 和 5.8GHz 信号提高精度
3. **时序一致性**：利用时间序列信息平滑深度估计
4. **不确定性量化**：使用贝叶斯方法替代确定性估计
