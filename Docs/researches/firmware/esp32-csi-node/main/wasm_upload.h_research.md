# wasm_upload.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_upload.h` 是 **ADR-040** WASM 可编程感知架构的 HTTP 管理接口头文件。它定义了将 WASM 管理 REST API 注册到现有 HTTP 服务器的函数，是连接 HTTP 层和 WASM 运行时层的桥梁。

### 1.2 设计原则
- **最小接口**: 仅暴露一个注册函数，简化集成
- **服务器无关**: 不创建服务器，只注册到现有服务器
- **条件编译**: 通过 `CONFIG_WASM_ENABLE` 控制是否包含功能

### 1.3 架构角色
```
┌─────────────────────────────────────────────────────────────┐
│                    HTTP Server (OTA)                        │
│                    Port 8032                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Existing Endpoints:                                │   │
│  │  - POST /ota/update                                 │   │
│  │  - GET  /ota/status                                 │   │
│  │                                                     │   │
│  │  WASM Endpoints (registered by wasm_upload):        │   │
│  │  - POST /wasm/upload                                │   │
│  │  - GET  /wasm/list                                  │   │
│  │  - POST /wasm/start/:id                             │   │
│  │  - POST /wasm/stop/:id                              │   │
│  │  - DELETE /wasm/:id                                 │   │
│  └─────────────────────────────────────────────────────┘   │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           │ wasm_upload_register(server)
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    wasm_upload.c/h                          │
│              (HTTP 处理函数实现)                             │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    wasm_runtime.c/h                         │
│              (WASM 生命周期管理)                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 API 功能

| 函数 | 用途 | 调用时机 |
|------|------|---------|
| `wasm_upload_register()` | 注册 WASM 管理端点到 HTTP 服务器 | OTA 服务器初始化后 |

### 2.2 端点清单

通过调用 `wasm_upload_register()` 注册的端点：

| 方法 | 端点 | 功能描述 |
|------|------|---------|
| POST | `/wasm/upload` | 上传 RVF 容器或原始 WASM 二进制 |
| GET | `/wasm/list` | 获取所有模块槽位的状态和统计信息 |
| POST | `/wasm/start/:id` | 启动指定 ID 的模块 |
| POST | `/wasm/stop/:id` | 停止指定 ID 的模块 |
| DELETE | `/wasm/:id` | 卸载并释放指定 ID 的模块 |

---

## 3. 具体技术实现

### 3.1 接口定义
```c
/**
 * Register WASM management HTTP endpoints on the given server.
 *
 * @param server  HTTP server handle (from OTA init).
 * @return ESP_OK on success.
 */
esp_err_t wasm_upload_register(httpd_handle_t server);
```

### 3.2 参数分析
| 参数 | 类型 | 说明 |
|------|------|------|
| `server` | `httpd_handle_t` | ESP-IDF HTTP 服务器句柄 |
| 返回值 | `esp_err_t` | ESP_OK 表示成功，其他表示错误 |

### 3.3 设计模式

#### 依赖注入
- 不自行创建 HTTP 服务器
- 接收外部创建的服务器句柄
- 便于与 OTA 服务器共享端口和任务

#### 条件编译
```c
#ifndef WASM_UPLOAD_H
#define WASM_UPLOAD_H

#include "esp_err.h"
#include "esp_http_server.h"

// ... 声明 ...

#endif /* WASM_UPLOAD_H */
```

头文件保护确保：
- 多次包含不会导致重复定义
- 编译单元间的一致性

---

## 4. 关键代码路径与文件引用

### 4.1 包含关系
```
wasm_upload.h
├── "esp_err.h"          // ESP-IDF 错误码
└── "esp_http_server.h"  // HTTP 服务器类型定义
```

### 4.2 被包含关系
```
main.c ───────────────┐
wasm_upload.c ────────┼──► #include "wasm_upload.h"
```

### 4.3 调用链
```
main.c
├── ota_update_init_ex(&ota_server)  // 创建 HTTP 服务器
├── wasm_runtime_init()              // 初始化 WASM 运行时
└── wasm_upload_register(ota_server) // 注册 WASM 端点
    └── (in wasm_upload.c)
        ├── httpd_register_uri_handler() x 5
        │   ├── /wasm/upload
        │   ├── /wasm/list
        │   ├── /wasm/start/*
        │   ├── /wasm/stop/*
        │   └── /wasm/* (DELETE)
        └── ESP_LOGI()  // 记录注册的端点
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖
| 头文件 | 类型 | 用途 |
|--------|------|------|
| `esp_err.h` | ESP-IDF | 错误码类型 (`esp_err_t`, `ESP_OK`) |
| `esp_http_server.h` | ESP-IDF | HTTP 服务器类型 (`httpd_handle_t`) |

### 5.2 ESP-IDF 组件要求
- **esp_http_server**: 必须启用该组件
- 需要在 `idf_component.yml` 或 `CMakeLists.txt` 中声明依赖

### 5.3 与 OTA 模块的关系
```
ota_update.h/c
├── ota_update_init_ex() → 创建 HTTP 服务器
└── 返回 server handle

wasm_upload.h/c
├── wasm_upload_register(server) → 在 server 上注册端点
└── 复用 OTA 的网络配置和任务
```

### 5.4 配置依赖
```
sdkconfig
├── CONFIG_WASM_ENABLE        // 启用 WASM 支持（条件编译）
└── CONFIG_HTTP_SERVER_ENABLE // 启用 HTTP 服务器
```

---

## 6. 风险、边界与改进建议

### 6.1 设计风险

#### 风险 1: 服务器句柄无效
- **问题**: 如果传入的 `server` 为 NULL 或无效句柄
- **影响**: 注册失败，WASM 管理功能不可用
- **缓解**: 实现中检查 `if (server == NULL) return ESP_ERR_INVALID_ARG`
- **建议**: 文档中明确说明必须先初始化 OTA 服务器

#### 风险 2: 端点冲突
- **问题**: 如果其他组件已注册相同 URI
- **影响**: 后注册的处理器覆盖先注册的
- **缓解**: ESP-IDF HTTP 服务器允许覆盖
- **建议**: 添加前缀配置，避免冲突

#### 风险 3: 内存不足
- **问题**: 注册 5 个端点需要分配 URI 处理结构
- **影响**: 在低内存条件下可能失败
- **缓解**: 结构体在栈上分配，不依赖堆
- **建议**: 监控内存使用，必要时减少端点数量

### 6.2 边界条件

| 边界条件 | 预期行为 |
|---------|---------|
| `server == NULL` | 返回 `ESP_ERR_INVALID_ARG` |
| 重复调用 | 重复注册（可能覆盖） |
| 服务器已启动 | 正常注册，立即生效 |
| 服务器未启动 | 注册成功，启动后生效 |
| CONFIG_WASM_ENABLE 未定义 | 编译为空函数或报错 |

### 6.3 改进建议

#### 建议 1: 前缀配置
```c
// 允许配置 URI 前缀，避免冲突
#define WASM_URI_PREFIX "/wasm"
// 或运行时配置
esp_err_t wasm_upload_register_with_prefix(httpd_handle_t server, 
                                            const char *prefix);
// 使用:
// prefix = "/api/v1/wasm" → /api/v1/wasm/upload
```

#### 建议 2: 选择性端点注册
```c
// 只注册需要的端点
typedef struct {
    bool enable_upload;
    bool enable_list;
    bool enable_start_stop;
    bool enable_delete;
} wasm_upload_options_t;

esp_err_t wasm_upload_register_ex(httpd_handle_t server, 
                                   const wasm_upload_options_t *options);
```

#### 建议 3: 注册回调
```c
// 注册完成后回调，用于日志或监控
typedef void (*wasm_upload_registered_cb_t)(const char *uri, 
                                             httpd_method_t method);

esp_err_t wasm_upload_register_with_callback(httpd_handle_t server,
                                              wasm_upload_registered_cb_t cb);
```

#### 建议 4: 卸载接口
```c
// 添加对应的注销函数
esp_err_t wasm_upload_unregister(httpd_handle_t server);

// 用于动态禁用 WASM 管理功能
```

#### 建议 5: 状态查询
```c
// 查询注册状态
typedef struct {
    bool registered;
    uint8_t endpoint_count;
    char base_uri[32];
} wasm_upload_status_t;

esp_err_t wasm_upload_get_status(wasm_upload_status_t *status);
```

### 6.4 文档化建议
```c
/**
 * @file wasm_upload.h
 * @brief ADR-040 — HTTP endpoints for WASM module upload and management.
 * 
 * ## Prerequisites
 * 
 * - HTTP server must be initialized (typically via ota_update_init_ex())
 * - WASM runtime must be initialized (wasm_runtime_init())
 * - CONFIG_WASM_ENABLE must be set in sdkconfig
 * 
 * ## Usage
 * 
 * ```c
 * httpd_handle_t server = NULL;
 * esp_err_t ret = ota_update_init_ex(&server);
 * if (ret == ESP_OK && server != NULL) {
 *     ret = wasm_upload_register(server);
 *     if (ret != ESP_OK) {
 *         ESP_LOGE(TAG, "Failed to register WASM endpoints: %s", 
 *                  esp_err_to_name(ret));
 *     }
 * }
 * ```
 * 
 * ## Security Considerations
 * 
 * - Upload endpoint requires signature verification (unless 
 *   CONFIG_WASM_SKIP_SIGNATURE is set for development)
 * - Ensure proper network isolation in production
 * - Consider adding authentication layer
 * 
 * @see wasm_upload.c for implementation details
 * @see ota_update.h for HTTP server creation
 */
```

---

## 7. 相关文档与参考

- `wasm_upload.c`: 实现文件，包含所有 HTTP 处理函数
- `ota_update.h`: HTTP 服务器创建接口
- `esp_http_server.h`: ESP-IDF HTTP 服务器 API
- **ADR-040**: Tier 3 WASM 可编程感知架构
- **ESP-IDF HTTP Server 文档**: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/protocols/esp_http_server.html
