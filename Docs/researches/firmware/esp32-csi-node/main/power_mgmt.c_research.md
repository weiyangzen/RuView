# power_mgmt.c 深度研究文档

## 1. 场景与职责

`power_mgmt.c` 实现 ESP32-S3 CSI Node 的电源管理功能，针对电池供电部署场景优化功耗。核心职责：

- **WiFi 节能**：启用 Modem Sleep 模式降低射频功耗
- **自动轻睡眠**：CPU 空闲时自动进入 Light Sleep
- **占空比控制**：根据配置调整活跃/休眠时间比例

### 适用场景
| 场景 | 功耗模式 | 典型应用 |
|------|----------|----------|
| 市电供电 | duty_cycle=100% | 固定安装 |
| 电池供电 | duty_cycle=50% | 临时部署 |
| 太阳能 | duty_cycle 动态 | 户外监测 |

## 2. 功能点目的

### 2.1 WiFi 节能模式

```c
esp_wifi_set_ps(WIFI_PS_MIN_MODEM);
```

**Modem Sleep 行为**：
- DTIM 间隔期间关闭射频电路
- 保持 WiFi 连接不断开
- 自动在数据包到达前唤醒
- 典型功耗降低：30-50%

### 2.2 自动轻睡眠

```c
esp_pm_config_t pm_config = {
    .max_freq_mhz = 240,       // 最高 240MHz
    .min_freq_mhz = 80,        // 最低 80MHz
    .light_sleep_enable = true // 启用轻睡眠
};
esp_pm_configure(&pm_config);
```

**轻睡眠特性**：
- 自动进入：无任务就绪时
- 快速唤醒：~100μs 延迟
- 保持状态：RAM 内容保留
- 外设暂停：大部分外设时钟停止

### 2.3 占空比控制

```c
esp_err_t power_mgmt_init(uint8_t duty_cycle_pct);
```

| 参数值 | 行为 |
|--------|------|
| 100 | 禁用电源管理，全速运行 |
| 90-99 | 启用节能，高可用性 |
| 50-89 | 平衡功耗与性能 |
| 10-49 | 最大节能，延长电池寿命 |
| <10 | 自动钳制到 10% |

## 3. 具体技术实现

### 3.1 初始化流程

```c
power_mgmt_init(duty_cycle_pct)
├── 边界检查
│   ├── >= 100: 禁用电源管理，直接返回 ESP_OK
│   └── < 10: 钳制到 10%，记录警告
├── 启用 WiFi Modem Sleep
│   └── esp_wifi_set_ps(WIFI_PS_MIN_MODEM)
└── 配置自动轻睡眠（CONFIG_PM_ENABLE）
    ├── 设置频率范围 80-240MHz
    ├── 启用 light_sleep
    └── esp_pm_configure()
```

### 3.2 统计追踪

```c
static uint32_t s_active_ms  = 0;   // 活跃时间累计
static uint32_t s_sleep_ms   = 0;   // 睡眠时间累计
static uint32_t s_wake_count = 0;   // 唤醒次数
static int64_t  s_last_wake  = 0;   // 上次唤醒时间戳
```

**统计更新时机**：
- 初始化时：`s_last_wake = esp_timer_get_time()`
- 每次唤醒：计算睡眠时长，更新 `s_sleep_ms`
- 每次进入睡眠：计算活跃时长，更新 `s_active_ms`

**注意**：当前实现仅初始化统计变量，实际更新需配合 PM 钩子（未实现）

### 3.3 条件编译处理

```c
#if CONFIG_PM_ENABLE
    // 启用轻睡眠配置
#else
    ESP_LOGW(TAG, "CONFIG_PM_ENABLE not set — light sleep unavailable");
#endif
```

**menuconfig 路径**：
```
Component config → Power Management → Support for power management
```

## 4. 关键代码路径与文件引用

### 4.1 核心函数

| 函数 | 行号 | 功能 |
|------|------|------|
| `power_mgmt_init()` | 25 | 初始化电源管理 |
| `power_mgmt_stats()` | 76 | 获取功耗统计 |

### 4.2 文件依赖

```
power_mgmt.c
├── power_mgmt.h       # 公共 API 声明
├── esp_log.h          # 日志输出
├── esp_pm.h           # 电源管理 API
├── esp_wifi.h         # WiFi 节能 API
├── esp_sleep.h        # 睡眠模式（预留）
└── esp_timer.h        # 时间戳获取
```

### 4.3 主程序集成

```c
// main.c:279
power_mgmt_init(g_nvs_config.power_duty);

// NVS 配置默认值（nvs_config.c:77-81）
#ifdef CONFIG_EDGE_POWER_DUTY
    cfg->power_duty = (uint8_t)CONFIG_EDGE_POWER_DUTY;
#else
    cfg->power_duty = 100;  // 默认全速
#endif
```

## 5. 依赖与外部交互

### 5.1 ESP-IDF 组件

| 组件 | 用途 |
|------|------|
| `esp_pm` | 电源管理配置 |
| `esp_wifi` | WiFi 节能模式 |
| `esp_timer` | 时间戳获取 |

### 5.2 配置依赖

**Kconfig 选项**：
```c
CONFIG_PM_ENABLE                    // 启用电源管理支持
CONFIG_EDGE_POWER_DUTY              // 默认占空比（0-100）
```

**NVS 覆盖**：
```bash
idf.py -p /dev/ttyUSB0 nvs_set power_duty u8 -v 50
```

### 5.3 与其他模块协作

```
┌─────────────────────────────────────────────────────────────┐
│                    电源管理架构                              │
├─────────────────────────────────────────────────────────────┤
│  power_mgmt_init()                                          │
│       ↓                                                     │
│  ┌──────────────┐    ┌──────────────┐                      │
│  │ WiFi Modem   │    │ CPU Light    │                      │
│  │ Sleep        │    │ Sleep        │                      │
│  │ (自动)       │    │ (自动)       │                      │
│  └──────────────┘    └──────────────┘                      │
│       ↓                     ↓                              │
│  射频间歇关闭          CPU 频率调节                         │
│       ↓                     ↓                              │
│  降低 TX/RX 功耗       降低动态功耗                         │
└─────────────────────────────────────────────────────────────┘
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 等级 | 描述 |
|------|------|------|
| CSI 数据丢失 | 中 | Modem Sleep 期间可能错过 CSI 帧 |
| 延迟增加 | 中 | 轻睡眠唤醒延迟 ~100μs |
| 功能不完整 | 高 | 占空比控制未实际实现，仅启用节能 |
| 统计不准确 | 中 | `power_mgmt_stats()` 返回零值 |
| 编译依赖 | 低 | 需要 CONFIG_PM_ENABLE |

### 6.2 边界条件

- **最小占空比**：10%（自动钳制）
- **频率范围**：80-240MHz（ESP32-S3 支持）
- **唤醒延迟**：~100μs（轻睡眠）
- **WiFi 保持**：Modem Sleep 下连接保持

### 6.3 改进建议

1. **真正的占空比控制**：
   ```c
   // 当前：仅启用节能，无占空比调度
   // 建议：实现周期性活跃/休眠
   
   static void power_mgmt_task(void *arg) {
       while (1) {
           // 活跃期
           csi_collector_resume();
           vTaskDelay(pdMS_TO_TICKS(active_ms));
           
           // 休眠期
           csi_collector_pause();
           esp_light_sleep_start();
       }
   }
   ```

2. **统计实现**：
   ```c
   // 建议：使用 PM 钩子更新统计
   #ifdef CONFIG_PM_ENABLE
   static void pm_sleep_hook(void) {
       int64_t now = esp_timer_get_time();
       s_active_ms += (now - s_last_wake) / 1000;
   }
   
   static void pm_wakeup_hook(void) {
       s_last_wake = esp_timer_get_time();
       s_wake_count++;
   }
   #endif
   ```

3. **深度睡眠支持**：
   ```c
   // 建议：添加深度睡眠模式（更长休眠）
   esp_err_t power_mgmt_deep_sleep(uint32_t sleep_ms);
   // 唤醒源：定时器、GPIO、WiFi 信标
   ```

4. **自适应功耗**：
   ```c
   // 建议：根据活动检测动态调整
   typedef enum {
       PM_MODE_AGGRESSIVE,   // 无活动时深度睡眠
       PM_MODE_BALANCED,     // 轻睡眠
       PM_MODE_PERFORMANCE,  // 仅 Modem Sleep
   } pm_mode_t;
   
   void power_mgmt_set_mode(pm_mode_t mode);
   ```

5. **电池监测**：
   ```c
   // 建议：集成 ADC 电池电压监测
   typedef struct {
       float voltage;
       uint8_t percentage;
       uint32_t estimated_minutes;
   } battery_status_t;
   
   esp_err_t power_mgmt_get_battery(battery_status_t *status);
   ```

6. **温度管理**：
   ```c
   // 建议：过热时降频
   #define PM_TEMP_THRESHOLD 80  // °C
   void power_mgmt_thermal_throttle(void);
   ```

7. **外设电源门控**：
   ```c
   // 建议：未使用外设断电
   void power_mgmt_disable_peripheral(pm_peripheral_t periph);
   // 如：未连接 mmWave 时关闭 UART
   ```

### 6.4 测试建议

- **功耗测量**：使用电流表验证各模式实际功耗
- **功能测试**：验证节能模式下 CSI 数据完整性
- **长时间测试**：验证电池寿命估算准确性
- **恢复测试**：验证从深度睡眠正确恢复
