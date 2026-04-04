# power_mgmt.h 深度研究文档

## 1. 场景与职责

`power_mgmt.h` 是 ESP32-S3 CSI Node 电源管理子系统的公共接口头文件，定义了：

- **初始化 API**：配置电源管理参数
- **统计查询 API**：获取功耗统计信息
- **占空比参数**：活跃时间百分比控制

### 设计目标
1. **简单接口**：单一初始化函数启用电源管理
2. **统计可见性**：提供功耗数据查询
3. **灵活配置**：占空比参数适应不同供电场景

## 2. 功能点目的

### 2.1 初始化 API

```c
esp_err_t power_mgmt_init(uint8_t duty_cycle_pct);
```

**参数**：
- `duty_cycle_pct`：活跃占空比百分比（10-100）
  - 100：始终活跃（默认）
  - 50：活跃 50% 时间
  - 10：最小活跃时间

**返回值**：
- `ESP_OK`：成功（或 duty_cycle=100 时直接返回成功）
- 其他：WiFi 节能或 PM 配置失败

### 2.2 统计查询 API

```c
void power_mgmt_stats(uint32_t *active_ms, uint32_t *sleep_ms, uint32_t *wake_count);
```

**参数**：
- `active_ms`：累计活跃时间（毫秒），可为 NULL
- `sleep_ms`：累计睡眠时间（毫秒），可为 NULL
- `wake_count`：唤醒次数，可为 NULL

**注意**：当前实现仅初始化变量，实际统计更新未完全实现

## 3. 具体技术实现

### 3.1 占空比语义

```
duty_cycle = 100%:  ┌────────────────────────────────────┐
                    │  始终活跃，无节能                   │
                    └────────────────────────────────────┘

duty_cycle = 50%:   ┌────────┐      ┌────────┐      ┌────
                    │ 活跃   │ 休眠 │ 活跃   │ 休眠 │ ...
                    └────────┘      └────────┘      └────
                    ←─周期─→
                    
duty_cycle = 10%:   ┌──┐              ┌──┐
                    │活│    休眠      │活│    休眠
                    └──┘              └──┘
```

### 3.2 内部实现机制

实际实现（power_mgmt.c）：
1. **WiFi Modem Sleep**：`esp_wifi_set_ps(WIFI_PS_MIN_MODEM)`
2. **自动轻睡眠**：`esp_pm_configure()` 配置 80-240MHz 动态调频

**注意**：当前实现未真正实现周期性占空比切换，仅启用节能特性

## 4. 关键代码路径与文件引用

### 4.1 引用关系

```
power_mgmt.h
    ↑
    ├── power_mgmt.c       # 实现文件
    └── main.c             # 系统初始化调用
```

### 4.2 主程序集成

```c
// main.c:279
power_mgmt_init(g_nvs_config.power_duty);

// NVS 配置加载（nvs_config.c:77-81）
#ifdef CONFIG_EDGE_POWER_DUTY
    cfg->power_duty = (uint8_t)CONFIG_EDGE_POWER_DUTY;
#else
    cfg->power_duty = 100;  // 默认全速
#endif
```

### 4.3 配置链

```
Kconfig: CONFIG_EDGE_POWER_DUTY
    ↓ 默认值
NVS: power_duty（可选覆盖）
    ↓ 加载到
g_nvs_config.power_duty
    ↓ 传入
power_mgmt_init(duty_cycle)
```

## 5. 依赖与外部交互

### 5.1 标准库依赖

```c
#include <stdint.h>      // 固定宽度整数
#include "esp_err.h"     // ESP-IDF 错误码
```

### 5.2 与 NVS 配置协作

```c
// nvs_config.h:46
uint8_t power_duty;  // 电源占空比 (10-100%)

// NVS 键名："power_duty"
// 验证范围：[10, 100]
```

## 6. 风险、边界与改进建议

### 6.1 接口契约风险

| 风险 | 描述 | 缓解 |
|------|------|------|
| 参数越界 | duty_cycle < 10 或 > 100 | 实现层钳制到 [10, 100] |
| 空指针 | stats 参数可为 NULL | 实现层检查 |
| 重复初始化 | 多次调用未定义 | 建议添加状态检查 |

### 6.2 功能边界

**当前限制**：
- 未实现真正的周期性占空比切换
- 统计信息未实际更新
- 无深度睡眠支持
- 无外设电源门控

**预期行为 vs 实际**：
| 配置 | 预期 | 实际 |
|------|------|------|
| duty_cycle=100 | 全速 | 全速 ✓ |
| duty_cycle=50 | 50% 活跃 | WiFi Modem Sleep + 轻睡眠 |
| duty_cycle=10 | 10% 活跃 | WiFi Modem Sleep + 轻睡眠 |

### 6.3 改进建议

1. **真正的占空比实现**：
   ```c
   // 建议：添加周期性调度
   typedef struct {
       uint32_t active_ms;
       uint32_t sleep_ms;
       pm_mode_t sleep_mode;  // LIGHT_SLEEP / DEEP_SLEEP
   } pm_schedule_t;
   
   esp_err_t power_mgmt_init_schedule(const pm_schedule_t *schedule);
   ```

2. **事件回调**：
   ```c
   // 建议：添加状态变化通知
   typedef enum {
       PM_EVENT_ENTER_SLEEP,
       PM_EVENT_EXIT_SLEEP,
       PM_EVENT_LOW_BATTERY,
   } pm_event_t;
   
   typedef void (*pm_event_cb_t)(pm_event_t event, void *ctx);
   esp_err_t power_mgmt_register_callback(pm_event_cb_t cb, void *ctx);
   ```

3. **配置查询**：
   ```c
   // 建议：添加当前配置查询
   typedef struct {
       uint8_t duty_cycle;
       bool wifi_ps_enabled;
       bool light_sleep_enabled;
       uint32_t current_freq_mhz;
   } pm_config_info_t;
   
   esp_err_t power_mgmt_get_config(pm_config_info_t *info);
   ```

4. **强制唤醒**：
   ```c
   // 建议：添加临时全速模式
   esp_err_t power_mgmt_force_awake(uint32_t duration_ms);
   // 用于关键操作期间保持全速
   ```

5. **功耗估算**：
   ```c
   // 建议：添加电池寿命估算
   typedef struct {
       float avg_current_ma;
       float estimated_hours;
       uint8_t battery_percent;
   } pm_power_estimate_t;
   
   esp_err_t power_mgmt_estimate(const pm_power_estimate_t *params,
                                  pm_power_estimate_t *result);
   ```
