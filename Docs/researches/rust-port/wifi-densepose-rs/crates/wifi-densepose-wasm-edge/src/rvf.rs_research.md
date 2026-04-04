# rvf.rs 深度研究文档

## 1. 场景与职责

### 1.1 业务场景
`rvf.rs` 实现 **RVF (RuVector Format)** 容器格式，是 ESP32 C 解析器和 Rust 构建工具之间的二进制格式桥梁。RVF 格式用于打包 WASM 二进制模块及其元数据清单，支持在 ESP32 边缘设备上热加载和验证传感算法模块。

### 1.2 核心职责
- **格式定义**: 定义 RVF 文件的二进制布局结构和常量
- **容器打包**: 将 WASM 二进制与元数据清单打包成标准格式
- **完整性验证**: 通过 SHA-256 哈希确保 WASM 载荷完整性
- **签名支持**: 预留 Ed25519 签名字段用于模块认证
- **能力声明**: 通过 capability flags 声明模块需要的 Host API 功能

### 1.3 格式版本
- **当前版本**: RVF_FORMAT_VERSION = 1
- **Host API 版本**: RVF_HOST_API_V1 = 1
- **魔数**: `0x0146_5652` ("RVF\x01" 小端序)

---

## 2. 功能点目的

### 2.1 二进制布局

```
[Header: 32 bytes][Manifest: 96 bytes][WASM: N bytes][Signature: 0|64 bytes][TestVectors: M bytes]
```

**布局说明**：
- **Header (32B)**: 文件元数据（魔数、版本、长度等）
- **Manifest (96B)**: 模块描述信息（名称、能力、限制等）
- **WASM Payload**: 实际的 WASM 二进制代码
- **Signature (可选)**: Ed25519 签名（64字节）
- **Test Vectors (可选)**: 测试向量数据

### 2.2 能力标志（Capability Flags）

| 标志 | 值 | 说明 |
|------|-----|------|
| CAP_READ_PHASE | 1 << 0 | 读取子载波相位 |
| CAP_READ_AMPLITUDE | 1 << 1 | 读取子载波幅度 |
| CAP_READ_VARIANCE | 1 << 2 | 读取方差数据 |
| CAP_READ_VITALS | 1 << 3 | 读取生命体征（心率/呼吸）|
| CAP_READ_HISTORY | 1 << 4 | 读取历史相位数据 |
| CAP_EMIT_EVENTS | 1 << 5 | 发射事件到主机 |
| CAP_LOG | 1 << 6 | 日志输出 |
| CAP_ALL | 0x7F | 所有能力 |

### 2.3 头部标志（Header Flags）

| 标志 | 值 | 说明 |
|------|-----|------|
| FLAG_HAS_SIGNATURE | 1 << 0 | 文件包含签名 |
| FLAG_HAS_TEST_VECTORS | 1 << 1 | 文件包含测试向量 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 RVF Header（32字节）
```rust
#[repr(C, packed)]
pub struct RvfHeader {
    pub magic: u32,              // 魔数 0x0146_5652
    pub format_version: u16,     // 格式版本
    pub flags: u16,              // 头部标志
    pub manifest_len: u32,       // 清单长度（固定96）
    pub wasm_len: u32,           // WASM 载荷长度
    pub signature_len: u32,      // 签名长度（0或64）
    pub test_vectors_len: u32,   // 测试向量长度
    pub total_len: u32,          // 文件总长度
    pub reserved: u32,           // 保留字段
}
```

#### 3.1.2 RVF Manifest（96字节）
```rust
#[repr(C, packed)]
pub struct RvfManifest {
    pub module_name: [u8; 32],       // 模块名称（null填充）
    pub required_host_api: u16,      // 所需 Host API 版本
    pub capabilities: u32,           // 能力标志位图
    pub max_frame_us: u32,           // 最大帧处理时间（微秒）
    pub max_events_per_sec: u16,     // 每秒最大事件数
    pub memory_limit_kb: u16,        // 内存限制（KB）
    pub event_schema_version: u16,   // 事件模式版本
    pub build_hash: [u8; 32],        // WASM SHA-256 哈希
    pub min_subcarriers: u16,        // 最小子载波数
    pub max_subcarriers: u16,        // 最大子载波数
    pub author: [u8; 10],            // 作者信息
    pub _reserved: [u8; 2],          // 对齐填充
}
```

**编译时大小检查**：
```rust
const _: () = assert!(core::mem::size_of::<RvfHeader>() == RVF_HEADER_SIZE);
const _: () = assert!(core::mem::size_of::<RvfManifest>() == RVF_MANIFEST_SIZE);
```

### 3.2 Builder 模块（std 特性）

#### 3.2.1 配置结构
```rust
pub struct RvfConfig {
    pub module_name: String,
    pub author: String,
    pub capabilities: u32,
    pub max_frame_us: u32,
    pub max_events_per_sec: u16,
    pub memory_limit_kb: u16,
    pub event_schema_version: u16,
    pub min_subcarriers: u16,
    pub max_subcarriers: u16,
}
```

**默认值**：
- module_name: "unnamed"
- author: "unknown"
- capabilities: CAP_ALL
- max_frame_us: 10,000 (10ms)
- event_schema_version: 1

#### 3.2.2 构建流程（build_rvf）

```rust
pub fn build_rvf(wasm_data: &[u8], config: &RvfConfig) -> Vec<u8>
```

**步骤**：
1. **计算 WASM 哈希**: 使用 SHA-256 计算 `build_hash`
2. **构建 Manifest**: 填充所有字段
3. **构建 Header**: 计算总长度，设置标志
4. **序列化**: 
   - 使用 `unsafe` 将 packed struct 转为字节切片
   - 写入 Header (32B)
   - 写入 Manifest (96B)
   - 写入 WASM payload
   - 写入零填充的签名占位符 (64B)

**序列化代码**：
```rust
// SAFETY: header and manifest are packed repr(C) structs with no padding.
let header_bytes: &[u8] = unsafe {
    core::slice::from_raw_parts(
        &header as *const RvfHeader as *const u8,
        RVF_HEADER_SIZE,
    )
};
out.write_all(header_bytes).unwrap();
```

#### 3.2.3 签名修补（patch_signature）

```rust
pub fn patch_signature(rvf: &mut [u8], signature: &[u8; RVF_SIGNATURE_LEN])
```

**用途**: 外部签名工具生成签名后，修补到 RVF 文件中
**签名位置**: `RVF_HEADER_SIZE + RVF_MANIFEST_SIZE + wasm_len`
**签名覆盖范围**: 字节 0 到 (header + manifest + wasm - 1)

### 3.3 字符串处理

```rust
fn copy_to_fixed<const N: usize>(src: &str) -> [u8; N] {
    let mut buf = [0u8; N];
    let len = src.len().min(N - 1); // 留一个 null 字节
    buf[..len].copy_from_slice(&src.as_bytes()[..len]);
    buf
}
```

**特点**：
- 自动截断超长字符串
- 确保 null 终止（C 字符串兼容）
- 未使用字节自动为 0

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/
├── rvf.rs                      # 本文件
├── lib.rs                      # 模块导出
└── Cargo.toml                  # 依赖配置
```

### 4.2 关键代码片段

**常量定义**（行14-47）：
```rust
pub const RVF_MAGIC: u32 = 0x0146_5652;
pub const RVF_FORMAT_VERSION: u16 = 1;
pub const RVF_HEADER_SIZE: usize = 32;
pub const RVF_MANIFEST_SIZE: usize = 96;
pub const RVF_SIGNATURE_LEN: usize = 64;
pub const RVF_HOST_API_V1: u16 = 1;
```

**Builder 特性门控**（行87-89）：
```rust
#[cfg(feature = "std")]
pub mod builder {
    use sha2::{Digest, Sha256};
    // ...
}
```

**WASM 哈希计算**（行137-141）：
```rust
let mut hasher = Sha256::new();
hasher.update(wasm_data);
let hash: [u8; 32] = hasher.finalize().into();
```

### 4.3 测试覆盖
Builder 模块包含2个测试：
- `test_build_rvf_roundtrip`: 完整构建流程测试
  - 验证魔数
  - 验证总长度计算
  - 验证 WASM payload 位置
  - 验证模块名称写入
- `test_build_hash_integrity`: 哈希完整性测试
  - 验证计算的 SHA-256 与存储的 build_hash 一致

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 版本 | 用途 | 特性 |
|------|------|------|------|
| libm | 0.2 | no_std 数学函数 | 默认 |
| sha2 | 0.10 | SHA-256 哈希 | optional, std |

### 5.2 特性配置
```toml
[features]
default = ["default-pipeline"]
std = ["sha2/std"]  # 启用 Builder 功能
```

**使用建议**：
- 构建 RVF 文件时启用 `std` 特性
- 嵌入式目标（ESP32）禁用 `std`，仅使用格式定义

### 5.3 C 兼容性
- `#[repr(C, packed)]` 确保与 C 代码的内存布局兼容
- 小端序（Little-endian）与 ESP32 架构一致
- 无填充字节，保证跨语言一致性

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 Unsafe 序列化
```rust
let header_bytes: &[u8] = unsafe {
    core::slice::from_raw_parts(...)
};
```
- **风险**: 使用 `unsafe` 进行结构体到字节的转换
- **缓解**: 
  - 使用 `#[repr(C, packed)]` 确保无填充
  - 编译时断言验证大小
  - 仅在 `std` 环境的 Builder 中使用

#### 6.1.2 签名占位符
- **风险**: 签名字段初始为零，需要外部工具修补
- **风险**: 忘记签名可能导致未认证模块加载
- **缓解**: 构建流程应强制签名步骤

#### 6.1.3 版本兼容性
- **风险**: format_version 和 host_api_version 可能不匹配
- **场景**: 新模块在旧固件上运行
- **缓解**: ESP32 固件应检查版本兼容性

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| WASM 为空 | 允许，但可能无意义 |
| 模块名 > 31 字符 | 自动截断，保留 null 终止 |
| 作者名 > 9 字符 | 自动截断 |
| 签名长度 ≠ 64 | `patch_signature` 假设固定长度 |

### 6.3 改进建议

#### 6.3.1 版本协商
```rust
// 建议：增加支持的 Host API 版本列表
pub struct RvfManifest {
    // ...
    pub supported_host_apis: [u16; 4],  // 支持多个版本
    // ...
}
```

#### 6.3.2 内置签名支持
```rust
// 建议：集成 ed25519-dalek 进行内置签名
#[cfg(feature = "sign")]
pub fn sign_rvf(&mut self, keypair: &Keypair) { ... }
```

#### 6.3.3 压缩支持
```rust
// 建议：增加 WASM 压缩选项
pub const FLAG_WASM_COMPRESSED: u16 = 1 << 2;
```

#### 6.3.4 依赖声明
```rust
// 建议：声明模块间依赖
pub struct RvfManifest {
    // ...
    pub depends_on: [u8; 32],  // 依赖模块的 build_hash
    // ...
}
```

#### 6.3.5 测试向量验证
当前 Test Vectors 字段仅预留，建议实现：
- 标准输入/输出测试用例
- ESP32 固件加载时自动验证

### 6.4 安全考虑

| 方面 | 现状 | 建议 |
|------|------|------|
| 完整性 | SHA-256 | 良好 |
| 认证 | Ed25519 预留 | 需要强制签名流程 |
| 授权 | 无 | 考虑增加证书链 |
| 回滚保护 | 无 | 考虑增加版本时间戳 |

---

## 7. 相关文档与参考

- **ADR-040**: WASM Edge 架构设计
- **ADR-041**: 模块分类与事件ID分配
- **WASM3**: ESP32 上的 WASM 解释器
- **Ed25519**: 签名算法标准 (RFC 8032)
- **sha2 crate**: Rust SHA-256 实现
