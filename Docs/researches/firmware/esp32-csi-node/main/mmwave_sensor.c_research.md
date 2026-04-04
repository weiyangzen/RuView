# mmwave_sensor.c 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/mmwave_sensor.c`
- **大小**: 17,921 bytes
- **所属模块**: ESP32-S3 CSI Node - mmWave 传感器驱动
- **架构标准**: ADR-063

---

## 1. 场景与职责

### 1.1 核心定位
`mmwave_sensor.c` 实现了一个**多协议 mmWave 雷达传感器驱动**，支持通过 UART 自动检测并解析两种主流消费级毫米波传感器的数据帧，为 CSI 感知系统提供多模态数据融合能力。

### 1.2 运行场景

| 场景 | 描述 |
|------|------|
| **生产部署** | 真实 MR60BHA2 或 LD2410 传感器通过 UART 连接 |
| **QEMU 模拟** | `CONFIG_CSI_MOCK_ENABLED` 启用时，使用软件生成器模拟传感器数据 |
| **混合模式** | 与 WiFi CSI 同时运行，数据融合到 `edge_fused_vitals_pkt_t` |
| **降级模式** | 传感器未检测到时，系统以 CSI-only 模式继续运行 |

### 1.3 关键职责

1. **自动检测**: 上电时自动探测 UART 上连接的传感器类型
2. **协议解析**: 实现两种二进制协议的帧解析状态机
3. **数据提取**: 提取心率、呼吸率、距离、presence 等生命体征
4. **状态管理**: 维护传感器状态，提供线程安全的快照读取
5. **模拟支持**: QEMU 环境下提供确定性测试数据生成

---

## 2. 功能点目的

### 2.1 传感器支持矩阵

| 传感器 | 频段 | 心率 | 呼吸 | 距离 | Presence | 波特率 |
|--------|------|------|------|------|----------|--------|
| Seeed MR60BHA2 | 60 GHz | ✓ | ✓ | ✓ | ✓ | 115200 |
| HLK-LD2410 | 24 GHz | ✗ | ✗ | ✓ | ✓ | 256000 |
| Mock (模拟) | N/A | ✓ | ✓ | ✓ | ✓ | N/A |

### 2.2 自动检测机制 (`probe_sensor`)

**目的**: 无需人工配置，自动识别连接的传感器类型

**探测策略**:
1. 先以 115200 波特率探测 MR60BHA2（SOF = 0x01）
2. 未检测到则切换到 256000 波特率探测 LD2410（Header = 0xF4F3F2F1）
3. 每种波特率探测 1000ms，总共最多 2000ms

**检测阈值**:
- MR60BHA2: 至少 3 个 SOF (0x01) 出现
- LD2410: 至少 2 个完整帧头出现

### 2.3 MR60BHA2 协议解析

**帧格式**（基于 Seeed Arduino 库修正）:
```
[0]     SOF = 0x01
[1-2]   Frame ID (uint16 BE)
[3-4]   Data Length (uint16 BE)
[5-6]   Frame Type (uint16 BE)
[7]     Header Checksum = ~XOR(bytes 0..6)
[8..N]  Payload (N = data_length)
[N+1]   Data Checksum = ~XOR(payload bytes)
```

**帧类型**:
| 类型值 | 含义 | 数据长度 |
|--------|------|----------|
| 0x0A14 | 呼吸率 | 4 bytes (float32 LE) |
| 0x0A15 | 心率 | 4 bytes (float32 LE) |
| 0x0A16 | 距离 | 8 bytes (flag + float32) |
| 0x0F09 | Presence | 1 byte |
| 0x0A13 | 相位数据 | 可变 |
| 0x0A04 | 点云数据 | 可变 |

### 2.4 LD2410 协议解析

**帧格式**（HLK 二进制协议）:
```
Header:  0xF4 0xF3 0xF2 0xF1
Length:  uint16 LE (数据长度)
Data:    [type 0xAA] [target_state] [moving_dist LE] [energy] ...
Footer:  0xF8 0xF7 0xF6 0xF5
```

**目标状态**:
- 0: 无目标
- 1: 运动目标
- 2: 静止目标
- 3: 运动+静止目标

### 2.5 Mock 生成器 (`mock_mmwave_task`)

**目的**: 在 QEMU 环境下提供确定性测试数据

**信号模型**:
```c
// 心率: 72 BPM 基础 + 正弦噪声
hr_noise = 2.0f * sin(tick * 0.1f) + 0.5f * sin(tick * 0.37f);
s_state.heart_rate_bpm = 72.0f + hr_noise;

// 呼吸: 16 BPM 基础 + 正弦噪声
br_noise = 1.0f * sin(tick * 0.07f) + 0.3f * sin(tick * 0.23f);
s_state.breathing_rate = 16.0f + br_noise;

// 距离: 150cm 基础 + 20cm 摆动
s_state.distance_cm = 150.0f + 20.0f * sin(tick * 0.05f);
```

**场景测试**: tick 200-250 模拟人员离开（presence=false）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 传感器状态 (`mmwave_state_t`)
```c
typedef struct {
    mmwave_type_t type;         // 检测到的传感器类型
    uint16_t      capabilities; // MMWAVE_CAP_* 位掩码
    bool          detected;     // 是否检测到传感器
    
    // 生命体征
    float    heart_rate_bpm;    // 心率 (BPM)
    float    breathing_rate;    // 呼吸率 (次/分钟)
    
    // Presence 和距离
    bool     person_present;    // 是否有人
    float    distance_cm;       // 距离 (厘米)
    uint8_t  target_count;      // 目标数量
    
    // 质量指标
    uint32_t frame_count;       // 总解析帧数
    uint32_t error_count;       // 解析错误数
    int64_t  last_update_us;    // 最后有效帧时间戳
} mmwave_state_t;
```

#### 能力标志
```c
#define MMWAVE_CAP_HEART_RATE   (1 << 0)
#define MMWAVE_CAP_BREATHING    (1 << 1)
#define MMWAVE_CAP_PRESENCE     (1 << 2)
#define MMWAVE_CAP_DISTANCE     (1 << 3)
#define MMWAVE_CAP_FALL         (1 << 4)
#define MMWAVE_CAP_MULTI_TARGET (1 << 5)
```

### 3.2 MR60BHA2 状态机实现

```c
typedef enum {
    MR60_WAIT_SOF,      // 等待起始字节 0x01
    MR60_READ_HEADER,   // 读取帧头 (bytes 1-7)
    MR60_READ_DATA,     // 读取数据载荷
    MR60_READ_DATA_CKSUM, // 读取并验证数据校验和
} mr60_parse_state_t;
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

### 3.3 LD2410 状态机实现

```c
typedef enum {
    LD_WAIT_F4, LD_WAIT_F3, LD_WAIT_F2, LD_WAIT_F1,  // 等待帧头
    LD_READ_LEN_L, LD_READ_LEN_H,                     // 读取长度
    LD_READ_DATA,                                      // 读取数据
    LD_WAIT_F8, LD_WAIT_F7, LD_WAIT_F6, LD_WAIT_F5,  // 等待帧尾
} ld2410_parse_state_t;
```

### 3.4 数据提取逻辑

#### MR60BHA2 呼吸率解析
```c
case MR60_TYPE_BREATHING:
    if (len >= 4) {
        float br;
        memcpy(&br, data, sizeof(float));  // float32 LE
        if (br >= 0.0f && br <= 60.0f) {   // 范围校验
            s_state.breathing_rate = br;
        }
    }
    break;
```

#### MR60BHA2 距离解析
```c
case MR60_TYPE_DISTANCE:
    if (len >= 8) {
        uint32_t range_flag;
        memcpy(&range_flag, data, sizeof(uint32_t));
        if (range_flag != 0 && len >= 8) {  // 有效距离标志
            float dist;
            memcpy(&dist, &data[4], sizeof(float));
            s_state.distance_cm = dist;
        }
    }
    break;
```

#### LD2410 目标状态解析
```c
uint8_t  target_state  = data[2];           // 0/1/2/3
uint16_t moving_dist   = data[3] | (data[4] << 8);
uint16_t static_dist   = data[6] | (data[7] << 8);

s_state.person_present = (target_state != 0);
s_state.target_count = (target_state != 0) ? 1 : 0;

if (target_state == 1 || target_state == 3) {
    s_state.distance_cm = (float)moving_dist;
} else if (target_state == 2) {
    s_state.distance_cm = (float)static_dist;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
mmwave_sensor.c
├── 配置常量 (L44-52)
├── MR60BHA2 协议常量 (L54-63)
├── LD2410 协议常量 (L65-67)
├── 共享状态 (L70-71)
├── MR60BHA2 解析器 (L77-216)
│   ├── 校验和计算
│   ├── 状态机定义
│   ├── 帧处理
│   └── 字节级解析
├── LD2410 解析器 (L218-308)
│   ├── 状态机定义
│   ├── 帧处理
│   └── 字节级解析
├── Mock 生成器 (L310-361)
├── UART 自动检测 (L363-456)
│   ├── 波特率探测
│   ├── 传感器探测
│   └── UART 任务
└── 公共 API (L458-571)
    ├── mmwave_type_name()
    ├── mmwave_sensor_init()
    └── mmwave_sensor_get_state()
```

### 4.2 关键函数调用链

#### 初始化流程
```
mmwave_sensor_init(-1, -1)  // 使用默认 GPIO
├── 初始化状态结构
├── #ifdef CONFIG_CSI_MOCK_ENABLED
│   └── 创建 mock_mmwave_task
└── #else
    ├── 安装 UART 驱动 (115200 默认)
    ├── probe_sensor()          // 自动检测
    │   ├── probe_at_baud(115200)  // MR60BHA2
    │   └── probe_at_baud(256000)  // LD2410
    ├── 设置最终波特率
    ├── 设置能力标志
    └── 创建 mmwave_uart_task
```

#### 数据流
```
mmwave_uart_task (Core 0)
├── uart_read_bytes() 每 100ms
├── 逐字节分发:
│   ├── MR60: mr60_feed_byte() -> 状态机 -> mr60_process_frame()
│   └── LD2410: ld2410_feed_byte() -> 状态机 -> ld2410_process_frame()
└── 更新 s_state

mmwave_sensor_get_state()  // 被主循环调用
├── memcpy 复制状态快照
└── 返回 true/false
```

### 4.3 条件编译

```c
#ifndef CONFIG_CSI_MOCK_ENABLED
    // 真实 UART 代码
    #include "driver/uart.h"
    // ... UART 驱动代码
#else
    // Mock 代码
    static void mock_mmwave_task(void *arg) { ... }
#endif
```

---

## 5. 依赖与外部交互

### 5.1 头文件依赖

```c
#include "mmwave_sensor.h"     // 自身头文件
#include <string.h>
#include <math.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"
#include "esp_timer.h"
#include "sdkconfig.h"

#ifndef CONFIG_CSI_MOCK_ENABLED
#include "driver/uart.h"       // ESP-IDF UART 驱动
#endif
```

### 5.2 外部模块交互

| 模块 | 交互方式 | 说明 |
|------|----------|------|
| `main.c` | 调用 `mmwave_sensor_init()` | 初始化触发 |
| `main.c` | 调用 `mmwave_sensor_get_state()` | 状态读取 |
| `edge_processing.c` | 读取 `mmwave_state_t` | 数据融合 |
| ESP-IDF UART | 驱动调用 | 硬件抽象 |
| ESP-IDF Timer | 时间戳 | 帧时效性 |

### 5.3 硬件资源

| 资源 | 用途 | 配置 |
|------|------|------|
| UART1 | 传感器通信 | TX=GPIO17, RX=GPIO18 (可配置) |
| 波特率 | 协议适配 | 115200 或 256000 |
| Core 0 | UART 任务 | 优先级 3，栈 4KB |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 等级 | 描述 | 影响 |
|------|------|------|------|
| 校验和失败 | 中 | 电磁干扰导致帧损坏 | 数据丢失，error_count 增加 |
| 传感器热插拔 | 中 | 运行时插拔传感器 | 需重启检测 |
| 波特率漂移 | 低 | 晶振误差导致通信错误 | 帧解析失败 |
| 缓冲区溢出 | 低 | 高帧率场景 | 旧数据被覆盖 |

### 6.2 边界条件

1. **数据范围校验**
   ```c
   // 心率: 0-250 BPM
   if (hr >= 0.0f && hr <= 250.0f)
   
   // 呼吸率: 0-60 次/分钟
   if (br >= 0.0f && br <= 60.0f)
   
   // 最大载荷: 30 bytes (MR60BHA2)
   if (s_mr60.data_len > MMWAVE_MR60_MAX_PAYLOAD)
   ```

2. **检测超时**
   - 总探测时间: 2000ms
   - 每种波特率: 1000ms
   - 读取超时: 100ms

3. **任务调度**
   - 优先级: 3（低于 CSI 采集，高于 idle）
   - 栈大小: 4096 bytes
   - 调度延迟: 1ms (vTaskDelay(1))

### 6.3 改进建议

#### 高优先级

1. **动态重检测**
   ```c
   // 当前: 仅启动时检测一次
   // 建议: 添加看门狗，检测不到数据时重新 probe
   if (esp_timer_get_time() - s_state.last_update_us > 5000000) {
       // 5秒无数据，尝试重新检测
       probe_sensor();
   }
   ```

2. **数据质量评分**
   ```c
   // 建议: 添加信号质量指标
   typedef struct {
       uint8_t hr_confidence;    // 0-100
       uint8_t br_confidence;
       uint8_t distance_confidence;
   } mmwave_quality_t;
   ```

#### 中优先级

3. **多传感器支持**
   - 当前仅支持单传感器
   - 建议支持双传感器（如两个 LD2410 覆盖不同区域）

4. **配置持久化**
   ```c
   // 建议: 将检测到的传感器类型存入 NVS
   // 下次启动直接配置，跳过探测阶段
   ```

#### 低优先级

5. **协议扩展**
   - 支持更多传感器（如 LD2450、MR60FDA2）
   - 添加配置命令发送（当前只接收不发送）

6. **诊断接口**
   ```c
   // 建议: 添加调试端点
   void mmwave_get_diagnostics(uint32_t *frames, uint32_t *errors, 
                               float *avg_latency);
   ```

### 6.4 测试覆盖建议

| 测试场景 | 方法 | 验证点 |
|----------|------|--------|
| MR60BHA2 检测 | 连接真实传感器 | 波特率 115200，能力标志正确 |
| LD2410 检测 | 连接真实传感器 | 波特率 256000，距离数据正确 |
| 双传感器冲突 | 同时连接两种 | 优先检测 MR60BHA2 |
| Mock 模式 | QEMU 编译 | 数据生成符合预期 |
| 帧损坏恢复 | 注入错误字节 | error_count 增加，系统稳定 |
| 热插拔 | 运行时断开 | 优雅降级，不崩溃 |

---

## 7. 协议深度分析

### 7.1 MR60BHA2 帧结构详解

```
Byte 0:   0x01 (SOF)
Byte 1-2: Frame ID (Big-Endian)
          - 通常递增，用于丢帧检测
Byte 3-4: Data Length (Big-Endian)
          - 不包括校验和字节
Byte 5-6: Frame Type (Big-Endian)
          - 0x0A14: Breathing
          - 0x0A15: Heart Rate
          - 0x0A16: Distance
          - 0x0F09: Presence
Byte 7:   Header Checksum
          - ~XOR(Byte 0..6)
Byte 8..N: Payload
Byte N+1: Data Checksum
          - ~XOR(Payload)
```

### 7.2 LD2410 帧结构详解

```
Header:   F4 F3 F2 F1
Length:   LL HH (Little-Endian, 数据长度)
Data:     AA (Report Head)
          02 (Data Type: Normal)
          XX (Target State: 0/1/2/3)
          LL HH (Moving Distance, cm)
          EE (Moving Energy)
          LL HH (Static Distance, cm)
          EE (Static Energy)
          LL HH (Detect Distance, cm)
          ... (可选: 8个距离门能量值)
Footer:   F8 F7 F6 F5
```

### 7.3 数据融合策略

在 `edge_processing.c` 中，mmWave 数据与 CSI 数据融合：

```c
// 伪代码示意
if (mmwave.detected && mmwave.person_present) {
    // 使用 Kalman 滤波融合心率和呼吸率
    fused_hr = kalman_filter(csi_hr, mmwave_hr);
    fused_br = kalman_filter(csi_br, mmwave_br);
    
    // 提升 presence 置信度
    presence_confidence = max(csi_confidence, mmwave_confidence);
}
```
