# ruv-neural-esp32/src/power.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`power.rs` 是 rUv Neural ESP32 边缘计算 crate 的电源管理模块，负责电池供电 ESP32 传感器节点的功耗优化。通过动态调整占空比（duty cycle）和工作模式，在数据采集质量和电池续航之间取得平衡。

### 1.2 应用场景
- **野外长期部署**: 无外部电源，依赖电池供电的传感器节点
- **可穿戴设备**: 需要长时间运行的便携神经监测设备
- **节能模式切换**: 根据电池状态自动调整工作强度
- **续航预估**: 部署前估算电池使用时间

### 1.3 架构角色
```
电池状态 ──> power.rs ──> 占空比优化 ──> 睡眠调度
                │
                ▼
           工作模式选择
         (Active/LowPower/UltraLowPower/Sleep)
```

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 | 使用场景 |
|------|------|----------|
| `PowerMode` 枚举 | 定义四种功耗模式 | 根据任务需求选择 |
| `PowerConfig` 结构体 | 配置功耗参数 | 系统初始化 |
| `PowerManager` 结构体 | 管理电池状态和优化 | 主电源管理器 |
| `estimate_runtime()` | 估算电池续航时间 | 部署前规划 |
| `should_sleep()` | 判断当前是否应该进入睡眠 | 主循环决策 |
| `optimize_duty_cycle()` | 自动优化占空比达到目标续航 | 自适应节能 |

### 2.2 功耗模式对比

| 模式 | 电流消耗 | 适用场景 |
|------|----------|----------|
| `Active` | 240 mA | 全速采样、实时传输 |
| `LowPower` | 80 mA | 降低采样率、WiFi 节能 |
| `UltraLowPower` | 20 mA | 间歇采样、批量传输 |
| `Sleep` | 0.01 mA | 深度睡眠、定时唤醒 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// 功耗模式枚举
pub enum PowerMode {
    Active,          // 全速运行
    LowPower,        // 降低时钟，WiFi 节能
    UltraLowPower,   // 最小外设，采样间睡眠
    Sleep,           // 深度睡眠
}

impl PowerMode {
    /// ESP32-S3 各模式估计电流
    pub fn estimated_current_ma(&self) -> f64 {
        match self {
            PowerMode::Active => 240.0,
            PowerMode::LowPower => 80.0,
            PowerMode::UltraLowPower => 20.0,
            PowerMode::Sleep => 0.01,
        }
    }
}
```

```rust
/// 电源配置
pub struct PowerConfig {
    pub mode: PowerMode,               // 基础工作模式
    pub sleep_between_samples: bool,   // 采样间是否睡眠
    pub sample_duty_cycle: f64,        // 采样占空比 (0.0-1.0)
    pub wifi_duty_cycle: f64,          // WiFi 占空比 (0.0-1.0)
}
```

```rust
/// 电源管理器
pub struct PowerManager {
    config: PowerConfig,
    battery_mv: u32,                   // 当前电池电压
    estimated_runtime_hours: f64,      // 估计续航时间
}
```

### 3.2 核心算法

#### 3.2.1 续航时间估算
```rust
pub fn estimate_runtime(&self, battery_capacity_mah: u32) -> f64 {
    let active_current = self.config.mode.estimated_current_ma();
    let sleep_current = PowerMode::Sleep.estimated_current_ma();

    // 采样占空比限制在 [0, 1]
    let sample_active = self.config.sample_duty_cycle.clamp(0.0, 1.0);
    let wifi_active = self.config.wifi_duty_cycle.clamp(0.0, 1.0);

    // WiFi 额外消耗约 80mA
    let wifi_overhead = 80.0 * wifi_active;

    // 有效电流 = 活跃电流 × 采样占空比 + 睡眠电流 × (1-占空比) + WiFi 开销
    let effective_current =
        active_current * sample_active + sleep_current * (1.0 - sample_active) + wifi_overhead;

    battery_capacity_mah as f64 / effective_current
}
```

#### 3.2.2 睡眠决策
```rust
pub fn should_sleep(&self, current_time_us: u64) -> bool {
    if !self.config.sleep_between_samples {
        return false;
    }
    
    let period_us: u64 = 1_000_000;  // 1 秒周期
    let active_us = (self.config.sample_duty_cycle * period_us as f64) as u64;
    let position = current_time_us % period_us;
    
    // 当前时间超过活跃窗口，应该睡眠
    position >= active_us
}
```

**周期模式**: 
```
时间: 0          active_us              1_000_000 us
      │<──活跃──>|<──────睡眠──────────>│
      ▼          ▼                      ▼
      ████████████                      
                 ↑______________________↑
```

#### 3.2.3 占空比优化（二分查找）
```rust
pub fn optimize_duty_cycle(&mut self, target_runtime_hours: f64) {
    let battery_mah = 2000u32;  // 参考电池容量
    let mut low = 0.01_f64;
    let mut high = 1.0_f64;

    // 50 次迭代二分查找
    for _ in 0..50 {
        let mid = (low + high) / 2.0;
        self.config.sample_duty_cycle = mid;
        self.config.wifi_duty_cycle = mid;
        
        let runtime = self.estimate_runtime(battery_mah);
        
        if runtime < target_runtime_hours {
            high = mid;  // 续航不够，降低占空比
        } else {
            low = mid;   // 续航足够，可以提高占空比
        }
    }

    self.config.sample_duty_cycle = low;
    self.config.wifi_duty_cycle = low;
    self.estimated_runtime_hours = self.estimate_runtime(battery_mah);
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块内部路径

| 功能 | 代码行 | 说明 |
|------|--------|------|
| 功耗模式定义 | 8-31 | `PowerMode` 枚举及电流估计 |
| 配置结构体 | 33-55 | `PowerConfig` 及默认值 |
| 管理器定义 | 57-62 | `PowerManager` 结构体 |
| 构造函数 | 64-72 | `new()` 初始化 |
| 续航估算 | 74-96 | `estimate_runtime()` |
| 睡眠决策 | 98-111 | `should_sleep()` |
| 占空比优化 | 113-136 | `optimize_duty_cycle()` |
| 状态更新 | 138-157 | 电池电压和配置访问 |
| 单元测试 | 160-242 | 7 个测试用例 |

### 4.2 外部依赖引用

```rust
use serde::{Deserialize, Serialize};  // 配置序列化
```

### 4.3 测试覆盖

| 测试函数 | 测试内容 |
|----------|----------|
| `test_estimate_runtime_active` | 全速模式续航计算 |
| `test_estimate_runtime_low_duty` | 低占空比续航计算 |
| `test_should_sleep` | 睡眠决策逻辑 |
| `test_should_sleep_disabled` | 禁用睡眠时的行为 |
| `test_optimize_duty_cycle` | 占空比自动优化 |
| `test_power_mode_current` | 功耗模式电流排序 |

---

## 5. 依赖与外部交互

### 5.1 上游依赖（输入）

| 依赖 | 来源 | 用途 |
|------|------|------|
| `serde` | 外部 crate | 配置序列化/反序列化 |

### 5.2 下游消费者（输出）

| 消费者 | 消费方式 | 用途 |
|--------|----------|------|
| 主应用循环 | 调用 `should_sleep()` | 决定是否进入睡眠 |
| 部署工具 | 调用 `estimate_runtime()` | 电池规划 |
| 自适应系统 | 调用 `optimize_duty_cycle()` | 动态节能 |

### 5.3 与硬件的交互

```
┌─────────────────┐
│  PowerManager   │
│   (本模块)      │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌────────┐  ┌──────────┐
│ 电池ADC │  │ ESP32    │
│ 读取电压 │  │ 睡眠控制  │
└────────┘  └──────────┘
```

**注意**: 本模块为纯软件逻辑，实际硬件控制需通过 ESP32 HAL 实现。

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 硬编码电流值 | 中 | ESP32-S3 的电流值为估计值，实际可能差异大 |
| 参考电池容量 | 中 | `optimize_duty_cycle()` 硬编码 2000mAh |
| 无电压曲线 | 中 | 未考虑锂电池放电曲线（非线性） |
| 温度影响 | 低 | 未考虑温度对电池容量的影响 |
| WiFi 功耗简化 | 低 | 固定 80mA 开销，实际与信号强度相关 |

### 6.2 边界限制

- **电池类型**: 假设为单节 LiPo (3.7V, 4.2V 满电)
- **电流精度**: 估计值基于 ESP32-S3 规格书，实际因外设而异
- **时间精度**: 依赖 ESP32 定时器精度
- **优化目标**: 仅优化占空比，不优化工作模式选择

### 6.3 改进建议

#### 6.3.1 短期改进
1. **可配置参考容量**: `optimize_duty_cycle()` 接受 `battery_mah` 参数
2. **电压阈值**: 添加低电量警告和自动降功率阈值

```rust
pub fn battery_level(&self) -> BatteryLevel {
    match self.battery_mv {
        0..=3300 => BatteryLevel::Critical,  // < 10%
        3301..=3600 => BatteryLevel::Low,    // 10-40%
        3601..=4000 => BatteryLevel::Medium, // 40-80%
        _ => BatteryLevel::High,             // > 80%
    }
}
```

3. **实际电流校准**: 添加 `measured_current_ma` 字段，用实测值替代估计值

#### 6.3.2 中期改进
1. **锂电池曲线**: 集成锂电池放电曲线，提高剩余时间估算精度
2. **温度补偿**: 根据温度调整容量估算
3. **历史学习**: 记录实际功耗，优化估计模型

#### 6.3.3 长期改进
1. **预测性优化**: 根据预期任务负载预调整占空比
2. **能量收集**: 支持太阳能等能量收集系统的管理
3. **多电池支持**: 支持电池组管理

### 6.4 与 Python 原版的差异

| 方面 | Rust 实现 | Python 原版 |
|------|-----------|-------------|
| 计算效率 | 编译优化，适合嵌入式 | 解释执行 |
| 类型安全 | 占空比自动限制在 [0,1] | 需运行时检查 |
| 序列化 | 原生 serde 支持 | 可能使用 pickle/json |
| 硬件集成 | 需通过 FFI/HAL | 可能使用 MicroPython |

### 6.5 生产环境注意事项

1. **电流校准**: 部署前使用电流表校准 `estimated_current_ma()`
2. **电池特性**: 使用实际电池的放电曲线数据
3. **安全阈值**: 设置保守的低电量关机阈值，防止过放
4. **温度监控**: 高温环境需降低充电电流和放电功率

---

## 附录：代码统计

- **总行数**: 242 行
- **代码行**: ~160 行
- **文档/注释**: ~35 行
- **测试代码**: ~90 行
- **测试覆盖率**: 7 个测试用例

## 附录：功耗计算示例

```
场景: 2000mAh 电池，Active 模式，50% 采样占空比，25% WiFi 占空比

计算:
- 活跃电流 = 240 mA
- 睡眠电流 = 0.01 mA
- WiFi 开销 = 80 mA × 0.25 = 20 mA
- 有效电流 = 240 × 0.5 + 0.01 × 0.5 + 20 = 120 + 0.005 + 20 = 140.005 mA
- 续航时间 = 2000 / 140.005 ≈ 14.28 小时
```
