# mmwave_sensor.c 研究报告

## 场景与职责

`mmwave_sensor.c` 实现 ADR-063 规范，是 ESP32-S3 CSI Node 的毫米波雷达传感器驱动模块。核心场景包括：

1. **多传感器自动检测**：启动时自动探测连接的 mmWave 传感器类型
2. **双协议支持**：同时支持 Seeed MR60BHA2 (60GHz) 和 HLK-LD2410 (24GHz)
3. **UART 数据解析**：实时解析传感器二进制帧协议
4. **传感器融合**：为边缘处理层提供补充的人体存在和生命体征数据
5. **QEMU 模拟支持**：在无硬件环境下生成合成 mmWave 数据

该模块作为 CSI 数据的补充数据源，在 WiFi CSI 信号质量不佳时提供可靠的 presence 检测和距离测量。

## 功能点目的

### 1. 传感器自动检测 (`probe_sensor`)
- **目的**：无需手动配置，自动识别连接的传感器型号
- **策略**：
  - 先尝试 115200 baud（MR60BHA2）
  - 再尝试 256000 baud（LD2410）
- **检测逻辑**：统计特定帧头出现频率（MR60: 0x01 SOF, LD2410: 0xF4F3F2F1）

### 2. MR60BHA2 协议解析器
- **帧格式**：
  ```
  [0]     SOF = 0x01
  [1-2]   Frame ID (uint16 BE)
  [3-4]   Data Length (uint16 BE)
  [5-6]   Frame Type (uint16 BE)
  [7]     Header Checksum = ~XOR(bytes 0..6)
  [8..N]  Payload (N = data_length)
  [N+1]   Data Checksum = ~XOR(payload)
  ```
- **帧类型**：
  - `0x0A14`: 呼吸率
  - `0x0A15`: 心率
  - `0x0A16`: 距离
  - `0x0F09`: 存在检测
  - `0x0A13`: 相位数据
  - `0x0A04`: 点云数据

### 3. LD2410 协议解析器
- **帧格式**：
  ```
  Header: 0xF4 0xF3 0xF2 0xF1
  Length: uint16 LE
  Data:   [type 0xAA] [target_state] [moving_dist LE] [energy] ...
  Footer: 0xF8 0xF7 0xF6 0xF5
  ```
- **目标状态**：0=无人, 1=运动目标, 2=静止目标, 3=同时存在

### 4. 状态机解析器
- **MR60 解析状态**：`MR60_WAIT_SOF → MR60_READ_HEADER → MR60_READ_DATA → MR60_READ_DATA_CKSUM`
- **LD2410 解析状态**：10 状态顺序机处理 4 字节帧头/帧尾

### 5. 模拟数据生成器 (`mock_mmwave_task`)
- **目的**：QEMU 环境下测试 mmWave 融合逻辑
- **信号模型**：
  - 心率基线 72 BPM + 正弦噪声
  - 呼吸率基线 16 次/分 + 正弦噪声
  - 距离 150cm ± 20cm 波动
- **场景模拟**：tick 200-250 模拟人员离开

## 具体技术实现

### 关键数据结构

```c
/* 传感器类型枚举 */
typedef enum {
    MMWAVE_TYPE_NONE      = 0,   /* 未检测到 */
    MMWAVE_TYPE_MR60BHA2  = 1,   /* Seeed 60GHz */
    MMWAVE_TYPE_LD2410    = 2,   /* HLK 24GHz */
    MMWAVE_TYPE_MOCK      = 99,  /* 模拟模式 */
} mmwave_type_t;

/* 能力标志位 */
#define MMWAVE_CAP_HEART_RATE   (1 << 0)
#define MMWAVE_CAP_BREATHING    (1 << 1)
#define MMWAVE_CAP_PRESENCE     (1 << 2)
#define MMWAVE_CAP_DISTANCE     (1 << 3)
#define MMWAVE_CAP_FALL         (1 << 4)
#define MMWAVE_CAP_MULTI_TARGET (1 << 5)

/* 共享状态结构 */
typedef struct {
    mmwave_type_t type;          /* 检测到的传感器类型 */
    uint16_t      capabilities;  /* 能力标志位 */
    bool          detected;      /* 是否检测到传感器 */
    float    heart_rate_bpm;     /* 心率 (MR60BHA2) */
    float    breathing_rate;     /* 呼吸率 (MR60BHA2) */
    bool     person_present;     /* 人员存在 */
    float    distance_cm;        /* 距离 (cm) */
    uint8_t  target_count;       /* 目标数量 */
    uint32_t frame_count;        /* 帧计数 */
    uint32_t error_count;        /* 解析错误计数 */
    int64_t  last_update_us;     /* 最后更新时间戳 */
} mmwave_state_t;
```

### MR60 解析器实现

```c
typedef struct {
    mr60_parse_state_t state;
    uint8_t  header[8];      /* 完整帧头 */
    uint8_t  hdr_idx;
    uint16_t data_len;
    uint16_t frame_type;
    uint16_t data_idx;
    uint8_t  data[MMWAVE_BUF_SIZE];
} mr60_parser_t;
```

**校验和算法**：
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

### LD2410 解析器实现

状态机处理 4 字节帧头 (0xF4F3F2F1) 和帧尾 (0xF8F7F6F5)：

```c
typedef enum {
    LD_WAIT_F4, LD_WAIT_F3, LD_WAIT_F2, LD_WAIT_F1,
    LD_READ_LEN_L, LD_READ_LEN_H,
    LD_READ_DATA,
    LD_WAIT_F8, LD_WAIT_F7, LD_WAIT_F6, LD_WAIT_F5,
} ld2410_parse_state_t;
```

### 数据提取逻辑

**MR60BHA2 呼吸率提取**：
```c
case MR60_TYPE_BREATHING:
    if (len >= 4) {
        float br;
        memcpy(&br, data, sizeof(float));  /* 小端 float */
        if (br >= 0.0f && br <= 60.0f) {
            s_state.breathing_rate = br;
        }
    }
```

**LD2410 距离提取**：
```c
uint16_t moving_dist = data[3] | ((uint16_t)data[4] << 8);
if (target_state == 1 || target_state == 3) {
    s_state.distance_cm = (float)moving_dist;
}
```

## 关键代码路径与文件引用

### 文件依赖

```
mmwave_sensor.c
├── mmwave_sensor.h      # 类型定义和 API 声明
├── driver/uart.h        # ESP-IDF UART 驱动 (非模拟模式)
├── esp_log.h            # 日志
├── esp_timer.h          # 时间戳
├── sdkconfig.h          # 配置宏
└── math.h               # 模拟模式数学函数
```

### 调用关系

**被调用**（由 main.c）：
```c
mmwave_sensor_init(-1, -1);     /* 使用默认 GPIO */
mmwave_sensor_get_state(&mw);   /* 获取状态 */
mmwave_type_name(mw.type);      /* 类型名称 */
```

**调用外部**（到 edge_processing.c）：
```c
/* mmWave 数据与 CSI 数据融合（在 edge_processing.c 中实现） */
/* 通过 edge_fused_vitals_pkt_t 结构体传递融合数据 */
```

### 任务模型

```
┌─────────────────────────────────────────┐
│           FreeRTOS Task (Core 0)         │
│  ┌─────────────────────────────────┐    │
│  │     mmwave_uart_task()          │    │
│  │  ┌───────────────────────────┐  │    │
│  │  │ uart_read_bytes()         │  │    │
│  │  │      ↓                    │  │    │
│  │  │ mr60_feed_byte() /        │  │    │
│  │  │ ld2410_feed_byte()        │  │    │
│  │  │      ↓                    │  │    │
│  │  │ mr60_process_frame()      │  │    │
│  │  │      ↓                    │  │    │
│  │  │ 更新 s_state              │  │    │
│  │  └───────────────────────────┘  │    │
│  └─────────────────────────────────┘    │
└─────────────────────────────────────────┘
```

## 依赖与外部交互

### 硬件依赖

| 组件 | 要求 | 说明 |
|---|---|---|
| UART1 | 必需 | 传感器通信接口 |
| GPIO17 | 默认 TX | 可配置 |
| GPIO18 | 默认 RX | 可配置 |
| MR60BHA2 | 可选 | 60GHz 心率+呼吸+存在 |
| LD2410 | 可选 | 24GHz 存在+距离 |

### ESP-IDF 依赖

| 组件 | 用途 |
|---|---|
| `driver/uart` | UART 驱动安装和配置 |
| `freertos` | 任务创建和管理 |
| `esp_timer` | 高精度时间戳 |

### 与其他模块的交互

```
┌─────────────────┐
│  mmwave_sensor  │
│     .c/.h       │
└────────┬────────┘
         │ s_state (共享状态)
         ↓
┌─────────────────┐     ┌─────────────────┐
│ edge_processing │←────│     main.c      │
│    (融合层)      │     │   (初始化协调)   │
└─────────────────┘     └─────────────────┘
         ↓
┌─────────────────┐
│  stream_sender  │
│  (发送融合数据)  │
└─────────────────┘
```

## 风险、边界与改进建议

### 已知风险

1. **UART 数据丢失**
   - 风险：高帧率时 `uart_read_bytes` 可能丢失字节
   - 缓解：256 字节缓冲区，100ms 超时，任务优先级 3
   - 建议：提高缓冲区大小或降低延迟

2. **校验和欺骗**
   - 风险：~XOR 校验和较弱，可能无法检测所有错误
   - 现状：仅用于帧同步，不用于安全验证

3. **浮点精度问题**
   - 风险：`memcpy` 直接读取 float 可能受字节序影响
   - 现状：ESP32 小端，与协议一致

4. **模拟模式泄漏**
   - 风险：`CONFIG_CSI_MOCK_ENABLED` 宏控制可能误用
   - 现状：整个 UART 代码块被条件编译排除

### 边界条件

| 边界 | 处理 |
|---|---|
| 传感器未连接 | 返回 `ESP_ERR_NOT_FOUND`，降级 CSI-only 模式 |
| 帧长度超限 | 丢弃帧，增加 error_count |
| 校验和失败 | 丢弃帧，增加 error_count |
| 心率超出范围 | 丢弃异常值 (0-250 BPM) |
| 距离为 0 | 标记为无有效距离 |

### 改进建议

1. **多传感器支持**
   - 现状：仅支持单传感器
   - 建议：支持双传感器（MR60 + LD2410）同时工作

2. **自适应波特率**
   - 现状：固定 115200/256000
   - 建议：运行时动态调整波特率优化吞吐量

3. **数据平滑滤波**
   - 现状：原始数据直接暴露
   - 建议：添加 Kalman 滤波器平滑心率/呼吸率

4. **诊断模式**
   - 建议：添加原始帧转储模式用于现场调试
   - 实现：通过 HTTP API 切换诊断模式

5. **低功耗优化**
   - 现状：持续 UART 监听
   - 建议：间歇性采样模式，降低功耗 50%+

6. **协议扩展**
   - 建议：支持更多传感器（如 XeThru、A111）
   - 实现：插件化协议解析器架构

### 测试建议

1. **协议鲁棒性**：注入损坏帧验证错误处理
2. **边界值测试**：心率 0、250、距离极值
3. **长时间稳定性**：24 小时连续运行测试
4. **多传感器切换**：热插拔测试
5. **模拟模式验证**：对比真实传感器输出一致性
