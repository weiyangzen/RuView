# power_mgmt.h 研究报告

## 场景与职责

`power_mgmt.h` 是 ESP32-S3 CSI Node 电源管理模块的公共头文件，定义了：

1. **初始化接口**：配置电源管理参数
2. **统计查询接口**：获取功耗统计信息
3. **占空比抽象**：简化电源管理配置

该头文件为系统提供简化的电源管理接口，隐藏 ESP-IDF 电源管理的复杂性。

## 功能点目的

### 1. 初始化接口 (`power_mgmt_init`)
- **参数**：`duty_cycle_pct` (10-100%)
- **语义**：
  - 100%：始终活跃，禁用所有省电功能
  - 10-99%：启用调制解调器睡眠和自动轻睡眠
  - <10%：钳制到 10%
- **设计理由**：用直观的"占空比"概念替代复杂的电源管理参数

### 2. 统计查询接口 (`power_mgmt_stats`)
- **参数**：输出指针（可为 NULL 跳过特定统计）
- **统计项**：
  - `active_ms`：总活跃时间（毫秒）
  - `sleep_ms`：总睡眠时间（毫秒）
  - `wake_count`：唤醒次数
- **用途**：功耗分析、电池寿命估算

## 具体技术实现

### API 定义

```c
/**
 * 初始化电源管理。
 * 配置 WiFi 空闲时自动轻睡眠。
 *
 * @param duty_cycle_pct  活跃占空比百分比 (10-100)
 *                        100 = 始终活跃（默认行为）
 *                        50 = 50% 时间活跃
 * @return ESP_OK 成功
 */
esp_err_t power_mgmt_init(uint8_t duty_cycle_pct);

/**
 * 获取当前电源管理统计。
 *
 * @param active_ms     输出：总活跃时间（毫秒）
 * @param sleep_ms      输出：总睡眠时间（毫秒）
 * @param wake_count    输出：唤醒事件次数
 */
void power_mgmt_stats(uint32_t *active_ms, uint32_t *sleep_ms, 
                      uint32_t *wake_count);
```

### 设计决策

**简化抽象**：
- 用单一 `duty_cycle_pct` 参数替代复杂的 `esp_pm_config_t`
- 调用方无需了解 ESP-IDF 电源管理细节

**可选输出**：
- `power_mgmt_stats` 的所有参数可为 NULL
- 调用方只获取感兴趣的统计项

**错误处理**：
- `power_mgmt_init` 返回标准 `esp_err_t`
- 即使部分功能失败也尽量继续（降级策略）

## 关键代码路径与文件引用

### 包含关系

```
power_mgmt.h
├── <stdint.h>           /* 固定宽度整数 */
└── esp_err.h            /* ESP 错误码 */
```

### 被包含关系

```
main.c ──────┐
             ├──→ power_mgmt.h
power_mgmt.c ┘
```

### 使用模式

**基础使用**：
```c
#include "power_mgmt.h"

void app_main(void) {
    /* 启用 50% 占空比电源管理 */
    esp_err_t ret = power_mgmt_init(50);
    if (ret != ESP_OK) {
        ESP_LOGW(TAG, "Power mgmt init failed, continuing without PM");
    }
}
```

**统计查询**：
```c
uint32_t active_ms, sleep_ms, wake_count;
power_mgmt_stats(&active_ms, &sleep_ms, &wake_count);

float duty_actual = 100.0f * active_ms / (active_ms + sleep_ms);
ESP_LOGI(TAG, "Actual duty cycle: %.1f%%", duty_actual);
```

**从 NVS 配置**：
```c
/* 使用 NVS 配置的占空比 */
power_mgmt_init(g_nvs_config.power_duty);
```

## 依赖与外部交互

### 标准库依赖

| 头文件 | 用途 |
|---|---|
| `<stdint.h>` | `uint8_t`, `uint32_t` |

### ESP-IDF 依赖

| 头文件 | 用途 |
|---|---|
| `esp_err.h` | `esp_err_t` 错误码 |

### 模块间契约

**与 main.c 的契约**：
- main.c 在初始化阶段调用 `power_mgmt_init()`
- 传入从 NVS 加载的 `power_duty` 配置
- 处理初始化失败（通常记录警告继续）

**与 nvs_config.h 的契约**：
- `nvs_config_t` 包含 `power_duty` 字段
- 值范围 10-100，0 表示未配置

## 风险、边界与改进建议

### 设计风险

1. **占空比语义模糊**
   - 风险："占空比"可能被误解为精确的活跃/睡眠比例
   - 实际：只是启用/禁用电源管理的阈值
   - 建议：添加更详细的文档说明

2. **统计精度**
   - 风险：当前实现统计不完整
   - 现状：仅在初始化时设置初始值
   - 建议：完善统计实现或标记为预留

3. **功能耦合**
   - 风险：占空比同时控制调制解调器睡眠和轻睡眠
   - 现状：无法单独控制
   - 建议：提供更细粒度的控制接口

### 边界条件

| 边界 | 定义 | 处理 |
|---|---|---|
| duty_cycle = 0 | 未配置 | 实现应视为 100% |
| duty_cycle < 10 | 过低 | 钳制到 10% |
| duty_cycle > 100 | 无效 | 视为 100% |
| 所有输出为 NULL | 无意义调用 | 安全返回 |

### 改进建议

1. **扩展配置接口**
   ```c
   typedef struct {
       uint8_t duty_cycle_pct;
       bool enable_modem_sleep;    /* WiFi 调制解调器睡眠 */
       bool enable_light_sleep;    /* CPU 轻睡眠 */
       uint32_t min_active_ms;     /* 最小活跃时间 */
   } power_mgmt_config_t;
   
   esp_err_t power_mgmt_init_ex(const power_mgmt_config_t *config);
   ```

2. **运行时调整**
   ```c
   esp_err_t power_mgmt_set_duty_cycle(uint8_t duty_cycle_pct);
   
   /* 根据活动水平动态调整 */
   void power_mgmt_adapt_to_load(uint32_t csi_frame_rate);
   ```

3. **详细统计**
   ```c
   typedef struct {
       uint32_t active_ms;
       uint32_t sleep_ms;
       uint32_t wake_count;
       uint32_t wifi_sleep_ms;
       uint32_t cpu_sleep_ms;
       float avg_wake_duration_ms;
       float estimated_mah_per_day;
   } power_mgmt_detailed_stats_t;
   
   void power_mgmt_get_detailed_stats(power_mgmt_detailed_stats_t *stats);
   ```

4. **睡眠控制**
   ```c
   /* 临时禁用睡眠（关键操作期间） */
   void power_mgmt_inhibit_sleep(void);
   void power_mgmt_allow_sleep(void);
   ```

5. **事件回调**
   ```c
   typedef enum {
       POWER_EVENT_ENTER_SLEEP,
       POWER_EVENT_EXIT_SLEEP,
       POWER_EVENT_WIFI_SLEEP,
       POWER_EVENT_WIFI_WAKE,
   } power_event_t;
   
   typedef void (*power_event_handler_t)(power_event_t event, void *ctx);
   
   void power_mgmt_register_handler(power_event_handler_t handler, void *ctx);
   ```

### 文档建议

1. **功耗估算公式**：提供基于占空比的功耗估算方法
2. **电池寿命计算**：根据电池容量和占空比估算运行时间
3. **最佳实践**：不同应用场景的推荐占空比设置
