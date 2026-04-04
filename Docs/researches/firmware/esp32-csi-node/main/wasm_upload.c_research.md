# wasm_upload.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_upload.c` 是 ESP32 CSI 节点中 **WASM 模块上传和管理模块**（ADR-040）的实现，负责通过 HTTP REST API 提供 WASM 模块的上传、查询、启动、停止和卸载功能。它是用户与 WASM 运行时交互的主要入口，实现了"热更新"感知算法的远程管理能力。

### 1.2 运行环境
- **硬件平台**: ESP32-S3（带 WiFi 和可选 PSRAM）
- **操作系统**: FreeRTOS（ESP-IDF 框架）
- **网络协议**: HTTP/1.1 over TCP（ESP HTTP Server）
- **服务端点**: 复用 OTA HTTP 服务器（端口 8032）
- **安全机制**: Ed25519 签名验证（ADR-050）

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           User / Developer                                  │
│                              │                                              │
│                              │ HTTP POST/GET/DELETE                         │
│                              ▼                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                    ESP32 CSI Node (Port 8032)                          │ │
│  │                                                                        │ │
│  │  ┌─────────────────────────────────────────────────────────────────┐  │ │
│  │  │                    wasm_upload.c (本文件)                        │  │ │
│  │  │                                                                  │  │ │
│  │  │  HTTP Endpoints:                                                 │  │ │
│  │  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌────────────┐ │  │ │
│  │  │  │ POST /wasm/ │ │ GET /wasm/  │ │POST /wasm/  │ │DELETE /wasm│ │  │ │
│  │  │  │   upload    │ │    list     │ │ start/:id   │ │    /:id    │ │  │ │
│  │  │  └──────┬──────┘ └─────────────┘ └──────┬──────┘ └─────┬──────┘ │  │ │
│  │  │         │                                 │              │        │  │ │
│  │  │         ▼                                 ▼              ▼        │  │ │
│  │  │  ┌─────────────────────────────────────────────────────────────┐  │  │ │
│  │  │  │              wasm_runtime.c (WASM3 Runtime)                  │  │  │ │
│  │  │  │  - wasm_runtime_load()                                       │  │  │ │
│  │  │  │  - wasm_runtime_start()                                      │  │  │ │
│  │  │  │  - wasm_runtime_stop()                                       │  │  │ │
│  │  │  │  - wasm_runtime_unload()                                     │  │  │ │
│  │  │  └─────────────────────────────────────────────────────────────┘  │  │ │
│  │  └─────────────────────────────────────────────────────────────────┘  │ │
│  │                                                                        │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 REST API 端点

| 方法 | 路径 | 功能 | 请求体 | 响应 |
|------|------|------|--------|------|
| POST | `/wasm/upload` | 上传 WASM 模块 | RVF 或原始 WASM | JSON 状态 |
| GET | `/wasm/list` | 列出所有模块 | - | JSON 模块列表 |
| POST | `/wasm/start/:id` | 启动模块 | - | JSON 状态 |
| POST | `/wasm/stop/:id` | 停止模块 | - | JSON 状态 |
| DELETE | `/wasm/:id` | 卸载模块 | - | JSON 状态 |

### 2.2 上传格式支持

#### 2.2.1 RVF 格式（推荐，生产环境）
```
[RVF Header: 32 bytes]
[Manifest: 96 bytes] - 模块名称、能力、预算等
[WASM Payload: N bytes] - 最大 128KB
[Ed25519 Signature: 64 bytes] - 可选（由 CONFIG_WASM_SKIP_SIGNATURE 控制）
[Test Vectors: M bytes] - 可选
```

#### 2.2.2 原始 WASM（仅开发环境）
```
[Raw WASM Binary: N bytes] - 必须以 "\0asm" 魔数开头
```
- **限制**: 仅在 `CONFIG_WASM_SKIP_SIGNATURE` 设置时接受
- **用途**: 快速迭代开发，无需签名流程

### 2.3 安全机制

```c
// 签名验证流程（默认启用）
#ifndef CONFIG_WASM_SKIP_SIGNATURE
    // 1. 检查 NVS 中是否有公钥
    if (!g_nvs_config.wasm_pubkey_valid) {
        return HTTP 403;  // "wasm_verify enabled but no pubkey in NVS"
    }
    
    // 2. 检查 RVF 是否包含签名
    if (parsed.signature == NULL) {
        return HTTP 403;  // "RVF has no signature"
    }
    
    // 3. 验证 Ed25519 签名
    err = rvf_verify_signature(&parsed, buf, g_nvs_config.wasm_pubkey);
    if (err != ESP_OK) {
        return HTTP 403;  // "Signature verification failed"
    }
#endif
```

---

## 3. 具体技术实现

### 3.1 请求体接收

```c
static uint8_t *receive_body(httpd_req_t *req, int *out_len)
{
    // 检查 Content-Length
    if (req->content_len <= 0) {
        return HTTP 400 "Empty body";
    }
    if (req->content_len > MAX_UPLOAD_SIZE) {
        return HTTP 400 "Upload too large";
    }
    
    // 分配 PSRAM（优先）或普通堆
    uint8_t *buf = heap_caps_malloc(req->content_len, 
                                    MALLOC_CAP_SPIRAM | MALLOC_CAP_8BIT);
    if (buf == NULL) buf = malloc(req->content_len);
    
    // 循环接收直到完整
    while (total < req->content_len) {
        received = httpd_req_recv(req, (char *)(buf + total), 
                                  req->content_len - total);
        if (received <= 0) {
            if (received == HTTPD_SOCK_ERR_TIMEOUT) continue;
            free(buf);
            return NULL;  // 接收错误
        }
        total += received;
    }
    
    return buf;
}
```

### 3.2 上传处理流程

```
wasm_upload_handler(req)
    ├── receive_body(req) → 完整请求体
    ├── 检测格式:
    │       ├── rvf_is_rvf() → RVF 路径
    │       │       ├── rvf_parse() → 解析容器
    │       │       ├── 签名验证（如果启用）
    │       │       ├── wasm_runtime_load() → 加载 WASM
    │       │       ├── wasm_runtime_set_manifest() → 应用元数据
    │       │       └── wasm_runtime_start() → 启动模块
    │       │
    │       └── rvf_is_raw_wasm() → 原始 WASM 路径（仅开发）
    │               ├── wasm_runtime_load()
    │               └── wasm_runtime_start()
    │
    └── 返回 JSON 响应
```

### 3.3 响应格式

#### 3.3.1 RVF 上传成功响应
```json
{
    "status": "ok",
    "format": "rvf",
    "module_id": 0,
    "name": "presence_detector",
    "wasm_size": 45678,
    "caps": "0x003F",
    "budget_us": 5000,
    "started": true
}
```

#### 3.3.2 列表查询响应
```json
{
    "modules": [
        {
            "id": 0,
            "state": "running",
            "name": "presence_detector",
            "binary_size": 45678,
            "caps": "0x003F",
            "frame_count": 12345,
            "event_count": 678,
            "error_count": 0,
            "mean_us": 2345,
            "max_us": 4567,
            "budget_us": 5000,
            "budget_faults": 0
        }
    ],
    "loaded": 1,
    "max": 4
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用关系

```
wasm_upload.c
├── receive_body() ─────────────────────────────┐
│                                               │
├── wasm_upload_handler() ──────────────────────┤
│       ├── rvf_is_rvf() / rvf_is_raw_wasm()   │
│       ├── rvf_parse()                        │
│       ├── rvf_verify_signature()             │ 格式检测与验证
│       ├── wasm_runtime_load()                │
│       ├── wasm_runtime_set_manifest()        │ 模块管理
│       └── wasm_runtime_start()               │
│                                               │
├── wasm_list_handler() ────────────────────────┤
│       └── wasm_runtime_get_info()            │ 查询接口
│                                               │
├── wasm_start_handler() ───────────────────────┤
├── wasm_stop_handler() ────────────────────────┼── 控制接口
│       └── wasm_runtime_start/stop/unload()   │
└── wasm_delete_handler() ──────────────────────┘
```

### 4.2 外部调用方

| 调用方文件 | 调用函数 | 用途 |
|------------|----------|------|
| `main.c` | `wasm_upload_register()` | 系统初始化时注册 HTTP 端点 |
| `wasm_runtime.c` | `wasm_runtime_*()` | 模块生命周期管理 |
| `rvf_parser.c` | `rvf_*()` | RVF 格式解析和验证 |

### 4.3 关键代码片段

#### 4.3.1 格式检测与分支
```c
// 行 97-211: 上传处理器
if (rvf_is_rvf(buf, (uint32_t)total)) {
    // ── RVF 路径 ──
    format = "rvf";
    rvf_parsed_t parsed;
    err = rvf_parse(buf, (uint32_t)total, &parsed);
    // ... 签名验证 ...
    err = wasm_runtime_load(parsed.wasm_data, parsed.wasm_len, &module_id);
    wasm_runtime_set_manifest(module_id, parsed.manifest->module_name,
                               parsed.manifest->capabilities,
                               parsed.manifest->max_frame_us);
    err = wasm_runtime_start(module_id);
    
} else if (rvf_is_raw_wasm(buf, (uint32_t)total)) {
    // ── 原始 WASM 路径（仅开发）──
#ifndef CONFIG_WASM_SKIP_SIGNATURE
    // 如果签名验证启用，拒绝原始 WASM
    return HTTP 403 "Raw WASM upload rejected";
#else
    format = "raw";
    err = wasm_runtime_load(buf, (uint32_t)total, &module_id);
    err = wasm_runtime_start(module_id);
#endif
}
```

#### 4.3.2 模块列表构建
```c
// 行 232-273: 列表处理器
static esp_err_t wasm_list_handler(httpd_req_t *req)
{
    wasm_module_info_t info[WASM_MAX_MODULES];
    uint8_t count = 0;
    wasm_runtime_get_info(info, &count);
    
    char response[2048];
    int pos = 0;
    pos += snprintf(response + pos, sizeof(response) - pos,
                    "{\"modules\":[");
    
    for (uint8_t i = 0; i < WASM_MAX_MODULES; i++) {
        if (i > 0) pos += snprintf(response + pos, sizeof(response) - pos, ",");
        
        uint32_t mean_us = (info[i].frame_count > 0)
                           ? (info[i].total_us / info[i].frame_count) : 0;
        
        pos += snprintf(response + pos, sizeof(response) - pos,
            "{\"id\":%u,\"state\":\"%s\",\"name\":\"%s\","
            "\"binary_size\":%lu,\"caps\":\"0x%04lx\","
            "\"frame_count\":%lu,\"event_count\":%lu,\"error_count\":%lu,"
            "\"mean_us\":%lu,\"max_us\":%lu,\"budget_us\":%lu,"
            "\"budget_faults\":%lu}",
            // ... 参数 ...
        );
    }
    
    pos += snprintf(response + pos, sizeof(response) - pos,
                    "],\"loaded\":%u,\"max\":%d}", count, WASM_MAX_MODULES);
    
    httpd_resp_send(req, response, pos);
}
```

#### 4.3.3 URI 解析辅助
```c
// 行 279-286: 从 URI 解析模块 ID
static int parse_module_id_from_uri(const char *uri, const char *prefix)
{
    const char *id_str = uri + strlen(prefix);
    if (*id_str == '\0') return -1;
    int id = atoi(id_str);
    if (id < 0 || id >= WASM_MAX_MODULES) return -1;
    return id;
}

// 使用示例:
// POST /wasm/start/3 → id = 3
// DELETE /wasm/1 → id = 1
```

---

## 5. 依赖与外部交互

### 5.1 头文件依赖

| 头文件 | 来源 | 用途 |
|--------|------|------|
| `wasm_upload.h` | 本地 | 接口定义 |
| `wasm_runtime.h` | 本地 | WASM 运行时 API |
| `rvf_parser.h` | 本地 | RVF 格式解析 |
| `nvs_config.h` | 本地 | 全局配置（公钥） |
| `esp_http_server.h` | ESP-IDF | HTTP 服务器 API |
| `esp_heap_caps.h` | ESP-IDF | PSRAM 内存分配 |

### 5.2 外部模块交互

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            外部交互图                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                        wasm_upload.c                                   │ │
│  │                                                                        │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                │ │
│  │  │ HTTP Server  │  │   RVF Parser │  │ WASM Runtime │                │ │
│  │  │ (ESP-IDF)    │  │              │  │              │                │ │
│  │  └───────┬──────┘  └──────────────┘  └──────────────┘                │ │
│  │          │                                                           │ │
│  │          │ HTTP 请求                                                  │ │
│  │          ▼                                                           │ │
│  │  ┌───────────────────────────────────────────────────────────────┐   │ │
│  │  │                    User / Developer                            │   │ │
│  │  │  curl -X POST http://esp32:8032/wasm/upload --data-binary    │   │ │
│  │  │       @module.rvf                                              │   │ │
│  │  └───────────────────────────────────────────────────────────────┘   │ │
│  │                                                                        │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                              │                                               │
│                              ▼                                               │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                    NVS Configuration                                   │ │
│  │  - g_nvs_config.wasm_pubkey[32]  (Ed25519 公钥)                        │ │
│  │  - g_nvs_config.wasm_pubkey_valid                                    │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5.3 配置集成

```c
// sdkconfig 配置
CONFIG_WASM_ENABLE=y                    // 启用 WASM 支持
CONFIG_WASM_SKIP_SIGNATURE=n            // 启用签名验证（生产环境）

// NVS 配置（通过 provision.py 设置）
g_nvs_config.wasm_pubkey[32]            // Ed25519 公钥（hex）
g_nvs_config.wasm_pubkey_valid          // 公钥是否有效

// 公钥设置命令示例:
// python provision.py --wasm-pubkey <64-char-hex>
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| 上传过大文件 | 中 | 超出内存导致 OOM | MAX_UPLOAD_SIZE 限制（约 140KB） |
| 签名绕过 | 高 | 开发模式被意外启用 | CONFIG_WASM_SKIP_SIGNATURE 默认 n |
| 公钥泄露 | 中 | NVS 中公钥明文存储 | 考虑加密存储或安全元件 |
| 并发上传 | 低 | 多客户端同时上传冲突 | 单线程 HTTP 服务器天然串行 |

### 6.2 边界条件

1. **最大上传大小**: 
   ```c
   #define MAX_UPLOAD_SIZE (RVF_HEADER_SIZE + RVF_MANIFEST_SIZE + 
                            WASM_MAX_MODULE_SIZE + RVF_SIGNATURE_LEN + 4096)
   // 约 32 + 96 + 131072 + 64 + 4096 = 135360 bytes
   ```

2. **模块 ID 范围**: 0 到 WASM_MAX_MODULES-1（默认 0-3）

3. **JSON 响应缓冲区**: 2048 字节，支持最多 4 个模块的完整信息

4. **URI 长度**: 依赖 ESP HTTP Server 的默认限制

### 6.3 改进建议

#### 6.3.1 功能增强
```c
// 建议添加：批量上传
POST /wasm/upload/batch
Content-Type: multipart/form-data

// 建议添加：模块更新（热替换）
POST /wasm/update/:id
// 原子替换运行中的模块，不丢失状态

// 建议添加：模块导出（备份）
GET /wasm/export/:id
// 返回当前加载的 WASM 二进制
```

#### 6.3.2 安全增强
```c
// 建议添加：上传速率限制
#define WASM_UPLOAD_RATE_LIMIT_MS 1000  // 最小间隔 1 秒

// 建议添加：IP 白名单
bool wasm_upload_ip_allowed(uint32_t ip_addr);

// 建议添加：操作日志审计
void wasm_upload_log_audit(const char *action, uint8_t module_id, 
                           const char *user);
```

#### 6.3.3 监控增强
```c
// 建议添加：上传统计
typedef struct {
    uint32_t uploads_total;
    uint32_t uploads_success;
    uint32_t uploads_failed_signature;
    uint32_t uploads_failed_oom;
    uint64_t bytes_received;
} wasm_upload_stats_t;
```

### 6.4 调试技巧

```c
// 启用 HTTP 调试
CONFIG_HTTPD_LOG_LEVEL_DEBUG=y

// 监控上传过程
// - 接收开始: "Received upload: %d bytes"
// - 格式检测: RVF 或 raw WASM
// - 签名验证: 通过或失败
// - 加载结果: module_id 和启动状态

// 测试命令示例
// 上传 RVF:
curl -X POST http://192.168.1.100:8032/wasm/upload \
     --data-binary @module.rvf

// 查询列表:
curl http://192.168.1.100:8032/wasm/list

// 停止模块:
curl -X POST http://192.168.1.100:8032/wasm/stop/0

// 卸载模块:
curl -X DELETE http://192.168.1.100:8032/wasm/0
```

---

## 7. 相关文档

- **ADR-040**: WASM Programmable Sensing 架构决策
- **ADR-050**: WASM 签名验证规范
- **wasm_upload.h**: 接口定义
- **wasm_runtime.h/c**: WASM 运行时
- **rvf_parser.h/c**: RVF 容器格式
- **ESP-IDF 文档**: [HTTP Server](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/protocols/esp_http_server.html)

---

## 8. 总结

`wasm_upload.c` 实现了 ESP32 CSI 节点的 WASM 模块远程管理能力，通过简洁的 REST API 提供了上传、查询、控制和卸载功能。RVF 容器格式与 Ed25519 签名验证的结合，在保证安全性的同时提供了良好的开发体验（开发模式跳过签名）。

主要特点：
- ✅ 简洁的 REST API 设计
- ✅ 支持 RVF（生产）和原始 WASM（开发）两种格式
- ✅ 基于 Ed25519 的强签名验证
- ✅ 详细的模块状态查询
- ⚠️ 缺少批量操作接口
- ⚠️ 无上传速率限制
