# main.c 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/main.c`
- **大小**: 11,122 bytes
- **所属模块**: ESP32-S3 CSI Node 固件主入口
- **架构标准**: ADR-018, ADR-029, ADR-039, ADR-040, ADR-045, ADR-060, ADR-063, ADR-066

---

## 1. 场景与职责

### 1.1 核心定位
`main.c` 是 ESP32-S3 CSI Node 固件的**主入口点**和**系统编排器**，负责初始化所有子系统并协调 CSI（Channel State Information）感知管道的完整生命周期。

### 1.2 运行场景
- **生产环境**: 真实 WiFi CSI 数据采集与 UDP 流式传输
- **QEMU 模拟环境**: 通过 `CONFIG_CSI_MOCK_ENABLED` 启用 Mock CSI 生成器，无需真实 WiFi 硬件即可进行全栈测试
- **多传感器融合**: 同时支持 WiFi CSI + mmWave 雷达（MR60BHA2/LD2410）数据融合
- **边缘智能**: 支持三级处理（Tier 0=原始数据, Tier 1=基础处理, Tier 2=完整 DSP）

### 1.3 关键职责
| 职责 | 说明 |
|------|------|
| 系统初始化 | NVS、WiFi STA、事件循环、网络栈 |
| 模块编排 | 按依赖顺序初始化 10+ 个子系统 |
| 配置管理 | 从 NVS 加载运行时配置，支持 Kconfig 默认值回退 |
| 模式适配 | 自动检测 Mock 模式并跳过 WiFi 初始化 |
| 生命周期管理 | 主循环保活，各模块后台任务自主运行 |

---

## 2. 功能点目的

### 2.1 WiFi 连接管理 (`wifi_init_sta`)
**目的**: 建立与 AP 的 STA 连接，为 CSI 采集提供网络基础

**关键特性**:
- 最大重试 10 次，失败后设置 `WIFI_FAIL_BIT`
- 支持开放网络（空密码自动降级到 `WIFI_AUTH_OPEN`）
- 使用 FreeRTOS EventGroup 同步连接状态

### 2.2 CSI 数据采集初始化
**双模式设计**:
```c
#ifdef CONFIG_CSI_MOCK_ENABLED
    mock_csi_init(CONFIG_CSI_MOCK_SCENARIO);  // QEMU 模拟
#else
    csi_collector_init();                      // 真实 WiFi CSI
    csi_collector_set_hop_table(...);          // 多频信道跳变
#endif
```

### 2.3 边缘处理管道 (ADR-039)
**目的**: 在设备端执行信号处理，减少带宽和延迟

**配置参数**:
- `tier`: 处理层级 (0/1/2)
- `presence_thresh`:  presence 检测阈值
- `fall_thresh`: 跌倒检测阈值 (rad/s²)
- `vital_window`: 相位历史窗口 (默认 256)
- `top_k_count`: 追踪的子载波数量

### 2.4 WASM 可编程感知 (ADR-040)
**目的**: 支持热加载自定义感知算法

**生命周期**:
1. `wasm_runtime_init()` - 初始化 WASM3 运行时
2. `wasm_upload_register()` - 注册 HTTP 上传端点
3. 启动周期性定时器调用 `wasm_runtime_on_timer()`

### 2.5 mmWave 传感器集成 (ADR-063)
**目的**: 通过 UART 自动检测并融合 60GHz/24GHz 雷达数据

**支持的传感器**:
- Seeed MR60BHA2 (60GHz): 心率 + 呼吸 + 距离 + presence
- HLK-LD2410 (24GHz): presence + 距离

### 2.6 OTA 更新服务
**端点**:
- `GET /ota/status` - 固件版本和分区信息
- `POST /ota` - 固件二进制上传（支持 PSK 认证）

### 2.7 Swarm 桥接 (ADR-066)
**目的**: 与 Cognitum Seed 协调器通信，支持跨区域分析

**配置项**:
- `seed_url`: Seed 服务地址
- `seed_token`: WiFi API 认证令牌
- `zone_name`: 区域名称（如 "lobby"）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 全局配置实例
```c
nvs_config_t g_nvs_config;  // 全局可见，供 wasm_upload.c 等模块访问
```

#### WiFi 事件组
```c
#define WIFI_CONNECTED_BIT BIT0
#define WIFI_FAIL_BIT      BIT1
static EventGroupHandle_t s_wifi_event_group;
```

### 3.2 初始化流程图

```
app_main()
├── nvs_flash_init()                    # NVS 初始化
├── nvs_config_load(&g_nvs_config)      # 加载配置
├── wifi_init_sta()                     # WiFi 连接（Mock 模式跳过）
├── stream_sender_init_with()           # UDP 发送器（Mock 模式跳过）
├── CSI 初始化
│   ├── Mock: mock_csi_init()           # 模拟 CSI 生成
│   └── Real: csi_collector_init()      # 真实 CSI 采集
│       └── csi_collector_set_hop_table()  # 信道跳变
├── edge_processing_init()              # 边缘 DSP 管道
├── ota_update_init_ex()                # OTA HTTP 服务器
├── wasm_runtime_init()                 # WASM 运行时
│   └── wasm_upload_register()          # 注册上传端点
│   └── esp_timer_start_periodic()      # WASM 定时器
├── mmwave_sensor_init()                # mmWave 传感器
├── swarm_bridge_init()                 # Swarm 桥接
├── power_mgmt_init()                   # 电源管理
└── display_task_start()                # AMOLED 显示（可选）
```

### 3.3 事件处理器

```c
static void event_handler(void *arg, esp_event_base_t event_base,
                          int32_t event_id, void *event_data)
{
    // WIFI_EVENT_STA_START -> esp_wifi_connect()
    // WIFI_EVENT_STA_DISCONNECTED -> 重试连接（最多 10 次）
    // IP_EVENT_STA_GOT_IP -> 设置 WIFI_CONNECTED_BIT
}
```

### 3.4 配置覆盖机制

NVS 配置优先于 Kconfig 默认值：
```c
// 先加载 Kconfig 默认值
strncpy(cfg->wifi_ssid, CONFIG_CSI_WIFI_SSID, NVS_CFG_SSID_MAX - 1);

// NVS 覆盖（如果存在）
if (nvs_get_str(handle, "ssid", buf, &len) == ESP_OK) {
    strncpy(cfg->wifi_ssid, buf, NVS_CFG_SSID_MAX - 1);
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 头文件依赖树

```
main.c
├── 系统头文件
│   ├── freertos/FreeRTOS.h, task.h, event_groups.h
│   ├── esp_system.h, esp_wifi.h, esp_event.h, esp_log.h
│   └── nvs_flash.h, sdkconfig.h, esp_timer.h
├── 项目头文件
│   ├── csi_collector.h      # CSI 采集 (ADR-018)
│   ├── stream_sender.h      # UDP 流发送
│   ├── nvs_config.h         # NVS 配置管理
│   ├── edge_processing.h    # 边缘 DSP (ADR-039)
│   ├── ota_update.h         # OTA 更新
│   ├── power_mgmt.h         # 电源管理
│   ├── wasm_runtime.h       # WASM 运行时 (ADR-040)
│   ├── wasm_upload.h        # WASM 上传
│   ├── display_task.h       # 显示任务 (ADR-045)
│   ├── mmwave_sensor.h      # mmWave 传感器 (ADR-063)
│   ├── swarm_bridge.h       # Swarm 桥接 (ADR-066)
│   └── mock_csi.h           # Mock CSI (ADR-061, 条件编译)
```

### 4.2 关键代码路径

| 功能 | 代码路径 | 说明 |
|------|----------|------|
| WiFi 连接 | L76-125 `wifi_init_sta()` | 事件驱动连接管理 |
| CSI 初始化 | L159-181 | Mock/真实模式分支 |
| 边缘处理 | L183-197 | Tier 配置传递 |
| WASM 定时器 | L221-241 | 1秒周期定时器 |
| mmWave 检测 | L243-253 | 自动检测并打印状态 |
| Swarm 初始化 | L256-276 | 条件网络初始化 |
| 主循环 | L297-300 | 10秒延时保活 |

### 4.3 条件编译宏

| 宏 | 功能 | 场景 |
|----|------|------|
| `CONFIG_CSI_MOCK_ENABLED` | 启用 Mock CSI | QEMU 测试 |
| `CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT` | 跳过 WiFi 初始化 | 纯模拟模式 |
| `CONFIG_WASM_TIMER_INTERVAL_MS` | WASM 定时器间隔 | 自定义调度 |
| `CONFIG_DISPLAY_ENABLE` | 启用 AMOLED 显示 | 有屏设备 |

---

## 5. 依赖与外部交互

### 5.1 模块依赖图

```
main.c (编排器)
├── 依赖: nvs_config.c (配置加载)
├── 依赖: csi_collector.c / mock_csi.c (数据源)
├── 依赖: edge_processing.c (DSP 管道)
├── 依赖: stream_sender.c (网络输出)
├── 依赖: ota_update.c (固件更新)
├── 依赖: wasm_runtime.c + wasm_upload.c (可编程感知)
├── 依赖: mmwave_sensor.c (多模态传感器)
├── 依赖: swarm_bridge.c (云端协调)
├── 依赖: power_mgmt.c (功耗管理)
└── 可选: display_task.c (本地显示)
```

### 5.2 外部接口

| 接口 | 类型 | 用途 |
|------|------|------|
| `esp_wifi_*` | ESP-IDF | WiFi 连接和 CSI 采集 |
| `esp_timer_*` | ESP-IDF | 高精度定时器 |
| `nvs_*` | ESP-IDF | 非易失性存储 |
| `httpd_*` | ESP-IDF | OTA HTTP 服务器 |
| UDP Socket | BSD Socket | CSI 数据流 |
| UART | ESP-IDF | mmWave 传感器通信 |

### 5.3 全局状态共享

```c
// 全局配置，多模块共享
extern nvs_config_t g_nvs_config;  // main.c:45

// 被 wasm_upload.c 访问的字段:
// - wasm_pubkey[32]      (Ed25519 公钥)
// - wasm_pubkey_valid    (公钥有效性)
// - wasm_verify          (签名验证开关)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 等级 | 描述 | 缓解措施 |
|------|------|------|----------|
| WiFi 连接失败 | 中 | 10 次重试后进入失败状态 | 看门狗复位或离线模式 |
| 内存不足 | 中 | WASM 运行时占用 PSRAM | 模块大小限制 128KB |
| OTA 认证绕过 | 低 | 无 PSK 时禁用认证 | 生产环境必须配置 PSK |
| 定时器漂移 | 低 | `esp_timer` 累积误差 | 使用系统时间戳校正 |

### 6.2 边界条件

1. **WiFi SSID/密码长度**
   - SSID: 最大 32 字节（IEEE 标准）
   - 密码: 最大 64 字节

2. **信道跳变限制**
   - 最大 6 个信道 (`CSI_HOP_CHANNELS_MAX`)
   - 驻留时间 >= 10ms

3. **WASM 模块限制**
   - 最大 4 个并发模块 (`CONFIG_WASM_MAX_MODULES`)
   - 每模块 160KB PSRAM 固定分配

4. **mmWave 检测超时**
   - 探测超时 2000ms (`MMWAVE_PROBE_TIMEOUT_MS`)
   - 每种波特率探测 1000ms

### 6.3 改进建议

#### 高优先级
1. **连接失败恢复机制**
   ```c
   // 当前: 仅打印错误
   // 建议: 添加指数退避重试或进入 AP 配网模式
   ```

2. **内存使用监控**
   ```c
   // 建议: 在状态端点暴露堆使用情况
   ESP_LOGI(TAG, "Heap: %d/%d bytes free", 
            esp_get_free_heap_size(), 
            esp_get_minimum_free_heap_size());
   ```

#### 中优先级
3. **模块热插拔支持**
   - 当前 WASM 模块需重启才能完全卸载
   - 建议实现真正的运行时替换

4. **信道跳变同步**
   - 当前 TDM 槽位配置简单
   - 建议添加分布式同步协议

#### 低优先级
5. **启动时间优化**
   - 当前串行初始化，可并行化非依赖模块
   - 预估可节省 200-500ms 启动时间

6. **诊断模式**
   - 添加 `GET /diagnostics` 端点
   - 暴露各模块内部状态和健康度

### 6.4 测试覆盖建议

| 测试场景 | 方法 | 预期结果 |
|----------|------|----------|
| Mock 模式启动 | QEMU + `CONFIG_CSI_MOCK_ENABLED` | 正常初始化，生成模拟数据 |
| WiFi 密码错误 | NVS 配置错误密码 | 10 次重试后失败 |
| OTA 认证失败 | 错误 Bearer Token | HTTP 403 |
| mmWave 未连接 | 断开传感器 | 静默继续，CSI-only 模式 |
| 信道跳变 | 配置 4 信道列表 | 每 50ms 切换信道 |

---

## 7. 架构决策关联

| ADR | 相关代码 | 说明 |
|-----|----------|------|
| ADR-018 | CSI 序列化 | 二进制帧格式定义 |
| ADR-029 | `csi_collector_set_hop_table()` | 多频信道跳变 |
| ADR-039 | `edge_processing_init()` | 边缘智能管道 |
| ADR-040 | `wasm_runtime_init()` | WASM 可编程感知 |
| ADR-045 | `display_task_start()` | AMOLED 显示支持 |
| ADR-060 | NVS 配置加载 | CSI 信道覆盖和 MAC 过滤 |
| ADR-061 | `mock_csi_init()` | QEMU 模拟 CSI |
| ADR-063 | `mmwave_sensor_init()` | mmWave 传感器支持 |
| ADR-066 | `swarm_bridge_init()` | Swarm 协调 |
