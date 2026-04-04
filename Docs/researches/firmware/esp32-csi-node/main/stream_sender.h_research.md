# stream_sender.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`stream_sender.h` 是 ESP32 CSI 节点固件中 UDP 流发送器的公共接口头文件。它定义了发送器模块的 API 契约，为其他模块提供统一的数据发送能力。

### 1.2 设计原则
- **最小接口**: 仅暴露 4 个核心函数
- **双模式初始化**: 支持编译时配置和运行时配置
- **资源安全**: 明确的初始化和反初始化配对

---

## 2. 功能点目的

### 2.1 API 概览
| 函数 | 用途 | 返回值 |
|------|------|--------|
| `stream_sender_init()` | 使用编译时配置初始化 | 0 成功, -1 失败 |
| `stream_sender_init_with(ip, port)` | 使用运行时配置初始化 | 0 成功, -1 失败 |
| `stream_sender_send(data, len)` | 发送数据包 | 字节数或 -1 |
| `stream_sender_deinit()` | 关闭并释放资源 | void |

### 2.2 初始化模式对比

```c
// 模式 1: 编译时配置 (Kconfig)
// 适用于固定部署场景
stream_sender_init();
// 使用 CONFIG_CSI_TARGET_IP 和 CONFIG_CSI_TARGET_PORT

// 模式 2: 运行时配置 (NVS)
// 适用于动态配置场景
stream_sender_init_with(g_nvs_config.target_ip, g_nvs_config.target_port);
```

---

## 3. 具体技术实现

### 3.1 接口设计
```c
#ifndef STREAM_SENDER_H
#define STREAM_SENDER_H

#include <stdint.h>
#include <stddef.h>

// 初始化函数
int stream_sender_init(void);
int stream_sender_init_with(const char *ip, uint16_t port);

// 发送函数
int stream_sender_send(const uint8_t *data, size_t len);

// 清理函数
void stream_sender_deinit(void);

#endif
```

### 3.2 参数规范

#### `stream_sender_init_with`
| 参数 | 类型 | 约束 | 说明 |
|------|------|------|------|
| `ip` | `const char*` | 有效 IPv4 字符串 | 如 "192.168.1.20" |
| `port` | `uint16_t` | 1-65535 | 目标 UDP 端口 |

#### `stream_sender_send`
| 参数 | 类型 | 约束 | 说明 |
|------|------|------|------|
| `data` | `const uint8_t*` | 非 NULL | 待发送数据缓冲区 |
| `len` | `size_t` | > 0 | 数据长度（字节） |

**返回值语义**:
- `> 0`: 成功发送的字节数
- `-1`: 发送失败（socket 无效、ENOMEM 等）

---

## 4. 关键代码路径与文件引用

### 4.1 包含关系
```
stream_sender.h
├── <stdint.h>     // 标准整数类型
├── <stddef.h>     // size_t 定义
└── [被以下文件包含]
    ├── stream_sender.c      // 实现文件
    ├── main.c               // 主程序初始化
    ├── edge_processing.c    // Edge DSP 发送数据
    └── wasm_runtime.c       // WASM 运行时发送事件
```

### 4.2 调用链
```
main.c
├── stream_sender_init_with()  [初始化]
│   └── stream_sender.c:sender_init_internal()
│
edge_processing.c
├── stream_sender_send()       [发送生命体征]
│   └── stream_sender.c:stream_sender_send()
│
wasm_runtime.c
├── stream_sender_send()       [发送 WASM 事件]
│   └── stream_sender.c:stream_sender_send()
│
[shutdown]
└── stream_sender_deinit()
    └── stream_sender.c:stream_sender_deinit()
```

---

## 5. 依赖与外部交互

### 5.1 标准库依赖
| 头文件 | 用途 |
|--------|------|
| `<stdint.h>` | `uint8_t`, `uint16_t` 等固定宽度整数 |
| `<stddef.h>` | `size_t` 类型定义 |

### 5.2 无 ESP-IDF 依赖
该头文件保持平台无关性，不直接依赖 ESP-IDF 类型。实现文件通过内部转换处理 `esp_err_t` 到 `int` 的映射。

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

#### 风险 1: 缺乏发送确认机制
- **问题**: UDP 无连接特性，无法确认数据到达
- **影响**: 调用者无法区分"发送成功"和"实际到达"
- **建议**: 文档中明确说明 UDP 的不可靠性

#### 风险 2: 线程安全性未声明
- **问题**: 头文件未说明是否线程安全
- **影响**: 多线程调用可能导致竞态条件
- **建议**: 添加文档注释说明线程安全性

### 6.2 边界条件

| 场景 | 当前行为 | 建议 |
|------|---------|------|
| 未初始化调用 send | 返回 -1 | 添加断言或更明确的错误码 |
| 重复初始化 | 创建新 socket，旧 socket 泄漏 | 添加状态检查 |
| 发送 0 字节 | 未定义行为 | 明确处理或拒绝 |
| NULL 数据指针 | 未定义行为 | 添加参数检查 |

### 6.3 改进建议

#### 建议 1: 添加错误码枚举
```c
typedef enum {
    STREAM_OK = 0,
    STREAM_ERR_NOT_INIT = -1,
    STREAM_ERR_INVALID_ARG = -2,
    STREAM_ERR_NO_MEM = -3,
    STREAM_ERR_NETWORK = -4,
    STREAM_ERR_BACKOFF = -5,  // 当前处于背压期
} stream_err_t;
```

#### 建议 2: 添加状态查询接口
```c
typedef struct {
    bool initialized;
    char target_ip[16];
    uint16_t target_port;
    uint32_t bytes_sent;
    uint32_t packets_sent;
    uint32_t packets_dropped;
} stream_sender_status_t;

int stream_sender_get_status(stream_sender_status_t *status);
```

#### 建议 3: 添加配置查询宏
```c
// 默认配置（从 Kconfig）
#ifndef CONFIG_CSI_TARGET_IP
#define CONFIG_CSI_TARGET_IP "192.168.1.20"
#endif
#ifndef CONFIG_CSI_TARGET_PORT
#define CONFIG_CSI_TARGET_PORT 12345
#endif
```

#### 建议 4: 异步发送支持
```c
// 非阻塞发送，通过回调通知结果
typedef void (*stream_send_cb_t)(int result, void *user_data);
int stream_sender_send_async(const uint8_t *data, size_t len, 
                              stream_send_cb_t cb, void *user_data);
```

### 6.4 文档改进
当前文档注释已较为完善，建议补充：
1. 线程安全性说明
2. 最大数据包大小限制
3. 重入性保证
4. 与 lwIP 配置的依赖关系
