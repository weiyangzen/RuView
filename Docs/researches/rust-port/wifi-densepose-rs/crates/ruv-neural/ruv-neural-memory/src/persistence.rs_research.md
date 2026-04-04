# persistence.rs 深度研究文档

## 场景与职责

`persistence.rs` 提供神经记忆存储的持久化功能，支持两种序列化格式：
- **Bincode**: 高性能二进制格式，用于本地快速存储
- **RVF (RuVector File)**: 生态系统的标准交换格式，支持跨组件互操作

**核心职责：**
- 将 `NeuralMemoryStore` 序列化到磁盘
- 从磁盘恢复存储状态
- 支持生态系统标准 RVF 格式
- 处理序列化错误和格式验证

**应用场景：**
- 会话数据保存和恢复
- 长期研究数据的归档
- 跨组件数据交换
- 备份和迁移

## 功能点目的

### 1. 存储快照 (`StoreSnapshot`)

内部使用的可序列化表示：

```rust
#[derive(Serialize, Deserialize)]
struct StoreSnapshot {
    embeddings: Vec<NeuralEmbedding>,
    capacity: usize,
}
```

仅保存核心数据（嵌入向量和容量），索引可在加载时重建。

### 2. Bincode 持久化

```rust
pub fn save_store(store: &NeuralMemoryStore, path: &str) -> Result<()>
pub fn load_store(path: &str) -> Result<NeuralMemoryStore>
```

**特点：**
- 使用 `bincode` crate 进行紧凑二进制编码
- 文件体积小，读写速度快
- 适合本地临时存储和缓存

### 3. RVF 格式持久化

```rust
pub fn save_rvf(store: &NeuralMemoryStore, path: &str) -> Result<()>
pub fn load_rvf(path: &str) -> Result<NeuralMemoryStore>
```

**特点：**
- 符合 `ruv-neural-core` 定义的 RVF 标准
- 包含丰富的 JSON 元数据
- 支持跨 crate、跨语言的数据交换
- 文件头包含魔数和版本信息

## 具体技术实现

### Bincode 保存流程

```rust
pub fn save_store(store: &NeuralMemoryStore, path: &str) -> Result<()> {
    // 1. 提取存储数据
    let snapshot = StoreSnapshot {
        embeddings: store.embeddings_iter().cloned().collect(),
        capacity: store.capacity(),
    };

    // 2. 序列化为 bincode
    let bytes = bincode::serialize(&snapshot)
        .map_err(|e| RuvNeuralError::Serialization(format!("bincode encode: {}", e)))?;

    // 3. 写入文件
    std::fs::write(path, bytes)
        .map_err(|e| RuvNeuralError::Serialization(format!("write file: {}", e)))?;

    Ok(())
}
```

### Bincode 加载流程

```rust
pub fn load_store(path: &str) -> Result<NeuralMemoryStore> {
    // 1. 读取文件
    let bytes = std::fs::read(path)
        .map_err(|e| RuvNeuralError::Serialization(format!("read file: {}", e)))?;

    // 2. 反序列化
    let snapshot: StoreSnapshot = bincode::deserialize(&bytes)
        .map_err(|e| RuvNeuralError::Serialization(format!("bincode decode: {}", e)))?;

    // 3. 重建存储
    let mut store = NeuralMemoryStore::new(snapshot.capacity);
    for emb in snapshot.embeddings {
        store.store(emb)?;
    }

    Ok(store)
}
```

### RVF 保存流程

```rust
pub fn save_rvf(store: &NeuralMemoryStore, path: &str) -> Result<()> {
    let embeddings: Vec<NeuralEmbedding> = store.embeddings_iter().cloned().collect();
    let embedding_dim = embeddings.first().map(|e| e.dimension as u32).unwrap_or(0);

    // 1. 创建 RVF 文件结构
    let mut rvf = RvfFile::new(RvfDataType::NeuralEmbedding);
    rvf.header = RvfHeader::new(
        RvfDataType::NeuralEmbedding,
        embeddings.len() as u64,
        embedding_dim,
    );

    // 2. 填充元数据
    let metadata = serde_json::json!({
        "format": "ruv-neural-memory",
        "version": "0.1.0",
        "num_embeddings": embeddings.len(),
        "embedding_dim": embedding_dim,
        "capacity": store.capacity(),
    });
    rvf.metadata = metadata;

    // 3. 序列化嵌入数据
    let data = bincode::serialize(&embeddings)
        .map_err(|e| RuvNeuralError::Serialization(format!("bincode encode: {}", e)))?;
    rvf.data = data;

    // 4. 写入文件
    let mut file = std::fs::File::create(path)
        .map_err(|e| RuvNeuralError::Serialization(format!("create file: {}", e)))?;
    rvf.write_to(&mut file)?;
    Ok(())
}
```

### RVF 加载流程

```rust
pub fn load_rvf(path: &str) -> Result<NeuralMemoryStore> {
    // 1. 打开并读取 RVF 文件
    let mut file = std::fs::File::open(path)
        .map_err(|e| RuvNeuralError::Serialization(format!("open file: {}", e)))?;
    let rvf = RvfFile::read_from(&mut file)?;

    // 2. 验证数据类型
    if rvf.header.data_type != RvfDataType::NeuralEmbedding {
        return Err(RuvNeuralError::Serialization(format!(
            "Expected NeuralEmbedding data type, got {:?}",
            rvf.header.data_type
        )));
    }

    // 3. 提取容量（默认 10000）
    let capacity = rvf
        .metadata
        .get("capacity")
        .and_then(|v| v.as_u64())
        .unwrap_or(10000) as usize;

    // 4. 反序列化嵌入
    let embeddings: Vec<NeuralEmbedding> = bincode::deserialize(&rvf.data)
        .map_err(|e| RuvNeuralError::Serialization(format!("bincode decode: {}", e)))?;

    // 5. 重建存储
    let mut store = NeuralMemoryStore::new(capacity);
    for emb in embeddings {
        store.store(emb)?;
    }

    Ok(store)
}
```

## 关键代码路径与文件引用

### 函数映射

| 函数 | 格式 | 操作 | 行号 |
|------|------|------|------|
| `save_store` | Bincode | 保存 | 22-36 |
| `load_store` | Bincode | 加载 | 38-52 |
| `save_rvf` | RVF | 保存 | 54-86 |
| `load_rvf` | RVF | 加载 | 88-120 |

### RVF 文件格式结构

```
+----------------------------------+
| RVF Header (22 bytes)            |
| - magic: [u8; 4] = b"RVF\x01"    |
| - version: u8 = 1                |
| - data_type: u8 (tag)            |
| - num_entries: u64               |
| - embedding_dim: u32             |
| - metadata_json_len: u32         |
+----------------------------------+
| Metadata JSON (variable)         |
+----------------------------------+
| Binary Payload (bincode data)    |
+----------------------------------+
```

### 测试覆盖

| 测试用例 | 验证内容 | 行号 |
|----------|----------|------|
| `bincode_round_trip` | Bincode 序列化/反序列化一致性 | 144-163 |
| `rvf_round_trip` | RVF 格式读写一致性 | 165-186 |

### 测试辅助函数

```rust
fn make_embedding(vector: Vec<f64>, timestamp: f64) -> NeuralEmbedding {
    NeuralEmbedding::new(
        vector,
        timestamp,
        EmbeddingMetadata {
            subject_id: Some("subj1".to_string()),
            session_id: None,
            cognitive_state: Some(CognitiveState::Focused),
            source_atlas: Atlas::Schaefer100,
            embedding_method: "spectral".to_string(),
        },
    ).unwrap()
}
```

## 依赖与外部交互

### 外部依赖

```rust
use ruv_neural_core::embedding::NeuralEmbedding;
use ruv_neural_core::error::{Result, RuvNeuralError};
use ruv_neural_core::rvf::{RvfDataType, RvfFile, RvfHeader};
use serde::{Deserialize, Serialize};
use crate::store::NeuralMemoryStore;
```

### 核心类型使用

| 类型 | 来源 | 用途 |
|------|------|------|
| `NeuralEmbedding` | `ruv_neural_core::embedding` | 嵌入数据 |
| `RvfFile` | `ruv_neural_core::rvf` | RVF 文件结构 |
| `RvfHeader` | `ruv_neural_core::rvf` | RVF 文件头 |
| `RvfDataType` | `ruv_neural_core::rvf` | 数据类型标记 |
| `NeuralMemoryStore` | `crate::store` | 存储目标 |

### 调用关系

**公开接口：**
```rust
// lib.rs
pub use persistence::{load_rvf, load_store, save_rvf, save_store};
```

**使用示例：**
```rust
use ruv_neural_memory::{save_store, load_store, save_rvf, load_rvf};

// Bincode 格式
save_store(&store, "/tmp/memory.bin")?;
let loaded = load_store("/tmp/memory.bin")?;

// RVF 格式
save_rvf(&store, "/tmp/memory.rvf")?;
let loaded = load_rvf("/tmp/memory.rvf")?;
```

## 风险、边界与改进建议

### 已知限制

1. **索引丢失**: 保存时不保留 HNSW 索引，加载后需重建
2. **会话元数据**: 不保存 `SessionMemory` 的会话信息
3. **文件覆盖**: 保存时直接覆盖，无原子写入机制
4. **大文件处理**: 一次性读取整个文件到内存
5. **无压缩**: 未实现数据压缩，大存储体积可能较大

### 边界条件

| 场景 | 行为 |
|------|------|
| 空存储保存 | 生成有效空文件 |
| 加载不存在的文件 | 返回 `RuvNeuralError::Serialization` |
| RVF 类型不匹配 | 返回错误（期望 NeuralEmbedding） |
| 容量元数据缺失 | 使用默认值 10000 |
| 维度不一致的嵌入 | 由 `store.store()` 返回错误 |

### 改进建议

1. **原子写入**:
   ```rust
   pub fn save_store_atomic(store: &NeuralMemoryStore, path: &str) -> Result<()> {
       let temp_path = format!("{}.tmp", path);
       save_store(store, &temp_path)?;
       std::fs::rename(&temp_path, path)?; // 原子替换
       Ok(())
   }
   ```

2. **压缩支持**:
   ```rust
   #[cfg(feature = "compression")]
   pub fn save_store_compressed(store: &NeuralMemoryStore, path: &str) -> Result<()> {
       use flate2::write::GzEncoder;
       // 使用 gzip/zstd 压缩
   }
   ```

3. **流式加载**:
   ```rust
   pub fn load_store_streaming(path: &str, batch_size: usize) 
       -> impl Iterator<Item = Result<NeuralEmbedding>> {
       // 支持大文件的流式处理
   }
   ```

4. **HNSW 索引持久化**:
   ```rust
   pub fn save_store_with_index(store: &NeuralMemoryStore, index: &HnswIndex, path: &str) 
       -> Result<()> {
       // 同时保存存储和索引
   }
   ```

5. **增量保存**:
   ```rust
   pub fn append_to_store(path: &str, embeddings: &[NeuralEmbedding]) -> Result<()> {
       // 支持追加模式，避免重写整个文件
   }
   ```

6. **会话支持**:
   ```rust
   pub fn save_session(memory: &SessionMemory, path: &str) -> Result<()> {
       // 保存完整的会话信息
   }
   ```

7. **校验和**:
   ```rust
   // 在 RVF 中添加 CRC32 校验
   rvf.header.checksum = calculate_crc(&rvf.data);
   ```

### 格式兼容性

当前 RVF 版本为 1，未来升级考虑：
- 保持向后兼容的读取能力
- 版本检测和迁移逻辑
- 弃用警告机制
