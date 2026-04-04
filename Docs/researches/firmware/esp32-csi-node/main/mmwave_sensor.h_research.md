# mmwave_sensor.h 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/mmwave_sensor.h`
- **大小**: 3,029 bytes
- **所属模块**: ESP32-S3 CSI Node - mmWave 传感器驱动接口
- **架构标准**: ADR-063

---

## 1. 场景与职责

### 1.1 核心定位
`mmwave_sensor.h` 是 mmWave 传感器驱动的**公共接口定义文件**，为上层模块提供传感器类型枚举、能力标志、状态结构和 API 声明，实现硬件抽象和解耦。

### 1.2 设计目标

| 目标 | 实现方式 |
|------|----------|
| **硬件抽象** | 通过 `mmwave_type_t` 枚举隐藏具体传感器型号 |
| **能力发现** | `capabilities` 位掩码动态报告支持的功能 |
| **线程安全** | 状态快照模式避免锁竞争 |
| **可扩展性** | 预留标志位和未来传感器类型 |

### 1.3 使用场景

1. **初始化阶段**: `main.c` 调用 `mmwave_sensor_init()` 检测传感器
2. **数据采集**: 后台任务持续更新 `mmwave_state_t`
3. **状态查询**: 主循环调用 `mmwave_sensor_get_state()` 获取快照
4. **数据融合**: `edge_processing.c` 读取生命体征进行融合

---

## 2. 功能点目的

### 2.1 传感器类型枚举 (`mmwave_type_t`)

```c
typedef enum {
    MMWAVE_TYPE_NONE      = 0,   // 无传感器
    MMWAVE_TYPE_MR60BHA2  = 1,   // Seeed 60GHz 传感器
    MMWAVE_TYPE_LD2410    = 2,   // HLK 24GHz 传感器
    MMWAVE_TYPE_MOCK      = 99,  // 模拟传感器（QEMU）
} mmwave_type_t;
```

**设计考量**:
- `NONE = 0` 作为默认值，未初始化即为无效状态
- `MOCK = 99` 远离正常范围，避免与真实类型冲突
- 预留 3-98 用于未来传感器扩展

### 2.2 能力标志系统

```c
#define MMWAVE_CAP_HEART_RATE   (1 << 0)   // 心率检测
#define MMWAVE_CAP_BREATHING    (1 << 1)   // 呼吸检测
#define MMWAVE_CAP_PRESENCE     (1 << 2)   // 存在检测
#define MMWAVE_CAP_DISTANCE     (1 << 3)   // 距离测量
#define MMWAVE_CAP_FALL         (1 << 4)   // 跌倒检测
#define MMWAVE_CAP_MULTI_TARGET (1 << 5)   // 多目标追踪
```

**能力矩阵**:

| 传感器 | 能力值 | 二进制 |
|--------|--------|--------|
| MR60BHA2 | 0x0F | 00001111 |
| LD2410 | 0x0C | 00001100 |
| Mock | 0x0F | 00001111 |

### 2.3 状态结构 (`mmwave_state_t`)

**设计原则**: 64 字节对齐，包含完整传感器状态

```c
typedef struct {
    // 检测信息 (8 bytes)
    mmwave_type_t type;         // 4 bytes (enum)
    uint16_t      capabilities; // 2 bytes
    bool          detected;     // 1 byte
    // padding: 1 byte
    
    // 生命体征 (8 bytes)
    float    heart_rate_bpm;    // 4 bytes
    float    breathing_rate;    // 4 bytes
    
    // Presence 和距离 (6 bytes)
    bool     person_present;    // 1 byte
    // padding: 1 byte
    float    distance_cm;       // 4 bytes
    uint8_t  target_count;      // 1 byte
    // padding: 1 byte
    
    // 质量指标 (16 bytes)
    uint32_t frame_count;       // 4 bytes
    uint32_t error_count;       // 4 bytes
    int64_t  last_update_us;    // 8 bytes
} mmwave_state_t;  // 总计: ~48 bytes
```

### 2.4 API 设计

#### 初始化函数
```c
esp_err_t mmwave_sensor_init(int uart_tx_pin, int uart_rx_pin);
```
- `-1` 表示使用默认 GPIO（TX=17, RX=18）
- 返回 `ESP_OK` 或 `ESP_ERR_NOT_FOUND`

#### 状态获取
```c
bool mmwave_sensor_get_state(mmwave_state_t *state);
```
- 线程安全：内部使用 `memcpy` 复制快照
- 返回 `false` 表示传感器未检测或参数无效

#### 类型名称
```c
const char *mmwave_type_name(mmwave_type_t type);
```
- 用于日志输出和调试
- 返回静态字符串，无需释放

---

## 3. 具体技术实现

### 3.1 头文件保护

```c
#ifndef MMWAVE_SENSOR_H
#define MMWAVE_SENSOR_H

// ... 内容 ...

#endif /* MMWAVE_SENSOR_H */
```

### 3.2 依赖的头文件

```c
#include <stdint.h>   // 固定宽度整数类型
#include <stdbool.h>  // bool 类型
#include "esp_err.h"  // ESP-IDF 错误码
```

**设计考量**:
- 仅依赖标准 C 库和 ESP-IDF 核心类型
- 不依赖 FreeRTOS（避免循环依赖）
- 可被测试桩轻松模拟

### 3.3 内存布局分析

```
mmwave_state_t 内存布局 (假设 4 字节对齐):

Offset  Field                    Size
------  -----                    ----
0       type                     4
4       capabilities             2
6       detected                 1
7       [padding]                1
8       heart_rate_bpm           4
12      breathing_rate           4
16      person_present           1
17      [padding]                1
18      distance_cm              4
22      target_count             1
23      [padding]                1
24      frame_count              4
28      error_count              4
32      last_update_us           8
40      [end]                    -

实际大小: 40 bytes (编译器可能填充到 40 或 44)
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件引用关系

```
mmwave_sensor.h
├── 被引用者:
│   ├── main.c              (初始化调用)
│   ├── mmwave_sensor.c     (实现)
│   └── edge_processing.c   (数据融合)
├── 引用者:
│   ├── <stdint.h>
│   ├── <stdbool.h>
│   └── "esp_err.h"
```

### 4.2 代码行分析

| 行号范围 | 内容 | 说明 |
|----------|------|------|
| 1-11 | 文件头注释 | ADR-063 引用，支持传感器列表 |
| 13-14 | 头文件保护 | 标准宏保护 |
| 16-18 | 系统头文件 | 最小依赖集 |
| 20-26 | 传感器类型枚举 | 4 种类型定义 |
| 28-34 | 能力标志 | 6 个能力位 |
| 36-56 | 状态结构 | mmwave_state_t 定义 |
| 58-67 | 初始化函数声明 | mmwave_sensor_init |
| 69-76 | 状态获取声明 | mmwave_sensor_get_state |
| 78-81 | 类型名称声明 | mmwave_type_name |
| 83 | 头文件结束 | #endif |

---

## 5. 依赖与外部交互

### 5.1 编译时依赖

| 依赖项 | 用途 | 替代方案 |
|--------|------|----------|
| `stdint.h` | 固定宽度类型 | 无（标准 C） |
| `stdbool.h` | bool 类型 | 使用 int 替代 |
| `esp_err.h` | ESP 错误码 | 定义本地错误码 |

### 5.2 运行时依赖

| 模块 | 交互 | 说明 |
|------|------|------|
| `mmwave_sensor.c` | 实现 | 必须链接 |
| `main.c` | 调用 | 初始化触发 |
| `edge_processing.c` | 读取 | 数据融合 |

### 5.3 测试桩实现

```c
// test/stubs/mmwave_sensor_stub.c
#ifdef TEST_BUILD

mmwave_state_t stub_state = {
    .type = MMWAVE_TYPE_MOCK,
    .capabilities = 0x0F,
    .detected = true,
    .heart_rate_bpm = 72.0f,
    .breathing_rate = 16.0f,
    .person_present = true,
    .distance_cm = 150.0f,
};

bool mmwave_sensor_get_state(mmwave_state_t *state) {
    if (!state) return false;
    memcpy(state, &stub_state, sizeof(stub_state));
    return true;
}

const char *mmwave_type_name(mmwave_type_t type) {
    switch (type) {
        case MMWAVE_TYPE_MR60BHA2: return "MR60BHA2";
        case MMWAVE_TYPE_LD2410: return "LD2410";
        case MMWAVE_TYPE_MOCK: return "Mock";
        default: return "None";
    }
}

#endif
```

---

## 6. 风险、边界与改进建议

### 6.1 接口风险

| 风险 | 等级 | 描述 | 缓解 |
|------|------|------|------|
| ABI 变化 | 中 | 结构体字段增减导致二进制不兼容 | 使用版本字段，预留填充 |
| 枚举扩展 | 低 | 新传感器类型值冲突 | 预留充足范围 (3-98) |
| 能力标志耗尽 | 低 | 6 位已用，仅剩 10 位 | 可扩展到 uint32_t |

### 6.2 边界条件

1. **浮点精度**
   ```c
   // heart_rate_bpm: 单精度浮点
   // 范围: 0.0 - 250.0
   // 精度: ~0.001 BPM (足够)
   ```

2. **时间戳溢出**
   ```c
   // last_update_us: int64_t
   // 溢出时间: 292471 年 (足够)
   ```

3. **帧计数器**
   ```c
   // frame_count: uint32_t
   // 溢出时间: 约 6.8 年 (@ 20Hz)
   ```

### 6.3 改进建议

#### 高优先级

1. **添加版本字段**
   ```c
   typedef struct {
       uint16_t version;  // 新增: 结构体版本
       mmwave_type_t type;
       // ...
   } mmwave_state_t;
   #define MMWAVE_STATE_VERSION 1
   ```

2. **扩展能力标志到 32 位**
   ```c
   // 当前: uint16_t capabilities
   // 建议: uint32_t capabilities
   // 预留更多扩展空间
   ```

#### 中优先级

3. **添加传感器元数据**
   ```c
   typedef struct {
       // ... 现有字段 ...
       char sensor_name[16];     // 传感器型号字符串
       char firmware_ver[8];     // 固件版本
       uint32_t serial_number;   // 序列号
   } mmwave_state_t;
   ```

4. **分离只读和可变状态**
   ```c
   typedef struct {
       mmwave_type_t type;
       uint32_t capabilities;
       // ... 静态信息 ...
   } mmwave_info_t;
   
   typedef struct {
       float heart_rate_bpm;
       // ... 动态数据 ...
   } mmwave_data_t;
   ```

#### 低优先级

5. **添加配置结构**
   ```c
   typedef struct {
       int uart_tx_pin;
       int uart_rx_pin;
       uint32_t baud_rate;
       uint32_t probe_timeout_ms;
   } mmwave_config_t;
   
   esp_err_t mmwave_sensor_init_ex(const mmwave_config_t *config);
   ```

6. **异步回调接口**
   ```c
   typedef void (*mmwave_data_cb_t)(const mmwave_state_t *state);
   void mmwave_set_data_callback(mmwave_data_cb_t cb);
   ```

### 6.4 文档改进

1. **添加单位注释**
   ```c
   float distance_cm;       /**< Distance in centimeters (cm) */
   int64_t last_update_us;  /**< Timestamp in microseconds (us) */
   ```

2. **添加范围注释**
   ```c
   float heart_rate_bpm;    /**< 0.0 if unavailable, typical range 30-200 */
   ```

---

## 7. 与 ADR-063 的关联

### 7.1 ADR-063 要求

> 实现 mmWave 传感器 UART 驱动，支持自动检测 Seeed MR60BHA2 和 HLK-LD2410

### 7.2 实现映射

| ADR-063 要求 | 本文件实现 |
|--------------|------------|
| 自动检测 | `mmwave_sensor_init()` 内部实现 |
| 双协议支持 | `mmwave_type_t` 枚举 |
| 能力报告 | `capabilities` 位掩码 |
| 线程安全 | `mmwave_sensor_get_state()` 快照模式 |

### 7.3 数据融合接口

```c
// edge_fused_vitals_pkt_t 使用 mmwave 数据:
typedef struct {
    // ... CSI vitals ...
    float    mmwave_hr_bpm;   // 来自 mmwave_state_t.heart_rate_bpm
    float    mmwave_br_bpm;   // 来自 mmwave_state_t.breathing_rate
    float    mmwave_distance; // 来自 mmwave_state_t.distance_cm
    uint8_t  mmwave_targets;  // 来自 mmwave_state_t.target_count
} edge_fused_vitals_pkt_t;
```
