# power_mgmt.h 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/power_mgmt.h`
- **大小**: 1,004 bytes
- **功能**: 电源管理模块公共接口定义

---

## 一、场景与职责

### 1.1 定位
`power_mgmt.h` 是电源管理子系统的公共头文件，定义电池供电 CSI 节点的功耗控制接口。

### 1.2 核心职责
1. **初始化接口**: 配置电源管理参数
2. **统计查询**: 获取活动/睡眠时间统计
3. **参数定义**: 占空比范围等常量

---

## 二、功能点目的

### 2.1 初始化接口
```c
esp_err_t power_mgmt_init(uint8_t duty_cycle_pct);
```

**参数**:
- `duty_cycle_pct`: 活动占空比 (10-100)
  - 100 = 始终活动（禁用电源管理）
  - 50 = 50% 活动时间
  - 10 = 最小活动（最大节能）

**返回值**:
- `ESP_OK`: 成功
- 其他: 配置失败

### 2.2 统计查询
```c
void power_mgmt_stats(uint32_t *active_ms, uint32_t *sleep_ms, uint32_t *wake_count);
```

**参数**:
- `active_ms`: 输出活动时间（毫秒），可为 NULL
- `sleep_ms`: 输出睡眠时间（毫秒），可为 NULL
- `wake_count`: 输出唤醒次数，可为 NULL

**用途**:
- 功耗分析
- 电池寿命估算
- 调试优化

---

## 三、具体技术实现

### 3.1 头文件保护
```c
#ifndef POWER_MGMT_H
#define POWER_MGMT_H
...
#endif /* POWER_MGMT_H */
```

### 3.2 依赖头文件
```c
#include <stdint.h>     // 固定宽度整数
#include "esp_err.h"    // ESP-IDF 错误码
```

### 3.3 接口契约与调用时序

该头文件本身不持有状态，但它通过两个函数签名把 `power_mgmt.c` 的状态机暴露给上层：

1. `power_mgmt_init(uint8_t duty_cycle_pct)`
   - 由启动路径调用一次
   - 调用者负责传入已经过 NVS/默认值裁剪的 duty cycle
   - 失败时通过 `esp_err_t` 让调用方决定是否降级为常开模式
2. `power_mgmt_stats(uint32_t *active_ms, uint32_t *sleep_ms, uint32_t *wake_count)`
   - 由运行期诊断或遥测路径调用
   - 三个输出指针允许部分为 `NULL`，说明实现侧必须逐项判空写回

从接口形式看，这个模块是典型的“初始化 + 只读统计”模式，没有暴露运行时改参、停机或回调注册接口。它把复杂度留在 `.c` 实现文件里，把头文件保持成极小而稳定的 ABI 面。

### 3.4 与固件主流程的集成位置

根据注释和命名，`power_mgmt.h` 主要服务于电池供电 CSI 节点的 burst 采样模式：

- 采集窗口内保持活跃，保证 WiFi CSI 抓取不中断
- 窗口外允许 light sleep，降低节点平均功耗
- 统计接口给运维或实验脚本回收 active/sleep 占比，反推占空比设置是否合理

因此它不是一个通用 PM 框架，而是围绕“CSI 节点续航”这个单一目标做的窄接口封装。

---

## 四、关键代码路径与文件引用

### 4.1 文件依赖
```
power_mgmt.h
├── <stdint.h>
└── "esp_err.h"
```

### 4.2 被引用关系
```
power_mgmt.h ←──┬── power_mgmt.c      // 实现
                └── main.c            // 调用初始化
```

### 4.3 调用流程
```
main.c
└── power_mgmt_init(g_nvs_config.power_duty)
    └── [内部实现]
        ├── esp_wifi_set_ps()
        └── esp_pm_configure()

[运行时查询]
    └── power_mgmt_stats(&active, &sleep, &wakes)
```

---

## 五、依赖与外部交互

### 5.1 编译时依赖
| 头文件 | 用途 |
|--------|------|
| `<stdint.h>` | `uint32_t`, `uint8_t` |
| `"esp_err.h"` | `esp_err_t` |

### 5.2 运行时依赖
| 模块 | 交互方式 |
|------|----------|
| `main.c` | 调用初始化和查询 |
| `nvs_config` | 提供 `power_duty` 配置 |
| ESP-IDF PM | 底层电源管理 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### R1: 统计精度
**问题**: 当前实现统计可能不准确  
**建议**: 完善实现或添加精度说明

#### R2: 无关闭接口
**问题**: 无法禁用已启用的电源管理  
**建议**: 添加 `power_mgmt_deinit()`

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| duty_cycle = 0 | 实现中限制到 10% |
| duty_cycle > 100 | 未定义行为（调用者应检查） |
| 统计指针为 NULL | 安全跳过该输出 |

### 6.3 改进建议

#### I1: 动态调整
```c
esp_err_t power_mgmt_set_duty_cycle(uint8_t new_duty);
```

#### I2: 电池监控
```c
typedef struct {
    float voltage;
    float percentage;
    uint32_t estimated_minutes;
} battery_status_t;

esp_err_t power_mgmt_get_battery(battery_status_t *status);
```

#### I3: 睡眠模式枚举
```c
typedef enum {
    POWER_MODE_ACTIVE,      // 全速运行
    POWER_MODE_MODEM_SLEEP, // WiFi 睡眠
    POWER_MODE_LIGHT_SLEEP, // 轻睡眠
    POWER_MODE_DEEP_SLEEP,  // 深度睡眠
} power_mode_t;

esp_err_t power_mgmt_set_mode(power_mode_t mode);
```

#### I4: 回调接口
```c
typedef void (*power_event_cb_t)(power_event_t event, void *arg);

esp_err_t power_mgmt_register_callback(power_event_cb_t cb, void *arg);
```

---

## 七、设计考量

### 7.1 最小接口原则
仅提供必要接口，复杂功能通过配置实现：
- 单一初始化函数
- 简单统计查询
- 无状态管理负担

### 7.2 与 NVS 集成
占空比通过 NVS 配置，支持：
- 设备特定调优
- 运行时调整（未来扩展）
- 批量部署默认配置
