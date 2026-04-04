# firmware/esp32-csi-node/test/fuzz_csi_serialize.c 研究文档

## 场景与职责

本文件是 libFuzzer 模糊测试目标，专门测试 `csi_serialize_frame()` 函数的健壮性。该函数负责将 ESP32 WiFi CSI（Channel State Information）数据序列化为 ADR-018 二进制帧格式，是固件数据输出的关键路径。

**核心职责：**
- 验证 `csi_serialize_frame()` 对随机/恶意输入的处理能力
- 检测缓冲区溢出、空指针解引用、越界访问等内存安全问题
- 测试边界条件（零长度 I/Q、极端 RSSI、无效信道等）
- 确保函数永不崩溃（ADR-061 Layer 6 安全要求）

## 功能点目的

### 1. 输入解析协议

```c
// 控制字节布局（前 8 字节）
// [0]     test_case:      位掩码控制启用哪些测试用例
// [1-2]   iq_len_raw:     有符号 16 位 I/Q 长度（可负可超界）
// [3]     rssi:           信号强度（int8_t，-128~127）
// [4]     channel:        WiFi 信道（4 位有效，0-15）
// [5]     noise_floor:    噪声基底（int8_t）
// [6]     out_buf_scale:  输出缓冲区大小控制（0-255）
// [7+]    剩余数据作为 I/Q 缓冲区内容
```

**设计意图：**
- 使用结构化控制字节而非完全随机数据，确保有意义的测试覆盖
- `test_case` 位掩码允许单个输入触发多个边界条件测试

### 2. 测试用例矩阵

| 位 | 测试用例 | 目的 | 验证点 |
|----|----------|------|--------|
| 0x01 | NULL info 指针 | 空指针处理 | 返回 0，不崩溃 |
| 0x02 | NULL 输出缓冲区 | 空输出缓冲区处理 | 返回 0，不崩溃 |
| 0x04 | NULL I/Q 缓冲区 | 空 I/Q 数据 | 返回 0，不崩溃 |
| 0x08 | 极端信道值 | 信道 0 和 15（无效） | 频率计算为 0，不崩溃 |
| 0x10 | 极端 RSSI | -128 和 127 | 正确处理有符号值 |
| 0x20 | 零长度 I/Q | len=0 | 返回 CSI_HEADER_SIZE (20) 或 0 |
| 0x40 | 精确缓冲区大小 | 缓冲区刚好容纳数据 | 无溢出 |

### 3. I/Q 长度处理逻辑

```c
uint16_t iq_len;
if (iq_len_raw < 0) {
    iq_len = 0;
} else if (iq_len_raw > (int16_t)remaining) {
    iq_len = (uint16_t)remaining;
} else {
    iq_len = (uint16_t)iq_len_raw;
}
```

**边界处理：**
- 负数长度 → 归零
- 超过剩余数据长度 → 截断到可用数据
- 正常范围 → 直接使用

### 4. 输出缓冲区缩放

```c
if (out_buf_scale == 0) {
    out_len = 0;                    // 测试零大小缓冲区
} else if (out_buf_scale < 20) {
    out_len = (size_t)out_buf_scale; // 测试小缓冲区（1-19 字节）
} else {
    out_len = sizeof(out_buf);       // 正常/大缓冲区
}
```

**目的：** 测试 `csi_serialize_frame()` 的缓冲区大小检查逻辑，验证当缓冲区过小时返回 0。

## 具体技术实现

### 核心函数流程

```
LLVMFuzzerTestOneInput(data, size)
├── 检查最小长度 (size < 8)
├── 解析控制字节
├── 构建 wifi_csi_info_t 结构
│   ├── 设置 rx_ctrl 字段（RSSI、信道、噪声基底）
│   ├── 处理 I/Q 长度边界
│   └── 复制 I/Q 数据到本地缓冲区
├── 测试用例 0: 正常操作
│   ├── 调用 csi_serialize_frame()
│   └── 验证返回值 <= out_len
├── 测试用例 1-7: 边界条件（基于 test_case 位掩码）
└── 返回 0（成功）
```

### 关键数据结构

```c
// ESP-IDF WiFi CSI 信息结构（简化）
typedef struct {
    wifi_pkt_rx_ctrl_t rx_ctrl;  // 接收控制元数据
    uint8_t            mac[6];   // 源 MAC 地址
    int16_t            len;      // I/Q 缓冲区长度
    int8_t            *buf;      // I/Q 数据指针
} wifi_csi_info_t;

// 接收控制结构（位域）
typedef struct {
    signed   rssi        : 8;    // 信号强度
    unsigned channel     : 4;    // 信道号（1-14）
    unsigned noise_floor : 8;    // 噪声基底
    unsigned rx_ant      : 2;    // 接收天线
    unsigned _pad        : 10;   // 填充
} wifi_pkt_rx_ctrl_t;
```

### 被测函数行为

```c
size_t csi_serialize_frame(const wifi_csi_info_t *info, uint8_t *buf, size_t buf_len)
```

**ADR-018 帧格式：**
```
[0..3]   Magic: 0xC5110001 (LE)
[4]      Node ID
[5]      Number of antennas
[6..7]   Number of subcarriers (LE u16)
[8..11]  Frequency MHz (LE u32)
[12..15] Sequence number (LE u32)
[16]     RSSI (i8)
[17]     Noise floor (i8)
[18..19] Reserved
[20..]   I/Q data (raw bytes)
```

**错误处理：**
- `info == NULL` → 返回 0
- `buf == NULL` → 返回 0
- `info->buf == NULL` → 返回 0
- `frame_size > buf_len` → 返回 0

## 关键代码路径与文件引用

### 调用链

```
fuzz_csi_serialize.c:47
    LLVMFuzzerTestOneInput()
        └── fuzz_csi_serialize.c:118
            csi_serialize_frame() ───────► ../main/csi_collector.c:87
```

### 文件依赖

```
fuzz_csi_serialize.c
├── "esp_stubs.h"          // stubs/esp_stubs.h - ESP-IDF 类型定义
├── "nvs_config.h"         // ../main/nvs_config.h - 配置结构
├── "csi_collector.h"      // ../main/csi_collector.h - 被测函数声明
│   ├── CSI_MAGIC          // 0xC5110001
│   ├── CSI_HEADER_SIZE    // 20
│   └── CSI_MAX_FRAME_SIZE // 2076
└── csi_collector.c        // ../main/csi_collector.c - 被测实现
```

### 关键代码行号

| 文件 | 行号 | 内容 |
|------|------|------|
| `fuzz_csi_serialize.c` | 34-45 | `fuzz_read()` 辅助函数 |
| `fuzz_csi_serialize.c` | 47-51 | 最小长度检查 |
| `fuzz_csi_serialize.c` | 64-69 | 控制字节解析 |
| `fuzz_csi_serialize.c` | 80-101 | I/Q 缓冲区准备 |
| `fuzz_csi_serialize.c` | 104-115 | 输出缓冲区大小计算 |
| `fuzz_csi_serialize.c` | 118 | **被测函数调用** |
| `fuzz_csi_serialize.c` | 121-123 | 溢出检测 |
| `fuzz_csi_serialize.c` | 125-200 | 边界条件测试用例 |
| `csi_collector.c` | 87-150 | `csi_serialize_frame()` 实现 |
| `csi_collector.c` | 89-91 | 空指针检查 |
| `csi_collector.c` | 97-101 | 缓冲区大小检查 |
| `csi_collector.c` | 104-114 | 频率计算 |
| `csi_collector.c` | 117-148 | 帧序列化 |

## 依赖与外部交互

### Stub 依赖

| Stub | 用途 | 定义位置 |
|------|------|----------|
| `wifi_csi_info_t` | CSI 数据结构 | `stubs/esp_stubs.h:76-81` |
| `wifi_pkt_rx_ctrl_t` | 接收控制元数据 | `stubs/esp_stubs.h:66-73` |
| `g_nvs_config` | 全局配置（用于 node_id） | `fuzz_csi_serialize.c:20` |
| `esp_timer_get_time()` | 时间戳（未直接使用） | `stubs/esp_stubs.c:18-23` |

### 全局状态

```c
// fuzz_csi_serialize.c:20
nvs_config_t g_nvs_config;
```

该全局变量被 `csi_collector.c` 引用（`extern nvs_config_t g_nvs_config;`），用于获取 `node_id` 填充帧头。

### 数学库依赖

```makefile
-lm  // 链接数学库（sqrtf, atan2f 等，虽然 fuzzer 本身不直接调用）
```

## 风险、边界与改进建议

### 已知风险

1. **I/Q 长度截断不一致**
   ```c
   // 第 83 行：与 remaining 比较
   } else if (iq_len_raw > (int16_t)remaining) {
       iq_len = (uint16_t)remaining;
   
   // 第 91 行：再次与 remaining 比较（冗余）
   uint16_t copy = (iq_len > remaining) ? (uint16_t)remaining : iq_len;
   ```
   - 第 91 行的检查理论上不会触发，因为 iq_len 已被截断
   - 保留作为防御性编程，但可能误导读者

2. **信道位域处理**
   ```c
   info.rx_ctrl.channel = channel & 0x0F;  // 4-bit field
   ```
   - 实际 `wifi_pkt_rx_ctrl_t` 的 `channel` 是位域（4 位）
   - 主机编译器可能与 ESP32 编译器对位域布局处理不同
   - **风险**: 模糊测试通过不代表嵌入式设备行为一致

3. **零长度 I/Q 测试逻辑问题**
   ```c
   if (result != 0 && result != CSI_HEADER_SIZE) {
       // Either 0 (rejected) or exactly the header size is acceptable.
   }
   ```
   - 注释说"可接受"，但条件触发 `__builtin_trap()` 被注释掉了
   - 实际行为：任何返回值都通过，可能遗漏 bug

### 边界条件覆盖

| 条件 | 覆盖状态 | 说明 |
|------|----------|------|
| 最小输入 (size=8) | ✅ | 刚好够控制字节 |
| 空 I/Q (iq_len=0) | ✅ | test_case & 0x20 |
| 最大 I/Q | ⚠️ | 受 `CSI_MAX_FRAME_SIZE` 限制，但 fuzzer 不主动测试 |
| 负数 RSSI | ✅ | test_case & 0x10 测试 -128 |
| 正数 RSSI | ✅ | test_case & 0x10 测试 127 |
| 无效信道 (0, 15) | ✅ | test_case & 0x08 |
| 零输出缓冲区 | ✅ | out_buf_scale=0 |
| 小输出缓冲区 | ✅ | out_buf_scale=1-19 |
| 精确匹配缓冲区 | ✅ | test_case & 0x40 |

### 改进建议

1. **添加结构化输入支持**
   ```c
   // 使用 libFuzzer 的自定义 mutator
   extern "C" int LLVMFuzzerCustomMutator(...) {
       // 确保生成的输入符合协议结构
   }
   ```

2. **增强溢出检测**
   ```c
   // 当前只检查返回值
   if (result > out_len) __builtin_trap();
   
   // 建议：使用 canary 检测实际写入溢出
   uint8_t canary_before[CANARY_SIZE];
   uint8_t out_buf[...];
   uint8_t canary_after[CANARY_SIZE];
   // 检查 canary 是否被修改
   ```

3. **添加内存消毒器断言**
   ```c
   // 显式标记未初始化内存
   uint8_t out_buf[CSI_MAX_FRAME_SIZE + 64];
   memset(out_buf, 0xAA, sizeof(out_buf));  // 填充模式
   
   // 调用后检查写入范围
   for (size_t i = result; i < sizeof(out_buf); i++) {
       if (out_buf[i] != 0xAA) __builtin_trap();  // 越界写入
   }
   ```

4. **信道频率验证**
   ```c
   // 当前不验证返回的频率值
   // 建议添加：
   if (channel >= 1 && channel <= 14) {
       uint32_t expected_freq = 2412 + (channel - 1) * 5;
       uint32_t actual_freq;
       memcpy(&actual_freq, &out_buf[8], 4);
       if (actual_freq != expected_freq) __builtin_trap();
   }
   ```

5. **序列号单调性检查**
   ```c
   // csi_serialize_frame 使用全局序列号
   // 多次调用应产生递增序列号
   static uint32_t prev_seq = 0;
   uint32_t seq;
   memcpy(&seq, &out_buf[12], 4);
   if (seq != prev_seq + 1) __builtin_trap();
   prev_seq = seq;
   ```

6. **CI 集成建议**
   ```yaml
   fuzz-test:
     runs-on: ubuntu-latest
     steps:
       - uses: actions/checkout@v3
       - name: Install clang
         run: sudo apt-get install -y clang
       - name: Build fuzzer
         run: |
           cd firmware/esp32-csi-node/test
           make fuzz_serialize
       - name: Run fuzzer
         run: |
           mkdir -p corpus_serialize
           ./fuzz_serialize corpus_serialize/ -max_total_time=60 -max_len=2048
   ```
