# rvf_container.rs 深度研究文档

## 1. 场景与职责

`rvf_container.rs` 是 WiFi-DensePose 项目的核心二进制容器格式实现模块，负责 RVF (RuVector Format) 文件的构建、解析和管理。RVF 格式是项目自定义的二进制模型容器格式，用于打包模型权重、元数据、配置和 LoRA 适配器到一个单一文件中。

### 核心职责
- **RVF 容器构建**: 提供 `RvfBuilder` 构建器模式 API 创建 `.rvf` 文件
- **RVF 容器解析**: 提供 `RvfReader` 读取和解析 `.rvf` 文件
- **Segment 管理**: 支持多种 segment 类型 (manifest、weights、metadata、quant、LoRA 等)
- **数据完整性**: 使用 CRC32 校验确保数据完整性
- **格式兼容性**: 与 `rvf-wire` crate 格式兼容 (独立实现)

### 适用场景
- 模型发布: 将训练好的模型打包为单个 `.rvf` 文件
- 模型加载: 从 `.rvf` 文件加载权重和配置
- LoRA 适配: 在同一个文件中存储多个 LoRA 配置
- 模型版本管理: 通过 manifest 跟踪模型版本和元数据

## 2. 功能点目的

### 2.1 RVF 容器构建 (`RvfBuilder`)
**目的**: 提供流式 API 构建 RVF 容器文件。

**支持的 Segment 类型**:
| Segment 类型 | 常量 | 用途 |
|--------------|------|------|
| Vec (权重) | `SEG_VEC = 0x01` | 存储模型权重 (f32 数组) |
| Manifest | `SEG_MANIFEST = 0x05` | 模型基本信息 (ID、版本、描述) |
| Quant | `SEG_QUANT = 0x06` | 量化配置 (scale、zero_point) |
| Metadata | `SEG_META = 0x07` | 任意 JSON 元数据 |
| Witness | `SEG_WITNESS = 0x0A` | 训练证明 (hash、metrics) |
| Profile | `SEG_PROFILE = 0x0B` | 生命体征检测配置 |
| Embedding | `SEG_EMBED = 0x0C` | 对比学习嵌入配置 (ADR-024) |
| LoRA | `SEG_LORA = 0x0D` | LoRA 适配器权重 |

### 2.2 RVF 容器解析 (`RvfReader`)
**目的**: 从字节流或文件解析 RVF 容器，提供类型安全的访问接口。

**解析流程**:
1. 验证 segment header magic (`0x52564653`)
2. 验证 segment version (当前为 1)
3. 读取 payload 并验证 CRC32
4. 对齐到 64 字节边界读取下一个 segment

### 2.3 生命体征配置 (`VitalSignConfig`)
**目的**: 定义 WiFi 生命体征检测的配置参数。

**配置项**:
- 呼吸率频段: 0.1-0.5 Hz (6-30 次/分钟)
- 心率频段: 0.8-2.0 Hz (48-120 次/分钟)
- 最小子载波数: 52
- 窗口大小: 512 样本
- 置信度阈值: 0.6

### 2.4 容器信息查询 (`RvfContainerInfo`)
**目的**: 提供容器内容的摘要信息，用于 REST API 展示。

## 3. 具体技术实现

### 3.1 RVF 格式规范

#### 3.1.1 Segment Header (64 字节)
```
Offset  Size  Field
0x00    4     magic: u32 (0x52564653 = "RVFS")
0x04    1     version: u8 (当前为 1)
0x05    1     seg_type: u8 (见 segment 类型表)
0x06    2     flags: u16
0x08    8     segment_id: u64
0x10    8     payload_length: u64
0x18    8     timestamp_ns: u64
0x20    1     checksum_algo: u8 (0 = CRC32)
0x21    1     compression: u8 (0 = 无压缩)
0x22    2     reserved_0: u16
0x24    4     reserved_1: u32
0x28    16    content_hash: [u8; 16] (CRC32 在前 4 字节)
0x38    4     uncompressed_len: u32
0x3C    4     alignment_pad: u32
```

#### 3.1.2 Segment 布局
```
[64-byte header][payload (N bytes)][padding to 64-byte boundary]
```

### 3.2 CRC32 实现

```rust
/// CRC32 lookup table (IEEE 802.3 polynomial 0xEDB88320)
const CRC32_TABLE: [u32; 256] = { /* 编译时计算 */ };

fn crc32(data: &[u8]) -> u32 {
    let mut crc: u32 = 0xFFFFFFFF;
    for &byte in data {
        let idx = ((crc ^ byte as u32) & 0xFF) as usize;
        crc = (crc >> 8) ^ CRC32_TABLE[idx];
    }
    crc ^ 0xFFFFFFFF
}
```

### 3.3 RvfBuilder 实现

```rust
pub struct RvfBuilder {
    segments: Vec<(SegmentHeader, Vec<u8>)>,
    next_id: u64,
}

impl RvfBuilder {
    pub fn new() -> Self { /* ... */ }
    
    /// 添加 manifest segment
    pub fn add_manifest(&mut self, model_id: &str, version: &str, description: &str) {
        let manifest = json!({
            "model_id": model_id,
            "version": version,
            "description": description,
            "format": "wifi-densepose-rvf",
            "created_at": chrono::Utc::now().to_rfc3339(),
        });
        self.push_segment(SEG_MANIFEST, &serde_json::to_vec(&manifest).unwrap());
    }
    
    /// 添加权重 segment (f32 little-endian)
    pub fn add_weights(&mut self, weights: &[f32]) {
        let mut payload = Vec::with_capacity(weights.len() * 4);
        for &w in weights {
            payload.extend_from_slice(&w.to_le_bytes());
        }
        self.push_segment(SEG_VEC, &payload);
    }
    
    /// 添加 LoRA profile (ADR-024 Phase 7)
    /// Format: [name_len: u16 LE][name_bytes: UTF-8][weights: f32 LE...]
    pub fn add_lora_profile(&mut self, name: &str, lora_weights: &[f32]) {
        let name_bytes = name.as_bytes();
        let name_len = name_bytes.len() as u16;
        let mut payload = Vec::with_capacity(2 + name_bytes.len() + lora_weights.len() * 4);
        payload.extend_from_slice(&name_len.to_le_bytes());
        payload.extend_from_slice(name_bytes);
        for &w in lora_weights {
            payload.extend_from_slice(&w.to_le_bytes());
        }
        self.push_segment(SEG_LORA, &payload);
    }
    
    /// 构建最终字节流
    pub fn build(&self) -> Vec<u8> {
        let total: usize = self.segments.iter()
            .map(|(_, p)| align_up(SEGMENT_HEADER_SIZE + p.len()))
            .sum();
        
        let mut buf = Vec::with_capacity(total);
        for (header, payload) in &self.segments {
            buf.extend_from_slice(&header.to_bytes());
            buf.extend_from_slice(payload);
            // Zero-pad to 64-byte boundary
            let written = SEGMENT_HEADER_SIZE + payload.len();
            let target = align_up(written);
            buf.extend(std::iter::repeat(0u8).take(target - written));
        }
        buf
    }
    
    fn push_segment(&mut self, seg_type: u8, payload: &[u8]) {
        let id = self.next_id;
        self.next_id += 1;
        
        let content_hash = crc32_content_hash(payload);
        let raw = SEGMENT_HEADER_SIZE + payload.len();
        let aligned = align_up(raw);
        let pad = (aligned - raw) as u32;
        
        let header = SegmentHeader {
            magic: SEGMENT_MAGIC,
            version: SEGMENT_VERSION,
            seg_type,
            flags: 0,
            segment_id: id,
            payload_length: payload.len() as u64,
            timestamp_ns: /* current time */,
            checksum_algo: 0,  // CRC32
            compression: 0,
            reserved_0: 0,
            reserved_1: 0,
            content_hash,
            uncompressed_len: 0,
            alignment_pad: pad,
        };
        
        self.segments.push((header, payload.to_vec()));
    }
}
```

### 3.4 RvfReader 实现

```rust
pub struct RvfReader {
    segments: Vec<(SegmentHeader, Vec<u8>)>,
    raw_size: usize,
}

impl RvfReader {
    pub fn from_bytes(data: &[u8]) -> Result<Self, String> {
        let mut segments = Vec::new();
        let mut offset = 0;
        
        while offset + SEGMENT_HEADER_SIZE <= data.len() {
            // 1. 读取 header
            let header_bytes: &[u8; 64] = data[offset..offset + 64].try_into()
                .map_err(|_| "truncated header".to_string())?;
            let header = SegmentHeader::from_bytes(header_bytes);
            
            // 2. 验证 magic
            if header.magic != SEGMENT_MAGIC {
                return Err(format!("invalid magic: expected 0x{:08X}, got 0x{:08X}",
                    SEGMENT_MAGIC, header.magic));
            }
            
            // 3. 验证 version
            if header.version != SEGMENT_VERSION {
                return Err(format!("unsupported version: expected {}, got {}",
                    SEGMENT_VERSION, header.version));
            }
            
            // 4. 读取 payload
            let payload_len = header.payload_length as usize;
            let payload_start = offset + SEGMENT_HEADER_SIZE;
            let payload_end = payload_start + payload_len;
            
            if payload_end > data.len() {
                return Err(format!("truncated payload at offset {}", offset));
            }
            
            let payload = data[payload_start..payload_end].to_vec();
            
            // 5. 验证 CRC32
            let expected_hash = crc32_content_hash(&payload);
            if expected_hash != header.content_hash {
                return Err(format!("content hash mismatch at segment {}",
                    header.segment_id));
            }
            
            segments.push((header, payload));
            
            // 6. 对齐到下一个 segment
            let raw = SEGMENT_HEADER_SIZE + payload_len;
            offset += align_up(raw);
        }
        
        Ok(Self { segments, raw_size: data.len() })
    }
    
    /// 查找指定类型的 segment
    pub fn find_segment(&self, seg_type: u8) -> Option<&[u8]> {
        self.segments.iter()
            .find(|(h, _)| h.seg_type == seg_type)
            .map(|(_, p)| p.as_slice())
    }
    
    /// 解析权重 (f32 little-endian)
    pub fn weights(&self) -> Option<Vec<f32>> {
        let data = self.find_segment(SEG_VEC)?;
        if data.len() % 4 != 0 { return None; }
        
        Some(data.chunks_exact(4)
            .map(|chunk| f32::from_le_bytes([chunk[0], chunk[1], chunk[2], chunk[3]]))
            .collect())
    }
    
    /// 获取 LoRA profile
    /// Format: [name_len: u16 LE][name_bytes: UTF-8][weights: f32 LE...]
    pub fn lora_profile(&self, name: &str) -> Option<Vec<f32>> {
        for (h, payload) in &self.segments {
            if h.seg_type != SEG_LORA || payload.len() < 2 { continue; }
            
            let name_len = u16::from_le_bytes([payload[0], payload[1]]) as usize;
            if 2 + name_len > payload.len() { continue; }
            
            let seg_name = std::str::from_utf8(&payload[2..2 + name_len]).ok()?;
            if seg_name == name {
                let weight_data = &payload[2 + name_len..];
                if weight_data.len() % 4 != 0 { return None; }
                
                return Some(weight_data.chunks_exact(4)
                    .map(|c| f32::from_le_bytes([c[0], c[1], c[2], c[3]]))
                    .collect());
            }
        }
        None
    }
    
    /// 列出所有 LoRA profile 名称
    pub fn lora_profiles(&self) -> Vec<String> {
        let mut names = Vec::new();
        for (h, payload) in &self.segments {
            if h.seg_type != SEG_LORA || payload.len() < 2 { continue; }
            
            let name_len = u16::from_le_bytes([payload[0], payload[1]]) as usize;
            if 2 + name_len > payload.len() { continue; }
            
            if let Ok(name) = std::str::from_utf8(&payload[2..2 + name_len]) {
                names.push(name.to_string());
            }
        }
        names
    }
}
```

## 4. 关键代码路径与文件引用

### 4.1 内部模块结构
| 组件 | 行号范围 | 说明 |
|------|----------|------|
| 常量定义 | 15-43 | Segment 类型、magic、version |
| CRC32 实现 | 45-87 | 纯 Rust CRC32 计算 |
| SegmentHeader | 89-189 | Header 结构定义和序列化 |
| VitalSignConfig | 191-224 | 生命体征配置结构 |
| RvfContainerInfo | 226-239 | 容器信息摘要 |
| RvfBuilder | 241-421 | 构建器实现 |
| RvfReader | 428-659 | 读取器实现 |
| 单元测试 | 661-1101 | 全面测试覆盖 |

### 4.2 外部依赖
| Crate | 用途 |
|-------|------|
| `serde` | JSON 序列化/反序列化 |
| `serde_json` | JSON Value 类型 |
| `std::io::Write` | 文件写入 |
| `chrono` | 时间戳生成 (manifest) |

### 4.3 关键代码位置
- **Header 序列化**: 行 148-165 (`to_bytes`)
- **Header 反序列化**: 行 168-188 (`from_bytes`)
- **对齐函数**: 行 424-426 (`align_up`)
- **权重编码**: 行 274-279 (`add_weights`)
- **权重解码**: 行 528-538 (`weights`)
- **LoRA 编码**: 行 314-324 (`add_lora_profile`)
- **LoRA 解码**: 行 588-611 (`lora_profile`)

## 5. 依赖与外部交互

### 5.1 与 model_manager.rs 的交互
```rust
// model_manager.rs 使用 RvfReader 解析模型文件
use crate::rvf_container::RvfReader;

async fn scan_models() -> Vec<ModelInfo> {
    // ...
    let info = tokio::task::spawn_blocking(move || {
        RvfReader::from_file(&path_clone).ok()
    }).await.unwrap_or(None);
    
    let manifest = reader.manifest().unwrap_or_default();
    let metadata = reader.metadata().unwrap_or_default();
    let lora_profiles = reader.lora_profiles();
    // ...
}
```

### 5.2 与 training_api.rs 的交互
```rust
// training_api.rs 使用 RvfBuilder 导出训练好的模型
use crate::rvf_container::RvfBuilder;

fn export_model(weights: &[f32], stats: FeatureStats) -> Vec<u8> {
    let mut builder = RvfBuilder::new();
    builder.add_manifest("wifi-densepose-v1", "0.1.0", "Trained model");
    builder.add_weights(weights);
    builder.add_metadata(&serde_json::json!({
        "feature_stats": stats,
    }));
    builder.build()
}
```

### 5.3 与 rvf_pipeline.rs 的交互
```rust
// rvf_pipeline.rs 使用 RvfBuilder 的 add_raw_segment
use crate::rvf_container::{RvfBuilder, SEG_EMBED};

// 添加自定义 segment 类型
builder.add_raw_segment(SEG_EMBED, &embedding_payload);
```

### 5.4 数据流
```
┌─────────────────────────────────────────────────────────────────┐
│                      RVF 数据流                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  构建流程:                                                       │
│  ┌─────────────┐    ┌──────────────┐    ┌──────────────────┐   │
│  │ Training    │───→│ RvfBuilder   │───→│ data/models/     │   │
│  │ (weights)   │    │ - add_manifest│    │ model.rvf        │   │
│  │             │    │ - add_weights │    │                  │   │
│  └─────────────┘    │ - add_lora    │    └──────────────────┘   │
│                     └──────────────┘                            │
│                                                                 │
│  解析流程:                                                       │
│  ┌─────────────┐    ┌──────────────┐    ┌──────────────────┐   │
│  │ data/models/│───→│ RvfReader    │───→│ Model Inference  │   │
│  │ model.rvf   │    │ - manifest()  │    │ - weights()      │   │
│  │             │    │ - weights()   │    │ - lora_profile() │   │
│  └─────────────┘    │ - lora_...    │    └──────────────────┘   │
│                     └──────────────┘                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 大文件内存占用
**问题**: `RvfReader::from_bytes` 和 `RvfBuilder::build` 都一次性加载/生成整个文件到内存。

**影响**: 大模型 (GB 级别) 可能导致内存不足。

**建议**:
- 实现流式读取接口 `RvfReader::from_stream`
- 支持内存映射文件 `RvfReader::from_mmap`
- 分块加载权重 (lazy loading)

#### 风险 2: CRC32 碰撞
**问题**: CRC32 是 32 位校验和，碰撞概率虽然低但存在。

**当前缓解**: 用于完整性检查而非安全校验，可接受。

**建议**: 对于高安全场景，支持 SHA-256 校验 (使用 `checksum_algo` 字段)。

#### 风险 3: 格式版本兼容性
**问题**: 当前只支持 version 1，未来格式演进可能破坏兼容性。

**当前实现**: 行 462-468 严格检查 version，不匹配则报错。

**建议**:
- 定义版本兼容性策略 (向后兼容、迁移工具)
- 添加版本升级/降级转换工具

### 6.2 边界条件

| 边界条件 | 当前行为 | 评估 |
|----------|----------|------|
| 空容器 | 成功，segment_count = 0 | 正确 |
| 空权重 | 成功，返回空 Vec | 正确 |
| 损坏的 magic | 返回错误 "invalid magic" | 正确 |
| 不支持的 version | 返回错误 "unsupported version" | 正确 |
| 截断的 payload | 返回错误 "truncated payload" | 正确 |
| CRC 不匹配 | 返回错误 "hash mismatch" | 正确 |
| 非 UTF-8 LoRA 名称 | 跳过该 profile | 可接受 |
| 奇数长度权重数据 | 返回 None | 正确 |

### 6.3 改进建议

#### 建议 1: 添加压缩支持
当前 `compression` 字段为 0 (无压缩)。建议支持:
- zstd: 快速压缩/解压，适合实时场景
- lz4: 超快压缩，适合嵌入式

```rust
pub fn add_compressed_segment(&mut self, seg_type: u8, payload: &[u8], algo: CompressionAlgo) {
    let compressed = match algo {
        CompressionAlgo::Zstd => zstd::compress(payload),
        CompressionAlgo::Lz4 => lz4::compress(payload),
    };
    // 设置 header.compression 标志
}
```

#### 建议 2: 添加加密支持
对于敏感模型，支持 AES-256-GCM 加密:
- 使用 `flags` 字段标记加密
- 密钥通过环境变量或 KMS 提供

#### 建议 3: 增量更新支持
支持向现有 RVF 文件追加 segment:
```rust
impl RvfReader {
    pub fn append_segment(&mut self, seg_type: u8, payload: &[u8]) -> Result<(), String>;
}
```

#### 建议 4: 内存映射支持
对于超大模型，使用 mmap 避免加载整个文件:
```rust
impl RvfReader {
    pub fn from_mmap(path: &Path) -> Result<Self, String>;
}
```

#### 建议 5: 并行解析
多 segment 可以并行解析:
```rust
pub fn parse_parallel(data: &[u8]) -> Result<Self, String> {
    // 使用 rayon 并行解析 segments
}
```

#### 建议 6: 格式验证工具
提供 CLI 工具验证 RVF 文件:
```bash
$ rvf-check model.rvf
✓ Magic valid
✓ Version 1 supported
✓ 6 segments found
✓ All CRC32 checksums valid
✓ All segments aligned
```

### 6.4 测试覆盖分析
当前测试覆盖非常全面 (行 661-1101):
- ✅ CRC32 已知值测试
- ✅ Header 序列化/反序列化
- ✅ 字段偏移验证
- ✅ 空容器构建
- ✅ Manifest 往返
- ✅ Weights 往返 (包括特殊值 f32::MAX/MIN)
- ✅ Metadata 往返
- ✅ VitalConfig 往返
- ✅ QuantInfo 往返
- ✅ Witness 往返
- ✅ 完整容器往返
- ✅ 文件 I/O 往返
- ✅ 错误处理 (invalid magic, truncated payload, hash mismatch)
- ✅ 对齐验证 (各种 payload 大小)
- ✅ Segment ID 单调性
- ✅ Embedding segment (ADR-024)
- ✅ LoRA profile 单/多配置

**建议补充测试**:
- 并发构建/读取测试
- 大文件 (>100MB) 性能测试
- 内存使用测试
- 模糊测试 (fuzzing)
