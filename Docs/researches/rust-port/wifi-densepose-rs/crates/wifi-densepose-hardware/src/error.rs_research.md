# error.rs 深度研究文档

## 场景与职责

`error.rs` 定义 WiFi-DensePose 硬件解析模块的统一错误类型系统。作为整个硬件 crate 的错误处理基石，它提供结构化、可诊断的错误信息，支持从字节级解析失败到协议级违规的各种错误场景。

### 核心定位
- **错误契约**: 为所有硬件解析器提供统一的错误接口
- **可诊断性**: 丰富的错误上下文（偏移量、期望值、实际值）
- **类型安全**: 使用 `thiserror` 派生宏实现标准错误 trait

---

## 功能点目的

### 1. ParseError 枚举
定义 CSI 数据解析过程中可能遇到的所有错误类型：

| 错误变体 | 用途 |
|---------|------|
| `InsufficientData` | 缓冲区字节不足，无法完成解析 |
| `InvalidMagic` | 帧头魔数不匹配（协议识别失败）|
| `InvalidSubcarrierCount` | 子载波数量超出物理限制 |
| `IqLengthMismatch` | I/Q 数据长度与预期不符 |
| `InvalidRssi` | RSSI 值超出有效范围 (-100..0 dBm) |
| `InvalidAntennaCount` | 天线数量无效（ESP32 要求 1-4）|
| `ByteError` | 通用字节级解析错误 |

---

## 具体技术实现

### 错误类型定义

```rust
#[derive(Debug, Error)]
pub enum ParseError {
    #[error("Insufficient data: need {needed} bytes, got {got}")]
    InsufficientData { needed: usize, got: usize },

    #[error("Invalid magic: expected {expected:#06x}, got {got:#06x}")]
    InvalidMagic { expected: u32, got: u32 },

    #[error("Invalid subcarrier count: {count} (max {max})")]
    InvalidSubcarrierCount { count: usize, max: usize },

    #[error("I/Q data length mismatch: expected {expected}, got {got}")]
    IqLengthMismatch { expected: usize, got: usize },

    #[error("Invalid RSSI value: {value} dBm (expected -100..0)")]
    InvalidRssi { value: i32 },

    #[error("Invalid antenna count: {count} (expected 1-4)")]
    InvalidAntennaCount { count: u8 },

    #[error("Parse error at offset {offset}: {message}")]
    ByteError { offset: usize, message: String },
}
```

### 技术特性

1. **thiserror 派生**
   - 自动实现 `std::error::Error` trait
   - 自动实现 `Display` trait（使用 `#[error("...")]` 格式字符串）
   - 自动实现 `From` 转换（如需要）

2. **结构化错误信息**
   - 每个变体携带相关上下文数据
   - 支持格式化输出（十六进制、十进制）

3. **错误消息模板**
   - `{expected:#06x}`: 带 0x 前缀的 6 位十六进制
   - `{needed}`/`{got}`: 字节数量对比

---

## 关键代码路径与文件引用

### 当前文件内路径
- **行 1-3**: 模块文档和依赖导入
- **行 6-54**: `ParseError` 枚举完整定义

### 上游依赖（输入）
- 无（基础类型定义）

### 下游消费（输出）
| 文件 | 使用场景 |
|------|---------|
| `esp32_parser.rs` | 所有解析错误的返回类型 |
| `lib.rs` | 公开导出: `pub use error::ParseError` |

### 使用示例（来自 esp32_parser.rs）
```rust
// 数据不足检查
if data.len() < HEADER_SIZE {
    return Err(ParseError::InsufficientData {
        needed: HEADER_SIZE,
        got: data.len(),
    });
}

// 魔数验证
if magic != ESP32_CSI_MAGIC {
    return Err(ParseError::InvalidMagic {
        expected: ESP32_CSI_MAGIC,
        got: magic,
    });
}

// 天线数量验证
if n_antennas == 0 || n_antennas > MAX_ANTENNAS {
    return Err(ParseError::InvalidAntennaCount { count: n_antennas });
}
```

---

## 依赖与外部交互

### 外部 crate 依赖
| Crate | 用途 |
|-------|------|
| `thiserror` | 派生 `Error` trait 和 `Display` 实现 |

### 无其他依赖
- 纯错误类型定义，无标准库以外的依赖
- 无运行时开销（零成本抽象）

---

## 风险、边界与改进建议

### 已知风险

1. **错误恢复粒度**
   - 当前设计每个错误是独立的，缺乏错误链（`source()` 嵌套）
   - 复杂解析场景难以追踪错误根源

2. **RSSI 范围硬编码**
   - `InvalidRssi` 注释说明期望范围 -100..0 dBm，但这是假设值
   - 不同硬件可能有不同有效范围

3. **ESP32 特定限制**
   - `InvalidAntennaCount` 错误消息硬编码 "1-4"，这是 ESP32 特定限制
   - 其他硬件（如 Intel 5300）可能支持不同范围

### 边界条件

| 场景 | 当前行为 |
|------|---------|
| needed=0, got=0 | 理论上可能，但业务逻辑应避免 |
| count=0 天线 | 被 `InvalidAntennaCount` 捕获 |
| count=255 天线 | 被 `InvalidAntennaCount` 捕获 |
| RSSI = -127 | 通过（在 -100..0 范围外会触发错误）|

### 改进建议

1. **添加错误链支持**
   ```rust
   #[error("Parse error at offset {offset}: {message}")]
   ByteError {
       offset: usize,
       message: String,
       #[source]  // 支持错误链
       source: Option<Box<dyn std::error::Error>>,
   },
   ```

2. **硬件特定错误分离**
   ```rust
   pub enum ParseError {
       // 通用错误
       InsufficientData { ... },
       InvalidMagic { ... },
       
       // 硬件特定错误
       Esp32(Esp32Error),
       Intel5300(Intel5300Error),
   }
   ```

3. **添加错误分类方法**
   ```rust
   impl ParseError {
       /// 判断错误是否可恢复（可尝试跳过并继续解析）
       pub fn is_recoverable(&self) -> bool {
           matches!(self, ParseError::InvalidMagic { .. })
       }
       
       /// 判断错误是否表示数据损坏
       pub fn is_corruption(&self) -> bool {
           matches!(self, ParseError::IqLengthMismatch { .. })
       }
   }
   ```

4. **RSSI 范围配置化**
   ```rust
   #[error("Invalid RSSI value: {value} dBm (expected {min}..{max})")]
   InvalidRssi {
       value: i32,
       min: i32,
       max: i32,
   },
   ```

5. **添加错误代码**
   ```rust
   impl ParseError {
       pub fn error_code(&self) -> &'static str {
           match self {
               ParseError::InsufficientData { .. } => "E001",
               ParseError::InvalidMagic { .. } => "E002",
               // ...
           }
       }
   }
   ```

### 架构契合度
- ✅ 使用标准错误处理模式（thiserror）
- ✅ 丰富的错误上下文信息
- ✅ 零运行时开销
- ⚠️ 建议增加硬件抽象，避免 ESP32 特定硬编码
- ⚠️ 建议添加错误分类方法支持恢复策略
