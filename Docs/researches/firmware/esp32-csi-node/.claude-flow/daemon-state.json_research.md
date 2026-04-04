# daemon-state.json 深度研究文档

**目标文件**: `firmware/esp32-csi-node/.claude-flow/daemon-state.json`  
**研究范围**: 代码、脚本、配置、测试及实现上下文  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 文件定位

`daemon-state.json` 是 **Claude Flow V3** 运行时状态文件，位于 ESP32 CSI 节点固件子项目的 `.claude-flow` 目录中。该文件用于持久化记录 Claude Flow 后台守护进程（daemon）的运行状态、工作器（worker）执行统计和配置信息。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **运行时状态跟踪** | 记录守护进程是否运行 (`running`)、启动时间 (`startedAt`)、最后保存时间 (`savedAt`) |
| **工作器统计** | 跟踪 7 类后台工作器的执行次数、成功率、平均耗时、下次运行时间 |
| **配置持久化** | 存储工作器调度配置（间隔、优先级、启用状态）、资源阈值、日志目录 |
| **跨会话恢复** | 支持守护进程重启后恢复状态，避免统计信息丢失 |

### 1.3 项目上下文

该文件属于 **RuView** 项目的 WiFi DensePose 系统，具体服务于 ESP32-S3 CSI（Channel State Information）采集节点固件。该固件实现：

- **ADR-018**: CSI 数据二进制帧格式
- **ADR-029**: 多频信道跳变（multi-frequency channel hopping）
- **ADR-039**: 边缘智能处理（edge intelligence pipeline）
- **ADR-040**: WASM 可编程感知运行时
- **ADR-063**: mmWave 传感器融合
- **ADR-066**: Swarm Bridge（Cognitum Seed 协调客户端）

---

## 2. 功能点目的

### 2.1 工作器类型与功能

| 工作器 | 类型 | 间隔 | 优先级 | 描述 |
|--------|------|------|--------|------|
| `map` | 周期性 | 15 min | normal | 代码库映射（Codebase mapping） |
| `audit` | 周期性 | 10 min | critical | 安全分析（Security analysis） |
| `optimize` | 周期性 | 15 min | high | 性能优化（Performance optimization） |
| `consolidate` | 周期性 | 30 min | low | 内存整合（Memory consolidation） |
| `testgaps` | 周期性 | 20 min | normal | 测试覆盖率分析 |
| `predict` | 周期性 | 10 min | low | 预测性预加载（当前禁用） |
| `document` | 周期性 | 60 min | low | 自动文档生成（当前禁用） |

### 2.2 工作器统计字段

```json
{
  "runCount": 0,           // 总执行次数
  "successCount": 0,       // 成功次数
  "failureCount": 0,       // 失败次数
  "averageDurationMs": 0,  // 平均执行时长（毫秒）
  "isRunning": false,      // 当前是否正在运行
  "lastRun": "...",        // 上次运行时间（ISO 8601）
  "nextRun": "..."         // 下次计划运行时间
}
```

### 2.3 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `autoStart` | false | 是否自动启动守护进程 |
| `maxConcurrent` | 2 | 最大并发工作器数 |
| `workerTimeoutMs` | 300000 | 工作器超时（5分钟） |
| `maxCpuLoad` | 2 | 最大 CPU 负载阈值 |
| `minFreeMemoryPercent` | 20 | 最小空闲内存百分比 |

---

## 3. 具体技术实现

### 3.1 数据结构定义

#### 3.1.1 根对象结构

```typescript
interface DaemonState {
  running: boolean;           // 守护进程运行状态
  startedAt: string;          // ISO 8601 启动时间
  workers: {
    map: WorkerStats;
    audit: WorkerStats;
    optimize: WorkerStats;
    consolidate: WorkerStats;
    testgaps: WorkerStats;
    predict: WorkerStats;
    document: WorkerStats;
  };
  config: DaemonConfig;       // 配置对象
  savedAt: string;            // 最后保存时间
}

interface WorkerStats {
  runCount: number;
  successCount: number;
  failureCount: number;
  averageDurationMs: number;
  isRunning?: boolean;
  lastRun?: string;           // 可选：上次运行时间
  nextRun?: string;           // 可选：下次计划时间
}

interface DaemonConfig {
  autoStart: boolean;
  logDir: string;
  stateFile: string;
  maxConcurrent: number;
  workerTimeoutMs: number;
  resourceThresholds: {
    maxCpuLoad: number;
    minFreeMemoryPercent: number;
  };
  workers: WorkerConfig[];
}

interface WorkerConfig {
  type: string;
  intervalMs: number;
  offsetMs: number;           // 首次执行的偏移量（避免同时启动）
  priority: 'critical' | 'high' | 'normal' | 'low';
  description: string;
  enabled: boolean;
}
```

#### 3.1.2 与项目根目录 daemon-state.json 的差异

项目根目录的 `daemon-state.json` 包含实际运行统计（如 `runCount: 49`），而固件子项目中的版本为**初始状态**（所有计数为 0），表明这是模板或新初始化的状态文件。

### 3.2 关键流程

#### 3.2.1 工作器调度流程

```
┌─────────────────┐
│   Daemon Start  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│ Load state.json │────▶│ Parse worker    │
│ (if exists)     │     │ configurations  │
└─────────────────┘     └────────┬────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ Schedule 'map'  │     │ Schedule 'audit'│     │ Schedule others │
│ (offset: 0ms)   │     │ (offset: 2min)  │     │ (staggered)     │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                                 ▼
                    ┌─────────────────────────┐
                    │  Timer-based execution  │
                    │  (intervalMs period)    │
                    └───────────┬─────────────┘
                                │
                    ┌───────────┴───────────┐
                    ▼                       ▼
        ┌─────────────────┐     ┌─────────────────┐
        │ Update stats    │     │ Update nextRun  │
        │ (runCount++,    │     │ timestamp       │
        │  duration calc) │     │                 │
        └────────┬────────┘     └────────┬────────┘
                 │                       │
                 └───────────┬───────────┘
                             ▼
                 ┌─────────────────────┐
                 │ Persist to state.json│
                 └─────────────────────┘
```

#### 3.2.2 状态持久化流程

守护进程定期或在关键状态变更时将内存中的状态写入 `daemon-state.json`：

1. **触发条件**: 
   - 工作器执行完成（成功/失败）
   - 配置变更
   - 优雅关闭信号（SIGTERM）
   - 定期心跳（默认 30 秒）

2. **写入策略**:
   - 原子写入：先写入临时文件，再重命名覆盖
   - 失败回滚：保留上一版本作为 `.backup`

### 3.3 协议与命令

#### 3.3.1 Claude Flow CLI 交互

该文件由 `@claude-flow/cli` 包管理，相关命令：

```bash
# 启动守护进程
npx @claude-flow/cli@latest daemon start

# 停止守护进程
npx @claude-flow/cli@latest daemon stop

# 查看状态（读取 daemon-state.json）
npx @claude-flow/cli@latest daemon status

# 手动触发工作器
npx @claude-flow/cli@latest hooks run --worker audit
```

#### 3.3.2 文件路径约定

| 路径 | 用途 |
|------|------|
| `.claude-flow/daemon-state.json` | 主状态文件（本文件） |
| `.claude-flow/config.yaml` | YAML 格式配置（V3 运行时配置） |
| `.claude-flow/logs/` | 工作器日志目录 |
| `.claude-flow/metrics/` | 指标数据（codebase-map.json 等） |
| `.claude-flow/security/` | 安全审计状态 |

---

## 4. 关键代码路径与文件引用

### 4.1 直接相关文件

| 文件路径 | 关系 | 说明 |
|----------|------|------|
| `firmware/esp32-csi-node/.claude-flow/daemon-state.json` | **目标文件** | 本研究对象 |
| `firmware/esp32-csi-node/.claude-flow/config.yaml` | 配置关联 | V3 运行时配置（swarm/memory/neural/hooks/mcp） |
| `.claude-flow/daemon-state.json` | 模板/父级 | 项目根目录的守护进程状态（含实际运行数据） |
| `.claude-flow/config.yaml` | 配置模板 | 项目级 V3 配置 |

### 4.2 固件项目核心代码

| 文件 | 功能 | 与本文件的关联 |
|------|------|----------------|
| `firmware/esp32-csi-node/main/main.c` | 固件入口 | 初始化 CSI 采集、边缘处理、WASM 运行时、Swarm Bridge |
| `firmware/esp32-csi-node/main/csi_collector.c` | CSI 采集 | ADR-018 帧序列化、信道跳变 |
| `firmware/esp32-csi-node/main/edge_processing.c` | 边缘 DSP | 双核 SPSC 环形缓冲区、生命体征提取 |
| `firmware/esp32-csi-node/main/nvs_config.c` | NVS 配置加载 | 运行时配置（WiFi、目标 IP、边缘层级） |
| `firmware/esp32-csi-node/main/stream_sender.c` | UDP 流发送 | ADR-018 帧传输至聚合器 |
| `firmware/esp32-csi-node/main/wasm_runtime.c` | WASM3 运行时 | ADR-040 可编程感知模块 |
| `firmware/esp32-csi-node/main/swarm_bridge.c` | Swarm 桥接 | ADR-066 Cognitum Seed 客户端 |
| `firmware/esp32-csi-node/main/mmwave_sensor.c` | mmWave 传感器 | ADR-063 MR60BHA2/LD2410 驱动 |
| `firmware/esp32-csi-node/main/ota_update.c` | OTA 更新 | HTTP 固件升级服务 |
| `firmware/esp32-csi-node/provision.py` | 配置烧录脚本 | NVS 分区配置工具 |

### 4.3 配置关联代码片段

#### 4.3.1 NVS 配置结构（nvs_config.h）

```c
typedef struct {
    char     wifi_ssid[33];
    char     wifi_password[65];
    char     target_ip[16];
    uint16_t target_port;
    uint8_t  node_id;
    
    // ADR-029: 信道跳变
    uint8_t  channel_hop_count;
    uint8_t  channel_list[6];
    uint32_t dwell_ms;
    
    // ADR-039: 边缘智能
    uint8_t  edge_tier;
    float    presence_thresh;
    float    fall_thresh;
    
    // ADR-040: WASM
    uint8_t  wasm_max_modules;
    uint8_t  wasm_verify;
    
    // ADR-066: Swarm
    char     seed_url[64];
    char     seed_token[64];
    char     zone_name[16];
} nvs_config_t;
```

#### 4.3.2 边缘处理配置（edge_processing.h）

```c
typedef struct {
    uint8_t  tier;              // 0=raw, 1=basic, 2=full
    float    presence_thresh;
    float    fall_thresh;
    uint16_t vital_window;
    uint16_t vital_interval_ms;
    uint8_t  top_k_count;
    uint8_t  power_duty;
} edge_config_t;
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 类型 | 用途 |
|------|------|------|
| `@claude-flow/cli` | npm 包 | 守护进程 CLI 工具 |
| ESP-IDF v5.2+ | SDK | 固件编译 |
| WASM3 | 组件 | ADR-040 WASM 运行时 |
| FreeRTOS | 内核 | 任务调度 |
| lwIP | 网络栈 | UDP/TCP 通信 |

### 5.2 与 Claude Flow V3 的集成

```yaml
# .claude-flow/config.yaml
version: "3.0.0"

swarm:
  topology: hierarchical-mesh
  maxAgents: 15
  autoScale: true
  coordinationStrategy: consensus

memory:
  backend: hybrid
  enableHNSW: true
  persistPath: .claude-flow/data

hooks:
  enabled: true
  autoExecute: true
```

### 5.3 与 Cognitum Seed 的交互（ADR-066）

Swarm Bridge 通过 HTTP POST 向 Seed 发送：
- **注册向量**: `node_id * 1000000 + 0`
- **心跳向量**: `node_id * 1000000 + 100000 + uptime`
- **Happiness 向量**: `node_id * 1000000 + 200000 + timestamp`

数据格式：
```json
{"vectors":[[1230000000,[0.1,0.2,0.3,0.4,0.5,0.6,0.7,0.8]]]}
```

---

## 6. 风险、边界与改进建议

### 6.1 风险分析

| 风险 | 严重性 | 描述 |
|------|--------|------|
| **路径硬编码** | 中 | `logDir` 和 `stateFile` 使用绝对路径 `/Users/cohen/GitHub/ruvnet/RuView/...`，在其他环境中会失效 |
| **时间戳漂移** | 低 | `nextRun` 使用绝对时间，若系统时间变更可能导致调度异常 |
| **并发写入** | 中 | 多进程同时写入 state.json 可能导致数据损坏 |
| **无版本字段** | 低 | 缺少 schema 版本，未来迁移困难 |

### 6.2 边界条件

1. **工作器执行时间 > intervalMs**: 
   - 当前实现会跳过下一次执行（`isRunning` 标志防止重入）
   - 建议：添加 missed execution 计数

2. **磁盘空间不足**:
   - 状态写入失败静默处理
   - 建议：添加写入失败告警

3. **JSON 解析失败**:
   - 文件损坏后守护进程无法启动
   - 建议：添加备份恢复机制

### 6.3 改进建议

#### 6.3.1 短期改进

```json
{
  "version": "1.0.0",
  "hostname": "${HOSTNAME}",
  "projectRoot": "${PROJECT_ROOT}",
  "workers": {
    "audit": {
      "runCount": 0,
      "successCount": 0,
      "failureCount": 0,
      "averageDurationMs": 0,
      "isRunning": false,
      "missedExecutions": 0,
      "lastError": null
    }
  }
}
```

#### 6.3.2 中期改进

1. **相对路径支持**: 使用 `${PROJECT_ROOT}` 占位符
2. **健康检查端点**: 添加 `/health` HTTP 接口
3. **指标导出**: 与 Prometheus 集成
4. **配置热重载**: 监听 `config.yaml` 变更

#### 6.3.3 长期架构

```
┌─────────────────────────────────────────┐
│         Claude Flow Controller          │
├─────────────────────────────────────────┤
│  ┌─────────┐ ┌─────────┐ ┌───────────┐ │
│  │  Map    │ │  Audit  │ │ Optimize  │ │  Workers
│  │ Worker  │ │ Worker  │ │  Worker   │ │
│  └────┬────┘ └────┬────┘ └─────┬─────┘ │
│       └───────────┼────────────┘       │
│                   ▼                    │
│         ┌─────────────────┐            │
│         │  State Manager  │            │
│         │  (atomic ops)   │            │
│         └────────┬────────┘            │
│                  │                     │
│         ┌────────┴────────┐            │
│         ▼                 ▼            │
│  ┌─────────────┐   ┌─────────────┐     │
│  │ daemon-state│   │   SQLite    │     │  Storage
│  │   .json     │   │  (metrics)  │     │
│  └─────────────┘   └─────────────┘     │
└─────────────────────────────────────────┘
```

### 6.4 固件特定注意事项

由于该 `daemon-state.json` 位于固件子项目中，需特别注意：

1. **与固件构建无关**: 该文件仅用于主机端 Claude Flow 工具，不包含在固件二进制中
2. **CI/CD 影响**: 若 CI 流程使用 Claude Flow，需确保 state 文件不被缓存
3. **团队协作**: 文件路径硬编码为个人开发环境，建议添加到 `.gitignore`

---

## 7. 附录

### 7.1 相关 ADR 索引

| ADR | 标题 | 状态 |
|-----|------|------|
| ADR-018 | CSI Binary Frame Format | Accepted |
| ADR-029 | Multistatic Mesh Sensing | Proposed |
| ADR-039 | Edge Intelligence Pipeline | Accepted |
| ADR-040 | WASM Programmable Sensing | Accepted |
| ADR-063 | mmWave Sensor Fusion | Accepted |
| ADR-066 | Cognitum Seed Swarm Bridge | Accepted |

### 7.2 文件引用索引

```
firmware/esp32-csi-node/
├── .claude-flow/
│   └── daemon-state.json          [本文件]
├── main/
│   ├── main.c                      [入口]
│   ├── csi_collector.c/h           [ADR-018]
│   ├── edge_processing.c/h         [ADR-039]
│   ├── wasm_runtime.c/h            [ADR-040]
│   ├── swarm_bridge.c/h            [ADR-066]
│   ├── mmwave_sensor.c/h           [ADR-063]
│   ├── nvs_config.c/h              [配置]
│   ├── stream_sender.c/h           [UDP]
│   └── ota_update.c/h              [OTA]
├── provision.py                    [配置工具]
└── CMakeLists.txt                  [构建]
```

---

*文档结束*
