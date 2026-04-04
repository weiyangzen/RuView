# GCloud GPU Training Script 研究文档

## 文件信息
- **路径**: `scripts/gcloud-train.sh`
- **大小**: 17,924 bytes
- **类型**: Bash 自动化脚本
- **关联项目**: WiFi-DensePose Rust 训练管道

---

## 1. 场景与职责

### 1.1 使用场景

`gcloud-train.sh` 是一个完整的云端 GPU 训练自动化脚本，用于在 Google Cloud Platform (GCP) 上执行 WiFi-DensePose 模型的训练任务。主要应用场景：

1. **原型开发**: 使用 L4 GPU 进行快速迭代 (~$0.80/hr)
2. **完整训练**: 使用 A100 40GB 进行生产级训练 (~$3.60/hr)
3. **大规模实验**: 使用 H100 80GB 进行大批量快速迭代 (~$11.00/hr)
4. **超参数搜索**: 自动化执行多配置训练任务
5. **成本优化**: 自动创建/销毁 VM 避免持续计费

### 1.2 核心职责

- 创建配置好的 GCloud VM 实例（GPU + 深度学习镜像）
- 自动安装 Rust 工具链和系统依赖
- 上传本地训练数据到云端
- 执行单配置或超参数扫描训练
- 下载训练产物（模型检查点、日志）
- 自动清理 VM 资源（除非指定 `--keep-vm`）

---

## 2. 功能点目的

### 2.1 GPU 配置映射

脚本支持三种 GPU 类型，每种有不同的机器配置：

| GPU 类型 | 加速器 | 机器类型 | 启动盘 | 适用场景 |
|----------|--------|----------|--------|----------|
| L4 | nvidia-l4 | g2-standard-8 | 200GB | 原型/小批量扫描 |
| A100 | nvidia-tesla-a100 | a2-highgpu-1g | 300GB | 完整训练 |
| H100 | nvidia-h100-80gb | a3-highgpu-1g | 300GB | 大批量/快速迭代 |

### 2.2 训练模式

| 模式 | 触发条件 | 行为 |
|------|----------|------|
| **默认** | 无 `--config` | 使用内置默认配置训练 |
| **单配置** | `--config FILE` | 使用指定 JSON 配置文件 |
| **超参数扫描** | `--sweep` | 执行 `training-config-sweep.json` 中的所有配置 |
| **干运行** | `--dry-run` | 使用合成数据进行冒烟测试 |

### 2.3 超参数扫描配置

关联文件 `scripts/training-config-sweep.json` 定义 10 个配置：

```json
{
  "base": {
    "num_subcarriers": 56,
    "num_keypoints": 17,
    "num_epochs": 50,
    ...
  },
  "configs": [
    {"_name": "baseline", "learning_rate": 1e-3, "batch_size": 8, ...},
    {"_name": "low_lr_large_batch", "learning_rate": 1e-4, "batch_size": 16, ...},
    {"_name": "high_lr_small_batch", "learning_rate": 2e-3, "batch_size": 4, ...},
    // ... 共 10 个配置
  ]
}
```

扫描变量包括：
- `learning_rate`: 1e-4 ~ 2e-3
- `batch_size`: 4 ~ 16
- `backbone_channels`: 128 ~ 256
- `window_frames`: 50 ~ 100
- `warmup_epochs`: 3 ~ 10
- `lambda_kp/dp/tr`: 损失函数权重

---

## 3. 具体技术实现

### 3.1 VM 创建流程

```bash
# 1. 创建 VM 实例
gcloud compute instances create "$INSTANCE_NAME" \
    --machine-type="$MACHINE_TYPE" \
    --accelerator="type=$ACCELERATOR,count=1" \
    --image-family="common-cu121-ubuntu-2204" \
    --image-project="deeplearning-platform-release" \
    --boot-disk-size="${BOOT_DISK_GB}GB" \
    --metadata="install-nvidia-driver=True" \
    --metadata-from-file="startup-script=<(...)"

# 2. 启动脚本执行
#    - 等待 NVIDIA 驱动就绪
#    - 安装 Rust 工具链
#    - 安装系统依赖 (pkg-config, libssl-dev, cmake, clang)
#    - 配置 LIBTORCH 环境
```

### 3.2 安全机制

```bash
# 自动关机定时器（防止无限计费）
sudo shutdown -P +$((MAX_HOURS * 60)) &
```

默认最大运行时间：2 小时

### 3.3 数据上传流程

```bash
# 本地 → 云端传输
1. tar czf 压缩本地数据目录
2. gcloud compute scp 上传到 VM
3. 在 VM 上解压到 ~/wifi-densepose/data/
```

### 3.4 训练执行流程

**单配置模式**:
```bash
cd ~/wifi-densepose/rust-port/wifi-densepose-rs
./target/release/train --config ~/train-config.json --cuda
```

**扫描模式**:
```bash
for i in $(seq 0 $((NUM_CONFIGS - 1))); do
    # 提取配置 i
    python3 -c "...提取并合并配置..."
    # 执行训练
    ./target/release/train --config /tmp/sweep_config_${i}.json --cuda
    # 记录耗时
done
```

### 3.5 产物下载流程

```bash
# 在 VM 上打包
tar czf ~/training-artifacts.tar.gz checkpoints/ logs/

# 下载到本地
gcloud compute scp "${INSTANCE_NAME}:~/training-artifacts.tar.gz" \
    "${LOCAL_RESULTS}/"

# 本地解压
tar xzf "${LOCAL_RESULTS}/training-artifacts.tar.gz" -C "$LOCAL_RESULTS/"
```

---

## 4. 关键代码路径与文件引用

### 4.1 脚本内部结构

```
gcloud-train.sh
├── 配置默认值 (lines 36-49)
│   ├── PROJECT, GPU_TYPE, ZONE
│   ├── MAX_HOURS, DATA_DIR
n│   └── REPO_URL, BRANCH
├── 参数解析 (lines 53-74)
├── GPU 配置映射 (lines 78-103)
│   ├── GPU_ACCELERATOR[]
│   ├── GPU_MACHINE_TYPE[]
│   └── GPU_BOOT_DISK[]
├── gcloud 认证检查 (lines 131-138)
├── 启动脚本生成 (lines 142-203)
├── 7 步执行流程 (lines 205-455)
│   ├── [1/7] 创建 VM
│   ├── [2/7] 等待启动
│   ├── [3/7] 克隆仓库并构建
│   ├── [4/7] 上传训练数据
│   ├── [5/7] 执行训练
│   ├── [6/7] 下载结果
│   └── [7/7] 清理 VM
└── 摘要输出 (lines 457-469)
```

### 4.2 依赖的外部文件

| 文件 | 用途 |
|------|------|
| `scripts/training-config-sweep.json` | 超参数扫描配置 |
| `rust-port/wifi-densepose-rs/Cargo.toml` | Rust 项目配置 |
| `data/recordings/` | 本地训练数据源 |

### 4.3 输出目录结构

```
training-results/
└── wdp-train-{GPU_TYPE}-{TIMESTAMP}/
    ├── training-artifacts.tar.gz  # 检查点和日志
    ├── sweep-results.tar.gz       # 扫描结果（如适用）
    └── train.log                  # 训练日志
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 工具 | 用途 | 检查方式 |
|------|------|----------|
| gcloud CLI | GCP 资源管理 | `gcloud auth list` |
| git | 仓库克隆 | 系统命令 |
| tar | 数据压缩 | 系统命令 |

### 5.2 GCP 服务

| 服务 | 用途 |
|------|------|
| Compute Engine | VM 实例管理 |
| Deep Learning VM | 预配置镜像 (CUDA + PyTorch) |
| Cloud Storage (间接) | 通过 `--scopes=storage-rw` 授权 |

### 5.3 VM 内部依赖

```bash
# 系统包
apt-get install pkg-config libssl-dev cmake clang

# Rust 工具链
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Python 包（来自 Deep Learning VM）
import torch  # 用于定位 libtorch
```

### 5.4 网络架构

```
开发者机器                    Google Cloud Platform
     │                               │
     │  gcloud compute instances     │
     │  create / ssh / scp          │
     │──────────────────────────────→│
     │                               │
     │                    ┌───────────────┐
     │                    │  VM Instance  │
     │                    │  (GPU + CUDA) │
     │                    │               │
     │                    │  • Rust       │
     │                    │  • libtorch   │
     │                    │  • Train bin  │
     │                    └───────────────┘
     │                               │
     │  git clone github.com/...    │
     │  cargo build --release       │
     │  ./train --config ...        │
     │                               │
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| GPU 配额不足 | VM 创建失败 | 提前申请配额 |
| 启动脚本超时 | 训练未开始 | 15 分钟超时检查 |
| 数据上传失败 | 训练无数据 | 自动回退到 --dry-run |
| 训练进程崩溃 | 部分结果丢失 | 每配置独立执行 |
| VM 删除失败 | 持续计费 | 手动检查 + 提醒 |

### 6.2 边界条件

1. **数据大小**: 上传数据通过临时 tar 文件，受本地磁盘限制
2. **训练时长**: 默认 2 小时自动关机
3. **扫描配置数**: 受 `training-config-sweep.json` 定义限制
4. **GPU 可用性**: 某些区域/时段可能无 A100/H100

### 6.3 成本考虑

| GPU | 每小时成本 | 2小时扫描成本 |
|-----|-----------|--------------|
| L4 | ~$0.80 | ~$1.60 |
| A100 | ~$3.60 | ~$7.20 |
| H100 | ~$11.00 | ~$22.00 |

10 配置扫描（每配置 30 分钟）:
- L4: ~$4.00
- A100: ~$18.00
- H100: ~$55.00

### 6.4 改进建议

1. **抢占式实例支持**:
   ```bash
   --preemptible  # 可节省 60-80% 成本
   ```

2. **检查点恢复**:
   - 支持从之前的中断点继续训练
   - 定期同步检查点到 GCS

3. **并行扫描**:
   - 创建多个 VM 并行执行不同配置
   - 需要更复杂的协调机制

4. **自动超参数优化**:
   - 集成 Optuna 或 Ray Tune
   - 基于中间结果动态调整

5. **监控集成**:
   - 添加 TensorBoard 远程访问
   - 集成 Cloud Monitoring 告警

6. **安全增强**:
   - 使用服务账号而非用户凭证
   - 添加 VPC 防火墙规则
   - 加密传输中的数据

7. **错误恢复**:
   ```bash
   # 添加重试逻辑
   for attempt in {1..3}; do
       gcloud compute ssh ... && break
       sleep 30
   done
   ```

8. **成本预算**:
   - 添加预算告警
   - 集成 Cloud Billing API

### 6.5 测试建议

```bash
# 干运行测试（无实际训练）
bash scripts/gcloud-train.sh --dry-run --gpu l4

# 单配置测试
bash scripts/gcloud-train.sh --config my-config.json --gpu l4 --hours 1

# 小规模扫描测试
bash scripts/gcloud-train.sh --sweep --gpu l4 --hours 4

# 保留 VM 用于调试
bash scripts/gcloud-train.sh --dry-run --keep-vm
```

---

## 附录: 命令行用法

```bash
# 基本用法（L4 GPU，默认配置）
bash scripts/gcloud-train.sh

# 指定 GPU 类型和区域
bash scripts/gcloud-train.sh --gpu a100 --zone us-west1-b

# 超参数扫描
bash scripts/gcloud-train.sh --sweep --gpu l4 --hours 4

# 自定义配置
bash scripts/gcloud-train.sh --config my-training-config.json

# 干运行测试
bash scripts/gcloud-train.sh --dry-run --gpu l4

# 保留 VM 用于调试
bash scripts/gcloud-train.sh --keep-vm --instance my-test-vm

# 使用自定义数据目录
bash scripts/gcloud-train.sh --data-dir /path/to/recordings

# 完整示例
bash scripts/gcloud-train.sh \
    --gpu h100 \
    --zone us-central1-a \
    --hours 8 \
    --sweep \
    --data-dir data/recordings/experiment-1
```
