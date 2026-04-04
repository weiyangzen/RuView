# Domain 模块深度研究文档

## 研究范围

**目标目录**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src/domain`

**研究文件**:
- `mod.rs` - 模块入口与公共导出
- `bssid.rs` - BSSID 值对象与观察数据
- `frame.rs` - 多AP帧数据结构
- `registry.rs` - BSSID注册表聚合根
- `result.rs` - 增强感知结果类型

**上下文依赖**:
- `../error.rs` - 错误类型定义
- `../adapter/` - 平台适配器实现
- `../pipeline/` - 信号智能管道
- `../port/scan_port.rs` - 端口定义
- `Cargo.toml` - 依赖与特性配置

---

## 1. 场景与职责

### 1.1 架构定位

Domain 模块是 **BSSID Acquisition 有界上下文**（ADR-022 第3.1节定义）的核心领域层，实现了以下架构角色：

| 组件 | DDD角色 | 职责 |
|------|---------|------|
| `BssidId` | 值对象 | IEEE 802.11 MAC地址的强类型封装 |
| `BssidObservation` | 值对象 | 单次扫描观察的完整数据 |
| `BandType` / `RadioType` | 枚举值对象 | WiFi频段与无线电标准 |
| `MultiApFrame` | 值对象 | 多BSSID伪CSI帧（管道输入） |
| `BssidRegistry` | 聚合根 | BSSID生命周期管理与子载波映射 |
| `RunningStats` | 工具类 | Welford在线统计算法 |
| `EnhancedSensingResult` | 值对象 | 管道输出（运动/呼吸/姿态/质量） |

### 1.2 业务场景

该模块支撑以下业务场景：

1. **多BSSID WiFi扫描**: 跨平台（Windows/macOS/Linux）扫描可见接入点
2. **伪CSI帧构建**: 将RSSI数据转换为类CSI信号用于人体感知
3. **信号智能处理**: 为下游管道提供标准化输入（`MultiApFrame`）
4. **人体存在感知**: 输出运动检测、呼吸率估计、姿态分类结果

### 1.3 核心设计决策

- **伪相位生成**: 由于RSSI扫描无真实相位信息，使用 `(channel / 48) * π` 生成伪相位值，提供空间多样性
- **子载波映射稳定性**: BSSID按首次发现时间排序，确保管道输入维度一致
- **Welford在线算法**: O(1)空间复杂度计算均值方差，支持无限流式数据

---

## 2. 功能点目的

### 2.1 BSSID标识与解析 (`bssid.rs`)

```rust
// 核心类型
pub struct BssidId(pub [u8; 6]);
pub struct BssidObservation { pub bssid: BssidId, pub rssi_dbm: f64, ... }
pub enum BandType { Band2_4GHz, Band5GHz, Band6GHz }
pub enum RadioType { N, Ac, Ax, Be }
```

**功能目的**:
- **MAC地址强类型**: 避免裸字节数组的解析错误
- **RSSI转换**: `pct_to_dbm()` 实现Windows WLAN API兼容的线性映射 `(pct/2) - 100`
- **振幅计算**: `rssi_to_amplitude()` 将dBm转换为线性幅度，公式 `10^((rssi+100)/20)`
- **频段推断**: 从信道号推断2.4/5/6GHz频段

### 2.2 多AP帧构建 (`frame.rs`)

```rust
pub struct MultiApFrame {
    pub bssid_count: usize,
    pub rssi_dbm: Vec<f64>,
    pub amplitudes: Vec<f64>,
    pub phases: Vec<f64>,
    pub per_bssid_variance: Vec<f64>,
    pub histories: Vec<VecDeque<f64>>,
    pub sample_rate_hz: f64,
    pub timestamp: Instant,
}
```

**功能目的**:
- **管道数据契约**: 统一格式供8阶段信号智能管道消费
- **历史数据保留**: 每个BSSID维护128样本环形缓冲区，支持时间序列分析
- **质量评估**: `is_sufficient()` 检查最小BSSID数量阈值

### 2.3 BSSID注册表管理 (`registry.rs`)

```rust
pub struct BssidRegistry {
    entries: HashMap<BssidId, BssidEntry>,
    subcarrier_map: Vec<BssidId>,
    max_bssids: usize,
    expiry_secs: u64,
}
```

**功能目的**:
- **身份稳定性**: 跟踪BSSID出现/消失，维护一致的子载波索引
- **过期清理**: 30秒（默认）未见的BSSID自动移除
- **容量控制**: 默认最大32个BSSID，防止内存无限增长
- **统计聚合**: 使用Welford算法计算每个BSSID的RSSI方差

### 2.4 感知结果输出 (`result.rs`)

```rust
pub struct EnhancedSensingResult {
    pub motion: MotionEstimate,
    pub breathing: Option<BreathingEstimate>,
    pub posture: Option<PostureClass>,
    pub signal_quality: SignalQuality,
    pub bssid_count: usize,
    pub verdict: Verdict,
}
```

**功能目的**:
- **运动分级**: `None/Minimal/Moderate/High` 四级分类
- **呼吸检测**: 仅在运动级别为Minimal时有效，基于0.1-0.5Hz带通滤波
- **姿态分类**: `Empty/Standing/Sitting/LyingDown/Walking/Unknown`
- **质量门控**: `Permit/Warn/Deny` 三级裁决（ruQu三过滤器架构）

---

## 3. 具体技术实现

### 3.1 关键数据流

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Adapter扫描    │────▶│  BssidRegistry   │────▶│  MultiApFrame   │
│  (平台特定)      │     │  (更新/过期管理)  │     │  (伪CSI帧构建)   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                                          │
                                                          ▼
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  结果输出        │◀────│  8阶段管道        │◀────│  WindowsWifi    │
│  (UI展示)       │     │  (信号智能)       │     │  Pipeline       │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

### 3.2 Welford在线统计算法

**实现位置**: `registry.rs` 第24-92行

```rust
pub struct RunningStats {
    count: u64,
    mean: f64,
    m2: f64,  // 平方差之和
}

pub fn push(&mut self, value: f64) {
    self.count += 1;
    let delta = value - self.mean;
    self.mean += delta / self.count as f64;
    let delta2 = value - self.mean;
    self.m2 += delta * delta2;
}

pub fn variance(&self) -> f64 {
    if self.count < 2 { 0.0 } else { self.m2 / self.count as f64 }
}
```

**技术要点**:
- 数值稳定性优于朴素算法（避免大数求和）
- 单次遍历，O(1)空间复杂度
- 支持无限流式数据（count使用u64）

### 3.3 子载波映射算法

**实现位置**: `registry.rs` 第250-301行

```rust
pub fn update(&mut self, observations: &[BssidObservation]) {
    // 1. 更新或插入观察到的BSSID
    for obs in observations {
        if let Some(entry) = self.entries.get_mut(&obs.bssid) {
            entry.record(obs);  // 现有BSSID更新统计
        } else if self.subcarrier_map.len() < self.max_bssids {
            // 新BSSID分配子载波索引
            let idx = self.subcarrier_map.len();
            entry.subcarrier_idx = Some(idx);
            self.subcarrier_map.push(obs.bssid);
        }
    }
    
    // 2. 过期清理并重建索引
    self.expire(now);
}
```

**关键设计**:
- 按首次发现时间排序（`subcarrier_map`保持插入顺序）
- 过期后重建索引时保持相对顺序
- 容量满时静默丢弃新BSSID（可改进为淘汰低方差BSSID）

### 3.4 伪CSI帧构建

**实现位置**: `registry.rs` 第346-403行

```rust
pub fn to_multi_ap_frame(&self) -> MultiApFrame {
    for (idx, bssid_id) in self.subcarrier_map.iter().enumerate() {
        if let Some(entry) = self.entries.get(bssid_id) {
            let latest = entry.latest_rssi().unwrap_or(-100.0);
            rssi_dbm[idx] = latest;
            amplitudes[idx] = BssidObservation::rssi_to_amplitude(latest);
            phases[idx] = (entry.meta.channel as f64 / 48.0) * PI;
            per_bssid_variance[idx] = entry.variance();
            histories.push(entry.history.clone());
        }
    }
    // 采样率估计: count / elapsed_time
    let sample_rate_hz = self.estimate_sample_rate();
}
```

**转换公式**:
| 物理量 | 公式 | 说明 |
|--------|------|------|
| 幅度 | `10^((rssi + 100) / 20)` | -100dBm映射为1.0 |
| 伪相位 | `(channel / 48) * π` | 信道1→0, 信道48→π |
| 信号百分比 | `(rssi + 100) * 2` | Windows WLAN API兼容 |

### 3.5 信号智能管道集成

Domain类型与Pipeline的交互：

```rust
// pipeline/orchestrator.rs
pub fn process(&mut self, frame: &MultiApFrame) -> EnhancedSensingResult {
    // Stage 1: 预测门控 (EMA残差过滤)
    let residuals = self.gate.gate(&amps_f32)?;
    
    // Stage 2: 注意力加权
    let (_weighted, weights) = self.attention.weight(&query, &keys, &values);
    
    // Stage 3: 空间相关 (Pearson + 聚类)
    let corr = self.correlator.update(&amps_f32);
    
    // Stage 4: 运动估计
    let motion = self.motion.estimate(&residuals, &weights, &corr.diversity);
    
    // Stage 5: 呼吸提取 (仅在静止时)
    let breathing = if motion.level == MotionLevel::Minimal { ... }
    
    // Stage 6: 质量门控 (ruQu三过滤器)
    let quality = self.quality.evaluate(...);
    
    // Stage 7: 指纹匹配 (余弦相似度)
    let posture = self.fingerprint.classify(&amps_f32);
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心类型定义

| 类型 | 定义文件 | 行号 | 用途 |
|------|----------|------|------|
| `BssidId` | `bssid.rs` | 22-72 | MAC地址值对象 |
| `BssidObservation` | `bssid.rs` | 170-218 | 单次观察数据 |
| `BandType` | `bssid.rs` | 79-99 | 频段枚举 |
| `RadioType` | `bssid.rs` | 116-159 | 无线电标准枚举 |
| `MultiApFrame` | `frame.rs` | 18-96 | 管道输入帧 |
| `BssidRegistry` | `registry.rs` | 215-410 | 聚合根 |
| `RunningStats` | `registry.rs` | 24-98 | Welford统计 |
| `EnhancedSensingResult` | `result.rs` | 155-170 | 管道输出 |
| `MotionLevel` | `result.rs` | 15-45 | 运动分级枚举 |
| `Verdict` | `result.rs` | 135-144 | 质量裁决枚举 |

### 4.2 关键算法路径

| 功能 | 文件 | 函数 | 行号 |
|------|------|------|------|
| MAC解析 | `bssid.rs` | `BssidId::parse` | 38-53 |
| RSSI转dBm | `bssid.rs` | `pct_to_dbm` | 195-197 |
| RSSI转幅度 | `bssid.rs` | `rssi_to_amplitude` | 202-204 |
| 伪相位计算 | `bssid.rs` | `pseudo_phase` | 215-217 |
| 统计更新 | `registry.rs` | `RunningStats::push` | 45-51 |
| 注册表更新 | `registry.rs` | `BssidRegistry::update` | 250-275 |
| 过期清理 | `registry.rs` | `BssidRegistry::expire` | 278-302 |
| 帧构建 | `registry.rs` | `to_multi_ap_frame` | 346-380 |
| 采样率估计 | `registry.rs` | `estimate_sample_rate` | 383-403 |
| 运动分级 | `result.rs` | `MotionLevel::from_score` | 34-44 |

### 4.3 测试覆盖

| 测试模块 | 文件 | 测试数量 | 覆盖要点 |
|----------|------|----------|----------|
| bssid_tests | `bssid.rs` | 8 | MAC解析、频段推断、RSSI转换 |
| frame_tests | `frame.rs` | 5 | 帧构建、边界条件 |
| registry_tests | `registry.rs` | 6 | 注册表操作、Welford精度 |
| result_tests | `result.rs` | 2 | 运动阈值、结果构造 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖关系

```
domain/mod.rs
├── bssid.rs ◄────── adapter/netsh_scanner.rs (使用BssidId, BssidObservation)
├── frame.rs ◄────── pipeline/orchestrator.rs (使用MultiApFrame)
├── registry.rs ◄─── lib.rs (公开导出)
└── result.rs ◄───── pipeline/* (使用MotionLevel, EnhancedSensingResult)
```

### 5.2 跨模块调用

**被调用方（Domain作为依赖）**:

| 调用方 | 使用类型 | 用途 |
|--------|----------|------|
| `adapter/netsh_scanner.rs` | `BssidId`, `BssidObservation`, `BandType`, `RadioType` | 解析netsh输出 |
| `adapter/linux_scanner.rs` | 同上 | 解析iw输出 |
| `adapter/macos_scanner.rs` | 同上 | 解析CoreWLAN输出 |
| `adapter/wlanapi_scanner.rs` | `BssidObservation` | Tier 2扫描包装 |
| `pipeline/orchestrator.rs` | `MultiApFrame`, `EnhancedSensingResult`, `MotionLevel` | 管道编排 |
| `pipeline/motion_estimator.rs` | `MotionLevel` | 运动分级 |
| `pipeline/breathing_extractor.rs` | - | 内部类型 |
| `pipeline/fingerprint_matcher.rs` | `PostureClass` | 姿态分类 |

**调用方（Domain依赖外部）**:

| 被调用方 | 使用类型 | 用途 |
|----------|----------|------|
| `error.rs` | `WifiScanError` | 错误处理 |

### 5.3 Cargo.toml 依赖

```toml
[dependencies]
tracing.workspace = true
serde = { workspace = true, optional = true }
tokio = { workspace = true, optional = true }

[features]
default = ["serde", "pipeline"]
serde = ["dep:serde"]
pipeline = []
wlanapi = ["dep:tokio"]
```

**特性说明**:
- `serde`: 启用`BandType`, `RadioType`, `EnhancedSensingResult`等类型的序列化
- `pipeline`: 启用8阶段信号智能管道（默认开启）
- `wlanapi`: 启用异步扫描支持（需要tokio）

### 5.4 平台适配器输出映射

各平台适配器统一输出`Vec<BssidObservation>`:

| 平台 | 适配器 | 命令/接口 | 输出格式 |
|------|--------|-----------|----------|
| Windows Tier 1 | `NetshBssidScanner` | `netsh wlan show networks mode=bssid` | 文本解析 |
| Windows Tier 2 | `WlanApiScanner` | 包装Tier 1（未来：wlanapi.dll FFI） | 同上 |
| Linux | `LinuxIwScanner` | `iw dev <iface> scan` | 文本解析 |
| macOS | `MacosCoreWlanScanner` | `mac_wifi` Swift辅助程序 | JSON Lines |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| **macOS BSSID混淆** | 中 | macOS Sonoma+将真实MAC替换为00:00:00:00:00:00 | 使用`SHA-256(ssid:channel)`生成合成MAC，设置本地管理位 |
| **子载波映射抖动** | 中 | BSSID过期后重建索引可能导致管道输入维度变化 | 保持相对排序，使用`max_bssids`固定维度 |
| **采样率估计不准** | 低 | `estimate_sample_rate()`基于第一个有足够历史的条目 | 使用多个条目加权平均 |
| **容量满时静默丢弃** | 低 | 新BSSID在容量满时被忽略 | 可实现低方差BSSID淘汰策略 |

### 6.2 边界条件

| 边界 | 当前行为 | 测试覆盖 |
|------|----------|----------|
| 空注册表 | `mean_rssi()`返回`NEG_INFINITY` | 是 (`empty_frame_handles_gracefully`) |
| 单BSSID | 相关矩阵为1x1，均值为0 | 隐式覆盖 |
| 容量上限(32) | 静默丢弃新BSSID | 是 (`registry_respects_capacity`) |
| 过期(30s) | 重建索引，保持相对顺序 | 是 |
| 隐藏SSID | 允许空字符串SSID | 是 (`hidden_ssid_empty_name`) |
| 无效MAC | 解析失败返回Error | 是 (`bssid_id_parse_errors`) |

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）

1. **智能BSSID淘汰策略**
   ```rust
   // 当前：容量满时静默丢弃
   // 建议：淘汰方差最低的BSSID（静态背景AP）
   fn evict_if_needed(&mut self) {
       if self.entries.len() >= self.max_bssids {
           let to_evict = self.entries.values()
               .min_by_key(|e| e.variance() as i64)
               .map(|e| e.id);
           // ...
       }
   }
   ```

2. **采样率估计改进**
   ```rust
   // 当前：使用第一个有足够历史的条目
   // 建议：使用所有条目的加权平均
   fn estimate_sample_rate(&self) -> f64 {
       let rates: Vec<f64> = self.entries.values()
           .filter(|e| e.stats.count() >= 4)
           .filter_map(|e| /* 计算单个速率 */)
           .collect();
       rates.iter().sum::<f64>() / rates.len() as f64
   }
   ```

3. **伪相位改进**
   ```rust
   // 当前：仅基于信道号
   // 建议：结合频段和信道宽度提供更精确的相位估计
   fn pseudo_phase_v2(&self) -> f64 {
       let base = (self.channel as f64 / 48.0) * PI;
       let band_offset = match self.band {
           BandType::Band2_4GHz => 0.0,
           BandType::Band5GHz => PI / 3.0,
           BandType::Band6GHz => 2.0 * PI / 3.0,
       };
       (base + band_offset) % PI
   }
   ```

#### 6.3.2 中期改进（中优先级）

4. **持久化BSSID指纹**
   - 将`BssidRegistry`的统计信息持久化到磁盘
   - 支持跨会话的BSSID稳定性
   - 实现`Serialize/Deserialize` for `BssidEntry`

5. **并发安全**
   ```rust
   // 当前：BssidRegistry非线程安全
   // 建议：提供线程安全包装或内部可变性
   pub struct ThreadSafeRegistry {
       inner: RwLock<BssidRegistry>,
   }
   ```

6. ** richer 错误上下文**
   ```rust
   // 当前：简单错误枚举
   // 建议：使用thiserror提供结构化错误上下文
   #[derive(Error, Debug)]
   pub enum RegistryError {
       #[error("BSSID {bssid} not found after {attempts} attempts")]
       BssidNotFound { bssid: BssidId, attempts: u32 },
   }
   ```

#### 6.3.3 长期改进（低优先级）

7. **原生WLAN API集成**
   - Windows: 实现`wlanapi.dll` FFI绑定（代码中已有占位）
   - Linux: 使用`nl80211` netlink接口替代`iw`命令
   - macOS: 实现CoreWLAN直接绑定（需要解决ABI稳定性问题）

8. **机器学习增强**
   - 使用历史数据训练BSSID重要性模型
   - 自适应阈值调整（当前阈值硬编码）
   - 异常检测识别环境变化

9. **分布式感知**
   - 支持多设备BSSID数据融合
   - 时间同步协议（NTP/PTP）
   - 分布式注册表状态同步

### 6.4 性能基准

来自`pipeline/orchestrator.rs`测试：

```rust
#[test]
fn pipeline_throughput_benchmark() {
    let mut pipeline = WindowsWifiPipeline::with_config(...);
    let n_frames = 10_000;
    let start = Instant::now();
    for _ in 0..n_frames {
        pipeline.process(&frame);
    }
    let fps = n_frames as f64 / elapsed.as_secs_f64();
    assert!(fps > 100.0, "Pipeline should process >100 frames/sec");
}
```

**当前性能**: >100 FPS（4个BSSID，完整8阶段管道）

**瓶颈分析**:
- 主要开销：Pearson相关计算 O(n²) 每帧
- 次要开销：Softmax指数运算
- 优化方向：SIMD向量化、增量相关更新

---

## 7. 附录

### 7.1 术语表

| 术语 | 解释 |
|------|------|
| BSSID | Basic Service Set Identifier，接入点的MAC地址 |
| RSSI | Received Signal Strength Indicator，接收信号强度指示 |
| CSI | Channel State Information，信道状态信息（本模块使用RSSI模拟） |
| EMA | Exponential Moving Average，指数移动平均 |
| Welford | 一种在线均值方差算法，数值稳定 |
| ruQu | 项目内部质量门控框架（三过滤器架构） |
| ADR-022 | 架构决策记录：BSSID Acquisition有界上下文 |

### 7.2 相关ADR

- **ADR-022**: BSSID Acquisition有界上下文设计
- **ADR-025**: macOS CoreWLAN WiFi感知（ORCA）

### 7.3 文件清单

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src/domain/
├── mod.rs          # 模块入口
├── bssid.rs        # 282行 - BSSID值对象
├── frame.rs        # 148行 - 多AP帧
├── registry.rs     # 511行 - 注册表聚合根
└── result.rs       # 216行 - 感知结果
```

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
