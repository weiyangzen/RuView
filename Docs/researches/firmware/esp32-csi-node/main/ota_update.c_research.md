# ota_update.c 研究文档

## 场景与职责

`ota_update.c` 实现 ESP32-S3 CSI Node 的 HTTP OTA (Over-The-Air) 固件更新功能，基于 ADR-050 安全规范：

- **固件上传**: 通过 HTTP POST 接收固件二进制文件
- **安全验证**: 支持预共享密钥 (PSK) 认证，防止未授权更新
- **分区管理**: 使用 ESP-IDF OTA API 写入更新分区
- **状态查询**: 提供当前固件版本和分区信息
- **自动重启**: 更新成功后自动重启到新固件
- **WASM 端点共享**: HTTP 服务器被 WASM 上传模块复用

## 功能点目的

### 1. 安全认证 (ADR-050)
- **PSK 机制**: 从 NVS 加载 `security/ota_psk` 作为预共享密钥
- **Bearer Token**: 通过 `Authorization: Bearer <psk>` 头部验证
- **常量时间比较**: 防止时序攻击的密钥比对
- **可选禁用**: 无 PSK 时允许开放访问（开发模式）

### 2. HTTP 服务端点

| 方法 | 路径 | 功能 |
|------|------|------|
| GET | `/ota/status` | 查询固件版本、分区信息 |
| POST | `/ota` | 上传并刷写固件二进制 |

### 3. OTA 流程
```
1. 认证检查 (ota_check_auth)
2. 大小验证 (1B - 900KB)
3. 获取更新分区
4. 开始 OTA (esp_ota_begin)
5. 分块接收并写入 (esp_ota_write)
6. 完成 OTA (esp_ota_end)
7. 设置启动分区 (esp_ota_set_boot_partition)
8. 发送响应并重启 (esp_restart)
```

### 4. 回滚支持
- ESP-IDF 原生支持固件回滚
- 新固件首次启动失败时自动回退到旧版本

## 具体技术实现

### 关键流程

```
ota_update_init()
├── 从 NVS 加载 OTA PSK
│   ├── 打开 "security" 命名空间
│   ├── 读取 "ota_psk" 键
│   └── 记录认证状态
└── ota_start_server()
    ├── 配置 HTTP 服务器 (端口 8032)
    ├── 增加 URI 处理器槽位 (支持 WASM 端点)
    ├── 设置接收超时 30 秒
    ├── 注册 /ota/status (GET)
    ├── 注册 /ota (POST)
    └── 记录服务端点

ota_upload_handler(req)
├── ota_check_auth(req)          # ADR-050 认证
│   ├── 无 PSK → 允许
│   └── 有 PSK → 验证 Bearer Token (常量时间比较)
├── 验证 content_length (1 - 900KB)
├── esp_ota_get_next_update_partition()
├── esp_ota_begin(OTA_WITH_SEQUENTIAL_WRITES)
├── while (接收数据)
│   ├── httpd_req_recv()
│   └── esp_ota_write()
├── esp_ota_end()                # 验证固件
├── esp_ota_set_boot_partition()
├── 发送成功响应
├── vTaskDelay(1000ms)           # 等待响应发送
└── esp_restart()

ota_status_handler(req)
├── esp_app_get_description()    # 获取应用信息
├── esp_ota_get_running_partition()
├── esp_ota_get_next_update_partition()
└── 返回 JSON 响应
```

### 关键代码片段

**认证检查**:
```c
static bool ota_check_auth(httpd_req_t *req)
{
    if (s_ota_psk[0] == '\0') {
        return true;  // 无 PSK，允许访问
    }

    char auth_header[128];
    if (httpd_req_get_hdr_value_str(req, "Authorization", 
                                     auth_header, sizeof(auth_header)) != ESP_OK) {
        return false;
    }

    const char *prefix = "Bearer ";
    if (strncmp(auth_header, prefix, strlen(prefix)) != 0) {
        return false;
    }

    const char *token = auth_header + strlen(prefix);
    
    // 常量时间比较防止时序攻击
    size_t psk_len = strlen(s_ota_psk);
    size_t tok_len = strlen(token);
    if (psk_len != tok_len) return false;
    
    volatile uint8_t result = 0;
    for (size_t i = 0; i < psk_len; i++) {
        result |= (uint8_t)(s_ota_psk[i] ^ token[i]);
    }
    return result == 0;
}
```

**固件上传处理**:
```c
static esp_err_t ota_upload_handler(httpd_req_t *req)
{
    if (!ota_check_auth(req)) {
        httpd_resp_send_err(req, HTTPD_403_FORBIDDEN, ...);
        return ESP_FAIL;
    }

    if (req->content_len <= 0 || req->content_len > OTA_MAX_SIZE) {
        return ESP_FAIL;  // 大小无效
    }

    const esp_partition_t *update_partition = 
        esp_ota_get_next_update_partition(NULL);
    
    esp_ota_handle_t ota_handle;
    esp_err_t err = esp_ota_begin(update_partition, 
                                   OTA_WITH_SEQUENTIAL_WRITES, &ota_handle);

    char buf[1024];
    int received = 0, total = 0;
    
    while (total < req->content_len) {
        received = httpd_req_recv(req, buf, sizeof(buf));
        if (received <= 0) {
            esp_ota_abort(ota_handle);
            return ESP_FAIL;
        }
        esp_ota_write(ota_handle, buf, received);
        total += received;
    }

    err = esp_ota_end(ota_handle);      // 验证固件
    err = esp_ota_set_boot_partition(update_partition);
    
    httpd_resp_send(req, success_msg, ...);
    vTaskDelay(pdMS_TO_TICKS(1000));
    esp_restart();
    return ESP_OK;
}
```

### 关键数据结构

```c
/* OTA 配置常量 */
#define OTA_PORT 8032                    // HTTP 服务器端口
#define OTA_MAX_SIZE (900 * 1024)        // 最大固件大小
#define OTA_NVS_NAMESPACE "security"     // NVS 命名空间
#define OTA_NVS_KEY "ota_psk"            // PSK 键名
#define OTA_PSK_MAX_LEN 65               // 十六进制 SHA-256 长度

/* 缓存的 PSK */
static char s_ota_psk[OTA_PSK_MAX_LEN];
```

### 常量定义

| 常量 | 值 | 说明 |
|------|-----|------|
| `OTA_PORT` | 8032 | HTTP 服务器端口 |
| `OTA_MAX_SIZE` | 921600 (900KB) | 最大固件大小，匹配 CI 门禁 |
| `OTA_PSK_MAX_LEN` | 65 | 十六进制 SHA-256 + null |
| `config.max_uri_handlers` | 12 | 预留 WASM 端点槽位 |
| `config.recv_wait_timeout` | 30 | 接收超时秒数 |

## 关键代码路径与文件引用

### 核心调用链

```
main.c:200-209
#ifndef CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT
    └── ota_update_init_ex(&ota_server)
        ├── ota_update.c:244 ota_update_init_ex()
        │   └── ota_start_server()
        │       ├── ota_update.c:247 加载 PSK
        │       │   └── nvs_open("security")
        │       │   └── nvs_get_str("ota_psk")
        │       ├── ota_update.c:260 httpd_start()
        │       ├── ota_update.c:220 注册 /ota/status
        │       └── ota_update.c:228 注册 /ota
        └── 返回 ota_server 供 wasm_upload_register() 使用

[HTTP 请求处理]
GET /ota/status
    └── ota_status_handler()
        ├── esp_app_get_description()
        ├── esp_ota_get_running_partition()
        └── esp_ota_get_next_update_partition()

POST /ota
    └── ota_upload_handler()
        ├── ota_check_auth()           # ADR-050
        ├── esp_ota_begin()
        ├── httpd_req_recv() 循环
        ├── esp_ota_write()
        ├── esp_ota_end()
        ├── esp_ota_set_boot_partition()
        └── esp_restart()
```

### 文件依赖关系

```
ota_update.c
├── ota_update.h       # 自身头文件
├── esp_log.h          # 日志
├── esp_ota_ops.h      # OTA API
├── esp_http_server.h  # HTTP 服务器
├── esp_app_desc.h     # 应用描述
├── nvs_flash.h        # NVS
├── nvs.h              # NVS API
└── <string.h>         # 字符串操作
```

### 被调用方

```
main.c
├── ota_update_init_ex(&ota_server)  # 初始化并获取服务器句柄

wasm_upload.c
└── wasm_upload_register(ota_server) # 在 OTA 服务器上注册 WASM 端点
```

## 依赖与外部交互

### ESP-IDF 依赖

| 组件 | 用途 |
|------|------|
| `esp_ota_ops.h` | OTA 分区操作 |
| `esp_http_server.h` | HTTP 服务器 |
| `esp_app_desc.h` | 应用元数据 |
| `nvs_flash.h` / `nvs.h` | PSK 存储 |

### 内部模块交互

| 模块 | 交互方式 |
|------|----------|
| `main.c` | 调用初始化函数，获取服务器句柄 |
| `wasm_upload.c` | 复用 HTTP 服务器注册端点 |
| N/A | 从 NVS "security" 命名空间读取 PSK |

### HTTP 接口

**GET /ota/status**:
```json
{
  "version": "1.2.3",
  "date": "Jan 15 2024",
  "time": "12:34:56",
  "running_partition": "factory",
  "next_partition": "ota_0",
  "max_size": 921600
}
```

**POST /ota**:
- 请求头: `Authorization: Bearer <psk>` (如果配置了 PSK)
- 请求体: 固件二进制 (`application/octet-stream`)
- 响应: `{"status":"ok","message":"OTA update successful. Rebooting..."}`

## 风险、边界与改进建议

### 已知风险

1. **PSK 明文存储**
   - PSK 以明文形式存储在 NVS
   - 建议：使用哈希存储或硬件安全模块

2. **无固件签名验证**
   - 当前仅验证 PSK，不验证固件签名
   - 建议：添加 Ed25519 固件签名验证

3. **大文件内存使用**
   - 1KB 缓冲区可能导致频繁系统调用
   - 建议：增大缓冲区到 4-8KB

4. **无断点续传**
   - 上传中断需要重新开始
   - 建议：支持 Range 请求头

5. **重启前无确认**
   - 成功刷写后立即重启
   - 建议：添加延迟重启或手动确认选项

### 边界条件

| 场景 | 处理 |
|------|------|
| 无 PSK 配置 | 允许开放访问（记录警告） |
| 认证失败 | 返回 403 Forbidden |
| 固件大小 = 0 | 返回 400 Bad Request |
| 固件大小 > 900KB | 返回 400 Bad Request |
| 无 OTA 分区 | 返回 500 Internal Server Error |
| 接收超时 | 中止 OTA，返回错误 |
| 写入失败 | 中止 OTA，返回错误 |
| 验证失败 | 返回 500，不重启 |

### 改进建议

1. **固件签名验证**
   ```c
   // 添加 Ed25519 签名验证
   esp_err_t ota_verify_signature(const uint8_t* firmware, 
                                   size_t len, 
                                   const uint8_t* signature);
   ```

2. **进度回调**
   ```c
   // 支持 WebSocket 或 SSE 进度推送
   typedef void (*ota_progress_cb_t)(int percent);
   void ota_set_progress_callback(ota_progress_cb_t cb);
   ```

3. **双分区验证**
   ```c
   // 验证两个 OTA 分区都有有效固件
   esp_err_t ota_verify_both_partitions(void);
   ```

4. **A/B 测试模式**
   ```c
   // 新固件标记为测试，成功运行 N 分钟后确认
   esp_err_t ota_mark_test_mode(void);
   esp_err_t ota_confirm_boot(void);
   ```

5. **降级保护**
   ```c
   // 防止固件版本降级攻击
   bool ota_check_version(const char* new_version);
   ```

6. **HTTP 基本认证支持**
   ```c
   // 除 Bearer Token 外支持 Basic Auth
   // 便于与标准工具（curl）集成
   ```
