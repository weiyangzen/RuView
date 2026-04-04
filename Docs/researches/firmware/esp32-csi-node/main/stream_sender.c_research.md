# stream_sender.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`stream_sender.c` 是 ESP32 CSI 节点的 UDP 数据流发送模块，负责将序列化的 CSI 帧通过 UDP 协议发送到聚合器（Aggregator）。该模块实现了 ADR-018 帧格式的网络传输层。

### 1.2 运行环境
- **硬件平台**: ESP32-S3
- **网络栈**: lwIP (Lightweight IP)
- **运行上下文**: 主要在 Core 0 (WiFi 任务上下文) 调用，也可在 DSP Core 1 的 WASM 输出路径中调用
- **依赖配置**: `CONFIG_CSI_TARGET_IP`, `CONFIG_CSI_TARGET_PORT`

### 1.3 核心职责
1. UDP Socket 生命周期管理（创建、配置、关闭）
2. CSI 帧数据的发送（非阻塞）
3. **关键可靠性机制**: ENOMEM 退避策略 - 防止 lwIP pbuf 池耗尽导致的 Guru Meditation 崩溃

---

## 2. 功能点目的

### 2.1 UDP 发送器初始化
| 函数 | 用途 |
|------|------|
| `stream_sender_init()` | 使用 Kconfig 配置的 IP/端口初始化 |
| `stream_sender_init_with()` | 运行时从 NVS 加载配置后初始化 |

### 2.2 数据发送
- `stream_sender_send()`: 核心发送函数，包含完整的 ENOMEM 退避逻辑

### 2.3 资源释放
- `stream_sender_deinit()`: 关闭 socket，释放资源

### 2.4 ENOMEM 退避机制（关键设计）
**问题背景**: 在高帧率 CSI 回调场景下，快速连续调用 `sendto()` 可能耗尽 lwIP 的 pbuf 包缓冲区，导致返回 ENOMEM (errno 12)。如果不处理，持续的重试会导致系统崩溃（Guru Meditation）。

**解决方案**:
```c
#define ENOMEM_COOLDOWN_MS  100   // 退避冷却期 100ms
#define ENOMEM_LOG_INTERVAL 50    // 每 50 次抑制记录一次日志
```

**状态机**:
1. 正常发送 → 成功，继续
2. 遇到 ENOMEM → 启动退避计时器，记录日志
3. 退避期间 → 抑制所有发送请求，计数丢弃的包
4. 退避结束 → 恢复发送，输出统计信息

---

## 3. 具体技术实现

### 3.1 关键数据结构

```c
static int s_sock = -1;                    // UDP socket 描述符
static struct sockaddr_in s_dest_addr;     // 目标地址（聚合器）
static int64_t s_backoff_until_us = 0;     // 退避结束时间戳
static uint32_t s_enomem_suppressed = 0;   // 被抑制的包计数
```

### 3.2 核心流程

#### 初始化流程 (`sender_init_internal`)
```
socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP)
    ↓
inet_pton() 转换 IP 地址
    ↓
存储目标地址到 s_dest_addr
    ↓
返回 0 (成功) 或 -1 (失败)
```

#### 发送流程 (`stream_sender_send`)
```
检查 socket 有效性
    ↓
检查退避状态
    ├── 在退避期内 → 增加抑制计数，返回 -1
    └── 退避期结束 → 重置状态，继续
    ↓
sendto() 发送数据
    ↓
处理返回值
    ├── 成功 → 返回发送字节数
    └── ENOMEM → 启动退避，返回 -1
    └── 其他错误 → 记录日志，返回 -1
```

### 3.3 协议与格式

**传输协议**: UDP (用户数据报协议)
- **优点**: 低延迟、无连接、开销小
- **缺点**: 不可靠、无序、可能丢包

**目标地址配置**:
- IP: `CONFIG_CSI_TARGET_IP` (默认从 Kconfig 或 NVS 加载)
- Port: `CONFIG_CSI_TARGET_PORT`

**发送的数据格式**: 
由调用方决定，通常是以下之一：
- ADR-018 CSI 帧 (来自 `csi_collector.c`)
- 32字节 Vitals 包 (来自 `edge_processing.c`)
- WASM 输出包 (来自 `wasm_runtime.c`)

### 3.4 关键代码路径

**文件**: `firmware/esp32-csi-node/main/stream_sender.c`

| 行号范围 | 功能描述 |
|---------|---------|
| 28-31 | ENOMEM 退避状态变量定义 |
| 33-54 | 内部初始化函数 |
| 66-107 | 发送函数（含退避逻辑）|
| 75-90 | 退避状态检查与恢复 |
| 92-106 | sendto 调用与错误处理 |
| 109-116 | 资源释放函数 |

---

## 4. 关键代码路径与文件引用

### 4.1 调用关系图

```
stream_sender.c
    ↑
    ├── main.c:153 (初始化)
    │   └── stream_sender_init_with(g_nvs_config.target_ip, g_nvs_config.target_port)
    │
    ├── edge_processing.c:636 (Vitals 包发送)
    │   └── stream_sender_send((const uint8_t *)&pkt, sizeof(pkt))
    │
    ├── edge_processing.c:450 (压缩帧发送)
    │   └── stream_sender_send(pkt, pkt_size)
    │
    ├── edge_processing.c:701 (特征向量发送)
    │   └── stream_sender_send((const uint8_t *)&pkt, sizeof(pkt))
    │
    └── wasm_runtime.c:394 (WASM 输出事件发送)
        └── stream_sender_send((const uint8_t *)&pkt, pkt_size)
```

### 4.2 配置依赖

**Kconfig 选项** (通过 `sdkconfig.h` 引入):
- `CONFIG_CSI_TARGET_IP`: 目标 IP 地址字符串
- `CONFIG_CSI_TARGET_PORT`: 目标端口 (默认 5005)

**NVS 配置** (运行时覆盖):
- `target_ip`: 从 NVS 加载的 IP
- `target_port`: 从 NVS 加载的端口

---

## 5. 依赖与外部交互

### 5.1 头文件依赖

```c
#include "stream_sender.h"          // 自身头文件
#include <string.h>                  // memset
#include "esp_log.h"                 // ESP_LOGx 宏
#include "esp_timer.h"               // esp_timer_get_time()
#include "lwip/sockets.h"            // socket API
#include "lwip/netdb.h"              // inet_pton
#include "sdkconfig.h"               // Kconfig 配置
```

### 5.2 ESP-IDF 组件依赖

| 组件 | 用途 |
|------|------|
| lwIP | UDP socket 实现、pbuf 内存管理 |
| esp_timer | 高精度时间戳（微秒级） |
| esp_log | 日志输出 |

### 5.3 外部模块调用

**被调用方**:
- `stream_sender_send()` 被以下模块调用：
  - `edge_processing.c`: 发送 Vitals 包、压缩帧、特征向量
  - `wasm_runtime.c`: 发送 WASM 模块输出事件

### 5.4 线程安全

**注意**: 该模块 **非线程安全**
- Socket 操作没有互斥锁保护
- 静态变量 `s_sock`, `s_dest_addr` 是全局状态
- 调用者需确保不会在多线程中并发调用（当前设计为单线程调用）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 |
|------|---------|------|
| lwIP pbuf 耗尽 | 高 | 高帧率下可能导致 ENOMEM，已用退避机制缓解 |
| 无连接状态检测 | 中 | UDP 无连接，无法感知对端是否可达 |
| 非线程安全 | 低 | 当前调用模式是单线程，但需警惕未来改动 |
| 无发送确认 | 低 | 丢包无法感知，需应用层处理 |

### 6.2 边界条件

1. **最大数据包大小**: 受限于 lwIP 配置和 MTU (通常 1500 字节)
2. **退避期间**: 所有发送请求被丢弃，可能导致数据丢失
3. **Socket 未初始化**: 返回 -1，调用者需处理
4. **IP 地址无效**: 初始化失败，返回 -1

### 6.3 改进建议

#### 短期改进
1. **添加发送统计接口**
   ```c
   void stream_sender_get_stats(uint32_t *sent, uint32_t *dropped, uint32_t *enomem);
   ```

2. **可配置退避参数**
   - 将 `ENOMEM_COOLDOWN_MS` 和 `ENOMEM_LOG_INTERVAL` 改为 Kconfig 选项

3. **批量发送优化**
   - 考虑添加小数据包合并机制，减少系统调用次数

#### 中期改进
1. **添加 QoS 标记**
   - 对不同类型的数据（Vitals vs CSI 帧）设置不同的发送优先级

2. **连接健康检查**
   - 添加周期性心跳或 ICMP ping 检测网络连通性

3. **多目标支持**
   - 支持同时向多个聚合器发送（主备或广播模式）

#### 长期架构改进
1. **可靠传输层**
   - 考虑在应用层实现简单的重传/确认机制（针对关键 Vitals 数据）

2. **动态速率控制**
   - 根据网络状况自动调整 CSI 帧发送频率

3. **零拷贝优化**
   - 探索 lwIP 的零拷贝 API 减少内存复制

### 6.4 测试建议

1. **压力测试**: 模拟 100Hz+ 帧率，验证 ENOMEM 退避机制
2. **网络中断测试**: 断开网络连接，观察行为是否符合预期
3. **内存压力测试**: 在系统内存紧张时验证稳定性
4. **长时间运行测试**: 验证无内存泄漏和状态漂移
