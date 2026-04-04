# fusion.rs 深度研究文档

## 场景与职责

`fusion.rs` 实现了 **MultistaticArray** 聚合根——这是 ViewpointFusion 有界上下文（Bounded Context）的领域驱动设计（DDD）核心。该模块是整个多静态 WiFi 感知系统的**编排中枢**，协调从原始 CSI 数据到融合嵌入的完整流水线。

### 核心职责

1. **聚合根管理**：维护多静态传感器阵列的生命周期
2. **流水线编排**：执行完整的融合流程（SNR 过滤 → 相干门控 → 注意力融合 → GDI 计算）
3. **事件溯源**：记录领域事件（Domain Events）用于审计和调试
4. **TDM 周期管理**：跟踪时分复用（Time-Division Multiplexing）周期

### 架构定位

```
┌─────────────────────────────────────────────────────────────┐
│                    MultistaticArray                          │
│                    (Aggregate Root)                          │
├─────────────────────────────────────────────────────────────┤
│  ViewpointEmbedding[] → CoherenceGate → CrossViewpointAttention │
│         ↓                      ↓                ↓           │
│    SNR Filter           Gate Open?         FusedEmbedding     │
│         ↓                      ↓                            │
│    GDI Compute ←────────  Event Log                         │
└─────────────────────────────────────────────────────────────┘
```

### 在系统中的位置

- **所属 crate**: `wifi-densepose-ruvector`
- **所属模块**: `viewpoint`
- **被依赖**: `lib.rs` 公开导出
- **ADR 参考**: ADR-031（ViewpointFusion 架构）

---

## 功能点目的

### 1. 融合流水线（Fusion Pipeline）

**5 阶段处理流程**：

```
1. SNR 过滤 ──→ 2. 相干门控 ──→ 3. 几何偏置 ──→ 4. 注意力融合 ──→ 5. GDI 计算
     │               │                │                │               │
     ▼               ▼                ▼                ▼               ▼
  剔除低质量    环境稳定性      视角空间关系      特征加权融合    几何质量评估
  视角 (<5dB)   检查            编码              & 聚合
```

### 2. 领域事件（Domain Events）

**事件类型**：
- `ViewpointCaptured`：视角嵌入接收
- `TdmCycleCompleted`：TDM 周期完成
- `FusionCompleted`：融合完成
- `CoherenceGateTriggered`：门控触发
- `GeometryUpdated`：阵列几何更新

**目的**：
- 支持事件溯源架构
- 便于调试和性能分析
- 为下游系统提供集成点

### 3. 配置管理（FusionConfig）

**可配置参数**：
- `embed_dim`：嵌入维度（默认 128，匹配 AETHER 输出）
- `coherence_threshold`：相干门控阈值（默认 0.7）
- `coherence_hysteresis`：滞后带（默认 0.05）
- `coherence_window`：滚动窗口大小（默认 50 帧）
- `w_angle`/`w_dist`/`d_ref`：几何偏置参数
- `min_snr_db`：最小信噪比（默认 5dB）

---

## 具体技术实现

### 关键数据结构

```rust
/// 多静态阵列聚合根
pub struct MultistaticArray {
    id: ArrayId,                           // 部署标识符
    viewpoints: Vec<ViewpointEmbedding>,   // 活跃视角嵌入
    attention: CrossViewpointAttention,    // 注意力模块
    coherence_state: CoherenceState,       // 相干状态跟踪
    coherence_gate: CoherenceGate,         // 相干门控
    config: FusionConfig,                  // 流水线配置
    cycle_count: u64,                      // TDM 周期计数器
    events: Vec<ViewpointFusionEvent>,     // 事件日志（有界）
    max_events: usize,                     // 最大事件保留数
}

/// 视角嵌入（带几何元数据）
pub struct ViewpointEmbedding {
    pub node_id: NodeId,       // 节点标识
    pub embedding: Vec<f32>,   // AETHER 嵌入向量
    pub azimuth: f32,          // 方位角（弧度）
    pub elevation: f32,        // 仰角（弧度，2D 部署为 0）
    pub baseline: f32,         // 距质心基线距离（米）
    pub position: (f32, f32),  // 2D 位置（米）
    pub snr_db: f32,           // 信噪比（dB）
}

/// 融合嵌入输出
pub struct FusedEmbedding {
    pub embedding: Vec<f32>,   // 融合后的嵌入向量
    pub gdi: f32,              // 几何多样性指数
    pub coherence: f32,        // 融合时相干值
    pub n_viewpoints: usize,   // 贡献视角数
    pub n_effective: f32,      // 有效独立视角数
}

/// 融合错误类型
pub enum FusionError {
    NoViewpoints,              // 无可用视角
    AllFiltered { rejected: usize },  // 全部被 SNR 过滤
    CoherenceGateClosed { coherence: f32, threshold: f32 },  // 门控关闭
    AttentionError(AttentionError),   // 注意力计算错误
    DimensionMismatch { expected: usize, actual: usize, node_id: NodeId },
}
```

### 关键流程

#### 1. 主融合流程 (`fuse` 方法)

```rust
pub fn fuse(&mut self) -> Result<FusedEmbedding, FusionError>
```

**详细步骤**：

1. **周期计数递增**
   ```rust
   self.cycle_count += 1;
   ```

2. **SNR 过滤与数据提取**
   ```rust
   let extracted: Vec<(NodeId, Vec<f32>, f32, (f32, f32))> = self
       .viewpoints
       .iter()
       .filter(|v| v.snr_db >= min_snr)
       .map(|v| (v.node_id, v.embedding.clone(), v.azimuth, v.position))
       .collect();
   ```

3. **有效性检查**
   - 无视角 → `NoViewpoints`
   - 全被过滤 → `AllFiltered`

4. **相干门控评估**
   ```rust
   let coh = self.coherence_state.coherence();
   let gate_open = self.coherence_gate.evaluate(coh);
   ```
   - 门关闭 → `CoherenceGateClosed`

5. **注意力融合**
   ```rust
   let fused_emb = self.attention.fuse(&embeddings, &geom)?;
   ```

6. **GDI 计算**
   ```rust
   let gdi_opt = GeometricDiversityIndex::compute(&azimuths, &ids);
   ```

7. **事件发射与结果返回**

#### 2. 无门控融合 (`fuse_ungated` 方法)

**用途**：
- 测试场景
- 强制更新（忽略环境稳定性）

**实现**：跳过相干门控检查，其余流程相同

#### 3. 视角提交 (`submit_viewpoint` 方法)

**Upsert 语义**：
- 同 `node_id` 存在则替换
- 不存在则追加

**维度验证**：
```rust
if vp.embedding.len() != self.config.embed_dim {
    return Err(FusionError::DimensionMismatch { ... });
}
```

#### 4. 事件管理

**有界日志策略**：
```rust
fn emit_event(&mut self, event: ViewpointFusionEvent) {
    if self.events.len() >= self.max_events {
        let half = self.max_events / 2;
        self.events.drain(..half);  // 丢弃最旧的一半
    }
    self.events.push(event);
}
```

---

## 关键代码路径与文件引用

### 核心实现位置

| 结构/方法 | 代码位置 |
|-----------|----------|
| `ViewpointEmbedding` | 行 32-48 |
| `FusedEmbedding` | 行 51-63 |
| `FusionConfig` | 行 66-99 |
| `FusionError` | 行 105-165 |
| `ViewpointFusionEvent` | 行 172-209 |
| `MultistaticArray` | 行 220-239 |
| `MultistaticArray::new` | 行 242-264 |
| `MultistaticArray::submit_viewpoint` | 行 286-312 |
| `MultistaticArray::fuse` | 行 336-426 |
| `MultistaticArray::fuse_ungated` | 行 429-477 |
| `emit_event` | 行 499-506 |

### 测试覆盖

**测试模块位置**：行 513-696

**关键测试用例**：
- `fuse_produces_correct_dimension`：验证融合输出维度
- `fuse_coherence_gate_closed_returns_error`：验证门控关闭行为
- `fuse_ungated_bypasses_coherence`：验证无门控模式
- `submit_replaces_existing_viewpoint`：验证 Upsert 语义
- `snr_filter_rejects_low_quality`：验证 SNR 过滤
- `fused_embedding_reports_gdi`：验证 GDI 报告

### 调用链

```
lib.rs (公开导出)
  └── viewpoint::fusion::MultistaticArray
        ├── submit_viewpoint (接收节点数据)
        ├── push_phase_diff (更新相干状态)
        └── fuse (执行融合流水线)
              ├── SNR 过滤
              ├── coherence_gate.evaluate
              ├── attention.fuse
              └── GeometricDiversityIndex::compute
```

---

## 依赖与外部交互

### 内部模块依赖

| 依赖模块 | 导入内容 | 用途 |
|----------|----------|------|
| `attention.rs` | `CrossViewpointAttention`, `GeometricBias`, `ViewpointGeometry` | 注意力融合 |
| `coherence.rs` | `CoherenceGate`, `CoherenceState` | 相干门控 |
| `geometry.rs` | `GeometricDiversityIndex`, `NodeId` | GDI 计算 |

### 外部 crate 依赖

**注释提及**：
- `ruvector-attention`：注意力机制（实际使用内部实现）
- `ruvector-attn-mincut`：可选的嵌入噪声门控（注释提及但未在代码中直接使用）

### 错误转换

```rust
impl From<AttentionError> for FusionError {
    fn from(e: AttentionError) -> Self {
        FusionError::AttentionError(e)
    }
}
```

---

## 风险、边界与改进建议

### 已知风险

1. **事件日志内存泄漏风险**
   - 当前策略：超限时丢弃一半
   - 风险：高频场景下频繁 drain 操作
   - 改进：考虑使用环形缓冲区或外部日志系统

2. **克隆开销**
   ```rust
   // 行 354-359：多处 .clone() 调用
   .map(|v| (v.node_id, v.embedding.clone(), v.azimuth, v.position))
   ```
   - 嵌入向量（128-d f32 = 512 字节）频繁克隆
   - 高频 TDM 周期下 GC 压力大

3. **借用冲突规避模式**
   ```rust
   // 行 354：提取所有需要的数据 upfront
   let extracted: Vec<...> = self.viewpoints.iter()...
   ```
   - 为避免借用冲突而提前收集数据
   - 增加内存占用和复制开销

4. **GDI 计算重复**
   - `fuse` 和 `fuse_ungated` 中重复相同的 GDI 计算逻辑
   - 维护风险：修改时需同步两处

### 边界条件

| 边界情况 | 处理方式 |
|----------|----------|
| 无视角 | `FusionError::NoViewpoints` |
| 全被 SNR 过滤 | `FusionError::AllFiltered` |
| 相干门控关闭 | `FusionError::CoherenceGateClosed` |
| 维度不匹配 | `FusionError::DimensionMismatch` |
| 事件日志满 | 丢弃最旧 50% 事件 |

### 改进建议

1. **零拷贝优化**
   ```rust
   // 建议：使用引用或 Arc 避免克隆
   pub struct ViewpointEmbedding {
       pub embedding: Arc<[f32]>,  // 或 Cow<'_, [f32]>
       // ...
   }
   ```

2. **提取公共逻辑**
   ```rust
   // 建议：提取 fuse 和 fuse_ungated 的公共部分
   fn prepare_fusion_data(&self) -> Result<FusionInput, FusionError> { ... }
   fn compute_gdi(&self, azimuths: &[f32], ids: &[NodeId]) -> (f32, f32) { ... }
   ```

3. **异步/并行处理**
   ```rust
   // 建议：GDI 计算与注意力融合可并行执行
   let (fused_emb, gdi_result) = tokio::join!(
       async { attention.fuse(...) },
       async { GeometricDiversityIndex::compute(...) }
   );
   ```

4. **配置验证**
   ```rust
   // 建议：FusionConfig 添加验证方法
   impl FusionConfig {
       pub fn validate(&self) -> Result<(), ConfigError> {
           if self.coherence_threshold < self.coherence_hysteresis {
               return Err(...);
           }
           // ...
       }
   }
   ```

5. **指标导出**
   ```rust
   // 建议：添加性能指标收集
   pub struct FusionMetrics {
       pub fusion_count: AtomicU64,
       pub gate_rejection_count: AtomicU64,
       pub avg_fusion_time_ms: AtomicU64,
   }
   ```

6. **批量融合支持**
   ```rust
   // 建议：支持多批次融合以提高吞吐量
   pub fn fuse_batch(&mut self, batches: &[FusionInput]) -> Vec<FusedEmbedding> { ... }
   ```

### 与 CRV 模块的集成点

`crv/mod.rs` 可通过以下方式与融合系统交互：
- 监听 `ViewpointFusionEvent` 进行信号线分析
- 使用 `CoherenceGateState` 映射融合门控状态到 AOL 检测
- 在 Stage IV 中整合相干门控事件

### 测试建议

1. **压力测试**：高频 TDM 周期（1000+ 周期/秒）下的性能
2. **内存测试**：长时间运行的内存占用稳定性
3. **并发测试**：多线程提交视角的安全性
4. **故障注入**：模拟各种错误条件的恢复能力
