# ota_update.h 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/ota_update.h`
- **大小**: 914 bytes
- **所属模块**: ESP32-S3 CSI Node - OTA 固件更新接口
- **架构标准**: ADR-050

---

## 1. 场景与职责

### 1.1 核心定位
`ota_update.h` 是 OTA 更新模块的**公共接口定义文件**，提供简化的 API 供主程序初始化 OTA 服务，同时支持暴露 HTTP 服务器句柄供其他模块（如 WASM 上传）复用。

### 1.2 设计目标

| 目标 | 实现方式 |
|------|----------|
| **简化接口** | 单一初始化函数 |
| **可扩展** | `init_ex` 变体暴露句柄 |
| **零依赖** | 仅依赖 `esp_err.h` |
| **向后兼容** | 保留 `ota_update_init()` |

### 1.3 使用场景

1. **基础使用**: `main.c` 调用 `ota_update_init()` 快速启动
2. **高级使用**: `main.c` 调用 `ota_update_init_ex(&server)` 获取句柄，传递给 `wasm_upload_register(server)`
3. **独立测试**: 测试程序包含头文件，链接桩实现

---

## 2. 功能点目的

### 2.1 API 设计

#### 基础初始化
```c
esp_err_t ota_update_init(void);
```

**用途**: 快速启动 OTA 服务，不关心 HTTP 句柄
**返回**: 
- `ESP_OK`: 服务启动成功
- 其他: 启动失败（端口占用、内存不足等）

#### 扩展初始化
```c
esp_err_t ota_update_init_ex(void **out_server);
```

**用途**: 启动服务并获取 HTTP 服务器句柄
**参数**: `out_server` - 输出 HTTP 服务器句柄（可为 NULL）
**返回**: 同 `ota_update_init()`

**设计考量**:
- `void **` 避免暴露 `httpd_handle_t` 类型依赖
- 允许 `NULL` 表示不关心句柄
- 与 `ota_update_init()` 内部共享实现

### 2.2 使用模式

```c
// 模式 1: 仅 OTA
void app_main(void) {
    ESP_ERROR_CHECK(ota_update_init());
    // ...
}

// 模式 2: OTA + WASM 共享服务器
void app_main(void) {
    httpd_handle_t server = NULL;
    ESP_ERROR_CHECK(ota_update_init_ex(&server));
    
    if (server != NULL) {
        wasm_upload_register(server);  // 注册 WASM 端点
    }
    // ...
}
```

---

## 3. 具体技术实现

### 3.1 头文件结构

```c
#ifndef OTA_UPDATE_H
#define OTA_UPDATE_H

#include "esp_err.h"

// API 声明

#endif /* OTA_UPDATE_H */
```

### 3.2 最小依赖

```c
#include "esp_err.h"  // 仅依赖 ESP-IDF 错误码
```

**设计考量**:
- 不暴露 `esp_http_server.h` 细节
- 使用 `void *` 隐藏 `httpd_handle_t`
- 降低编译依赖，加快构建速度

### 3.3 与实现文件的对应

| 头文件声明 | 实现文件 | 说明 |
|------------|----------|------|
| `ota_update_init()` | `ota_update.c:244-261` | 包装函数，内部调用 `ota_start_server(NULL)` |
| `ota_update_init_ex()` | `ota_update.c:263-266` | 直接调用 `ota_start_server()` |

---

## 4. 关键代码路径与文件引用

### 4.1 文件引用关系

```
ota_update.h
├── 被引用者:
│   ├── main.c              (初始化调用)
│   ├── ota_update.c        (实现)
│   └── wasm_upload.c       (需要服务器句柄)
├── 引用者:
│   └── "esp_err.h"
```

### 4.2 代码行分析

| 行号 | 内容 | 说明 |
|------|------|------|
| 1-7 | 文件头注释 | 功能说明 |
| 9-10 | 头文件保护 | 标准宏保护 |
| 12 | 系统头文件 | 最小依赖 |
| 14-21 | `ota_update_init` 声明 | 基础接口 |
| 23-31 | `ota_update_init_ex` 声明 | 扩展接口 |
| 33 | 头文件结束 | #endif |

---

## 5. 依赖与外部交互

### 5.1 编译时依赖

| 依赖项 | 用途 | 替代方案 |
|--------|------|----------|
| `esp_err.h` | 错误码类型 | 定义本地枚举 |

### 5.2 运行时依赖

| 模块 | 交互 | 说明 |
|------|------|------|
| `ota_update.c` | 实现 | 必须链接 |
| `main.c` | 调用 | 初始化触发 |
| `wasm_upload.c` | 使用句柄 | 注册额外端点 |

### 5.3 HTTP 服务器共享

```c
// ota_update.c 内部
static esp_err_t ota_start_server(httpd_handle_t *out_handle)
{
    httpd_config_t config = HTTPD_DEFAULT_CONFIG();
    config.max_uri_handlers = 12;  // 预留 WASM 端点
    
    httpd_handle_t server = NULL;
    httpd_start(&server, &config);
    
    // 注册 OTA 端点
    httpd_register_uri_handler(server, &status_uri);
    httpd_register_uri_handler(server, &upload_uri);
    
    if (out_handle) *out_handle = server;
    return ESP_OK;
}
```

**槽位分配**:
- OTA: 2 个端点 (status, upload)
- WASM: 最多 10 个端点（预留）

---

## 6. 风险、边界与改进建议

### 6.1 接口风险

| 风险 | 等级 | 描述 | 缓解 |
|------|------|------|------|
| 重复初始化 | 低 | 多次调用导致资源泄漏 | 实现应检查是否已启动 |
| NULL 指针 | 低 | `out_server` 为 NULL | 实现需检查 |
| 类型转换 | 低 | `void *` 转 `httpd_handle_t` | 内部强制转换 |

### 6.2 改进建议

#### 中优先级

1. **添加配置结构**
   ```c
   typedef struct {
       uint16_t port;           // 默认 8032
       uint8_t max_handlers;    // 默认 12
       uint32_t recv_timeout;   // 默认 30
   } ota_config_t;
   
   esp_err_t ota_update_init_with_config(const ota_config_t *config, 
                                          void **out_server);
   ```

2. **状态查询 API**
   ```c
   typedef struct {
       bool running;
       uint16_t port;
       uint8_t registered_handlers;
   } ota_status_t;
   
   esp_err_t ota_update_get_status(ota_status_t *status);
   ```

#### 低优先级

3. **停止 API**
   ```c
   esp_err_t ota_update_stop(void);
   // 关闭 HTTP 服务器，释放资源
   ```

4. **事件回调**
   ```c
   typedef enum {
       OTA_EVENT_STARTED,
       OTA_EVENT_COMPLETED,
       OTA_EVENT_FAILED,
   } ota_event_t;
   
   typedef void (*ota_event_cb_t)(ota_event_t event, void *arg);
   esp_err_t ota_update_set_callback(ota_event_cb_t cb, void *arg);
   ```

### 6.3 文档改进

1. **添加使用示例**
   ```c
   /**
    * @brief Initialize OTA update service.
    * 
    * Example:
    * @code
    * ESP_ERROR_CHECK(ota_update_init());
    * @endcode
    */
   ```

2. **线程安全说明**
   ```c
   /**
    * @note This function is not thread-safe. 
    *       Call only once from main task during initialization.
    */
   ```

---

## 7. 与 ADR-050 的关联

### 7.1 ADR-050 要求

> OTA 更新必须使用预共享密钥（PSK）认证

### 7.2 接口层面体现

- 头文件不暴露认证细节（封装在实现中）
- PSK 通过 NVS 配置，非 API 参数
- 认证失败返回 `ESP_FAIL`（HTTP 403 在实现层处理）

### 7.3 扩展性设计

```c
// 未来可扩展为支持更多选项，而不破坏 API
// 当前: ota_update_init_ex(&server)
// 未来: ota_update_init_with_config(&config, &server)
```
