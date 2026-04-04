# stream_sender.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`stream_sender.h` 是 ESP32 CSI 节点 UDP 流发送器的 **公共接口头文件**，定义了 `stream_sender.c` 模块对外暴露的 API。它提供了 CSI 帧数据通过 UDP 发送到聚合器的标准化接口。

### 1.2 架构位置
```
┌────────────────────────────────────────────────────────────┐
│                    模块依赖关系                             │
├────────────────────────────────────────────────────────────┤
│                                                            │
│   main.c ────────▶ stream_sender.h ────────▶ stream_sender.c│
│   (调用方)          (公共接口)                (实现)        │
│                                                            │
│   edge_processing.c ────────▶ stream_sender.h              │
│   (调用方)                                                 │
│                                                            │
│   wasm_runtime.c ────────▶ stream_sender.h                 │
│   (调用方)                                                 │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责
- **API 契约定义**：声明 UDP 发送器的所有公共函数
- **抽象接口**：隐藏底层 socket 实现细节，提供简洁的数据发送接口
- **配置支持**：支持编译时配置（Kconfig）和运行时配置（NVS）两种初始化方式

---

## 2. 功能点目的

### 2.1 接口设计目标

| 接口 | 目的 | 使用场景 |
|------|------|----------|
| `stream_sender_init()` | 编译时配置初始化 | 固定目标地址的部署 |
| `stream_sender_init_with()` | 运行时配置初始化 | 通过 NVS 动态配置目标地址 |
| `stream_sender_send()` | 发送数据 | CSI 帧、生命体征数据、WASM 事件等 |
| `stream_sender_deinit()` | 资源释放 | 系统关闭或重新配置时 |

### 2.2 双模式初始化设计
```
┌─────────────────┐     ┌─────────────────────────┐
│  Kconfig 默认值  │     │      NVS 运行时配置      │
│ (编译时确定)    │     │    (provision.py 配置)   │
└────────┬────────┘     └────────────┬────────────┘
         │                           │
         ▼                           ▼
┌─────────────────┐     ┌─────────────────────────┐
│stream_sender_init│    │stream_sender_init_with()│
│      ()         │     │   (ip, port)            │
└─────────────────┘     └─────────────────────────┘
         │                           │
         └───────────┬───────────────┘
                     ▼
            ┌─────────────────┐
            │   UDP Socket    │
            │   初始化        │
            └─────────────────┘
```

---

## 3. 具体技术实现

### 3.1 头文件保护
```c
#ifndef STREAM_SENDER_H
#define STREAM_SENDER_H
...
#endif /* STREAM_SENDER_H */
```

### 3.2 依赖的头文件
```c
#include <stdint.h>   // uint8_t, uint16_t, size_t
#include <stddef.h>   // size_t (备用)
```

### 3.3 API 详细说明

#### 3.3.1 `stream_sender_init()`
```c
/**
 * Initialize the UDP sender.
 * Creates a UDP socket targeting the configured aggregator.
 *
 * @return 0 on success, -1 on error.
 */
int stream_sender_init(void);
```
- **实现**：调用 `sender_init_internal(CONFIG_CSI_TARGET_IP, CONFIG_CSI_TARGET_PORT)`
- **配置源**：`sdkconfig.h` 中的 Kconfig 值
- **适用场景**：生产环境固定配置部署

#### 3.3.2 `stream_sender_init_with()`
```c
/**
 * Initialize the UDP sender with explicit IP and port.
 * Used when configuration is loaded from NVS at runtime.
 *
 * @param ip   Aggregator IP address string (e.g. "192.168.1.20").
 * @param port Aggregator UDP port.
 * @return 0 on success, -1 on error.
 */
int stream_sender_init_with(const char *ip, uint16_t port);
```
- **实现**：直接调用 `sender_init_internal(ip, port)`
- **配置源**：`nvs_config_t` 结构体（从 NVS 加载）
- **适用场景**：需要动态配置的开发/测试环境

#### 3.3.3 `stream_sender_send()`
```c
/**
 * Send a serialized CSI frame over UDP.
 *
 * @param data Frame data buffer.
 * @param len  Length of data to send.
 * @return Number of bytes sent, or -1 on error.
 */
int stream_sender_send(const uint8_t *data, size_t len);
```
- **阻塞性**：非阻塞（UDP 特性）
- **错误处理**：内部实现 ENOMEM 退避机制
- **线程安全**：依赖单生产者假设（CSI 回调单线程）

#### 3.3.4 `stream_sender_deinit()`
```c
/**
 * Close the UDP sender socket.
 */
void stream_sender_deinit(void);
```
- **幂等性**：多次调用安全（检查 `s_sock >= 0`）
- **资源清理**：关闭 socket，重置状态

---

## 4. 关键代码路径与文件引用

### 4.1 本文件结构
```
stream_sender.h
├── 文件头注释 (行 1-5)
├── 头文件保护 (行 6-7, 44)
├── 标准头文件包含 (行 9-10)
├── API 声明
│   ├── stream_sender_init() (行 12-18)
│   ├── stream_sender_init_with() (行 20-28)
│   ├── stream_sender_send() (行 30-37)
│   └── stream_sender_deinit() (行 39-42)
```

### 4.2 引用本文件的模块

| 文件 | 引用方式 | 用途 |
|------|----------|------|
| `stream_sender.c` | `#include "stream_sender.h"` | 实现声明的 API |
| `main.c` | 间接（通过模块组织） | 初始化和调用发送功能 |
| `edge_processing.c` | 推测引用 | 发送生命体征数据包 |
| `wasm_runtime.c` | 行 22 | 发送 WASM 输出事件 |

### 4.3 与实现文件的对应关系

| 头文件声明 | 实现文件位置 | 行号 |
|------------|--------------|------|
| `stream_sender_init()` | `stream_sender.c` | 行 56-59 |
| `stream_sender_init_with()` | `stream_sender.c` | 行 61-64 |
| `stream_sender_send()` | `stream_sender.c` | 行 66-107 |
| `stream_sender_deinit()` | `stream_sender.c` | 行 109-116 |

---

## 5. 依赖与外部交互

### 5.1 标准库依赖
```c
#include <stdint.h>   // 固定宽度整数类型
#include <stddef.h>   // size_t 类型定义
```

### 5.2 与 Kconfig 的关系
头文件本身不直接包含 `sdkconfig.h`，但实现文件使用 Kconfig 值：
```c
// stream_sender.c 行 58
return sender_init_internal(CONFIG_CSI_TARGET_IP, CONFIG_CSI_TARGET_PORT);
```

### 5.3 与 NVS 配置的集成
通过 `stream_sender_init_with()` 支持 NVS 运行时配置：
```c
// main.c 中的典型用法
nvs_config_t g_nvs_config;
nvs_config_load(&g_nvs_config);
stream_sender_init_with(g_nvs_config.target_ip, g_nvs_config.target_port);
```

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| 非线程安全 | 头文件未声明线程安全保证 | 文档说明，调用方确保单线程访问 |
| 错误码简单 | 仅返回 0/-1 或字节数/-1 | 调用方需检查返回值并处理错误 |
| 无超时参数 | 发送接口无超时控制 | UDP 本身非阻塞，依赖底层实现 |

### 6.2 边界条件

| 边界 | 预期行为 | 实际实现 |
|------|----------|----------|
| `ip = NULL` | 未定义 | 实现中检查并返回 -1 |
| `port = 0` | 系统分配 | 可能失败，依赖系统行为 |
| `data = NULL` | 错误 | 可能发送空包或崩溃（未明确检查） |
| `len = 0` | 空操作 | 发送 0 字节 UDP 包 |

### 6.3 改进建议

#### 6.3.1 接口增强
1. **添加错误码枚举**
   ```c
   typedef enum {
       STREAM_OK = 0,
       STREAM_ERR_INVALID_ARG,
       STREAM_ERR_SOCKET_CREATE,
       STREAM_ERR_SEND_FAILED,
       STREAM_ERR_ENOMEM_BACKOFF,
   } stream_err_t;
   ```

2. **添加统计信息接口**
   ```c
   typedef struct {
       uint32_t packets_sent;
       uint32_t packets_dropped;
       uint32_t enomem_backoffs;
       uint32_t bytes_sent;
   } stream_stats_t;
   
   stream_err_t stream_sender_get_stats(stream_stats_t *stats);
   ```

3. **添加配置查询接口**
   ```c
   stream_err_t stream_sender_get_config(char *ip_buf, size_t ip_buf_len, uint16_t *port);
   ```

#### 6.3.2 文档改进
1. **线程安全说明**：明确说明接口的线程安全性假设
2. **性能特征**：说明 UDP 发送的延迟和吞吐量预期
3. **错误处理示例**：提供典型的错误处理代码示例

### 6.4 兼容性考虑

| 方面 | 当前状态 | 建议 |
|------|----------|------|
| C 标准 | C99 | 保持兼容 |
| ESP-IDF 版本 | v5.x | 测试 v4.x 兼容性 |
| IPv6 支持 | 仅 IPv4 | 考虑添加 IPv6 支持 |

---

## 7. 使用示例

### 7.1 基础使用（Kconfig 配置）
```c
#include "stream_sender.h"

void init_and_send() {
    // 使用 Kconfig 默认值初始化
    if (stream_sender_init() != 0) {
        ESP_LOGE("app", "Failed to init sender");
        return;
    }
    
    // 发送数据
    uint8_t data[] = {0x01, 0x02, 0x03};
    int sent = stream_sender_send(data, sizeof(data));
    if (sent < 0) {
        ESP_LOGW("app", "Send failed");
    }
    
    // 清理
    stream_sender_deinit();
}
```

### 7.2 运行时配置（NVS）
```c
#include "stream_sender.h"
#include "nvs_config.h"

extern nvs_config_t g_nvs_config;

void init_with_nvs() {
    // 从 NVS 加载的配置初始化
    if (stream_sender_init_with(g_nvs_config.target_ip, 
                                g_nvs_config.target_port) != 0) {
        ESP_LOGE("app", "Failed to init sender with NVS config");
        return;
    }
}
```

---

## 8. 相关文档

- **stream_sender.c**: 实现文件
- **nvs_config.h**: NVS 配置结构定义
- **sdkconfig**: Kconfig 配置系统
- **ADR-018**: CSI 传输协议规范
