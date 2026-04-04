# ota_update.c 深度研究文档

## 场景与职责

`ota_update.c` 实现了 ESP32-S3 CSI 节点的 HTTP OTA (Over-The-Air) 固件更新功能，基于 ESP-IDF 的原生 OTA API 构建。该模块在端口 8032 上运行轻量级 HTTP 服务器，提供固件上传、状态查询和安全的认证机制，支持固件回滚功能。

**核心定位**: OTA 服务 + HTTP 服务器 + 固件管理器

## 功能点目的

### 1. HTTP OTA 服务
提供 RESTful API 端点：
- `GET /ota/status` - 查询当前固件版本和分区信息
- `POST /ota` - 上传新固件二进制文件

### 2. 安全认证 (ADR-050)
实现基于 PSK (Pre-Shared Key) 的 Bearer Token 认证：
- 从 NVS "security" 命名空间加载 OTA PSK
- 常量时间比较防止时序攻击
- 无 PSK 配置时允许开发模式（宽松策略）

### 3. 固件验证与烧录
- 验证固件大小（1B - 900KB）
- 使用 `esp_ota_begin/write/end` 流式写入
- 自动设置启动分区并重启

### 4. 错误处理与恢复
- 写入失败时调用 `esp_ota_abort()` 清理
- 支持固件回滚（由 ESP-IDF bootloader 处理）
- 详细的错误日志和 HTTP 状态码返回

## 具体技术实现

### 关键流程

**初始化流程**:
```
ota_update_init() / ota_update_init_ex()
├── 从 NVS 加载 OTA PSK
│   ├── 打开 "security" 命名空间
│   ├── 读取 "ota_psk" 键值
│   └── 记录认证状态日志
└── ota_start_server()
    ├── 配置 HTTP 服务器 (端口 8032)
    ├── 设置 URI 处理器数量 (12 个，预留 WASM 端点)
    ├── 增加接收超时 (30 秒，适应大文件上传)
    ├── 启动 HTTP 服务器
    └── 注册 URI 处理器
        ├── GET /ota/status
        └── POST /ota
```

**固件上传处理流程**:
```
ota_upload_handler(req)
├── ADR-050: 认证检查
│   └── 失败返回 403 Forbidden
├── 验证固件大小 (1B - 900KB)
│   └── 失败返回 400 Bad Request
├── 获取下一个更新分区
│   └── 失败返回 500 Internal Server Error
├── esp_ota_begin() 开始 OTA
├── 循环接收数据块
│   ├── httpd_req_recv() 接收数据
│   ├── esp_ota_write() 写入分区
│   └── 每 64KB 输出进度日志
├── esp_ota_end() 验证固件
├── esp_ota_set_boot_partition() 设置启动分区
├── 发送成功响应
├── 延迟 1 秒确保响应发送
└── esp_restart() 重启设备
```

**状态查询处理**:
```
ota_status_handler(req)
├── esp_app_get_description() 获取应用描述
├── esp_ota_get_running_partition() 获取运行分区
├── esp_ota_get_next_update_partition() 获取更新分区
├── 构建 JSON 响应
│   ├── version: 固件版本
│   ├── date/time: 编译日期时间
│   ├── running_partition: 当前分区标签
│   ├── next_partition: 下一个更新分区标签
│   └── max_size: 最大固件大小
└── 发送 JSON 响应
```

### 数据结构

**PSK 存储**:
```c
#define OTA_NVS_NAMESPACE "security"
#define OTA_NVS_KEY       "ota_psk"
#define OTA_PSK_MAX_LEN   65   // hex-encoded SHA-256 + null

static char s_ota_psk[OTA_PSK_MAX_LEN] = {0};
```

**固件大小限制**:
```c
#define OTA_MAX_SIZE (900 * 1024)  // 900 KB，匹配 CI 二进制大小门限
```

### 认证实现

**常量时间比较** (防时序攻击):
```c
static bool ota_check_auth(httpd_req_t *req) {
    if (s_ota_psk[0] == '\0') {
        return true;  // 无 PSK，开发模式
    }

    char auth_header[128] = {0};
    if (httpd_req_get_hdr_value_str(req, "Authorization", 
                                     auth_header, sizeof(auth_header)) != ESP_OK) {
        return false;
    }

    const char *prefix = "Bearer ";
    if (strncmp(auth_header, prefix, strlen(prefix)) != 0) {
        return false;
    }

    const char *token = auth_header + strlen(prefix);
    size_t psk_len = strlen(s_ota_psk);
    size_t tok_len = strlen(token);
    if (psk_len != tok_len) return false;
    
    // 常量时间比较
    volatile uint8_t result = 0;
    for (size_t i = 0; i < psk_len; i++) {
        result |= (uint8_t)(s_ota_psk[i] ^ token[i]);
    }
    return result == 0;
}
```

### HTTP 服务器配置

```c
httpd_config_t config = HTTPD_DEFAULT_CONFIG();
config.server_port = OTA_PORT;           // 8032
config.max_uri_handlers = 12;            // 预留 WASM 端点槽位
config.recv_wait_timeout = 30;           // 30 秒接收超时
```

### 流式写入实现

```c
char buf[1024];           // 1KB 接收缓冲区
int received = 0;
int total = 0;

while (total < req->content_len) {
    received = httpd_req_recv(req, buf, sizeof(buf));
    if (received <= 0) {
        if (received == HTTPD_SOCK_ERR_TIMEOUT) continue;
        esp_ota_abort(ota_handle);  // 清理
        return ESP_FAIL;
    }

    err = esp_ota_write(ota_handle, buf, received);
    if (err != ESP_OK) {
        esp_ota_abort(ota_handle);  // 清理
        return ESP_FAIL;
    }
    total += received;
    
    // 每 64KB 输出进度
    if ((total % (64 * 1024)) == 0) {
        ESP_LOGI(TAG, "OTA progress: %d / %d bytes (%.0f%%)", ...);
    }
}
```

## 关键代码路径与文件引用

### 头文件依赖
```c
#include "ota_update.h"         // 自身头文件
#include "esp_log.h"            // 日志
#include "esp_ota_ops.h"        // OTA API
#include "esp_http_server.h"    // HTTP 服务器
#include "esp_app_desc.h"       // 应用描述
#include "nvs_flash.h"          // NVS
#include "nvs.h"                // NVS API
```

### 调用关系

**被调用方** (导出 API):
- `ota_update_init()` - `main.c` 简化初始化调用
- `ota_update_init_ex()` - `main.c:202` 完整初始化（返回服务器句柄）

**调用方** (WASM 上传模块):
- `wasm_upload.c` - 复用 OTA HTTP 服务器注册 WASM 端点

### URI 处理器注册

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

## 依赖与外部交互

### ESP-IDF 依赖
- `esp_ota_ops.h` - `esp_ota_begin()`, `esp_ota_write()`, `esp_ota_end()`, `esp_ota_set_boot_partition()`
- `esp_http_server.h` - HTTP 服务器 API
- `esp_app_desc.h` - `esp_app_get_description()`
- `nvs.h` - NVS 配置读取

### 分区表依赖
- 需要 `ota_0` 和 `ota_1` 分区定义
- 由 ESP-IDF 分区表 CSV 文件配置

### 网络依赖
- 依赖 WiFi 连接（STA 模式）
- 监听所有接口的 8032 端口

### 外部工具交互
- `provision.py --ota-psk <key>` 配置 OTA PSK
- curl/Postman 等 HTTP 客户端用于固件上传

## 风险、边界与改进建议

### 已知风险

1. **开发模式宽松策略**
   - 风险: 无 PSK 配置时任何人可上传固件
   - 缓解: 日志警告提示认证已禁用
   - 建议: 生产环境强制要求 PSK 配置

2. **内存使用**
   - 风险: 1KB 接收缓冲区 + HTTP 服务器开销
   - 现状: ESP32-S3 内存充足，风险较低

3. **固件验证有限**
   - 风险: 仅验证大小和 magic，不验证兼容性
   - 建议: 添加版本兼容性检查

4. **网络中断处理**
   - 风险: 上传过程中网络中断可能导致部分写入
   - 缓解: `esp_ota_end()` 验证固件完整性

5. **并发上传**
   - 风险: HTTP 服务器单线程，但无上传状态锁
   - 现状: 同时多个上传请求可能导致冲突

### 边界条件

| 检查项 | 条件 | 处理 |
|--------|------|------|
| 固件大小 | <= 0 或 > 900KB | 返回 400 Bad Request |
| 更新分区 | 无可用分区 | 返回 500 Internal Server Error |
| OTA 开始 | `esp_ota_begin()` 失败 | 返回 500，记录错误 |
| 接收超时 | `HTTPD_SOCK_ERR_TIMEOUT` | 重试接收 |
| 接收错误 | 其他错误码 | 中止 OTA，返回 500 |
| 写入失败 | `esp_ota_write()` 失败 | 中止 OTA，返回 500 |
| OTA 结束 | `esp_ota_end()` 失败 | 返回 500，固件无效 |
| 启动设置 | `esp_ota_set_boot_partition()` 失败 | 返回 500 |

### 改进建议

1. **强制认证**
   ```c
   #ifdef CONFIG_OTA_FORCE_AUTH
       if (s_ota_psk[0] == '\0') {
           ESP_LOGE(TAG, "OTA PSK not configured, OTA disabled");
           return ESP_ERR_INVALID_STATE;
       }
   #endif
   ```

2. **固件签名验证**
   ```c
   // 验证固件数字签名
   esp_err_t verify_firmware_signature(const uint8_t *firmware, 
                                        size_t len, 
                                        const uint8_t *signature);
   ```

3. **版本兼容性检查**
   ```c
   // 检查固件版本是否向后兼容
   bool check_version_compatibility(const char *current, 
                                     const char *new_version);
   ```

4. **断点续传**
   ```c
   // 支持 Range 头部，实现断点续传
   esp_err_t handle_partial_upload(httpd_req_t *req, 
                                   uint32_t offset);
   ```

5. **上传进度通知**
   ```c
   // WebSocket 或 SSE 实时推送进度
   esp_err_t notify_upload_progress(uint32_t current, 
                                     uint32_t total);
   ```

6. **双分区验证**
   ```c
   // 启动前验证两个分区都有有效固件
   esp_err_t verify_both_partitions(void);
   ```

7. **回滚控制 API**
   ```c
   // 手动触发回滚到上一版本
   esp_err_t ota_rollback(void);
   
   // 确认当前固件工作正常，取消回滚标记
   esp_err_t ota_confirm(void);
   ```

8. **上传速率限制**
   ```c
   // 防止暴力破解 PSK 或 DoS
   static uint32_t s_last_upload_time;
   if (esp_timer_get_time() - s_last_upload_time < MIN_UPLOAD_INTERVAL_US) {
       return ESP_ERR_NOT_ALLOWED;
   }
   ```
