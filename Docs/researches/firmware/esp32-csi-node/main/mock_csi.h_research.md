# mock_csi.h 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/mock_csi.h`
- **大小**: 4,012 bytes
- **所属模块**: ESP32-S3 CSI Node - Mock CSI 生成器接口
- **架构标准**: ADR-061

---

## 1. 场景与职责

### 1.1 核心定位
`mock_csi.h` 是 Mock CSI 生成器的**公共接口定义文件**，为 QEMU 测试环境提供合成 CSI 数据的类型定义、场景枚举和 API 声明。

### 1.2 设计目标

| 目标 | 实现方式 |
|------|----------|
| **测试可重复** | LFSR 伪随机 + 固定种子 |
| **场景覆盖** | 10 种预定义测试场景 |
| **物理真实** | 基于信道模型和人体运动模型 |
| **易于扩展** | 清晰的场景枚举和状态结构 |

### 1.3 使用场景

1. **QEMU 测试**: `main.c` 在 `CONFIG_CSI_MOCK_ENABLED` 时初始化
2. **场景选择**: 通过 `mock_scenario_t` 选择测试用例
3. **状态监控**: 读取 `mock_state_t` 验证生成进度
4. **CI 集成**: `MOCK_SCENARIO_ALL` 运行完整回归测试

---

## 2. 功能点目的

### 2.1 时序常量

```c
#define MOCK_CSI_INTERVAL_MS    50   // 20 Hz 采样率
```

**设计依据**:
- 匹配真实 WiFi CSI 典型采样率
- 50ms 周期足够短以捕捉呼吸和心跳
- 与 `edge_processing.c` 的处理速率匹配

### 2.2 HT20 子载波几何

```c
#define MOCK_N_SUBCARRIERS      52   // HT20 模式子载波数
#define MOCK_IQ_LEN             (MOCK_N_SUBCARRIERS * 2)  // 104 bytes
```

**802.11n HT20 子载波分布**:
```
总子载波: 64 (FFT 大小)
数据子载波: 52
- 数据: 48
- 导频: 4
保护带: 12 (两侧各 6 个)
DC: 1 (中心)
```

### 2.3 场景枚举 (`mock_scenario_t`)

```c
typedef enum {
    MOCK_SCENARIO_EMPTY         = 0,   // 空房间基线
    MOCK_SCENARIO_STATIC_PERSON = 1,   // 静态人员
    MOCK_SCENARIO_WALKING       = 2,   // 行走
    MOCK_SCENARIO_FALL          = 3,   // 跌倒事件
    MOCK_SCENARIO_MULTI_PERSON  = 4,   // 多人
    MOCK_SCENARIO_CHANNEL_SWEEP = 5,   // 信道扫描
    MOCK_SCENARIO_MAC_FILTER    = 6,   // MAC 过滤
    MOCK_SCENARIO_RING_OVERFLOW = 7,   // 缓冲区溢出
    MOCK_SCENARIO_BOUNDARY_RSSI = 8,   // RSSI 边界
    MOCK_SCENARIO_ZERO_LENGTH   = 9,   // 零长度错误
    
    MOCK_SCENARIO_COUNT         = 10,  // 场景总数
    MOCK_SCENARIO_ALL           = 255  // 顺序运行所有
} mock_scenario_t;
```

**场景分类**:
| 类别 | 场景 | 测试目标 |
|------|------|----------|
| 基础功能 | 0, 1, 2 | presence/motion 检测 |
| 安全关键 | 3 | 跌倒检测 |
| 高级功能 | 4, 5 | 多人/多频 |
| 边界测试 | 6, 7, 8, 9 | 错误处理/边界条件 |

### 2.4 状态结构 (`mock_state_t`)

```c
typedef struct {
    uint8_t  scenario;          // 当前场景 ID
    uint32_t frame_count;       // 总帧计数
    
    // 人员 1 状态
    float    person_x;          // X 位置 (米)
    float    person_speed;      // 速度 (米/秒)
    float    breathing_phase;   // 呼吸相位 (弧度)
    
    // 人员 2 状态 (多人场景)
    float    person2_x;
    float    person2_speed;
    
    // 信道扫描
    uint8_t  channel_idx;       // 当前信道索引
    
    // RSSI 边界
    int8_t   rssi_sweep;        // 当前 RSSI 值
    
    // 场景管理
    int64_t  scenario_start_ms; // 场景开始时间
    uint8_t  all_idx;           // SCENARIO_ALL 模式索引
} mock_state_t;
```

### 2.5 API 设计

#### 初始化
```c
esp_err_t mock_csi_init(uint8_t scenario);
```
- `scenario`: 0-9 或 255 (ALL)
- 创建 `esp_timer`，50ms 周期
- 返回 `ESP_ERR_INVALID_STATE` 如果已运行

#### 停止
```c
void mock_csi_stop(void);
```
- 安全停止，可重复调用
- 释放定时器资源

#### 帧计数
```c
uint32_t mock_csi_get_frame_count(void);
```
- 用于测试验证
- 确认生成了预期数量的帧

---

## 3. 具体技术实现

### 3.1 头文件结构

```c
#ifndef MOCK_CSI_H
#define MOCK_CSI_H

#include <stdint.h>
#include "esp_err.h"

#ifdef __cplusplus
extern "C" {
#endif

// ... 常量定义 ...
// ... 枚举定义 ...
// ... 结构定义 ...
// ... API 声明 ...

#ifdef __cplusplus
}
#endif

#endif /* MOCK_CSI_H */
```

### 3.2 C++ 兼容性

```c
#ifdef __cplusplus
extern "C" {
#endif

// API 声明

#ifdef __cplusplus
}
#endif
```

**用途**: 允许 C++ 测试框架链接此头文件

### 3.3 内存布局分析

```
mock_state_t 内存布局 (假设 4 字节对齐):

Offset  Field                    Size  Align
------  -----                    ----  -----
0       scenario                 1     1
1       [padding]                3     -
4       frame_count              4     4
8       person_x                 4     4
12      person_speed             4     4
16      breathing_phase          4     4
20      person2_x                4     4
24      person2_speed            4     4
28      channel_idx              1     1
29      rssi_sweep               1     1
30      [padding]                2     -
32      scenario_start_ms        8     8
40      all_idx                  1     1
41      [padding]                3     -
44      [end]                    -     -

实际大小: 44 bytes (可能填充到 44 或 48)
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件引用关系

```
mock_csi.h
├── 被引用者:
│   ├── main.c              (条件初始化)
│   ├── mock_csi.c          (实现)
│   └── edge_processing.h   (数据注入接口)
├── 引用者:
│   ├── <stdint.h>
│   └── "esp_err.h"
```

### 4.2 代码行分析

| 行号范围 | 内容 | 说明 |
|----------|------|------|
| 1-16 | 文件头注释 | ADR-061 引用，信号模型说明 |
| 18-19 | 头文件保护 | 标准宏保护 |
| 21-22 | 系统头文件 | 最小依赖 |
| 24-26 | C++ 保护开始 | extern "C" |
| 28-31 | 时序常量 | 20Hz 定义 |
| 33-39 | 子载波常量 | HT20 几何 |
| 41-58 | 场景枚举 | 10 场景 + ALL |
| 60-75 | 状态结构 | mock_state_t |
| 77-101 | API 声明 | init/stop/get_frame_count |
| 103-105 | C++ 保护结束 | |
| 107 | 头文件结束 | #endif |

---

## 5. 依赖与外部交互

### 5.1 编译时依赖

| 依赖项 | 用途 | 替代方案 |
|--------|------|----------|
| `stdint.h` | 固定宽度类型 | 无 |
| `esp_err.h` | ESP 错误码 | 定义本地枚举 |

### 5.2 运行时依赖

| 模块 | 交互 | 说明 |
|------|------|------|
| `mock_csi.c` | 实现 | 必须链接 |
| `main.c` | 条件调用 | `#ifdef CONFIG_CSI_MOCK_ENABLED` |
| `edge_processing.c` | 数据消费 | `edge_enqueue_csi()` |

### 5.3 条件编译使用

```c
// main.c 中的使用模式
#ifdef CONFIG_CSI_MOCK_ENABLED
#include "mock_csi.h"

// 初始化
esp_err_t mock_ret = mock_csi_init(CONFIG_CSI_MOCK_SCENARIO);
if (mock_ret != ESP_OK) { ... }

#else
// 真实 CSI 采集
csi_collector_init();
#endif
```

---

## 6. 风险、边界与改进建议

### 6.1 接口风险

| 风险 | 等级 | 描述 | 缓解 |
|------|------|------|------|
| 场景 ID 越界 | 中 | 传入无效场景值 | `mock_csi_init` 应验证 |
| 状态结构变化 | 低 | 新增字段导致 ABI 不兼容 | 添加版本字段 |
| 重复初始化 | 低 | 多次调用 `mock_csi_init` | 返回 `ESP_ERR_INVALID_STATE` |

### 6.2 边界条件

1. **场景 ID 范围**
   ```c
   // 有效: 0-9, 255
   // 无效: 10-254
   // 实现: default case 回退到 EMPTY
   ```

2. **帧计数器溢出**
   ```c
   // frame_count: uint32_t
   // 溢出时间: 约 6.8 年 @ 20Hz
   // 测试场景: 可忽略
   ```

3. **时间戳溢出**
   ```c
   // scenario_start_ms: int64_t
   // 溢出时间: 292471 年
   // 绝对安全
   ```

### 6.3 改进建议

#### 高优先级

1. **添加版本字段**
   ```c
   typedef struct {
       uint16_t version;  // MOCK_STATE_VERSION = 1
       uint8_t  scenario;
       // ...
   } mock_state_t;
   ```

2. **场景验证 API**
   ```c
   bool mock_csi_is_valid_scenario(uint8_t scenario);
   // 返回 true if scenario <= 9 or scenario == 255
   ```

#### 中优先级

3. **扩展状态信息**
   ```c
   typedef struct {
       // ... 现有字段 ...
       float    current_rssi;      // 当前 RSSI
       uint8_t  current_channel;   // 当前信道
       uint32_t dropped_frames;    // 丢弃帧数
   } mock_state_t;
   ```

4. **场景元数据**
   ```c
   typedef struct {
       const char *name;
       const char *description;
       uint32_t expected_duration_ms;
   } mock_scenario_info_t;
   
   const mock_scenario_info_t *mock_csi_get_scenario_info(uint8_t scenario);
   ```

#### 低优先级

5. **动态场景注册**
   ```c
   typedef void (*mock_generator_fn_t)(uint8_t *iq, uint8_t *ch, int8_t *rssi);
   
   esp_err_t mock_csi_register_scenario(uint8_t id, 
                                        const char *name,
                                        mock_generator_fn_t generator);
   ```

6. **配置结构**
   ```c
   typedef struct {
       uint32_t interval_ms;       // 默认 50
       uint32_t duration_ms;       // 默认 5000
       uint32_t seed;              // LFSR 种子
   } mock_config_t;
   
   esp_err_t mock_csi_init_ex(const mock_config_t *config, uint8_t scenario);
   ```

### 6.4 文档改进

1. **场景详细说明**
   ```c
   /**
    * Scenario 3: Fall event
    * - Normal walking for 70% of duration
    * - Abrupt phase jump (3.14 rad) for 5 frames
    * - Tests fall detection algorithm
    */
   MOCK_SCENARIO_FALL = 3,
   ```

2. **单位注释**
   ```c
   float person_x;          /**< Position in meters (0-6) */
   float person_speed;      /**< Speed in meters/second */
   int64_t scenario_start_ms; /**< Timestamp in milliseconds */
   ```

---

## 7. 与 ADR-061 的关联

### 7.1 ADR-061 要求

> 实现 Mock CSI 生成器，用于 ESP32-S3 QEMU 测试，生成合成 CSI 帧注入边缘处理管道

### 7.2 实现映射

| ADR-061 要求 | 本文件实现 |
|--------------|------------|
| 20Hz 采样率 | `MOCK_CSI_INTERVAL_MS = 50` |
| HT20 52 子载波 | `MOCK_N_SUBCARRIERS = 52` |
| 多场景支持 | `mock_scenario_t` 枚举 |
| 确定性输出 | LFSR 种子 0xDEADBEEF |
| 数据注入 | `edge_enqueue_csi()` 调用 |

### 7.3 测试覆盖矩阵

| ADR-061 测试项 | 对应场景 | 验证方法 |
|----------------|----------|----------|
| 空房间基线 | EMPTY | presence=false |
| 静态人员 | STATIC_PERSON | 呼吸率检测 |
| 运动检测 | WALKING | 位置变化 |
| 跌倒检测 | FALL | 相位突变检测 |
| 多人分离 | MULTI_PERSON | 多目标跟踪 |
| 信道切换 | CHANNEL_SWEEP | 多频算法 |
| 错误处理 | ZERO_LENGTH | 异常路径 |
