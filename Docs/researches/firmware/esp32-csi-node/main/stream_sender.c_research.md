# stream_sender.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`stream_sender.c` 是 ESP32 CSI 节点固件中的 **UDP 流发送器**，负责将序列化的 CSI 帧通过 UDP 协议发送到聚合器（Aggregator）。它是 ADR-018 架构中的关键网络输出组件。

### 1.2 运行环境
- **硬件平台**: ESP32-S3 (支持 PSRAM 的变体)
- **操作系统**: FreeRTOS on ESP-IDF
- **网络栈**: lwIP (轻量级 IP 协议栈)
- **执行上下文**: 被 CSI 收集器、边缘处理模块和 WASM 运行时调用

### 1.3 核心职责
1. **UDP Socket 管理**: 创建、配置和维护 UDP 套接字
2. **数据发送**: 将 CSI 帧、生命体征包、WASM 输出等发送到配置的聚合器
3. **内存压力处理**: 实现 ENOMEM 退避机制，防止 lwIP pbuf 池耗尽导致系统崩溃
4. **配置适配**: 支持编译时配置和运行时 NVS 配置

---

## 2. 功能点目的

### 2.1 UDP 流发送
| 功能 | 目的 |
|------|------|
| `stream_sender_init()` | 使用 Kconfig 默认配置初始化发送器 |
| `stream_sender_init_with()` | 使用运行时 IP/端口配置（支持 NVS 动态配置） |
| `stream_sender_send()` | 发送数据包，包含 ENOMEM 退避保护 |
| `stream_sender_deinit()` | 清理资源，关闭套接字 |

### 2.2 ENOMEM 退避机制
**问题背景**: 在高速 CSI 回调场景下，如果 lwIP 的 pbuf 池耗尽，`sendto()` 会返回 ENOMEM (errno 12)。如果没有处理，连续的失败调用会导致 Guru Meditation 崩溃。

**解决方案**:
- 检测到 ENOMEM 后，进入 **100ms 冷却期**
- 冷却期内抑制所有发送操作
- 每 50 次抑制记录一次警告日志
- 冷却期结束后恢复发送并记录统计信息

---

## 3. 具体技术实现

### 3.1 关键数据结构

```c
static int s_sock = -1;                    // UDP 套接字描述符
static struct sockaddr_in s_dest_addr;     // 目标地址结构
static int64_t s_backoff_until_us = 0;     // ENOMEM 退避截止时间 (微秒)
static uint32_t s_enomem_suppressed = 0;   // 被抑制的发送计数
```

### 3.2 核心宏定义
```c
#define ENOMEM_COOLDOWN_MS   100   // 退避冷却期: 100 毫秒
#define ENOMEM_LOG_INTERVAL   50   // 日志记录间隔: 每 50 次抑制
```

### 3.3 关键流程

#### 3.3.1 初始化流程
```
sender_init_internal(ip, port)
├── socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP)  // 创建 UDP 套接字
├── 配置 sockaddr_in 结构
│   ├── sin_family = AF_INET
│   ├── sin_port = htons(port)
│   └── inet_pton(AF_INET, ip, &sin_addr)     // IP 字符串转网络字节序
└── 返回 0 (成功) 或 -1 (失败)
```

#### 3.3.2 发送流程 (含 ENOMEM 保护)
```
stream_sender_send(data, len)
├── 检查套接字有效性 (s_sock >= 0)
├── ENOMEM 退避检查
│   ├── 如果处于退避期
│   │   ├── 增加抑制计数
│   │   └── 返回 -1 (跳过发送)
│   └── 如果退避期已过
│       ├── 记录恢复日志
│       └── 重置退避状态
├── sendto() 发送数据
│   ├── 成功: 返回发送字节数
│   └── 失败 (ENOMEM):
│       ├── 设置退避截止时间: now + 100ms
│       └── 记录警告日志
└── 其他错误: 记录警告日志
```

### 3.4 配置依赖
```c
// 来自 sdkconfig.h (Kconfig 配置)
CONFIG_CSI_TARGET_IP     // 默认目标 IP 地址
CONFIG_CSI_TARGET_PORT   // 默认目标端口
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用关系
```
stream_sender.c
├── sender_init_internal() [内部函数]
│   └── 被 stream_sender_init() 和 stream_sender_init_with() 调用
├── stream_sender_init()
├── stream_sender_init_with()
├── stream_sender_send()
└── stream_sender_deinit()
```

### 4.2 外部调用方
| 调用方文件 | 调用函数 | 用途 |
|-----------|---------|------|
| `main.c` | `stream_sender_init_with()` | 应用启动时初始化，使用 NVS 配置 |
| `edge_processing.c` | `stream_sender_send()` | 发送生命体征包、压缩帧、特征向量 |
| `wasm_runtime.c` | `stream_sender_send()` | 发送 WASM 模块输出事件 |

### 4.3 关键代码片段

**ENOMEM 退避逻辑** (行 75-106):
```c
if (s_backoff_until_us > 0) {
    int64_t now = esp_timer_get_time();
    if (now < s_backoff_until_us) {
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
```

**发送失败处理** (行 94-104):
```c
if (sent < 0) {
    if (errno == ENOMEM) {
        s_backoff_until_us = esp_timer_get_time() + (int64_t)ENOMEM_COOLDOWN_MS * 1000;
        ESP_LOGW(TAG, "sendto ENOMEM — backing off for %d ms", ENOMEM_COOLDOWN_MS);
    } else {
        ESP_LOGW(TAG, "sendto failed: errno %d", errno);
    }
    return -1;
}
```

---

## 5. 依赖与外部交互

### 5.1 头文件依赖
| 头文件 | 用途 |
|--------|------|
| `stream_sender.h` | 自身头文件，函数声明 |
| `<string.h>` | `memset()` |
| `esp_log.h` | ESP-IDF 日志系统 |
| `esp_timer.h` | `esp_timer_get_time()` 高精度计时 |
| `lwip/sockets.h` | BSD Socket API |
| `lwip/netdb.h` | `inet_pton()` IP 地址转换 |
| `sdkconfig.h` | Kconfig 编译配置 |

### 5.2 ESP-IDF 组件依赖
- **lwIP**: UDP 协议栈实现
- **esp_timer**: 微秒级时间戳
- **esp_log**: 日志输出

### 5.3 配置交互
```
sdkconfig (Kconfig)
├── CONFIG_CSI_TARGET_IP      → stream_sender_init() 默认 IP
└── CONFIG_CSI_TARGET_PORT    → stream_sender_init() 默认端口

NVS (运行时)
├── target_ip                 → main.c 读取，传入 stream_sender_init_with()
└── target_port               → main.c 读取，传入 stream_sender_init_with()
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: ENOMEM 级联崩溃
- **描述**: 在高帧率 CSI 场景下，如果聚合器网络不可达或处理缓慢，pbuf 池会持续耗尽
- **缓解**: 已实现 100ms 退避机制，但可能导致数据丢失
- **建议**: 考虑实现更智能的速率限制或 QoS 降级

#### 风险 2: 无连接状态感知
- **描述**: UDP 是无连接协议，无法感知聚合器是否在线
- **影响**: 数据可能发送到"黑洞"，应用层无法感知
- **建议**: 考虑添加应用层心跳或 ACK 机制

#### 风险 3: 单目标限制
- **描述**: 当前实现只支持单一目标地址
- **影响**: 无法实现多播或冗余发送
- **建议**: 如需多目标支持，需要重构为数组或链表管理多个目标

### 6.2 边界条件

| 边界条件 | 行为 |
|---------|------|
| `s_sock < 0` (未初始化) | 返回 -1，不发送 |
| `data == NULL` 或 `len == 0` | 调用者责任，sendto 可能返回错误 |
| IP 地址格式错误 | `inet_pton` 失败，初始化返回 -1 |
| 网络接口未就绪 | sendto 返回错误，触发 ENOMEM 退避 |
| 长时间 ENOMEM | 持续退避，数据持续丢失 |

### 6.3 改进建议

#### 建议 1: 添加发送队列
```c
// 当前: 直接发送，失败即丢弃
// 建议: 添加环形缓冲区，异步发送
#define SEND_QUEUE_SIZE 32
typedef struct {
    uint8_t buffer[MAX_PKT_SIZE];
    uint16_t len;
} send_queue_item_t;
```

#### 建议 2: 网络质量指标
```c
// 添加统计信息接口
void stream_sender_get_stats(uint32_t *sent, uint32_t *dropped, 
                             uint32_t *enomem_events);
```

#### 建议 3: 动态目标切换
```c
// 支持运行时切换目标（如主聚合器故障时切换到备用）
int stream_sender_switch_target(const char *ip, uint16_t port);
```

#### 建议 4: 批量发送优化
```c
// 对于小数据包，考虑合并多个事件到一个 UDP 包
// 减少协议开销和 lwIP 压力
```

### 6.4 测试建议
1. **压力测试**: 模拟 100Hz+ CSI 帧率，验证 ENOMEM 处理
2. **网络故障测试**: 断开聚合器连接，观察退避和恢复行为
3. **内存压力测试**: 在 PSRAM 满载情况下测试发送稳定性
4. **长时间运行测试**: 验证 7x24 小时运行的稳定性

---

## 7. 相关文档与参考

- **ADR-018**: CSI 节点架构设计
- **ESP-IDF lwIP 文档**: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/network/lwip.html
- **BSD Socket API**: 标准 Berkeley Socket 接口
