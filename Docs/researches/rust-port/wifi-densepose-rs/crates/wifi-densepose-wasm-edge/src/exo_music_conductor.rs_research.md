# exo_music_conductor.rs 研究文档

## 场景与职责

本模块实现**音乐指挥手势检测器**，从WiFi CSI运动特征中提取音乐指挥参数（节拍、力度、手势）。作为 ADR-041 规范下的"异域/研究"类别模块（事件 ID 630-634），它将人体手臂的周期性运动转换为MIDI兼容的音乐控制信号，可用于驱动电子乐器或音乐软件。

### 核心应用场景
- **无接触音乐控制**：通过空中手势控制音乐播放参数
- **智能乐器接口**：将WiFi感知转换为MIDI控制器输入
- **音乐教育辅助**：分析学习者的指挥手势节奏准确性
- **互动艺术装置**：创建基于人体运动的生成音乐系统

---

## 功能点目的

### 1. 节拍提取（Tempo Extraction）
- **目的**：检测手臂周期性运动的BPM（每分钟节拍数）
- **方法**：对运动能量进行自相关分析，找到主导周期
- **范围**：30-240 BPM（覆盖常见音乐速度）
- **技术细节**：
  - 128点循环缓冲区（6.4秒@20Hz）
  - 最大滞后64帧（对应30 BPM下限）
  - 最小滞后4帧（对应300 BPM上限，实际限制为240）

### 2. 节拍位置跟踪（Beat Position）
- **目的**：在4/4拍中跟踪当前处于第几拍（1-4）
- **方法**：基于检测到的周期，使用模运算计算相位
- **输出**：1-4的整数，表示小节内的拍子位置

### 3. 力度级别检测（Dynamic Level）
- **目的**：将运动幅度映射到MIDI力度值（0-127）
- **方法**：
  - 跟踪运动能量峰值（EMA平滑）
  - 当前能量与峰值比值映射到力度范围
  - 使用`DYNAMIC_ALPHA = 0.15`进行EMA平滑
- **输出**：0-127的MIDI兼容力度值

### 4. 特殊手势识别

#### Cutoff（断音/收束）
- **触发条件**：运动能量急剧下降（当前/峰值 < 0.2）且前一帧能量较高（> 0.5 * 峰值）
- **音乐含义**：指挥的收束手势，表示乐段结束

#### Fermata（延长记号）
- **触发条件**：运动能量持续低于阈值（`FERMATA_MOTION_THRESH = 0.05`）超过10帧
- **音乐含义**：暂停/保持，延长当前音符

---

## 具体技术实现

### 关键数据结构

```rust
pub struct MusicConductorDetector {
    motion_buf: CircularBuffer<BUF_LEN>,    // 128点运动能量缓冲区
    autocorr: [f32; MAX_LAG],               // 自相关值（64个滞后）
    tempo_ema: Ema,                         // BPM EMA平滑器
    dynamic_ema: Ema,                       // 力度EMA平滑器
    peak_ema: Ema,                          // 运动峰值跟踪
    period_frames: u32,                     // 当前检测周期（帧数）
    beat_counter: u32,                      // 节拍计数器
    fermata_counter: u32,                   // Fermata持续帧计数
    fermata_active: bool,                   // Fermata状态
    cutoff_detected: bool,                  // Cutoff检测标志
    prev_motion: f32,                       // 上一帧运动能量
    frame_count: u32,                       // 总帧计数
    buf_mean: f32,                          // 缓冲区均值（缓存）
    buf_var: f32,                           // 缓冲区方差（缓存）
}
```

### 核心算法流程

#### 1. 数据累积与预处理 [line 171-181]
```rust
self.motion_buf.push(motion_energy);

// 峰值EMA更新
if motion_energy > self.peak_ema.value {
    self.peak_ema.update(motion_energy);
} else {
    // 慢速衰减
    self.peak_ema.update(self.peak_ema.value * 0.995);
}
```

#### 2. Cutoff检测 [line 184-191]
```rust
self.cutoff_detected = false;
if self.peak_ema.value > 0.1 && self.prev_motion > 0.1 {
    let ratio = motion_energy / self.peak_ema.value;
    if ratio < CUTOFF_RATIO && self.prev_motion / self.peak_ema.value > 0.5 {
        self.cutoff_detected = true;
    }
}
```

#### 3. Fermata检测 [line 193-203]
```rust
if motion_energy < FERMATA_MOTION_THRESH {
    self.fermata_counter += 1;
} else {
    self.fermata_counter = 0;
    self.fermata_active = false;
}
if self.fermata_counter >= FERMATA_MIN_FRAMES {
    self.fermata_active = true;
}
```

#### 4. 缓冲区统计计算 [line 313-326]
```rust
fn compute_stats(&mut self, fill: usize) {
    let n = fill as f32;
    let mut sum = 0.0f32;
    let mut sum_sq = 0.0f32;
    for i in 0..fill {
        let v = self.motion_buf.get(i);
        sum += v;
        sum_sq += v * v;
    }
    self.buf_mean = sum / n;
    self.buf_var = sum_sq / n - self.buf_mean * self.buf_mean;
}
```

#### 5. 归一化自相关计算 [line 329-354]
```rust
fn compute_autocorrelation(&mut self, fill: usize) {
    let max_lag = min(fill / 2, MAX_LAG);
    let inv_var = 1.0 / self.buf_var;
    
    // 预线性化：去均值
    let mut linear = [0.0f32; BUF_LEN];
    for t in 0..fill {
        linear[t] = self.motion_buf.get(t) - self.buf_mean;
    }
    
    // 计算自相关
    for k in 0..max_lag {
        let lag = k + 1;
        let pairs = fill - lag;
        let mut sum = 0.0f32;
        for t in 0..pairs {
            sum += linear[t] * linear[t + lag];
        }
        self.autocorr[k] = (sum / pairs as f32) * inv_var;
    }
}
```

#### 6. 峰值检测与BPM计算 [line 223-247]
```rust
// 寻找自相关峰值
let mut i = MIN_LAG;
while i < max_lag - 1 {
    let prev = self.autocorr[i - 1];
    let curr = self.autocorr[i];
    let next = self.autocorr[i + 1];
    if curr > prev && curr > next && curr > PEAK_THRESHOLD {
        best_lag = i + 1;
        best_val = curr;
    }
    i += 1;
}

// BPM = 60 * 帧率 / 滞后
if best_lag > 0 {
    let bpm = 60.0 * FRAME_RATE / best_lag as f32;
    if bpm >= MIN_BPM && bpm <= MAX_BPM {
        self.tempo_ema.update(bpm);
        self.period_frames = best_lag as u32;
    }
}
```

#### 7. 节拍位置计算 [line 249-268]
```rust
if self.period_frames > 0 {
    self.beat_counter += 1;
    if self.beat_counter >= self.period_frames {
        self.beat_counter = 0;
    }
}

let beat_position = if self.period_frames > 0 {
    let frames_per_beat = self.period_frames / BEATS_PER_MEASURE;  // 4
    if frames_per_beat > 0 {
        (self.beat_counter / frames_per_beat) % BEATS_PER_MEASURE + 1
    } else { 1 }
} else { 1 };
```

### 事件输出

| 事件ID | 名称 | 值范围 | 说明 |
|--------|------|--------|------|
| 630 | CONDUCTOR_BPM | 30-240 | 检测到的节拍速度 |
| 631 | BEAT_POSITION | 1-4 | 小节内的拍子位置 |
| 632 | DYNAMIC_LEVEL | 0-127 | MIDI力度值 |
| 633 | GESTURE_CUTOFF | 0或1 | 断音手势检测 |
| 634 | GESTURE_FERMATA | 0或1 | 延长记号检测 |

---

## 关键代码路径与文件引用

### 文件内关键路径

```
process_frame() [line 161]
├── 运动能量入队 [line 172]
├── 峰值EMA更新 [line 175-180]
├── Cutoff检测 [line 184-191]
├── Fermata检测 [line 193-203]
├── 缓冲区统计 [line 213] → compute_stats() [line 314]
├── 自相关计算 [line 221] → compute_autocorrelation() [line 329]
├── 峰值搜索 [line 224-238]
├── BPM计算 [line 241-247]
├── 节拍位置更新 [line 249-268]
├── 力度计算 [line 271-276]
└── 事件发射 [line 279-310]

tempo_bpm() [line 357]           // 获取当前BPM
is_fermata() [line 367]          // Fermata状态查询
is_cutoff() [line 372]           // Cutoff状态查询
reset() [line 387]               // 状态重置
```

### 关键常量定义 [line 39-86]

```rust
const BUF_LEN: usize = 128;           // 6.4秒缓冲区
const MAX_LAG: usize = 64;            // 最大自相关滞后
const MIN_LAG: usize = 4;             // 最小滞后（防噪声）
const MIN_FILL: usize = 32;           // 最小填充量
const PEAK_THRESHOLD: f32 = 0.3;      // 峰值检测阈值
const FRAME_RATE: f32 = 20.0;         // 假设帧率
const DYNAMIC_ALPHA: f32 = 0.15;      // 力度EMA因子
const TEMPO_ALPHA: f32 = 0.1;         // BPM EMA因子
const CUTOFF_RATIO: f32 = 0.2;        // Cutoff触发比率
const FERMATA_MOTION_THRESH: f32 = 0.05;  // Fermata阈值
const FERMATA_MIN_FRAMES: u32 = 10;   // Fermata最小持续帧
const BEATS_PER_MEASURE: u32 = 4;     // 4/4拍
const MIN_BPM: f32 = 30.0;            // 最小BPM
const MAX_BPM: f32 = 240.0;           // 最大BPM
```

---

## 依赖与外部交互

### 内部依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `CircularBuffer` | `crate::vendor_common::CircularBuffer` | 128点运动能量环形缓冲区 |
| `Ema` | `crate::vendor_common::Ema` | 多通道EMA平滑（BPM、力度、峰值） |

### 外部输入

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| `_phase` | `f32` | CSI帧 | 代表性子载波相位（未使用） |
| `_amplitude` | `f32` | CSI帧 | 代表性子载波幅度（未使用） |
| `motion_energy` | `f32` | Tier 2 DSP | 运动能量（核心输入） |
| `_variance` | `f32` | CSI帧 | 代表性子载波方差（未使用） |

**注意**：虽然接受4个参数，但实际仅使用 `motion_energy`，其他参数为接口兼容性保留。

### 外部输出

通过返回值 `&[(i32, f32)]` 返回事件元组数组。

---

## 风险、边界与改进建议

### 已知风险

1. **静态缓冲区不安全使用** [line 168]
   - 使用 `static mut EVENTS` 存储事件结果
   - 在多线程/并发环境下可能导致数据竞争
   - **建议**：使用线程局部存储或调用方提供缓冲区

2. **帧率假设固定** [line 58]
   - 硬编码 `FRAME_RATE = 20.0`，如果实际帧率不同，BPM计算将出错
   - **建议**：从主机API动态获取实际帧率或添加校准模式

3. **自相关计算复杂度** [line 329-354]
   - O(n²)复杂度，对于大缓冲区可能较重
   - 当前128点缓冲区在ESP32-S3上可接受
   - **建议**：如需要更大缓冲区，考虑FFT-based快速自相关

4. **相位参数未使用**
   - 当前实现仅使用运动能量，忽略了相位信息
   - **建议**：结合相位变化可提高手势识别精度

### 边界条件

| 边界 | 处理 | 代码位置 |
|------|------|----------|
| 缓冲区填充不足 | 返回空数组 | line 208-210 |
| 信号无变化（方差≈0） | 返回空数组 | line 215-218 |
| BPM超出范围 | 忽略该检测 | line 243-246 |
| 周期为0 | 节拍位置默认为1 | line 267-268 |

### 性能特征

- **时间复杂度**：O(BUF_LEN × MAX_LAG) ≈ O(8K) 每帧
- **空间复杂度**：O(BUF_LEN + MAX_LAG) ≈ 192 floats
- **预算等级**：S（标准，< 5ms）
- **实际性能**：128×64 = 8192次乘加运算，ESP32-S3可轻松处理

### 改进建议

1. **自适应节拍跟踪**
   - 当前使用固定EMA因子，可改为根据检测置信度自适应调整
   - 实现Kalman滤波器跟踪BPM变化

2. **多拍号支持**
   - 当前仅支持4/4拍，可扩展为3/4、6/8等
   - 添加拍号检测或配置接口

3. **更多手势识别**
   - 添加Crescendo（渐强）、Decrescendo（渐弱）检测
   - 实现Accent（重音）检测

4. **相位同步**
   - 当前节拍位置基于内部计数器，可能与实际音乐不同步
   - 添加外部同步输入（如MIDI时钟）

5. **实时校准**
   - 添加用户引导的校准模式，学习个人指挥风格
   - 使用机器学习优化参数

### 测试覆盖

模块包含15个单元测试，覆盖：
- 构造函数和初始状态
- 数据不足时的行为
- 周期性信号BPM检测
- 恒定信号（无节奏）处理
- Fermata和Cutoff手势检测
- 力度值范围验证
- 节拍位置范围验证
- 重置功能

测试文件位置：内联测试模块 `[line 405-540]`
