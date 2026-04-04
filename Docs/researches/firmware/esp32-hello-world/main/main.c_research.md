# ESP32-S3 Hello World — Full Capability Discovery

**文件路径**: `firmware/esp32-hello-world/main/main.c`  
**目标平台**: ESP32-S3 (Xtensa LX7 双核, 240MHz)  
**框架版本**: ESP-IDF 5.4.0  
**研究执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 项目定位

`esp32-hello-world` 是 **WiFi-DensePose 项目** 的硬件能力探测固件，作为 `esp32-csi-node` 完整固件的**前置验证程序**。其核心职责是在不连接 WiFi 网络的情况下，全面探测和报告 ESP32-S3 芯片的硬件/软件能力。

### 1.2 与主固件的关系

```
┌─────────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose 固件架构                        │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────┐        ┌─────────────────────────────┐ │
│  │ esp32-hello-world   │  ───►  │ esp32-csi-node (完整固件)    │ │
│  │ (本研究目标)         │        │ (生产环境固件)               │ │
│  │                     │        │                             │ │
│  │ • 硬件能力探测       │        │ • CSI 数据采集              │ │
│  │ • 环境验证          │        │ • UDP 流发送                │ │
│  │ • 诊断报告          │        │ • 边缘处理/OTA/WASM         │ │
│  └─────────────────────┘        └─────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 运行场景

| 场景 | 描述 |
|------|------|
| **首次硬件验证** | 新 ESP32-S3 开发板到货后，运行此固件验证硬件完整性 |
| **开发环境检查** | 验证 ESP-IDF 工具链、烧录工具是否配置正确 |
| **故障诊断** | 当主固件异常时，运行此固件获取硬件状态快照 |
| **CSI 功能预检** | 特别检查 `CONFIG_ESP_WIFI_CSI_ENABLED` 是否启用 |

---

## 2. 功能点目的

### 2.1 功能模块概览

| 功能模块 | 对应函数 | 目的 |
|----------|----------|------|
| 芯片信息探测 | `probe_chip_info()` | 识别芯片型号、版本、MAC 地址、功能特性 |
| 内存状态报告 | `probe_memory()` | 报告内部 DRAM、外部 PSRAM 容量与使用情况 |
| Flash 存储分析 | `probe_flash()` | 检测 Flash 容量、分区表结构、运行分区 |
| WiFi 能力探测 | `probe_wifi_capabilities()` | 初始化 WiFi 栈、扫描 AP、报告 CSI 支持状态 |
| 蓝牙能力报告 | `probe_bluetooth()` | 检测 BLE 5.0 和 BT Classic 支持 |
| 外设能力枚举 | `probe_peripherals()` | 报告 GPIO、ADC、I2C、SPI、I2S、USB 等外设 |
| 安全特性展示 | `probe_security()` | 列出硬件加密、安全启动、eFuse 等安全功能 |
| 电源管理说明 | `probe_power()` | 展示时钟模式、睡眠模式、功耗选项 |
| 温度传感器读取 | `probe_temperature()` | 读取芯片内部温度传感器 |
| FreeRTOS 状态 | `probe_freertos()` | 报告内核版本、任务数、系统运行时间 |
| CSI 详细说明 | `probe_csi_details()` | 解释 CSI 技术原理和应用场景 |

### 2.2 CSI (Channel State Information) 核心地位

```c
// sdkconfig.defaults 中显式启用 CSI
CONFIG_ESP_WIFI_CSI_ENABLED=y
```

CSI 是本项目的核心技术，用于：
- **人体存在检测** — 通过 WiFi 信号变化感知房间内是否有人
- **姿态估计** — 为 DensePose 提供输入数据
- **手势识别** — 识别挥手、指向等手势
- **生命体征监测** — 非接触式呼吸和心率检测
- **跌倒检测** — 老年人安全监控

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 主程序流程 (`app_main`)

```c
void app_main(void)
{
    // 1. NVS 初始化（WiFi 必需）
    nvs_flash_init() → [检查错误] → nvs_flash_erase() → nvs_flash_init()
    
    // 2. 打印 Hello World 横幅
    printf("HELLO WORLD from ESP32-S3!")
    
    // 3. 顺序执行所有探测函数
    probe_chip_info();      // 芯片信息
    probe_memory();         // 内存状态
    probe_flash();          // Flash 存储
    probe_temperature();    // 温度读取
    probe_peripherals();    // 外设能力
    probe_security();       // 安全特性
    probe_power();          // 电源管理
    probe_freertos();       // RTOS 状态
    probe_wifi_capabilities(); // WiFi + CSI
    probe_bluetooth();      // 蓝牙能力
    probe_csi_details();    // CSI 详细说明
    
    // 4. 保活循环（每 10 秒报告一次状态）
    while (1) {
        vTaskDelay(pdMS_TO_TICKS(10000));
        printf("[hello] Still running... uptime=%lld sec");
    }
}
```

#### 3.1.2 WiFi 能力探测流程

```c
static void probe_wifi_capabilities(void)
{
    // 1. 初始化网络栈（不建立连接）
    esp_netif_init();
    esp_event_loop_create_default();
    esp_netif_create_default_wifi_sta();
    
    // 2. 初始化 WiFi 驱动
    wifi_init_config_t cfg = WIFI_INIT_CONFIG_DEFAULT();
    esp_wifi_init(&cfg);
    esp_wifi_set_mode(WIFI_MODE_STA);
    esp_wifi_start();
    
    // 3. 报告 CSI 支持状态（编译时决定）
    #ifdef CONFIG_ESP_WIFI_CSI_ENABLED
        printf("CSI: ENABLED");
    #else
        printf("CSI: DISABLED");
    #endif
    
    // 4. 执行主动扫描（阻塞式）
    wifi_scan_config_t scan_cfg = {
        .show_hidden = true,
        .scan_type = WIFI_SCAN_TYPE_ACTIVE,
        .scan_time.active.min = 100,
        .scan_time.active.max = 300,
    };
    esp_wifi_scan_start(&scan_cfg, true);  // true = 阻塞等待
    
    // 5. 获取并显示扫描结果（最多 10 个 AP）
    esp_wifi_scan_get_ap_num(&ap_count);
    esp_wifi_scan_get_ap_records(&max_show, ap_list);
    // 打印: SSID, Channel, RSSI, Auth Mode
    
    // 6. 清理资源
    esp_wifi_stop();
    esp_wifi_deinit();
}
```

#### 3.1.3 温度传感器读取流程

```c
static void probe_temperature(void)
{
    // 1. 配置温度传感器（范围: -10°C ~ 80°C）
    temperature_sensor_config_t tsens_cfg = 
        TEMPERATURE_SENSOR_CONFIG_DEFAULT(-10, 80);
    
    // 2. 安装驱动
    temperature_sensor_install(&tsens_cfg, &tsens);
    
    // 3. 使能传感器
    temperature_sensor_enable(tsens);
    
    // 4. 读取温度（摄氏度）
    temperature_sensor_get_celsius(tsens, &temp_c);
    
    // 5. 转换为华氏度并显示
    printf("Chip Temp: %.1f °C (%.1f °F)", temp_c, temp_c * 9.0/5.0 + 32.0);
    
    // 6. 清理资源
    temperature_sensor_disable(tsens);
    temperature_sensor_uninstall(tsens);
}
```

### 3.2 关键数据结构

#### 3.2.1 ESP-IDF 核心结构体

```c
// 芯片信息结构体 (esp_chip_info.h)
esp_chip_info_t {
    esp_chip_model_t model;     // 芯片型号 (ESP32/ESP32-S3/...)
    uint32_t features;          // 功能特性位掩码
    uint8_t  cores;             // CPU 核心数
    uint8_t  revision;          // 芯片版本号
};

// 功能特性位掩码
CHIP_FEATURE_WIFI_BGN      // 802.11 b/g/n 支持
CHIP_FEATURE_BLE           // BLE 支持
CHIP_FEATURE_BT            // BT Classic 支持
CHIP_FEATURE_IEEE802154    // 802.15.4 (Zigbee/Thread) 支持
CHIP_FEATURE_EMB_FLASH     // 内置 Flash
CHIP_FEATURE_EMB_PSRAM     // 内置 PSRAM

// WiFi AP 记录结构体 (esp_wifi_types.h)
wifi_ap_record_t {
    uint8_t  bssid[6];          // AP MAC 地址
    uint8_t  ssid[33];          // AP 名称
    uint8_t  primary;           // 主信道号
    int8_t   rssi;              // 信号强度 (dBm)
    wifi_auth_mode_t authmode;  // 认证模式
    // ... 更多字段
};

// 分区信息结构体 (esp_partition.h)
esp_partition_t {
    esp_partition_type_t type;      // 分区类型 (app/data)
    esp_partition_subtype_t subtype; // 子类型
    uint32_t address;               // 起始地址
    uint32_t size;                  // 分区大小
    char     label[17];             // 分区标签
    // ... 更多字段
};
```

#### 3.2.2 内存能力宏定义

```c
// 内存分配能力标志 (esp_heap_caps.h)
MALLOC_CAP_INTERNAL    // 内部 SRAM
MALLOC_CAP_SPIRAM      // 外部 PSRAM
MALLOC_CAP_DMA         // DMA 可用内存
MALLOC_CAP_8BIT        // 8 位可访问
MALLOC_CAP_32BIT       // 32 位可访问
```

### 3.3 协议与配置

#### 3.3.1 编译时配置 (sdkconfig)

| 配置项 | 值 | 说明 |
|--------|-----|------|
| `CONFIG_IDF_TARGET` | "esp32s3" | 目标芯片 |
| `CONFIG_ESPTOOLPY_FLASHSIZE` | "4MB" | Flash 容量 |
| `CONFIG_ESP_WIFI_CSI_ENABLED` | y | 启用 CSI 支持 |
| `CONFIG_ESP_MAIN_TASK_STACK_SIZE` | 8192 | 主任务栈大小 |
| `CONFIG_LOG_DEFAULT_LEVEL` | 3 (INFO) | 日志级别 |

#### 3.3.2 WiFi 扫描配置

```c
wifi_scan_config_t scan_cfg = {
    .show_hidden = true,                    // 显示隐藏 SSID
    .scan_type = WIFI_SCAN_TYPE_ACTIVE,     // 主动扫描（发送探测帧）
    .scan_time.active.min = 100,            // 每个信道最小停留 100ms
    .scan_time.active.max = 300,            // 每个信道最大停留 300ms
};
```

---

## 4. 关键代码路径与文件引用

### 4.1 项目文件结构

```
firmware/esp32-hello-world/
├── CMakeLists.txt              # 项目级 CMake 配置
├── sdkconfig                   # 完整 SDK 配置（自动生成）
├── sdkconfig.defaults          # 默认配置覆盖
└── main/
    ├── CMakeLists.txt          # 组件级 CMake 配置
    └── main.c                  # 【本研究目标文件】
```

### 4.2 头文件依赖关系

```
main.c
├── 标准库
│   ├── <stdio.h>               # printf, sprintf
│   ├── <string.h>              # strlen, strncpy
│   └── <inttypes.h>            # PRIu32, PRIx32 (可移植格式化)
│
├── FreeRTOS 内核
│   ├── "freertos/FreeRTOS.h"   # RTOS 核心
│   └── "freertos/task.h"       # 任务管理, vTaskDelay
│
├── ESP 系统
│   ├── "esp_system.h"          # esp_get_idf_version
│   ├── "esp_chip_info.h"       # esp_chip_info_t, esp_chip_info()
│   ├── "esp_flash.h"           # esp_flash_get_size
│   ├── "esp_mac.h"             # esp_read_mac
│   ├── "esp_log.h"             # ESP_LOG 宏
│   ├── "esp_timer.h"           # esp_timer_get_time
│   ├── "esp_heap_caps.h"       // 堆内存管理
│   ├── "esp_partition.h"       // Flash 分区
│   ├── "esp_ota_ops.h"         // OTA 操作
│   ├── "esp_efuse.h"           // eFuse 管理
│   └── "esp_pm.h"              // 电源管理
│
├── WiFi 子系统
│   ├── "esp_wifi.h"            // WiFi 驱动 API
│   └── "esp_event.h"           // 事件循环
│
├── 外设驱动
│   ├── "driver/gpio.h"         // GPIO 控制
│   └── "driver/temperature_sensor.h" // 温度传感器
│
├── 存储
│   └── "nvs_flash.h"           // NVS (非易失性存储)
│
└── SoC 定义
    ├── "soc/soc_caps.h"        // SoC 能力宏 (SOC_GPIO_PIN_COUNT 等)
    └── "sdkconfig.h"           // 编译配置宏
```

### 4.3 关键代码行号索引

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| 头文件包含 | 11-34 | 所有依赖的头文件 |
| 日志标签定义 | 36 | `static const char *TAG = "hello"` |
| 芯片型号字符串转换 | 40-51 | `chip_model_str()` 辅助函数 |
| 分隔线打印 | 53-58 | `print_separator()` 辅助函数 |
| 芯片信息探测 | 62-95 | `probe_chip_info()` |
| 内存状态探测 | 97-125 | `probe_memory()` |
| Flash 探测 | 127-154 | `probe_flash()` |
| WiFi 能力探测 | 156-239 | `probe_wifi_capabilities()` |
| 蓝牙能力探测 | 241-264 | `probe_bluetooth()` |
| 外设能力枚举 | 266-290 | `probe_peripherals()` |
| 安全特性展示 | 292-306 | `probe_security()` |
| 电源管理说明 | 308-323 | `probe_power()` |
| 温度传感器读取 | 325-343 | `probe_temperature()` |
| FreeRTOS 状态 | 345-354 | `probe_freertos()` |
| CSI 详细说明 | 356-386 | `probe_csi_details()` |
| 主函数入口 | 390-437 | `app_main()` |

---

## 5. 依赖与外部交互

### 5.1 ESP-IDF 组件依赖

| 组件 | 用途 | 配置宏 |
|------|------|--------|
| `esp_wifi` | WiFi 驱动、CSI 支持 | `CONFIG_ESP_WIFI_ENABLED` |
| `esp_event` | 事件循环机制 | - |
| `esp_netif` | 网络接口抽象 | - |
| `nvs_flash` | 非易失性存储 | - |
| `driver` | GPIO、温度传感器驱动 | `CONFIG_SOC_TEMP_SENSOR_SUPPORTED` |
| `esp_timer` | 高分辨率定时器 | - |
| `esp_partition` | Flash 分区管理 | - |
| `esp_adc` | ADC 驱动（仅报告能力） | `CONFIG_SOC_ADC_SUPPORTED` |

### 5.2 硬件寄存器/SoC 能力宏

```c
// 来自 soc/soc_caps.h (ESP32-S3 特定)
SOC_GPIO_PIN_COUNT              // 49 个 GPIO
SOC_ADC_CHANNEL_NUM(0)          // ADC1 通道数
SOC_ADC_CHANNEL_NUM(1)          // ADC2 通道数
SOC_TOUCH_SENSOR_NUM            // 15 个触摸传感器
SOC_SPI_PERIPH_NUM              // 3 个 SPI 控制器
SOC_I2C_NUM                     // 2 个 I2C 控制器
SOC_I2S_NUM                     // 2 个 I2S 控制器
SOC_UART_NUM                    // 3 个 UART 控制器
SOC_RMT_TX_CANDIDATES_PER_GROUP // RMT 发送通道
SOC_RMT_RX_CANDIDATES_PER_GROUP // RMT 接收通道
SOC_LEDC_CHANNEL_NUM            // 8 个 LEDC/PWM 通道
SOC_MCPWM_GROUPS                // 2 个 MCPWM 组
SOC_PCNT_UNITS_PER_GROUP        // 4 个脉冲计数单元
```

### 5.3 与主固件 (esp32-csi-node) 的接口对比

| 功能 | hello-world (本文件) | csi-node (生产固件) |
|------|---------------------|---------------------|
| WiFi 模式 | 仅初始化，不连接 | STA 模式，连接 AP |
| CSI 使用 | 仅报告支持状态 | 实际采集和发送 CSI 数据 |
| NVS | 仅初始化 | 加载配置、存储状态 |
| 网络 | 仅扫描 AP | UDP 流发送、OTA、HTTP 服务器 |
| 外设 | 仅报告能力 | 实际驱动显示屏、mmWave 传感器 |
| 功耗 | 无电源管理 | 动态电源管理 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 WiFi 扫描阻塞风险
```c
// 第 192 行：阻塞式扫描，可能长时间挂起
esp_wifi_scan_start(&scan_cfg, true);  /* blocking scan */
```
- **风险**: 如果环境中存在大量 AP 或信道拥塞，扫描可能超时
- **缓解**: 当前实现使用主动扫描，超时时间由 `scan_time.active.max` 控制

#### 6.1.2 内存分配失败
```c
// 第 200 行：动态分配 AP 列表内存
wifi_ap_record_t *ap_list = malloc(sizeof(wifi_ap_record_t) * max_show);
if (ap_list) {  // 检查分配成功
    // ...
}
```
- **风险**: 在内存极度紧张的情况下，`malloc` 可能失败
- **缓解**: 已添加 NULL 检查， gracefully 处理失败

#### 6.1.3 温度传感器资源泄漏
```c
// 第 332-342 行：如果 install 失败，未清理已分配资源
temperature_sensor_install(&tsens_cfg, &tsens);
temperature_sensor_enable(tsens);
// ...
temperature_sensor_disable(tsens);
temperature_sensor_uninstall(tsens);
```
- **风险**: 如果 `enable` 失败，可能导致资源泄漏
- **缓解**: 当前实现仅在 `install` 成功后才继续

### 6.2 边界条件

| 边界条件 | 当前处理 | 潜在问题 |
|----------|----------|----------|
| 无 WiFi 硬件 | 依赖 ESP-IDF 错误处理 | 可能 panic |
| 无 PSRAM | `psram_total == 0` 时报告"Not available" | 正常处理 ✓ |
| Flash 读取失败 | 静默跳过 | 信息不完整 |
| 温度传感器故障 | 报告错误码 | 正常处理 ✓ |
| AP 数量 > 10 | 截断显示，报告"... and X more" | 正常处理 ✓ |

### 6.3 改进建议

#### 6.3.1 代码质量改进

1. **添加错误码检查**
```c
// 建议：为所有 ESP_ERROR_CHECK 添加上下文
#define CHECK_OK(expr, msg) do { \
    esp_err_t _ret = (expr); \
    if (_ret != ESP_OK) { \
        ESP_LOGE(TAG, "%s: %s", msg, esp_err_to_name(_ret)); \
    } \
} while(0)
```

2. **非阻塞扫描实现**
```c
// 建议：使用非阻塞扫描 + 事件等待
esp_wifi_scan_start(&scan_cfg, false);  // 非阻塞
// 等待 SCAN_DONE 事件
```

3. **内存使用优化**
```c
// 建议：使用静态缓冲区避免堆分配
#define MAX_AP_RECORDS 10
static wifi_ap_record_t s_ap_list[MAX_AP_RECORDS];
```

#### 6.3.2 功能扩展建议

| 优先级 | 建议 | 价值 |
|--------|------|------|
| 高 | 添加 CSI 实时演示模式 | 验证 CSI 数据采集功能 |
| 中 | 添加 GPIO 回环测试 | 验证硬件 GPIO 完整性 |
| 中 | 添加 I2C 设备扫描 | 检测外设（如 mmWave 传感器） |
| 低 | 添加蓝牙扫描 | 验证 BLE 功能 |
| 低 | 添加 PSRAM 速度测试 | 验证 PSRAM 性能 |

#### 6.3.3 与主固件集成建议

```c
// 建议：添加跳转到主固件的机制
void boot_to_full_firmware(void)
{
    const esp_partition_t *csi_partition = 
        esp_partition_find_first(ESP_PARTITION_TYPE_APP, 
                                 ESP_PARTITION_SUBTYPE_APP_OTA_0, 
                                 NULL);
    if (csi_partition) {
        esp_ota_set_boot_partition(csi_partition);
        esp_restart();
    }
}
```

### 6.4 测试建议

| 测试场景 | 验证点 | 预期输出 |
|----------|--------|----------|
| 标准启动 | 所有探测函数执行 | 完整的硬件报告 |
| 无 WiFi 环境 | WiFi 扫描行为 | "APs Found: 0" |
| 最小 Flash (2MB) | Flash 大小报告 | "Flash Size: 2097152 bytes" |
| 带 PSRAM 模块 | PSRAM 检测 | "External PSRAM: Total: 8MB" |
| 高温环境 | 温度传感器 | 温度读数 > 40°C |
| CSI 禁用编译 | CSI 状态报告 | "CSI: DISABLED" |

---

## 7. 附录

### 7.1 参考文档

- [ESP-IDF 编程指南](https://docs.espressif.com/projects/esp-idf/)
- [ESP32-S3 技术参考手册](https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf)
- [WiFi CSI 文档](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-guides/wifi.html#wi-fi-channel-state-information)

### 7.2 相关文件索引

| 文件路径 | 类型 | 关联性 |
|----------|------|--------|
| `firmware/esp32-csi-node/main/main.c` | 代码 | 生产固件主程序 |
| `firmware/esp32-csi-node/main/csi_collector.c` | 代码 | CSI 采集实现 |
| `firmware/esp32-csi-node/sdkconfig.defaults` | 配置 | 生产固件配置 |

---

*文档生成时间: 2026-04-05*  
*研究执行器: kimi (k2p5)*
