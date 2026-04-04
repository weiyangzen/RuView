# ret_dwell_heatmap.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/ret_dwell_heatmap.rs`
- **大小**: 13,910 bytes
- **所属模块**: wifi-densepose-wasm-edge (WASM Edge 零售与酒店业算法)
- **事件ID范围**: 410-413 (Retail & Hospitality 系列)
- **ADR分类**: Category 4: Retail & Hospitality

---

## 一、场景与职责

### 1.1 功能定位
本模块实现了**停留时间热力图**功能，使用3x3网格（9个区域）跟踪每个空间区域的停留时间。每个区域映射到一组子载波（基于Fresnel区域几何），累积停留秒数并每30秒发射一次区域更新。

### 1.2 应用场景
- **零售门店**: 分析顾客在店内各区域的停留时间，优化商品陈列
- **博物馆/展览**: 了解观众对各展品的关注度
- **办公空间**: 分析会议室、休息区的使用模式
- **机场/车站**: 监控乘客在各区域的分布和停留

### 1.3 架构角色
- 属于ADR-041 Category 4: Retail & Hospitality (事件ID 400-499)
- 与 `ret_customer_flow.rs`、`ret_queue_length.rs`、`ret_shelf_engagement.rs` 协同工作
- 使用Host API: presence, variance, motion energy, n_persons

---

## 二、功能点目的

### 2.1 核心功能

| 功能 | 描述 | 事件ID | 触发条件 |
|------|------|--------|----------|
| 区域停留更新 | 每区域停留秒数 | 410 (DWELL_ZONE_UPDATE) | 每30秒，区域有停留 |
| 热点区域 | 停留时间最长的区域 | 411 (HOT_ZONE) | 每30秒 |
| 冷点区域 | 停留时间最短的非空区域 | 412 (COLD_ZONE) | 每30秒 |
| 会话摘要 | 空间清空后发射 | 413 (SESSION_SUMMARY) | 连续100帧无 presence |

### 2.2 3x3区域网格

```
空间布局 (3x3网格):
+-----+-----+-----+
|  0  |  1  |  2  |  ← 前排/入口侧
+-----+-----+-----+
|  3  |  4  |  5  |  ← 中排
+-----+-----+-----+
|  6  |  7  |  8  |  ← 后排/远侧
+-----+-----+-----+

子载波映射:
- 子载波按索引均匀分配到9个区域
- 例如18个子载波: 区域0→sc0-1, 区域1→sc2-3, ...
```

---

## 三、具体技术实现

### 3.1 区域状态管理

#### 3.1.1 每区域数据结构
```rust
struct ZoneState {
    variance_ema: Ema,           // 方差EMA平滑器
    occupied: bool,              // 当前是否被占用
    dwell_seconds: f32,          // 当前会话停留时间
    total_dwell_seconds: f32,    // 累计停留时间(跨会话)
}
```

#### 3.1.2 占用判定
```rust
self.zones[z].occupied = is_present && self.zones[z].variance_ema.value > ZONE_OCCUPIED_THRESH;
// ZONE_OCCUPIED_THRESH = 0.015
```

### 3.2 会话管理

```rust
// 会话开始
if !self.session_active {
    self.session_active = true;
    self.session_start_frame = self.frame_count;
    // 重置所有区域的dwell_seconds
}

// 会话结束 (连续100帧无presence)
if self.session_active && self.empty_frames >= EMPTY_FRAMES_FOR_SUMMARY {
    self.session_active = false;
    let session_duration = (self.frame_count - self.session_start_frame) as f32 / FRAME_RATE;
    emit SESSION_SUMMARY(session_duration)
}
```

### 3.3 停留时间累积

```rust
const SECONDS_PER_FRAME: f32 = 1.0 / 20.0;  // 0.05s @ 20Hz

if self.zones[z].occupied {
    self.zones[z].dwell_seconds += SECONDS_PER_FRAME;
    self.zones[z].total_dwell_seconds += SECONDS_PER_FRAME;
}
```

### 3.4 热点/冷点检测

```rust
// 找热点 (最高停留时间)
let mut hot_zone = 0usize;
let mut hot_dwell = 0.0f32;

// 找冷点 (最低非零停留时间)
let mut cold_zone = 0usize;
let mut cold_dwell = f32::MAX;

for z in 0..active_zones {
    if self.zones[z].dwell_seconds > hot_dwell {
        hot_dwell = self.zones[z].dwell_seconds;
        hot_zone = z;
    }
    if self.zones[z].dwell_seconds > 0.0 && self.zones[z].dwell_seconds < cold_dwell {
        cold_dwell = self.zones[z].dwell_seconds;
        cold_zone = z;
    }
}
```

### 3.5 关键数据结构

```rust
pub struct DwellHeatmapTracker {
    zones: [ZoneState; 9],           // 9个区域状态
    frame_count: u32,                 // 帧计数
    any_present: bool,                // 全局presence标志
    empty_frames: u32,                // 连续空帧计数
    session_active: bool,             // 会话是否活跃
    session_start_frame: u32,         // 会话开始帧
}
```

### 3.6 核心常量

| 常量 | 值 | 说明 |
|------|-----|------|
| NUM_ZONES | 9 | 区域数量(3x3) |
| MAX_SC | 32 | 最大子载波数 |
| FRAME_RATE | 20.0 | 帧率(Hz) |
| SECONDS_PER_FRAME | 0.05 | 每帧秒数 |
| REPORT_INTERVAL | 600 | 报告间隔(30s @ 20Hz) |
| ZONE_OCCUPIED_THRESH | 0.015 | 区域占用方差阈值 |
| ZONE_EMA_ALPHA | 0.12 | 区域方差EMA因子 |
| EMPTY_FRAMES_FOR_SUMMARY | 100 | 会话结束判定(5s) |
| MAX_EVENTS | 12 | 每帧最大事件数 |

### 3.7 事件值编码

#### 3.7.1 DWELL_ZONE_UPDATE (事件410)
```rust
// 编码: zone_id * 1000 + dwell_seconds
let val = z as f32 * 1000.0 + self.zones[z].dwell_seconds;
// 例如: 区域2停留15.3秒 → 2015.3
```

#### 3.7.2 HOT_ZONE / COLD_ZONE (事件411/412)
```rust
// 编码: zone_id + dwell_seconds / 1000.0
let val = hot_zone as f32 + hot_dwell / 1000.0;
// 例如: 区域3停留120秒 → 3.12
```

---

## 四、关键代码路径与文件引用

### 4.1 模块依赖图

```
ret_dwell_heatmap.rs
├── vendor_common::Ema (指数移动平均)
└── libm::fabsf (no_std数学，条件编译)
```

### 4.2 关键函数调用链

```
process_frame(presence, variances, motion_energy, n_persons)
├── 帧计数递增
├── 子载波到区域映射
│   └── subs_per_zone = n_sc / 9 (或1)
├── 每区域处理
│   ├── 计算区域平均方差
│   ├── EMA平滑
│   └── 占用判定 + 停留累积
├── 会话管理
│   ├── 检测presence开始新会话
│   └── 检测空帧结束会话
├── 周期性报告 (每600帧)
│   ├── 发射DWELL_ZONE_UPDATE (每占用区域)
│   ├── 计算并发射HOT_ZONE
│   └── 计算并发射COLD_ZONE
├── 会话摘要 (连续100帧空)
│   └── 发射SESSION_SUMMARY
└── 返回事件切片
```

### 4.3 子载波到区域映射

```rust
let subs_per_zone = if n_sc >= NUM_ZONES { n_sc / NUM_ZONES } else { 1 };
let active_zones = if n_sc >= NUM_ZONES { NUM_ZONES } else { n_sc.max(1) };

for z in 0..active_zones {
    let start = z * subs_per_zone;
    let end = if z == active_zones - 1 { n_sc } else { start + subs_per_zone };
    // 处理区域z的子载波[start..end]
}
```

---

## 五、依赖与外部交互

### 5.1 内部依赖

| 模块 | 用途 | 路径 |
|------|------|------|
| vendor_common::Ema | 方差平滑 | `crate::vendor_common` |

### 5.2 外部依赖

| 依赖 | 用途 | 特性 |
|------|------|------|
| libm::fabsf | (预留，当前未使用) | no_std兼容 |

### 5.3 Host API使用

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| presence | i32 | Host DSP | 1=有人, 0=无人 |
| variances | &[f32] | Host CSI | 每子载波方差 |
| motion_energy | f32 | Host DSP | 运动能量(未使用) |
| n_persons | i32 | Host DSP | 人数估计 |

### 5.4 事件输出

| 事件ID | 值编码 | 发射时机 |
|--------|--------|----------|
| 410 | zone_id*1000 + seconds | 每30秒，区域有停留 |
| 411 | zone_id + seconds/1000 | 每30秒 |
| 412 | zone_id + seconds/1000 | 每30秒 |
| 413 | session_duration_seconds | 会话结束 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 子载波-区域映射简化
```rust
// 当前: 线性均匀分配
let subs_per_zone = n_sc / NUM_ZONES;
```
- **风险**: 实际Fresnel区域几何是非线性的
- **影响**: 区域边界可能与物理空间不完全对应

#### 6.1.2 方差阈值固定
```rust
const ZONE_OCCUPIED_THRESH: f32 = 0.015;
```
- **风险**: 不同环境噪声水平需要不同阈值
- **影响**: 在嘈杂环境可能误报，在安静环境可能漏报

#### 6.1.3 单人会话假设
- 当前设计假设会话期间是同一人或同一组人
- 多人先后进入可能被计为同一会话

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| n_sc < 9 | 只激活n_sc个区域，每个区域1个子载波 |
| n_sc = 0 | active_zones = 1，但无实际子载波处理 |
| 所有区域方差 < 0.015 | 无区域被标记为占用，无停留累积 |
| 会话期间区域切换 | 多个区域可同时累积停留时间 |
| 每小时重置 | 当前实现不自动重置，total_dwell_seconds持续累积 |

### 6.3 改进建议

#### 6.3.1 空间映射改进
```rust
// 建议: 支持非线性子载波映射
pub struct ZoneMapping {
    pub sc_indices: [usize; 4],  // 每个区域对应的子载波索引
    pub n_sc: usize,
}
```

#### 6.3.2 自适应阈值
```rust
// 建议: 基于历史方差自适应阈值
fn adaptive_threshold(&self, zone_history: &[f32]) -> f32 {
    let mean = mean(zone_history);
    let std = std_dev(zone_history);
    mean + 2.0 * std  // 2-sigma阈值
}
```

#### 6.3.3 多目标跟踪
```rust
// 建议: 支持多人同时停留不同区域
pub struct MultiPersonTracker {
    zone_occupants: [u8; 9],  // 每区域人数
}
```

#### 6.3.4 热力图可视化支持
```rust
// 建议: 输出标准化热力图数据
pub fn get_heatmap_normalized(&self) -> [f32; 9] {
    let max_dwell = self.zones.iter().map(|z| z.dwell_seconds).fold(0.0, f32::max);
    self.zones.map(|z| z.dwell_seconds / max_dwell)
}
```

### 6.4 测试覆盖分析

当前测试包含:
- ✅ 初始化状态
- ✅ 无presence无停留
- ✅ presence时停留累积
- ✅ 会话摘要发射
- ✅ 周期性区域更新
- ✅ 热点/冷点识别
- ✅ 越界访问处理
- ✅ 空方差切片处理

缺失测试:
- ❌ 多区域同时占用
- ❌ 会话边界条件(正好100帧)
- ❌ 子载波数边界(8, 9, 10)
- ❌ 长时间运行数值稳定性

---

## 七、部署注意事项

### 7.1 硬件部署

| 参数 | 要求 |
|------|------|
| 帧率 | 20Hz |
| 子载波 | 至少9个用于完整3x3网格 |
| 安装高度 | 2-3米 |
| 覆盖范围 | 约3m x 3m区域对应3x3网格 |

### 7.2 校准步骤

1. **网格对齐**: 确保3x3网格与实际空间对齐
2. **阈值调优**: 根据环境调整ZONE_OCCUPIED_THRESH
3. **验证**: 在已知位置停留，验证区域映射正确性

---

## 八、相关文件引用

| 文件 | 关系 | 说明 |
|------|------|------|
| `lib.rs` | 模块注册 | Category 4模块声明 |
| `vendor_common.rs` | 依赖 | Ema结构体 |
| `ret_customer_flow.rs` | 同级模块 | 客流计数 |
| `ret_queue_length.rs` | 同级模块 | 队列长度 |
| `ret_shelf_engagement.rs` | 同级模块 | 货架互动 |
| `ret_table_turnover.rs` | 同级模块 | 餐桌周转 |

---

## 九、版本历史

- **当前版本**: 基于wifi-densepose-wasm-edge v0.3.0
- **ADR参考**: ADR-041 (Vendor-integrated modules)
- **事件ID分配**: 410-413 (Retail & Hospitality系列)
