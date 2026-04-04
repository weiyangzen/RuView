# ota_update.h 深度研究文档

## 1. 场景与职责

`ota_update.h` 是 ESP32-S3 CSI Node OTA 更新子系统的公共接口头文件，定义了：

- **初始化 API**：启动 HTTP OTA 服务器
- **扩展初始化 API**：返回 HTTP 句柄供其他模块复用
- **端口常量**：OTA 服务监听端口（8032）

### 设计目标
1. **简单接口**：单一函数启动完整 OTA 服务
2. **可扩展性**：HTTP 句柄暴露供 WASM 上传等模块复用
3. **向后兼容**：保留旧版 `ota_update_init()` 接口

## 2. 功能点目的

### 2.1 初始化 API

```c
esp_err_t ota_update_init(void);
```
- **功能**：启动 OTA HTTP 服务器（端口 8032）
- **返回**：ESP_OK 成功，其他错误码失败
- **端点**：自动注册 `/ota/status` 和 `/ota`

### 2.2 扩展初始化 API

```c
esp_err_t ota_update_init_ex(void **out_server);
```
- **功能**：同 `ota_update_init()`，但返回 HTTP 句柄
- **参数**：`out_server` - 输出 HTTP 服务器句柄
- **用途**：允许 `wasm_upload.c` 注册额外端点

**使用模式**：
```c
httpd_handle_t ota_server = NULL;
esp_err_t ret = ota_update_init_ex(&ota_server);
if (ret == ESP_OK && ota_server != NULL) {
    wasm_upload_register(ota_server);  // 复用同一服务器
}
```

## 3. 具体技术实现

### 3.1 端口配置

```c
#define OTA_PORT 8032
```

**选择理由**：
- 非特权端口（>1024），无需 root 权限
- 与常见服务不冲突（HTTP 80, HTTPS 443）
- 易于防火墙规则配置

### 3.2 端点注册

实现层自动注册：
```c
httpd_uri_t status_uri = {
    .uri      = "/ota/status",
    .method   = HTTP_GET,
    .handler  = ota_status_handler,
    .user_ctx = NULL,
};
httpd_register_uri_handler(server, &status_uri);

httpd_uri_t upload_uri = {
    .uri      = "/ota",
    .method   = HTTP_POST,
    .handler  = ota_upload_handler,
    .user_ctx = NULL,
};
httpd_register_uri_handler(server, &upload_uri);
```

## 4. 关键代码路径与文件引用

### 4.1 引用关系

```
ota_update.h
    ↑
    ├── ota_update.c       # 实现文件
    └── main.c             # 系统初始化调用
```

### 4.2 主程序集成

```c
// main.c:200-209
httpd_handle_t ota_server = NULL;
#ifndef CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT
    esp_err_t ota_ret = ota_update_init_ex(&ota_server);
    if (ota_ret != ESP_OK) {
        ESP_LOGW(TAG, "OTA server init failed: %s", esp_err_to_name(ota_ret));
    }
#else
    esp_err_t ota_ret = ESP_ERR_NOT_SUPPORTED;
    ESP_LOGI(TAG, "Mock CSI mode: skipping OTA server");
#endif
```

## 5. 依赖与外部交互

### 5.1 标准库依赖

```c
#include "esp_err.h"  // ESP-IDF 错误码
```

### 5.2 与 wasm_upload 协作

```c
// wasm_upload.h
#include "esp_http_server.h"
esp_err_t wasm_upload_register(httpd_handle_t server);

// 使用 OTA 服务器句柄注册 WASM 端点
// POST   /wasm/upload
// GET    /wasm/list
// POST   /wasm/start/:id
// POST   /wasm/stop/:id
// DELETE /wasm/:id
```

## 6. 风险、边界与改进建议

### 6.1 接口契约

| 方面 | 当前行为 | 风险 |
|------|----------|------|
| 多次初始化 | 未定义 | 可能创建多个服务器实例 |
| NULL 参数 | 未检查 | `ota_update_init_ex(NULL)` 可能崩溃 |
| 句柄生命周期 | 与 OTA 模块绑定 | 过早使用可能导致空指针 |

### 6.2 改进建议

1. **幂等初始化**：
   ```c
   // 建议：多次调用安全
   static bool s_initialized = false;
   if (s_initialized) {
       return ESP_OK;  // 或 ESP_ERR_INVALID_STATE
   }
   ```

2. **参数验证**：
   ```c
   // 建议：检查 NULL 参数
   if (out_server == NULL) {
       return ESP_ERR_INVALID_ARG;
   }
   ```

3. **关闭接口**：
   ```c
   // 建议：添加关闭接口
   esp_err_t ota_update_stop(void);
   ```

4. **配置化端口**：
   ```c
   // 建议：运行时配置端口
   typedef struct {
       uint16_t port;
       uint8_t max_clients;
       uint32_t timeout_ms;
   } ota_config_t;
   
   esp_err_t ota_update_init_with_config(const ota_config_t *config);
   ```

5. **状态查询**：
   ```c
   // 建议：添加运行状态查询
   typedef struct {
       bool running;
       uint16_t port;
       uint32_t total_requests;
       uint32_t failed_requests;
   } ota_status_t;
   
   esp_err_t ota_update_get_status(ota_status_t *status);
   ```
