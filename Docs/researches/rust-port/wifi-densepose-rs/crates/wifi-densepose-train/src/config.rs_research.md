# config.rs 深度研究文档

## 场景与职责

`config.rs` 是 WiFi-DensePose 训练流水线的**配置管理中心**，作为所有超参数、数据集形状、损失权重和基础设施设置的单一事实来源（Single Source of Truth）。该模块通过 serde 实现 JSON 序列化，支持配置从 checkpoint 文件的存储和恢复。

### 核心职责
1. **配置定义**：定义 `TrainingConfig` 结构体，包含训练所需的全部参数
2. **默认值管理**：提供符合论文实验设置的默认配置值
3. **配置验证**：实现全面的配置一致性校验
4. **持久化**：支持 JSON 格式的配置读写
5. **子载波插值检测**：判断是否需要子载波插值

---

## 功能点目的

### 1. TrainingConfig 结构体

| 字段类别 | 字段名 | 默认值 | 用途 |
|---------|--------|--------|------|
| **数据/信号** | `num_subcarriers` | 56 | 插值后的子载波数量（系统目标） |
| | `native_subcarriers` | 114 | 原始数据集的子载波数量（MM-Fi 提供 114） |
| | `num_antennas_tx` | 3 | 发射天线数量 |
| | `num_antennas_rx` | 3 | 接收天线数量 |
| | `window_frames` | 100 | 时间滑动窗口长度（帧数） |
| | `heatmap_size` | 56 | 关键点热力图输出的边长（H = W） |
| **模型** | `num_keypoints` | 17 | 人体关键点数量（COCO 17 关节骨架） |
| | `num_body_parts` | 24 | DensePose 身体部位类别数 |
| | `backbone_channels` | 256 | 骨干编码器的特征图通道数 |
| **优化** | `batch_size` | 8 | 小批量大小 |
| | `learning_rate` | 1e-3 | Adam/AdamW 优化器的初始学习率 |
| | `weight_decay` | 1e-4 | L2 权重衰减正则化系数 |
| | `num_epochs` | 50 | 训练总轮数 |
| | `warmup_epochs` | 5 | 初始线性预热轮数 |
| | `lr_milestones` | [30, 45] | 学习率调整里程碑（多步调度器） |
| | `lr_gamma` | 0.1 | 每个里程碑的学习率乘数 |
| | `grad_clip_norm` | 1.0 | 梯度裁剪的最大 L2 范数 |
| **损失权重** | `lambda_kp` | 0.3 | 关键点热力图损失项权重 |
| | `lambda_dp` | 0.6 | DensePose 身体部位/UV 坐标损失权重 |
| | `lambda_tr` | 0.1 | 跨模态迁移/域对齐损失权重 |
| **验证/Checkpoint** | `val_every_epochs` | 1 | 每 N 轮运行验证 |
| | `early_stopping_patience` | 10 | 早停耐心值（连续验证轮数） |
| | `checkpoint_dir` | "checkpoints" | 模型 checkpoint 保存目录 |
| | `log_dir` | "logs" | TensorBoard/CSV 日志目录 |
| | `save_top_k` | 3 | 保留的最佳 checkpoint 数量 |
| **设备** | `use_gpu` | false | 是否使用 CUDA GPU |
| | `gpu_device_id` | 0 | CUDA 设备索引 |
| | `num_workers` | 4 | 后台数据加载线程数 |
| **可复现性** | `seed` | 42 | 全局随机种子 |

### 2. 配置验证规则

`validate()` 方法实现了以下不变量检查：

```rust
// 基本非零检查
num_subcarriers > 0
native_subcarriers > 0
num_antennas_tx > 0
num_antennas_rx > 0
window_frames > 0
heatmap_size > 0
num_keypoints > 0
num_body_parts > 0
backbone_channels > 0
batch_size > 0

// 优化参数约束
learning_rate > 0.0
weight_decay >= 0.0
grad_clip_norm > 0.0
num_epochs > 0
warmup_epochs < num_epochs

// 学习率里程碑约束
lr_milestones 必须在 [1, num_epochs] 范围内
lr_milestones 必须严格递增
lr_gamma 必须在 (0.0, 1.0) 范围内

// 损失权重约束
lambda_kp >= 0.0
lambda_dp >= 0.0
lambda_tr >= 0.0
至少一个损失权重必须 > 0.0

// 验证/checkpoint 约束
val_every_epochs > 0
save_top_k > 0
```

---

## 具体技术实现

### 1. JSON 序列化与反序列化

```rust
// 从 JSON 文件加载配置
pub fn from_json(path: &Path) -> Result<Self, ConfigError>

// 将配置保存为 JSON 文件
pub fn to_json(&self, path: &Path) -> Result<(), ConfigError>
```

**实现细节**：
- 使用 `serde_json::from_str` 进行反序列化
- 使用 `serde_json::to_string_pretty` 生成格式化 JSON
- 自动创建父目录（`create_dir_all`）
- 加载后自动调用 `validate()` 验证

### 2. 子载波插值检测

```rust
pub fn needs_subcarrier_interp(&self) -> bool {
    self.native_subcarriers != self.num_subcarriers
}
```

当原始数据集子载波数量与目标数量不一致时，触发插值处理。

### 3. 错误处理

配置错误通过 `ConfigError` 枚举传递：
- `InvalidValue`：字段值无效
- `FileRead`：文件读取失败
- `ParseError`：JSON 解析失败
- `PathNotFound`：路径不存在

---

## 关键代码路径与文件引用

### 内部依赖

```
config.rs
    ├── use crate::error::ConfigError  (error.rs)
    └── use serde::{Deserialize, Serialize}
```

### 外部调用方

通过 `grep -r "TrainingConfig" --include="*.rs"` 分析：

| 调用方 | 用途 |
|--------|------|
| `trainer.rs` | 训练器使用配置初始化 |
| `dataset.rs` | 数据集使用配置参数 |
| `bin/train.rs` | CLI 工具加载配置 |
| `lib.rs` | 重新导出 |

### 关键代码路径

```
TrainingConfig::default() 
    └── 初始化所有默认值

TrainingConfig::from_json(path)
    ├── std::fs::read_to_string
    ├── serde_json::from_str
    └── validate()
        └── 逐个字段验证

TrainingConfig::to_json(path)
    ├── create_dir_all(parent)
    ├── serde_json::to_string_pretty
    └── std::fs::write
```

---

## 依赖与外部交互

### 直接依赖

| crate | 用途 |
|-------|------|
| `serde` | JSON 序列化/反序列化 |
| `std::path` | 路径处理 |
| `thiserror` | 错误定义（通过 error.rs） |

### 配置与外部系统的交互

```
TrainingConfig
    ├── 被 dataset.rs 读取 → 控制数据加载参数
    ├── 被 trainer.rs 读取 → 控制训练流程
    ├── 被 model.rs 读取 → 控制模型结构
    └── 序列化为 JSON → 保存到 checkpoint 文件
```

---

## 风险、边界与改进建议

### 当前风险

1. **路径硬编码风险**：
   - `checkpoint_dir` 和 `log_dir` 使用相对路径 `"checkpoints"` 和 `"logs"`
   - 在不同工作目录运行可能导致路径混乱

2. **学习率调度器单一**：
   - 仅支持多步调度器（MultiStep）
   - 不支持 CosineAnnealing、OneCycle 等现代调度器

3. **GPU 设备索引类型**：
   - `gpu_device_id` 使用 `i64` 类型，但应为 `usize`

### 边界条件

1. **空配置验证**：
   - 所有数值字段必须 > 0（除 weight_decay 外）
   - 损失权重总和必须 > 0

2. **里程碑边界**：
   - `lr_milestones` 必须严格递增且在有效范围内

3. **预热轮数约束**：
   - `warmup_epochs` 必须严格小于 `num_epochs`

### 改进建议

1. **增强配置系统**：
   ```rust
   // 建议：支持环境变量覆盖
   #[serde(env = "WIFI_DENSEPOSE_BATCH_SIZE")]
   pub batch_size: usize,
   ```

2. **添加配置版本**：
   ```rust
   pub config_version: String,  // 用于配置迁移
   ```

3. **支持更多调度器**：
   ```rust
   pub enum LrScheduler {
       MultiStep { milestones: Vec<usize>, gamma: f64 },
       CosineAnnealing { t_max: usize, eta_min: f64 },
       OneCycle { max_lr: f64, pct_start: f64 },
   }
   ```

4. **路径验证**：
   ```rust
   // 在 validate() 中添加
   if !self.checkpoint_dir.is_absolute() {
       warn!("checkpoint_dir is relative, may cause issues");
   }
   ```

5. **添加配置文档生成**：
   ```rust
   /// 生成 Markdown 格式的配置文档
   pub fn generate_docs() -> String
   ```

### 测试覆盖

当前测试覆盖：
- ✅ 默认配置验证
- ✅ JSON 往返序列化
- ✅ 各字段边界值验证
- ✅ 子载波插值检测

建议增加：
- 配置文件权限错误测试
- 大数值溢出测试
- 并发配置访问测试
