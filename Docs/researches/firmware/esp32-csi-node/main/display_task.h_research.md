# display_task.h 研究文档

## 场景与职责

`display_task.h` 是 ESP32-S3 CSI 节点固件的显示任务头文件，实现了 ADR-045 架构决策。该模块负责在 Core 0 上运行 LVGL（Light and Versatile Graphics Library）显示任务，为设备提供本地可视化界面。

**核心定位**：
- **可选组件**：显示功能是可选的，如果硬件（RM67162 AMOLED 面板或 SPIRAM）不存在，系统会优雅地跳过显示初始化
- **低优先级任务**：运行在 Core 0，优先级为 1，确保不影响 WiFi 和 CSI 采集等关键任务
- **本地监控**：提供实时的 CSI 数据、生命体征、存在检测等信息的本地可视化

**典型应用场景**：
1. 开发调试阶段：工程师通过屏幕查看实时数据
2. 现场部署：维护人员现场查看设备状态
3. 演示展示：产品展示时的可视化效果

---

## 功能点目的

### 1. 显示任务启动
- **目的**：初始化并启动 LVGL 显示任务
- **设计原则**：硬件探测失败时不阻塞系统启动
- **返回值策略**：始终返回 `ESP_OK`，即使显示硬件不存在

### 2. 硬件抽象
- 通过 `display_hal.h` 抽象底层硬件操作
- 支持 RM67162 QSPI AMOLED 面板
- 支持 CST816S 电容触摸控制器

### 3. 内存管理
- 优先使用 PSRAM（SPIRAM）作为显示缓冲区
- 无 PSRAM 时回退到内部 DMA 内存

---

## 具体技术实现

### 关键数据结构

```c
// 显示配置常量（在 display_task.c 中定义）
#define DISP_H_RES         368        // 水平分辨率
#define DISP_V_RES         448        // 垂直分辨率
#define DISP_FPS_LIMIT     30         // 帧率限制
#define DISP_TASK_STACK    (8 * 1024) // 8KB 任务栈
#define DISP_TASK_PRIORITY 1          // 低优先级
#define DISP_TASK_CORE     0          // 运行在 Core 0
#define DISP_BUF_LINES     40         // 缓冲区行数
```

### 公共 API

```c
/**
 * Start the display task on Core 0, priority 1.
 *
 * Probes for RM67162 panel and SPIRAM. If either is absent,
 * logs a warning and returns ESP_OK (graceful skip).
 *
 * @return ESP_OK always (display is optional).
 */
esp_err_t display_task_start(void);
```

**实现细节**（在 `display_task.c` 中）：

1. **硬件探测阶段**：
   - 检查 PSRAM 可用性（至少 64KB）
   - 探测 RM67162 面板
   - 初始化触摸控制器（可选）

2. **LVGL 初始化**：
   - 初始化 LVGL 库
   - 配置双缓冲绘制缓冲区
   - 注册显示驱动和触摸驱动

3. **任务创建**：
   - 使用 `xTaskCreatePinnedToCore` 创建任务
   - 固定在 Core 0 运行
   - 使用 `vTaskDelayUntil` 实现固定帧率

### 编译时配置

```c
// 通过 sdkconfig 控制
CONFIG_DISPLAY_ENABLE     // 启用显示功能
CONFIG_DISPLAY_FPS_LIMIT  // 帧率限制
CONFIG_SPIRAM            // SPIRAM 支持
```

---

## 关键代码路径与文件引用

### 调用关系

```
main.c:283
    └── display_task_start()
            ├── display_hal_init_panel()     [display_hal.c]
            ├── display_hal_init_touch()     [display_hal.c]
            ├── lv_init()                    [LVGL library]
            ├── display_ui_create()          [display_ui.c]
            └── display_task() [内部任务]
                    ├── display_ui_update()  [display_ui.c]
                    └── lv_timer_handler()   [LVGL library]
```

### 数据流

```
edge_processing.c (生命体征数据)
    └── edge_get_vitals()
            └── display_ui_update() [display_ui.c]
                    └── LVGL 渲染
```

### 相关文件

| 文件 | 职责 |
|------|------|
| `display_task.h` | 公共接口声明 |
| `display_task.c` | 任务实现、LVGL 初始化 |
| `display_hal.h` | 硬件抽象层接口 |
| `display_ui.h` | UI 视图接口 |
| `main.c` | 调用 `display_task_start()` |

---

## 依赖与外部交互

### 头文件依赖

```c
#include "esp_err.h"  // ESP-IDF 错误码
```

### 外部模块依赖

| 模块 | 依赖方式 | 用途 |
|------|----------|------|
| `display_hal.c` | 链接 | 硬件初始化、绘制、触摸 |
| `display_ui.c` | 链接 | UI 视图创建和更新 |
| `edge_processing.c` | 数据读取 | 获取生命体征数据 |
| LVGL 库 | 外部库 | 图形渲染 |
| `sdkconfig` | 编译配置 | 功能开关和参数 |

### 条件编译

```c
#if CONFIG_DISPLAY_ENABLE
    // 完整实现
#else
    // 空实现，直接返回 ESP_OK
#endif
```

---

## 风险、边界与改进建议

### 已知风险

1. **内存压力**
   - 风险：LVGL 缓冲区需要较大内存（2x 368x40x2 = ~58KB）
   - 缓解：优先使用 PSRAM，无 PSRAM 时减小缓冲区

2. **任务优先级冲突**
   - 风险：优先级 1 可能与系统任务冲突
   - 现状：Core 0 上 WiFi 任务优先级更高

3. **硬件兼容性**
   - 风险：仅支持 RM67162 面板
   - 影响：其他面板需要修改 HAL 层

### 边界条件

| 场景 | 行为 |
|------|------|
| 无 PSRAM | 使用内部 DMA 内存，缓冲区减半 |
| 无显示面板 | 记录警告，返回 ESP_OK，系统继续运行 |
| 无触摸控制器 | 仅禁用触摸功能，显示正常 |
| 内存分配失败 | 释放已分配内存，返回 ESP_OK |

### 改进建议

1. **多面板支持**
   - 添加面板类型自动检测
   - 支持更多常见的 SPI/I2C 面板

2. **动态帧率调整**
   - 根据系统负载动态调整 FPS
   - 空闲时降低帧率以节省功耗

3. **显示内容可配置**
   - 通过 NVS 配置默认显示视图
   - 支持自定义数据显示项

4. **错误处理增强**
   - 区分硬件错误和内存错误
   - 提供更详细的诊断信息

5. **与边缘处理集成**
   - 显示边缘处理的实时统计信息
   - 可视化子载波方差图

---

## 附录：ADR-045 相关

**ADR-045: FreeRTOS Display Task Architecture**

- **决策**：在 Core 0 上运行独立的 LVGL 显示任务
- **理由**：Core 1 用于 DSP 处理，Core 0 有剩余算力
- **优先级**：1（低），确保不影响关键任务
- **硬件要求**：RM67162 QSPI AMOLED + 可选 CST816S 触摸
- **内存策略**：优先 PSRAM，回退到内部 DMA
