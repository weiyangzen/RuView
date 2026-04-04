# ESP32-CSI-Node Test 目录深度研究文档

## 1. 场景与职责

### 1.1 目录定位

`firmware/esp32-csi-node/test` 是 ESP32 CSI（Channel State Information）固件项目的**主机端模糊测试（Host-based Fuzzing）套件**，遵循 ADR-061 Layer 6 架构决策。该目录实现了脱离 ESP-IDF 硬件依赖的单元测试与模糊测试能力，可在 Linux/macOS 主机上使用 clang + libFuzzer 运行。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **模糊测试目标** | 提供三个 libFuzzer 目标，分别测试 CSI 序列化、边缘队列、NVS 配置验证 |
| **ESP-IDF 桩实现** | 提供完整的 ESP-IDF API 桩（stubs），使固件代码可在主机编译运行 |
| **边界条件验证** | 通过语料库（corpus）驱动，测试极端输入条件下的鲁棒性 |
| **内存安全检测** | 集成 AddressSanitizer (ASAN) 和 UndefinedBehaviorSanitizer (UBSAN) |

### 1.3 与生产代码的关系

```
测试目录结构                    生产代码依赖
─────────────────────────────────────────────────────────
test/fuzz_csi_serialize.c  →  ../main/csi_collector.c
                             ../main/csi_collector.h
test/fuzz_edge_enqueue.c   →  ../main/edge_processing.c (逻辑复现)
test/fuzz_nvs_config.c     →  ../main/nvs_config.h
                             ../main/nvs_config.c (逻辑复现)
test/stubs/esp_stubs.c/h   →  提供 ESP-IDF 全 API 桩
```

---

## 2. 功能点目的

### 2.1 功能点总览

| 功能点 | 文件 | 测试目标 | 对应 ADR |
|--------|------|----------|----------|
| CSI 序列化模糊测试 | `fuzz_csi_serialize.c` | `csi_serialize_frame()` | ADR-018 |
| 边缘队列模糊测试 | `fuzz_edge_enqueue.c` | `edge_enqueue_csi()` / SPSC 环形缓冲区 | ADR-039 |
| NVS 配置模糊测试 | `fuzz_nvs_config.c` | `nvs_config_load()` 验证逻辑 | ADR-029/039/040 |
| ESP-IDF 桩系统 | `stubs/esp_stubs.c/h` | 全 ESP-IDF API 模拟 | ADR-061 |

### 2.2 各功能点详细目的

#### 2.2.1 CSI 序列化模糊测试 (`fuzz_csi_serialize.c`)

**目的**：验证 `csi_serialize_frame()` 函数在面对畸形或极端 `wifi_csi_info_t` 输入时的鲁棒性。

**测试场景**：
- 正常操作：fuzz 控制的 RSSI、信道、I/Q 长度和数据
- NULL 指针：`info == NULL`、`buf == NULL`、`info->buf == NULL`
- 极端信道值：0（无效）、15（4-bit 最大值）
- 极端 RSSI：-128、127（int8 边界）
- 零长度 I/Q：`info->len == 0`
- 缓冲区大小边界：精确匹配 header size + iq_len

#### 2.2.2 边缘队列模糊测试 (`fuzz_edge_enqueue.c`)

**目的**：验证 SPSC（单生产者单消费者）环形缓冲区在快速入队场景下的正确性，特别是溢出处理和数据完整性。

**测试场景**：
- 快速连续入队（Rapid-fire enqueues）
- I/Q 长度从 0 到超过 `EDGE_MAX_IQ_BYTES`（1024）的边界
- 环形缓冲区满时的丢帧处理
- 入队/出队交错模式
- 内存越界检测（Canary 机制）

#### 2.2.3 NVS 配置模糊测试 (`fuzz_nvs_config.c`)

**目的**：验证 NVS 配置加载时的所有验证范围检查，确保无效配置不会导致系统崩溃或进入未定义状态。

**测试字段**：
- `hop_count`: 1..NVS_CFG_HOP_MAX (6)
- `dwell_ms`: >= 10
- `tdm_node_count`: >= 1
- `edge_tier`: 0..2
- `vital_window`: 32..256
- `vital_interval_ms`: >= 100
- `top_k_count`: 1..32
- `power_duty`: 10..100
- `wasm_max_modules`: 1..8
- `csi_channel`: 1-14 (2.4GHz) 或 36-177 (5GHz)
- TDM 槽位验证：`tdm_slot_index < tdm_node_count`
- 字符串字段边界：SSID (33B)、密码 (65B)、IP (16B)
- 阈值定点转换：`value * 1000` 的浮点转换

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 SPSC 环形缓冲区（fuzz_edge_enqueue.c）

```c
#define EDGE_RING_SLOTS       16
#define EDGE_MAX_IQ_BYTES     1024
#define EDGE_MAX_SUBCARRIERS  128

typedef struct {
    uint8_t  iq_data[EDGE_MAX_IQ_BYTES];  // 原始 I/Q 数据
    uint16_t iq_len;                      // 实际 I/Q 长度
    int8_t   rssi;                        // 信号强度
    uint8_t  channel;                     // WiFi 信道
    uint32_t timestamp_us;                // 微秒时间戳
} fuzz_ring_slot_t;

typedef struct {
    fuzz_ring_slot_t slots[EDGE_RING_SLOTS];  // 16 个槽位
    volatile uint32_t head;   // 生产者写入位置（Core 0）
    volatile uint32_t tail;   // 消费者读取位置（Core 1）
} fuzz_ring_buf_t;
```

**关键设计**：
- 使用 `volatile` 修饰 head/tail 确保多核可见性
- `__sync_synchronize()` 内存屏障保证数据可见性
- 牺牲一个槽位区分满/空状态（(head+1)%N == tail 表示满）

#### 3.1.2 CSI 帧头部（ADR-018）

```c
#define CSI_MAGIC        0xC5110001
#define CSI_HEADER_SIZE  20
#define CSI_MAX_FRAME_SIZE (CSI_HEADER_SIZE + 4 * 256 * 2)  // 2068 bytes

// 帧布局（小端序）：
// [0..3]   Magic: 0xC5110001
// [4]      Node ID
// [5]      天线数量
// [6..7]   子载波数量 (len / (2 * n_antennas))
// [8..11]  频率 MHz（从信道推导）
// [12..15] 序列号
// [16]     RSSI (i8)
// [17]     噪声底 (i8)
// [18..19] 保留
// [20..]   I/Q 数据
```

#### 3.1.3 NVS 配置结构（nvs_config.h）

```c
typedef struct {
    // 基础网络配置
    char     wifi_ssid[33];
    char     wifi_password[65];
    char     target_ip[16];
    uint16_t target_port;
    uint8_t  node_id;
    
    // ADR-029: 信道跳频/TDM
    uint8_t  channel_hop_count;
    uint8_t  channel_list[6];
    uint32_t dwell_ms;
    uint8_t  tdm_slot_index;
    uint8_t  tdm_node_count;
    
    // ADR-039: 边缘智能
    uint8_t  edge_tier;           // 0=raw, 1=basic, 2=full
    float    presence_thresh;
    float    fall_thresh;
    uint16_t vital_window;
    uint16_t vital_interval_ms;
    uint8_t  top_k_count;
    uint8_t  power_duty;
    
    // ADR-040: WASM 可编程感知
    uint8_t  wasm_max_modules;
    uint8_t  wasm_verify;
    uint8_t  wasm_pubkey[32];
    uint8_t  wasm_pubkey_valid;
    
    // ADR-060: 信道覆盖/MAC 过滤
    uint8_t  csi_channel;
    uint8_t  filter_mac[6];
    uint8_t  filter_mac_set;
    
    // ADR-066: Swarm 桥接
    char     seed_url[64];
    char     seed_token[64];
    char     zone_name[16];
    uint16_t swarm_heartbeat_sec;
    uint16_t swarm_ingest_sec;
} nvs_config_t;
```

### 3.2 关键流程

#### 3.2.1 环形缓冲区入队流程（ring_push）

```c
static bool ring_push(const uint8_t *iq, uint16_t len,
                       int8_t rssi, uint8_t channel)
{
    // 1. 计算下一个 head 位置
    uint32_t next = (s_ring.head + 1) % EDGE_RING_SLOTS;
    
    // 2. 检查是否已满
    if (next == s_ring.tail) {
        return false;  // 满，丢帧
    }
    
    // 3. 写入槽位（自动截断超长数据）
    fuzz_ring_slot_t *slot = &s_ring.slots[s_ring.head];
    uint16_t copy_len = (len > EDGE_MAX_IQ_BYTES) ? EDGE_MAX_IQ_BYTES : len;
    memcpy(slot->iq_data, iq, copy_len);
    slot->iq_len = copy_len;
    slot->rssi = rssi;
    slot->channel = channel;
    slot->timestamp_us = (uint32_t)(esp_timer_get_time() & 0xFFFFFFFF);
    
    // 4. 内存屏障 + 更新 head
    __sync_synchronize();
    s_ring.head = next;
    return true;
}
```

#### 3.2.2 CSI 序列化流程（csi_serialize_frame）

```c
size_t csi_serialize_frame(const wifi_csi_info_t *info, uint8_t *buf, size_t buf_len)
{
    // 1. 参数校验
    if (info == NULL || buf == NULL || info->buf == NULL) return 0;
    
    // 2. 计算帧大小
    uint16_t iq_len = (uint16_t)info->len;
    size_t frame_size = CSI_HEADER_SIZE + iq_len;
    if (frame_size > buf_len) return 0;  // 缓冲区不足
    
    // 3. 推导频率
    uint8_t channel = info->rx_ctrl.channel;
    uint32_t freq_mhz;
    if (channel >= 1 && channel <= 13) {
        freq_mhz = 2412 + (channel - 1) * 5;  // 2.4GHz
    } else if (channel == 14) {
        freq_mhz = 2484;  // 日本信道 14
    } else if (channel >= 36 && channel <= 177) {
        freq_mhz = 5000 + channel * 5;  // 5GHz
    } else {
        freq_mhz = 0;
    }
    
    // 4. 填充头部
    memcpy(&buf[0], &CSI_MAGIC, 4);
    buf[4] = g_nvs_config.node_id;
    buf[5] = n_antennas;
    memcpy(&buf[6], &n_subcarriers, 2);
    memcpy(&buf[8], &freq_mhz, 4);
    memcpy(&buf[12], &seq, 4);
    buf[16] = (uint8_t)(int8_t)info->rx_ctrl.rssi;
    buf[17] = (uint8_t)(int8_t)info->rx_ctrl.noise_floor;
    buf[18] = buf[19] = 0;  // 保留
    
    // 5. 复制 I/Q 数据
    memcpy(&buf[CSI_HEADER_SIZE], info->buf, iq_len);
    return frame_size;
}
```

#### 3.2.3 Fuzz 输入协议（fuzz_edge_enqueue.c）

```
每个"入队命令"格式（小端序）：
┌─────────┬─────────┬─────────┬─────────┬─────────────────────┐
│ iq_len  │  rssi   │ channel │ iq_data │ ...下一个命令...    │
│ (2 bytes│ (1 byte)│ (1 byte)│(变长)   │                     │
│  LE u16)│  int8   │  uint8  │         │                     │
└─────────┴─────────┴─────────┴─────────┴─────────────────────┘

处理流程：
1. 从 fuzz 数据解析 iq_len, rssi, channel
2. 准备 iq_buf（大小 EDGE_MAX_IQ_BYTES + 128）
3. 从剩余 fuzz 数据复制到 iq_buf
4. 调用 ring_push(iq_buf, iq_len, rssi, channel)
5. 如果返回 false（满），则 ring_pop 一个槽位后重试
6. 每 8 次操作检查一次 canary
```

### 3.3 协议与格式

#### 3.3.1 Fuzz 语料库格式

| 语料文件 | 大小 | 用途 | 内容特征 |
|----------|------|------|----------|
| `seed_normal.bin` | 111B | CSI 序列化基础测试 | 标准 I/Q 数据模式 |
| `seed_large.bin` | 2055B | 大缓冲区测试 | 接近 CSI_MAX_FRAME_SIZE |
| `seed_empty.bin` | 7B | 空/最小输入测试 | 边界条件 |
| `seed_edge_normal.bin` | 540B | 边缘队列正常操作 | 多个入队命令序列 |
| `seed_edge_overflow.bin` | 2176B | 边缘队列溢出测试 | 超过 16 槽位的快速入队 |
| `seed_nvs.bin` | 32B | NVS 配置测试 | 结构化配置字段 |

#### 3.3.2 ESP-IDF 桩类型映射

| ESP-IDF 类型 | 桩实现 | 说明 |
|--------------|--------|------|
| `esp_err_t` | `typedef int` | 错误码兼容 |
| `wifi_csi_info_t` | 自定义结构 | 仅含必要字段 |
| `wifi_pkt_rx_ctrl_t` | 位域结构 | 匹配 ESP32 硬件格式 |
| `esp_timer_handle_t` | `void*` | 模拟句柄 |
| `nvs_handle_t` | `uint32_t` | 模拟句柄 |
| FreeRTOS 任务/队列 | 空操作/模拟 | 主机环境无调度器 |

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图

```
test/
├── Makefile                    # 构建系统
├── fuzz_csi_serialize.c        # CSI 序列化模糊测试
│   ├── esp_stubs.h             # ESP-IDF 桩头文件
│   ├── nvs_config.h            # 生产代码配置结构
│   └── csi_collector.h         # 生产代码 CSI 接口
├── fuzz_edge_enqueue.c         # 边缘队列模糊测试
│   └── esp_stubs.h
├── fuzz_nvs_config.c           # NVS 配置模糊测试
│   ├── esp_stubs.h
│   └── nvs_config.h
├── stubs/
│   ├── esp_stubs.c             # 桩实现
│   ├── esp_stubs.h             # 统一桩头文件
│   ├── esp_err.h               # 错误码定义
│   ├── esp_log.h               # 日志宏（空操作）
│   ├── esp_timer.h             # 定时器桩
│   ├── esp_wifi.h              # WiFi API 桩
│   ├── esp_wifi_types.h        # WiFi 类型桩
│   ├── freertos/FreeRTOS.h     # FreeRTOS 桩
│   ├── freertos/task.h         # 任务 API 桩
│   ├── nvs_flash.h             # NVS 桩
│   ├── nvs.h                   # NVS 桩
│   └── sdkconfig.h             # 配置桩
└── corpus/                     # 测试语料库
    ├── seed_normal.bin
    ├── seed_large.bin
    ├── seed_empty.bin
    ├── seed_edge_normal.bin
    ├── seed_edge_overflow.bin
    └── seed_nvs.bin
```

### 4.2 关键代码路径

#### 4.2.1 CSI 序列化测试路径

```
LLVMFuzzerTestOneInput()
├── 解析控制字节（test_case, iq_len_raw, rssi, channel, noise_floor, out_buf_scale）
├── 测试用例 0: 正常操作
│   ├── 构造 wifi_csi_info_t
│   ├── 调用 csi_serialize_frame(&info, out_buf, out_len)
│   └── 验证返回值 <= out_len
├── 测试用例 1: NULL info 指针
├── 测试用例 2: NULL 输出缓冲区
├── 测试用例 3: NULL I/Q 缓冲区
├── 测试用例 4: 极端信道值（0, 15）
├── 测试用例 5: 极端 RSSI（-128, 127）
├── 测试用例 6: 零长度 I/Q
└── 测试用例 7: 精确缓冲区大小
```

#### 4.2.2 边缘队列测试路径

```
LLVMFuzzerTestOneInput()
├── 重置环形缓冲区状态
├── 初始化 canary 缓冲区（0xCD 模式）
├── 循环解析 fuzz 数据
│   ├── 解析命令头部（iq_len, rssi, channel）
│   ├── 准备 I/Q 数据缓冲区
│   ├── 调用 ring_push()
│   │   ├── 检查环形缓冲区是否满
│   │   ├── 截断超长数据到 EDGE_MAX_IQ_BYTES
│   │   ├── 复制数据到槽位
│   │   └── 内存屏障 + 更新 head
│   ├── 如果满则 ring_pop() 并验证
│   └── 定期 check_canaries()
├── 排空剩余数据
└── 最终 canary 检查和空队列验证
```

#### 4.2.3 NVS 配置测试路径

```
LLVMFuzzerTestOneInput()
├── 从 fuzz 数据提取各配置字段
├── 独立验证每个字段
│   ├── validate_hop_count(): 1..6
│   ├── validate_dwell_ms(): >= 10
│   ├── validate_tdm_node_count(): >= 1
│   ├── validate_edge_tier(): 0..2
│   ├── validate_vital_window(): 32..256
│   ├── validate_vital_interval(): >= 100
│   ├── validate_top_k(): 1..32
│   ├── validate_power_duty(): 10..100
│   ├── validate_wasm_max(): 1..8
│   └── validate_csi_channel(): 1-14 或 36-177
├── 验证 TDM 槽位约束
├── 测试阈值定点转换
├── 测试字符串字段边界
├── 构造完整 nvs_config_t
└── 最终一致性验证（trap 条件）
    ├── channel_hop_count <= NVS_CFG_HOP_MAX
    ├── tdm_slot_index < tdm_node_count
    ├── edge_tier <= 2
    ├── wasm_max_modules in [1,8]
    ├── top_k_count in [1,32]
    └── power_duty in [10,100]
```

### 4.3 桩实现关键细节

#### 4.3.1 时间模拟（esp_timer_get_time）

```c
static int64_t s_fake_time_us = 0;

int64_t esp_timer_get_time(void)
{
    // 每次调用前进 50ms，模拟约 20Hz 的 CSI 采样率
    s_fake_time_us += 50000;
    return s_fake_time_us;
}
```

#### 4.3.2 内存安全检测（Canary 机制）

```c
#define CANARY_SIZE  64
#define CANARY_BYTE  0xCD

static uint8_t s_canary_before[CANARY_SIZE];
static uint8_t s_canary_after[CANARY_SIZE];

static void init_canaries(void) {
    memset(s_canary_before, CANARY_BYTE, CANARY_SIZE);
    memset(s_canary_after, CANARY_BYTE, CANARY_SIZE);
}

static void check_canaries(void) {
    for (int i = 0; i < CANARY_SIZE; i++) {
        if (s_canary_before[i] != CANARY_BYTE) __builtin_trap();
        if (s_canary_after[i] != CANARY_BYTE) __builtin_trap();
    }
}
```

---

## 5. 依赖与外部交互

### 5.1 编译依赖

| 依赖 | 版本要求 | 用途 |
|------|----------|------|
| clang | 6.0+ | 编译器（需支持 libFuzzer） |
| libFuzzer | 内置 | 模糊测试引擎 |
| AddressSanitizer | 内置 | 内存错误检测 |
| UBSan | 内置 | 未定义行为检测 |
| math library (-lm) | 标准库 | 数学函数（sqrtf, atan2f 等） |

### 5.2 头文件依赖

```
测试代码
├── 标准库
│   ├── <stdint.h>
│   ├── <stddef.h>
│   ├── <string.h>
│   ├── <stdlib.h>
│   └── <stdbool.h>
├── 桩头文件
│   └── "esp_stubs.h"
└── 生产代码头文件（相对路径）
    ├── "../main/nvs_config.h"
    ├── "../main/csi_collector.h"
    ├── "../main/edge_processing.h"
    └── "../main/wasm_runtime.h"
```

### 5.3 生产代码依赖

| 测试文件 | 链接的生产代码 | 说明 |
|----------|----------------|------|
| `fuzz_csi_serialize.c` | `../main/csi_collector.c` | 直接链接实际序列化实现 |
| `fuzz_edge_enqueue.c` | 无（逻辑复现） | 自包含，复现 ring buffer 逻辑 |
| `fuzz_nvs_config.c` | 无（逻辑复现） | 自包含，复现验证逻辑 |

### 5.4 构建系统（Makefile）

```makefile
# 关键编译选项
CFLAGS = -fsanitize=fuzzer,address,undefined -g -O1 \
         -Istubs -I../main \
         -DCONFIG_CSI_NODE_ID=1 \
         -DCONFIG_CSI_WIFI_CHANNEL=6 \
         -DCONFIG_CSI_WIFI_SSID=\"test\" \
         -DCONFIG_CSI_TARGET_IP=\"192.168.1.1\" \
         -DCONFIG_CSI_TARGET_PORT=5500 \
         -DCONFIG_ESP_WIFI_CSI_ENABLED=1

# 目标
fuzz_serialize: fuzz_csi_serialize.c $(MAIN_DIR)/csi_collector.c $(STUBS_SRC)
fuzz_edge: fuzz_edge_enqueue.c $(STUBS_SRC)
fuzz_nvs: fuzz_nvs_config.c $(STUBS_SRC)

# 运行参数
run_serialize: -max_total_time=30 -max_len=2048
run_edge: -max_total_time=30 -max_len=4096
run_nvs: -max_total_time=30 -max_len=256
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 代码同步风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 边缘队列逻辑漂移 | **高** | `fuzz_edge_enqueue.c` 中的 `ring_push`/`ring_pop` 是手工复现，如果 `edge_processing.c` 修改，测试可能失效 |
| NVS 验证逻辑漂移 | **中** | `fuzz_nvs_config.c` 中的验证函数是手工复现，可能与实际代码不同步 |
| 结构体大小变化 | **中** | 如果 `nvs_config_t` 或 `edge_ring_slot_t` 字段变化，测试可能失效 |

#### 6.1.2 测试覆盖盲区

| 盲区 | 说明 |
|------|------|
| 多线程竞争 | 桩环境是单线程，无法测试真实双核竞争条件 |
| 实际 NVS 读写 | 桩返回 ESP_FAIL，无法测试 NVS 成功路径 |
| WiFi 硬件行为 | 无法测试实际 CSI 回调时序 |
| 内存压力 | 主机内存充足，无法测试 ESP32 堆耗尽场景 |
| 中断上下文 | 无法测试 ISR 安全路径 |

#### 6.1.3 潜在边界条件漏洞

```c
// 潜在问题 1: iq_len 为负数时的处理
// csi_collector.c 中 info->len 是 int16_t，但 fuzz 测试转换为 uint16_t
// 可能导致负数长度被解释为极大正数

// 潜在问题 2: 频率推导溢出
// freq_mhz = 5000 + channel * 5; 当 channel 接近 255 时可能溢出
// 但当前代码只处理 36-177 范围

// 潜在问题 3: 浮点 NaN/Inf
// test_thresh_conversion 检查 NaN，但生产代码可能未检查
```

### 6.2 边界条件

#### 6.2.1 已测试边界

- ✅ I/Q 长度：0, EDGE_MAX_IQ_BYTES, 65535（溢出）
- ✅ 缓冲区大小：0, 精确匹配, 超大
- ✅ 信道：0, 1-14, 15, 36-177, 255
- ✅ RSSI：-128, 0, 127（int8 边界）
- ✅ 环形缓冲区：满（16 槽位）、空、单槽位
- ✅ 配置字段：所有范围边界值

#### 6.2.2 未测试边界

- ❌ 多天线场景（n_antennas > 1）
- ❌ 5GHz 信道 165-177（各国法规差异）
- ❌ 超长运行时的环形缓冲区 wrap-around
- ❌ 浮点极端值（NaN, Inf, subnormal）
- ❌ 并发入队/出队（需要多线程 fuzz）

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）

1. **添加结构体静态断言检查**
```c
// 在 fuzz 测试中添加
_Static_assert(sizeof(fuzz_ring_slot_t) == sizeof(edge_ring_slot_t),
               "ring slot size mismatch");
_Static_assert(offsetof(fuzz_ring_slot_t, iq_len) == offsetof(edge_ring_slot_t, iq_len),
               "ring slot layout mismatch");
```

2. **自动化同步检查脚本**
```bash
# 比较生产代码和测试代码中的关键函数
#!/bin/bash
diff <(grep -A20 "ring_push" ../main/edge_processing.c) \
     <(grep -A20 "ring_push" fuzz_edge_enqueue.c)
```

3. **扩展语料库**
- 添加多天线语料（n_antennas=2,4）
- 添加 5GHz 信道语料
- 添加极端浮点值语料

#### 6.3.2 中期改进

1. **引入多线程 fuzz 测试**
   - 使用 `libFuzzer` + `ThreadSanitizer`
   - 模拟 Core 0 入队 + Core 1 出队并发

2. **添加覆盖率报告**
```makefile
coverage:
    clang -fprofile-instr-generate -fcoverage-mapping ...
    llvm-profdata merge ...
    llvm-cov report ...
```

3. **CI 集成**
```yaml
# .github/workflows/fuzz.yml
- name: Run Fuzzers
  run: |
    make run_all FUZZ_DURATION=60
    # 检查是否发现新崩溃
```

#### 6.3.3 长期改进

1. **硬件在环测试（HIL）**
   - 使用 QEMU-ESP32 模拟器运行完整固件
   - 模糊测试输入通过虚拟 WiFi 接口注入

2. **符号执行**
   - 使用 KLEE 或 angr 对关键路径进行符号执行
   - 自动生成边界条件测试用例

3. **形式化验证**
   - 对 ring buffer 算法进行 CBMC 验证
   - 证明无数据竞争、无溢出

### 6.4 监控指标建议

| 指标 | 目标值 | 监控方式 |
|------|--------|----------|
| 代码覆盖率 | >80% | llvm-cov |
| 分支覆盖率 | >70% | llvm-cov |
| 模糊测试崩溃数 | 0 | CI 检查 |
| 语料库大小增长 | <10%/月 | 版本控制 |
| 测试执行时间 | <5分钟 | CI 计时 |

---

## 附录：关键常量参考

| 常量 | 值 | 定义位置 |
|------|-----|----------|
| `CSI_MAGIC` | 0xC5110001 | `csi_collector.h` |
| `CSI_HEADER_SIZE` | 20 | `csi_collector.h` |
| `CSI_MAX_FRAME_SIZE` | 2068 | `csi_collector.h` |
| `EDGE_RING_SLOTS` | 16 | `edge_processing.h` |
| `EDGE_MAX_IQ_BYTES` | 1024 | `edge_processing.h` |
| `EDGE_MAX_SUBCARRIERS` | 128 | `edge_processing.h` |
| `EDGE_PHASE_HISTORY_LEN` | 256 | `edge_processing.h` |
| `EDGE_TOP_K` | 8 | `edge_processing.h` |
| `EDGE_MAX_PERSONS` | 4 | `edge_processing.h` |
| `NVS_CFG_SSID_MAX` | 33 | `nvs_config.h` |
| `NVS_CFG_PASS_MAX` | 65 | `nvs_config.h` |
| `NVS_CFG_IP_MAX` | 16 | `nvs_config.h` |
| `NVS_CFG_HOP_MAX` | 6 | `nvs_config.h` |

---

*文档生成时间：2026-04-05*  
*研究范围：firmware/esp32-csi-node/test*  
*关联 ADR：ADR-018, ADR-029, ADR-039, ADR-040, ADR-060, ADR-061, ADR-063, ADR-066, ADR-069*
