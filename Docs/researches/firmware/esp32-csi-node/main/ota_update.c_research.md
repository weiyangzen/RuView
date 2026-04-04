# ota_update.c 深度研究文档

## 1. 场景与职责

`ota_update.c` 实现 **ADR-050** 规范，提供 ESP32-S3 CSI Node 的 HTTP OTA（Over-The-Air）固件更新功能。核心职责：

- **安全固件更新**：基于 ESP-IDF 原生 OTA API，支持回滚
- **身份验证**：可选 PSK（Pre-Shared Key）Bearer Token 验证
- **进度报告**：64KB 粒度的更新进度日志
- **原子切换**：验证成功后自动设置启动分区并重启

### 运行场景
1. **开发迭代**：快速部署测试固件
2. **生产维护**：远程修复漏洞或添加功能
3. **批量更新**：配合集群管理同时更新多设备

## 2. 功能点目的

### 2.1 HTTP 服务端点

| 方法 | 路径 | 功能 | 认证 |
|------|------|------|------|
| GET | `/ota/status` | 查询固件版本和分区信息 | 可选 |
| POST | `/ota` | 上传并刷写固件 | 可选 |

### 2.2 安全机制

**PSK 认证流程**：
```
1. 启动时从 NVS 加载 PSK（namespace="security", key="ota_psk"）
2. 请求检查 Authorization: Bearer <psk> 头
3. 常量时间比较防止时序攻击
4. 无 PSK 时允许匿名访问（开发模式）
```

**常量时间比较**：
```c
volatile uint8_t result = 0;
for (size_t i = 0; i < psk_len; i++) {
    result |= (uint8_t)(s_ota_psk[i] ^ token[i]);
}
return result == 0;
```

### 2.3 固件验证

| 检查项 | 实现 | 失败处理 |
|--------|------|----------|
| 大小限制 | 1B - 900KB | 返回 400 Bad Request |
| 分区可用性 | `esp_ota_get_next_update_partition()` | 返回 500 Internal Error |
| 写入验证 | `esp_ota_write()` 返回值 | 中止并清理 |
| 最终校验 | `esp_ota_end()` | 返回 500，不切换分区 |
| 启动设置 | `esp_ota_set_boot_partition()` | 返回 500 |

## 3. 具体技术实现

### 3.1 初始化流程

```c
ota_update_init()
├── 从 NVS 加载 PSK
│   └── nvs_open("security", NVS_READONLY)
│   └── nvs_get_str(nvs, "ota_psk", s_ota_psk, &len)
│   └── 记录认证状态（启用/禁用）
└── ota_start_server()
    ├── httpd_start()  // 端口 8032
    ├── 注册 /ota/status (GET)
    └── 注册 /ota (POST)
```

### 3.2 固件上传处理

```c
ota_upload_handler(httpd_req_t *req)
├── 认证检查 ota_check_auth()
├── 大小验证 (1B - 900KB)
├── 获取更新分区 esp_ota_get_next_update_partition()
├── 开始 OTA esp_ota_begin(partition, OTA_WITH_SEQUENTIAL_WRITES, &handle)
├── 循环接收数据
│   ├── httpd_req_recv(req, buf, 1024)
│   ├── esp_ota_write(handle, buf, received)
│   └── 每 64KB 记录进度日志
├── 结束 OTA esp_ota_end(handle)
├── 设置启动分区 esp_ota_set_boot_partition(partition)
├── 发送成功响应
└── 延迟 1 秒后 esp_restart()
```

### 3.3 错误处理

| 错误场景 | HTTP 状态 | 日志级别 | 清理动作 |
|----------|-----------|----------|----------|
| 认证失败 | 403 Forbidden | WARNING | 无 |
| 大小无效 | 400 Bad Request | WARNING | 无 |
| 无可用分区 | 500 Internal Error | ERROR | 无 |
| OTA 开始失败 | 500 | ERROR | 无 |
| 接收超时 | 继续重试 | INFO | 无 |
| 接收错误 | 500 | ERROR | esp_ota_abort() |
| 写入失败 | 500 | ERROR | esp_ota_abort() |
| OTA 结束失败 | 500 | ERROR | 无（已自动清理） |
| 设置启动失败 | 500 | ERROR | 无 |

### 3.4 状态查询响应格式

```json
{
  "version": "1.2.3",
  "date": "Jan 15 2024",
  "time": "14:30:00",
  "running_partition": "factory",
  "next_partition": "ota_0",
  "max_size": 921600
}
```

## 4. 关键代码路径与文件引用

### 4.1 核心函数

| 函数 | 行号 | 功能 |
|------|------|------|
| `ota_update_init()` | 244 | 旧版初始化（不返回句柄） |
| `ota_update_init_ex()` | 263 | 新版初始化（返回 HTTP 句柄） |
| `ota_start_server()` | 203 | 内部：启动 HTTP 服务 |
| `ota_status_handler()` | 78 | GET /ota/status 处理 |
| `ota_upload_handler()` | 102 | POST /ota 处理 |
| `ota_check_auth()` | 44 | PSK 认证验证 |

### 4.2 文件依赖

```
ota_update.c
├── ota_update.h       # 公共 API 声明
├── esp_log.h          # 日志
├── esp_ota_ops.h      # OTA 操作 API
├── esp_http_server.h  # HTTP 服务器
├── esp_app_desc.h     # 应用描述信息
├── nvs_flash.h        # NVS 访问
├── nvs.h              # NVS 操作
└── string.h           # 字符串操作
```

### 4.3 主程序集成

```c
// main.c:200-209
#ifndef CONFIG_CSI_MOCK_SKIP_WIFI_CONNECT
    esp_err_t ota_ret = ota_update_init_ex(&ota_server);
    if (ota_ret != ESP_OK) {
        ESP_LOGW(TAG, "OTA server init failed: %s", esp_err_to_name(ota_ret));
    }
#else
    ESP_LOGI(TAG, "Mock CSI mode: skipping OTA server");
#endif

// WASM 上传端点复用 OTA 服务器
// main.c:217-218
if (ota_server != NULL) {
    wasm_upload_register(ota_server);
}
```

## 5. 依赖与外部交互

### 5.1 ESP-IDF 组件

| 组件 | 用途 |
|------|------|
| `app_update` | OTA 分区操作 |
| `esp_http_server` | HTTP 服务端 |
| `nvs_flash` | PSK 持久化存储 |

### 5.2 NVS 配置

```c
#define OTA_NVS_NAMESPACE "security"
#define OTA_NVS_KEY       "ota_psk"
#define OTA_PSK_MAX_LEN   65  // hex-encoded SHA-256
```

**设置 PSK**：
```bash
idf.py -p /dev/ttyUSB0 nvs_set ota_psk str -v "my_secret_key_12345"
```

### 5.3 与其他模块协作

```
OTA Server (port 8032)
    ├── /ota/status ────────→ 固件信息查询
    ├── /ota (POST) ────────→ 固件更新
    └── WASM endpoints ─────→ wasm_upload.c 注册
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 等级 | 描述 |
|------|------|------|
| 中间人攻击 | 高 | HTTP 明文传输，固件可被截获篡改 |
| 拒绝服务 | 中 | 大文件上传消耗 Flash 写入寿命 |
| 认证绕过 | 中 | 无 PSK 时完全开放 |
| 断电损坏 | 低 | 写入过程中断电可能导致分区损坏 |
| 版本回退 | 低 | 无版本检查，可刷写旧固件 |

### 6.2 边界条件

- **最大固件大小**：900KB（`OTA_MAX_SIZE`）
- **PSK 长度**：最大 64 字符 + 终止符
- **接收缓冲区**：1024 字节
- **接收超时**：30 秒（`config.recv_wait_timeout`）
- **重启延迟**：1000ms（确保响应发送完成）

### 6.3 改进建议

1. **HTTPS 支持**：
   ```c
   // 建议：添加 TLS 支持
   #ifdef CONFIG_OTA_HTTPS
       httpd_ssl_config_t ssl_config = ...;
       httpd_ssl_start(&server, &ssl_config);
   #endif
   ```

2. **固件签名验证**：
   ```c
   // 建议：刷写前验证固件签名
   esp_err_t ota_verify_signature(const uint8_t *firmware, size_t len,
                                   const uint8_t *pubkey);
   ```

3. **版本兼容性检查**：
   ```c
   // 建议：检查固件版本兼容性
   typedef struct {
       uint16_t major;
       uint16_t minor;
       uint16_t patch;
       uint32_t min_esp_idf_version;
   } ota_version_requirements_t;
   ```

4. **差分更新**：
   ```c
   // 建议：支持增量更新减少传输量
   esp_err_t ota_apply_delta(const uint8_t *delta, size_t len);
   ```

5. **更新确认机制**：
   ```c
   // 建议：新固件启动后需确认，否则自动回滚
   void ota_mark_valid(void);  // 应用层调用确认
   // ESP-IDF 已支持：CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE
   ```

6. **速率限制**：
   ```c
   // 建议：限制更新频率保护 Flash
   #define OTA_MIN_INTERVAL_HOURS 24
   ```

7. **双分区原子更新**：
   ```c
   // 当前：单分区顺序写入
   // 建议：双缓冲区，验证后原子切换
   ```

8. **诊断增强**：
   ```c
   // 建议：添加详细诊断端点
   GET /ota/diagnostics
   {
       "total_updates": 10,
       "successful_updates": 9,
       "rollback_count": 1,
       "last_update_time": "2024-01-15T14:30:00Z",
       "flash_write_cycles": 1500
   }
   ```
