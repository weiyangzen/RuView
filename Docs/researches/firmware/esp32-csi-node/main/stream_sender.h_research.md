# stream_sender.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`stream_sender.h` 是 ESP32 CSI 节点 UDP 流发送模块的公共接口头文件，定义了数据流发送器的生命周期管理 API。作为 ADR-018 实现的一部分，它提供了从 CSI 节点到聚合器的单向数据传输接口。

### 1.2 设计原则
- **极简接口**: 仅暴露 4 个函数，隐藏内部实现细节
- **双模式初始化**: 支持编译时配置和运行时配置
- **错误透明**: 通过返回值传递错误状态，不隐藏失败

### 1.3 在系统中的位置
```
应用层 (main.c, edge_processing.c, wasm_runtime.c)
            ↓
    stream_sender.h (本模块接口)
            ↓
    stream_sender.c (实现)
            ↓
    lwIP UDP Socket API
```

---

## 2. 功能点目的

### 2.1 接口函数概览

| 函数 | 用途 | 典型调用场景 |
|------|------|-------------|
| `stream_sender_init()` | 使用 Kconfig 默认配置初始化 | 固件启动时 |
| `stream_sender_init_with()` | 使用运行时指定 IP/端口初始化 | 从 NVS 加载配置后 |
| `stream_sender_send()` | 发送数据包 | 每帧 CSI 数据、Vitals 更新 |
| `stream_sender_deinit()` | 关闭发送器 | 固件更新前、错误恢复 |

### 2.2 设计决策说明

**为什么需要两个初始化函数？**
```c
// 方案1: 编译时配置（生产环境默认值）
stream_sender_init();  // 使用 CONFIG_CSI_TARGET_IP/PORT

// 方案2: 运行时配置（设备个性化）
stream_sender_init_with(nvs_config.target_ip, nvs_config.target_port);
```

这种设计允许：
1. 快速原型开发（仅修改 Kconfig）
2. 生产部署（通过 NVS 配置每个设备）
3. 动态重配置（未来扩展）

---

## 3. 具体技术实现

### 3.1 接口定义

```c
#include <stdint.h>
#include <stddef.h>

// 基础生命周期
int stream_sender_init(void);
int stream_sender_init_with(const char *ip, uint16_t port);
void stream_sender_deinit(void);

// 数据发送
int stream_sender_send(const uint8_t *data, size_t len);
```

### 3.2 返回值规范

| 函数 | 成功返回值 | 失败返回值 | 错误类型 |
|------|-----------|-----------|---------|
| `stream_sender_init` | 0 | -1 | socket 创建失败、IP 格式无效 |
| `stream_sender_init_with` | 0 | -1 | 同上 |
| `stream_sender_send` | 发送字节数 | -1 | socket 无效、ENOMEM、网络错误 |
| `stream_sender_deinit` | void | - | - |

### 3.3 参数约束

**`stream_sender_init_with`**:
- `ip`: 有效的 IPv4 地址字符串（如 "192.168.1.100"）
- `port`: 1-65535，建议使用 1024 以上（避免特权端口）

**`stream_sender_send`**:
- `data`: 非空指针，指向要发送的数据
- `len`: 数据长度，建议不超过 MTU (1500 字节) 减去 UDP/IP 头 (28 字节)

---

## 4. 关键代码路径与文件引用

### 4.1 头文件包含关系

```
stream_sender.h
    ↑
    ├── stream_sender.c (实现文件)
    │
    ├── main.c:22 (应用层)
    │   #include "stream_sender.h"
    │
    ├── edge_processing.c:27 (DSP 层)
    │   #include "stream_sender.h"
    │
    └── wasm_runtime.c:22 (WASM 运行时)
        #include "stream_sender.h"
```

### 4.2 使用场景详解

#### 场景1: 固件启动初始化 (main.c)
```c
// main.c:149-157
#ifndef CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT
    if (stream_sender_init_with(g_nvs_config.target_ip, g_nvs_config.target_port) != 0) {
        ESP_LOGE(TAG, "Failed to initialize UDP sender");
        return;
    }
#endif
```

#### 场景2: Vitals 包发送 (edge_processing.c)
```c
// edge_processing.c:636
stream_sender_send((const uint8_t *)&pkt, sizeof(pkt));
```

#### 场景3: WASM 事件输出 (wasm_runtime.c)
```c
// wasm_runtime.c:394
stream_sender_send((const uint8_t *)&pkt, pkt_size);
```

---

## 5. 依赖与外部交互

### 5.1 标准库依赖

```c
#include <stdint.h>   // uint8_t, uint16_t, size_t
#include <stddef.h>   // size_t 的备选定义
```

### 5.2 无 ESP-IDF 直接依赖

本头文件设计为 **纯标准 C 接口**，不直接依赖 ESP-IDF 类型：
- 使用 `uint16_t` 而非 `esp_err_t`
- 使用标准 `size_t` 而非 ESP-IDF 特定类型

这种设计的好处：
1. 可移植性（理论上可用于其他平台）
2. 单元测试友好（无需模拟 ESP-IDF）
3. 接口稳定性（不随 ESP-IDF 版本变化）

### 5.3 实现层的依赖

实现文件 `stream_sender.c` 依赖：
- ESP-IDF 日志系统 (`esp_log.h`)
- ESP-IDF 定时器 (`esp_timer.h`)
- lwIP 网络栈 (`lwip/sockets.h`, `lwip/netdb.h`)
- Kconfig 配置 (`sdkconfig.h`)

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| 无类型安全 | 使用原始 `uint8_t*` 和 `size_t`，无数据格式检查 | 调用者负责数据格式正确性 |
| 阻塞语义不明确 | 接口未说明是否阻塞 | 文档说明为非阻塞调用 |
| 无超时参数 | 无法设置发送超时 | 当前设计依赖 lwIP 默认行为 |

### 6.2 边界条件

1. **空指针处理**: 实现层检查 `s_sock < 0`，但调用者应确保 `data` 非空
2. **零长度发送**: 未明确定义行为，应避免
3. **重复初始化**: 未定义行为，调用者应确保先 `deinit` 再重新 `init`

### 6.3 改进建议

#### 接口增强

1. **添加发送标志参数**
   ```c
   typedef enum {
       STREAM_SEND_NONBLOCK = 0,    // 非阻塞（默认）
       STREAM_SEND_BLOCKING = 1,    // 阻塞直到发送或出错
   } stream_send_flags_t;
   
   int stream_sender_send_ex(const uint8_t *data, size_t len, 
                              stream_send_flags_t flags);
   ```

2. **添加状态查询接口**
   ```c
   typedef struct {
       bool initialized;      // 是否已初始化
       uint32_t packets_sent; // 已发送包数
       uint32_t packets_dropped; // 丢弃包数
       uint32_t last_error;   // 最后错误码
   } stream_sender_status_t;
   
   int stream_sender_get_status(stream_sender_status_t *status);
   ```

3. **使用 ESP-IDF 错误码**
   ```c
   #include "esp_err.h"
   esp_err_t stream_sender_init(void);  // 替代 int 返回值
   ```

#### 文档改进

1. **添加使用示例到头文件**
   ```c
   /**
    * @example
    *   // 初始化
    *   if (stream_sender_init_with("192.168.1.100", 5005) != 0) {
    *       // 处理错误
    *   }
    *   
    *   // 发送数据
    *   uint8_t data[100] = {...};
    *   int sent = stream_sender_send(data, sizeof(data));
    *   if (sent < 0) {
    *       // 处理发送失败
    *   }
    */
   ```

2. **明确线程安全声明**
   ```c
   /**
    * @note 本接口非线程安全。调用者需确保不会在多线程中并发调用。
    */
   ```

### 6.4 版本兼容性考虑

当前接口设计简洁，但未来扩展时可能需要：
- 保持现有函数签名不变（向后兼容）
- 新增 `_ex` 后缀的扩展版本
- 使用版本宏控制新功能可用性

```c
#define STREAM_SENDER_API_VERSION 1

#if STREAM_SENDER_API_VERSION >= 2
esp_err_t stream_sender_init_v2(const stream_sender_config_t *config);
#endif
```
