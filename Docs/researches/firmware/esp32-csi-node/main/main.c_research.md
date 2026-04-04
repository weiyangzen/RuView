# main.c 深度研究文档

## 场景与职责

`main.c` 是 ESP32-S3 CSI 节点的固件入口点，实现了 ADR-018 兼容的完整系统初始化流程。该文件负责协调所有子系统的启动顺序，包括 WiFi 连接、CSI 数据采集、边缘处理、OTA 更新、WASM 运行时、mmWave 传感器和集群桥接等功能。

**核心定位**：系统启动协调器 + 运行时主循环

## 功能点目的

### 1. 系统初始化序列
- **NVS 初始化**: 初始化非易失性存储，支持固件升级后的版本兼容处理
- **配置加载**: 从 NVS 加载运行时配置，覆盖 Kconfig 编译期默认值
- **WiFi STA 模式**: 建立与 AP 的连接，支持重试机制和空密码开放网络

### 2. CSI 数据采集
- **真实 CSI 模式**: 通过 `csi_collector_init()` 启用 WiFi CSI 回调
- **信道跳频**: 支持多频信道跳变（ADR-073），可配置停留时间
- **模拟 CSI 模式**: QEMU 测试环境下使用 `mock_csi_init()` 生成合成数据

### 3. 边缘智能处理 (ADR-039)
- 初始化双核处理流水线
- 配置处理层级（0=原始, 1=基础, 2=完整）
- 设置跌倒检测阈值、生命体征窗口等参数

### 4. OTA 更新服务 (ADR-050)
- 启动 HTTP 服务器（端口 8032）
- 支持固件上传和状态查询
- 可选 PSK 认证保护

### 5. WASM 可编程感知 (ADR-040)
- 初始化 WASM3 运行时环境
- 注册 WASM 模块上传端点
- 启动周期性定时器调用 `wasm_runtime_on_timer()`

### 6. mmWave 传感器支持 (ADR-063)
- 自动检测 UART 连接的 mmWave 传感器
- 支持 MR60BHA2 (60GHz) 和 LD2410 (24GHz)
- QEMU 模式下使用模拟数据生成器

### 7. 集群桥接 (ADR-066)
- 连接到 Cognitum Seed 协调器
- 配置心跳间隔和数据摄取间隔
- 支持区域名称配置

### 8. 电源管理
- 初始化基于占空比的电源管理
- 支持 WiFi 调制解调器休眠和自动轻度休眠

## 具体技术实现

### 关键流程

```
app_main()
├── nvs_flash_init()              # NVS 初始化
├── nvs_config_load()             # 加载运行时配置
├── wifi_init_sta()               # WiFi STA 模式初始化
│   ├── esp_netif_init()
│   ├── esp_wifi_init()
│   ├── 注册事件处理器
│   └── 等待连接完成事件
├── stream_sender_init_with()     # UDP 发送器初始化
├── csi_collector_init()          # CSI 采集初始化
│   └── csi_collector_set_hop_table()  # 信道跳频配置
├── edge_processing_init()        # 边缘处理初始化
├── ota_update_init_ex()          # OTA 服务初始化
├── wasm_runtime_init()           # WASM 运行时初始化
│   ├── wasm_upload_register()    # 注册上传端点
│   └── esp_timer_start_periodic()  # 启动定时器
├── mmwave_sensor_init()          # mmWave 传感器初始化
├── swarm_bridge_init()           # 集群桥接初始化
├── power_mgmt_init()             # 电源管理初始化
└── display_task_start()          # AMOLED 显示初始化
```

### 数据结构

**全局配置结构** (`g_nvs_config`):
```c
nvs_config_t g_nvs_config;  // 声明于 main.c, 被多个模块引用
```

**WiFi 事件组**:
```c
#define WIFI_CONNECTED_BIT BIT0
#define WIFI_FAIL_BIT      BIT1
static EventGroupHandle_t s_wifi_event_group;
static int s_retry_num = 0;
#define MAX_RETRY 10
```

**WASM 定时器**:
```c
static esp_timer_handle_t s_wasm_timer;  // ADR-040 定时器句柄
```

### 协议与命令

**WiFi 连接配置**:
```c
wifi_config_t wifi_config = {
    .sta = {
        .threshold.authmode = WIFI_AUTH_WPA2_PSK,
    },
};
strncpy((char *)wifi_config.sta.ssid, g_nvs_config.wifi_ssid, ...);
strncpy((char *)wifi_config.sta.password, g_nvs_config.wifi_password, ...);
```

**边缘配置结构**:
```c
edge_config_t edge_cfg = {
    .tier              = g_nvs_config.edge_tier,
    .presence_thresh   = g_nvs_config.presence_thresh,
    .fall_thresh       = g_nvs_config.fall_thresh,
    .vital_window      = g_nvs_config.vital_window,
    .vital_interval_ms = g_nvs_config.vital_interval_ms,
    .top_k_count       = g_nvs_config.top_k_count,
    .power_duty        = g_nvs_config.power_duty,
};
```

**集群配置结构**:
```c
swarm_config_t swarm_cfg = {
    .heartbeat_sec = g_nvs_config.swarm_heartbeat_sec,
    .ingest_sec    = g_nvs_config.swarm_ingest_sec,
    .enabled       = 1,
};
```

### 条件编译宏

| 宏定义 | 功能 |
|--------|------|
| `CONFIG_CSI_MOCK_ENABLED` | 启用模拟 CSI 生成器（QEMU 模式） |
| `CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT` | 跳过 WiFi 初始化（无网络硬件） |
| `CONFIG_WASM_TIMER_INTERVAL_MS` | WASM 定时器间隔（默认 1 秒） |
| `CONFIG_DISPLAY_ENABLE` | 启用 AMOLED 显示支持 |

## 关键代码路径与文件引用

### 头文件依赖
```c
#include "csi_collector.h"      // CSI 采集
#include "stream_sender.h"      // UDP 流发送
#include "nvs_config.h"         // NVS 配置管理
#include "edge_processing.h"    // 边缘处理
#include "ota_update.h"         // OTA 更新
#include "power_mgmt.h"         // 电源管理
#include "wasm_runtime.h"       // WASM 运行时
#include "wasm_upload.h"        // WASM 上传
#include "display_task.h"       // 显示任务
#include "mmwave_sensor.h"      // mmWave 传感器
#include "swarm_bridge.h"       // 集群桥接
#include "mock_csi.h"           // 模拟 CSI（条件编译）
```

### 调用关系

**被 main.c 调用**:
- `nvs_config_load()` → `nvs_config.c`
- `wifi_init_sta()` → 本地实现
- `stream_sender_init_with()` → `stream_sender.c`
- `csi_collector_init()` → `csi_collector.c`
- `edge_processing_init()` → `edge_processing.c`
- `ota_update_init_ex()` → `ota_update.c`
- `wasm_runtime_init()` → `wasm_runtime.c`
- `wasm_upload_register()` → `wasm_upload.c`
- `mmwave_sensor_init()` → `mmwave_sensor.c`
- `swarm_bridge_init()` → `swarm_bridge.c`
- `power_mgmt_init()` → `power_mgmt.c`
- `display_task_start()` → `display_task.c`
- `mock_csi_init()` → `mock_csi.c` (条件编译)

**调用 main.c 中定义**:
- `g_nvs_config` 被 `edge_processing.c`, `wasm_upload.c`, `mock_csi.c` 引用

## 依赖与外部交互

### ESP-IDF 组件依赖
- `freertos/FreeRTOS.h` - 任务调度
- `esp_wifi.h` - WiFi 驱动
- `esp_event.h` - 事件系统
- `esp_log.h` - 日志输出
- `nvs_flash.h` - 非易失性存储
- `esp_timer.h` - 高精度定时器

### 外部配置依赖
- `sdkconfig.h` - 编译期配置（Kconfig 生成）
- NVS 命名空间 "csi_cfg" - 运行时配置存储

### 网络交互
- WiFi STA 模式连接到配置的 AP
- UDP 流发送到配置的聚合器地址
- HTTP OTA 服务监听端口 8032

## 风险、边界与改进建议

### 已知风险

1. **WiFi 连接死锁**
   - 风险: `xEventGroupWaitBits()` 使用 `portMAX_DELAY` 可能永久阻塞
   - 缓解: MAX_RETRY 限制重试次数，设置 WIFI_FAIL_BIT

2. **初始化顺序依赖**
   - 风险: 模块初始化顺序硬编码，新增模块需要修改 main.c
   - 建议: 实现模块化初始化注册机制

3. **全局配置耦合**
   - 风险: `g_nvs_config` 全局变量被多处引用，修改影响面广
   - 建议: 封装配置访问接口，实现只读视图

4. **内存分配失败处理**
   - 风险: 部分初始化失败仅记录日志，系统继续运行
   - 如: `ota_ret != ESP_OK` 仅打印警告，OTA 功能不可用但系统继续

### 边界条件

| 场景 | 行为 |
|------|------|
| WiFi 密码为空 | 自动切换到开放认证模式 |
| NVS 不存在 | 使用 Kconfig 默认值 |
| mmWave 未检测到 | 继续运行 CSI-only 模式 |
| seed_url 为空 | 禁用集群桥接 |
| duty_cycle=100 | 禁用电源管理 |

### 改进建议

1. **健康检查机制**
   - 添加看门狗定时器监控主循环
   - 实现关键子系统心跳检测

2. **配置验证**
   - 在 `nvs_config_load()` 后添加配置有效性检查
   - 验证 IP 地址格式、端口范围、信道合法性

3. **优雅降级**
   - 当边缘处理初始化失败时，支持纯 CSI 原始数据模式
   - 当 WASM 运行时失败时，禁用可编程感知但保持核心功能

4. **启动时间优化**
   - 并行化独立的初始化任务（如 mmWave 检测和 WiFi 连接）
   - 使用异步事件驱动替代顺序阻塞等待

5. **安全加固**
   - OTA 认证默认启用，移除开发模式宽松策略
   - 敏感配置（WiFi 密码）加密存储于 NVS
