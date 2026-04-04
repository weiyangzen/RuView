# tmp_pattern_sequence.rs 深度研究文档

## 场景与职责

`tmp_pattern_sequence.rs` 是 WiFi-DensePose WASM Edge 模块中 **Temporal Analysis（时序分析）** 类别的核心组件，实现了基于 LCS（Longest Common Subsequence，最长公共子序列）的日常活动模式检测器。该模块遵循 ADR-041 架构设计，专为 ESP32-S3 等边缘设备的 WASM 运行时环境优化。

### 核心职责
1. **活动符号离散化**：将连续的传感器读数转换为离散的活动符号
2. **历史记录存储**：维护两天的活动历史（2880 分钟）
3. **模式检测**：通过 LCS 算法检测日常规律模式
4. **异常检测**：识别与昨日同期的活动偏差
5. **预测输出**：预测下一分钟的活动类型

### 应用场景
- 老年人日常活动规律监测
- 智能照明/温控的预测性控制
- 异常行为预警（偏离日常规律）
- 家庭自动化场景触发

---

## 功能点目的

### 1. 活动符号系统（Symbol）
- **目的**：将连续传感器数据离散化为可比较的活动类型
- **符号定义**：

| 符号 | 值 | 触发条件 |
|------|-----|----------|
| Empty | 0 | 无人员存在 |
| Still | 1 | 存在但无显著运动 |
| LowMotion | 2 | 低强度运动 (0.3 < motion ≤ 0.7) |
| HighMotion | 3 | 高强度运动 (motion > 0.7) |
| MultiPerson | 4 | 多人场景 |

### 2. 双日历史缓冲区
- **目的**：支持今日与昨日的活动对比
- **结构**：
  - 索引 0-1439：昨日历史
  - 索引 1440-2879：今日历史
- **日切处理**：每日零时将今日复制到昨日，清空今日

### 3. LCS 模式检测
- **目的**：检测今日与昨日的相似活动序列
- **窗口**：60 分钟滑动窗口
- **算法**：动态规划，双行优化（空间复杂度 O(n)）

### 4. 模式库（Pattern Library）
- **目的**：存储检测到的重复模式
- **容量**：最多 32 个模式
- **模式长度**：最多 16 个符号
- **命中计数**：跟踪模式出现频率

### 5. 事件输出系统
| Event ID | 名称 | 含义 |
|---------|------|------|
| 790 | PATTERN_DETECTED | 检测到模式，值为 LCS 长度 |
| 791 | PATTERN_CONFIDENCE | 规律置信度 (0.0-1.0) |
| 792 | ROUTINE_DEVIATION | 偏离日常规律 |
| 793 | PREDICTION_NEXT | 预测下一分钟活动 |

---

## 具体技术实现

### 关键数据结构

```rust
// 活动符号枚举
#[derive(Clone, Copy, Debug, PartialEq)]
#[repr(u8)]
pub enum Symbol {
    Empty = 0,
    Still = 1,
    LowMotion = 2,
    HighMotion = 3,
    MultiPerson = 4,
}

// 模式条目
#[derive(Clone, Copy)]
struct PatternEntry {
    symbols: [u8; PATTERN_LEN],  // 16 字节模式内容
    len: u8,                     // 实际长度
    hit_count: u16,              // 命中次数
}

// 模式序列分析器
pub struct PatternSequenceAnalyzer {
    history: [u8; DAY_LEN * 2],           // 2880 分钟历史 (2 天)
    minute_counter: u16,                  // 当前分钟计数 (0-1439)
    day_offset: u32,                      // 天数偏移（0=第一天）
    pattern_lib: [PatternEntry; MAX_PATTERNS],  // 32 个模式槽位
    n_patterns: u8,                       // 当前模式数量
    routine_confidence: f32,              // 规律置信度
    frame_votes: [u16; 5],                // 当前分钟各符号投票
    frames_in_minute: u16,                // 当前分钟帧数
    timer_count: u32,                     // 定时器计数
    lcs_prev: [u16; LCS_WINDOW + 1],      // LCS DP 前一行
    lcs_curr: [u16; LCS_WINDOW + 1],      // LCS DP 当前行
}
```

### 核心算法

#### 1. 符号离散化
```rust
impl Symbol {
    pub fn from_readings(presence: i32, motion: f32, n_persons: i32) -> Self {
        if presence == 0 { Symbol::Empty }
        else if n_persons > 1 { Symbol::MultiPerson }
        else if motion > THRESH_HIGH { Symbol::HighMotion }      // > 0.7
        else if motion > THRESH_LOW { Symbol::LowMotion }        // > 0.3
        else { Symbol::Still }
    }
}
```

#### 2. 帧级投票累积
```rust
pub fn on_frame(&mut self, presence: i32, motion: f32, n_persons: i32) {
    let idx = Symbol::from_readings(presence, motion, n_persons) as usize;
    if idx < 5 {
        self.frame_votes[idx] = self.frame_votes[idx].saturating_add(1);
    }
    self.frames_in_minute = self.frames_in_minute.saturating_add(1);
}
```

#### 3. 多数表决符号选择
```rust
fn majority_symbol(&self) -> Symbol {
    let mut best = 0u8;
    let mut bc = 0u16;
    let mut i = 0u8;
    while (i as usize) < 5 {
        if self.frame_votes[i as usize] > bc {
            bc = self.frame_votes[i as usize];
            best = i;
        }
        i += 1;
    }
    match best {
        0 => Symbol::Empty,
        1 => Symbol::Still,
        2 => Symbol::LowMotion,
        3 => Symbol::HighMotion,
        4 => Symbol::MultiPerson,
        _ => Symbol::Empty,
    }
}
```

#### 4. 双行 DP LCS 算法
```rust
fn compute_lcs(&mut self, start: usize, len: usize) -> usize {
    let len = len.min(LCS_WINDOW);  // 最大 60
    
    // 初始化 DP 数组
    let mut j = 0usize;
    while j <= len { self.lcs_prev[j] = 0; self.lcs_curr[j] = 0; j += 1; }
    
    // 双行 DP
    let mut i = 1usize;
    while i <= len {
        j = 1;
        while j <= len {
            let y = self.history[start + i - 1];           // 昨日
            let t = self.history[DAY_LEN + start + j - 1]; // 今日
            
            self.lcs_curr[j] = if y == t {
                self.lcs_prev[j - 1] + 1  // 匹配
            } else if self.lcs_prev[j] >= self.lcs_curr[j - 1] {
                self.lcs_prev[j]          // 取上方
            } else {
                self.lcs_curr[j - 1]      // 取左方
            };
            j += 1;
        }
        
        // 交换行
        j = 0;
        while j <= len { self.lcs_prev[j] = self.lcs_curr[j]; self.lcs_curr[j] = 0; j += 1; }
        i += 1;
    }
    
    self.lcs_prev[len] as usize
}
```

#### 5. 定时器处理流程
```rust
pub fn on_timer(&mut self) -> &[(i32, f32)] {
    self.timer_count += 1;
    
    // 每分钟提交符号
    if self.timer_count % 60 == 0 && self.frames_in_minute > 0 {
        let sym = self.majority_symbol();
        let idx = DAY_LEN + self.minute_counter as usize;
        self.history[idx] = sym as u8;
        
        // 偏差检测（与昨日比较）
        if self.day_offset > 0 {
            let predicted = self.history[self.minute_counter as usize];
            if sym as u8 != predicted {
                emit(ROUTINE_DEVIATION, minute_counter as f32);
            }
            // 预测下一分钟
            let next_min = (self.minute_counter + 1) % DAY_LEN as u16;
            emit(PREDICTION_NEXT, self.history[next_min as usize] as f32);
        }
        
        // 分钟推进
        self.minute_counter += 1;
        if self.minute_counter >= DAY_LEN as u16 {
            self.rollover_day();
            self.minute_counter = 0;
        }
        
        // 重置投票
        self.frame_votes = [0; 5];
        self.frames_in_minute = 0;
    }
    
    // 每小时 LCS 检测
    if self.timer_count % 3600 == 0 && self.day_offset > 0 {
        let end = self.minute_counter as usize;
        let start = if end >= LCS_WINDOW { end - LCS_WINDOW } else { 0 };
        let wlen = end - start;
        
        if wlen >= MIN_PATTERN_LEN {
            let lcs = self.compute_lcs(start, wlen);
            self.routine_confidence = lcs as f32 / wlen as f32;
            emit(PATTERN_CONFIDENCE, self.routine_confidence);
            
            if lcs >= MIN_PATTERN_LEN {
                self.store_pattern(start, wlen);
                emit(PATTERN_DETECTED, lcs as f32);
            }
        }
    }
    
    &EVENTS[..n]
}
```

#### 6. 模式存储
```rust
fn store_pattern(&mut self, start: usize, len: usize) {
    let pl = len.min(PATTERN_LEN);
    let mut cand = [0u8; PATTERN_LEN];
    
    // 提取模式内容
    let mut k = 0usize;
    while k < pl { cand[k] = self.history[DAY_LEN + start + k]; k += 1; }
    
    // 检查是否已存在
    let mut p = 0usize;
    while p < self.n_patterns as usize {
        if self.pattern_lib[p].len as usize >= pl {
            let mut m = true; k = 0;
            while k < pl {
                if self.pattern_lib[p].symbols[k] != cand[k] { m = false; break; }
                k += 1;
            }
            if m {
                // 已存在，增加命中计数
                self.pattern_lib[p].hit_count = self.pattern_lib[p].hit_count.saturating_add(1);
                return;
            }
        }
        p += 1;
    }
    
    // 添加新模式
    if (self.n_patterns as usize) < MAX_PATTERNS {
        let idx = self.n_patterns as usize;
        self.pattern_lib[idx].symbols = cand;
        self.pattern_lib[idx].len = pl as u8;
        self.pattern_lib[idx].hit_count = 1;
        self.n_patterns += 1;
    }
}
```

---

## 关键代码路径与文件引用

### 本文件关键路径
| 行号 | 函数/结构 | 功能 |
|------|----------|------|
| 9-16 | 常量定义 | 缓冲区大小、阈值配置 |
| 23-33 | Symbol 枚举 | 活动符号定义与离散化 |
| 35-37 | PatternEntry | 模式存储结构 |
| 39-53 | PatternSequenceAnalyzer | 主结构体 |
| 55-63 | new() | 构造函数 |
| 65-70 | on_frame() | 帧级投票累积 |
| 72-115 | on_timer() | 定时器主循环 |
| 117-125 | majority_symbol() | 多数表决 |
| 127-133 | rollover_day() | 日切处理 |
| 135-156 | compute_lcs() | LCS 算法核心 |
| 158-180 | store_pattern() | 模式存储 |
| 188-251 | 单元测试 | 10 个测试用例 |

### 依赖文件
| 文件 | 关系 | 说明 |
|------|------|------|
| `lib.rs` | 被调用 | 模块导出，事件类型注册（790-793） |
| `vendor_modules_test.rs` | 测试调用方 | 集成测试（行 691-723） |
| `vendor_modules_bench.rs` | 基准测试调用方 | 性能基准（行 255-261） |

### 调用关系图
```
ESP32 Firmware (WASM3 Runtime)
    │
    ▼
host_get_presence() / host_get_motion_energy() / host_get_n_persons()
    │
    ▼
PatternSequenceAnalyzer::on_frame()  [~20 Hz]
    │
    └── 符号离散化 → 投票累积
    │
    ▼
PatternSequenceAnalyzer::on_timer()  [1 Hz]
    ├── 每分钟：多数表决 → 历史存储 → 偏差检测 → 预测
    └── 每小时：LCS 计算 → 模式检测 → 模式存储
    │
    ▼
host_emit_event()  [FFI Export]
```

---

## 依赖与外部交互

### 外部依赖
- **无外部 crate 依赖**：纯 Rust 核心实现

### FFI 接口（由宿主提供）
- **输入**：
  - presence: i32（人员存在）
  - motion: f32（运动能量）
  - n_persons: i32（人数）
- **输出**：`csi_emit_event(event_type: i32, value: f32)`

### 模块间交互
- **无向上依赖**：本模块独立运行
- **事件驱动**：通过事件系统与其他模块间接交互

---

## 风险、边界与改进建议

### 已知风险

1. **首日无预测能力**
   - day_offset = 0 时无法进行偏差检测和预测
   - 风险：系统启动首日功能受限

2. **模式库溢出**
   - 最多 32 个模式，超过后新模式被丢弃
   - 风险：长期运行后可能错过新模式

3. **LCS 窗口固定**
   - 60 分钟窗口可能不适合所有场景
   - 风险：过长/过短的模式可能被忽略

4. **符号粒度粗糙**
   - 仅 5 个离散级别
   - 风险：细微活动变化无法区分

### 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| 无帧数据 | 跳过分钟提交 | timer_count % 60 但 frames_in_minute = 0 |
| 历史不足 | 跳过 LCS | day_offset = 0 时 |
| 窗口过短 | 跳过模式检测 | wlen < MIN_PATTERN_LEN (5) |
| 模式库满 | 丢弃新模式 | 静默处理 |
| 日切 | 复制历史 | 昨日 ← 今日，今日清零 |

### 改进建议

1. **多级时间窗口**
   ```rust
   // 建议：支持多尺度模式检测
   const LCS_WINDOW_HOUR: usize = 60;
   const LCS_WINDOW_4HOUR: usize = 240;
   const LCS_WINDOW_DAY: usize = 1440;
   ```

2. **模式老化机制**
   ```rust
   // 建议：低频模式自动淘汰
   fn prune_patterns(&mut self) {
       // 按 hit_count 排序，淘汰最低频的模式
   }
   ```

3. **模糊匹配**
   - 当前 LCS 要求精确匹配
   - 建议：允许一定容差的相似匹配

4. **自适应阈值**
   ```rust
   // 建议：根据历史数据自动调整阈值
   let adaptive_low = historical_motion_percentile(25);
   let adaptive_high = historical_motion_percentile(75);
   ```

5. **周周期性检测**
   - 当前仅支持日周期
   - 建议：扩展为 7 天历史，检测周模式

6. **预测置信度**
   - 当前预测仅输出符号
   - 建议：增加预测置信度输出

### 性能特征

| 指标 | 数值 | 说明 |
|------|------|------|
| 帧处理延迟 | ~1μs | 仅投票累积 |
| 分钟处理延迟 | ~10μs | 多数表决+存储 |
| 小时 LCS 延迟 | ~100μs | 60×60 DP 矩阵 |
| 内存占用 | ~6KB | 结构体大小 |
| 存储效率 | 1 byte/min | 高度压缩 |

---

## 附录：事件 ID 注册表

```rust
// lib.rs 行 493-497
pub const PATTERN_DETECTED: i32 = 790;
pub const PATTERN_CONFIDENCE: i32 = 791;
pub const ROUTINE_DEVIATION: i32 = 792;
pub const PREDICTION_NEXT: i32 = 793;
```

## 附录：常量配置

| 常量 | 值 | 说明 |
|------|-----|------|
| DAY_LEN | 1440 | 每日分钟数 |
| MAX_PATTERNS | 32 | 模式库容量 |
| PATTERN_LEN | 16 | 最大模式长度 |
| MIN_PATTERN_LEN | 5 | 最小模式长度 |
| LCS_WINDOW | 60 | LCS 比较窗口（1小时） |
| THRESH_STILL | 0.05 | 静止阈值 |
| THRESH_LOW | 0.3 | 低运动阈值 |
| THRESH_HIGH | 0.7 | 高运动阈值 |
