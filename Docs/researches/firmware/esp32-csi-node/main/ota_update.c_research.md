# ota_update.c 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/ota_update.c`
- **大小**: 9,029 bytes
- **所属模块**: ESP32-S3 CSI Node - OTA 固件更新
- **架构标准**: ADR-050

---

## 1. 场景与职责

### 1.1 核心定位
`ota_update.c` 实现了**安全的 HTTP OTA（Over-The-Air）固件更新机制**，允许远程更新设备固件而无需物理访问，同时提供回滚保护和预共享密钥（PSK）认证。

### 1.2 运行场景

| 场景 | 描述 |
|------|------|
| **开发调试** | 无 PSK 认证，方便快速迭代 |
| **生产部署** | NVS 配置 PSK，强制认证 |
| **固件回滚** | 新固件异常时自动回滚到旧版本 |
| **批量更新** | 通过脚本批量推送固件到多个节点 |
| **紧急修复** | 远程修复安全漏洞或严重 bug |

### 1.3 关键职责

1. **HTTP 服务端**: 在端口 8032 提供 REST API
2. **认证控制**: PSK 预共享密钥认证（可选但推荐）
3. **固件验证**: 大小检查、分区可用性验证
4. **安全写入**: 使用 ESP-IDF OTA API 原子写入
5. **自动重启**: 更新成功后自动重启到新固件

---

## 2. 功能点目的

### 2.1 HTTP API 端点

| 方法 | 路径 | 功能 | 认证 |
|------|------|------|------|
| GET | `/ota/status` | 查询固件版本和分区信息 | 可选 |
| POST | `/ota` | 上传并刷写新固件 | 必需（如果配置了 PSK）|

### 2.2 状态端点响应

```json
{
  "version": "1.2.3",
  "date": "Jan 15 2024",
  "time": "14:30:00",
  "running_partition": "ota_0",
  "next_partition": "ota_1",
  "max_size": 921600
}
```

**用途**:
- 版本检查: 确认当前固件版本
- 分区信息: 了解可用更新分区
- 容量规划: 确认新固件是否可放入

### 2.3 认证机制 (ADR-050)

**PSK 存储**:
```c
#define OTA_NVS_NAMESPACE "security"
#define OTA_NVS_KEY       "ota_psk"
```

**认证流程**:
1. 从 NVS 加载 PSK（如果存在）
2. 检查 HTTP `Authorization` 头
3. 验证 `Bearer <token>` 格式
4. 常量时间比较防止时序攻击

**常量时间比较**:
```c
volatile uint8_t result = 0;
for (size_t i = 0; i < psk_len; i++) {
    result |= (uint8_t)(s_ota_psk[i] ^ token[i]);
}
return result == 0;
```

### 2.4 固件更新流程

```
1. 认证检查
   └── 失败 -> HTTP 403

2. 大小验证
   └── 无效 (<=0 或 >900KB) -> HTTP 400

3. 获取更新分区
   └── 无可用分区 -> HTTP 500

4. 开始 OTA
   └── esp_ota_begin() -> OTA 句柄

5. 分块接收和写入
   ├── httpd_req_recv() 读取 1KB 块
   ├── esp_ota_write() 写入 Flash
   └── 每 64KB 打印进度

6. 完成 OTA
   ├── esp_ota_end() 验证固件
   ├── esp_ota_set_boot_partition() 设置启动分区
   └── 响应 HTTP 200

7. 延迟重启
   ├── vTaskDelay(1000ms) 等待响应发送
   └── esp_restart()
```

---

## 3. 具体技术实现

### 3.1 核心常量

```c
#define OTA_PORT 8032                    // HTTP 服务端口
#define OTA_MAX_SIZE (900 * 1024)        // 最大固件 900KB
#define OTA_PSK_MAX_LEN 65               // PSK 最大长度 (SHA-256 hex)
#define OTA_NVS_NAMESPACE "security"     // NVS 命名空间
#define OTA_NVS_KEY "ota_psk"            // PSK 键名
```

### 3.2 认证实现

```c
static bool ota_check_auth(httpd_req_t *req)
{
    // 1. 无 PSK 配置 -> 允许访问（开发模式）
    if (s_ota_psk[0] == '\0') return true;
    
    // 2. 读取 Authorization 头
    char auth_header[128];
    if (httpd_req_get_hdr_value_str(req, "Authorization", ...) != ESP_OK) {
        return false;
    }
    
    // 3. 验证 Bearer 前缀
    const char *prefix = "Bearer ";
    if (strncmp(auth_header, prefix, strlen(prefix)) != 0) return false;
    
    // 4. 常量时间比较
    const char *token = auth_header + strlen(prefix);
    // ... XOR 比较
}
```

### 3.3 固件上传处理

```c
static esp_err_t ota_upload_handler(httpd_req_t *req)
{
    // 认证检查
    if (!ota_check_auth(req)) {
        httpd_resp_send_err(req, HTTPD_403_FORBIDDEN, ...);
        return ESP_FAIL;
    }
    
    // 大小验证
    if (req->content_len <= 0 || req->content_len > OTA_MAX_SIZE) {
        httpd_resp_send_err(req, HTTPD_400_BAD_REQUEST, ...);
        return ESP_FAIL;
    }
    
    // 获取更新分区
    const esp_partition_t *update_partition = esp_ota_get_next_update_partition(NULL);
    if (update_partition == NULL) { ... }
    
    // 开始 OTA
    esp_ota_handle_t ota_handle;
    esp_err_t err = esp_ota_begin(update_partition, OTA_WITH_SEQUENTIAL_WRITES, &ota_handle);
    
    // 分块接收
    char buf[1024];
    int received = 0, total = 0;
    while (total < req->content_len) {
        received = httpd_req_recv(req, buf, sizeof(buf));
        if (received <= 0) { ... }
        
        err = esp_ota_write(ota_handle, buf, received);
        if (err != ESP_OK) { ... }
        
        total += received;
        // 每 64KB 打印进度
    }
    
    // 完成和重启
    esp_ota_end(ota_handle);
    esp_ota_set_boot_partition(update_partition);
    esp_restart();
}
```

### 3.4 HTTP 服务器配置

```c
static esp_err_t ota_start_server(httpd_handle_t *out_handle)
{
    httpd_config_t config = HTTPD_DEFAULT_CONFIG();
    config.server_port = OTA_PORT;
    config.max_uri_handlers = 12;  // 预留 WASM 端点槽位
    config.recv_wait_timeout = 30; // 大文件上传超时
    
    httpd_start(&server, &config);
    
    // 注册 URI 处理器
    httpd_register_uri_handler(server, &status_uri);   // GET /ota/status
    httpd_register_uri_handler(server, &upload_uri);   // POST /ota
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
ota_update.c
├── 头文件包含 (L11-19)
├── 常量定义 (L23-34)
├── 静态变量 (L36-37)
├── 认证函数 (L44-73)
│   └── ota_check_auth()
├── 状态处理器 (L76-97)
│   └── ota_status_handler()
├── 上传处理器 (L100-199)
│   └── ota_upload_handler()
├── 服务器启动 (L202-242)
│   └── ota_start_server()
└── 公共 API (L244-266)
    ├── ota_update_init()
    └── ota_update_init_ex()
```

### 4.2 调用链

#### 初始化流程
```
main.c: ota_update_init_ex(&ota_server)
├── 从 NVS 加载 PSK
│   └── nvs_open("security", ...)
│   └── nvs_get_str(..., "ota_psk", ...)
└── ota_start_server()
    ├── httpd_start()
    ├── 注册 /ota/status
    └── 注册 /ota
```

#### 更新流程
```
Client POST /ota (firmware.bin)
└── ota_upload_handler()
    ├── ota_check_auth()
    ├── esp_ota_get_next_update_partition()
    ├── esp_ota_begin()
    ├── 循环: httpd_req_recv() -> esp_ota_write()
    ├── esp_ota_end()
    ├── esp_ota_set_boot_partition()
    └── esp_restart()
```

### 4.3 依赖关系

```
ota_update.c
├── 依赖的头文件
│   ├── "ota_update.h"
│   ├── <string.h>
│   ├── "esp_log.h"
│   ├── "esp_ota_ops.h"      // OTA API
│   ├── "esp_http_server.h"  // HTTP 服务器
│   ├── "esp_app_desc.h"     // 应用描述
│   ├── "nvs_flash.h"
│   └── "nvs.h"
├── 被依赖的模块
│   └── main.c               (初始化调用)
```

---

## 5. 依赖与外部交互

### 5.1 ESP-IDF 组件

| 组件 | 用途 | 关键 API |
|------|------|----------|
| `esp_https_ota` | OTA 操作 | `esp_ota_begin`, `esp_ota_write`, `esp_ota_end` |
| `esp_http_server` | HTTP 服务 | `httpd_start`, `httpd_register_uri_handler` |
| `nvs_flash` | PSK 存储 | `nvs_open`, `nvs_get_str` |
| `app_update` | 分区管理 | `esp_ota_get_running_partition`, `esp_ota_set_boot_partition` |

### 5.2 NVS 交互

```c
// 读取 PSK
nvs_handle_t nvs;
if (nvs_open(OTA_NVS_NAMESPACE, NVS_READONLY, &nvs) == ESP_OK) {
    size_t len = sizeof(s_ota_psk);
    if (nvs_get_str(nvs, OTA_NVS_KEY, s_ota_psk, &len) == ESP_OK) {
        ESP_LOGI(TAG, "OTA PSK loaded (%d chars)", (int)len - 1);
    }
    nvs_close(nvs);
}
```

### 5.3 分区表依赖

```
# 典型的分区表配置
ota_0,    app,  ota_0,   0x10000,   0x1F0000  # 约 2MB
ota_1,    app,  ota_1,   0x200000,  0x1F0000  # 约 2MB
```

**要求**:
- 至少两个 OTA 分区
- 每个分区足够容纳最大固件（900KB）

---

## 6. 风险、边界与改进建议

### 6.1 安全风险

| 风险 | 等级 | 描述 | 缓解 |
|------|------|------|------|
| 未授权更新 | **高** | 无 PSK 时任何人可更新 | 生产环境必须配置 PSK |
| 中间人攻击 | 中 | HTTP 明文传输 | 使用 HTTPS 或 VPN |
| 固件篡改 | 中 | 无签名验证 | 添加固件签名验证 |
| 拒绝服务 | 低 | 大文件导致内存耗尽 | 900KB 大小限制 |

### 6.2 边界条件

1. **固件大小**
   ```c
   // 最小: 1 byte (实际上不可能)
   // 最大: 900KB (OTA_MAX_SIZE)
   // 原因: 匹配 CI 二进制大小门限
   ```

2. **PSK 长度**
   ```c
   // 最大: 64 字符 (SHA-256 hex) + null
   // 格式: 64 个十六进制字符
   ```

3. **上传超时**
   ```c
   // 接收超时: 30 秒
   // 适合慢速网络，但可能被利用
   ```

### 6.3 改进建议

#### 高优先级

1. **强制认证**
   ```c
   // 当前: 无 PSK 时允许访问
   // 建议: 添加编译选项强制认证
   #ifdef CONFIG_OTA_FORCE_AUTH
   if (s_ota_psk[0] == '\0') {
       ESP_LOGE(TAG, "OTA auth required but no PSK configured");
       return ESP_ERR_INVALID_STATE;
   }
   #endif
   ```

2. **固件签名验证**
   ```c
   // 添加 Ed25519 签名验证
   esp_err_t ota_verify_signature(const uint8_t *firmware, size_t len,
                                   const uint8_t *signature);
   ```

#### 中优先级

3. **HTTPS 支持**
   ```c
   // 使用 esp_https_server 替代 esp_http_server
   httpd_ssl_config_t conf = HTTPD_SSL_CONFIG_DEFAULT();
   conf.cacert_pem = server_cert;
   conf.prvtkey_pem = server_key;
   ```

4. **进度回调**
   ```c
   // 允许客户端轮询更新进度
   typedef void (*ota_progress_cb_t)(int percent);
   void ota_set_progress_callback(ota_progress_cb_t cb);
   ```

5. **更新确认机制**
   ```c
   // 新固件启动后发送确认
   // 无确认则自动回滚
   esp_ota_mark_app_valid_cancel_rollback();
   ```

#### 低优先级

6. **差分更新**
   ```c
   // 只传输差异部分，减少流量
   esp_err_t ota_apply_delta_patch(const uint8_t *patch, size_t len);
   ```

7. **多分区并行下载**
   ```c
   // 支持分片下载，提高可靠性
   // Range: bytes=0-99999
   ```

8. **更新日志**
   ```c
   // 记录更新历史到 NVS
   typedef struct {
       char version[32];
       uint32_t timestamp;
       uint8_t result;  // 0=success, 1=failed
   } ota_history_entry_t;
   ```

### 6.4 测试覆盖建议

| 测试场景 | 验证点 |
|----------|--------|
| 无认证更新 | 开发模式允许，生产模式拒绝 |
| 错误 PSK | HTTP 403 |
| 超大固件 | HTTP 400 |
| 正常更新 | 成功刷写并重启 |
| 损坏固件 | esp_ota_end 失败，不重启 |
| 网络中断 | 超时处理，不损坏现有固件 |

---

## 7. 与 ADR-050 的关联

### 7.1 ADR-050 要求

> OTA 更新必须使用预共享密钥（PSK）认证，防止未授权固件刷写

### 7.2 实现映射

| ADR-050 要求 | 本文件实现 |
|--------------|------------|
| PSK 存储 | NVS "security" 命名空间 |
| Bearer Token | `Authorization: Bearer <psk>` |
| 常量时间比较 | XOR 循环比较 |
| 可选禁用 | 无 PSK 时允许访问（开发模式） |

### 7.3 安全建议

```bash
# 生产环境配置 PSK
idf.py -p /dev/ttyUSB0 nvs_set security ota_psk str "$(openssl rand -hex 32)"

# 更新固件
curl -X POST http://192.168.1.100:8032/ota \
  -H "Authorization: Bearer <psk>" \
  --data-binary @firmware.bin
```
