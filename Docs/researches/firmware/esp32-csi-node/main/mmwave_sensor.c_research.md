# mmwave_sensor.c 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/mmwave_sensor.c`
- **大小**: 17,921 bytes
- **功能**: ADR-063 mmWave 传感器 UART 驱动，支持自动检测

---

## 一、场景与职责

### 1.1 定位
`mmwave_sensor.c` 实现 ESP32-S3 与毫米波雷达传感器的 UART 通信驱动，支持两种主流传感器：
- **Seeed MR60BHA2** (60 GHz): 心率 + 呼吸 + 存在检测 + 距离
- **HLK-LD2410** (24 GHz): 存在检测 + 距离

### 1.2 核心职责
1. **自动检测**: 上电时通过波特率探测自动识别传感器类型
2. **协议解析**: 实现两种传感器的数据帧解析状态机
3. **状态管理**: 维护传感器状态（心率、呼吸率、存在、距离等）
4. **QEMU 模拟**: 支持无硬件环境下的合成数据生成

### 1.3 运行场景
| 场景 | 说明 |
|------|------|
| 生产硬件 | 真实 UART 通信，自动检测传感器 |
| 仅 CSI 模式 | 无传感器检测到时，系统继续运行 |
| QEMU 模拟 | `CONFIG_CSI_MOCK_ENABLED` 时生成合成生命体征 |

---

## 二、功能点目的

### 2.1 传感器自动检测 (`probe_sensor`)
```c
// 行 416-425: 双波特率探测
mmwave_type_t probe_sensor(void) {
    // 1. 先探测 115200 (MR60BHA2)
    // 2. 再探测 256000 (LD2410)
}
```

**检测逻辑**:
- MR60BHA2: 寻找 SOF=0x01，连续 3 次确认
- LD2410: 寻找头部 0xF4F3F2F1，连续 2 次确认
- 超时: 2000ms 未检测到则返回 `MMWAVE_TYPE_NONE`

### 2.2 MR60BHA2 协议解析

#### 帧格式
```
[0]      SOF = 0x01
[1-2]    Frame ID (uint16, big-endian)
[3-4]    Data Length (uint16, big-endian)
[5-6]    Frame Type (uint16, big-endian)
[7]      Header Checksum = ~XOR(bytes 0..6)
[8..N]   Payload (N = data_length)
[N+1]    Data Checksum = ~XOR(payload bytes)
```

#### 帧类型
| 类型 | 值 | 数据内容 |
|------|-----|----------|
| Breathing | 0x0A14 | float32 呼吸率 (breaths/min) |
| Heart Rate | 0x0A15 | float32 心率 (BPM) |
| Distance | 0x0A16 | uint32 range_flag + float32 distance (cm) |
| Presence | 0x0F09 | uint8 存在标志 |
| Phase | 0x0A13 | 相位数据 |
| Point Cloud | 0x0A04 | 点云数据 |

#### 解析状态机
```c
// 行 86-91: MR60 解析状态
typedef enum {
    MR60_WAIT_SOF,      // 等待帧头 0x01
    MR60_READ_HEADER,   // 读取 7 字节头部
    MR60_READ_DATA,     // 读取数据负载
    MR60_READ_DATA_CKSUM, // 验证数据校验和
} mr60_parse_state_t;
```

### 2.3 LD2410 协议解析

#### 帧格式
```
Header:  0xF4 0xF3 0xF2 0xF1
Length:  uint16 LE
Data:    [type 0xAA] [target_state] [moving_dist LE] [energy] ...
Footer:  0xF8 0xF7 0xF6 0xF5
```

#### 解析状态机
```c
// 行 222-227: LD2410 解析状态
typedef enum {
    LD_WAIT_F4, LD_WAIT_F3, LD_WAIT_F2, LD_WAIT_F1,  // 头部检测
    LD_READ_LEN_L, LD_READ_LEN_H,                    // 长度读取
    LD_READ_DATA,                                     // 数据读取
    LD_WAIT_F8, LD_WAIT_F7, LD_WAIT_F6, LD_WAIT_F5,  // 尾部检测
} ld2410_parse_state_t;
```

#### 数据解析
```c
// 行 251-271: 目标状态解析
uint8_t  target_state  = data[2];  // 0=无目标, 1=运动, 2=静止, 3=两者
uint16_t moving_dist   = data[3] | ((uint16_t)data[4] << 8);
uint8_t  moving_energy = data[5];
uint16_t static_dist   = data[6] | ((uint16_t)data[7] << 8);
```

### 2.4 能力标志系统
```c
// 行 29-34: 能力位定义
#define MMWAVE_CAP_HEART_RATE   (1 << 0)
#define MMWAVE_CAP_BREATHING    (1 << 1)
#define MMWAVE_CAP_PRESENCE     (1 << 2)
#define MMWAVE_CAP_DISTANCE     (1 << 3)
#define MMWAVE_CAP_FALL         (1 << 4)
#define MMWAVE_CAP_MULTI_TARGET (1 << 5)
```

| 传感器 | 能力标志 |
|--------|----------|
| MR60BHA2 | `HEART_RATE \| BREATHING \| PRESENCE \| DISTANCE` |
| LD2410 | `PRESENCE \| DISTANCE` |
| Mock | 全部能力 |

### 2.5 Mock mmWave 生成器
当 `CONFIG_CSI_MOCK_ENABLED` 启用时：
```c
// 行 316-359: 合成生命体征生成
- 心率基准: 72 BPM + 正弦噪声
- 呼吸基准: 16 breaths/min + 正弦噪声
- 距离: 150cm + 20cm 正弦变化
- 场景: tick 200-250 模拟人员离开
```

---

## 三、具体技术实现

### 3.1 UART 配置参数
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

### 3.2 共享状态结构
```c
// 行 70-71: 模块状态
static mmwave_state_t s_state;
static volatile bool s_running;
```

### 3.3 校验和计算
```c
// 行 77-84: MR60 校验和 (~XOR)
static uint8_t mr60_calc_checksum(const uint8_t *data, uint16_t len) {
    uint8_t cksum = 0;
    for (uint16_t i = 0; i < len; i++) {
        cksum ^= data[i];
    }
    return ~cksum;
}
```

### 3.4 数据有效性检查
```c
// 行 116-118: 心率范围检查
if (hr >= 0.0f && hr <= 250.0f) {
    s_state.heart_rate_bpm = hr;
}

// 行 137: 距离有效性检查
if (range_flag != 0 && len >= 8) {
    // 解析距离
}
```

---

## 四、关键代码路径与文件引用

### 4.1 文件依赖
```
mmwave_sensor.c
├── mmwave_sensor.h          // 公共接口定义
├── 系统头文件
│   ├── freertos/FreeRTOS.h
│   ├── freertos/task.h
│   ├── esp_log.h
│   ├── esp_timer.h
│   ├── sdkconfig.h
│   └── driver/uart.h [条件]
└── math.h
```

### 4.2 调用链
```
mmwave_sensor_init(-1, -1)
├── [Mock 模式]
│   └── xTaskCreatePinnedToCore(mock_mmwave_task)
│       └── 合成数据生成循环
│
└── [真实硬件模式]
    ├── uart_driver_install()
    ├── uart_param_config() [115200 初始]
    ├── uart_set_pin() [TX=17, RX=18 默认]
    ├── probe_sensor()
    │   ├── probe_at_baud(115200) [MR60检测]
    │   └── probe_at_baud(256000) [LD2410检测]
    ├── uart_set_baudrate() [根据检测结果]
    └── xTaskCreatePinnedToCore(mmwave_uart_task)
        └── UART 数据读取循环
            ├── uart_read_bytes()
            └── 字节级协议解析
                ├── mr60_feed_byte() / ld2410_feed_byte()
                └── 状态机推进
```

### 4.3 解析器状态机详解

#### MR60 状态转换
```
WAIT_SOF ──0x01──→ READ_HEADER ──7字节──→ [校验和检查]
                                              │
                    [data_len==0] ←───────────┼──→ READ_DATA ──N字节──→ READ_DATA_CKSUM
                         │                                      │
                         └──────────────────────────────────────┘
```

#### LD2410 状态转换
```
WAIT_F4 ──0xF4──→ WAIT_F3 ──0xF3──→ WAIT_F2 ──0xF2──→ WAIT_F1 ──0xF1──→ READ_LEN_L
                                                                            │
READ_DATA ←─有效长度─── READ_LEN_H ←──┘
    │
    N字节
    │
WAIT_F8 ──0xF8──→ WAIT_F7 ──0xF7──→ WAIT_F6 ──0xF6──→ WAIT_F5 ──0xF5──→ [帧处理]
```

---

## 五、依赖与外部交互

### 5.1 硬件依赖
| 组件 | 用途 | 默认引脚 |
|------|------|----------|
| UART1 | 传感器通信 | TX=GPIO17, RX=GPIO18 |

### 5.2 外部模块交互
```
┌─────────────────┐
│   mmwave_sensor │
│       .c        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌────────┐  ┌─────────────┐
│ main.c │  │ edge_processing│
│(初始化) │  │   (数据融合)   │
└────────┘  └─────────────┘
                 │
                 ▼
         ┌─────────────┐
         │ 融合生命体征包 │
         │ (ADR-063)    │
         └─────────────┘
```

### 5.3 数据流向
```
传感器 UART 数据
      │
      ▼
┌─────────────┐
│ 协议解析状态机 │
└─────────────┘
      │
      ▼
┌─────────────┐     ┌─────────────┐
│ s_state 结构 │ ←── │ mmwave_sensor_get_state()
└─────────────┘     └─────────────┘
                          │
                          ▼
                    ┌─────────────┐
                    │ 边缘处理融合  │
                    │ (mmWave + CSI)│
                    └─────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### R1: UART 缓冲区溢出
**问题**: `MMWAVE_BUF_SIZE=256` 在高数据率时可能溢出  
**影响**: 帧丢失，数据不完整  
**缓解**: 任务优先级为 3，100ms 超时读取

#### R2: 传感器热插拔不支持
**问题**: 初始化后不支持动态更换传感器  
**影响**: 需要重启才能识别新传感器  
**建议**: 添加运行时重新检测 API

#### R3: 校验和错误处理
**问题**: 行 172-175 在校验和错误时仅增加错误计数，无恢复机制  
**影响**: 可能丢失整帧数据  
**建议**: 实现帧同步恢复机制

#### R4: 浮点精度问题
**问题**: 行 114-128 使用 `memcpy` 解析 float，依赖小端字节序  
**影响**: 如果传感器发送大端数据，解析错误  
**现状**: MR60 协议明确为小端，当前实现正确

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| 无传感器 | 返回 `ESP_ERR_NOT_FOUND`，系统继续运行 |
| 传感器断开 | 无自动检测，数据停止更新 |
| 数据校验失败 | 增加 `error_count`，丢弃帧 |
| 心率/呼吸超范围 | 丢弃异常值（0-250 BPM） |
| 距离无效 | range_flag=0 时设置 distance_cm=0 |

### 6.3 改进建议

#### I1: 传感器热插拔检测
```c
// 建议添加
esp_err_t mmwave_sensor_rescan(void);
bool mmwave_sensor_is_connected(void);
```

#### I2: 数据质量指标
```c
// 建议添加到 mmwave_state_t
uint8_t signal_quality;      // 信号质量 0-100
uint32_t frame_drop_count;   // 丢帧计数
float snr_db;               // 信噪比估计
```

#### I3: 配置持久化
支持通过 NVS 保存传感器类型，跳过检测加速启动：
```c
// 建议添加
#define MMWAVE_CFG_SKIP_PROBE 1  // 信任 NVS 配置
```

#### I4: 多传感器支持
当前仅支持单个传感器，未来可扩展：
```c
// 建议扩展
#define MMWAVE_MAX_SENSORS 2
mmwave_state_t s_states[MMWAVE_MAX_SENSORS];
```

#### I5: 协议版本自适应
MR60 固件升级可能改变协议，建议添加版本协商：
```c
// 建议添加
uint8_t protocol_version;  // 从传感器查询
```

### 6.4 测试建议
1. **协议鲁棒性**: 注入错误字节测试状态机恢复
2. **边界值**: 测试心率 0、250 BPM，距离 0、最大值
3. **长时间运行**: 验证 72 小时无内存泄漏
4. **电磁干扰**: 验证 UART 错误检测能力

---

## 七、性能特征

| 指标 | 值 | 说明 |
|------|-----|------|
| 任务栈大小 | 4096 bytes | 足够解析状态使用 |
| 任务优先级 | 3 | 中等优先级，不阻塞关键任务 |
| 数据率 | ~1 Hz (MR60) | 生命体征更新频率 |
| 检测超时 | 2000 ms | 上电检测等待时间 |
| 缓冲区 | 256 bytes | 单帧数据缓冲 |

---

## 八、ADR-063 合规性

| 要求 | 实现 | 代码位置 |
|------|------|----------|
| 自动检测 | 双波特率探测 | 行 373-425 |
| MR60BHA2 支持 | 完整协议解析 | 行 54-216 |
| LD2410 支持 | 完整协议解析 | 行 222-308 |
| 能力标志 | 位掩码系统 | 行 29-34 |
| 状态共享 | 线程安全复制 | 行 566-571 |
| QEMU 模拟 | Mock 生成器 | 行 314-361 |
