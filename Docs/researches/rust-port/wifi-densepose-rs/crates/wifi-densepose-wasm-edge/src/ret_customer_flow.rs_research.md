# ret_customer_flow.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/ret_customer_flow.rs`
- **大小**: 15,352 bytes
- **所属模块**: wifi-densepose-wasm-edge (WASM Edge 零售与酒店业算法)
- **事件ID范围**: 420-423 (Retail & Hospitality 系列)
- **ADR分类**: Category 4: Retail & Hospitality

---

## 一、场景与职责

### 1.1 功能定位
本模块实现了**定向客流计数**功能，使用非对称相位梯度分析来检测人员进出方向。它维护累计的入站/出站计数，并计算净占用率（入站-出站）。支持同时双向流量检测。

### 1.2 应用场景
- **零售门店**: 统计进店/离店客流，计算转化率
- **办公楼宇**: 监控各楼层/区域的人员流动
- **公共交通**: 统计上下车人数
- **活动场馆**: 实时监控场内人数，防止超载

### 1.3 架构角色
- 属于ADR-041 Category 4: Retail & Hospitality (事件ID 400-499)
- 与 `ret_dwell_heatmap.rs`、`ret_queue_length.rs`、`ret_shelf_engagement.rs` 协同工作
- 使用Host API: phase, amplitude, variance, motion energy

---

## 二、功能点目的

### 2.1 核心功能

| 功能 | 描述 | 事件ID | 触发条件 |
|------|------|--------|----------|
| 入站计数 | 人员进入检测 | 420 (INGRESS) | 检测到入站方向移动 |
| 出站计数 | 人员离开检测 | 421 (EGRESS) | 检测到出站方向移动 |
| 净占用率 | 当前场内人数 | 422 (NET_OCCUPANCY) | 每次穿越或周期性报告 |
| 每小时流量 | 小时级统计 | 423 (HOURLY_TRAFFIC) | 每小时结束时 |

### 2.2 方向检测原理

```
子载波分组:
- LOW组 (0..mid):  靠近入口侧子载波
- HIGH组 (mid..n): 远离入口侧子载波

相位梯度计算:
- low_gradient  = mean(phase[i] - prev_phase[i]) for i in LOW
- high_gradient = mean(phase[i] - prev_phase[i]) for i in HIGH

方向梯度:
- directional_gradient = low_gradient - high_gradient
  - positive → 入站 (从低到高)
  - negative → 出站 (从高到低)
```

---

## 三、具体技术实现

### 3.1 穿越检测算法

#### 3.1.1 检测条件
```rust
let is_crossing = gradient_mag > PHASE_GRADIENT_THRESH    // 0.15
    && motion_energy > MOTION_THRESH                       // 0.03
    && amp_change > AMPLITUDE_SPIKE_THRESH * 0.1          // 0.15
    && debounce_counter == 0;
```

#### 3.1.2 防抖动机制
```rust
if is_crossing {
    self.debounce_counter = CROSSING_DEBOUNCE;  // 10帧 (0.5s @ 20Hz)
    // ...计数...
}
```

### 3.2 EMA平滑

```rust
// 方向梯度EMA平滑
let smoothed = self.gradient_ema.update(directional_gradient);
self.gradient_history.push(smoothed);
```

### 3.3 关键数据结构

```rust
pub struct CustomerFlowTracker {
    prev_phases: [f32; MAX_SC],           // 上一帧相位
    prev_amplitudes: [f32; MAX_SC],       // 上一帧幅度
    gradient_ema: Ema,                     // 梯度EMA平滑器
    gradient_history: CircularBuffer<20>,  // 梯度历史(1秒)
    ingress_count: u32,                    // 累计入站
    egress_count: u32,                     // 累计出站
    hourly_ingress: u32,                   // 小时入站
    hourly_egress: u32,                    // 小时出站
    debounce_counter: u8,                  // 防抖动计数器
    phase_init: bool,                      // 相位初始化标志
    frame_count: u32,                      // 帧计数
    n_sc: usize,                           // 子载波数
}
```

### 3.4 核心常量

| 常量 | 值 | 说明 |
|------|-----|------|
| MAX_SC | 32 | 最大子载波数 |
| FRAME_RATE | 20.0 | 帧率(Hz) |
| FRAMES_PER_HOUR | 72000 | 每小时帧数 |
| NUM_GROUPS | 2 | 子载波分组数(低/高) |
| PHASE_GRADIENT_THRESH | 0.15 | 相位梯度阈值 |
| MOTION_THRESH | 0.03 | 运动能量阈值 |
| AMPLITUDE_SPIKE_THRESH | 1.5 | 幅度尖峰阈值 |
| CROSSING_DEBOUNCE | 10 | 防抖动帧数(0.5s) |
| GRADIENT_EMA_ALPHA | 0.2 | 梯度EMA因子 |
| GRADIENT_HISTORY | 20 | 梯度历史深度(1s) |
| OCCUPANCY_REPORT_INTERVAL | 100 | 占用率报告间隔(5s) |
| MAX_EVENTS | 4 | 每帧最大事件数 |

### 3.5 每小时流量编码

```rust
// 编码: ingress * 1000 + egress
let summary = self.hourly_ingress as f32 * 1000.0 + self.hourly_egress as f32;
```

解码示例:
- 值 15023 → 15人入站, 23人出站

---

## 四、关键代码路径与文件引用

### 4.1 模块依赖图

```
ret_customer_flow.rs
├── vendor_common::CircularBuffer (循环缓冲区)
├── vendor_common::Ema (指数移动平均)
└── libm::{fabsf, sqrtf} (no_std数学)
```

### 4.2 关键函数调用链

```
process_frame(phases, amplitudes, variance, motion_energy)
├── 初始化检查 (n_sc >= 4)
├── 防抖动递减
├── 相位初始化 (第一帧)
├── 计算方向梯度
│   ├── 分组计算low_gradient
│   ├── 分组计算high_gradient
│   └── directional_gradient = low - high
├── EMA平滑
├── 历史记录push
├── 幅度变化计算
├── 更新prev_phases/amplitudes
├── 穿越检测
│   └── 检查4个条件
├── 事件生成
│   ├── INGRESS/EGRESS (穿越时)
│   ├── NET_OCCUPANCY (穿越或周期)
│   └── HOURLY_TRAFFIC (每小时)
└── 返回事件切片
```

### 4.3 依赖模块详解

#### 4.3.1 CircularBuffer<20>
- 容量: 20个f32 (1秒历史 @ 20Hz)
- 用途: 存储梯度历史用于峰值检测
- 实现: 固定大小循环缓冲区，无堆分配

#### 4.3.2 Ema
- 公式: `value = alpha * sample + (1 - alpha) * value`
- alpha: 0.2
- 用途: 平滑方向梯度，减少噪声

---

## 五、依赖与外部交互

### 5.1 内部依赖

| 模块 | 用途 | 路径 |
|------|------|------|
| vendor_common::CircularBuffer | 梯度历史存储 | `crate::vendor_common` |
| vendor_common::Ema | 梯度平滑 | `crate::vendor_common` |

### 5.2 外部依赖

| 依赖 | 用途 | 特性 |
|------|------|------|
| libm::fabsf | 绝对值计算 | no_std兼容 |
| libm::sqrtf | (预留) | no_std兼容 |

### 5.3 Host API使用

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| phases | &[f32] | Host CSI | 子载波相位(unwrap) |
| amplitudes | &[f32] | Host CSI | 子载波幅度 |
| variance | f32 | Host DSP | 平均方差(未使用) |
| motion_energy | f32 | Host DSP | 运动能量 |

### 5.4 事件输出

| 事件ID | 值 | 发射时机 |
|--------|-----|----------|
| 420 | ingress_count | 入站检测 |
| 421 | egress_count | 出站检测 |
| 422 | net_occupancy | 穿越时或每5秒 |
| 423 | hourly_encoded | 每小时 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 子载波分组假设
```rust
let mid = n_sc / 2;
// 假设前半是LOW组(近入口)，后半是HIGH组(远入口)
```
- **风险**: 实际部署中子载波空间映射可能与假设不符
- **缓解**: 需要校准步骤确定实际的空间映射

#### 6.1.2 同时双向流量
- 当前实现每帧只检测一次穿越
- 如果两人同时反向穿越，可能只检测到一个方向

#### 6.1.3 多人并排
- 相位梯度方法假设单人依次通过
- 多人并排可能导致方向判断错误

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| n_sc < 4 | 返回空，初始化prev_phases |
| phases/amplitudes长度不等 | 取min长度处理 |
| 负净占用 | 钳位到0 (net_occupancy函数) |
| 每小时溢出 | u32累加，实际部署需定期重置 |
| debounce期间 | 忽略所有穿越事件 |

### 6.3 改进建议

#### 6.3.1 算法增强
1. **多区域支持**: 当前只支持单入口，可扩展为多区域
2. **速度估计**: 结合梯度幅度估计行走速度
3. **人群密度**: 结合n_persons估计人群密度影响

#### 6.3.2 配置灵活性
```rust
// 建议: 可配置的子载波分组
pub struct ZoneConfig {
    pub entrance_sc: Range<usize>,  // 入口侧子载波
    pub exit_sc: Range<usize>,      // 出口侧子载波
}
```

#### 6.3.3 精度提升
1. **自适应阈值**: PHASE_GRADIENT_THRESH可根据环境噪声自适应
2. **机器学习**: 使用轻量级分类器替代启发式规则
3. **多帧确认**: 穿越需要连续多帧确认

#### 6.3.4 代码改进
```rust
// 当前: variance参数未使用
pub fn process_frame(&mut self, ..., _variance: f32, ...)

// 建议: 使用variance辅助判断
let high_confidence = variance > VARIANCE_CONFIDENCE_THRESH;
```

### 6.4 测试覆盖分析

当前测试包含:
- ✅ 初始化状态
- ✅ 子载波不足处理
- ✅ 入站检测
- ✅ 出站检测
- ✅ 净占用钳位
- ✅ 周期性占用报告
- ✅ 防抖动功能

缺失测试:
- ❌ 每小时流量编码/解码
- ❌ 同时双向流量
- ❌ 快速连续穿越(边界情况)
- ❌ 子载波分组边界(n_sc为奇数)

---

## 七、部署注意事项

### 7.1 硬件部署

| 参数 | 要求 |
|------|------|
| 帧率 | 20Hz (可配置) |
| 子载波 | 至少4个，推荐16+ |
| 安装位置 | 入口正上方或侧面 |
| 覆盖范围 | 单个子载波约对应15-30cm |

### 7.2 校准步骤

1. **确定方向**: 标记哪个方向是入站
2. **子载波映射**: 确定LOW/HIGH组对应的空间位置
3. **阈值调优**: 根据实际环境调整PHASE_GRADIENT_THRESH
4. **验证**: 单人多次穿越验证准确性

---

## 八、相关文件引用

| 文件 | 关系 | 说明 |
|------|------|------|
| `lib.rs` | 模块注册 | Category 4模块声明 |
| `vendor_common.rs` | 依赖 | CircularBuffer, Ema |
| `ret_dwell_heatmap.rs` | 同级模块 | 停留热力图 |
| `ret_queue_length.rs` | 同级模块 | 队列长度估计 |
| `ret_shelf_engagement.rs` | 同级模块 | 货架互动检测 |
| `ret_table_turnover.rs` | 同级模块 | 餐桌周转率 |

---

## 九、版本历史

- **当前版本**: 基于wifi-densepose-wasm-edge v0.3.0
- **ADR参考**: ADR-041 (Vendor-integrated modules)
- **事件ID分配**: 420-423 (Retail & Hospitality系列)
