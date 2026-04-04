# ota_update.c 研究报告

## 场景与职责

`ota_update.c` 实现 ESP32-S3 CSI Node 的 HTTP OTA（Over-The-Air）固件更新功能，核心场景包括：

1. **远程固件升级**：无需物理连接即可更新设备固件
2. **版本查询**：提供当前固件版本和分区信息
3. **安全认证**：基于 PSK（Pre-Shared Key）的授权机制
4. **回滚支持**：利用 ESP-IDF 的 OTA 回滚机制确保升级失败可恢复
5. **WASM 端点共享**：HTTP 服务器与 WASM 上传模块共享

该模块作为设备的"维护接口"，在 8032 端口提供 RESTful API 进行固件生命周期管理。

## 功能点目的

### 1. HTTP OTA 服务器
- **端口**：8032（避免与常见端口冲突）
- **端点**：
  - `GET /ota/status`：查询固件版本和分区状态
  - `POST /ota`：上传并刷写新固件
- **设计理由**：轻量级 HTTP 服务器，无需 HTTPS 证书管理（依赖网络隔离）

### 2. 固件版本查询 (`ota_status_handler`)
- **返回信息**：
  - `version`：固件版本号
  - `date`, `time`：编译日期时间
  - `running_partition`：当前运行分区标签
  - `next_partition`：下次启动分区标签
  - `max_size`：最大固件大小（900KB）
- **用途**：升级前确认当前版本，验证升级结果

### 3. 安全认证机制 (ADR-050)
- **PSK 存储**：NVS 命名空间 `"security"`，键 `"ota_psk"`
- **认证头**：`Authorization: Bearer <psk>`
- **常量时间比较**：防止时序攻击
  ```c
  volatile uint8_t result = 0;
  for (size_t i = 0; i < psk_len; i++) {
      result |= (uint8_t)(s_ota_psk[i] ^ token[i]);
  }
  return result == 0;
  ```
- **降级策略**：无 PSK 配置时允许开放访问（开发环境）

### 4. 固件刷写流程 (`ota_upload_handler`)

```
1. 认证检查 ──→ 失败返回 403
2. 大小检查 ──→ 1B - 900KB 范围
3. 获取更新分区
4. esp_ota_begin() ──→ 开始 OTA 事务
5. 循环接收数据块
   ├── httpd_req_recv() ──→ 读取数据
   ├── esp_ota_write() ──→ 写入 Flash
   └── 进度日志（每 64KB）
6. esp_ota_end() ──→ 验证固件
7. esp_ota_set_boot_partition() ──→ 设置启动分区
8. 返回成功响应
9. vTaskDelay(1000ms) ──→ 等待响应发送
10. esp_restart() ──→ 重启到新固件
```

### 5. 错误处理与恢复
- **接收错误**：中止 OTA，返回 500
- **写入错误**：中止 OTA，返回 500
- **验证错误**：固件损坏，返回 500
- **启动分区设置失败**：返回 500
- **回滚机制**：新固件启动失败自动回滚到旧版本

## 具体技术实现

### 关键常量

```c
#define OTA_PORT 8032                    /* HTTP 服务器端口 */
#define OTA_MAX_SIZE (900 * 1024)        /* 最大固件 900KB */
#define OTA_NVS_NAMESPACE "security"     /* PSK 存储命名空间 */
#define OTA_NVS_KEY "ota_psk"            /* PSK 存储键 */
#define OTA_PSK_MAX_LEN 65               /* SHA-256 hex + null */
```

### 认证检查实现

```c
static bool ota_check_auth(httpd_req_t *req)
{
    /* 无 PSK 配置，开放访问 */
    if (s_ota_psk[0] == '\0') {
        return true;
    }
    
    /* 读取 Authorization 头 */
    char auth_header[128] = {0};
    if (httpd_req_get_hdr_value_str(req, "Authorization", 
                                     auth_header, sizeof(auth_header)) != ESP_OK) {
        return false;
    }
    
    /* 检查 Bearer 前缀 */
    const char *prefix = "Bearer ";
    if (strncmp(auth_header, prefix, strlen(prefix)) != 0) {
        return false;
    }
    
    /* 常量时间比较 */
    const char *token = auth_header + strlen(prefix);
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

### 固件上传处理

```c
static esp_err_t ota_upload_handler(httpd_req_t *req)
{
    /* 1. 认证 */
    if (!ota_check_auth(req)) {
        httpd_resp_send_err(req, HTTPD_403_FORBIDDEN, 
                           "Authentication required");
        return ESP_FAIL;
    }
    
    /* 2. 大小验证 */
    if (req->content_len <= 0 || req->content_len > OTA_MAX_SIZE) {
        httpd_resp_send_err(req, HTTPD_400_BAD_REQUEST,
                           "Invalid firmware size");
        return ESP_FAIL;
    }
    
    /* 3. 获取更新分区 */
    const esp_partition_t *update_partition = 
        esp_ota_get_next_update_partition(NULL);
    if (update_partition == NULL) {
        httpd_resp_send_err(req, HTTPD_500_INTERNAL_SERVER_ERROR,
                           "No OTA partition available");
        return ESP_FAIL;
    }
    
    /* 4. 开始 OTA */
    esp_ota_handle_t ota_handle;
    esp_err_t err = esp_ota_begin(update_partition, 
                                   OTA_WITH_SEQUENTIAL_WRITES, &ota_handle);
    if (err != ESP_OK) {
        httpd_resp_send_err(req, HTTPD_500_INTERNAL_SERVER_ERROR,
                           "OTA begin failed");
        return ESP_FAIL;
    }
    
    /* 5. 接收并写入 */
    char buf[1024];
    int received = 0, total = 0;
    
    while (total < req->content_len) {
        received = httpd_req_recv(req, buf, sizeof(buf));
        if (received <= 0) {
            if (received == HTTPD_SOCK_ERR_TIMEOUT) continue;
            esp_ota_abort(ota_handle);
            return ESP_FAIL;
        }
        
        err = esp_ota_write(ota_handle, buf, received);
        if (err != ESP_OK) {
            esp_ota_abort(ota_handle);
            return ESP_FAIL;
        }
        
        total += received;
        if ((total % (64 * 1024)) == 0) {
            ESP_LOGI(TAG, "OTA progress: %d / %d bytes (%.0f%%)",
                     total, req->content_len,
                     (float)total * 100.0f / (float)req->content_len);
        }
    }
    
    /* 6. 结束并验证 */
    err = esp_ota_end(ota_handle);
    if (err != ESP_OK) {
        httpd_resp_send_err(req, HTTPD_500_INTERNAL_SERVER_ERROR,
                           "OTA validation failed");
        return ESP_FAIL;
    }
    
    /* 7. 设置启动分区 */
    err = esp_ota_set_boot_partition(update_partition);
    if (err != ESP_OK) {
        httpd_resp_send_err(req, HTTPD_500_INTERNAL_SERVER_ERROR,
                           "Set boot partition failed");
        return ESP_FAIL;
    }
    
    /* 8. 响应并重启 */
    const char *resp = "{\"status\":\"ok\",...}";
    httpd_resp_set_type(req, "application/json");
    httpd_resp_send(req, resp, strlen(resp));
    
    vTaskDelay(pdMS_TO_TICKS(1000));
    esp_restart();
    
    return ESP_OK;
}
```

### 服务器配置

```c
static esp_err_t ota_start_server(httpd_handle_t *out_handle)
{
    httpd_config_t config = HTTPD_DEFAULT_CONFIG();
    config.server_port = OTA_PORT;
    config.max_uri_handlers = 12;  /* 为 WASM 端点预留 */
    config.recv_wait_timeout = 30; /* 大文件上传超时 */
    
    httpd_handle_t server = NULL;
    esp_err_t err = httpd_start(&server, &config);
    /* ... */
    
    /* 注册端点 */
    httpd_uri_t status_uri = {
        .uri = "/ota/status",
        .method = HTTP_GET,
        .handler = ota_status_handler,
    };
    httpd_register_uri_handler(server, &status_uri);
    
    httpd_uri_t upload_uri = {
        .uri = "/ota",
        .method = HTTP_POST,
        .handler = ota_upload_handler,
    };
    httpd_register_uri_handler(server, &upload_uri);
    
    if (out_handle) *out_handle = server;
    return ESP_OK;
}
```

## 关键代码路径与文件引用

### 文件依赖

```
ota_update.c
├── ota_update.h         /* 公共 API */
├── esp_log.h            /* 日志 */
├── esp_ota_ops.h        /* OTA 操作 */
├── esp_http_server.h    /* HTTP 服务器 */
├── esp_app_desc.h       /* 应用描述 */
├── nvs_flash.h          /* NVS 访问 */
├── nvs.h                /* PSK 读取 */
└── freertos/FreeRTOS.h  /* vTaskDelay */
```

### 调用关系

**被调用**（由 main.c）：
```c
/* 基础初始化 */
esp_err_t ota_ret = ota_update_init();

/* 扩展初始化（返回服务器句柄给 WASM） */
httpd_handle_t ota_server = NULL;
esp_err_t ota_ret = ota_update_init_ex(&ota_server);
if (ota_server != NULL) {
    wasm_upload_register(ota_server);  /* WASM 共享服务器 */
}
```

**调用外部**（到 wasm_upload.c）：
```c
/* 通过服务器句柄间接调用 */
wasm_upload_register(ota_server);
```

### 模块交互图

```
┌─────────────────┐
│   main.c        │
│  (初始化协调)    │
└────────┬────────┘
         │ ota_update_init_ex(&server)
         ↓
┌─────────────────┐
│  ota_update.c   │
│  (HTTP 服务器)   │
│  端口 8032       │
└────────┬────────┘
         │
    ┌────┴────┐
    ↓         ↓
┌───────┐ ┌───────────┐
│ /ota  │ │ /ota/status│
│(POST) │ │  (GET)     │
└───┬───┘ └───────────┘
    │
    ↓
┌─────────────────┐
│  esp_ota_ops    │
│  (Flash 操作)    │
└─────────────────┘
```

## 依赖与外部交互

### ESP-IDF 依赖

| 组件 | 用途 |
|---|---|
| `esp_http_server` | HTTP 服务器框架 |
| `esp_ota_ops` | OTA 分区操作 |
| `esp_app_format` | 应用描述信息 |
| `nvs_flash` | PSK 存储读取 |

### 分区表依赖

需要正确的分区表配置：
```
# Name,   Type, SubType, Offset,  Size, Flags
otadata,  data, ota,     0x9000,  0x2000
app0,     app,  ota_0,   0x10000, 0x1F0000
app1,     app,  ota_1,   0x200000,0x1F0000
```

### 客户端交互

**查询版本**：
```bash
curl http://device-ip:8032/ota/status
```

**上传固件**：
```bash
curl -X POST http://device-ip:8032/ota \
  -H "Authorization: Bearer <psk>" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @firmware.bin
```

## 风险、边界与改进建议

### 已知风险

1. **网络攻击面**
   - 风险：HTTP 明文传输，PSK 可能被截获
   - 缓解：依赖网络隔离（IoT VLAN）
   - 建议：添加 HTTPS 支持或签名验证

2. **固件验证不足**
   - 风险：仅依赖 ESP-IDF 的 CRC 检查
   - 建议：添加数字签名验证

3. **拒绝服务**
   - 风险：大文件上传耗尽内存
   - 缓解：900KB 大小限制
   - 建议：添加速率限制

4. **回滚失败**
   - 风险：两分区都损坏导致设备变砖
   - 缓解：工厂分区作为最后退路

### 边界条件

| 边界 | 处理 |
|---|---|
| 固件大小 = 0 | 返回 400 Bad Request |
| 固件大小 > 900KB | 返回 400 Bad Request |
| 无 OTA 分区 | 返回 500 Internal Server Error |
| 接收超时 | 重试，持续失败则中止 |
| 写入失败 | 中止 OTA，返回 500 |
| 验证失败 | 固件丢弃，返回 500 |

### 改进建议

1. **HTTPS 支持**
   ```c
   /* 使用 mbedTLS 添加 TLS */
   httpd_ssl_config_t ssl_config = {
       .transport_mode = HTTPD_SSL_TRANSPORT_SECURE,
       .cert_pem = server_cert,
       .prvtkey_pem = server_key,
   };
   ```

2. **固件签名验证**
   ```c
   /* 在 esp_ota_end 后添加签名验证 */
   esp_err_t verify_firmware_signature(const uint8_t *firmware, 
                                        size_t len, 
                                        const uint8_t *signature);
   ```

3. **增量更新**
   ```c
   /* 支持 xdelta3 差分更新 */
   esp_err_t ota_apply_delta(const uint8_t *delta, size_t delta_len);
   ```

4. **更新进度通知**
   ```c
   /* WebSocket 或 SSE 实时进度 */
   void ota_register_progress_callback(ota_progress_cb_t cb);
   ```

5. **A/B 测试模式**
   ```c
   /* 新固件试运行，成功后确认 */
   esp_err_t ota_confirm_new_firmware(void);
   esp_err_t ota_rollback(void);
   ```

6. **批量更新**
   ```c
   /* 集群协调更新 */
   esp_err_t ota_schedule_rolling_update(const char *node_list);
   ```

### 测试建议

1. **正常升级流程**：验证完整升级和重启
2. **中断恢复**：升级过程中断电，验证回滚
3. **认证测试**：验证 PSK 认证和开放模式
4. **边界测试**：大小边界、格式错误固件
5. **并发测试**：多客户端同时请求
6. **长时间稳定性**：服务器长期运行测试
