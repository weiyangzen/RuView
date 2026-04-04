# WiFi-DensePose WASM Edge 模块研究文档

## 研究范围

**目标目录**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src`

**研究对象**: 该 crate 是一个面向 ESP32-S3 边缘设备的 WebAssembly (WASM) 感知算法库，实现了基于 WiFi CSI (Channel State Information) 的多场景人体感知、健康监测、安全检测等功能。

---

## 1. 场景与职责

### 1.1 架构定位

该 crate 位于 WiFi-DensePose 系统的 **Tier 3 (WASM Edge)** 层，遵循 **ADR-040** 架构决策记录：

```
┌─────────────────────────────────────────────────────────────┐
│ Tier 3: WASM Edge (本 crate)                                 │
│   - 热加载感知算法模块                                        │
│   - 运行在 ESP32-S3 的 WASM3 解释器中                         │
│   - ~20Hz CSI 帧处理                                         │
├─────────────────────────────────────────────────────────────┤
│ Tier 2: DSP Pipeline (ESP32 C 固件)                          │
│   - CSI 数据采集与预处理                                      │
│   - 呼吸/心率基础提取                                         │
├─────────────────────────────────────────────────────────────┤
│ Tier 1: Hardware (ESP32-S3 + WiFi)                           │
│   - 物理层 CSI 数据捕获                                       │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **边缘推理** | 在资源受限设备上执行感知算法，无需云端连接 |
| **热加载** | 通过 HTTP `/api/wasm/upload` 动态更新算法模块 |
| **多场景覆盖** | 医疗、安防、楼宇、零售、工业、研究等 6 大场景 |
| **事件驱动** | 通过 Host API 向 ESP32 固件发送结构化事件 |
| **no_std 支持** | 零堆分配，纯栈上计算，适用于嵌入式环境 |

### 1.3 模块分类 (ADR-041)

| 类别 | 事件 ID 范围 | 模块数量 | 典型应用 |
|------|-------------|---------|---------|
| Core (核心) | 0-99 | 6 | 手势、相干性、异常检测 |
| Medical (医疗) | 100-199 | 5 | 睡眠呼吸暂停、心律失常、癫痫检测 |
| Security (安防) | 200-299 | 5 | 周界入侵、尾随检测、徘徊检测 |
| Smart Building | 300-399 | 5 | HVAC 控制、会议室管理、电梯计数 |
| Retail (零售) | 400-499 | 5 | 排队长度、顾客流量、货架互动 |
| Industrial | 500-599 | 5 | 叉车接近、密闭空间、牲畜监测 |
| Exotic (研究) | 600-699 | 9 | 梦境阶段、情绪检测、植物生长 |
| Signal Intelligence | 700-729 | 6 | Flash Attention、稀疏恢复、最优传输 |
| Adaptive Learning | 730-759 | 4 | DTW 学习、异常吸引子、元适应 |
| Spatial Reasoning | 760-789 | 3 | Micro-HNSW、PageRank、脉冲跟踪 |
| Temporal Analysis | 790-819 | 3 | 模式序列、时序逻辑、GOAP |
| AI Security | 820-849 | 2 | 提示盾、行为分析 |
| Quantum-Inspired | 850-879 | 2 | 量子相干性、干涉搜索 |
| Autonomous Systems | 880-899 | 2 | 心理符号、自愈网格 |

---

## 2. 功能点目的

### 2.1 核心算法模块

#### 2.1.1 Gesture Detection (`gesture.rs`)
- **目的**: 识别预定义手势模板（挥手、推、拉、滑动）
- **算法**: 动态时间规整 (DTW) + Sakoe-Chiba 带宽约束
- **性能**: 模板长度 40，观察窗口 60，阈值 2.5
- **事件**: `GESTURE_DETECTED (1)`

#### 2.1.2 Coherence Monitor (`coherence.rs`)
- **目的**: 监测信号相干性，检测多径干扰和环境变化
- **算法**: 相位相量均值 (Mean Phasor) + EMA 平滑
- **门控状态**: Accept (>0.7) / Warn (0.4-0.7) / Reject (<0.4)
- **事件**: `COHERENCE_SCORE (2)`

#### 2.1.3 Anomaly Detection (`adversarial.rs`)
- **目的**: 检测物理上不可能的 CSI 信号（干扰、攻击、故障）
- **检测项**: 相位跳变、幅度平坦、能量尖峰
- **校准**: 100 帧基线建立
- **事件**: `ANOMALY_DETECTED (3)`

### 2.2 医疗监测模块

#### 2.2.1 Sleep Apnea (`med_sleep_apnea.rs`)
- **目的**: 检测阻塞性和中枢性睡眠呼吸暂停
- **逻辑**: BPM < 4 持续 10 秒触发事件
- **指标**: AHI (呼吸暂停低通气指数)
- **事件**: `APNEA_START (100)`, `APNEA_END (101)`, `AHI_UPDATE (102)`

#### 2.2.2 Seizure Detection (`med_seizure_detect.rs`)
- **目的**: 通过运动模式异常检测癫痫发作
- **算法**: 运动能量阈值 + 频率分析

### 2.3 安防模块

#### 2.3.1 Perimeter Breach (`sec_perimeter_breach.rs`)
- **目的**: 4 区域周界入侵检测，支持接近/离开方向判断
- **算法**: 相位梯度分析 + 线性回归趋势检测
- **事件**: `PERIMETER_BREACH (210)`, `APPROACH_DETECTED (211)`, `DEPARTURE_DETECTED (212)`, `ZONE_TRANSITION (213)`

### 2.4 信号智能模块 (ADR-041 Category 7)

#### 2.4.1 Flash Attention (`sig_flash_attention.rs`)
- **目的**: 子载波分组注意力机制，定位空间活动焦点
- **算法**: Q/K/V 注意力计算 + Softmax 归一化 + 熵监测
- **分组**: 8 组 (tiles)，每组 4 子载波
- **事件**: `ATTENTION_PEAK_SC (700)`, `ATTENTION_SPREAD (701)`, `SPATIAL_FOCUS_ZONE (702)`

#### 2.4.2 Micro-HNSW (`spt_micro_hnsw.rs`)
- **目的**: 设备端近似最近邻搜索，CSI 指纹匹配
- **算法**: 单层可导航小世界图 (HNSW)
- **容量**: 64 个 8 维向量，每节点 4 邻居
- **搜索**: Beam width 4，最大跳数 8
- **事件**: `NEAREST_MATCH_ID (765)`, `HNSW_MATCH_DISTANCE (766)`, `CLASSIFICATION (767)`, `LIBRARY_SIZE (768)`

#### 2.4.3 DTW Gesture Learning (`lrn_dtw_gesture_learn.rs`)
- **目的**: 用户可教授的新手势识别
- **协议**: 3 次 rehearsal，DTW 相似度 < 3.0 提交模板
- **容量**: 16 个模板，模板长度 64
- **事件**: `GESTURE_LEARNED (730)`, `GESTURE_MATCHED (731)`, `LRN_MATCH_DISTANCE (732)`, `TEMPLATE_COUNT (733)`

### 2.5 研究/实验模块

#### 2.5.1 Ghost Hunter (`exo_ghost_hunter.rs`)
- **目的**: 无人房间环境异常检测（"捉鬼"）
- **分类**: 脉冲型、周期型、漂移型、随机型
- **隐藏检测**: 呼吸特征检测（0.15-0.5 Hz）
- **事件**: `EXO_ANOMALY_DETECTED (650)`, `EXO_ANOMALY_CLASS (651)`, `HIDDEN_PRESENCE (652)`, `ENVIRONMENTAL_DRIFT (653)`

---

## 3. 具体技术实现

### 3.1 Host API (WASM 导入函数)

```rust
// 从 "csi" 命名空间导入的函数
extern "C" {
    fn host_get_phase(subcarrier: i32) -> f32;
    fn host_get_amplitude(subcarrier: i32) -> f32;
    fn host_get_variance(subcarrier: i32) -> f32;
    fn host_get_bpm_breathing() -> f32;
    fn host_get_bpm_heartrate() -> f32;
    fn host_get_presence() -> i32;
    fn host_get_motion_energy() -> f32;
    fn host_get_n_persons() -> i32;
    fn host_get_timestamp() -> i32;
    fn host_emit_event(event_type: i32, value: f32);
    fn host_log(ptr: i32, len: i32);
    fn host_get_phase_history(buf_ptr: i32, max_len: i32) -> i32;
}
```

### 3.2 模块生命周期

```rust
// 导出到主机的标准入口点
#[no_mangle]
pub extern "C" fn on_init() { /* 模块加载时调用 */ }

#[no_mangle]
pub extern "C" fn on_frame(n_subcarriers: i32) { /* 每 CSI 帧调用 (~20Hz) */ }

#[no_mangle]
pub extern "C" fn on_timer() { /* 定时调用 (默认 1s) */ }
```

### 3.3 关键数据结构

#### 3.3.1 环形缓冲区 (`vendor_common.rs`)
```rust
pub struct CircularBuffer<const N: usize> {
    buf: [f32; N],
    head: usize,
    len: usize,
}
// 支持: push, get, latest, copy_recent, clear
```

#### 3.3.2 EMA (指数移动平均)
```rust
pub struct Ema {
    value: f32,
    alpha: f32,
    initialized: bool,
}
// update: value = alpha * sample + (1 - alpha) * value
```

#### 3.3.3 Welford 在线统计
```rust
pub struct WelfordStats {
    count: u32,
    mean: f32,
    m2: f32,  // 用于方差计算
}
// 支持: mean, variance, sample_variance, std_dev
```

#### 3.3.4 固定容量优先队列
```rust
pub struct FixedPriorityQueue<const CAP: usize> {
    scores: [f32; CAP],
    ids: [u16; CAP],
    len: usize,
}
// 支持: insert, peek_max, peek_min
```

### 3.4 DTW 算法实现

```rust
// Sakoe-Chiba 带宽约束的 DTW
fn dtw_distance_banded(a: &[f32], b: &[f32], band: usize) -> f32 {
    const MAX_LEN: usize = 64;
    let mut cost = [[f32::MAX; MAX_LEN]; MAX_LEN];
    cost[0][0] = fabsf(a[0] - b[0]);
    
    for i in 0..n {
        for j in 0..m {
            if abs(i - j) > band { continue; }  // 带宽约束
            // 动态规划计算累积成本
        }
    }
    cost[n-1][m-1] / ((n + m) as f32)  // 路径长度归一化
}
```

### 3.5 RVF 容器格式 (`rvf.rs`)

用于打包 WASM 模块的二进制格式：

```
[Header: 32 bytes][Manifest: 96 bytes][WASM: N bytes][Signature: 64 bytes]

Header 结构:
- magic: 0x0146_5652 ("RVF\x01")
- format_version: 1
- flags: FLAG_HAS_SIGNATURE | FLAG_HAS_TEST_VECTORS
- manifest_len, wasm_len, signature_len, total_len

Manifest 结构:
- module_name: [u8; 32]
- required_host_api: u16
- capabilities: u32 (CAP_READ_PHASE | CAP_READ_AMPLITUDE | ...)
- max_frame_us: u32
- build_hash: [u8; 32] (SHA-256 of WASM)
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/
├── lib.rs                    # 主库入口，Host API FFI，事件类型定义
├── bin/
│   └── ghost_hunter.rs       # 独立 Ghost Hunter WASM 二进制
│
├── vendor_common.rs          # 共享工具: CircularBuffer, EMA, DTW, 优先队列
├── rvf.rs                    # RVF 容器格式定义与构建器
│
# ADR-040 旗舰模块
├── gesture.rs                # DTW 手势识别
├── coherence.rs              # 相位相量相干性监测
├── adversarial.rs            # 异常/对抗检测
├── occupancy.rs              # 区域占用检测
├── vital_trend.rs            # 生命体征趋势
├── intrusion.rs              # 入侵检测
│
# ADR-041 医疗模块 (100-199)
├── med_sleep_apnea.rs        # 睡眠呼吸暂停检测
├── med_cardiac_arrhythmia.rs # 心律失常检测
├── med_respiratory_distress.rs # 呼吸窘迫检测
├── med_gait_analysis.rs      # 步态分析
├── med_seizure_detect.rs     # 癫痫检测
│
# ADR-041 安防模块 (200-299)
├── sec_perimeter_breach.rs   # 周界入侵
├── sec_weapon_detect.rs      # 武器检测
├── sec_tailgating.rs         # 尾随检测
├── sec_loitering.rs          # 徘徊检测
├── sec_panic_motion.rs       # 恐慌运动检测
│
# ADR-041 楼宇模块 (300-399)
├── bld_hvac_presence.rs      # HVAC 存在控制
├── bld_lighting_zones.rs     # 照明区域控制
├── bld_elevator_count.rs     # 电梯人数计数
├── bld_meeting_room.rs       # 会议室管理
├── bld_energy_audit.rs       # 能耗审计
│
# ADR-041 零售模块 (400-499)
├── ret_queue_length.rs       # 排队长度
├── ret_dwell_heatmap.rs      # 停留热力图
├── ret_customer_flow.rs      # 顾客流量
├── ret_table_turnover.rs     # 餐桌周转
├── ret_shelf_engagement.rs   # 货架互动
│
# ADR-041 工业模块 (500-599)
├── ind_forklift_proximity.rs # 叉车接近警告
├── ind_confined_space.rs     # 密闭空间监测
├── ind_clean_room.rs         # 洁净室合规
├── ind_livestock_monitor.rs  # 牲畜监测
├── ind_structural_vibration.rs # 结构振动
│
# ADR-041 研究模块 (600-699)
├── exo_dream_stage.rs        # 梦境阶段检测
├── exo_emotion_detect.rs     # 情绪检测
├── exo_gesture_language.rs   # 手势语言识别
├── exo_music_conductor.rs    # 音乐指挥识别
├── exo_plant_growth.rs       # 植物生长监测
├── exo_ghost_hunter.rs       # 环境异常检测
├── exo_rain_detect.rs        # 降雨检测
├── exo_breathing_sync.rs     # 呼吸同步检测
├── exo_happiness_score.rs    # 幸福感评分
├── exo_time_crystal.rs       # 时间晶体检测
├── exo_hyperbolic_space.rs   # 双曲空间嵌入
│
# Signal Intelligence (700-729)
├── sig_coherence_gate.rs     # 相干门控
├── sig_flash_attention.rs    # Flash Attention
├── sig_temporal_compress.rs  # 时序压缩
├── sig_sparse_recovery.rs    # 稀疏恢复
├── sig_mincut_person_match.rs # 最小割人员匹配
├── sig_optimal_transport.rs  # 最优传输
│
# Adaptive Learning (730-759)
├── lrn_dtw_gesture_learn.rs  # DTW 手势学习
├── lrn_anomaly_attractor.rs  # 异常吸引子
├── lrn_meta_adapt.rs         # 元适应
├── lrn_ewc_lifelong.rs       # EWC 终身学习
│
# Spatial Reasoning (760-789)
├── spt_pagerank_influence.rs # PageRank 影响力
├── spt_micro_hnsw.rs         # Micro-HNSW 向量搜索
├── spt_spiking_tracker.rs    # 脉冲神经网络跟踪
│
# Temporal Analysis (790-819)
├── tmp_pattern_sequence.rs   # 模式序列分析
├── tmp_temporal_logic_guard.rs # 时序逻辑守卫
├── tmp_goap_autonomy.rs      # GOAP 自主规划
│
# AI Security (820-849)
├── ais_prompt_shield.rs      # 提示盾/重放攻击检测
├── ais_behavioral_profiler.rs # 行为分析
│
# Quantum-Inspired (850-879)
├── qnt_quantum_coherence.rs  # 量子相干性
├── qnt_interference_search.rs # 干涉搜索
│
# Autonomous Systems (880-899)
├── aut_psycho_symbolic.rs    # 心理符号推理
└── aut_self_healing_mesh.rs  # 自愈网格
```

### 4.2 测试文件

```
tests/
├── vendor_modules_test.rs    # 24 个 vendor 模块的集成测试 (72+ tests)
├── vendor_modules_bench.rs   # 性能基准测试
└── budget_compliance.rs      # 预算合规测试 (L<2ms, S<5ms, H<10ms)
```

---

## 5. 依赖与外部交互

### 5.1 Cargo 依赖

```toml
[dependencies]
libm = "0.2"           # no_std 数学库 (sinf, cosf, sqrtf, expf, logf 等)
sha2 = { version = "0.10", optional = true, default-features = false }  # RVF 构建哈希

[features]
default = ["default-pipeline"]
std = ["sha2/std"]                    # 启用标准库支持（主机测试/构建器）
default-pipeline = []                 # 组合管道入口点
```

### 5.2 外部交互

| 交互方 | 方向 | 方式 | 说明 |
|--------|------|------|------|
| ESP32 C 固件 | 调用方 | WASM3 解释器 | 加载并执行 WASM 模块 |
| CSI 数据 | 输入 | Host API 导入 | 相位、幅度、方差、生命体征 |
| 事件输出 | 输出 | `host_emit_event` | 结构化事件发送到主机 |
| 日志 | 输出 | `host_log` | 调试日志输出 |
| HTTP API | 外部 | 固件提供 | `/api/wasm/upload` 热加载 |

### 5.3 编译目标

```toml
# .cargo/config.toml
[target.wasm32-unknown-unknown]
rustflags = [
  "-C", "link-arg=-z",
  "-C", "link-arg=stack-size=8192",        # 8KB 栈
  "-C", "link-arg=--initial-memory=131072", # 128KB 初始内存
  "-C", "link-arg=--max-memory=131072",     # 128KB 最大内存
  # 禁用 WASM 特性以保证兼容性
  "-C", "target-feature=-bulk-memory,-nontrapping-fptoint,-sign-ext,-reference-types,-multivalue,-mutable-globals",
]
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| **除零错误** | 中 | 多处已修复 (H-01, H-02, M-01, M-02)，需持续审计 |
| **栈溢出** | 高 | 8KB 栈限制，大数组在栈上分配需谨慎 |
| **内存限制** | 中 | 128KB 线性内存，大型模型无法加载 |
| **浮点精度** | 低 | `libm` 替代 std，精度略有差异 |
| **WASM3 兼容性** | 中 | 需禁用部分 WASM 特性 |

### 6.2 边界条件

| 边界 | 限制值 | 说明 |
|------|--------|------|
| 最大子载波数 | 32 | 超过部分被截断 |
| DTW 最大序列长度 | 64 | `DTW_MAX_LEN` 常量 |
| HNSW 最大向量数 | 64 | `MAX_VECTORS` 常量 |
| 模板最大数量 | 16 | 手势学习模块 |
| 事件缓冲区大小 | 4-12 | 各模块静态分配 |
| 基线校准帧数 | 100-200 | 依模块而异 |

### 6.3 改进建议

#### 6.3.1 性能优化
1. **SIMD 支持**: 探索 `wasm32-unknown-unknown` 的 SIMD 潜力，加速向量运算
2. **量化**: 将 f32 权重/特征量化为 i8，减少内存占用 4 倍
3. **增量计算**: 部分模块可缓存中间结果，避免每帧重复计算

#### 6.3.2 功能扩展
1. **模型热更新**: 支持运行时更新 HNSW 向量库，无需重新加载 WASM
2. **多模态融合**: 结合温度、湿度传感器数据提升检测精度
3. **联邦学习**: 在设备端收集数据，周期性上传模型更新

#### 6.3.3 可靠性提升
1. **看门狗机制**: 添加每帧执行时间监控，超时自动降级
2. **自检模式**: 启动时运行内置测试向量验证模块完整性
3. **灰度发布**: 支持 A/B 测试新算法模块

#### 6.3.4 开发体验
1. **调试工具**: 提供 WASM 模块的模拟器/仿真器，支持离线开发
2. **可视化**: 添加 CSI 数据流和事件流的实时可视化
3. **文档生成**: 从代码自动生成模块 API 文档和事件规范

### 6.4 测试覆盖

当前测试状态：
- **单元测试**: 每个模块 3+ 测试，覆盖初始化、正常操作、边界条件
- **集成测试**: `vendor_modules_test.rs` 覆盖 24 个 vendor 模块
- **预算测试**: `budget_compliance.rs` 验证 24 个模块满足时延预算
- **建议补充**: 
  - 模糊测试 (Fuzzing) 发现 panic 路径
  - 压力测试验证长时间运行稳定性
  - 兼容性测试验证不同 ESP32 固件版本

---

## 附录：事件 ID 快速参考

```rust
// 核心事件 (0-99)
GESTURE_DETECTED = 1
COHERENCE_SCORE = 2
ANOMALY_DETECTED = 3

// 医疗事件 (100-199)
VITAL_TREND = 100
BRADYPNEA = 101, TACHYPNEA = 102
BRADYCARDIA = 103, TACHYCARDIA = 104
APNEA = 105

// 安防事件 (200-299)
INTRUSION_ALERT = 200
PERIMETER_BREACH = 210
WEAPON_ALERT = 221
TAILGATE_DETECTED = 230
LOITERING_START = 240
PANIC_DETECTED = 250

// 楼宇事件 (300-399)
ZONE_OCCUPIED = 300
HVAC_OCCUPIED = 310
LIGHT_ON = 320
ELEVATOR_COUNT = 330
MEETING_START = 340

// 研究事件 (600-699)
SLEEP_STAGE = 600
ANOMALY_CLASS = 651
CRYSTAL_DETECTED = 680

// Signal Intelligence (700-729)
ATTENTION_PEAK_SC = 700
COMPRESSION_RATIO = 705
GATE_DECISION = 710

// Adaptive Learning (730-759)
GESTURE_LEARNED = 730
ATTRACTOR_TYPE = 735
PARAM_ADJUSTED = 740

// Spatial Reasoning (760-789)
DOMINANT_PERSON = 760
NEAREST_MATCH_ID = 765
TRACK_UPDATE = 770
```

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
