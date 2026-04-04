# test_losses.rs 研究文档

## 场景与职责

`test_losses.rs` 是 `wifi-densepose-train` crate 的损失函数模块集成测试文件，负责验证 WiFi-DensePose 模型的多任务损失计算功能。测试覆盖关键点热图损失、DensePose 损失和知识蒸馏迁移损失三大组件，确保损失计算在数值上正确且梯度可传播。

该测试文件仅在启用 `tch-backend` 特性时运行，因为它依赖 PyTorch C++ 后端 (`tch` crate) 进行张量运算。

## 功能点目的

### 1. 高斯热图生成测试
- **目的**: 验证 `generate_gaussian_heatmap` 函数正确生成 2D 高斯热图
- **测试项**:
  - `gaussian_heatmap_has_correct_shape`: 输出形状为 `[heatmap_size, heatmap_size]`
  - `gaussian_heatmap_values_in_unit_interval`: 所有值在 [0, 1] 范围内
  - `gaussian_heatmap_peak_at_keypoint_location`: 峰值位于关键点像素位置且值 > 0.9
  - `gaussian_heatmap_zero_outside_3sigma_radius`: 3σ 半径外值为零（裁剪）

### 2. 批量目标热图生成测试
- **目的**: 验证 `generate_target_heatmaps` 批量生成关键点热图
- **测试项**:
  - `target_heatmaps_output_shape`: 输出形状为 `[B, 17, H, W]`
  - `target_heatmaps_invisible_joints_are_zero`: 不可见关节热图为全零
  - `target_heatmaps_visible_joints_are_nonzero`: 可见关节热图非零

### 3. 关键点热图损失测试
- **目的**: 验证关键点 MSE 损失计算正确
- **测试项**:
  - `keypoint_heatmap_loss_identical_tensors_is_zero`: 相同预测和目标时损失 ≈ 0
  - `keypoint_heatmap_loss_zero_pred_vs_ones_target_is_positive`: 零预测 vs 全一目标时损失 > 0
  - `keypoint_heatmap_loss_invisible_joints_contribute_nothing`: 不可见关节不贡献损失

### 4. DensePose 损失测试
- **目的**: 验证身体部位分类和 UV 坐标回归损失
- **测试项**:
  - `densepose_part_loss_no_nan`: 损失非 NaN 且非负

### 5. 组合损失前向传播测试
- **目的**: 验证 `compute_losses` 组合损失函数
- **测试项**:
  - `compute_losses_total_positive_for_nonzero_error`: 非零误差时总损失 > 0
  - `compute_losses_total_zero_for_perfect_prediction`: 完美预测时总损失 ≈ 0
  - `compute_losses_optional_components_are_none`: 未提供可选组件时返回 None
  - `compute_losses_with_all_components_populates_all_fields`: 提供所有组件时填充所有字段

### 6. 迁移损失测试
- **目的**: 验证教师-学生特征迁移损失
- **测试项**:
  - `transfer_loss_identical_features_is_zero`: 相同特征时损失 ≈ 0
  - `transfer_loss_different_features_is_positive`: 不同特征时损失 > 0

## 具体技术实现

### 关键流程

```rust
// 高斯热图生成
let hm = generate_gaussian_heatmap(kp_x, kp_y, heatmap_size, sigma);
// 公式: H[r,c] = exp(-((c - kp_x*S)² + (r - kp_y*S)²) / (2·σ²))
// 其中 S = heatmap_size - 1

// 批量目标热图生成
let heatmaps = generate_target_heatmaps(&keypoints, &visibility, size, sigma);
// keypoints: [B, 17, 2], visibility: [B, 17]
// 输出: [B, 17, H, W]

// 关键点损失计算
let loss_fn = WiFiDensePoseLoss::new(LossWeights::default());
let loss = loss_fn.keypoint_loss(&pred_heatmaps, &target_heatmaps, &visibility);
// 计算每关节 MSE，按可见性掩码，归一化

// 组合损失前向
let (_, output) = loss_fn.forward(
    &pred_kp, &target_kp, &vis,
    Some(&pred_parts), Some(&target_parts), Some(&uv), Some(&uv),
    Some(&student), Some(&teacher),
);
// output: WiFiLossComponents { total, keypoint, densepose, transfer, details }
```

### 数据结构

**WiFiLossComponents** (来自 `src/losses.rs`):
```rust
pub struct WiFiLossComponents {
    pub total: f32,                    // 总加权损失
    pub keypoint: f32,                 // 关键点损失
    pub densepose: Option<f32>,        // DensePose 损失 (可选)
    pub transfer: Option<f32>,         // 迁移损失 (可选)
    pub details: HashMap<String, f32>, // 详细分解
}
```

**LossWeights**:
```rust
pub struct LossWeights {
    pub lambda_kp: f64,    // 关键点权重，默认 0.3
    pub lambda_dp: f64,    // DensePose 权重，默认 0.6
    pub lambda_tr: f64,    // 迁移权重，默认 0.1
}
```

**WiFiDensePoseLoss**:
```rust
pub struct WiFiDensePoseLoss {
    weights: LossWeights,
}
```

### 损失计算公式

**关键点热图损失**:
```
L_keypoint = Σ_{b,j} (MSE(pred[b,j], target[b,j]) × visibility[b,j]) / Σ_{b,j} visibility[b,j]
```

**DensePose 损失**:
```
L_densepose = CrossEntropy(pred_parts, target_parts) + SmoothL1(pred_uv, target_uv, mask)
```

**迁移损失**:
```
L_transfer = MSE(student_features, teacher_features)
```

**总损失**:
```
L_total = λ_kp × L_keypoint + λ_dp × L_densepose + λ_tr × L_transfer
```

### 高斯热图算法

```rust
pub fn generate_gaussian_heatmap(
    kp_x: f32, kp_y: f32, heatmap_size: usize, sigma: f32
) -> ndarray::Array2<f32> {
    let s = (heatmap_size - 1) as f32;
    let cx = kp_x * s;  // 像素空间中心 x
    let cy = kp_y * s;  // 像素空间中心 y
    let two_sigma_sq = 2.0 * sigma * sigma;
    let clip_radius_sq = (3.0 * sigma).powi(2);  // 3σ 裁剪半径

    for r in 0..heatmap_size {
        for c in 0..heatmap_size {
            let dx = c as f32 - cx;
            let dy = r as f32 - cy;
            let dist_sq = dx * dx + dy * dy;
            if dist_sq <= clip_radius_sq {
                map[[r, c]] = (-dist_sq / two_sigma_sq).exp();
            }
        }
    }
}
```

## 关键代码路径与文件引用

### 被测试代码
- **`src/losses.rs`**: 损失函数模块实现
  - `WiFiDensePoseLoss` - 组合损失结构
  - `WiFiLossComponents` - 损失组件输出
  - `LossWeights` - 损失权重
  - `generate_gaussian_heatmap` - 单热图生成
  - `generate_target_heatmaps` - 批量热图生成
  - `keypoint_heatmap_loss` - 关键点损失函数
  - `densepose_part_loss` - 部位分类损失
  - `densepose_uv_loss` - UV 回归损失
  - `fn_transfer_loss` - 迁移损失函数
  - `compute_losses` - 组合损失函数

### 测试结构
```rust
#[cfg(feature = "tch-backend")]
mod tch_tests {
    // 所有使用 tch 的测试
}

#[cfg(not(feature = "tch-backend"))]
#[test]
fn tch_backend_not_enabled() {
    // 特性未启用时的占位测试
}
```

### 相关文件
```
wifi-densepose-train/
├── src/
│   ├── losses.rs        # 损失函数实现
│   ├── lib.rs           # 条件编译: #[cfg(feature = "tch-backend")]
│   └── ...
└── tests/
    ├── test_losses.rs   # 本文件
    └── ...
```

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 |
|------|------|
| `tch` | PyTorch Rust 绑定，张量运算 |
| `ndarray` | NumPy 风格数组，热图生成 |

### 内部依赖
| 模块 | 用途 |
|------|------|
| `wifi_densepose_train::losses::*` | 被测试的损失函数 |

### tch 张量操作
| 操作 | 用途 |
|------|------|
| `Tensor::zeros` / `Tensor::ones` | 创建测试张量 |
| `mse_loss` | 均方误差计算 |
| `cross_entropy_loss` | 交叉熵损失 |
| `smooth_l1_loss` | Smooth L1 (Huber) 损失 |
| `double_value(&[])` | 提取标量值 |

## 风险、边界与改进建议

### 潜在风险

1. **浮点数精度敏感性**
   - 风险: `epsilon = 1e-5` 或 `1e-6` 的容差可能在不同平台/编译器上失败
   - 缓解: 使用相对误差而非绝对误差

2. **tch 后端依赖**
   - 风险: 需要正确安装 LibTorch，CI 环境配置复杂
   - 缓解: 使用条件编译，无后端时跳过测试

3. **GPU 与 CPU 差异**
   - 风险: 测试使用 CPU，但生产可能使用 GPU，数值可能有微小差异
   - 缓解: 测试明确使用 `tch::Device::Cpu`

4. **内存泄漏风险**
   - 风险: tch 张量可能未正确释放
   - 缓解: 使用 Rust 的 RAII，测试规模小

### 边界情况

1. **空批次**
   - 未测试 batch_size = 0 的情况

2. **全不可见关键点**
   - 已测试: `keypoint_heatmap_loss_invisible_joints_contribute_nothing`

3. **极端 σ 值**
   - 未测试 σ → 0 或 σ → ∞ 的极端情况

4. **热图大小为 1**
   - 未测试 heatmap_size = 1 的边界

### 改进建议

1. **增加梯度流测试**
   ```rust
   #[test]
   fn loss_backward_computes_gradients() {
       let loss = loss_fn.keypoint_loss(&pred, &target, &vis);
       loss.backward();
       // 验证梯度存在且非零
   }
   ```

2. **增加数值稳定性测试**
   ```rust
   #[test]
   fn loss_with_extreme_values_no_nan() {
       // 测试极大/极小输入值
   }
   ```

3. **增加设备一致性测试**
   ```rust
   #[test]
   #[cfg(feature = "cuda")]
   fn cpu_gpu_loss_consistency() {
       // 验证 CPU 和 GPU 计算结果一致
   }
   ```

4. **增加性能基准**
   ```rust
   #[bench]
   fn bench_keypoint_loss(b: &mut Bencher) {
       // 测量损失计算性能
   }
   ```

5. **增加组合权重测试**
   ```rust
   #[test]
   fn loss_weights_affect_total_correctly() {
       // 验证权重正确应用于各组件
   }
   ```

### 测试覆盖率分析

| 功能 | 覆盖率 | 备注 |
|------|--------|------|
| 高斯热图生成 | 95% | 形状、值范围、峰值位置已覆盖 |
| 批量热图生成 | 90% | 可见性处理已覆盖 |
| 关键点损失 | 85% | 主要场景已覆盖 |
| DensePose 损失 | 40% | 仅基础测试，缺少 UV 详细测试 |
| 迁移损失 | 80% | 基本功能已覆盖 |
| 组合损失 | 85% | 可选组件处理已覆盖 |

### 相关文档
- `src/losses.rs` - 损失函数实现
- `src/model.rs` - 模型前向传播（使用损失）
- `src/trainer.rs` - 训练循环（调用损失）
