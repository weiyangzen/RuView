# streaming.rs 深度研究文档

## 场景与职责

`streaming.rs` 提供 WebSocket 流式神经数据的实时处理能力，是 `ruv-neural-wasm` crate 的流处理模块。该模块设计用于浏览器环境中处理连续的神经信号流，支持滑动窗口分析和实时统计计算。

**核心职责：**
1. **滑动窗口管理**：累积输入样本，按配置窗口大小分块
2. **实时统计分析**：计算每个窗口的均值、方差、极值等统计量
3. **步进控制**：支持重叠窗口（hop size < window size）或不重叠窗口
4. **WASM-JS 桥接**：通过 `wasm_bindgen` 暴露给 JavaScript 调用

**适用场景：**
- WebSocket 实时脑电数据流处理
- 浏览器端实时信号监控仪表板
- 边缘计算场景下的轻量级流分析
- 需要滑动窗口统计的实时可视化应用

---

## 功能点目的

### 1. `StreamProcessor` - 流处理器

**目的：** 管理神经数据流的缓冲、窗口划分和统计计算。

**核心功能：**
- 样本累积和缓冲区管理
- 滑动窗口生成
- 窗口统计计算（均值、方差、最小/最大值）
- 窗口索引追踪

### 2. `WindowStats` - 窗口统计

**目的：** 封装单个分析窗口的统计结果。

**包含指标：**
- `mean`: 样本均值
- `variance`: 样本方差
- `min`/`max`: 极值
- `window_size`: 窗口样本数
- `window_index`: 窗口序号（用于时序追踪）

### 3. 双模式 API 设计

**目的：** 同时支持 WASM 运行时和原生 Rust 测试环境。

**设计：**
- `wasm_bindgen` impl 块：JS 可调用的方法
- 独立 impl 块：原生 Rust API（`push_samples_native`）

---

## 具体技术实现

### 3.1 滑动窗口算法

**数据结构：**

```rust
#[wasm_bindgen]
pub struct StreamProcessor {
    buffer: Vec<f64>,           // 内部样本缓冲区
    window_size: usize,         // 窗口大小（样本数）
    step_size: usize,           // 步进大小（hop size）
    windows_emitted: u64,       // 已生成窗口计数
}
```

**窗口生成逻辑：**

```rust
pub fn push_samples_native(&mut self, samples: &[f64]) -> Option<WindowStats> {
    // 1. 追加新样本到缓冲区
    self.buffer.extend_from_slice(samples);
    
    // 2. 检查是否满足窗口条件
    if self.buffer.len() >= self.window_size {
        // 3. 提取当前窗口数据
        let window = &self.buffer[..self.window_size];
        
        // 4. 计算统计量
        let stats = compute_window_stats(window, self.windows_emitted);
        self.windows_emitted += 1;
        
        // 5. 滑动窗口：移除 step_size 个样本
        let drain_count = self.step_size.min(self.buffer.len());
        self.buffer.drain(..drain_count);
        
        Some(stats)
    } else {
        None  // 窗口未满，继续累积
    }
}
```

**滑动策略示例：**

| window_size | step_size | 行为 |
|-------------|-----------|------|
| 100 | 100 | 不重叠窗口（tumbling） |
| 100 | 50 | 50% 重叠窗口（sliding） |
| 100 | 1 | 逐样本滑动（高重叠） |

### 3.2 统计计算实现

```rust
fn compute_window_stats(window: &[f64], window_index: u64) -> WindowStats {
    let n = window.len() as f64;
    
    // 均值
    let sum: f64 = window.iter().sum();
    let mean = sum / n;
    
    // 方差（总体方差，非样本方差）
    let variance = window.iter()
        .map(|x| (x - mean).powi(2))
        .sum::<f64>() / n;
    
    // 极值
    let min = window.iter().cloned().fold(f64::INFINITY, f64::min);
    let max = window.iter().cloned().fold(f64::NEG_INFINITY, f64::max);
    
    WindowStats { mean, variance, min, max, window_size: window.len(), window_index }
}
```

**计算复杂度：** O(n)，每个窗口线性遍历

### 3.3 WASM 绑定实现

**构造函数：**

```rust
#[wasm_bindgen(constructor)]
pub fn new(window_size: usize, step_size: usize) -> Self {
    let step_size = if step_size == 0 { 1 } else { step_size };  // 防御性编程
    Self {
        buffer: Vec::with_capacity(window_size),
        window_size,
        step_size,
        windows_emitted: 0,
    }
}
```

**JS 可调用的 push 方法：**

```rust
pub fn push_samples(&mut self, samples: &[f64]) -> Option<JsValue> {
    let stats = self.push_samples_native(samples)?;
    serde_wasm_bindgen::to_value(&stats).ok()
}
```

**注意：** 返回 `Option<JsValue>`，在 JS 中表现为 `null`（无窗口生成）或对象（有统计结果）。

### 3.4 状态查询方法

```rust
pub fn buffered_count(&self) -> usize    // 当前缓冲区样本数
pub fn windows_emitted(&self) -> u64     // 已生成窗口数
pub fn window_size(&self) -> usize       // 配置的窗口大小
pub fn step_size(&self) -> usize         // 配置的步进大小
pub fn reset(&mut self)                  // 重置状态
```

---

## 关键代码路径与文件引用

### 类型定义

| 类型 | 行号 | 说明 |
|------|------|------|
| `StreamProcessor` | 16-25 | 流处理器结构体 |
| `WindowStats` | 28-42 | 窗口统计结构体 |

### 方法清单

| 方法 | 行号 | 说明 |
|------|------|------|
| `new` | 52-60 | 构造函数 |
| `push_samples` | 68-71 | WASM 绑定的 push 方法 |
| `reset` | 74-77 | 重置处理器状态 |
| `buffered_count` | 80-82 | 获取缓冲区大小 |
| `windows_emitted` | 85-87 | 获取窗口计数 |
| `window_size` | 90-92 | 获取窗口配置 |
| `step_size` | 95-97 | 获取步进配置 |
| `push_samples_native` | 102-118 | 原生 Rust push 实现 |
| `compute_window_stats` | 122-146 | 统计计算函数 |

### 外部依赖

| crate/模块 | 用途 |
|------------|------|
| `serde` | `WindowStats` 的序列化/反序列化 |
| `wasm_bindgen` | WASM 绑定生成 |
| `serde_wasm_bindgen` | serde 与 JsValue 的转换 |

---

## 依赖与外部交互

### 与 JavaScript 的交互

**典型使用模式：**

```javascript
import { StreamProcessor } from './ruv_neural_wasm.js';

// 创建处理器：窗口大小 1000，步进 500（50% 重叠）
const processor = new StreamProcessor(1000, 500);

// WebSocket 数据接收回调
websocket.onmessage = (event) => {
    const samples = new Float64Array(event.data);  // 假设二进制数据
    const stats = processor.push_samples(samples);
    
    if (stats !== null) {
        // 有新窗口生成
        console.log(`Window ${stats.window_index}: mean=${stats.mean}`);
        updateChart(stats);  // 更新可视化
    }
};
```

**数据流：**
```
WebSocket → ArrayBuffer → Float64Array → Rust &[f64] 
    → WindowStats → JsValue → JavaScript Object
```

### 与 ruv-neural-core 的关系

**独立性：**
- `streaming.rs` 不依赖 `ruv-neural-core` 的任何类型
- 是纯粹的数值流处理模块，与脑网络分析解耦

**潜在集成点：**
- 可将 `WindowStats` 作为特征输入到脑图构建流程
- 时域统计可转换为频域特征（需外部 FFT 处理）

---

## 风险、边界与改进建议

### 已知风险

1. **内存增长风险**
   - 缓冲区持续增长直到满足窗口条件
   - 如果输入速率远低于窗口大小，内存占用持续增加
   - **场景：** window_size=10000，但每秒只接收 1 个样本
   - **缓解：** 添加最大缓冲区限制和溢出策略

2. **浮点精度累积**
   - 均值计算使用简单累加，大窗口可能出现精度损失
   - **缓解：** 使用 Kahan 求和或 Welford 在线算法

3. **单线程阻塞**
   - 大窗口统计计算在主线程执行
   - **场景：** window_size=1000000，每次 push 触发完整遍历
   - **缓解：** 分块处理或使用 Web Workers

### 边界条件

| 边界 | 行为 |
|------|------|
| step_size = 0 | 自动修正为 1（构造函数防御） |
| window_size = 0 | 缓冲区预分配 0 容量，永远无法生成窗口 |
| 空样本输入 | 直接返回 None，不修改状态 |
| 单元素窗口 | variance = 0（数学正确） |
| 缓冲区远大于窗口 | drain 操作后仍有大量残留数据 |

### 改进建议

1. **算法优化**
   - 实现 Welford 在线方差算法，提高数值稳定性
   - 添加中位数、百分位数等鲁棒统计量
   - 支持加权窗口（指数衰减权重）

2. **功能扩展**
   - 添加频域分析（FFT 功率谱）
   - 支持多通道数据（矩阵输入）
   - 实现异常检测（基于统计阈值）

3. **内存管理**
   - 添加 `max_buffer_size` 配置
   - 实现缓冲区溢出回调或丢弃策略
   - 支持循环缓冲区避免频繁分配

4. **API 增强**
   - 添加 `flush()` 方法强制输出当前缓冲区
   - 支持异步 push（返回 Promise）
   - 添加批量 push 接口减少 FFI 开销

5. **WASM 优化**
   - 使用 `SharedArrayBuffer` 实现零拷贝数据传输
   - 探索 SIMD 加速统计计算
   - 添加 Web Worker 集成示例

### 测试覆盖分析

现有测试（148-217 行）覆盖：
- ✅ 基本累积功能
- ✅ 完整窗口触发
- ✅ 重置功能
- ✅ 统计计算正确性
- ✅ step_size=0 防御处理
- ✅ 多窗口连续生成

**缺失测试：**
- 大窗口性能基准
- 数值稳定性边界（极大/极小值）
- 并发 push 场景
- 内存使用监控
- 长时间运行的稳定性

### 使用最佳实践

1. **窗口大小选择**
   - 脑电分析：通常 1-4 秒窗口（如 256-1024 样本 @ 256Hz）
   - 实时性要求：较小的 step_size 提高更新频率

2. **内存监控**
   - 定期检查 `buffered_count()`
   - 设置合理的最大缓冲区限制

3. **错误处理**
   - 处理 `push_samples` 返回 `null` 的情况
   - 在连接断开时调用 `reset()` 清理状态
