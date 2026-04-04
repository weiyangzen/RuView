# training-config-sweep.json 研究文档

## 场景与职责

`training-config-sweep.json` 是 WiFi-DensePose 项目的超参数扫描配置文件，用于定义神经网络训练时的多组配置组合。该文件服务于以下场景：

1. **云端 GPU 训练**: 被 `scripts/gcloud-train.sh` 调用，支持在 Google Cloud 上运行超参数扫描（`--sweep` 模式）
2. **本地训练实验**: 为 Rust 训练管道（`rust-port/wifi-densepose-rs`）提供配置输入
3. **模型调优**: 系统性地探索学习率、批量大小、网络架构等关键超参数的影响

该文件是 ADR-072 (WiFlow Architecture) 训练策略的配套配置，支持从 128 子载波 CSI 数据训练姿态估计模型。

## 功能点目的

### 1. 基础配置 (base)
定义所有配置共享的默认参数：
- **CSI 硬件参数**: 56/114 子载波、3x3 天线配置、56x56 热图尺寸
- **训练基础参数**: 50 epoch、权重衰减 1e-4、梯度裁剪 1.0
- **早停与保存**: patience=10, save_top_k=3
- **设备配置**: GPU 设备 ID、4 个工作线程、随机种子 42

### 2. 超参数扫描矩阵 (configs)
定义 10 组差异化配置，覆盖以下维度：

| 配置名称 | 核心变量 | 实验目的 |
|---------|---------|---------|
| baseline | 默认参数 | 对照基准 |
| low_lr_large_batch | lr=1e-4, bs=16 | 低学习率+大批量稳定收敛 |
| high_lr_small_batch | lr=2e-3, bs=4 | 高学习率+小批量快速探索 |
| narrow_backbone | channels=128 | 窄骨干网络，降低 VRAM |
| short_window | frames=50 | 短窗口低延迟测试 |
| keypoint_heavy | λ_kp=0.5, λ_dp=0.4 | 强化关键点精度 |
| contrastive_heavy | λ_tr=0.5 | 强化对比学习/迁移学习 |
| wide_backbone_long_warmup | warmup=10 | 长预热+宽骨干 |
| narrow_short_aggressive | 窄骨干+短窗口+高 lr | 快速低成本探索 |
| balanced_medium | 均衡损失+中等参数 | 稳健默认配置 |

### 3. 损失权重配置
- `lambda_kp`: 关键点损失权重 (0.2-0.5)
- `lambda_dp`: DensePose 损失权重 (0.3-0.6)
- `lambda_tr`: 迁移/对比损失权重 (0.1-0.5)

## 具体技术实现

### 数据结构
```json
{
  "description": "配置描述",
  "base": { /* 共享默认参数 */ },
  "configs": [
    {
      "_name": "配置标识",
      "_description": "配置用途说明",
      /* 覆盖参数 */
    }
  ]
}
```

### 关键流程
1. **gcloud-train.sh 扫描流程** (行 307-383):
   ```bash
   SWEEP_FILE="scripts/training-config-sweep.json"
   NUM_CONFIGS=$(python3 -c "import json; print(len(json.load(open('$SWEEP_FILE'))['configs']))")
   for i in $(seq 0 $((NUM_CONFIGS - 1))); do
       # 提取单个配置并合并 base
       python3 -c "
           sweep = json.load(open('$SWEEP_FILE'))
           cfg = sweep['configs'][$i]
           base = sweep.get('base', {})
           merged = {**base, **cfg}
           json.dump(merged, open('/tmp/sweep_config_${i}.json', 'w'))
       "
       $TRAIN_BIN --config /tmp/sweep_config_${i}.json --cuda
   done
   ```

2. **配置合并逻辑**:
   - 每个配置项与 `base` 进行字典合并
   - 配置项中的值覆盖 `base` 中的同名值
   - 生成独立的临时 JSON 文件供训练二进制使用

### 参数说明

| 参数 | 类型 | 范围 | 说明 |
|-----|------|------|------|
| learning_rate | float | 1e-4 ~ 2e-3 | Adam 优化器初始学习率 |
| batch_size | int | 4 ~ 16 | 每批次样本数 |
| backbone_channels | int | 128/256 | TCN 骨干网络通道数 |
| window_frames | int | 50/100 | 时间窗口帧数 |
| warmup_epochs | int | 3 ~ 10 | 学习率预热周期 |
| lr_milestones | array | [20,40] ~ [35,48] | 学习率衰减节点 |
| lambda_kp/dp/tr | float | 0.1 ~ 0.6 | 多任务损失权重 |

## 关键代码路径与文件引用

### 调用方
- `scripts/gcloud-train.sh` (行 307-314): 扫描模式主入口
- `rust-port/wifi-densepose-rs/src/bin/train.rs`: Rust 训练二进制配置解析

### 被调用方/依赖
- `scripts/train-wiflow.js`: JavaScript 训练管道（对比实现）
- `docs/adr/ADR-072-wiflow-architecture.md`: WiFlow 架构决策记录

### 相关配置
- `firmware/esp32-csi-node/sdkconfig.qemu`: QEMU 模拟配置
- `scripts/gcloud-train.sh`: GPU 训练脚本

## 依赖与外部交互

### 外部依赖
1. **Google Cloud Platform**: gcloud CLI、GPU 配额
2. **Rust 训练管道**: `wifi-densepose-rs` crate
3. **PyTorch/libtorch**: GPU 训练后端

### 数据流
```
training-config-sweep.json
    ↓
gcloud-train.sh (--sweep)
    ↓
Python 配置提取/合并
    ↓
/tmp/sweep_config_*.json
    ↓
train --config /tmp/sweep_config_*.json --cuda
    ↓
checkpoints/sweep_*/
logs/sweep_*/
```

## 风险、边界与改进建议

### 风险
1. **配置爆炸**: 10 组配置 × 50 epoch × 云 GPU 成本可能导致高额费用
2. **配置冲突**: 未验证的参数组合可能导致训练失败（如 bs=16 + wide backbone 超出显存）
3. **版本漂移**: JSON 结构与 Rust 配置结构体不同步时解析失败

### 边界条件
- 最小节点数: 2 (mesh 测试要求)
- GPU 显存需求: 窄骨干 128ch ~ 4GB，宽骨干 256ch ~ 8GB
- 训练时长: 单配置约 30-60 分钟 (L4 GPU)

### 改进建议
1. **配置验证**: 添加 JSON Schema 验证，确保参数范围合法
2. **依赖检查**: 在 gcloud-train.sh 中增加显存估算，自动过滤超限配置
3. **增量扫描**: 支持从上次中断处继续扫描，避免重复运行
4. **结果聚合**: 添加扫描结果自动对比分析脚本，输出最优配置
5. **早停传播**: 将单配置的早停信号传播到扫描循环，节省整体时间
