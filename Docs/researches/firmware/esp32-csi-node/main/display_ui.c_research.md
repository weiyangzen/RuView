# display_ui.c 深度研究文档

## 文件元数据
- **路径**: `firmware/esp32-csi-node/main/display_ui.c`
- **大小**: 13,843 bytes
- **所属模块**: ESP32 CSI 固件 - LVGL UI 实现
- **关联 ADR**: ADR-045 (LVGL 4-view UI)
- **UI 框架**: LVGL v8.3

---

## 场景与职责

### 核心职责
`display_ui.c` 实现 CSI 节点的完整图形用户界面：
1. **4 视图布局**: Dashboard | Vitals | Presence | System
2. **数据可视化**: CSI 波形图、生命体征图表、 occupancy 网格
3. **实时数据绑定**: 从 `edge_processing` 读取 vitals 数据
4. **主题样式**: 深色主题 + 青色强调色
5. **FPS 统计**: 内置帧率计算

### 运行场景
- **启动**: `display_ui_create()` 创建所有视图和控件
- **刷新循环**: `display_ui_update()` 每帧更新数据
- **用户交互**: 通过 `lv_tileview` 支持左右滑动切换视图

---

## 功能点目的

### 1. 四视图布局 (TileView)
**目的**: 在有限屏幕空间组织大量信息

**视图说明**:
| 视图 | 名称 | 内容 |
|------|------|------|
| 0 | Dashboard | CSI 波形图、人数、RSSI、运动能量 |
| 1 | Vitals | 呼吸/心率波形、BPM 数值 |
| 2 | Presence | 4x4 occupancy 网格、人数统计 |
| 3 | System | CPU、内存、PSRAM、WiFi RSSI、运行时间、FPS |

### 2. 主题配色
**目的**: 提供一致的视觉风格

**颜色定义**:
```c
#define COLOR_BG        lv_color_make(0x0A, 0x0A, 0x0F)  // 深黑背景
#define COLOR_CYAN      lv_color_make(0x00, 0xD4, 0xFF)  // 青色强调
#define COLOR_AMBER     lv_color_make(0xFF, 0xB0, 0x00)  // 琥珀色
#define COLOR_GREEN     lv_color_make(0x00, 0xFF, 0x80)  // 绿色
#define COLOR_RED       lv_color_make(0xFF, 0x40, 0x40)  // 红色
#define COLOR_DIM       lv_color_make(0x30, 0x30, 0x40)  // 暗灰
```

### 3. 数据可视化组件

#### CSI 波形图 (Dashboard)
- 类型: LVGL Line Chart
- 点数: 60
- Y 范围: 0-100 (运动能量缩放)
- 颜色: 青色

#### 生命体征图 (Vitals)
- 类型: 双系列 Line Chart
- 呼吸系列: 青色，Y 范围 0-120
- 心率系列: 琥珀色，Y 范围 0-120

#### Occupancy 网格 (Presence)
- 布局: 4x4 单元格
- 单元格大小: 50x45 像素
- 颜色映射:
  - 绿色: 低运动能量 (< 2.0)
  - 琥珀色: 中运动能量 (2.0-5.0)
  - 红色: 高运动能量 (> 5.0)

### 4. 数据绑定
**目的**: 从边缘处理模块获取实时数据

**数据源**:
```c
edge_vitals_pkt_t vitals;
bool has_vitals = edge_get_vitals(&vitals);

edge_person_vitals_t persons[EDGE_MAX_PERSONS];
uint8_t n_active = 0;
edge_get_multi_person(persons, &n_active);
```

**数据映射**:
| UI 元素 | 数据源 | 转换 |
|---------|--------|------|
| 人数 | vitals.n_persons | 直接显示 |
| RSSI | vitals.rssi | 直接显示 |
| 运动能量 | vitals.motion_energy | 直接显示 |
| 呼吸 BPM | vitals.breathing_rate | /100 |
| 心率 BPM | vitals.heartrate | /10000 |

### 5. FPS 计算
**目的**: 监控系统性能

**实现**:
```c
static uint32_t s_frame_count = 0;
static uint32_t s_last_fps_time = 0;
static uint32_t s_current_fps = 0;

s_frame_count++;
uint32_t now_ms = (uint32_t)(esp_timer_get_time() / 1000);
if (now_ms - s_last_fps_time >= 1000) {
    s_current_fps = s_frame_count;
    s_frame_count = 0;
    s_last_fps_time = now_ms;
}
```

---

## 具体技术实现

### 关键数据结构

```c
// 视图句柄
static lv_obj_t *s_tileview = NULL;

// Dashboard 控件
static lv_obj_t *s_dash_chart = NULL;
static lv_chart_series_t *s_csi_series = NULL;
static lv_obj_t *s_dash_persons = NULL;
static lv_obj_t *s_dash_rssi = NULL;
static lv_obj_t *s_dash_motion = NULL;

// Vitals 控件
static lv_obj_t *s_vital_chart = NULL;
static lv_chart_series_t *s_breath_series = NULL;
static lv_chart_series_t *s_hr_series = NULL;
static lv_obj_t *s_vital_bpm_br = NULL;
static lv_obj_t *s_vital_bpm_hr = NULL;

// Presence 网格
#define GRID_COLS 4
#define GRID_ROWS 4
static lv_obj_t *s_grid_cells[GRID_COLS * GRID_ROWS];
static lv_obj_t *s_presence_label = NULL;

// System 控件
static lv_obj_t *s_sys_cpu, *s_sys_heap, *s_sys_psram;
static lv_obj_t *s_sys_rssi, *s_sys_uptime, *s_sys_fps, *s_sys_node;

// 样式
static lv_style_t s_style_bg;
static lv_style_t s_style_label;
static lv_style_t s_style_label_big;
```

### 关键流程

#### UI 创建流程
```
display_ui_create()
├── init_styles()           // 初始化共享样式
├── s_tileview = lv_tileview_create()
├── create_dashboard(t0)    // 视图 0
│   ├── 创建标题标签
│   ├── 创建 CSI 图表
│   └── 创建统计面板
├── create_vitals(t1)       // 视图 1
│   ├── 创建标题标签
│   ├── 创建双系列图表
│   └── 创建 BPM 标签
├── create_presence(t2)     // 视图 2
│   ├── 创建标题标签
│   ├── 创建 4x4 网格单元格
│   └── 创建人数标签
└── create_system(t3)       // 视图 3
    ├── 创建标题标签
    └── 创建系统信息面板
```

#### UI 更新流程
```
display_ui_update()
├── 更新 FPS 计数
├── edge_get_vitals()       // 获取 vitals 数据
├── edge_get_multi_person() // 获取多人数据
├── 更新 Dashboard
│   ├── lv_chart_set_next_value()  // CSI 波形
│   ├── lv_label_set_text()        // 人数
│   └── lv_label_set_text()        // RSSI, 运动能量
├── 更新 Vitals
│   ├── lv_chart_set_next_value()  // 呼吸波形
│   ├── lv_chart_set_next_value()  // 心率波形
│   └── lv_label_set_text()        // BPM 数值
├── 更新 Presence
│   ├── lv_obj_set_style_bg_color() // 网格颜色
│   └── lv_label_set_text()         // 人数
└── 更新 System
    ├── esp_get_free_heap_size()    // 堆内存
    ├── heap_caps_get_free_size()   // PSRAM
    └── esp_timer_get_time()        // 运行时间
```

### 数据转换细节

#### 呼吸率转换
```c
// 固定点格式: BPM * 100
int br = (int)(vitals.breathing_rate / 100);
```

#### 心率转换
```c
// 固定点格式: BPM * 10000
int hr = (int)(vitals.heartrate / 10000);
```

#### Occupancy 网格颜色逻辑
```c
uint8_t active_cells = (uint8_t)(energy * 2);
for (int i = 0; i < GRID_COLS * GRID_ROWS; i++) {
    if (i < active_cells) {
        if (energy > 5.0f) color = COLOR_RED;
        else if (energy > 2.0f) color = COLOR_AMBER;
        else color = COLOR_GREEN;
    } else {
        color = COLOR_DIM;
    }
}
```

---

## 关键代码路径与文件引用

### 内部调用图
```
display_ui.c
├── display_ui_create() [由 display_task.c 调用]
│   ├── init_styles()
│   ├── make_tile() x4
│   ├── create_dashboard()
│   ├── create_vitals()
│   ├── create_presence()
│   └── create_system()
│
└── display_ui_update() [由 display_task.c 每帧调用]
    ├── edge_get_vitals() → edge_processing.c
    ├── edge_get_multi_person() → edge_processing.c
    └── 各种 lv_xxx() 更新函数
```

### 依赖文件
| 文件 | 用途 |
|------|------|
| `display_ui.h` | 接口声明 |
| `nvs_config.h` | 获取 node_id |
| `edge_processing.h` | Vitals 数据结构和获取函数 |
| `lvgl.h` | LVGL 库 |
| `esp_timer.h` | 时间戳获取 |
| `esp_heap_caps.h` | PSRAM 查询 |

### 外部 API
| API | 来源 | 用途 |
|-----|------|------|
| `lv_tileview_create()` | LVGL | 创建滑动视图容器 |
| `lv_chart_create()` | LVGL | 创建波形图表 |
| `lv_chart_add_series()` | LVGL | 添加数据系列 |
| `lv_chart_set_next_value()` | LVGL | 推送新数据点 |
| `lv_label_create()` | LVGL | 创建文本标签 |
| `lv_obj_set_style_bg_color()` | LVGL | 设置背景色 |
| `edge_get_vitals()` | edge_processing | 获取生命体征 |
| `edge_get_multi_person()` | edge_processing | 获取多人数据 |

---

## 依赖与外部交互

### 上游依赖（调用本模块）
- `display_task.c`: 调用 `display_ui_create()` 和 `display_ui_update()`

### 下游依赖（本模块调用）
| 模块 | 函数 | 说明 |
|------|------|------|
| edge_processing | `edge_get_vitals()` | 获取最新 vitals 数据 |
| edge_processing | `edge_get_multi_person()` | 获取多人 vitals |

### 全局状态依赖
```c
extern nvs_config_t g_nvs_config;  // 获取 node_id
```

### 条件编译
```c
#if CONFIG_DISPLAY_ENABLE
// 完整实现
#else
// 空实现或省略
#endif
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 硬编码布局参数
**风险**: 网格大小、图表点数等硬编码
**影响**: 更换分辨率需要修改多处代码
**代码位置**: 第 38, 57-59, 184-186 行

#### 2. 无数据有效性检查
**风险**: `has_vitals` 为 false 时仍可能访问 vitals 字段
**影响**: 显示过时或无效数据
**缓解**: 当前用条件判断包裹，但逻辑较分散

#### 3. 运动能量到网格映射简单
**风险**: `energy * 2` 的线性映射可能不符合实际感知
**影响**: 可视化效果与实际 presence 不完全对应

#### 4. 静态缓冲区
**风险**: 大量静态 LVGL 对象句柄
**影响**: 内存占用固定，无法动态释放

### 边界条件

| 边界 | 处理 |
|------|------|
| vitals.n_persons > 9 | 显示可能溢出 |
| 运动能量 > 10 | 网格计算溢出保护 |
| 呼吸率 > 120 | 图表截断到 120 |
| 心率 > 120 | 图表截断到 120 |
| 运行时间 > 99 小时 | 显示格式仍正确 |

### 改进建议

#### 1. 布局配置外部化
```c
typedef struct {
    uint16_t chart_points;      // 60
    uint8_t grid_cols;          // 4
    uint8_t grid_rows;          // 4
    lv_color_t color_accent;    // COLOR_CYAN
} ui_layout_config_t;
```

#### 2. 数据缓存和插值
```c
// 当数据更新频率低于 UI 刷新率时进行插值
static edge_vitals_pkt_t s_last_vitals;
static float s_interpolated_motion;
```

#### 3. 告警显示
```c
// 当检测到跌倒或异常生命体征时显示告警
void display_ui_show_alert(const char *message, lv_color_t color);
```

#### 4. 配置菜单
```c
// 添加设置视图，允许调整阈值等参数
static void create_settings(lv_obj_t *tile);
```

#### 5. 历史数据图表
```c
// 添加长时间趋势图表（如 1 小时心率趋势）
#define HISTORY_POINTS 3600  // 1 小时 @ 1Hz
static lv_coord_t s_hr_history[HISTORY_POINTS];
```

#### 6. 触摸交互增强
```c
// 点击单元格显示详细信息
static void grid_cell_event_cb(lv_event_t *e);
```

### 性能优化建议

#### 减少不必要的重绘
```c
// 只在数据变化时更新标签
static float s_last_motion = -1;
if (fabs(vitals.motion_energy - s_last_motion) > 0.1) {
    lv_label_set_text(s_dash_motion, buf);
    s_last_motion = vitals.motion_energy;
}
```

#### 批量样式更新
```c
// 使用 lv_obj_invalidate() 批量触发重绘
lv_obj_invalidate(s_tileview);
```

### 性能特征
- **UI 创建时间**: ~100ms
- **每帧更新耗时**: ~5-10ms
- **内存占用**: ~20KB (LVGL 对象 + 图表缓冲区)
- **图表数据点**: 60 点 x 3 系列 = 180 个 lv_coord_t
