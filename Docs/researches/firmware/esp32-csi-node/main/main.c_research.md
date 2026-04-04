# main.c 研究报告

## 场景与职责

`main.c` 是 ESP32-S3 CSI Node 固件的入口点，负责整个系统的初始化和协调。作为 ADR-018 合规的固件，它实现了以下核心场景：

1. **系统启动与初始化**：NVS、WiFi STA 模式、CSI 采集、UDP 流发送
2. **多模态传感器融合**：WiFi CSI + mmWave 雷达传感器协同工作
3. **边缘智能处理**：三级处理流水线（Tier 0-2）初始化
4. **可编程感知**：WASM 运行时环境搭建
5. **OTA 更新服务**：HTTP 服务器提供固件升级能力
6. **集群协调**：Swarm Bridge 连接到 Cognitum Seed

该文件是系统的"编排器"，协调 10+ 个子系统的有序启动，并处理 WiFi 连接状态机。

## 功能点目的

### 1. WiFi 连接管理 (`wifi_init_sta`)
- **目的**：建立与 AP 的 STA 连接，为 CSI 采集提供基础
- **实现**：使用 FreeRTOS Event Group 同步连接状态，支持 10 次重试机制
- **配置来源**：SSID/密码从 `g_nvs_config` 全局配置结构体读取

### 2. 条件编译的模拟模式
- **目的**：支持 QEMU 模拟环境测试（无真实 WiFi 硬件）
- **关键宏**：`CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT` 跳过 WiFi 初始化
- **场景**：CI/CD 测试、开发调试、硬件在环仿真

### 3. CSI 采集初始化
- **真实模式**：调用 `csi_collector_init()` 注册 WiFi CSI 回调
- **信道跳频**：ADR-073 支持多频信道跳变（`csi_collector_set_hop_table`）
- **模拟模式**：`mock_csi_init()` 生成合成 CSI 数据

### 4. 边缘处理流水线 (ADR-039)
- **三级架构**：
  - Tier 0: 原始 CSI 数据
  - Tier 1: 基础滤波和特征提取
  - Tier 2: 完整 DSP（呼吸/心率检测、跌倒检测）
- **配置参数**：presence_thresh、fall_thresh、vital_window 等

### 5. WASM 可编程运行时 (ADR-040)
- **初始化**：`wasm_runtime_init()` 分配 PSRAM 中的 WASM3 环境
- **定时器**：`esp_timer` 周期性调用 `wasm_runtime_on_timer()`
- **HTTP 端点**：WASM 上传端点注册到 OTA 服务器

### 6. mmWave 传感器集成 (ADR-063)
- **自动检测**：`mmwave_sensor_init(-1, -1)` 自动探测 MR60BHA2/LD2410
- **数据融合**：mmWave 数据与 CSI 数据在边缘处理层融合

### 7. Swarm Bridge (ADR-066)
- **集群协调**：连接到 Cognitum Seed 进行节点注册和心跳
- **配置条件**：`seed_url` 非空时启用

### 8. 电源管理
- **轻睡眠模式**：`power_mgmt_init()` 配置自动轻睡眠
- **占空比控制**：通过 `power_duty` 配置电池供电场景

### 9. AMOLED 显示 (ADR-045)
- **可选组件**：优雅跳过无显示硬件的场景
- **条件编译**：`CONFIG_DISPLAY_ENABLE` 控制

## 具体技术实现

### 关键数据结构

```c
/* 全局运行时配置（从 NVS 加载或 Kconfig 默认值） */
nvs_config_t g_nvs_config;

/* WiFi 事件组位定义 */
#define WIFI_CONNECTED_BIT BIT0
#define WIFI_FAIL_BIT      BIT1

/* ADR-040: WASM 定时器句柄 */
static esp_timer_handle_t s_wasm_timer;
```

### 初始化流程

```
app_main()
├── nvs_flash_init()           # NVS 初始化（带擦除重试）
├── nvs_config_load()          # 加载运行时配置
├── wifi_init_sta()            # WiFi STA 模式（条件跳过）
├── stream_sender_init_with()  # UDP 发送器初始化
├── mock_csi_init() / csi_collector_init()  # CSI 源
├── edge_processing_init()     # 边缘处理流水线
├── ota_update_init_ex()       # OTA HTTP 服务器
├── wasm_runtime_init()        # WASM 运行时
│   └── esp_timer_create()     # WASM 定时器
├── mmwave_sensor_init()       # mmWave 传感器
├── swarm_bridge_init()        # 集群桥接（条件）
├── power_mgmt_init()          # 电源管理
└── display_task_start()       # 显示任务（条件）
```

### WiFi 事件处理状态机

```c
static void event_handler(...)
├── WIFI_EVENT_STA_START       → esp_wifi_connect()
├── WIFI_EVENT_STA_DISCONNECTED → 重试逻辑（最多 10 次）
└── IP_EVENT_STA_GOT_IP        → 设置 WIFI_CONNECTED_BIT
```

### 条件编译矩阵

| 宏 | 作用 | 场景 |
|---|---|---|
| `CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT` | 跳过 WiFi 初始化 | QEMU 模拟 |
| `CONFIG_CSI_MOCK_ENABLED` | 启用模拟 CSI | 测试/CI |
| `CONFIG_WASM_TIMER_INTERVAL_MS` | WASM 定时器间隔 | 自定义 |
| `CONFIG_DISPLAY_ENABLE` | 启用显示 | 有屏幕硬件 |

## 关键代码路径与文件引用

### 头文件依赖图

```
main.c
├── csi_collector.h      # CSI 采集 (ADR-018)
├── stream_sender.h      # UDP 流发送
├── nvs_config.h         # NVS 配置管理
├── edge_processing.h    # 边缘处理 (ADR-039)
├── ota_update.h         # OTA 更新
├── power_mgmt.h         # 电源管理
├── wasm_runtime.h       # WASM 运行时 (ADR-040)
├── wasm_upload.h        # WASM 上传
├── mmwave_sensor.h      # mmWave 传感器 (ADR-063)
├── swarm_bridge.h       # 集群桥接 (ADR-066)
└── mock_csi.h           # 模拟 CSI (ADR-061)
```

### 关键函数调用链

**CSI 数据流（真实模式）**:
```
WiFi CSI Callback → csi_serialize_frame() → stream_sender_send()
                         ↓
                   edge_enqueue_csi() → DSP Task → wasm_runtime_on_frame()
```

**CSI 数据流（模拟模式）**:
```
esp_timer (50ms) → mock_timer_cb() → edge_enqueue_csi() → ...
```

## 依赖与外部交互

### ESP-IDF 组件依赖

| 组件 | 用途 |
|---|---|
| `freertos` | 任务调度、Event Group、队列 |
| `esp_wifi` | WiFi STA 模式、CSI 回调 |
| `esp_event` | 事件循环、事件处理 |
| `nvs_flash` | 非易失性存储 |
| `esp_timer` | 高精度定时器 |
| `esp_netif` | 网络接口初始化 |

### 内部模块交互

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   main.c    │────→│  nvs_config │←────│   Kconfig   │
│  (编排器)    │     │  (配置中心)  │     │  (编译配置)  │
└──────┬──────┘     └─────────────┘     └─────────────┘
       │
       ├──→ csi_collector ──→ stream_sender ──→ UDP
       │
       ├──→ edge_processing (Tier 2 DSP)
       │         ↓
       ├──→ wasm_runtime (Tier 3 可编程)
       │
       ├──→ mmwave_sensor ──→ 传感器融合
       │
       ├──→ ota_update ──→ HTTP Server (port 8032)
       │
       ├──→ swarm_bridge ──→ Cognitum Seed
       │
       └──→ power_mgmt ──→ Light Sleep
```

## 风险、边界与改进建议

### 已知风险

1. **WiFi 连接死锁**
   - 风险：`xEventGroupWaitBits(portMAX_DELAY)` 可能永久阻塞
   - 缓解：MAX_RETRY=10 限制重试次数，设置 WIFI_FAIL_BIT

2. **内存碎片**
   - 风险：WASM 运行时动态分配 PSRAM 可能导致碎片
   - 现状：使用固定 arena 分配 (`WASM_ARENA_SIZE = 160KB`)

3. **定时器漂移**
   - 风险：`esp_timer` 在轻睡眠模式下可能漂移
   - 影响：WASM on_timer() 调用间隔不稳定

4. **NVS 配置冲突**
   - 风险：`g_nvs_config` 全局变量无互斥保护
   - 现状：主要在启动阶段只读，运行时修改风险低

### 边界条件

| 边界 | 处理 |
|---|---|
| NVS 无可用页 | 自动擦除并重新初始化 |
| WiFi 密码为空 | 切换到开放认证模式 |
| OTA 服务器失败 | 记录警告，继续启动 |
| WASM 初始化失败 | 记录警告，继续无 WASM 模式 |
| mmWave 未检测 | 降级到 CSI-only 模式 |

### 改进建议

1. **健康检查机制**
   - 建议：添加看门狗任务，监控各子系统状态
   - 实现：周期性检查 WiFi 连接、CSI 帧率、内存使用

2. **配置热更新**
   - 现状：配置仅在启动时加载
   - 建议：支持运行时通过 HTTP API 更新配置并持久化到 NVS

3. **启动时序优化**
   - 现状：顺序初始化，总启动时间约 3-5 秒
   - 建议：并行初始化独立子系统（WASM + mmWave + Display）

4. **故障隔离**
   - 现状：单个子系统失败可能导致整体重启
   - 建议：实现子系统级故障隔离，支持优雅降级

5. **日志级别动态调整**
   - 建议：通过 HTTP API 或 NVS 配置运行时日志级别
   - 用途：现场调试无需重新编译

### 测试建议

1. **模拟模式全覆盖**：使用 `MOCK_SCENARIO_ALL` 验证所有场景
2. **内存压力测试**：同时加载最大数量 WASM 模块
3. **网络断开恢复**：测试 WiFi 重连逻辑
4. **OTA 回滚测试**：验证固件升级失败后的回滚机制
