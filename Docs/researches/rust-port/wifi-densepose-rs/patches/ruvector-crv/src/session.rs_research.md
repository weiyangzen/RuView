# session.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/patches/ruvector-crv/src/session.rs`
- **大小**: 19,932 bytes (本批次最大文件)
- **所属 crate**: ruvector-crv v0.1.1
- **用途**: CRV 会话管理器实现，协调6个阶段的编码器

---

## 场景与职责

### 业务场景

`session.rs` 实现了 CRV (Coordinate Remote Viewing) 协议的核心编排层。在远程观察应用中：

1. **多观察者协作**: 多个观察者独立观察同一目标坐标，系统需要管理每个观察者的会话
2. **阶段性数据积累**: 每个会话按 I→VI 阶段渐进收集数据，后期阶段依赖前期数据
3. **跨会话验证**: 通过比较不同观察者对同一目标的感知，识别可靠的信号线数据
4. **AOL 检测**: 检测并分离分析覆盖（Analytical Overlay），避免认知偏见污染数据

### 核心职责

`CrvSessionManager` 是系统的中央协调器：

1. **会话生命周期管理**: 创建、查询、删除会话
2. **阶段数据编排**: 将数据路由到对应的 stage encoder
3. **嵌入向量存储**: 维护每个会话的嵌入向量序列（有向无环图 DAG）
4. **跨会话收敛分析**: 实现多观察者一致性检测算法
5. **元数据管理**: 支持附加任意 JSON 元数据到会话条目

---

## 功能点目的

### 1. 会话数据结构

```rust
/// A complete CRV session with all stage data.
#[derive(Debug)]
struct Session {
    id: SessionId,              // 会话标识
    coordinate: TargetCoordinate, // 目标坐标
    entries: Vec<SessionEntry>, // 阶段条目序列
}

/// A session entry stored in the session graph.
#[derive(Debug, Clone)]
struct SessionEntry {
    embedding: Vec<f32>,        // 嵌入向量
    stage: u8,                  // 阶段号 (1-6)
    entry_index: usize,         // 阶段内条目索引
    metadata: HashMap<String, serde_json::Value>,
    timestamp_ms: u64,
}
```

**设计决策**:
- 使用 `Vec<SessionEntry>` 而非按阶段分组，保持时间顺序
- 每个条目独立记录 `stage` 和 `entry_index`，支持同一阶段的多条数据
- `timestamp_ms` 当前固定为 0，预留用于未来时间序列分析

### 2. 编码器协调

```rust
pub struct CrvSessionManager {
    config: CrvConfig,
    stage_i: StageIEncoder,      // Poincaré ball 嵌入
    stage_ii: StageIIEncoder,    // 多注意力头
    stage_iii: StageIIIEncoder,  // GNN
    stage_iv: StageIVEncoder,    // SNN
    stage_v: StageVEngine,       // 可微搜索
    stage_vi: StageVIModeler,    // MinCut 分区
    sessions: HashMap<SessionId, Session>,
}
```

**初始化流程** (`new` 方法):
1. 从配置读取维度参数
2. 初始化所有6个 stage encoder
3. 创建空会话映射

### 3. 阶段数据添加方法

| 方法 | 阶段 | 输入 | 输出 | 核心操作 |
|------|------|------|------|----------|
| `add_stage_i` | I | `StageIData` | `Vec<f32>` | 编码 ideogram → 存储嵌入 |
| `add_stage_ii` | II | `StageIIData` | `Vec<f32>` | 编码感官印象 → 存储嵌入 |
| `add_stage_iii` | III | `StageIIIData` | `Vec<f32>` | 编码空间草图 → 存储嵌入 |
| `add_stage_iv` | IV | `StageIVData` | `Vec<f32>` | 编码情感数据 → 存储嵌入 |
| `run_stage_v` | V | 探查查询列表 | `StageVData` | 可微搜索 + 交叉引用 |
| `run_stage_vi` | VI | - | `StageVIData` | MinCut 分区所有数据 |

**通用模式**:
```rust
pub fn add_stage_x(&mut self, session_id: &str, data: &StageXData) -> CrvResult<Vec<f32>> {
    let embedding = self.stage_x.encode(data)?;  // 编码
    self.add_entry(session_id, stage, embedding.clone(), HashMap::new())?;  // 存储
    Ok(embedding)
}
```

### 4. 跨会话收敛分析

**算法** (`find_convergence` 方法):

```rust
pub fn find_convergence(
    &self,
    coordinate: &str,
    min_similarity: f32,
) -> CrvResult<ConvergenceResult>
```

**步骤**:
1. 收集目标坐标的所有会话
2. 双重循环比较所有会话对
3. 逐阶段比较嵌入向量的余弦相似度
4. 记录超过阈值的匹配
5. 计算共识嵌入（收敛嵌入的均值）

**复杂度**: O(S² × E² × D)，其中 S=会话数, E=每会话条目数, D=维度

**优化空间**: 当前实现使用暴力比较，大规模数据时应考虑：
- HNSW 近似最近邻搜索
- 向量数据库索引
- 并行化比较

### 5. 内部条目管理

```rust
fn add_entry(
    &mut self,
    session_id: &str,
    stage: u8,
    embedding: Vec<f32>,
    metadata: HashMap<String, serde_json::Value>,
) -> CrvResult<()>
```

**关键逻辑**:
- 自动计算 `entry_index`（该阶段的已有条目数）
- 验证会话存在性
- 追加到 `entries` 向量

---

## 具体技术实现

### 关键算法详解

#### Stage V 探查算法

```rust
pub fn run_stage_v(
    &mut self,
    session_id: &str,
    probe_queries: &[(&str, u8, Vec<f32>)], // (查询文本, 目标阶段, 查询嵌入)
    k: usize,
) -> CrvResult<StageVData>
```

**流程**:
1. 获取会话的所有嵌入
2. 对每个查询：
   - 筛选目标阶段的候选条目
   - 调用 `stage_v.probe()` 执行可微搜索
   - 记录探查结果
3. 交叉引用所有阶段对 (1-2, 1-3, 1-4, 2-3, 2-4, 3-4)
4. 编码 Stage V 结果并添加到会话

**用途**: 允许观察者针对特定阶段数据提问，如"Stage II 中关于纹理的描述与 Stage III 的哪个元素相关？"

#### Stage VI 分区算法

```rust
pub fn run_stage_vi(&mut self, session_id: &str) -> CrvResult<StageVIData>
```

**流程**:
1. 收集会话的所有嵌入和阶段标签
2. 调用 `stage_vi.partition()` 执行 MinCut 分区
3. 编码 Stage VI 结果并添加到会话

**输出**: `StageVIData` 包含目标的不同方面（partitions），每个方面有：
- 标签（如 "primary-aspect"）
- 成员条目列表
- 质心嵌入
- 分离强度

### 数据流图

```
StageIData ──┐
StageIIData ─┼──> CrvSessionManager ──> SessionEntry ──> Session.entries
StageIIIData─┤        │
StageIVData ─┘        │
                      ▼
              Stage I-VI Encoders
                      │
                      ▼
              Vec<f32> embeddings
```

### 并发考虑

当前实现：**非线程安全**

```rust
pub struct CrvSessionManager {
    // ...
    sessions: HashMap<SessionId, Session>,  // 非并发安全
}
```

**限制**:
- 没有 `Sync` 实现
- `&mut self` 要求所有修改方法
- 多线程使用需要外部 `Arc<Mutex<_>>` 或 `RwLock`

---

## 关键代码路径与文件引用

### 内部调用链

```
CrvSessionManager::new
├── StageIEncoder::new (stage_i.rs:34)
├── StageIIEncoder::new (stage_ii.rs:41)
├── StageIIIEncoder::new (stage_iii.rs:31)
├── StageIVEncoder::new (stage_iv.rs:37)
├── StageVEngine::new (stage_v.rs:29)
└── StageVIModeler::new (stage_vi.rs:30)

CrvSessionManager::add_stage_i
├── StageIEncoder::encode (stage_i.rs:185)
│   └── StageIEncoder::encode_stroke (stage_i.rs:87)
└── CrvSessionManager::add_entry (session.rs:446)

CrvSessionManager::find_convergence
└── cosine_similarity (ruvector_gnn::search)
```

### 错误处理路径

| 方法 | 可能的错误 | 来源 |
|------|------------|------|
| `create_session` | `EncodingError` | 会话已存在 |
| `add_stage_*` | `SessionNotFound`, `EmptyInput`, `DimensionMismatch` | 各 encoder |
| `run_stage_v` | `SessionNotFound`, `EmptyInput` | 验证和 stage_v |
| `find_convergence` | `EmptyInput` | 会话数 < 2 |

---

## 依赖与外部交互

### 外部 Crate 使用

| Crate | 使用位置 | 用途 |
|-------|----------|------|
| ruvector_gnn | `find_convergence` | `cosine_similarity` 计算 |
| serde_json | `SessionEntry.metadata` | JSON 元数据存储 |

### 标准库依赖

```rust
use std::collections::HashMap;
```

- `HashMap<SessionId, Session>`: O(1) 会话查找
- `Vec<SessionEntry>`: 顺序存储条目

---

## 风险、边界与改进建议

### 当前风险

1. **内存泄漏风险**: 会话数据只增不减，长期运行服务需要显式调用 `remove_session`
2. **哈希冲突**: `SessionId` 是 `String`，恶意构造的长字符串可能影响性能
3. **时间戳未实现**: `timestamp_ms` 始终为 0，影响时间序列分析
4. **无持久化**: 进程重启数据丢失

### 边界情况处理

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| 空会话列表收敛 | 返回 `EmptyInput` 错误 | ✅ 合理 |
| 单会话收敛 | 返回 `EmptyInput` 错误 | ✅ 合理 |
| 维度不匹配 | 在相似度计算中跳过 | ⚠️ 静默忽略可能隐藏问题 |
| 空嵌入向量 | `cosine_similarity` 返回 0 | ⚠️ 应报错 |
| 重复会话 ID | 返回 `EncodingError` | ✅ 合理 |

### 测试覆盖分析

| 测试 | 覆盖场景 | 质量 |
|------|----------|------|
| test_session_creation | 基本创建 | ✅ |
| test_add_stage_i | Stage I 数据添加 | ✅ |
| test_add_stage_ii | Stage II 数据添加 | ✅ |
| test_full_session_flow | I+II+IV 组合 | ⚠️ 缺少 III, V, VI |
| test_duplicate_session | 重复 ID 检测 | ✅ |
| test_session_not_found | 不存在会话 | ✅ |
| test_remove_session | 删除功能 | ✅ |

**缺失测试**:
- `find_convergence` 无直接测试
- `run_stage_v` 无直接测试
- `run_stage_vi` 无直接测试
- 并发访问测试
- 大规模数据性能测试

### 改进建议

1. **添加时间戳支持**:
   ```rust
   fn add_entry(...) {
       let timestamp_ms = std::time::SystemTime::now()
           .duration_since(std::time::UNIX_EPOCH)
           .unwrap()
           .as_millis() as u64;
       // ...
   }
   ```

2. **添加会话过期机制**:
   ```rust
   pub fn cleanup_expired(&mut self, max_age_ms: u64) {
       let now = current_timestamp();
       self.sessions.retain(|_, session| {
           session.entries.last()
               .map(|e| now - e.timestamp_ms < max_age_ms)
               .unwrap_or(true)
       });
   }
   ```

3. **添加批量操作**:
   ```rust
   pub fn add_stage_i_batch(
       &mut self,
       entries: Vec<(SessionId, StageIData)>,
   ) -> Vec<CrvResult<Vec<f32>>> {
       // 并行处理多个条目
   }
   ```

4. **添加导出功能**:
   ```rust
   pub fn export_session(&self, session_id: &str) -> CrvResult<serde_json::Value>;
   pub fn import_session(&mut self, data: serde_json::Value) -> CrvResult<SessionId>;
   ```

5. **改进收敛算法**:
   ```rust
   // 使用近似最近邻加速
   pub fn find_convergence_fast(
       &self,
       coordinate: &str,
       min_similarity: f32,
   ) -> CrvResult<ConvergenceResult> {
       // 构建 HNSW 索引
       // 近似最近邻搜索
   }
   ```

6. **添加事件系统**:
   ```rust
   pub enum CrvEvent {
       SessionCreated { id: SessionId, coordinate: TargetCoordinate },
       EntryAdded { session_id: SessionId, stage: u8, index: usize },
       ConvergenceDetected { coordinate: TargetCoordinate, score: f32 },
   }
   
   pub fn subscribe(&mut self, callback: Box<dyn Fn(CrvEvent)>) -> SubscriptionId;
   ```

7. **添加指标收集**:
   ```rust
   pub struct SessionMetrics {
       pub total_sessions: usize,
       pub total_entries: usize,
       pub entries_per_stage: [usize; 6],
       pub avg_embeddings_per_session: f32,
   }
   
   pub fn metrics(&self) -> SessionMetrics;
   ```

8. **改进错误信息**:
   ```rust
   CrvError::SessionNotFound { 
       session_id: String,
       available: Vec<String>, // 建议相似的会话ID
   }
   ```
