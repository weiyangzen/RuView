# rapid_adapt.rs 深度研究文档

## 1. 场景与职责

`rapid_adapt.rs` 实现了 **MERIDIAN Phase 5** 的少样本快速适应（Few-shot Rapid Adaptation）功能。这是 WiFi-DensePose 系统的关键能力，用于解决**域迁移问题**——当模型部署到新环境（不同房间、不同设备、不同人体特征）时，通过少量未标注的 CSI 帧快速调整模型参数。

### 1.1 核心应用场景

| 场景 | 描述 |
|------|------|
| 新环境部署 | 用户将系统搬到新房间，需要快速适应新多径环境 |
| 设备更换 | WiFi 路由器或接收设备更换，信道特性变化 |
| 人群适应 | 针对特定人群（儿童、老人）的姿势估计优化 |
| 在线学习 | 持续收集数据并增量适应环境变化 |

### 1.2 技术定位

- **输入**：未标注的 CSI 帧序列（仅需原始信号，无需关键点标注）
- **输出**：LoRA（Low-Rank Adaptation）权重增量
- **机制**：测试时训练（Test-Time Training, TTT）
- **约束**：计算资源有限，需要快速收敛

## 2. 功能点目的

### 2.1 核心组件

| 组件 | 目的 |
|------|------|
| `RapidAdaptation` | 主适配引擎，管理校准缓冲区并执行适应 |
| `AdaptationLoss` | 定义适应阶段使用的损失函数变体 |
| `AdaptationResult` | 封装适应结果（LoRA 权重、损失、统计信息） |
| `AdaptError` | 错误处理（帧数不足、无效秩等） |

### 2.2 适应损失变体

```rust
pub enum AdaptationLoss {
    ContrastiveTTT { epochs: usize, lr: f32 },      // 对比学习
    EntropyMin { epochs: usize, lr: f32 },          // 熵最小化
    Combined { epochs: usize, lr: f32, lambda_ent: f32 }, // 组合
}
```

**ContrastiveTTT**：利用时间连续性，将相邻帧视为正样本，远距离帧视为负样本
**EntropyMin**：最小化预测熵，使模型输出更自信的预测
**Combined**：同时优化对比损失和熵损失

### 2.3 LoRA 适配机制

使用低秩分解减少可训练参数：
```
原始权重: W ∈ R^(d×d)
LoRA 分解: W' = W + B·A, 其中 B ∈ R^(d×r), A ∈ R^(r×d), r << d
可训练参数量: 2·d·r (vs 原始 d²)
```

当 r=4, d=256 时，参数量从 65,536 减少到 2,048（32倍压缩）。

## 3. 具体技术实现

### 3.1 快速适应引擎

**RapidAdaptation 结构**（行93-103）：
```rust
pub struct RapidAdaptation {
    pub min_calibration_frames: usize,  // 最小校准帧数（默认200 = 10s @ 20Hz）
    pub lora_rank: usize,               // LoRA 分解秩
    pub adaptation_loss: AdaptationLoss, // 损失函数变体
    pub max_buffer_frames: usize,       // 缓冲区上限（默认10,000）
    calibration_buffer: Vec<Vec<f32>>,  // CSI 帧缓冲区
}
```

**核心流程**（行128-157）：
```rust
pub fn adapt(&self) -> Result<AdaptationResult, AdaptError> {
    // 1. 验证条件
    if self.calibration_buffer.is_empty() { return Err(...); }
    if self.lora_rank == 0 { return Err(...); }
    
    // 2. 初始化 LoRA 权重（小随机值）
    let lora_sz = 2 * fdim * self.lora_rank;
    let mut w = vec![0.01_f32; lora_sz];
    
    // 3. 梯度下降优化
    for _ in 0..epochs {
        let mut g = vec![0.0_f32; lora_sz];
        let loss = match &self.adaptation_loss {
            AdaptationLoss::ContrastiveTTT { .. } => self.contrastive_step(&w, fdim, &mut g),
            AdaptationLoss::EntropyMin { .. } => self.entropy_step(&w, fdim, &mut g),
            AdaptationLoss::Combined { lambda_ent, .. } => { /* 组合 */ }
        };
        // 参数更新
        for (wi, gi) in w.iter_mut().zip(g.iter()) { *wi -= lr * gi; }
    }
    
    Ok(AdaptationResult { lora_weights: w, ... })
}
```

### 3.2 对比学习步骤

**Triplet Loss 实现**（行159-178）：
```rust
fn contrastive_step(&self, w: &[f32], fdim: usize, grad: &mut [f32]) -> f32 {
    let margin = 1.0_f32;
    for i in 0..pairs {
        // Anchor: 当前帧, Positive: 下一帧, Negative: 远距离帧
        let (anc, pos) = (&self.calibration_buffer[i], &self.calibration_buffer[i + 1]);
        let neg = &self.calibration_buffer[(i + n / 2) % n];
        
        let (pa, pp, pn) = (self.project(anc, w, fdim), ...);
        
        // Triplet loss: max(0, d(a,p) - d(a,n) + margin)
        let trip = (l2_dist(&pa, &pp) - l2_dist(&pa, &pn) + margin).max(0.0);
        
        if trip > 0.0 {
            // 梯度计算（简化近似）
            for (j, g) in grad.iter_mut().enumerate() {
                let v = anc.get(j % fdim).copied().unwrap_or(0.0);
                *g += v * 0.01 / pairs as f32;
            }
        }
    }
}
```

### 3.3 熵最小化步骤

**熵计算与梯度**（行180-200）：
```rust
fn entropy_step(&self, w: &[f32], fdim: usize, grad: &mut [f32]) -> f32 {
    for frame in &self.calibration_buffer {
        let proj = self.project(frame, w, fdim);
        
        // 计算 logits 和 softmax
        let mut logits = vec![0.0_f32; nc];
        for (i, &v) in proj.iter().enumerate() { logits[i % nc] += v; }
        let mx = logits.iter().copied().fold(f32::NEG_INFINITY, f32::max);
        let exps: Vec<f32> = logits.iter().map(|&l| (l - mx).exp()).collect();
        let s: f32 = exps.iter().sum();
        
        // 熵: -Σ p·log(p)
        let ent: f32 = exps.iter().map(|&e| { 
            let p = e / s; 
            if p > 1e-10 { -p * p.ln() } else { 0.0 } 
        }).sum();
        
        // 梯度与熵成正比
        for (j, g) in grad.iter_mut().enumerate() {
            let v = frame.get(j % frame.len().max(1)).copied().unwrap_or(0.0);
            *g += v * ent * 0.001 / n as f32;
        }
    }
}
```

### 3.4 LoRA 投影实现

**前向投影**（行202-219）：
```rust
fn project(&self, frame: &[f32], w: &[f32], fdim: usize) -> Vec<f32> {
    let rank = self.lora_rank;
    let mut hidden = vec![0.0_f32; rank];
    
    // 第一层: x · A (A 存储在 w[0..fdim*rank])
    for r in 0..rank {
        for d in 0..fdim.min(frame.len()) {
            let idx = d * rank + r;
            if idx < w.len() { hidden[r] += w[idx] * frame[d]; }
        }
    }
    
    // 第二层: hidden · B + residual (B 存储在 w[fdim*rank..])
    let boff = fdim * rank;
    (0..fdim).map(|d| {
        let lora: f32 = (0..rank).map(|r| {
            let idx = boff + r * fdim + d;
            if idx < w.len() { w[idx] * hidden[r] } else { 0.0 }
        }).sum();
        frame.get(d).copied().unwrap_or(0.0) + lora
    }).collect()
}
```

### 3.5 环形缓冲区管理

**push_frame 实现**（行114-119）：
```rust
pub fn push_frame(&mut self, frame: &[f32]) {
    if self.calibration_buffer.len() >= self.max_buffer_frames {
        self.calibration_buffer.remove(0);  // 淘汰最旧帧
    }
    self.calibration_buffer.push(frame.to_vec());
}
```

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
rapid_adapt.rs
├── AdaptationLoss (enum)          // 行7-22
├── AdaptationResult (struct)      // 行40-50
├── AdaptError (enum)              // 行53-76
├── RapidAdaptation (struct)       // 行93-103
│   ├── new()                      // 行110-112
│   ├── push_frame()               // 行114-119
│   ├── is_ready()                 // 行121
│   ├── buffer_len()               // 行123
│   └── adapt()                    // 行128-157
│       ├── contrastive_step()     // 行159-178
│       ├── entropy_step()         // 行180-200
│       └── project()              // 行202-219
└── l2_dist()                      // 行222-224
```

### 4.2 关键代码位置

| 功能 | 行号范围 |
|------|----------|
| 损失函数枚举 | 7-38 |
| 结果/错误类型 | 40-76 |
| RapidAdaptation 结构 | 93-103 |
| 公共 API | 108-124 |
| adapt() 主函数 | 128-157 |
| 对比学习步骤 | 159-178 |
| 熵最小化步骤 | 180-200 |
| LoRA 投影 | 202-219 |
| L2 距离 | 222-224 |
| 单元测试 | 226-317 |

### 4.3 外部依赖

该模块为纯 Rust 实现，无外部 crate 依赖（除标准库外）。

## 5. 依赖与外部交互

### 5.1 与训练管道的集成

```
trainer.rs / model.rs
         │
         ▼
   RapidAdaptation
         │
         ▼
   LoRA 权重增量
         │
         ▼
   应用到模型参数
```

**集成点**：
- 训练完成后保存的模型可作为快速适应的基础
- 适应产生的 LoRA 权重可与基础模型合并或保持分离
- 支持多环境分别存储 LoRA 适配器

### 5.2 使用流程

```rust
use wifi_densepose_train::rapid_adapt::{RapidAdaptation, AdaptationLoss};

// 1. 创建适配器
let loss = AdaptationLoss::Combined { epochs: 5, lr: 0.001, lambda_ent: 0.5 };
let mut ra = RapidAdaptation::new(200, 4, loss);  // 200帧最小值, rank=4

// 2. 收集校准帧
for frame in csi_stream {
    ra.push_frame(&frame);
}

// 3. 检查就绪状态
if ra.is_ready() {
    // 4. 执行适应
    let result = ra.adapt().unwrap();
    println!("Adapted with {} frames, final loss: {}", 
             result.frames_used, result.final_loss);
    // 5. 应用 LoRA 权重到模型
    model.apply_lora(&result.lora_weights);
}
```

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 描述 | 缓解策略 |
|------|------|----------|
| **梯度近似** | 当前梯度计算使用简化近似，非精确反向传播 | 未来接入 tch 实现精确梯度 |
| **超参数敏感** | epochs/lr/lambda_ent 需要针对场景调优 | 提供自动调优工具 |
| **缓冲区溢出** | 长时间运行可能积累过多帧 | 已实现环形缓冲区 |
| **收敛失败** | 某些环境可能无法有效适应 | 添加收敛检测和回退机制 |

### 6.2 边界条件

1. **最小帧数**：`min_calibration_frames` 默认 200 帧（10秒 @ 20Hz）
   - 过少：适应效果差
   - 过多：延迟增加，计算开销大

2. **LoRA 秩选择**：
   - r=1-4：轻量适应，适合微小环境变化
   - r=8-16：更强表达能力，适合大域迁移
   - r>16： diminishing returns，增加过拟合风险

3. **帧质量**：
   - 静态场景（无人）：无信息增益
   - 高动态场景：可能包含噪声
   - 最优：正常人体活动

### 6.3 改进建议

**高优先级**：
1. **精确梯度计算**：接入 `tch` 实现真正的反向传播，替代当前近似梯度
2. **自适应学习率**：根据损失曲线自动调整学习率
3. **早停机制**：当损失不再下降时提前终止
4. **收敛检测**：检测发散情况并回退到基础模型

**中优先级**：
5. **多尺度适应**：支持不同时间尺度的适应（帧级/秒级/分钟级）
6. **元学习**：使用 MAML/Reptile 实现"学习如何适应"
7. **不确定性估计**：输出适应置信度，低置信度时提示重新校准
8. **增量适应**：支持持续适应，而非一次性校准

**低优先级**：
9. **联邦适应**：多设备协同适应，共享 LoRA 更新
10. **可视化工具**：展示适应过程中的损失曲线和特征变化
11. **A/B 测试框架**：对比不同适应策略的效果

### 6.4 测试覆盖

当前测试（226-317行）覆盖：
- ✅ 帧累积逻辑
- ✅ 就绪阈值检测
- ✅ LoRA 权重维度
- ✅ 对比损失收敛性
- ✅ 组合损失适应
- ✅ 空缓冲区错误处理
- ✅ 零秩错误处理
- ✅ 缓冲区上限淘汰
- ✅ L2 距离计算
- ✅ 损失访问器

建议补充：
- 不同秩大小的适应质量对比
- 不同损失变体的收敛速度测试
- 长时间运行的稳定性测试
- 与真实模型集成的端到端测试
