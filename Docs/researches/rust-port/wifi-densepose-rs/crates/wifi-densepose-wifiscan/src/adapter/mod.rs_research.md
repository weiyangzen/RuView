# Adapter 模块研究文档

## 文件信息
- **源文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src/adapter/mod.rs`
- **文件大小**: 1,056 bytes
- **所属模块**: `wifi-densepose-wifiscan` crate - adapter 模块根
- **模块类型**: 平台适配器聚合与条件导出

---

## 1. 场景与职责

### 1.1 定位与目标
`adapter/mod.rs` 是 WiFi DensePose 项目中 BSSID Acquisition 有界上下文的**适配器层入口模块**。它负责：
1. 聚合所有平台特定的 WiFi 扫描适配器实现
2. 根据编译目标平台条件编译相应模块
3. 统一导出公共接口，提供一致的使用体验

### 1.2 核心职责
1. **模块聚合**: 声明所有平台适配器子模块
2. **条件编译**: 使用 `#[cfg(target_os = ...)]` 控制平台特定代码
3. **接口统一**: 导出统一的公共类型和函数
4. **架构隔离**: 隔离平台细节，向域层提供统一抽象

### 1.3 架构角色
在六边形架构中，本模块是**适配器层的门面(Facade)**：
- **内侧**: 面向域层，遵循 `WlanScanPort` 端口契约
- **外侧**: 面向平台特定实现（Windows netsh/wlanapi、macOS CoreWLAN、Linux iw）
- **作用**: 平台无关代码与平台相关代码的边界

---

## 2. 功能点目的

### 2.1 平台适配器矩阵

| 平台 | 适配器 | 实现文件 | 技术方案 | 等级 |
|------|--------|----------|----------|------|
| Windows | `NetshBssidScanner` | `netsh_scanner.rs` | netsh 子进程解析 | Tier 1 |
| Windows | `WlanApiScanner` | `wlanapi_scanner.rs` | 包装 Tier 1 + 指标 | Tier 2 |
| macOS | `MacosCoreWlanScanner` | `macos_scanner.rs` | CoreWLAN Swift 桥接 | Tier 1 |
| Linux | `LinuxIwScanner` | `linux_scanner.rs` | iw 子进程解析 | Tier 1 |

### 2.2 条件编译策略

```rust
// Windows 适配器（始终编译，因为 host 通常是 Windows）
pub(crate) mod netsh_scanner;
pub mod wlanapi_scanner;

// macOS 适配器（仅 macOS）
#[cfg(target_os = "macos")]
pub mod macos_scanner;

// Linux 适配器（仅 Linux）
#[cfg(target_os = "linux")]
pub mod linux_scanner;
```

### 2.3 统一导出接口

所有平台适配器导出统一的公共接口：

```rust
// Windows (始终导出)
pub use netsh_scanner::NetshBssidScanner;
pub use netsh_scanner::parse_netsh_output;
pub use wlanapi_scanner::WlanApiScanner;

// macOS (条件导出)
#[cfg(target_os = "macos")]
pub use macos_scanner::MacosCoreWlanScanner;
#[cfg(target_os = "macos")]
pub use macos_scanner::parse_macos_scan_output;

// Linux (条件导出)
#[cfg(target_os = "linux")]
pub use linux_scanner::LinuxIwScanner;
#[cfg(target_os = "linux")]
pub use linux_scanner::parse_iw_scan_output;
```

---

## 3. 具体技术实现

### 3.1 模块声明结构

```rust
//! Adapter implementations for the [`WlanScanPort`] port.
//!
//! Each adapter targets a specific platform scanning mechanism:
//! - [`NetshBssidScanner`]: Tier 1 -- parses `netsh wlan show networks mode=bssid` (Windows).
//! - [`WlanApiScanner`]: Tier 2 -- async wrapper with metrics and future native FFI path (Windows).
//! - [`MacosCoreWlanScanner`]: CoreWLAN via Swift helper binary (macOS, ADR-025).
//! - [`LinuxIwScanner`]: parses `iw dev <iface> scan` output (Linux).
```

### 3.2 条件编译详解

#### 3.2.1 Windows 适配器
```rust
// 始终编译（假设开发/构建环境为 Windows）
pub(crate) mod netsh_scanner;  // crate 内部可见
pub mod wlanapi_scanner;       // 公共可见
```

**设计决策**:
- `netsh_scanner` 为 `pub(crate)`: 直接使用者应通过 `WlanApiScanner` (Tier 2)
- `wlanapi_scanner` 为 `pub`: Tier 2 是推荐的公共接口

#### 3.2.2 macOS 适配器
```rust
#[cfg(target_os = "macos")]
pub mod macos_scanner;
```

**条件编译**: 仅在 `target_os = "macos"` 时编译

#### 3.2.3 Linux 适配器
```rust
#[cfg(target_os = "linux")]
pub mod linux_scanner;
```

**条件编译**: 仅在 `target_os = "linux"` 时编译

### 3.3 导出层级设计

```
使用者代码
    │
    ├──> WlanApiScanner (推荐，Windows)
    │
    ├──> MacosCoreWlanScanner (macOS)
    │
    ├──> LinuxIwScanner (Linux)
    │
    └──> NetshBssidScanner (直接访问，不推荐)
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块层次结构

```
crates/wifi-densepose-wifiscan/src/
├── lib.rs
│     └── pub mod adapter
│
└── adapter/
      ├── mod.rs (本文件)
      ├── netsh_scanner.rs
      ├── wlanapi_scanner.rs
      ├── macos_scanner.rs (#[cfg(target_os = "macos")])
      └── linux_scanner.rs (#[cfg(target_os = "linux")])
```

### 4.2 依赖关系

```
adapter/mod.rs
  ├── adapter/netsh_scanner.rs
  ├── adapter/wlanapi_scanner.rs (依赖 netsh_scanner)
  ├── adapter/macos_scanner.rs (macOS only)
  └── adapter/linux_scanner.rs (Linux only)
```

### 4.3 跨平台使用路径

在 `lib.rs` 中的跨平台导出：

```rust
// Windows 导出
pub use adapter::NetshBssidScanner;
pub use adapter::parse_netsh_output;
pub use adapter::WlanApiScanner;

// macOS 导出
#[cfg(target_os = "macos")]
pub use adapter::MacosCoreWlanScanner;
#[cfg(target_os = "macos")]
pub use adapter::parse_macos_scan_output;

// Linux 导出
#[cfg(target_os = "linux")]
pub use adapter::LinuxIwScanner;
#[cfg(target_os = "linux")]
pub use adapter::parse_iw_scan_output;
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖项 | 路径 | 关系 |
|--------|------|------|
| `netsh_scanner` | `adapter/netsh_scanner.rs` | 子模块，crate 可见 |
| `wlanapi_scanner` | `adapter/wlanapi_scanner.rs` | 子模块，公共可见 |
| `macos_scanner` | `adapter/macos_scanner.rs` | 条件子模块 |
| `linux_scanner` | `adapter/linux_scanner.rs` | 条件子模块 |

### 5.2 外部交互

本模块本身不直接与外部系统交互，仅作为适配器层的门面。实际的外部交互由各子模块处理：

| 子模块 | 外部交互 |
|--------|----------|
| `netsh_scanner` | `netsh.exe wlan show networks mode=bssid` |
| `wlanapi_scanner` | 包装 netsh_scanner，未来可能调用 wlanapi.dll |
| `macos_scanner` | `mac_wifi` Swift 辅助程序 |
| `linux_scanner` | `iw dev <iface> scan` |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 平台检测局限 | 低 | 仅支持 Windows/macOS/Linux，不支持 BSD 等 |
| 条件编译复杂性 | 低 | 跨平台构建需要目标平台工具链 |
| 导出符号膨胀 | 低 | 解析函数被导出，可能非必要 |

### 6.2 边界情况

| 场景 | 处理方式 |
|------|----------|
| 非目标平台构建 | 条件编译排除，符号不可用 |
| 交叉编译 | 需要对应平台的 sysroot |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **统一接口 Trait**
   ```rust
   // 建议: 定义统一的 Scanner trait
   pub trait Scanner {
       fn scan(&self) -> Result<Vec<BssidObservation>, WifiScanError>;
   }
   
   // 各适配器实现 Scanner
   impl Scanner for NetshBssidScanner { ... }
   impl Scanner for MacosCoreWlanScanner { ... }
   impl Scanner for LinuxIwScanner { ... }
   ```

2. **平台检测宏**
   ```rust
   // 建议: 提供统一的平台检测宏
   #[macro_export]
   macro_rules! platform_scanner {
       () => {
           #[cfg(target_os = "windows")] { WlanApiScanner }
           #[cfg(target_os = "macos")] { MacosCoreWlanScanner }
           #[cfg(target_os = "linux")] { LinuxIwScanner }
       }
   }
   ```

#### 6.3.2 中优先级

3. **文档改进**
   - 添加各平台适配器的详细使用示例
   - 说明 Tier 1 vs Tier 2 的区别

4. **导出精简**
   - 考虑将解析函数设为 `pub(crate)`，减少公共 API 表面

#### 6.3.3 低优先级

5. **新平台支持**
   - 考虑添加 FreeBSD/OpenBSD 支持（使用 `ifconfig` 或 `wlan`）
   - 考虑添加 Android 支持（使用 Android WiFi API）

6. **动态适配器选择**
   ```rust
   // 建议: 运行时选择最佳适配器
   pub fn best_available_scanner() -> Result<Box<dyn Scanner>, WifiScanError> {
       // 尝试检测并返回最佳可用扫描器
   }
   ```

---

## 7. 相关文档与参考

- **ADR-022**: BSSID Acquisition bounded context 设计
- **ADR-025**: ORCA — macOS CoreWLAN WiFi Sensing
- **Rust 条件编译**: https://doc.rust-lang.org/reference/conditional-compilation.html
- **六边形架构**: https://alistair.cockburn.us/hexagonal-architecture/
