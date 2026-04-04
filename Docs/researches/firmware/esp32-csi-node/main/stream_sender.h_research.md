# stream_sender.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`stream_sender.h` 是 ESP32 CSI 节点固件中 **UDP 流发送器模块的公共接口头文件**。它定义了 `stream_sender.c` 提供的所有公共 API，是其他模块（如 `main.c`、`edge_processing.c`、`wasm_runtime.c`）与该模块交互的唯一接口。

### 1.2 设计原则
- **最小暴露原则**: 只暴露必要的函数，内部实现细节完全隐藏
- **配置灵活性**: 支持编译时配置和运行时配置两种初始化方式
- **错误透明**: 通过返回值传递错误状态，便于调用者处理

---

## 2. 功能点目的

### 2.1 API 功能矩阵

| 函数 | 用途 | 调用时机 |
|------|------|---------|
| `stream_sender_init()` | 使用 Kconfig 默认值初始化 | 应用启动（简单场景） |
| `stream_sender_init_with()` | 使用显式 IP/端口初始化 | 应用启动（NVS 动态配置） |
| `stream_sender_send()` | 发送数据到聚合器 | 每帧 CSI 处理后 |
| `stream_sender_deinit()` | 清理资源 | 应用关闭/重启时 |

### 2.2 双初始化模式设计
```
┌─────────────────────────────────────────────────────────────┐
│                    初始化方式选择                            │
├─────────────────────────────────────────────────────────────┤
│  方式 1: stream_sender_init()                               │
│  └── 使用 sdkconfig 中的 CONFIG_CSI_TARGET_IP/PORT          │
│  └── 适合: 固定部署，配置不经常变更                          │
│                                                             │
│  方式 2: stream_sender_init_with(ip, port)                  │
│  └── 使用运行时传入的参数                                   │
│  └── 适合: NVS 动态配置，设备可现场重配置                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. 具体技术实现

### 3.1 接口定义

```c
/**
 * Initialize the UDP sender.
 * Creates a UDP socket targeting the configured aggregator.
 *
 * @return 0 on success, -1 on error.
 */
int stream_sender_init(void);

/**
 * Initialize the UDP sender with explicit IP and port.
 * Used when configuration is loaded from NVS at runtime.
 *
 * @param ip   Aggregator IP address string (e.g. "192.168.1.20").
 * @param port Aggregator UDP port.
 * @return 0 on success, -1 on error.
 */
int stream_sender_init_with(const char *ip, uint16_t port);

/**
 * Send a serialized CSI frame over UDP.
 *
 * @param data Frame data buffer.
 * @param len  Length of data to send.
 * @return Number of bytes sent, or -1 on error.
 */
int stream_sender_send(const uint8_t *data, size_t len);

/**
 * Close the UDP sender socket.
 */
void stream_sender_deinit(void);
```

### 3.2 设计模式分析

#### 单例模式（隐式）
- 模块内部维护静态的套接字和地址状态
- 全局只有一个 UDP 发送器实例
- 适合 CSI 节点的单一聚合器场景

#### 防御性编程
- 所有输入参数都有前置条件检查（在 .c 文件中）
- 返回值明确区分成功和失败
- 资源清理接口（`deinit`）确保可优雅关闭

---

## 4. 关键代码路径与文件引用

### 4.1 包含关系
```
stream_sender.h
├── <stdint.h>      // uint8_t, size_t
└── <stddef.h>      // 标准类型定义
```

### 4.2 被包含关系
```
main.c ───────────────┐
edge_processing.c ────┼──► #include "stream_sender.h"
wasm_runtime.c ───────┘
```

### 4.3 实现与接口分离
```
┌─────────────────────────────────────┐
│        stream_sender.h              │
│  ┌─────────────────────────────┐    │
│  │      公共 API 声明           │    │
│  │  - stream_sender_init()     │    │
│  │  - stream_sender_init_with()│    │
│  │  - stream_sender_send()     │    │
│  │  - stream_sender_deinit()   │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│        stream_sender.c              │
│  ┌─────────────────────────────┐    │
│  │      私有实现                │    │
│  │  - 静态变量                  │    │
│  │  - sender_init_internal()   │    │
│  │  - ENOMEM 退避逻辑           │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
```

---

## 5. 依赖与外部交互

### 5.1 标准库依赖
| 头文件 | 类型 | 用途 |
|--------|------|------|
| `<stdint.h>` | 标准 C | 固定宽度整数类型 (uint8_t) |
| `<stddef.h>` | 标准 C | size_t 类型定义 |

### 5.2 无 ESP-IDF 直接依赖
该头文件是**纯声明头文件**，不直接依赖任何 ESP-IDF 特定头文件。这种设计使得：
- 接口清晰，易于理解
- 编译依赖最小化
- 理论上可移植到其他平台（需重新实现 .c 文件）

### 5.3 配置依赖（间接）
通过 `stream_sender_init()` 间接依赖：
- `sdkconfig.h` 中的 `CONFIG_CSI_TARGET_IP`
- `sdkconfig.h` 中的 `CONFIG_CSI_TARGET_PORT`

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

#### 风险 1: 无超时参数
- **问题**: `stream_sender_send()` 没有超时参数，可能阻塞（虽然 UDP 通常非阻塞）
- **影响**: 在极端网络条件下可能影响实时性
- **建议**: 考虑添加 `stream_sender_send_timeout(data, len, timeout_ms)` 变体

#### 风险 2: 无发送状态查询
- **问题**: 无法查询当前发送器状态（是否初始化、目标地址等）
- **影响**: 调试和监控困难
- **建议**: 添加状态查询接口：
```c
typedef struct {
    bool initialized;
    char target_ip[16];
    uint16_t target_port;
    uint32_t packets_sent;
    uint32_t packets_dropped;
} stream_sender_status_t;

int stream_sender_get_status(stream_sender_status_t *status);
```

#### 风险 3: 单播限制
- **问题**: 接口设计隐含单播 UDP，不支持多播/广播
- **影响**: 无法同时向多个聚合器发送
- **建议**: 如需多播，考虑添加：
```c
int stream_sender_join_multicast(const char *group_ip);
int stream_sender_leave_multicast(const char *group_ip);
```

### 6.2 边界条件

| 场景 | 预期行为 | 实际行为 |
|------|---------|---------|
| 未初始化调用 send | 未定义（依赖 .c 实现） | 返回 -1 |
| 重复初始化 | 未定义 | 会重新创建套接字，可能泄漏 |
| 发送 0 字节 | 未定义 | sendto 返回 0 |
| 发送大数据 (> MTU) | 可能分片 | 依赖 IP 层分片 |

### 6.3 改进建议

#### 建议 1: 添加错误码枚举
```c
typedef enum {
    STREAM_OK = 0,
    STREAM_ERR_NOT_INITIALIZED = -1,
    STREAM_ERR_INVALID_PARAM = -2,
    STREAM_ERR_NO_MEMORY = -3,
    STREAM_ERR_NETWORK = -4,
} stream_err_t;

stream_err_t stream_sender_send_ex(const uint8_t *data, size_t len, 
                                    size_t *sent_bytes);
```

#### 建议 2: 批量发送接口
```c
// 支持 scatter-gather 发送，减少系统调用开销
typedef struct {
    const uint8_t *data;
    size_t len;
} stream_iovec_t;

int stream_sender_sendv(const stream_iovec_t *iov, int iovcnt);
```

#### 建议 3: 异步发送接口
```c
// 非阻塞发送，数据复制到内部队列后立即返回
typedef void (*stream_send_cb_t)(int result, void *user_data);

int stream_sender_send_async(const uint8_t *data, size_t len,
                              stream_send_cb_t callback, void *user_data);
```

### 6.4 版本兼容性建议
```c
// 添加版本宏，便于调用者做兼容性检查
#define STREAM_SENDER_VERSION_MAJOR 1
#define STREAM_SENDER_VERSION_MINOR 0
#define STREAM_SENDER_VERSION_PATCH 0

// 运行时版本查询
const char *stream_sender_get_version(void);
```

---

## 7. 相关文档与参考

- `stream_sender.c`: 实现文件
- `main.c`: 主要调用方，展示使用模式
- `edge_processing.c`: 高频调用方，展示性能敏感场景
- `wasm_runtime.c`: 事件驱动调用方
