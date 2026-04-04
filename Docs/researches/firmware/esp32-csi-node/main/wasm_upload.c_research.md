# wasm_upload.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_upload.c` 是 ADR-040 Tier 3 架构的 HTTP 管理接口实现，提供 RESTful API 用于 WASM 模块的上传、查询、启动、停止和卸载。它是固件与外部世界交互的桥梁，使远程部署和管理感知算法成为可能。

### 1.2 架构位置
```
┌─────────────────────────────────────────────────────────────────────┐
│                         外部客户端                                   │
│  (CLI 工具、Web 界面、自动化部署系统)                                  │
└───────────────────────────┬─────────────────────────────────────────┘
                            │ HTTP POST/GET/DELETE
                            │ Port 8032 (与 OTA 共享)
┌───────────────────────────▼─────────────────────────────────────────┐
│                         wasm_upload.c                                │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  HTTP 端点:                                                    │  │
│  │  - POST   /wasm/upload    ← 上传 RVF 或原始 WASM               │  │
│  │  - GET    /wasm/list      ← 查询模块列表                       │  │
│  │  - POST   /wasm/start/:id ← 启动模块                           │  │
│  │  - POST   /wasm/stop/:id  ← 停止模块                           │  │
│  │  - DELETE /wasm/:id       ← 卸载模块                           │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                              │                                       │
│                              ▼                                       │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    wasm_runtime.c                              │  │
│  │              (模块加载/启动/停止/卸载)                          │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                              │                                       │
│                              ▼                                       │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    rvf_parser.c                                │  │
│  │              (RVF 解析和签名验证)                               │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责
1. **文件上传处理**: 接收 HTTP POST 请求，解析请求体
2. **格式识别**: 区分 RVF 容器和原始 WASM 二进制
3. **安全验证**: Ed25519 签名验证（生产环境强制）
4. **模块生命周期管理**: 通过 HTTP API 控制模块状态
5. **状态查询**: 提供模块列表和详细信息的 JSON 接口

---

## 2. 功能点目的

### 2.1 HTTP 端点概览

| 方法 | 路径 | 功能 | 响应格式 |
|------|------|------|---------|
| POST | `/wasm/upload` | 上传模块 | JSON |
| GET | `/wasm/list` | 列出所有模块 | JSON |
| POST | `/wasm/start/:id` | 启动指定模块 | JSON |
| POST | `/wasm/stop/:id` | 停止指定模块 | JSON |
| DELETE | `/wasm/:id` | 卸载指定模块 | JSON |

### 2.2 上传格式支持

#### 格式 1: RVF 容器（推荐）
```
[Header: 32 bytes] [Manifest: 96 bytes] [WASM payload: N bytes]
[Ed25519 signature: 64 bytes] [Test vectors: M bytes]
```
- **魔数**: `RVF\x01` (0x01465652)
- **安全**: 强制签名验证（除非 CONFIG_WASM_SKIP_SIGNATURE）
- **元数据**: 模块名称、能力、预算等

#### 格式 2: 原始 WASM（仅开发）
- **魔数**: `\0asm` (0x6D736100)
- **限制**: 仅在 `CONFIG_WASM_SKIP_SIGNATURE` 时允许
- **用途**: 快速迭代开发，不用于生产

### 2.3 签名验证流程
```c
#ifndef CONFIG_WASM_SKIP_SIGNATURE
    // 1. 检查 NVS 中是否有公钥
    if (!g_nvs_config.wasm_pubkey_valid) {
        return 403 Forbidden;
    }
    // 2. 检查 RVF 是否包含签名
    if (parsed.signature == NULL) {
        return 403 Forbidden;
    }
    // 3. 验证签名
    err = rvf_verify_signature(&parsed, buf, g_nvs_config.wasm_pubkey);
    if (err != ESP_OK) {
        return 403 Forbidden;
    }
#endif
```

### 2.4 自动启动流程
上传成功后自动：
1. 调用 `wasm_runtime_load()` 加载模块
2. 调用 `wasm_runtime_set_manifest()` 应用清单
3. 调用 `wasm_runtime_start()` 启动模块

---

## 3. 具体技术实现

### 3.1 请求体接收
```c
static uint8_t *receive_body(httpd_req_t *req, int *out_len)
{
    // 1. 检查 content_len
    if (req->content_len <= 0) return NULL;
    if (req->content_len > MAX_UPLOAD_SIZE) return NULL;
    
    // 2. 分配 PSRAM（优先）或堆内存
    uint8_t *buf = heap_caps_malloc(req->content_len, MALLOC_CAP_SPIRAM);
    if (buf == NULL) buf = malloc(req->content_len);
    
    // 3. 循环接收直到完整
    while (total < req->content_len) {
        received = httpd_req_recv(req, buf + total, remaining);
        if (received <= 0) {
            if (received == HTTPD_SOCK_ERR_TIMEOUT) continue;
            free(buf);
            return NULL;
        }
        total += received;
    }
}
```

### 3.2 上传处理流程
```c
static esp_err_t wasm_upload_handler(httpd_req_t *req)
{
    // 1. 接收请求体
    buf = receive_body(req, &total);
    
    // 2. 格式检测
    if (rvf_is_rvf(buf, total)) {
        // ── RVF 路径 ──
        rvf_parse(buf, total, &parsed);
        
        // 签名验证 (除非 CONFIG_WASM_SKIP_SIGNATURE)
        #ifndef CONFIG_WASM_SKIP_SIGNATURE
            verify_signature(&parsed, buf, pubkey);
        #endif
        
        // 加载和启动
        wasm_runtime_load(parsed.wasm_data, parsed.wasm_len, &module_id);
        wasm_runtime_set_manifest(module_id, parsed.manifest->module_name, ...);
        wasm_runtime_start(module_id);
        
        // 返回成功响应
        return JSON response;
        
    } else if (rvf_is_raw_wasm(buf, total)) {
        // ── 原始 WASM 路径 ──
        #ifndef CONFIG_WASM_SKIP_SIGNATURE
            return 403 Forbidden;  // 生产环境拒绝
        #else
            wasm_runtime_load(buf, total, &module_id);
            wasm_runtime_start(module_id);
            return JSON response;
        #endif
    } else {
        return 400 Bad Request;  // 未知格式
    }
}
```

### 3.3 模块列表响应格式
```json
{
  "modules": [
    {
      "id": 0,
      "state": "running",
      "name": "presence_detector",
      "binary_size": 45231,
      "caps": "0x003F",
      "frame_count": 12345,
      "event_count": 678,
      "error_count": 0,
      "mean_us": 5234,
      "max_us": 8921,
      "budget_us": 10000,
      "budget_faults": 0
    }
  ],
  "loaded": 1,
  "max": 4
}
```

### 3.4 URI 解析
```c
static int parse_module_id_from_uri(const char *uri, const char *prefix)
{
    // 例如: uri = "/wasm/start/2", prefix = "/wasm/start/"
    const char *id_str = uri + strlen(prefix);  // "2"
    int id = atoi(id_str);  // 2
    if (id < 0 || id >= WASM_MAX_MODULES) return -1;
    return id;
}
```

### 3.5 端点注册
```c
esp_err_t wasm_upload_register(httpd_handle_t server)
{
    // 精确匹配端点
    httpd_register_uri_handler(server, &upload_uri);   // POST /wasm/upload
    httpd_register_uri_handler(server, &list_uri);     // GET /wasm/list
    
    // 通配符端点 (ID 从 URI 解析)
    httpd_register_uri_handler(server, &start_uri);    // POST /wasm/start/*
    httpd_register_uri_handler(server, &stop_uri);     // POST /wasm/stop/*
    httpd_register_uri_handler(server, &delete_uri);   // DELETE /wasm/*
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用关系
```
wasm_upload.c
├── receive_body(req, &len)
│   ├── httpd_req_recv()          // ESP-IDF HTTP Server
│   └── heap_caps_malloc()        // PSRAM 分配
│
├── wasm_upload_handler()
│   ├── receive_body()
│   ├── rvf_is_rvf() / rvf_is_raw_wasm()
│   ├── rvf_parse()               // rvf_parser.c
│   ├── rvf_verify_signature()    // rvf_parser.c (条件编译)
│   ├── wasm_runtime_load()       // wasm_runtime.c
│   ├── wasm_runtime_set_manifest() // wasm_runtime.c
│   └── wasm_runtime_start()      // wasm_runtime.c
│
├── wasm_list_handler()
│   ├── wasm_runtime_get_info()   // wasm_runtime.c
│   └── 构建 JSON 响应
│
├── wasm_start_handler()
│   ├── parse_module_id_from_uri()
│   └── wasm_runtime_start()
│
├── wasm_stop_handler()
│   └── wasm_runtime_stop()
│
├── wasm_delete_handler()
│   └── wasm_runtime_unload()
│
└── wasm_upload_register(server)
    └── httpd_register_uri_handler()  // 注册所有端点
```

### 4.2 被调用方
| 调用者文件 | 调用函数 | 场景 |
|-----------|---------|------|
| `ota_update.c` (可能) | `wasm_upload_register()` | OTA 服务器初始化后注册 WASM 端点 |
| `main.c` | `wasm_upload_register()` | 系统启动时注册端点 |

### 4.3 依赖的头文件
```c
#include "sdkconfig.h"           // 编译配置
#include "wasm_upload.h"         // 自身接口
#include "wasm_runtime.h"        // WASM 运行时 API
#include "rvf_parser.h"          // RVF 解析
#include "nvs_config.h"          // 全局配置 (公钥)
#include "esp_log.h"
#include "esp_heap_caps.h"       // PSRAM 分配
#include "esp_http_server.h"     // HTTP Server API
```

---

## 5. 依赖与外部交互

### 5.1 外部系统交互
| 系统 | 交互方式 | 用途 |
|------|---------|------|
| HTTP 客户端 | HTTP/1.1 | 接收上传请求 |
| WASM 运行时 | 函数调用 | 模块生命周期管理 |
| RVF 解析器 | 函数调用 | 格式解析和签名验证 |
| NVS 配置 | 全局变量 | 获取 Ed25519 公钥 |
| PSRAM | heap_caps_malloc | 大文件缓冲 |

### 5.2 安全依赖
```c
// 从 nvs_config 获取的公钥
extern nvs_config_t g_nvs_config;
g_nvs_config.wasm_pubkey[32]       // Ed25519 公钥
g_nvs_config.wasm_pubkey_valid     // 公钥是否有效
```

### 5.3 配置宏
```c
// 最大上传大小计算
#define MAX_UPLOAD_SIZE (RVF_HEADER_SIZE + RVF_MANIFEST_SIZE + \
                         WASM_MAX_MODULE_SIZE + RVF_SIGNATURE_LEN + 4096)
// 约 32 + 96 + 131072 + 64 + 4096 = 135 KB
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 大文件 DoS
- **问题**: 单个大文件上传可能耗尽 PSRAM
- **缓解**: `MAX_UPLOAD_SIZE` 限制 (~135KB)
- **残余风险**: 并发上传可能耗尽内存

#### 风险 2: 签名绕过
- **问题**: `CONFIG_WASM_SKIP_SIGNATURE` 可能意外启用
- **影响**: 恶意模块可任意加载
- **缓解**: 生产构建应强制禁用此选项

#### 风险 3: 公钥未配置
- **问题**: 首次部署时可能忘记配置公钥
- **影响**: 合法模块无法上传
- **错误信息**: "Provision with: provision.py --wasm-pubkey <hex>"

#### 风险 4: 无身份验证
- **问题**: HTTP 端点无身份验证
- **影响**: 网络内任何人可管理模块
- **缓解**: 依赖 WiFi 网络安全，建议添加 Token

#### 风险 5: 内存泄漏
- **问题**: 上传失败时 `buf` 释放路径复杂
- **代码审查**: 每个错误返回前都调用 `free(buf)`

### 6.2 边界条件

| 边界条件 | 当前行为 | 评估 |
|---------|---------|------|
| content_len = 0 | 400 Bad Request | 正确 |
| content_len > MAX_UPLOAD_SIZE | 400 Bad Request | 正确 |
| 接收超时 | 重试，最终 500 | 合理 |
| 无效模块 ID | 400 Bad Request | 正确 |
| 模块不存在时操作 | 400 (由 runtime 返回) | 合理 |
| 并发上传 | 无限制，可能冲突 | 应添加锁 |

### 6.3 改进建议

#### 建议 1: 添加身份验证
```c
// 从 Header 验证 Token
static bool verify_auth_token(httpd_req_t *req) {
    char token[64];
    httpd_req_get_hdr_value_str(req, "X-Auth-Token", token, sizeof(token));
    return strcmp(token, g_nvs_config.admin_token) == 0;
}
```

#### 建议 2: 分块上传支持
```c
// 支持大文件分块上传
POST /wasm/upload/chunk/:session_id
// 最后一块时组装并验证
```

#### 建议 3: 上传进度反馈
```c
// WebSocket 或 SSE 推送进度
// 或支持 Expect: 100-continue
```

#### 建议 4: 模块依赖管理
```c
// 清单中声明依赖的其他模块
// 自动加载依赖
typedef struct {
    char depends_on[4][32];  // 依赖的模块名称
} rvf_manifest_v2_t;
```

#### 建议 5: 回滚机制
```c
// 保留上一个模块版本
POST /wasm/rollback/:id  // 回滚到上一版本
```

#### 建议 6: 更详细的错误信息
```c
// 当前仅返回错误码
// 建议添加详细诊断信息
{
  "status": "error",
  "code": "SIGNATURE_INVALID",
  "message": "Ed25519 signature verification failed",
  "details": "Key fingerprint: a1b2c3..."
}
```

#### 建议 7: 速率限制
```c
// 防止暴力破解签名
static uint32_t s_upload_attempts = 0;
static int64_t s_last_upload_time = 0;

if (now - s_last_upload_time < 1000000) {  // 1 秒内
    if (++s_upload_attempts > 5) {
        return 429 Too Many Requests;
    }
}
```

### 6.4 测试建议
1. **安全测试**: 尝试上传无效签名、篡改的 RVF
2. **压力测试**: 并发上传多个大文件
3. **边界测试**: 正好 128KB、129KB 的 WASM
4. **故障恢复**: 上传中断后系统状态
5. **格式测试**: 各种畸形 RVF 和 WASM
