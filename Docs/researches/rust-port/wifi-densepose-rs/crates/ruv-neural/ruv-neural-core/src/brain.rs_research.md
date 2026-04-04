# brain.rs 研究报告

## 场景与职责

`brain.rs` 是 `ruv-neural-core` crate 中负责定义脑区分割（brain parcellation）和脑图谱（brain atlas）类型的模块。该模块为神经信号分析提供解剖学基础，将大脑划分为不同的功能区域（regions/parcels），支持多种标准的脑图谱方案。

**核心职责：**
1. 定义标准化的脑图谱枚举（如 Desikan-Killiany、Destrieux、Schaefer 等）
2. 提供脑区（BrainRegion）的元数据结构，包含解剖位置、半球归属、脑叶分类等信息
3. 实现脑区分割（Parcellation）的查询和操作功能

## 功能点目的

### 1. Atlas 枚举
定义了神经影像学中常用的脑图谱方案：
- **DesikanKilliany68**: 68个皮层区域的标准分割，广泛用于 FreeSurfer 处理流程
- **Destrieux148**: 更精细的148区域分割，基于细胞结构边界
- **Schaefer100/200/400**: 基于功能连接的数据驱动分割，粒度可配置
- **Custom**: 支持用户自定义区域数量的灵活方案

### 2. Hemisphere 枚举
区分左脑、右脑和中线结构，用于侧化分析（lateralization analysis）。

### 3. Lobe 枚举
按解剖学将脑区分类为：额叶（Frontal）、顶叶（Parietal）、颞叶（Temporal）、枕叶（Occipital）、边缘系统（Limbic）、皮层下（Subcortical）、小脑（Cerebellar）。

### 4. BrainRegion 结构体
单个脑区的完整描述，包含：
- `id`: 在图谱中的索引
- `name`: 人类可读的名称（如 "superiorfrontal"）
- `hemisphere`: 所属半球
- `lobe`: 所属脑叶
- `centroid`: MNI 空间中的质心坐标（毫米）

### 5. Parcellation 结构体
完整的脑区分割方案，封装图谱类型和所有区域的集合，提供按半球、脑叶查询的功能。

## 具体技术实现

### 关键数据结构

```rust
// Atlas 枚举定义（行 6-20）
pub enum Atlas {
    DesikanKilliany68,
    Destrieux148,
    Schaefer100,
    Schaefer200,
    Schaefer400,
    Custom(usize),
}

// BrainRegion 结构体（行 57-69）
pub struct BrainRegion {
    pub id: usize,
    pub name: String,
    pub hemisphere: Hemisphere,
    pub lobe: Lobe,
    pub centroid: [f64; 3],  // MNI 坐标 (x, y, z)
}

// Parcellation 结构体（行 72-78）
pub struct Parcellation {
    pub atlas: Atlas,
    pub regions: Vec<BrainRegion>,
}
```

### 核心算法实现

**Atlas::num_regions()**（行 24-33）：
```rust
pub fn num_regions(&self) -> usize {
    match self {
        Atlas::DesikanKilliany68 => 68,
        Atlas::Destrieux148 => 148,
        Atlas::Schaefer100 => 100,
        Atlas::Schaefer200 => 200,
        Atlas::Schaefer400 => 400,
        Atlas::Custom(n) => *n,
    }
}
```

**Parcellation 查询方法**（行 86-102）：
- `get_region(id)`: O(n) 线性查找指定 ID 的区域
- `regions_in_hemisphere(h)`: 过滤返回指定半球的所有区域
- `regions_in_lobe(l)`: 过滤返回指定脑叶的所有区域

## 关键代码路径与文件引用

| 功能 | 代码位置 | 说明 |
|------|----------|------|
| Atlas 定义 | 行 6-20 | 脑图谱枚举 |
| Atlas 方法 | 行 22-34 | num_regions() 实现 |
| Hemisphere | 行 36-42 | 半球枚举 |
| Lobe | 行 44-54 | 脑叶枚举 |
| BrainRegion | 行 57-69 | 脑区结构体 |
| Parcellation | 行 72-103 | 分割方案结构体及方法 |

**测试覆盖**（位于 `lib.rs` 行 193-258）：
- `atlas_region_counts`: 验证各标准图谱的区域数量
- `parcellation_query`: 测试半球和脑叶查询功能
- `brain_region_serialize_roundtrip`: 验证序列化/反序列化

## 依赖与外部交互

### 内部依赖
- 无（本模块为纯数据定义，不依赖同 crate 其他模块）

### 外部依赖
- `serde`（行 3）: 提供 `Serialize` 和 `Deserialize` trait 支持，用于 JSON/bincode 序列化

### 被依赖情况
- `embedding.rs`: 使用 `Atlas` 作为 `EmbeddingMetadata` 的字段
- `graph.rs`: 使用 `Atlas` 作为 `BrainGraph` 的字段
- `lib.rs`: 重新导出所有公共类型

## 风险、边界与改进建议

### 潜在风险
1. **MNI 坐标硬编码**: `centroid` 字段假设使用 MNI 空间，但无运行时验证
2. **Custom Atlas 无验证**: `Custom(usize)` 接受任意数值，可能导致与 `regions` 向量长度不一致
3. **O(n) 查询效率**: `get_region` 和过滤方法使用线性扫描，大数据集时效率低

### 边界情况
1. **空 Parcellation**: `regions` 向量为空时，`num_regions()` 返回 0，与 `atlas` 字段可能不一致
2. **ID 不连续**: `get_region` 假设 ID 从 0 开始连续，但无强制约束
3. **重复 ID**: 多个 `BrainRegion` 可能有相同 ID，此时 `get_region` 返回第一个匹配

### 改进建议
1. **添加验证方法**: 为 `Parcellation` 添加 `validate()` 方法，检查：
   - `regions.len() == atlas.num_regions()`
   - 所有 ID 唯一且在有效范围内
   - 所有 centroid 坐标在合理的 MNI 空间范围内

2. **优化查询性能**: 使用 `HashMap<usize, &BrainRegion>` 缓存 ID 到区域的映射

3. **增强类型安全**: 考虑使用 newtype 模式包装区域 ID，如 `struct RegionId(usize)`

4. **支持更多图谱**: 添加 AAL、Harvard-Oxford 等其他常用图谱

5. **添加空间查询**: 支持基于 MNI 坐标的最近邻查询或空间范围查询
