# stream_sender.c 深度研究文档

## 1. 场景与职责

### 1.1 定位
`stream_sender.c` 是 ESP32 CSI 节点固件中的 **UDP 流发送器**，负责将 CSI（Channel State Information）帧数据通过 UDP 协议发送到聚合器（Aggregator）。它是 ADR-018 架构中的关键网络输出组件。

### 1.2 核心职责
- **UDP Socket 管理**：创建和维护与聚合器的 UDP 连接
- **数据流发送**：将序列化的 CSI 帧发送到配置的聚合器 IP:端口
- **内存压力保护**：实现 ENOMEM 退避机制，防止 lwIP 缓冲区耗尽导致设备崩溃
- **运行时配置支持**：支持通过 NVS 加载的目标地址进行动态初始化

### 1.3 架构位置
```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  CSI Collector  │────▶│  Edge Processing │────▶│  stream_sender  │
│   (WiFi ISR)    │     │   (DSP Task)     │     │  (UDP Sender)   │
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                          │
                                                          ▼
                                                  ┌───────────────┐
                                                  │  Aggregator   │
                                                  │  (Server)     │
                                                  └───────────────┘
```

## 2. 功能点目的

### 2.1 UDP 流发送
| 功能 | 目的 |
|------|------|
| `stream_sender_init()` | 使用 Kconfig 配置的默认地址初始化发送器 |
| `stream_sender_init_with()` | 使用运行时指定的 IP 和端口初始化（支持 NVS 配置） |
| `stream_sender_send()` | 发送原始数据到聚合器 |
| `stream_sender_deinit()` | 清理资源，关闭 socket |

### 2.2 ENOMEM 退避机制
**问题背景**：在高频 CSI 回调场景下（~20Hz），如果 lwIP 的 pbuf 池耗尽，`sendto()` 会返回 ENOMEM (errno 12)。持续的重试会导致级联失败，最终引发 Guru Meditation 崩溃。

**解决方案**：
- 检测到 ENOMEM 后，进入 100ms 的冷却期
- 冷却期内直接丢弃发送请求，避免进一步消耗缓冲区
- 每 50 个被抑制的发送记录一次警告日志
- 冷却期结束后恢复正常发送

## 3. 具体技术实现

### 3.1 关键数据结构

```c
/* 模块级静态状态 */
static int s_sock = -1;                    // UDP socket 文件描述符
static struct sockaddr_in s_dest_addr;     // 目标地址结构

/* ENOMEM 退避状态 */
static int64_t s_backoff_until_us = 0;     // 恢复发送的时间戳
static uint32_t s_enomem_suppressed = 0;   // 被抑制的发送计数

/* 配置常量 */
#define ENOMEM_COOLDOWN_MS  100            // 冷却期 100ms
#define ENOMEM_LOG_INTERVAL 50             // 每 50 次记录日志
```

### 3.2 核心流程

#### 3.2.1 初始化流程
```
sender_init_internal(ip, port)
├── socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP)  // 创建 UDP socket
├── memset(&s_dest_addr, 0, ...)
├── inet_pton(AF_INET, ip, &s_dest_addr.sin_addr)  // 解析 IP
└── 返回 0 (成功) 或 -1 (失败)
```

#### 3.2.2 发送流程（含退避逻辑）
```
stream_sender_send(data, len)
├── 检查 socket 有效性 (s_sock >= 0)
├── ENOMEM 退避检查
│   ├── 如果处于冷却期
│   │   ├── 增加抑制计数
│   │   └── 返回 -1 (丢弃)
│   └── 如果冷却期结束
│       ├── 记录恢复日志
│       └── 重置抑制计数
├── sendto() 发送数据
│   ├── 成功: 返回发送字节数
│   └── 失败 ENOMEM
│       ├── 设置冷却期 (当前时间 + 100ms)
│       └── 返回 -1
└── 其他错误: 记录警告日志
```

### 3.3 关键代码路径

#### Socket 创建与配置（行 33-54）
```c
static int sender_init_internal(const char *ip, uint16_t port)
{
    s_sock = socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP);
    // ... 错误处理
    
    memset(&s_dest_addr, 0, sizeof(s_dest_addr));
    s_dest_addr.sin_family = AF_INET;
    s_dest_addr.sin_port = htons(port);
    
    if (inet_pton(AF_INET, ip, &s_dest_addr.sin_addr) <= 0) {
        // IP 地址解析失败处理
    }
    // ...
}
```

#### ENOMEM 退避逻辑（行 75-104）
```c
int stream_sender_send(const uint8_t *data, size_t len)
{
    // 退避检查
    if (s_backoff_until_us > 0) {
        int64_t now = esp_timer_get_time();
        if (now < s_backoff_until_us) {
            s_enomem_suppressed++;
            // 每 ENOMEM_LOG_INTERVAL 次记录一次
            if ((s_enomem_suppressed % ENOMEM_LOG_INTERVAL) == 1) {
                ESP_LOGW(TAG, "sendto suppressed (ENOMEM backoff, %lu dropped)", ...);
            }
            return -1;
        }
        // 冷却期结束，恢复发送
        ESP_LOGI(TAG, "ENOMEM backoff expired, resuming sends ...");
        s_backoff_until_us = 0;
        s_enomem_suppressed = 0;
    }
    
    // 执行发送
    int sent = sendto(s_sock, data, len, 0, ...);
    if (sent < 0 && errno == ENOMEM) {
        // 触发退避
        s_backoff_until_us = esp_timer_get_time() + (int64_t)ENOMEM_COOLDOWN_MS * 1000;
        ESP_LOGW(TAG, "sendto ENOMEM — backing off for %d ms", ENOMEM_COOLDOWN_MS);
    }
    // ...
}
```

## 4. 关键代码路径与文件引用

### 4.1 文件内函数调用图
```
stream_sender_init()
└── sender_init_internal(CONFIG_CSI_TARGET_IP, CONFIG_TARGET_PORT)

stream_sender_init_with(ip, port)
└── sender_init_internal(ip, port)

stream_sender_send(data, len)
├── esp_timer_get_time()          [esp_timer.h]
├── sendto()                       [lwip/sockets.h]
└── ESP_LOGW/ESP_LOGI              [esp_log.h]

stream_sender_deinit()
└── close()                        [lwip/sockets.h]
```

### 4.2 配置依赖（sdkconfig.h）
| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `CONFIG_CSI_TARGET_IP` | 聚合器 IP 地址 | "192.168.1.100" |
| `CONFIG_CSI_TARGET_PORT` | 聚合器 UDP 端口 | 8080 |

## 5. 依赖与外部交互

### 5.1 头文件依赖
```c
#include "stream_sender.h"        // 自身头文件
#include <string.h>               // memset
#include "esp_log.h"              // ESP_LOG*
#include "esp_timer.h"            // esp_timer_get_time()
#include "lwip/sockets.h"         // socket, sendto, close
#include "lwip/netdb.h"           // inet_pton
#include "sdkconfig.h"            // Kconfig 配置
```

### 5.2 调用方（上游）
| 调用方文件 | 调用函数 | 场景 |
|------------|----------|------|
| `main.c` | `stream_sender_init()` | 系统启动时初始化 |
| `main.c` | `stream_sender_init_with()` | 使用 NVS 配置初始化 |
| `edge_processing.c` | `stream_sender_send()` | 发送 vitals 数据包 |
| `wasm_runtime.c` | `stream_sender_send()` | 发送 WASM 模块输出事件 |

### 5.3 被调用方（下游）
| 被调用接口 | 所属库 | 用途 |
|------------|--------|------|
| `socket()` | lwIP | 创建 UDP socket |
| `sendto()` | lwIP | 发送数据报 |
| `close()` | lwIP | 关闭 socket |
| `inet_pton()` | lwIP | IP 地址字符串转二进制 |
| `esp_timer_get_time()` | ESP-IDF | 获取微秒时间戳 |
| `ESP_LOGI/W/E()` | ESP-IDF | 日志输出 |

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：ENOMEM 级联崩溃
- **描述**：高频发送场景下 lwIP pbuf 耗尽
- **缓解**：已实现 100ms 退避机制
- **残余风险**：如果聚合器长期不可用，会持续丢弃数据

#### 风险 2：Socket 资源泄漏
- **描述**：`sender_init_internal` 失败时正确关闭 socket，但重复初始化可能导致资源泄漏
- **现状**：每次初始化前会关闭旧 socket（通过 `stream_sender_deinit` 逻辑）

#### 风险 3：无连接状态感知
- **描述**：UDP 是无连接协议，无法感知聚合器是否在线
- **影响**：数据可能发送到不可达的主机而无反馈

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| `s_sock < 0`（未初始化） | 直接返回 -1 |
| `data == NULL` 或 `len == 0` | 由调用方保证，本模块不检查 |
| IP 地址格式错误 | `inet_pton` 失败，返回 -1 |
| 网络接口未就绪 | `sendto` 可能失败，触发 ENOMEM 退避 |

### 6.3 改进建议

#### 建议 1：添加发送队列
- **问题**：当前实现是同步发送，可能阻塞 DSP 任务
- **方案**：添加小型 SPSC 发送队列，由独立任务消费
- **优先级**：中

#### 建议 2：添加聚合器心跳检测
- **问题**：无法感知聚合器是否在线
- **方案**：添加可选的 ICMP ping 或应用层心跳
- **优先级**：低

#### 建议 3：动态退避策略
- **问题**：固定 100ms 退避可能不够灵活
- **方案**：实现指数退避（100ms → 200ms → 400ms... 最大 5s）
- **优先级**：低

#### 建议 4：发送统计接口
- **问题**：无法查询发送成功率、丢包率等指标
- **方案**：添加 `stream_sender_get_stats()` 接口
- **优先级**：中

### 6.4 测试建议
1. **压力测试**：以 100Hz 频率发送大数据包，验证 ENOMEM 退避机制
2. **网络恢复测试**：模拟聚合器离线后恢复，验证数据流自动恢复
3. **边界测试**：测试最大 MTU 数据包（~1472 bytes）的发送
