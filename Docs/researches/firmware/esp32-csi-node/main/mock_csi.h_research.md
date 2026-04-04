# mock_csi.h 研究报告

## 场景与职责

`mock_csi.h` 是 ADR-061 模拟 CSI 生成器的公共头文件，定义了：

1. **场景标识符**：10 种测试场景的标准化命名和编号
2. **时序常量**：模拟 CSI 帧生成的时间参数
3. **几何常量**：HT20 子载波配置
4. **状态结构**：模拟生成器的内部状态暴露
5. **公共 API**：启动、停止和查询模拟生成器

该头文件是测试框架与模拟 CSI 子系统之间的契约，确保测试用例可以精确控制模拟行为。

## 功能点目的

### 1. 时序常量定义
- **`MOCK_CSI_INTERVAL_MS = 50`**：20 Hz 帧率，与真实 CSI 采集率一致
- **设计决策**：
  - 50ms 是 WiFi 标准帧间隔的典型值
  - 与边缘处理流水线的期望输入率匹配

### 2. HT20 几何定义
- **`MOCK_N_SUBCARRIERS = 52`**：802.11n HT20 模式的子载波数
  - 数据子载波：48
  - 导频子载波：4
  - 总有效子载波：52
- **`MOCK_IQ_LEN = 104`**：52 子载波 × 2 字节 (I + Q)

### 3. 场景枚举 (`mock_scenario_t`)
- **标准化场景 ID**：确保测试用例和固件使用一致的标识
- **元场景 `MOCK_SCENARIO_ALL = 255`**：顺序执行所有场景
- **场景计数 `MOCK_SCENARIO_COUNT = 10`**：便于循环遍历

### 4. 状态结构 (`mock_state_t`)
- **目的**：允许测试框架检查和验证模拟状态
- **关键字段**：
  - `frame_count`：验证帧生成数量
  - `scenario_start_ms`：验证场景切换时机
  - `person_x`：验证运动轨迹

### 5. 生命周期 API
- **`mock_csi_init`**：启动指定场景的模拟
- **`mock_csi_stop`**：清理资源
- **`mock_csi_get_frame_count`**：验证测试进度

## 具体技术实现

### 场景枚举详解

```c
typedef enum {
    MOCK_SCENARIO_EMPTY         = 0,   /* 空房间基线 */
    MOCK_SCENARIO_STATIC_PERSON = 1,   /* 静态人员生命体征 */
    MOCK_SCENARIO_WALKING       = 2,   /* 行走运动检测 */
    MOCK_SCENARIO_FALL          = 3,   /* 跌倒事件 */
    MOCK_SCENARIO_MULTI_PERSON  = 4,   /* 多人分离 */
    MOCK_SCENARIO_CHANNEL_SWEEP = 5,   /* 多频扫描 */
    MOCK_SCENARIO_MAC_FILTER    = 6,   /* MAC 过滤测试 */
    MOCK_SCENARIO_RING_OVERFLOW = 7,   /* 缓冲区压力测试 */
    MOCK_SCENARIO_BOUNDARY_RSSI = 8,   /* 信号边界 */
    MOCK_SCENARIO_ZERO_LENGTH   = 9,   /* 错误处理 */
    
    MOCK_SCENARIO_COUNT         = 10,  /* 场景总数 */
    MOCK_SCENARIO_ALL           = 255  /* 顺序运行所有 */
} mock_scenario_t;
```

**设计决策**：
- 显式数值赋值确保 ABI 稳定性
- `MOCK_SCENARIO_ALL` 使用 255 避免与未来场景冲突
- 场景 0-9 保留给具体场景，255 作为元控制

### 几何常量详解

```c
/* 时序 */
#define MOCK_CSI_INTERVAL_MS    50   /* 20 Hz */

/* HT20 子载波几何 */
#define MOCK_N_SUBCARRIERS      52   /* 802.11n HT20 */
#define MOCK_IQ_LEN             (MOCK_N_SUBCARRIERS * 2)  /* 104 字节 */
```

**参考**：
- 802.11n-2009 标准
- HT20 模式：20 MHz 信道带宽
- 子载波间隔：312.5 kHz

### 状态结构设计

```c
typedef struct {
    uint8_t  scenario;          /* 当前场景 ID */
    uint32_t frame_count;       /* 总帧计数 */
    
    /* 人员 1 状态 */
    float    person_x;          /* X 位置 (米) */
    float    person_speed;      /* 速度 (米/秒) */
    float    breathing_phase;   /* 呼吸相位 (弧度) */
    
    /* 人员 2 状态 (多人场景) */
    float    person2_x;
    float    person2_speed;
    
    /* 信道扫描 */
    uint8_t  channel_idx;       /* 当前信道索引 */
    
    /* RSSI 边界扫描 */
    int8_t   rssi_sweep;        /* 当前 RSSI 值 */
    
    /* 场景管理 */
    int64_t  scenario_start_ms; /* 场景开始时间 */
    uint8_t  all_idx;           /* SCENARIO_ALL 模式索引 */
} mock_state_t;
```

**内存占用**：约 48 字节

### API 设计

```c
/**
 * 初始化并启动模拟 CSI 生成器。
 * 
 * @param scenario  场景 ID (0-9) 或 MOCK_SCENARIO_ALL (255)
 * @return ESP_OK 成功，ESP_ERR_INVALID_STATE 已运行
 */
esp_err_t mock_csi_init(uint8_t scenario);

/**
 * 停止并销毁定时器。
 * 安全调用即使定时器未运行。
 */
void mock_csi_stop(void);

/**
 * 获取总帧计数。
 * 用于测试验证。
 */
uint32_t mock_csi_get_frame_count(void);
```

**设计原则**：
- 简单生命周期管理（init/stop）
- 查询接口用于测试断言
- 无复杂配置，场景参数内聚

## 关键代码路径与文件引用

### 包含关系

```
mock_csi.h
├── <stdint.h>           /* 固定宽度整数 */
└── esp_err.h            /* ESP 错误码 */
```

### 被包含关系

```
main.c ──────┐
             ├──→ mock_csi.h
mock_csi.c ──┘
```

### 使用模式

**启动特定场景**：
```c
esp_err_t ret = mock_csi_init(MOCK_SCENARIO_FALL);
if (ret != ESP_OK) {
    ESP_LOGE(TAG, "Mock CSI init failed");
}
```

**顺序运行所有场景**：
```c
mock_csi_init(MOCK_SCENARIO_ALL);  /* 自动切换场景 */
```

**验证测试进度**：
```c
uint32_t count = mock_csi_get_frame_count();
TEST_ASSERT_EQUAL(expected_frames, count);
```

## 依赖与外部交互

### 标准库依赖

| 头文件 | 用途 |
|---|---|
| `<stdint.h>` | `uint8_t`, `uint32_t`, `int64_t` |

### ESP-IDF 依赖

| 头文件 | 用途 |
|---|---|
| `esp_err.h` | `esp_err_t` 错误码 |

### 模块间契约

**与 main.c 的契约**：
- main.c 根据 `CONFIG_CSI_MOCK_SCENARIO` 选择场景
- 调用 `mock_csi_init()` 启动模拟
- 在固件生命周期结束时可选调用 `mock_csi_stop()`

**与测试框架的契约**：
- 测试用例通过场景 ID 指定测试条件
- 通过 `mock_csi_get_frame_count()` 验证执行进度
- 通过检查边缘处理输出来验证数据质量

## 风险、边界与改进建议

### 设计风险

1. **场景 ID 冲突**
   - 风险：新增场景可能破坏现有测试用例的硬编码 ID
   - 现状：场景 0-9 已定义，255 为 ALL
   - 建议：使用场景名称宏而非裸数字

2. **状态结构 ABI**
   - 风险：`mock_state_t` 变更影响测试工具
   - 现状：无版本字段
   - 建议：添加 `struct_version` 字段

3. **浮点 ABI**
   - 风险：状态中的 `float` 字段在不同平台布局可能不同
   - 现状：ESP32 使用 IEEE 754 单精度

### 边界条件

| 边界 | 定义 | 处理 |
|---|---|---|
| 无效场景 ID | > 9 且 != 255 | 实现默认到 EMPTY |
| 重复初始化 | 定时器已存在 | 返回 ESP_ERR_INVALID_STATE |
| 未初始化查询 | 调用 get_frame_count | 返回 0 |
| 场景完成 | ALL 模式所有场景执行完毕 | 停止生成 |

### 改进建议

1. **场景元数据**
   ```c
   typedef struct {
       const char *name;
       const char *description;
       uint32_t expected_frames;
       float expected_presence_score;
   } mock_scenario_meta_t;
   
   const mock_scenario_meta_t *mock_csi_get_scenario_meta(uint8_t scenario);
   ```

2. **配置扩展**
   ```c
   typedef struct {
       uint8_t scenario;
       uint16_t interval_ms;      /* 覆盖默认 50ms */
       uint16_t duration_ms;      /* 覆盖默认持续时间 */
       float noise_level;         /* 自定义噪声水平 */
   } mock_csi_config_t;
   
   esp_err_t mock_csi_init_ex(const mock_csi_config_t *config);
   ```

3. **回调接口**
   ```c
   typedef void (*mock_csi_callback_t)(const mock_state_t *state);
   
   void mock_csi_set_callback(mock_csi_callback_t cb);
   ```

4. **场景组合**
   ```c
   /* 支持自定义场景序列 */
   uint8_t custom_sequence[] = {0, 1, 3, 1, 0};  /* 空→静态→跌倒→静态→空 */
   mock_csi_init_sequence(custom_sequence, sizeof(custom_sequence));
   ```

5. **统计导出**
   ```c
   typedef struct {
       uint32_t frames_generated;
       uint32_t frames_injected;
       uint32_t frames_dropped;
       float avg_generation_time_us;
   } mock_csi_stats_t;
   
   void mock_csi_get_stats(mock_csi_stats_t *stats);
   ```

### 文档建议

1. **场景详细说明**：为每个场景提供物理场景图示
2. **预期输出**：记录每个场景的边缘处理预期输出
3. **使用示例**：提供典型测试用例的完整代码
4. **性能特征**：记录各场景的计算开销
