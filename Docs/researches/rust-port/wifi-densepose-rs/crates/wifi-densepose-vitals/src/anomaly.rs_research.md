# anomaly.rs 深度研究文档

## 场景与职责

`anomaly.rs` 是 `wifi-densepose-vitals` crate 的核心异常检测模块，负责实时监控生命体征数据并检测临床相关的异常事件。该模块实现了基于统计学的异常检测算法，用于识别以下医疗紧急情况：

- **呼吸相关异常**：呼吸暂停(apnea)、呼吸过速(tachypnea)、呼吸过缓(bradypnea)
- **心脏相关异常**：心动过速(tachycardia)、心动过缓(bradycardia)
- **突发性变化**：生命体征的突然变化(sudden_change)

该模块设计用于 ESP32 CSI（Channel State Information）场景，可在资源受限的边缘设备上运行，为医疗监测和搜救场景提供实时警报能力。

## 功能点目的

### 1. 异常警报结构 (`AnomalyAlert`)
定义标准化的异常警报格式，包含：
- `vital_type`: 生命体征类型（respiratory/cardiac）
- `alert_type`: 具体异常类型
- `severity`: 严重程度评分 [0.0, 1.0]
- `message`: 人类可读的描述信息

### 2. Welford 在线统计算法 (`WelfordStats`)
实现数值稳定的运行统计计算：
- 在线计算均值和方差，无需存储所有历史数据
- 使用 Welford 算法避免数值溢出和精度损失
- 支持计算 z-score 用于异常检测

### 3. 生命体征异常检测器 (`VitalAnomalyDetector`)
核心检测引擎，功能包括：
- 维护呼吸率和心率的运行统计
- 维护滑动窗口历史数据
- 基于临床阈值和统计阈值双重检测
- 可配置的窗口大小和 z-score 阈值

## 具体技术实现

### 关键数据结构

```rust
// 异常警报结构
pub struct AnomalyAlert {
    pub vital_type: String,    // "respiratory" 或 "cardiac"
    pub alert_type: String,    // "apnea", "tachycardia" 等
    pub severity: f64,         // [0.0, 1.0]
    pub message: String,
}

// Welford 在线统计累加器
struct WelfordStats {
    count: u64,    // 样本计数
    mean: f64,     // 运行均值
    m2: f64,       // 平方差累加和（用于计算方差）
}

// 异常检测器主结构
pub struct VitalAnomalyDetector {
    rr_stats: WelfordStats,      // 呼吸率统计
    hr_stats: WelfordStats,      // 心率统计
    rr_history: Vec<f64>,        // 呼吸率历史窗口
    hr_history: Vec<f64>,        // 心率历史窗口
    window: usize,               // 最大窗口大小
    z_threshold: f64,            // z-score 阈值
}
```

### 关键流程

#### 1. Welford 在线更新算法
```rust
fn update(&mut self, value: f64) {
    self.count += 1;
    let delta = value - self.mean;
    self.mean += delta / self.count as f64;
    let delta2 = value - self.mean;
    self.m2 += delta * delta2;
}
```
该算法允许在单次遍历中计算均值和方差，时间复杂度 O(1)，空间复杂度 O(1)。

#### 2. Z-Score 计算
```rust
fn z_score(&self, value: f64) -> f64 {
    let sd = self.std_dev();
    if sd < 1e-10 {
        return 0.0;
    }
    (value - self.mean) / sd
}
```
用于量化当前值偏离历史均值的程度。

#### 3. 异常检测流程 (`check` 方法)
1. **更新历史数据**：将新读数加入滑动窗口，移除过期数据
2. **更新运行统计**：使用 Welford 算法更新均值和标准差
3. **预热检查**：至少需要 5 个样本才开始检测
4. **临床阈值检测**：
   - 呼吸暂停：RR < 4 BPM
   - 呼吸过速：RR > 30 BPM
   - 呼吸过缓：RR < 8 BPM
   - 心动过速：HR > 100 BPM
   - 心动过缓：HR < 50 BPM
5. **统计异常检测**：z-score 超过阈值时触发 sudden_change 警报
6. **置信度过滤**：仅当置信度 > 0.3 时才生成警报

#### 4. 严重程度计算
- **呼吸暂停**：固定 0.9（最高级别）
- **呼吸过速**：`((rr - 30.0) / 20.0).clamp(0.3, 1.0)`
- **呼吸过缓**：`((8.0 - rr) / 8.0).clamp(0.3, 0.8)`
- **心动过速**：`((hr - 100.0) / 80.0).clamp(0.3, 1.0)`
- **心动过缓**：`((50.0 - hr) / 30.0).clamp(0.3, 1.0)`
- **突然变化**：`(z.abs() / (threshold * 2.0)).clamp(0.2, 1.0)`

### 协议与配置

#### 默认配置
```rust
pub fn default_config() -> Self {
    Self::new(60, 2.5)  // 60个读数窗口，z阈值2.5
}
```

#### 临床阈值常量
| 异常类型 | 阈值 | 方向 |
|---------|------|------|
| 呼吸暂停 | < 4 BPM | 低于 |
| 呼吸过速 | > 30 BPM | 高于 |
| 呼吸过缓 | < 8 BPM | 低于 |
| 心动过速 | > 100 BPM | 高于 |
| 心动过缓 | < 50 BPM | 低于 |

## 关键代码路径与文件引用

### 内部依赖
- `crate::types::VitalReading` - 输入数据类型定义

### 文件结构
```
wifi-densepose-vitals/src/
├── anomaly.rs          # 本文件
├── types.rs            # VitalReading, VitalEstimate, VitalStatus 定义
├── lib.rs              # 模块导出
```

### 关键方法调用链
```
VitalAnomalyDetector::check()
  ├── WelfordStats::update()          # 更新统计
  ├── WelfordStats::z_score()         # 计算偏离度
  └── 生成 AnomalyAlert 向量
```

### 测试覆盖
模块包含 10 个单元测试：
- `no_alerts_for_normal_readings` - 正常读数不产生警报
- `detects_tachycardia` - 检测心动过速
- `detects_bradycardia` - 检测心动过缓
- `detects_apnea` - 检测呼吸暂停
- `detects_tachypnea` - 检测呼吸过速
- `detects_sudden_change` - 检测突然变化
- `reset_clears_state` - 重置功能
- `welford_stats_basic` - 统计算法正确性
- `welford_z_score` - z-score 计算
- `running_means_are_tracked` - 运行均值追踪
- `severity_is_clamped` - 严重程度边界检查

## 依赖与外部交互

### 外部依赖
- `serde` (可选): 支持 `AnomalyAlert` 的序列化/反序列化

### 被调用方
- 该模块通过 `lib.rs` 导出，供外部系统使用
- 典型使用场景：医疗监测设备、搜救机器人的生命体征监控

### 输入数据格式
```rust
VitalReading {
    respiratory_rate: VitalEstimate { value_bpm: f64, confidence: f64, status: VitalStatus },
    heart_rate: VitalEstimate { value_bpm: f64, confidence: f64, status: VitalStatus },
    subcarrier_count: usize,
    signal_quality: f64,
    timestamp_secs: f64,
}
```

## 风险、边界与改进建议

### 已知风险

1. **数值精度风险**
   - 标准差接近零时（< 1e-10），z-score 返回 0.0 而非无穷大
   - 长期运行可能导致浮点误差累积

2. **临床阈值硬编码**
   - 成人体质阈值可能不适用于儿童或特殊人群
   - 缺乏动态阈值调整机制

3. **滑动窗口性能**
   - 使用 `Vec::remove(0)` 实现 FIFO，时间复杂度 O(n)
   - 高频率数据流可能成为性能瓶颈

4. **置信度依赖**
   - 依赖输入数据的 `confidence` 字段，低质量数据源可能漏报

### 边界条件

| 边界场景 | 处理方式 |
|---------|---------|
| 样本数 < 5 | 返回空警报（预热期）|
| 标准差 ≈ 0 | z-score 返回 0 |
| 窗口满 | 移除最旧数据 |
| 置信度 ≤ 0.3 | 跳过该类型警报 |
| severity 计算 | 使用 clamp 确保 [0,1] 范围 |

### 改进建议

1. **性能优化**
   - 使用环形缓冲区（`VecDeque` 或固定数组索引）替代 `Vec` 实现 O(1) 的滑动窗口
   - 考虑使用 `arrayvec` 或 `smallvec` 避免堆分配

2. **功能增强**
   - 支持可配置的临床阈值（通过配置文件或运行时参数）
   - 添加趋势分析（上升/下降速率检测）
   - 实现警报去重和抑制机制（避免连续重复警报）

3. **算法改进**
   - 考虑使用指数加权移动平均（EWMA）替代简单滑动窗口
   - 引入自适应阈值（基于历史变异系数动态调整）
   - 添加多变量异常检测（同时考虑 RR 和 HR 的关联性）

4. **可观测性**
   - 添加 `tracing` 日志记录异常检测事件
   - 导出统计指标（处理读数计数、警报频率等）

5. **安全性**
   - 考虑添加输入值范围验证（防止 NaN/Inf 污染统计）
   - 实现统计状态的持久化/恢复机制
