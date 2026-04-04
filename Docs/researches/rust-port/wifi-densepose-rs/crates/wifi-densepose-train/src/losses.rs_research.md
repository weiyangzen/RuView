# losses.rs 研究文档

## 场景与职责

`losses.rs` 实现了 WiFi-DensePose 训练的完整损失函数体系，是模型优化的核心组件。该模块负责：

1. **多任务损失计算**：同时优化关键点热图、DensePose 部位分割和 UV 坐标回归
2. **知识蒸馏**：支持从 RGB 教师模型向 CSI 学生模型的特征迁移
3. **目标热图生成**：将关键点坐标转换为高斯热图作为训练目标
4. **损失组合与加权**：灵活配置不同损失项的权重

在 WiFi-DensePose 的跨模态训练场景中，CSI（WiFi 信号）数据缺乏 RGB 图像的丰富视觉信息，因此需要：
- 多任务学习来充分利用有限的监督信号
- 知识蒸馏从预训练的 RGB 模型迁移知识
- 精心设计的损失函数处理遮挡和标注缺失

## 功能点目的

### 1. WiFiDensePoseLoss（结构化损失计算器）

**设计模式**：结构体封装 + 方法组合

```rust
pub struct WiFiDensePoseLoss {
    weights: LossWeights,
}
```

**核心方法**：
- `keypoint_loss`：关键点热图 MSE 损失（带可见性掩码）
- `densepose_loss`：部位分类交叉熵 + UV 回归 Smooth-L1
- `transfer_loss`：教师-学生特征 MSE 损失
- `forward`：统一前向接口，返回总损失和分项明细

### 2. 函数式 API（独立函数）

为需要细粒度控制的场景提供独立函数：
- `compute_losses`：完整的损失计算（函数式接口）
- `keypoint_heatmap_loss`：关键点热图 MSE
- `densepose_part_loss`：部位分类交叉熵
- `densepose_uv_loss`：UV 坐标 Smooth-L1
- `fn_transfer_loss`：带特征对齐的迁移损失
- `generate_gaussian_heatmap` / `generate_target_heatmaps`：目标热图生成

### 3. 损失权重配置

```rust
pub struct LossWeights {
    pub lambda_kp: f64,  // 关键点损失权重（默认 0.3）
    pub lambda_dp: f64,  // DensePose 损失权重（默认 0.6）
    pub lambda_tr: f64,  // 迁移损失权重（默认 0.1）
}
```

**默认配置依据**：DensePose 任务更复杂（24 个部位 + UV），给予更高权重；迁移损失作为辅助监督，权重较低。

## 具体技术实现

### 数据结构

```rust
/// 损失分量输出（用于日志记录）
#[derive(Debug, Clone)]
pub struct WiFiLossComponents {
    pub total: f32,                    // 总加权损失
    pub keypoint: f32,                 // 关键点损失
    pub densepose: Option<f32>,        // DensePose 损失（可选）
    pub transfer: Option<f32>,         // 迁移损失（可选）
    pub details: HashMap<String, f32>, // 细项明细
}

/// 函数式 API 输出
#[derive(Debug, Clone)]
pub struct LossOutput {
    pub total: f64,
    pub keypoint: f64,
    pub densepose_parts: Option<f64>,
    pub densepose_uv: Option<f64>,
    pub transfer: Option<f64>,
}
```

### 关键算法实现

#### 1. 关键点热图损失（带可见性掩码）

```rust
pub fn keypoint_loss(
    &self,
    pred_heatmaps: &Tensor,    // [B, 17, H, W]
    target_heatmaps: &Tensor,  // [B, 17, H, W]
    visibility: &Tensor,       // [B, 17]
) -> Tensor {
    // 像素级平方误差，在 H,W 维度上求平均 → [B, 17]
    let sq_err = (pred_heatmaps - target_heatmaps).pow_tensor_scalar(2);
    let per_joint_mse = sq_err.mean_dim(&[2_i64, 3_i64][..], false, Kind::Float);

    // 可见性掩码
    let masked = per_joint_mse * visibility;

    // 按可见关键点数量归一化
    let n_visible = visibility.sum(Kind::Float);
    let safe_n = n_visible.clamp(1.0, f64::MAX);

    masked.sum(Kind::Float) / safe_n
}
```

**关键设计**：
- 不可见关键点（visibility=0）不贡献损失
- 除零保护：`clamp(1.0, f64::MAX)`
- 批级归一化：除以可见关键点总数而非批量大小

#### 2. DensePose 损失

```rust
pub fn densepose_loss(
    &self,
    pred_parts: &Tensor,    // [B, 25, H, W] - 部位 logits
    target_parts: &Tensor,  // [B, H, W] - 部位标签
    pred_uv: &Tensor,       // [B, 48, H, W] - UV 预测
    target_uv: &Tensor,     // [B, 48, H, W] - UV 真值
) -> Tensor {
    // 1. 部位分类：交叉熵
    let target_int = target_parts.to_kind(Kind::Int64);
    let part_loss = pred_parts.cross_entropy_loss::<Tensor>(
        &target_int, None, Reduction::Mean, -100, 0.0,
    );

    // 2. UV 回归：Smooth-L1（仅前景像素）
    let fg_mask = target_int.not_equal(0_i64);
    let fg_mask_f = fg_mask.unsqueeze(1).expand_as(pred_uv).to_kind(Kind::Float);
    let n_fg = fg_mask_f.sum(Kind::Float).clamp(1.0, f64::MAX);
    
    let uv_loss = (pred_uv * &fg_mask_f)
        .smooth_l1_loss(&(target_uv * &fg_mask_f), Reduction::Sum, 1.0)
        / n_fg;

    part_loss + uv_loss
}
```

**关键设计**：
- 背景像素（class=0）不参与 UV 损失计算
- Smooth-L1（Huber）损失对异常值更鲁棒
- 前景像素归一化

#### 3. 迁移损失（带特征对齐）

```rust
pub fn fn_transfer_loss(student_features: &Tensor, teacher_features: &Tensor) -> Tensor {
    let s_size = student_features.size();
    let t_size = teacher_features.size();

    // 空间维度对齐：自适应平均池化
    let s_spatial = if s_size[2] != t_size[2] || s_size[3] != t_size[3] {
        student_features.adaptive_avg_pool2d([t_size[2], t_size[3]])
    } else {
        student_features.shallow_clone()
    };

    // 通道维度对齐
    let s_final = if s_size[1] != t_size[1] {
        let cs = s_spatial.size()[1];
        let ct = t_size[1];
        if cs % ct == 0 {
            // 快速路径：reshape + mean pool
            let ratio = cs / ct;
            s_spatial.view([-1, ct, ratio, t_size[2], t_size[3]])
                .mean_dim(Some(&[2i64][..]), false, Kind::Float)
        } else {
            // 通用路径：1D 自适应池化
            s_spatial.permute([0, 2, 3, 1])
                .reshape([-1, 1, cs])
                .adaptive_avg_pool1d(ct)
                .reshape([b, h, w, ct])
                .permute([0, 3, 1, 2])
        }
    } else {
        s_spatial
    };

    s_final.mse_loss(teacher_features, Reduction::Mean)
}
```

**关键设计**：
- 自动处理空间维度不匹配（通过 adaptive pooling）
- 通道维度对齐支持可整除和不可整除两种情况
- 无参对齐（non-parametric），不引入额外可学习参数

#### 4. 高斯热图生成

```rust
pub fn generate_gaussian_heatmap(
    kp_x: f32, kp_y: f32,
    heatmap_size: usize,
    sigma: f32,
) -> ndarray::Array2<f32> {
    let s = (heatmap_size - 1) as f32;
    let cx = kp_x * s;  // 归一化坐标 → 像素坐标
    let cy = kp_y * s;
    let two_sigma_sq = 2.0 * sigma * sigma;
    let clip_radius_sq = (3.0 * sigma).powi(2);

    let mut map = ndarray::Array2::zeros((heatmap_size, heatmap_size));
    for r in 0..heatmap_size {
        for c in 0..heatmap_size {
            let dx = c as f32 - cx;
            let dy = r as f32 - cy;
            let dist_sq = dx * dx + dy * dy;
            if dist_sq <= clip_radius_sq {  // 3σ 截断
                map[[r, c]] = (-dist_sq / two_sigma_sq).exp();
            }
        }
    }
    map
}
```

**关键设计**：
- 3σ 截断：减少计算量，产生稀疏热图
- 与原始 DensePose 论文实现数值一致
- 使用 `ndarray` 而非 `tch::Tensor`，便于在纯 Rust 环境中使用

### Tensor 版本的高斯热图生成

```rust
pub fn generate_gaussian_heatmaps(
    keypoints: &Tensor,    // [B, 17, 2]
    visibility: &Tensor,   // [B, 17]
    heatmap_size: usize,
    sigma: f64,
) -> Tensor {
    // 构建像素坐标网格 [1, 1, H, W]
    let xs = Tensor::arange(size, (kind, device)).view([1, 1, 1, size]);
    let ys = Tensor::arange(size, (kind, device)).view([1, 1, size, 1]);

    // 归一化坐标 → 像素坐标
    let cx = keypoints.select(2, 0).unsqueeze(-1).unsqueeze(-1) * (size as f64 - 1.0);
    let cy = keypoints.select(2, 1).unsqueeze(-1).unsqueeze(-1) * (size as f64 - 1.0);

    // 广播计算高斯 [B, 17, H, W]
    let two_sigma_sq = 2.0 * sigma * sigma;
    let dx = &xs - &cx;
    let dy = &ys - &cy;
    let heatmaps = (-(dx.pow_tensor_scalar(2.0) + dy.pow_tensor_scalar(2.0)) / two_sigma_sq).exp();

    // 不可见关键点置零
    let vis_mask = visibility.to_kind(kind).view([batch_size, num_kpts, 1, 1]).gt(0.0);
    heatmaps.where_self(&vis_mask, &zero)
}
```

**关键设计**：
- 向量化实现，GPU 友好
- 广播机制避免显式循环
- 使用 `where_self` 实现条件选择

## 关键代码路径与文件引用

### 当前文件结构

| 组件 | 行号范围 | 功能 |
|------|----------|------|
| `WiFiLossComponents` | 33-45 | 损失分量输出结构 |
| `LossWeights` | 48-66 | 损失权重配置 |
| `WiFiDensePoseLoss` | 72-296 | 主损失计算器 |
| 高斯热图（ndarray） | 302-390 | CPU 版热图生成 |
| `LossOutput` | 396-409 | 函数式 API 输出 |
| `compute_losses` | 426-507 | 函数式损失计算 |
| 独立损失函数 | 509-685 | keypoint/uv/part/transfer |
| 单元测试 | 691-1056 | 30+ 测试用例 |

### 调用方（依赖本模块）

**trainer.rs**（训练循环）：
```rust
use crate::losses::{LossWeights, WiFiDensePoseLoss};
use crate::losses::generate_target_heatmaps;

// 在训练循环中
let loss_fn = WiFiDensePoseLoss::new(LossWeights {
    lambda_kp: self.config.lambda_kp,
    lambda_dp: self.config.lambda_dp,
    lambda_tr: self.config.lambda_tr,
});

let (total_tensor, loss_out) = loss_fn.forward(
    &output.keypoints,
    &target_hm,
    &vis_mask,
    None, None, None, None, None, None,
);
```

**config.rs**（配置）：
```rust
// 损失权重在 TrainingConfig 中定义
pub lambda_kp: f64,  // 默认 0.3
pub lambda_dp: f64,  // 默认 0.6
pub lambda_tr: f64,  // 默认 0.1
```

### 被调用方（本模块依赖）

| 依赖 | 用途 |
|------|------|
| `tch::Tensor` | PyTorch 张量操作 |
| `tch::Kind` | 数据类型（Float, Int64） |
| `tch::Reduction` | 归约方式（Mean, Sum） |
| `ndarray::Array2/Array4` | CPU 端热图生成 |
| `std::collections::HashMap` | 损失明细存储 |

## 依赖与外部交互

### 与 PyTorch (tch) 的交互

本模块重度依赖 `tch` crate（PyTorch C++ API 的 Rust 绑定）：

```rust
use tch::{Kind, Reduction, Tensor};
```

**关键操作**：
- `cross_entropy_loss`：部位分类
- `mse_loss`：热图回归、特征迁移
- `smooth_l1_loss`：UV 坐标回归
- `adaptive_avg_pool2d/1d`：特征对齐
- `where_self`：条件掩码

### 与 ndarray 的交互

提供纯 Rust 的热图生成（无需 PyTorch）：
```rust
pub fn generate_gaussian_heatmap(...) -> ndarray::Array2<f32>
pub fn generate_target_heatmaps(...) -> ndarray::Array4<f32>
```

**设计意图**：允许数据预处理 pipeline 在没有 PyTorch 的环境中运行。

## 风险、边界与改进建议

### 已知风险

1. **除零风险**
   - 多处使用 `clamp(1.0, f64::MAX)` 保护
   - 风险：如果所有关键点都不可见，损失为 0，梯度也为 0
   - 建议：添加警告日志，提示数据质量问题

2. **内存开销**
   - 高斯热图生成创建完整的 `[B, 17, H, W]` 张量
   - 当 H=W=56, B=32 时，内存占用约 6.7 MB
   - 建议：对于大分辨率，考虑稀疏表示或 on-the-fly 生成

3. **数值稳定性**
   - `cross_entropy_loss` 使用 `ignore_index=-100`
   - 如果标签中意外出现 -100，会被静默忽略
   - 建议：添加输入验证，确保标签在有效范围内

4. **特征对齐的信息损失**
   - `adaptive_avg_pool2d` 和通道压缩会丢失信息
   - 在教师-学生架构差异较大时可能影响蒸馏效果
   - 建议：考虑可学习的投影层作为可选方案

### 边界条件

| 边界条件 | 当前行为 | 测试覆盖 |
|----------|----------|----------|
| 所有关键点不可见 | loss = 0 | `test_keypoint_loss_invisible_joints_ignored` |
| 无 DensePose 标签 | dp_loss = None | `test_forward_keypoint_only_returns_weighted_loss` |
| 无教师特征 | tr_loss = None | 隐含测试 |
| 空间维度不匹配 | 自适应池化对齐 | `test_fn_transfer_loss_spatial_mismatch` |
| 通道维度不匹配 | reshape + mean / adaptive_pool1d | `test_fn_transfer_loss_channel_mismatch_divisible` |
| 无前景像素（UV） | loss = 0（空选择） | `test_fn_densepose_uv_loss_no_annotated_pixels_zero` |

### 改进建议

1. **损失权重动态调整**
   - 当前：固定权重
   - 建议：实现不确定性加权（Kendall et al.）或 GradNorm 自动平衡

2. **难例挖掘（Hard Negative Mining）**
   - 当前：所有像素平等贡献
   - 建议：对难分类部位实施 OHEM（Online Hard Example Mining）

3. **UV 损失改进**
   - 当前：Smooth-L1 在前景像素上平均
   - 建议：考虑部位级平衡，因为不同部位的标注密度可能不同

4. **热图生成优化**
   - 当前：全分辨率计算
   - 建议：使用高斯核的 separable 性质优化，或使用预计算查找表

5. **混合精度训练支持**
   - 当前：默认 Float32
   - 建议：添加 FP16/BF16 支持以减少内存占用

6. **损失分量监控**
   - 当前：`details` HashMap 存储细项
   - 建议：集成 TensorBoard 日志，自动记录各分量变化曲线

### 测试覆盖分析

| 测试类别 | 数量 | 覆盖范围 |
|----------|------|----------|
| 高斯热图 | 4 | 峰值位置、数值范围、不可见处理 |
| 关键点损失 | 3 | 相同输入、大误差、不可见 |
| 迁移损失 | 3 | 相同特征、空间不匹配、通道不匹配 |
| DensePose 损失 | 2 | 相同输入、UV 归零 |
| 函数式 API | 7 | 各独立函数的正确性 |
| 集成测试 | 2 | 完整损失计算流程 |

**测试缺口**：
- 大规模批次（B>100）的性能测试
- GPU 内存不足时的行为测试
- 极端坐标值（超出 [0,1] 范围）的鲁棒性测试
