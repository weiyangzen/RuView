# power_mgmt.h 深度研究文档

## 场景与职责

`power_mgmt.h` 是 ESP32-S3 CSI 节点电源管理模块的公共接口头文件，定义了电源管理初始化函数和统计查询接口。该头文件作为电源管理子系统与应用程序其他模块之间的契约，支持电池供电部署的功耗优化。

**核心定位**: 电源管理接口契约 + 统计查询接口

## 功能点目的

### 1. 初始化接口声明
提供单一初始化入口：
- `power_mgmt_init()`: 配置自动轻度休眠和 WiFi 调制解调器休眠

### 2. 统计查询接口
提供运行时功耗统计查询：
- `power_mgmt_stats()`: 获取活跃时间、休眠时间、唤醒次数

### 3. 参数规范
定义占空比参数的有效范围：
- 10-100: 有效占空比百分比
- 100: 始终活跃（禁用电源管理）

## 具体技术实现

### API 接口

**初始化函数**:
```c
esp_err_t power_mgmt_init(uint8_t duty_cycle_pct);
```
- 参数: `duty_cycle_pct` - 活跃占空比百分比 (10-100)
  - 100: 始终活跃，禁用电源管理
  - 50: 50% 时间活跃
  - 10: 最小占空比（10% 活跃）
- 返回: `ESP_OK` 成功
- 行为:
  - 配置 WiFi 调制解调器休眠
  - 启用自动轻度休眠（如果 CONFIG_PM_ENABLE）
  - 小于 10% 的值会被限制为 10%

**统计查询函数**:
```c
void power_mgmt_stats(uint32_t *active_ms, uint32_t *sleep_ms, uint32_t *wake_count);
```
- 参数:
  - `active_ms` - 输出: 总活跃时间（毫秒），可为 NULL
  - `sleep_ms` - 输出: 总休眠时间（毫秒），可为 NULL
  - `wake_count` - 输出: 唤醒事件次数，可为 NULL
- 注意: 当前实现中统计值初始化后未更新

### 头文件保护
```c
#ifndef POWER_MGMT_H
#define POWER_MGMT_H

#include <stdint.h>
#include "esp_err.h"

// API 声明...

#endif /* POWER_MGMT_H */
```

## 关键代码路径与文件引用

### 包含的头文件
```c
#include <stdint.h>    // 固定宽度整数
#include "esp_err.h"   // ESP-IDF 错误码
```

### 被包含关系

**直接包含此头文件的源文件**:
- `power_mgmt.c` - 实现文件
- `main.c` - 调用 `power_mgmt_init()`

### 使用场景

| 函数 | 使用位置 | 用途 |
|------|----------|------|
| `power_mgmt_init()` | `main.c:279` | 系统初始化时启用电源管理 |
| `g_nvs_config.power_duty` | `main.c:279` | 从配置读取占空比参数 |

### 调用流程

```
main.c
├── nvs_config_load(&g_nvs_config)
│   └── 加载 power_duty 配置（默认 100）
├── power_mgmt_init(g_nvs_config.power_duty)
│   ├── duty_cycle = 100
│   │   └── 禁用电源管理，直接返回
│   └── duty_cycle < 100
│       ├── 启用 WiFi 调制解调器休眠
│       └── 启用自动轻度休眠
└── // 主循环
```

## 依赖与外部交互

### 标准库依赖
- `<stdint.h>` - `uint8_t`, `uint32_t`

### ESP-IDF 依赖
- `esp_err.h` - `esp_err_t` 错误码

### 无项目内依赖
作为基础服务头文件，不依赖项目内其他模块。

## 风险、边界与改进建议

### 已知风险

1. **API 与实现不匹配**
   - 风险: `duty_cycle_pct` 参数传入但实现中未实际使用
   - 现状: 仅用于日志输出和禁用判断

2. **统计功能不完整**
   - 风险: `power_mgmt_stats()` 返回的统计值未实际更新
   - 现状: 始终返回初始值 0

### 边界条件

| 参数值 | 处理 |
|--------|------|
| >= 100 | 禁用电源管理 |
| 10-99 | 启用电源管理（但实际占空比控制未实现）|
| < 10 | 限制为 10 |

### 改进建议

1. **扩展配置选项**
   ```c
   typedef struct {
       uint8_t duty_cycle_pct;      // 占空比
       bool enable_light_sleep;     // 启用轻度休眠
       bool enable_modem_sleep;     // 启用调制解调器休眠
       uint32_t min_wake_duration_ms;  // 最小唤醒持续时间
   } power_mgmt_config_t;
   
   esp_err_t power_mgmt_init_with_config(const power_mgmt_config_t *config);
   ```

2. **事件回调接口**
   ```c
   typedef void (*power_event_cb_t)(power_event_t event, void *user_data);
   
   typedef enum {
       POWER_EVENT_ENTER_SLEEP,
       POWER_EVENT_EXIT_SLEEP,
       POWER_EVENT_LOW_BATTERY,
   } power_event_t;
   
   esp_err_t power_mgmt_register_callback(power_event_cb_t cb, void *user_data);
   ```

3. **电源模式枚举**
   ```c
   typedef enum {
       POWER_MODE_MAX_PERFORMANCE,  // 最高性能，无休眠
       POWER_MODE_BALANCED,         // 平衡模式
       POWER_MODE_POWER_SAVER,      // 省电模式
       POWER_MODE_ULTRA_LOW_POWER,  // 超低功耗
   } power_mode_t;
   
   esp_err_t power_mgmt_set_mode(power_mode_t mode);
   power_mode_t power_mgmt_get_mode(void);
   ```

4. **电池状态接口**
   ```c
   typedef struct {
       float voltage;               // 电池电压
       uint8_t percentage;          // 电量百分比
       bool is_charging;            // 是否充电中
       uint32_t time_to_empty_min;  // 预估剩余时间
   } battery_status_t;
   
   esp_err_t power_mgmt_get_battery_status(battery_status_t *status);
   ```

5. **功耗估算接口**
   ```c
   typedef struct {
       float active_current_ma;     // 活跃电流
       float sleep_current_ma;      // 休眠电流
       float avg_current_ma;        // 平均电流
       float power_consumption_mwh; // 累计功耗
   } power_consumption_t;
   
   esp_err_t power_mgmt_get_consumption(power_consumption_t *consumption);
   ```
