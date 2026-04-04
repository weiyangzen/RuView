# ota_update.h 研究文档

## 场景与职责

`ota_update.h` 是 OTA 固件更新模块的公共接口头文件，定义了：

- **初始化 API**: 启动 OTA HTTP 服务器的两种变体
- **服务器句柄暴露**: 支持其他模块（如 WASM 上传）复用 HTTP 服务器
- **错误码**: 使用标准 `esp_err_t` 返回状态

该头文件是 OTA 模块与主程序之间的契约，支持固件无线更新和模块扩展。

## 功能点目的

### 1. 基础初始化 (`ota_update_init`)
```c
esp_err_t ota_update_init(void);
```
- 启动 HTTP 服务器（端口 8032）
- 注册 OTA 端点（`/ota`, `/ota/status`）
- 不暴露服务器句柄

### 2. 扩展初始化 (`ota_update_init_ex`)
```c
esp_err_t ota_update_init_ex(void **out_server);
```
- 与基础版本相同功能
- 额外返回 `httpd_handle_t` 供其他模块使用
- 被 `main.c` 使用以支持 WASM 端点注册

## 具体技术实现

### API 设计

```c
/**
 * 初始化 OTA 更新 HTTP 服务器
 * 
 * 在端口 8032 启动轻量级 HTTP 服务器，接受 POST /ota 固件二进制
 *
 * @return ESP_OK 成功
 */
esp_err_t ota_update_init(void);

/**
 * 初始化 OTA 更新 HTTP 服务器并返回句柄
 * 
 * 与 ota_update_init() 相同，但暴露 httpd_handle_t
 * 以便其他模块（如 WASM 上传）注册额外端点
 *
 * @param out_server  输出：HTTP 服务器句柄（失败时可能为 NULL）
 * @return ESP_OK 成功
 */
esp_err_t ota_update_init_ex(void **out_server);
```

### 设计决策

1. **双 API 设计**
   - `ota_update_init`: 简单场景，不关心服务器句柄
   - `ota_update_init_ex`: 扩展场景，需要注册额外端点
   - 保持向后兼容

2. **不透明句柄**
   - 使用 `void*` 而非 `httpd_handle_t`
   - 减少头文件依赖（无需包含 `esp_http_server.h`）
   - 实际实现中转换为 `httpd_handle_t`

## 关键代码路径与文件引用

### 包含关系

```
ota_update.h
└── esp_err.h       // ESP-IDF 错误码
```

### 被包含关系

```
main.c
├── ota_update.h      // 主程序初始化 OTA

ota_update.c
├── ota_update.h      // 实现声明

wasm_upload.c (可能)
├── ota_update.h      // 了解 API 存在
```

### 使用示例

```c
// main.c 中的典型用法
#include "ota_update.h"

httpd_handle_t ota_server = NULL;
#ifndef CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT
    esp_err_t ota_ret = ota_update_init_ex((void**)&ota_server);
    if (ota_ret != ESP_OK) {
        ESP_LOGW(TAG, "OTA server init failed");
    }
#endif

// 后续：WASM 模块复用服务器
if (ota_server != NULL) {
    wasm_upload_register(ota_server);
}
```

## 依赖与外部交互

### ESP-IDF 依赖

| 头文件 | 用途 |
|--------|------|
| `esp_err.h` | 错误码类型 |

### 模块交互

| 模块 | 交互方式 |
|------|----------|
| `main.c` | 调用初始化 API |
| `ota_update.c` | 实现声明的 API |
| `wasm_upload.c` | 使用返回的服务器句柄 |

## 风险、边界与改进建议

### 已知风险

1. **不透明指针类型安全**
   - `void**` 转换可能引入类型错误
   - 建议：使用 `httpd_handle_t*` 并包含相应头文件

2. **无服务器关闭 API**
   - 只有初始化，没有关闭/清理函数
   - 建议：添加 `ota_update_stop()`

3. **无配置参数**
   - 端口、PSK 等硬编码或从 NVS 读取
   - 建议：添加配置结构体参数

### 边界条件

| 场景 | 处理 |
|------|------|
| `out_server == NULL` | 实现中允许，不返回句柄 |
| 重复初始化 | 实现中可能失败或返回已有句柄 |
| 网络未连接 | 初始化可能失败 |

### 改进建议

1. **统一配置接口**
   ```c
   typedef struct {
       uint16_t port;
       const char* psk;
       bool require_auth;
   } ota_config_t;
   
   esp_err_t ota_update_init_with_config(const ota_config_t* cfg, 
                                          void** out_server);
   ```

2. **生命周期管理**
   ```c
   esp_err_t ota_update_stop(void);
   esp_err_t ota_update_restart(void);
   ```

3. **状态查询**
   ```c
   bool ota_update_is_running(void);
   uint16_t ota_update_get_port(void);
   ```

4. **事件回调**
   ```c
   typedef void (*ota_event_cb_t)(ota_event_t event, void* arg);
   esp_err_t ota_update_set_callback(ota_event_cb_t cb, void* arg);
   ```
