# sensing.ts 研究文档

## 场景与职责

sensing.ts 是 RuView 移动端应用的核心类型定义文件，位于 ui/mobile/src/types/sensing.ts。它定义了 WiFi-DensePose 感知系统的完整数据模型，包括 WiFi CSI（Channel State Information）节点数据、信号特征提取、运动分类、信号场可视化以及生命体征监测等。这些类型是整个应用数据流的基础，连接硬件感知层和 UI 展示层。

## 功能点目的

### 1. ConnectionStatus (连接状态)
- **目的**: 定义 WebSocket 连接的统一状态机
- **取值**: disconnected | connecting | connected | simulated
- **用途**: 驱动连接状态指示器、模式切换逻辑

### 2. SensingNode (感知节点)
- **目的**: 描述单个 WiFi 感知节点的数据
- **字段**: node_id, rssi_dbm, position[x,y,z], amplitude[], subcarrier_count

### 3. FeatureSet (特征集合)
- **目的**: 封装从原始 CSI 数据提取的机器学习特征
- **核心特征**: mean_rssi, variance, motion_band_power, breathing_band_power, spectral_entropy
- **扩展特征**: std, dominant_freq_hz, change_points, spectral_power

### 4. Classification (分类结果)
- **目的**: 运动检测和存在性分类的输出
- **字段**: motion_level (absent/present_still/active), presence, confidence

### 5. SignalField (信号场)
- **目的**: 支持 3D 热力图可视化
- **字段**: grid_size[x,y,z], values数组

### 6. VitalsData (生命体征数据)
- **目的**: 呼吸和心率监测数据
- **兼容性设计**: 支持 Rust 后端和 Node 后端的字段命名差异
- **字段**: breathing_bpm/rate_bpm, hr_proxy_bpm/heart_rate_bpm, confidence

### 7. PoseKeypoint & PersonDetection
- **目的**: 人体姿态估计结果
- **字段**: name, x, y, z, confidence, keypoints[]

### 8. SensingFrame (感知帧)
- **目的**: 完整的感知数据帧，整合所有子类型
- **核心字段**: type, timestamp, source, tick, nodes[], features, classification, signal_field, vital_signs, persons[], estimated_persons

## 具体技术实现

### 类型层次结构

sensing.ts 类型体系包含：
- 基础类型：ConnectionStatus
- 原始数据层：SensingNode
- 特征提取层：FeatureSet（时域/频域/信息熵特征）
- 分类层：Classification（运动级别/存在性/置信度）
- 可视化层：SignalField（3D网格数据）
- 生命体征层：VitalsData（呼吸/心率）
- 姿态层：PoseKeypoint, PersonDetection
- 数据整合层：SensingFrame

### 数据流流程

硬件层(ESP32/Rust后端) → WebSocket /ws/sensing → ws.service.ts接收 → 解析为SensingFrame → poseStore.handleFrame(frame) → 分发到各组件

各组件用途：
- LiveScreen: 3D可视化
- VitalsScreen: 生命体征图表
- ZonesScreen: 热力图
- MATScreen: 幸存者检测

### 关键算法

运动检测逻辑(simulation.service.ts):
- isPresent = variance > SIGNAL_FIELD_PRESENCE_LEVEL
- isActive = motionBand > 0.12
- motion_level = isActive ? active : isPresent ? present_still : absent

人数估计(SensingFrame.estimated_persons):
- 基于CSI特征启发式估计
- 单ESP32场景下通常为1-3人

## 关键代码路径与文件引用

### 被引用文件清单

| 文件路径 | 引用内容 | 用途 |
|---------|---------|------|
| stores/poseStore.ts | ConnectionStatus, SensingFrame, FeatureSet, Classification, SignalField | 全局状态管理 |
| services/ws.service.ts | ConnectionStatus, SensingFrame | WebSocket服务 |
| services/simulation.service.ts | SensingFrame | 模拟数据生成 |
| screens/LiveScreen/LiveHUD.tsx | ConnectionStatus | 连接状态显示 |
| screens/LiveScreen/index.tsx | ConnectionStatus, SensingFrame | 实时可视化 |
| screens/ZonesScreen/useOccupancyGrid.ts | Classification, SignalField | 热力图计算 |
| screens/ZonesScreen/index.tsx | ConnectionStatus | 区域状态显示 |
| screens/MATScreen/index.tsx | ConnectionStatus, SensingFrame | MAT数据桥接 |
| screens/MATScreen/useMatBridge.ts | SensingFrame | WebView通信 |
| screens/LiveScreen/useGaussianBridge.ts | SensingFrame | Gaussian Splat桥接 |
| __tests__/stores/poseStore.test.ts | SensingFrame | 单元测试 |
| types/api.ts | SensingFrame | HistoricalFrames引用 |

### 状态管理集成

poseStore.ts实现了：
- connectionStatus: 连接状态
- lastFrame: 最新帧
- features/classification/signalField: 当前特征
- rssiHistory: RSSI历史(使用RingBuffer)
- messageCount: 消息计数
- uptimeStart: 启动时间

帧处理逻辑：
- 提取mean_rssi到历史缓冲区
- 更新所有派生状态
- 首次帧设置uptimeStart

## 依赖与外部交互

### WebSocket协议

端点: /ws/sensing
消息格式: JSON序列化的SensingFrame

### 常量定义

相关常量在constants/websocket.ts和constants/simulation.ts中定义：
- WS_PATH = /ws/sensing
- MAX_RECONNECT_ATTEMPTS = 5
- RECONNECT_DELAYS = [1000, 2000, 5000, 10000, 30000]
- SIMULATION_TICK_INTERVAL_MS = 100

## 风险、边界与改进建议

### 潜在风险

1. **VitalsData字段命名冗余**:
   - breathing_bpm vs breathing_rate_bpm
   - hr_proxy_bpm vs heart_rate_bpm
   - 建议：统一字段命名，添加废弃标记

2. **pose_keypoints类型不一致**:
   - 使用[number,number,number,number][]元组数组
   - 而PersonDetection.keypoints使用PoseKeypoint[]
   - 建议：统一使用PoseKeypoint接口

3. **数值范围无约束**:
   - confidence等字段理论范围0-1，但无运行时验证
   - 建议：添加Zod schema验证

4. **timestamp精度不明确**:
   - 毫秒级Unix时间戳？秒级？ISO字符串？
   - 建议：使用branded type明确

### 边界情况

1. **空数组处理**:
   - nodes为空时UI应显示无信号状态
   - values为空时热力图显示空白

2. **NaN/Infinity值**:
   - 需要防御性编程处理异常数值

3. **超大grid_size**:
   - 可能导致内存问题
   - 建议：添加最大值限制

### 改进建议

1. **统一VitalsData字段**:
   ```typescript
   interface VitalsData {
     breathing_rate_bpm?: number;
     heart_rate_bpm?: number;
     breathing_confidence?: number;
     heart_confidence?: number;
     confidence?: number;
   }
   ```

2. **标准化pose_keypoints**:
   ```typescript
   pose_keypoints?: PoseKeypoint[];
   ```

3. **添加Zod验证**:
   ```typescript
   const SensingFrameSchema = z.object({
     timestamp: z.number().int().positive(),
     features: z.object({
       mean_rssi: z.number(),
       variance: z.number().min(0),
       confidence: z.number().min(0).max(1).optional(),
     }),
     // ...
   });
   ```

4. **使用branded types**:
   ```typescript
   type TimestampMS = number & { __brand: 'TimestampMS' };
   type Confidence = number & { __brand: 'Confidence' };
   ```

5. **添加文档注释**:
   - 为每个字段添加JSDoc说明
   - 明确单位、范围、含义
