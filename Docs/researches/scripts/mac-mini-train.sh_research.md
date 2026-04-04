# mac-mini-train.sh 深度研究文档

## 场景与职责

`mac-mini-train.sh` 是 WiFi-DensePose 项目的 Mac Mini M4 Pro 专用训练管道脚本。它实现了跨平台模型训练工作流，将 Windows 主机上的 CSI 数据采集与 Mac Mini 上的高性能模型训练打通，形成完整的边缘-云端协作训练闭环。

**核心职责：**
1. 在 Mac Mini M4 Pro 上执行 CSI 模型的完整训练流程
2. 通过 Tailscale VPN 与 Windows 主机同步训练数据
3. 调用 ruvllm 训练框架进行模型训练与量化
4. 执行模型基准测试验证训练质量
5. 将训练结果同步回 Windows 主机
6. 自动发布模型到 HuggingFace Hub

**部署场景：**
- 开发环境：Windows 主机采集 CSI 数据 → Mac Mini 训练模型
- 生产环境：自动化 CI/CD 管道中的模型训练节点
- 边缘-云协作：低功耗 ESP32 采集 → Windows 中转 → Mac Mini 训练

---

## 功能点目的

### 1. 环境初始化与依赖检查
- **目的**：确保 Mac Mini 具备执行训练所需的所有前置条件
- **功能**：Node.js 安装检查、代码仓库同步、系统资源检测

### 2. 跨平台数据同步
- **目的**：从 Windows 主机获取 CSI 训练数据
- **机制**：通过 Tailscale (100.102.238.73) 使用 SCP 协议安全传输
- **回退策略**：本地数据缓存，避免网络中断导致训练失败

### 3. 模型训练执行
- **目的**：利用 M4 Pro 的神经网络引擎加速模型训练
- **调用**：`train-ruvllm.js` 执行对比学习训练
- **输出**：`models/csi-ruvllm/` 目录下的训练产物

### 4. 模型基准测试
- **目的**：验证训练后模型的推理性能与准确性
- **调用**：`benchmark-ruvllm.js` 执行多维度性能评估
- **指标**：延迟、吞吐量、内存占用、量化质量

### 5. 结果同步与发布
- **目的**：将训练完成的模型分发到使用端和模型仓库
- **目标**：Windows 主机（本地使用）、HuggingFace Hub（云端共享）

---

## 具体技术实现

### 关键流程

```
┌─────────────────────────────────────────────────────────────────┐
│                    mac-mini-train.sh 执行流程                    │
├─────────────────────────────────────────────────────────────────┤
│ 1. 环境检查                                                      │
│    ├── 显示系统信息 (CPU核心数、内存容量)                          │
│    └── 检查 Node.js 可用性                                        │
│                                                                  │
│ 2. 代码同步                                                      │
│    ├── 检查 $HOME/Projects/wifi-densepose 是否存在                │
│    ├── 存在则 git pull 更新                                       │
│    └── 不存在则 git clone 全新克隆                                │
│                                                                  │
│ 3. 数据获取                                                      │
│    ├── 创建 data/recordings/ 目录                                 │
│    ├── SCP 从 Windows 主机拉取 pretrain-*.csi.jsonl              │
│    │   └── 源: ruv@100.102.238.73:Projects/wifi-densepose/...    │
│    └── 回退: 检查本地缓存数据                                      │
│                                                                  │
│ 4. 模型训练                                                      │
│    ├── 调用: node scripts/train-ruvllm.js                        │
│    ├── 输入: data/recordings/pretrain-*.csi.jsonl                │
│    ├── 输出: models/csi-ruvllm/                                  │
│    └── 日志: models/csi-ruvllm/training.log                      │
│                                                                  │
│ 5. 基准测试                                                      │
│    ├── 调用: node scripts/benchmark-ruvllm.js                    │
│    ├── 输入: 训练好的模型 + 测试数据                               │
│    └── 日志: models/csi-ruvllm/benchmark.log                     │
│                                                                  │
│ 6. 结果回传                                                      │
│    ├── SCP 推送 models/csi-ruvllm/ 到 Windows                     │
│    └── 目标: ~/Projects/wifi-densepose/models/csi-ruvllm-m4pro/  │
│                                                                  │
│ 7. HuggingFace 发布                                              │
│    ├── 检查 gcloud CLI 可用性                                     │
│    ├── 复制模型文件到 dist/models/                                │
│    ├── 调用: scripts/publish-huggingface.sh --version v0.5.4     │
│    └── 依赖: Google Cloud Secrets 中的 HF Token                  │
└─────────────────────────────────────────────────────────────────┘
```

### 数据结构

**训练数据格式 (.csi.jsonl)：**
```json
{"timestamp": 1775182186.123, "node_id": 1, "type": "raw_csi", "iq_hex": "...", "subcarriers": 64, "rssi": -45}
{"timestamp": 1775182186.145, "node_id": 1, "type": "feature", "features": [0.1, 0.2, ...], "rssi": -45}
{"timestamp": 1775182186.167, "node_id": 1, "type": "vitals", "breathing_bpm": 15.2, "heartrate_bpm": 72.5, "n_persons": 1}
```

**模型输出结构：**
```
models/csi-ruvllm/
├── model.safetensors          # SafeTensors 格式的主模型权重
├── config.json                # 模型配置 (维度、架构、版本)
├── presence-head.json         # 存在检测头权重
├── quantized/                 # 量化模型 (2/4/8-bit)
├── lora/                      # LoRA 适配器权重
├── model.rvf.jsonl           # RVF 格式模型定义
├── training-metrics.json     # 训练指标记录
├── training.log              # 训练日志
└── benchmark.log             # 基准测试日志
```

### 协议与命令

**SCP 数据传输：**
```bash
# 从 Windows 拉取数据
scp -o ConnectTimeout=5 "ruv@${WINDOWS_HOST}:Projects/wifi-densepose/data/recordings/pretrain-*.csi.jsonl" data/recordings/

# 推送结果到 Windows
scp -r -o ConnectTimeout=5 models/csi-ruvllm/ "ruv@${WINDOWS_HOST}:Projects/wifi-densepose/models/csi-ruvllm-m4pro/"
```

**训练命令：**
```bash
node scripts/train-ruvllm.js \
  --data data/recordings/pretrain-*.csi.jsonl \
  --output models/csi-ruvllm \
  --epochs 20 \
  --batch-size 32 \
  --lora-rank 4 \
  --quantize-bits 4
```

**HuggingFace 发布：**
```bash
bash scripts/publish-huggingface.sh --version v0.5.4
```

---

## 关键代码路径与文件引用

### 被调用脚本

| 脚本路径 | 职责 | 输入 | 输出 |
|---------|------|------|------|
| `scripts/train-ruvllm.js` | 对比学习训练 | CSI JSONL 数据 | 训练好的模型权重 |
| `scripts/benchmark-ruvllm.js` | 性能基准测试 | 模型 + 测试数据 | 性能指标报告 |
| `scripts/publish-huggingface.sh` | 模型发布 | 模型文件 | HuggingFace Hub |

### 相关 ADR

- **ADR-071**: ruvllm 训练管道架构
- **ADR-070**: 自监督预训练策略
- **ADR-069**: Cognitum Seed CSI 管道

### 依赖文件

```
vendor/ruvector/npm/packages/ruvllm/src/
├── contrastive.js          # 对比学习训练器 (ContrastiveTrainer)
├── training.js             # 训练管道 (TrainingPipeline)
├── lora.js                 # LoRA 适配器
├── sona.js                 # EWC 管理器、ReasoningBank
└── export.js               # SafeTensors 导出
```

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 类型 | 用途 | 版本/配置 |
|------|------|------|----------|
| Node.js | 运行时 | 执行训练脚本 | 自动通过 Homebrew 安装 |
| git | 版本控制 | 代码同步 | 系统自带 |
| scp | 文件传输 | 跨平台数据同步 | OpenSSH |
| gcloud CLI | 云服务 | HuggingFace Token 获取 | 需认证 cognitum-20260110 |
| Tailscale | 网络 | Windows-Mac 安全通信 | 100.102.238.73 |

### 网络交互

```
┌─────────────┐      Tailscale VPN      ┌─────────────┐
│   Windows   │ ◄──────────────────────► │  Mac Mini   │
│   主机       │    100.102.238.73       │   M4 Pro    │
│             │                         │             │
│ CSI 数据采集 │ ──SCP──► │ 模型训练     │             │
│ 数据存储     │ ◄──SCP── │ 结果回传     │             │
└─────────────┘                         └──────┬──────┘
                                               │
                                               ▼ HTTPS
                                        ┌─────────────┐
                                        │ HuggingFace │
                                        │    Hub      │
                                        │ (ruvnet/    │
                                        │ wifi-dense- │
                                        │ pose-pretrain│
                                        └─────────────┘
```

### Google Cloud 集成

- **项目**: `cognitum-20260110`
- **Secret**: `HUGGINGFACE_API_KEY`
- **命令**: `gcloud secrets versions access latest --secret=HUGGINGFACE_API_KEY`

---

## 风险、边界与改进建议

### 风险分析

| 风险 | 影响 | 概率 | 缓解措施 |
|------|------|------|---------|
| Windows 主机不可达 | 无法获取训练数据 | 中 | 本地数据缓存回退 |
| Tailscale 连接失败 | 数据传输中断 | 低 | 5秒连接超时 + 错误提示 |
| gcloud 认证过期 | 无法发布到 HF | 中 | 清晰的错误提示和手动回退指令 |
| 训练数据缺失 | 训练失败 | 低 | 前置数据存在性检查 |
| M4 Pro 资源不足 | 训练缓慢或 OOM | 低 | 监控内存使用，支持量化训练 |

### 边界条件

1. **数据量边界**: 脚本未限制训练数据大小，超大文件可能导致内存问题
2. **网络超时**: SCP 连接超时固定为 5 秒，弱网环境可能不足
3. **版本硬编码**: HuggingFace 版本号 v0.5.4 硬编码，需手动更新
4. **单节点训练**: 仅支持单机训练，无分布式支持

### 改进建议

1. **配置外部化**
   ```bash
   # 建议：使用配置文件替代硬编码
   source training.conf  # WINDOWS_HOST, VERSION 等配置
   ```

2. **增量同步**
   ```bash
   # 使用 rsync 替代 SCP 实现增量更新
   rsync -avz --progress "ruv@${WINDOWS_HOST}:..." data/recordings/
   ```

3. **训练监控**
   ```bash
   # 添加训练过程监控和自动恢复
   --watch 参数监控训练指标，异常时自动重启
   ```

4. **多版本管理**
   ```bash
   # 支持自动版本号生成
   VERSION=$(git describe --tags --always)
   ```

5. **错误重试机制**
   ```bash
   # 网络操作添加指数退避重试
   for i in {1..3}; do scp ... && break || sleep $((2**i)); done
   ```

6. **资源监控**
   ```bash
   # 训练前后记录系统资源使用
   vm_stat > training.vmstat.before
   # ... 训练 ...
   vm_stat > training.vmstat.after
   ```

---

## 附录：执行示例

```bash
# 正常执行流程
$ bash scripts/mac-mini-train.sh
=== WiFi-DensePose Mac Mini M4 Pro Training Pipeline ===
Host: macmini-m4 | 10 cores | 16 GB

[1/7] Setting up repository...
[2/7] Checking Node.js...
Node v20.10.0
[3/7] Copying training data from Windows machine...
  Data: 45231 lines
[4/7] Training (enhanced config for M4 Pro)...
[5/7] Benchmarking...
[6/7] Syncing results back to Windows...
[7/7] Publishing to HuggingFace...

=== Complete ===
Models: /Users/ruv/Projects/wifi-densepose/models/csi-ruvllm/
Logs: training.log, benchmark.log
```
