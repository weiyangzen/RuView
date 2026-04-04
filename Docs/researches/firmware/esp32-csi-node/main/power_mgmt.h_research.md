# power_mgmt.h 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/power_mgmt.h`
- **大小**: 1,004 bytes
- **所属模块**: ESP32-S3 CSI Node - 电源管理接口
- **架构标准**: 无特定 ADR

---

## 1. 场景与职责

### 1.1 核心定位
`power_mgmt.h` 是电源管理模块的**公共接口定义文件**，提供简化的 API 供主程序初始化和查询电源管理状态。

### 1.2 设计目标

| 目标 | 实现方式 |
|------|----------|
| **极简接口** | 仅 2 个函数 |
| **百分比控制** | 直观的 duty cycle 参数 |
| **统计可见** | 查询活跃/睡眠时间 |
| **零依赖** | 仅依赖标准类型和 `esp_err.h` |

### 1.3 使用场景

1. **初始化**: `main.c` 启动时调用 `power_mgmt_init()`
2. **状态监控**: 诊断工具查询功耗统计
3. **电池管理**: 根据电量动态调整 duty cycle

---

## 2. 功能点目的

### 2.1 API 设计

#### 初始化
```c
esp_err_t power_mgmt_init(uint8_t duty_cycle_pct);
```

**参数**:
- `duty_cycle_pct`: 活跃占空比百分比 (10-100)
  - 100: 始终活跃，禁用电源管理
  - 50: 50% 活跃，50% 睡眠
  - <10: 自动提升到 10

**返回**:
- `ESP_OK`: 成功
- 其他: 配置失败

#### 统计查询
```c
void power_mgmt_stats(uint32_t *active_ms, uint32_t *sleep_ms, uint32_t *wake_count);
```

**参数**:
- `active_ms`: 输出总活跃时间（毫秒），可为 NULL
- `sleep_ms`: 输出总睡眠时间（毫秒），可为 NULL
- `wake_count`: 输出唤醒次数，可为 NULL

**用途**:
- 监控实际功耗模式
- 调试电源管理问题
- 估算电池寿命

### 2.2 使用模式

```c
// 基础使用
void app_main(void) {
    // 50% duty cycle
    ESP_ERROR_CHECK(power_mgmt_init(50));
    
    // ... 主循环 ...
}

// 带统计监控
void diagnostics_task(void *arg) {
    while (1) {
        uint32_t active_ms, sleep_ms, wakes;
        power_mgmt_stats(&active_ms, &sleep_ms, &wakes);
        
        float actual_duty = (float)active_ms / (active_ms + sleep_ms) * 100;
        ESP_LOGI("diag", "Duty: %.1f%% (%lu wakes)", actual_duty, wakes);
        
        vTaskDelay(pdMS_TO_TICKS(60000));  // 每分钟报告
    }
}
```

---

## 3. 具体技术实现

### 3.1 头文件结构

```c
#ifndef POWER_MGMT_H
#define POWER_MGMT_H

#include <stdint.h>
#include "esp_err.h"

// API 声明

#endif /* POWER_MGMT_H */
```

### 3.2 最小依赖

```c
#include <stdint.h>   // uint8_t, uint32_t
#include "esp_err.h"  // esp_err_t
```

**设计考量**:
- 不暴露 ESP-IDF 电源管理内部细节
- 易于测试桩实现
- 可被任何模块包含

---

## 4. 关键代码路径与文件引用

### 4.1 文件引用关系

```
power_mgmt.h
├── 被引用者:
│   ├── main.c              (初始化调用)
│   └── power_mgmt.c        (实现)
├── 引用者:
│   ├── <stdint.h>
│   └── "esp_err.h"
```

### 4.2 代码行分析

| 行号范围 | 内容 | 说明 |
|----------|------|------|
| 1-7 | 文件头注释 | 功能说明 |
| 9-10 | 头文件保护 | 标准宏保护 |
| 12-13 | 系统头文件 | 最小依赖 |
| 15-24 | `power_mgmt_init` 声明 | 初始化接口 |
| 26-33 | `power_mgmt_stats` 声明 | 统计接口 |
| 35 | 头文件结束 | #endif |

---

## 5. 依赖与外部交互

### 5.1 编译时依赖

| 依赖项 | 用途 | 替代方案 |
|--------|------|----------|
| `stdint.h` | 整数类型 | 定义本地类型 |
| `esp_err.h` | 错误码 | 定义本地枚举 |

### 5.2 运行时依赖

| 模块 | 交互 | 说明 |
|------|------|------|
| `power_mgmt.c` | 实现 | 必须链接 |
| `main.c` | 调用 | 初始化触发 |

### 5.3 配置来源

```c
// main.c 中从 NVS 配置读取
g_nvs_config.power_duty  // 默认 100，范围 10-100
```

---

## 6. 风险、边界与改进建议

### 6.1 接口风险

| 风险 | 等级 | 描述 | 缓解 |
|------|------|------|------|
| 重复初始化 | 低 | 多次调用导致未定义行为 | 文档说明，实现检查 |
| 统计不准确 | 中 | 当前实现统计不完整 | 修复实现 |
| 范围溢出 | 低 | duty_cycle > 100 | uint8_t 自然限制 |

### 6.2 边界条件

1. **Duty Cycle 输入**
   ```c
   // 0: 提升到 10
   // 1-9: 提升到 10
   // 10-100: 直接使用
   // 101-255: 未定义行为（应被调用者避免）
   ```

2. **统计精度**
   ```c
   // uint32_t 最大约 49 天 (2^32 / 1000 / 3600 / 24)
   // 长时间运行可能溢出
   ```

### 6.3 改进建议

#### 中优先级

1. **添加配置结构**
   ```c
   typedef struct {
       uint8_t duty_cycle_pct;
       uint8_t min_freq_mhz;     // 默认 80
       uint8_t max_freq_mhz;     // 默认 240
       bool enable_light_sleep;  // 默认 true
   } power_mgmt_config_t;
   
   esp_err_t power_mgmt_init_ex(const power_mgmt_config_t *config);
   ```

2. **动态调整**
   ```c
   esp_err_t power_mgmt_set_duty_cycle(uint8_t duty_cycle_pct);
   // 运行时调整，无需重启
   ```

#### 低优先级

3. **事件回调**
   ```c
   typedef enum {
       PM_EVENT_ENTER_SLEEP,
       PM_EVENT_EXIT_SLEEP,
   } pm_event_t;
   
   typedef void (*pm_event_cb_t)(pm_event_t event);
   void power_mgmt_set_callback(pm_event_cb_t cb);
   ```

4. **电池状态集成**
   ```c
   void power_mgmt_set_battery_level(uint8_t percent);
   // 低电量时自动降低 duty cycle
   ```

### 6.4 文档改进

1. **添加单位注释**
   ```c
   /**
    * @param duty_cycle_pct Active duty cycle percentage (10-100).
    *                       100 = always on (default behavior).
    *                       50 = active 50% of the time.
    * @return ESP_OK on success.
    */
   ```

2. **添加使用警告**
   ```c
   /**
    * @note This function should be called only once during initialization.
    * @note Actual power savings depend on CONFIG_PM_ENABLE in sdkconfig.
    */
   ```

---

## 7. 与系统架构的关系

### 7.1 在启动序列中的位置

```
app_main()
├── nvs_config_load()       // 读取 power_duty
├── wifi_init_sta()         // WiFi 连接
├── edge_processing_init()  // CSI 处理
├── ota_update_init()       // OTA 服务
├── wasm_runtime_init()     // WASM 运行时
├── mmwave_sensor_init()    // mmWave 传感器
├── swarm_bridge_init()     // Swarm 桥接
├── power_mgmt_init()       // <-- 电源管理（最后）
└── display_task_start()
```

**原因**: 电源管理影响所有其他模块，应在它们初始化完成后启用。

### 7.2 与边缘处理的交互

```c
// 理想的协同模式（当前未实现）
void edge_processing_init(...) {
    // 注册睡眠回调
    power_mgmt_register_sleep_callback(on_prepare_sleep);
}

static void on_prepare_sleep(uint32_t duration_ms) {
    // 暂停 CSI 采集
    csi_collector_pause();
    // 刷新缓冲区
    edge_flush_buffers();
}
```

### 7.3 配置来源链

```
sdkconfig.defaults
    └── CONFIG_EDGE_POWER_DUTY=100
        └── Kconfig
            └── nvs_config.c 默认值
                └── NVS "power_duty" 覆盖
                    └── main.c g_nvs_config.power_duty
                        └── power_mgmt_init()
```
