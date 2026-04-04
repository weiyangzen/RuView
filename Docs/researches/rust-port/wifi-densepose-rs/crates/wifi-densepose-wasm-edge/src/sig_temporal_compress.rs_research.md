# sig_temporal_compress.rs 深度研究文档

## 场景与职责

`sig_temporal_compress.rs` 是 WiFi-DensePose WASM Edge 模块中的信号智能组件，实现了**三层级量化 CSI 历史压缩**。该模块使用循环缓冲区存储最多 512 个压缩的 CSI 快照（8 相位 + 8 幅度），根据数据年龄采用不同的量化精度：Hot 层（最近 64 帧）使用 8 位量化，Warm 层（64-256 帧）使用 5 位量化，Cold 层（256-512 帧）使用 3 位量化。

### 核心应用场景

1. **CSI 历史存储**：在内存受限的嵌入式设备上保存长时间历史
2. **数据分层管理**：根据数据年龄自动调整精度
3. **帧率估计**：通过时间戳计算实际帧率
4. **压缩比监控**：实时报告压缩效率

### 部署环境

- **目标平台**：ESP32-S3 微控制器（WASM3 解释器）
- **编译目标**：`wasm32-unknown-unknown`
- **性能预算**：Lightweight（< 2ms 每帧）
- **存储预算**：512 快照 × (16 字节数据 + 开销) ≈ 10KB

---

## 功能点目的

### 1. 三层级量化策略

| 层级 | 年龄范围 | 量化位数 | 误差范围 | 用途 |
|------|----------|----------|----------|------|
| Hot | 0-63 帧 | 8-bit | < 0.5% | 实时分析 |
| Warm | 64-255 帧 | 5-bit | < 3% | 近期趋势 |
| Cold | 256-511 帧 | 3-bit | < 15% | 长期统计 |

### 2. 自适应缩放量化

每帧独立计算缩放因子（scale）：
```rust
let scale = max_abs_value;  // 每帧自适应
let quantized = ((value / scale + 1.0) * 0.5 * levels) as u8;
```

### 3. 层级转换（Tier Transition）

当数据年龄跨越层级边界时，重新量化：
```rust
// 从旧层级解量化，再用新层级量化
let dequantized = dequantize(old_data, scale, old_levels);
let new_data = quantize(dequantized, scale, new_levels);
```

### 4. 帧率估计

使用 EMA 平滑计算实际帧率：
```rust
let r = 1000.0 / dt_ms;  // 瞬时帧率
self.frame_rate = RATE_ALPHA * r + (1.0 - RATE_ALPHA) * self.frame_rate;
```

### 5. 事件输出

| 事件 ID | 名称 | 含义 |
|---------|------|------|
| 705 | COMPRESSION_RATIO | 压缩比（原始/压缩） |
| 706 | TIER_TRANSITION | 层级转换事件 |
| 707 | HISTORY_DEPTH_HOURS | 历史深度（小时） |

---

## 具体技术实现

### 关键数据结构

```rust
/// 数据层级枚举
#[derive(Clone, Copy, PartialEq, Debug)]
pub enum Tier { 
    Hot = 0,   // 8-bit
    Warm = 1,  // 5-bit
    Cold = 2,  // 3-bit
}

impl Tier {
    const fn levels(self) -> u32 { 
        match self { 
            Tier::Hot => 255,   // HOT_Q
            Tier::Warm => 31,   // WARM_Q
            Tier::Cold => 7,    // COLD_Q
        } 
    }
    
    const fn for_age(age: usize) -> Self {
        if age < HOT_END { Tier::Hot } 
        else if age < WARM_END { Tier::Warm } 
        else { Tier::Cold }
    }
}

/// 压缩快照
#[derive(Clone, Copy)]
struct Snap { 
    data: [u8; VALS],  // 16 字节（8 相位 + 8 幅度）
    scale: f32,        // 缩放因子
    tier: Tier,        // 当前层级
    valid: bool,       // 是否有效
}

/// 时间张量压缩器
pub struct TemporalCompressor {
    buf: [Snap; CAP],         // 512 个快照缓冲区
    w_idx: usize,             // 写入索引
    total: u32,               // 总写入计数
    frame_rate: f32,          // EMA 帧率
    prev_ts: u32,             // 上一时间戳
    has_ts: bool,             // 是否有时间戳
    ratio: f32,               // 当前压缩比
}

/// 常量定义
const SUBS: usize = 8;           // 子载波数
const VALS: usize = SUBS * 2;    // 8 相位 + 8 幅度
const CAP: usize = 512;          // 缓冲区容量
const HOT_END: usize = 64;       // Hot 层结束
const WARM_END: usize = 256;     // Warm 层结束
const HOT_Q: u32 = 255;          // 8-bit
const WARM_Q: u32 = 31;          // 5-bit
const COLD_Q: u32 = 7;           // 3-bit
const RATE_ALPHA: f32 = 0.05;    // 帧率 EMA 因子
```

### 核心算法流程

#### 1. 量化函数

```rust
fn quantize(v: f32, scale: f32, levels: u32) -> u8 {
    if scale < 1e-9 { return (levels / 2) as u8; }
    // 归一化到 [-1, 1]，再映射到 [0, 1]
    let n = ((v / scale + 1.0) * 0.5).max(0.0).min(1.0);
    // 映射到量化级别
    let q = (n * levels as f32 + 0.5) as u32;
    if q > levels { levels as u8 } else { q as u8 }
}
```

#### 2. 解量化函数

```rust
fn dequantize(q: u8, scale: f32, levels: u32) -> f32 {
    (q as f32 / levels as f32 * 2.0 - 1.0) * scale
}
```

#### 3. 帧存储流程

```rust
pub fn push_frame(&mut self, phases: &[f32], amps: &[f32], ts_ms: u32) -> &[(i32, f32)] {
    // 1. 准备数据（8 相位 + 8 幅度）
    let mut vals = [0.0f32; VALS];
    for i in 0..np { vals[i] = phases[i]; }
    for i in 0..na { vals[SUBS + i] = amps[i]; }
    
    // 2. 计算缩放因子
    let mut mx = 0.0f32;
    for i in 0..VALS { 
        let a = fabsf(vals[i]); 
        if a > mx { mx = a; } 
    }
    let scale = if mx < 1e-9 { 1.0 } else { mx };
    
    // 3. 以 Hot 层级量化存储
    let mut snap = Snap::empty();
    snap.scale = scale;
    snap.tier = Tier::Hot;
    snap.valid = true;
    for i in 0..VALS { 
        snap.data[i] = quantize(vals[i], scale, HOT_Q); 
    }
    
    // 4. 写入循环缓冲区
    self.buf[self.w_idx] = snap;
    self.w_idx = (self.w_idx + 1) % CAP;
    self.total = self.total.wrapping_add(1);
    
    // 5. 更新帧率
    if self.has_ts && ts_ms > self.prev_ts {
        let dt = ts_ms - self.prev_ts;
        if dt > 0 && dt < 5000 {
            let r = 1000.0 / dt as f32;
            self.frame_rate = RATE_ALPHA * r + (1.0 - RATE_ALPHA) * self.frame_rate;
        }
    }
    
    // 6. 检查层级转换
    for &ba in &[HOT_END, WARM_END] {
        if occ > ba {
            let slot = (self.w_idx + CAP - ba - 1) % CAP;
            let new_t = Tier::for_age(ba);
            if self.buf[slot].valid && self.buf[slot].tier != new_t {
                // 重新量化
                let old_l = self.buf[slot].tier.levels();
                let new_l = new_t.levels();
                let s = self.buf[slot].scale;
                for j in 0..VALS { 
                    let d = dequantize(self.buf[slot].data[j], s, old_l);
                    self.buf[slot].data[j] = quantize(d, s, new_l);
                }
                self.buf[slot].tier = new_t;
                // 发出层级转换事件
            }
        }
    }
    
    // 7. 计算压缩比
    self.ratio = self.calc_ratio(occ);
    
    // 返回事件
}
```

#### 4. 压缩比计算

```rust
fn calc_ratio(&self, occ: usize) -> f32 {
    if occ == 0 { return 1.0; }
    
    // 原始数据大小
    let raw = occ * VALS * 4;  // 16 f32s = 64 bytes per snap
    
    // 统计各层级数量
    let mut hot = 0usize;
    let mut warm = 0usize;
    let mut cold = 0usize;
    for k in 0..occ {
        let s = (self.w_idx + CAP - 1 - k) % CAP;
        if self.buf[s].valid { 
            match self.buf[s].tier { 
                Tier::Hot => hot += 1, 
                Tier::Warm => warm += 1, 
                Tier::Cold => cold += 1 
            } 
        }
    }
    
    // 开销：scale(4) + tier(1) per snap
    let oh = 5;
    
    // 压缩后大小
    let comp = hot * (VALS + oh) 
             + warm * ((VALS * 5 + 7) / 8 + oh)  // 5-bit packed
             + cold * ((VALS * 3 + 7) / 8 + oh); // 3-bit packed
    
    if comp == 0 { 1.0 } else { raw as f32 / comp as f32 }
}
```

#### 5. 快照检索

```rust
pub fn get_snapshot(&self, age: usize) -> Option<[f32; VALS]> {
    if age >= self.occ() { return None; }
    let s = &self.buf[(self.w_idx + CAP - 1 - age) % CAP];
    if !s.valid { return None; }
    
    let l = s.tier.levels();
    let mut out = [0.0f32; VALS];
    for i in 0..VALS { 
        out[i] = dequantize(s.data[i], s.scale, l); 
    }
    Some(out)
}
```

---

## 关键代码路径与文件引用

### 当前文件

- `/home/sansha/Github/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/sig_temporal_compress.rs`

### 依赖关系

#### 外部依赖

- `libm::fabsf`：无标准库绝对值函数

#### 模块注册

在 `lib.rs` 中注册：
```rust
// Signal Intelligence (wdp-sig-*, event IDs 680-727)
pub mod sig_temporal_compress;
```

事件类型定义在 `lib.rs` 的 `event_types` 模块：
```rust
// sig_temporal_compress (705-707)
pub const COMPRESSION_RATIO: i32 = 705;
pub const TIER_TRANSITION: i32 = 706;
pub const HISTORY_DEPTH_HOURS: i32 = 707;
```

### 调用路径

```
Host (ESP32) -> WASM3 Interpreter -> on_frame() -> 
    TemporalCompressor::push_frame(phases, amps, ts_ms) -> 
        - scale calculation
        - quantization
        - circular buffer write
        - tier transition check
        - compression ratio calculation
        - Event emission

Host -> on_timer() -> 
    TemporalCompressor::on_timer() -> 
        - history_hours calculation
        - periodic ratio event
```

---

## 依赖与外部交互

### 输入接口

| 输入 | 类型 | 说明 |
|------|------|------|
| phases | `&[f32]` | 子载波相位数据（最多 8 个） |
| amps | `&[f32]` | 子载波幅度数据（最多 8 个） |
| ts_ms | `u32` | 时间戳（毫秒） |

### 输出接口

| 输出 | 类型 | 说明 |
|------|------|------|
| 返回值 | `&[(i32, f32)]` | 事件元组数组 |
| get_snapshot | `Option<[f32; VALS]>` | 检索历史快照 |

### 事件输出格式

```rust
// push_frame 可能输出
[(706, 1.0),    // TIER_TRANSITION: 转换到 Warm 层
 (705, 4.5)]    // COMPRESSION_RATIO: 压缩比 4.5x

// on_timer 输出
[(707, 0.5),    // HISTORY_DEPTH_HOURS: 0.5 小时历史
 (705, 4.5)]    // COMPRESSION_RATIO
```

---

## 风险、边界与改进建议

### 已知风险

1. **时间戳依赖**
   - 帧率估计依赖外部提供的时间戳
   - 时间戳不连续或回退会导致错误估计

2. **量化误差累积**
   - 层级转换时的重新量化会引入额外误差
   - Cold 层 3-bit 量化误差可达 15%

3. **循环缓冲区溢出**
   - `total` 使用 `wrapping_add`，会回绕
   - `occupied()` 使用 `min(CAP, total)`，回绕后逻辑可能异常

4. **静态事件缓冲区**
   ```rust
   static mut EV: [(i32, f32); 4] = [(0, 0.0); 4];
   static mut TE: [(i32, f32); 2] = [(0, 0.0); 2];
   ```

### 边界条件

| 边界 | 行为 |
|------|------|
| `phases/amps.len() > SUBS` | 截断到 8 个 |
| `scale < 1e-9` | 使用 scale = 1.0，量化到中间值 |
| `ts_ms <= prev_ts` | 跳过帧率更新 |
| `dt > 5000ms` | 跳过帧率更新（异常间隔） |
| `total` 回绕 | `occupied()` 可能暂时返回错误值 |

### 改进建议

1. **位打包优化**
   - 当前 5-bit 和 3-bit 数据存储在 u8 中，浪费空间
   - 实现真正的位打包（bit-packing）
   - 可将 Cold 层存储减少 62.5%

2. **差分编码**
   - 相邻帧通常相似，可使用差分编码进一步压缩
   - 特别是 Hot 层可使用 delta 编码

3. **自适应层级边界**
   - 当前使用固定边界（64, 256）
   - 可根据帧率和存储需求动态调整

4. **数据完整性检查**
   - 添加 CRC 或校验和
   - 检测存储损坏

5. **持久化支持**
   - 提供导出/导入接口
   - 支持断电后恢复历史数据

6. **压缩比改进**
   - 使用熵编码（如 Huffman）进一步压缩
   - 或字典编码（如果数据有重复模式）

### 性能特征

- **时间复杂度**：
  - 量化：O(VALS) = O(16)
  - 层级转换：O(2 × VALS) = O(32)
  - 压缩比计算：O(occupied) = O(512)
  - 总计：O(1) 固定开销
- **空间复杂度**：~12KB（512 × (16 + 5 + 开销)）
- **典型执行时间**：< 2ms（ESP32-S3 @ 240MHz）

### 与其他模块的关系

- **上游**：接收来自信号预处理模块的相位/幅度
- **下游**：
  - `tmp_pattern_sequence` 可使用历史数据进行模式识别
  - `lrn_dtw_gesture_learn` 可使用历史数据进行手势学习
- **协同**：
  - 与 `sig_coherence_gate` 配合：低质量帧可选择性跳过存储
  - 与 `sig_sparse_recovery` 配合：恢复后的数据更适合存储

### 存储效率分析

| 层级 | 原始大小 | 压缩后 | 效率 |
|------|----------|--------|------|
| Hot | 64 bytes | 21 bytes | 3.0x |
| Warm | 64 bytes | 15 bytes | 4.3x |
| Cold | 64 bytes | 11 bytes | 5.8x |
| 混合 | 32KB | ~7KB | 4.5x |

**总存储**：~10KB 可存储 512 帧（约 25 秒 @ 20fps）历史
