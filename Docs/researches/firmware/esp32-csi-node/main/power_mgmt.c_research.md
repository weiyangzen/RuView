# power_mgmt.c 研究文档

## 场景与职责

`power_mgmt.c` 实现 ESP32-S3 CSI Node 的电源管理功能，针对电池供电部署优化：

- **WiFi 省电模式**: 使用 ESP-IDF 调制解调器睡眠 (Modem Sleep)
- **自动轻睡眠**: 在无任务运行时自动进入轻睡眠状态
- **占空比控制**: 通过配置控制设备活跃时间比例
- **统计追踪**: 记录活跃时间、睡眠时间和唤醒次数

## 功能点目的

### 1. WiFi 调制解调器睡眠
```c
esp_wifi_set_ps(WIFI_PS_MIN_MODEM);
```
- 在 WiFi 空闲时关闭射频电路
- 保持 WiFi 关联，不丢失连接
- 适合 CSI 间歇性采集场景

### 2. 自动轻睡眠 (CONFIG_PM_ENABLE)
```c
esp_pm_config_t pm_config = {
    .max_freq_mhz = 240,
    .min_freq_mhz = 80,
    .light_sleep_enable = true,
};
esp_pm_configure(&pm_config);
```
- 无任务就绪时自动进入轻睡眠
- CPU 频率在 80-240MHz 间动态调整
- 比深度睡眠响应更快，但功耗较高

### 3. 占空比控制
- `duty_cycle_pct = 100`: 始终活跃（禁用电源管理）
- `duty_cycle_pct = 50`: 活跃 50% 时间
- 最小限制：10%（防止过度睡眠导致连接丢失）

### 4. 统计追踪
```c
void power_mgmt_stats(uint32_t *active_ms, 
                      uint32_t *sleep_ms, 
                      uint32_t *wake_count);
```
- 追踪总活跃时间
- 追踪总睡眠时间
- 追踪唤醒事件次数

## 具体技术实现

### 关键流程

```
power_mgmt_init(duty_cycle_pct)
├── duty_cycle_pct >= 100
│   └── 记录日志，返回 ESP_OK（禁用 PM）
├── duty_cycle_pct < 10
│   └── 钳制为 10%，记录警告
├── esp_wifi_set_ps(WIFI_PS_MIN_MODEM)
│   └── 失败 → 记录警告，返回错误
└── #if CONFIG_PM_ENABLE
    ├── 配置 PM：max=240MHz, min=80MHz, light_sleep=true
    ├── esp_pm_configure()
    │   └── 失败 → 记录警告，返回错误
    └── 初始化统计：s_last_wake, s_wake_count
```

### 关键代码片段

**初始化函数**:
```c
esp_err_t power_mgmt_init(uint8_t duty_cycle_pct)
{
    if (duty_cycle_pct >= 100) {
        ESP_LOGI(TAG, "Power management disabled (duty_cycle=100%%)");
        return ESP_OK;
    }

    if (duty_cycle_pct < 10) {
        duty_cycle_pct = 10;
        ESP_LOGW(TAG, "Duty cycle clamped to 10%% minimum");
    }

    ESP_LOGI(TAG, "Initializing power management (duty_cycle=%u%%)", 
             duty_cycle_pct);

    /* 启用 WiFi 调制解调器睡眠 */
    esp_err_t err = esp_wifi_set_ps(WIFI_PS_MIN_MODEM);
    if (err != ESP_OK) {
        ESP_LOGW(TAG, "WiFi power save failed: %s", esp_err_to_name(err));
        return err;
    }

#if CONFIG_PM_ENABLE
    /* 配置自动轻睡眠 */
    esp_pm_config_t pm_config = {
        .max_freq_mhz = 240,
        .min_freq_mhz = 80,
        .light_sleep_enable = true,
    };

    err = esp_pm_configure(&pm_config);
    if (err != ESP_OK) {
        ESP_LOGW(TAG, "PM configure failed: %s", esp_err_to_name(err));
        return err;
    }

    ESP_LOGI(TAG, "Light sleep enabled: max=%dMHz, min=%dMHz",
             pm_config.max_freq_mhz, pm_config.min_freq_mhz);
#else
    ESP_LOGW(TAG, "CONFIG_PM_ENABLE not set — light sleep unavailable");
#endif

    s_last_wake = esp_timer_get_time();
    s_wake_count = 1;

    return ESP_OK;
}
```

**统计获取**:
```c
void power_mgmt_stats(uint32_t *active_ms, 
                      uint32_t *sleep_ms, 
                      uint32_t *wake_count)
{
    if (active_ms)  *active_ms  = s_active_ms;
    if (sleep_ms)   *sleep_ms   = s_sleep_ms;
    if (wake_count) *wake_count = s_wake_count;
}
```

### 关键数据结构

```c
/* 统计变量 */
static uint32_t s_active_ms  = 0;   // 总活跃时间 (ms)
static uint32_t s_sleep_ms   = 0;   // 总睡眠时间 (ms)
static uint32_t s_wake_count = 0;   // 唤醒次数
static int64_t  s_last_wake  = 0;   // 上次唤醒时间戳
```

### 配置常量

| 常量 | 值 | 说明 |
|------|-----|------|
| `duty_cycle_pct` | 10-100 | 用户配置的占空比 |
| `max_freq_mhz` | 240 | 最大 CPU 频率 |
| `min_freq_mhz` | 80 | 最小 CPU 频率 |

## 关键代码路径与文件引用

### 核心调用链

```
main.c:279
└── power_mgmt_init(g_nvs_config.power_duty)
    ├── power_mgmt.c:25 检查 duty_cycle >= 100
    ├── power_mgmt.c:32 钳制最小值 10%
    ├── power_mgmt.c:40 esp_wifi_set_ps(WIFI_PS_MIN_MODEM)
    ├── power_mgmt.c:49-54 配置 PM（如果 CONFIG_PM_ENABLE）
    │   ├── esp_pm_configure()
    │   └── 记录频率配置
    └── power_mgmt.c:69 初始化统计
```

### 文件依赖关系

```
power_mgmt.c
├── power_mgmt.h       # 自身头文件
├── esp_log.h          # 日志
├── esp_pm.h           # 电源管理 API
├── esp_wifi.h         # WiFi 省电 API
├── esp_sleep.h        # 睡眠 API（预留）
└── esp_timer.h        # 时间戳
```

### 被调用方

```
main.c
└── power_mgmt_init(g_nvs_config.power_duty)  # 初始化

其他模块可能:
└── power_mgmt_stats(&active, &sleep, &wakes) # 获取统计
```

## 依赖与外部交互

### ESP-IDF 依赖

| 组件 | 用途 |
|------|------|
| `esp_pm.h` | 电源管理配置 |
| `esp_wifi.h` | WiFi 省电模式 |
| `esp_sleep.h` | 睡眠 API（当前未使用） |
| `esp_timer.h` | 时间戳 |

### 内部模块交互

| 模块 | 交互方式 |
|------|----------|
| `main.c` | 调用初始化，传递 `power_duty` 配置 |
| `nvs_config.c` | 提供 `power_duty` 配置值 |

### 配置交互

| Kconfig/配置 | 用途 |
|--------------|------|
| `CONFIG_PM_ENABLE` | 启用轻睡眠支持 |
| `g_nvs_config.power_duty` | 活跃占空比 (10-100%) |

## 风险、边界与改进建议

### 已知风险

1. **轻睡眠未完全实现**
   - 当前仅启用 WiFi 调制解调器睡眠
   - 轻睡眠统计追踪不完整（`s_active_ms` 等未更新）
   - 建议：完成统计实现或移除未使用代码

2. **占空比控制未实现**
   - `duty_cycle_pct` 参数仅用于日志记录
   - 实际没有根据占空比控制活跃/睡眠
   - 建议：实现基于定时器的占空比切换

3. **深度睡眠缺失**
   - 当前仅支持轻睡眠，功耗优化有限
   - 建议：添加深度睡眠模式，定期唤醒采集 CSI

4. **WiFi 连接稳定性**
   - 过度睡眠可能导致 WiFi 断开
   - 建议：添加连接质量监控，动态调整睡眠策略

### 边界条件

| 场景 | 处理 |
|------|------|
| `duty_cycle_pct >= 100` | 禁用电源管理，返回 OK |
| `duty_cycle_pct < 10` | 钳制为 10%，记录警告 |
| WiFi 省电设置失败 | 记录警告，返回错误 |
| `CONFIG_PM_ENABLE` 未设置 | 记录警告，继续运行 |
| PM 配置失败 | 记录警告，返回错误 |
| `stats()` 参数为 NULL | 安全处理，跳过该字段 |

### 改进建议

1. **实现真正的占空比控制**
   ```c
   // 基于定时器的活跃/睡眠切换
   static void power_mgmt_duty_cycle_task(void* arg)
   {
       while (1) {
           // 活跃期
           esp_pm_lock_acquire(s_active_lock);
           vTaskDelay(pdMS_TO_TICKS(active_ms));
           
           // 睡眠期
           esp_pm_lock_release(s_active_lock);
           vTaskDelay(pdMS_TO_TICKS(sleep_ms));
       }
   }
   ```

2. **深度睡眠支持**
   ```c
   esp_err_t power_mgmt_enter_deep_sleep(uint32_t sleep_ms);
   // 使用 esp_timer 唤醒
   // 保留 CSI 采集状态
   ```

3. **自适应电源管理**
   ```c
   // 根据活动检测动态调整
   if (presence_detected) {
       power_mgmt_set_duty_cycle(100);  // 全速
   } else {
       power_mgmt_set_duty_cycle(10);   // 省电
   }
   ```

4. **电池电量监控**
   ```c
   // 集成 ADC 读取电池电压
   float power_mgmt_get_battery_voltage(void);
   uint8_t power_mgmt_get_battery_percent(void);
   ```

5. **统计完善**
   ```c
   // 实际追踪活跃/睡眠时间
   void IRAM_ATTR power_mgmt_track_wake(void);
   void IRAM_ATTR power_mgmt_track_sleep(void);
   ```

6. **HTTP 端点暴露**
   ```c
   // 在 OTA 服务器添加状态端点
   GET /power/status
   {"duty_cycle":50,"active_ms":12345,"sleep_ms":67890}
   ```
