# ota_update.c 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/ota_update.c`
- **大小**: 9,029 bytes
- **功能**: HTTP OTA 固件更新服务器实现

---

## 一、场景与职责

### 1.1 定位
`ota_update.c` 实现 ESP32-S3 CSI 节点的无线固件更新功能，通过 HTTP 服务器接收新固件并写入 OTA 分区。它是设备远程维护的关键组件。

### 1.2 核心职责
1. **HTTP 服务**: 在端口 8032 提供 OTA 端点
2. **固件接收**: 分块接收二进制固件（最大 900KB）
3. **安全验证**: ADR-050 PSK 认证防止未授权更新
4. **原子更新**: 使用 ESP-IDF OTA API 确保更新完整性
5. **回滚支持**: 集成 ESP-IDF 固件回滚机制

### 1.3 运行场景
| 场景 | 说明 |
|------|------|
| 正常启动 | 启动 HTTP 服务器，等待更新请求 |
| 固件上传 | 接收 POST /ota，验证、写入、重启 |
| 状态查询 | 响应 GET /ota/status 返回版本信息 |
| 认证失败 | 返回 403，记录警告日志 |
| 更新失败 | 回滚到上一版本 |

---

## 二、功能点目的

### 2.1 HTTP 端点

#### GET /ota/status
```c
// 行 78-97
static esp_err_t ota_status_handler(httpd_req_t *req)
```

**响应格式**:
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
- 版本检查
- 分区状态监控
- 更新前容量验证

#### POST /ota
```c
// 行 102-200
static esp_err_t ota_upload_handler(httpd_req_t *req)
```

**处理流程**:
1. ADR-050 认证检查
2. 固件大小验证 (1B - 900KB)
3. 获取 OTA 分区
4. 分块接收（1024 字节缓冲区）
5. 写入 OTA 分区
6. 验证并设置启动分区
7. 响应成功并重启

### 2.2 ADR-050 安全认证
```c
// 行 44-73
static bool ota_check_auth(httpd_req_t *req)
```

**认证流程**:
```
1. 检查 s_ota_psk 是否为空
   └── 空 → 认证通过（开发模式）
   
2. 读取 Authorization 头
   └── 不存在 → 认证失败
   
3. 验证 Bearer 前缀
   └── 不匹配 → 认证失败
   
4. 常数时间比较 PSK
   └── 不匹配 → 认证失败
   └── 匹配 → 认证通过
```

**常数时间比较**:
```c
// 行 68-72: 防止时序攻击
volatile uint8_t result = 0;
for (size_t i = 0; i < psk_len; i++) {
    result |= (uint8_t)(s_ota_psk[i] ^ token[i]);
}
return result == 0;
```

### 2.3 PSK 管理
```c
// 行 36-37
static char s_ota_psk[OTA_PSK_MAX_LEN] = {0};

// NVS 存储
#define OTA_NVS_NAMESPACE "security"
#define OTA_NVS_KEY       "ota_psk"
```

**加载流程**:
```c
// 行 247-258
nvs_open("security", NVS_READONLY, &nvs)
└── 成功 → nvs_get_str(nvs, "ota_psk", s_ota_psk, &len)
    └── 成功 → 启用认证
    └── 失败 → 警告：认证禁用
└── 失败 → 警告：命名空间不存在
```

### 2.4 固件写入流程
```c
// 行 120-170
esp_ota_begin(update_partition, OTA_WITH_SEQUENTIAL_WRITES, &ota_handle)
    │
    ▼
while (total < req->content_len) {
    received = httpd_req_recv(req, buf, sizeof(buf));
    esp_ota_write(ota_handle, buf, received);
    total += received;
    // 每 64KB 输出进度日志
}
    │
    ▼
esp_ota_end(ota_handle)
esp_ota_set_boot_partition(update_partition)
```

---

## 三、具体技术实现

### 3.1 配置常量
```c
#define OTA_PORT              8032           // HTTP 服务端口
#define OTA_MAX_SIZE          (900 * 1024)   // 最大固件 900KB
#define OTA_NVS_NAMESPACE     "security"     // NVS 命名空间
#define OTA_NVS_KEY           "ota_psk"      // PSK 键名
#define OTA_PSK_MAX_LEN       65             // 十六进制 SHA-256 + null
```

### 3.2 HTTP 服务器配置
```c
// 行 205-210
httpd_config_t config = HTTPD_DEFAULT_CONFIG();
config.server_port = OTA_PORT;
config.max_uri_handlers = 12;        // 为 WASM 端点预留
config.recv_wait_timeout = 30;       // 大文件上传超时
```

### 3.3 URI 处理器注册
```c
// 行 220-234
httpd_uri_t status_uri = {
    .uri      = "/ota/status",
    .method   = HTTP_GET,
    .handler  = ota_status_handler,
};

httpd_uri_t upload_uri = {
    .uri      = "/ota",
    .method   = HTTP_POST,
    .handler  = ota_upload_handler,
};
```

### 3.4 错误处理
| 错误场景 | HTTP 状态 | 日志级别 |
|----------|-----------|----------|
| 认证失败 | 403 | WARNING |
| 固件大小无效 | 400 | ERROR |
| 无 OTA 分区 | 500 | ERROR |
| OTA 开始失败 | 500 | ERROR |
| 接收错误 | 500 | ERROR |
| 写入失败 | 500 | ERROR |
| 验证失败 | 500 | ERROR |
| 设置启动分区失败 | 500 | ERROR |

---

## 四、关键代码路径与文件引用

### 4.1 文件依赖
```
ota_update.c
├── ota_update.h           // 公共接口
├── esp_log.h              // 日志
├── esp_ota_ops.h          // OTA API
├── esp_http_server.h      // HTTP 服务器
├── esp_app_desc.h         // 应用描述
├── nvs_flash.h            // NVS
├── nvs.h                  // NVS 操作
└── string.h               // 字符串操作
```

### 4.2 调用链
```
main.c
├── ota_update_init_ex(&ota_server)
│   └── ota_start_server()
│       ├── [首次调用] 加载 PSK from NVS
│       ├── httpd_start()
│       ├── httpd_register_uri_handler(/ota/status)
│       └── httpd_register_uri_handler(/ota)
│
└── [HTTP 请求到达]
    ├── GET /ota/status → ota_status_handler()
    │   └── esp_app_get_description()
    │   └── esp_ota_get_running_partition()
    │   └── esp_ota_get_next_update_partition()
    │
    └── POST /ota → ota_upload_handler()
        ├── ota_check_auth() [ADR-050]
        ├── esp_ota_get_next_update_partition()
        ├── esp_ota_begin()
        ├── httpd_req_recv() [循环]
        ├── esp_ota_write()
        ├── esp_ota_end()
        ├── esp_ota_set_boot_partition()
        └── esp_restart()
```

### 4.3 与 wasm_upload.c 的协作
```c
// main.c 行 217-218
if (ota_server != NULL) {
    wasm_upload_register(ota_server);  // 复用 HTTP 服务器
}
```

`ota_update_init_ex()` 返回服务器句柄，允许其他模块注册额外端点。

---

## 五、依赖与外部交互

### 5.1 ESP-IDF 组件
| 组件 | 用途 |
|------|------|
| `esp_http_server` | HTTP 服务器框架 |
| `app_update` | OTA 分区操作 |
| `nvs_flash` | PSK 存储 |

### 5.2 外部系统交互
```
OTA Client (curl/Python/...)
    │
    │ HTTP POST /ota
    │ Authorization: Bearer <psk>
    │ Content-Type: application/octet-stream
    │
    ▼
┌─────────────────┐
│ ESP32-S3        │
│  ota_update.c   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ OTA Partition   │
│ (Flash)         │
└─────────────────┘
```

### 5.3 分区表依赖
```
# partitions_display.csv (示例)
ota_0,    app,  ota_0,   ,  1500K
ota_1,    app,  ota_1,   ,  1500K
```

OTA_MAX_SIZE (900KB) 必须小于分区大小。

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### R1: 认证绕过（开发模式）
**问题**: 无 PSK 时认证完全禁用  
**影响**: 开发便利但生产环境危险  
**缓解**: 生产构建必须配置 PSK

#### R2: 固件大小限制
**问题**: 硬编码 900KB 限制  
**影响**: 大固件无法更新  
**建议**: 动态查询分区大小

#### R3: 无断点续传
**问题**: 大文件上传失败需从头开始  
**影响**: 网络不稳定时更新困难  
**建议**: 实现 Range 请求支持

#### R4: 单连接限制
**问题**: ESP-IDF HTTP 服务器单线程  
**影响**: 并发更新请求阻塞  
**现状**: 嵌入式场景可接受

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| content_len = 0 | 400 错误 |
| content_len > 900KB | 400 错误 |
| 接收超时 | 重试，最终失败 |
| OTA 分区满 | 500 错误 |
| 验证失败 | 回滚，500 错误 |

### 6.3 改进建议

#### I1: 固件签名验证
```c
// 建议添加
esp_err_t ota_verify_signature(const uint8_t *firmware, size_t len,
                                const uint8_t *pubkey);
```

#### I2: 更新进度通知
```c
// 建议添加 WebSocket 或 SSE
esp_err_t ota_subscribe_progress(void (*callback)(int percent));
```

#### I3: 双分区验证
```c
// 建议添加：启动前验证新固件
esp_err_t ota_verify_new_firmware(void);
```

#### I4: 自动回滚触发
```c
// 建议添加：启动失败计数
check_boot_count() → 连续失败 3 次 → 自动回滚
```

#### I5: 差分更新
```c
// 建议添加：支持 xdelta 差分包
esp_err_t ota_apply_delta(const uint8_t *delta, size_t len);
```

### 6.4 安全加固建议
1. **强制 PSK**: 生产构建添加 `#ifdef PRODUCTION_BUILD` 强制 PSK
2. **固件签名**: 验证固件签名防止恶意固件
3. **HTTPS**: 使用 TLS 加密传输
4. **速率限制**: 限制更新请求频率
5. **审计日志**: 记录所有更新操作

---

## 七、性能特征

| 指标 | 值 | 说明 |
|------|-----|------|
| 服务端口 | 8032 | 非标准 HTTP 端口 |
| 最大固件 | 900 KB | 约 3.6MBit 在 2.4GHz WiFi |
| 接收缓冲区 | 1024 bytes | 平衡内存与效率 |
| 进度日志间隔 | 64 KB | 约 14 次日志/900KB |
| 重启延迟 | 1000 ms | 确保响应发送完成 |

---

## 八、ADR-050 合规性

| 要求 | 实现 | 代码位置 |
|------|------|----------|
| PSK 存储 | NVS "security"/"ota_psk" | 行 247-258 |
| Bearer 认证 | Authorization: Bearer <psk> | 行 51-64 |
| 常数时间比较 | XOR 累加比较 | 行 68-72 |
| 可选禁用 | 空 PSK 禁用认证 | 行 46-49 |
| 失败日志 | 认证失败记录警告 | 行 106-109 |
