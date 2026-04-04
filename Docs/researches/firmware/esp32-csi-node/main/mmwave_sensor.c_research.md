# mmwave_sensor.c 深度研究文档

## 1. 场景与职责

`mmwave_sensor.c` 实现 **ADR-063** 规范，是 ESP32-S3 CSI Node 的毫米波雷达传感器驱动模块。支持双传感器生态：

- **Seeed MR60BHA2** (60 GHz)：心率 + 呼吸 + 存在检测 + 距离测量
- **HLK-LD2410** (24 GHz)：存在检测 + 距离测量

### 核心职责
1. **自动检测**：启动时探测 UART 波特率（115200/256000）识别传感器类型
2. **协议解析**：实现两种二进制帧格式的状态机解析器
3. **数据融合**：将 mmWave 数据与 CSI 数据在边缘处理层融合
4. **模拟支持**：QEMU 模式下生成合成生命体征数据

### 运行模式
| 模式 | 条件 | 行为 |
|------|------|------|
| 真实硬件 | `!CONFIG_CSI_MOCK_ENABLED` | UART 驱动 + 自动检测 |
| 模拟模式 | `CONFIG_CSI_MOCK_ENABLED` | FreeRTOS 任务生成合成数据 |

## 2. 功能点目的

### 2.1 MR60BHA2 协议支持
基于 Seeed Arduino 库逆向的协议格式：
```
[SOF=0x01] [FrameID:2] [DataLen:2] [FrameType:2] [HdrCksum:1] [Payload:N] [DataCksum:1]
```

**帧类型：**
- `0x0A14`：呼吸率（float32 LE）
- `0x0A15`：心率（float32 LE）
- `0x0A16`：距离（range_flag + float32 LE）
- `0x0F09`：存在检测（uint8）
- `0x0A13`：相位数据（扩展）
- `0x0A04`：点云数据（扩展）

### 2.2 LD2410 协议支持
HLK 二进制协议（256000 baud）：
```
Header: 0xF4 0xF3 0xF2 0xF1
Length: uint16 LE
Data:   [0xAA] [target_state] [moving_dist LE] [energy] ...
Footer: 0xF8 0xF7 0xF6 0xF5
```

### 2.3 自动检测算法
```c
probe_sensor()
├── probe_at_baud(115200)  // MR60BHA2 优先
│   └── 检测 SOF=0x01 出现 >=3 次
└── probe_at_baud(256000)  // LD2410 备选
    └── 检测 Header 0xF4F3F2F1 出现 >=2 次
```

### 2.4 能力标志系统
```c
#define MMWAVE_CAP_HEART_RATE   (1 << 0)
#define MMWAVE_CAP_BREATHING    (1 << 1)
#define MMWAVE_CAP_PRESENCE     (1 << 2)
#define MMWAVE_CAP_DISTANCE     (1 << 3)
#define MMWAVE_CAP_FALL         (1 << 4)
#define MMWAVE_CAP_MULTI_TARGET (1 << 5)
```

## 3. 具体技术实现

### 3.1 MR60BHA2 状态机解析器

```c
typedef enum {
    MR60_WAIT_SOF,      // 等待起始字节 0x01
    MR60_READ_HEADER,   // 读取 7 字节头部（FrameID + Len + Type）
    MR60_READ_DATA,     // 读取 N 字节数据负载
    MR60_READ_DATA_CKSUM // 验证数据校验和
} mr60_parse_state_t;
```

**校验和算法**：
```c
static uint8_t mr60_calc_checksum(const uint8_t *data, uint16_t len) {
    uint8_t cksum = 0;
    for (uint16_t i = 0; i < len; i++) {
        cksum ^= data[i];  // 累加 XOR
    }
    return ~cksum;  // 按位取反
}
```

### 3.2 LD2410 状态机解析器

```c
typedef enum {
    LD_WAIT_F4, LD_WAIT_F3, LD_WAIT_F2, LD_WAIT_F1,  // Header 匹配
    LD_READ_LEN_L, LD_READ_LEN_H,                     // 长度解析
    LD_READ_DATA,                                     // 数据读取
    LD_WAIT_F8, LD_WAIT_F7, LD_WAIT_F6, LD_WAIT_F5    // Footer 匹配
} ld2410_parse_state_t;
```

### 3.3 模拟生成器（QEMU 模式）

**信号模型**：
```c
// 心率基准 + 噪声调制
float hr_noise = 2.0f * sinf(tick * 0.1f) + 0.5f * sinf(tick * 0.37f);
s_state.heart_rate_bpm = 72.0f + hr_noise;

// 呼吸基准
float br_noise = 1.0f * sinf(tick * 0.07f) + 0.3f * sinf(tick * 0.23f);
s_state.breathing_rate = 16.0f + br_noise;

// 距离波动
s_state.distance_cm = 150.0f + 20.0f * sinf(tick * 0.05f);
```

**场景测试**：tick 200-250 模拟人员离开（presence=false）

### 3.4 数据更新时序

```
UART ISR → uart_read_bytes() → mmwave_uart_task()
                                    ↓
                              根据类型分发
                                    ↓
                    ┌───────────────┼───────────────┐
                    ↓               ↓               ↓
              mr60_feed_byte()  ld2410_feed_byte()
                    ↓               ↓
              mr60_process_frame() ld2410_process_frame()
                    └───────────────┘
                            ↓
                    更新 s_state 共享状态
                            ↓
                    edge_processing.c 融合
```

## 4. 关键代码路径与文件引用

### 4.1 核心函数调用链

| 函数 | 行号 | 描述 |
|------|------|------|
| `mmwave_sensor_init()` | 473 | 公共 API：初始化 + 检测 + 启动任务 |
| `probe_sensor()` | 416 | 自动检测入口 |
| `probe_at_baud()` | 373 | 单波特率探测 |
| `mmwave_uart_task()` | 427 | UART 读取任务（Core 0） |
| `mr60_feed_byte()` | 156 | MR60 字节级解析 |
| `ld2410_feed_byte()` | 274 | LD2410 字节级解析 |
| `mmwave_sensor_get_state()` | 566 | 线程安全状态读取 |

### 4.2 文件依赖

```
mmwave_sensor.c
├── mmwave_sensor.h      # 类型定义和公共 API
├── driver/uart.h        # ESP-IDF UART 驱动（硬件模式）
├── esp_timer.h          # 时间戳获取
├── sdkconfig.h          # CONFIG_CSI_MOCK_ENABLED
└── edge_processing.h    # 数据融合目标（间接）
```

### 4.3 配置参数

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

## 5. 依赖与外部交互

### 5.1 硬件接口

| 信号 | 默认 GPIO | 说明 |
|------|-----------|------|
| UART TX | 17 | ESP32 → 传感器 RX |
| UART RX | 18 | ESP32 ← 传感器 TX |

**可配置性**：`mmwave_sensor_init(tx_pin, rx_pin)` 支持 -1 使用默认值

### 5.2 与边缘处理层交互

```c
// mmwave_sensor.h 定义共享状态结构
typedef struct {
    mmwave_type_t type;         // 传感器类型
    uint16_t      capabilities; // 能力标志
    bool          detected;     // 检测状态
    float    heart_rate_bpm;    // 心率
    float    breathing_rate;    // 呼吸率
    bool     person_present;    // 存在检测
    float    distance_cm;       // 距离
    uint8_t  target_count;      // 目标数
    uint32_t frame_count;       // 帧计数
    uint32_t error_count;       // 错误计数
    int64_t  last_update_us;    // 最后更新时间戳
} mmwave_state_t;
```

### 5.3 主程序集成

```c
// main.c:244-253
esp_err_t mmwave_ret = mmwave_sensor_init(-1, -1);
if (mmwave_ret == ESP_OK) {
    mmwave_state_t mw;
    if (mmwave_sensor_get_state(&mw)) {
        ESP_LOGI(TAG, "mmWave sensor: %s (caps=0x%04x)",
                 mmwave_type_name(mw.type), mw.capabilities);
    }
}
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 等级 | 描述 |
|------|------|------|
| 状态机重置 | 中 | 校验失败时重置到 WAIT_SOF，可能丢失帧边界 |
| 数据竞争 | 低 | `s_state` 无锁保护，但主循环读取为快照拷贝 |
| UART 溢出 | 中 | 任务延迟可能导致 UART FIFO 溢出 |
| 模拟漂移 | 低 | `sinf()` 累积误差长期可能漂移 |

### 6.2 边界条件

- **最大负载**：MR60 限制 30 字节（`MMWAVE_MR60_MAX_PAYLOAD`）
- **心率范围**：0-250 BPM（超出范围丢弃）
- **呼吸范围**：0-60 次/分钟（超出范围丢弃）
- **探测超时**：2000ms（`MMWAVE_PROBE_TIMEOUT_MS`）

### 6.3 改进建议

1. **校验和优化**：
   ```c
   // 当前：逐字节 XOR
   // 建议：使用 CRC-8 或 CRC-16 提高错误检测率
   ```

2. **帧同步恢复**：
   ```c
   // 当前：校验失败直接重置
   // 建议：增加滑动窗口搜索 SOF，减少帧丢失
   ```

3. **数据一致性**：
   ```c
   // 当前：memcpy 拷贝整个结构
   // 建议：使用版本计数器检测读取过程中的更新
   ```

4. **多目标支持**：
   ```c
   // 当前：仅支持单目标距离
   // 建议：扩展 s_state 支持多目标数组
   ```

5. **诊断增强**：
   ```c
   // 建议：添加 UART 帧错误统计、FIFO 溢出计数
   ```

6. **动态波特率**：
   ```c
   // 当前：固定 115200/256000
   // 建议：支持更多传感器（如 9600 配置模式）
   ```

### 6.4 协议扩展预留

当前解析器预留了扩展点：
- `MR60_TYPE_PHASE` (0x0A13)：相位数据
- `MR60_TYPE_POINTCLOUD` (0x0A04)：点云数据

建议实现：
```c
case MR60_TYPE_POINTCLOUD:
    // 解析多点坐标，支持多人定位
    break;
```
