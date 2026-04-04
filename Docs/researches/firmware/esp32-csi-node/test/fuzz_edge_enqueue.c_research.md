# firmware/esp32-csi-node/test/fuzz_edge_enqueue.c 研究文档

## 场景与职责

本文件是 libFuzzer 模糊测试目标，专门测试边缘处理模块的 SPSC（Single-Producer Single-Consumer）环形缓冲区入队逻辑。该缓冲区是 ADR-039 边缘智能架构的核心组件，用于在 WiFi 核心（Core 0）和 DSP 核心（Core 1）之间传递 CSI 帧。

**核心职责：**
- 验证 `ring_push()` 逻辑对随机输入的健壮性
- 检测环形缓冲区溢出、越界写入、内存损坏
- 测试缓冲区满时的丢弃行为和恢复能力
- 验证 SPSC 内存屏障的正确性

**设计约束：**
- 由于 `edge_processing.c` 包含 FreeRTOS 任务创建和 ESP-IDF API，无法直接包含
- 采用**逻辑复制**策略：在 fuzzer 中重现相同的 SPSC 算法
- 注释明确要求与生产代码保持同步（`fuzz_edge_enqueue.c:19-23`）

## 功能点目的

### 1. SPSC 环形缓冲区重现

```c
#define EDGE_RING_SLOTS       16
#define EDGE_MAX_IQ_BYTES     1024
#define EDGE_MAX_SUBCARRIERS  128

typedef struct {
    uint8_t  iq_data[EDGE_MAX_IQ_BYTES];
    uint16_t iq_len;
    int8_t   rssi;
    uint8_t  channel;
    uint32_t timestamp_us;
} fuzz_ring_slot_t;

typedef struct {
    fuzz_ring_slot_t slots[EDGE_RING_SLOTS];
    volatile uint32_t head;  // 生产者写入索引
    volatile uint32_t tail;  // 消费者读取索引
} fuzz_ring_buf_t;
```

**与生产代码对比：**

| 属性 | 生产代码 (`edge_processing.h`) | Fuzzer 代码 |
|------|-------------------------------|-------------|
| 槽位数 | 16 (`EDGE_RING_SLOTS`) | 16 |
| 最大 I/Q 字节 | 1024 (`EDGE_MAX_IQ_BYTES`) | 1024 |
| 结构布局 | `edge_ring_slot_t` | `fuzz_ring_slot_t`（相同） |
| 内存屏障 | `__sync_synchronize()` | `__sync_synchronize()` |

### 2. 输入协议

```
每个"入队命令"格式（4 字节头部 + 变长数据）：
[0-1]   iq_len (LE u16)    // I/Q 数据长度（0-65535）
[2]     rssi (i8)          // 信号强度
[3]     channel (u8)       // WiFi 信道
[4+]    iq_data            // 最多 iq_len 字节的 I/Q 数据
```

**设计意图：**
- 模拟真实 CSI 回调传入的数据格式
- `iq_len` 可以超界（> EDGE_MAX_IQ_BYTES），测试截断逻辑
- 数据不足时零填充，测试边界处理

### 3. 核心测试逻辑

```c
while (remaining >= 4) {
    // 1. 解析命令头部
    // 2. 准备 I/Q 缓冲区（零填充）
    // 3. 调用 ring_push()
    // 4. 如果失败（满），尝试 pop 后重试
    // 5. 定期检查 canary
}

// 清空缓冲区并验证
while (ring_pop(&popped)) {
    // 验证 popped.iq_len <= EDGE_MAX_IQ_BYTES
}

// 最终验证：head == tail（空状态）
```

### 4. Canary 保护机制

```c
#define CANARY_SIZE  64
#define CANARY_BYTE  0xCD

static uint8_t s_canary_before[CANARY_SIZE];
static uint8_t s_canary_after[CANARY_SIZE];
```

**目的：** 检测环形缓冲区的越界写入。由于 `s_ring` 是静态变量，canary 放置在前后形成内存围栏。

## 具体技术实现

### 核心函数流程

```
LLVMFuzzerTestOneInput(data, size)
├── 检查最小长度 (size < 4)
├── 重置环形缓冲区状态
├── 初始化 canary 模式
├── 循环处理命令直到数据耗尽
│   ├── 解析 iq_len, rssi, channel
│   ├── 准备 iq_buf[EDGE_MAX_IQ_BYTES + 128]（零填充）
│   ├── 复制可用 fuzz 数据到 iq_buf
│   ├── 调用 ring_push(iq_buf, iq_len, rssi, channel)
│   ├── 如果失败（满）
│   │   ├── 调用 ring_pop() 释放槽位
│   │   ├── 验证弹出数据
│   │   └── 重试 ring_push()
│   └── 每 8 次操作检查 canary
├── 清空剩余数据
│   └── 验证每个弹出项
├── 最终 canary 检查
└── 验证 ring 为空 (head == tail)
```

### ring_push 实现

```c
static bool ring_push(const uint8_t *iq, uint16_t len,
                       int8_t rssi, uint8_t channel)
{
    uint32_t next = (s_ring.head + 1) % EDGE_RING_SLOTS;
    if (next == s_ring.tail) {
        return false;  // 满
    }

    fuzz_ring_slot_t *slot = &s_ring.slots[s_ring.head];
    uint16_t copy_len = (len > EDGE_MAX_IQ_BYTES) ? EDGE_MAX_IQ_BYTES : len;
    memcpy(slot->iq_data, iq, copy_len);
    slot->iq_len = copy_len;
    slot->rssi = rssi;
    slot->channel = channel;
    slot->timestamp_us = (uint32_t)(esp_timer_get_time() & 0xFFFFFFFF);

    __sync_synchronize();  // 内存屏障：确保数据写入可见
    s_ring.head = next;
    return true;
}
```

**关键算法：**
- 使用 `(head + 1) % slots` 判断满状态（牺牲一个槽位区分满/空）
- 长度截断：`copy_len = min(len, EDGE_MAX_IQ_BYTES)`
- 内存屏障：`__sync_synchronize()` 防止编译器重排序

### ring_pop 实现

```c
static bool ring_pop(fuzz_ring_slot_t *out)
{
    if (s_ring.tail == s_ring.head) {
        return false;  // 空
    }

    memcpy(out, &s_ring.slots[s_ring.tail], sizeof(fuzz_ring_slot_t));

    __sync_synchronize();
    s_ring.tail = (s_ring.tail + 1) % EDGE_RING_SLOTS;
    return true;
}
```

## 关键代码路径与文件引用

### 与生产代码的对应关系

```
fuzz_edge_enqueue.c              edge_processing.c
───────────────────              ─────────────────
ring_push()           <──────>   ring_push() [line 52-73]
ring_pop()            <──────>   ring_pop() [line 75-86]
fuzz_ring_slot_t      <──────>   edge_ring_slot_t
fuzz_ring_buf_t       <──────>   edge_ring_buf_t
EDGE_RING_SLOTS       <──────>   EDGE_RING_SLOTS [edge_processing.h:32]
EDGE_MAX_IQ_BYTES     <──────>   EDGE_MAX_IQ_BYTES [edge_processing.h:33]
__sync_synchronize()  <──────>   __sync_synchronize()
```

### 文件依赖

```
fuzz_edge_enqueue.c
├── "esp_stubs.h"          // stubs/esp_stubs.h
│   └── esp_timer_get_time() [stubs/esp_stubs.c:18-23]
└── 自包含 SPSC 实现（不依赖 edge_processing.c）

生产代码引用：
../main/edge_processing.h    // 常量定义参考
../main/edge_processing.c    // 算法逻辑参考（行 39-86）
```

### 关键代码行号

| 文件 | 行号 | 内容 |
|------|------|------|
| `fuzz_edge_enqueue.c` | 30-48 | 常量定义和结构体重现 |
| `fuzz_edge_enqueue.c` | 55-74 | `ring_push()` 实现 |
| `fuzz_edge_enqueue.c` | 79-90 | `ring_pop()` 实现 |
| `fuzz_edge_enqueue.c` | 96-115 | Canary 机制 |
| `fuzz_edge_enqueue.c` | 117-217 | `LLVMFuzzerTestOneInput()` |
| `fuzz_edge_enqueue.c` | 141-191 | 主测试循环 |
| `fuzz_edge_enqueue.c` | 184-186 | `iq_len` 截断验证 |
| `fuzz_edge_enqueue.c` | 212-214 | 空状态验证 |
| `edge_processing.c` | 52-73 | 生产环境 `ring_push()` |
| `edge_processing.c` | 75-86 | 生产环境 `ring_pop()` |
| `edge_processing.h` | 32-36 | 缓冲区大小常量 |

## 依赖与外部交互

### Stub 依赖

| Stub | 用途 | 定义位置 |
|------|------|----------|
| `esp_timer_get_time()` | 时间戳生成 | `stubs/esp_stubs.c:18-23` |

**时间戳实现：**
```c
static int64_t s_fake_time_us = 0;
int64_t esp_timer_get_time(void)
{
    s_fake_time_us += 50000;  // 每次调用 +50ms
    return s_fake_time_us;
}
```

### 全局状态

```c
static fuzz_ring_buf_t s_ring;
static uint8_t s_canary_before[CANARY_SIZE];
static uint8_t s_canary_after[CANARY_SIZE];
```

所有状态都是静态的，每次 fuzz 迭代前重置：
```c
memset(&s_ring, 0, sizeof(s_ring));
init_canaries();
```

## 风险、边界与改进建议

### 已知风险

1. **代码同步风险（关键）**
   ```c
   /*
    * We cannot include edge_processing.c directly because it references
    * FreeRTOS task creation and other ESP-IDF APIs in edge_processing_init().
    * Instead, we re-implement the SPSC ring buffer and edge_enqueue_csi()
    * logic identically to the production code, testing the same algorithm.
    */
   ```
   - 如果 `edge_processing.c` 修改而 fuzzer 未同步，测试将失效
   - 当前无自动化机制确保同步
   - **缓解建议**: 添加 CI 检查，比较两个文件的 `ring_push`/`ring_pop` 实现

2. **内存布局假设**
   ```c
   /* s_ring is between the canaries (static allocation order not guaranteed,
    * but ASAN will catch OOB writes regardless). */
   ```
   - Canary 依赖静态变量的内存布局顺序
   - 链接器可能重排变量顺序
   - **缓解**: ASAN 会捕获越界写入，canary 作为额外保护层

3. **截断验证不完整**
   ```c
   if (popped.iq_len > EDGE_MAX_IQ_BYTES) {
       __builtin_trap();  // Clamping failed.
   }
   ```
   - 只验证弹出数据，不验证槽位内数据
   - 如果 `ring_push` 写入时越界，可能损坏其他槽位

### 边界条件覆盖

| 条件 | 覆盖状态 | 说明 |
|------|----------|------|
| iq_len = 0 | ✅ | 空数据入队 |
| iq_len = EDGE_MAX_IQ_BYTES | ✅ | 最大允许长度 |
| iq_len > EDGE_MAX_IQ_BYTES | ✅ | 超界截断测试 |
| iq_len = 65535 (u16 max) | ✅ | 极端超界 |
| 环形缓冲区满 | ✅ | 触发 pop 后重试 |
| 连续满/空交替 | ✅ | 压力测试 |
| 最小输入 (size=4) | ✅ | 单个命令 |
| 大数据量 | ✅ | 循环直到数据耗尽 |

### 改进建议

1. **自动化同步检查**
   ```bash
   # 建议添加的 CI 脚本
   #!/bin/bash
   # 提取并比较两个文件的 ring_push 函数
   diff <(sed -n '52,73p' ../main/edge_processing.c) \
        <(sed -n '55,74p' fuzz_edge_enqueue.c)
   if [ $? -ne 0 ]; then
       echo "ERROR: ring_push implementations differ!"
       exit 1
   fi
   ```

2. **增强 Canary 机制**
   ```c
   // 当前：静态变量依赖布局
   // 建议：显式分配连续内存
   static uint8_t s_guarded_memory[CANARY_SIZE + sizeof(fuzz_ring_buf_t) + CANARY_SIZE];
   #define s_canary_before s_guarded_memory
   #define s_ring (*(fuzz_ring_buf_t*)(s_guarded_memory + CANARY_SIZE))
   #define s_canary_after (s_guarded_memory + CANARY_SIZE + sizeof(fuzz_ring_buf_t))
   ```

3. **添加并发测试**
   ```c
   // 当前：单线程测试
   // 建议：添加多线程 fuzzing（虽然 libFuzzer 单线程，可模拟）
   // 模拟生产者/消费者竞争条件
   ```

4. **验证槽位数据完整性**
   ```c
   // 当前：只验证 iq_len
   // 建议：验证实际数据内容
   if (memcmp(popped.iq_data, expected_data, popped.iq_len) != 0) {
       __builtin_trap();
   }
   ```

5. **添加统计信息验证**
   ```c
   // 验证 enqueue_count + full_count 的合理性
   // 验证 pop_count 与 enqueue_count 的关系
   if (pop_count > enqueue_count) __builtin_trap();
   ```

6. **测试内存屏障效果**
   ```c
   // 添加测试用例验证内存屏障必要性
   // 例如：检测 head/tail 更新与数据写入的竞态条件
   ```

7. **CI 集成建议**
   ```yaml
   fuzz-edge:
     runs-on: ubuntu-latest
     steps:
       - uses: actions/checkout@v3
       - name: Install clang
         run: sudo apt-get install -y clang
       - name: Verify sync with production code
         run: ./scripts/check_fuzzer_sync.sh
       - name: Build fuzzer
         run: |
           cd firmware/esp32-csi-node/test
           make fuzz_edge
       - name: Run fuzzer
         run: |
           mkdir -p corpus_edge
           ./fuzz_edge corpus_edge/ -max_total_time=60 -max_len=4096
   ```
