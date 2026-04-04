# hardware_norm.rs 研究文档

## 场景与职责

本模块实现跨硬件 CSI (Channel State Information) 归一化功能，是 ADR-027 MERIDIAN Phase 1 的核心实现。主要解决 WiFi 感知系统中不同硬件设备（WiFi 芯片组）产生的 CSI 数据格式不一致问题，使得在一个芯片组上训练的模型能够泛化到其他芯片组。

**核心场景：**
- 异构硬件环境下的 CSI 数据统一处理
- 跨设备模型迁移与泛化
- 多源 CSI 数据融合前的标准化预处理

## 功能点目的

### 1. 硬件自动检测 (Hardware Auto-Detection)
根据子载波数量自动识别硬件类型，支持 ESP32-S3、Intel 5300、Atheros 等主流 WiFi 芯片组。

### 2. 子载波重采样 (Subcarrier Resampling)
使用 Catmull-Rom 三次插值将不同数量的子载波统一重采样到规范网格（默认 56 个子载波）。

### 3. 幅度 Z-Score 归一化 (Amplitude Z-Score Normalization)
将幅度数据归一化为均值为 0、标准差为 1 的分布，支持按硬件类型使用预统计值。

### 4. 相位清洗 (Phase Sanitization)
包括相位解缠绕（unwrap）和线性趋势去除，消除 2π 跳变和系统性相位漂移。

## 具体技术实现

### 关键数据结构

```rust
/// 已知 WiFi 芯片组类型
pub enum HardwareType {
    Esp32S3,    // 64 子载波, 1x1 SISO
    Intel5300,  // 30 子载波, 最大 3x3 MIMO
    Atheros,    // 56 子载波, 最大 3x3 MIMO
    Generic,    // 默认 56 子载波, 1x1 SISO
}

/// 规范化的 CSI 帧
pub struct CanonicalCsiFrame {
    pub amplitude: Vec<f32>,      // Z-score 归一化幅度
    pub phase: Vec<f32>,          // 清洗后的相位
    pub hardware_type: HardwareType,
}

/// 硬件归一化器
pub struct HardwareNormalizer {
    canonical_subcarriers: usize,  // 规范子载波数（默认 56）
    hw_stats: HashMap<HardwareType, AmplitudeStats>,
}
```

### 核心算法流程

#### 1. Catmull-Rom 三次插值 (resample_cubic)
```rust
fn resample_cubic(src: &[f64], dst_len: usize) -> Vec<f64>
```
- 当 `src.len() == dst_len` 时直接透传
- 使用四个控制点 (p0, p1, p2, p3) 计算插值
- 参数方程：`a*t³ + b*t² + c*t + p1`
- 系数计算基于 Catmull-Rom 样条公式

#### 2. Z-Score 归一化 (zscore_normalize)
```rust
fn zscore_normalize(data: &[f64], hw_stats: Option<&AmplitudeStats>) -> Vec<f64>
```
- 优先使用预置的硬件统计值 (mean, std)
- 无预置统计时动态计算
- 标准差小于 1e-12 时回退到 1.0 避免除零

#### 3. 相位清洗 (sanitize_phase)
```rust
fn sanitize_phase(phase: &[f64]) -> Vec<f64>
```
- **解缠绕算法**：检测相邻样本差值，当 `diff > PI` 时减 2π，当 `diff < -PI` 时加 2π
- **线性趋势去除**：使用最小二乘法拟合 `y = slope*x + intercept`，然后减去趋势线

### 主归一化流程 (normalize 方法)

```
输入: raw_amplitude[], raw_phase[], hardware_type
  ↓
验证: 非空检查 + 长度匹配检查
  ↓
重采样: resample_cubic → 56 个子载波
  ↓
幅度归一化: zscore_normalize → mean=0, std=1
  ↓
相位清洗: sanitize_phase → unwrap + detrend
  ↓
输出: CanonicalCsiFrame
```

## 关键代码路径与文件引用

### 文件内关键函数

| 函数/方法 | 行号 | 职责 |
|-----------|------|------|
| `HardwareNormalizer::new` | 94 | 创建默认归一化器（56 子载波） |
| `HardwareNormalizer::with_canonical_subcarriers` | 99 | 自定义规范子载波数 |
| `HardwareNormalizer::detect_hardware` | 117 | 从子载波数检测硬件类型 |
| `HardwareNormalizer::normalize` | 131 | 主归一化流程 |
| `resample_cubic` | 169 | Catmull-Rom 三次插值 |
| `zscore_normalize` | 198 | Z-Score 归一化 |
| `sanitize_phase` | 218 | 相位解缠绕+去趋势 |
| `compute_mean_std` | 207 | 动态计算均值标准差 |

### 测试覆盖

| 测试函数 | 行号 | 测试内容 |
|----------|------|----------|
| `detect_hardware_and_properties` | 253 | 硬件检测与属性验证 |
| `resample_identity_56_to_56` | 269 | 同尺寸透传 |
| `resample_64_to_56` | 278 | ESP32 到规范尺寸 |
| `resample_30_to_56` | 287 | Intel 5300 到规范尺寸 |
| `zscore_produces_zero_mean_unit_std` | 303 | Z-Score 统计验证 |
| `phase_sanitize_removes_linear_trend` | 324 | 线性趋势去除 |
| `normalize_esp32_64_to_56` | 350 | 端到端 ESP32 归一化 |
| `normalize_intel5300_30_to_56` | 363 | 端到端 Intel 5300 归一化 |

## 依赖与外部交互

### 内部依赖
- `lib.rs`: 本模块被重新导出为 `HardwareNormalizer`, `HardwareType`, `CanonicalCsiFrame`, `AmplitudeStats`, `HardwareNormError`

### 外部 Crate 依赖
- `thiserror`: 错误派生宏
- `std::collections::HashMap`: 硬件统计存储
- `std::f64::consts::PI`: 相位计算常量

### 调用方关系
- 被 `lib.rs` 重新导出，供上层应用使用
- 与 CSI 处理流程集成，在数据采集后、特征提取前执行

## 风险、边界与改进建议

### 已知风险

1. **硬件检测硬编码风险**
   - 子载波数到硬件类型的映射是硬编码的（64→ESP32, 30→Intel, 56→Atheros）
   - 新型号硬件可能无法正确识别，会回退到 Generic 类型
   - **缓解**: 提供 `with_canonical_subcarriers` 允许自定义

2. **插值边界效应**
   - Catmull-Rom 插值在边界处使用 clamp 策略
   - 极端情况下可能引入轻微失真
   - **缓解**: 测试显示误差在 1e-6 到 0.1 范围内可接受

3. **相位解缠绕阈值敏感**
   - 使用固定 π 阈值检测跳变
   - 噪声较大的数据可能产生误检
   - **缓解**: 后续模块 `phase_sanitizer.rs` 提供更复杂的解缠绕算法

### 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 空输入 | 返回 `HardwareNormError::EmptyFrame` |
| 幅度相位长度不匹配 | 返回 `HardwareNormError::LengthMismatch` |
| 规范子载波数为 0 | 返回 `HardwareNormError::InvalidCanonical` |
| 单点输入 (n=1) | 复制填充到目标长度 |
| 标准差为 0 | 回退到 1.0，输出全 0 |

### 改进建议

1. **动态硬件学习**
   - 当前硬件统计是静态配置的
   - 建议添加在线学习机制，根据实际数据动态更新统计值

2. **自适应插值方法**
   - 根据信号特性自动选择插值算法（线性/三次/样条）
   - 高频信号可能需要更高阶插值

3. **批量处理优化**
   - 当前实现是单帧处理
   - 可考虑 SIMD 优化或 GPU 加速进行批量归一化

4. **增强错误恢复**
   - 当前错误处理较为严格
   - 可考虑添加降级模式，在异常情况下返回最佳 effort 结果

5. **与 phase_sanitizer 模块整合**
   - 两个模块都实现了相位解缠绕逻辑
   - 建议统一使用 `phase_sanitizer.rs` 的实现，避免代码重复
