# GCloud GPU Training Script 研究文档

## 场景与职责

`gcloud-train.sh` 是 WiFi-DensePose 项目的云端训练编排脚本，用于在 Google Cloud Platform 上自动创建 GPU 虚拟机、运行 Rust 训练流水线、下载模型产物并清理资源。该脚本实现了完整的云端训练生命周期管理。

**核心职责：**
1. 按需创建配置优化的 GCloud GPU 实例
2. 自动安装 NVIDIA 驱动、Rust 工具链和 PyTorch
3. 支持单配置训练、超参数搜索和合成数据冒烟测试
4. 自动下载训练产物（检查点、日志、模型）
5. 训练完成后自动销毁 VM 以避免持续费用

**适用场景：**
- 大规模模型训练（需要 A100/H100）
- 超参数搜索（并行运行多个配置）
- 快速原型验证（L4 GPU）
- 无本地 GPU 资源的开发者

---

## 功能点目的

### 1. GPU 配置映射

脚本支持三种 GPU 类型，自动映射到对应的机器类型：

| GPU 类型 | 机器类型 | 启动盘 | 成本估算 | 适用场景 |
|----------|----------|--------|----------|----------|
| L4 | g2-standard-8 | 200GB | ~$0.80/小时 | 原型、小批量搜索 |
| A100 | a2-highgpu-1g | 300GB | ~$3.60/小时 | 完整训练 |
| H100 | a3-highgpu-1g | 300GB | ~$11.00/小时 | 大批量、快速迭代 |

### 2. 训练模式

| 模式 | 触发条件 | 行为 |
|------|----------|------|
| 单配置 | `--config file.json` | 使用指定配置文件训练 |
| 超参数搜索 | `--sweep` | 运行 `training-config-sweep.json` 中的所有配置 |
| 冒烟测试 | `--dry-run` | 使用合成数据快速验证 |
| 默认 | 无参数 | 使用默认配置训练 |

### 3. 安全与成本保护

- **自动关机**：设置 `shutdown -P +$((MAX_HOURS * 60))` 防止 VM 无限运行
- **gcloud 认证检查**：验证用户已登录并设置项目
- **可选保留**：`--keep-vm` 允许调试时保留实例

---

## 具体技术实现

### 启动脚本生成

脚本动态生成 VM 启动脚本，执行以下初始化：

```bash
STARTUP_SCRIPT='
#!/bin/bash
set -euo pipefail

# 1. 等待 NVIDIA 驱动
for i in $(seq 1 60); do
    if nvidia-smi &>/dev/null; then break; fi
    sleep 5
done

# 2. 安装 Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y

# 3. 安装系统依赖
apt-get install -y pkg-config libssl-dev cmake clang

# 4. 配置 libtorch
PYTORCH_LIB=$(python3 -c "import torch; print(torch.__path__[0] + '/lib')")
export LIBTORCH=$PYTORCH_LIB
'
```

### VM 创建参数

```bash
gcloud compute instances create "$INSTANCE_NAME" \
    --machine-type="$MACHINE_TYPE" \
    --accelerator="type=$ACCELERATOR,count=1" \
    --image-family="common-cu121-ubuntu-2204" \
    --image-project="deeplearning-platform-release" \
    --boot-disk-size="${BOOT_DISK_GB}GB" \
    --boot-disk-type="pd-ssd" \
    --maintenance-policy=TERMINATE \
    --metadata="install-nvidia-driver=True" \
    --scopes="default,storage-rw"
```

**关键配置：**
- 使用 Deep Learning VM 镜像（预装 CUDA）
- `maintenance-policy=TERMINATE`：主机维护时终止（GPU VM 不支持迁移）
- `storage-rw` 范围：允许访问 GCS 存储桶

### 训练执行流程

```
训练流程
├── 单配置模式
│   └── train --config ~/train-config.json --cuda
├── 超参数搜索模式
│   ├── 读取 sweep-configs.json
│   ├── 循环每个配置
│   │   ├── 合并 base + config
│   │   ├── 设置独立 checkpoint_dir
│   │   └── 执行训练
│   └── 收集所有结果
└── 默认模式
    └── train --cuda [--dry-run]
```

**超参数搜索配置格式：**
```json
{
  "base": { "num_epochs": 50, "seed": 42 },
  "configs": [
    {"_name": "baseline", "learning_rate": 1e-3, "batch_size": 8},
    {"_name": "low_lr", "learning_rate": 1e-4, "batch_size": 16}
  ]
}
```

### 产物下载

```bash
# 在 VM 上打包
tar czf ~/training-artifacts.tar.gz checkpoints/ logs/

# 下载到本地
LOCAL_RESULTS="training-results/${INSTANCE_NAME}"
gcloud compute scp "${INSTANCE_NAME}:~/training-artifacts.tar.gz" \
    "${LOCAL_RESULTS}/"

# 本地解压
tar xzf "${LOCAL_RESULTS}/training-artifacts.tar.gz" -C "$LOCAL_RESULTS/"
```

---

## 关键代码路径与文件引用

### 核心流程

| 阶段 | 代码位置 | 功能 |
|------|----------|------|
| 参数解析 | 53-74 | 解析 CLI 参数 |
| GPU 映射 | 78-94 | 定义 GPU 类型到机器类型的映射 |
| 认证检查 | 131-136 | 验证 gcloud 登录状态 |
| 启动脚本 | 142-203 | 生成 VM 初始化脚本 |
| VM 创建 | 205-223 | 执行 gcloud compute instances create |
| 等待就绪 | 227-246 | 轮询等待 setup 完成 |
| 代码克隆 | 248-273 | 克隆仓库并编译 |
| 数据上传 | 275-300 | 打包并上传训练数据 |
| 训练执行 | 302-400 | 根据模式执行训练 |
| 产物下载 | 402-443 | 下载并解压训练产物 |
| 清理 | 445-454 | 删除 VM（除非 --keep-vm） |

### 依赖文件

| 文件 | 路径 | 关系 |
|------|------|------|
| 训练配置 | `scripts/training-config-sweep.json` | 超参数搜索配置 |
| 训练二进制 | `rust-port/wifi-densepose-rs/target/release/train` | 实际训练程序 |
| 数据目录 | `data/recordings/` | 默认训练数据来源 |

### 训练配置示例

```json
{
  "num_subcarriers": 56,
  "native_subcarriers": 114,
  "num_antennas_tx": 3,
  "num_antennas_rx": 3,
  "heatmap_size": 56,
  "num_keypoints": 17,
  "num_body_parts": 24,
  "learning_rate": 1e-3,
  "batch_size": 8,
  "backbone_channels": 256,
  "window_frames": 100,
  "num_epochs": 50
}
```

---

## 依赖与外部交互

### 外部依赖

| 工具 | 用途 | 安装检查 |
|------|------|----------|
| gcloud CLI | GCP 资源管理 | 运行时检查 |
| git | 代码克隆 | VM 预装 |
| cargo/rustc | Rust 编译 | VM 启动脚本安装 |
| nvidia-smi | GPU 验证 | VM 预装 |
| python3 | 配置处理 | VM 预装 |

### 外部系统交互

```
┌─────────────────┐     gcloud API      ┌─────────────────┐
│  gcloud-train   │ ──────────────────> │  Google Cloud   │
│     (本地)       │   create instance   │   Platform      │
└─────────────────┘                     └─────────────────┘
        │                                        │
        │ SSH (gcloud compute ssh)               │
        ▼                                        ▼
┌─────────────────┐                     ┌─────────────────┐
│   VM Instance   │                     │   GPU (L4/      │
│  (Ubuntu 22.04) │ <─── CUDA/PyTorch ──┤  A100/H100)     │
└─────────────────┘                     └─────────────────┘
        │
        │ git clone
        ▼
┌─────────────────┐
│  WiFi-DensePose │
│   Repository    │
└─────────────────┘
```

### GCP 权限要求

| 权限 | 用途 |
|------|------|
| `compute.instances.create` | 创建 VM |
| `compute.instances.delete` | 删除 VM |
| `compute.instances.setMetadata` | 设置启动脚本 |
| `compute.instances.get` | 查询 VM 状态 |
| `compute.instances.osLogin` | SSH 访问 |
| `compute.disks.create` | 创建启动盘 |

---

## 风险、边界与改进建议

### 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| VM 启动失败 | 训练无法进行 | 15 分钟超时检查 |
| 训练中断 | 进度丢失 | 定期保存检查点 |
| 成本超支 | 高额账单 | 自动关机 + 默认 2 小时限制 |
| 配额不足 | GPU 不可用 | 提前检查配额 |
| 网络中断 | 数据上传失败 | 重试机制和本地缓存 |

### 边界条件

1. **数据大小限制**：训练数据通过 SCP 上传，大数据集建议使用 GCS
2. **VM 命名**：自动生成基于时间戳的名称，避免冲突
3. **SSH 延迟**：gcloud compute ssh 首次连接可能有 10-30 秒延迟
4. **Rust 编译时间**：首次编译可能需要 10-20 分钟

### 改进建议

1. **可靠性增强**
   - 添加训练中断恢复机制（从最新检查点继续）
   - 实现训练进度监控和自动告警
   - 添加 VM 健康检查和自动重启

2. **功能扩展**
   - 支持多 GPU 训练（分布式数据并行）
   - 集成 TensorBoard 远程访问
   - 支持自定义 Docker 镜像

3. **成本优化**
   - 实现抢占式实例支持（降低成本 60-80%）
   - 添加自动空闲检测和暂停
   - 支持按需实例类型切换

4. **用户体验**
   - 添加训练实时日志流式传输
   - 实现 Web UI 管理训练任务
   - 支持训练配置模板

5. **安全加固**
   - 使用服务账号而非用户凭证
   - 添加 VPC 和防火墙规则配置
   - 实现训练数据加密传输

6. **CI/CD 集成**
   - 添加 GitHub Actions 工作流模板
   - 支持训练触发 webhook
   - 集成模型注册表自动上传
