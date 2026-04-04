# mock_csi.h 深度研究文档

## 1. 场景与职责

`mock_csi.h` 是 ADR-061 模拟 CSI 生成器的公共接口头文件，定义了：

- **场景枚举**：10 种测试场景标识符
- **时序常量**：模拟 CSI 帧间隔和几何参数
- **状态结构**：生成器内部状态追踪
- **公共 API**：初始化、停止、帧计数查询

### 设计目标
1. **测试可重复性**：确定性 LFSR 噪声，相同种子产生相同序列
2. **场景覆盖**：覆盖空房间、静态、运动、跌倒、多人等典型场景
3. **CI/CD 集成**：支持 QEMU 自动化测试流水线
4. **零硬件依赖**：纯软件生成，无需 WiFi 射频硬件

## 2. 功能点目的

### 2.1 场景枚举定义
```c
typedef enum {
    MOCK_SCENARIO_EMPTY         = 0,   // 空房间基线
    MOCK_SCENARIO_STATIC_PERSON = 1,   // 静态人员 + 呼吸
    MOCK_SCENARIO_WALKING       = 2,   // 人员走动
    MOCK_SCENARIO_FALL          = 3,   // 跌倒事件
    MOCK_SCENARIO_MULTI_PERSON  = 4,   // 多人场景
    MOCK_SCENARIO_CHANNEL_SWEEP = 5,   // 信道扫描
    MOCK_SCENARIO_MAC_FILTER    = 6,   // MAC 过滤测试
    MOCK_SCENARIO_RING_OVERFLOW = 7,   // 环形缓冲区溢出
    MOCK_SCENARIO_BOUNDARY_RSSI = 8,   // RSSI 边界扫描
    MOCK_SCENARIO_ZERO_LENGTH   = 9,   // 零长度错误

    MOCK_SCENARIO_COUNT         = 10,  // 场景总数
    MOCK_SCENARIO_ALL           = 255  // 顺序运行所有
} mock_scenario_t;
```

**场景设计原则**：
- 0-9：具体测试场景，可单独运行
- 10：元数据，用于数组大小定义
- 255：特殊值，顺序执行全部场景（回归测试）

### 2.2 时序与几何常量
```c
// 时序
#define MOCK_CSI_INTERVAL_MS    50      // 20 Hz 采样率

// HT20 子载波几何
#define MOCK_N_SUBCARRIERS      52      // 802.11n HT20 子载波数
#define MOCK_IQ_LEN             104     // 52 * 2 (I+Q)
```

**HT20 子载波分布**：
- 数据子载波：48
- 导频子载波：4
- 直流子载波：1（空）
- 保护带：两侧各 6 个未使用子载波
- 总计：52 个有效子载波位置

### 2.3 状态结构
```c
typedef struct {
    uint8_t  scenario;          // 当前激活的场景
    uint32_t frame_count;       // 自启动以来的总帧数
    
    // 人员 1 状态
    float    person_x;          // X 位置（米）
    float    person_speed;      // 移动速度（m/s）
    float    breathing_phase;   // 呼吸相位（弧度）
    
    // 人员 2 状态（多人场景）
    float    person2_x;
    float    person2_speed;
    
    // 信道扫描状态
    uint8_t  channel_idx;       // 当前信道索引
    
    // RSSI 边界扫描状态
    int8_t   rssi_sweep;        // 当前 RSSI 值
    
    // 时序管理
    int64_t  scenario_start_ms; // 当前场景开始时间戳
    uint8_t  all_idx;           // SCENARIO_ALL 模式下的场景索引
} mock_state_t;
```

## 3. 具体技术实现

### 3.1 内存布局

```
mock_state_t (预计 48-56 字节)
├─ scenario           (1 byte)
├─ padding            (3 bytes)
├─ frame_count        (4 bytes)
├─ person_x           (4 bytes, float)
├─ person_speed       (4 bytes, float)
├─ breathing_phase    (4 bytes, float)
├─ person2_x          (4 bytes, float)
├─ person2_speed      (4 bytes, float)
├─ channel_idx        (1 byte)
├─ rssi_sweep         (1 byte)
├─ padding            (2 bytes)
├─ scenario_start_ms  (8 bytes, int64)
└─ all_idx            (1 byte)
```

### 3.2 API 设计

**初始化 API**：
```c
esp_err_t mock_csi_init(uint8_t scenario);
```
- 参数：场景 ID（0-9 或 255）
- 创建周期性 esp_timer，50ms 间隔
- 返回 ESP_ERR_INVALID_STATE 如果已在运行

**停止 API**：
```c
void mock_csi_stop(void);
```
- 安全调用（空操作如果未运行）
- 停止并删除定时器
- 记录总帧数到日志

**查询 API**：
```c
uint32_t mock_csi_get_frame_count(void);
```
- 用于测试验证（预期帧数 vs 实际）
- 可用于性能基准测试

## 4. 关键代码路径与文件引用

### 4.1 引用关系

```
mock_csi.h
    ↑
    ├── mock_csi.c       # 实现文件
    ├── main.c           # 系统初始化调用
    └── edge_processing.h # 数据流向声明
```

### 4.2 主程序集成

```c
// main.c:160-167
#ifdef CONFIG_CSI_MOCK_ENABLED
    esp_err_t mock_ret = mock_csi_init(CONFIG_CSI_MOCK_SCENARIO);
    // CONFIG_CSI_MOCK_SCENARIO 通过 Kconfig 配置
    // 默认值为 0 (EMPTY)，可设置为 255 (ALL)
#endif
```

### 4.3 配置依赖

**Kconfig 选项**（通过 sdkconfig.h）：
```c
CONFIG_CSI_MOCK_ENABLED              // 启用模拟器编译
CONFIG_CSI_MOCK_SCENARIO             // 默认场景 ID
CONFIG_CSI_MOCK_SCENARIO_DURATION_MS // 每场景持续时间
CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT    // 跳过 WiFi 初始化
```

## 5. 依赖与外部交互

### 5.1 标准库依赖

```c
#include <stdint.h>      // 固定宽度整数
#include "esp_err.h"     // ESP-IDF 错误码
```

### 5.2 与边缘处理层协作

虽然头文件不直接引用，但设计意图明确：

```c
// mock_csi.c 通过以下方式注入数据：
edge_enqueue_csi(iq_buf, iq_len, rssi, channel);

// 参数映射：
// - iq_buf: 104 字节 I/Q 数据（mock 生成）
// - iq_len: MOCK_IQ_LEN (104)
// - rssi: 场景相关（-60 到 -38 dBm）
// - channel: 场景相关（6 或扫描序列）
```

## 6. 风险、边界与改进建议

### 6.1 接口契约风险

| 风险 | 描述 | 缓解 |
|------|------|------|
| 场景 ID 越界 | 传入无效场景 ID | 实现层回退到 EMPTY |
| 重复初始化 | 多次调用 init | 返回 ESP_ERR_INVALID_STATE |
| 状态未清零 | 残留状态影响新场景 | init 中 memset(&s_state, 0, ...) |

### 6.2 扩展性边界

**当前限制**：
- 固定 52 子载波（HT20）
- 最多 2 人模拟
- 固定 20 Hz 采样率
- 2.4GHz 信道 6 为主

**预留扩展点**：
```c
// 建议：HT40 支持
#define MOCK_N_SUBCARRIERS_HT40  108  // 56+52

// 建议：5GHz 信道
static const uint8_t s_5g_channels[] = {36, 40, 44, 48, ...};

// 建议：可变采样率
#define MOCK_CSI_INTERVAL_MS_MIN  20   // 50 Hz
#define MOCK_CSI_INTERVAL_MS_MAX  100  // 10 Hz
```

### 6.3 改进建议

1. **场景配置结构**：
   ```c
   typedef struct {
       uint8_t scenario_id;
       const char *name;
       uint32_t duration_ms;
       float default_person_x;
       float default_speed;
       int8_t default_rssi;
   } mock_scenario_desc_t;
   
   extern const mock_scenario_desc_t g_scenario_table[MOCK_SCENARIO_COUNT];
   ```

2. **运行时参数**：
   ```c
   // 建议：运行时修改场景参数
   esp_err_t mock_csi_set_param(const char *key, float value);
   // 支持: "person_x", "person_speed", "breathing_rate", etc.
   ```

3. **场景组合**：
   ```c
   // 建议：支持场景序列配置
   typedef struct {
       uint8_t scenarios[8];
       uint8_t count;
       bool loop;
   } mock_scenario_sequence_t;
   
   esp_err_t mock_csi_init_sequence(const mock_scenario_sequence_t *seq);
   ```

4. **数据导出**：
   ```c
   // 建议：导出原始生成数据用于离线分析
   esp_err_t mock_csi_export_frame(uint32_t frame_idx, 
                                   mock_frame_data_t *out);
   ```

5. **与真实数据对比**：
   ```c
   // 建议：添加真实 CSI 数据相似度度量
   float mock_csi_calculate_realism(const uint8_t *real_csi_sample);
   ```

### 6.4 测试建议

- **场景覆盖**：确保每个场景至少运行一次完整周期
- **边界测试**：验证场景 255 (ALL) 正确切换 10 个场景
- **性能测试**：验证 20 Hz 定时器精度（目标 < 1ms 抖动）
- **内存测试**：验证长时间运行无内存泄漏
