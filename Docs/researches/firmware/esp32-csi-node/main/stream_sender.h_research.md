# stream_sender.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`stream_sender.h` 是 ESP32 CSI 节点中 **UDP 流发送器模块的公共接口头文件**。它定义了模块对外暴露的 API 契约，封装了底层 socket 实现的细节，为上层模块提供简洁、一致的数据发送能力。

### 1.2 设计原则
- **极简接口**: 仅暴露 4 个核心函数，降低使用复杂度
- **向后兼容**: `stream_sender_init()` 使用 Kconfig 默认值，`stream_sender_init_with()` 支持运行时配置
- **资源安全**: 显式提供 `stream_sender_deinit()` 用于资源释放

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────┐
│                    软件分层架构                              │
├─────────────────────────────────────────────────────────────┤
│  Application Layer (main.c, edge_processing.c)             │
│                      │                                      │
│                      ▼                                      │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              stream_sender.h (本文件)                 │   │
│  │  - stream_sender_init()                             │   │
│  │  - stream_sender_init_with()                        │   │
│  │  - stream_sender_send()                             │   │
│  │  - stream_sender_deinit()                           │   │
│  └─────────────────────────────────────────────────────┘   │
│                      │                                      │
│                      ▼                                      │
│  Implementation Layer (stream_sender.c)                    │
│                      │                                      │
│                      ▼                                      │
│  ESP-IDF lwIP Socket API                                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 API 功能矩阵

| 函数 | 目的 | 使用场景 |
|------|------|----------|
| `stream_sender_init()` | 使用 Kconfig 默认值初始化 | 简单场景，编译时确定目标地址 |
| `stream_sender_init_with()` | 使用显式 IP/端口初始化 | NVS 动态配置，设备部署后修改目标 |
| `stream_sender_send()` | 发送二进制数据 | 每帧 CSI 数据、WASM 事件输出 |
| `stream_sender_deinit()` | 释放 socket 资源 | 系统关闭、OTA 重启前 |

### 2.2 设计决策分析

#### 2.2.1 双初始化函数设计
```c
// 方式一：编译时配置（简单设备）
int stream_sender_init(void);

// 方式二：运行时配置（可配置设备）
int stream_sender_init_with(const char *ip, uint16_t port);
```
- **原因**: 兼顾简单性和灵活性
- **实现**: `stream_sender_init()` 内部调用 `sender_init_internal()`，传入 Kconfig 宏

#### 2.2.2 错误码设计
```c
// 返回 int 而非 esp_err_t，保持与 POSIX socket 一致
return 0;   // 成功
return -1;  // 失败（需检查 errno 或 ESP 日志）
```

---

## 3. 具体技术实现

### 3.1 接口定义

```c
#ifndef STREAM_SENDER_H
#define STREAM_SENDER_H

#include <stdint.h>
#include <stddef.h>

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

#endif /* STREAM_SENDER_H */
```

### 3.2 参数约束

| 参数 | 类型 | 约束 | 说明 |
|------|------|------|------|
| `ip` | `const char*` | 有效的 IPv4 点分字符串 | 如 "192.168.1.20" |
| `port` | `uint16_t` | 1-65535 | 主机字节序，内部转为网络字节序 |
| `data` | `const uint8_t*` | 非 NULL | 二进制数据缓冲区 |
| `len` | `size_t` | > 0 | 数据长度，不应超过 MTU |

### 3.3 线程安全

- **非线程安全**: 当前实现假设单线程调用
- **调用上下文**: 通常在 FreeRTOS 任务上下文中调用（非 ISR）
- **建议**: 如需多线程访问，在外部添加互斥锁

---

## 4. 关键代码路径与文件引用

### 4.1 包含关系图

```
stream_sender.h
    │
    ├── <stdint.h>      // 标准整数类型
    ├── <stddef.h>      // size_t
    │
    └── 被以下文件包含:
        ├── stream_sender.c      // 实现文件
        ├── main.c               // 系统初始化
        ├── edge_processing.c    // 生命体征发送
        └── wasm_runtime.c       // WASM 事件发送
```

### 4.2 使用示例

#### 4.2.1 基本使用（Kconfig 配置）
```c
// main.c
#include "stream_sender.h"

void app_main(void) {
    if (stream_sender_init() != 0) {
        ESP_LOGE(TAG, "Failed to initialize stream sender");
        return;
    }
    
    // 使用 stream_sender_send() 发送数据...
    
    stream_sender_deinit();
}
```

#### 4.2.2 动态配置（NVS）
```c
// main.c
#include "stream_sender.h"
#include "nvs_config.h"

nvs_config_t g_nvs_config;

void app_main(void) {
    nvs_config_load(&g_nvs_config);
    
    if (stream_sender_init_with(g_nvs_config.target_ip, 
                                g_nvs_config.target_port) != 0) {
        ESP_LOGE(TAG, "Failed to initialize stream sender");
        return;
    }
}
```

#### 4.2.3 数据发送
```c
// edge_processing.c 或 wasm_runtime.c
uint8_t packet[256];
size_t packet_len = build_packet(packet, sizeof(packet));

int sent = stream_sender_send(packet, packet_len);
if (sent < 0) {
    ESP_LOGW(TAG, "Failed to send packet");
}
```

---

## 5. 依赖与外部交互

### 5.1 标准库依赖

| 头文件 | 符号 | 用途 |
|--------|------|------|
| `<stdint.h>` | `uint16_t`, `uint8_t` | 固定宽度整数类型 |
| `<stddef.h>` | `size_t` | 内存大小类型 |

### 5.2 模块间依赖

```
┌─────────────────────────────────────────────────────────────┐
│                     模块依赖图                               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                 stream_sender.h                      │  │
│  │  (本文件 - 接口定义)                                  │  │
│  └──────────────────────────────────────────────────────┘  │
│           ▲              ▲              ▲                   │
│           │              │              │                   │
│  ┌────────┴──────┐ ┌─────┴──────┐ ┌─────┴──────┐           │
│  │  main.c       │ │edge_process│ │wasm_runtime│           │
│  │  (初始化)      │ │  .c        │ │  .c        │           │
│  └───────────────┘ └────────────┘ └────────────┘           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 配置系统集成

```c
// sdkconfig.h 中的相关配置
#define CONFIG_CSI_TARGET_IP "192.168.1.20"
#define CONFIG_CSI_TARGET_PORT 8080
```

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

| 风险 | 描述 | 建议 |
|------|------|------|
| 错误码不一致 | 返回 int 而非 esp_err_t，与其他 ESP-IDF 模块风格不一致 | 考虑统一为 esp_err_t（破坏性变更） |
| 缺少超时参数 | `stream_sender_send()` 无超时控制 | 添加超时参数或使用非阻塞 socket |
| 无连接状态查询 | 无法判断 socket 是否有效 | 添加 `stream_sender_is_connected()` |

### 6.2 边界条件

1. **IP 字符串长度**: 最大 15 字符（"255.255.255.255"）+ 终止符
2. **端口范围**: 1-65535，0 为保留值
3. **数据长度**: 建议不超过 1472 字节（以太网 MTU - IP/UDP 头）

### 6.3 改进建议

#### 6.3.1 API 增强
```c
// 建议添加：连接状态查询
bool stream_sender_is_ready(void);

// 建议添加：获取统计信息
typedef struct {
    uint32_t packets_sent;
    uint32_t packets_dropped;
    uint32_t bytes_sent;
} stream_sender_stats_t;

void stream_sender_get_stats(stream_sender_stats_t *stats);
```

#### 6.3.2 配置扩展
```c
// 建议添加：支持域名解析（而非仅 IP）
int stream_sender_init_with_host(const char *hostname, uint16_t port);
```

---

## 7. 相关文档与参考

- **stream_sender.c**: 实现文件，包含 ENOMEM 退避等详细逻辑
- **ADR-018**: CSI 帧序列化格式规范
- **ESP-IDF 文档**: [BSD Sockets API](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/network/esp_tls.html)

---

## 8. 总结

`stream_sender.h` 是一个设计简洁、职责单一的模块接口头文件。它成功地将底层 UDP socket 的复杂性封装起来，为上层应用提供了稳定的数据发送能力。双初始化函数的设计兼顾了简单性和灵活性，是物联网设备固件中常见的模式。

主要特点：
- ✅ 接口简洁（4 个函数）
- ✅ 支持编译时和运行时两种配置方式
- ⚠️ 错误码风格与 ESP-IDF 不完全一致
- ⚠️ 缺少连接状态查询和统计功能
