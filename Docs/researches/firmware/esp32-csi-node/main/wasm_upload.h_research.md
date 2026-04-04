# wasm_upload.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_upload.h` 是 ESP32 CSI 节点中 **WASM 模块上传和管理模块的公共接口头文件**（ADR-040）。它定义了 HTTP 端点注册函数，是 `main.c` 初始化 WASM 上传功能的唯一入口点。

### 1.2 设计原则
- **极简接口**: 仅暴露一个注册函数，降低集成复杂度
- **依赖注入**: 接收 HTTP 服务器句柄，复用现有基础设施
- **条件编译**: 通过 `CONFIG_WASM_ENABLE` 控制功能开关

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            软件分层架构                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Application Layer (main.c)                                                 │
│                              │                                               │
│                              ▼                                               │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                    wasm_upload.h (本文件 - 接口定义)                   │ │
│  │                                                                        │ │
│  │  wasm_upload_register(httpd_handle_t server)                           │ │
│  │                                                                        │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                              │                                               │
│                              ▼                                               │
│  Implementation Layer (wasm_upload.c)                                       │
│                              │                                               │
│                              ▼                                               │
│  ESP HTTP Server (ESP-IDF)                                                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能

| 元素 | 目的 | 说明 |
|------|------|------|
| `wasm_upload_register()` | 注册 HTTP 端点 | 在现有服务器上添加 WASM 管理路由 |
| `httpd_handle_t` | HTTP 服务器句柄 | 复用 OTA 服务器，避免端口冲突 |
| `CONFIG_WASM_ENABLE` | 功能开关 | 条件编译控制代码包含 |

### 2.2 设计决策分析

#### 2.2.1 单函数接口设计
```c
// 极简接口：只需一个函数即可完成集成
esp_err_t wasm_upload_register(httpd_handle_t server);
```
- **原因**: 降低调用方集成复杂度
- **实现**: 内部注册 5 个 URI 处理器
- **依赖**: 调用方需先初始化 HTTP 服务器

#### 2.2.2 服务器复用设计
```c
// 复用 OTA HTTP 服务器（端口 8032）
httpd_handle_t ota_server = NULL;
ota_update_init_ex(&ota_server);
wasm_upload_register(ota_server);  // 在同一服务器上添加端点
```
- **优势**: 避免多端口管理，减少资源占用
- **约束**: 必须在 OTA 服务器初始化后调用

---

## 3. 具体技术实现

### 3.1 接口定义

```c
#ifndef WASM_UPLOAD_H
#define WASM_UPLOAD_H

#include "esp_err.h"
#include "esp_http_server.h"

/**
 * Register WASM management HTTP endpoints on the given server.
 *
 * Registers the following endpoints:
 *   POST   /wasm/upload    - Upload a .wasm binary (max 128 KB)
 *   GET    /wasm/list      - List loaded modules with status
 *   POST   /wasm/start/:id - Start a loaded module
 *   POST   /wasm/stop/:id  - Stop a running module
 *   DELETE /wasm/:id       - Unload a module
 *
 * @param server  HTTP server handle (from OTA init).
 * @return ESP_OK on success.
 */
esp_err_t wasm_upload_register(httpd_handle_t server);

#endif /* WASM_UPLOAD_H */
```

### 3.2 参数说明

| 参数 | 类型 | 约束 | 说明 |
|------|------|------|------|
| `server` | `httpd_handle_t` | 非 NULL | 已初始化的 HTTP 服务器句柄 |
| 返回值 | `esp_err_t` | ESP_OK / ESP_ERR_INVALID_ARG | 注册结果 |

### 3.3 内部端点映射

调用 `wasm_upload_register()` 后，以下端点被注册：

```c
// 在 wasm_upload.c 中实现的内部映射
httpd_uri_t upload_uri = {
    .uri      = "/wasm/upload",
    .method   = HTTP_POST,
    .handler  = wasm_upload_handler,
};

httpd_uri_t list_uri = {
    .uri      = "/wasm/list",
    .method   = HTTP_GET,
    .handler  = wasm_list_handler,
};

httpd_uri_t start_uri = {
    .uri      = "/wasm/start/*",
    .method   = HTTP_POST,
    .handler  = wasm_start_handler,
};

httpd_uri_t stop_uri = {
    .uri      = "/wasm/stop/*",
    .method   = HTTP_POST,
    .handler  = wasm_stop_handler,
};

httpd_uri_t delete_uri = {
    .uri      = "/wasm/*",
    .method   = HTTP_DELETE,
    .handler  = wasm_delete_handler,
};
```

---

## 4. 关键代码路径与文件引用

### 4.1 包含关系图

```
wasm_upload.h
    │
    ├── "esp_err.h"          // ESP-IDF 错误码
    ├── "esp_http_server.h"  // HTTP 服务器 API
    │
    └── 被以下文件包含:
        ├── wasm_upload.c       // 实现文件
        └── main.c              // 系统初始化
```

### 4.2 使用示例

#### 4.2.1 标准集成（main.c）
```c
// main.c
#include "wasm_upload.h"

void app_main(void) {
    // 初始化 OTA HTTP 服务器
    httpd_handle_t ota_server = NULL;
    esp_err_t ota_ret = ota_update_init_ex(&ota_server);
    
    if (ota_ret == ESP_OK) {
        // 初始化 WASM 运行时
        esp_err_t wasm_ret = wasm_runtime_init();
        if (wasm_ret == ESP_OK) {
            // 注册 WASM 上传端点
            wasm_upload_register(ota_server);
            ESP_LOGI(TAG, "WASM upload endpoints registered");
        }
    }
}
```

#### 4.2.2 条件编译使用
```c
// 如果 CONFIG_WASM_ENABLE 未设置，wasm_upload_register 为空操作
#ifdef CONFIG_WASM_ENABLE
    wasm_upload_register(ota_server);
#else
    ESP_LOGW(TAG, "WASM upload disabled");
#endif
```

---

## 5. 依赖与外部交互

### 5.1 头文件依赖

| 头文件 | 来源 | 用途 |
|--------|------|------|
| `esp_err.h` | ESP-IDF | `esp_err_t` 错误码类型 |
| `esp_http_server.h` | ESP-IDF | `httpd_handle_t` 和 HTTP 服务器 API |

### 5.2 模块间依赖

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            模块依赖图                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                    wasm_upload.h                                       │ │
│  │              (本文件 - 接口定义)                                        │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│           ▲              ▲                                                   │
│           │              │                                                   │
│  ┌────────┴──────┐ ┌─────┴────────┐                                         │
│  │  main.c       │ │ wasm_upload.c│                                         │
│  │  (调用方)      │ │  (实现)      │                                         │
│  └───────────────┘ └──────────────┘                                         │
│                         │                                                    │
│                         ▼                                                    │
│              ┌─────────────────────┐                                        │
│              │  ESP HTTP Server    │                                        │
│              │  (ESP-IDF)          │                                        │
│              └─────────────────────┘                                        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5.3 配置系统集成

```c
// sdkconfig 中的 WASM 配置
CONFIG_WASM_ENABLE=y                    // 启用 WASM 功能

// 代码中的条件编译（wasm_upload.c）
#if defined(CONFIG_WASM_ENABLE)
    // 完整实现
#else
    // 空桩实现
    esp_err_t wasm_upload_register(httpd_handle_t server) {
        (void)server;
        ESP_LOGW("wasm_upload", "WASM upload disabled");
        return ESP_OK;
    }
#endif
```

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

| 风险 | 描述 | 建议 |
|------|------|------|
| 无返回值检查 | 调用方可能忽略注册失败 | 文档强调检查返回值 |
| 服务器句柄无效 | 传入 NULL 或未初始化句柄 | 内部添加 NULL 检查 |
| 重复注册 | 同一服务器多次调用 | 内部添加已注册检查或幂等设计 |

### 6.2 边界条件

1. **服务器句柄**: 必须为有效的 `httpd_handle_t`，NULL 会导致错误
2. **调用时机**: 必须在 HTTP 服务器启动后调用
3. **端点冲突**: 如果 `/wasm/*` 路径已被占用，注册会失败

### 6.3 改进建议

#### 6.3.1 API 增强
```c
// 建议添加：反注册功能（用于动态启停）
esp_err_t wasm_upload_unregister(httpd_handle_t server);

// 建议添加：配置选项
typedef struct {
    uint16_t max_upload_size;      // 最大上传大小
    uint8_t require_signature;     // 是否要求签名
    uint32_t rate_limit_ms;        // 上传速率限制
} wasm_upload_config_t;

esp_err_t wasm_upload_register_with_config(httpd_handle_t server, 
                                           const wasm_upload_config_t *config);
```

#### 6.3.2 错误码细化
```c
// 建议添加：更详细的错误码
typedef enum {
    WASM_UPLOAD_OK = 0,
    WASM_UPLOAD_ERR_INVALID_SERVER,
    WASM_UPLOAD_ERR_ALREADY_REGISTERED,
    WASM_UPLOAD_ERR_NO_MEMORY,
    WASM_UPLOAD_ERR_URI_CONFLICT,
} wasm_upload_err_t;
```

---

## 7. 相关文档

- **ADR-040**: WASM Programmable Sensing 架构决策
- **wasm_upload.c**: 实现文件
- **esp_http_server.h**: ESP-IDF HTTP 服务器 API

---

## 8. 总结

`wasm_upload.h` 是一个设计极简的模块接口头文件，仅暴露一个注册函数 `wasm_upload_register()`。这种设计降低了集成复杂度，同时通过依赖注入模式复用了现有的 HTTP 服务器基础设施。对于需要 WASM 热更新功能的 ESP32 CSI 节点，这是集成上传功能的唯一入口点。

主要特点：
- ✅ 极简单函数接口
- ✅ 复用现有 HTTP 服务器
- ✅ 条件编译支持
- ⚠️ 无反注册功能
- ⚠️ 无配置选项
