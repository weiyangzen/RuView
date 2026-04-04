# stream_sender.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`stream_sender.c` 是 ESP32 CSI 节点的 **UDP 流发送器**，负责将序列化的 CSI 帧（ADR-018 格式）通过 UDP 协议发送到聚合器（Aggregator）。它是整个感知系统的数据出口，承担着将边缘采集的 CSI 数据实时传输到后端的关键职责。

### 1.2 运行环境
- **硬件平台**: ESP32-S3（支持 WiFi CSI 采集）
- **操作系统**: FreeRTOS（ESP-IDF 框架）
- **网络协议**: UDP/IP（基于 lwIP 协议栈）
- **核心绑定**: 无特定核心绑定，由调用者上下文决定

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────┐
│                    ESP32 CSI Node                           │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │ CSI Collector│───▶│ Edge Process │───▶│Stream Sender │──┼──▶ UDP
│  │  (Core 0)    │    │  (Core 1)    │    │              │  │    to
│  └──────────────┘    └──────────────┘    └──────────────┘  │  Aggregator
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 | 实现方式 |
|------|------|----------|
| UDP Socket 管理 | 建立与聚合器的网络连接 | `socket()` + `inet_pton()` |
| 数据发送 | 将 CSI 帧发送到指定目标 | `sendto()` 非阻塞发送 |
| ENOMEM 退避 | 防止 lwIP pbuf 池耗尽导致崩溃 | 动态退避机制（100ms 冷却） |
| 运行时配置 | 支持 NVS 动态配置目标地址 | `stream_sender_init_with()` |

### 2.2 关键设计决策

#### 2.2.1 UDP 而非 TCP
- **原因**: CSI 数据是高频（~20Hz）、实时的流数据，丢失个别帧不影响整体感知
- **优势**: 无连接开销、无重传延迟、更低的内存占用
- **权衡**: 不保证可靠性，但满足实时性要求

#### 2.2.2 ENOMEM 退避机制
```c
// 当 sendto 返回 ENOMEM (errno 12) 时，触发退避
static int64_t s_backoff_until_us = 0;
#define ENOMEM_COOLDOWN_MS  100  // 抑制发送 100ms
```
- **问题背景**: 高频 CSI 回调可能耗尽 lwIP 的 pbuf 池，导致 Guru Meditation 崩溃
- **解决方案**: 检测到 ENOMEM 后，暂停发送 100ms，让 lwIP 回收缓冲区
- **监控**: 每 50 个被抑制的发送记录一次警告日志

---

## 3. 具体技术实现

### 3.1 数据结构

```c
// 模块级静态状态
static int s_sock = -1;                    // UDP socket 句柄
static struct sockaddr_in s_dest_addr;     // 目标地址（聚合器）
static int64_t s_backoff_until_us = 0;     // ENOMEM 退避截止时间
static uint32_t s_enomem_suppressed = 0;   // 被抑制的发送计数
```

### 3.2 关键流程

#### 3.2.1 初始化流程
```
stream_sender_init()
    └── sender_init_internal(CONFIG_CSI_TARGET_IP, CONFIG_CSI_TARGET_PORT)
            ├── socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP)  // 创建 UDP socket
            ├── inet_pton()  // 解析目标 IP
            └── ESP_LOGI()   // 记录初始化信息
```

#### 3.2.2 发送流程
```
stream_sender_send(data, len)
    ├── 检查 socket 有效性 (s_sock >= 0)
    ├── ENOMEM 退避检查
    │       ├── 获取当前时间 esp_timer_get_time()
    │       ├── 如果处于退避期: 增加抑制计数并返回 -1
    │       └── 如果退避过期: 记录日志并恢复发送
    ├── sendto() 发送数据
    │       └── 如果返回 ENOMEM: 设置退避定时器
    └── 返回发送字节数或错误码
```

### 3.3 配置集成

#### 3.3.1 Kconfig 配置项
```c
// sdkconfig 中的配置
CONFIG_CSI_TARGET_IP="192.168.1.20"      // 默认聚合器 IP
CONFIG_CSI_TARGET_PORT=8080               // 默认 UDP 端口
```

#### 3.3.2 NVS 运行时配置
通过 `stream_sender_init_with(ip, port)` 支持从 NVS 加载配置：
```c
// main.c 中的使用示例
stream_sender_init_with(g_nvs_config.target_ip, g_nvs_config.target_port);
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用关系

```
stream_sender.c
├── stream_sender_init() ──────┐
├── stream_sender_init_with() ─┼──▶ sender_init_internal()
├── stream_sender_send() ──────┤
└── stream_sender_deinit() ────┘
```

### 4.2 外部调用方

| 调用方文件 | 调用函数 | 用途 |
|------------|----------|------|
| `main.c` | `stream_sender_init_with()` | 系统初始化时建立 UDP 连接 |
| `edge_processing.c` | `stream_sender_send()` | 发送生命体征数据包 |
| `wasm_runtime.c` | `stream_sender_send()` | 发送 WASM 模块输出事件 |

### 4.3 关键代码片段

#### 4.3.1 ENOMEM 退避逻辑
```c
// 行 75-90: 发送前的退避检查
if (s_backoff_until_us > 0) {
    int64_t now = esp_timer_get_time();
    if (now < s_backoff_until_us) {
        s_enomem_suppressed++;
        if ((s_enomem_suppressed % ENOMEM_LOG_INTERVAL) == 1) {
            ESP_LOGW(TAG, "sendto suppressed (ENOMEM backoff, %lu dropped)",
                     (unsigned long)s_enomem_suppressed);
        }
        return -1;
    }
    // 退避过期，恢复发送
    ESP_LOGI(TAG, "ENOMEM backoff expired, resuming sends (%lu were suppressed)",
             (unsigned long)s_enomem_suppressed);
    s_backoff_until_us = 0;
    s_enomem_suppressed = 0;
}
```

#### 4.3.2 Socket 创建与配置
```c
// 行 35-54: 内部初始化
static int sender_init_internal(const char *ip, uint16_t port)
{
    s_sock = socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP);
    if (s_sock < 0) {
        ESP_LOGE(TAG, "Failed to create socket: errno %d", errno);
        return -1;
    }

    memset(&s_dest_addr, 0, sizeof(s_dest_addr));
    s_dest_addr.sin_family = AF_INET;
    s_dest_addr.sin_port = htons(port);

    if (inet_pton(AF_INET, ip, &s_dest_addr.sin_addr) <= 0) {
        ESP_LOGE(TAG, "Invalid target IP: %s", ip);
        close(s_sock);
        s_sock = -1;
        return -1;
    }
    // ...
}
```

---

## 5. 依赖与外部交互

### 5.1 头文件依赖

| 头文件 | 来源 | 用途 |
|--------|------|------|
| `stream_sender.h` | 本地 | 函数声明 |
| `esp_log.h` | ESP-IDF | 日志输出 (ESP_LOGI/ESP_LOGW/ESP_LOGE) |
| `esp_timer.h` | ESP-IDF | 高精度时间戳 (esp_timer_get_time) |
| `lwip/sockets.h` | lwIP | BSD socket API |
| `lwip/netdb.h` | lwIP | 网络数据库函数 |
| `sdkconfig.h` | 构建系统 | Kconfig 配置访问 |

### 5.2 外部模块交互

```
┌──────────────────────────────────────────────────────────────┐
│                      外部交互图                               │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────┐         ┌──────────────────────────┐   │
│  │   main.c        │────────▶│  stream_sender_init()    │   │
│  │  (系统初始化)    │         │  stream_sender_init_with()│   │
│  └─────────────────┘         └──────────────────────────┘   │
│                                         │                    │
│                                         ▼                    │
│                              ┌──────────────────────────┐   │
│                              │    lwIP Socket API       │   │
│                              │  - socket()              │   │
│                              │  - sendto()              │   │
│                              │  - close()               │   │
│                              └──────────────────────────┘   │
│                                         │                    │
│                                         ▼                    │
│                              ┌──────────────────────────┐   │
│                              │    网络层 (WiFi STA)      │   │
│                              │  - UDP 数据包发送         │   │
│                              └──────────────────────────┘   │
│                                         │                    │
│                                         ▼                    │
│                              ┌──────────────────────────┐   │
│                              │    聚合器 (Aggregator)    │   │
│                              │  - 接收 CSI 数据          │   │
│                              │  - 实时处理与可视化        │   │
│                              └──────────────────────────┘   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 5.3 协议格式

发送的数据遵循 **ADR-018 二进制帧格式**：
```
[Header: 20 bytes] [Payload: variable]

Header:
  - magic:        0xC5110001 (4 bytes)
  - node_id:      1 byte
  - frame_seq:    4 bytes
  - timestamp_us: 8 bytes
  - payload_len:  2 bytes
  - rssi:         1 byte
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| ENOMEM 崩溃 | 高 | lwIP pbuf 池耗尽导致 Guru Meditation | 已实现 100ms 退避机制 |
| 网络分区 | 中 | WiFi 断开导致数据丢失 | 调用方需处理发送失败 |
| 内存泄漏 | 低 | socket 未正确关闭 | `stream_sender_deinit()` 中关闭 |

### 6.2 边界条件

1. **最大数据包大小**: 受限于 MTU（通常 1500 字节），CSI 帧大小约 500-1000 字节
2. **发送频率**: 约 20Hz（CSI 采集频率），退避期间可能降至 10Hz
3. **并发安全**: 单线程使用，无显式锁，依赖 FreeRTOS 任务调度

### 6.3 改进建议

#### 6.3.1 短期优化
1. **可配置退避参数**: 将 `ENOMEM_COOLDOWN_MS` 和 `ENOMEM_LOG_INTERVAL` 移至 Kconfig
2. **发送统计**: 添加成功/失败计数器，支持运行时诊断
3. **批量发送**: 考虑将多个小帧合并发送，减少系统调用开销

#### 6.3.2 长期优化
1. **QoS 机制**: 实现简单的优先级队列，确保关键事件优先发送
2. **断线缓存**: 在 WiFi 断开时缓存最近 N 帧，恢复后重传
3. **压缩传输**: 集成 ADR-069 的 delta 压缩，减少带宽占用

### 6.4 调试技巧

```c
// 启用详细日志（在 sdkconfig 中设置）
CONFIG_LOG_DEFAULT_LEVEL_DEBUG=y

// 监控 ENOMEM 退避
// 日志关键词: "sendto suppressed", "ENOMEM backoff expired"

// 检查 socket 状态
// 使用 esp_netif 和 lwip 统计接口
```

---

## 7. 版本历史与变更

| 版本 | 日期 | 变更 | 作者 |
|------|------|------|------|
| 1.0 | - | 初始实现 | - |
| 1.1 | - | 添加 ENOMEM 退避机制 | - |
| 1.2 | - | 添加 `stream_sender_init_with()` 支持 NVS 配置 | - |

---

## 8. 相关文档

- **ADR-018**: CSI 帧序列化格式规范
- **ADR-039**: 边缘智能处理流水线
- **ESP-IDF 文档**: [lwIP 协议栈](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/network/lwip.html)
