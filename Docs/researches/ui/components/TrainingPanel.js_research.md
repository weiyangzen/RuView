# TrainingPanel.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
TrainingPanel 是 WiFi-DensePose UI 中的**训练管理面板组件**，负责提供完整的模型训练生命周期管理界面。它是训练流程的可视化入口，集成在应用的 Training Tab 中。

### 1.2 核心职责
- **CSI 数据录制管理**：启动/停止 CSI 数据采集录制
- **训练配置管理**：配置训练超参数（epochs、batch_size、learning_rate、patience 等）
- **训练任务调度**：支持三种训练模式（标准训练、预训练、LoRA 微调）
- **实时进度监控**：通过 WebSocket 接收并可视化训练进度
- **训练结果展示**：显示训练完成后的最终指标和图表

### 1.3 在系统架构中的位置
```
┌─────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose UI                        │
├─────────────────────────────────────────────────────────────┤
│  app.js (主入口)                                            │
│       └── initTrainingTab()                                 │
│               └── TrainingPanel (本组件)                    │
│                       ├── training.service.js (API 服务)   │
│                       │       └── WebSocket / REST API     │
│                       └── Backend Training Server          │
└─────────────────────────────────────────────────────────────┘
```

### 1.4 调用方
- **app.js**: 通过动态导入 (`import('./components/TrainingPanel.js')`) 懒加载组件
- **LiveDemoTab.js**: 通过 "Open Training Panel" 按钮触发训练面板弹窗

---

## 2. 功能点目的

### 2.1 CSI 录制管理
| 功能 | 目的 | 用户价值 |
|------|------|----------|
| 开始录制 | 捕获 CSI 数据用于训练数据集构建 | 为模型训练准备原始数据 |
| 停止录制 | 结束当前录制会话 | 控制数据采集时长 |
| 录制列表 | 展示历史录制记录 | 管理已有数据集 |
| 删除录制 | 清理不需要的录制文件 | 释放存储空间 |

### 2.2 训练配置
| 配置项 | 默认值 | 用途 |
|--------|--------|------|
| Epochs | 100 | 训练迭代轮数 |
| Batch Size | 32 | 每批次样本数 |
| Learning Rate | 3e-4 | 优化器学习率 |
| Early Stop Patience | 15 | 早停耐心值 |
| Base Model | '' | 迁移学习的基础模型路径 |
| LoRA Profile | '' | LoRA 微调配置文件名 |

### 2.3 训练模式
1. **Start Training**: 标准训练流程，使用选中的数据集从头训练
2. **Pretrain**: 预训练模式，在大规模数据上学习通用特征
3. **LoRA**: 低秩适应微调，基于基础模型进行参数高效微调

### 2.4 进度可视化
- **进度条**: 显示当前 epoch / 总 epochs 的百分比
- **实时图表**: Loss 曲线和 PCK (Percentage of Correct Keypoints) 曲线
- **指标网格**: Loss、PCK、OKS、LR、Best PCK、Patience、ETA、Phase

---

## 3. 具体技术实现

### 3.1 类结构
```javascript
export default class TrainingPanel {
  constructor(container)     // 初始化，注入样式，绑定事件
  _bindEvents()              // 订阅 trainingService 事件
  refresh()                  // 获取录制列表和训练状态
  
  // 动作方法
  _startRec()                // 开始录制
  _stopRec()                 // 停止录制
  _delRec(id)                // 删除录制
  _launchTraining(method, extraCfg)  // 启动训练
  _stopTraining()            // 停止训练
  
  // 渲染方法
  render()                   // 主渲染入口
  _renderHeader()            // 头部状态栏
  _renderRecordings()        // 录制列表
  _renderConfig()            // 配置表单
  _renderProgress()          // 训练进度
  _renderComplete()          // 完成状态
  
  // 图表绘制
  _drawCharts()              // 绘制 Loss/PCK 图表
  _drawChart(id, data, opts) // 通用图表绘制
}
```

### 3.2 状态管理
```javascript
this.state = {
  recordings: [],           // CSI 录制记录列表
  trainingStatus: null,     // 当前训练状态
  isRecording: false,       // 是否正在录制
  configOpen: true,         // 配置面板展开状态
  loading: false,           // 全局加载状态
  error: null               // 错误信息
};

this.config = {
  epochs: 100,
  batch_size: 32,
  learning_rate: 3e-4,
  patience: 15,
  selectedRecordings: [],   // 选中的数据集 ID 列表
  base_model: '',
  lora_profile_name: ''
};

this.progressData = {
  losses: [],               // 训练损失历史
  pcks: []                  // PCK 指标历史
};
```

### 3.3 关键流程

#### 3.3.1 训练启动流程
```
用户点击 "Start Training"
    │
    ▼
_launchTraining('startTraining', { patience, base_model })
    │
    ├── 重置 progressData
    ├── trainingService.connectProgressStream()  // 建立 WebSocket
    └── trainingService.startTraining(payload)   // POST /api/v1/train/start
                │
                ▼
        后端开始训练，通过 WebSocket 推送进度
                │
                ▼
        _onProgress(data) 接收实时更新
                │
                ▼
        更新 state.trainingStatus 和 progressData
                │
                ▼
        render() 重新渲染，显示进度面板
```

#### 3.3.2 WebSocket 进度流
```javascript
// 连接进度流
connectProgressStream() {
  const url = buildWsUrl('/ws/train/progress');  // ws://host/ws/train/progress
  const ws = new WebSocket(url);
  
  ws.onmessage = (event) => {
    const data = JSON.parse(event.data);
    // data: { epoch, total_epochs, train_loss, val_pck, val_oks, lr, best_pck, best_epoch, patience_remaining, eta_secs, phase }
    this.emit('progress', data);
  };
}
```

#### 3.3.3 图表绘制算法
```javascript
_drawChart(id, data, opts) {
  // 1. 清空画布，绘制背景
  ctx.fillStyle = '#0d1117';
  ctx.fillRect(0, 0, w, h);
  
  // 2. 计算 Y 轴范围
  let yMin = opts.yMin ?? Math.min(...data);
  let yMax = opts.yMax ?? Math.max(...data);
  
  // 3. 绘制网格线
  for (let i = 0; i <= 4; i++) {
    const y = p.t + (ph / 4) * i;
    // 绘制水平网格线
    // 绘制 Y 轴标签
  }
  
  // 4. 绘制数据线
  ctx.strokeStyle = opts.color;
  data.forEach((v, i) => {
    const x = p.l + (pw * i) / (data.length - 1 || 1);
    const y = p.t + ph - ((v - yMin) / (yMax - yMin)) * ph;
    i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
  });
  ctx.stroke();
  
  // 5. 绘制最新数据点
  const ly = ...; // 计算最新点 Y 坐标
  ctx.beginPath();
  ctx.arc(p.l + pw, ly, 3, 0, Math.PI * 2);
  ctx.fill();
}
```

### 3.4 数据结构

#### 3.4.1 录制记录结构
```javascript
{
  id: string,              // 录制唯一标识
  name: string,            // 录制名称
  frame_count: number,     // 帧数
  file_size_bytes: number, // 文件大小
  started_at: string,      // ISO 时间戳
  ended_at: string         // ISO 时间戳
}
```

#### 3.4.2 训练状态结构
```javascript
{
  active: boolean,         // 是否正在训练
  epoch: number,           // 当前 epoch
  total_epochs: number,    // 总 epochs
  train_loss: number,      // 训练损失
  val_pck: number,         // 验证 PCK
  val_oks: number,         // 验证 OKS
  lr: number,              // 当前学习率
  best_pck: number,        // 最佳 PCK
  best_epoch: number,      // 最佳 epoch
  patience_remaining: number, // 剩余耐心值
  eta_secs: number,        // 预计剩余时间
  phase: string            // 当前阶段
}
```

### 3.5 样式系统
组件使用内联 CSS-in-JS 方式，通过 `TP_STYLES` 常量定义所有样式：
- **BEM 命名规范**: `.tp-panel`, `.tp-header`, `.tp-section` 等
- **CSS 变量**: 使用 rgba 颜色值实现暗色主题
- **动画效果**: `@keyframes tp-pulse` 实现训练中的脉冲动画
- **响应式**: 使用 flex/grid 布局适应不同尺寸

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图
```
TrainingPanel.js
├── training.service.js (运行时依赖)
│   ├── api.config.js
│   └── api.service.js
├── app.js (调用方)
└── LiveDemoTab.js (调用方)
```

### 4.2 关键代码位置

| 功能 | 行号 | 代码片段 |
|------|------|----------|
| 构造函数 | 59-79 | `constructor(container)` |
| 样式注入 | 401-407 | `_injectStyles()` |
| 事件绑定 | 81-89 | `_bindEvents()` |
| 训练启动 | 141-158 | `_launchTraining(method, extraCfg)` |
| 进度处理 | 92-96 | `_onProgress(data)` |
| 图表绘制 | 342-381 | `_drawChart(id, data, opts)` |
| 主渲染 | 170-184 | `render()` |

### 4.3 API 端点映射

| 功能 | Service 方法 | HTTP 方法 | 端点 |
|------|-------------|-----------|------|
| 列出录制 | `listRecordings()` | GET | `/api/v1/recording/list` |
| 开始录制 | `startRecording(config)` | POST | `/api/v1/recording/start` |
| 停止录制 | `stopRecording()` | POST | `/api/v1/recording/stop` |
| 删除录制 | `deleteRecording(id)` | DELETE | `/api/v1/recording/{id}` |
| 开始训练 | `startTraining(config)` | POST | `/api/v1/train/start` |
| 停止训练 | `stopTraining()` | POST | `/api/v1/train/stop` |
| 训练状态 | `getTrainingStatus()` | GET | `/api/v1/train/status` |
| 预训练 | `startPretraining(config)` | POST | `/api/v1/train/pretrain` |
| LoRA 训练 | `startLoraTraining(config)` | POST | `/api/v1/train/lora` |
| 进度流 | `connectProgressStream()` | WebSocket | `/ws/train/progress` |

---

## 5. 依赖与外部交互

### 5.1 直接依赖
```javascript
import { trainingService } from '../services/training.service.js';
```

### 5.2 依赖服务详解

#### training.service.js
- **类型**: ES Module 单例
- **职责**: 封装所有训练相关的 API 调用和 WebSocket 管理
- **关键方法**:
  - `on(event, callback)`: 事件订阅（progress, training-started, training-stopped）
  - `connectProgressStream()`: 建立 WebSocket 连接
  - `disconnectProgressStream()`: 关闭 WebSocket

#### api.service.js
- **类型**: 底层 HTTP 客户端
- **职责**: 处理 REST API 请求的拦截、错误处理、认证

#### api.config.js
- **类型**: 配置常量
- **关键导出**: `buildWsUrl()` - 构建 WebSocket URL

### 5.3 浏览器 API 使用
| API | 用途 |
|-----|------|
| `document.createElement()` | 动态创建 DOM 元素 |
| `document.getElementById()` | 获取容器元素 |
| `ResizeObserver` | 监听容器尺寸变化（通过父组件） |
| `CanvasRenderingContext2D` | 绘制训练进度图表 |
| `WebSocket` | 实时接收训练进度（在 service 层） |

### 5.4 外部数据流
```
┌─────────────────────────────────────────────────────────────┐
│                     Backend Server                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ Recording   │  │ Training    │  │ WebSocket Progress  │  │
│  │ API         │  │ API         │  │ Stream              │  │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘  │
└─────────┼────────────────┼────────────────────┼─────────────┘
          │                │                    │
          ▼                ▼                    ▼
┌─────────────────────────────────────────────────────────────┐
│                  training.service.js                        │
│                     (API Client)                            │
└─────────────────────────┬───────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
   ┌────────────┐  ┌────────────┐  ┌────────────┐
   │   REST     │  │   REST     │  │  WebSocket │
   │  Response  │  │  Response  │  │   Events   │
   └─────┬──────┘  └─────┬──────┘  └─────┬──────┘
         │               │               │
         ▼               ▼               ▼
   ┌────────────────────────────────────────────┐
   │         TrainingPanel.js                   │
   │  ┌─────────────┐      ┌─────────────┐      │
   │  │    State    │◄────►│   Render    │      │
   │  │  Management │      │   Engine    │      │
   │  └─────────────┘      └─────────────┘      │
   └────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存泄漏风险
```javascript
// 当前实现：事件监听器在 destroy 中清理
this.unsubscribers.forEach(fn => fn());

// 风险：如果组件被异常卸载，可能未调用 destroy()
// 建议：使用 WeakRef 或确保在 beforeunload 中清理
```

#### 6.1.2 WebSocket 重连问题
- **问题**: `connectProgressStream()` 没有自动重连机制
- **影响**: 网络波动可能导致进度流中断
- **缓解**: training.service.js 中有基本的错误处理

#### 6.1.3 Canvas 性能问题
- **问题**: 每次进度更新都重绘整个图表
- **影响**: 高频更新时（每 epoch）可能导致主线程阻塞
- **建议**: 使用 requestAnimationFrame 节流或使用 OffscreenCanvas

### 6.2 边界情况

| 场景 | 当前行为 | 潜在问题 |
|------|----------|----------|
| 无录制数据时启动训练 | 允许启动（空数据集） | 后端可能报错 |
| 训练进行中刷新页面 | 状态丢失，显示 Idle | 无法恢复训练进度 |
| 同时启动多个训练 | 可以多次点击 | 后端可能拒绝或冲突 |
| 长时间训练（>24h） | ETA 显示为 "xh xm" | 可能溢出 |
| 浏览器标签页后台 | 继续接收 WebSocket | 资源浪费 |

### 6.3 改进建议

#### 6.3.1 功能增强
1. **训练恢复**: 支持从 checkpoint 恢复训练
   ```javascript
   // 建议添加
   async resumeTraining(checkpointId) {
     await trainingService.post('/api/v1/train/resume', { checkpoint_id: checkpointId });
   }
   ```

2. **批量操作**: 支持多选录制进行批量删除
3. **训练历史**: 持久化训练历史记录到 localStorage
4. **导出功能**: 支持导出训练日志和图表为图片/CSV

#### 6.3.2 性能优化
1. **虚拟滚动**: 录制列表多时（>100）使用虚拟滚动
2. **图表优化**: 使用 WebGL 或 Chart.js 替代原生 Canvas
3. **防抖刷新**: `refresh()` 方法添加防抖处理

#### 6.3.3 代码质量
1. **TypeScript 迁移**: 添加类型定义提高可维护性
2. **单元测试**: 为核心逻辑添加测试覆盖
3. **错误边界**: 添加 React Error Boundary 类似机制

#### 6.3.4 安全改进
1. **输入验证**: 对配置参数进行范围校验
   ```javascript
   // 建议添加
   validateConfig(config) {
     if (config.epochs < 1 || config.epochs > 10000) throw new Error('Invalid epochs');
     if (config.learning_rate <= 0) throw new Error('Invalid learning rate');
   }
   ```

2. **XSS 防护**: 对录制名称进行 HTML 转义

### 6.4 相关 ADR
- **ADR-036**: RVF Training Pipeline UI - 训练管道 UI 架构决策

---

## 附录：代码统计

| 指标 | 数值 |
|------|------|
| 总行数 | 419 行 |
| 代码行数 | ~350 行 |
| 方法数 | 20+ 个 |
| 依赖模块 | 1 个 (training.service.js) |
| CSS 行数 | 57 行（内联样式） |

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
