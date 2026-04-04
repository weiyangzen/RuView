# stream_sender.h 深度研究文档

## 1. 场景与职责

### 1.1 定位
`stream_sender.h` 是 ESP32 CSI 节点固件中 **UDP 流发送器模块的公共接口头文件**。它定义了 `stream_sender.c` 模块对外暴露的 API 契约，是 ADR-018 网络传输层的标准接口。

### 1.2 核心职责
- **API 声明**：声明 UDP 发送器的初始化、发送、反初始化函数
- **接口契约**：定义函数参数、返回值语义、线程安全保证
- **模块边界**：明确模块对外暴露的能力范围

### 1.3 设计原则
- **最小暴露原则**：仅暴露必要的 4 个函数
- **双初始化模式**：支持编译时配置（Kconfig）和运行时配置（NVS）
- **无状态接口**：所有状态封装在 `.c` 文件的静态变量中

## 2. 功能点目的

### 2.1 接口功能矩阵

| 函数 | 目的 | 使用场景 |
|------|------|----------|
| `stream_sender_init()` | 使用 Kconfig 默认值初始化 | 标准启动流程 |
| `stream_sender_init_with()` | 使用显式 IP:端口初始化 | NVS 配置加载后启动 |
| `stream_sender_send()` | 发送数据到聚合器 | CSI 帧、Vitals、WASM 输出 |
| `stream_sender_deinit()` | 清理资源 | 系统关闭或重新配置 |

### 2.2 双初始化模式设计
```
┌─────────────────────────────────────────────────────────────┐
│                    初始化模式选择                            │
├─────────────────────────────────────────────────────────────┤
│  模式 1: stream_sender_init()                               │
│  ├── 使用 CONFIG_CSI_TARGET_IP                              │
│  ├── 使用 CONFIG_CSI_TARGET_PORT                            │
│  └── 适用于：固定配置的部署场景                              │
│                                                             │
│  模式 2: stream_sender_init_with(ip, port)                  │
│  ├── 从 NVS 加载的 IP/端口                                  │
│  ├── 支持运行时动态配置                                     │
│  └── 适用于：可配置的多节点部署                              │
└─────────────────────────────────────────────────────────────┘
```

## 3. 具体技术实现

### 3.1 头文件结构

```c
#ifndef STREAM_SENDER_H
#define STREAM_SENDER_H

#include <stdint.h>
#include <stddef.h>

/* 函数声明 */
int stream_sender_init(void);
int stream_sender_init_with(const char *ip, uint16_t port);
int stream_sender_send(const uint8_t *data, size_t len);
void stream_sender_deinit(void);

#endif /* STREAM_SENDER_H */
```

### 3.2 返回值语义

| 函数 | 返回值 | 含义 |
|------|--------|------|
| `stream_sender_init()` | 0 | 初始化成功 |
| | -1 | 初始化失败（socket 创建失败或 IP 无效） |
| `stream_sender_init_with()` | 0 | 初始化成功 |
| | -1 | 初始化失败 |
| `stream_sender_send()` | >= 0 | 成功发送的字节数 |
| | -1 | 发送失败（socket 未初始化或 ENOMEM 退避） |
| `stream_sender_deinit()` | void | 无返回值 |

### 3.3 线程安全

| 函数 | 线程安全 | 说明 |
|------|----------|------|
| `stream_sender_init()` | ❌ 否 | 必须在系统启动时单线程调用 |
| `stream_sender_init_with()` | ❌ 否 | 同上 |
| `stream_sender_send()` | ⚠️ 有条件 | 可并发调用，但内部无锁保护 |
| `stream_sender_deinit()` | ❌ 否 | 必须确保无并发发送时调用 |

**注意**：`stream_sender_send()` 虽然内部使用了静态变量，但 lwIP 的 `sendto()` 是线程安全的，因此可以并发调用。但 `s_sock` 的读写没有同步机制，不建议在初始化/反初始化期间并发发送。

## 4. 关键代码路径与文件引用

### 4.1 包含关系
```
stream_sender.h
├── <stdint.h>     // uint8_t, uint16_t
├── <stddef.h>     // size_t
│
└── 被以下文件包含：
    ├── stream_sender.c       // 自身实现
    ├── main.c                // 系统启动初始化
    ├── edge_processing.c     // 发送 vitals 数据
    └── wasm_runtime.c        // 发送 WASM 事件
```

### 4.2 调用链
```
main.c:app_main()
├── stream_sender_init()              // 或 stream_sender_init_with()
│   └── stream_sender.c:sender_init_internal()
│
edge_processing.c:dsp_task()
└── stream_sender_send(pkt, len)
    └── stream_sender.c:stream_sender_send()

wasm_runtime.c:send_wasm_output()
└── stream_sender_send(pkt, len)
    └── stream_sender.c:stream_sender_send()
```

## 5. 依赖与外部交互

### 5.1 标准库依赖
| 头文件 | 类型 | 用途 |
|--------|------|------|
| `<stdint.h>` | 标准 C | 固定宽度整数类型 |
| `<stddef.h>` | 标准 C | size_t 类型 |

### 5.2 模块依赖图
```
┌─────────────────────────────────────────────────────────┐
│                    stream_sender.h                       │
│                    (本接口头文件)                         │
└─────────────────────────────────────────────────────────┘
                            ▲
        ┌───────────────────┼───────────────────┐
        │                   │                   │
┌───────┴───────┐   ┌───────┴───────┐   ┌───────┴───────┐
│   main.c      │   │ edge_processing│   │ wasm_runtime.c│
│  (初始化调用)  │   │   (数据发送)   │   │  (事件发送)   │
└───────────────┘   └───────────────┘   └───────────────┘
```

### 5.3 与 sdkconfig.h 的关系
虽然头文件本身不包含 `sdkconfig.h`，但其实现文件 `stream_sender.c` 依赖以下配置：

| 配置项 | 头文件使用方 | 说明 |
|--------|--------------|------|
| `CONFIG_CSI_TARGET_IP` | `stream_sender_init()` | 默认目标 IP |
| `CONFIG_CSI_TARGET_PORT` | `stream_sender_init()` | 默认目标端口 |

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

#### 风险 1：缺乏错误码细分
- **问题**：所有错误都返回 -1，调用方无法区分错误类型
- **影响**：故障排查困难
- **建议**：定义错误码枚举
  ```c
typedef enum {
    STREAM_OK = 0,
    STREAM_ERR_SOCKET = -1,
    STREAM_ERR_INVALID_IP = -2,
    STREAM_ERR_NOT_INIT = -3,
    STREAM_ERR_ENOMEM = -4,
} stream_err_t;
  ```

#### 风险 2：无发送超时机制
- **问题**：`stream_sender_send()` 可能阻塞（虽然 UDP 通常非阻塞）
- **建议**：添加非阻塞模式或超时参数

### 6.2 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| `ip == NULL` | 未定义（调用方责任） | 添加参数检查 |
| `port == 0` | 有效（系统分配端口） | 文档明确说明 |
| `data == NULL` | 未定义 | 添加参数检查 |
| `len == 0` | 发送 0 字节（无意义） | 添加参数检查 |

### 6.3 改进建议

#### 建议 1：添加统计接口
```c
// 建议添加
typedef struct {
    uint32_t packets_sent;
    uint32_t packets_dropped;
    uint32_t bytes_sent;
    uint32_t enomem_backoffs;
} stream_stats_t;

void stream_sender_get_stats(stream_stats_t *stats);
void stream_sender_clear_stats(void);
```

#### 建议 2：添加状态查询接口
```c
// 建议添加
bool stream_sender_is_initialized(void);
bool stream_sender_is_ready(void);  // 网络接口就绪
```

#### 建议 3：支持多目标发送
```c
// 建议添加（用于多聚合器冗余）
int stream_sender_add_target(const char *ip, uint16_t port, uint8_t *target_id);
int stream_sender_remove_target(uint8_t target_id);
int stream_sender_send_to(uint8_t target_id, const uint8_t *data, size_t len);
```

#### 建议 4：添加配置获取接口
```c
// 建议添加
typedef struct {
    char ip[16];
    uint16_t port;
} stream_target_t;

int stream_sender_get_target(stream_target_t *target);
```

### 6.4 文档改进
1. **添加使用示例**：头文件中添加典型使用模式的代码示例
2. **线程安全说明**：明确标注每个函数的线程安全属性
3. **性能特征**：标注函数的时间复杂度（是否为 O(1)）
4. **错误处理指南**：提供完整的错误处理代码示例
