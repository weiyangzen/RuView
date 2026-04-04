# error.rs 深度研究文档

## 场景与职责

`error.rs` 是 `wifi-densepose-wifiscan` crate 的错误类型定义模块，负责为整个 WiFi 扫描域层提供统一的错误处理机制。该模块遵循 Rust 错误处理最佳实践，实现了 `std::error::Error` trait，并与 crate 的其他模块（如 domain、adapter、port）紧密协作，为 WiFi 扫描过程中可能出现的各类故障提供语义化的错误表达。

在 WiFi DensePose 系统的架构中，该 crate 属于 **BSSID Acquisition 有界上下文**（ADR-022），错误类型的设计直接反映了该域的核心概念：MAC 地址处理、BSSID 扫描、信号强度测量、子载波映射等。

## 功能点目的

### 1. 错误类型枚举 (`WifiScanError`)

定义了 10 种具体的错误变体，覆盖 WiFi 扫描生命周期的各个阶段：

| 错误变体 | 用途 | 触发场景 |
|---------|------|---------|
| `InvalidMac` | MAC 地址字节长度无效 | `BssidId::from_bytes()` 收到非 6 字节输入 |
| `MacParseFailed` | MAC 地址字符串解析失败 | `BssidId::parse()` 无法解析冒号分隔的十六进制字符串 |
| `ScanFailed` | 扫描后端返回错误 | 子进程执行失败、WLAN API 调用失败 |
| `InsufficientBssids` | 多 AP 模式 BSSID 数量不足 | 可见 AP 数量低于 `min_bssids` 配置阈值 |
| `BssidNotFound` | 注册表中未找到指定 BSSID | 查询不存在的 BSSID 条目 |
| `SubcarrierMapFull` | 子载波映射已满 | 超过 `max_bssids` 容量限制（默认 32） |
| `RssiOutOfRange` | RSSI 值超出预期范围 | 信号强度不在 [-120, 0] dBm 范围内 |
| `Unsupported` | 操作不受适配器支持 | 平台特定功能在不适用的系统上被调用 |
| `ProcessError` | 扫描子进程执行失败 | `netsh` 命令无法启动或返回非零退出码 |
| `ParseError` | 扫描输出解析失败 | 无法解析 `netsh` 或 `iw` 命令的输出文本 |

### 2. 错误显示格式化 (`Display` trait)

为每种错误变体提供人类可读的格式化输出，包含关键上下文信息：
- MAC 地址以 `aa:bb:cc:dd:ee:ff` 格式显示
- RSSI 范围提示包含具体数值和预期范围
- BSSID 不足错误同时显示观察值和所需值

### 3. 标准错误 trait 实现

实现 `std::error::Error` trait，使错误类型能够与 Rust 生态系统中的错误处理工具（如 `anyhow`、`thiserror`、 `?` 运算符）无缝集成。

## 具体技术实现

### 数据结构

```rust
#[derive(Debug, Clone)]
pub enum WifiScanError {
    InvalidMac { len: usize },
    MacParseFailed { input: String },
    ScanFailed { reason: String },
    InsufficientBssids { observed: usize, required: usize },
    BssidNotFound { bssid: [u8; 6] },
    SubcarrierMapFull { max: usize },
    RssiOutOfRange { value: f64 },
    Unsupported(String),
    ProcessError(String),
    ParseError(String),
}
```

**设计决策说明：**
- 使用 `#[derive(Debug, Clone)]` 确保错误可被克隆和调试打印
- 不使用 `thiserror` 等派生宏，保持零依赖（除标准库外）
- 变体命名遵循领域术语（BSSID、RSSI、Subcarrier 等）

### 关键代码路径

**错误构造示例（MAC 解析）：**
```rust
// domain/bssid.rs:38-53
pub fn parse(s: &str) -> Result<Self, WifiScanError> {
    let parts: Vec<&str> = s.split(':').collect();
    if parts.len() != 6 {
        return Err(WifiScanError::MacParseFailed {
            input: s.to_owned(),
        });
    }
    // ...
}
```

**错误构造示例（字节转换）：**
```rust
// domain/bssid.rs:29-34
pub fn from_bytes(bytes: &[u8]) -> Result<Self, WifiScanError> {
    let arr: [u8; 6] = bytes
        .try_into()
        .map_err(|_| WifiScanError::InvalidMac { len: bytes.len() })?;
    Ok(Self(arr))
}
```

**错误传播示例（扫描适配器）：**
```rust
// adapter/netsh_scanner.rs:50-59
let output = Command::new("netsh")
    .args(["wlan", "show", "networks", "mode=bssid"])
    .output()
    .map_err(|e| WifiScanError::ProcessError(format!("failed to run netsh: {e}")))?;

if !output.status.success() {
    let stderr = String::from_utf8_lossy(&output.stderr);
    return Err(WifiScanError::ScanFailed {
        reason: format!("netsh exited with {}: {}", output.status, stderr.trim()),
    });
}
```

### 格式化实现细节

`Display` 实现采用 `match` 表达式为每种变体提供专门的消息模板：

```rust
impl fmt::Display for WifiScanError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Self::InvalidMac { len } => {
                write!(f, "invalid MAC address: expected 6 bytes, got {len}")
            }
            Self::MacParseFailed { input } => {
                write!(f, "failed to parse MAC address from '{input}': expected aa:bb:cc:dd:ee:ff")
            }
            // ... 其他变体
        }
    }
}
```

## 关键代码路径与文件引用

### 错误产生位置

| 文件路径 | 函数/方法 | 可能产生的错误类型 |
|---------|----------|------------------|
| `domain/bssid.rs:29-34` | `BssidId::from_bytes()` | `InvalidMac` |
| `domain/bssid.rs:38-53` | `BssidId::parse()` | `MacParseFailed` |
| `adapter/netsh_scanner.rs:50-64` | `NetshBssidScanner::scan_sync()` | `ProcessError`, `ScanFailed` |
| `adapter/wlanapi_scanner.rs:190-221` | `WlanApiScanner::scan_async()` | `ScanFailed` |
| `domain/registry.rs:261-270` | `BssidRegistry::update()` | `SubcarrierMapFull`（隐式处理） |
| `domain/frame.rs:67-69` | `MultiApFrame::is_sufficient()` | `InsufficientBssids`（由调用方产生） |

### 错误消费位置

| 文件路径 | 消费方式 | 用途 |
|---------|---------|------|
| `port/scan_port.rs:13-16` | 作为 trait 方法返回类型 | `WlanScanPort` 端口抽象 |
| `adapter/netsh_scanner.rs` | `Result` 传播 | 扫描结果处理 |
| `adapter/wlanapi_scanner.rs` | `Result` 传播与转换 | 异步扫描包装 |

## 依赖与外部交互

### 内部依赖

- **domain/bssid.rs**: 使用 `WifiScanError` 作为 `BssidId` 构造函数的返回类型
- **port/scan_port.rs**: 将 `WifiScanError` 定义为 `WlanScanPort` trait 的错误类型
- **adapter/**: 所有适配器实现都使用该错误类型向上传播错误

### 外部依赖

- **标准库**: `std::fmt` (Display trait), `std::error::Error`
- **无第三方依赖**: 故意保持轻量，避免引入 `thiserror` 或 `anyhow` 等库

### 跨 crate 边界

错误类型通过 crate 的公共 API 暴露：
```rust
// lib.rs:38
pub use error::WifiScanError;
```

下游使用者（如 pipeline、orchestrator）可以通过 `wifi_densepose_wifiscan::WifiScanError` 引用该类型。

## 风险、边界与改进建议

### 当前风险

1. **错误信息缺乏结构化**: 所有变体都使用 `String` 承载详细信息，不利于程序化错误处理
   - 建议：考虑为常见错误场景添加结构化字段（如 `ScanFailed { exit_code: i32, stderr: String }`）

2. **RSSI 范围硬编码**: `RssiOutOfRange` 的格式化消息中硬编码了 `[-120, 0]` 范围
   - 位置：`error.rs:97`
   - 风险：如果业务逻辑改变范围阈值，消息与实际检查可能不一致

3. **缺乏错误链支持**: 未实现 `source()` 方法返回底层错误
   - 影响：使用 `anyhow` 等库时无法获得完整的错误链

### 边界条件

1. **MAC 地址显示**: `BssidNotFound` 错误使用 `{:02x}` 格式化，确保单字节十六进制始终两位
2. **空字符串处理**: `MacParseFailed` 可以处理空字符串输入（`input: ""`）
3. **Unicode 安全**: 所有 `String` 字段都使用 `to_owned()` 而非 `to_string()`，避免不必要的转换

### 改进建议

1. **添加错误分类方法**:
```rust
impl WifiScanError {
    /// 判断错误是否是暂时性的（可以重试）
    pub fn is_transient(&self) -> bool {
        matches!(self, Self::ScanFailed { .. } | Self::ProcessError(..))
    }
    
    /// 判断错误是否与配置相关
    pub fn is_configuration_error(&self) -> bool {
        matches!(self, Self::Unsupported(..))
    }
}
```

2. **使用 `thiserror` 简化维护**:
   - 当前手动实现 `Display` 和 `Error` 在添加新变体时容易出错
   - 如果 crate 后续引入更多依赖，可考虑使用 `thiserror` 减少样板代码

3. **添加错误代码枚举**:
   - 为每种错误分配唯一错误代码，便于日志分析和监控告警
   - 例如：`E1001` (InvalidMac), `E1002` (MacParseFailed) 等

4. **国际化准备**:
   - 当前错误消息均为英文硬编码
   - 可考虑使用 `fluent` 或类似框架支持多语言（如果产品需要）

### 测试覆盖

当前错误类型的测试通过 `domain/bssid.rs` 中的单元测试间接覆盖：
- `bssid_id_parse_errors`: 测试 `MacParseFailed` 场景
- `bssid_id_from_bytes`: 测试 `InvalidMac` 场景

建议添加专门的错误类型测试模块，验证所有变体的 `Display` 输出格式。
