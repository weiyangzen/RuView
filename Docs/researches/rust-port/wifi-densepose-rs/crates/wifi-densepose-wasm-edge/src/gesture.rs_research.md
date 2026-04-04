# gesture.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/gesture.rs`
- **大小**: 11,158 bytes
- **所属模块**: WiFi-DensePose WASM Edge (Core 类别)
- **ADR 参考**: ADR-040
- **事件 ID**: 1 (GESTURE_DETECTED)

---

## 一、场景与职责

### 1.1 功能定位
`gesture` 是 WiFi-DensePose WASM Edge 的**核心手势识别模块**，也是 ADR-040 定义的旗舰模块之一。该模块使用**动态时间规整 (DTW - Dynamic Time Warping)** 算法，将实时 CSI 相位序列与预定义的手势模板进行匹配，实现空中手势识别。

### 1.2 核心应用场景
- **智能家居控制**: 挥手开关灯、调节音量等
- **无接触交互**: 电梯按钮、公共设备操作
- **辅助生活**: 为行动不便者提供替代输入方式
- **游戏控制**: 体感游戏手势输入

### 1.3 设计原理
DTW 算法优势：
- **时间弹性**: 允许手势以不同速度执行
- **序列匹配**: 适合 CSI 相位的时间序列特性
- **无训练**: 使用预定义模板，无需用户训练
- **边缘计算**: 完全在设备端运行，保护隐私

---

## 二、功能点目的

### 2.1 主要功能点

| 功能点 | 目的 | 输出 |
|--------|------|------|
| 相位差分计算 | 从原始相位提取变化特征 | 相位差序列 |
| 滑动窗口缓冲 | 维护最近 60 帧历史 | 观测序列 |
| DTW 模板匹配 | 与 4 种预定义手势比较 | 最佳匹配 ID |
| 冷却控制 | 防止重复检测 | 2 秒冷却期 |

### 2.2 预定义手势模板

| ID | 名称 | 描述 | 长度 |
|----|------|------|------|
| 1 | Wave (挥手) | 振荡相位模式 | 12 |
| 2 | Push (推) | 稳定正相位偏移 | 8 |
| 3 | Pull (拉) | 稳定负相位偏移 | 8 |
| 4 | Swipe (滑动) | 急剧方向变化 | 10 |

---

## 三、具体技术实现

### 3.1 核心数据结构

```rust
pub struct GestureDetector {
    window: [f32; MAX_WINDOW_LEN],      // 相位差滑动窗口 (60)
    window_len: usize,                   // 当前窗口长度
    window_idx: usize,                   // 环形缓冲区索引
    prev_phase: f32,                     // 上一帧主相位
    initialized: bool,                   // 初始化标志
    cooldown: u16,                       // 冷却计数器
    templates: [GestureTemplate; 4],     // 4 个预定义模板
}

struct GestureTemplate {
    values: [f32; MAX_TEMPLATE_LEN],     // 模板值 (40)
    len: usize,                          // 模板实际长度
    id: u8,                              // 手势 ID
}
```

### 3.2 关键常量定义

```rust
const MAX_TEMPLATE_LEN: usize = 40;     // 最大模板长度
const MAX_WINDOW_LEN: usize = 60;       // 最大观测窗口
const NUM_TEMPLATES: usize = 4;         // 模板数量
const DTW_THRESHOLD: f32 = 2.5;         // 匹配阈值
const BAND_WIDTH: usize = 5;            // Sakoe-Chiba 带宽
```

### 3.3 处理流程

#### Step 1: 冷却递减
```rust
if self.cooldown > 0 {
    self.cooldown -= 1;
}
```

#### Step 2: 相位差分计算
```rust
let primary_phase = phases[0];  // 使用第一个子载波

if !self.initialized {
    self.prev_phase = primary_phase;
    self.initialized = true;
    return None;
}

let delta = primary_phase - self.prev_phase;
self.prev_phase = primary_phase;
```

#### Step 3: 滑动窗口更新
```rust
self.window[self.window_idx] = delta;
self.window_idx = (self.window_idx + 1) % MAX_WINDOW_LEN;
if self.window_len < MAX_WINDOW_LEN {
    self.window_len += 1;
}
```

#### Step 4: 最小窗口检查
```rust
if self.window_len < 8 || self.cooldown > 0 {
    return None;
}
```

#### Step 5: 环形缓冲区线性化
```rust
let mut obs = [0.0f32; MAX_WINDOW_LEN];
for i in 0..self.window_len {
    let ri = (self.window_idx + MAX_WINDOW_LEN - self.window_len + i) % MAX_WINDOW_LEN;
    obs[i] = self.window[ri];
}
```

#### Step 6: DTW 模板匹配
```rust
let mut best_id: Option<u8> = None;
let mut best_dist = DTW_THRESHOLD;

for tmpl in &self.templates {
    if tmpl.len == 0 || self.window_len < tmpl.len {
        continue;
    }
    
    // 使用观测尾部 (模板长度 + 10 边距)
    let obs_start = if self.window_len > tmpl.len + 10 {
        self.window_len - tmpl.len - 10
    } else {
        0
    };
    let obs_slice = &obs[obs_start..self.window_len];
    
    let dist = dtw_distance(obs_slice, &tmpl.values[..tmpl.len]);
    if dist < best_dist {
        best_dist = dist;
        best_id = Some(tmpl.id);
    }
}
```

#### Step 7: 冷却设置
```rust
if best_id.is_some() {
    self.cooldown = 40;  // 2 秒 @ 20Hz
}
```

### 3.4 DTW 算法实现 (Sakoe-Chiba 约束)

```rust
fn dtw_distance(a: &[f32], b: &[f32]) -> f32 {
    let n = a.len();
    let m = b.len();
    if n == 0 || m == 0 { return f32::MAX; }
    
    // 栈分配成本矩阵 (60 × 40 = 2400 浮点数)
    const MAX_N: usize = MAX_WINDOW_LEN;
    const MAX_M: usize = MAX_TEMPLATE_LEN;
    let mut cost = [[f32::MAX; MAX_M]; MAX_N];
    
    cost[0][0] = fabsf(a[0] - b[0]);
    
    for i in 0..n {
        for j in 0..m {
            // Sakoe-Chiba 带宽约束
            let diff = if i > j { i - j } else { j - i };
            if diff > BAND_WIDTH { continue; }
            
            let c = fabsf(a[i] - b[j]);
            
            if i == 0 && j == 0 {
                cost[i][j] = c;
            } else {
                let mut min_prev = f32::MAX;
                if i > 0 { min_prev = min_prev.min(cost[i - 1][j]); }
                if j > 0 { min_prev = min_prev.min(cost[i][j - 1]); }
                if i > 0 && j > 0 { min_prev = min_prev.min(cost[i - 1][j - 1]); }
                cost[i][j] = c + min_prev;
            }
        }
    }
    
    // 路径长度归一化
    cost[n - 1][m - 1] / ((n + m) as f32)
}
```

### 3.5 模板定义详解

#### Wave (挥手) - ID 1
```rust
values: [0.5, 0.8, 0.3, -0.3, -0.8, -0.5, 0.3, 0.8, 0.5, -0.3, -0.8, -0.5, ...]
len: 12
// 特征: 正负交替的振荡模式
```

#### Push (推) - ID 2
```rust
values: [0.1, 0.3, 0.5, 0.7, 0.6, 0.4, 0.2, 0.0, ...]
len: 8
// 特征: 先增后减的正向偏移
```

#### Pull (拉) - ID 3
```rust
values: [-0.1, -0.3, -0.5, -0.7, -0.6, -0.4, -0.2, 0.0, ...]
len: 8
// 特征: 先减后增的负向偏移
```

#### Swipe (滑动) - ID 4
```rust
values: [0.0, 0.2, 0.6, 1.0, 0.8, 0.2, -0.2, -0.4, -0.3, -0.1, ...]
len: 10
// 特征: 急剧上升后缓慢下降并反向
```

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| libm::fabsf | 外部 crate | 绝对值计算 |

### 4.2 代码调用图
```
process_frame(phases)
├── 冷却递减
├── 主相位提取 (phases[0])
├── 初始化检查
├── 相位差分计算
├── 滑动窗口更新 (环形缓冲)
├── 最小窗口检查 (>= 8)
├── 冷却检查
├── 窗口线性化
├── DTW 匹配 (4 模板)
│   └── dtw_distance (Sakoe-Chiba)
├── 阈值比较
├── 冷却设置 (如果匹配)
└── 返回手势 ID 或 None
```

### 4.3 关键函数清单

| 函数 | 行号 | 复杂度 | 说明 |
|------|------|--------|------|
| `new()` | 50 | O(1) | const 构造函数 |
| `process_frame()` | 111 | O(NUM_TEMPLATES × n × m) | 主处理流程 |
| `dtw_distance()` | 188 | O(n × m × band) | 核心算法 |

---

## 五、依赖与外部交互

### 5.1 外部依赖
```toml
[dependencies]
libm = "0.2"  # fabsf 函数
```

### 5.2 宿主环境交互
输入：
- `phases`: 每子载波相位值切片

输出：
- `Option<u8>`: 匹配的手势 ID 或 None

上层 (`lib.rs`) 将结果转换为事件：
```rust
if let Some(gesture_id) = state.gesture.process_frame(&phases[..max_sc]) {
    emit(event_types::GESTURE_DETECTED, gesture_id as f32);
}
```

---

## 六、风险、边界与改进建议

### 6.1 潜在风险

#### 风险 1: 单个子载波依赖
```rust
let primary_phase = phases[0];  // 仅使用第一个子载波
```
- **问题**: 忽略其他子载波信息，可能降低鲁棒性
- **影响**: 多径环境下可能不稳定
- **缓解**: 使用主成分或平均相位

#### 风险 2: 固定模板
- **问题**: 4 个硬编码模板可能不适应所有用户
- **影响**: 识别率受限
- **缓解**: 在线学习或用户自定义模板

#### 风险 3: 阈值固定
```rust
const DTW_THRESHOLD: f32 = 2.5;
```
- **问题**: 不同环境最优阈值可能不同
- **影响**: 可能漏检或误检
- **缓解**: 自适应阈值或置信度输出

#### 风险 4: 栈分配成本矩阵
```rust
let mut cost = [[f32::MAX; MAX_M]; MAX_N];  // 60 × 40 = 2400 浮点数
```
- **问题**: 大数组栈分配
- **影响**: WASM 环境可接受，但嵌入式环境需注意

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| phases.is_empty() | 返回 None |
| !initialized | 初始化后返回 None |
| window_len < 8 | 返回 None |
| cooldown > 0 | 继续更新窗口但返回 None |
| 所有 dist >= 2.5 | 返回 None |

### 6.3 性能特征
- **时间复杂度**: O(NUM_TEMPLATES × n × m × band)
  - 最坏情况: 4 × 60 × 40 = 9,600 操作/帧
  - 带宽约束后: ~4,800 操作/帧
- **空间复杂度**: 
  - cost 矩阵: 60 × 40 × 4 = 9,600 bytes
  - 其他: ~500 bytes
  - 总计: ~10KB 栈空间
- **预算等级**: S (standard)

### 6.4 改进建议

#### 建议 1: 多子载波融合
```rust
// 使用主成分分析或简单平均
let primary_phase = phases.iter().take(4).sum::<f32>() / 4.0;
```

#### 建议 2: 自适应阈值
```rust
pub fn set_threshold(&mut self, threshold: f32) {
    self.threshold = threshold;
}

// 或基于历史距离自适应
pub fn adapt_threshold(&mut self) {
    let mean_dist = self.recent_distances.mean();
    self.threshold = mean_dist * 0.8;
}
```

#### 建议 3: 在线模板学习
```rust
pub fn learn_template(&mut self, samples: &[f32], id: u8) {
    // 从用户示例学习新模板
    if let Some(tmpl) = self.templates.iter_mut().find(|t| t.id == id) {
        tmpl.values = normalize(samples);
        tmpl.len = samples.len().min(MAX_TEMPLATE_LEN);
    }
}
```

#### 建议 4: 置信度输出
```rust
pub struct GestureResult {
    id: u8,
    confidence: f32,  // 基于距离比率
    distance: f32,
}

// confidence = (second_best - best) / second_best
```

#### 建议 5: 更多手势模板
```rust
// 添加圆形、Z 形、点击等手势
const NUM_TEMPLATES: usize = 8;
```

### 6.5 测试覆盖分析

现有测试覆盖：
- ✅ 构造函数初始化
- ✅ 空相位输入处理
- ✅ 第一帧初始化
- ✅ 恒定相位无手势
- ✅ DTW 相同序列距离
- ✅ DTW 不同序列距离
- ✅ DTW 空输入处理
- ✅ 冷却防止重复检测
- ✅ 环形缓冲区环绕

缺失测试：
- ❌ 各模板实际识别
- ❌ 噪声鲁棒性
- ❌ 多子载波场景
- ❌ 快速连续手势
- ❌ 阈值边界

---

## 七、总结

`gesture` 是 WiFi-DensePose 的核心交互模块，将 CSI 相位变化转化为可识别的手势命令。其核心优势：

1. **算法成熟**: DTW 是时间序列匹配的经典算法
2. **时间弹性**: Sakoe-Chiba 约束允许速度变化
3. **隐私保护**: 完全边缘计算，不上传原始数据
4. **即开即用**: 预定义模板无需训练

主要限制在于单个子载波使用和固定模板。多子载波融合和在线学习是主要改进方向。
