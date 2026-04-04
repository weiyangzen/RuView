# power_mgmt.c 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/power_mgmt.c`
- **大小**: 2,440 bytes
- **功能**: 电池供电 CSI 节点的电源管理

---

## 一、场景与职责

### 1.1 定位
`power_mgmt.c` 实现 ESP32-S3 CSI 节点的电源管理功能，通过 WiFi 调制解调器睡眠和自动轻睡眠降低功耗，适用于电池供电部署。

### 1.2 核心职责
1. **WiFi 省电模式**: 配置调制解调器睡眠
2. **自动轻睡眠**: 利用 ESP-IDF 电源管理
3. **占空比控制**: 支持 10%-100% 活动周期
4. **统计收集**: 记录活动时间、睡眠时间和唤醒次数

### 1.3 运行场景
| 场景 | 占空比 | 说明 |
|------|--------|------|
| 市电供电 | 100% | 禁用电源管理 |
| 电池常规 | 50% | 平衡功耗与性能 |
| 电池节能 | 10% | 最大化续航 |
| 太阳能 | 动态 | 根据电量调整 |

---

## 二、功能点目的

### 2.1 电源管理初始化
```c
esp_err_t power_mgmt_init(uint8_t duty_cycle_pct)
```

**参数**:
- `duty_cycle_pct`: 活动占空比百分比 (10-100)

**处理逻辑**:
```c
if (duty_cycle_pct >= 100) {
    // 禁用电源管理
    return ESP_OK;
}

if (duty_cycle_pct < 10) {
    duty_cycle_pct = 10;  // 最低 10%
    ESP_LOGW(TAG, "Duty cycle clamped to 10%% minimum");
}

// 启用 WiFi 调制解调器睡眠
esp_wifi_set_ps(WIFI_PS_MIN_MODEM);

// 配置自动轻睡眠
esp_pm_configure(&pm_config);
```

### 2.2 WiFi 省电模式
```c
// 行 40-45
esp_err_t err = esp_wifi_set_ps(WIFI_PS_MIN_MODEM);
```

**模式说明**:
- `WIFI_PS_NONE`: 无省电，始终活动
- `WIFI_PS_MIN_MODEM`: 最小调制解调器睡眠，DTIM 前唤醒
- `WIFI_PS_MAX_MODEM`: 最大调制解调器睡眠，更多睡眠

**选择理由**:
- `MIN_MODEM` 在功耗和响应性之间平衡
- 保持 WiFi 关联，支持 CSI 采集突发

### 2.3 自动轻睡眠
```c
// 行 49-67
#if CONFIG_PM_ENABLE
esp_pm_config_t pm_config = {
    .max_freq_mhz = 240,       // 最高 240MHz
    .min_freq_mhz = 80,        // 最低 80MHz
    .light_sleep_enable = true,// 启用轻睡眠
};

esp_pm_configure(&pm_config);
#endif
```

**轻睡眠特性**:
- CPU 暂停，外设保持状态
- WiFi 保持关联
- 自动在进入空闲时触发
- 唤醒延迟 < 1ms

### 2.4 统计收集
```c
// 行 20-23
static uint32_t s_active_ms  = 0;    // 活动时间
static uint32_t s_sleep_ms   = 0;    // 睡眠时间
static uint32_t s_wake_count = 0;    // 唤醒次数
static int64_t  s_last_wake  = 0;    // 上次唤醒时间
```

**用途**:
- 功耗分析
- 电池寿命估算
- 调试睡眠问题

---

## 三、具体技术实现

### 3.1 配置常量
```c
// 无显式常量，依赖 Kconfig
// CONFIG_PM_ENABLE - 启用电源管理支持
```

### 3.2 统计更新逻辑
```c
// 行 69-70: 初始化时记录
s_last_wake = esp_timer_get_time();
s_wake_count = 1;
```

**完整统计实现需要**:
```c
// 建议在每次唤醒/睡眠时更新
void power_mgmt_record_sleep(int64_t sleep_start_us) {
    int64_t now = esp_timer_get_time();
    s_sleep_ms += (now - sleep_start_us) / 1000;
    s_wake_count++;
    s_last_wake = now;
}

void power_mgmt_record_active(int64_t active_start_us) {
    int64_t now = esp_timer_get_time();
    s_active_ms += (now - active_start_us) / 1000;
}
```

### 3.3 统计查询
```c
// 行 76-81
void power_mgmt_stats(uint32_t *active_ms, uint32_t *sleep_ms, uint32_t *wake_count)
{
    if (active_ms)  *active_ms  = s_active_ms;
    if (sleep_ms)   *sleep_ms   = s_sleep_ms;
    if (wake_count) *wake_count = s_wake_count;
}
```

---

## 四、关键代码路径与文件引用

### 4.1 文件依赖
```
power_mgmt.c
├── power_mgmt.h       // 公共接口
├── esp_log.h          // 日志
├── esp_pm.h           // 电源管理 API
├── esp_wifi.h         // WiFi 省电设置
├── esp_sleep.h        // 睡眠 API
└── esp_timer.h        // 时间戳
```

### 4.2 调用链
```
main.c
└── power_mgmt_init(g_nvs_config.power_duty)
    ├── [duty_cycle >= 100] 禁用并返回
    ├── [duty_cycle < 10] 限制到 10
    ├── esp_wifi_set_ps(WIFI_PS_MIN_MODEM)
    └── [CONFIG_PM_ENABLE] esp_pm_configure()
```

### 4.3 与 NVS 配置的关联
```c
// nvs_config.h
uint8_t power_duty;  // 10-100%

// main.c 行 279
power_mgmt_init(g_nvs_config.power_duty);
```

---

## 五、依赖与外部交互

### 5.1 ESP-IDF 组件
| 组件 | 用途 |
|------|------|
| `esp_pm` | 电源管理配置 |
| `esp_wifi` | WiFi 省电模式 |
| `esp_timer` | 时间戳获取 |

### 5.2 Kconfig 依赖
```
CONFIG_PM_ENABLE=y  # 启用电源管理
```

### 5.3 外部系统交互
```
┌─────────────────┐
│  Battery / PSU  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  power_mgmt.c   │
│  (duty cycle)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ESP32-S3 PM    │
│  (light sleep)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  WiFi Modem     │
│  (sleep/wake)   │
└─────────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### R1: 统计不完整
**问题**: 当前仅记录初始化时间，无运行时统计  
**影响**: `power_mgmt_stats()` 返回不准确数据  
**建议**: 完善统计实现

#### R2: 固定频率配置
**问题**: 80-240MHz 范围硬编码  
**影响**: 不支持 ESP32-S3 的 160MHz 中间档  
**建议**: 根据占空比动态调整

#### R3: 无动态调整
**问题**: 占空比初始化后固定  
**影响**: 无法根据电池电量调整  
**建议**: 添加运行时调整接口

#### R4: CSI 采集影响
**问题**: 轻睡眠期间 CSI 采集暂停  
**影响**: 低占空比降低检测灵敏度  
**权衡**: 功耗与检测精度的平衡

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| duty_cycle = 100 | 禁用电源管理 |
| duty_cycle = 0 | 限制到 10% |
| duty_cycle < 10 | 警告并限制到 10% |
| CONFIG_PM_ENABLE 未设置 | 仅 WiFi 省电，无轻睡眠 |

### 6.3 改进建议

#### I1: 完善统计实现
```c
// 建议添加
void power_mgmt_record_state_change(power_state_t new_state);

// 在任务切换时调用
void vApplicationIdleHook(void) {
    // 记录空闲开始
}
```

#### I2: 动态占空比调整
```c
// 建议添加
esp_err_t power_mgmt_set_duty_cycle(uint8_t new_duty);

// 根据电池电压自动调整
esp_err_t power_mgmt_auto_adjust(float battery_voltage);
```

#### I3: 电池监控集成
```c
// 建议添加
typedef struct {
    float voltage;
    float percentage;
    uint32_t estimated_minutes;
} battery_status_t;

esp_err_t power_mgmt_get_battery_status(battery_status_t *status);
```

#### I4: 自适应占空比
```c
// 建议添加
// 根据活动检测动态调整
// 无活动时降低占空比，有活动时提高
typedef struct {
    uint8_t idle_duty;      // 无活动时
    uint8_t active_duty;    // 有活动时
    uint32_t transition_ms; // 切换延迟
} adaptive_config_t;
```

#### I5: 深度睡眠支持
```c
// 建议添加
esp_err_t power_mgmt_enter_deep_sleep(uint32_t sleep_duration_ms);
// 完全关闭，定时唤醒
```

### 6.4 测试建议
1. **功耗测量**: 使用电流表验证不同占空比功耗
2. **WiFi 稳定性**: 验证睡眠期间保持关联
3. **CSI 连续性**: 验证占空比不影响关键检测
4. **长时间测试**: 24 小时电池寿命验证

---

## 七、性能特征

| 指标 | 值 | 说明 |
|------|-----|------|
| 占空比范围 | 10-100% | 低于 10% 限制到 10% |
| CPU 频率范围 | 80-240 MHz | 轻睡眠时降至 80MHz |
| 唤醒延迟 | < 1 ms | 轻睡眠唤醒 |
| WiFi 模式 | MIN_MODEM | 平衡功耗与响应 |

---

## 八、功耗估算

| 模式 | 电流 (典型) | 说明 |
|------|-------------|------|
| 活动 (240MHz) | ~240 mA | CPU + WiFi 全速 |
| 调制解调器睡眠 | ~20 mA | CPU 运行，WiFi 睡眠 |
| 轻睡眠 | ~0.8 mA | CPU 暂停，RAM 保持 |
| 深度睡眠 | ~10 μA | 仅 RTC 运行 |

**电池寿命估算** (2000mAh 电池):
- 100% 占空比: ~8 小时
- 50% 占空比: ~16 小时
- 10% 占空比: ~80 小时
