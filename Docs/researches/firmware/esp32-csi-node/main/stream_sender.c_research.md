# stream_sender.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`stream_sender.c` 是 ESP32 CSI 节点的 **UDP 流发送器**，负责将序列化的 CSI 帧数据通过 UDP 协议发送到聚合器（Aggregator）。它是 ADR-018 协议实现的关键组件，构成了边缘到云端的数据传输通道。

### 1.2 架构位置
```
┌─────────────────────────────────────────────────────────────┐
│                    ESP32 CSI Node                           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐ │
│  │ CSI采集层   │───▶│ 序列化层    │───▶│ stream_sender.c │ │
│  │ (CSI回调)   │    │ (ADR-018)   │    │   UDP发送器     │ │
│  └─────────────┘    └─────────────┘    └────────┬────────┘ │
│                                                  │          │
└──────────────────────────────────────────────────┼──────────┘
                                                   │
                                                   ▼
                                          ┌─────────────────┐
                                          │   Aggregator    │
                                          │ (UDP 目标服务器) │
                                          └─────────────────┘
```

### 1.3 核心职责
- **UDP Socket 管理**：创建/维护 UDP 套接字，管理目标地址配置
- **数据发送**：将序列化后的 CSI 帧发送到配置的聚合器
- **内存压力处理**：实现 ENOMEM 退避机制，防止 lwIP pbuf 池耗尽导致崩溃
- **运行时配置支持**：支持从 NVS 加载的目标 IP/端口进行动态初始化

---

## 2. 功能点目的

### 2.1 UDP 流发送
| 功能 | 目的 | 实现方式 |
|------|------|----------|
| 初始化发送器 | 建立到聚合器的通信通道 | `socket()` + `inet_pton()` |
| 发送数据 | 传输 CSI 帧到服务器 | `sendto()` 非阻塞发送 |
| 资源释放 | 优雅关闭连接 | `close()` 释放套接字 |

### 2.2 ENOMEM 退避机制（关键稳定性功能）
**问题背景**：
- 快速 CSI 回调可能在 lwIP 回收数据包缓冲区之前耗尽 pbuf 池
- 无保护的情况下会导致连续失败的 `sendto` 调用，最终引发 Guru Meditation 崩溃

**解决方案**：
- 当 `sendto` 返回 ENOMEM (errno 12) 时，启动 100ms 的冷却期
- 冷却期间抑制所有发送尝试，让 lwIP 回收缓冲区
- 每 50 次抑制记录一次警告日志，避免日志泛滥

---

## 3. 具体技术实现

### 3.1 关键数据结构

```c
// 模块级静态状态
static int s_sock = -1;                    // UDP 套接字描述符
static struct sockaddr_in s_dest_addr;     // 目标地址结构
static int64_t s_backoff_until_us = 0;     // ENOMEM 退避截止时间戳
static uint32_t s_enomem_suppressed = 0;   // 被抑制的发送计数器
```

### 3.2 核心常量定义

| 常量 | 值 | 说明 |
|------|-----|------|
| `ENOMEM_COOLDOWN_MS` | 100 | ENOMEM 冷却期（毫秒） |
| `ENOMEM_LOG_INTERVAL` | 50 | 日志记录间隔（每 N 次抑制记录一次） |

### 3.3 关键流程

#### 3.3.1 初始化流程
```c
sender_init_internal(ip, port)
    ├── socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP)  // 创建 UDP 套接字
    ├── 配置 sockaddr_in 结构
    │   ├── sin_family = AF_INET
    │   ├── sin_port = htons(port)
    │   └── inet_pton(AF_INET, ip, &sin_addr)     // IP 字符串转二进制
    └── 返回 0 (成功) 或 -1 (失败)
```

#### 3.3.2 发送流程（含 ENOMEM 处理）
```c
stream_sender_send(data, len)
    ├── 检查套接字有效性 (s_sock >= 0)
    ├── ENOMEM 退避检查
    │   ├── 如果处于退避期且未过期：增加抑制计数，返回 -1
    │   └── 如果退避期已过：记录恢复日志，重置计数器
    ├── sendto() 发送数据
    │   ├── 成功：返回发送字节数
    │   └── 失败 ENOMEM：设置退避截止时间，记录警告
    └── 失败其他错误：记录警告，返回 -1
```

#### 3.3.3 退避状态机
```
状态: 正常发送
    │
    ▼ sendto() 返回 ENOMEM
状态: 退避中 (s_backoff_until_us = now + 100ms)
    │
    ├── 退避期内调用 send() ──▶ 抑制发送，计数器++
    │
    └── 退避期过期 ──▶ 恢复正常，记录统计信息
```

### 3.4 API 接口

| 函数 | 参数 | 返回值 | 说明 |
|------|------|--------|------|
| `stream_sender_init()` | 无 | int (0/-1) | 使用 Kconfig 默认值初始化 |
| `stream_sender_init_with(ip, port)` | IP 字符串, 端口 | int (0/-1) | 使用显式参数初始化（NVS 运行时配置） |
| `stream_sender_send(data, len)` | 数据指针, 长度 | int (字节数/-1) | 发送数据，受 ENOMEM 退避保护 |
| `stream_sender_deinit()` | 无 | void | 关闭套接字，释放资源 |

---

## 4. 关键代码路径与文件引用

### 4.1 本文件关键代码段

**行 33-54: 内部初始化函数**
```c
static int sender_init_internal(const char *ip, uint16_t port)
```
- 创建 UDP 套接字
- 配置目标地址
- IP 地址验证

**行 66-107: 发送函数（核心逻辑）**
```c
int stream_sender_send(const uint8_t *data, size_t len)
```
- ENOMEM 退避检查（行 75-90）
- sendto 调用与错误处理（行 92-104）

**行 28-31: ENOMEM 退避状态变量**
```c
static int64_t s_backoff_until_us = 0;
#define ENOMEM_COOLDOWN_MS  100
#define ENOMEM_LOG_INTERVAL 50
static uint32_t s_enomem_suppressed = 0;
```

### 4.2 调用方（上游）

| 文件 | 调用点 | 用途 |
|------|--------|------|
| `main.c` | 行 153 | 初始化 UDP 发送器（使用 NVS 配置） |
| `edge_processing.c` | 推测 | 发送生命体征数据包 |
| `wasm_runtime.c` | 行 394 | 发送 WASM 模块输出事件 |

### 4.3 被调用方（下游）

| 库/系统 | 函数 | 用途 |
|---------|------|------|
| lwIP | `socket()` | 创建 UDP 套接字 |
| lwIP | `sendto()` | 发送 UDP 数据包 |
| lwIP | `close()` | 关闭套接字 |
| libc | `inet_pton()` | IP 地址转换 |
| ESP-IDF | `esp_timer_get_time()` | 获取微秒时间戳 |

---

## 5. 依赖与外部交互

### 5.1 头文件依赖
```c
#include "stream_sender.h"        // 自身头文件
#include <string.h>               // memcpy, memset
#include "esp_log.h"              // ESP_LOG 宏
#include "esp_timer.h"            // esp_timer_get_time()
#include "lwip/sockets.h"         // socket API
#include "lwip/netdb.h"           // 网络数据库（备用）
#include "sdkconfig.h"            // Kconfig 配置 (CONFIG_CSI_TARGET_*) 
```

### 5.2 Kconfig 配置依赖
| 配置项 | 用途 | 默认值 |
|--------|------|--------|
| `CONFIG_CSI_TARGET_IP` | 默认目标 IP 地址 | "192.168.1.20" |
| `CONFIG_CSI_TARGET_PORT` | 默认目标端口 | 8080 |

### 5.3 与 NVS 配置的集成
通过 `stream_sender_init_with()` 支持运行时配置：
```c
// main.c 行 153
stream_sender_init_with(g_nvs_config.target_ip, g_nvs_config.target_port);
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| ENOMEM 级联崩溃 | 高（已缓解） | 快速 CSI 回调可能耗尽 lwIP pbuf 池，退避机制已实施 |
| UDP 丢包 | 中 | UDP 无保证送达，应用层需处理丢包 |
| 目标不可达 | 低 | 发送失败仅记录日志，不阻塞处理流程 |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| 未初始化调用 send() | 返回 -1，静默失败 |
| 空数据或零长度 | 正常发送（可能发送空包） |
| IP 格式无效 | 初始化失败，返回 -1 |
| 端口为 0 | 依赖系统行为，可能失败 |
| 连续 ENOMEM | 100ms 冷却期，最多丢失约 2000 帧（20Hz CSI） |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **添加发送统计接口**
   ```c
   void stream_sender_get_stats(uint32_t *sent, uint32_t *dropped, uint32_t *enomem_backoffs);
   ```

2. **支持动态目标切换**
   - 当前初始化后无法更改目标地址
   - 建议添加 `stream_sender_reconfigure()` 接口

3. **批量发送优化**
   - 当前每帧单独发送，可考虑小批量聚合减少系统调用开销

#### 6.3.2 长期改进
1. **QoS 标记支持**
   - 为不同类型的数据（生命体征 vs 原始 CSI）设置不同的发送优先级

2. **拥塞控制增强**
   - 当前仅处理 ENOMEM，可扩展为更全面的速率自适应机制

3. **连接健康检查**
   - 添加心跳机制检测聚合器可达性

### 6.4 调试与监控

| 日志级别 | 触发条件 | 信息内容 |
|----------|----------|----------|
| INFO | 初始化成功 | "UDP sender initialized: IP:PORT" |
| INFO | 退避期结束 | "ENOMEM backoff expired, resuming sends (N were suppressed)" |
| WARNING | 进入退避期 | "sendto ENOMEM — backing off for 100 ms" |
| WARNING | 抑制发送 | "sendto suppressed (ENOMEM backoff, N dropped)" |
| ERROR | 初始化失败 | "Failed to create socket: errno N" / "Invalid target IP" |

---

## 7. 版本历史与变更

| 版本 | 日期 | 变更内容 |
|------|------|----------|
| 初始 | - | 基础 UDP 发送功能 |
| 增强 | - | 添加 ENOMEM 退避机制，解决 pbuf 池耗尽导致的崩溃问题 |
| 增强 | - | 添加 `stream_sender_init_with()` 支持运行时配置 |

---

## 8. 相关文档与参考

- **ADR-018**: CSI 帧序列化与传输协议规范
- **sdkconfig**: Kconfig 配置说明
- **ESP-IDF lwIP 文档**: 关于 pbuf 池配置的说明
