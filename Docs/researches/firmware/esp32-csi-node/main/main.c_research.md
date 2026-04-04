# main.c 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/main.c`
- **大小**: 11,122 bytes
- **功能**: ESP32-S3 CSI 节点固件主入口，ADR-018 合规实现

---

## 一、场景与职责

### 1.1 定位
`main.c` 是 ESP32-S3 CSI 节点固件的入口点，负责系统初始化、模块协调和主循环维护。它是整个固件的控制中枢，按照 ADR-018 规范实现 CSI 数据采集与 UDP 流式传输。

### 1.2 核心职责
1. **系统初始化**: NVS、WiFi STA 模式、事件循环
2. **模块协调**: 按依赖顺序初始化各子系统
3. **配置管理**: 从 NVS 加载运行时配置，支持 Kconfig 默认值回退
4. **主循环维护**: 10秒周期的看门狗喂狗和系统保活

### 1.3 运行场景
- **生产环境**: 真实 ESP32-S3 硬件，连接 WiFi 采集 CSI 数据
- **QEMU 模拟**: 通过 `CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT` 跳过 WiFi 初始化，用于无硬件测试
- **混合模式**: 支持 mmWave 传感器、WASM 运行时等可选模块的动态检测

---

## 二、功能点目的

### 2.1 WiFi 连接管理 (`wifi_init_sta`)
| 属性 | 说明 |
|------|------|
| **目的** | 建立与 AP 的 STA 连接，为 CSI 采集提供基础 |
| **重试策略** | 最多 10 次重连，使用指数退避隐含在 ESP-IDF 中 |
| **事件处理** | 处理 `WIFI_EVENT_STA_START`、`WIFI_EVENT_STA_DISCONNECTED`、`IP_EVENT_STA_GOT_IP` |
| **安全配置** | 默认 WPA2-PSK，空密码时自动降级为开放网络 |

**关键代码路径**:
```c
// 行 76-125: WiFi 初始化与连接等待
wifi_init_sta() → esp_wifi_connect() → xEventGroupWaitBits()
```

### 2.2 模块初始化序列
初始化严格按照依赖顺序执行：

```
1. NVS Flash (行 129-135)
   ↓
2. NVS 配置加载 (行 138)
   ↓
3. WiFi STA (行 143-147) [可选跳过]
   ↓
4. UDP Stream Sender (行 150-157) [可选跳过]
   ↓
5. CSI 采集/Mock (行 160-181)
   ↓
6. 边缘处理管道 (行 184-197)
   ↓
7. OTA HTTP 服务器 (行 200-209) [可选跳过]
   ↓
8. WASM 运行时 (行 212-241)
   ↓
9. mmWave 传感器 (行 244-253)
   ↓
10. Swarm 桥接 (行 256-276) [可选跳过]
    ↓
11. 电源管理 (行 279)
    ↓
12. AMOLED 显示 (行 282-287) [条件编译]
```

### 2.3 Mock CSI 支持 (ADR-061)
当 `CONFIG_CSI_MOCK_ENABLED` 启用时：
- 跳过真实 WiFi CSI 采集
- 启动 `mock_csi_init()` 生成合成 CSI 帧
- 支持 10 种测试场景（空房间、静态人员、行走、跌倒等）

### 2.4 边缘处理配置 (ADR-039)
```c
// 行 184-192: edge_config_t 配置结构
edge_config_t edge_cfg = {
    .tier              = g_nvs_config.edge_tier,        // 处理层级
    .presence_thresh   = g_nvs_config.presence_thresh,  // 存在检测阈值
    .fall_thresh       = g_nvs_config.fall_thresh,      // 跌倒检测阈值
    .vital_window      = g_nvs_config.vital_window,     // 生命体征窗口
    .vital_interval_ms = g_nvs_config.vital_interval_ms,// 发送间隔
    .top_k_count       = g_nvs_config.top_k_count,      // Top-K 子载波
    .power_duty        = g_nvs_config.power_duty,       // 电源占空比
};
```

### 2.5 WASM 运行时定时器 (ADR-040)
```c
// 行 222-240: 创建周期性定时器调用 wasm_runtime_on_timer()
esp_timer_create_args_t timer_args = {
    .callback = (void (*)(void *))wasm_runtime_on_timer,
    .dispatch_method = ESP_TIMER_TASK,
};
esp_timer_start_periodic(s_wasm_timer, interval_us);
```

---

## 三、具体技术实现

### 3.1 事件组位定义
```c
#define WIFI_CONNECTED_BIT BIT0
#define WIFI_FAIL_BIT      BIT1
```

### 3.2 全局配置结构
```c
// 行 45: 全局 NVS 配置
nvs_config_t g_nvs_config;
```
该全局变量被多个模块引用：
- `wasm_upload.c`: 访问 `wasm_pubkey` 进行签名验证
- `main.c`: 所有初始化参数来源

### 3.3 条件编译宏
| 宏 | 功能 | 使用位置 |
|----|------|----------|
| `CONFIG_CSI_MOCK_ENABLED` | 启用 Mock CSI 生成 | 行 32-34, 160-181 |
| `CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT` | 跳过 WiFi 连接 | 行 143-147, 151, 201, 257 |
| `CONFIG_WASM_TIMER_INTERVAL_MS` | WASM 定时器间隔 | 行 231 |
| `CONFIG_DISPLAY_ENABLE` | AMOLED 显示支持 | 行 282-287 |

### 3.4 错误处理策略
- **致命错误**: `ESP_ERROR_CHECK()` 用于初始化失败（如 NVS、WiFi）
- **警告继续**: `ESP_LOGW()` 用于非致命失败（如边缘处理、OTA、WASM）
- **优雅降级**: 可选模块失败时继续运行（mmWave、Swarm、显示）

---

## 四、关键代码路径与文件引用

### 4.1 头文件依赖图
```
main.c
├── 系统头文件
│   ├── freertos/FreeRTOS.h
│   ├── freertos/task.h
│   ├── freertos/event_groups.h
│   ├── esp_system.h
│   ├── esp_wifi.h
│   ├── esp_event.h
│   ├── esp_log.h
│   ├── nvs_flash.h
│   └── sdkconfig.h
├── 模块头文件
│   ├── csi_collector.h      → CSI 采集 (csi_collector.c)
│   ├── stream_sender.h      → UDP 发送 (stream_sender.c)
│   ├── nvs_config.h         → 配置管理 (nvs_config.c)
│   ├── edge_processing.h    → 边缘处理 (edge_processing.c)
│   ├── ota_update.h         → OTA 更新 (ota_update.c)
│   ├── power_mgmt.h         → 电源管理 (power_mgmt.c)
│   ├── wasm_runtime.h       → WASM 运行时 (wasm_runtime.c)
│   ├── wasm_upload.h        → WASM 上传 (wasm_upload.c)
│   ├── display_task.h       → 显示任务 (display_task.c) [可选]
│   ├── mmwave_sensor.h      → mmWave 传感器 (mmwave_sensor.c)
│   ├── swarm_bridge.h       → Swarm 桥接 (swarm_bridge.c)
│   └── mock_csi.h           → Mock CSI (mock_csi.c) [条件]
└── esp_timer.h
```

### 4.2 调用链
```
app_main()
├── nvs_flash_init()
├── nvs_config_load(&g_nvs_config)
├── wifi_init_sta()
│   ├── esp_netif_init()
│   ├── esp_event_loop_create_default()
│   ├── esp_wifi_init()
│   ├── esp_event_handler_instance_register() [WIFI_EVENT, IP_EVENT]
│   ├── esp_wifi_set_mode(WIFI_MODE_STA)
│   └── xEventGroupWaitBits() [阻塞等待连接]
├── stream_sender_init_with(ip, port)
├── mock_csi_init(scenario) / csi_collector_init()
├── edge_processing_init(&edge_cfg)
├── ota_update_init_ex(&ota_server)
├── wasm_runtime_init()
│   └── wasm_upload_register(ota_server)
├── mmwave_sensor_init(-1, -1) [自动检测]
├── swarm_bridge_init(&swarm_cfg, node_id)
├── power_mgmt_init(power_duty)
└── display_task_start() [可选]
```

---

## 五、依赖与外部交互

### 5.1 ESP-IDF 组件依赖
| 组件 | 用途 |
|------|------|
| `nvs_flash` | 非易失性存储配置 |
| `esp_wifi` | WiFi 连接与 CSI 采集 |
| `esp_event` | 事件循环与处理 |
| `esp_netif` | 网络接口管理 |
| `esp_http_server` | OTA HTTP 服务 |
| `esp_timer` | 定时器（WASM、Mock CSI） |
| `esp_pm` | 电源管理 |

### 5.2 外部系统交互
```
┌─────────────┐     WiFi      ┌─────────────┐
│ ESP32-S3    │ ←──────────→ │ Access Point│
│  (main.c)   │               │             │
└──────┬──────┘               └─────────────┘
       │
       │ UDP                   ┌─────────────┐
       └─────────────────────→ │ Aggregator  │
                                 │ (IP:Port)   │
                                 └─────────────┘
       │ HTTP (OTA)            ┌─────────────┐
       └─────────────────────→ │ OTA Client  │
                                 └─────────────┘
       │ HTTP (Swarm)          ┌─────────────┐
       └─────────────────────→ │ Cognitum    │
                                 │ Seed        │
                                 └─────────────┘
       │ UART                  ┌─────────────┐
       └─────────────────────→ │ mmWave      │
                                 │ Sensor      │
                                 └─────────────┘
```

### 5.3 配置命名空间
- **NVS Namespace**: `"csi_cfg"` (由 `nvs_config.c` 使用)
- **安全 Namespace**: `"security"` (由 `ota_update.c` 使用)

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### R1: WiFi 重连风暴
**问题**: 行 61-64 的重连逻辑在信号极差环境下可能快速重试  
**影响**: 电源消耗增加，可能触发看门狗  
**缓解**: 已限制最大重试次数为 10 次

#### R2: 全局配置竞争
**问题**: `g_nvs_config` 是全局可变状态，多模块访问  
**影响**: 潜在的竞态条件（虽然主要在初始化时只读）  
**建议**: 考虑添加 `const` 修饰或访问封装

#### R3: 模块初始化失败链式反应
**问题**: 边缘处理或 WASM 失败不会阻止系统启动，但可能导致功能缺失  
**影响**: 静默失败，运行时才发现功能不可用  
**建议**: 添加初始化状态标志，供外部查询

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| WiFi 密码为空 | 行 105-107: 自动降级为开放认证 |
| NVS 不存在 | 行 101-104: 使用 Kconfig 默认值 |
| 所有可选模块失败 | 系统继续运行，仅输出日志 |
| QEMU 模拟模式 | 跳过 WiFi/UDP/Swarm 初始化 |

### 6.3 改进建议

#### I1: 初始化状态报告
```c
// 建议添加
typedef struct {
    bool wifi_connected;
    bool udp_ready;
    bool edge_processing;
    bool ota_ready;
    bool wasm_ready;
    bool mmwave_detected;
    bool swarm_connected;
} system_status_t;

void main_get_status(system_status_t *status);
```

#### I2: 动态配置重载
当前配置仅在启动时加载，建议支持运行时通过 HTTP API 重载部分配置。

#### I3: 启动时间优化
- 并行初始化独立模块（WASM 与 mmWave 检测互不依赖）
- 使用 `esp_timer` 延迟初始化非关键模块

#### I4: 内存使用监控
在 10 秒主循环中添加内存统计输出：
```c
// 建议添加
ESP_LOGI(TAG, "Heap: %d free, %d min_free", 
         esp_get_free_heap_size(), esp_get_minimum_free_heap_size());
```

### 6.4 测试建议
1. **QEMU 全场景测试**: 使用 `CONFIG_CSI_MOCK_SCENARIO=255` 运行所有场景
2. **WiFi 断开恢复**: 测试 AP 重启后的自动重连
3. **内存压力测试**: 同时加载最大数量 WASM 模块
4. **OTA 边界测试**: 验证大固件（900KB）上传稳定性

---

## 七、ADR 合规性映射

| ADR | 功能 | 代码位置 |
|-----|------|----------|
| ADR-018 | CSI 二进制帧格式 | `csi_collector.h` 引用 |
| ADR-029 | 信道跳频 | 行 172-180 |
| ADR-039 | 边缘处理 | 行 184-197 |
| ADR-040 | WASM 可编程感知 | 行 212-241 |
| ADR-045 | AMOLED 显示 | 行 282-287 |
| ADR-050 | OTA 安全 | `ota_update.c` 引用 |
| ADR-061 | Mock CSI | 行 160-167 |
| ADR-063 | mmWave 传感器 | 行 244-253 |
| ADR-066 | Swarm 桥接 | 行 256-276 |
| ADR-073 | 多频信道跳频 | 行 172-180 |
