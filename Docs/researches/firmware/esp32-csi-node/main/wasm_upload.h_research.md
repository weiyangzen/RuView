# wasm_upload.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_upload.h` 是 ESP32 CSI 节点 **WASM 模块 HTTP 管理接口**（ADR-040）的公共接口头文件。它声明了在 OTA HTTP 服务器上注册 WASM 管理端点的函数，支持通过 REST API 上传和控制 WASM 传感模块。

### 1.2 架构位置
```
┌─────────────────────────────────────────────────────────────────────┐
│                         模块依赖关系                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   main.c ────────▶ wasm_upload.h ────────▶ wasm_upload.c           │
│   (初始化调用)      (公共接口)              (HTTP 处理实现)          │
│                                                                     │
│   ota_update.c ────────▶ (提供 httpd_handle_t)                     │
│   (HTTP 服务器)                                                      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责
- **接口抽象**：隐藏 HTTP 端点注册的具体实现
- **依赖声明**：包含 ESP-IDF HTTP Server 头文件
- **单一职责**：仅声明 `wasm_upload_register()` 函数

---

## 2. 功能点目的

### 2.1 接口设计目标

| 接口 | 目的 | 调用时机 |
|------|------|----------|
| `wasm_upload_register()` | 在 OTA HTTP 服务器上注册 WASM 管理端点 | main.c 初始化阶段 |

### 2.2 集成流程
```
┌─────────────────┐     ┌─────────────────────┐     ┌─────────────────┐
│   main.c        │────▶│ wasm_upload_register│────▶│  HTTP Server    │
│                 │     │   (ota_server)      │     │  (Port 8032)    │
│ 1. 初始化 OTA   │     │                     │     │                 │
│ 2. 获取句柄     │     │ 注册以下端点:       │     │ + /wasm/upload  │
│ 3. 调用注册     │     │ - /wasm/upload      │     │ + /wasm/list    │
│                │     │ - /wasm/list        │     │ + /wasm/start/* │
│                │     │ - /wasm/start/*     │     │ + /wasm/stop/*  │
│                │     │ - /wasm/stop/*      │     │ + /wasm/* (DEL) │
│                │     │ - /wasm/* (DELETE)  │     │                 │
└─────────────────┘     └─────────────────────┘     └─────────────────┘
```

---

## 3. 具体技术实现

### 3.1 头文件保护
```c
#ifndef WASM_UPLOAD_H
#define WASM_UPLOAD_H
...
#endif /* WASM_UPLOAD_H */
```

### 3.2 依赖的头文件
```c
#include "esp_err.h"          // ESP-IDF 错误码
#include "esp_http_server.h"  // HTTP 服务器类型定义
```

### 3.3 API 详细说明

#### 3.3.1 `wasm_upload_register()`
```c
/**
 * Register WASM management HTTP endpoints on the given server.
 *
 * @param server  HTTP server handle (from OTA init).
 * @return ESP_OK on success.
 */
esp_err_t wasm_upload_register(httpd_handle_t server);
```

**参数说明**：
- `server`: 从 `ota_update_init_ex()` 获取的 HTTP 服务器句柄
- 必须为非 NULL 的有效句柄

**返回值**：
- `ESP_OK`: 所有端点注册成功
- `ESP_ERR_INVALID_ARG`: server 为 NULL
- 其他: HTTP 服务器注册错误

**注册的端点**：

| URI | 方法 | 处理函数 | 功能 |
|-----|------|----------|------|
| `/wasm/upload` | POST | `wasm_upload_handler` | 上传 WASM/RVF |
| `/wasm/list` | GET | `wasm_list_handler` | 列出模块 |
| `/wasm/start/*` | POST | `wasm_start_handler` | 启动模块 |
| `/wasm/stop/*` | POST | `wasm_stop_handler` | 停止模块 |
| `/wasm/*` | DELETE | `wasm_delete_handler` | 卸载模块 |

---

## 4. 关键代码路径与文件引用

### 4.1 本文件结构
```
wasm_upload.h
├── 文件头注释 (行 1-11)
│   └── 端点列表说明
├── 头文件保护 (行 13-14, 27)
├── 依赖包含 (行 16-17)
│   ├── esp_err.h
│   └── esp_http_server.h
└── API 声明 (行 19-25)
    └── wasm_upload_register()
```

### 4.2 引用本文件的模块

| 文件 | 引用方式 | 用途 |
|------|----------|------|
| `wasm_upload.c` | `#include "wasm_upload.h"` | 实现声明的 API |
| `main.c` | 间接引用 | 调用 `wasm_upload_register()` |

### 4.3 与实现文件的对应关系

| 头文件声明 | 实现文件位置 | 行号 |
|------------|--------------|------|
| `wasm_upload_register()` | `wasm_upload.c` | 行 366-419（完整实现）<br>行 425-430（存根实现） |

### 4.4 与 OTA 更新的关系
```c
// main.c 中的典型用法
httpd_handle_t ota_server = NULL;
esp_err_t ota_ret = ota_update_init_ex(&ota_server);
if (ota_ret == ESP_OK && ota_server != NULL) {
    wasm_upload_register(ota_server);
}
```

---

## 5. 依赖与外部交互

### 5.1 ESP-IDF 依赖
```c
#include "esp_err.h"          // esp_err_t 类型
#include "esp_http_server.h"  // httpd_handle_t, httpd_uri_t 等
```

### 5.2 与 OTA 服务器的依赖关系
- `wasm_upload_register()` 需要有效的 `httpd_handle_t`
- 该句柄由 `ota_update_init_ex()` 创建
- 端点注册在 OTA 服务器的端口（默认 8032）上

### 5.3 条件编译
实现文件中存在条件编译：
```c
#if defined(CONFIG_WASM_ENABLE)
    // 完整实现：注册所有端点
#else
    // 存根实现：记录警告日志
#endif
```

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| 空指针 | server 为 NULL 时返回错误 | 实现中检查并返回 ESP_ERR_INVALID_ARG |
| 重复注册 | 同一服务器多次调用 | HTTP 服务器框架处理重复 URI |
| 服务器未初始化 | 在 OTA 初始化前调用 | 调用方责任，确保顺序正确 |

### 6.2 边界条件

| 边界 | 预期行为 |
|------|----------|
| `server = NULL` | 返回 `ESP_ERR_INVALID_ARG` |
| `CONFIG_WASM_ENABLE` 未设置 | 记录警告日志，返回 `ESP_OK`（空操作） |
| 端点注册失败 | 部分端点可能已注册，错误被记录 |

### 6.3 改进建议

#### 6.3.1 接口增强
1. **添加注销接口**
   ```c
   esp_err_t wasm_upload_unregister(httpd_handle_t server);
   ```
   - 支持动态启用/禁用 WASM 端点

2. **添加配置接口**
   ```c
   typedef struct {
       uint32_t max_upload_size;
       uint32_t timeout_ms;
       bool require_signature;
   } wasm_upload_config_t;
   
   esp_err_t wasm_upload_configure(const wasm_upload_config_t *config);
   ```

3. **添加状态查询**
   ```c
   bool wasm_upload_is_registered(httpd_handle_t server);
   ```

#### 6.3.2 设计改进
1. **独立服务器选项**
   - 当前依赖 OTA 服务器
   - 可考虑独立端口（如 8033）专用于 WASM 管理

2. **WebSocket 支持**
   - 实时推送模块状态变化
   - 流式上传大模块

### 6.4 兼容性考虑

| 方面 | 当前状态 | 建议 |
|------|----------|------|
| C 标准 | C99 | 保持兼容 |
| ESP-IDF 版本 | v5.x | 测试 v4.x 兼容性 |
| HTTP Server API | esp_http_server | 保持兼容 |

---

## 7. 使用示例

### 7.1 基础用法
```c
#include "wasm_upload.h"
#include "ota_update.h"

void init_wasm_endpoints() {
    httpd_handle_t server = NULL;
    
    // 1. 初始化 OTA 服务器
    esp_err_t ret = ota_update_init_ex(&server);
    if (ret != ESP_OK) {
        ESP_LOGE("app", "OTA init failed");
        return;
    }
    
    // 2. 注册 WASM 端点
    ret = wasm_upload_register(server);
    if (ret != ESP_OK) {
        ESP_LOGE("app", "WASM upload register failed");
        return;
    }
    
    ESP_LOGI("app", "WASM endpoints registered on port 8032");
}
```

### 7.2 错误处理
```c
void init_with_error_handling() {
    httpd_handle_t server = NULL;
    esp_err_t ret;
    
    ret = ota_update_init_ex(&server);
    if (ret != ESP_OK) {
        ESP_LOGW("app", "OTA not available, skipping WASM endpoints");
        return;
    }
    
    if (server == NULL) {
        ESP_LOGE("app", "OTA server handle is NULL");
        return;
    }
    
    ret = wasm_upload_register(server);
    if (ret == ESP_ERR_INVALID_ARG) {
        ESP_LOGE("app", "Invalid server handle");
    } else if (ret != ESP_OK) {
        ESP_LOGE("app", "Failed to register WASM endpoints: %s", 
                 esp_err_to_name(ret));
    }
}
```

---

## 8. 相关文档

- **ADR-040**: WASM 可编程传感运行时架构
- **wasm_upload.c**: 实现文件
- **ota_update.h**: OTA HTTP 服务器接口
- **esp_http_server**: ESP-IDF HTTP 服务器文档
  - https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/protocols/esp_http_server.html
