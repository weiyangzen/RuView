# .swarm 目录研究文档

## 执行器信息
- **executor**: kimi
- **model**: k2p5
- **研究时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位
`.swarm` 目录位于项目根目录 `/home/sansha/Github/RuView/.swarm`，是 Claude Flow V3 的**内存数据库与集群状态存储目录**。该目录与以下组件紧密协作：

- **agentic-flow v3**: 多智能体编排系统的核心数据存储
- **ESP32-S3 固件**: 物联网 CSI (Channel State Information) 采集节点的集群协调
- **QEMU 模拟器**: 虚拟化 ESP32-S3 节点的集群测试框架

### 1.2 核心职责

| 职责领域 | 说明 |
|---------|------|
| **内存持久化** | 存储智能体记忆条目、向量嵌入、模式学习数据 |
| **集群状态管理** | 记录集群拓扑、代理状态、会话信息 |
| **轨迹追踪** | 保存学习轨迹 (trajectories) 用于强化学习 |
| **迁移状态** | 跟踪 v2 到 v3 的数据迁移进度 |
| **向量索引** | HNSW 索引配置与元数据存储 |

### 1.3 使用场景

1. **V3 Swarm 协调**: 15-agent 分层网格协调系统的状态存储
2. **ESP32 集群模拟**: QEMU 虚拟化多节点 CSI 采集网络
3. **模式学习**: 基于经验的任务路由、错误恢复、优化策略学习
4. **记忆检索**: 语义搜索、时间衰减、热/冷数据检测

---

## 2. 功能点目的

### 2.1 schema.sql - 数据库模式定义

**文件路径**: `/home/sansha/Github/RuView/.swarm/schema.sql`

**核心功能表**:

| 表名 | 目的 | 关键字段 |
|-----|------|---------|
| `memory_entries` | 主存储 - 智能体记忆条目 | `id`, `key`, `namespace`, `content`, `embedding`, `type`, `access_count`, `status` |
| `patterns` | 学习模式存储 | `pattern_type`, `condition`, `action`, `confidence`, `decay_rate`, `success_count` |
| `pattern_history` | 模式演化历史 | `version`, `change_type`, `confidence` 快照 |
| `trajectories` | SONA 集成轨迹 | `session_id`, `status`, `verdict`, `total_reward` |
| `trajectory_steps` | 轨迹步骤详情 | `step_number`, `action`, `observation`, `reward` |
| `migration_state` | 迁移进度跟踪 | `migration_type`, `processed_items`, `last_processed_id`, `errors` |
| `sessions` | 会话状态持久化 | `state` (JSON), `project_path`, `branch`, `tasks_completed` |
| `vector_indexes` | HNSW 索引配置 | `dimensions`, `metric`, `hnsw_m`, `hnsw_ef_construction`, `quantization_type` |
| `metadata` | 系统元数据 | `schema_version`, `backend`, `vector_embeddings` 开关 |

**关键设计特性**:
- **向量嵌入**: 支持 768 维向量存储 (JSON 数组格式)
- **时间衰减**: `decay_rate` 和 `half_life_days` 实现模式置信度自动衰减
- **类型系统**: 记忆类型包括 `semantic`, `episodic`, `procedural`, `working`, `pattern`
- **模式类型**: 支持 `task-routing`, `error-recovery`, `optimization`, `learning`, `coordination`, `prediction`, `code-pattern`, `workflow`

### 2.2 state.json - 集群运行时状态

**文件路径**: `/home/sansha/Github/RuView/.swarm/state.json`

```json
{
  "id": "swarm-1772294837997",
  "topology": "hierarchical",
  "maxAgents": 8,
  "strategy": "specialized",
  "initializedAt": "2026-02-28T16:07:17.997Z",
  "status": "ready"
}
```

**字段说明**:
- `id`: 集群唯一标识符 (时间戳生成)
- `topology`: 拓扑类型 - `hierarchical` (分层)、`mesh` (网格)、`star` (星型)、`line` (线型)、`ring` (环形)
- `maxAgents`: 最大代理数 (当前配置为 8)
- `strategy`: 协调策略 - `specialized` (专业化分工)
- `status`: 集群状态 - `ready` (就绪)

---

## 3. 具体技术实现

### 3.1 数据库技术细节

**SQLite 配置**:
```sql
PRAGMA journal_mode = WAL;        -- Write-Ahead Logging 提高并发性能
PRAGMA synchronous = NORMAL;       -- 平衡性能与数据安全
PRAGMA foreign_keys = ON;          -- 启用外键约束
```

**索引策略**:
- `idx_memory_namespace`: 命名空间快速过滤
- `idx_memory_accessed`: 热/冷数据检测
- `idx_patterns_confidence`: 按置信度排序检索
- `idx_patterns_last_matched`: 最近匹配时间排序

**向量索引默认配置**:
```sql
-- HNSW 参数
hnsw_m = 16                    -- 每层最大连接数
hnsw_ef_construction = 200     -- 构建时搜索宽度
hnsw_ef_search = 100           -- 查询时搜索宽度

-- 量化
quantization_type = none       -- 支持 none/scalar/product
quantization_bits = 8          -- 标量量化位宽
```

### 3.2 与 ESP32-S3 固件的集成

**Swarm Bridge 架构 (ADR-066)**:

```
┌─────────────────────────────────────────────────────────────┐
│                    Cognitum Seed                            │
│              (HTTP API: /api/v1/store/ingest)              │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTTP POST
┌──────────────────────▼──────────────────────────────────────┐
│                   Swarm Bridge                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Registration │  │  Heartbeat   │  │   Ingest     │      │
│  │  (id*1M)     │  │ (id*1M+100K) │  │ (id*1M+200K) │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└──────────────────────┬──────────────────────────────────────┘
                       │ FreeRTOS Queue
┌──────────────────────▼──────────────────────────────────────┐
│                 ESP32-S3 Firmware                           │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │   CSI      │  │   Edge     │  │   mmWave   │            │
│  │ Collector  │  │ Processing │  │  Sensor    │            │
│  └────────────┘  └────────────┘  └────────────┘            │
└─────────────────────────────────────────────────────────────┘
```

**Happiness Vector 格式**:
- 维度: 8 维浮点数组
- 更新频率: 默认 5 秒 (`swarm_ingest_sec`)
- 心跳频率: 默认 30 秒 (`swarm_heartbeat_sec`)
- ID 编码: `node_id * 1000000 + type_code + timestamp`

### 3.3 QEMU 集群测试框架

**脚本调用链**:
```
qemu-cli.sh swarm
    └── qemu_swarm.py
        ├── provision.py (NVS 配置生成)
        ├── qemu-system-xtensa (QEMU 实例)
        └── swarm_health.py (健康检查)
```

**网络拓扑实现**:

| 拓扑 | Linux TAP/Bridge 配置 | 适用场景 |
|-----|---------------------|---------|
| `mesh` | 单桥接 `qemu-sw0`，所有节点连接 | 全互联测试 |
| `star` | 每传感器一个桥，协调器多 TAP | 中心辐射型 |
| `line` | 链式桥接: br0(node0-node1), br1(node1-node2)... | 多跳中继 |
| `ring` | 线型 + 首尾桥接 | 容错测试 |

**断言检查项**:
- `all_nodes_boot`: 所有节点成功启动
- `no_crashes`: 无崩溃/异常
- `tdm_no_collision`: TDM 时隙无冲突
- `all_nodes_produce_frames`: 传感器节点产生 CSI 帧
- `coordinator_receives_from_all`: 协调器接收所有传感器数据
- `fall_detected_by_node_N`: 指定节点检测到跌倒事件
- `frame_rate_above`: 帧率达标检查
- `max_boot_time_s`: 启动时间限制
- `no_heap_errors`: 无内存错误

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件 | 类型 | 功能描述 |
|-----|------|---------|
| `.swarm/schema.sql` | SQL | 内存数据库模式定义 (305 行) |
| `.swarm/state.json` | JSON | 集群运行时状态 |
| `scripts/qemu_swarm.py` | Python | QEMU 集群编排器 (1145 行) |
| `scripts/swarm_health.py` | Python | 健康检查 Oracle (671 行) |
| `scripts/qemu-cli.sh` | Bash | 统一 CLI 入口 (362 行) |
| `scripts/swarm_presets/*.yaml` | YAML | 7 种预设配置 |
| `firmware/esp32-csi-node/main/swarm_bridge.c` | C | ESP32 Swarm Bridge 实现 (327 行) |
| `firmware/esp32-csi-node/main/swarm_bridge.h` | C Header | Swarm Bridge API 定义 (67 行) |
| `firmware/esp32-csi-node/provision.py` | Python | NVS 配置生成工具 (308 行) |
| `firmware/esp32-csi-node/main/nvs_config.c` | C | NVS 配置加载实现 |
| `firmware/esp32-csi-node/main/nvs_config.h` | C Header | NVS 配置结构体定义 |
| `firmware/esp32-csi-node/main/main.c` | C | 固件主入口 (301 行) |

### 4.2 关键代码引用

**Swarm Bridge 初始化** (`firmware/esp32-csi-node/main/main.c:255-276`):
```c
/* ADR-066: Initialize swarm bridge to Cognitum Seed (if configured). */
if (g_nvs_config.seed_url[0] != '\0') {
    swarm_config_t swarm_cfg = {
        .heartbeat_sec = g_nvs_config.swarm_heartbeat_sec,
        .ingest_sec    = g_nvs_config.swarm_ingest_sec,
        .enabled       = 1,
    };
    strncpy(swarm_cfg.seed_url, g_nvs_config.seed_url, sizeof(swarm_cfg.seed_url) - 1);
    strncpy(swarm_cfg.seed_token, g_nvs_config.seed_token, sizeof(swarm_cfg.seed_token) - 1);
    strncpy(swarm_cfg.zone_name, g_nvs_config.zone_name, sizeof(swarm_cfg.zone_name) - 1);
    swarm_ret = swarm_bridge_init(&swarm_cfg, g_nvs_config.node_id);
}
```

**NVS 配置结构** (`firmware/esp32-csi-node/main/nvs_config.h:59-64`):
```c
/* ADR-066: Swarm bridge configuration */
char     seed_url[64];                /**< Cognitum Seed base URL (empty = disabled). */
char     seed_token[64];             /**< Seed Bearer token (from pairing). */
char     zone_name[16];              /**< Zone name for this node (e.g. "lobby"). */
uint16_t swarm_heartbeat_sec;        /**< Heartbeat interval (seconds, default 30). */
uint16_t swarm_ingest_sec;           /**< Vector ingest interval (seconds, default 5). */
```

**Swarm Bridge HTTP 任务** (`firmware/esp32-csi-node/main/swarm_bridge.c:202-327`):
- FreeRTOS 任务栈: 3072 字节
- 任务优先级: 3
- 绑定核心: Core 0
- HTTP 超时: 3000ms
- 轮询间隔: 1000ms

### 4.3 预设配置文件

| 预设 | 节点数 | 拓扑 | 时长 | 特殊用途 |
|-----|-------|------|-----|---------|
| `smoke` | 2 | star | 15s | 快速 CI 冒烟测试 |
| `standard` | 3 | star | 60s | 标准功能测试 |
| `ci_matrix` | 3 | star | 30s | CI 优化 (最小断言) |
| `line_relay` | 4 | line | 60s | 多跳中继测试 |
| `ring_fault` | 4 | ring | 75s | 容错测试 |
| `heterogeneous` | 5 | star | 90s | 混合场景测试 |
| `large_mesh` | 6 | mesh | 90s | 规模测试 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 版本/来源 |
|-----|------|----------|
| **agentic-flow** | 多智能体编排框架 | v3.0.0-alpha.1+ |
| **ESP-IDF** | ESP32 开发框架 | 需设置 IDF_PATH |
| **QEMU** | ESP32-S3 模拟器 | qemu-system-xtensa |
| **PyYAML** | YAML 配置解析 | pip install pyyaml |
| **esptool** | 固件烧录工具 | pip install esptool |
| **nvs-partition-gen** | NVS 分区生成 | ESP-IDF 自带 |
| **Rust/Cargo** | Aggregator 二进制 | rust-port/wifi-densepose-rs |

### 5.2 调用关系

**被调用方** (谁使用 .swarm):
- `qemu_swarm.py`: 读取/写入集群配置，生成 NVS 镜像
- `swarm_health.py`: 读取日志目录进行健康断言
- `provision.py`: 生成包含 Swarm 配置的 NVS 二进制

**调用方** (.swarm 依赖谁):
- 依赖 `firmware/build/` 目录中的 `qemu_flash.bin` 作为基础镜像
- 依赖 `rust-port/wifi-densepose-rs` 的 Aggregator 二进制
- 依赖 Linux `ip` 命令进行 TAP/Bridge 网络配置

### 5.3 数据流

```
┌─────────────────────────────────────────────────────────────────────┐
│                         配置数据流                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   YAML 预设 ───────┐                                                │
│   (swarm_presets)  │                                                │
│                    ▼                                                │
│   ┌──────────────────────────────┐    ┌──────────────────────────┐  │
│   │   qemu_swarm.py              │───▶│  provision.py            │  │
│   │   - 验证配置                  │    │  - 生成 NVS CSV          │  │
│   │   - 创建网络拓扑              │    │  - 生成 NVS 二进制       │  │
│   │   - 启动 QEMU 实例            │    │  - 注入 Flash 镜像       │  │
│   └──────────────────────────────┘    └──────────────────────────┘  │
│                    │                            │                   │
│                    ▼                            ▼                   │
│   ┌──────────────────────────────┐    ┌──────────────────────────┐  │
│   │   qemu-system-xtensa         │    │  qemu_flash_node{N}.bin  │  │
│   │   (ESP32-S3 模拟器)           │◀───│  (含 NVS 配置)            │  │
│   └──────────────────────────────┘    └──────────────────────────┘  │
│                    │                                                │
│                    ▼                                                │
│   ┌──────────────────────────────┐    ┌──────────────────────────┐  │
│   │   Aggregator (Rust)          │◀───│  UDP 数据包               │  │
│   │   - 收集 CSI 帧              │    │  (ADR-018 格式)          │  │
│   └──────────────────────────────┘    └──────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险类别 | 具体描述 | 严重程度 |
|---------|---------|---------|
| **代码重复** | `qemu_swarm.py:539-746` 的内联断言与 `swarm_health.py` 功能重复，注释明确说明 "A future refactor should delegate to swarm_health.run_assertions()" | 中 |
| **权限依赖** | TAP/Bridge 网络拓扑需要 root 权限，非 root 自动降级为 SLIRP (节点间无法通信) | 中 |
| **平台限制** | 网络拓扑设置仅支持 Linux，macOS/Windows 强制使用 SLIRP | 中 |
| **内存占用** | Swarm Bridge 任务栈 3072 字节，在内存受限场景可能紧张 | 低 |
| **硬编码参数** | HNSW 默认参数 (m=16, ef_construction=200) 未针对不同数据规模优化 | 低 |

### 6.2 边界条件

| 边界 | 限制值 | 说明 |
|-----|-------|------|
| 最大节点数 | 无硬性限制 | 受限于系统资源 (QEMU 实例内存) |
| NVS 分区大小 | 0x6000 (24 KiB) | 定义在 `provision.py:30` |
| NVS 分区偏移 | 0x9000 | ESP-IDF 标准分区表 |
| Happiness 向量维度 | 8 | `swarm_bridge.h:18` |
| Seed URL 长度 | 63 字符 | `swarm_config_t.seed_url[64]` |
| Token 长度 | 63 字符 | `swarm_config_t.seed_token[64]` |
| 区域名称长度 | 15 字符 | `swarm_config_t.zone_name[16]` |
| TDM 时隙 | 0-255 | uint8_t 范围 |
| 心跳间隔 | uint16_t 秒 | 默认 30 秒 |
| 摄取间隔 | uint16_t 秒 | 默认 5 秒 |

### 6.3 改进建议

#### 短期 (高优先级)

1. **消除代码重复**
   - 将 `qemu_swarm.py` 中的内联断言逻辑委托给 `swarm_health.py`
   - 统一断言注册表，避免功能 divergence

2. **增强错误处理**
   - 当前 `swarm_post_json` 仅重试一次，建议实现指数退避
   - 添加 HTTP 状态码分类处理 (4xx 不重试，5xx 重试)

3. **配置验证增强**
   - 在 `validate_config` 中添加更多边界检查
   - 验证 TDM 时隙分配的唯一性

#### 中期 (中优先级)

4. **跨平台网络支持**
   - 研究 macOS vmnet 框架替代 TAP
   - 研究 Windows Hyper-V 虚拟交换机集成

5. **性能监控**
   - 在 `swarm_bridge.c` 中添加更多性能指标 (HTTP 延迟、队列深度)
   - 暴露 metrics 端点供 Prometheus 采集

6. **向量索引优化**
   - 根据数据规模动态调整 HNSW 参数
   - 实现标量量化减少内存占用 (4-32x 压缩)

#### 长期 (低优先级)

7. **安全增强**
   - Seed Token 加密存储 (当前明文存储在 NVS)
   - 实现 mTLS 替代 Bearer Token
   - 添加请求签名验证

8. **可观测性**
   - 集成 OpenTelemetry 分布式追踪
   - 实现 Swarm 拓扑可视化

9. **自动化测试**
   - 为 `swarm_health.py` 添加单元测试
   - 实现混沌测试预设 (随机节点故障)

### 6.4 相关 ADR 文档

| ADR | 标题 | 关联性 |
|-----|------|-------|
| ADR-061 | QEMU ESP32-S3 Testing Framework | 定义 QEMU 测试基础设施 |
| ADR-062 | QEMU Swarm Configurator | 定义集群配置器架构 |
| ADR-066 | ESP32 Swarm Bridge | 定义 Swarm Bridge 协议 |
| ADR-018 | Binary CSI Frame Format | 定义 CSI 数据格式 |
| ADR-039 | Edge Intelligence Pipeline | 定义边缘处理流水线 |

---

## 7. 总结

`.swarm` 目录是 RuView 项目中连接 **AI 智能体编排** (Claude Flow V3) 与 **物联网边缘计算** (ESP32-S3 CSI 节点) 的关键桥梁。其核心由两部分组成：

1. **SQLite 数据库模式** (`schema.sql`): 支持向量搜索、模式学习、轨迹追踪的完整记忆系统
2. **运行时状态** (`state.json`): 记录集群拓扑与配置

该目录本身不直接包含可执行代码，但其定义的数据结构被多个关键组件共享：
- Python 编排工具 (`qemu_swarm.py`, `swarm_health.py`)
- ESP32 固件 (`swarm_bridge.c`, `nvs_config.c`)
- 配置工具 (`provision.py`)

理解 `.swarm` 对于掌握整个项目的**分布式协调机制**和**记忆持久化策略**至关重要。
