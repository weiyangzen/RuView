# gesture.rs 研究文档

## 场景与职责

本模块实现**DTW（动态时间规整）手势识别器**，将 `ruvsense/gesture.rs` 移植为 `no_std` 版本以在WASM环境（ESP32-S3）上运行。作为 ADR-040 规范下的核心模块（事件 ID 1），它使用约束DTW算法（Sakoe-Chiba带）从CSI相位序列中识别预定义的手势模板。

### 核心应用场景
- **无接触手势控制**：通过空中手势控制智能家居设备
- **用户身份验证**：特定手势作为访问控制手段
- **人机交互界面**：替代传统按钮/触摸屏的交互方式
- **辅助功能**：为行动不便用户提供替代输入方式

---

## 功能点目的

### 1. 相位差分跟踪
- **目的**：从连续CSI帧中提取相位变化特征
- **方法**：
  - 使用第一个子载波作为主相位源
  - 计算当前帧与前一帧的相位差（delta）
  - 将差分序列存入滑动窗口

### 2. 滑动窗口管理
- **目的**：维护最近的历史相位差分序列
- **实现**：
  - 60点环形缓冲区（`MAX_WINDOW_LEN = 60`）
  - 约3秒历史@20Hz帧率
  - 支持窗口环绕和连续数据流

### 3. DTW模板匹配
- **目的**：将观测序列与预定义手势模板匹配
- **算法**：
  - 使用Sakoe-Chiba带约束的DTW（`BAND_WIDTH = 5`）
  - 降低计算复杂度从O(nm)到O(n×band)
  - 距离归一化：除以路径长度(n+m)

### 4. 防抖动机制
- **目的**：避免同一手势的重复检测
- **实现**：
  - 40帧冷却期（约2秒@20Hz）
  - 检测成功后锁定，冷却期内不再检测

---

## 具体技术实现

### 关键数据结构

```rust
struct GestureTemplate {
    values: [f32; MAX_TEMPLATE_LEN],  // 模板值数组（最大40点）
    len: usize,                       // 实际模板长度
    id: u8,                           // 手势ID（1-4）
}

pub struct GestureDetector {
    window: [f32; MAX_WINDOW_LEN],    // 60点相位差分窗口
    window_len: usize,                // 当前窗口填充量
    window_idx: usize,                // 写入索引
    prev_phase: f32,                  // 上一帧主相位
    initialized: bool,                // 初始化标志
    cooldown: u16,                    // 冷却计数器
    templates: [GestureTemplate; NUM_TEMPLATES],  // 4个预定义模板
}
```

### 预定义手势模板

| ID | 名称 | 长度 | 描述 |
|----|------|------|------|
| 1 | Wave（挥手） | 12 | 振荡相位模式，模拟挥手动作 |
| 2 | Push（推） | 8 | 稳定正相位偏移，模拟向前推 |
| 3 | Pull（拉） | 8 | 稳定负相位偏移，模拟向后拉 |
| 4 | Swipe（滑动） | 10 | 急剧方向变化，模拟滑动手势 |

### 模板详细定义 [line 58-106]

```rust
// Template 1: Wave - 振荡模式
values: [0.5, 0.8, 0.3, -0.3, -0.8, -0.5, 0.3, 0.8, 0.5, -0.3, -0.8, -0.5]

// Template 2: Push - 正偏移后归零
values: [0.1, 0.3, 0.5, 0.7, 0.6, 0.4, 0.2, 0.0]

// Template 3: Pull - 负偏移后归零
values: [-0.1, -0.3, -0.5, -0.7, -0.6, -0.4, -0.2, 0.0]

// Template 4: Swipe - 急剧变化
values: [0.0, 0.2, 0.6, 1.0, 0.8, 0.2, -0.2, -0.4, -0.3, -0.1]
```

### 核心算法流程

#### 1. 帧处理流程 [line 111-183]
```rust
pub fn process_frame(&mut self, phases: &[f32]) -> Option<u8> {
    // 空输入检查
    if phases.is_empty() { return None; }
    
    // 冷却递减
    if self.cooldown > 0 { self.cooldown -= 1; }
    
    // 获取主相位（第一个子载波）
    let primary_phase = phases[0];
    
    // 初始化检查
    if !self.initialized {
        self.prev_phase = primary_phase;
        self.initialized = true;
        return None;
    }
    
    // 计算相位差分
    let delta = primary_phase - self.prev_phase;
    self.prev_phase = primary_phase;
    
    // 存入环形缓冲区
    self.window[self.window_idx] = delta;
    self.window_idx = (self.window_idx + 1) % MAX_WINDOW_LEN;
    if self.window_len < MAX_WINDOW_LEN { self.window_len += 1; }
    
    // 最小窗口和冷却检查
    if self.window_len < 8 || self.cooldown > 0 { return None; }
    
    // 构建连续观测数组
    let mut obs = [0.0f32; MAX_WINDOW_LEN];
    for i in 0..self.window_len {
        let ri = (self.window_idx + MAX_WINDOW_LEN - self.window_len + i) % MAX_WINDOW_LEN;
        obs[i] = self.window[ri];
    }
    
    // 模板匹配
    let mut best_id: Option<u8> = None;
    let mut best_dist = DTW_THRESHOLD;  // 2.5
    
    for tmpl in &self.templates {
        if tmpl.len == 0 || self.window_len < tmpl.len { continue; }
        
        // 只使用观测窗口的尾部（模板长度+10的边距）
        let obs_start = if self.window_len > tmpl.len + 10 {
            self.window_len - tmpl.len - 10
        } else { 0 };
        let obs_slice = &obs[obs_start..self.window_len];
        
        let dist = dtw_distance(obs_slice, &tmpl.values[..tmpl.len]);
        if dist < best_dist {
            best_dist = dist;
            best_id = Some(tmpl.id);
        }
    }
    
    // 触发冷却
    if best_id.is_some() { self.cooldown = 40; }
    
    best_id
}
```

#### 2. 约束DTW算法 [line 188-235]
```rust
fn dtw_distance(a: &[f32], b: &[f32]) -> f32 {
    let n = a.len();
    let m = b.len();
    if n == 0 || m == 0 { return f32::MAX; }
    
    // 栈上分配成本矩阵（最大60×40=2400个f32）
    const MAX_N: usize = MAX_WINDOW_LEN;      // 60
    const MAX_M: usize = MAX_TEMPLATE_LEN;    // 40
    let mut cost = [[f32::MAX; MAX_M]; MAX_N];
    
    cost[0][0] = fabsf(a[0] - b[0]);
    
    for i in 0..n {
        for j in 0..m {
            // Sakoe-Chiba带约束
            let diff = if i > j { i - j } else { j - i };
            if diff > BAND_WIDTH { continue; }  // BAND_WIDTH = 5
            
            let c = fabsf(a[i] - b[j]);
            
            if i == 0 && j == 0 {
                cost[i][j] = c;
            } else {
                let mut min_prev = f32::MAX;
                if i > 0 && cost[i - 1][j] < min_prev { min_prev = cost[i - 1][j]; }
                if j > 0 && cost[i][j - 1] < min_prev { min_prev = cost[i][j - 1]; }
                if i > 0 && j > 0 && cost[i - 1][j - 1] < min_prev {
                    min_prev = cost[i - 1][j - 1];
                }
                cost[i][j] = c + min_prev;
            }
        }
    }
    
    // 归一化：除以路径长度
    let path_len = (n + m) as f32;
    cost[n - 1][m - 1] / path_len
}
```

### 输出

| 事件ID | 名称 | 值范围 | 说明 |
|--------|------|--------|------|
| 1 | GESTURE_DETECTED | 1-4 | 检测到的手势ID |

---

## 关键代码路径与文件引用

### 文件内关键路径

```
GestureDetector::new() [line 50]
├── 初始化环形缓冲区
├── 初始化模板数组 [line 58-106]
│   ├── Wave模板 [line 60-71]
│   ├── Push模板 [line 73-82]
│   ├── Pull模板 [line 84-93]
│   └── Swipe模板 [line 95-106]
└── 返回初始化状态

process_frame() [line 111]
├── 空检查 [line 112-114]
├── 冷却递减 [line 117-120]
├── 相位获取 [line 123]
├── 初始化处理 [line 125-129]
├── 差分计算 [line 131-133]
├── 窗口更新 [line 136-140]
├── 最小窗口检查 [line 143-145]
├── 观测数组构建 [line 148-152]
├── 模板匹配 [line 155-176]
│   └── dtw_distance() [line 188-235]
├── 冷却触发 [line 178-180]
└── 返回结果 [line 182]
```

### 关键常量定义 [line 9-23]

```rust
const MAX_TEMPLATE_LEN: usize = 40;   // 最大模板长度
const MAX_WINDOW_LEN: usize = 60;     // 最大观测窗口
const NUM_TEMPLATES: usize = 4;       // 模板数量
const DTW_THRESHOLD: f32 = 2.5;       // 匹配阈值
const BAND_WIDTH: usize = 5;          // Sakoe-Chiba带宽度
```

---

## 依赖与外部交互

### 内部依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `fabsf` | `libm` | DTW距离计算（绝对值） |

### 外部输入

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| `phases` | `&[f32]` | CSI帧 | 每子载波相位值（至少1个） |

**注意**：仅使用第一个子载波（`phases[0]`），其他子载波被忽略。

### 外部输出

返回 `Option<u8>`：
- `Some(id)`：检测到的手势ID（1-4）
- `None`：未检测到手势或处于冷却期

---

## 风险、边界与改进建议

### 已知风险

1. **单个子载波依赖** [line 123]
   - 仅使用第一个子载波，可能错过其他子载波的有用信息
   - 如果该子载波受噪声影响，检测性能下降
   - **建议**：
     - 使用多子载波融合（如主成分分析）
     - 或选择信噪比最高的子载波

2. **固定模板限制** [line 58-106]
   - 4个预定义模板为硬编码，无法适应用户习惯
   - 不同用户的相同手势可能有不同特征
   - **建议**：
     - 添加在线学习功能，根据用户输入自适应调整模板
     - 或支持用户自定义模板录制

3. **DTW阈值固定** [line 19]
   - `DTW_THRESHOLD = 2.5` 为固定值
   - 不同环境噪声水平可能需要不同阈值
   - **建议**：添加自适应阈值或配置接口

4. **相位缠绕问题**
   - 相位差分计算未处理2π缠绕
   - 快速运动可能导致相位跳变，产生错误差分
   - **建议**：添加相位解缠绕（unwrap）处理

### 边界条件

| 边界 | 处理 | 代码位置 |
|------|------|----------|
| 空相位输入 | 返回None | line 112-114 |
| 第一帧 | 初始化prev_phase，返回None | line 125-129 |
| 窗口不足8点 | 返回None | line 143-145 |
| 冷却期内 | 返回None | line 143-145 |
| DTW距离≥阈值 | 不匹配该模板 | line 172-176 |

### 性能特征

- **时间复杂度**：O(N_TEMPLATES × MAX_WINDOW_LEN × BAND_WIDTH) ≈ O(1.2K) 每帧
  - 4个模板 × 60点窗口 × 5带宽 = 1,200次迭代
- **空间复杂度**：O(MAX_WINDOW_LEN × MAX_TEMPLATE_LEN) = 2,400 floats（栈上）
- **预算等级**：S（标准，< 5ms）

### 改进建议

1. **多子载波融合**
   - 使用主成分分析（PCA）或独立成分分析（ICA）融合多子载波
   - 提高信噪比和检测鲁棒性

2. **在线学习**
   - 实现模板自适应更新
   - 使用用户确认的正样本微调模板

3. **更多手势支持**
   - 当前仅4个手势，可扩展更多
   - 添加手势组合（序列）识别

4. **置信度输出**
   - 返回匹配距离作为置信度指标
   - 允许调用方设置自适应阈值

5. **方向敏感**
   - 当前模板为标量，可扩展为向量（多子载波）
   - 支持方向敏感的手势（如左右挥手）

6. **连续手势识别**
   - 当前为离散检测，可扩展为连续流识别
   - 使用HMM或CRF建模手势序列

### 测试覆盖

模块包含12个单元测试，覆盖：
- 构造函数和初始状态
- 空输入处理
- 第一帧初始化
- 恒定相位（无手势）行为
- DTW距离计算（相同序列、不同序列、空输入）
- 冷却机制
- 环形缓冲区环绕

测试文件位置：内联测试模块 `[line 237-335]`

### 与lib.rs集成

在 `lib.rs` 中，手势检测器作为默认流水线的一部分使用：

```rust
// lib.rs [line 589-594]
struct CombinedState {
    gesture: gesture::GestureDetector,
    coherence: coherence::CoherenceMonitor,
    adversarial: adversarial::AnomalyDetector,
    frame_count: u32,
}

// lib.rs [line 635-637]
if let Some(gesture_id) = state.gesture.process_frame(&phases[..max_sc]) {
    emit(event_types::GESTURE_DETECTED, gesture_id as f32);
}
```
