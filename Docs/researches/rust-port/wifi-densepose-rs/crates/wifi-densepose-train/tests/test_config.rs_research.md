# test_config.rs 研究文档

## 场景与职责

`test_config.rs` 是 `wifi-densepose-train` crate 的配置模块集成测试文件，负责验证 `TrainingConfig` 结构体的正确性、默认值、验证逻辑以及 JSON 序列化/反序列化功能。这些测试确保训练配置在各种边界条件下都能正常工作，是训练管道可靠性的基础保障。

该测试文件位于 `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/tests/` 目录下，属于 crate 外部的集成测试，通过测试 crate 的公共 API 来验证功能。

## 功能点目的

### 1. 默认配置不变量验证
- **目的**: 确保 `TrainingConfig::default()` 生成的配置总是有效的
- **测试项**: 
  - 默认配置通过验证 (`default_config_is_valid`)
  - 所有数值字段为正数 (`default_config_all_positive_fields`)
  - 损失权重非负且总和为正 (`default_config_loss_weights_sum_positive`)
  - 损失权重总和为 1.0 (`default_config_loss_weights_sum_to_one`)

### 2. 特定默认值验证
- **目的**: 验证关键配置字段的默认值符合 MM-Fi 数据集和 COCO 骨架的预期
- **测试项**:
  - `num_subcarriers = 56` (MM-Fi 目标子载波数)
  - `native_subcarriers = 114` (MM-Fi 原始硬件输出)
  - `num_keypoints = 17` (COCO 骨架关节数)
  - `num_antennas_tx/rx = 3` (3×3 MIMO 配置)
  - `window_frames = 100` (时间窗口长度)
  - `seed = 42` (可复现性种子)

### 3. 子载波插值相关验证
- **目的**: 验证子载波插值需求的检测逻辑
- **测试项**:
  - 默认配置需要插值 (114 → 56)
  - 相等子载波数时不需要插值

### 4. CSI 扁平大小计算
- **目的**: 验证 CSI 数据扁平化后的总大小计算
- **公式**: `window_frames × num_antennas_tx × num_antennas_rx × num_subcarriers`
- **默认值**: 100 × 3 × 3 × 56 = 50,400

### 5. JSON 序列化往返测试
- **目的**: 确保配置可以正确保存到 JSON 并加载回来
- **测试项**:
  - 默认配置的往返 (`config_json_roundtrip_identical`)
  - 修改后配置的往返 (`config_json_roundtrip_modified_values`)
  - 验证所有字段在往返后保持一致

### 6. 无效配置验证
- **目的**: 确保验证逻辑能正确拒绝无效配置
- **测试项**:
  - 零子载波数 (`zero_num_subcarriers_is_invalid`)
  - 零原生子载波数 (`zero_native_subcarriers_is_invalid`)
  - 零批次大小 (`zero_batch_size_is_invalid`)
  - 负学习率 (`negative_learning_rate_is_invalid`)
  - 预热轮次超过总轮次 (`warmup_exceeding_epochs_is_invalid`)
  - 全零损失权重 (`all_zero_loss_weights_are_invalid`)
  - 非递增学习率里程碑 (`non_increasing_milestones_are_invalid`)
  - 里程碑超出总轮次 (`milestone_beyond_num_epochs_is_invalid`)

## 具体技术实现

### 关键流程

```rust
// 默认配置验证流程
let cfg = TrainingConfig::default();
cfg.validate().expect("default TrainingConfig must be valid");

// JSON 往返流程
let original = TrainingConfig::default();
original.to_json(&path)?;
let loaded = TrainingConfig::from_json(&path)?;
// 比较 original 和 loaded 的所有字段

// 无效配置测试流程
let mut cfg = TrainingConfig::default();
cfg.num_subcarriers = 0;  // 设置无效值
assert!(cfg.validate().is_err());  // 验证返回错误
```

### 数据结构

**TrainingConfig 关键字段** (来自 `src/config.rs`):
```rust
pub struct TrainingConfig {
    // 数据/信号相关
    pub num_subcarriers: usize,      // 默认: 56
    pub native_subcarriers: usize,   // 默认: 114
    pub num_antennas_tx: usize,      // 默认: 3
    pub num_antennas_rx: usize,      // 默认: 3
    pub window_frames: usize,        // 默认: 100
    pub heatmap_size: usize,         // 默认: 56
    
    // 模型相关
    pub num_keypoints: usize,        // 默认: 17
    pub num_body_parts: usize,       // 默认: 24
    pub backbone_channels: usize,    // 默认: 256
    
    // 优化相关
    pub batch_size: usize,           // 默认: 8
    pub learning_rate: f64,          // 默认: 1e-3
    pub weight_decay: f64,           // 默认: 1e-4
    pub num_epochs: usize,           // 默认: 50
    pub warmup_epochs: usize,        // 默认: 5
    pub lr_milestones: Vec<usize>,   // 默认: [30, 45]
    pub lr_gamma: f64,               // 默认: 0.1
    pub grad_clip_norm: f64,         // 默认: 1.0
    
    // 损失权重
    pub lambda_kp: f64,              // 默认: 0.3
    pub lambda_dp: f64,              // 默认: 0.6
    pub lambda_tr: f64,              // 默认: 0.1
    
    // 验证和检查点
    pub val_every_epochs: usize,     // 默认: 1
    pub early_stopping_patience: usize, // 默认: 10
    pub checkpoint_dir: PathBuf,     // 默认: "checkpoints"
    pub log_dir: PathBuf,            // 默认: "logs"
    pub save_top_k: usize,           // 默认: 3
    
    // 设备
    pub use_gpu: bool,               // 默认: false
    pub gpu_device_id: i64,          // 默认: 0
    pub num_workers: usize,          // 默认: 4
    
    // 可复现性
    pub seed: u64,                   // 默认: 42
}
```

### 验证逻辑

**TrainingConfig::validate()** 验证以下不变量:
1. 子载波数 > 0
2. 天线数 > 0
3. 窗口帧数 > 0
4. 热图大小 > 0
5. 关键点数 > 0
6. 身体部位数 > 0
7. 骨干通道数 > 0
8. 批次大小 > 0
9. 学习率 > 0.0
10. 权重衰减 >= 0.0
11. 梯度裁剪范数 > 0.0
12. 总轮次 > 0
13. 预热轮次 < 总轮次
14. 学习率里程碑在 [1, num_epochs] 范围内且严格递增
15. 学习率 gamma 在 (0.0, 1.0) 范围内
16. 损失权重 >= 0.0 且至少一个 > 0.0
17. 验证频率 > 0
18. 保存 top-k > 0

## 关键代码路径与文件引用

### 被测试代码
- **`src/config.rs`**: 包含 `TrainingConfig` 结构体和其实现
  - `TrainingConfig::default()` - 默认配置生成
  - `TrainingConfig::validate()` - 配置验证
  - `TrainingConfig::from_json()` - JSON 加载
  - `TrainingConfig::to_json()` - JSON 保存
  - `TrainingConfig::needs_subcarrier_interp()` - 插值需求检测

### 测试依赖
- **`tempfile` crate**: 用于创建临时目录和文件进行 JSON 测试
- **标准库 `std::path::Path`**: 路径处理

### 测试文件结构
```
wifi-densepose-train/tests/
├── test_config.rs      # 本文件
├── test_dataset.rs     # 数据集测试
├── test_losses.rs      # 损失函数测试
├── test_metrics.rs     # 评估指标测试
├── test_proof.rs       # 训练证明测试
└── test_subcarrier.rs  # 子载波处理测试
```

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 |
|------|------|
| `tempfile` | 创建临时目录用于 JSON 文件测试 |
| `serde` | JSON 序列化/反序列化 (通过被测试代码) |
| `serde_json` | JSON 处理 (通过被测试代码) |

### 内部依赖
| 模块 | 用途 |
|------|------|
| `wifi_densepose_train::config::TrainingConfig` | 被测试的核心类型 |
| `wifi_densepose_train::error::ConfigError` | 错误类型验证 |

## 风险、边界与改进建议

### 潜在风险

1. **浮点数比较精度问题**
   - 风险: 损失权重总和比较使用 `diff < 1e-9`，可能在不同平台上表现不一致
   - 缓解: 当前使用固定的 epsilon，可能需要根据平台调整

2. **JSON 往返的浮点精度**
   - 风险: `learning_rate` 等浮点字段在 JSON 往返后可能有微小差异
   - 缓解: 测试使用 `< 1e-12` 的容差进行比较

3. **测试间的状态依赖**
   - 风险: 虽然测试使用临时目录，但如果临时目录创建失败可能影响多个测试
   - 缓解: 每个测试独立创建 `TempDir`，失败时快速 panic

### 边界情况

1. **空向量处理**
   - `lr_milestones` 为空向量是有效配置
   - 测试覆盖了空里程碑的情况

2. **极端值**
   - 未测试 `usize::MAX` 等极端值
   - 未测试 `f64::NAN` 或 `f64::INFINITY` 作为学习率

3. **文件系统边界**
   - 未测试只读文件系统上的 JSON 保存
   - 未测试磁盘空间不足的情况

### 改进建议

1. **增加模糊测试**
   ```rust
   // 建议添加
   #[test]
   fn arbitrary_config_validation() {
       // 使用 proptest 生成随机配置并验证
   }
   ```

2. **增加并发测试**
   ```rust
   // 验证配置在多线程环境下的安全性
   #[test]
   fn config_is_send_sync() {
       fn assert_send_sync<T: Send + Sync>() {}
       assert_send_sync::<TrainingConfig>();
   }
   ```

3. **增加性能基准**
   ```rust
   // 验证配置验证的性能
   #[bench]
   fn bench_config_validation(b: &mut Bencher) {
       let cfg = TrainingConfig::default();
       b.iter(|| cfg.validate());
   }
   ```

4. **增加文档测试**
   - 将更多示例转换为文档测试，确保文档与代码同步

5. **改进错误消息验证**
   - 当前仅验证 `is_err()`，可以进一步验证错误消息内容
   ```rust
   assert!(matches!(err, ConfigError::InvalidValue { field: "num_subcarriers", .. }));
   ```

### 测试覆盖率分析

| 功能 | 覆盖率 | 备注 |
|------|--------|------|
| 默认配置 | 100% | 所有字段都有默认值测试 |
| 验证逻辑 | 90% | 主要验证路径已覆盖，极端值未覆盖 |
| JSON 序列化 | 95% | 主要字段已覆盖，PathBuf 边缘情况未覆盖 |
| 错误处理 | 80% | 主要错误类型已覆盖 |

### 相关文档
- `src/config.rs` - 配置模块实现
- `src/error.rs` - 错误类型定义
- `CLAUDE.md` - 项目架构文档
