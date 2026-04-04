# swarm_bridge.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`swarm_bridge.c` 实现 ADR-066: ESP32 Swarm Bridge —— Cognitum Seed 协调器客户端。该模块使 ESP32 CSI 节点能够作为分布式感知网络的一部分，与中央 Seed 服务器进行注册、心跳维持和感知数据上报。

### 1.2 运行环境
- **硬件平台**: ESP32-S3
- **运行核心**: Core 0 (与 WiFi 任务同核心，避免抢占 DSP 核心)
- **任务参数**: 
  - 栈大小: 3 KB (HTTP 客户端使用 ~2.5 KB)
  - 优先级: 3 (FreeRTOS)
  - 轮询间隔: 1 秒

### 1.3 核心职责
1. **节点注册**: 启动时向 Seed 注册，获取网络身份
2. **心跳维持**: 周期性发送心跳包，声明节点存活状态
3. **感知数据上报**: 当检测到人员存在时，上报 "happiness" 向量
4. **网络状态同步**: 维护与 Seed 的 HTTP 长连接

### 1.4 数据流向
```
ESP32 节点 (Edge)
    ↓ (HTTP POST)
Cognitum Seed (Coordinator)
    ↓ (聚合/分析)
云端分析 / 跨区协调
```

---

## 2. 功能点目的

### 2.1 三种数据包类型

| 包类型 | ID 编码规则 | 触发条件 | 数据内容 |
|--------|------------|---------|---------|
| **Registration** | `node_id * 1000000` | 任务启动时 | 8维零向量（占位） |
| **Heartbeat** | `node_id * 1000000 + 100000 + ts_sec` | 每 `heartbeat_sec` 秒 | 8维 happiness 向量 |
| **Happiness Ingest** | `node_id * 1000000 + 200000 + ts_sec` | 每 `ingest_sec` 秒且 presence=1 | 8维 happiness 向量 |

### 2.2 ID 编码设计

ID 编码采用分层结构，便于 Seed 端解析：
```
[Node ID: 8 bits][Type Code: 6 bits][Timestamp: 18 bits]

Type Code:
  - 0: Registration
  - 1: Heartbeat  
  - 2: Happiness Ingest
```

这种设计允许单节点每秒产生一个唯一 ID，支持约 262,000 秒（~3 天）的运行时间。

### 2.3 Happiness 向量

8 维浮点向量，用于跨区感知分析：
- 维度 0-7: 可由应用层通过 `swarm_bridge_update_happiness()` 设置
- 默认值: 全零
- 典型用途: presence 置信度、motion 能量、区域特征等

---

## 3. 具体技术实现

### 3.1 模块状态

```c
typedef struct {
    char     seed_url[64];      // Seed 基础 URL
    char     seed_token[64];    // Bearer Token (WiFi 配对获取)
    char     zone_name[16];     // 区域名称 (如 "bedroom")
    uint16_t heartbeat_sec;     // 心跳间隔 (默认 30s)
    uint16_t ingest_sec;        // 数据上报间隔 (默认 5s)
    uint8_t  enabled;           // 启用开关
} swarm_config_t;
```

### 3.2 共享数据保护

```c
static SemaphoreHandle_t s_mutex;           // 互斥锁
static edge_vitals_pkt_t s_vitals;          // 受保护的 vitals 数据
static float             s_happiness[8];    // 受保护的 happiness 向量
static bool              s_vitals_valid;    // vitals 有效性标志
```

### 3.3 HTTP 通信流程

```
初始化
    ↓
创建 HTTP 客户端
    ↓
设置请求头 (Content-Type, Authorization)
    ↓
发送注册包 (Registration)
    ↓
进入主循环
    ├── 每秒唤醒
    ├── 加锁读取共享数据
    ├── 检查心跳时间 → 发送心跳
    ├── 检查上报时间 + presence → 发送 happiness
    └── 继续循环
```

### 3.4 错误处理策略

**HTTP 连接错误**:
1. 首次失败 → 关闭连接，重试一次
2. 再次失败 → 记录错误，等待下次轮询
3. 状态码非 2xx → 记录错误，增加错误计数

**连接保持策略**:
- 每次请求后主动关闭连接 (`esp_http_client_close`)
- 避免 stale keep-alive 问题
- 下次请求时自动重建连接

### 3.5 关键代码路径

**文件**: `firmware/esp32-csi-node/main/swarm_bridge.c`

| 行号范围 | 功能描述 |
|---------|---------|
| 26-35 | 任务参数和缓冲区大小定义 |
| 38-53 | 模块状态变量 |
| 62-108 | 初始化函数 `swarm_bridge_init()` |
| 110-119 | Vitals 更新接口 |
| 121-135 | Happiness 向量更新接口 |
| 137-144 | 统计信息查询接口 |
| 148-179 | HTTP POST 辅助函数 |
| 183-198 | IP 地址获取辅助函数 |
| 202-327 | 主任务函数 `swarm_task()` |
| 242-257 | 注册包发送 |
| 284-301 | 心跳包发送 |
| 304-321 | Happiness 数据上报 |

---

## 4. 关键代码路径与文件引用

### 4.1 调用关系图

```
swarm_bridge.c
    ↑
    ├── main.c:256-276 (初始化调用)
    │   └── swarm_bridge_init(&swarm_cfg, g_nvs_config.node_id)
    │
    └── edge_processing.c (潜在调用点)
        └── swarm_bridge_update_vitals() [应在 process_frame 中调用]
        └── swarm_bridge_update_happiness() [应在应用层调用]
```

**注意**: 当前代码中 `swarm_bridge_update_vitals()` 和 `swarm_bridge_update_happiness()` 的调用点需要确认。

### 4.2 Seed 通信协议

**端点**: `POST {seed_url}/api/v1/store/ingest`

**请求格式**:
```json
{
  "vectors": [[id, [v0, v1, v2, v3, v4, v5, v6, v7]]]
}
```

**认证**:
```
Authorization: Bearer {seed_token}
```

### 4.3 配置来源

**NVS 配置** (`nvs_config.h`):
- `seed_url[64]`: Seed 服务器 URL
- `seed_token[64]`: 配对获取的 Bearer Token
- `zone_name[16]`: 区域标识
- `swarm_heartbeat_sec`: 心跳间隔
- `swarm_ingest_sec`: 数据上报间隔

---

## 5. 依赖与外部交互

### 5.1 头文件依赖

```c
#include "swarm_bridge.h"           // 自身头文件
#include <string.h>                  // memcpy, snprintf
#include <stdio.h>                   // snprintf
#include "freertos/FreeRTOS.h"       // FreeRTOS API
#include "freertos/task.h"           // 任务管理
#include "freertos/semphr.h"         // 信号量
#include "esp_log.h"                 // 日志
#include "esp_timer.h"               // 时间戳
#include "esp_system.h"              // 系统信息
#include "esp_app_desc.h"            // 固件版本
#include "esp_netif.h"               // 网络接口
#include "esp_http_client.h"         // HTTP 客户端
```

### 5.2 ESP-IDF 组件依赖

| 组件 | 用途 |
|------|------|
| FreeRTOS | 任务创建、信号量、延时 |
| esp_http_client | HTTP POST 请求 |
| esp_netif | 获取本地 IP 地址 |
| esp_timer | 微秒级时间戳 |
| esp_app_desc | 固件版本信息 |

### 5.3 内部模块依赖

```c
#include "edge_processing.h"        // edge_vitals_pkt_t 定义
```

### 5.4 线程模型

```
Core 0 (WiFi/BT/HTTP)
    ├── WiFi 任务 (系统)
    ├── HTTP 客户端任务 (系统)
    └── swarm_task (本模块) ← 优先级 3

Core 1 (DSP)
    └── edge_task (edge_processing.c)
```

**线程安全设计**:
- 使用互斥锁保护共享数据
- 主循环中短暂持有锁（仅复制数据）
- HTTP 发送不持有锁，避免阻塞其他任务

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 |
|------|---------|------|
| Seed 不可达 | 高 | 网络中断时持续重试可能浪费资源 |
| HTTP 阻塞 | 中 | `esp_http_client_perform` 可能阻塞数秒 |
| 时间回绕 | 低 | ID 中的时间戳在 ~3 天后可能回绕 |
| 内存泄漏 | 低 | HTTP 客户端资源需确保释放 |

### 6.2 边界条件

1. **Seed URL 为空**: 初始化返回 `ESP_ERR_INVALID_ARG`，桥接禁用
2. **心跳间隔为 0**: 自动使用默认值 30 秒
3. **无 presence 检测**: 不上报 happiness 数据，仅发送心跳
4. **网络断开**: HTTP 请求失败，错误计数增加
5. **Vitals 无效**: `s_vitals_valid=false` 时 presence 检测为假

### 6.3 改进建议

#### 短期改进

1. **添加连接健康状态**
   ```c
   typedef enum {
       SWARM_STATE_DISCONNECTED = 0,
       SWARM_STATE_CONNECTING,
       SWARM_STATE_CONNECTED,
       SWARM_STATE_ERROR
   } swarm_state_t;
   
   swarm_state_t swarm_bridge_get_state(void);
   ```

2. **指数退避重试**
   - 当前: 失败后立即重试或等待固定间隔
   - 改进: 失败后使用指数退避 (1s, 2s, 4s, 8s... 最大 60s)

3. **批量上报**
   - 当前: 每次 HTTP 请求发送一个向量
   - 改进: 累积多个向量后批量发送，减少 HTTP 开销

#### 中期改进

1. **断线缓存**
   ```c
   #define SWARM_BACKLOG_SIZE 60  // 缓存 60 个数据点
   
   typedef struct {
       uint32_t id;
       float vector[8];
       uint32_t timestamp;
   } swarm_backlog_entry_t;
   
   static swarm_backlog_entry_t s_backlog[SWARM_BACKLOG_SIZE];
   ```
   - 网络断开时缓存数据
   - 恢复连接后批量补发

2. **自适应上报频率**
   - presence 检测为真时: 高频上报（5 秒）
   - presence 检测为假时: 低频上报（30 秒或更长）
   - 节省电池和网络带宽

3. **TLS/HTTPS 支持**
   ```c
   // 在 swarm_config_t 中添加
   uint8_t use_https;
   const char *server_cert;  // PEM 格式根证书
   ```

#### 长期架构改进

1. **WebSocket 替代 HTTP**
   - 建立持久连接
   - 服务器可主动推送配置更新
   - 减少连接建立开销

2. **边缘协同**
   ```c
   // 添加邻居节点发现
   void swarm_bridge_set_neighbors(uint8_t *node_ids, uint8_t count);
   void swarm_bridge_forward_to_neighbors(const float *vector);
   ```

3. **配置热更新**
   - Seed 可下发新的心跳间隔、上报策略
   - 无需重启节点即可生效

### 6.4 测试建议

1. **网络分区测试**: 断开网络，验证节点行为（不应崩溃）
2. **Seed 故障测试**: Seed 服务停止，验证重试逻辑
3. **高负载测试**: 模拟高频 presence 变化，验证数据一致性
4. **内存测试**: 长时间运行，验证无内存泄漏
5. **时钟漂移测试**: 验证时间戳回绕处理

### 6.5 监控指标建议

```c
typedef struct {
    uint32_t regs_attempted;        // 注册尝试次数
    uint32_t regs_succeeded;        // 注册成功次数
    uint32_t heartbeats_sent;       // 心跳发送数
    uint32_t heartbeats_acked;      // 心跳确认数
    uint32_t ingests_sent;          // 数据上报数
    uint32_t http_errors;           // HTTP 错误数
    uint32_t network_errors;        // 网络错误数
    uint32_t avg_latency_ms;        // 平均延迟
} swarm_metrics_t;
```
