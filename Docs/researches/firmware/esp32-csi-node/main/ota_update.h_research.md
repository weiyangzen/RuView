# ota_update.h 研究报告

## 场景与职责

`ota_update.h` 是 ESP32-S3 CSI Node OTA 更新模块的公共头文件，定义了：

1. **初始化接口**：启动 OTA HTTP 服务器的两种模式
2. **服务器句柄暴露**：允许其他模块（如 WASM 上传）共享 HTTP 服务器
3. **错误码契约**：使用 ESP-IDF 标准错误码

该头文件作为 OTA 模块与系统其余部分的唯一接口边界，实现了模块化设计和服务共享。

## 功能点目的

### 1. 基础初始化接口 (`ota_update_init`)
- **目的**：简单场景下启动 OTA 服务器
- **使用场景**：仅需 OTA 功能，无需与其他模块共享服务器
- **返回值**：`ESP_OK` 成功，其他错误码失败

### 2. 扩展初始化接口 (`ota_update_init_ex`)
- **目的**：启动服务器并返回句柄供其他模块使用
- **使用场景**：
  - WASM 模块上传需要共享 HTTP 服务器
  - 其他未来扩展端点
- **参数**：`out_server` 输出服务器句柄（可为 NULL）
- **设计决策**：避免创建多个 HTTP 服务器实例，节省内存

## 具体技术实现

### API 定义

```c
/**
 * 初始化 OTA 更新 HTTP 服务器。
 * 在端口 8032 启动轻量级 HTTP 服务器，
 * 接受 POST /ota 固件二进制上传。
 *
 * @return ESP_OK 成功
 */
esp_err_t ota_update_init(void);

/**
 * 初始化 OTA 更新 HTTP 服务器并返回句柄。
 * 与 ota_update_init() 相同，但暴露 httpd_handle_t
 * 以便其他模块（如 WASM 上传）注册额外端点。
 *
 * @param out_server  输出：HTTP 服务器句柄（失败时可能为 NULL）
 * @return ESP_OK 成功
 */
esp_err_t ota_update_init_ex(void **out_server);
```

### 设计模式

**Opaque Pointer 模式**：
- `void **` 而非 `httpd_handle_t *` 减少头文件依赖
- 调用方需要强制类型转换使用
- 保持 API 的抽象性

**渐进式接口**：
- `ota_update_init` 是 `ota_update_init_ex(NULL)` 的语法糖
- 实现中 `ota_update_init` 直接调用 `ota_update_init_ex(NULL)`

## 关键代码路径与文件引用

### 包含关系

```
ota_update.h
└── esp_err.h            /* ESP 错误码 */
```

### 被包含关系

```
main.c ──────┐
             ├──→ ota_update.h
ota_update.c ┘
```

### 使用模式

**基础使用**（仅 OTA）：
```c
#include "ota_update.h"

void app_main(void) {
    esp_err_t ret = ota_update_init();
    if (ret != ESP_OK) {
        ESP_LOGW(TAG, "OTA server init failed: %s", esp_err_to_name(ret));
    }
}
```

**扩展使用**（共享服务器）：
```c
#include "ota_update.h"
#include "wasm_upload.h"
#include "esp_http_server.h"

void app_main(void) {
    httpd_handle_t ota_server = NULL;
    esp_err_t ret = ota_update_init_ex(&ota_server);
    
    if (ret == ESP_OK && ota_server != NULL) {
        wasm_upload_register(ota_server);
    }
}
```

### 模块交互

```
┌─────────────────┐
│   main.c        │
│  (初始化协调)    │
└────────┬────────┘
         │
         ├──→ ota_update_init_ex(&server)
         │           ↓
         │    ┌─────────────┐
         │    │ ota_update.c│
         │    │ 端口 8032    │
         │    └──────┬──────┘
         │           │ server handle
         │           ↓
         └──→ wasm_upload_register(server)
                     ↓
              ┌─────────────┐
              │wasm_upload.c│
              │ /wasm/* 端点 │
              └─────────────┘
```

## 依赖与外部交互

### ESP-IDF 依赖

| 头文件 | 用途 |
|---|---|
| `esp_err.h` | `esp_err_t` 错误码类型 |

### 模块间契约

**与 main.c 的契约**：
- main.c 选择调用 `ota_update_init()` 或 `ota_update_init_ex()`
- 负责处理初始化失败（通常记录警告继续启动）

**与 wasm_upload.c 的契约**：
- wasm_upload.c 包含 `esp_http_server.h` 获取 `httpd_handle_t` 定义
- 调用 `wasm_upload_register(httpd_handle_t server)`
- 在 OTA 服务器初始化成功后注册端点

## 风险、边界与改进建议

### 设计风险

1. **Opaque Pointer 类型安全**
   - 风险：`void **` 需要调用方强制转换，可能出错
   - 替代方案：直接暴露 `httpd_handle_t *`，但增加依赖
   - 现状：简单性和抽象性的权衡

2. **服务器生命周期**
   - 风险：调用方可能保存句柄在服务器停止后使用
   - 现状：服务器生命周期与固件相同，风险较低

3. **并发初始化**
   - 风险：多次调用可能导致资源泄漏
   - 现状：ESP-IDF httpd 会返回错误，不会重复创建

### 边界条件

| 边界 | 处理 |
|---|---|
| `out_server = NULL` | 等效于 `ota_update_init()` |
| 重复初始化 | ESP-IDF 返回错误，不会崩溃 |
| 端口占用 | 返回 `ESP_ERR_INVALID_STATE` |

### 改进建议

1. **显式服务器类型**
   ```c
   /* 替代方案：直接暴露类型 */
   #include "esp_http_server.h"
   esp_err_t ota_update_init_ex(httpd_handle_t *out_server);
   ```

2. **服务器配置接口**
   ```c
   typedef struct {
       uint16_t port;           /* 默认 8032 */
       uint8_t max_handlers;    /* 默认 12 */
       uint32_t max_size;       /* 默认 900KB */
   } ota_config_t;
   
   esp_err_t ota_update_init_with_config(const ota_config_t *config,
                                          void **out_server);
   ```

3. **关闭接口**
   ```c
   esp_err_t ota_update_stop(void);
   /* 用于优雅关闭和重启服务器 */
   ```

4. **状态查询**
   ```c
   typedef struct {
       bool running;
       uint16_t port;
       uint8_t registered_handlers;
   } ota_status_t;
   
   void ota_update_get_status(ota_status_t *status);
   ```

5. **事件回调**
   ```c
   typedef enum {
       OTA_EVENT_SERVER_STARTED,
       OTA_EVENT_SERVER_STOPPED,
       OTA_EVENT_UPLOAD_STARTED,
       OTA_EVENT_UPLOAD_COMPLETED,
       OTA_EVENT_UPLOAD_FAILED,
   } ota_event_t;
   
   typedef void (*ota_event_handler_t)(ota_event_t event, void *ctx);
   
   void ota_update_register_event_handler(ota_event_handler_t handler, 
                                           void *ctx);
   ```

### 文档建议

1. **使用示例**：提供基础和扩展两种使用模式的完整代码
2. **错误处理**：列出所有可能的错误码及处理建议
3. **线程安全**：说明哪些函数是线程安全的
4. **内存使用**：记录服务器实例的内存占用
