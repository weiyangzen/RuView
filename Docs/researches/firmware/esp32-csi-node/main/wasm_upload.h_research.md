# wasm_upload.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_upload.h` 是 ADR-040 Tier 3 架构的 HTTP 管理接口公共头文件。它定义了 WASM 模块上传和管理端点的注册接口，是 HTTP 服务器与 WASM 运行时之间的桥梁。

### 1.2 架构角色
```
┌─────────────────────────────────────────────────────────────────┐
│                      HTTP 服务器层                               │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    wasm_upload.h                           │  │
│  │  - 端点注册函数声明                                         │  │
│  │  - 与 esp_http_server.h 集成                                │  │
│  └───────────────────────────────────────────────────────────┘  │
│                      ▲                                          │
│          ┌───────────┴───────────┐                              │
│          ▼                       ▼                              │
│  ┌───────────────┐      ┌──────────────┐                       │
│  │ wasm_upload.c │      │ ota_update.c │                       │
│  │   (实现)      │      │ (HTTP 服务器) │                       │
│  └───────────────┘      └──────────────┘                       │
│          │                       ▲                              │
│          └───────────────────────┘                              │
│              (注册到现有服务器)                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责
1. **接口声明**: 声明 WASM 管理端点的注册函数
2. **集成点**: 与 ESP-IDF HTTP Server 集成
3. **模块化设计**: 允许条件编译（CONFIG_WASM_ENABLE）

---

## 2. 功能点目的

### 2.1 API 设计
```c
esp_err_t wasm_upload_register(httpd_handle_t server);
```

**参数**:
- `server`: ESP-IDF HTTP 服务器句柄

**返回值**:
- `ESP_OK`: 注册成功
- `ESP_ERR_INVALID_ARG`: 无效参数

**设计原则**:
- 单一职责: 仅负责注册端点
- 与现有服务器集成: 不创建新服务器
- 幂等性: 多次调用应安全（虽然通常只调用一次）

### 2.2 条件编译支持
```c
#ifndef WASM_UPLOAD_H
#define WASM_UPLOAD_H

#include "esp_err.h"
#include "esp_http_server.h"

esp_err_t wasm_upload_register(httpd_handle_t server);

#endif
```

实现文件中使用:
```c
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

## 3. 具体技术实现

### 3.1 接口极简设计
该头文件遵循**最小接口原则**，仅暴露一个函数：

```c
// 所有复杂性隐藏在实现中
// 调用者只需提供服务器句柄
esp_err_t wasm_upload_register(httpd_handle_t server);
```

### 3.2 依赖类型
```c
#include "esp_err.h"           // ESP-IDF 错误码
#include "esp_http_server.h"   // HTTP 服务器类型定义
```

**设计选择**:
- 使用 ESP-IDF 原生类型
- 不暴露内部实现细节
- 调用者无需了解 WASM 内部结构

---

## 4. 关键代码路径与文件引用

### 4.1 包含关系
```
wasm_upload.h
├── "esp_err.h"
├── "esp_http_server.h"
└── [被以下文件包含]
    ├── wasm_upload.c       // 实现
    ├── main.c              // 启动时调用注册
    └── ota_update.c        // 可能共享服务器
```

### 4.2 调用链
```
main.c / ota_update.c
├── httpd_start(&server)           // 创建 HTTP 服务器
├── ota_update_register(server)    // 注册 OTA 端点
├── wasm_upload_register(server)   // 注册 WASM 端点
│   └── wasm_upload.c: 注册 5 个 URI handler
└── [服务器开始监听端口 8032]
```

### 4.3 服务器共享架构
```
Port 8032 HTTP Server
├── /ota/*          (ota_update.c)
├── /wasm/upload    (wasm_upload.c)
├── /wasm/list      (wasm_upload.c)
├── /wasm/start/*   (wasm_upload.c)
├── /wasm/stop/*    (wasm_upload.c)
└── /wasm/*         (wasm_upload.c - DELETE)
```

---

## 5. 依赖与外部交互

### 5.1 ESP-IDF 依赖
| 头文件 | 用途 |
|--------|------|
| `"esp_err.h"` | `esp_err_t` 错误码类型 |
| `"esp_http_server.h"` | `httpd_handle_t`, `httpd_req_t` 等 |

### 5.2 无直接 WASM 依赖
头文件本身不依赖 WASM 运行时头文件，所有 WASM 相关操作都在实现文件中进行。这提供了良好的**关注点分离**。

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

#### 风险 1: 服务器生命周期管理
- **问题**: 头文件不管理服务器生命周期
- **影响**: 调用者可能在服务器未启动时调用
- **缓解**: 文档说明调用时机

#### 风险 2: 端点冲突
- **问题**: 如果其他模块也注册 `/wasm/*` 端点，可能冲突
- **影响**: 未定义行为
- **缓解**: 命名空间约定，文档说明

#### 风险 3: 无配置接口
- **问题**: 无法运行时配置端点路径
- **影响**: 路径硬编码，不够灵活
- **建议**: 添加配置参数

### 6.2 边界条件

| 场景 | 当前行为 | 评估 |
|------|---------|------|
| server = NULL | 返回 ESP_ERR_INVALID_ARG | 正确 |
| 重复注册 | 可能冲突（ESP-IDF 行为） | 应文档说明 |
| 服务器已停止 | 注册可能失败 | 合理 |
| CONFIG_WASM_ENABLE=0 | 空桩实现，返回 ESP_OK | 正确 |

### 6.3 改进建议

#### 建议 1: 添加配置参数
```c
typedef struct {
    const char *base_path;        // 基础路径，默认 "/wasm"
    uint16_t    max_upload_size;  // 最大上传大小
    bool        require_auth;     // 是否需要认证
    const char *auth_token;       // 认证令牌
} wasm_upload_config_t;

esp_err_t wasm_upload_register_with_config(httpd_handle_t server,
                                            const wasm_upload_config_t *config);
```

#### 建议 2: 注册回调通知
```c
typedef void (*wasm_upload_event_cb_t)(const char *event, 
                                        const char *module_name,
                                        void *user_data);

esp_err_t wasm_upload_register(httpd_handle_t server,
                                wasm_upload_event_cb_t cb,
                                void *user_data);
// 事件: "upload", "start", "stop", "delete", "error"
```

#### 建议 3: 查询注册状态
```c
typedef struct {
    bool registered;
    uint8_t num_endpoints;
    char base_path[32];
} wasm_upload_status_t;

esp_err_t wasm_upload_get_status(wasm_upload_status_t *status);
```

#### 建议 4: 动态注销
```c
esp_err_t wasm_upload_unregister(httpd_handle_t server);
// 支持运行时禁用 WASM 管理
```

#### 建议 5: 健康检查端点
```c
// 自动注册健康检查
GET /wasm/health
// 返回: {"status":"ok","runtime":"enabled","modules":2}
```

### 6.4 文档改进
1. **调用时机**: 明确说明应在服务器启动后调用
2. **线程安全**: 说明是否线程安全
3. **资源占用**: 说明每个端点的内存开销
4. **冲突避免**: 列出所有注册的端点路径
5. **示例代码**: 提供完整的使用示例

### 6.5 使用示例（建议添加）
```c
// 示例: 在 main.c 中使用
void init_wasm_management(void) {
    httpd_handle_t server = NULL;
    httpd_config_t config = HTTPD_DEFAULT_CONFIG();
    config.server_port = 8032;
    
    esp_err_t err = httpd_start(&server, &config);
    if (err != ESP_OK) {
        ESP_LOGE(TAG, "HTTP server start failed");
        return;
    }
    
    // 注册 OTA 端点
    ota_update_register(server);
    
    // 注册 WASM 管理端点
    err = wasm_upload_register(server);
    if (err != ESP_OK) {
        ESP_LOGW(TAG, "WASM upload registration failed");
    }
}
```
