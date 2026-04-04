# mmwave_sensor.c 研究文档

## 场景与职责

`mmwave_sensor.c` 实现 ADR-063 规范的 mmWave 雷达传感器驱动，负责：

- **传感器自动检测**: 在 UART 上自动识别 Seeed MR60BHA2 (60GHz) 或 HLK-LD2410 (24GHz) 传感器
- **协议解析**: 实现两种传感器的二进制帧解析（MR60BHA2 的 Seeed 协议、LD2410 的 HLK 协议）
- **状态管理**: 维护传感器状态（心率、呼吸率、存在检测、距离等）
- **QEMU 模拟**: 在 `CONFIG_CSI_MOCK_ENABLED` 模式下提供合成生命体征数据

## 功能点目的

### 1. MR60BHA2 协议解析 (Seeed 60GHz)
支持心率 + 呼吸率 + 存在检测 + 距离测量：

**帧格式**（大端序）：
```
[0]     SOF = 0x01
[1-2]   Frame ID (uint16 BE)
[3-4]   Data Length (uint16 BE)
[5-6]   Frame Type (uint16 BE)
[7]     Header Checksum = ~XOR(bytes 0..6)
[8..N]  Payload (N = data_length)
[N+1]   Data Checksum = ~XOR(payload bytes)
```

**帧类型**：
- `0x0A14`: 呼吸率 (float32 LE)
- `0x0A15`: 心率 (float32 LE)
- `0x0A16`: 距离 (uint32 range_flag + float32 distance)
- `0x0F09`: 存在检测 (uint8 present)
- `0x0A13`: 相位数据
- `0x0A04`: 点云数据

### 2. LD2410 协议解析 (HLK 24GHz)
支持存在检测 + 距离测量：

**帧格式**（小端序）：
```
Header:  0xF4 0xF3 0xF2 0xF1
Length:  uint16 LE
Data:    [type 0xAA] [target_state] [moving_dist LE] [energy] ...
Footer:  0xF8 0xF7 0xF6 0xF5
```

**目标状态**：
- 0: 无目标
- 1: 运动目标
- 2: 静止目标
- 3: 运动+静止目标

### 3. 自动波特率检测
- 先尝试 115200 baud (MR60BHA2)
- 失败后尝试 256000 baud (LD2410)
- 通过检测特征帧头（MR60 SOF=0x01 或 LD2410 header=0xF4F3F2F1）识别传感器类型

### 4. Mock 模式（QEMU 测试）
当 `CONFIG_CSI_MOCK_ENABLED` 定义时：
- 不初始化 UART
- 启动 `mock_mmwave_task` 生成合成数据
- 模拟真实生命体征变化（正弦波动）
- 支持场景测试（如 tick 200-250 模拟人员离开）

## 具体技术实现

### 关键流程

```
mmwave_sensor_init(tx_pin, rx_pin)
├── 清零状态结构体
├── #ifdef CONFIG_CSI_MOCK_ENABLED
│   └── 创建 mock_mmwave_task
└── #else
    ├── UART 驱动安装 (UART_NUM_1)
    ├── 配置默认波特率 115200
    ├── probe_sensor()          # 自动检测
    │   ├── probe_at_baud(115200)   # 检测 MR60BHA2
    │   └── probe_at_baud(256000)   # 检测 LD2410
    ├── 设置最终波特率
    ├── 设置能力标志
    └── 创建 mmwave_uart_task   # 后台解析任务
```

### 状态机实现

#### MR60BHA2 解析状态机
```c
typedef enum {
    MR60_WAIT_SOF,       // 等待 SOF=0x01
    MR60_READ_HEADER,    // 读取 7 字节头部
    MR60_READ_DATA,      // 读取 payload
    MR60_READ_DATA_CKSUM // 验证数据校验和
} mr60_parse_state_t;
```

#### LD2410 解析状态机
```c
typedef enum {
    LD_WAIT_F4, LD_WAIT_F3, LD_WAIT_F2, LD_WAIT_F1,  // 等待头部
    LD_READ_LEN_L, LD_READ_LEN_H,                    // 读取长度
    LD_READ_DATA,                                     // 读取数据
    LD_WAIT_F8, LD_WAIT_F7, LD_WAIT_F6, LD_WAIT_F5   // 等待尾部
} ld2410_parse_state_t;
```

### 关键数据结构

```c
/* 传感器类型 */
typedef enum {
    MMWAVE_TYPE_NONE = 0,
    MMWAVE_TYPE_MR60BHA2 = 1,   // Seeed 60GHz
    MMWAVE_TYPE_LD2410 = 2,     // HLK 24GHz
    MMWAVE_TYPE_MOCK = 99,      // 模拟
} mmwave_type_t;

/* 能力标志 */
#define MMWAVE_CAP_HEART_RATE   (1 << 0)
#define MMWAVE_CAP_BREATHING    (1 << 1)
#define MMWAVE_CAP_PRESENCE     (1 << 2)
#define MMWAVE_CAP_DISTANCE     (1 << 3)
#define MMWAVE_CAP_FALL         (1 << 4)
#define MMWAVE_CAP_MULTI_TARGET (1 << 5)

/* 传感器状态 */
typedef struct {
    mmwave_type_t type;
    uint16_t      capabilities;
    bool          detected;
    float         heart_rate_bpm;
    float         breathing_rate;
    bool          person_present;
    float         distance_cm;
    uint8_t       target_count;
    uint32_t      frame_count;
    uint32_t      error_count;
    int64_t       last_update_us;
} mmwave_state_t;
```

### 配置常量

```c
#define MMWAVE_UART_NUM           UART_NUM_1
#define MMWAVE_MR60_BAUD          115200
#define MMWAVE_LD2410_BAUD        256000
#define MMWAVE_BUF_SIZE           256
#define MMWAVE_TASK_STACK         4096
#define MMWAVE_TASK_PRIORITY      3
#define MMWAVE_PROBE_TIMEOUT_MS   2000
#define MMWAVE_MR60_MAX_PAYLOAD   30
```

### 校验和算法

```c
static uint8_t mr60_calc_checksum(const uint8_t *data, uint16_t len)
{
    uint8_t cksum = 0;
    for (uint16_t i = 0; i < len; i++) {
        cksum ^= data[i];
    }
    return ~cksum;
}
```

## 关键代码路径与文件引用

### 核心调用链

```
main.c:244 mmwave_sensor_init(-1, -1)
    ├── mmwave_sensor.c:475 memset(&s_state, ...)
    ├── #ifdef CONFIG_CSI_MOCK_ENABLED
    │   └── mmwave_sensor.c:483 xTaskCreatePinnedToCore(mock_mmwave_task)
    │       └── mmwave_sensor.c:316-359 生成合成数据
    └── #else
        ├── mmwave_sensor.c:508 uart_driver_install()
        ├── mmwave_sensor.c:516 probe_sensor()
        │   ├── mmwave_sensor.c:373 probe_at_baud(115200)
        │   │   ├── 检测 MR60 SOF (0x01)
        │   │   └── 检测 LD2410 header (0xF4F3F2F1)
        │   └── mmwave_sensor.c:422 probe_at_baud(256000)
        ├── mmwave_sensor.c:532 uart_set_baudrate()
        └── mmwave_sensor.c:553 xTaskCreatePinnedToCore(mmwave_uart_task)
            ├── mmwave_sensor.c:436 uart_read_bytes()
            ├── mmwave_sensor.c:443 mr60_feed_byte() 或 ld2410_feed_byte()
            │   ├── mmwave_sensor.c:156 mr60_feed_byte() [状态机]
            │   │   └── mmwave_sensor.c:105 mr60_process_frame()
            │   └── mmwave_sensor.c:274 ld2410_feed_byte() [状态机]
            │       └── mmwave_sensor.c:238 ld2410_process_frame()
            └── 更新 s_state
```

### 文件依赖关系

```
mmwave_sensor.c
├── mmwave_sensor.h      # 自身头文件
├── driver/uart.h        # ESP-IDF UART 驱动 [非 Mock]
├── esp_log.h            # 日志
├── esp_timer.h          # 时间戳
├── sdkconfig.h          # 配置宏
└── math.h               # sinf() [Mock 模式]
```

### 被调用方

```
main.c
└── mmwave_sensor_init()      # 初始化
    └── mmwave_sensor_get_state(&mw)  # 获取状态
```

## 依赖与外部交互

### ESP-IDF 依赖

| 组件 | 用途 |
|------|------|
| `driver/uart.h` | UART 驱动（非 Mock 模式） |
| `esp_log.h` | 日志输出 |
| `esp_timer.h` | 微秒级时间戳 |
| `freertos/FreeRTOS.h` | 任务创建 |

### 内部交互

| 模块 | 交互方式 |
|------|----------|
| `main.c` | 调用 `mmwave_sensor_init()` 和 `mmwave_sensor_get_state()` |
| `edge_processing.c` | 可能读取 `mmwave_state_t` 进行数据融合 |

### 硬件交互

| 硬件 | 接口 | 配置 |
|------|------|------|
| MR60BHA2 | UART1 | 115200 baud, TX=GPIO17, RX=GPIO18 (可配置) |
| LD2410 | UART1 | 256000 baud, TX=GPIO17, RX=GPIO18 (可配置) |

## 风险、边界与改进建议

### 已知风险

1. **UART 引脚硬编码**
   - 默认 TX=17, RX=18，虽可通过参数覆盖，但缺乏运行时配置机制
   - 建议：从 NVS 读取 UART 引脚配置

2. **状态机无超时保护**
   - 如果传感器发送损坏数据，状态机可能卡在中间状态
   - 建议：添加每帧超时，强制重置到 `WAIT_SOF`

3. **Mock 模式数据过于理想**
   - 正弦波模拟缺乏真实传感器的噪声和异常
   - 建议：添加更多随机扰动和异常场景

4. **LD2410 解析不完整**
   - 仅解析基本目标状态，未利用能量值等字段
   - 建议：完整解析所有可用字段

5. **无传感器故障恢复**
   - 如果传感器在运行中断开，不会尝试重新检测
   - 建议：添加心跳检测和自动重连机制

### 边界条件

| 场景 | 行为 |
|------|------|
| 未检测到传感器 | 返回 `ESP_ERR_NOT_FOUND`，卸载 UART 驱动 |
| 校验和错误 | 增加 `error_count`，丢弃帧，继续解析 |
| payload 超长 | 丢弃帧，重置状态机 |
| Mock 模式 tick 200-250 | 模拟人员离开（presence=false） |
| 心率/呼吸率越界 | 丢弃异常值（HR: 0-250, BR: 0-60） |

### 改进建议

1. **协议扩展性**
   - 当前协议解析硬编码，建议抽象为可注册协议处理器
   - 便于支持更多传感器型号

2. **数据平滑**
   - 当前直接使用原始值，建议添加滑动平均滤波
   - 减少传感器噪声影响

3. **校准机制**
   - 添加环境基线校准，提高检测精度
   - 存储校准参数到 NVS

4. **诊断接口**
   - 添加 HTTP 端点暴露传感器统计（帧率、错误率、信号质量）
   - 便于远程调试

5. **多传感器支持**
   - 当前仅支持单传感器，架构可扩展为多传感器
   - 使用 UART 多实例或 RS485 总线
