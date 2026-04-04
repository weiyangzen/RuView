# WiFi-DensePose WASM Edge 深度研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)  
**代码版本**: 基于仓库当前 HEAD

---

## 1. 场景与职责

### 1.1 项目定位

`wifi-densepose-wasm-edge` 是 WiFi-DensePose 系统的 **Tier 3 边缘计算模块**，遵循 ADR-040 架构规范。该 crate 将传感算法编译为 WebAssembly (WASM) 格式，运行在 ESP32-S3 微控制器的 WASM3 解释器中，实现 CSI (Channel State Information) 数据的本地实时处理。

### 1.2 核心职责

| 层级 | 职责 | 技术实现 |
|------|------|----------|
| **信号处理** | CSI 相位/幅度特征提取 | DTW、相干性分析、Flash Attention |
| **感知检测** | 人体存在、姿态、手势识别 | 模板匹配、异常检测、区域占用 |
| **健康监测** | 呼吸/心率趋势分析 | 时序窗口统计、临床阈值判断 |
| **安全监控** | 入侵检测、周界突破、尾随检测 | 状态机、梯度分析、方向估计 |
| **边缘智能** | 本地决策、事件触发 | 无堆内存、const 构造函数 |

### 1.3 运行环境

- **目标架构**: `wasm32-unknown-unknown`
- **宿主机**: ESP32-S3 (Xtensa LX7 双核, 512KB SRAM)
- **运行时**: WASM3 解释器
- **内存限制**: 128KB WASM 线性内存 (由 `.cargo/config.toml` 配置)
- **帧率**: ~20 Hz (CSI 采样率)

---

## 2. 功能点目的

### 2.1 模块分类体系 (ADR-041)

该 crate 实现了 **50+ 个传感模块**，按功能分为 10 个类别：

```
├── 核心模块 (0-99)
│   ├── gesture          - DTW 手势识别 (Wave/Push/Pull/Swipe)
│   ├── coherence        - 相位相干性监测 (信号质量门控)
│   ├── adversarial      - 异常/对抗性信号检测
│   ├── rvf              - RuVector Format 容器格式
│   ├── occupancy        - 区域占用检测 (最多 8 区域)
│   ├── vital_trend      - 生命体征趋势分析
│   └── intrusion        - 入侵检测状态机
│
├── 医疗健康 (100-199)
│   ├── med_sleep_apnea      - 睡眠呼吸暂停检测 (AHI 指数)
│   ├── med_cardiac_arrhythmia - 心律不齐检测
│   ├── med_respiratory_distress - 呼吸窘迫检测
│   ├── med_gait_analysis    - 步态分析
│   └── med_seizure_detect   - 癫痫发作检测
│
├── 安全监控 (200-299)
│   ├── sec_perimeter_breach - 周界突破检测 (4 区域)
│   ├── sec_weapon_detect    - 金属/武器异常检测
│   ├── sec_tailgating       - 尾随检测
│   ├── sec_loitering        - 徘徊检测
│   └── sec_panic_motion     - 恐慌/挣扎动作检测
│
├── 智能建筑 (300-399)
│   ├── bld_hvac_presence    - HVAC 联动占用检测
│   ├── bld_lighting_zones   - 照明区域控制
│   ├── bld_elevator_count   - 电梯人数统计
│   ├── bld_meeting_room     - 会议室占用检测
│   └── bld_energy_audit     - 能耗审计
│
├── 零售酒店 (400-499)
│   ├── ret_queue_length     - 队列长度估计
│   ├── ret_dwell_heatmap    - 停留热力图
│   ├── ret_customer_flow    - 客流统计
│   ├── ret_table_turnover   - 餐桌周转率
│   └── ret_shelf_engagement - 货架互动检测
│
├── 工业专用 (500-599)
│   ├── ind_forklift_proximity  - 叉车接近预警
│   ├── ind_confined_space      - 密闭空间人员监控
│   ├── ind_clean_room          - 洁净室合规监控
│   ├── ind_livestock_monitor   - 牲畜监控
│   └── ind_structural_vibration - 结构振动检测
│
├── 奇异研究 (600-699)
│   ├── exo_dream_stage       - 梦境阶段检测
│   ├── exo_emotion_detect    - 情绪检测 (唤醒度/压力)
│   ├── exo_gesture_language  - 手势语言识别
│   ├── exo_music_conductor   - 音乐指挥手势识别
│   ├── exo_plant_growth      - 植物生长监测
│   ├── exo_ghost_hunter      - 环境异常检测 ("幽灵猎手")
│   ├── exo_rain_detect       - 降雨检测
│   ├── exo_breathing_sync    - 群体呼吸同步检测
│   ├── exo_happiness_score   - 幸福感评分
│   ├── exo_time_crystal      - 时间晶体检测 (周期性)
│   └── exo_hyperbolic_space  - 双曲空间嵌入
│
├── 信号智能 SIG (700-729)
│   ├── sig_coherence_gate    - 相干性门控 (Accept/Predict/Reject)
│   ├── sig_flash_attention   - 子载波 Flash Attention
│   ├── sig_temporal_compress - 时序压缩 (3 层金字塔)
│   ├── sig_sparse_recovery   - 稀疏信号恢复
│   ├── sig_mincut_person_match - MinCut 人员匹配
│   └── sig_optimal_transport - 最优传输距离
│
├── 自适应学习 LRN (730-759)
│   ├── lrn_dtw_gesture_learn - 用户可教手势学习 (3 次排练)
│   ├── lrn_anomaly_attractor - 吸引子动力学异常检测
│   ├── lrn_meta_adapt        - 元学习参数自适应
│   └── lrn_ewc_lifelong      - EWC 终身学习
│
├── 空间推理 SPT (760-789)
│   ├── spt_pagerank_influence - PageRank 影响力分析
│   ├── spt_micro_hnsw        - 微型 HNSW 向量搜索 (64 向量)
│   └── spt_spiking_tracker   - 脉冲神经网络跟踪器
│
├── 时序分析 TMP (790-819)
│   ├── tmp_pattern_sequence  - 模式序列分析
│   ├── tmp_temporal_logic_guard - LTL 时序逻辑守卫
│   └── tmp_goap_autonomy     - GOAP 目标导向行动计划
│
├── AI 安全 AIS (820-849)
│   ├── ais_prompt_shield     - 重放/注入攻击检测
│   └── ais_behavioral_profiler - 行为画像异常检测
│
├── 量子启发 QNT (850-879)
│   ├── qnt_quantum_coherence - 量子相干性监测
│   └── qnt_interference_search - Grover 启发式搜索
│
└── 自主系统 AUT (880-899)
    ├── aut_psycho_symbolic   - 心理符号推理引擎
    └── aut_self_healing_mesh - 自愈网格网络
```

### 2.2 典型应用场景

| 场景 | 激活模块组合 | 输出事件 |
|------|-------------|----------|
| 智能家居 | occupancy + bld_lighting_zones + gesture | ZONE_OCCUPIED, LIGHT_ON, GESTURE_DETECTED |
| 健康监护 | med_sleep_apnea + vital_trend + exo_breathing_sync | APNEA_START, BRADYPNEA, SYNC_DETECTED |
| 安防监控 | intrusion + sec_perimeter_breach + sec_tailgating | INTRUSION_ALERT, PERIMETER_BREACH, TAILGATE_DETECTED |
| 零售分析 | ret_queue_length + ret_dwell_heatmap + ret_customer_flow | QUEUE_LENGTH, HOT_ZONE, INGRESS/EGRESS |
| 工业安全 | ind_forklift_proximity + ind_confined_space | PROXIMITY_WARNING, WORKER_ENTRY |

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 Host API FFI 绑定 (`lib.rs`)

```rust
// 从 CSI 命名空间导入的宿主函数
#[link(wasm_import_module = "csi")]
extern "C" {
    pub fn host_get_phase(subcarrier: i32) -> f32;
    pub fn host_get_amplitude(subcarrier: i32) -> f32;
    pub fn host_get_variance(subcarrier: i32) -> f32;
    pub fn host_get_bpm_breathing() -> f32;
    pub fn host_get_bpm_heartrate() -> f32;
    pub fn host_get_presence() -> i32;
    pub fn host_get_motion_energy() -> f32;
    pub fn host_get_n_persons() -> i32;
    pub fn host_get_timestamp() -> i32;
    pub fn host_emit_event(event_type: i32, value: f32);
    pub fn host_log(ptr: i32, len: i32);
    pub fn host_get_phase_history(buf_ptr: i32, max_len: i32) -> i32;
}
```

#### 3.1.2 共享工具库 (`vendor_common.rs`)

| 结构体 | 用途 | 内存特性 |
|--------|------|----------|
| `CircularBuffer<const N: usize>` | 环形缓冲区 (相位历史) | 栈分配, const new |
| `Ema` | 指数移动平均 (噪声基底) | 8 bytes, alpha 可调 |
| `WelfordStats` | 在线均值/方差计算 | O(1) 内存, 数值稳定 |
| `FixedPriorityQueue<const CAP: usize>` | 固定容量最大堆 (Top-K) | CAP ≤ 16, 无堆分配 |
| `dtw_distance()` | 动态时间规整距离 | 栈分配 64x64 成本矩阵 |

#### 3.1.3 RVF 容器格式 (`rvf.rs`)

```rust
// 二进制布局: [Header 32B][Manifest 96B][WASM N B][Signature 64B]
pub const RVF_MAGIC: u32 = 0x0146_5652;  // "RVF\x01"
pub const RVF_FORMAT_VERSION: u16 = 1;

#[repr(C, packed)]
pub struct RvfHeader {
    pub magic: u32,
    pub format_version: u16,
    pub flags: u16,              // FLAG_HAS_SIGNATURE | FLAG_HAS_TEST_VECTORS
    pub manifest_len: u32,
    pub wasm_len: u32,
    pub signature_len: u32,
    pub test_vectors_len: u32,
    pub total_len: u32,
    pub reserved: u32,
}

#[repr(C, packed)]
pub struct RvfManifest {
    pub module_name: [u8; 32],
    pub required_host_api: u16,   // RVF_HOST_API_V1 = 1
    pub capabilities: u32,        // CAP_READ_PHASE | CAP_EMIT_EVENTS | ...
    pub max_frame_us: u32,        // 预算: L=2000, S=5000, H=10000
    pub max_events_per_sec: u16,
    pub memory_limit_kb: u16,
    pub event_schema_version: u16,
    pub build_hash: [u8; 32],     // SHA-256 of WASM payload
    pub min_subcarriers: u16,
    pub max_subcarriers: u16,
    pub author: [u8; 10],
    pub _reserved: [u8; 2],
}
```

### 3.2 关键算法实现

#### 3.2.1 DTW 手势识别 (`gesture.rs`)

```rust
// 约束 DTW (Sakoe-Chiba 带)
const MAX_TEMPLATE_LEN: usize = 40;
const MAX_WINDOW_LEN: usize = 60;
const BAND_WIDTH: usize = 5;
const DTW_THRESHOLD: f32 = 2.5;

// 4 个预定义手势模板
const NUM_TEMPLATES: usize = 4;
// Template 1: Wave (振荡相位)
// Template 2: Push (正向相移)
// Template 3: Pull (负向相移)  
// Template 4: Swipe (锐向变化)

fn dtw_distance(a: &[f32], b: &[f32]) -> f32 {
    // 栈分配成本矩阵: 60x40 = 2400 f32 = 9.6KB
    let mut cost = [[f32::MAX; MAX_TEMPLATE_LEN]; MAX_WINDOW_LEN];
    // Sakoe-Chiba 约束: |i-j| <= BAND_WIDTH
    // 归一化: 除以路径长度 (n+m)
}
```

**处理流程**:
1. 使用第一子载波相位计算帧间 delta
2. 滑入环形窗口 (60 样本 @ 20Hz = 3 秒)
3. 对每个模板计算约束 DTW 距离
4. 最小距离 < 阈值则识别成功
5. 40 帧冷却期防止重复触发

#### 3.2.2 相干性门控 (`sig_coherence_gate.rs`)

```rust
// 基于 Z-score 的帧质量门控
pub enum GateDecision {
    Accept,       // 相干性 >= 0.75
    PredictOnly,  // 0.40 <= 相干性 < 0.75
    Reject,       // 相干性 < 0.40
    Recalibrate,  // 方差漂移 > 4x 初始值
}

// 迟滞机制
const DEGRADE_COUNT: u8 = 5;   // Accept -> PredictOnly
const RECOVER_COUNT: u8 = 10;  // Reject -> Accept

// 计算: 相位 delta 的单位相量均值
// coherence = |mean phasor| = sqrt((sum_cos/n)^2 + (sum_sin/n)^2)
```

#### 3.2.3 Flash Attention (`sig_flash_attention.rs`)

```rust
// 子载波分组 Flash Attention (8 组)
const N_GROUPS: usize = 8;

// Q = 当前帧组平均相位
// K = 前一帧组平均相位  
// V = 组平均幅度

// Attention Score: Q[i]*K[i]/sqrt(d)
// Softmax 归一化 -> attention_weights[8]

// 输出事件:
// - ATTENTION_PEAK_SC (700): 最大权重组索引
// - ATTENTION_SPREAD (701): 熵 H = -sum(p*ln(p))
// - SPATIAL_FOCUS_ZONE (702): 加权质心
```

#### 3.2.4 微型 HNSW (`spt_micro_hnsw.rs`)

```rust
// 设备端近似最近邻搜索
const MAX_VECTORS: usize = 64;    // 最大向量数
const DIM: usize = 8;             // 向量维度
const MAX_NEIGHBORS: usize = 4;   // 每层最大邻居
const BEAM_WIDTH: usize = 4;      // 搜索束宽
const MAX_HOPS: usize = 8;        // 最大搜索跳数

struct HnswNode {
    vec: [f32; DIM],
    neighbors: [u8; MAX_NEIGHBORS],  // 邻居索引 (u8 压缩)
    n_neighbors: u8,
    label: u8,                       // 分类标签
}

// 搜索: 从 entry_point 开始束搜索
// 插入: 线性扫描找最近 MAX_NEIGHBORS 个邻居, 双向连边
```

#### 3.2.5 用户可教手势 (`lrn_dtw_gesture_learn.rs`)

```rust
// 学习协议
const REHEARSALS_REQUIRED: usize = 3;    // 需 3 次排练
const STILLNESS_FRAMES: u16 = 60;        // 3 秒静止进入学习模式
const LEARN_DTW_THRESHOLD: f32 = 3.0;    // 排练间相似度阈值

enum LearnPhase {
    Idle,           // 等待静止
    WaitingStill,   // 等待动作开始
    Recording,      // 记录轨迹
    Captured,       // 等待后续排练或提交
}

// 模板提交: 3 次排练两两 DTW 距离均 < 阈值
// 存储: 样本级平均, ID 从 100 开始避免冲突
```

#### 3.2.6 幽灵猎手 (`exo_ghost_hunter.rs`)

```rust
// 空房间环境异常检测
const N_GROUPS: usize = 8;
const ANOMALY_BUF_LEN: usize = 64;   // 3.2 秒异常历史
const MAX_LAG: usize = 16;           // 自相关最大延迟

// 异常分类
enum AnomalyClass {
    None = 0,
    Impulsive = 1,    // < 5 帧脉冲
    Periodic = 2,     // 自相关峰值 > 0.4
    Drift = 3,        // 同向漂移 > 30 帧
    Random = 4,       // 持续异常但无周期
}

// 隐藏呼吸检测: 在 lag 5-15 范围检查自相关
// 对应 0.4-2.0 Hz (24-120 BPM), 捕获隐藏人员呼吸
```

### 3.3 事件注册表 (ADR-041)

| 范围 | 类别 | 示例事件 |
|------|------|----------|
| 0-99 | 核心 | GESTURE_DETECTED(1), COHERENCE_SCORE(2), ANOMALY_DETECTED(3) |
| 100-199 | 医疗 | APNEA_START(100), BRADYPNEA(101), TACHYCARDIA(104) |
| 200-299 | 安全 | INTRUSION_ALERT(200), PERIMETER_BREACH(210), TAILGATE_DETECTED(230) |
| 300-399 | 智能建筑 | ZONE_OCCUPIED(300), HVAC_OCCUPIED(310), MEETING_START(340) |
| 400-499 | 零售 | QUEUE_LENGTH(400), HOT_ZONE(411), TABLE_SEATED(430) |
| 500-599 | 工业 | PROXIMITY_WARNING(500), WORKER_ENTRY(510), SEISMIC_DETECTED(540) |
| 600-699 | 奇异 | SLEEP_STAGE(600), EXO_ANOMALY_DETECTED(650), CRYSTAL_DETECTED(680) |
| 700-729 | 信号智能 | ATTENTION_PEAK_SC(700), GATE_DECISION(710), RECOVERY_COMPLETE(715) |
| 730-759 | 自适应学习 | GESTURE_LEARNED(730), ATTRACTOR_TYPE(735), PARAM_ADJUSTED(740) |
| 760-789 | 空间推理 | DOMINANT_PERSON(760), NEAREST_MATCH_ID(765), TRACK_UPDATE(770) |
| 790-819 | 时序分析 | PATTERN_DETECTED(790), LTL_VIOLATION(795), GOAL_SELECTED(800) |
| 820-849 | AI 安全 | REPLAY_ATTACK(820), BEHAVIOR_ANOMALY(825) |
| 850-879 | 量子启发 | ENTANGLEMENT_ENTROPY(850), HYPOTHESIS_WINNER(855) |
| 880-899 | 自主系统 | INFERENCE_RESULT(880), NODE_DEGRADED(885) |

---

## 4. 关键代码路径与文件引用

### 4.1 入口点与生命周期

```
lib.rs
├── Host API FFI (lines 146-184)
├── Event type constants (lines 206-549)
├── CombinedState (default-pipeline feature)
│   ├── gesture::GestureDetector
│   ├── coherence::CoherenceMonitor
│   └── adversarial::AnomalyDetector
│
├── on_init()  - 模块加载时调用 (line 610)
├── on_frame() - 每 CSI 帧调用 (~20Hz) (line 616)
│   ├── 读取最多 32 个子载波
│   ├── gesture.process_frame() - DTW 匹配
│   ├── coherence.process_frame() - 相干性评分
│   └── adversarial.process_frame() - 异常检测
│
└── on_timer() - 每秒调用 (line 653)
```

### 4.2 独立二进制示例

```
src/bin/ghost_hunter.rs
├── 独立 WASM 模块示例
├── 禁用 default-pipeline feature
├── 直接使用 host_get_* / host_emit_event
└── 实现 on_init/on_frame/on_timer 导出函数
```

### 4.3 核心模块文件映射

| 模块 | 文件 | 关键结构体 | 预算等级 |
|------|------|-----------|----------|
| gesture | `gesture.rs` | `GestureDetector` | S |
| coherence | `coherence.rs` | `CoherenceMonitor` | L |
| adversarial | `adversarial.rs` | `AnomalyDetector` | S |
| rvf | `rvf.rs` | `RvfHeader/RvfManifest` | - |
| occupancy | `occupancy.rs` | `OccupancyDetector` | S |
| vital_trend | `vital_trend.rs` | `VitalTrendAnalyzer` | L |
| intrusion | `intrusion.rs` | `IntrusionDetector` | S |
| sig_coherence_gate | `sig_coherence_gate.rs` | `CoherenceGate` | L |
| sig_flash_attention | `sig_flash_attention.rs` | `FlashAttention` | S |
| lrn_dtw_gesture_learn | `lrn_dtw_gesture_learn.rs` | `GestureLearner` | H |
| spt_micro_hnsw | `spt_micro_hnsw.rs` | `MicroHnsw` | S |
| exo_ghost_hunter | `exo_ghost_hunter.rs` | `GhostHunterDetector` | S |

### 4.4 测试文件

```
tests/
├── vendor_modules_test.rs    - 72+ 集成测试 (每个模块 3+ 测试)
├── vendor_modules_bench.rs   - 24 模块性能基准 (1000 次迭代)
└── budget_compliance.rs      - 预算合规测试 (L<2ms, S<5ms, H<10ms)
```

---

## 5. 依赖与外部交互

### 5.1 编译依赖 (`Cargo.toml`)

```toml
[dependencies]
libm = "0.2"           # no_std 数学函数 (sinf, cosf, sqrtf, expf, logf)
sha2 = { version = "0.10", optional = true, default-features = false }  # RVF 构建哈希

[features]
default = ["default-pipeline"]
std = ["sha2/std"]                    # 主机测试时启用
default-pipeline = []                 # 默认组合管道 (gesture+coherence+adversarial)
```

### 5.2 构建配置 (`.cargo/config.toml`)

```toml
[target.wasm32-unknown-unknown]
rustflags = [
  "-C", "link-arg=-z",
  "-C", "link-arg=stack-size=8192",       # 8KB 栈
  "-C", "link-arg=--initial-memory=131072",  # 128KB 初始内存
  "-C", "link-arg=--max-memory=131072",      # 128KB 最大内存
  # 禁用 WASM 特性以确保 ESP32 兼容性
  "-C", "target-feature=-bulk-memory,-nontrapping-fptoint,-sign-ext,-reference-types,-multivalue,-mutable-globals",
]
```

### 5.3 宿主接口契约

**宿主提供 (CSI 命名空间)**:
- 相位/幅度/方差数据 (每子载波)
- 聚合指标 (呼吸 BPM, 心率 BPM, 存在性, 运动能量, 人数)
- 时间戳和相位历史缓冲区

**模块提供 (导出函数)**:
- `on_init()` - 初始化回调
- `on_frame(n_subcarriers: i32)` - 帧处理回调
- `on_timer()` - 定时器回调

**事件输出**:
- 通过 `host_emit_event(event_type: i32, value: f32)` 发送
- 事件 ID 遵循 ADR-041 注册表

### 5.4 与上游 crate 关系

```
wifi-densepose-wasm-edge (Tier 3)
    ↑ 编译为 WASM, 通过 RVF 格式分发
    ↑ 被 ESP32 CSI 固件加载到 WASM3 解释器
    
上游依赖:
- libm: no_std 数学
- sha2: RVF 容器哈希 (std feature 下)

下游消费者:
- ESP32 CSI 固件 (C 代码, 在 firmware/ 目录)
- RVF 构建工具 (使用 builder 模块)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| **除零错误** | 中 | `coherence.rs` line 99 早期版本有 n_sc=0 除零 | H-01 fix 已添加保护 |
| **负值处理** | 低 | `on_frame` 接收负 n_subcarriers 会 wrap | M-01 fix: 负数视为 0 |
| **Unsafe 代码** | 中 | 广泛使用 static mut EVENTS 避免分配 | 需要仔细审查并发安全 |
| **栈溢出** | 中 | DTW 64x64 矩阵 = 16KB, 多层调用可能超限 | 栈限制 8KB, 需监控 |
| **WASM 兼容性** | 低 | 禁用 bulk-memory 等特性可能导致性能损失 | 已配置保守特性集 |

### 6.2 边界条件

```rust
// 子载波数量边界
const MAX_SC: usize = 32;  // 大多数模块的上限
// 少于 8 子载波: FlashAttention 跳过
// 少于 4 子载波: 许多模块返回空结果

// 内存边界
const MAX_VECTORS: usize = 64;   // spt_micro_hnsw
const MAX_TEMPLATES: usize = 16; // lrn_dtw_gesture_learn
const MAX_EPISODES: usize = 256; // med_sleep_apnea

// 时间边界
const BASELINE_FRAMES: u32 = 100..200;  // 校准期 (5-10 秒)
const COOLDOWN: u16 = 20..100;          // 事件冷却帧 (1-5 秒)
const MIN_EMPTY_FRAMES: u32 = 40;       // ghost_hunter 启动延迟 (2 秒)
```

### 6.3 性能预算合规

| 等级 | 预算 | 模块数 | 典型模块 |
|------|------|--------|----------|
| L (Lightweight) | < 2ms | 8 | sig_coherence_gate, lrn_ewc_lifelong, tmp_pattern_sequence |
| S (Standard) | < 5ms | 12 | sig_flash_attention, spt_micro_hnsw, ais_prompt_shield |
| H (Heavy) | < 10ms | 4 | sig_sparse_recovery, lrn_dtw_gesture_learn, qnt_quantum_coherence |

**测试验证**: `tests/budget_compliance.rs` 确保所有模块在 100 次迭代中 p99 延迟满足预算。

### 6.4 改进建议

#### 6.4.1 短期优化

1. **内存布局优化**
   - 当前: `static mut EVENTS` 分散在各模块
   - 建议: 统一事件缓冲区池, 减少内存碎片

2. **DTW 加速**
   - 当前: 完整 64x64 成本矩阵
   - 建议: 早期终止 (early exit) 当累积成本 > 最佳匹配

3. **校准持久化**
   - 当前: 每次启动重新校准 (5-10 秒)
   - 建议: 将基线参数存入 ESP32 NVS

#### 6.4.2 中期增强

1. **模块热插拔**
   - 当前: 编译时确定模块集合
   - 建议: 运行时动态加载/卸载 RVF 模块

2. **联邦学习支持**
   - 当前: lrn_ewc_lifelong 仅本地学习
   - 建议: 添加模型差异聚合, 支持跨设备联邦更新

3. **能量感知调度**
   - 当前: 固定 20Hz 处理
   - 建议: 根据电池状态和事件密度动态调整帧率

#### 6.4.3 长期架构

1. **多模态融合**
   - 集成 PIR、毫米波、音频传感器输入
   - 统一置信度估计框架

2. **形式化验证**
   - 对安全关键模块 (intrusion, med_*) 应用 Kani/MIRAI 验证
   - 证明无 panic、无溢出、无除零

3. **自适应预算分配**
   - 运行时监控模块实际耗时
   - 动态调整激活模块集合以满足实时约束

---

## 7. 研究结论

`wifi-densepose-wasm-edge` 是一个高度工程化的边缘 AI crate，成功将 50+ 个传感算法压缩到 128KB WASM 模块中运行。其核心设计亮点：

1. **零堆分配**: 全部使用 `const fn new()` + 栈分配，确保 no_std 环境稳定运行
2. **严格预算**: 三级性能预算 (L/S/H) 配合自动化测试确保实时性
3. **模块化架构**: ADR-041 事件注册表支持模块间解耦和灵活组合
4. **生产就绪**: 完整的校准流程、迟滞门控、冷却机制避免误触发

该 crate 是 WiFi 感知领域从实验室走向大规模边缘部署的关键技术组件。

---

**文档生成信息**:
- 研究文件数: 50+ 个 Rust 源文件
- 代码行数统计: ~15,000 行 (含测试)
- 核心模块数: 50+
- 测试覆盖率: 72+ 集成测试 + 24 性能基准
