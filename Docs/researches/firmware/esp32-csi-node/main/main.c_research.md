# main.c 研究文档

## 场景与职责

`main.c` 是 ESP32-S3 CSI Node 固件的入口点和系统初始化核心。作为 ADR-018 合规的固件，它负责协调整个系统的启动流程，包括：

- **系统初始化**: NVS (Non-Volatile Storage)、WiFi STA 模式、事件循环
- **模块编排**: 按正确顺序初始化各个子系统（CSI 采集、边缘处理、OTA、WASM、mmWave、Swarm Bridge 等）
- **配置管理**: 从 NVS 加载运行时配置，支持 Kconfig 默认值覆盖
- **网络连接**: WiFi 连接管理与重试机制
- **QEMU 模拟支持**: 通过 `CONFIG_CSI_MOCK_ENABLED` 支持无硬件环境下的测试

## 功能点目的

### 1. WiFi 连接管理 (`wifi_init_sta`)
- 初始化 ESP-IDF 网络栈（netif、event loop、WiFi STA）
- 从 NVS 配置动态加载 SSID/密码
- 支持开放网络（无密码）和 WPA2-PSK 认证
- 最大重试 10 次，失败后设置 `WIFI_FAIL_BIT`

### 2. 模块化子系统初始化
按依赖顺序初始化以下模块：

| 模块 | 条件 | 依赖 ADR | 功能 |
|------|------|----------|------|
| `stream_sender` | 非 Mock 模式 | ADR-018 | UDP 流发送器 |
| `csi_collector` / `mock_csi` | 根据 CONFIG | ADR-061 | CSI 采集或模拟 |
| `edge_processing` | 始终 | ADR-039 | 边缘信号处理 |
| `ota_update` | 非 Mock 模式 | ADR-050 | OTA 固件更新 HTTP 服务 |
| `wasm_runtime` | 始终 | ADR-040 | WASM 可编程感知运行时 |
| `mmwave_sensor` | 始终 | ADR-063 | mmWave 雷达传感器驱动 |
| `swarm_bridge` | 配置 seed_url 时 | ADR-066 | Cognitum Seed 集群桥接 |
| `power_mgmt` | 始终 | - | 电源管理 |
| `display_task` | CONFIG_DISPLAY_ENABLE | ADR-045 | AMOLED 显示 |

### 3. WASM 定时器 (`s_wasm_timer`)
- 周期性调用 `wasm_runtime_on_timer()`
- 默认定时间隔 1 秒（可通过 `CONFIG_WASM_TIMER_INTERVAL_MS` 配置）

### 4. 全局配置访问
- `g_nvs_config`: 全局 NVS 配置结构体，供其他模块（如 `wasm_upload.c`）访问公钥等配置

## 具体技术实现

### 关键流程

```
app_main()
├── nvs_flash_init()              # NVS 初始化（处理版本升级/空间不足）
├── nvs_config_load()             # 加载运行时配置
├── wifi_init_sta()               # WiFi 连接（Mock 模式下跳过）
├── stream_sender_init_with()     # UDP 发送器（Mock 模式下跳过）
├── csi_collector_init() / mock_csi_init()  # CSI 采集或模拟
├── edge_processing_init()        # 边缘处理管道
├── ota_update_init_ex()          # OTA HTTP 服务
├── wasm_runtime_init()           # WASM 运行时
│   └── wasm_upload_register()    # 注册 WASM 上传端点
│   └── esp_timer_create/start()  # WASM 定时器
├── mmwave_sensor_init()          # mmWave 传感器自动检测
├── swarm_bridge_init()           # 集群桥接（配置存在时）
├── power_mgmt_init()             # 电源管理
└── display_task_start()          # 显示任务（可选）
```

### 关键数据结构

```c
/* 事件组位定义 */
#define WIFI_CONNECTED_BIT BIT0
#define WIFI_FAIL_BIT      BIT1

/* 全局配置 */
extern nvs_config_t g_nvs_config;

/* 重试配置 */
#define MAX_RETRY 10
```

### 条件编译宏

| 宏 | 作用 |
|----|------|
| `CONFIG_CSI_MOCK_ENABLED` | 启用 Mock CSI 生成器（QEMU 模式） |
| `CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT` | Mock 模式下跳过 WiFi 初始化 |
| `CONFIG_WASM_TIMER_INTERVAL_MS` | WASM 定时器间隔 |
| `CONFIG_DISPLAY_ENABLE` | 启用显示任务 |

## 关键代码路径与文件引用

### 核心调用链

```
main.c:127 app_main()
    ├── main.c:76 wifi_init_sta()
    │   ├── esp_netif_init()
    │   ├── esp_event_loop_create_default()
    │   ├── esp_wifi_init()
    │   ├── esp_event_handler_instance_register() [WIFI_EVENT, IP_EVENT]
    │   ├── esp_wifi_set_mode/config/start()
    │   └── xEventGroupWaitBits() [等待连接]
    │
    ├── main.c:55 event_handler()
    │   ├── WIFI_EVENT_STA_START → esp_wifi_connect()
    │   ├── WIFI_EVENT_STA_DISCONNECTED → 重试逻辑
    │   └── IP_EVENT_STA_GOT_IP → 设置 WIFI_CONNECTED_BIT
    │
    ├── nvs_config.c:19 nvs_config_load(&g_nvs_config)
    ├── stream_sender.c (stream_sender_init_with)
    ├── csi_collector.c (csi_collector_init) 或 mock_csi.c (mock_csi_init)
    ├── edge_processing.c (edge_processing_init)
    ├── ota_update.c (ota_update_init_ex)
    ├── wasm_runtime.c (wasm_runtime_init)
    ├── wasm_upload.c (wasm_upload_register)
    ├── mmwave_sensor.c (mmwave_sensor_init)
    ├── swarm_bridge.c (swarm_bridge_init)
    ├── power_mgmt.c (power_mgmt_init)
    └── display_task.c (display_task_start) [条件编译]
```

### 文件包含关系

```
main.c
├── csi_collector.h      # CSI 采集接口
├── stream_sender.h      # UDP 流发送
├── nvs_config.h         # NVS 配置
├── edge_processing.h    # 边缘处理
├── ota_update.h         # OTA 更新
├── power_mgmt.h         # 电源管理
├── wasm_runtime.h       # WASM 运行时
├── wasm_upload.h        # WASM 上传
├── mmwave_sensor.h      # mmWave 传感器
├── swarm_bridge.h       # 集群桥接
└── mock_csi.h           # Mock CSI [条件]
```

## 依赖与外部交互

### ESP-IDF 组件依赖

| 组件 | 用途 |
|------|------|
| `freertos/FreeRTOS.h` | 任务调度、事件组、延迟 |
| `esp_wifi.h` | WiFi 驱动 |
| `esp_event.h` | 事件循环 |
| `nvs_flash.h` | 非易失性存储 |
| `esp_timer.h` | 高精度定时器 |

### 内部模块依赖

| 被依赖模块 | 交互方式 |
|------------|----------|
| `nvs_config.c` | 调用 `nvs_config_load()` 加载配置 |
| `csi_collector.c` / `mock_csi.c` | 初始化 CSI 数据源 |
| `edge_processing.c` | 传递 `edge_config_t` 配置 |
| `ota_update.c` | 获取 HTTP 服务器句柄供 WASM 注册端点 |
| `wasm_runtime.c` | 初始化并启动定时器 |
| `mmwave_sensor.c` | 自动检测并初始化传感器 |
| `swarm_bridge.c` | 传递 `swarm_config_t` 配置 |
| `power_mgmt.c` | 传递电源占空比配置 |

### 配置交互 (Kconfig)

- `CONFIG_CSI_WIFI_SSID` / `CONFIG_CSI_WIFI_PASSWORD`: WiFi 凭证默认值
- `CONFIG_CSI_TARGET_IP` / `CONFIG_CSI_TARGET_PORT`: UDP 目标默认值
- `CONFIG_CSI_NODE_ID`: 节点 ID 默认值
- `CONFIG_CSI_MOCK_ENABLED`: 启用 Mock 模式
- `CONFIG_CSI_MOCK_SCENARIO`: Mock 场景选择
- `CONFIG_EDGE_TIER` / `CONFIG_EDGE_FALL_THRESH` / `CONFIG_EDGE_VITAL_INTERVAL_MS`: 边缘处理配置
- `CONFIG_WASM_MAX_MODULES` / `CONFIG_WASM_VERIFY_SIGNATURE`: WASM 配置

## 风险、边界与改进建议

### 已知风险

1. **WiFi 连接阻塞**
   - `xEventGroupWaitBits(portMAX_DELAY)` 会无限期阻塞，如果 WiFi 始终无法连接
   - 建议：添加总体超时机制，超时后进入降级模式

2. **模块初始化失败处理不一致**
   - OTA 失败仅记录警告，继续运行
   - WASM 失败也仅记录警告
   - 但 CSI/Stream 失败会 `return` 终止启动
   - 建议：统一错误处理策略

3. **全局变量 `g_nvs_config`**
   - 可被其他模块修改，存在线程安全风险
   - 建议：添加 `const` 访问器或使用互斥锁保护

4. **Mock 模式与真实模式代码路径分歧**
   - 大量 `#ifdef` 导致测试覆盖困难
   - 建议：抽象硬件接口层，减少条件编译

### 边界条件

| 场景 | 行为 |
|------|------|
| NVS 无配置 | 使用 Kconfig 默认值 |
| WiFi 密码为空 | 使用 `WIFI_AUTH_OPEN` 开放认证 |
| 10 次重试后仍失败 | 设置 `WIFI_FAIL_BIT`，继续执行（无网络模式） |
| Mock 模式 | 跳过 WiFi、UDP、OTA、Swarm Bridge |
| seed_url 为空 | 跳过 Swarm Bridge 初始化 |
| mmWave 未检测到 | 继续运行（CSI-only 模式） |

### 改进建议

1. **启动时序优化**
   - 当前所有模块串行初始化，可考虑并行化无依赖的模块
   - 例如：WASM 运行时与 mmWave 传感器可并行初始化

2. **健康检查机制**
   - 添加启动后自检，验证各模块状态
   - 提供 `/health` HTTP 端点供外部监控

3. **配置热重载**
   - 支持运行时通过 HTTP 端点重新加载 NVS 配置
   - 避免每次配置变更都需要重启

4. **日志改进**
   - 当前最终状态日志信息丰富，但建议添加启动耗时统计
   - 便于性能优化和问题诊断

5. **内存使用监控**
   - 在启动完成后打印堆内存使用情况
   - 预警潜在的内存不足问题
