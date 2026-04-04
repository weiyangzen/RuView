# preprocessor.rs 深度研究文档

## 场景与职责

`preprocessor.rs` 是 `wifi-densepose-vitals` crate 的 CSI 数据预处理模块，负责四阶段生命体征处理管道的第一阶段：

1. **预处理** (`CsiVitalPreprocessor`) - **本模块**
2. **呼吸提取** (`BreathingExtractor`) - 呼吸率估计
3. **心率提取** (`HeartRateExtractor`) - 心率估计
4. **异常检测** (`VitalAnomalyDetector`) - 临床警报

### 核心职责
- 抑制 CSI 子载波中的静态环境分量
- 提取由人体生理运动（呼吸、心跳）调制的信号残差
- 使用 EMA（指数移动平均）预测滤波器分离动态信号
- 为后续生命体征提取提供干净的残差数据

### 设计参考
该模块设计参考了 `wifi-densepose-wifiscan` crate 中的 `PredictiveGate`，采用相同的 EMA 预测滤波模式，但针对 ESP32 CSI 多子载波场景进行了优化。

## 功能点目的

### 1. CSI 生命体征预处理器 (`CsiVitalPreprocessor`)
核心预处理引擎：
- 为每个子载波维护独立的 EMA 预测状态
- 计算观测幅度与预测值的残差
- 自适应跟踪环境基线变化
- 支持运行时调整平滑因子

### 2. EMA 预测滤波
使用指数移动平均预测静态分量：
```
prediction[n] = alpha * amplitude[n] + (1 - alpha) * prediction[n-1]
residual[n] = amplitude[n] - prediction[n]
```

其中 `alpha` 控制适应速度：
- 较小的 alpha（如 0.05）：慢适应，更好的静态抑制
- 较大的 alpha（如 0.5）：快适应，更好的动态跟踪

## 具体技术实现

### 关键数据结构

```rust
/// EMA-based preprocessor that extracts body-modulated residuals
pub struct CsiVitalPreprocessor {
    predictions: Vec<f64>,    // 每个子载波的 EMA 预测值
    initialized: Vec<bool>,   // 每个子载波的初始化状态
    alpha: f64,               // EMA 平滑因子 (0.001 - 0.999)
    n_subcarriers: usize,     // 子载波槽位数
}

/// CSI 帧输入结构（来自 types.rs）
pub struct CsiFrame {
    pub amplitudes: Vec<f64>,      // 每个子载波的幅度
    pub phases: Vec<f64>,          // 每个子载波的相位（弧度）
    pub n_subcarriers: usize,      // 子载波数量
    pub sample_index: u64,         // 样本索引（单调递增）
    pub sample_rate_hz: f64,       // 采样率 (Hz)
}
```

### 关键流程

#### 1. 初始化
```rust
pub fn new(n_subcarriers: usize, alpha: f64) -> Self {
    Self {
        predictions: vec![0.0; n_subcarriers],
        initialized: vec![false; n_subcarriers],
        alpha: alpha.clamp(0.001, 0.999),  // 限制有效范围
        n_subcarriers,
    }
}
```

#### 2. 处理流程 (`process` 方法)
```rust
pub fn process(&mut self, frame: &CsiFrame) -> Option<Vec<f64>> {
    let n = frame.amplitudes.len().min(self.n_subcarriers);
    if n == 0 {
        return None;
    }

    let mut residuals = vec![0.0; n];

    for (i, residual) in residuals.iter_mut().enumerate().take(n) {
        if self.initialized[i] {
            // 计算残差：观测 - 预测
            *residual = frame.amplitudes[i] - self.predictions[i];
            
            // 更新 EMA 预测
            self.predictions[i] = self.alpha * frame.amplitudes[i] 
                                + (1.0 - self.alpha) * self.predictions[i];
        } else {
            // 首次观测：用当前值初始化预测
            self.predictions[i] = frame.amplitudes[i];
            self.initialized[i] = true;
            // 首帧残差设为 0（无先验可比较）
            *residual = 0.0;
        }
    }

    Some(residuals)
}
```

#### 3. 动态参数调整
```rust
pub fn set_alpha(&mut self, alpha: f64) {
    self.alpha = alpha.clamp(0.001, 0.999);
}
```

### 算法特性

#### EMA 滤波器特性
| 参数 | 效果 |
|-----|------|
| alpha = 0.05 | 慢适应，强静态抑制，适合稳定环境 |
| alpha = 0.1 | 平衡适应速度和抑制效果 |
| alpha = 0.5 | 快适应，弱静态抑制，适合动态环境 |

#### 收敛行为
- 对于恒定信号，残差呈指数衰减至 0
- 衰减时间常数：τ ≈ 1/α 个样本
- alpha = 0.05 时，约 100 个样本后残差衰减至初始值的 1% 以下

## 关键代码路径与文件引用

### 内部依赖
- `crate::types::CsiFrame` - 输入数据结构

### 文件结构
```
wifi-densepose-vitals/src/
├── preprocessor.rs     # 本文件
├── types.rs            # CsiFrame 定义
├── lib.rs              # 模块导出
```

### 关键方法调用链
```
CsiVitalPreprocessor::process()
  ├── 输入验证（非空检查）
  ├── 遍历子载波
  │   ├── 已初始化：计算残差 + 更新 EMA
  │   └── 未初始化：种子预测 + 标记初始化
  └── 返回残差向量
```

### 测试覆盖
模块包含 8 个单元测试：
- `empty_frame_returns_none` - 空帧返回 None
- `first_frame_residuals_are_zero` - 首帧残差为 0
- `static_signal_residuals_converge_to_zero` - 静态信号残差收敛至 0
- `step_change_produces_large_residual` - 阶跃变化产生大残差
- `reset_clears_state` - 重置功能
- `alpha_clamped` - alpha 参数边界限制
- `esp32_default_has_correct_subcarriers` - 默认配置正确

## 依赖与外部交互

### 外部依赖
- 无外部 crate 依赖（核心库仅使用标准库）

### 被调用方
- 通过 `lib.rs` 导出供外部使用
- 典型调用链：`CsiVitalPreprocessor::process()` → 残差 → `BreathingExtractor::extract()` / `HeartRateExtractor::extract()`

### 输入数据格式
```rust
CsiFrame {
    amplitudes: Vec<f64>,      // 每个子载波的幅度值
    phases: Vec<f64>,          // 每个子载波的相位（弧度，预处理后使用）
    n_subcarriers: usize,      // 子载波数量（ESP32 通常为 56）
    sample_index: u64,         // 样本索引
    sample_rate_hz: f64,       // 采样率（ESP32 CSI 通常为 100 Hz）
}
```

### 与 wifiscan crate 的关系
| 特性 | wifiscan::PredictiveGate | vitals::CsiVitalPreprocessor |
|-----|-------------------------|----------------------------|
| 数据类型 | f32 | f64 |
| 应用场景 | Windows WiFi 扫描 | ESP32 CSI |
| 阈值机制 | 有残差门限 | 无门限，输出所有残差 |
| 子载波/BSSID | 最多 32 | 56 |

## 风险、边界与改进建议

### 已知风险

1. **首帧残差为零**
   - 首帧残差始终为 0，可能丢失初始变化信息
   - 首次人体进入检测场景存在延迟

2. **固定 alpha 值**
   - 单一 alpha 值无法适应所有场景
   - 环境变化剧烈时可能需要手动调整

3. **无异常值处理**
   - 未对异常大值进行限幅或滤波
   - 突发噪声可能污染预测状态

4. **独立子载波处理**
   - 各子载波独立处理，未利用子载波间相关性
   - 可能错过跨子载波的协同信息

### 边界条件

| 边界场景 | 处理方式 |
|---------|---------|
| 空幅度向量 | 返回 None |
| 幅度长度 > n_subcarriers | 截断至 n_subcarriers |
| alpha < 0.001 | 限制为 0.001 |
| alpha > 0.999 | 限制为 0.999 |
| 重置后 | 所有子载波重新进入初始化状态 |

### 改进建议

1. **自适应 alpha**
   - 实现自适应 alpha 调整机制
   - 根据信号变化率动态调整适应速度
   ```rust
   // 示例：根据残差大小调整 alpha
   let adaptive_alpha = if residual.abs() > threshold {
       fast_alpha  // 快速适应大变化
   } else {
       slow_alpha  // 慢速适应稳定期
   };
   ```

2. **首帧处理优化**
   - 考虑使用非零初始残差（如首帧幅度的百分比）
   - 或实现预热期机制，预热期内不输出残差

3. **异常值处理**
   - 添加残差限幅（如 3-sigma 规则）
   - 实现中值滤波或 Hampel 滤波去除脉冲噪声

4. **子载波协同**
   - 考虑实现子载波间相关性分析
   - 利用相邻子载波信息增强鲁棒性

5. **性能优化**
   - 使用 SIMD 加速多子载波并行处理
   - 考虑使用固定大小数组避免堆分配（如果子载波数固定）

6. **可观测性**
   - 添加 `tracing` 日志记录预测状态变化
   - 导出 EMA 收敛指标用于调试
