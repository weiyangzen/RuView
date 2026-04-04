# display_ui.h 深度研究文档

## 文件元数据
- **路径**: `firmware/esp32-csi-node/main/display_ui.h`
- **大小**: 633 bytes
- **所属模块**: ESP32 CSI 固件 - LVGL UI 接口
- **关联 ADR**: ADR-045 (LVGL 4-view UI)

---

## 场景与职责

### 核心职责
`display_ui.h` 定义显示 UI 模块的公共接口：
1. **UI 创建**: 创建所有 LVGL 视图和控件
2. **UI 更新**: 每帧刷新数据和显示

### 设计原则
- **简化接口**: 仅两个函数，隐藏 LVGL 复杂性
- **数据驱动**: `display_ui_update()` 自动读取边缘处理数据
- **C/C++ 兼容**: 标准头文件保护

---

## 功能点目的

### 1. UI 创建接口
```c
void display_ui_create(lv_obj_t *parent);
```

**目的**: 在指定的父对象上创建所有 UI 视图
**参数**:
- `parent`: 通常是 `lv_scr_act()` 返回的屏幕对象

**行为**:
- 创建 4 个滑动视图 (Dashboard/Vitals/Presence/System)
- 初始化所有图表、标签、网格控件
- 应用深色主题和样式

### 2. UI 更新接口
```c
void display_ui_update(void);
```

**目的**: 更新所有视图的数据
**行为**:
- 读取 `edge_get_vitals()` 和 `edge_get_multi_person()`
- 更新图表数据系列
- 更新标签文本
- 更新 occupancy 网格颜色
- 计算和显示 FPS

---

## 具体技术实现

### 接口设计分析

#### 最小化暴露
仅暴露两个函数，所有内部状态（控件句柄、样式等）都隐藏在 .c 文件中：
- 调用方无需了解 LVGL API
- 便于内部重构而不影响调用方

#### 隐式数据绑定
`display_ui_update()` 内部自动调用边缘处理接口获取数据：
```c
// 内部实现 (display_ui.c)
void display_ui_update(void) {
    edge_vitals_pkt_t vitals;
    bool has_vitals = edge_get_vitals(&vitals);
    // ... 更新 UI
}
```

### 视图说明
根据注释，UI 包含 4 个可滑动切换的视图：
1. **Dashboard**: CSI 波形、人数、RSSI、运动能量
2. **Vitals**: 呼吸/心率波形和 BPM 数值
3. **Presence**: Occupancy 网格图
4. **System**: 系统信息（CPU、内存、运行时间等）

### 主题
- **背景**: 深色 (#0a0a0f)
- **强调色**: 青色 (#00d4ff)

---

## 关键代码路径与文件引用

### 包含关系
```
display_ui.h
└── "lvgl.h"  // LVGL 库头文件
```

### 被包含关系
```
display_ui.c        // 实现文件
display_task.c      // 调用创建和更新函数
```

---

## 依赖与外部交互

### 类型依赖
| 类型 | 来源 | 用途 |
|------|------|------|
| `lv_obj_t` | `lvgl.h` | LVGL 对象句柄 |

### 模块交互
```
┌─────────────────┐
│    display_ui.h    │ (接口定义)
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌─────────┐ ┌──────────┐
│display_ui.c│ │display_task.c│
│  (实现)   │ │  (调用方)   │
└─────────┘ └──────────┘
         │
         ▼
┌─────────────────┐
│  edge_processing  │ (数据源)
└─────────────────┘
```

---

## 风险、边界与改进建议

### 当前限制

#### 1. 无错误返回
**问题**: 函数返回 void，无法报告创建失败
**影响**: 内存不足时静默失败

#### 2. 无参数配置
**问题**: 无法自定义主题、布局或数据源
**影响**: 灵活性受限

#### 3. 依赖全局状态
**问题**: 内部调用 `edge_get_vitals()`，数据源固定
**影响**: 无法用于其他数据源

### 改进建议

#### 1. 添加错误返回
```c
esp_err_t display_ui_create(lv_obj_t *parent);
// 返回 ESP_ERR_NO_MEM 如果内存分配失败
```

#### 2. 配置结构体
```c
typedef struct {
    lv_color_t color_bg;
    lv_color_t color_accent;
    uint8_t chart_points;
    bool show_fps;
} ui_config_t;

void display_ui_create_with_config(lv_obj_t *parent, const ui_config_t *cfg);
```

#### 3. 数据源回调
```c
typedef bool (*vitals_provider_t)(edge_vitals_pkt_t *vitals);

void display_ui_set_vitals_provider(vitals_provider_t provider);
```

#### 4. 视图控制接口
```c
// 切换到指定视图
void display_ui_set_view(uint8_t view_index);  // 0-3

// 获取当前视图
uint8_t display_ui_get_current_view(void);
```

#### 5. 事件回调
```c
// 当检测到异常时通知调用方
typedef void (*ui_alert_cb_t)(const char *message);
void display_ui_set_alert_callback(ui_alert_cb_t cb);
```

### 版本信息建议
```c
#define DISPLAY_UI_VERSION_MAJOR 1
#define DISPLAY_UI_VERSION_MINOR 0

void display_ui_get_version(uint8_t *major, uint8_t *minor);
```
