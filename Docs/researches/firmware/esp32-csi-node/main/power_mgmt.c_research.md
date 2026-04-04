# power_mgmt.c 深度研究文档

## 场景与职责

`power_mgmt.c` 实现了 ESP32-S3 CSI 节点的电源管理功能，专为电池供电部署设计。该模块利用 ESP-IDF 的自动轻度休眠 (Automatic Light Sleep) 和 WiFi 调制解调器休眠 (Modem Sleep) 功能，在保持 WiFi 连接的同时降低功耗。

**核心定位**: 电源管理器 + 休眠协调器 + 功耗优化器

## 功能点目的

### 1. WiFi 调制解调器休眠
- 使用 `WIFI_PS_MIN_MODEM` 模式
- 在 WiFi 空闲期间关闭 RF 电路
- 自动在需要传输时唤醒

### 2. 自动轻度休眠
- 配置 ESP-IDF 电源管理
- 当无任务就绪时自动进入轻度休眠
- 保持 RAM 内容，快速唤醒

### 3. 占空比控制
- 支持 10% - 100% 占空比配置
- 100% 表示始终活跃（禁用电源管理）
- 低于 10% 自动限制为 10%

### 4. 统计监控
- 记录活跃时间、休眠时间、唤醒次数
- 支持运行时查询功耗统计

## 具体技术实现

### 关键流程

**初始化流程**:
```
power_mgmt_init(duty_cycle_pct)
├── duty_cycle >= 100%
│   └── 记录日志，直接返回 ESP_OK（禁用电源管理）
├── duty_cycle < 10%
│   └── 限制为 10%，记录警告
├── 启用 WiFi 调制解调器休眠
│   ├── esp_wifi_set_ps(WIFI_PS_MIN_MODEM)
│   └── 失败记录警告，继续
├── #if CONFIG_PM_ENABLE
│   ├── 配置电源管理
│   │   ├── max_freq_mhz = 240
│   │   ├── min_freq_mhz = 80
│   │   └── light_sleep_enable = true
│   ├── esp_pm_configure(&pm_config)
│   └── 记录电源管理启用状态
├── #else
│   └── 记录警告（CONFIG_PM_ENABLE 未设置）
├── 初始化统计变量
└── 记录初始化完成
```

### 数据结构

**统计变量**:
```c
static uint32_t s_active_ms  = 0;    // 总活跃时间 (ms)
static uint32_t s_sleep_ms   = 0;    // 总休眠时间 (ms)
static uint32_t s_wake_count = 0;    // 唤醒次数
static int64_t  s_last_wake  = 0;    // 上次唤醒时间戳
```

### 电源管理配置

```c
esp_pm_config_t pm_config = {
    .max_freq_mhz = 240,       // 最大 CPU 频率
    .min_freq_mhz = 80,        // 最小 CPU 频率
    .light_sleep_enable = true // 启用轻度休眠
};
```

### WiFi 休眠模式

```c
// 启用最小调制解调器休眠
esp_err_t err = esp_wifi_set_ps(WIFI_PS_MIN_MODEM);
```

可用模式：
- `WIFI_PS_NONE`: 不休眠，最高功耗
- `WIFI_PS_MIN_MODEM`: 最小调制解调器休眠（使用）
- `WIFI_PS_MAX_MODEM`: 最大调制解调器休眠（更长延迟）

### 统计查询

```c
void power_mgmt_stats(uint32_t *active_ms, uint32_t *sleep_ms, uint32_t *wake_count) {
    if (active_ms)  *active_ms  = s_active_ms;
    if (sleep_ms)   *sleep_ms   = s_sleep_ms;
    if (wake_count) *wake_count = s_wake_count;
}
```

## 关键代码路径与文件引用

### 头文件依赖
```c
#include "power_mgmt.h"      // 自身头文件
#include "esp_log.h"         // 日志
#include "esp_pm.h"          // 电源管理 API
#include "esp_wifi.h"        // WiFi 休眠 API
#include "esp_sleep.h"       // 休眠 API（预留）
#include "esp_timer.h"       // 时间戳
```

### 调用关系

**被调用方** (导出 API):
- `power_mgmt_init()` - `main.c:279` 系统初始化调用
- `power_mgmt_stats()` - 可被监控任务调用（预留）

**调用方**:
- 无直接调用其他模块

### 条件编译

```c
#if CONFIG_PM_ENABLE
    // 电源管理代码
#else
    ESP_LOGW(TAG, "CONFIG_PM_ENABLE not set — light sleep unavailable");
#endif
```

需要在 `sdkconfig` 中启用 `CONFIG_PM_ENABLE` 才能使用轻度休眠。

## 依赖与外部交互

### ESP-IDF 依赖
- `esp_pm.h` - `esp_pm_configure()`
- `esp_wifi.h` - `esp_wifi_set_ps()`
- `esp_sleep.h` - 休眠类型定义（预留）
- `esp_timer.h` - `esp_timer_get_time()`

### Kconfig 配置
- `CONFIG_PM_ENABLE` - 启用电源管理组件
- 配置路径: `Component config → Power Management`

### 硬件依赖
- ESP32-S3 的电源管理单元
- WiFi RF 电路的休眠支持

## 风险、边界与改进建议

### 已知风险

1. **CSI 采集影响**
   - 风险: 休眠期间 CSI 采集可能中断或不准确
   - 现状: 调制解调器休眠在 WiFi 活跃时自动唤醒
   - 建议: 测试休眠模式下的 CSI 数据质量

2. **定时器精度**
   - 风险: 轻度休眠唤醒延迟可能影响定时器精度
   - 影响: 信道跳频定时可能抖动

3. **功能不完整**
   - 现状: 占空比参数传入但未实际使用
   - 代码:
     ```c
     // duty_cycle_pct 仅用于日志，未实际实现占空比控制
     ESP_LOGI(TAG, "Initializing power management (duty_cycle=%u%%)", duty_cycle_pct);
     ```

4. **统计未更新**
   - 现状: `s_active_ms`, `s_sleep_ms`, `s_wake_count` 初始化后未更新
   - 建议: 需要实现实际的休眠/唤醒检测

### 边界条件

| 场景 | 处理 |
|------|------|
| duty_cycle >= 100 | 禁用电源管理，直接返回 |
| duty_cycle < 10 | 限制为 10%，记录警告 |
| WiFi 休眠设置失败 | 记录警告，继续初始化 |
| PM 配置失败 | 记录警告，返回错误 |
| CONFIG_PM_ENABLE 未设置 | 记录警告，跳过轻度休眠 |

### 改进建议

1. **实现占空比控制**
   ```c
   // 实现真正的占空比控制
   static void power_mgmt_task(void *arg) {
       while (1) {
           uint32_t active_ms = (s_duty_cycle * s_period_ms) / 100;
           uint32_t sleep_ms = s_period_ms - active_ms;
           
           // 活跃期：启用 CSI 采集
           csi_collector_resume();
           vTaskDelay(pdMS_TO_TICKS(active_ms));
           
           // 休眠期：暂停 CSI 采集
           csi_collector_pause();
           vTaskDelay(pdMS_TO_TICKS(sleep_ms));
       }
   }
   ```

2. **动态电压频率调节 (DVFS)**
   ```c
   // 根据处理负载动态调整 CPU 频率
   esp_err_t power_mgmt_set_cpu_freq(uint32_t freq_mhz);
   ```

3. **深度休眠支持**
   ```c
   // 支持长时间深度休眠，定时唤醒
   esp_err_t power_mgmt_enter_deep_sleep(uint32_t sleep_duration_ms);
   ```

4. **功耗统计增强**
   ```c
   typedef struct {
       uint32_t active_ms;
       uint32_t light_sleep_ms;
       uint32_t deep_sleep_ms;
       float avg_current_ma;      // 平均电流
       float estimated_battery_hours;  // 预估电池寿命
   } power_stats_t;
   
   esp_err_t power_mgmt_get_detailed_stats(power_stats_t *stats);
   ```

5. **自适应电源管理**
   ```c
   // 根据活动检测自动调整占空比
   typedef enum {
       POWER_MODE_ACTIVE,     // 100% 占空比
       POWER_MODE_BALANCED,   // 50% 占空比
       POWER_MODE_SAVER,      // 10% 占空比
   } power_mode_t;
   
   esp_err_t power_mgmt_set_mode(power_mode_t mode);
   
   // 自动切换
   void power_mgmt_auto_adjust(const edge_vitals_pkt_t *vitals) {
       if (vitals->presence_score > 0.5) {
           power_mgmt_set_mode(POWER_MODE_ACTIVE);
       } else {
           power_mgmt_set_mode(POWER_MODE_SAVER);
       }
   }
   ```

6. **电池监控集成**
   ```c
   // 集成 ADC 电池电压检测
   float power_mgmt_get_battery_voltage(void);
   uint8_t power_mgmt_get_battery_percentage(void);
   ```

7. **唤醒源配置**
   ```c
   // 配置多种唤醒源
   typedef enum {
       WAKE_SOURCE_TIMER,     // 定时器
       WAKE_SOURCE_GPIO,      // GPIO 中断
       WAKE_SOURCE_WIFI,      // WiFi 数据包
       WAKE_SOURCE_UART,      // UART 数据
   } wake_source_t;
   
   esp_err_t power_mgmt_configure_wake_source(wake_source_t source, 
                                               uint32_t param);
   ```
