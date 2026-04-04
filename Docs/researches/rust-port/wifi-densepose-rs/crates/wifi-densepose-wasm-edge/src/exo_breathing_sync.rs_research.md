# exo_breathing_sync.rs 深度研究文档

## 1. 场景与职责

### 1.1 定位
`exo_breathing_sync.rs` 是 ADR-041 Category 6: Exotic / Research（异域/研究）模块，实现多人间呼吸同步检测。这是一个高级研究功能，用于检测群体生理同步现象。

### 1.2 核心职责
- 提取多人的独立呼吸信号
- 计算呼吸信号间的相关性
- 检测呼吸同步现象（Phase Locking）
- 输出同步状态和群体相干性指标

### 1.3 科学背景

**呼吸同步**：当多人处于同一空间时，他们的呼吸模式可能无意中同步。这种现象在：
- 冥想/瑜伽团体
- 睡眠中的伴侣
- 亲密关系中的个体

**检测方法**：
- 子载波分组分解：将 CSI 分解为多个呼吸成分
- 互相关分析：计算呼吸信号间的相似度
- PLV（Phase Locking Value）：量化相位锁定程度

### 1.4 应用场景
- 健康研究：群体冥想效果评估
- 睡眠研究：伴侣睡眠质量分析
- 社交心理学：人际连接度量化

## 2. 功能点目的

### 2.1 呼吸信号提取

**子载波分组策略**：
```rust
const MAX_PERSONS: usize = 4;    // 最大支持人数
const N_GROUPS: usize = 8;       // 子载波分组数
const MAX_SC: usize = 32;        // 最大子载波数
```

**分解逻辑**：
- 将 32 个子载波分为 8 组
- 每组 4 个子载波（32/8=4）
- n 个人时，每人分配 8/n 个组

### 2.2 呼吸带通滤波

```rust
const DC_ALPHA: f32 = 0.005;     // 慢 EWMA：去除 DC 漂移
const LP_ALPHA: f32 = 0.15;      // 快 EWMA：低通 ~1Hz
```

**滤波器设计**：
- 慢 EWMA（alpha=0.005）：有效去除基线漂移
- 快 EWMA（alpha=0.15）：保留呼吸频率（0.1-0.6 Hz @ 20Hz 采样）
- 呼吸成分 = 快 EWMA - 慢 EWMA

### 2.3 同步检测参数

```rust
const SYNC_THRESHOLD: f32 = 0.6;         // 相关性阈值
const SYNC_ONSET_FRAMES: u32 = 20;       // 1秒确认同步
const SYNC_LOST_FRAMES: u32 = 15;        // 0.75秒确认失去
const BREATH_BUF_LEN: usize = 64;        // 3.2秒缓冲
```

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
/// 单人呼吸通道状态
struct BreathingChannel {
    dc_ema: Ema,                    // DC 去除 EWMA
    lp_ema: Ema,                    // 低通 EWMA
    buf: CircularBuffer<BREATH_BUF_LEN>,  // 呼吸信号缓冲
}

/// 配对同步状态
struct PairState {
    sync_frames: u32,               // 同步帧计数
    unsync_frames: u32,             // 非同步帧计数
    synced: bool,                   // 当前是否同步
}

/// 呼吸同步检测器
pub struct BreathingSyncDetector {
    channels: [BreathingChannel; MAX_PERSONS],
    pairs: [PairState; MAX_PAIRS],  // C(4,2) = 6 对
    active_persons: usize,
    prev_sync_count: u32,
    any_synced: bool,
    group_coherence: f32,
    frame_count: u32,
}
```

### 3.2 呼吸信号提取

```rust
impl BreathingChannel {
    fn feed(&mut self, raw_phase: f32) {
        // DC 去除
        let dc = self.dc_ema.update(raw_phase);
        // 低通滤波
        let lp = self.lp_ema.update(raw_phase);
        // 呼吸成分 = 低通 - DC
        let breathing = lp - dc;
        self.buf.push(breathing);
    }
}
```

**频率响应**：
- DC EWMA：等效于截止频率 ~0.03 Hz 的高通
- LP EWMA：等效于截止频率 ~1 Hz 的低通
- 组合效果：0.03-1 Hz 带通，覆盖呼吸频段

### 3.3 子载波分组与分配

```rust
// 计算每组的平均相位
let mut group_phase = [0.0f32; N_GROUPS];
for g in 0..N_GROUPS {
    let start = g * subs_per;
    let end = if g == N_GROUPS - 1 { n_sc } else { start + subs_per };
    let count = (end - start) as f32;
    
    let mut sum = 0.0f32;
    for i in start..end {
        sum += phases[i];
    }
    group_phase[g] = sum / count;
}

// 将组分配给各人
let groups_per = N_GROUPS / n_pers;
for p in 0..n_pers {
    let g_start = p * groups_per;
    let g_end = if p == n_pers - 1 { N_GROUPS } else { g_start + groups_per };
    
    // 计算该人的平均相位
    let mut sum = 0.0f32;
    for g in g_start..g_end {
        sum += group_phase[g];
    }
    let person_phase = sum / (g_end - g_start) as f32;
    self.channels[p].feed(person_phase);
}
```

### 3.4 互相关计算

```rust
fn cross_correlation(&self, person_a: usize, person_b: usize) -> f32 {
    let buf_a = &self.channels[person_a].buf;
    let buf_b = &self.channels[person_b].buf;
    let len = min(buf_a.len(), buf_b.len());
    
    if len < 8 {
        return 0.0;
    }
    
    // 计算归一化互相关
    let mut sum_ab = 0.0f32;
    let mut sum_aa = 0.0f32;
    let mut sum_bb = 0.0f32;
    
    for i in 0..len {
        let a = buf_a.get(i);
        let b = buf_b.get(i);
        sum_ab += a * b;
        sum_aa += a * a;
        sum_bb += b * b;
    }
    
    let denom = sqrtf(sum_aa * sum_bb);
    if denom < EPSILON {
        return 0.0;
    }
    sum_ab / denom  // 范围 [-1, 1]
}
```

### 3.5 同步状态机

```rust
for i in 0..n_pers {
    for j in (i+1)..n_pers {
        let corr = self.cross_correlation(i, j);
        let abs_corr = if corr < 0.0 { -corr } else { corr };
        
        // 更新帧计数
        if abs_corr > SYNC_THRESHOLD {
            self.pairs[pair_idx].sync_frames += 1;
            self.pairs[pair_idx].unsync_frames = 0;
        } else {
            self.pairs[pair_idx].unsync_frames += 1;
            self.pairs[pair_idx].sync_frames = 0;
        }
        
        let was_synced = self.pairs[pair_idx].synced;
        
        // 同步确认（迟滞）
        if !was_synced && self.pairs[pair_idx].sync_frames >= SYNC_ONSET_FRAMES {
            self.pairs[pair_idx].synced = true;
        }
        
        // 同步失去确认
        if was_synced && self.pairs[pair_idx].unsync_frames >= SYNC_LOST_FRAMES {
            self.pairs[pair_idx].synced = false;
        }
        
        if self.pairs[pair_idx].synced {
            sync_count += 1;
        }
    }
}
```

### 3.6 事件输出

**事件 ID**（670-673 范围）：

| 事件 | ID | 值含义 |
|------|-----|--------|
| `EVENT_SYNC_DETECTED` | 670 | 1.0 = 检测到同步 |
| `EVENT_SYNC_PAIR_COUNT` | 671 | 同步配对数 |
| `EVENT_GROUP_COHERENCE` | 672 | 平均相干性 [0,1] |
| `EVENT_SYNC_LOST` | 673 | 1.0 = 同步失去 |

**事件触发**：
- `SYNC_DETECTED`：从非同步到同步的转换
- `SYNC_LOST`：从同步到非同步的转换
- `SYNC_PAIR_COUNT`：同步配对数变化时
- `GROUP_COHERENCE`：每 10 帧周期性输出

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/
├── exo_breathing_sync.rs      # 本文件
├── lib.rs                     # 模块注册 (行141)
└── vendor_common.rs           # CircularBuffer, Ema
```

### 4.2 关键代码路径

**初始化**：
```
BreathingSyncDetector::new() -> Self
  ├─ 初始化 4 个 BreathingChannel
  ├─ 初始化 6 个 PairState
  └─ 所有计数器归零
```

**主处理循环**：
```
process_frame(phases, variance, breathing_bpm, n_persons) -> &[(i32, f32)]
  ├─ 人数检查（<2 直接返回）
  ├─ 子载波分组计算
  ├─ 分配相位到各人
  ├─ 提取呼吸信号
  ├─ 等待缓冲填满（64帧）
  ├─ 计算所有配对互相关
  ├─ 更新同步状态机
  ├─ 计算群体相干性
  ├─ 构建事件
  └─ 返回事件切片
```

**呼吸提取路径**：
```
BreathingChannel::feed(raw_phase)
  ├─ DC EWMA 更新
  ├─ LP EWMA 更新
  ├─ 计算呼吸成分
  └─ 推入循环缓冲
```

### 4.3 依赖关系

```rust
use crate::vendor_common::{CircularBuffer, Ema};
use libm::sqrtf;
```

**vendor_common.rs 依赖**：
- `CircularBuffer<BREATH_BUF_LEN>`：存储呼吸信号历史
- `Ema`：实现 DC 去除和低通滤波

### 4.4 测试覆盖

| 测试 | 目的 |
|------|------|
| `test_const_new` | 验证初始化 |
| `test_single_person_no_sync` | 验证单人无同步 |
| `test_two_persons_identical_signal_syncs` | 验证相同信号同步 |
| `test_two_persons_opposite_signals_no_sync` | 验证相反信号不同步 |
| `test_insufficient_subcarriers` | 验证子载波不足处理 |
| `test_coherence_range` | 验证相干性范围 |
| `test_sync_lost_on_person_departure` | 验证人员离开处理 |
| `test_reset` | 验证重置功能 |
| `test_cross_correlation_identical_buffers` | 验证互相关计算 |

## 5. 依赖与外部交互

### 5.1 外部依赖

**vendor_common.rs**：
```rust
pub struct CircularBuffer<const N: usize> { ... }
pub struct Ema { ... }
```

**libm**：
```rust
use libm::sqrtf;
```

**Host API**（预期）：
- `csi_get_phase()` - 子载波相位
- `csi_get_variance()` - 子载波方差
- `csi_get_bpm_breathing()` - 呼吸频率（预留）
- `csi_get_n_persons()` - 人数检测

### 5.2 数据流

```
Host CSI 数据
    │
    ├─ phases[] ──────┐
    ├─ variance[] ────┼──> BreathingSyncDetector
    ├─ breathing_bpm ─┤         │
    └─ n_persons ─────┘         │
                                v
                    事件 (670-673)
                        │
            ┌───────────┼───────────┐
            v           v           v
         同步检测    配对计数      群体相干性
         通知        更新          报告
```

### 5.3 模块关系

```
exo_breathing_sync.rs
    │
    ├─ 依赖 vendor_common::{CircularBuffer, Ema}
    ├─ 与 exo_dream_stage.rs 平行（同属 Exotic）
    ├─ 与 exo_emotion_detect.rs 互补（生理 vs 情绪）
    └─ 输入依赖 Host 人数检测（Tier 2）
```

## 6. 风险、边界与改进建议

### 6.1 潜在风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| R1: 人数检测依赖 | 依赖 Host 的 n_persons 精度 | 文档化假设，建议结合存在检测验证 |
| R2: 子载波分组简化 | 固定分组可能不反映实际空间分布 | 考虑自适应分组 |
| R3: 静态事件数组 | `static mut EVENTS[4]` 限制 | 4 个事件足够当前设计 |
| R4: 呼吸频率假设 | 假设 0.1-0.6 Hz 可能不适用于所有人 | 考虑自适应频段 |

### 6.2 边界条件

```rust
// 人数检查
if n_pers < 2 {
    if self.any_synced {
        // 发送 SYNC_LOST
    }
    return &EVENTS[..n_ev];
}

// 子载波检查
if n_sc < N_GROUPS {  // < 8
    return &[];
}

// 缓冲检查
if self.frame_count < MIN_FRAMES {  // < 64
    return &[];
}

// 互相关除零保护
if denom < EPSILON {  // 1e-10
    return 0.0;
}
```

### 6.3 改进建议

**短期**：
1. **自适应滤波**：根据检测到的呼吸频率调整 EWMA alpha
   ```rust
   // 根据 breathing_bpm 动态调整
   let alpha_lp = 1.0 - expf(-2.0 * PI * breathing_bpm / 60.0 / 20.0);
   ```

2. **加权互相关**：根据子载波方差加权
   ```rust
   // 高方差子载波可能更可靠
   let weight = variance[i] / max_variance;
   ```

**中期**：
3. **PLV 实现**：真正的相位锁定值计算
   ```rust
   // 使用 Hilbert 变换提取瞬时相位
   let phase_i = hilbert_transform(&signal_i);
   let phase_j = hilbert_transform(&signal_j);
   let plv = compute_plv(&phase_i, &phase_j);
   ```

4. **多尺度分析**：检测不同时间尺度的同步
   ```rust
   // 短周期（几秒）和长周期（几分钟）同步
   let short_sync = detect_sync(&buf_short);
   let long_sync = detect_sync(&buf_long);
   ```

**长期**：
5. **心率同步检测**：扩展到心率变异性同步
6. **群体动力学模型**：基于同步模式识别群体状态

### 6.4 性能特征

| 指标 | 值 | 备注 |
|------|-----|------|
| 内存占用 | ~2.5 KB | 4通道 × 64样本 × 4字节 + 元数据 |
| 每帧计算 | O(n_pers² × buf_len) | 最坏情况 4² × 64 = 1024 操作 |
| 启动延迟 | 3.2秒 | 64帧缓冲填满 |
| 同步确认延迟 | 1秒 | 20帧 @ SYNC_ONSET_FRAMES |
| 预算等级 | S (standard, < 5ms) | 符合要求 |

### 6.5 研究价值

该模块具有以下研究价值：
1. **生理同步现象量化**：为群体生理学研究提供非接触测量手段
2. **社交连接度指标**：呼吸同步可能反映人际亲密度
3. **冥想效果评估**：客观测量团体冥想的一致性
4. **睡眠质量分析**：伴侣间睡眠呼吸同步度

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/exo_breathing_sync.rs*
