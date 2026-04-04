# firmware/esp32-csi-node/test/Makefile 研究文档

## 场景与职责

本 Makefile 是 ESP32 CSI 固件模糊测试(fuzz testing)的构建系统，属于 ADR-061 Layer 6 安全加固的一部分。它定义了在 Linux/macOS 主机上使用 clang + libFuzzer 对固件关键模块进行模糊测试的构建规则。

**核心职责：**
- 提供主机端模糊测试目标的构建能力（无需 ESP-IDF）
- 支持三个独立的 fuzzer 目标：序列化、边缘队列、NVS 配置
- 集成 AddressSanitizer (ASAN) 和 UndefinedBehaviorSanitizer (UBSAN)
- 管理 fuzzing 语料库(corpus)和运行参数

## 功能点目的

### 1. 编译器与标志配置

```makefile
CC       = clang
CFLAGS   = -fsanitize=fuzzer,address,undefined -g -O1 \
           -Istubs -I../main \
           -DCONFIG_CSI_NODE_ID=1 \
           ...
```

**目的详解：**
- `-fsanitize=fuzzer,address,undefined`: 启用 libFuzzer + ASAN + UBSAN，检测内存错误和未定义行为
- `-Istubs -I../main`: 包含 ESP-IDF stubs 和实际固件代码
- `-DCONFIG_*`: 定义编译时常量，模拟 ESP-IDF Kconfig 配置
- `-Wno-unused-function`: 抑制 stub 函数未使用的警告

### 2. 三个 Fuzz 目标

| 目标 | 源文件 | 依赖 | 测试对象 |
|------|--------|------|----------|
| `fuzz_serialize` | `fuzz_csi_serialize.c` | `csi_collector.c` + stubs | CSI 帧序列化函数 |
| `fuzz_edge` | `fuzz_edge_enqueue.c` | stubs only | SPSC 环形缓冲区入队逻辑 |
| `fuzz_nvs` | `fuzz_nvs_config.c` | stubs + `nvs_config.h` | NVS 配置验证逻辑 |

### 3. 运行目标

```makefile
run_serialize: fuzz_serialize
    @mkdir -p corpus_serialize
    ./fuzz_serialize corpus_serialize/ -max_total_time=$(FUZZ_DURATION) -max_len=2048 -jobs=$(FUZZ_JOBS)
```

**运行参数说明：**
- `-max_total_time`: 默认 30 秒，可通过 `FUZZ_DURATION` 环境变量覆盖
- `-max_len`: 最大输入长度（serialize: 2048, edge: 4096, nvs: 256）
- `-jobs`: 并行 fuzzing 任务数，默认 1
- `corpus_*`: 语料库目录，用于存储和复用有效输入

## 具体技术实现

### 构建流程

```
fuzz_csi_serialize.c  ──┐
csi_collector.c       ──┼──►  clang  ──►  fuzz_serialize
esp_stubs.c           ──┘

fuzz_edge_enqueue.c   ──┐
                      ├──►  clang  ──►  fuzz_edge
esp_stubs.c           ──┘

fuzz_nvs_config.c     ──┐
                      ├──►  clang  ──►  fuzz_nvs
esp_stubs.c           ──┘
```

### Stub 机制

由于 fuzzing 在主机上运行，需要 stubs 来替代 ESP-IDF API：

**`stubs/esp_stubs.h` 提供：**
- `esp_err_t` 类型和错误码定义
- ESP 日志宏（空实现）
- WiFi 类型定义（`wifi_csi_info_t`, `wifi_pkt_rx_ctrl_t`）
- FreeRTOS 函数 stubs
- NVS API stubs
- 定时器 stubs（`esp_timer_get_time()` 返回模拟时间）

**`stubs/esp_stubs.c` 实现：**
- 单调递增的伪微秒计数器（每次调用 +50ms，模拟 ~20Hz CSI 速率）
- `stream_sender_*` 函数 stubs
- `wasm_runtime_*` 函数 stubs
- `mmwave_sensor_*` 函数 stubs

## 关键代码路径与文件引用

### 文件依赖关系

```
test/
├── Makefile
├── fuzz_csi_serialize.c ────────┐
├── fuzz_edge_enqueue.c          │
├── fuzz_nvs_config.c            │
└── stubs/
    ├── esp_stubs.h              │
    └── esp_stubs.c              │
                                 │
../main/                         │
├── csi_collector.h ◄────────────┤
├── csi_collector.c ◄────────────┘
├── csi_collector.c (ring_push) ◄──┐
├── edge_processing.h              │
├── edge_processing.c              │
├── nvs_config.h ◄─────────────────┤
└── nvs_config.c                   │
                                   │
test/fuzz_edge_enqueue.c (reproduces ring_push logic)
```

### 关键函数映射

| Fuzzer | 被测函数 | 所在文件 | 行号 |
|--------|----------|----------|------|
| fuzz_serialize | `csi_serialize_frame()` | `csi_collector.c` | 87-150 |
| fuzz_edge | `ring_push()` (reproduced) | `fuzz_edge_enqueue.c` | 55-74 |
| fuzz_nvs | 多个验证函数 | `fuzz_nvs_config.c` | 29-124 |

## 依赖与外部交互

### 外部依赖

1. **clang 6.0+**: 必须支持 libFuzzer（`-fsanitize=fuzzer`）
2. **Linux/macOS**: 主机 fuzzing 不支持 Windows
3. **数学库**: `-lm` 链接数学函数（sqrtf, atan2f 等）

### 与生产代码的交互

```
┌─────────────────────────────────────────────────────────────┐
│  Production Code (ESP32)                                    │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │ csi_collector.c │  │ edge_processing.c│  │ nvs_config.c│ │
│  │ csi_serialize_  │  │ ring_push()      │  │ validate_*  │ │
│  │   frame()       │  │                 │  │             │ │
│  └────────┬────────┘  └────────┬────────┘  └──────┬──────┘ │
│           │                    │                  │        │
│           ▼                    ▼                  ▼        │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ ESP-IDF (WiFi, NVS, FreeRTOS, Timers)               │  │
│  └─────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ stubs replace
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Host Fuzzing (Linux/macOS)                                 │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │ fuzz_csi_serialize│ │ fuzz_edge_enqueue│  │ fuzz_nvs_   │ │
│  │                 │  │                 │  │   config.c  │ │
│  └────────┬────────┘  └────────┬────────┘  └──────┬──────┘ │
│           │                    │                  │        │
│           ▼                    ▼                  ▼        │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ stubs/esp_stubs.c (ESP-IDF API replacements)        │  │
│  └─────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## 风险、边界与改进建议

### 已知风险

1. **Stub 保真度风险**
   - `esp_timer_get_time()` 返回固定增量时间，不模拟真实时序抖动
   - WiFi 回调行为可能与真实硬件不同
   - **缓解**: stubs 仅用于测试算法逻辑，不测试时序敏感代码

2. **覆盖率限制**
   - `fuzz_edge` 不直接测试 `edge_processing.c`，而是复制其逻辑
   - 如果生产代码修改而 fuzzer 未同步更新，会产生测试缺口
   - **缓解**: 注释明确说明需要保持同步（`fuzz_edge_enqueue.c:19-23`）

3. **内存布局差异**
   - 主机和 ESP32 的内存对齐、字节序可能不同
   - `wifi_pkt_rx_ctrl_t` 使用位域，布局依赖编译器
   - **缓解**: 使用 `__attribute__((packed))` 和显式类型

### 边界条件

| 边界 | 处理方式 |
|------|----------|
| 最小输入长度 | `size < 8` (serialize), `size < 4` (edge), `size < 32` (nvs) |
| 最大 I/Q 长度 | `CSI_MAX_FRAME_SIZE` (2076 bytes) |
| 环形缓冲区满 | 返回 false，增加 `s_ring_drops` 计数 |
| NVS 验证失败 | 返回 0 或默认值，不崩溃 |

### 改进建议

1. **CI 集成**
   ```yaml
   # 建议添加到 .github/workflows/
   - name: Fuzz Test
     run: |
       cd firmware/esp32-csi-node/test
       make run_all FUZZ_DURATION=60
   ```

2. **语料库种子**
   - 当前语料库从空开始，可添加种子输入提高覆盖率
   - 建议添加有效 CSI 帧样本作为种子

3. **结构化模糊测试**
   - 当前使用原始字节输入，可改用 libFuzzer 的自定义 mutator
   - 定义 `wifi_csi_info_t` 的 protobuf 结构进行结构化 fuzzing

4. **覆盖率报告**
   ```makefile
   # 建议添加
   coverage:
       clang -fprofile-instr-generate -fcoverage-mapping ...
       llvm-cov report ./fuzz_serialize -instr-profile=default.profdata
   ```

5. **差异化测试**
   - 对比主机 fuzzer 和 ESP32 实际行为的差异
   - 使用 QEMU-ESP32 进行更真实的测试
