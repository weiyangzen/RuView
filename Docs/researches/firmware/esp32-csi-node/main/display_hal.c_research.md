# display_hal.c 深度研究文档

## 文件元数据
- **路径**: `firmware/esp32-csi-node/main/display_hal.c`
- **大小**: 12,535 bytes
- **所属模块**: ESP32 CSI 固件 - 显示硬件抽象层
- **关联 ADR**: ADR-045 (SH8601 QSPI AMOLED 显示)
- **硬件目标**: Waveshare ESP32-S3-Touch-AMOLED-1.8 (SH8601 368x448)

---

## 场景与职责

### 核心职责
`display_hal.c` 提供 AMOLED 显示屏和触摸控制器的底层硬件驱动：
1. **QSPI 显示接口**: 通过 QSPI 与 SH8601 显示控制器通信
2. **I2C 总线管理**: 共享 I2C 总线用于 TCA9554 I/O 扩展器和 FT3168 触摸芯片
3. **显示电源控制**: 通过 TCA9554 控制显示屏上电/复位时序
4. **触摸输入读取**: FT3168 触摸控制器初始化和坐标读取
5. **亮度控制**: 通过 MIPI DCS 命令调节显示亮度

### 运行场景
- **正常启动**: 初始化 I2C → 电源时序 → QSPI → 发送初始化序列 → 绘制测试图案
- **无硬件检测**: 如果 TCA9554 或 SPI 初始化失败，返回 ESP_ERR_NOT_FOUND
- **运行时绘制**: 通过 `display_hal_draw()` 更新显示区域
- **触摸交互**: 通过 `display_hal_touch_read()` 获取触摸坐标

---

## 功能点目的

### 1. QSPI 显示驱动
**目的**: 高速传输显示数据到 SH8601 控制器

**技术要点**:
- 使用 ESP-IDF `esp_lcd_panel_io_spi` 组件
- QSPI 模式 (quad_mode=true): 4 线数据传输
- 40MHz 时钟频率
- 32 位命令格式: `[opcode(8) | dcs_cmd(16) | 0x00(8)]`

### 2. I2C 总线共享
**目的**: 单一 I2C 总线服务多个设备

**设备列表**:
| 设备 | 地址 | 用途 |
|------|------|------|
| TCA9554 | 0x20 | I/O 扩展器，控制显示电源/复位 |
| FT3168 | 0x38 | 电容触摸控制器 |

**配置**:
- I2C 主模式，400kHz 频率
- SDA=GPIO15, SCL=GPIO14

### 3. 显示电源时序
**目的**: 确保 SH8601 正确上电和复位

**时序**:
```
1. 配置 TCA9554 引脚 0,1,2 为输出
2. 引脚设为 LOW (复位状态) → 延迟 200ms
3. 引脚设为 HIGH (上电 + 释放复位) → 延迟 200ms
```

### 4. SH8601 初始化序列
**目的**: 配置显示控制器工作参数

**关键命令**:
| 命令 | 参数 | 说明 |
|------|------|------|
| 0x11 | - | Sleep Out (退出睡眠) |
| 0x44 | 0x01, 0xD1 | 设置部分显示区域 |
| 0x35 | 0x00 | 开启 Tearing Effect |
| 0x2A | 0x00,0x00,0x01,0x6F | CASET: 列地址 0-367 |
| 0x2B | 0x00,0x00,0x01,0xBF | RASET: 行地址 0-447 |
| 0x51 | 0x00-0xFF | 亮度设置 |
| 0x29 | - | Display ON |

### 5. 触摸输入处理
**目的**: 获取用户触摸输入

**实现**:
- 读取 FT3168 寄存器 0x01 (触摸状态)
- 解析坐标数据: X = ((buf[2] & 0x0F) << 8) | buf[3]
- 支持单点和双点检测

---

## 具体技术实现

### 关键数据结构

```c
// QSPI 引脚定义
#define DISP_QSPI_CS   12
#define DISP_QSPI_CLK  11
#define DISP_QSPI_D0   4
#define DISP_QSPI_D1   5
#define DISP_QSPI_D2   6
#define DISP_QSPI_D3   7

// I2C 配置
#define I2C_SDA        15
#define I2C_SCL        14
#define I2C_MASTER_FREQ_HZ 400000

// 显示分辨率
#define DISP_H_RES     368
#define DISP_V_RES     448

// 初始化命令结构
typedef struct {
    uint8_t cmd;
    uint8_t data[4];
    uint8_t data_len;
    uint16_t delay_ms;
} sh8601_init_cmd_t;
```

### 关键流程

#### 显示初始化流程
```
display_hal_init_panel()
├── init_i2c_bus()
│   └── i2c_driver_install()
├── tca9554_init_display_power()
│   ├── 配置引脚为输出
│   ├── 拉低复位 (200ms)
│   └── 拉高上电 (200ms)
├── spi_bus_initialize(SPI2_HOST)
├── esp_lcd_new_panel_io_spi()
├── send_init_sequence()
│   └── 遍历 sh8601_init_cmds[]
└── 绘制测试图案 (青色顶部条)
```

#### 绘制流程
```
display_hal_draw(x1, y1, x2, y2, color_data)
├── 坐标对齐到偶数 (SH8601 要求)
├── panel_write_cmd(0x2A, caset)  // 设置列范围
├── panel_write_cmd(0x2B, raset)  // 设置行范围
└── panel_write_color(color_data) // 发送像素数据
```

#### QSPI 命令编码
```c
// 写命令: opcode=0x02
uint32_t lcd_cmd = (0x02 << 24) | (dcs_cmd << 8);

// 写颜色: opcode=0x32 (RAMWR = 0x2C)
uint32_t lcd_cmd = (0x32 << 24) | (0x2C << 8);
```

### 32 位命令格式详解
```
[31:24] = QSPI Opcode
    0x02 = Write Command
    0x32 = Write Color (Quad)
[23:8]  = DCS Command
    0x2A = CASET (Column Address Set)
    0x2B = RASET (Row Address Set)
    0x2C = RAMWR (Memory Write)
[7:0]   = Reserved (0x00)
```

---

## 关键代码路径与文件引用

### 内部调用图
```
display_hal.c
├── display_hal_init_panel()
│   ├── init_i2c_bus()
│   ├── tca9554_init_display_power()
│   ├── spi_bus_initialize()
│   ├── esp_lcd_new_panel_io_spi()
│   ├── send_init_sequence()
│   └── 绘制测试图案
├── display_hal_draw()
│   ├── panel_write_cmd(0x2A)
│   ├── panel_write_cmd(0x2B)
│   └── panel_write_color()
├── display_hal_init_touch()
│   ├── init_i2c_bus()
│   ├── gpio_config()
│   └── i2c_read_reg(0xA8)  // 读取 Chip ID
└── display_hal_touch_read()
    └── i2c_read_reg(0x01)  // 读取触摸数据
```

### 依赖文件
| 文件 | 用途 |
|------|------|
| `display_hal.h` | 接口声明 |
| `sdkconfig.h` | CONFIG_DISPLAY_ENABLE 检查 |

### 外部 ESP-IDF API
| API | 用途 |
|-----|------|
| `i2c_driver_install()` | I2C 总线初始化 |
| `i2c_master_cmd_begin()` | I2C 命令执行 |
| `spi_bus_initialize()` | SPI/QSPI 总线初始化 |
| `esp_lcd_new_panel_io_spi()` | LCD Panel IO 创建 |
| `esp_lcd_panel_io_tx_param()` | 发送 DCS 命令 |
| `esp_lcd_panel_io_tx_color()` | 发送像素数据 |
| `gpio_config()` | GPIO 配置 |
| `heap_caps_malloc()` | DMA 内存分配 |

---

## 依赖与外部交互

### 上游依赖（调用本模块）
- `display_task.c`: 调用 `display_hal_init_panel()`, `display_hal_draw()`, `display_hal_init_touch()`

### 硬件依赖
| 组件 | 型号 | 接口 | 地址 |
|------|------|------|------|
| 显示控制器 | SH8601 | QSPI | - |
| I/O 扩展器 | TCA9554 | I2C | 0x20 |
| 触摸控制器 | FT3168 | I2C | 0x38 |

### 条件编译
```c
#if CONFIG_DISPLAY_ENABLE
// 全部实现
#else
// 空实现
#endif
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 硬编码引脚配置
**风险**: 引脚号硬编码，无法适配不同硬件板
**影响**: 更换硬件需要重新编译
**代码位置**: 第 34-44 行

#### 2. TCA9554 可选依赖
**风险**: TCA9554 初始化失败不会阻止继续初始化
**影响**: 如果显示确实需要 TCA9554 供电，后续会失败
**当前行为**: 记录警告，继续执行

#### 3. I2C 地址冲突
**风险**: TCA9554 (0x20) 和 FT3168 (0x38) 地址固定
**影响**: 如果总线上有其他设备使用相同地址会冲突

#### 4. 无显示检测机制
**风险**: 无法检测 SH8601 是否真正响应
**影响**: 初始化可能"成功"但实际无显示
**缓解**: 通过测试图案视觉确认

### 边界条件

| 边界 | 处理 |
|------|------|
| 坐标奇数 | 强制对齐到偶数 |
| 坐标越界 | 截断到 DISP_H_RES/DISP_V_RES |
| 未初始化调用 draw | 静默返回 |
| 触摸无数据 | 返回 false |
| 亮度 > 100 | 强制设为 100 |

### 改进建议

#### 1. 引脚配置外部化
```c
// 建议: 从 NVS 或 Kconfig 读取引脚配置
typedef struct {
    int qspi_cs, qspi_clk, qspi_d0, qspi_d1, qspi_d2, qspi_d3;
    int i2c_sda, i2c_scl;
    int touch_int;
} display_pin_config_t;
```

#### 2. 显示检测
```c
// 建议: 读取 SH8601 的 ID 寄存器验证存在
esp_err_t display_hal_probe(void);
```

#### 3. 错误恢复
```c
// 建议: 添加显示复位和重新初始化功能
esp_err_t display_hal_reset(void);
```

#### 4. 批量绘制优化
```c
// 建议: 支持脏矩形合并，减少 SPI 传输次数
void display_hal_batch_begin(void);
void display_hal_batch_end(void);
```

#### 5. 触摸校准
```c
// 建议: 支持触摸屏坐标校准
typedef struct {
    int16_t x_min, x_max, y_min, y_max;
} touch_calibration_t;
```

### 性能特征
- **SPI 时钟**: 40MHz
- **理论带宽**: 40Mbit/s = 5MB/s
- **全屏刷新**: 368*448*2/5M ≈ 66ms (约 15fps 理论值)
- **I2C 频率**: 400kHz
- **触摸读取延迟**: < 1ms
