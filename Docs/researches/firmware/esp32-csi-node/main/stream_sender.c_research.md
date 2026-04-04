# stream_sender.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`stream_sender.c` 是 ESP32 CSI 节点固件中的 **UDP 流发送器**，负责将序列化的 CSI 帧数据通过 UDP 协议发送到聚合器（Aggregator）。它是 ADR-018 架构中的关键网络传输组件，位于 CSI 数据流的末端。

### 1.2 架构位置
```
CSI 采集 (Core 0) → Edge 处理 (Core 1) → 序列化 → [stream_sender] → UDP → 聚合器
                                        ↑
                                   WASM 运行时输出
```

### 1.3 核心职责
1. **UDP Socket 管理**：创建/销毁 UDP socket，维护目标地址
2. **可靠发送**：处理发送失败，特别是 ENOMEM 内存不足场景
3. **背压控制**：实现指数退避机制防止 lwIP pbuf 池耗尽
4. **多场景初始化**：支持编译时配置和运行时 NVS 配置

---

## 2. 功能点目的

### 2.1 UDP Socket 初始化
| 函数 | 用途 |
|------|------|
| `stream_sender_init()` | 使用 sdkconfig 中的 `CONFIG_CSI_TARGET_IP/PORT` 初始化 |
| `stream_sender_init_with(ip, port)` | 运行时从 NVS 加载配置后初始化 |

### 2.2 数据发送
- **函数**: `stream_sender_send(data, len)`
- **返回值**: 成功返回发送字节数，失败返回 -1
- **ADR-018 帧格式**: 通过 `stream_sender_send()` 发送的数据应遵循 ADR-018 二进制协议

### 2.3 ENOMEM 背压机制
**问题背景**：
- 快速 CSI 回调可能耗尽 lwIP 的 pbuf 池
- 导致 Guru Meditation 崩溃

**解决方案**：
```c
#define ENOMEM_COOLDOWN_MS  100   // 背压冷却时间
#define ENOMEM_LOG_INTERVAL 50    // 每 N 次抑制记录一次日志
```

当 `sendto()` 返回 ENOMEM (errno 12) 时：
1. 启动 100ms 冷却期
2. 期间所有发送请求被抑制
3. 冷却结束后恢复发送
4. 记录被抑制的发送次数

---

## 3. 具体技术实现

### 3.1 关键数据结构

```c
static int s_sock = -1;                    // UDP socket 文件描述符
static struct sockaddr_in s_dest_addr;     // 目标地址结构
static int64_t s_backoff_until_us = 0;     // 背压恢复时间戳
static uint32_t s_enomem_suppressed = 0;   // 被抑制的计数器
```

### 3.2 初始化流程
```c
sender_init_internal(ip, port)
  ├── socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP)  // 创建 UDP socket
  ├── inet_pton(AF_INET, ip, &addr)             // 解析 IP 地址
  └── 返回 0 (成功) 或 -1 (失败)
```

### 3.3 发送流程
```c
stream_sender_send(data, len)
  ├── 检查 socket 有效性 (s_sock >= 0)
  ├── ENOMEM 背压检查
  │   ├── 如果在冷却期内 → 增加抑制计数，返回 -1
  │   └── 如果冷却期已过 → 重置计数器，继续发送
  ├── sendto() 发送数据
  │   ├── 成功 → 返回发送字节数
  │   └── 失败 ENOMEM → 启动背压，返回 -1
  └── 其他错误 → 记录日志，返回 -1
```

### 3.4 背压算法细节
```c
// 发送前检查
if (s_backoff_until_us > 0) {
    int64_t now = esp_timer_get_time();
    if (now < s_backoff_until_us) {
        // 仍在冷却期，抑制发送
        s_enomem_suppressed++;
        if ((s_enomem_suppressed % ENOMEM_LOG_INTERVAL) == 1) {
            ESP_LOGW(TAG, "sendto suppressed (ENOMEM backoff, %lu dropped)", ...);
        }
        return -1;
    }
    // 冷却期结束，恢复发送
    ESP_LOGI(TAG, "ENOMEM backoff expired, resuming sends (%lu were suppressed)", ...);
    s_backoff_until_us = 0;
    s_enomem_suppressed = 0;
}

// 发送失败处理
if (errno == ENOMEM) {
    s_backoff_until_us = esp_timer_get_time() + (int64_t)ENOMEM_COOLDOWN_MS * 1000;
    ESP_LOGW(TAG, "sendto ENOMEM — backing off for %d ms", ENOMEM_COOLDOWN_MS);
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用关系
```
stream_sender.c
├── sender_init_internal() [私有]
│   └── socket(), inet_pton(), close()
├── stream_sender_init()
│   └── sender_init_internal(CONFIG_CSI_TARGET_IP, CONFIG_CSI_TARGET_PORT)
├── stream_sender_init_with(ip, port)
│   └── sender_init_internal(ip, port)
├── stream_sender_send()
│   ├── esp_timer_get_time()
│   └── sendto()
└── stream_sender_deinit()
    └── close()
```

### 4.2 被调用方
| 调用者文件 | 调用函数 | 场景 |
|-----------|---------|------|
| `main.c` | `stream_sender_init_with()` | 启动时使用 NVS 配置初始化 |
| `main.c` | `stream_sender_init()` | 备选初始化路径 |
| `edge_processing.c` | `stream_sender_send()` | 发送生命体征数据包 |
| `wasm_runtime.c` | `stream_sender_send()` | 发送 WASM 模块输出事件 |

### 4.3 配置依赖
```c
// sdkconfig.h (通过 Kconfig 生成)
CONFIG_CSI_TARGET_IP="192.168.1.20"    // 默认目标 IP
CONFIG_CSI_TARGET_PORT=12345           // 默认目标端口
```

---

## 5. 依赖与外部交互

### 5.1 头文件依赖
```c
#include <string.h>          // 标准字符串操作
#include "esp_log.h"         // ESP-IDF 日志系统
#include "esp_timer.h"       // 高精度计时器 (背压时间戳)
#include "lwip/sockets.h"    // lwIP BSD socket API
#include "lwip/netdb.h"      // 网络数据库 (inet_pton)
#include "sdkconfig.h"       // 编译时配置
```

### 5.2 外部系统交互
| 系统 | 交互方式 | 用途 |
|------|---------|------|
| lwIP | socket API | UDP 数据包发送 |
| ESP-IDF Timer | `esp_timer_get_time()` | 微秒级时间戳 |
| 日志系统 | `ESP_LOGI/LOGW/LOGE` | 状态记录和调试 |

### 5.3 协议规范
- **传输层**: UDP (无连接，低延迟)
- **地址族**: AF_INET (IPv4)
- **端口**: 可配置，默认 12345
- **数据格式**: ADR-018 二进制帧格式

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: lwIP pbuf 池耗尽
- **症状**: `sendto()` 返回 ENOMEM，设备可能崩溃
- **缓解**: 已实现 100ms 背压机制
- **残余风险**: 持续高负载下仍可能丢帧

#### 风险 2: 网络不可达无感知
- **症状**: UDP 发送"成功"但数据未到达
- **影响**: 数据静默丢失，无重传机制
- **缓解**: 应用层需实现心跳/确认机制

#### 风险 3: 单点 Socket 故障
- **症状**: socket 创建失败或中途断开
- **影响**: 所有后续发送失败
- **缓解**: 需要外部监控和重启机制

### 6.2 边界条件

| 边界条件 | 行为 |
|---------|------|
| `s_sock < 0` (未初始化) | 直接返回 -1 |
| `data = NULL` 或 `len = 0` | 发送空包（由调用者保证有效性） |
| 目标 IP 不可达 | UDP 无连接特性，sendto 仍"成功" |
| 连续 ENOMEM | 每 100ms 冷却期，最多记录每 50 次抑制 |
| 快速连续调用 | 受背压机制限制，避免崩溃 |

### 6.3 改进建议

#### 建议 1: 添加发送统计
```c
typedef struct {
    uint32_t sent_bytes;
    uint32_t sent_packets;
    uint32_t dropped_packets;
    uint32_t enomem_events;
    uint32_t max_backoff_ms;
} stream_sender_stats_t;
```

#### 建议 2: 动态背压调整
根据 ENOMEM 频率动态调整冷却时间：
```c
// 指数退避
static uint32_t s_cooldown_ms = ENOMEM_COOLDOWN_MS;
if (errno == ENOMEM) {
    s_cooldown_ms = MIN(s_cooldown_ms * 2, MAX_COOLDOWN_MS);
} else {
    s_cooldown_ms = ENOMEM_COOLDOWN_MS;  // 恢复默认值
}
```

#### 建议 3: 批量发送优化
对于高频小数据包，考虑合并多个帧：
```c
// 伪代码
stream_sender_send_batch(frames[], n_frames)
```

#### 建议 4: 连接状态检测
添加简单的 ICMP Echo (ping) 机制检测网络可达性：
```c
bool stream_sender_is_reachable(void);
```

#### 建议 5: 多目标支持
支持主/备聚合器故障转移：
```c
int stream_sender_add_fallback(const char *ip, uint16_t port);
```

### 6.4 测试建议
1. **压力测试**: 模拟 1000Hz 发送频率，验证背压机制
2. **网络中断测试**: 断开网络后恢复，验证自动恢复
3. **内存压力测试**: 同时运行多个内存密集型任务
4. **长时间稳定性**: 7x24 小时连续运行测试
