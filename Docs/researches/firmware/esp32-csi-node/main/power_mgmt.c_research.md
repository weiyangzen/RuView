# power_mgmt.c 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/power_mgmt.c`
- **大小**: 2,440 bytes
- **所属模块**: ESP32-S3 CSI Node - 电源管理
- **架构标准**: 无特定 ADR

---

## 1. 场景与职责

### 1.1 核心定位
`power_mgmt.c` 实现了**轻量级电源管理策略**，通过 WiFi 调制解调器睡眠和自动轻度睡眠（Light Sleep）降低电池供电设备的功耗，同时保持 CSI 采集的基本功能。

### 1.2 运行场景

| 场景 | 描述 |
|------|------|
| **电池供电** | 便携式设备，需要延长续航 |
| **太阳能供电** | 间歇性电源，需要低功耗 |
| **持续供电** | duty_cycle=100%，禁用电源管理 |
| **间歇采集** | 低 duty cycle，大部分时间在睡眠 |

### 1.3 关键职责

1. **WiFi 调制解调器睡眠**: 在空闲时关闭 RF 电路
2. **自动轻度睡眠**: CPU 空闲时进入低功耗模式
3. **Duty Cycle 控制**: 可配置的活跃/睡眠比例
4. **统计信息**: 记录活跃时间和睡眠次数

---

## 2. 功能点目的

### 2.1 功耗模式

| 模式 | CPU | WiFi | 功耗 | 适用场景 |
|------|-----|------|------|----------|
| 活跃 | 240MHz | 全开 | ~100mA | CSI 采集和传输 |
| Modem Sleep | 240MHz | RF 关闭 | ~20mA | WiFi 关联保持 |
| Light Sleep | 80MHz | RF 关闭 | ~2mA | 空闲等待 |
| Deep Sleep | 关闭 | 关闭 | ~10μA | 长时间离线（未实现）|

### 2.2 Duty Cycle 控制

```c
esp_err_t power_mgmt_init(uint8_t duty_cycle_pct);
```

**参数**:
- `duty_cycle_pct = 100`: 始终活跃，禁用电源管理
- `duty_cycle_pct = 50`: 活跃 50%，睡眠 50%
- `duty_cycle_pct < 10`: 自动提升到 10%（最小值）

**实现策略**:
- 使用 ESP-IDF 自动轻度睡眠（`CONFIG_PM_ENABLE`）
- WiFi 调制解调器睡眠（`WIFI_PS_MIN_MODEM`）
- 依赖 FreeRTOS 空闲钩子自动进入睡眠

### 2.3 统计信息

```c
void power_mgmt_stats(uint32_t *active_ms, uint32_t *sleep_ms, uint32_t *wake_count);
```

**用途**:
- 监控实际 duty cycle
- 调试功耗问题
- 电池寿命估算

---

## 3. 具体技术实现

### 3.1 核心实现

```c
esp_err_t power_mgmt_init(uint8_t duty_cycle_pct)
{
    // 100% duty cycle -> 禁用电源管理
    if (duty_cycle_pct >= 100) {
        ESP_LOGI(TAG, "Power management disabled (duty_cycle=100%%)");
        return ESP_OK;
    }
    
    // 最小 10% 限制
    if (duty_cycle_pct < 10) {
        duty_cycle_pct = 10;
        ESP_LOGW(TAG, "Duty cycle clamped to 10%% minimum");
    }
    
    // WiFi 调制解调器睡眠
    esp_err_t err = esp_wifi_set_ps(WIFI_PS_MIN_MODEM);
    
    // 自动轻度睡眠配置
    #if CONFIG_PM_ENABLE
    esp_pm_config_t pm_config = {
        .max_freq_mhz = 240,      // 活跃时 240MHz
        .min_freq_mhz = 80,       // 睡眠时 80MHz
        .light_sleep_enable = true,
    };
    esp_pm_configure(&pm_config);
    #endif
    
    // 初始化统计
    s_last_wake = esp_timer_get_time();
    s_wake_count = 1;
}
```

### 3.2 统计实现

```c
static uint32_t s_active_ms  = 0;   // 总活跃时间
static uint32_t s_sleep_ms   = 0;   // 总睡眠时间
static uint32_t s_wake_count = 0;   // 唤醒次数
static int64_t  s_last_wake  = 0;   // 上次唤醒时间

void power_mgmt_stats(uint32_t *active_ms, uint32_t *sleep_ms, uint32_t *wake_count)
{
    if (active_ms)  *active_ms  = s_active_ms;
    if (sleep_ms)   *sleep_ms   = s_sleep_ms;
    if (wake_count) *wake_count = s_wake_count;
}
```

**注意**: 当前实现统计更新不完整，需要配合唤醒回调

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
power_mgmt.c
├── 头文件包含 (L10-16)
├── 静态变量 (L18-23)
│   ├── s_active_ms
│   ├── s_sleep_ms
│   ├── s_wake_count
│   └── s_last_wake
├── power_mgmt_init() (L25-74)
└── power_mgmt_stats() (L76-81)
```

### 4.2 调用链

```
main.c: power_mgmt_init(g_nvs_config.power_duty)
├── duty_cycle >= 100? -> 禁用
├── duty_cycle < 10? -> 提升到 10
├── esp_wifi_set_ps(WIFI_PS_MIN_MODEM)
├── #if CONFIG_PM_ENABLE
│   └── esp_pm_configure(&pm_config)
└── 初始化统计
```

### 4.3 依赖关系

```
power_mgmt.c
├── 依赖的头文件
│   ├── "power_mgmt.h"
│   ├── "esp_log.h"
│   ├── "esp_pm.h"          // 电源管理
│   ├── "esp_wifi.h"        // WiFi 睡眠
│   ├── "esp_sleep.h"       // 睡眠 API
│   └── "esp_timer.h"       // 时间戳
├── 被依赖的模块
│   └── main.c              (初始化调用)
```

---

## 5. 依赖与外部交互

### 5.1 ESP-IDF 组件

| 组件 | 用途 | 关键 API |
|------|------|----------|
| `esp_pm` | 电源管理 | `esp_pm_configure()` |
| `esp_wifi` | WiFi 睡眠 | `esp_wifi_set_ps()` |
| `esp_timer` | 时间戳 | `esp_timer_get_time()` |

### 5.2 配置依赖

```c
// sdkconfig 需要启用:
CONFIG_PM_ENABLE=y
CONFIG_FREERTOS_USE_TICKLESS_IDLE=y
```

### 5.3 与边缘处理的交互

```c
// edge_processing.c 中应调用（当前未实现）
// 在睡眠前暂停 CSI 采集
void power_mgmt_prepare_sleep(void);

// 唤醒后恢复
void power_mgmt_resume(void);
```

---

## 6. 风险、边界与改进建议

### 6.1 已知问题

| 问题 | 等级 | 描述 | 影响 |
|------|------|------|------|
| 统计不完整 | 中 | 活跃/睡眠时间未实际更新 | 统计信息无效 |
| 无睡眠协调 | 高 | CSI 采集和睡眠冲突 | 数据丢失 |
| 硬编码频率 | 低 | 240/80MHz 固定 | 不够灵活 |

### 6.2 边界条件

1. **Duty Cycle 范围**
   ```c
   // 输入: 0-255 (uint8_t)
   // 有效: 10-100
   // < 10: 提升到 10
   // >= 100: 禁用
   ```

2. **配置依赖**
   ```c
   // CONFIG_PM_ENABLE 未启用时
   // 仅 WiFi 调制解调器睡眠有效
   // 无自动轻度睡眠
   ```

### 6.3 改进建议

#### 高优先级

1. **完善统计实现**
   ```c
   // 添加唤醒回调
   static void on_wake(void) {
       int64_t now = esp_timer_get_time();
       s_sleep_ms += (now - s_last_sleep) / 1000;
       s_wake_count++;
       s_last_wake = now;
   }
   
   static void on_sleep(void) {
       int64_t now = esp_timer_get_time();
       s_active_ms += (now - s_last_wake) / 1000;
       s_last_sleep = now;
   }
   ```

2. **CSI 协调机制**
   ```c
   // 在睡眠前通知边缘处理
   void power_mgmt_request_sleep(uint32_t duration_ms) {
       edge_processing_pause();  // 暂停 CSI 处理
       esp_sleep_enable_timer_wakeup(duration_ms * 1000);
       esp_light_sleep_start();
       edge_processing_resume();  // 恢复 CSI 处理
   }
   ```

#### 中优先级

3. **动态频率调节**
   ```c
   // 根据负载动态调整 CPU 频率
   typedef enum {
       PM_FREQ_80MHZ,   // 低负载
       PM_FREQ_160MHZ,  // 中负载
       PM_FREQ_240MHZ,  // 高负载
   } pm_freq_t;
   
   void power_mgmt_set_frequency(pm_freq_t freq);
   ```

4. **Deep Sleep 支持**
   ```c
   // 长时间离线场景
   void power_mgmt_enter_deep_sleep(uint32_t duration_sec);
   // 保存状态到 RTC 内存，唤醒后恢复
   ```

#### 低优先级

5. **电池监控集成**
   ```c
   // 根据电池电量调整 duty cycle
   void power_mgmt_set_battery_level(uint8_t percent);
   // < 20%: 强制 duty_cycle = 10
   // < 10%: 进入 deep sleep
   ```

6. **温度管理**
   ```c
   // 过热时降低频率
   void power_mgmt_thermal_throttle(float temperature);
   ```

### 6.4 测试覆盖建议

| 测试场景 | 验证点 |
|----------|--------|
| 100% duty cycle | 电源管理未启用 |
| 50% duty cycle | WiFi 调制解调器睡眠 + 轻度睡眠 |
| < 10% duty cycle | 提升到 10% |
| 无 CONFIG_PM_ENABLE | 仅 WiFi 睡眠有效 |
| 长时间运行 | 统计信息准确 |

---

## 7. 功耗优化策略

### 7.1 当前实现功耗估算

| 场景 | 电流 | 说明 |
|------|------|------|
| 活跃 (100%) | ~100mA | CSI 采集 + WiFi 传输 |
| Modem Sleep | ~20mA | CPU 全速，WiFi RF 关闭 |
| Light Sleep | ~2mA | CPU 80MHz，自动睡眠 |

### 7.2 优化建议

```
目标: 50% duty cycle 时平均功耗 < 30mA

策略:
1. 活跃期 (50ms): CSI 采集和传输
2. 睡眠期 (50ms): Light Sleep

预期:
- 活跃: 100mA * 50% = 50mA
- 睡眠: 2mA * 50% = 1mA
- 平均: ~25mA (满足目标)
```

### 7.3 与边缘处理的协同

```c
// 建议的协同模式
void edge_processing_on_frame_complete(void) {
    // 一帧处理完成，可以睡眠
    if (power_mgmt_is_sleep_allowed()) {
        power_mgmt_schedule_sleep(50);  // 睡眠 50ms
    }
}
```
