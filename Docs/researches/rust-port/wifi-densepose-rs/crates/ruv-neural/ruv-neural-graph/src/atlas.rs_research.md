# atlas.rs 研究文档

## 场景与职责

`atlas.rs` 是 `ruv-neural-graph` crate 的脑图谱（Brain Atlas）定义模块，负责提供标准化的脑区划分（parcellation）数据。该模块实现了 Desikan-Killiany 68 区域图谱的完整定义，这是神经科学研究中最广泛使用的皮层分区方案之一。

**核心职责：**
1. 定义支持的图谱类型枚举（`AtlasType`）
2. 构建 Desikan-Killiany 68 区域图谱的完整区域数据
3. 提供左右半球的镜像坐标生成
4. 为脑连接图构建提供解剖学基础数据

## 功能点目的

### 1. AtlasType 枚举
定义支持的图谱类型，当前仅实现 Desikan-Killiany 68 区域图谱：
- 为后续扩展其他图谱（如 Destrieux 148、Schaefer 系列）预留接口
- 作为工厂模式加载图谱的入口参数

### 2. load_atlas 工厂函数
根据图谱类型返回对应的 `Parcellation` 结构：
- 统一的图谱加载接口
- 支持未来多图谱类型的动态切换

### 3. RegionDef 结构
内部使用的区域定义结构，包含：
- `name`: 区域名称（如 "superiorfrontal"）
- `lobe`: 所属脑叶（额叶、顶叶、颞叶、枕叶、边缘系统）
- `mni_left`: 左半球 MNI 坐标中心点

### 4. build_desikan_killiany 函数
构建完整的 68 区域图谱：
- 左半球：直接使用 MNI 坐标（索引 0-33）
- 右半球：X 坐标镜像（索引 34-67）
- 区域命名前缀：`lh_`（左）、`rh_`（右）

### 5. desikan_killiany_regions 函数
定义 34 个基础区域（左半球），覆盖：
- **额叶（Frontal）**: 11 个区域，包括 superiorfrontal、precentral、各类 orbitofrontal 等
- **顶叶（Parietal）**: 6 个区域，包括 postcentral、supramarginal、precuneus 等
- **颞叶（Temporal）**: 9 个区域，包括 superior/middle/inferior temporal、fusiform、hippocampal 等
- **枕叶（Occipital）**: 4 个区域，包括 cuneus、lingual、pericalcarine 等
- **边缘系统（Limbic）**: 5 个区域，包括前后扣带、insula 等

## 具体技术实现

### 数据结构

```rust
// 图谱类型枚举
pub enum AtlasType {
    DesikanKilliany,
}

// 内部区域定义
struct RegionDef {
    name: &'static str,
    lobe: Lobe,
    mni_left: [f64; 3],
}
```

### 关键流程

**图谱构建流程：**
1. 调用 `desikan_killiany_regions()` 获取 34 个基础区域定义
2. 创建容量为 68 的 `Vec<BrainRegion>`
3. 遍历基础区域，为左半球生成 34 个区域（id 0-33）
4. 再次遍历，为右半球生成 34 个区域（id 34-67），X 坐标取反
5. 封装为 `Parcellation` 返回

**坐标镜像逻辑：**
```rust
centroid: [-def.mni_left[0], def.mni_left[1], def.mni_left[2]]
```

### MNI 坐标来源

MNI 坐标基于 FreeSurfer DK 图谱的近似中心点，单位为毫米（mm）：
- X: 左右方向（左负右正）
- Y: 前后方向（后负前正）
- Z: 上下方向（下负上正）

## 关键代码路径与文件引用

### 内部依赖
- 无（仅依赖标准库）

### 外部依赖
- `ruv_neural_core::brain::{Atlas, BrainRegion, Hemisphere, Lobe, Parcellation}`
  - `Atlas::DesikanKilliany68`: 图谱标识
  - `BrainRegion`: 区域数据结构
  - `Hemisphere::{Left, Right}`: 半球枚举
  - `Lobe`: 脑叶分类枚举
  - `Parcellation`: 完整图谱封装

### 关键代码位置
- 行 16-20: `load_atlas` 工厂函数
- 行 34-67: `build_desikan_killiany` 构建函数
- 行 72-250: `desikan_killiany_regions` 区域数据定义
- 行 252-299: 单元测试

## 依赖与外部交互

### 上游调用方
- `constructor.rs`: `BrainGraphConstructor::new()` 调用 `load_atlas()` 获取图谱数据

### 下游依赖
- `ruv-neural-core/src/brain.rs`: 提供基础类型定义
  - `Atlas` 枚举定义支持的图谱类型
  - `BrainRegion` 结构定义区域属性
  - `Parcellation` 结构封装完整图谱

### 测试覆盖
- `dk68_has_exactly_68_regions`: 验证区域数量
- `dk68_has_34_per_hemisphere`: 验证半球对称性
- `dk68_right_hemisphere_mirrors_x`: 验证坐标镜像
- `dk68_region_names_prefixed`: 验证命名前缀
- `dk68_unique_ids`: 验证 ID 唯一性

## 风险、边界与改进建议

### 当前限制
1. **单图谱支持**: 仅实现 Desikan-Killiany，其他图谱类型预留但未实现
2. **硬编码坐标**: MNI 坐标硬编码在源码中，修改需重新编译
3. **静态数据**: 不支持运行时加载自定义图谱

### 边界条件
1. **坐标精度**: MNI 坐标为近似值，与真实 FreeSurfer 输出可能存在偏差
2. **半球对称假设**: 假设左右半球完全对称，实际大脑存在个体差异
3. **区域数量固定**: 68 区域为固定值，不支持动态调整

### 改进建议

1. **多图谱支持**
   ```rust
   pub enum AtlasType {
       DesikanKilliany,
       Destrieux148,    // 待实现
       Schaefer100,     // 待实现
       Schaefer200,     // 待实现
       Schaefer400,     // 待实现
   }
   ```

2. **外部配置加载**
   - 支持从 JSON/YAML 文件加载图谱定义
   - 允许运行时注册自定义图谱

3. **坐标精度优化**
   - 从 FreeSurfer 官方输出提取精确 MNI 坐标
   - 支持个体化坐标调整

4. **不对称支持**
   - 为右半球提供独立坐标定义能力
   - 支持非对称图谱（如病变大脑）

5. **性能优化**
   - 使用 `lazy_static` 或 `once_cell` 缓存图谱数据
   - 避免每次调用 `load_atlas` 重新构建
