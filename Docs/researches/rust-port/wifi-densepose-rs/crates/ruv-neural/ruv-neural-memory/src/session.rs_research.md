# session.rs 深度研究文档

## 场景与职责

`session.rs` 实现基于会话的神经记忆管理，将嵌入向量按记录会话进行逻辑分组。该模块是临床和研究场景的核心组件，支持按受试者和会话维度组织神经数据。

**核心职责：**
- 管理记录会话的生命周期（开始/结束）
- 按会话分组存储嵌入向量
- 跟踪会话元数据（时间、受试者、认知状态）
- 支持跨会话的受试者历史查询

**应用场景：**
- 临床神经监测会话管理
- 实验数据按 session 组织
- 多受试者研究数据隔离
- 认知状态变化追踪

## 功能点目的

### 1. 会话元数据 (`SessionMetadata`)

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SessionMetadata {
    pub session_id: String,           // 唯一标识
    pub subject_id: String,           // 受试者
    pub start_time: f64,              // 开始时间戳
    pub end_time: Option<f64>,        // 结束时间戳（None=活跃）
    pub num_embeddings: usize,        // 嵌入数量
    pub cognitive_states_observed: Vec<CognitiveState>, // 观察到的状态
}
```

提供丰富的会话信息，支持审计和分析。

### 2. 会话记忆管理器 (`SessionMemory`)

```rust
pub struct SessionMemory {
    store: NeuralMemoryStore,                    // 底层存储
    current_session: Option<String>,             // 当前活跃会话
    session_metadata: HashMap<String, SessionMetadata>,
    session_indices: HashMap<String, Vec<usize>>, // 会话→索引映射
    session_counter: u64,                        // ID 生成计数器
}
```

在 `NeuralMemoryStore` 之上添加会话抽象层。

### 3. 会话生命周期管理

```rust
pub fn start_session(&mut self, subject_id: &str) -> String
pub fn end_session(&mut self)
```

- 自动结束之前的活跃会话
- 生成格式化的会话 ID (`session-0001`)
- 自动从最后嵌入的时间戳推断结束时间

### 4. 会话感知存储

```rust
pub fn store(&mut self, embedding: NeuralEmbedding) -> Result<usize>
```

- 要求必须有活跃会话
- 自动更新会话元数据
- 跟踪观察到的认知状态

### 5. 查询接口

```rust
pub fn get_session_history(&self, session_id: &str) -> Vec<&NeuralEmbedding>
pub fn get_subject_history(&self, subject_id: &str) -> Vec<&NeuralEmbedding>
pub fn get_session_metadata(&self, session_id: &str) -> Option<&SessionMetadata>
```

支持多维度数据检索。

## 具体技术实现

### 会话 ID 生成

使用简单的递增计数器生成可读 ID：

```rust
self.session_counter += 1;
let session_id = format!("session-{:04}", self.session_counter);
```

格式：`session-0001`, `session-0002`, ...

### 会话开始流程

```rust
pub fn start_session(&mut self, subject_id: &str) -> String {
    // 1. 结束当前会话（如果有）
    if self.current_session.is_some() {
        self.end_session();
    }

    // 2. 生成新会话 ID
    self.session_counter += 1;
    let session_id = format!("session-{:04}", self.session_counter);

    // 3. 创建元数据
    let metadata = SessionMetadata {
        session_id: session_id.clone(),
        subject_id: subject_id.to_string(),
        start_time: 0.0, // 将在第一个嵌入时更新
        end_time: None,
        num_embeddings: 0,
        cognitive_states_observed: Vec::new(),
    };

    // 4. 注册会话
    self.session_metadata.insert(session_id.clone(), metadata);
    self.session_indices.insert(session_id.clone(), Vec::new());
    self.current_session = Some(session_id.clone());

    session_id
}
```

### 会话结束流程

```rust
pub fn end_session(&mut self) {
    if let Some(ref session_id) = self.current_session.clone() {
        if let Some(meta) = self.session_metadata.get_mut(session_id) {
            // 从最后嵌入的时间戳推断结束时间
            if let Some(indices) = self.session_indices.get(session_id) {
                if let Some(&last_idx) = indices.last() {
                    if let Some(emb) = self.store.get(last_idx) {
                        meta.end_time = Some(emb.timestamp);
                    }
                }
            }
        }
    }
    self.current_session = None;
}
```

### 嵌入存储流程

```rust
pub fn store(&mut self, embedding: NeuralEmbedding) -> Result<usize> {
    // 1. 验证活跃会话
    let session_id = self
        .current_session
        .clone()
        .ok_or_else(|| RuvNeuralError::Memory("No active session".into()))?;

    let timestamp = embedding.timestamp;
    let state = embedding.metadata.cognitive_state;
    
    // 2. 存储到底层存储
    let idx = self.store.store(embedding)?;

    // 3. 更新会话元数据
    if let Some(meta) = self.session_metadata.get_mut(&session_id) {
        if meta.num_embeddings == 0 {
            meta.start_time = timestamp; // 首次嵌入设置开始时间
        }
        meta.num_embeddings += 1;

        // 跟踪认知状态
        if let Some(s) = state {
            if !meta.cognitive_states_observed.contains(&s) {
                meta.cognitive_states_observed.push(s);
            }
        }
    }

    // 4. 记录索引映射
    if let Some(indices) = self.session_indices.get_mut(&session_id) {
        indices.push(idx);
    }

    Ok(idx)
}
```

### 会话历史查询

```rust
pub fn get_session_history(&self, session_id: &str) -> Vec<&NeuralEmbedding> {
    match self.session_indices.get(session_id) {
        Some(indices) => indices
            .iter()
            .filter_map(|&i| self.store.get(i))
            .collect(),
        None => Vec::new(),
    }
}
```

通过索引映射高效检索，避免全表扫描。

### 受试者历史查询

```rust
pub fn get_subject_history(&self, subject_id: &str) -> Vec<&NeuralEmbedding> {
    self.store.query_by_subject(subject_id)
}
```

复用底层存储的 subject 索引功能。

## 关键代码路径与文件引用

### API 方法映射

| 方法 | 功能 | 行号 |
|------|------|------|
| `new` | 创建会话记忆 | 44-54 |
| `start_session` | 开始新会话 | 56-83 |
| `end_session` | 结束当前会话 | 85-100 |
| `store` | 存储嵌入（需活跃会话） | 102-134 |
| `get_session_history` | 获取会话历史 | 136-145 |
| `get_subject_history` | 获取受试者历史 | 147-150 |
| `get_session_metadata` | 获取会话元数据 | 152-155 |
| `current_session_id` | 获取当前会话 ID | 157-160 |
| `store_ref` | 访问底层存储 | 162-165 |

### 测试覆盖

| 测试用例 | 验证内容 | 行号 |
|----------|----------|------|
| `session_lifecycle` | 完整会话生命周期 | 189-221 |
| `store_without_session_fails` | 无会话存储失败 | 223-228 |
| `multiple_sessions` | 多会话隔离 | 230-252 |
| `starting_new_session_ends_previous` | 自动结束前一个会话 | 254-267 |

### 测试辅助函数

```rust
fn make_embedding(vector: Vec<f64>, subject: &str, timestamp: f64) -> NeuralEmbedding {
    NeuralEmbedding::new(
        vector,
        timestamp,
        EmbeddingMetadata {
            subject_id: Some(subject.to_string()),
            session_id: None,
            cognitive_state: Some(CognitiveState::Rest),
            source_atlas: Atlas::Schaefer100,
            embedding_method: "test".to_string(),
        },
    ).unwrap()
}
```

## 依赖与外部交互

### 外部依赖

```rust
use std::collections::HashMap;
use serde::{Deserialize, Serialize};
use ruv_neural_core::embedding::NeuralEmbedding;
use ruv_neural_core::error::{Result, RuvNeuralError};
use ruv_neural_core::topology::CognitiveState;
use crate::store::NeuralMemoryStore;
```

### 核心类型使用

| 类型 | 来源 | 用途 |
|------|------|------|
| `NeuralEmbedding` | `ruv_neural_core::embedding` | 嵌入数据 |
| `CognitiveState` | `ruv_neural_core::topology` | 认知状态枚举 |
| `NeuralMemoryStore` | `crate::store` | 底层存储 |
| `RuvNeuralError` | `ruv_neural_core::error` | 错误类型 |

### 调用关系

**公开接口：**
```rust
// lib.rs
pub use session::{SessionMemory, SessionMetadata};
```

**使用示例：**
```rust
use ruv_neural_memory::SessionMemory;

let mut memory = SessionMemory::new(1000);

// 开始会话
let session_id = memory.start_session("subject-001");

// 存储嵌入
memory.store(embedding)?;

// 结束会话
memory.end_session();

// 查询历史
let history = memory.get_session_history(&session_id);
```

**与其他模块协作：**
```
SessionMemory
├── NeuralMemoryStore (底层存储)
├── LongitudinalTracker (可组合进行趋势分析)
└── persistence (可扩展支持会话级持久化)
```

## 风险、边界与改进建议

### 已知限制

1. **会话索引失效**: 当底层存储发生淘汰时，会话索引可能指向无效位置
2. **无持久化**: 会话元数据和映射关系不保存到磁盘
3. **会话 ID 冲突**: 计数器重置后可能产生重复 ID
4. **内存增长**: 元数据和索引映射随会话数线性增长
5. **无嵌套会话**: 不支持会话内的子会话

### 边界条件

| 场景 | 行为 |
|------|------|
| 无活跃会话时存储 | 返回 `RuvNeuralError::Memory` |
| 查询不存在的会话 | 返回空 Vec |
| 开始新会话时已有活跃会话 | 自动结束前一个 |
| 结束无活跃会话 | 静默无操作 |
| 空会话结束 | end_time = None |

### 改进建议

1. **索引有效性检查**:
   ```rust
   pub fn get_session_history(&self, session_id: &str) -> Vec<&NeuralEmbedding> {
       // 添加边界检查，过滤无效索引
       indices.iter()
           .filter(|&&i| i < self.store.len()) // 新增检查
           .filter_map(|&i| self.store.get(i))
           .collect()
   }
   ```

2. **持久化支持**:
   ```rust
   #[derive(Serialize, Deserialize)]
   pub struct SessionMemory {
       // 添加 serde 支持
   }
   
   pub fn save_sessions(&self, path: &str) -> Result<()> {
       // 保存会话元数据和索引映射
   }
   ```

3. **UUID 会话 ID**:
   ```rust
   use uuid::Uuid;
   
   let session_id = format!("session-{}", Uuid::new_v4());
   ```

4. **会话归档**:
   ```rust
   pub fn archive_session(&mut self, session_id: &str) -> Result<ArchivedSession> {
       // 将会话数据移出内存，保留元数据
   }
   ```

5. **嵌套会话**:
   ```rust
   pub struct SessionMemory {
       session_stack: Vec<String>, // 支持会话栈
       // ...
   }
   
   pub fn push_subsession(&mut self, name: &str) -> String
   pub fn pop_subsession(&mut self)
   ```

6. **会话事件日志**:
   ```rust
   pub enum SessionEvent {
       Started { session_id: String, subject_id: String },
       EmbeddingStored { session_id: String, index: usize },
       StateObserved { session_id: String, state: CognitiveState },
       Ended { session_id: String, duration: f64 },
   }
   ```

7. **批量导入导出**:
   ```rust
   pub fn import_session(&mut self, metadata: SessionMetadata, 
                         embeddings: Vec<NeuralEmbedding>) -> Result<()>
   ```

### 架构建议

当前设计将会话管理耦合在 `SessionMemory` 中，可考虑：

```rust
// 分离会话管理和存储
pub struct SessionManager {
    sessions: HashMap<String, Session>,
    current: Option<String>,
}

pub struct SessionStore {
    store: NeuralMemoryStore,
    manager: SessionManager,
}
```

这种分离使会话管理可独立测试和复用。
