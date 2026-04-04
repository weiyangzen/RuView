# wasm_upload.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_upload.c` 是 **ADR-040** WASM 可编程感知架构的管理接口层。它通过 HTTP REST API 提供 WASM 模块的上传、查询、启动、停止和卸载功能，使运维人员能够远程管理设备上的感知算法。

### 1.2 运行环境
- **硬件平台**: ESP32-S3
- **网络协议**: HTTP/1.1 over TCP (端口 8032，与 OTA 共享)
- **执行上下文**: HTTP 服务器回调（独立任务上下文）
- **安全机制**: Ed25519 签名验证（可配置跳过）

### 1.3 核心职责
1. **模块上传**: 支持 RVF 容器和原始 WASM 两种格式
2. **签名验证**: 验证 RVF 容器的 Ed25519 签名
3. **模块管理**: 启动、停止、卸载已加载的模块
4. **状态查询**: 列出所有模块槽位的状态和统计信息
5. **格式检测**: 自动识别 RVF ("RVF\x01") 和 WASM ("\0asm") 魔数

---

## 2. 功能点目的

### 2.1 HTTP API 端点

| 方法 | 端点 | 功能 | 认证 |
|------|------|------|------|
| POST | `/wasm/upload` | 上传 RVF 或 WASM | 可选签名验证 |
| GET | `/wasm/list` | 列出所有模块 | 无 |
| POST | `/wasm/start/:id` | 启动指定模块 | 无 |
| POST | `/wasm/stop/:id` | 停止指定模块 | 无 |
| DELETE | `/wasm/:id` | 卸载指定模块 | 无 |

### 2.2 上传格式支持
```
┌─────────────────────────────────────────────────────────────┐
│                     上传格式选择                             │
├─────────────────────────────────────────────────────────────┤
│  格式 1: RVF 容器 (推荐)                                     │
│  ├── 魔数: "RVF\x01" (0x01465652)                           │
│  ├── 结构: Header + Manifest + WASM + Signature             │
│  ├── 安全: Ed25519 签名验证                                 │
│  └── 用途: 生产环境                                         │
│                                                             │
│  格式 2: 原始 WASM (开发/实验室)                             │
│  ├── 魔数: "\0asm" (0x6D736100)                             │
│  ├── 结构: 纯 WASM 二进制                                   │
│  ├── 安全: 需设置 CONFIG_WASM_SKIP_SIGNATURE                │
│  └── 用途: 快速迭代开发                                     │
└─────────────────────────────────────────────────────────────┘
```

### 2.3 安全模型
```
┌─────────────────────────────────────────────────────────────┐
│                    签名验证流程                              │
├─────────────────────────────────────────────────────────────┤
│  1. 检查 CONFIG_WASM_SKIP_SIGNATURE                         │
│     └── 如设置，跳过验证（仅开发）                          │
│                                                             │
│  2. 检查 g_nvs_config.wasm_pubkey_valid                     │
│     └── 如无效，返回 403 Forbidden                          │
│                                                             │
│  3. 调用 rvf_verify_signature()                             │
│     └── 使用 SHA-256-HMAC 验证签名                          │
│                                                             │
│  4. 验证失败返回 403 Forbidden                              │
│     验证成功继续加载                                        │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. 具体技术实现

### 3.1 关键常量
```c
// 最大上传大小计算
#define MAX_UPLOAD_SIZE (RVF_HEADER_SIZE + RVF_MANIFEST_SIZE + \
                         WASM_MAX_MODULE_SIZE + RVF_SIGNATURE_LEN + 4096)
// = 32 + 96 + 131072 + 64 + 4096 = ~135KB
```

### 3.2 请求体接收流程
```
receive_body(req, out_len)
├── 检查 content_len > 0
├── 检查 content_len <= MAX_UPLOAD_SIZE
├── heap_caps_malloc() 分配 PSRAM 缓冲区
└── httpd_req_recv() 循环接收直到完整
```

### 3.3 上传处理流程
```
wasm_upload_handler(req)
├── receive_body() 接收完整请求体
├── 检测格式
│   ├── rvf_is_rvf() → RVF 路径
│   └── rvf_is_raw_wasm() → 原始 WASM 路径
│   └── 否则返回 400 Bad Request
│
├── RVF 路径:
│   ├── rvf_parse() 解析容器
│   ├── 签名验证 (如启用)
│   ├── wasm_runtime_load() 加载 WASM
│   ├── wasm_runtime_set_manifest() 应用清单
│   ├── wasm_runtime_start() 自动启动
│   └── 返回 JSON 响应
│
└── 原始 WASM 路径 (仅开发):
    ├── 检查 CONFIG_WASM_SKIP_SIGNATURE
    ├── wasm_runtime_load() 加载
    ├── wasm_runtime_start() 启动
    └── 返回 JSON 响应
```

### 3.4 响应格式示例

**成功响应 (RVF)**:
```json
{
  "status": "ok",
  "format": "rvf",
  "module_id": 0,
  "name": "presence-detector",
  "wasm_size": 45231,
  "caps": "0x001f",
  "budget_us": 5000,
  "started": true
}
```

**成功响应 (原始 WASM)**:
```json
{
  "status": "ok",
  "format": "raw",
  "module_id": 1,
  "size": 45231,
  "started": true
}
```

**列表响应**:
```json
{
  "modules": [
    {
      "id": 0,
      "state": "running",
      "name": "presence-detector",
      "binary_size": 45231,
      "caps": "0x001f",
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

### 3.5 URI 解析
```c
// 从 URI 解析模块 ID
// "/wasm/start/0" → 0
// "/wasm/stop/1" → 1
// "/wasm/2" → 2 (DELETE)

static int parse_module_id_from_uri(const char *uri, const char *prefix) {
    const char *id_str = uri + strlen(prefix);
    if (*id_str == '\0') return -1;
    int id = atoi(id_str);
    if (id < 0 || id >= WASM_MAX_MODULES) return -1;
    return id;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用关系
```
wasm_upload.c
├── receive_body()              [辅助函数]
├── wasm_upload_handler()       [POST /wasm/upload]
├── wasm_list_handler()         [GET /wasm/list]
├── wasm_start_handler()        [POST /wasm/start/*]
├── wasm_stop_handler()         [POST /wasm/stop/*]
├── wasm_delete_handler()       [DELETE /wasm/*]
├── state_name()                [状态枚举转字符串]
├── parse_module_id_from_uri()  [URI 解析辅助]
└── wasm_upload_register()      [注册所有端点]
```

### 4.2 外部调用
| 被调用模块 | 函数 | 用途 |
|-----------|------|------|
| `wasm_runtime.c` | `wasm_runtime_load()` | 加载 WASM |
| `wasm_runtime.c` | `wasm_runtime_start()` | 启动模块 |
| `wasm_runtime.c` | `wasm_runtime_stop()` | 停止模块 |
| `wasm_runtime.c` | `wasm_runtime_unload()` | 卸载模块 |
| `wasm_runtime.c` | `wasm_runtime_get_info()` | 获取状态 |
| `wasm_runtime.c` | `wasm_runtime_set_manifest()` | 应用清单 |
| `rvf_parser.c` | `rvf_is_rvf()` | 检测 RVF |
| `rvf_parser.c` | `rvf_is_raw_wasm()` | 检测 WASM |
| `rvf_parser.c` | `rvf_parse()` | 解析 RVF |
| `rvf_parser.c` | `rvf_verify_signature()` | 验证签名 |

### 4.3 关键代码片段

**格式检测与分支** (行 97-211):
```c
if (rvf_is_rvf(buf, (uint32_t)total)) {
    // RVF 路径
    format = "rvf";
    rvf_parsed_t parsed;
    err = rvf_parse(buf, (uint32_t)total, &parsed);
    // ... 签名验证 ...
    err = wasm_runtime_load(parsed.wasm_data, parsed.wasm_len, &module_id);
    wasm_runtime_set_manifest(module_id, ...);
    err = wasm_runtime_start(module_id);
} else if (rvf_is_raw_wasm(buf, (uint32_t)total)) {
    // 原始 WASM 路径
#ifndef CONFIG_WASM_SKIP_SIGNATURE
    free(buf);
    httpd_resp_send_err(req, HTTPD_403_FORBIDDEN, ...);
    return ESP_FAIL;
#else
    format = "raw";
    err = wasm_runtime_load(buf, (uint32_t)total, &module_id);
    err = wasm_runtime_start(module_id);
#endif
}
```

**签名验证** (行 110-137):
```c
#ifndef CONFIG_WASM_SKIP_SIGNATURE
{
    extern nvs_config_t g_nvs_config;
    if (!g_nvs_config.wasm_pubkey_valid) {
        free(buf);
        httpd_resp_send_err(req, HTTPD_403_FORBIDDEN,
            "wasm_verify enabled but no pubkey in NVS. "
            "Provision with: provision.py --wasm-pubkey <hex>");
        return ESP_FAIL;
    }
    if (parsed.signature == NULL) {
        free(buf);
        httpd_resp_send_err(req, HTTPD_403_FORBIDDEN,
            "RVF has no signature (wasm_verify is enabled)");
        return ESP_FAIL;
    }
    err = rvf_verify_signature(&parsed, buf, g_nvs_config.wasm_pubkey);
    if (err != ESP_OK) {
        free(buf);
        httpd_resp_send_err(req, HTTPD_403_FORBIDDEN,
            "Signature verification failed");
        return ESP_FAIL;
    }
}
#endif
```

**端点注册** (行 366-419):
```c
esp_err_t wasm_upload_register(httpd_handle_t server) {
    httpd_uri_t upload_uri = {
        .uri      = "/wasm/upload",
        .method   = HTTP_POST,
        .handler  = wasm_upload_handler,
    };
    httpd_register_uri_handler(server, &upload_uri);
    
    httpd_uri_t list_uri = {
        .uri      = "/wasm/list",
        .method   = HTTP_GET,
        .handler  = wasm_list_handler,
    };
    httpd_register_uri_handler(server, &list_uri);
    
    // 通配符端点用于 start/stop/delete
    httpd_uri_t start_uri = {
        .uri      = "/wasm/start/*",
        .method   = HTTP_POST,
        .handler  = wasm_start_handler,
    };
    httpd_register_uri_handler(server, &start_uri);
    
    // ... stop, delete
}
```

---

## 5. 依赖与外部交互

### 5.1 头文件依赖
| 头文件 | 用途 |
|--------|------|
| `sdkconfig.h` | Kconfig 配置 (CONFIG_WASM_ENABLE) |
| `wasm_upload.h` | 自身接口 |
| `wasm_runtime.h` | WASM 运行时 API |
| `rvf_parser.h` | RVF 解析和验证 |
| `nvs_config.h` | 全局配置 (g_nvs_config) |
| `<string.h>` | 字符串操作 |
| `<stdio.h>` | snprintf |
| `esp_log.h` | 日志 |
| `esp_heap_caps.h` | PSRAM 分配 |
| `esp_http_server.h` | HTTP 服务器 |

### 5.2 ESP-IDF 组件依赖
- **esp_http_server**: HTTP 服务器框架
- **heap**: PSRAM 分配支持

### 5.3 与 OTA 服务器的集成
```
main.c
├── ota_update_init_ex(&ota_server)  // 创建 HTTP 服务器
├── wasm_runtime_init()              // 初始化 WASM 运行时
└── wasm_upload_register(ota_server) // 在 OTA 服务器上注册 WASM 端点
```

共享服务器配置：
- **端口**: 8032
- **任务**: 独立 HTTP 服务器任务
- **上下文**: 与 OTA 共享同一服务器实例

### 5.4 安全配置来源
```
NVS (通过 nvs_config.h)
├── wasm_verify        // 是否启用签名验证
├── wasm_pubkey[32]    // Ed25519 公钥
└── wasm_pubkey_valid  // 公钥是否有效

Kconfig
└── CONFIG_WASM_SKIP_SIGNATURE  // 编译时跳过签名（开发）
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 大文件上传导致内存耗尽
- **描述**: MAX_UPLOAD_SIZE (~135KB) 的缓冲区在 PSRAM 中分配
- **影响**: 如果 PSRAM 已满，上传会失败
- **缓解**: 优先使用 PSRAM，失败时回退到内部 RAM
- **建议**: 添加流式解析，避免一次性加载整个文件

#### 风险 2: 并发上传冲突
- **描述**: 无互斥保护，并发上传可能冲突
- **影响**: 模块状态不一致
- **缓解**: HTTP 服务器通常是单线程处理请求
- **建议**: 显式添加互斥锁保护关键操作

#### 风险 3: 签名验证绕过
- **描述**: `CONFIG_WASM_SKIP_SIGNATURE` 编译选项可完全禁用验证
- **影响**: 生产固件如意外启用，存在安全风险
- **缓解**: 仅在开发配置中启用
- **建议**: 添加运行时强制验证模式，无法通过配置禁用

#### 风险 4: 无速率限制
- **描述**: 无上传频率限制，可能被滥用
- **影响**: 频繁上传导致 Flash/PSRAM 磨损
- **建议**: 添加上传间隔限制（如每分钟最多 1 次）

### 6.2 边界条件

| 边界条件 | 行为 |
|---------|------|
| content_len = 0 | 返回 400 Bad Request |
| content_len > MAX_UPLOAD_SIZE | 返回 400 Bad Request |
| 无法识别的格式 | 返回 400 Bad Request |
| 无空闲模块槽位 | wasm_runtime_load 返回 ESP_ERR_NO_MEM |
| 模块 ID 越界 | 返回 400 Bad Request |
| 启动已运行模块 | wasm_runtime_start 返回 ESP_ERR_INVALID_STATE |
| 停止已停止模块 | wasm_runtime_stop 返回 ESP_ERR_INVALID_STATE |

### 6.3 改进建议

#### 建议 1: 分块上传支持
```c
// 支持大文件分块上传
POST /wasm/upload/chunk
{
  "session_id": "uuid",
  "chunk_index": 0,
  "total_chunks": 10,
  "data": "base64..."
}

POST /wasm/upload/complete
{
  "session_id": "uuid"
}
```

#### 建议 2: 上传进度回调
```c
// WebSocket 或 SSE 推送上传/加载进度
typedef void (*wasm_upload_progress_cb_t)(int percent, const char *stage);

esp_err_t wasm_upload_set_progress_callback(wasm_upload_progress_cb_t cb);
```

#### 建议 3: 模块回滚
```c
// 保留上一个模块，支持快速回滚
#define WASM_KEEP_PREVIOUS 1

// 回滚接口
POST /wasm/rollback/:id
{
  "status": "ok",
  "action": "rolled_back",
  "previous_version": "1.0.0"
}
```

#### 建议 4: 更细粒度的权限控制
```c
// 基于 Token 的权限控制
typedef enum {
    WASM_PERM_UPLOAD = 1 << 0,
    WASM_PERM_START = 1 << 1,
    WASM_PERM_STOP = 1 << 2,
    WASM_PERM_DELETE = 1 << 3,
    WASM_PERM_LIST = 1 << 4,
} wasm_permission_t;

// 请求头携带 JWT
Authorization: Bearer <jwt_with_wasm_permissions>
```

#### 建议 5: 模块健康检查
```c
// 添加健康检查端点
GET /wasm/health/:id
{
  "module_id": 0,
  "healthy": true,
  "last_frame_ms": 50,
  "error_rate": 0.0,
  "budget_compliance": 0.98
}
```

#### 建议 6: 自动重启策略
```c
// 模块崩溃后自动重启
typedef struct {
    bool auto_restart;
    uint8_t max_restarts;      // 最大重启次数
    uint32_t restart_window_s; // 时间窗口
    uint32_t backoff_ms;       // 退避时间
} wasm_restart_policy_t;
```

### 6.4 测试建议
1. **上传测试**: 各种大小、格式的文件上传
2. **签名测试**: 有效/无效签名、缺失签名的处理
3. **并发测试**: 同时上传多个模块
4. **边界测试**: 空文件、超大文件、损坏文件
5. **安全测试**: 未授权访问、越权操作
6. **压力测试**: 高频上传/删除循环

---

## 7. 相关文档与参考

- `wasm_upload.h`: 接口定义
- `wasm_runtime.c/h`: WASM 运行时
- `rvf_parser.c/h`: RVF 容器解析
- `ota_update.c`: HTTP 服务器创建
- **ADR-040**: Tier 3 WASM 架构
- **ESP-IDF HTTP Server**: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/protocols/esp_http_server.html
