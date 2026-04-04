# wasm_upload.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_upload.h` 是 ADR-040 WASM 模块 HTTP 管理接口的公共头文件，定义了 WASM 上传和管理端点的注册接口。该模块与 OTA 更新服务器集成，提供 RESTful API 用于远程管理 ESP32 上的 WASM 模块。

### 1.2 设计目标
- **简洁接口**: 单一注册函数，隐藏内部 HTTP 处理细节
- **服务器集成**: 与现有 OTA HTTP 服务器无缝集成
- **条件编译**: 支持完全禁用以节省代码空间

### 1.3 在系统中的位置
```
OTA HTTP Server (port 8032)
    ├── /ota (ota_update.c)
    ├── /ota/status (ota_update.c)
    ├── /wasm/upload (wasm_upload.c) ← 本模块
    ├── /wasm/list (wasm_upload.c)
    ├── /wasm/start/:id (wasm_upload.c)
    ├── /wasm/stop/:id (wasm_upload.c)
    └── /wasm/:id (wasm_upload.c)
```

---

## 2. 功能点目的

### 2.1 核心接口

```c
esp_err_t wasm_upload_register(httpd_handle_t server);
```

**功能**: 在指定的 HTTP 服务器上注册所有 WASM 管理端点

**参数**:
- `server`: 已初始化的 HTTP 服务器句柄（来自 `ota_update_init_ex`）

**返回值**:
- `ESP_OK`: 成功
- `ESP_ERR_INVALID_ARG`: 服务器句柄无效

### 2.2 端点概览

| 端点 | 方法 | 功能 | 请求体 | 响应 |
|------|------|------|--------|------|
| `/wasm/upload` | POST | 上传模块 | RVF 或 WASM 二进制 | JSON 状态 |
| `/wasm/list` | GET | 列表查询 | 无 | JSON 数组 |
| `/wasm/start/:id` | POST | 启动模块 | 无 | JSON 状态 |
| `/wasm/stop/:id` | POST | 停止模块 | 无 | JSON 状态 |
| `/wasm/:id` | DELETE | 卸载模块 | 无 | JSON 状态 |

### 2.3 设计决策

**为什么只有一个注册函数？**
- 简化调用者代码（main.c 只需一行）
- 内部端点实现细节封装
- 便于添加/移除端点而不影响接口

**为什么依赖外部服务器？**
- 复用 OTA 服务器的基础设施
- 节省内存（一个服务器实例）
- 统一端口管理（8032）

---

## 3. 具体技术实现

### 3.1 接口契约

**前置条件**:
- HTTP 服务器已初始化并运行
- `CONFIG_WASM_ENABLE` 已启用
- WASM 运行时已初始化（`wasm_runtime_init` 成功）

**后置条件**:
- 5 个 URI 处理程序已注册到服务器
- 客户端可通过 HTTP 访问管理接口

**线程安全**:
- 注册函数本身线程安全（仅修改服务器内部结构）
- HTTP 处理函数在系统任务上下文中执行

### 3.2 条件编译

```c
#ifndef WASM_UPLOAD_H
#define WASM_UPLOAD_H

#include "esp_err.h"
#include "esp_http_server.h"

#if defined(CONFIG_WASM_ENABLE)
    // 完整声明
    esp_err_t wasm_upload_register(httpd_handle_t server);
#else
    // 存根声明（内联空实现）
    static inline esp_err_t wasm_upload_register(httpd_handle_t server) {
        (void)server;
        return ESP_OK;
    }
#endif

#endif
```

**注意**: 实际代码中存根实现在 `.c` 文件中，而非头文件内联。

### 3.3 依赖类型

```c
#include "esp_err.h"           // ESP-IDF 错误码
#include "esp_http_server.h"   // HTTP 服务器句柄类型
```

---

## 4. 关键代码路径与文件引用

### 4.1 头文件包含关系

```
wasm_upload.h
    ↑
    ├── wasm_upload.c (实现)
    │
    └── main.c:28 (应用层)
        #include "wasm_upload.h"
```

### 4.2 使用场景

#### 场景: 初始化注册 (main.c)
```c
// main.c:211-219
esp_err_t wasm_ret = wasm_runtime_init();
if (wasm_ret != ESP_OK) {
    ESP_LOGW(TAG, "WASM runtime init failed: %s", esp_err_to_name(wasm_ret));
} else {
    // 注册 WASM 上传端点到 OTA 服务器
    if (ota_server != NULL) {
        wasm_upload_register(ota_server);
    }
    // ... 创建定时器
}
```

### 4.3 调用时序

```
系统启动
    ↓
nvs_flash_init()
    ↓
wifi_init_sta()
    ↓
ota_update_init_ex(&ota_server)  ← 创建 HTTP 服务器
    ↓
wasm_runtime_init()              ← 初始化 WASM 运行时
    ↓
wasm_upload_register(ota_server) ← 注册端点（本接口）
    ↓
系统运行，接受 HTTP 请求
```

---

## 5. 依赖与外部交互

### 5.1 ESP-IDF 依赖

```c
#include "esp_err.h"           // esp_err_t, ESP_OK
#include "esp_http_server.h"   // httpd_handle_t
```

### 5.2 类型定义

**`httpd_handle_t`**:
- ESP-IDF HTTP 服务器不透明句柄类型
- 由 `httpd_start()` 创建
- 传递给 `httpd_register_uri_handler()` 注册端点

**`esp_err_t`**:
- ESP-IDF 标准错误码类型
- `ESP_OK` (0) 表示成功
- 负值表示各种错误

### 5.3 无内部模块依赖

本头文件设计为 **纯接口声明**，不依赖其他项目内部模块：
- 不依赖 `wasm_runtime.h`
- 不依赖 `rvf_parser.h`
- 不依赖 `nvs_config.h`

这种设计的好处：
1. 编译隔离（修改实现不影响接口）
2. 可移植性（理论上可用于其他项目）
3. 前向兼容（内部实现可自由变更）

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

| 风险 | 描述 | 影响 |
|------|------|------|
| 服务器生命周期 | 调用者需确保服务器在注册时有效 | 低（启动时调用） |
| 重复注册 | 同一服务器多次调用行为未定义 | 低（通常只调用一次） |
| 服务器关闭 | 注册后端点如何清理？ | 低（服务器关闭时自动清理） |

### 6.2 边界条件

1. **server = NULL**: 返回 `ESP_ERR_INVALID_ARG`
2. **重复注册**: ESP-IDF HTTP 服务器可能返回错误或覆盖
3. **内存不足**: 注册失败，返回 `ESP_ERR_NO_MEM`
4. **WASM 禁用**: 存根实现直接返回 `ESP_OK`

### 6.3 改进建议

#### 接口增强

1. **反注册接口**
   ```c
   // 支持动态启用/禁用管理接口
   esp_err_t wasm_upload_unregister(httpd_handle_t server);
   ```

2. **配置注册选项**
   ```c
   typedef struct {
       uint8_t enable_upload;      // 启用上传端点
       uint8_t enable_management;  // 启用 start/stop/unload
       uint8_t require_auth;       // 需要认证
       const char *api_prefix;     // 自定义前缀（默认 "/wasm"）
   } wasm_upload_config_t;
   
   esp_err_t wasm_upload_register_ex(httpd_handle_t server,
                                     const wasm_upload_config_t *config);
   ```

3. **注册回调**
   ```c
   typedef void (*wasm_upload_event_cb_t)(const char *endpoint,
                                          esp_err_t result,
                                          void *user_data);
   
   void wasm_upload_set_event_callback(wasm_upload_event_cb_t cb,
                                       void *user_data);
   ```

#### 安全增强

1. **强制认证**
   ```c
   // 在注册时要求提供认证回调
   typedef bool (*wasm_auth_cb_t)(httpd_req_t *req);
   
   esp_err_t wasm_upload_register_secure(httpd_handle_t server,
                                         wasm_auth_cb_t auth_cb);
   ```

2. **IP 白名单**
   ```c
   typedef struct {
       uint32_t allowed_ips[4];
       uint8_t ip_count;
   } wasm_upload_acl_t;
   ```

#### 文档改进

1. **完整 API 文档**
   ```c
   /**
    * @brief 在 HTTP 服务器上注册 WASM 管理端点
    * 
    * 注册的端点包括：
    *   POST /wasm/upload   - 上传 RVF 或 WASM 模块
    *   GET  /wasm/list     - 查询所有模块状态
    *   POST /wasm/start/:id - 启动模块
    *   POST /wasm/stop/:id  - 停止模块
    *   DELETE /wasm/:id     - 卸载模块
    * 
    * @param server 已初始化的 HTTP 服务器句柄
    * @return ESP_OK 成功
    * @return ESP_ERR_INVALID_ARG server 为 NULL
    * @return ESP_ERR_NO_MEM 内存不足
    * 
    * @note 必须在 wasm_runtime_init() 成功后调用
    * @note 服务器必须保持运行状态，端点才可用
    * 
    * @example
    *   httpd_handle_t server = NULL;
    *   ESP_ERROR_CHECK(ota_update_init_ex(&server));
    *   ESP_ERROR_CHECK(wasm_runtime_init());
    *   ESP_ERROR_CHECK(wasm_upload_register(server));
    */
   esp_err_t wasm_upload_register(httpd_handle_t server);
   ```

2. **使用示例文件**
   ```c
   // examples/wasm_upload_example.c
   // 展示如何集成到自定义 HTTP 服务器
   ```

### 6.4 版本兼容性

当前接口简单稳定，未来扩展建议：

```c
// 版本宏
#define WASM_UPLOAD_API_VERSION 1

// 未来版本
#if WASM_UPLOAD_API_VERSION >= 2
esp_err_t wasm_upload_register_v2(httpd_handle_t server,
                                  const wasm_upload_config_v2_t *config);
#endif
```

### 6.5 集成检查清单

```
□ CONFIG_WASM_ENABLE=y
□ HTTP 服务器已初始化
□ wasm_runtime_init() 成功
□ 调用 wasm_upload_register()
□ 验证端点可访问（curl 测试）
□ 配置防火墙规则（限制 8032 端口）
```
