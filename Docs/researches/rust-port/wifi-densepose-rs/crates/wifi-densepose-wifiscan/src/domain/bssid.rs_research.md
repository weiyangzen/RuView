# 研究文档: `bssid.rs` — BSSID 领域值对象

## 1. 场景与职责

`bssid.rs` 是 **wifi-densepose-wifiscan** crate 的核心领域值对象模块，属于 ADR-022 定义的 "BSSID Acquisition" 有界上下文中的 **Shared Kernel**。该文件定义了 WiFi 扫描与多 AP 信号感知 pipeline 中最基础的标识与观测类型：

- **`BssidId`**：6 字节 IEEE 802.11 MAC 地址的强类型包装，作为 AP 的唯一身份标识
- **`BandType`**：WiFi 频段分类（2.4GHz / 5GHz / 6GHz）
- **`RadioType`**：802.11 无线标准枚举（n/ac/ax/be）
- **`BssidObservation`**：单次扫描观测记录，包含 RSSI、信道、频段、标准、SSID 和时间戳

这些类型被下游的 **Registry**（聚合根）、**Pipeline**（8 阶段信号处理）、**Adapter**（平台扫描后端）广泛依赖，是整个 crate 的类型基石。

## 2. 功能点目的

| 类型 | 核心目的 |
|------|----------|
| `BssidId` | 提供类型安全的 MAC 地址表示，避免裸 `[u8; 6]` 在跨模块传递时的歧义；支持 `Hash/Eq/Ord` 使其可作为 `HashMap` 键 |
| `BandType` | 将 802.11 信道号映射到频段，用于下游 spatial diversity 计算和伪相位编码 |
| `RadioType` | 解析 `netsh` 等平台输出字符串，标准化不同平台的无线标准描述 |
| `BssidObservation` | 统一单次扫描的数据模型，是 `BssidRegistry::update()` 的输入单元，也是 `MultiApFrame` 的构建原料 |

### 关键信号转换方法

- `pct_to_dbm()`：Windows WLAN API 使用的线性映射 `dBm = (pct / 2) - 100`
- `rssi_to_amplitude()`：将 dBm 转换为线性幅度 `10^((rssi + 100) / 20)`，供 attention weighter 和 fingerprint matcher 使用
- `pseudo_phase()`：将信道号编码为 `[0, π]` 的伪相位值，使下游 pipeline（如 correlator）能复用期望相位数据的算法

## 3. 具体技术实现

### 3.1 `BssidId` — MAC 地址值对象

```rust
#[derive(Clone, Copy, Hash, Eq, PartialEq, Ord, PartialOrd)]
pub struct BssidId(pub [u8; 6]);
```

- **构造**：`from_bytes(&[u8])` 使用 `TryInto` 将切片转换为定长数组，失败时返回 `WifiScanError::InvalidMac`
- **解析**：`parse(&str)` 解析 `aa:bb:cc:dd:ee:ff` 格式的冒号分隔十六进制字符串，失败时返回 `WifiScanError::MacParseFailed`
- **显示**：`Display` 实现输出小写十六进制冒号格式；`Debug` 包装为 `BssidId(aa:bb:cc:...)`

### 3.2 `BandType` — 频段枚举

```rust
pub enum BandType {
    Band2_4GHz,  // channels 1-14
    Band5GHz,    // channels 32-177
    Band6GHz,    // everything else (Wi-Fi 6E/7)
}
```

- `from_channel(u8)` 使用范围匹配实现快速频段推断
- 默认情况下 6GHz 是 fallback，这意味着非法信道号会被归类为 6GHz（潜在风险，见第 6 节）

### 3.3 `RadioType` — 无线标准枚举

```rust
pub enum RadioType { N, Ac, Ax, Be }
```

- `from_netsh_str()` 使用多条件字符串匹配，支持多种输入变体：
  - `"802.11ax"` / `"ax"` / `"wi-fi 6"` → `Ax`
  - `"802.11be"` / `"be"` → `Be`
  - 大小写不敏感（`to_ascii_lowercase`）
- 匹配失败返回 `None`，由调用方决定如何处理

### 3.4 `BssidObservation` — 观测记录结构体

```rust
pub struct BssidObservation {
    pub bssid: BssidId,
    pub rssi_dbm: f64,
    pub signal_pct: f64,
    pub channel: u8,
    pub band: BandType,
    pub radio_type: RadioType,
    pub ssid: String,
    pub timestamp: Instant,
}
```

- 使用 `std::time::Instant` 而非 `SystemTime`，避免时区问题，专注于相对时间测量
- `rssi_dbm` 和 `signal_pct` 同时保留，适配不同平台 API（Windows 通常返回百分比，Linux/macOS 通常返回 dBm）

## 4. 关键代码路径与文件引用

### 本文件内部调用链

```
BssidId::parse() ──► from_str_radix() ──► WifiScanError::MacParseFailed
BssidId::from_bytes() ──► try_into() ──► WifiScanError::InvalidMac
BssidObservation::rssi_to_amplitude() ──► 10.0_f64.powf()
BssidObservation::pseudo_phase() ──► (channel / 48.0) * PI
```

### 跨文件依赖（被调用方）

| 调用方文件 | 使用的类型/方法 |
|-----------|----------------|
| `domain/registry.rs` | `BssidId`（HashMap 键）、`BssidObservation`（`update()` 输入）、`rssi_to_amplitude()`、`BandType::from_channel()` |
| `domain/frame.rs` | `BssidObservation::rssi_to_amplitude()`（通过 registry 间接使用） |
| `domain/result.rs` | 无直接依赖（result 是 pipeline 输出） |
| `adapter/netsh_scanner.rs` | `BssidId::parse()`、`BssidObservation` 构造、`RadioType::from_netsh_str()`、`BandType::from_channel()`、`pct_to_dbm()` |
| `port/scan_port.rs` | `BssidObservation`（`scan()` 返回类型） |
| `pipeline/orchestrator.rs` | 通过 `MultiApFrame` 间接使用 amplitude/phase 数据 |

### 依赖的外部类型

- `crate::error::WifiScanError` — MAC 解析失败的错误类型
- `serde`（可选 feature）— `BandType` 和 `RadioType` 支持序列化

## 5. 依赖与外部交互

### Cargo.toml 依赖

```toml
[dependencies]
tracing.workspace = true
serde = { workspace = true, optional = true }
```

- `tracing`：用于日志记录（本模块未直接使用，但 crate 统一启用）
- `serde`：可选，启用 `serde` feature 时为 `BandType`/`RadioType` 添加 `Serialize/Deserialize`

### 与平台适配器的交互

`BssidObservation` 是 `WlanScanPort::scan()` 的返回类型，由以下适配器构造：

- **`NetshBssidScanner`**（Windows Tier 1）：解析 `netsh wlan show networks mode=bssid` 的文本输出，构造 `BssidObservation` 向量
- **`WlanApiScanner`**（Windows Tier 2）：异步扫描，同样产出 `Vec<BssidObservation>`
- **`MacosCoreWlanScanner`**（macOS）：CoreWLAN 封装
- **`LinuxIwScanner`**（Linux）：`iw dev <iface> scan` 解析

### 与 Pipeline 的交互

`BssidRegistry::to_multi_ap_frame()` 将 registry 中的观测数据转换为 `MultiApFrame`，其中：
- `amplitudes[i]` = `BssidObservation::rssi_to_amplitude(latest_rssi)`
- `phases[i]` = `(channel / 48.0) * PI`

## 6. 风险、边界与改进建议

### 6.1 风险

| 风险点 | 说明 | 严重程度 |
|--------|------|----------|
| `BandType::from_channel()` fallback | 非法信道号（如 0, 15-31）被归类为 `Band6GHz`，可能导致伪相位计算偏差 | 中 |
| `RadioType::from_netsh_str()` 模糊匹配 | `"be"` 子串匹配可能误触（如 `"best"` 会被匹配为 `Be`），虽然实际 netsh 输出不太可能包含此类字符串 | 低 |
| `pseudo_phase()` 的 48 除数 | 信道号最大为 177（5GHz），`177/48*PI ≈ 3.67 > PI`，实际会超出 `[0, PI]` 范围。代码注释声称 `[0, PI]`，但 5GHz 信道会超界 | **高** |
| `rssi_to_amplitude()` 的 -100 dBm 基准 | 当 RSSI < -100 dBm 时，幅度 < 1.0，公式仍然有效，但物理意义模糊 | 低 |

### 6.2 边界条件

- `BssidId::from_bytes(&[])` → `WifiScanError::InvalidMac { len: 0 }`
- `BssidId::parse("")` → `MacParseFailed`（parts.len() = 1 ≠ 6）
- `BssidId::parse("zz:bb:cc:dd:ee:ff")` → `MacParseFailed`（无效十六进制）
- `BssidObservation::pct_to_dbm(0.0)` → `-100.0` dBm
- `BssidObservation::pct_to_dbm(100.0)` → `-50.0` dBm
- `BssidObservation::rssi_to_amplitude(-100.0)` → `1.0`
- `BssidObservation::rssi_to_amplitude(-80.0)` → `10.0`

### 6.3 改进建议

1. **修正 `pseudo_phase()` 的范围问题**：当前实现 `(channel / 48.0) * PI` 对 5GHz 信道（36-177）会产生超出 π 的值。建议将除数改为 200 或根据实际频段使用不同除数：
   ```rust
   pub fn pseudo_phase(&self) -> f64 {
       match self.band {
           BandType::Band2_4GHz => (self.channel as f64 / 14.0) * std::f64::consts::PI,
           BandType::Band5GHz => ((self.channel - 32) as f64 / 145.0) * std::f64::consts::PI,
           BandType::Band6GHz => ((self.channel as f64) / 255.0) * std::f64::consts::PI,
       }
   }
   ```

2. **增强 `BandType::from_channel()` 的健壮性**：考虑返回 `Option<BandType>` 而非默认 fallback，让调用方显式处理非法信道号。

3. **`RadioType::from_netsh_str()` 精确匹配**：当前使用 `contains("be")` 等子串匹配，建议改为前缀匹配或正则表达式，避免误匹配。

4. **添加 `BssidId` 的随机生成方法**：测试代码中频繁使用 `[0x01; 6]` 等硬编码 MAC，建议添加 `BssidId::random()` 或 `BssidId::from_octets()` 辅助构造器。

5. **考虑将 `signal_pct` 设为 `Option<f64>`**：并非所有平台都返回百分比，用 `Option` 可以更准确地表达数据缺失。
