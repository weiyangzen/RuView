# wasm_upload.c 深度研究文档

## 1. 场景与职责

### 1.1 定位
`wasm_upload.c` 是 ESP32 CSI 节点固件中的 **WASM 模块 HTTP 管理接口**（ADR-040），提供通过 REST API 上传、管理 WASM 模块的能力。它是 Tier 3 可编程传感系统的管理入口，允许远程部署和更新边缘算法。

### 1.2 核心职责
- **模块上传**：接收 RVF 容器或原始 WASM 二进制文件
- **签名验证**：验证 RVF 容器的 Ed25519/SHA-256-HMAC 签名
- **模块生命周期管理**：通过 HTTP 接口启动、停止、卸载模块
- **状态查询**：提供模块列表和状态查询接口
- **格式检测**：自动识别 RVF 容器和原始 WASM 格式

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Management Client                              │
│                    (CLI / Web UI / Mobile App)                         │
└─────────────────────────┬───────────────────────────────────────────────┘
                          │ HTTP POST/GET/DELETE
                          ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         ESP32 CSI Node                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    wasm_upload.c (本模块)                        │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │   │
│  │  │   Upload    │  │    List     │  │ Start/Stop  │             │   │
│  │  │   Handler   │  │   Handler   │  │   Handler   │             │   │
│  │  └──────┬──────┘  └─────────────┘  └─────────────┘             │   │
│  │         │                                                       │   │
│  │         ▼                                                       │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │              HTTP Server (Port 8032)                     │   │   │
│  │  │         (Shared with OTA update server)                  │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                           │                                             │
│                           ▼                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    wasm_runtime.c                                │   │
│  │              (Module lifecycle management)                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

## 2. 功能点目的

### 2.1 REST API 端点

| 方法 | 端点 | 功能 | 请求体 | 响应 |
|------|------|------|--------|------|
| POST | `/wasm/upload` | 上传模块 | RVF 或 WASM 二进制 | JSON 状态 |
| GET | `/wasm/list` | 列出模块 | 无 | JSON 模块数组 |
| POST | `/wasm/start/:id` | 启动模块 | 无 | JSON 状态 |
| POST | `/wasm/stop/:id` | 停止模块 | 无 | JSON 状态 |
| DELETE | `/wasm/:id` | 卸载模块 | 无 | JSON 状态 |

### 2.2 上传格式支持

#### 格式 1：RVF 容器（推荐）
```
┌─────────┬──────────┬─────────────┬────────────┬──────────────┐
│ Header  │ Manifest │ WASM Binary │ Signature  │ Test Vectors │
│ 32 bytes│ 96 bytes │  N bytes    │ 64 bytes   │  M bytes     │
└─────────┴──────────┴─────────────┴────────────┴──────────────┘
```
- **魔数**：`RVF\x01` (0x01465652)
- **签名**：Ed25519/SHA-256-HMAC（可配置跳过）
- **元数据**：模块名称、能力、预算等

#### 格式 2：原始 WASM（仅开发）
- **魔数**：`\0asm` (0x6D736100)
- **限制**：仅在 `CONFIG_WASM_SKIP_SIGNATURE` 时接受
- **用途**：快速迭代开发，不推荐生产使用

### 2.3 签名验证流程

```
上传请求
    │
    ▼
┌─────────────────┐
│ 检测格式（魔数） │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌───────┐  ┌────────┐
│  RVF  │  │ Raw    │
│ 路径  │  │ WASM   │
└───┬───┘  │ 路径   │
    │      └────┬───┘
    │           │
    │      ┌────┴────────────┐
    │      │ CONFIG_WASM_    │
    │      │ SKIP_SIGNATURE? │
    │      └────┬────────────┘
    │      是 ◄─┘ 否
    │      │      │
    │      ▼      ▼
    │   接受    拒绝 403
    │
    ▼
┌─────────────────┐
│ rvf_parse()     │
│ 解析容器        │
└────────┬────────┘
         │
    ┌────┴────────────┐
    ▼                 ▼
┌─────────────────┐  ┌─────────────────┐
│ CONFIG_WASM_    │  │ 验证签名        │
│ SKIP_SIGNATURE? │  │ rvf_verify_     │
└────┬────────────┘  │ signature()     │
是 ◄─┘               └────────┬────────┘
│                      成功 ◄─┘ 失败
│                             │
▼                             ▼
接受                        拒绝 403
```

## 3. 具体技术实现

### 3.1 关键数据结构

```c
/* 最大上传大小计算 */
#define MAX_UPLOAD_SIZE (RVF_HEADER_SIZE + RVF_MANIFEST_SIZE + \
                         WASM_MAX_MODULE_SIZE + RVF_SIGNATURE_LEN + 4096)
// = 32 + 96 + 131072 + 64 + 4096 ≈ 135KB

/* 请求体接收缓冲区（动态分配） */
uint8_t *buf = heap_caps_malloc(req->content_len, MALLOC_CAP_SPIRAM | MALLOC_CAP_8BIT);
```

### 3.2 核心流程

#### 3.2.1 请求体接收流程
```
receive_body(req, out_len)
├── 检查 content_len > 0
├── 检查 content_len <= MAX_UPLOAD_SIZE
├── heap_caps_malloc()  // 优先 PSRAM
│   └── 失败则 malloc() // 回退到普通堆
├── httpd_req_recv() 循环接收
│   └── 处理超时和错误
└── 返回缓冲区指针
```

#### 3.2.2 上传处理流程
```
wasm_upload_handler(req)
├── receive_body(req, &total)
├── 检测格式
│   ├── rvf_is_rvf(buf, total) → RVF 路径
│   └── rvf_is_raw_wasm(buf, total) → Raw WASM 路径
│
├── RVF 路径
│   ├── rvf_parse(buf, total, &parsed)
│   ├── #ifndef CONFIG_WASM_SKIP_SIGNATURE
│   │   ├── 检查 g_nvs_config.wasm_pubkey_valid
│   │   ├── 检查 parsed.signature != NULL
│   │   └── rvf_verify_signature(&parsed, buf, pubkey)
│   ├── wasm_runtime_load(parsed.wasm_data, parsed.wasm_len, &module_id)
│   ├── wasm_runtime_set_manifest(module_id, name, caps, budget)
│   ├── wasm_runtime_start(module_id)
│   └── 构建 JSON 响应
│       └── {"status":"ok","format":"rvf","module_id":N,...}
│
├── Raw WASM 路径（仅 CONFIG_WASM_SKIP_SIGNATURE）
│   ├── wasm_runtime_load(buf, total, &module_id)
│   ├── wasm_runtime_start(module_id)
│   └── 构建 JSON 响应
│       └── {"status":"ok","format":"raw","module_id":N,...}
│
└── 错误处理
    └── httpd_resp_send_err(req, status, msg)
```

#### 3.2.3 模块列表查询流程
```
wasm_list_handler(req)
├── wasm_runtime_get_info(info, &count)
├── 构建 JSON 数组
│   ├── 遍历所有槽位
│   │   ├── state_name(info[i].state)  // 状态转字符串
│   │   ├── 计算 mean_us
│   │   └── 格式化 JSON 对象
│   │       └── {"id":N,"state":"...","name":"...",...}
│   └── 添加元数据 {"loaded":N,"max":M}
└── httpd_resp_send(req, response, pos)
```

### 3.3 关键代码路径

#### 请求体接收（行 43-79）
```c
static uint8_t *receive_body(httpd_req_t *req, int *out_len)
{
    // 大小检查
    if (req->content_len <= 0) {
        httpd_resp_send_err(req, HTTPD_400_BAD_REQUEST, "Empty body");
        return NULL;
    }
    if (req->content_len > MAX_UPLOAD_SIZE) {
        // 返回 400 错误
    }
    
    // PSRAM 优先分配
    uint8_t *buf = heap_caps_malloc(req->content_len, 
                                     MALLOC_CAP_SPIRAM | MALLOC_CAP_8BIT);
    if (buf == NULL) buf = malloc(req->content_len);
    
    // 循环接收
    int total = 0;
    while (total < req->content_len) {
        int received = httpd_req_recv(req, (char *)(buf + total),
                                      req->content_len - total);
        if (received <= 0) {
            if (received == HTTPD_SOCK_ERR_TIMEOUT) continue;
            free(buf);
            return NULL;
        }
        total += received;
    }
    
    *out_len = total;
    return buf;
}
```

#### RVF 上传处理（行 97-173）
```c
if (rvf_is_rvf(buf, (uint32_t)total)) {
    format = "rvf";
    rvf_parsed_t parsed;
    err = rvf_parse(buf, (uint32_t)total, &parsed);
    // ... 错误处理
    
#ifndef CONFIG_WASM_SKIP_SIGNATURE
    // 签名验证
    if (!g_nvs_config.wasm_pubkey_valid) {
        httpd_resp_send_err(req, HTTPD_403_FORBIDDEN,
            "wasm_verify enabled but no pubkey in NVS");
        return ESP_FAIL;
    }
    // ... 签名验证
#endif
    
    // 加载和启动
    err = wasm_runtime_load(parsed.wasm_data, parsed.wasm_len, &module_id);
    wasm_runtime_set_manifest(module_id, parsed.manifest->module_name,
                               parsed.manifest->capabilities,
                               parsed.manifest->max_frame_us);
    err = wasm_runtime_start(module_id);
    
    // 构建响应
    char response[256];
    snprintf(response, sizeof(response),
        "{\"status\":\"ok\",\"format\":\"rvf\","
        "\"module_id\":%u,\"name\":\"%s\","
        "\"wasm_size\":%lu,\"caps\":\"0x%04lx\","
        "\"budget_us\":%lu,\"started\":%s}",
        module_id, parsed.manifest->module_name,
        (unsigned long)parsed.wasm_len,
        (unsigned long)parsed.manifest->capabilities,
        (unsigned long)parsed.manifest->max_frame_us,
        (err == ESP_OK) ? "true" : "false");
    
    free(buf);
    httpd_resp_set_type(req, "application/json");
    httpd_resp_send(req, response, strlen(response));
}
```

#### 模块 ID 解析（行 279-286）
```c
static int parse_module_id_from_uri(const char *uri, const char *prefix)
{
    const char *id_str = uri + strlen(prefix);
    if (*id_str == '\0') return -1;
    int id = atoi(id_str);
    if (id < 0 || id >= WASM_MAX_MODULES) return -1;
    return id;
}
```

#### 端点注册（行 366-419）
```c
esp_err_t wasm_upload_register(httpd_handle_t server)
{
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
    
    // 通配符 URI 用于 start/stop/delete
    httpd_uri_t start_uri = {
        .uri      = "/wasm/start/*",
        .method   = HTTP_POST,
        .handler  = wasm_start_handler,
    };
    httpd_register_uri_handler(server, &start_uri);
    
    // ... stop_uri, delete_uri
}
```

## 4. 关键代码路径与文件引用

### 4.1 文件内函数调用图
```
wasm_upload_register(server)
├── httpd_register_uri_handler() [5 次]
│   ├── /wasm/upload  → wasm_upload_handler
│   ├── /wasm/list    → wasm_list_handler
│   ├── /wasm/start/* → wasm_start_handler
│   ├── /wasm/stop/*  → wasm_stop_handler
│   └── /wasm/*       → wasm_delete_handler
│
wasm_upload_handler(req)
├── receive_body(req, &len)
│   ├── heap_caps_malloc() / malloc()
│   └── httpd_req_recv()
├── rvf_is_rvf() / rvf_is_raw_wasm()
├── RVF 路径:
│   ├── rvf_parse()
│   ├── rvf_verify_signature() [可选]
│   ├── wasm_runtime_load()
│   ├── wasm_runtime_set_manifest()
│   └── wasm_runtime_start()
└── Raw WASM 路径:
    ├── wasm_runtime_load()
    └── wasm_runtime_start()

wasm_list_handler(req)
├── wasm_runtime_get_info()
└── 构建 JSON 响应

wasm_start_handler(req)
├── parse_module_id_from_uri()
└── wasm_runtime_start()

wasm_stop_handler(req)
├── parse_module_id_from_uri()
└── wasm_runtime_stop()

wasm_delete_handler(req)
├── parse_module_id_from_uri()
└── wasm_runtime_unload()
```

### 4.2 外部调用关系

#### 调用方（上游）
| 调用方 | 调用函数 | 场景 |
|--------|----------|------|
| `ota_update.c` | `wasm_upload_register()` | OTA 服务器初始化时 |

#### 被调用方（下游）
| 被调用接口 | 所属模块 | 用途 |
|------------|----------|------|
| `rvf_is_rvf()` | rvf_parser | 格式检测 |
| `rvf_is_raw_wasm()` | rvf_parser | 格式检测 |
| `rvf_parse()` | rvf_parser | RVF 解析 |
| `rvf_verify_signature()` | rvf_parser | 签名验证 |
| `wasm_runtime_load()` | wasm_runtime | 模块加载 |
| `wasm_runtime_start()` | wasm_runtime | 模块启动 |
| `wasm_runtime_stop()` | wasm_runtime | 模块停止 |
| `wasm_runtime_unload()` | wasm_runtime | 模块卸载 |
| `wasm_runtime_get_info()` | wasm_runtime | 状态查询 |
| `wasm_runtime_set_manifest()` | wasm_runtime | 应用清单 |
| `httpd_*` | ESP-IDF HTTP Server | HTTP 处理 |

## 5. 依赖与外部交互

### 5.1 头文件依赖
```c
#include "sdkconfig.h"            // Kconfig 配置
#include "wasm_upload.h"          // 自身头文件

#if defined(CONFIG_WASM_ENABLE)
#include "wasm_runtime.h"         // WASM 运行时 API
#include "rvf_parser.h"           // RVF 解析
#include "nvs_config.h"           // g_nvs_config

#include <string.h>
#include <stdio.h>
#include "esp_log.h"
#include "esp_heap_caps.h"
#endif
```

### 5.2 配置依赖（Kconfig）
| 配置项 | 说明 | 影响 |
|--------|------|------|
| `CONFIG_WASM_ENABLE` | 启用 WASM 支持 | 整个模块的条件编译 |
| `CONFIG_WASM_SKIP_SIGNATURE` | 跳过签名验证 | 开发模式，安全风险 |

### 5.3 全局变量依赖
```c
extern nvs_config_t g_nvs_config;  // 来自 main.c
// 用于访问 wasm_pubkey, wasm_pubkey_valid
```

### 5.4 模块依赖图
```
                        ┌─────────────────┐
                        │  wasm_upload.c  │
                        │   (本模块)       │
                        └────────┬────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                        │                        │
        ▼                        ▼                        ▼
┌───────────────┐       ┌───────────────┐       ┌───────────────┐
│ wasm_runtime.h│       │ rvf_parser.h  │       │  nvs_config.h │
│   (运行时)     │       │  (RVF 解析)    │       │  (全局配置)    │
└───────────────┘       └───────────────┘       └───────────────┘
        │                        │                        │
        │                        ▼                        │
        │               ┌───────────────┐                 │
        │               │  ota_update.c │                 │
        │               │ (HTTP 服务器)  │                 │
        │               └───────────────┘                 │
        │                                                 │
        └─────────────────────────────────────────────────┘
                          │
                          ▼
                   ┌───────────────┐
                   │    main.c     │
                   │ (g_nvs_config) │
                   └───────────────┘
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：内存耗尽攻击
- **描述**：上传超大文件可能导致内存分配失败
- **缓解**：检查 `MAX_UPLOAD_SIZE` 限制（~135KB）
- **残余风险**：并发上传可能耗尽 PSRAM

#### 风险 2：签名绕过
- **描述**：`CONFIG_WASM_SKIP_SIGNATURE` 允许无签名上传
- **缓解**：仅用于开发，生产环境必须禁用
- **残余风险**：配置错误可能导致安全漏洞

#### 风险 3：公钥未配置
- **描述**：启用验证但未配置公钥时，所有上传被拒绝
- **缓解**：清晰的错误消息提示配置方法
- **建议**：添加配置向导或自动密钥生成

#### 风险 4：URI 解析漏洞
- **描述**：`parse_module_id_from_uri` 使用简单字符串操作
- **当前**：检查范围 `0 <= id < WASM_MAX_MODULES`
- **风险**：非数字 ID 可能导致未定义行为

### 6.2 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| `content_len == 0` | 返回 400 | 合理 |
| `content_len > MAX_UPLOAD_SIZE` | 返回 400 | 合理 |
| 内存分配失败 | 返回 500 | 合理 |
| 接收超时 | 重试 | 合理 |
| URI ID 非数字 | atoi 返回 0 | 应明确拒绝 |
| ID 超出范围 | 返回 400 | 合理 |
| 模块不存在 | 返回 400 | 合理 |

### 6.3 改进建议

#### 建议 1：添加上传进度支持
```c
// 建议添加
esp_err_t wasm_upload_handler_chunked(httpd_req_t *req);
// 支持分块上传，大文件不会阻塞内存
```

#### 建议 2：添加上传配额限制
```c
// 建议添加
#define WASM_MAX_UPLOADS_PER_HOUR 10
// 防止频繁上传导致 Flash 磨损
```

#### 建议 3：添加模块回滚
```c
// 建议添加
esp_err_t wasm_upload_rollback(httpd_req_t *req);
// 回滚到上一个稳定版本
```

#### 建议 4：增强安全头
```c
// 建议添加
httpd_resp_set_hdr(req, "X-Content-Type-Options", "nosniff");
httpd_resp_set_hdr(req, "X-Frame-Options", "DENY");
// 添加 CSRF 保护令牌
```

#### 建议 5：添加审计日志
```c
// 建议添加
typedef struct {
    uint32_t timestamp;
    char action[16];      // "upload", "start", "stop", "delete"
    uint8_t module_id;
    char module_name[32];
    uint32_t ip_addr;     // 客户端 IP
} wasm_audit_log_entry_t;
// 记录所有管理操作到 NVS
```

#### 建议 6：支持模块依赖自动安装
```c
// 建议添加
// RVF 清单添加依赖列表
typedef struct {
    char module_name[32];
    uint32_t min_version;
} wasm_dependency_t;

// 上传时自动检查并提示安装依赖
```

#### 建议 7：添加健康检查端点
```c
// 建议添加
static esp_err_t wasm_health_handler(httpd_req_t *req)
{
    // 返回 WASM 运行时健康状态
    // {"status":"healthy","modules_running":2,"memory_available":65536}
}
```

### 6.4 测试建议
1. **安全测试**：
   - 尝试上传超大文件
   - 尝试绕过签名验证
   - 尝试上传恶意构造的 WASM

2. **功能测试**：
   - RVF 和 Raw WASM 上传
   - 签名验证通过和失败场景
   - 模块生命周期管理

3. **性能测试**：
   - 并发上传测试
   - 大文件上传性能
   - 内存使用监控

4. **边界测试**：
   - 最大模块数限制
   - URI 边界情况
   - 网络中断恢复
