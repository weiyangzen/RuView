# power_mgmt.c 研究报告

## 场景与职责

`power_mgmt.c` 实现 ESP32-S3 CSI Node 的电源管理功能，核心场景包括：

1. **电池供电优化**：降低功耗延长电池寿命
2. **WiFi 调制解调器睡眠**：在保持连接的同时降低射频功耗
3. **自动轻睡眠**：CPU 空闲时自动进入低功耗状态
4. **占空比控制**：根据应用需求调整活跃/睡眠比例
5. **功耗统计**：监控和报告电源使用模式

该模块作为系统的"节能管家"，在保持功能的前提下最小化功耗。

## 功能点目的

### 1. WiFi 调制解调器睡眠 (`WIFI_PS_MIN_MODEM`)
- **目的**：在保持 WiFi 连接的同时关闭射频电路
- **机制**：DTIM 间隔期间关闭调制解调器
- **功耗降低**：约 30-50%（取决于流量模式）
- **兼容性**：与 CSI 采集冲突，需要协调

### 2. 自动轻睡眠 (`CONFIG_PM_ENABLE`)
- **目的**：CPU 空闲时自动进入轻睡眠状态
- **配置**：
  ```c
  esp_pm_config_t pm_config = {
      .max_freq_mhz = 240,      /* 活跃时 240MHz */
      .min_freq_mhz = 80,       /* 空闲时 80MHz */
      .light_sleep_enable = true,
  };
  ```
- **唤醒源**：WiFi 中断、定时器中断、GPIO 中断
- **恢复时间**：约 1-2ms

### 3. 占空比控制
- **参数**：`duty_cycle_pct` (10-100%)
- **100%**：始终活跃，禁用电源管理
- **<100%**：启用轻睡眠和调制解调器睡眠
- **<10%**：钳制到 10% 最小值

### 4. 统计监控
- **活跃时间**：`s_active_ms`
- **睡眠时间**：`s_sleep_ms`
- **唤醒次数**：`s_wake_count`
- **用途**：功耗分析和优化

## 具体技术实现

### 初始化流程

```c
esp_err_t power_mgmt_init(uint8_t duty_cycle_pct)
{
    /* 100% 占空比：禁用电源管理 */
    if (duty_cycle_pct >= 100) {
        ESP_LOGI(TAG, "Power management disabled (duty_cycle=100%%)");
        return ESP_OK;
    }
    
    /* 最小占空比保护 */
    if (duty_cycle_pct < 10) {
        duty_cycle_pct = 10;
        ESP_LOGW(TAG, "Duty cycle clamped to 10%% minimum");
    }
    
    ESP_LOGI(TAG, "Initializing power management (duty_cycle=%u%%)", 
             duty_cycle_pct);
    
    /* 1. 启用 WiFi 调制解调器睡眠 */
    esp_err_t err = esp_wifi_set_ps(WIFI_PS_MIN_MODEM);
    if (err != ESP_OK) {
        ESP_LOGW(TAG, "WiFi power save failed: %s", esp_err_to_name(err));
        return err;
    }
    
    /* 2. 配置自动轻睡眠 */
#if CONFIG_PM_ENABLE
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
    
    /* 3. 初始化统计 */
    s_last_wake = esp_timer_get_time();
    s_wake_count = 1;
    
    return ESP_OK;
}
```

### 统计实现

```c
static uint32_t s_active_ms  = 0;
static uint32_t s_sleep_ms   = 0;
static uint32_t s_wake_count = 0;
static int64_t  s_last_wake  = 0;

void power_mgmt_stats(uint32_t *active_ms, uint32_t *sleep_ms, 
                      uint32_t *wake_count)
{
    if (active_ms)  *active_ms  = s_active_ms;
    if (sleep_ms)   *sleep_ms   = s_sleep_ms;
    if (wake_count) *wake_count = s_wake_count;
}
```

**统计更新机制**（当前实现为简化版）：
- 初始化时记录首次唤醒时间
- 完整实现需要在每次唤醒/睡眠时更新统计

## 关键代码路径与文件引用

### 文件依赖

```
power_mgmt.c
├── power_mgmt.h         /* 公共 API */
├── esp_log.h            /* 日志 */
├── esp_pm.h             /* 电源管理 */
├── esp_wifi.h           /* WiFi 睡眠 */
├── esp_sleep.h          /* 睡眠模式 */
└── esp_timer.h          /* 时间戳 */
```

### 调用关系

**被调用**（由 main.c）：
```c
/* 从 NVS 配置读取占空比 */
power_mgmt_init(g_nvs_config.power_duty);
```

**调用外部**（到 ESP-IDF）：
```c
esp_wifi_set_ps(WIFI_PS_MIN_MODEM);  /* WiFi 调制解调器睡眠 */
esp_pm_configure(&pm_config);        /* 自动轻睡眠配置 */
esp_timer_get_time();                /* 微秒时间戳 */
```

### 模块交互

```
┌─────────────────┐
│   main.c        │
│  (初始化协调)    │
└────────┬────────┘
         │ power_mgmt_init(duty_cycle)
         ↓
┌─────────────────┐
│  power_mgmt.c   │
│  (电源管理)      │
└────────┬────────┘
         │
    ┌────┴────┐
    ↓         ↓
┌───────┐ ┌───────────┐
│esp_wifi│ │  esp_pm   │
│(调制解调器│ │(轻睡眠)   │
│ 睡眠)  │ │           │
└───────┘ └───────────┘
```

## 依赖与外部交互

### ESP-IDF 依赖

| 组件 | 用途 |
|---|---|
| `esp_pm` | 电源管理和自动轻睡眠 |
| `esp_wifi` | WiFi 省电模式配置 |
| `esp_timer` | 高精度时间戳 |

### 配置依赖

| 配置项 | 来源 | 用途 |
|---|---|---|
| `CONFIG_PM_ENABLE` | sdkconfig | 启用轻睡眠支持 |
| `power_duty` | NVS/Kconfig | 占空比百分比 |

### 与其他模块的交互

**与 CSI 采集的协调**（当前未实现）：
- 问题：调制解调器睡眠会中断 CSI 采集
- 建议：在 CSI 采集期间临时禁用睡眠

**与边缘处理的协调**（当前未实现）：
- 问题：轻睡眠可能影响 DSP 任务实时性
- 建议：DSP 任务使用 `ESP_PM_CPU_FREQ_MAX` 锁

## 风险、边界与改进建议

### 已知风险

1. **CSI 采集冲突**
   - 风险：调制解调器睡眠会错过 CSI 帧
   - 现状：未协调，可能导致数据丢失
   - 建议：CSI 采集期间临时禁用调制解调器睡眠

2. **实时性影响**
   - 风险：轻睡眠唤醒延迟影响 DSP 任务
   - 现状：未使用频率锁保护关键任务
   - 建议：DSP 任务使用 `esp_pm_acquire_lock()`

3. **统计不完整**
   - 风险：当前统计仅在初始化时设置
   - 现状：未实现运行时统计更新
   - 建议：添加睡眠/唤醒钩子更新统计

4. **编译时依赖**
   - 风险：`CONFIG_PM_ENABLE` 未设置时轻睡眠不可用
   - 现状：仅记录警告，功能降级
   - 建议：默认启用 CONFIG_PM_ENABLE

### 边界条件

| 边界 | 处理 |
|---|---|
| duty_cycle >= 100 | 禁用电源管理，返回 ESP_OK |
| duty_cycle < 10 | 钳制到 10%，记录警告 |
| WiFi 睡眠失败 | 记录警告，返回错误 |
| PM 配置失败 | 记录警告，返回错误 |
| CONFIG_PM_ENABLE 未设置 | 记录警告，仅启用 WiFi 睡眠 |

### 改进建议

1. **CSI 感知电源管理**
   ```c
   /* 在 CSI 采集期间临时禁用睡眠 */
   void power_mgmt_suspend_sleep(void);
   void power_mgmt_resume_sleep(void);
   
   /* CSI 回调中使用 */
   void wifi_csi_cb(...) {
       power_mgmt_suspend_sleep();
       /* 处理 CSI */
       power_mgmt_resume_sleep();
   }
   ```

2. **DSP 任务保护**
   ```c
   /* DSP 任务入口 */
   void dsp_task(void *arg) {
       esp_pm_lock_handle_t pm_lock;
       esp_pm_lock_create(ESP_PM_CPU_FREQ_MAX, 0, "dsp", &pm_lock);
       
       while (1) {
           esp_pm_lock_acquire(pm_lock);  /* 确保最高频率 */
           process_csi_frame();
           esp_pm_lock_release(pm_lock);
       }
   }
   ```

3. **完整统计实现**
   ```c
   /* 使用 ESP-IDF 电源管理钩子 */
   static void pm_sleep_hook(void) {
       int64_t now = esp_timer_get_time();
       s_active_ms += (now - s_last_wake) / 1000;
       s_last_sleep = now;
   }
   
   static void pm_wake_hook(void) {
       int64_t now = esp_timer_get_time();
       s_sleep_ms += (now - s_last_sleep) / 1000;
       s_wake_count++;
       s_last_wake = now;
   }
   ```

4. **自适应占空比**
   ```c
   /* 根据活动水平动态调整占空比 */
   void power_mgmt_adaptive_duty(uint32_t activity_level);
   
   /* 高活动水平：增加占空比 */
   /* 低活动水平：降低占空比 */
   ```

5. **深度睡眠支持**
   ```c
   /* 长时间无活动时进入深度睡眠 */
   esp_err_t power_mgmt_enter_deep_sleep(uint32_t sleep_duration_ms);
   
   /* 配置唤醒源 */
   void power_mgmt_set_wake_source(wake_source_t source);
   ```

6. **功耗估算**
   ```c
   /* 基于统计估算平均功耗 */
   float power_mgmt_estimate_consumption(void);
   
   /* 返回 mAh/天 或类似单位 */
   ```

### 测试建议

1. **功耗测量**：使用电流表验证实际功耗降低
2. **功能测试**：验证电源管理下 CSI 采集正常
3. **稳定性测试**：长时间运行验证无死锁
4. **恢复测试**：验证从睡眠状态正确恢复
5. **边界测试**：测试占空比边界值

### 代码质量建议

1. **完善统计**：实现完整的活跃/睡眠统计
2. **错误处理**：更详细的错误码和恢复建议
3. **文档**：添加功耗优化最佳实践指南
4. **配置验证**：验证占空比与功能需求的匹配
