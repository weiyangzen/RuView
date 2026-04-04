# display_task.c 深度研究文档

## 文件元数据
- **路径**: `firmware/esp32-csi-node/main/display_task.c`
- **大小**: 5,169 bytes
- **所属模块**: ESP32 CSI 固件 - 显示任务管理
- **关联 ADR**: ADR-045 (LVGL 显示任务)
- **运行环境**: FreeRTOS, Core 0, Priority 1

---

## 场景与职责

### 核心职责
`display_task.c` 管理 LVGL 图形库的 FreeRTOS 任务：
1. **LVGL 初始化**: 配置 LVGL 库、显示驱动、输入设备
2. **双缓冲管理**: 分配和管理绘制缓冲区（优先 PSRAM）
3. **显示任务**: 周期性调用 `lv_timer_handler()` 刷新显示
4. **硬件探测**: 优雅处理无显示硬件的情况
5. **触摸集成**: 将触摸 HAL 注册为 LVGL 输入设备

### 运行场景
- **正常启动**: 探测显示 → 分配缓冲区 → 创建任务 → 运行 UI
- **无显示硬件**: 记录警告，返回 ESP_OK（非错误）
- **无 PSRAM**: 使用内部 DMA 内存，减小缓冲区
- **无触摸**: 显示工作正常，只是无触摸输入

---

## 功能点目的

### 1. 显示硬件探测
**目的**: 检测显示硬件是否存在

**实现**:
```c
esp_err_t ret = display_hal_init_panel();
if (ret != ESP_OK) {
    ESP_LOGW(TAG, "Display not available — running headless");
    return ESP_OK;  // 非错误，优雅跳过
}
```

### 2. 缓冲区分配策略
**目的**: 根据内存情况选择最优缓冲区配置

**策略**:
| 条件 | 缓冲区行数 | 内存类型 |
|------|-----------|----------|
| PSRAM >= 64KB | 40 行 | PSRAM |
| PSRAM < 64KB | 10 行 | 内部 DMA |
| 无 PSRAM | 10 行 | 内部 DMA |

**计算**:
```
buf_size = DISP_H_RES * buf_lines * sizeof(lv_color_t)
         = 368 * 40 * 2 = 29,440 字节 (每缓冲区)
双缓冲: ~58KB
```

### 3. LVGL 显示驱动注册
**目的**: 将 HAL 绘制函数接入 LVGL 渲染管线

**回调链**:
```
LVGL 渲染
└── lvgl_flush_cb()
    └── display_hal_draw()
        └── esp_lcd_panel_io_tx_color()
```

### 4. LVGL 触摸驱动注册
**目的**: 将触摸 HAL 接入 LVGL 输入系统

**回调链**:
```
LVGL 输入轮询
└── lvgl_touch_cb()
    └── display_hal_touch_read()
        └── i2c_read_reg(FT3168)
```

### 5. 帧率控制
**目的**: 限制刷新率以节省 CPU 和功耗

**配置**:
- 默认 FPS: 30
- 帧周期: 1000/30 ≈ 33ms
- 使用 `vTaskDelayUntil()` 实现稳定帧率

---

## 具体技术实现

### 关键数据结构

```c
// 显示配置
#define DISP_H_RES         368
#define DISP_V_RES         448
#define DISP_FPS_LIMIT     30  // 可配置
#define DISP_TASK_STACK    (8 * 1024)  // 8KB 栈
#define DISP_TASK_PRIORITY 1
#define DISP_TASK_CORE     0

// LVGL 对象
static lv_disp_draw_buf_t draw_buf;  // 绘制缓冲区描述
static lv_disp_drv_t disp_drv;       // 显示驱动
static lv_indev_drv_t indev_drv;     // 输入设备驱动
```

### 关键流程

#### 启动流程
```
display_task_start()
├── 检查 PSRAM 可用性
├── display_hal_init_panel()  // 探测显示
├── display_hal_init_touch()  // 探测触摸
├── lv_init()                 // 初始化 LVGL
├── 分配双缓冲区
│   ├── heap_caps_malloc(buf_size, caps)
│   └── 失败则清理并返回
├── lv_disp_draw_buf_init()   // 初始化绘制缓冲
├── lv_disp_drv_init()        // 配置显示驱动
│   ├── .flush_cb = lvgl_flush_cb
│   ├── .hor_res = 368
│   └── .ver_res = 448
├── lv_disp_drv_register()    // 注册显示
├── lv_indev_drv_init()       // 配置触摸驱动 (如果可用)
│   └── .read_cb = lvgl_touch_cb
└── xTaskCreatePinnedToCore() // 创建任务
```

#### 任务主循环
```
display_task()
├── display_ui_create()       // 创建 UI
└── while(1)
    ├── display_ui_update()   // 更新数据
    ├── lv_timer_handler()    // LVGL 处理
    └── vTaskDelayUntil()     // 等待下一帧
```

#### LVGL Flush 回调
```c
static void lvgl_flush_cb(lv_disp_drv_t *drv, 
                          const lv_area_t *area, 
                          lv_color_t *color_p)
{
    // area->x2, area->y2 是闭区间，需要 +1
    display_hal_draw(area->x1, area->y1, 
                     area->x2 + 1, area->y2 + 1, 
                     color_p);
    lv_disp_flush_ready(drv);  // 通知 LVGL 完成
}
```

---

## 关键代码路径与文件引用

### 内部调用图
```
display_task.c
├── display_task_start() [主线程调用]
│   ├── display_hal_init_panel()
│   ├── display_hal_init_touch()
│   ├── lv_init()
│   ├── heap_caps_malloc() x2
│   ├── lv_disp_drv_register()
│   ├── lv_indev_drv_register()
│   └── xTaskCreatePinnedToCore()
│
└── display_task() [Core 0 任务]
    ├── display_ui_create()
    ├── display_ui_update()
    └── lv_timer_handler()

lvgl_flush_cb() [LVGL 回调]
└── display_hal_draw()

lvgl_touch_cb() [LVGL 回调]
└── display_hal_touch_read()
```

### 依赖文件
| 文件 | 用途 |
|------|------|
| `display_task.h` | 接口声明 |
| `display_hal.h` | HAL 接口 |
| `display_ui.h` | UI 创建/更新接口 |
| `sdkconfig.h` | CONFIG_DISPLAY_ENABLE, CONFIG_SPIRAM |
| `lvgl.h` | LVGL 库头文件 |

### 外部 API
| API | 来源 | 用途 |
|-----|------|------|
| `lv_init()` | LVGL | 库初始化 |
| `lv_disp_drv_register()` | LVGL | 注册显示驱动 |
| `lv_indev_drv_register()` | LVGL | 注册输入设备 |
| `lv_timer_handler()` | LVGL | 处理定时器/刷新 |
| `heap_caps_malloc()` | ESP-IDF | 分配缓冲区 |
| `xTaskCreatePinnedToCore()` | FreeRTOS | 创建任务 |

---

## 依赖与外部交互

### 上游依赖（调用本模块）
- `main.c`: 调用 `display_task_start()`

### 下游依赖（本模块调用）
| 模块 | 函数 | 说明 |
|------|------|------|
| display_hal | `display_hal_init_panel()` | 初始化显示硬件 |
| display_hal | `display_hal_init_touch()` | 初始化触摸硬件 |
| display_hal | `display_hal_draw()` | 绘制回调 |
| display_hal | `display_hal_touch_read()` | 触摸读取回调 |
| display_ui | `display_ui_create()` | 创建 UI 视图 |
| display_ui | `display_ui_update()` | 更新 UI 数据 |

### 条件编译
```c
#if CONFIG_DISPLAY_ENABLE
// 完整实现
#else
esp_err_t display_task_start(void) { return ESP_OK; }  // 空实现
#endif
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 缓冲区分配失败处理
**风险**: 如果缓冲区分配失败，会释放已分配内存并返回，但返回值为 ESP_OK
**影响**: 调用方无法区分"显示未启动"和"成功启动"
**代码位置**: 第 118-130 行

#### 2. 硬编码分辨率
**风险**: DISP_H_RES 和 DISP_V_RES 硬编码为 368x448
**影响**: 更换显示面板需要修改代码
**代码位置**: 第 24-25 行

#### 3. 任务栈大小固定
**风险**: 8KB 栈可能不足以支持复杂 UI
**影响**: 栈溢出导致崩溃
**缓解**: 当前 UI 简单，风险较低

#### 4. 无动态帧率调整
**风险**: 固定 30fps 在简单场景下浪费 CPU
**影响**: 功耗增加

### 边界条件

| 边界 | 处理 |
|------|------|
| PSRAM 刚好 64KB | 使用 PSRAM 路径 |
| 显示初始化失败 | 返回 ESP_OK，记录警告 |
| 触摸初始化失败 | 继续，无触摸支持 |
| 缓冲区分配失败 | 清理，返回 ESP_OK |
| lv_timer_handler 耗时 > 帧周期 | 帧率下降 |

### 改进建议

#### 1. 返回详细状态
```c
typedef enum {
    DISP_STATUS_OK = 0,
    DISP_STATUS_NO_HARDWARE,
    DISP_STATUS_NO_MEMORY,
    DISP_STATUS_NO_TOUCH,
} display_status_t;

display_status_t display_task_start(void);
```

#### 2. 动态分辨率
```c
// 从 display_hal 查询实际分辨率
uint16_t width, height;
display_hal_get_resolution(&width, &height);
disp_drv.hor_res = width;
disp_drv.ver_res = height;
```

#### 3. 自适应帧率
```c
// 根据 CPU 负载动态调整
if (cpu_load < 30%) {
    frame_period = pdMS_TO_TICKS(1000 / 15);  // 降帧率
}
```

#### 4. 任务监控
```c
// 添加看门狗喂狗和统计
static uint32_t s_frame_count;
static uint32_t s_last_fps;

// 在任务循环中
if (++s_frame_count % 100 == 0) {
    ESP_LOGI(TAG, "Display FPS: %lu", s_current_fps);
}
```

#### 5. 内存使用监控
```c
// 记录缓冲区使用情况
ESP_LOGI(TAG, "LVGL mem: %lu / %lu", 
         lv_mem_get_used(), lv_mem_get_total());
```

### 性能特征
- **任务优先级**: 1 (低优先级)
- **运行核心**: Core 0 (与 WiFi 同核心)
- **典型 CPU 占用**: 5-15% (30fps)
- **内存占用**: ~60KB (双缓冲) + 8KB (栈)
- **启动时间**: < 500ms (含硬件初始化)
