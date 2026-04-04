# firmware.rs 研究文档

## 场景与职责

`firmware.rs` 是 WiFi DensePose Desktop 应用的**固件域模型层**，负责定义固件管理和更新相关的数据结构。该模块的核心职责包括：

1. **固件元数据**：定义固件二进制文件的元数据结构
2. **烧录会话跟踪**：管理串口烧录（Flash）会话的生命周期和状态
3. **OTA 更新管理**：支持 Over-The-Air 固件更新的会话跟踪
4. **批量 OTA 策略**：定义多节点批量更新的策略和协调

该模块是固件管理功能的**状态模型层**，为 UI 提供进度跟踪和状态显示的数据结构。

## 功能点目的

### 1. FirmwareBinary - 固件元数据

定义固件二进制文件的基本信息：

| 字段 | 类型 | 用途 |
|------|------|------|
| `path` | `String` | 固件文件路径 |
| `size_bytes` | `u64` | 文件大小（字节） |
| `version` | `Option<String>` | 固件版本号 |
| `chip_type` | `Option<String>` | 目标芯片类型（esp32/esp32s3 等） |

### 2. FlashPhase - 串口烧录阶段

定义串口烧录的生命周期阶段（小写序列化）：

```rust
pub enum FlashPhase {
    Connecting,  // 连接设备
    Erasing,     // 擦除闪存
    Writing,     // 写入固件
    Verifying,   // 验证数据
    Completed,   // 完成
    Failed,      // 失败
}
```

### 3. FlashSession - 烧录会话

跟踪单个串口烧录会话的完整状态：

| 字段 | 类型 | 用途 |
|------|------|------|
| `id` | `String` | 会话唯一标识 |
| `port` | `String` | 串口路径 |
| `firmware` | `FirmwareBinary` | 固件信息 |
| `phase` | `FlashPhase` | 当前阶段 |
| `bytes_written` | `u64` | 已写入字节 |
| `bytes_total` | `u64` | 总字节数 |

### 4. OtaPhase - OTA 更新阶段

定义 OTA 更新的生命周期阶段（小写序列化）：

```rust
pub enum OtaPhase {
    Uploading,   // 上传固件
    Rebooting,   // 设备重启
    Verifying,   // 验证新版本
    Completed,   // 完成
    Failed,      // 失败
}
```

### 5. OtaSession - OTA 会话

跟踪单个节点的 OTA 更新会话：

| 字段 | 类型 | 用途 |
|------|------|------|
| `id` | `String` | 会话唯一标识 |
| `target_ip` | `String` | 目标节点 IP |
| `target_mac` | `Option<String>` | 目标节点 MAC（可选） |
| `firmware` | `FirmwareBinary` | 固件信息 |
| `phase` | `OtaPhase` | 当前阶段 |
| `bytes_uploaded` | `u64` | 已上传字节 |
| `bytes_total` | `u64` | 总字节数 |

### 6. OtaStrategy - 批量更新策略

定义多节点批量 OTA 的策略：

```rust
pub enum OtaStrategy {
    Sequential,  // 顺序更新（一次一个节点）
    TdmSafe,     // TDM 安全更新（考虑时隙）
    Parallel,    // 并行更新（同时多个节点）
}
```

### 7. BatchOtaSession - 批量 OTA 会话

协调多节点批量更新的聚合状态：

| 字段 | 类型 | 用途 |
|------|------|------|
| `id` | `String` | 批次会话标识 |
| `firmware` | `FirmwareBinary` | 统一固件 |
| `strategy` | `OtaStrategy` | 更新策略 |
| `max_concurrent` | `usize` | 最大并发数 |
| `node_count` | `usize` | 总节点数 |
| `completed` | `usize` | 已完成数 |
| `failed` | `usize` | 失败数 |

## 具体技术实现

### 数据结构定义

```rust
// 固件元数据
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct FirmwareBinary {
    pub path: String,
    pub size_bytes: u64,
    pub version: Option<String>,
    pub chip_type: Option<String>,
}

// 烧录阶段枚举（小写序列化）
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum FlashPhase {
    Connecting, Erasing, Writing, Verifying, Completed, Failed,
}

// 烧录会话
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct FlashSession {
    pub id: String,
    pub port: String,
    pub firmware: FirmwareBinary,
    pub phase: FlashPhase,
    pub bytes_written: u64,
    pub bytes_total: u64,
}

// OTA 阶段枚举（小写序列化）
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum OtaPhase {
    Uploading, Rebooting, Verifying, Completed, Failed,
}

// OTA 会话
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct OtaSession {
    pub id: String,
    pub target_ip: String,
    pub target_mac: Option<String>,
    pub firmware: FirmwareBinary,
    pub phase: OtaPhase,
    pub bytes_uploaded: u64,
    pub bytes_total: u64,
}

// 批量 OTA 策略
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum OtaStrategy {
    Sequential, TdmSafe, Parallel,
}

// 批量 OTA 会话
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct BatchOtaSession {
    pub id: String,
    pub firmware: FirmwareBinary,
    pub strategy: OtaStrategy,
    pub max_concurrent: usize,
    pub node_count: usize,
    pub completed: usize,
    pub failed: usize,
}
```

### 序列化格式

所有枚举使用 `#[serde(rename_all = "lowercase")]` 确保 JSON 输出为小写字符串：

```json
{
  "phase": "uploading",  // 而非 "Uploading"
  "strategy": "parallel" // 而非 "Parallel"
}
```

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/domain/firmware.rs`

### 调用方（使用者）

该模块主要作为**数据模型**被其他模块使用，实际使用模式：

| 文件 | 使用方式 |
|------|----------|
| `src/commands/flash.rs` | 使用 `FlashProgress` 结构体（本地定义，非本模块） |
| `src/commands/ota.rs` | 使用 `OtaResult`, `OtaProgress` 结构体（本地定义） |
| `src/state.rs` | `FlashState`, `OtaState` 使用类似的结构 |

**注意**：当前代码中 `firmware.rs` 定义的结构体**未被直接引用**，各命令模块使用本地定义的结构体。这可能是代码演进中的不一致。

### 模块入口
- `src/domain/mod.rs`：`pub mod firmware;`

### 库入口
- `src/lib.rs`：通过 `pub mod domain;` 暴露

## 依赖与外部交互

### 外部依赖
| Crate | 用途 |
|-------|------|
| `serde` | 序列化/反序列化支持 |

### 与命令模块的关系

```
┌─────────────────┐     ┌─────────────────┐
│  firmware.rs    │────▶│  flash.rs       │
│  (数据模型)      │     │  (FlashProgress) │
└─────────────────┘     └─────────────────┘
         │
         └──────────────▶│  ota.rs         │
                        │  (OtaProgress)   │
                        └─────────────────┘
```

当前存在**模型重复定义**问题：
- `firmware.rs` 定义了 `FlashSession`/`OtaSession`
- `flash.rs` 使用本地 `FlashProgress`
- `ota.rs` 使用本地 `OtaProgress`

建议统一使用 `firmware.rs` 中定义的模型。

## 风险、边界与改进建议

### 当前风险

1. **模型未使用**
   - `firmware.rs` 中定义的结构体未被实际代码引用
   - 各命令模块重复定义类似结构
   - 风险：数据模型不一致，维护困难

2. **ID 生成未定义**
   - `id` 字段为 `String` 类型，但没有定义生成逻辑
   - 建议：实现 `new()` 方法或使用 UUID

3. **进度计算缺失**
   - 包含 `bytes_written`/`bytes_total` 但未提供进度计算方法
   - 建议：添加 `progress_pct()` 方法

4. **TdmSafe 策略未实现**
   - `OtaStrategy::TdmSafe` 在 `ota.rs` 中未实际使用
   - 仅支持 `sequential` 和 `parallel`

### 边界情况

| 场景 | 当前行为 |
|------|----------|
| `bytes_written > bytes_total` | 无检查，可能导致进度 > 100% |
| `node_count = 0` | 批量会话无意义，但未阻止 |
| `max_concurrent = 0` | 并行策略可能死锁 |
| 序列化未知阶段值 | serde 反序列化失败 |

### 改进建议

1. **统一数据模型**：
   ```rust
   // 在 flash.rs 中使用
   use crate::domain::firmware::{FlashSession, FlashPhase};
   
   // 在 ota.rs 中使用
   use crate::domain::firmware::{OtaSession, OtaPhase, OtaStrategy};
   ```

2. **增加实用方法**：
   ```rust
   impl FlashSession {
       pub fn progress_pct(&self) -> f32 {
           if self.bytes_total == 0 { 0.0 }
           else { (self.bytes_written as f32 / self.bytes_total as f32) * 100.0 }
       }
       
       pub fn is_complete(&self) -> bool {
           matches!(self.phase, FlashPhase::Completed | FlashPhase::Failed)
       }
   }
   ```

3. **ID 生成**：
   ```rust
   use uuid::Uuid;
   
   impl FlashSession {
       pub fn new(port: String, firmware: FirmwareBinary) -> Self {
           Self {
               id: Uuid::new_v4().to_string(),
               port,
               firmware,
               phase: FlashPhase::Connecting,
               bytes_written: 0,
               bytes_total: firmware.size_bytes,
           }
       }
   }
   ```

4. **验证方法**：
   ```rust
   impl BatchOtaSession {
       pub fn validate(&self) -> Result<(), String> {
           if self.node_count == 0 {
               return Err("Node count cannot be zero".into());
           }
           if self.max_concurrent == 0 {
               return Err("Max concurrent must be at least 1".into());
           }
           Ok(())
       }
   }
   ```

5. **实现 TdmSafe 策略**：
   ```rust
   // 在 ota.rs 中增加 TdmSafe 实现
   "tdm_safe" => {
       // 按 TDM 时隙分组，避免同时更新相同时隙的节点
       // 需要访问 node 的 tdm_slot 信息
   }
   ```

### 测试覆盖

当前 `firmware.rs` 无单元测试。建议增加：
- 序列化/反序列化测试
- 阶段转换测试
- 进度计算测试
