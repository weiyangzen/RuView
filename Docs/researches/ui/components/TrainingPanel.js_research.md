# TrainingPanel.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
TrainingPanel 是 WiFi-DensePose UI 的训练管理面板组件，负责提供完整的模型训练生命周期管理界面，包括：
- CSI (Channel State Information) 数据录制管理
- 训练任务配置与启动（普通训练、预训练、LoRA 微调）
- 实时训练进度监控与可视化
- 训练结果展示

### 1.2 在系统中的位置
- **调用方**: `ui/app.js` 通过动态导入 (lazy load) 初始化
- **依赖服务**: `training.service.js` 提供底层 API 调用
- **所在标签页**: Training Tab (`#training-panel-container`)

### 1.3 核心职责
| 职责 | 说明 |
|------|------|
| 录制管理 | 启动/停止 CSI 数据录制，展示录制列表 |
| 训练配置 | 配置 epochs、batch size、learning rate、patience 等超参数 |
| 训练启动 | 支持三种训练模式：标准训练、预训练、LoRA 微调 |
| 进度监控 | 实时 WebSocket 接收训练进度，绘制 Loss/PCK 曲线 |
| 结果展示 | 训练完成后展示最终指标 |

---

## 2. 功能点目的

### 2.1 CSI 录制管理
- **目的**: 收集用于训练的原始 WiFi CSI 数据
- **数据格式**: 录制包含 frame_count、file_size_bytes、started_at/ended_at 时间戳
- **生命周期**: 录制数据可作为数据集用于后续训练

### 2.2 训练配置面板
可配置参数：
```javascript
{
  epochs: 100,           // 训练轮数
  batch_size: 32,        // 批次大小
  learning_rate: 3e-4,   // 学习率
  patience: 15,          // 早停耐心值
  base_model: '',        // 基础模型路径（可选）
  lora_profile_name: ''  // LoRA 配置文件名（可选）
}
```

### 2.3 训练模式
| 模式 | API 端点 | 用途 |
|------|----------|------|
| Start Training | `POST /api/v1/train/start` | 标准训练流程 |
| Pretrain | `POST /api/v1/train/pretrain` | 模型预训练 |
| LoRA | `POST /api/v1/train/lora` | 低秩适配微调 |

### 2.4 实时进度可视化
- **进度条**: 展示当前 epoch / 总 epochs
- **Loss 曲线**: 训练损失随时间变化
- **PCK 曲线**: Percentage of Correct Keypoints 指标
- **实时指标**: Loss、PCK、OKS、LR、Best PCK、Patience、ETA、Phase

---

## 3. 具体技术实现

### 3.1 组件架构
```
TrainingPanel (主类)
├── State Management (状态管理)
├── DOM Rendering (DOM 渲染)
├── Event Binding (事件绑定)
└── Chart Drawing (Canvas 图表绘制)
```

### 3.2 状态管理
```javascript
this.state = {
  recordings: [],        // 录制列表
  trainingStatus: null,  // 当前训练状态
  isRecording: false,    // 是否正在录制
  configOpen: true,      // 配置面板展开状态
  loading: false,        // 全局加载状态
  error: null            // 错误信息
};

this.config = {
  epochs: 100,
  batch_size: 32,
  learning_rate: 3e-4,
  patience: 15,
  selectedRecordings: [],
  base_model: '',
  lora_profile_name: ''
};

this.progressData = { losses: [], pcks: [] };  // 训练历史数据
```

### 3.3 关键流程

#### 3.3.1 初始化流程
```javascript
constructor(container) {
  // 1. 获取容器元素
  // 2. 初始化状态
  // 3. 注入 CSS 样式
  // 4. 渲染初始界面
  // 5. 刷新数据
  // 6. 绑定事件监听
}
```

#### 3.3.2 训练启动流程
```javascript
async _launchTraining(method, extraCfg = {}) {
  // 1. 重置进度数据
  this.progressData = { losses: [], pcks: [] };
  // 2. 连接 WebSocket 进度流
  trainingService.connectProgressStream();
  // 3. 构建请求 payload
  const payload = {
    dataset_ids: this.config.selectedRecordings,
    config: { epochs, batch_size, learning_rate, ...extraCfg }
  };
  // 4. 调用对应训练 API
  await trainingService[method](payload);
}
```

#### 3.3.3 进度更新流程
```javascript
_onProgress(data) {
  // 1. 提取 train_loss 和 val_pck
  if (data.train_loss != null) this.progressData.losses.push(data.train_loss);
  if (data.val_pck != null) this.progressData.pcks.push(data.val_pck);
  // 2. 更新状态触发重渲染
  this._set({ trainingStatus: { ...this.state.trainingStatus, ...data } });
}
```

### 3.4 图表绘制实现
使用原生 Canvas API 绘制，无外部图表库依赖：

```javascript
_drawChart(id, data, opts) {
  const ctx = cv.getContext('2d');
  // 1. 清空画布
  // 2. 绘制网格线
  // 3. 绘制数据折线
  // 4. 标记最新数据点
}
```

绘制特性：
- 自适应 Y 轴范围
- 5 个 Y 轴网格线
- 最多 5 个 X 轴标签
- 颜色编码：Loss(红色 #ff6b6b)、PCK(绿色 #51cf66)

### 3.5 样式系统
采用 CSS-in-JS 方式，样式字符串内联在组件中：
- 使用 BEM-like 命名规范 (`.tp-*`)
- 暗色主题设计
- 响应式状态徽章（Idle/Training/Completed）
- 脉冲动画表示活动状态

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
/home/sansha/Github/RuView/ui/components/TrainingPanel.js
```

### 4.2 关键类和方法

| 方法 | 行号 | 用途 |
|------|------|------|
| `constructor` | 59-79 | 组件初始化 |
| `_bindEvents` | 81-90 | 绑定训练服务事件 |
| `_onProgress` | 92-96 | 处理进度更新 |
| `refresh` | 100-110 | 刷新录制列表和训练状态 |
| `_startRec` | 114-121 | 启动 CSI 录制 |
| `_stopRec` | 123-130 | 停止 CSI 录制 |
| `_delRec` | 132-139 | 删除录制 |
| `_launchTraining` | 141-158 | 启动训练任务 |
| `_stopTraining` | 160-164 | 停止训练 |
| `render` | 170-184 | 主渲染方法 |
| `_renderHeader` | 186-195 | 渲染标题栏 |
| `_renderRecordings` | 197-229 | 渲染录制列表 |
| `_renderConfig` | 231-284 | 渲染配置面板 |
| `_renderProgress` | 286-318 | 渲染进度面板 |
| `_renderComplete` | 320-338 | 渲染完成面板 |
| `_drawCharts` | 342-345 | 绘制图表 |
| `_drawChart` | 347-381 | 单图表绘制实现 |
| `destroy` | 409-414 | 组件销毁 |

### 4.3 依赖服务
```javascript
import { trainingService } from '../services/training.service.js';
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 类型 | 说明 |
|------|------|------|
| `training.service.js` | 服务 | 提供训练相关 API 调用 |
| `api.config.js` | 配置 | API 基础 URL 配置 |
| Browser APIs | 原生 | Canvas 2D, DOM, ResizeObserver |

### 5.2 API 接口

#### REST API
| 端点 | 方法 | 用途 |
|------|------|------|
| `/api/v1/train/start` | POST | 启动训练 |
| `/api/v1/train/stop` | POST | 停止训练 |
| `/api/v1/train/status` | GET | 获取训练状态 |
| `/api/v1/train/pretrain` | POST | 预训练 |
| `/api/v1/train/lora` | POST | LoRA 训练 |
| `/api/v1/recording/list` | GET | 获取录制列表 |
| `/api/v1/recording/start` | POST | 开始录制 |
| `/api/v1/recording/stop` | POST | 停止录制 |
| `/api/v1/recording/{id}` | DELETE | 删除录制 |

#### WebSocket
| 端点 | 用途 |
|------|------|
| `/ws/train/progress` | 实时训练进度流 |

### 5.3 事件系统
TrainingPanel 通过 `trainingService.on()` 订阅以下事件：
- `progress`: 训练进度更新
- `training-started`: 训练开始
- `training-stopped`: 训练停止

### 5.4 数据结构

#### 录制数据 (Recording)
```javascript
{
  id: string,
  name: string,
  frame_count: number,
  file_size_bytes: number,
  started_at: string,  // ISO 8601
  ended_at: string     // ISO 8601
}
```

#### 训练状态 (TrainingStatus)
```javascript
{
  active: boolean,
  epoch: number,
  total_epochs: number,
  train_loss: number,
  val_pck: number,
  val_oks: number,
  lr: number,
  best_pck: number,
  best_epoch: number,
  patience_remaining: number,
  eta_secs: number,
  phase: string
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| WebSocket 连接失败 | 无法接收实时进度 | 服务层已实现自动重连 |
| 大量录制数据 | 渲染性能下降 | 当前无分页，建议添加虚拟滚动 |
| Canvas 内存泄漏 | 长时间运行后内存增长 | 组件销毁时清理资源 |
| 训练进度数据累积 | 内存占用持续增长 | 建议限制历史数据长度 |

### 6.2 边界条件

1. **无录制数据**: 显示空状态提示 "Start recording CSI data to train a model"
2. **训练未开始**: 显示配置面板
3. **训练中**: 显示进度面板和实时图表
4. **训练完成**: 显示完成面板和最终指标
5. **错误状态**: 顶部显示错误横幅

### 6.3 改进建议

#### 6.3.1 性能优化
- **分页加载**: 录制列表添加分页，避免大量数据渲染
- **数据采样**: 图表数据点过多时进行采样或降采样
- **虚拟滚动**: 录制列表使用虚拟滚动

#### 6.3.2 功能增强
- **训练恢复**: 支持从断点恢复训练
- **多模型对比**: 支持同时查看多个训练任务
- **导出功能**: 导出训练日志和图表
- **预设配置**: 保存/加载常用配置模板

#### 6.3.3 代码改进
- **类型安全**: 添加 TypeScript 类型定义
- **单元测试**: 添加组件单元测试
- **错误重试**: API 调用添加指数退避重试
- **离线支持**: 缓存录制列表，支持离线查看

#### 6.3.4 用户体验
- **键盘快捷键**: 添加常用操作快捷键
- **通知系统**: 训练完成/失败时发送浏览器通知
- **历史对比**: 对比不同训练运行的指标
- **自动刷新**: 训练标签页激活时自动刷新状态

### 6.4 技术债务
1. CSS 样式全部内联，建议迁移到独立 CSS 文件或 CSS-in-JS 库
2. Canvas 图表实现较为简单，可考虑集成 Chart.js 等库
3. 缺乏输入验证，用户可能输入无效的训练参数
4. 错误处理较为简单，建议添加更详细的错误分类和恢复指导
