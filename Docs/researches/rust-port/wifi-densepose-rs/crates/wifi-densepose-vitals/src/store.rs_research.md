# store.rs 深度研究文档

## 场景与职责

`store.rs` 是 `wifi-densepose-vitals` crate 的生命体征数据存储模块，负责四阶段生命体征处理管道的最终阶段：

1. **预处理** (`CsiVitalPreprocessor`) - EMA 静态分量抑制
2. **呼吸提取** (`BreathingExtractor`) - 呼吸率估计
3. **心率提取** (`HeartRateExtractor`) - 心率估计
4. **异常检测** (`VitalAnomalyDetector`) - 临床警报
5. **数据存储** (`VitalSignStore`) - **本模块**

### 核心职责
- 存储生命体征读数历史记录
- 实现容量限制的环形缓冲区语义
- 提供统计摘要计算（均值、极值、有效比例）
- 支持历史数据查询和趋势分析

### 设计演进
根据代码注释，该模块设计为临时实现，计划在未来升级为 `TieredStore`（当 `ruvector-temporal-tensor` 可用时，ADR-021 phase 2）。

## 功能点目的

### 1. 生命体征存储 (`VitalSignStore`)
核心存储引擎：
- 基于 `Vec<VitalReading>` 的简单存储
- 容量限制的 FIFO 淘汰机制
- 预分配容量优化（最大 4096）

### 2. 统计摘要 (`VitalStats`)
提供历史数据的聚合统计：
- 读数计数
- 呼吸率/心率的均值和极值
- 有效读数比例

### 3. 数据访问接口
- `push`: 添加新读数（自动淘汰最旧）
- `latest`: 获取最新读数
- `history`: 获取最近 N 条读数
- `stats`: 计算统计摘要
- `clear`: 清空存储

## 具体技术实现

### 关键数据结构

```rust
/// 简单生命体征存储（容量限制的环形缓冲区语义）
pub struct VitalSignStore {
    readings: Vec<VitalReading>,  // 存储的读数（最旧在前）
    max_readings: usize,          // 最大保留读数
}

/// 存储的生命体征读数统计摘要
#[derive(Debug, Clone)]
pub struct VitalStats {
    pub count: usize,           // 读数数量
    pub rr_mean: f64,           // 平均呼吸率 (BPM)
    pub hr_mean: f64,           // 平均心率 (BPM)
    pub rr_min: f64,            // 最小呼吸率
    pub rr_max: f64,            // 最大呼吸率
    pub hr_min: f64,            // 最小心率
    pub hr_max: f64,            // 最大心率
    pub valid_fraction: f64,    // 有效读数比例
}

/// 生命体征读数（来自 types.rs）
pub struct VitalReading {
    pub respiratory_rate: VitalEstimate,
    pub heart_rate: VitalEstimate,
    pub subcarrier_count: usize,
    pub signal_quality: f64,
    pub timestamp_secs: f64,
}

pub struct VitalEstimate {
    pub value_bpm: f64,
    pub confidence: f64,
    pub status: VitalStatus,  // Valid, Degraded, Unreliable, Unavailable
}
```

### 关键流程

#### 1. 存储初始化
```rust
pub fn new(max_readings: usize) -> Self {
    Self {
        readings: Vec::with_capacity(max_readings.min(4096)),  // 限制预分配
        max_readings: max_readings.max(1),  // 至少保留 1 条
    }
}

pub fn default_capacity() -> Self {
    Self::new(3600)  // 3600 条 ≈ 1 小时（1 Hz 采样）
}
```

#### 2. 添加读数 (`push`)
```rust
pub fn push(&mut self, reading: VitalReading) {
    if self.readings.len() >= self.max_readings {
        self.readings.remove(0);  // 移除最旧的
    }
    self.readings.push(reading);
}
```

**注意**：使用 `Vec::remove(0)` 实现 FIFO，时间复杂度 O(n)。

#### 3. 历史查询 (`history`)
```rust
pub fn history(&self, n: usize) -> &[VitalReading] {
    let start = self.readings.len().saturating_sub(n);
    &self.readings[start..]
}
```
返回最近 N 条读数（如果存储不足 N 条则返回全部）。

#### 4. 统计计算 (`stats`)
```rust
pub fn stats(&self) -> Option<VitalStats> {
    if self.readings.is_empty() {
        return None;
    }

    let n = self.readings.len() as f64;
    let mut rr_sum = 0.0;
    let mut hr_sum = 0.0;
    let mut rr_min = f64::MAX;
    let mut rr_max = f64::MIN;
    let mut hr_min = f64::MAX;
    let mut hr_max = f64::MIN;
    let mut valid_count = 0_usize;

    for r in &self.readings {
        let rr = r.respiratory_rate.value_bpm;
        let hr = r.heart_rate.value_bpm;
        
        // 累加和
        rr_sum += rr;
        hr_sum += hr;
        
        // 更新极值
        rr_min = rr_min.min(rr);
        rr_max = rr_max.max(rr);
        hr_min = hr_min.min(hr);
        hr_max = hr_max.max(hr);
        
        // 统计有效读数
        if r.respiratory_rate.status == VitalStatus::Valid
            && r.heart_rate.status == VitalStatus::Valid
        {
            valid_count += 1;
        }
    }

    Some(VitalStats {
        count: self.readings.len(),
        rr_mean: rr_sum / n,
        hr_mean: hr_sum / n,
        rr_min,
        rr_max,
        hr_min,
        hr_max,
        valid_fraction: valid_count as f64 / n,
    })
}
```

### 协议与配置

#### 默认配置
| 配置 | 值 | 说明 |
|-----|-----|------|
| 默认容量 | 3600 | 约 1 小时（1 Hz 采样）|
| 最大预分配 | 4096 | 限制初始内存分配 |
| 最小容量 | 1 | 至少保留 1 条读数 |

#### 有效读数定义
```rust
// 呼吸率和心率都为 Valid 状态
r.respiratory_rate.status == VitalStatus::Valid
    && r.heart_rate.status == VitalStatus::Valid
```

## 关键代码路径与文件引用

### 内部依赖
- `crate::types::{VitalReading, VitalStatus}` - 存储数据类型

### 文件结构
```
wifi-densepose-vitals/src/
├── store.rs            # 本文件
├── types.rs            # VitalReading, VitalStatus 定义
├── lib.rs              # 模块导出
```

### 关键方法调用链
```
VitalSignStore::push()
  ├── 容量检查
  ├── 必要时 remove(0) 淘汰最旧
  └── push 新读数

VitalSignStore::stats()
  ├── 遍历所有读数
  ├── 累加均值
  ├── 追踪极值
  ├── 统计有效读数
  └── 返回 VitalStats
```

### 测试覆盖
模块包含 10 个单元测试：
- `empty_store` - 空存储行为
- `push_and_retrieve` - 添加和检索
- `eviction_at_capacity` - 容量淘汰
- `history_returns_last_n` - 历史查询
- `history_when_fewer_than_n` - 不足 N 条时的历史查询
- `stats_computation` - 统计计算
- `stats_valid_fraction` - 有效比例计算
- `clear_empties_store` - 清空功能
- `default_capacity_is_3600` - 默认容量

## 依赖与外部交互

### 外部依赖
- 无外部 crate 依赖（核心库仅使用标准库）

### 被调用方
- 通过 `lib.rs` 导出供外部使用
- 典型调用：生命体征监测系统的历史数据存储和趋势分析

### 使用示例
```rust
let mut store = VitalSignStore::new(3600);  // 1 小时容量

// 添加读数
store.push(VitalReading {
    respiratory_rate: VitalEstimate { value_bpm: 15.0, confidence: 0.9, status: VitalStatus::Valid },
    heart_rate: VitalEstimate { value_bpm: 72.0, confidence: 0.85, status: VitalStatus::Valid },
    subcarrier_count: 56,
    signal_quality: 0.9,
    timestamp_secs: 1700000000.0,
});

// 获取最新读数
if let Some(latest) = store.latest() {
    println!("HR: {} BPM", latest.heart_rate.value_bpm);
}

// 获取最近 10 条历史
let recent = store.history(10);

// 计算统计
if let Some(stats) = store.stats() {
    println!("Avg HR: {} BPM", stats.hr_mean);
    println!("Valid: {:.1}%", stats.valid_fraction * 100.0);
}
```

## 风险、边界与改进建议

### 已知风险

1. **性能问题**
   - `Vec::remove(0)` 实现 FIFO，时间复杂度 O(n)
   - 大容量存储（如 3600 条）时每次 push 都有显著开销
   - 统计计算遍历全量数据，O(n) 复杂度

2. **内存使用**
   - `Vec` 可能过度分配内存
   - 无压缩或降采样机制，长期存储占用大

3. **功能限制**
   - 无时间范围查询（只能按数量查询）
   - 无数据持久化机制
   - 无并发安全（非线程安全）

4. **统计精度**
   - 使用简单均值，对异常值敏感
   - 无趋势分析（上升/下降检测）

### 边界条件

| 边界场景 | 处理方式 |
|---------|---------|
| 容量为 0 | 限制为 1 |
| 空存储查询 | `latest()` 返回 None，`stats()` 返回 None |
| 历史查询 N > 存储量 | 返回全部 |
| 历史查询 N = 0 | 返回空切片 |
| 有效读数统计 | 需 RR 和 HR 同时为 Valid |

### 改进建议

1. **性能优化（高优先级）**
   - 使用 `VecDeque` 替代 `Vec` 实现 O(1) 的 push/pop
   - 或实现真正的环形缓冲区（固定数组 + 读写指针）
   ```rust
   // 建议实现
   pub struct VitalSignStore {
       buffer: Box<[VitalReading]>,
       head: usize,
       tail: usize,
       len: usize,
   }
   ```

2. **增量统计**
   - 维护运行统计（Welford 算法），避免每次全量遍历
   - 添加统计更新钩子到 `push` 方法

3. **时间索引**
   - 添加基于时间的查询接口
   ```rust
   pub fn range(&self, start: f64, end: f64) -> &[VitalReading];
   pub fn since(&self, seconds_ago: f64) -> &[VitalReading];
   ```

4. **数据持久化**
   - 添加序列化/反序列化支持（利用已有的 serde 特性）
   - 考虑添加自动保存/加载机制

5. **线程安全**
   - 考虑提供 `Arc<Mutex<VitalSignStore>>` 包装或内部可变性版本

6. **高级分析**
   - 添加趋势检测（上升/下降/稳定）
   - 实现变化率计算
   - 添加异常值检测和标记

7. **内存优化**
   - 实现数据压缩（如只存储变化值）
   - 添加降采样机制（长期存储低分辨率数据）

8. **与 TieredStore 的迁移路径**
   - 设计兼容的接口，便于未来迁移
   - 考虑添加存储后端抽象 trait
