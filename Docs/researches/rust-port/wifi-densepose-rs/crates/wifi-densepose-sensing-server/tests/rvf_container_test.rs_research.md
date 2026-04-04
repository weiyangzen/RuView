# rvf_container_test.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/tests/rvf_container_test.rs`
- **类型**: 集成测试文件（Integration Test）
- **关联模块**: `rvf_container.rs` (RuVector Format 容器实现)
- **格式规范**: RVF (RuVector Format) 二进制容器格式

### 1.2 核心职责
本测试文件全面验证 **RVF (RuVector Format)** 二进制容器的构建、序列化和反序列化功能：

1. **容器完整性**: 验证多段式容器结构的正确性 (header + payload + padding)
2. **数据保真度**: 确保 f32 权重、JSON 元数据等能精确往返
3. **格式安全性**: 验证 magic 校验、CRC32 完整性检查、截断检测
4. **性能基准**: 建立 ~10MB 容器的读写性能基线 (>10 MB/s)

### 1.3 测试层级
- **单元测试补充**: 与 `rvf_container.rs` 内联单元测试形成互补
- **外部消费者视角**: 从库用户角度测试公共 API (`RvfBuilder`, `RvfReader`)
- **端到端验证**: 完整构建 → 序列化 → 反序列化 → 验证流程

---

## 2. 功能点目的

### 2.1 RVF 容器格式概述

RVF 是一种**分段的二进制容器格式**，用于打包 WiFi-DensePose 模型：

```
RVF Container = [Segment 0][Segment 1]...[Segment N]

Segment = [Header(64 bytes)][Payload(N bytes)][Padding(to 64-byte align)]
```

**设计目标**:
- **自描述**: 每个段包含类型标识和长度信息
- **可扩展**: 支持多种段类型 (weights, metadata, config, witness 等)
- **对齐友好**: 64 字节对齐，利于 SIMD 和 DMA 传输
- **完整性**: CRC32 校验每个段的 payload

### 2.2 段类型定义

| 常量 | 值 | 用途 |
|------|-----|------|
| `SEG_VEC` | 0x01 | 模型权重 (f32 数组) |
| `SEG_MANIFEST` | 0x05 | 模型清单 (model_id, version, description) |
| `SEG_QUANT` | 0x06 | 量化信息 (int8/fp16 等) |
| `SEG_META` | 0x07 | 任意 JSON 元数据 |
| `SEG_WITNESS` | 0x0A | 训练证明 (hash, metrics) |
| `SEG_PROFILE` | 0x0B | 领域配置 (如 VitalSignConfig) |
| `SEG_EMBED` | 0x0C | 对比学习嵌入模型 (ADR-024) |
| `SEG_LORA` | 0x0D | LoRA 适配权重 |

### 2.3 测试用例矩阵

| 测试函数 | 目的 | 关键验证点 |
|---------|------|-----------|
| `test_rvf_builder_empty` | 空容器处理 | 零段容器、空字节解析 |
| `test_rvf_round_trip` | 完整往返测试 | manifest + weights + metadata |
| `test_rvf_segment_types` | 段类型识别 | 4 种段类型共存 |
| `test_rvf_magic_validation` | Magic 校验 | 损坏 magic 应被拒绝 |
| `test_rvf_weights_f32_precision` | 浮点精度 | bit-for-bit 精确 |
| `test_rvf_large_payload` | 大负载测试 | 1M weights (4MB) 往返 |
| `test_rvf_multiple_metadata_segments` | 多段共存 | manifest + meta + config + quant |
| `test_rvf_file_io` | 文件 I/O | 磁盘读写一致性 |
| `test_rvf_witness_proof` | 训练证明 | 模型溯源和审计 |
| `test_rvf_benchmark_write_read` | 性能基准 | ~10MB 容器 >10 MB/s |
| `test_rvf_content_hash_integrity` | CRC32 完整性 | payload 损坏检测 |
| `test_rvf_truncated_data` | 截断检测 | 各种截断点处理 |
| `test_rvf_empty_weights` | 空权重 | 零长度权重段 |
| `test_rvf_vital_config_round_trip` | 配置序列化 | VitalSignConfig 精确往返 |
| `test_rvf_info_struct` | 元信息查询 | 容器摘要信息 |
| `test_rvf_alignment_invariant` | 对齐不变性 | 各种 payload 大小都 64 字节对齐 |

---

## 3. 具体技术实现

### 3.1 段头结构 (64 bytes)

```rust
pub struct SegmentHeader {
    pub magic: u32,           // 0x5256_4653 "RVFS"
    pub version: u8,          // 1
    pub seg_type: u8,         // 段类型 (SEG_VEC, SEG_MANIFEST 等)
    pub flags: u16,           // 标志位
    pub segment_id: u64,      // 段序号 (0, 1, 2...)
    pub payload_length: u64,  // payload 字节数
    pub timestamp_ns: u64,    // 创建时间戳
    pub checksum_algo: u8,    // 0 = CRC32
    pub compression: u8,      // 0 = 无压缩
    pub reserved_0: u16,
    pub reserved_1: u32,
    pub content_hash: [u8; 16],  // CRC32 存储在前 4 字节
    pub uncompressed_len: u32,
    pub alignment_pad: u32,   // 到下一个 64 字节边界的填充
}
```

**内存布局**:
```
Offset  Size  Field
0x00    4     magic (0x52564653 LE)
0x04    1     version
0x05    1     seg_type
0x06    2     flags
0x08    8     segment_id
0x10    8     payload_length
0x18    8     timestamp_ns
0x20    1     checksum_algo
0x21    1     compression
0x22    2     reserved_0
0x24    4     reserved_1
0x28    16    content_hash
0x38    4     uncompressed_len
0x3C    4     alignment_pad
```

### 3.2 关键流程

#### 3.2.1 容器构建流程
```rust
fn build_container() {
    1. 创建 RvfBuilder
    2. 添加段 (add_manifest, add_weights, add_metadata...)
       - 每个段: 生成 SegmentHeader, 计算 CRC32
    3. 调用 build()
       - 计算总大小: sum(align_up(64 + payload_len))
       - 序列化每个段: [header][payload][padding]
    4. 返回 Vec<u8>
}
```

#### 3.2.2 容器解析流程
```rust
fn parse_container(data: &[u8]) {
    1. 循环读取 (while offset + 64 <= data.len())
    2. 读取 64 字节 header
    3. 验证 magic (0x5256_4653)
    4. 验证 version (1)
    5. 读取 payload (根据 payload_length)
    6. 验证 CRC32
    7. offset += align_up(64 + payload_length)
    8. 返回 RvfReader
}
```

#### 3.2.3 CRC32 计算
```rust
// 使用 IEEE 802.3 多项式 0xEDB88320
const CRC32_TABLE: [u32; 256] = { /* 编译期计算 */ };

fn crc32(data: &[u8]) -> u32 {
    let mut crc: u32 = 0xFFFFFFFF;
    for &byte in data {
        let idx = ((crc ^ byte as u32) & 0xFF) as usize;
        crc = (crc >> 8) ^ CRC32_TABLE[idx];
    }
    crc ^ 0xFFFFFFFF
}
```

### 3.3 对齐算法

```rust
const SEGMENT_ALIGNMENT: usize = 64;

fn align_up(size: usize) -> usize {
    (size + SEGMENT_ALIGNMENT - 1) & !(SEGMENT_ALIGNMENT - 1)
}

// 示例:
// align_up(64) = 64    (刚好对齐)
// align_up(65) = 128   (需要填充 63 字节)
// align_up(127) = 128
// align_up(128) = 128
```

### 3.4 特殊段格式

#### 3.4.1 LoRA 段 (SEG_LORA)
```
[name_len: u16 LE][name_bytes: UTF-8][weights: f32 LE...]
```

#### 3.4.2 Embedding 段 (SEG_EMBED)
```
[config_len: u32 LE][config_json: UTF-8][proj_weights: f32 LE...]
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件调用图
```
rvf_container_test.rs
├── RvfBuilder::new()
│   ├── add_manifest() ───────► SEG_MANIFEST
│   ├── add_weights() ────────► SEG_VEC (f32 LE)
│   ├── add_metadata() ───────► SEG_META (JSON)
│   ├── add_vital_config() ───► SEG_PROFILE
│   ├── add_quant_info() ─────► SEG_QUANT
│   ├── add_witness() ────────► SEG_WITNESS
│   └── build() ──────────────► Vec<u8>
│
└── RvfReader::from_bytes()
    ├── manifest() ───────────► Option<serde_json::Value>
    ├── weights() ────────────► Option<Vec<f32>>
    ├── metadata() ───────────► Option<serde_json::Value>
    ├── vital_config() ───────► Option<VitalSignConfig>
    ├── quant_info() ─────────► Option<serde_json::Value>
    ├── witness() ────────────► Option<serde_json::Value>
    ├── info() ───────────────► RvfContainerInfo
    └── segments() ───────────► Iterator over segments
```

### 4.2 被测模块代码路径
```
src/rvf_container.rs
├── Constants
│   ├── SEGMENT_MAGIC: u32 = 0x5256_4653
│   ├── SEGMENT_VERSION: u8 = 1
│   ├── SEGMENT_ALIGNMENT: usize = 64
│   └── Segment type constants (SEG_VEC, SEG_MANIFEST, etc.)
│
├── CRC32 implementation
│   ├── CRC32_TABLE: [u32; 256] (const, compile-time)
│   ├── crc32() ───────────────────► u32
│   └── crc32_content_hash() ──────► [u8; 16]
│
├── SegmentHeader @ line 109-189
│   ├── new(seg_type, segment_id)
│   ├── to_bytes() ────────────────► [u8; 64]
│   └── from_bytes() ──────────────► SegmentHeader
│
├── VitalSignConfig @ line 194-224
│   └── Default: breathing 0.1-0.5 Hz, heartrate 0.8-2.0 Hz
│
├── RvfContainerInfo @ line 229-239
│   └── 用于 REST API /api/v1/model/info
│
├── RvfBuilder @ line 245-421
│   ├── new() ─────────────────────► Self
│   ├── add_manifest() ────────────► ()
│   ├── add_weights() ─────────────► ()
│   ├── add_metadata() ────────────► ()
│   ├── add_vital_config() ────────► ()
│   ├── add_quant_info() ──────────► ()
│   ├── add_witness() ─────────────► ()
│   ├── add_lora_profile() ────────► () (ADR-024)
│   ├── add_embedding() ───────────► () (ADR-024)
│   ├── build() ───────────────────► Vec<u8>
│   └── write_to_file() ───────────► io::Result<()>
│
└── RvfReader @ line 433-659
    ├── from_bytes() ──────────────► Result<Self, String>
    ├── from_file() ───────────────► Result<Self, String>
    ├── find_segment() ────────────► Option<&[u8]>
    ├── manifest/metadata/weights/vital_config/quant_info/witness()
    ├── embedding() ───────────────► Option<(Value, Vec<f32>)>
    ├── lora_profile() ────────────► Option<Vec<f32>>
    ├── lora_profiles() ───────────► Vec<String>
    ├── info() ────────────────────► RvfContainerInfo
    └── segments() ────────────────► impl Iterator
```

### 4.3 相关文件引用

| 文件 | 关联内容 |
|------|---------|
| `src/rvf_container.rs` | RVF 格式完整实现 (1000+ 行) |
| `src/rvf_pipeline.rs` | ProgressiveLoader 用于模型加载 |
| `src/lib.rs` | 模块导出声明 |
| `src/main.rs` | `--load-rvf`, `--save-rvf`, `--model` CLI 参数处理 |
| `Cargo.toml` | `tempfile` dev-dependency 用于文件测试 |

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| 依赖 | 用途 |
|------|------|
| `wifi_densepose_sensing_server::rvf_container::*` | 被测公共 API |
| `serde_json::json!` | 测试数据构造 |
| `tempfile::tempdir` | 临时文件测试 |

### 5.2 被测模块依赖

| 依赖 | 用途 |
|------|------|
| `serde::{Serialize, Deserialize}` | JSON 序列化 |
| `std::io::Write` | 文件写入 |
| `chrono::Utc` | manifest 时间戳 |

### 5.3 格式兼容性

RVF 格式设计为**自包含**，不依赖外部 schema：
- Magic 字节识别格式
- Version 字段支持未来扩展
- 段类型可扩展 (预留 0x0E-0xFF)

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 格式兼容性风险
- **版本升级**: 当前 version = 1，未来升级需要维护向后兼容
- **段类型冲突**: 新增段类型需要协调避免冲突
- **CRC32 碰撞**: 虽然概率极低，但非加密安全哈希

#### 6.1.2 性能边界
```rust
// 当前实现使用 Vec 存储，大容器内存占用高
let data = builder.build();  // 全内存序列化

// 对于 GB 级模型需要流式处理
```

#### 6.1.3 测试盲区
- **并发访问**: 未测试多线程同时读写
- **损坏恢复**: 部分段损坏时的恢复策略
- **大端平台**: 仅测试小端 (x86_64)，未验证大端 (某些 ARM)

### 6.2 改进建议

#### 6.2.1 格式增强
```rust
// 建议: 添加容器级校验和
pub struct RvfContainerHeader {
    pub magic: u32,           // 0x5256_4653
    pub version: u8,
    pub flags: u8,            // 新增: 容器级标志
    pub segment_count: u16,   // 新增: 段总数
    pub container_hash: [u8; 32],  // 新增: SHA-256 全容器哈希
}
```

#### 6.2.2 压缩支持
```rust
// 当前 compression 字段预留但未实现
pub fn add_weights_compressed(&mut self, weights: &[f32]) {
    // 使用 zstd 或 lz4 压缩权重
    // 对大模型 (100MB+) 可节省 50-70% 空间
}
```

#### 6.2.3 内存映射支持
```rust
// 建议: 支持大模型的内存映射加载
impl RvfReader {
    pub fn from_file_mmap(path: &Path) -> Result<Self, String> {
        // 使用 memmap2 避免全量加载
    }
}
```

#### 6.2.4 测试扩展
```rust
// 建议: 添加模糊测试
#[cfg(fuzzing)]
fn fuzz_rvf_parser(data: &[u8]) {
    let _ = RvfReader::from_bytes(data);  // 不应 panic
}

// 建议: 添加属性测试 (proptest)
proptest! {
    #[test]
    fn weights_roundtrip(weights: Vec<f32>) {
        let mut builder = RvfBuilder::new();
        builder.add_weights(&weights);
        let data = builder.build();
        let reader = RvfReader::from_bytes(&data).unwrap();
        assert_eq!(reader.weights().unwrap(), weights);
    }
}
```

### 6.3 安全建议

| 风险 | 缓解措施 |
|------|---------|
| 恶意构造的大 payload_length | 添加最大段大小限制 (如 1GB) |
| 无限循环解析 | 添加最大段数限制 (如 10000) |
| 资源耗尽攻击 | 添加总容器大小限制 |

---

## 7. 性能基准分析

### 7.1 当前基准 (`test_rvf_benchmark_write_read`)

| 指标 | 数值 | 测试条件 |
|------|------|---------|
| 权重数量 | 2,500,000 | f32 = 10 MB payload |
| 容器总大小 | ~10 MB + headers | |
| 写速度 | >10 MB/s | 断言阈值 |
| 读速度 | >10 MB/s | 断言阈值 |

### 7.2 性能优化建议

```rust
// 当前: 单线程顺序处理
// 建议: SIMD 加速权重序列化

#[cfg(target_arch = "x86_64")]
use std::arch::x86_64::*;

pub fn add_weights_simd(&mut self, weights: &[f32]) {
    // 使用 AVX2 批量转换 f32 -> bytes
}
```

---

## 8. 总结

`rvf_container_test.rs` 是 WiFi-DensePose 模型打包系统的核心测试，验证：

1. **格式正确性**: 64 字节对齐、CRC32 校验、Magic 识别
2. **数据保真度**: f32 权重 bit-for-bit 精确、JSON 元数据完整
3. **功能完整性**: 8 种段类型、文件 I/O、性能基准
4. **鲁棒性**: 损坏检测、截断处理、空容器

RVF 格式设计兼顾了**自描述性**、**可扩展性**和**性能**，适合边缘设备上的模型分发和加载场景。未来可通过压缩、内存映射和加密增强进一步提升实用性。
