# hardware_norm.rs 深度研究文档

## 场景与职责

`hardware_norm.rs` 是 WiFi-DensePose 信号处理库中的**硬件归一化模块**，实现 ADR-027 MERIDIAN Phase 1 规范。该模块解决跨硬件 CSI（Channel State Information）数据兼容性问题，使在一个 WiFi 芯片组上训练的模型能够泛化到其他芯片组。

**核心场景：**
- **多硬件支持**：处理来自 ESP32-S3、Intel 5300 NIC、Atheros 等不同芯片组的 CSI 数据
- **模型泛化**：通过将不同硬件的 CSI 数据归一化到统一的规范表示，确保模型跨硬件通用
- **信号预处理**：在特征提取前对原始 CSI 帧进行标准化处理

## 功能点目的

### 1. 硬件类型检测与抽象
- **目的**：根据子载波数量自动识别硬件类型
- **支持的硬件**：
  - ESP32-S3 (64 subcarriers, 1x1 SISO)
  - Intel 5300 NIC (30 subcarriers, up to 3x3 MIMO)
  - Atheros (56 subcarriers, up to 3x3 MIMO)
  - Generic (56 subcarriers, 1x1 SISO fallback)

### 2. 子载波重采样
- **目的**：将不同数量的子载波统一重采样到规范子载波数（默认 56）
- **算法**：Catmull-Rom 三次插值（Cubic Interpolation）
- **数学原理**：使用四个控制点计算平滑曲线，保持信号的连续性和可导性

### 3. 幅度 Z-Score 归一化
- **目的**：将幅度数据归一化为零均值、单位方差
- **支持**：硬件特定的统计参数或动态计算

### 4. 相位净化
- **目的**：消除相位缠绕（phase wrapping）和线性趋势
- **步骤**：
  1. 相位解缠绕（unwrap）：处理 2π 跳变
  2. 线性趋势去除：最小二乘法拟合并减去线性趋势

## 具体技术实现

### 关键数据结构

```rust
/// 硬件类型枚举
pub enum HardwareType {
    Esp32S3,    // 64 subcarriers
    Intel5300,  // 30 subcarriers
    Atheros,    // 56 subcarriers
    Generic,    // 56 subcarriers (fallback)
}

/// 幅度统计参数
pub struct AmplitudeStats {
    pub mean: f64,
    pub std: f64,
}

/// 规范 CSI 帧（归一化后的输出）
pub struct CanonicalCsiFrame {
    pub amplitude: Vec<f32>,      // Z-score 归一化幅度
    pub phase: Vec<f32>,          // 净化后的相位
    pub hardware_type: HardwareType,
}

/// 硬件归一化器（核心结构）
pub struct HardwareNormalizer {
    canonical_subcarriers: usize,  // 默认 56
    hw_stats: HashMap<HardwareType, AmplitudeStats>,
}
```

### 关键算法流程

#### 1. Catmull-Rom 三次插值
```rust
fn resample_cubic(src: &[f64], dst_len: usize) -> Vec<f64> {
    // 计算采样比例
    let ratio = (n - 1) as f64 / (dst_len - 1).max(1) as f64;
    
    // 对每个目标点计算插值
    for i in 0..dst_len {
        let x = i as f64 * ratio;
        let idx = x.floor() as isize;
        let t = x - idx as f64;
        
        // 获取四个控制点（p0, p1, p2, p3）
        let p0 = src[clamp_idx(idx - 1, n)];
        let p1 = src[clamp_idx(idx, n)];
        let p2 = src[clamp_idx(idx + 1, n)];
        let p3 = src[clamp_idx(idx + 2, n)];
        
        // Catmull-Rom 多项式系数
        let a = -0.5 * p0 + 1.5 * p1 - 1.5 * p2 + 0.5 * p3;
        let b = p0 - 2.5 * p1 + 2.0 * p2 - 0.5 * p3;
        let c = -0.5 * p0 + 0.5 * p2;
        
        // 计算插值结果
        a * t * t * t + b * t * t + c * t + p1
    }
}
```

#### 2. 相位解缠绕与去趋势
```rust
fn sanitize_phase(phase: &[f64]) -> Vec<f64> {
    // Step 1: 解缠绕（Unwrap）
    let mut correction = 0.0;
    for i in 1..len {
        let diff = phase[i] - prev;
        if diff > PI { correction -= 2.0 * PI; }
        else if diff < -PI { correction += 2.0 * PI; }
        uw[i] = phase[i] + correction;
    }
    
    // Step 2: 最小二乘去趋势
    // 计算斜率和截距
    let slope = num / den;  // 最小二乘法
    let intercept = ym - slope * xm;
    
    // 减去线性趋势
    y - (slope * i as f64 + intercept)
}
```

#### 3. Z-Score 归一化
```rust
fn zscore_normalize(data: &[f64], hw_stats: Option<&AmplitudeStats>) -> Vec<f64> {
    let (mean, std) = match hw_stats {
        Some(s) => (s.mean, s.std),  // 使用硬件特定统计
        None => compute_mean_std(data),  // 动态计算
    };
    let safe_std = if std.abs() < 1e-12 { 1.0 } else { std };
    data.iter().map(|&v| (v - mean) / safe_std).collect()
}
```

### 核心流程（normalize 方法）

```
输入: raw_amplitude, raw_phase, hardware_type
  │
  ▼
[验证] 检查空帧和长度匹配
  │
  ▼
[重采样] Catmull-Rom 插值到 canonical_subcarriers (默认 56)
  │
  ├── amplitude_resampled
  └── phase_resampled
  │
  ▼
[幅度归一化] Z-score 归一化
  │
  ▼
[相位净化] Unwrap + 线性趋势去除
  │
  ▼
输出: CanonicalCsiFrame { amplitude, phase, hardware_type }
```

## 关键代码路径与文件引用

### 当前文件关键行号

| 功能 | 行号 | 说明 |
|------|------|------|
| `HardwareType` 枚举 | 27-37 | 支持的硬件类型定义 |
| `HardwareNormError` 枚举 | 14-24 | 错误类型定义 |
| `HardwareNormalizer::new()` | 92-96 | 默认构造（56 子载波） |
| `HardwareNormalizer::normalize()` | 127-160 | 核心归一化流程 |
| `resample_cubic()` | 169-191 | Catmull-Rom 插值实现 |
| `sanitize_phase()` | 218-246 | 相位解缠绕与去趋势 |
| `zscore_normalize()` | 198-214 | Z-score 归一化 |

### 测试覆盖

| 测试项 | 行号 | 验证内容 |
|--------|------|----------|
| `detect_hardware_and_properties` | 252-266 | 硬件检测与属性验证 |
| `resample_identity_56_to_56` | 268-275 | 同尺寸直通验证 |
| `resample_64_to_56` | 277-284 | ESP32 到规范尺寸 |
| `resample_30_to_56` | 286-293 | Intel 5300 到规范尺寸 |
| `zscore_produces_zero_mean_unit_std` | 303-311 | Z-score 统计验证 |
| `phase_sanitize_removes_linear_trend` | 324-328 | 相位去趋势验证 |
| `normalize_esp32_64_to_56` | 349-360 | 端到端 ESP32 归一化 |

## 依赖与外部交互

### 内部依赖
- **lib.rs**: 模块导出 (`pub mod hardware_norm`)
- **phase_sanitizer.rs**: 相位净化逻辑参考（`unwrap_1d` 类似实现）

### 外部 Crate 依赖
```toml
thiserror = "..."  # 错误处理宏
```

### 标准库使用
- `std::collections::HashMap`: 硬件统计参数存储
- `std::f64::consts::PI`: 相位计算常量

### 被调用方（调用者）
- 通过 `lib.rs` 的 `pub use` 导出：
  ```rust
  pub use hardware_norm::{
      AmplitudeStats, CanonicalCsiFrame, HardwareNormError, 
      HardwareNormalizer, HardwareType,
  };
  ```
- 预期被上层应用或模型推理模块调用

## 风险、边界与改进建议

### 已知风险

1. **插值精度损失**
   - 风险：64→56 或 30→56 的重采样会损失高频信息
   - 缓解：Catmull-Rom 插值在平滑信号上表现良好，但突变信号可能失真

2. **硬件检测依赖子载波数量**
   - 风险：非标准子载波数量会被归类为 Generic
   - 边界：仅支持 30/56/64 子载波的硬编码检测

3. **Z-Score 对异常值敏感**
   - 风险：单帧内的异常值会影响归一化效果
   - 建议：考虑使用中位数绝对偏差（MAD）替代标准差

### 边界条件

| 边界条件 | 处理方式 | 代码位置 |
|----------|----------|----------|
| 空输入帧 | 返回 `EmptyFrame` 错误 | L137-142 |
| 幅度/相位长度不匹配 | 返回 `LengthMismatch` 错误 | L143-148 |
| 零标准差 | 使用 1.0 作为安全回退 | L203 |
| 单点输入 | 直接复制到所有输出位置 | L173 |
| 无效规范子载波数 | 返回 `InvalidCanonical` 错误 | L99-104 |

### 改进建议

1. **增加更多硬件类型支持**
   ```rust
   // 建议添加
   RaspberryPi,  // 可能的 CSI 采集设备
   USRP,         // 软件定义无线电
   ```

2. **自适应插值算法选择**
   - 对于高频信号，可考虑 Lanczos 或 sinc 插值
   - 添加配置选项允许调用者选择插值方法

3. **批量归一化支持**
   - 当前仅支持单帧处理
   - 建议添加 `normalize_batch()` 方法提高效率

4. **统计参数持久化**
   - 当前 `hw_stats` 在内存中
   - 建议支持从配置文件加载硬件统计参数

5. **相位净化增强**
   - 当前线性去趋势可能过度简化
   - 建议考虑多项式拟合或更复杂的趋势模型

### 性能考虑

- **时间复杂度**：
  - 重采样：O(dst_len)
  - Z-score：O(n)
  - 相位净化：O(n)
  - 总体：O(n)，n 为子载波数量

- **内存分配**：
  - 每次 `normalize()` 调用分配 3 个新 Vec
  - 建议：提供预分配缓冲区接口以减少 GC 压力
