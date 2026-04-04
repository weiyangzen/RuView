# rvf_pipeline.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/rvf_pipeline.rs`
- **大小**: 35,864 bytes
- **所属模块**: wifi-densepose-sensing-server
- **关联 ADR**: ADR-023 Phases 7-8

---

## 一、场景与职责

### 1.1 模块定位
`rvf_pipeline.rs` 是 WiFi-DensePose 感知服务器的 **扩展 RVF 构建管道** 实现，基于基础 `rvf_container` 模块之上，添加了以下高级功能：
- HNSW 索引（稀疏神经元路由）
- 覆盖图（Overlay Graph）结构
- SONA 环境适应配置
- 渐进式加载（Progressive Loading）

### 1.2 核心职责
1. **模型打包**: 将模型权重、HNSW索引、覆盖图、量化信息、SONA配置等打包为单一 RVF 二进制文件
2. **渐进加载**: 支持三层渐进式模型加载（Layer A/B/C），实现快速启动与完整精度的平衡
3. **环境适应**: 集成 SONA (Self-Optimizing Neural Adapter) 多环境配置支持
4. **图结构序列化**: 预计算 min-cut 图结构的序列化与反序列化

---

## 二、功能点目的

### 2.1 段类型常量定义
```rust
pub const SEG_INDEX: u8 = 0x02;           // HNSW 索引层
pub const SEG_OVERLAY: u8 = 0x03;         // 预计算 min-cut 图结构
pub const SEG_AGGREGATE_WEIGHTS: u8 = 0x36; // SONA LoRA deltas
pub const SEG_CRYPTO: u8 = 0x0C;          // 完整性签名
pub const SEG_WASM: u8 = 0x10;            // WASM 推理引擎
pub const SEG_DASHBOARD: u8 = 0x11;       // 嵌入式 UI 仪表板资源
```

**设计目的**: 扩展 RVF 格式以支持 WiFi-DensePose 特有的数据结构，同时保持与基础格式的兼容性。

### 2.2 HNSW 索引 (Hierarchical Navigable Small World)
**目的**: 为稀疏推理提供高效的神经元路由索引，支持近似最近邻搜索。

**核心结构**:
- `HnswNode`: 单个节点包含 ID、邻居列表、向量
- `HnswLayer`: 单层图结构
- `HnswIndex`: 完整索引，包含多层、入口点、构建参数

### 2.3 覆盖图 (OverlayGraph)
**目的**: 预计算 subcarrier/antenna/body 三种图结构的 min-cut 分区，用于隐私保护和计算优化。

**包含图类型**:
- `subcarrier_graph`: 子载波间关系图
- `antenna_graph`: 天线阵列关系图  
- `body_graph`: 人体关键点关系图
- `mincut_partitions`: 敏感/非敏感分区结果

### 2.4 渐进式加载器 (ProgressiveLoader)
**目的**: 解决边缘设备模型加载延迟问题，实现 <5ms 的即时启动。

**三层加载策略**:
| 层级 | 加载内容 | 目标延迟 | 用途 |
|------|---------|---------|------|
| Layer A | Manifest + 索引 | <5ms | 即时启动、UI 响应 |
| Layer B | 热神经元权重子集 | 中等 | 快速推理启动 |
| Layer C | 完整权重 + 图结构 | 完整 | 全精度推理 |

---

## 三、具体技术实现

### 3.1 HNSW 索引序列化格式

**Wire Format (Little-Endian)**:
```
[entry_point: u64][ef_construction: u64][m: u64][n_layers: u32]
per layer:
  [n_nodes: u32]
  per node:
    [id: u64][n_neighbors: u32][neighbors: u64*n][vec_len: u32][vector: f32*vec_len]
```

**关键代码** (`HnswIndex::to_bytes` / `from_bytes`):
- 使用小端序保证跨平台兼容性
- 动态容量预分配优化序列化性能
- 边界检查防止缓冲区溢出

### 3.2 覆盖图序列化

**序列化顺序**:
1. Subcarrier 邻接表
2. Antenna 邻接表  
3. Body 邻接表
4. Min-cut 分区列表

**邻接表格式**:
```
[n_nodes: u32][n_edges: u32]
per edge: [src: u64][dst: u64][weight: f32]
```

### 3.3 RvfModelBuilder 构建流程

```rust
pub fn build(&self) -> Result<Vec<u8>, String> {
    let mut rvf = RvfBuilder::new();
    
    // 1. Manifest
    rvf.add_manifest(&self.model_name, &self.version, "RvfModelBuilder output");
    
    // 2. Weights
    if let Some(ref w) = self.weights { rvf.add_weights(w); }
    
    // 3. HNSW index segment
    if let Some(ref idx) = self.hnsw { rvf.add_raw_segment(SEG_INDEX, &idx.to_bytes()); }
    
    // 4. Overlay graph segment
    if let Some(ref ov) = self.overlay { rvf.add_raw_segment(SEG_OVERLAY, &ov.to_bytes()); }
    
    // 5-10. 其他段...
    
    Ok(rvf.build())
}
```

**构建阶段**:
1. Manifest (模型元数据)
2. 权重向量
3. HNSW 索引
4. 覆盖图
5. 量化信息
6. SONA 聚合权重
7. 训练证明 (Witness)
8. 生命体征配置
9. 模型配置文件
10. 加密占位符

### 3.4 渐进式加载实现

**Layer A 加载** (目标 <5ms):
```rust
pub fn load_layer_a(&mut self) -> Result<LayerAData, String> {
    let manifest = self.reader.manifest().unwrap_or_default();
    // 仅解析 manifest，不加载权重
    self.layer_a_loaded = true;
    Ok(LayerAData { manifest, model_name, version, n_segments })
}
```

**Layer B 加载** (热神经元):
```rust
pub fn load_layer_b(&mut self) -> Result<LayerBData, String> {
    // 从 HNSW 索引提取 layer 0 节点作为热神经元
    let hot_neuron_ids: Vec<usize> = self.reader.find_segment(SEG_INDEX)
        .and_then(|data| HnswIndex::from_bytes(data).ok())
        .map(|idx| idx.layers.first().map(|l| l.nodes.iter().map(|n| n.id).collect()).unwrap_or_default())
        .unwrap_or_default();
    
    // 提取对应权重子集
    let weights_subset = if hot_neuron_ids.is_empty() {
        // 回退：取前 25% 权重
        let n = all_w.len() / 4;
        all_w.iter().take(n.max(1)).copied().collect()
    } else {
        hot_neuron_ids.iter().filter_map(|&id| all_w.get(id).copied()).collect()
    };
    
    Ok(LayerBData { weights_subset, hot_neuron_ids })
}
```

### 3.5 SONA 配置集成

**Profile 存储格式** (JSON):
```json
{
    "env": "office-3f",
    "lora_a": [0.1, 0.2, ...],
    "lora_b": [0.3, 0.4, ...]
}
```

**多环境支持**:
- 每个环境对应一个 `SEG_AGGREGATE_WEIGHTS` 段
- 支持动态切换环境配置
- 通过 `sona_profile_names()` 列出可用配置

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖关系
```
rvf_pipeline.rs
├── rvf_container.rs (RvfBuilder, RvfReader, SegmentHeader)
│   ├── SEG_VEC, SEG_MANIFEST, SEG_QUANT, SEG_META, SEG_WITNESS, SEG_PROFILE
│   └── VitalSignConfig
└── sona.rs (SONA 适配器 - 被 RvfModelBuilder 引用)
```

### 4.2 关键数据结构关系
```
RvfModelBuilder
├── HnswIndex ──► HnswLayer ──► HnswNode
├── OverlayGraph ──► AdjacencyList + Partition
└── SONA profiles ──► (env_name, lora_a, lora_b)

ProgressiveLoader
├── LayerAData (manifest only)
├── LayerBData (hot weights subset)
└── LayerCData (full weights + overlay + sona)
```

### 4.3 段类型映射
| 段类型值 | 名称 | 来源模块 | 用途 |
|---------|------|---------|------|
| 0x01 | vec | rvf_container | 基础权重 |
| 0x02 | index | rvf_pipeline | HNSW 索引 |
| 0x03 | overlay | rvf_pipeline | 覆盖图 |
| 0x05 | manifest | rvf_container | 模型元数据 |
| 0x06 | quant | rvf_container | 量化信息 |
| 0x07 | meta | rvf_container | 额外元数据 |
| 0x0A | witness | rvf_container | 训练证明 |
| 0x0B | profile | rvf_container | 生命体征配置 |
| 0x0C | crypto | rvf_pipeline | 完整性签名 |
| 0x10 | wasm | rvf_pipeline | WASM 引擎 |
| 0x11 | dashboard | rvf_pipeline | UI 资源 |
| 0x36 | aggregate_weights | rvf_pipeline | SONA 配置 |

---

## 五、依赖与外部交互

### 5.1 外部依赖
| Crate | 用途 |
|-------|------|
| serde_json | SONA profile JSON 序列化 |
| std::path::Path | 文件路径处理 |

### 5.2 与 rvf_container 的交互
- **导入**: `RvfBuilder`, `RvfReader`
- **扩展**: 通过 `add_raw_segment()` 添加自定义段类型
- **依赖**: `VitalSignConfig` 结构体用于生命体征配置

### 5.3 调用方分析
| 调用方 | 用途 |
|--------|------|
| model_manager.rs | 通过 RvfReader 加载模型，激活 LoRA 配置 |
| lib.rs | 公开 `rvf_pipeline` 模块 |
| 测试模块 | 验证序列化/反序列化正确性 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 内存使用
- **问题**: HNSW 索引和覆盖图可能占用大量内存
- **影响**: 边缘设备上可能导致 OOM
- **缓解**: ProgressiveLoader 的分层加载机制

#### 风险 2: 序列化兼容性
- **问题**: 自定义二进制格式缺乏版本协商机制
- **影响**: 格式变更可能导致旧版本无法读取
- **现状**: 依赖 `SEGMENT_VERSION` 常量检查

#### 风险 3: SONA Profile 完整性
- **问题**: JSON 序列化不验证 lora_a/lora_b 维度匹配
- **影响**: 加载后可能导致运行时错误

### 6.2 边界条件

| 边界场景 | 处理方式 |
|---------|---------|
| HNSW 索引为空 | `load_layer_b` 回退到前 25% 权重 |
| OverlayGraph 缺失 | `load_layer_c` 返回 `None` |
| SONA profile 解析失败 | 静默跳过，不中断加载 |
| 权重为空 | 正常处理，返回空向量 |
| 热神经元 ID 越界 | `filter_map` 过滤越界索引 |

### 6.3 改进建议

#### 建议 1: 添加格式版本协商
```rust
// 当前：硬编码版本检查
if header.version != SEGMENT_VERSION { return Err(...); }

// 建议：支持向后兼容的读取
match header.version {
    1 => parse_v1(data),
    2 => parse_v2(data),
    _ => Err("unsupported version".into()),
}
```

#### 建议 2: HNSW 索引压缩
- 当前：原始 f32 向量存储
- 建议：使用量化（INT8）或稀疏编码减少索引大小

#### 建议 3: 异步加载支持
- 当前：同步加载可能阻塞 UI 线程
- 建议：添加 `async` 加载接口，支持加载进度回调

#### 建议 4: SONA Profile 验证
```rust
pub fn add_sona_profile(&mut self, ...) -> Result<(), ValidationError> {
    // 验证维度匹配
    if lora_a.len() != lora_b.len() {
        return Err(ValidationError::DimensionMismatch);
    }
    // ...
}
```

#### 建议 5: 加密占位符实现
- 当前：`SEG_CRYPTO` 为空占位符
- 建议：实现基于 Ed25519 的模型签名验证

### 6.4 测试覆盖分析

| 测试类型 | 覆盖度 | 说明 |
|---------|-------|------|
| HNSW 序列化 | ✅ 完整 | 空层、多层的 round-trip 测试 |
| OverlayGraph | ✅ 完整 | 边、分区的序列化测试 |
| ModelBuilder | ✅ 完整 | 最小/完整构建场景 |
| ProgressiveLoader | ✅ 完整 | 三层加载、进度追踪 |
| 文件 I/O | ✅ 完整 | 临时文件 round-trip |
| 段类型唯一性 | ✅ 完整 | 与基础类型冲突检查 |
| 错误处理 | ⚠️ 部分 | 缺少损坏数据的恢复测试 |

---

## 七、总结

`rvf_pipeline.rs` 是 WiFi-DensePose 模型部署的核心组件，通过扩展 RVF 格式实现了：
1. **高效的稀疏推理支持**（HNSW 索引）
2. **隐私保护的图结构**（OverlayGraph）
3. **多环境适应**（SONA profiles）
4. **边缘友好的加载策略**（渐进式加载）

代码质量较高，测试覆盖充分，但在格式版本兼容性、异步加载、数据验证方面仍有改进空间。
