# swarm_bridge.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`swarm_bridge.c` 是 ESP32 CSI 节点的 **Swarm 桥接模块**（ADR-066 实现），负责与 Cognitum Seed 协调器进行通信。它作为边缘节点与云端协调服务之间的桥梁，实现节点注册、心跳维护和幸福感向量（happiness vector）上报功能。

### 1.2 架构位置
```
┌─────────────────────────────────────────────────────────────────────┐
│                        ESP32 CSI Node                               │
│                                                                     │
│  ┌─────────────────┐     ┌─────────────────┐     ┌───────────────┐ │
│  │  Edge Processing │────▶│  swarm_bridge.c │────▶│ Cognitum Seed │ │
│  │  (生命体征数据)   │     │  (HTTP 客户端)   │     │  (协调服务器)  │ │
│  └─────────────────┘     └─────────────────┘     └───────────────┘ │
│           │                       ▲                      │          │
│           │                       │                      │          │
│           └───────────────────────┘                      │          │
│              (更新 vitals/happiness)                     │          │
│                                                          ▼          │
│                                              ┌───────────────────┐  │
│                                              │  Swarm Analytics  │  │
│                                              │  (跨区域分析)      │  │
│                                              └───────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责
- **节点注册**：启动时向 Seed 注册节点身份
- **心跳维护**：周期性发送心跳包证明节点存活
- **数据上报**：当检测到人员存在时，上报幸福感向量
- **统计监控**：记录注册、心跳、上报的成功次数和错误次数

---

## 2. 功能点目的

### 2.1 功能模块

| 功能 | 目的 | 触发条件 |
|------|------|----------|
| 节点注册 | 在 Seed 中建立节点身份 | 初始化后首次 HTTP POST |
| 心跳 | 维持节点在线状态 | 每 `heartbeat_sec` 秒（默认 30s） |
| 数据上报 | 上报分析向量 | 每 `ingest_sec` 秒（默认 5s）且检测到存在 |
| 统计查询 | 监控桥接健康度 | 外部查询调用 |

### 2.2 Happiness Vector 设计
幸福感向量是一个 8 维浮点数组，用于跨区域的边缘分析：
```c
float s_happiness[SWARM_VECTOR_DIM];  // SWARM_VECTOR_DIM = 8
```
向量内容可能包含：
- 存在检测置信度
- 呼吸率指标
- 心率指标
- 运动能量
- 其他边缘计算特征

---

## 3. 具体技术实现

### 3.1 关键数据结构

```c
// 任务参数
#define SWARM_TASK_STACK   3072    // 3 KB 栈空间
#define SWARM_TASK_PRIO    3       // 任务优先级
#define SWARM_TASK_CORE    0       // 绑定到 Core 0
#define SWARM_HTTP_TIMEOUT 3000    // HTTP 超时 3 秒

// Ingest 端点
#define SWARM_INGEST_PATH  "/api/v1/store/ingest"
#define SWARM_JSON_BUF     256     // JSON 缓冲区大小

// 模块状态
static swarm_config_t  s_cfg;           // 配置副本
static uint8_t         s_node_id;       // 节点 ID
static SemaphoreHandle_t s_mutex;       // 互斥锁
static TaskHandle_t    s_task_handle;   // 任务句柄

// 受保护的共享数据
static edge_vitals_pkt_t s_vitals;      // 生命体征数据
static float             s_happiness[SWARM_VECTOR_DIM];  // 幸福感向量
static bool              s_vitals_valid; // 数据有效性标志

// 计数器
static uint32_t s_cnt_regs;        // 成功注册次数
static uint32_t s_cnt_heartbeats;  // 成功心跳次数
static uint32_t s_cnt_ingests;     // 成功上报次数
static uint32_t s_cnt_errors;      // HTTP 错误次数
```

### 3.2 ID 生成方案
使用 `node_id * 1000000 + type_code` 的编码方案：

| 类型 | 编码公式 | 示例 (node_id=5) |
|------|----------|------------------|
| 注册 | `node_id * 1000000 + 0` | 5000000 |
| 心跳 | `node_id * 1000000 + 100000 + ts_sec` | 5100000+ |
| 上报 | `node_id * 1000000 + 200000 + ts_sec` | 5200000+ |

### 3.3 关键流程

#### 3.3.1 初始化流程
```c
swarm_bridge_init(cfg, node_id)
    ├── 参数验证 (cfg != NULL, seed_url 非空)
    ├── 应用默认值 (heartbeat_sec=30, ingest_sec=5)
    ├── 创建互斥锁
    ├── 初始化计数器和状态
    └── 创建 FreeRTOS 任务 (swarm_task)
```

#### 3.3.2 主任务循环
```c
swarm_task()
    ├── 构建完整 Ingest URL
    ├── 创建 HTTP 客户端
    ├── 设置 Bearer Token (如配置)
    ├── 获取固件版本和本地 IP
    ├── 执行注册 POST
    │   └── {"vectors":[[reg_id,[0,0,0,0,0,0,0,0]]]}
    └── 主循环 (每秒轮询)
        ├── 获取当前时间戳
        ├── 加锁复制共享数据 (vitals, happiness)
        ├── 心跳检查
        │   ├── 条件: (now - last_heartbeat) >= heartbeat_sec
        │   ├── 构建心跳 JSON
        │   └── POST 到 Seed
        └── 数据上报检查
            ├── 条件: (now - last_ingest) >= ingest_sec AND presence detected
            ├── 构建上报 JSON
            └── POST 到 Seed
```

#### 3.3.3 HTTP POST 流程
```c
swarm_post_json(client, json, json_len)
    ├── 设置 POST 字段
    ├── 执行 HTTP 请求
    │   ├── 失败: 关闭连接，重试一次
    │   └── 成功: 获取状态码
    ├── 关闭连接 (避免 keep-alive 问题)
    └── 检查状态码 (2xx 成功，其他错误)
```

### 3.4 JSON 数据格式

#### 3.4.1 Seed Ingest 格式
```json
{
  "vectors": [
    [id, [v0, v1, v2, v3, v4, v5, v6, v7]]
  ]
}
```

#### 3.4.2 心跳包示例
```json
{
  "vectors": [
    [5100042, [0.85, 0.12, 0.34, 0.56, 0.78, 0.90, 0.11, 0.22]]
  ]
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本文件关键代码段

**行 62-108: 初始化函数**
```c
esp_err_t swarm_bridge_init(const swarm_config_t *cfg, uint8_t node_id)
```
- 配置验证和默认值应用
- 互斥锁创建
- FreeRTOS 任务创建

**行 202-327: 主任务函数**
```c
static void swarm_task(void *arg)
```
- HTTP 客户端初始化和配置
- 注册 POST 逻辑
- 主循环：心跳和数据上报

**行 148-179: HTTP POST 辅助函数**
```c
static esp_err_t swarm_post_json(esp_http_client_handle_t client,
                                 const char *json, int json_len)
```
- 请求执行和重试逻辑
- 连接管理（每次请求后关闭）

**行 110-135: 数据更新接口**
```c
void swarm_bridge_update_vitals(const edge_vitals_pkt_t *vitals)
void swarm_bridge_update_happiness(const float *vector, uint8_t dim)
```
- 线程安全的数据更新

### 4.2 调用方（上游）

| 文件 | 调用点 | 用途 |
|------|--------|------|
| `main.c` | 行 255-276 | 初始化 Swarm 桥接（如配置了 seed_url） |
| `edge_processing.c` | 推测 | 更新 vitals 数据 |
| `display_ui.c` | 推测 | 更新 happiness 向量 |

### 4.3 被调用方（下游）

| 库/模块 | 函数 | 用途 |
|---------|------|------|
| ESP-IDF HTTP Client | `esp_http_client_init()` | 创建 HTTP 客户端 |
| ESP-IDF HTTP Client | `esp_http_client_perform()` | 执行 HTTP 请求 |
| ESP-IDF HTTP Client | `esp_http_client_set_header()` | 设置请求头 |
| FreeRTOS | `xTaskCreatePinnedToCore()` | 创建任务 |
| FreeRTOS | `xSemaphoreCreateMutex()` | 创建互斥锁 |
| ESP-IDF | `esp_timer_get_time()` | 获取时间戳 |
| ESP-IDF | `esp_netif_get_ip_info()` | 获取本地 IP |

---

## 5. 依赖与外部交互

### 5.1 头文件依赖
```c
#include "swarm_bridge.h"         // 自身头文件
#include <string.h>               // memcpy, memset, snprintf
#include <stdio.h>                // snprintf
#include "freertos/FreeRTOS.h"    // FreeRTOS 基础
#include "freertos/task.h"        // 任务 API
#include "freertos/semphr.h"      // 信号量/互斥锁
#include "esp_log.h"              // 日志
#include "esp_timer.h"            // 时间戳
#include "esp_system.h"           // esp_get_free_heap_size
#include "esp_app_desc.h"         // 固件版本
#include "esp_netif.h"            // 网络接口
#include "esp_http_client.h"      // HTTP 客户端
```

### 5.2 与 swarm_bridge.h 的关系
头文件定义了：
- `swarm_config_t`：配置结构体
- `SWARM_VECTOR_DIM = 8`：向量维度
- 公共 API 声明

### 5.3 与 edge_processing.h 的关系
```c
#include "edge_processing.h"  // 通过 swarm_bridge.h 间接包含
```
使用 `edge_vitals_pkt_t` 结构体传递生命体征数据。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 | 缓解措施 |
|------|----------|------|----------|
| HTTP 连接失败 | 中 | Seed 不可达时频繁重试 | 重试机制已实施，但无指数退避 |
| 内存不足 | 中 | 3KB 栈 + HTTP 客户端开销 | 使用固定栈大小，监控堆使用 |
| 时间漂移 | 低 | TickCount 可能漂移 | 使用 esp_timer 获取准确时间 |
| 数据竞争 | 低 | 共享数据访问 | 互斥锁保护 |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| seed_url 为空 | 初始化返回 ESP_ERR_INVALID_ARG，桥接禁用 |
| heartbeat_sec = 0 | 应用默认值 30 秒 |
| ingest_sec = 0 | 应用默认值 5 秒 |
| vitals 无效 | 心跳仍发送，上报跳过（需 presence 检测） |
| HTTP 超时 | 3 秒后失败，记录错误计数 |
| 重试失败 | 记录错误，等待下一次周期 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **指数退避重试**
   ```c
   // 当前：固定 1 秒轮询
   // 建议：失败时增加重试间隔
   static uint32_t s_retry_backoff_sec = 1;
   if (error) s_retry_backoff_sec = min(s_retry_backoff_sec * 2, 60);
   ```

2. **连接池优化**
   - 当前每次请求后关闭连接
   - 可考虑保持连接一段时间（如 5 秒）减少握手开销

3. **批量上报**
   - 当前每次上报单个向量
   - 可考虑累积多个向量后批量发送

#### 6.3.2 长期改进
1. **断线缓存**
   - Seed 不可达时缓存数据
   - 恢复连接后批量补发

2. **动态配置更新**
   - 支持运行时更新 heartbeat/ingest 间隔
   - 支持切换 Seed URL

3. **TLS/HTTPS 支持**
   - 当前仅支持 HTTP
   - 生产环境需要 HTTPS 加密

4. **数据压缩**
   - JSON 格式开销较大
   - 可考虑二进制协议或 MessagePack

### 6.4 调试与监控

| 日志级别 | 触发条件 | 信息内容 |
|----------|----------|----------|
| INFO | 初始化成功 | "bridge init OK — seed=X zone=Y hb=N ingest=M" |
| INFO | 注册成功 | "registered node N with seed (id=X)" |
| INFO | Bearer Token 配置 | "Bearer token configured for Seed auth" |
| WARNING | 注册失败 | "registration failed — will retry on next heartbeat" |
| WARNING | HTTP 失败 | "HTTP POST failed: X" / "HTTP POST status N" |

### 6.5 性能特征

| 指标 | 值 | 说明 |
|------|-----|------|
| 任务栈大小 | 3 KB | 包含 HTTP 客户端开销 |
| 默认心跳间隔 | 30 秒 | 可配置 |
| 默认上报间隔 | 5 秒 | 可配置，仅存在时触发 |
| HTTP 超时 | 3 秒 | 固定值 |
| JSON 缓冲区 | 256 字节 | 固定大小 |

---

## 7. 版本历史与变更

| 版本 | 变更内容 |
|------|----------|
| ADR-066 | 初始实现：节点注册、心跳、happiness 向量上报 |
| 增强 | 添加 Bearer Token 支持（Seed WiFi 认证） |
| 增强 | 添加统计计数器接口 `swarm_bridge_get_stats()` |

---

## 8. 相关文档

- **ADR-066**: Swarm Bridge 架构决策记录
- **swarm_bridge.h**: 公共接口定义
- **edge_processing.h**: 生命体征数据结构
- **nvs_config.h**: NVS 配置（seed_url, seed_token 等）
