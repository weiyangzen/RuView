# FreeRTOS.h Stub 研究文档

## 文件信息
- **文件路径**: `firmware/esp32-csi-node/test/stubs/freertos/FreeRTOS.h`
- **文件大小**: 124 bytes
- **所属模块**: ESP32 CSI Node 固件测试框架
- **研究批次**: firmware/esp32-csi-node/test/stubs/freertos/

---

## 1. 场景与职责

### 1.1 核心定位

`FreeRTOS.h` 是一个**头文件桩（Header Stub）**，用于在主机环境（Linux/macOS）上进行模糊测试（fuzz testing）时，替代 ESP-IDF 中真实的 FreeRTOS 内核头文件。

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| **主机模糊测试** | 使用 libFuzzer 在 x86_64 主机上测试固件代码，无需 ESP32 硬件 |
| **CI/CD 自动化** | 在 GitHub Actions 等环境中运行持续集成测试 |
| **快速迭代开发** | 开发者可在本地快速验证算法逻辑，无需烧录固件 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    Host Build Environment                    │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              Fuzz Test Targets                         │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │  │
│  │  │fuzz_csi_    │  │fuzz_edge_   │  │fuzz_nvs_    │    │  │
│  │  │serialize.c  │  │enqueue.c    │  │config.c     │    │  │
│  │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘    │  │
│  │         │                │                │           │  │
│  │         └────────────────┼────────────────┘           │  │
│  │                          ▼                           │  │
│  │  ┌─────────────────────────────────────────────────┐ │  │
│  │  │           ESP-IDF Stubs (Header Redirects)       │ │  │
│  │  │  ┌─────────────┐  ┌─────────────┐               │ │  │
│  │  │  │freertos/    │  │freertos/    │  ...          │ │  │
│  │  │  │FreeRTOS.h   │──▶│task.h       │               │ │  │
│  │  │  └─────────────┘  └─────────────┘               │ │  │
│  │  │         │                │                      │ │  │
│  │  │         └────────────────┼──────────────────────┘ │  │
│  │  │                          ▼                        │  │
│  │  │              ┌───────────────────┐                │  │
│  │  │              │   esp_stubs.h     │                │  │
│  │  │              │ (Unified Stubs)   │                │  │
│  │  │              └───────────────────┘                │  │
│  │  └─────────────────────────────────────────────────┘ │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 设计目标

| 目标 | 实现方式 |
|------|----------|
| **零侵入性** | 不修改任何生产代码，仅通过头文件替换实现 |
| **统一维护** | 所有 FreeRTOS 桩定义集中在 `esp_stubs.h` |
| **编译兼容性** | 保持与 ESP-IDF 头文件相同的包含路径和宏定义 |
| **最小化依赖** | 仅提供测试所需的最小功能子集 |

### 2.2 具体功能

```c
/* Stub: redirect to unified stubs header. */
#ifndef FREERTOS_H_STUB
#define FREERTOS_H_STUB
#include "esp_stubs.h"
#endif
```

该文件执行以下操作：
1. **定义包含保护宏** `FREERTOS_H_STUB` - 防止重复包含
2. **重定向到统一桩** `esp_stubs.h` - 所有实际类型和宏定义在此处
3. **保持路径兼容** - 使用与 ESP-IDF 相同的 `#include "freertos/FreeRTOS.h"` 语法

---

## 3. 具体技术实现

### 3.1 头文件桩模式（Header Stub Pattern）

这是一种在嵌入式测试中常用的技术模式：

```
生产代码包含:          测试环境包含:
#include "freertos/    #include "freertos/
         FreeRTOS.h"            FreeRTOS.h"
         (ESP-IDF)              (stub)
                                    │
                                    ▼
                           ┌────────────────┐
                           │ esp_stubs.h    │
                           │ - 类型定义      │
                           │ - 宏定义        │
                           │ - 内联函数      │
                           └────────────────┘
```

### 3.2 关键流程

**编译时路径解析流程：**

```
1. 编译 fuzz_edge_enqueue.c
   └── #include "freertos/FreeRTOS.h"
       └── 解析到 test/stubs/freertos/FreeRTOS.h (stub)
           └── #include "esp_stubs.h"
               └── 获取所有 FreeRTOS 桩定义

2. 编译生产代码 (ESP32 目标)
   └── #include "freertos/FreeRTOS.h"
       └── 解析到 $IDF_PATH/components/freertos/FreeRTOS.h (真实)
```

### 3.3 数据结构映射

在 `esp_stubs.h` 中提供的 FreeRTOS 桩定义：

```c
/* ---- FreeRTOS stubs ---- */
#define pdMS_TO_TICKS(x) ((x))           /* 毫秒到 tick 转换 */
#define pdPASS  1                         /* 任务创建成功返回值 */
typedef int BaseType_t;                   /* 基础类型别名 */

static inline int xPortGetCoreID(void) { return 0; }  /* 获取当前核心 ID */
static inline void vTaskDelay(uint32_t ticks) { (void)ticks; }  /* 任务延迟 */

static inline BaseType_t xTaskCreatePinnedToCore(
    void (*fn)(void *), const char *name, uint32_t stack,
    void *arg, int prio, void *handle, int core)
{
    (void)fn; (void)name; (void)stack; (void)arg;
    (void)prio; (void)handle; (void)core;
    return pdPASS;  /* 总是返回成功 */
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖

| 文件 | 关系 | 说明 |
|------|------|------|
| `esp_stubs.h` | 被包含 | 统一桩定义头文件 |

### 4.2 被引用位置

通过 Grep 搜索发现以下生产代码包含 `freertos/FreeRTOS.h`：

| 文件 | 用途 |
|------|------|
| `main/main.c` | WiFi 事件组、任务延迟 |
| `main/edge_processing.c` | FreeRTOS 任务、tick 转换 |
| `main/display_task.c` | 显示任务创建、延迟 |
| `main/mmwave_sensor.c` | 传感器任务 |
| `main/swarm_bridge.c` | 网络桥接任务 |
| `main/display_hal.c` | 硬件抽象层 |
| `main/wasm_runtime.c` | WASM 运行时 |

### 4.3 测试引用

| 文件 | 用途 |
|------|------|
| `test/fuzz_edge_enqueue.c` | 包含 `esp_stubs.h`（间接引用） |
| `test/stubs/esp_stubs.c` | 实现桩函数 |

---

## 5. 依赖与外部交互

### 5.1 编译系统依赖

**Makefile 配置** (`test/Makefile`)：

```makefile
CFLAGS = -fsanitize=fuzzer,address,undefined -g -O1 \
         -Istubs -I../main  \
         # -Istubs 使得 #include "freertos/FreeRTOS.h" 能解析到 stubs/freertos/
```

**包含路径解析顺序：**
1. `-Istubs` 优先于系统路径
2. `#include "freertos/FreeRTOS.h"` 解析为 `stubs/freertos/FreeRTOS.h`

### 5.2 与 ESP-IDF 的对比

| 特性 | ESP-IDF 真实 FreeRTOS.h | 本 Stub |
|------|------------------------|---------|
| 任务调度 | 完整抢占式调度器 | 无操作（no-op） |
| 内存占用 | ~20KB 内核代码 | 零运行时开销 |
| 中断管理 | 完整 ISR 支持 | 不支持 |
| 同步原语 | 信号量、互斥锁、队列 | 未提供 |
| 适用场景 | 生产固件 | 主机单元测试 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险等级 | 描述 | 影响 |
|----------|------|------|
| **低** | 桩函数无实际延迟，`vTaskDelay` 立即返回 | 无法测试时序相关 bug |
| **低** | `xTaskCreatePinnedToCore` 不创建真实任务 | 多线程竞争条件无法测试 |
| **中** | 缺少 FreeRTOS 同步原语桩 | 测试范围受限 |

### 6.2 边界条件

```c
// 当前桩的边界行为
vTaskDelay(pdMS_TO_TICKS(10000));  // 立即返回，无实际延迟
xTaskCreatePinnedToCore(func, "task", 4096, NULL, 5, NULL, 1);  // 总是返回 pdPASS，不创建任务
xPortGetCoreID();  // 总是返回 0（模拟单核）
```

### 6.3 改进建议

#### 建议 1：添加同步原语桩（高优先级）

```c
// esp_stubs.h 可扩展
#define xSemaphoreCreateMutex() ((void*)1)
#define xSemaphoreTake(s, b)    ((void)s; (void)b; pdPASS)
#define xSemaphoreGive(s)       ((void)s; pdPASS)
#define vSemaphoreDelete(s)     ((void)s)
```

#### 建议 2：添加任务模拟（中优先级）

```c
// 可选：使用 pthread 模拟 FreeRTOS 任务
#ifdef STUB_USE_PTHREAD
#include <pthread.h>
static inline BaseType_t xTaskCreatePinnedToCore(
    void (*fn)(void*), const char* name, uint32_t stack,
    void* arg, int prio, void* handle, int core) {
    pthread_t tid;
    pthread_create(&tid, NULL, (void*(*)(void*))fn, arg);
    if (handle) *(pthread_t*)handle = tid;
    return pdPASS;
}
#endif
```

#### 建议 3：添加延迟模拟（低优先级）

```c
// 可选：添加真实延迟以测试超时逻辑
static inline void vTaskDelay(uint32_t ticks) {
    usleep(ticks * 1000);  // 假设 1 tick = 1ms
}
```

### 6.4 测试覆盖建议

当前测试覆盖范围：
- ✅ SPSC 环形缓冲区逻辑
- ✅ 数据序列化/反序列化
- ✅ NVS 配置验证

建议增加：
- [ ] 多任务交互测试（需要更复杂的桩）
- [ ] 时序敏感算法测试（需要延迟模拟）
- [ ] 资源竞争测试（需要同步原语桩）

---

## 7. 相关 ADR 文档

| ADR | 描述 | 关联性 |
|-----|------|--------|
| ADR-039 | Edge Intelligence 双核处理管道 | 使用 FreeRTOS 任务 API |
| ADR-045 | AMOLED 显示任务 | 使用 `xTaskCreatePinnedToCore` |
| ADR-061 | 模糊测试框架 Layer 6 | 定义测试桩架构 |

---

## 8. 总结

`FreeRTOS.h` stub 是一个极简但关键的基础设施组件，它通过头文件重定向模式，使得 ESP-IDF 固件代码能够在主机环境中编译和测试。虽然功能有限，但足以支持核心算法逻辑的验证，是 ADR-061 模糊测试框架的重要组成部分。
