# main.c 深度研究文档

## 1. 场景与职责

`main.c` 是 ESP32-S3 CSI Node 固件的入口模块，承担整个系统的初始化协调和生命周期管理职责。该模块遵循 **ADR-018** 架构规范，实现以下核心场景：

- **系统启动初始化**：NVS、WiFi STA、CSI 采集、UDP 流发送的初始化流水线
- **多模式运行支持**：真实 CSI 模式 vs QEMU 模拟模式（`CONFIG_CSI_MOCK_ENABLED`）
- **分层边缘计算协调**：Tier 0-2 边缘处理管道初始化（ADR-039）
- **可编程感知运行时**：WASM 模块运行时初始化（ADR-040）
- **OTA 更新服务**：HTTP OTA 服务器启动（ADR-050）
- **mmWave 传感器融合**：60GHz/24GHz 雷达传感器自动检测（ADR-063）
- **集群协调**：Cognitum Seed 集群桥接（ADR-066）
- **电源管理**：轻量级休眠与功耗控制

### 全局状态
```c
nvs_config_t g_nvs_config;  // 全局运行时配置，供其他模块访问
```

## 2. 功能点目的

### 2.1 WiFi 连接管理 (`wifi_init_sta`)
- **目的**：建立与 AP 的 STA 模式连接，为 CSI 采集提供基础
- **重试机制**：最大 10 次重连，使用 EventGroup 同步连接状态
- **安全模式**：支持 WPA2-PSK 和开放网络（空密码自动降级）

### 2.2 条件编译模式切换
| 宏定义 | 功能影响 |
|--------|----------|
| `CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT` | QEMU 模式：跳过 WiFi 初始化 |
| `CONFIG_CSI_MOCK_ENABLED` | 启用模拟 CSI 生成器替代真实 WiFi CSI |
| `CONFIG_DISPLAY_ENABLE` | 启用 AMOLED 显示屏任务 |

### 2.3 边缘处理管道初始化
```c
edge_config_t edge_cfg = {
    .tier = g_nvs_config.edge_tier,              // 0=原始, 1=基础, 2=完整
    .presence_thresh = g_nvs_config.presence_thresh,
    .fall_thresh = g_nvs_config.fall_thresh,     // 跌倒检测阈值
    .vital_window = g_nvs_config.vital_window,   // 相位历史窗口
    .vital_interval_ms = g_nvs_config.vital_interval_ms,
    .top_k_count = g_nvs_config.top_k_count,     // Top-K 子载波选择
    .power_duty = g_nvs_config.power_duty,       // 电源占空比
};
```

### 2.4 WASM 运行时定时器
- **周期**：默认 1 秒（`CONFIG_WASM_TIMER_INTERVAL_MS` 可配置）
- **回调**：`wasm_runtime_on_timer()` 调用所有运行中模块的 `on_timer` 导出函数

### 2.5 多传感器融合架构
```
CSI (WiFi) ──┐
             ├──→ Edge Processing (Tier 2) ──→ UDP Stream
mmWave ──────┘         ↑
                       └──→ WASM Runtime (Tier 3)
```

## 3. 具体技术实现

### 3.1 初始化流程时序

```
app_main()
├── nvs_flash_init()              # NVS 初始化（失败时擦除重试）
├── nvs_config_load()             # 加载运行时配置
├── wifi_init_sta()               # 条件：!CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT
├── stream_sender_init_with()     # UDP 发送器初始化
├── mock_csi_init() / csi_collector_init()  # CSI 源选择
├── edge_processing_init()        # 边缘处理管道
├── ota_update_init_ex()          # OTA HTTP 服务器
├── wasm_runtime_init()           # WASM 运行时 + 定时器
├── mmwave_sensor_init()          # mmWave 传感器自动检测
├── swarm_bridge_init()           # 集群桥接（条件：seed_url 配置）
├── power_mgmt_init()             # 电源管理
└── display_task_start()          # 显示任务（条件编译）
```

### 3.2 关键数据结构

**WiFi 事件组位定义：**
```c
#define WIFI_CONNECTED_BIT BIT0
#define WIFI_FAIL_BIT      BIT1
```

**事件处理器状态机：**
```
WIFI_EVENT_STA_START ──→ esp_wifi_connect()
WIFI_EVENT_STA_DISCONNECTED ──→ 重试计数 < MAX_RETRY ? 重连 : 设置 FAIL_BIT
IP_EVENT_STA_GOT_IP ──→ 记录 IP, 重置重试计数, 设置 CONNECTED_BIT
```

### 3.3 配置继承链

```
Kconfig 默认值
    ↓
NVS 持久化值（覆盖）
    ↓
g_nvs_config 运行时结构
    ↓
各子模块配置参数
```

## 4. 关键代码路径与文件引用

### 4.1 核心调用链

| 功能 | 调用路径 |
|------|----------|
| CSI 采集 | `main.c:169` → `csi_collector_init()` → `csi_collector.c` |
| 模拟 CSI | `main.c:162` → `mock_csi_init()` → `mock_csi.c` |
| 边缘入队 | `mock_csi.c:598` → `edge_enqueue_csi()` → `edge_processing.c` |
| UDP 发送 | `stream_sender.c` ← `edge_processing.c` 回调 |
| OTA 服务 | `main.c:202` → `ota_update_init_ex()` → `ota_update.c:263` |
| WASM 注册 | `main.c:218` → `wasm_upload_register()` → `wasm_upload.c` |

### 4.2 头文件依赖图

```
main.c
├── csi_collector.h      # ADR-018 CSI 采集
├── stream_sender.h      # UDP 流发送
├── nvs_config.h         # 运行时配置
├── edge_processing.h    # ADR-039 边缘处理
├── ota_update.h         # ADR-050 OTA 更新
├── power_mgmt.h         # 电源管理
├── wasm_runtime.h       # ADR-040 WASM 运行时
├── wasm_upload.h        # WASM 上传端点
├── mmwave_sensor.h      # ADR-063 mmWave 传感器
├── swarm_bridge.h       # ADR-066 集群桥接
└── mock_csi.h           # ADR-061 模拟 CSI（条件）
```

## 5. 依赖与外部交互

### 5.1 ESP-IDF 组件依赖

| 组件 | 用途 |
|------|------|
| `freertos` | FreeRTOS 任务、队列、事件组、定时器 |
| `esp_wifi` | WiFi STA 模式、CSI 回调注册 |
| `esp_event` | 事件循环、WiFi/IP 事件处理 |
| `nvs_flash` | 非易失性存储配置 |
| `esp_timer` | 高精度定时器（WASM、模拟 CSI） |
| `esp_netif` | 网络接口初始化 |

### 5.2 模块间交互

```
┌─────────────────────────────────────────────────────────────┐
│                        main.c (协调器)                        │
├─────────────────────────────────────────────────────────────┤
│  NVS Config ←──────→ 全局配置 g_nvs_config                   │
│       ↓                                                     │
│  WiFi STA ←────────→ CSI Collector / Mock CSI               │
│       ↓                          ↓                          │
│  Stream Sender ←───→ Edge Processing ←───→ WASM Runtime     │
│       ↑                          ↓                          │
│  OTA Server ←──────→ mmWave Sensor ─────→ Swarm Bridge      │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 外部系统接口

- **UDP 目标**：`g_nvs_config.target_ip:g_nvs_config.target_port`
- **OTA 端点**：`http://<device-ip>:8032/ota`
- **Seed 集群**：`g_nvs_config.seed_url` (HTTP API)

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 严重程度 | 描述 |
|--------|----------|------|
| WiFi 连接阻塞 | 中 | `xEventGroupWaitBits(portMAX_DELAY)` 可能永久阻塞 |
| 内存碎片 | 中 | 多模块动态加载（WASM）可能导致 PSRAM 碎片 |
| 时序竞争 | 低 | `s_retry_num` 非原子操作，但单线程访问安全 |
| 配置越界 | 低 | NVS 字符串拷贝使用 `sizeof()-1` 截断，可能静默截断 |

### 6.2 边界条件

- **最大重试**：`MAX_RETRY = 10`，失败后设置 `WIFI_FAIL_BIT` 但继续运行
- **空密码处理**：自动降级到 `WIFI_AUTH_OPEN`
- **模拟模式**：完全绕过 WiFi 和 UDP 初始化，依赖 `edge_enqueue_csi` 注入数据

### 6.3 改进建议

1. **连接超时配置化**：
   ```c
   // 建议：将 MAX_RETRY 和超时时间纳入 NVS 配置
   #define MAX_RETRY g_nvs_config.wifi_max_retry
   ```

2. **初始化失败策略**：
   - 当前：OTA/WASM 失败仅记录警告，继续运行
   - 建议：增加 `strict_init` 模式，关键失败时进入安全模式

3. **内存监控**：
   - 建议：添加 PSRAM 使用率监控和告警

4. **启动时间优化**：
   - 当前：顺序初始化，串行阻塞
   - 建议：独立模块（WASM、mmWave）可并行初始化

5. **健康检查**：
   - 建议：添加看门狗喂狗和模块健康状态上报

### 6.4 测试覆盖建议

- **场景测试**：模拟 WiFi 连接失败后的降级行为
- **压力测试**：WASM 模块快速加载/卸载循环
- **长时间运行**：检测内存泄漏和定时器漂移
