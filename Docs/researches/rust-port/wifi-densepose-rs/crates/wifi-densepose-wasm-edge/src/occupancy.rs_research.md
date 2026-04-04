# occupancy.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
本模块是 **ADR-041 Phase 1** 智能建筑类别的核心组件，专门用于空间区域占用检测。作为 WiFi-DensePose WASM Edge 子系统的一部分，它通过分析 CSI (Channel State Information) 子载波组的幅度/方差模式，实现无接触式的多区域占用监测。

### 1.2 应用场景
- **智能办公**: 会议室、工位占用状态监测
- **智能家居**: 房间级人体存在检测
- **零售分析**: 店内热点区域分析
- **安防监控**: 敏感区域入侵检测
- **能源管理**: 基于占用的照明/空调控制

### 1.3 核心职责
1. 将感知区域划分为最多8个空间区域 (Fresnel 区域几何)
2. 基于子载波幅度方差检测区域占用状态
3. 使用 EMA 平滑和滞后阈值减少抖动
4. 支持基线校准适应环境变化
5. 输出区域占用事件、计数和状态转换

---

## 2. 功能点目的

### 2.1 检测事件类型

| 事件ID | 事件名称 | 触发条件 | 应用场景 |
|--------|----------|----------|----------|
| 300 | ZONE_OCCUPIED | 区域被占用 (每10帧) | 区域级存在检测 |
| 301 | ZONE_COUNT | 占用区域总数 (每10帧) | 空间利用率统计 |
| 302 | ZONE_TRANSITION | 区域状态变化 (立即) | 实时进出检测 |

### 2.2 事件值编码

**ZONE_OCCUPIED 事件值编码**:
```
value = zone_id + confidence
```
- 整数部分: 区域 ID (0-7)
- 小数部分: 置信度分数 (0.0-0.99)

**ZONE_TRANSITION 事件值编码**:
```
value = zone_id + 0.5  // 进入
value = zone_id + 0.0  // 离开
```

### 2.3 设计约束
- **区域数**: 最多 8 个区域 (受子载波数限制)
- **子载波**: 最多处理 32 个子载波
- **校准期**: 200 帧基线校准
- **兼容性**: 支持 `no_std` 环境，可在 WASM 中运行

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
struct ZoneState {
    baseline_var: f32,      // 基线方差 (环境校准)
    score: f32,             // 当前 EMA 平滑分数
    occupied: bool,         // 当前占用状态
    prev_occupied: bool,    // 前一帧占用状态 (用于转换检测)
}

pub struct OccupancyDetector {
    zones: [ZoneState; MAX_ZONES],      // 区域状态数组
    n_zones: usize,                      // 实际区域数
    calib_sum: [f32; MAX_ZONES],         // 校准累加器
    calib_count: u32,                    // 校准帧计数
    calibrated: bool,                    // 校准完成标志
    frame_count: u32,                    // 帧计数器
}
```

### 3.2 关键常量定义

```rust
const MAX_ZONES: usize = 8;             // 最大区域数
const MAX_SC: usize = 32;               // 最大子载波数
const ZONE_THRESHOLD: f32 = 0.02;       // 占用检测阈值
const ALPHA: f32 = 0.15;                // EMA 平滑系数
const BASELINE_FRAMES: u32 = 200;       // 校准帧数
```

### 3.3 核心处理流程

#### 3.3.1 主处理函数 `process_frame`

```rust
pub fn process_frame(
    &mut self,
    phases: &[f32],        // 相位数组 (未使用但保留)
    amplitudes: &[f32],    // 幅度数组
) -> &[(i32, f32)]
```

处理流程：
1. **输入验证** - 检查子载波数量
2. **区域划分** - 将子载波分组到区域
3. **计算区域方差** - 每组子载波的幅度方差
4. **校准阶段** - 前200帧学习基线
5. **占用检测** - 比较方差偏离与阈值
6. **事件生成** - 生成占用、计数和转换事件

#### 3.3.2 区域划分算法

```rust
let n_sc = phases.len().min(amplitudes.len()).min(MAX_SC);
if n_sc < 2 { return &[]; }

// 将子载波分成每组4个的区域
let zone_count = (n_sc / 4).min(MAX_ZONES).max(1);
self.n_zones = zone_count;
let subs_per_zone = n_sc / zone_count;
```

**映射关系**:
- 子载波按频率/空间位置排序
- 每组4个子载波对应一个空间区域
- Fresnel 区域几何: 不同子载波对不同空间区域敏感

#### 3.3.3 区域方差计算

```rust
let mut zone_vars = [0.0f32; MAX_ZONES];
for z in 0..zone_count {
    let start = z * subs_per_zone;
    let end = if z == zone_count - 1 { n_sc } else { start + subs_per_zone };
    let count = (end - start) as f32;

    // H-02 fix: 防止除以零
    if count < 1.0 { continue; }

    // 计算均值
    let mut mean = 0.0f32;
    for i in start..end { mean += amplitudes[i]; }
    mean /= count;

    // 计算方差
    let mut var = 0.0f32;
    for i in start..end {
        let d = amplitudes[i] - mean;
        var += d * d;
    }
    zone_vars[z] = var / count;
}
```

#### 3.3.4 基线校准

```rust
if !self.calibrated {
    for z in 0..zone_count {
        self.calib_sum[z] += zone_vars[z];
    }
    self.calib_count += 1;

    if self.calib_count >= BASELINE_FRAMES {
        let n = self.calib_count as f32;
        for z in 0..zone_count {
            self.zones[z].baseline_var = self.calib_sum[z] / n;
        }
        self.calibrated = true;
    }
    return &[];  // 校准期间不输出事件
}
```

**校准策略**:
- 使用前200帧计算环境基线方差
- 假设此期间无人员移动
- 基线用于后续偏离检测

#### 3.3.5 占用检测 (EMA + 滞后阈值)

```rust
for z in 0..zone_count {
    // 计算偏离
    let deviation = fabsf(zone_vars[z] - self.zones[z].baseline_var);
    let raw_score = if self.zones[z].baseline_var > 0.001 {
        deviation / self.zones[z].baseline_var  // 相对偏离
    } else {
        deviation * 100.0  // 绝对偏离 (基线接近零时)
    };

    // EMA 平滑
    self.zones[z].score = ALPHA * raw_score + (1.0 - ALPHA) * self.zones[z].score;

    // 滞后阈值
    self.zones[z].prev_occupied = self.zones[z].occupied;
    if self.zones[z].occupied {
        // 离开阈值较低 (0.5 * ZONE_THRESHOLD)
        self.zones[z].occupied = self.zones[z].score > ZONE_THRESHOLD * 0.5;
    } else {
        // 进入阈值较高 (ZONE_THRESHOLD)
        self.zones[z].occupied = self.zones[z].score > ZONE_THRESHOLD;
    }
    
    if self.zones[z].occupied { total_occupied += 1; }
}
```

**滞后阈值设计**:
- 进入阈值: 0.02
- 离开阈值: 0.01 (50%)
- 防止在边界附近的快速抖动

#### 3.3.6 事件生成

```rust
static mut EVENTS: [(i32, f32); 12] = [(0, 0.0); 12];
let mut n_events = 0usize;

// 每10帧输出占用状态 (限制带宽)
if self.frame_count % 10 == 0 {
    for z in 0..zone_count {
        if self.zones[z].occupied && n_events < 10 {
            let val = z as f32 + self.zones[z].score.min(0.99);
            EVENTS[n_events] = (EVENT_ZONE_OCCUPIED, val);
            n_events += 1;
        }
    }

    if n_events < 11 {
        EVENTS[n_events] = (EVENT_ZONE_COUNT, total_occupied as f32);
        n_events += 1;
    }
}

// 立即输出状态转换
for z in 0..zone_count {
    if self.zones[z].occupied != self.zones[z].prev_occupied && n_events < 12 {
        let val = z as f32 + if self.zones[z].occupied { 0.5 } else { 0.0 };
        EVENTS[n_events] = (EVENT_ZONE_TRANSITION, val);
        n_events += 1;
    }
}
```

**事件策略**:
- ZONE_OCCUPIED: 每10帧批量输出 (减少带宽)
- ZONE_COUNT: 同时输出总数
- ZONE_TRANSITION: 立即输出 (实时性)

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/occupancy.rs
```

### 4.2 模块导出
在 `lib.rs` 中导出：
```rust
// ADR-040 flagship modules
pub mod gesture;
pub mod coherence;
pub mod adversarial;
pub mod rvf;
pub mod occupancy;  // 本模块
pub mod vital_trend;
pub mod intrusion;
```

### 4.3 关键函数路径

| 函数 | 行号 | 描述 |
|------|------|------|
| `OccupancyDetector::new` | 55-71 | 构造函数 |
| `process_frame` | 77-203 | 主处理函数 |
| `occupied_count` | 206-214 | 占用区域计数 |
| `is_zone_occupied` | 217-219 | 单区域状态查询 |

### 4.4 测试覆盖

测试模块位于文件底部 (行222-276)：
- `test_occupancy_detector_init` - 初始化测试
- `test_occupancy_calibration` - 校准过程测试
- `test_occupancy_detection` - 占用检测功能

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```rust
use libm::fabsf;  // 绝对值函数
```

### 5.2 主机 API 输入

- `phases: &[f32]` - 子载波相位数组 (保留)
- `amplitudes: &[f32]` - 子载波幅度数组 (主要输入)

### 5.3 事件输出

返回事件元组数组 `&[(i32, f32)]`：
- `EVENT_ZONE_OCCUPIED` (300) - 区域ID + 置信度
- `EVENT_ZONE_COUNT` (301) - 占用区域总数
- `EVENT_ZONE_TRANSITION` (302) - 区域ID + 进入/离开标志

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 基线漂移
**问题**: 环境变化 (温度、湿度、物体移动) 可能导致基线漂移。
**影响**: 误报或漏报。
**缓解**: 定期重新校准或自适应基线更新。

#### 6.1.2 多径干扰
**问题**: 复杂环境中的多径效应可能导致方差异常。
**影响**: 区域定位不准确。

#### 6.1.3 静态缓冲区
**问题**: 使用 `static mut EVENTS` 和 `unsafe` 块。

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| `n_sc < 2` | 返回空数组 |
| `count < 1.0` | 跳过该区域 (H-02 fix) |
| `!calibrated` | 只累积校准数据，无输出 |
| `baseline_var <= 0.001` | 使用绝对偏离而非相对偏离 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **自适应基线**: 基线随时间缓慢更新以适应环境变化
2. **灵敏度调节**: 添加配置参数调整检测灵敏度
3. **区域映射配置**: 允许自定义子载波到区域的映射

#### 6.3.2 中期改进
1. **人数估计**: 基于方差幅度估计区域内人数
2. **轨迹跟踪**: 跨帧跟踪区域间移动
3. **活动分类**: 区分静止、行走、跑步等活动

#### 6.3.3 长期改进
1. **高分辨率成像**: 使用层析成像技术提高空间分辨率
2. **身份识别**: 结合步态特征识别特定人员
3. **姿态估计**: 估计区域内人员的姿态和朝向

### 6.4 性能优化建议

1. **SIMD优化**: 使用 SIMD 指令加速方差计算
2. **增量计算**: 使用 Welford 算法增量计算方差
3. **事件压缩**: 对高频事件进行压缩和批处理

---

## 7. 相关文档与参考

- ADR-040: WASM Edge 架构决策记录
- ADR-041: 智能建筑模块分类与事件ID分配
- `lib.rs`: 模块集成和主机 API 定义
- `bld_hvac_presence.rs`: 相关建筑模块
- `bld_lighting_zones.rs`: 相关建筑模块

### 7.1 技术参考
- Fresnel 区域: WiFi 信号传播的空间分区概念
- CSI 子载波: 正交频分复用 (OFDM) 的子信道
- EMA 平滑: 指数移动平均用于噪声抑制
