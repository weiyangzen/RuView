# display_hal.h 深度研究文档

## 文件元数据
- **路径**: `firmware/esp32-csi-node/main/display_hal.h`
- **大小**: 1,854 bytes
- **所属模块**: ESP32 CSI 固件 - 显示硬件抽象层接口
- **关联 ADR**: ADR-045 (AMOLED 显示 HAL)
- **注意**: 头文件注释提到 RM67162，但实现文件针对 SH8601

---

## 场景与职责

### 核心职责
`display_hal.h` 定义显示硬件抽象层的公共接口：
1. **显示初始化**: 探测和初始化 AMOLED 面板
2. **绘制接口**: 矩形区域像素数据写入
3. **触摸接口**: 触摸控制器初始化和读取
4. **亮度控制**: 背光/亮度调节

### 设计理念
- **硬件无关**: 调用方无需了解具体显示控制器型号
- **优雅降级**: 硬件不存在时返回 ESP_ERR_NOT_FOUND
- **C/C++ 兼容**: 使用 `extern "C"` 包装

---

## 功能点目的

### 1. 显示初始化接口
```c
esp_err_t display_hal_init_panel(void);
```
**目的**: 探测并初始化显示面板
**返回值**:
- `ESP_OK`: 初始化成功
- `ESP_ERR_NOT_FOUND`: 未检测到显示硬件

### 2. 绘制接口
```c
void display_hal_draw(int x_start, int y_start, int x_end, int y_end,
                      const void *color_data);
```
**目的**: 将 RGB565 像素数据写入指定矩形区域
**参数**:
- 坐标为闭区间 [x_start, x_end), [y_start, y_end)
- color_data 大小应为 (x_end-x_start)*(y_end-y_start)*2 字节

### 3. 触摸接口
```c
esp_err_t display_hal_init_touch(void);
bool display_hal_touch_read(uint16_t *x, uint16_t *y);
```
**目的**: 初始化和读取电容触摸输入
**特点**:
- 非阻塞读取
- 返回 true 表示触摸按下，false 表示释放

### 4. 亮度控制
```c
void display_hal_set_brightness(uint8_t percent);
```
**目的**: 调节显示亮度 (0-100%)

---

## 具体技术实现

### 接口设计分析

#### 坐标系统
- 原点: 左上角 (0, 0)
- X 范围: 0..535 (根据注释，实际实现为 0..367)
- Y 范围: 0..239 (根据注释，实际实现为 0..447)
- 坐标类型: `int` (有符号，支持相对坐标计算)

#### 颜色格式
- 格式: RGB565 (16-bit)
- 内存布局: 小端序
- 示例: `0x07FF` = 青色 (0b00000_111111_11111)

### C/C++ 兼容性
```c
#ifdef __cplusplus
extern "C" {
#endif
// ... 接口声明 ...
#ifdef __cplusplus
}
#endif
```

---

## 关键代码路径与文件引用

### 包含关系
```
display_hal.h
├── <stdbool.h>
├── <stdint.h>
└── "esp_err.h"
```

### 被包含关系
```
display_hal.c      // 实现文件
display_task.c     // 显示任务
display_ui.c       // UI 实现
```

---

## 依赖与外部交互

### 类型依赖
| 类型 | 来源 | 用途 |
|------|------|------|
| `esp_err_t` | `esp_err.h` | 错误码返回 |
| `uint16_t` | `<stdint.h>` | 坐标和颜色数据 |
| `bool` | `<stdbool.h>` | 触摸状态 |

### 模块交互
```
┌─────────────────┐
│   display_hal.h    │ (接口定义)
└────────┬────────┘
         │
    ┌────┴────┬────────────┐
    ▼         ▼            ▼
┌─────────┐ ┌──────────┐ ┌─────────┐
│display_hal.c│ │display_task.c│ │display_ui.c│
│  (实现)   │ │  (任务管理)  │ │  (UI逻辑)  │
└─────────┘ └──────────┘ └─────────┘
```

---

## 风险、边界与改进建议

### 注释与实现不一致

#### 问题
头文件注释提到 **RM67162** 536x240，但实现文件针对 **SH8601** 368x448

#### 影响
- 文档误导
- 分辨率常量不匹配

#### 建议
更新头文件注释以反映实际硬件：
```c
/**
 * @file display_hal.h
 * @brief ADR-045: SH8601 QSPI AMOLED + FT3168 touch HAL.
 *
 * Hardware abstraction for the Waveshare ESP32-S3-Touch-AMOLED-1.8.
 * Resolution: 368x448 (SH8601)
 */
```

### 边界条件

| 边界 | 当前处理 | 建议 |
|------|----------|------|
| x_end > 显示宽度 | 实现中截断 | 添加断言或错误返回 |
| y_end > 显示高度 | 实现中截断 | 添加断言或错误返回 |
| color_data = NULL | 未定义 | 添加空指针检查 |
| percent > 100 | 实现中截断 | 添加断言 |

### 改进建议

#### 1. 添加分辨率查询接口
```c
void display_hal_get_resolution(uint16_t *width, uint16_t *height);
```

#### 2. 添加像素格式枚举
```c
typedef enum {
    DISPLAY_FMT_RGB565 = 0,
    DISPLAY_FMT_RGB666,
    DISPLAY_FMT_RGB888,
} display_format_t;

display_format_t display_hal_get_format(void);
```

#### 3. 添加显示状态查询
```c
typedef enum {
    DISPLAY_STATE_OFF = 0,
    DISPLAY_STATE_ON,
    DISPLAY_STATE_SLEEP,
} display_state_t;

display_state_t display_hal_get_state(void);
```

#### 4. 触摸事件类型
```c
typedef enum {
    TOUCH_EVENT_NONE = 0,
    TOUCH_EVENT_PRESS,
    TOUCH_EVENT_RELEASE,
    TOUCH_EVENT_MOVE,
} touch_event_t;

bool display_hal_touch_read(uint16_t *x, uint16_t *y, touch_event_t *event);
```

### 版本管理建议
```c
#define DISPLAY_HAL_VERSION_MAJOR 1
#define DISPLAY_HAL_VERSION_MINOR 0
#define DISPLAY_HAL_VERSION_PATCH 0

const char* display_hal_get_version(void);
```
