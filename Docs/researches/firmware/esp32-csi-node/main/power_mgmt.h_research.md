# power_mgmt.h 研究文档

## 场景与职责

`power_mgmt.h` 是电源管理模块的公共接口头文件，定义了：

- **初始化 API**: 配置电源管理参数
- **统计查询 API**: 获取电源使用统计
- **占空比参数**: 控制设备活跃时间比例

该头文件是电源管理模块与其他组件之间的契约，支持电池供电部署的功耗优化。

## 功能点目的

### 1. 电源管理初始化
```c
esp_err_t power_mgmt_init(uint8_t duty_cycle_pct);
```
- 配置 WiFi 调制解调器睡眠
- 启用自动轻睡眠（如果编译选项允许）
- 根据占空比调整功耗策略

### 2. 统计查询
```c
void power_mgmt_stats(uint32_t *active_ms, 
                      uint32_t *sleep_ms, 
                      uint32_t *wake_count);
```
- 获取总活跃时间（毫秒）
- 获取总睡眠时间（毫秒）
- 获取唤醒事件次数

### 3. 占空比参数
- `duty_cycle_pct`: 活跃时间百分比 (10-100)
  - 100 = 始终活跃（禁用电源管理）
  - 50 = 活跃 50% 时间
  - 10 = 最小活跃时间

## 具体技术实现

### API 设计

```c
/**
 * 初始化电源管理
 * 
 * 配置 WiFi 空闲时的自动轻睡眠
 *
 * @param duty_cycle_pct  活跃占空比百分比 (10-100)
 *                        100 = 始终开启（默认行为）
 *                        50 = 50% 时间活跃
 * @return ESP_OK 成功
 */
esp_err_t power_mgmt_init(uint8_t duty_cycle_pct);

/**
 * 获取当前电源管理统计
 *
 * @param active_ms     输出：总活跃时间（毫秒）
 * @param sleep_ms      输出：总睡眠时间（毫秒）
 * @param wake_count    输出：唤醒事件次数
 */
void power_mgmt_stats(uint32_t *active_ms, 
                      uint32_t *sleep_ms, 
                      uint32_t *wake_count);
```

### 设计决策

1. **简单接口**
   - 仅两个 API，降低使用复杂度
   - 隐藏内部实现细节

2. **可空参数**
   - `power_mgmt_stats` 所有参数可为 NULL
   - 调用者只获取感兴趣的统计

3. **百分比参数**
   - 使用整数百分比而非浮点
   - 避免浮点精度问题和传输复杂性

## 关键代码路径与文件引用

### 包含关系

```
power_mgmt.h
├── <stdint.h>      // 固定宽度整数
└── esp_err.h       // ESP-IDF 错误码
```

### 被包含关系

```
main.c
├── power_mgmt.h      // 主程序初始化电源管理

power_mgmt.c
├── power_mgmt.h      // 实现声明

其他可能使用者:
└── 监控/诊断模块查询统计
```

### 使用示例

```c
// main.c 中的典型用法
#include "power_mgmt.h"

// 初始化，50% 占空比
esp_err_t pm_ret = power_mgmt_init(g_nvs_config.power_duty);
if (pm_ret != ESP_OK) {
    ESP_LOGW(TAG, "Power management init failed");
}

// 后续查询统计
uint32_t active_ms, sleep_ms, wakes;
power_mgmt_stats(&active_ms, &sleep_ms, &wakes);
ESP_LOGI(TAG, "Power stats: active=%lu ms, sleep=%lu ms, wakes=%lu",
         active_ms, sleep_ms, wakes);
```

## 依赖与外部交互

### 标准库依赖

| 头文件 | 用途 |
|--------|------|
| `<stdint.h>` | `uint8_t`, `uint32_t` |

### ESP-IDF 依赖

| 头文件 | 用途 |
|--------|------|
| `esp_err.h` | `esp_err_t` |

### 模块交互

| 模块 | 交互方式 |
|------|----------|
| `main.c` | 调用初始化 API |
| `power_mgmt.c` | 实现声明的 API |
| `nvs_config.c` | 提供 `power_duty` 配置 |

## 风险、边界与改进建议

### 已知风险

1. **功能不完整**
   - 当前实现仅配置 WiFi 省电，未实现真正的占空比控制
   - 统计追踪未实际更新
   - 建议：完善实现或更新文档说明限制

2. **缺少运行时调整**
   - 初始化后无法更改占空比
   - 建议：添加 `power_mgmt_set_duty_cycle()`

3. **无电源模式枚举**
   - 仅支持占空比，无预定义模式（如 PERFORMANCE/BALANCED/POWER_SAVER）
   - 建议：添加模式枚举

### 边界条件

| 场景 | 处理 |
|------|------|
| `duty_cycle_pct > 100` | 实现中视为禁用 PM |
| `duty_cycle_pct < 10` | 实现中钳制为 10 |
| 统计参数为 NULL | 安全跳过 |
| 未初始化调用 stats | 返回零值 |

### 改进建议

1. **运行时调整**
   ```c
   esp_err_t power_mgmt_set_duty_cycle(uint8_t duty_cycle_pct);
   uint8_t power_mgmt_get_duty_cycle(void);
   ```

2. **电源模式枚举**
   ```c
   typedef enum {
       POWER_MODE_PERFORMANCE = 0,  // 100% 占空比
       POWER_MODE_BALANCED = 1,     // 50% 占空比
       POWER_MODE_POWER_SAVER = 2,  // 10% 占空比
   } power_mode_t;
   
   esp_err_t power_mgmt_set_mode(power_mode_t mode);
   ```

3. **事件回调**
   ```c
   typedef void (*power_event_cb_t)(power_event_t event, void* arg);
   esp_err_t power_mgmt_register_callback(power_event_cb_t cb, void* arg);
   ```

4. **配置结构体**
   ```c
   typedef struct {
       uint8_t duty_cycle_pct;
       bool enable_light_sleep;
       bool enable_deep_sleep;
       uint32_t deep_sleep_interval_ms;
   } power_mgmt_config_t;
   
   esp_err_t power_mgmt_init_with_config(const power_mgmt_config_t* cfg);
   ```

5. **电池监控集成**
   ```c
   // 自动根据电量调整策略
   esp_err_t power_mgmt_enable_auto_adjust(bool enable);
   ```
