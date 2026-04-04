# wasm_upload.h 深度研究文档

## 1. 场景与职责

### 1.1 定位
`wasm_upload.h` 是 ESP32 CSI 节点固件中 **WASM 模块 HTTP 管理接口（ADR-040）的公共接口头文件**。它声明了将 WASM 管理 REST API 注册到 HTTP 服务器的单一入口点。

### 1.2 核心职责
- **API 声明**：声明 WASM 管理端点注册函数
- **模块边界**：明确与 HTTP 服务器的集成接口
- **依赖声明**：包含 HTTP 服务器类型定义

### 1.3 设计原则
- **单一职责**：仅暴露一个注册函数
- **松耦合**：通过 `httpd_handle_t` 与服务器解耦
- **条件编译**：仅在 `CONFIG_WASM_ENABLE` 时编译实际代码

## 2. 功能点目的

### 2.1 接口功能

| 函数 | 目的 | 调用时机 |
|------|------|----------|
| `wasm_upload_register()` | 注册所有 WASM 管理端点到 HTTP 服务器 | OTA 服务器初始化后 |

### 2.2 集成模式

```
OTA 服务器初始化流程
    │
    ▼
┌─────────────────┐
│ ota_update_init │
│   (Port 8032)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│wasm_upload_register
│    (server)     │
└────────┬────────┘
         │
         ▼
    注册 5 个端点:
    ├── POST   /wasm/upload
    ├── GET    /wasm/list
    ├── POST   /wasm/start/*
    ├── POST   /wasm/stop/*
    └── DELETE /wasm/*
```

## 3. 具体技术实现

### 3.1 头文件完整结构

```c
#ifndef WASM_UPLOAD_H
#define WASM_UPLOAD_H

#include "esp_err.h"
#include "esp_http_server.h"

/**
 * Register WASM management HTTP endpoints on the given server.
 *
 * @param server  HTTP server handle (from OTA init).
 * @return ESP_OK on success.
 */
esp_err_t wasm_upload_register(httpd_handle_t server);

#endif /* WASM_UPLOAD_H */
```

### 3.2 依赖分析

```
wasm_upload.h
├── "esp_err.h"             // ESP 错误码
├── "esp_http_server.h"     // HTTPD 类型定义
│   └── httpd_handle_t
│
└── 被以下文件包含：
    ├── wasm_upload.c       // 自身实现
    └── ota_update.c        // OTA 服务器初始化
```

### 3.3 类型依赖

| 类型 | 来源 | 用途 |
|------|------|------|
| `esp_err_t` | `esp_err.h` | 错误码返回 |
| `httpd_handle_t` | `esp_http_server.h` | HTTP 服务器句柄 |

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
ota_update.c:ota_update_init()
├── httpd_start(&server)           // 创建 HTTP 服务器
├── 注册 OTA 端点
│   └── httpd_register_uri_handler() [OTA 端点]
│
└── wasm_upload_register(server)   // 注册 WASM 端点
    └── wasm_upload.c
        ├── httpd_register_uri_handler(/wasm/upload)
        ├── httpd_register_uri_handler(/wasm/list)
        ├── httpd_register_uri_handler(/wasm/start/*)
        ├── httpd_register_uri_handler(/wasm/stop/*)
        └── httpd_register_uri_handler(/wasm/*)
```

### 4.2 端点详情

| 端点 | 方法 | 处理函数 | 功能 |
|------|------|----------|------|
| `/wasm/upload` | POST | `wasm_upload_handler` | 上传 RVF/WASM |
| `/wasm/list` | GET | `wasm_list_handler` | 列出模块 |
| `/wasm/start/*` | POST | `wasm_start_handler` | 启动模块 |
| `/wasm/stop/*` | POST | `wasm_stop_handler` | 停止模块 |
| `/wasm/*` | DELETE | `wasm_delete_handler` | 卸载模块 |

## 5. 依赖与外部交互

### 5.1 ESP-IDF 依赖
| 头文件 | 组件 | 用途 |
|--------|------|------|
| `"esp_err.h"` | esp_common | 错误码 |
| `"esp_http_server.h"` | esp_http_server | HTTP 服务器类型 |

### 5.2 模块依赖图
```
                    ┌─────────────────┐
                    │  wasm_upload.h  │
                    │   (本头文件)     │
                    └────────┬────────┘
                             │
            ┌────────────────┴────────────────┐
            │                                 │
            ▼                                 ▼
    ┌───────────────┐                 ┌───────────────┐
    │ wasm_upload.c │                 │ ota_update.c  │
    │   (实现)       │                 │   (调用方)     │
    └───────────────┘                 └───────────────┘
            │                                 │
            │    ┌────────────────────────────┘
            │    │
            ▼    ▼
    ┌─────────────────┐
    │ esp_http_server │
    │   (ESP-IDF)     │
    └─────────────────┘
```

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

#### 风险 1：服务器句柄无效
- **问题**：如果传入的 `server` 为 NULL 或未初始化，会导致崩溃
- **当前**：实现中检查 `if (server == NULL) return ESP_ERR_INVALID_ARG`
- **建议**：文档明确说明前置条件

#### 风险 2：重复注册
- **问题**：多次调用可能导致端点重复注册
- **当前**：ESP-IDF HTTP 服务器会覆盖或拒绝重复注册
- **建议**：添加内部状态标记，防止重复注册

### 6.2 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| `server == NULL` | 返回 ESP_ERR_INVALID_ARG | 合理 |
| 端点已存在 | 依赖 ESP-IDF 行为 | 应明确处理 |
| 内存不足 | 注册失败 | 应记录日志 |

### 6.3 改进建议

#### 建议 1：添加注销接口
```c
// 建议添加
esp_err_t wasm_upload_unregister(httpd_handle_t server);
// 支持热重载或清理资源
```

#### 建议 2：添加注册状态查询
```c
// 建议添加
bool wasm_upload_is_registered(void);
// 检查是否已经注册，防止重复注册
```

#### 建议 3：支持配置前缀
```c
// 建议添加
esp_err_t wasm_upload_register_with_prefix(httpd_handle_t server, 
                                            const char *prefix);
// 允许自定义端点前缀，如 "/api/v2/wasm"
```

#### 建议 4：添加中间件支持
```c
// 建议添加
typedef esp_err_t (*wasm_auth_middleware_t)(httpd_req_t *req);

esp_err_t wasm_upload_register_with_auth(httpd_handle_t server,
                                          wasm_auth_middleware_t auth);
// 支持自定义认证中间件
```

### 6.4 文档改进

1. **添加使用示例**：
   ```c
   // 典型集成模式
   httpd_handle_t server = NULL;
   httpd_config_t config = HTTPD_DEFAULT_CONFIG();
   config.server_port = 8032;
   
   esp_err_t err = httpd_start(&server, &config);
   if (err == ESP_OK) {
       // 先注册 OTA 端点
       ota_update_register(server);
       
       // 再注册 WASM 管理端点
       err = wasm_upload_register(server);
       if (err != ESP_OK) {
           ESP_LOGE(TAG, "WASM upload registration failed");
       }
   }
   ```

2. **明确前置条件**：
   - HTTP 服务器必须已启动
   - 服务器端口必须可访问
   - `CONFIG_WASM_ENABLE` 必须启用

3. **添加错误处理指南**：
   - `ESP_OK`：注册成功
   - `ESP_ERR_INVALID_ARG`：服务器句柄无效
   - `ESP_FAIL`：端点注册失败（内存不足或冲突）
