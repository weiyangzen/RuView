# task.h Stub 研究文档

## 文件信息
- **文件路径**: `firmware/esp32-csi-node/test/stubs/freertos/task.h`
- **文件大小**: 134 bytes
- **所属模块**: ESP32 CSI Node 固件测试框架
- **研究批次**: firmware/esp32-csi-node/test/stubs/freertos/

---

## 1. 场景与职责

### 1.1 核心定位

`task.h` 是一个**头文件桩（Header Stub）**，与 `FreeRTOS.h` 共同构成 FreeRTOS API 的测试替代层。它专门处理任务管理相关的 API 声明，在主机模糊测试环境中替代 ESP-IDF 的真实 `freertos/task.h`。

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| **任务 API 桩化** | 为 `vTaskDelay`、`xTaskCreatePinnedToCore` 等提供空实现 |
| **主机编译兼容** | 允许包含 `freertos/task.h` 的生产代码在 x86_64 上编译 |
| **与 FreeRTOS.h 协同** | 两者共同覆盖 FreeRTOS 核心 API |

### 1.3 与 FreeRTOS.h 的关系

```
┌─────────────────────────────────────────────────────────────┐
│              FreeRTOS Stub Architecture                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────────┐      ┌─────────────────┐             │
│   │  FreeRTOS.h     │      │    task.h       │             │
│   │  (124 bytes)    │      │   (134 bytes)   │             │
│   │                 │      │                 │             │
│   │  核心类型定义    │      │  任务管理 API   │             │
│   │  - BaseType_t   │      │  - vTaskDelay   │             │
│   │  - pdPASS       │      │  - xTaskCreate  │             │
│   │  - pdMS_TO_TICKS│      │  - xTaskGetTick │             │
│   └────────┬────────┘      └────────┬────────┘             │
│            │                        │                       │
│            └────────────────────────┘                       │
│                      │                                      │
│                      ▼                                      │
│            ┌─────────────────┐                             │
│            │   esp_stubs.h   │                             │
│            │ (Unified Impl)  │                             │
│            └─────────────────┘                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 设计目标

| 目标 | 实现方式 |
|------|----------|
| **模块化桩** | 保持与 ESP-IDF 相同的头文件分离结构 |
| **避免重复定义** | 使用独立的包含保护宏 `FREERTOS_TASK_H_STUB` |
| **统一实现** | 实际定义集中在 `esp_stubs.h` |

### 2.2 具体功能

```c
/* Stub: redirect to unified stubs header. */
#ifndef FREERTOS_TASK_H_STUB
#define FREERTOS_TASK_H_STUB
#include "esp_stubs.h"
#endif
```

该文件执行以下操作：
1. **定义包含保护宏** `FREERTOS_TASK_H_STUB` - 与 `FreeRTOS.h` 的 `FREERTOS_H_STUB` 区分
2. **重定向到统一桩** `esp_stubs.h` - 任务管理 API 的实际定义
3. **保持语义分离** - 即使当前实现相同，保留未来分别扩展的可能性

---

## 3. 具体技术实现

### 3.1 头文件分离模式

ESP-IDF 的 FreeRTOS 实现将 API 分为多个头文件：

```
$IDF_PATH/components/freertos/include/freertos/
├── FreeRTOS.h      # 核心类型和配置
├── task.h          # 任务管理 API
├── queue.h         # 队列和信号量
├── semphr.h        # 信号量简化接口
├── timers.h        # 软件定时器
└── event_groups.h  # 事件组
```

本测试桩目前仅实现了前两个：

```
test/stubs/freertos/
├── FreeRTOS.h      # 桩：重定向到 esp_stubs.h
└── task.h          # 桩：重定向到 esp_stubs.h
```

### 3.2 关键流程

**任务 API 桩定义**（来自 `esp_stubs.h`）：

```c
/* ---- FreeRTOS stubs ---- */
#define pdMS_TO_TICKS(x) ((x))
#define pdPASS  1
typedef int BaseType_t;

static inline int xPortGetCoreID(void) { return 0; }
static inline void vTaskDelay(uint32_t ticks) { (void)ticks; }
static inline BaseType_t xTaskCreatePinnedToCore(
    void (*fn)(void *), const char *name, uint32_t stack,
    void *arg, int prio, void *handle, int core)
{
    (void)fn; (void)name; (void)stack; (void)arg;
    (void)prio; (void)handle; (void)core;
    return pdPASS;
}
```

### 3.3 被桩化的任务 API

| API | 桩行为 | 生产代码用途 |
|-----|--------|--------------|
| `vTaskDelay` | 无操作 | 任务延时、定时循环 |
| `xTaskCreatePinnedToCore` | 返回成功，不创建任务 | 创建固定到指定核心的任务 |
| `xPortGetCoreID` | 总是返回 0 | 获取当前执行核心 ID |
| `pdMS_TO_TICKS` | 直接返回输入值 | 毫秒转换为 tick 数 |

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖

| 文件 | 关系 | 说明 |
|------|------|------|
| `esp_stubs.h` | 被包含 | 统一桩定义头文件 |

### 4.2 被引用位置

通过 Grep 搜索发现以下生产代码包含 `freertos/task.h`：

| 文件 | 使用的 API |
|------|-----------|
| `main/main.c` | `vTaskDelay`, `xTaskCreatePinnedToCore` (通过 event_groups 间接) |
| `main/edge_processing.c` | `vTaskDelay`, `xTaskCreatePinnedToCore` |
| `main/display_task.c` | `vTaskDelayUntil`, `xTaskCreatePinnedToCore`, `xTaskGetTickCount` |

**注意**: `display_task.c` 使用了 `xTaskGetTickCount` 和 `vTaskDelayUntil`，这些 API 当前未在桩中定义！

### 4.3 代码分析：display_task.c 中的使用

```c
// display_task.c (line 65, 72, 76)
static void display_task(void *arg)
{
    const TickType_t frame_period = pdMS_TO_TICKS(1000 / DISP_FPS_LIMIT);
    
    TickType_t last_wake = xTaskGetTickCount();  // ❌ 未在桩中定义
    while (1) {
        display_ui_update();
        lv_timer_handler();
        vTaskDelayUntil(&last_wake, frame_period);  // ❌ 未在桩中定义
    }
}
```

---

## 5. 依赖与外部交互

### 5.1 编译系统依赖

与 `FreeRTOS.h` 相同，通过 `-Istubs` 包含路径实现重定向：

```makefile
CFLAGS = -fsanitize=fuzzer,address,undefined -g -O1 \
         -Istubs -I../main
```

### 5.2 与生产代码的兼容性分析

| API | ESP-IDF 定义 | 桩定义 | 兼容性 |
|-----|--------------|--------|--------|
| `vTaskDelay` | ✅ | ✅ | 完全兼容 |
| `xTaskCreatePinnedToCore` | ✅ | ✅ | 完全兼容 |
| `xPortGetCoreID` | ✅ | ✅ | 完全兼容 |
| `pdMS_TO_TICKS` | ✅ | ✅ | 完全兼容 |
| `xTaskGetTickCount` | ✅ | ❌ | **缺失** |
| `vTaskDelayUntil` | ✅ | ❌ | **缺失** |
| `TickType_t` | ✅ | ❌ | **缺失** |

### 5.3 缺失 API 影响评估

**`xTaskGetTickCount`** 和 **`vTaskDelayUntil`** 在 `display_task.c` 中使用，但：

1. `fuzz_edge_enqueue.c` 不直接测试显示任务
2. 当前模糊测试目标专注于边缘处理管道（`edge_processing.c`）
3. 因此缺失这些定义**暂时不影响现有测试**

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险等级 | 描述 | 影响 |
|----------|------|------|
| **高** | `TickType_t` 未定义 | 编译包含 `display_task.c` 的测试会失败 |
| **高** | `xTaskGetTickCount` 未定义 | 同上 |
| **高** | `vTaskDelayUntil` 未定义 | 同上 |
| **中** | 桩实现与真实行为差异大 | 时序相关测试不可靠 |

### 6.2 边界条件

```c
// 当前桩的边界行为
// 以下代码在桩环境下编译/运行结果

TickType_t tick;  // ❌ 编译错误：类型未定义

// 即使手动定义 TickType_t，以下调用也会失败：
xTaskGetTickCount();  // ❌ 链接错误：函数未定义
vTaskDelayUntil(&last, period);  // ❌ 链接错误：函数未定义
```

### 6.3 改进建议

#### 建议 1：补充缺失的 API 定义（紧急）

```c
// 添加到 esp_stubs.h

typedef uint32_t TickType_t;

static inline TickType_t xTaskGetTickCount(void) {
    static uint32_t fake_tick = 0;
    return fake_tick++;  // 每次调用递增，模拟时间流逝
}

static inline void vTaskDelayUntil(TickType_t * const last, TickType_t period) {
    (void)last;
    (void)period;
    // 无操作，但保持 API 兼容
}
```

#### 建议 2：添加 Tick 模拟（中优先级）

```c
// 更真实的 tick 模拟
static inline TickType_t xTaskGetTickCount(void) {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return (TickType_t)(ts.tv_sec * 1000 + ts.tv_nsec / 1000000);
}
```

#### 建议 3：分离 task.h 专属定义（低优先级）

当前所有定义都在 `esp_stubs.h`，未来可考虑：

```c
// task.h 未来可包含 task 专属定义
#ifndef FREERTOS_TASK_H_STUB
#define FREERTOS_TASK_H_STUB

#include "esp_stubs.h"  // 基础类型

// task.h 专属扩展
TickType_t xTaskGetTickCount(void);
void vTaskDelayUntil(TickType_t * const last, TickType_t period);

#endif
```

### 6.4 测试覆盖建议

当前测试目标：
- ✅ `fuzz_csi_serialize` - 不依赖任务 API
- ✅ `fuzz_edge_enqueue` - 使用 `esp_timer_get_time`，不依赖任务 API
- ✅ `fuzz_nvs_config` - 不依赖任务 API

建议增加：
- [ ] 补充缺失的 `TickType_t` 和相关 API
- [ ] 添加 `display_task.c` 的模糊测试目标
- [ ] 验证所有生产代码能在桩环境下编译

---

## 7. 代码质量检查

### 7.1 静态分析

```bash
# 验证所有使用 task.h 的生产代码能否在桩环境下编译
cd firmware/esp32-csi-node/test

# 尝试编译 display_task.c（会失败，因为缺少 TickType_t 等）
clang -Istubs -I../main -c ../main/display_task.c -o /tmp/display_task.o 2>&1 | head -20
```

预期错误：
```
error: unknown type name 'TickType_t'
error: implicit declaration of function 'xTaskGetTickCount'
error: implicit declaration of function 'vTaskDelayUntil'
```

### 7.2 修复方案

```c
// 在 esp_stubs.h 的 FreeRTOS stubs 部分添加：

/* ---- FreeRTOS task.h extensions ---- */
typedef uint32_t TickType_t;

static inline TickType_t xTaskGetTickCount(void) {
    return (TickType_t)(esp_timer_get_time() / 1000);
}

static inline void vTaskDelayUntil(TickType_t * const last, TickType_t period) {
    (void)last;
    (void)period;
}
```

---

## 8. 相关 ADR 文档

| ADR | 描述 | 关联性 |
|-----|------|--------|
| ADR-039 | Edge Intelligence 双核处理管道 | 使用 `vTaskDelay` |
| ADR-045 | AMOLED 显示任务 | 使用 `vTaskDelayUntil`, `xTaskGetTickCount` |
| ADR-061 | 模糊测试框架 Layer 6 | 定义桩架构 |

---

## 9. 总结

`task.h` stub 是 FreeRTOS 任务管理 API 的测试替代层，与 `FreeRTOS.h` 共同构成最小化的 FreeRTOS 兼容层。当前实现足以支持核心模糊测试目标，但缺少 `TickType_t`、`xTaskGetTickCount` 和 `vTaskDelayUntil` 等定义，这会导致 `display_task.c` 无法在桩环境下编译。

**关键发现**：
1. 当前桩实现是**不完整**的，缺少显示任务所需的 API
2. 现有模糊测试目标**不受影响**，因为它们不测试显示功能
3. 建议**优先补充缺失的 API 定义**，以支持更全面的测试覆盖
