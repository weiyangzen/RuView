# ret_queue_length.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/ret_queue_length.rs`
- **大小**: 12,860 bytes
- **所属模块**: wifi-densepose-wasm-edge (WASM Edge 零售与酒店业算法)
- **事件ID范围**: 400-403 (Retail & Hospitality 系列)
- **ADR分类**: Category 4: Retail & Hospitality

---

## 一、场景与职责

### 1.1 功能定位
本模块实现了**队列长度估计**功能，使用Little's Law（L = λ × W）从CSI数据中估计队列长度和等待时间。它跟踪加入率（λ）和服务率（μ），然后应用排队论公式估计平均等待时间。

### 1.2 应用场景
- **零售收银台**: 监控排队长度，及时增开收银台
- **客服中心**: 估计客户等待时间，优化人员配置
- **餐厅等位**: 告知顾客预计等待时间
- **医院候诊**: 优化患者流量管理

### 1.3 架构角色
- 属于ADR-041 Category 4: Retail & Hospitality (事件ID 400-499)
- 与 `ret_customer_flow.rs`、`ret_dwell_heatmap.rs`、`ret_shelf_engagement.rs` 协同工作
- 使用Host API: presence, n_persons, variance, motion energy

---

## 二、功能点目的

### 2.1 核心功能

| 功能 | 描述 | 事件ID | 触发条件 |
|------|------|--------|----------|
| 队列长度 | 当前估计队列长度 | 400 (QUEUE_LENGTH) | 每1秒 |
| 等待时间估计 | 预计等待秒数 | 401 (WAIT_TIME_ESTIMATE) | 每30秒 |
| 服务率 | 服务速度(人/分钟) | 402 (SERVICE_RATE) | 每30秒 |
| 队列告警 | 队列过长告警 | 403 (QUEUE_ALERT) | 队列≥5人 |

### 2.2 Little's Law应用

```
Little's Law: L = λ × W

其中:
- L = 队列中的平均人数 (queue length)
- λ = 到达率 (arrival rate, 人/分钟)
- W = 平均等待时间 (wait time)

推导等待时间:
W = L / λ

如果 λ 接近0，报告等待时间为0。
```

---

## 三、具体技术实现

### 3.1 到达/离开检测

#### 3.1.1 到达检测
```rust
// 人数增加
if n > self.prev_n_persons {
    let delta = (n - self.prev_n_persons) as u16;
    self.arrivals_in_window += delta;
}
// 或: presence边缘 + 方差尖峰
else if !self.prev_presence && is_present {
    let var_delta = fabsf(variance - self.prev_variance);
    if var_delta > JOIN_VARIANCE_THRESH {  // 0.05
        self.arrivals_in_window += 1;
    }
}
```

#### 3.1.2 离开检测
```rust
// 人数减少
if n < self.prev_n_persons {
    let delta = (self.prev_n_persons - n) as u16;
    self.departures_in_window += delta;
}
// 或: presence边缘 + 低运动
else if self.prev_presence && !is_present && motion_energy < DEPART_MOTION_THRESH {
    self.departures_in_window += 1;
}
```

### 3.2 队列长度估计

```rust
// 原始队列长度 = max(0, n_persons)
let raw_queue = if n > 0 { n as f32 } else { 0.0 };

// EMA平滑
self.queue_ema.update(raw_queue);
self.current_queue = (self.queue_ema.value + 0.5) as u8;  // 四舍五入

// 上限限制
if self.current_queue > MAX_QUEUE as u8 {  // 20
    self.current_queue = MAX_QUEUE as u8;
}
```

### 3.3 服务率计算

```rust
// 每30秒窗口计算一次
if self.window_frame_count >= SERVICE_WINDOW_FRAMES {  // 600帧
    let window_minutes = self.window_frame_count as f32 / (FRAME_RATE * 60.0);
    
    let arr_rate = self.arrivals_in_window as f32 / window_minutes;  // 人/分钟
    let svc_rate = self.departures_in_window as f32 / window_minutes;
    
    // EMA平滑
    self.arrival_rate_ema.update(arr_rate);
    self.service_rate_ema.update(svc_rate);
    
    // 使用Little's Law计算等待时间
    let wait_time = if self.arrival_rate_ema.value > 0.1 {
        (self.current_queue as f32) / (self.arrival_rate_ema.value / 60.0)  // 转换为秒
    } else {
        0.0
    };
}
```

### 3.4 关键数据结构

```rust
pub struct QueueLengthEstimator {
    queue_ema: Ema,                  // 队列长度EMA
    arrival_rate_ema: Ema,           // 到达率EMA
    service_rate_ema: Ema,           // 服务率EMA
    prev_n_persons: i32,             // 上一帧人数
    prev_presence: bool,             // 上一帧presence
    arrivals_in_window: u16,         // 当前窗口到达数
    departures_in_window: u16,       // 当前窗口离开数
    frame_count: u32,                // 帧计数
    window_frame_count: u32,         // 窗口帧计数
    prev_variance: f32,              // 上一帧方差
    current_queue: u8,               // 当前队列长度估计
    alert_active: bool,              // 告警状态(防止重复告警)
}
```

### 3.5 核心常量

| 常量 | 值 | 说明 |
|------|-----|------|
| FRAME_RATE | 20.0 | 帧率(Hz) |
| REPORT_INTERVAL | 20 | 队列长度报告间隔(1s) |
| SERVICE_WINDOW_FRAMES | 600 | 服务率计算窗口(30s) |
| QUEUE_EMA_ALPHA | 0.1 | 队列长度EMA因子 |
| RATE_EMA_ALPHA | 0.05 | 速率EMA因子 |
| JOIN_VARIANCE_THRESH | 0.05 | 加入方差阈值 |
| DEPART_MOTION_THRESH | 0.02 | 离开运动阈值 |
| QUEUE_ALERT_THRESH | 5.0 | 队列告警阈值(人) |
| MAX_QUEUE | 20 | 最大队列长度 |
| RATE_HISTORY | 1200 | 速率历史窗口(60s) |

### 3.6 告警机制

```rust
// 触发告警
if self.current_queue as f32 >= QUEUE_ALERT_THRESH && !self.alert_active {
    self.alert_active = true;
    emit EVENT_QUEUE_ALERT(self.current_queue as f32);
}
// 解除告警 (滞后1人)
else if (self.current_queue as f32) < QUEUE_ALERT_THRESH - 1.0 {
    self.alert_active = false;
}
```

---

## 四、关键代码路径与文件引用

### 4.1 模块依赖图

```
ret_queue_length.rs
├── vendor_common::Ema (指数移动平均)
└── libm::fabsf (no_std数学，条件编译)
```

### 4.2 关键函数调用链

```
process_frame(presence, n_persons, variance, motion_energy)
├── 帧计数递增
├── 到达检测
│   ├── 人数增加检测
│   └── presence边缘+方差尖峰检测
├── 离开检测
│   ├── 人数减少检测
│   └── presence边缘+低运动检测
├── 更新prev状态
├── 队列长度EMA更新
├── 周期性报告 (每20帧)
│   └── 发射QUEUE_LENGTH
├── 服务窗口处理 (每600帧)
│   ├── 计算到达率/服务率
│   ├── EMA平滑
│   ├── 发射SERVICE_RATE
│   └── 计算并发射WAIT_TIME_ESTIMATE
├── 告警检查
│   └── 发射QUEUE_ALERT
└── 返回事件切片
```

### 4.3 EMA平滑器使用

```rust
// 队列长度平滑 (快速响应)
queue_ema: Ema::new(0.1)

// 速率平滑 (慢速响应，减少噪声)
arrival_rate_ema: Ema::new(0.05)
service_rate_ema: Ema::new(0.05)
```

---

## 五、依赖与外部交互

### 5.1 内部依赖

| 模块 | 用途 | 路径 |
|------|------|------|
| vendor_common::Ema | 队列长度和速率平滑 | `crate::vendor_common` |

### 5.2 外部依赖

| 依赖 | 用途 | 特性 |
|------|------|------|
| libm::fabsf | 方差差值绝对值 | no_std兼容 |

### 5.3 Host API使用

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| presence | i32 | Host DSP | 1=有人, 0=无人 |
| n_persons | i32 | Host DSP | 估计人数 |
| variance | f32 | Host DSP | 平均方差 |
| motion_energy | f32 | Host DSP | 运动能量 |

### 5.4 事件输出

| 事件ID | 值 | 发射时机 |
|--------|-----|----------|
| 400 | current_queue | 每1秒 |
| 401 | wait_time_seconds | 每30秒 |
| 402 | service_rate | 每30秒 |
| 403 | current_queue | 队列≥5人(单次) |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 负输入处理
```rust
let n = if n_persons < 0 { 0 } else { n_persons };
```
- **风险**: 负人数被钳位到0，可能掩盖传感器故障
- **建议**: 添加健康检查，负值时发射诊断事件

#### 6.1.2 到达率接近0
```rust
let wait_time = if self.arrival_rate_ema.value > 0.1 {
    (self.current_queue as f32) / (self.arrival_rate_ema.value / 60.0)
} else {
    0.0
};
```
- **风险**: 低到达率时等待时间被报告为0，可能误导
- **建议**: 报告"无法估计"或使用最大观察等待时间

#### 6.1.3 单窗口假设
- Little's Law假设系统处于稳态
- 实际队列可能有突发到达，导致估计不准确

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| n_persons < 0 | 按0处理 |
| n_persons > 20 | 钳位到20 |
| 到达率 = 0 | 等待时间报告为0 |
| 30秒窗口内无到达 | 服务率=0，等待时间=0 |
| 队列在5人上下波动 | 告警可能有抖动(有1人滞后) |

### 6.3 改进建议

#### 6.3.1 多队列支持
```rust
// 建议: 支持多个服务点
pub struct MultiQueueEstimator {
    queues: [QueueLengthEstimator; 4],  // 最多4个队列
}
```

#### 6.3.2 预测性估计
```rust
// 建议: 基于趋势预测未来队列长度
fn predict_queue(&self, seconds_ahead: u32) -> f32 {
    let trend = self.queue_ema.value - self.prev_queue_ema.value;
    self.queue_ema.value + trend * seconds_ahead as f32
}
```

#### 6.3.3 置信度指标
```rust
// 建议: 输出估计置信度
pub struct QueueEstimate {
    pub length: u8,
    pub confidence: f32,  // 基于方差和历史准确性
}
```

#### 6.3.4 自适应窗口
```rust
// 建议: 根据流量自适应调整窗口大小
fn adaptive_window(&self) -> u32 {
    if self.arrival_rate_ema.value > 10.0 {
        300  // 高流量: 15秒窗口
    } else {
        600  // 低流量: 30秒窗口
    }
}
```

### 6.4 测试覆盖分析

当前测试包含:
- ✅ 初始化状态
- ✅ 空队列周期性报告
- ✅ 队列随人数增长
- ✅ 到达检测
- ✅ 离开检测
- ✅ 队列告警
- ✅ 服务率计算
- ✅ 负输入处理

缺失测试:
- ❌ 边界条件: 正好5人告警阈值
- ❌ 高负载场景 (>20人)
- ❌ 长时间运行EMA稳定性
- ❌ 方差阈值边界 (正好0.05)

---

## 七、部署注意事项

### 7.1 硬件部署

| 参数 | 要求 |
|------|------|
| 帧率 | 20Hz |
| 子载波 | 至少4个 |
| 安装位置 | 队列上方或侧面 |
| 覆盖范围 | 确保覆盖整个队列区域 |

### 7.2 校准步骤

1. **人数校准**: 验证n_persons与实际人数对应关系
2. **阈值调优**: 根据环境调整JOIN_VARIANCE_THRESH
3. **验证**: 记录实际等待时间，与估计值对比校准

---

## 八、相关文件引用

| 文件 | 关系 | 说明 |
|------|------|------|
| `lib.rs` | 模块注册 | Category 4模块声明 |
| `vendor_common.rs` | 依赖 | Ema结构体 |
| `ret_customer_flow.rs` | 同级模块 | 客流计数 |
| `ret_dwell_heatmap.rs` | 同级模块 | 停留热力图 |
| `ret_shelf_engagement.rs` | 同级模块 | 货架互动 |
| `ret_table_turnover.rs` | 同级模块 | 餐桌周转 |

---

## 九、版本历史

- **当前版本**: 基于wifi-densepose-wasm-edge v0.3.0
- **ADR参考**: ADR-041 (Vendor-integrated modules)
- **事件ID分配**: 400-403 (Retail & Hospitality系列)
