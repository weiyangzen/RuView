# WiFi-DensePose WASM Edge - lib.rs 深度研究文档

## 场景与职责

`lib.rs` 是 WiFi-DensePose WASM Edge 模块的核心库入口文件，位于 ADR-040 Tier 3 架构中的关键位置。该模块编译为 `wasm32-unknown-unknown` 目标，在 ESP32-S3 的 WASM3 解释器中运行，承接 Tier 2 DSP 处理后的 CSI（Channel State Information）数据，执行高级感知算法。

### 核心职责
1. **WASM 模块生命周期管理**：定义 `on_init()`、`on_frame()`、`on_timer()` 三个核心入口点
2. **Host API FFI 绑定**：通过 `extern "C"` 导入 ESP32 固件提供的 CSI 数据接口
3. **模块注册与组织**：按 ADR-041 规范组织 60+ 个感知模块，涵盖 7 大类别
4. **事件类型注册中心**：集中定义 0-899 的事件 ID 命名空间
5. **默认流水线实现**：提供手势检测 + 相干性监控 + 异常检测的组合处理流程

---

## 功能点目的

### 1. Host API 导入接口

从 "csi" WASM 导入模块暴露以下函数：

| 函数 | 返回值 | 用途 |
|------|--------|------|
| `csi_get_phase(subcarrier)` | f32 | 获取指定子载波的相位值 |
| `csi_get_amplitude(subcarrier)` | f32 | 获取指定子载波的幅度值 |
| `csi_get_variance(subcarrier)` | f32 | 获取相位方差 |
| `csi_get_bpm_breathing()` | f32 | 呼吸频率 (BPM) |
| `csi_get_bpm_heartrate()` | f32 | 心率 (BPM) |
| `csi_get_presence()` | i32 | 人员存在检测 |
| `csi_get_motion_energy()` | f32 | 运动能量指标 |
| `csi_get_n_persons()` | i32 | 检测人数 |
| `csi_get_timestamp()` | i32 | 时间戳 |
| `csi_emit_event(event_type, value)` | void | 向主机发送事件 |
| `csi_log(ptr, len)` | void | 日志输出 |
| `csi_get_phase_history(buf_ptr, max_len)` | i32 | 获取相位历史 |

### 2. 模块分类体系 (ADR-041)

```
模块类别层级：
├── Flagship (核心)
│   ├── gesture       - DTW 手势识别
│   ├── coherence     - 相位相干性监控
│   ├── adversarial   - 异常/对抗检测
│   ├── rvf           - 可复现验证框架
│   ├── occupancy     -  occupancy 检测
│   ├── vital_trend   - 生命体征趋势
│   └── intrusion     - 入侵检测
│
├── Category 1: Medical & Health (100-199)
│   ├── med_sleep_apnea
│   ├── med_cardiac_arrhythmia
│   ├── med_respiratory_distress
│   ├── med_gait_analysis
│   └── med_seizure_detect
│
├── Category 2: Security & Safety (200-299)
│   ├── sec_perimeter_breach
│   ├── sec_weapon_detect
│   ├── sec_tailgating
│   ├── sec_loitering
│   └── sec_panic_motion
│
├── Category 3: Smart Building (300-399)
├── Category 4: Retail & Hospitality (400-499)
├── Category 5: Industrial & Specialized (500-599)
├── Category 6: Exotic & Research (600-699)
└── Category 7: Vendor-Integrated (700-899)
    ├── Signal Intelligence (700-729)
    ├── Adaptive Learning (730-759)      ← 本批次重点
    ├── Spatial Reasoning (760-789)
    ├── Temporal Analysis (790-819)
    ├── AI Security (820-849)
    ├── Quantum-Inspired (850-879)
    └── Autonomous Systems (880-899)
```

### 3. 事件类型命名空间

事件 ID 按功能域分段分配：
- **0-99**: Core (手势、相干性、异常)
- **100-199**: Medical (生命体征、呼吸暂停、心律不齐)
- **200-299**: Security (入侵、篡改、周界)
- **300-399**: Smart Building (occupancy、HVAC、照明)
- **400-499**: Retail (客流、停留时间)
- **500-599**: Industrial (振动、接近检测)
- **600-699**: Exotic (梦境阶段、情绪、手势语言等)
- **700-729**: Vendor Signal Intelligence
- **730-759**: Vendor Adaptive Learning
- **760-789**: Vendor Spatial Reasoning
- **790-819**: Vendor Temporal Analysis
- **820-849**: Vendor AI Security
- **850-879**: Vendor Quantum-Inspired
- **880-899**: Vendor Autonomous Systems

---

## 具体技术实现

### 1. 条件编译配置

```rust
#![cfg_attr(not(feature = "std"), no_std)]
#![allow(clippy::missing_safety_doc)]
#![cfg_attr(not(target_arch = "wasm32"), allow(dead_code))]
```

- `no_std`: 嵌入式环境禁用标准库
- `allow(dead_code)`: 非 WASM 目标允许未使用代码（便于主机测试）

### 2. FFI 绑定实现

```rust
#[cfg(target_arch = "wasm32")]
#[link(wasm_import_module = "csi")]
extern "C" {
    #[link_name = "csi_get_phase"]
    pub fn host_get_phase(subcarrier: i32) -> f32;
    // ... 其他导入函数
}
```

**关键设计**：使用 `#[cfg(target_arch = "wasm32")]` 条件编译，确保：
- WASM 目标：链接真实 Host 函数
- 主机测试：可 mock 或跳过

### 3. 便捷包装函数

```rust
#[cfg(target_arch = "wasm32")]
pub fn log_msg(msg: &str) {
    unsafe {
        host_log(msg.as_ptr() as i32, msg.len() as i32);
    }
}

#[cfg(target_arch = "wasm32")]
pub fn emit(event_type: i32, value: f32) {
    unsafe {
        host_emit_event(event_type, value);
    }
}
```

### 4. Panic 处理程序

```rust
#[cfg(target_arch = "wasm32")]
#[panic_handler]
fn panic(_info: &core::panic::PanicInfo) -> ! {
    loop {}
}
```

WASM 环境的极简 panic 处理，避免引入标准库 panic 钩子。

### 5. 默认流水线实现

```rust
#[cfg(all(target_arch = "wasm32", feature = "default-pipeline"))]
static mut STATE: CombinedState = CombinedState::new();

struct CombinedState {
    gesture: gesture::GestureDetector,
    coherence: coherence::CoherenceMonitor,
    adversarial: adversarial::AnomalyDetector,
    frame_count: u32,
}
```

**处理流程**（每帧 ~20Hz）：
1. 收集最多 32 个子载波的相位/幅度数据
2. **手势检测**：DTW 模板匹配，匹配成功发射 `GESTURE_DETECTED`
3. **相干性监控**：计算相位相干性，每 20 帧发射 `COHERENCE_SCORE`
4. **异常检测**：信号一致性检查，异常时发射 `ANOMALY_DETECTED`

**M-01 修复**：处理负值输入
```rust
let n_sc = if n_subcarriers < 0 { 0 } else { n_subcarriers as usize };
```

---

## 关键代码路径与文件引用

### 核心调用链

```
ESP32 Firmware (C)
    ↓ (WASM3 解释器)
host_get_phase() / host_get_amplitude()  [lib.rs:146-184]
    ↓
on_frame(n_subcarriers)  [lib.rs:616-649]
    ├── gesture.process_frame()  → gesture.rs:111-183
    ├── coherence.process_frame() → coherence.rs:68-143
    └── adversarial.process_frame() → adversarial.rs:75-176
        ↓
    emit(event_type, value)  [lib.rs:561-565]
        ↓
host_emit_event()  (返回主机)
```

### 关键文件依赖

| 文件 | 用途 | 与本文件关系 |
|------|------|-------------|
| `gesture.rs` | DTW 手势识别 | 被默认流水线调用 |
| `coherence.rs` | 相位相干性监控 | 被默认流水线调用 |
| `adversarial.rs` | 异常检测 | 被默认流水线调用 |
| `lrn_dtw_gesture_learn.rs` | 自适应手势学习 | 模块声明 |
| `lrn_anomaly_attractor.rs` | 吸引子异常检测 | 模块声明 |
| `lrn_ewc_lifelong.rs` | 终身学习 | 模块声明 |
| `lrn_meta_adapt.rs` | 元学习参数优化 | 模块声明 |
| `Cargo.toml` | 构建配置 | crate 元数据 |

### 构建配置

```toml
[profile.release]
opt-level = "s"        # 优化大小
lto = true
codegen-units = 1
panic = "abort"
strip = true
```

---

## 依赖与外部交互

### 1. 内部依赖模块

```rust
pub mod gesture;
pub mod coherence;
pub mod adversarial;
pub mod rvf;
pub mod occupancy;
pub mod vital_trend;
pub mod intrusion;
// ... 60+ 其他模块
```

### 2. 外部 crate 依赖

| crate | 用途 | 版本 |
|-------|------|------|
| `libm` | no_std 数学函数 (sinf, cosf, sqrtf, logf, fabsf) | 0.2 |
| `sha2` | RVF 构建哈希 (可选，std feature) | 0.10 |

### 3. Host 环境依赖

- **WASM 运行时**: WASM3 解释器 (ESP32-S3)
- **CSI 数据源**: ESP32 Wi-Fi 驱动的 CSI 数据
- **事件消费者**: 主机固件的事件处理循环

### 4. 特征标志

| feature | 说明 |
|---------|------|
| `default` | `["default-pipeline"]` |
| `std` | 启用标准库支持（主机测试） |
| `default-pipeline` | 包含默认组合流水线入口点 |

---

## 风险、边界与改进建议

### 1. 安全风险

**风险点**：
- `unsafe` 代码块用于 FFI 调用（`host_log`, `host_emit_event`）
- 静态可变状态 `STATE` 使用 `unsafe` 访问

**缓解措施**：
- FFI 调用封装在安全包装函数中
- 使用 `addr_of_mut!` 避免未定义行为

### 2. 性能边界

| 指标 | 当前值 | 说明 |
|------|--------|------|
| 最大子载波数 | 32 | 硬编码限制 |
| 帧率 | ~20 Hz | CSI 采样率 |
| 定时器周期 | 1 秒 | 默认 `on_timer` 间隔 |
| 事件缓冲区 | 静态 4 个事件 | 每帧最多发射 4 个事件 |

### 3. 内存使用

- 静态分配 `CombinedState`（约 ~1KB）
- 无堆分配（`no_std` + `no_alloc`）
- 栈使用取决于各模块实现

### 4. 已知问题

| 问题 | 位置 | 状态 |
|------|------|------|
| M-01: 负值处理 | line 618 | 已修复 |
| 静态可变状态 | line 586 | 设计权衡 |

### 5. 改进建议

#### 短期（维护性）
1. **文档化 FFI 契约**：为每个 Host 函数添加安全前置条件
2. **错误码标准化**：`emit` 函数可返回结果类型
3. **配置化子载波数**：将 32 提取为可配置常量

#### 中期（功能性）
1. **模块热插拔**：支持运行时动态加载/卸载模块
2. **事件批处理**：减少 Host 调用开销
3. **内存池**：为频繁分配的结构提供对象池

#### 长期（架构性）
1. **WASI 迁移**：考虑 WASI 标准接口替代自定义 Host API
2. **模块化构建**：每个模块独立 WASM 模块，按需加载
3. **安全沙箱**：WASM 内存边界检查强化

### 6. 测试覆盖

```bash
# 运行测试
cd rust-port/wifi-densepose-rs
cargo test -p wifi-densepose-wasm-edge --features std

# 构建 WASM
cargo build -p wifi-densepose-wasm-edge --target wasm32-unknown-unknown --release
```

### 7. 调试技巧

```rust
// 启用日志输出
log_msg("wasm-edge: debug message");

// 发射自定义指标
emit(event_types::CUSTOM_METRIC, value);
```

---

## 附录：事件 ID 速查表

### Adaptive Learning 模块 (730-759)

| 模块 | 事件 ID | 名称 | 值含义 |
|------|---------|------|--------|
| lrn_dtw_gesture_learn | 730 | GESTURE_LEARNED | 学习到的手势 ID |
| | 731 | GESTURE_MATCHED | 匹配的手势 ID |
| | 732 | LRN_MATCH_DISTANCE | DTW 距离 |
| | 733 | TEMPLATE_COUNT | 模板数量 |
| lrn_anomaly_attractor | 735 | ATTRACTOR_TYPE | 吸引子类型 (1=点, 2=极限环, 3=奇异) |
| | 736 | LYAPUNOV_EXPONENT | 李雅普诺夫指数 |
| | 737 | BASIN_DEPARTURE | 盆地偏离倍数 |
| | 738 | LEARNING_COMPLETE | 学习完成标志 |
| lrn_meta_adapt | 740 | PARAM_ADJUSTED | 调整的参数索引 |
| | 741 | ADAPTATION_SCORE | 适应评分 |
| | 742 | ROLLBACK_TRIGGERED | 回滚触发标志 |
| | 743 | META_LEVEL | 元学习层级 |
| lrn_ewc_lifelong | 745 | KNOWLEDGE_RETAINED | 知识保留度 |
| | 746 | NEW_TASK_LEARNED | 新任务计数 |
| | 747 | FISHER_UPDATE | Fisher 信息均值 |
| | 748 | FORGETTING_RISK | 遗忘风险比率 |

---

*文档版本: 1.0*
*研究日期: 2026-04-05*
*对应代码版本: wifi-densepose-wasm-edge v0.3.0*
