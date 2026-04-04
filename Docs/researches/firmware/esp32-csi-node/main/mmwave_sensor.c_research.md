# mmwave_sensor.c 深度研究文档

## 场景与职责

`mmwave_sensor.c` 实现了 ADR-063 规范的 mmWave 传感器 UART 驱动，支持两种主流毫米波雷达模块的自动检测和数据解析：
- **Seeed MR60BHA2** (60 GHz): 支持心率、呼吸、存在检测、距离测量
- **HLK-LD2410** (24 GHz): 支持存在检测和距离测量

该模块在启动时自动探测 UART 总线上的传感器类型，启动专用解析任务，并提供线程安全的状态查询接口。

**核心定位**: 传感器驱动 + 协议解析器 + 状态管理器

## 功能点目的

### 1. 传感器自动检测
- 在 115200 baud 探测 MR60BHA2 特征帧头 (0x01 SOF)
- 在 256000 baud 探测 LD2410 特征帧头 (0xF4F3F2F1)
- 超时机制避免无限阻塞（默认 2000ms）

### 2. 协议解析
- **MR60BHA2**: 实现 Seeed 官方协议，支持校验和验证
  - 呼吸帧 (0x0A14): float32 呼吸率
  - 心率帧 (0x0A15): float32 心率
  - 距离帧 (0x0A16): 距离标志 + float32 距离值
  - 存在帧 (0x0F09): 布尔存在状态
  
- **LD2410**: 实现 HLK 二进制协议
  - 目标状态、移动距离、静态距离解析
  - 4 字节帧头/帧尾同步

### 3. 模拟数据生成 (QEMU)
- 当 `CONFIG_CSI_MOCK_ENABLED` 定义时，生成合成生命体征数据
- 支持场景测试：人员离开模拟（tick 200-250）
- 正弦波模拟呼吸和心率变化

### 4. 状态管理
- 维护 `mmwave_state_t` 结构体记录传感器状态
- 线程安全的状态拷贝接口
- 错误计数和帧计数统计

## 具体技术实现

### 关键流程

**初始化流程**:
```
mmwave_sensor_init(tx_pin, rx_pin)
├── 重置状态结构
├── #ifdef CONFIG_CSI_MOCK_ENABLED
│   └── 创建 mock_mmwave_task 任务
└── #else
    ├── 安装 UART 驱动 (UART_NUM_1)
    ├── probe_sensor()              # 自动检测
    │   ├── probe_at_baud(115200)   # 检测 MR60BHA2
    │   └── probe_at_baud(256000)   # 检测 LD2410
    ├── 设置检测到的波特率
    ├── 配置能力标志
    └── 创建 mmwave_uart_task 任务
```

**MR60BHA2 解析状态机**:
```
MR60_WAIT_SOF → MR60_READ_HEADER → MR60_READ_DATA → MR60_READ_DATA_CKSUM
     ↑___________________________________________________________|
```

**LD2410 解析状态机**:
```
LD_WAIT_F4 → LD_WAIT_F3 → LD_WAIT_F2 → LD_WAIT_F1 → LD_READ_LEN_L → LD_READ_LEN_H
    ↑_________________________________________________________________________|
    └→ LD_READ_DATA → LD_WAIT_F8 → LD_WAIT_F7 → LD_WAIT_F6 → LD_WAIT_F5
```

### 数据结构

**MR60BHA2 解析器状态**:
```c
typedef struct {
    mr60_parse_state_t state;    // 当前解析状态
    uint8_t  header[8];          // 完整帧头缓冲区
    uint8_t  hdr_idx;            // 帧头索引
    uint16_t data_len;           // 数据长度
    uint16_t frame_type;         // 帧类型
    uint16_t data_idx;           // 数据索引
    uint8_t  data[MMWAVE_BUF_SIZE];  // 数据缓冲区
} mr60_parser_t;
```

**LD2410 解析器状态**:
```c
typedef struct {
    ld2410_parse_state_t state;  // 解析状态
    uint16_t data_len;           // 数据长度
    uint16_t data_idx;           // 数据索引
    uint8_t  data[MMWAVE_BUF_SIZE];  // 数据缓冲区
} ld2410_parser_t;
```

**共享状态** (`mmwave_state_t`):
```c
typedef struct {
    mmwave_type_t type;          // 传感器类型
    uint16_t      capabilities;  // 能力标志位
    bool          detected;      // 检测状态
    float    heart_rate_bpm;     // 心率 (BPM)
    float    breathing_rate;     // 呼吸率 (次/分钟)
    bool     person_present;     // 人员存在
    float    distance_cm;        // 距离 (厘米)
    uint8_t  target_count;       // 目标数量
    uint32_t frame_count;        // 帧计数
    uint32_t error_count;        // 错误计数
    int64_t  last_update_us;     // 最后更新时间戳
} mmwave_state_t;
```

### 协议细节

**MR60BHA2 帧格式**:
```
[0]     SOF = 0x01
[1-2]   Frame ID (uint16, big-endian)
[3-4]   Data Length (uint16, big-endian)
[5-6]   Frame Type (uint16, big-endian)
[7]     Header Checksum = ~XOR(bytes 0..6)
[8..N]  Payload (N = data_length)
[N+1]   Data Checksum = ~XOR(payload bytes)
```

**帧类型定义**:
```c
#define MR60_TYPE_BREATHING     0x0A14
#define MR60_TYPE_HEARTRATE     0x0A15
#define MR60_TYPE_DISTANCE      0x0A16
#define MR60_TYPE_PRESENCE      0x0F09
#define MR60_TYPE_PHASE         0x0A13
#define MR60_TYPE_POINTCLOUD    0x0A04
```

**LD2410 帧格式**:
```
Header:  0xF4 0xF3 0xF2 0xF1
Length:  uint16 LE
Data:    [type 0xAA] [target_state] [moving_dist LE] [energy] ...
Footer:  0xF8 0xF7 0xF6 0xF5
```

**校验和算法**:
```c
static uint8_t mr60_calc_checksum(const uint8_t *data, uint16_t len) {
    uint8_t cksum = 0;
    for (uint16_t i = 0; i < len; i++) {
        cksum ^= data[i];
    }
    return ~cksum;
}
```

### 配置常量

```c
#define MMWAVE_UART_NUM           UART_NUM_1    // UART 端口
#define MMWAVE_MR60_BAUD          115200        // MR60BHA2 波特率
#define MMWAVE_LD2410_BAUD        256000        // LD2410 波特率
#define MMWAVE_BUF_SIZE           256           // 缓冲区大小
#define MMWAVE_TASK_STACK         4096          // 任务栈大小
#define MMWAVE_TASK_PRIORITY      3             // 任务优先级
#define MMWAVE_PROBE_TIMEOUT_MS   2000          // 探测超时
#define MMWAVE_MR60_MAX_PAYLOAD   30            // 最大负载
```

## 关键代码路径与文件引用

### 头文件依赖
```c
#include "mmwave_sensor.h"      // 自身头文件
#include "freertos/FreeRTOS.h"  // RTOS
#include "freertos/task.h"      // 任务管理
#include "esp_log.h"            // 日志
#include "esp_timer.h"          // 时间戳
#include "driver/uart.h"        // UART 驱动（非模拟模式）
```

### 调用关系

**被调用方** (导出 API):
- `mmwave_sensor_init()` - 主程序初始化时调用 (`main.c:244`)
- `mmwave_sensor_get_state()` - 边缘处理任务调用 (`edge_processing.c`)
- `mmwave_type_name()` - 日志输出和状态显示

**调用方** (依赖模块):
- `edge_processing.c` - 融合 mmWave 数据到生命体征包
- `main.c` - 初始化传感器并显示状态

### 与边缘处理的集成

边缘处理模块通过 `mmwave_sensor_get_state()` 获取 mmWave 数据，与 CSI 数据融合：
```c
// edge_processing.c 中
mmwave_state_t mw;
if (mmwave_sensor_get_state(&mw)) {
    // 融合 mmWave 心率和 CSI 数据
    // 生成 edge_fused_vitals_pkt_t 包
}
```

## 依赖与外部交互

### 硬件依赖
- **UART1**: 固定使用 UART_NUM_1
- **GPIO**: 默认 TX=GPIO17, RX=GPIO18（可配置）
- **传感器**: MR60BHA2 或 LD2410 通过 UART 连接

### ESP-IDF 依赖
- `driver/uart.h` - UART 驱动 API
- `freertos/task.h` - 任务创建和管理
- `esp_timer.h` - 微秒级时间戳

### 条件编译
```c
#ifndef CONFIG_CSI_MOCK_ENABLED
#include "driver/uart.h"
#endif
```

模拟模式下完全绕过 UART 驱动，使用 FreeRTOS 任务生成合成数据。

## 风险、边界与改进建议

### 已知风险

1. **UART 缓冲区溢出**
   - 风险: 高帧率数据可能导致 UART FIFO 溢出
   - 缓解: 256 字节缓冲区 + 100ms 读取超时
   - 建议: 增加流控或增大缓冲区

2. **解析状态机死锁**
   - 风险: 错误的字节序列可能导致解析器卡在非初始状态
   - 缓解: 校验和失败时重置到 WAIT_SOF 状态
   - 建议: 添加看门狗超时重置机制

3. **浮点数据字节序**
   - 风险: MR60BHA2 使用 little-endian float，与 ESP32 匹配
   - 注意: 若传感器固件变更字节序，解析将出错

4. **任务优先级倒置**
   - 风险: 优先级 3 的解析任务可能被高优先级任务饿死
   - 建议: 根据系统负载调整优先级

### 边界条件

| 场景 | 处理 |
|------|------|
| 无传感器连接 | 返回 ESP_ERR_NOT_FOUND，UART 驱动卸载 |
| 传感器断开 | 解析器持续运行，数据不再更新 |
| 校验和错误 | 增加 error_count，丢弃帧 |
| 数据长度超限 | 重置解析器，丢弃帧 |
| 心率/呼吸率越界 | 过滤异常值（0-250 BPM 范围检查） |

### 改进建议

1. **热插拔支持**
   - 实现传感器断开检测（超时机制）
   - 支持运行时重新探测和切换传感器类型

2. **数据平滑**
   - 添加卡尔曼滤波或滑动平均处理心率/呼吸率
   - 减少传感器噪声引起的抖动

3. **多传感器支持**
   - 扩展支持同时连接多个 mmWave 传感器
   - 通过不同的 UART 端口或地址区分

4. **诊断接口**
   - 添加原始帧转储功能（调试模式）
   - 暴露解析器状态和错误统计

5. **功耗优化**
   - 实现传感器休眠/唤醒控制
   - 根据存在状态动态调整采样率

6. **协议扩展**
   - 支持 MR60BHA2 的点云数据 (0x0A04)
   - 支持相位数据 (0x0A13) 用于更精确的呼吸检测
