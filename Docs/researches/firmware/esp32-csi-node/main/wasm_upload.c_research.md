# wasm_upload.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_upload.c` 实现 ADR-040 的 HTTP 管理接口，提供 RESTful API 用于 WASM 模块的上传、列表查询、启动/停止控制和卸载。该模块运行在现有的 OTA HTTP 服务器上（端口 8032），与固件 OTA 功能共享服务器实例。

### 1.2 运行环境
- **硬件平台**: ESP32-S3
- **网络服务**: HTTP 服务器 (端口 8032)
- **运行上下文**: HTTP 请求处理上下文（系统任务）
- **依赖**: OTA 服务器已初始化

### 1.3 核心职责
1. **WASM 模块上传**: 支持 RVF 容器和原始 WASM 两种格式
2. **签名验证**: Ed25519 签名验证（可配置跳过用于开发）
3. **模块管理**: 启动、停止、卸载模块
4. **状态查询**: 列出所有模块的状态和统计信息

### 1.4 支持的端点

| 方法 | 路径 | 功能 |
|------|------|------|
| POST | `/wasm/upload` | 上传 RVF 或原始 WASM |
| GET | `/wasm/list` | 列出所有模块状态 |
| POST | `/wasm/start/:id` | 启动指定模块 |
| POST | `/wasm/stop/:id` | 停止指定模块 |
| DELETE | `/wasm/:id` | 卸载指定模块 |

---

## 2. 功能点目的

### 2.1 上传格式支持

#### 格式1: RVF 容器（推荐）
```
[RVF Header: 32 bytes]
[Manifest: 96 bytes]
[WASM Payload: N bytes]
[Ed25519 Signature: 64 bytes]
[Test Vectors: M bytes] (可选)
```

**优势**:
- 包含模块元数据（名称、能力、预算）
- 数字签名保证完整性
- 支持版本控制和构建哈希验证

#### 格式2: 原始 WASM（仅开发）
```
[WASM Binary: N bytes]
```

**限制**:
- 需要 `CONFIG_WASM_SKIP_SIGNATURE` 配置
- 无元数据，使用默认预算和能力
- 生产环境禁用

### 2.2 签名验证流程

```
接收上传数据
    ↓
检测格式 (RVF vs 原始 WASM)
    ↓
如果是 RVF:
    解析 RVF 头
    验证构建哈希 (SHA-256)
    检查签名存在
    使用 NVS 中公钥验证签名
    失败 → 返回 403 Forbidden
    ↓
加载 WASM 到运行时
    ↓
应用 Manifest 元数据
    ↓
自动启动模块
    ↓
返回 JSON 响应
```

### 2.3 安全模型

| 场景 | 行为 |
|------|------|
| 签名验证启用 + RVF 带签名 | 允许上传 |
| 签名验证启用 + RVF 无签名 | 拒绝 (403) |
| 签名验证启用 + 原始 WASM | 拒绝 (403) |
| 签名验证禁用 + RVF | 允许上传 |
| 签名验证禁用 + 原始 WASM | 允许上传（警告） |

---

## 3. 具体技术实现

### 3.1 上传大小限制

```c
#define MAX_UPLOAD_SIZE (RVF_HEADER_SIZE + RVF_MANIFEST_SIZE + \
                         WASM_MAX_MODULE_SIZE + RVF_SIGNATURE_LEN + 4096)
// = 32 + 96 + 131072 + 64 + 4096 ≈ 135 KB
```

### 3.2 请求体接收

```c
static uint8_t *receive_body(httpd_req_t *req, int *out_len)
```

**流程**:
1. 检查 `content_len` 有效性
2. 在 PSRAM 中分配缓冲区（优先）或回退到内部 RAM
3. 循环接收直到完整数据到达
4. 处理超时和连接错误

### 3.3 格式检测

```c
if (rvf_is_rvf(buf, (uint32_t)total)) {
    // RVF 路径
} else if (rvf_is_raw_wasm(buf, (uint32_t)total)) {
    // 原始 WASM 路径
} else {
    // 未知格式，返回 400
}
```

**魔数检测**:
- RVF: `0x01465652` ("RVF\x01")
- WASM: `0x6D736100` ("\0asm")

### 3.4 RVF 处理流程

```c
rvf_parsed_t parsed;
err = rvf_parse(buf, (uint32_t)total, &parsed);
if (err != ESP_OK) { /* 解析失败 */ }

#ifndef CONFIG_WASM_SKIP_SIGNATURE
    // 加载公钥
    if (!g_nvs_config.wasm_pubkey_valid) { /* 无公钥，拒绝 */ }
    if (parsed.signature == NULL) { /* 无签名，拒绝 */ }
    err = rvf_verify_signature(&parsed, buf, g_nvs_config.wasm_pubkey);
    if (err != ESP_OK) { /* 验证失败，拒绝 */ }
#endif

// 加载 WASM
err = wasm_runtime_load(parsed.wasm_data, parsed.wasm_len, &module_id);

// 应用 Manifest
wasm_runtime_set_manifest(module_id,
                           parsed.manifest->module_name,
                           parsed.manifest->capabilities,
                           parsed.manifest->max_frame_us);

// 自动启动
err = wasm_runtime_start(module_id);
```

### 3.5 JSON 响应格式

**上传成功 (RVF)**:
```json
{
  "status": "ok",
  "format": "rvf",
  "module_id": 0,
  "name": "presence_detector",
  "wasm_size": 45231,
  "caps": "0x001F",
  "budget_us": 5000,
  "started": true
}
```

**上传成功 (原始 WASM)**:
```json
{
  "status": "ok",
  "format": "raw",
  "module_id": 1,
  "size": 12345,
  "started": true
}
```

**列表查询**:
```json
{
  "modules": [
    {
      "id": 0,
      "state": "running",
      "name": "presence_detector",
      "binary_size": 45231,
      "caps": "0x001F",
      "frame_count": 1234,
      "event_count": 56,
      "error_count": 0,
      "mean_us": 2345,
      "max_us": 4567,
      "budget_us": 5000,
      "budget_faults": 0
    }
  ],
  "loaded": 1,
  "max": 4
}
```

### 3.6 关键代码路径

**文件**: `firmware/esp32-csi-node/main/wasm_upload.c`

| 行号范围 | 功能描述 |
|---------|---------|
| 36-37 | 最大上传大小计算 |
| 43-79 | 请求体接收函数 |
| 85-214 | 上传处理函数 (`wasm_upload_handler`) |
| 97-177 | RVF 处理路径 |
| 112-137 | 签名验证（条件编译） |
| 175-205 | 原始 WASM 处理路径 |
| 220-230 | 状态名称映射 |
| 232-273 | 列表查询处理 |
| 279-286 | 模块 ID 解析辅助函数 |
| 288-308 | 启动模块处理 |
| 314-334 | 停止模块处理 |
| 340-360 | 卸载模块处理 |
| 366-419 | 端点注册函数 |

---

## 4. 关键代码路径与文件引用

### 4.1 调用关系图

```
wasm_upload.c
    ↑
    ├── main.c:217-218 (初始化)
    │   └── wasm_upload_register(ota_server)
    │
    ├── wasm_runtime.c (模块管理)
    │   ├── wasm_runtime_load()
    │   ├── wasm_runtime_start()
    │   ├── wasm_runtime_stop()
    │   ├── wasm_runtime_unload()
    │   ├── wasm_runtime_set_manifest()
    │   └── wasm_runtime_get_info()
    │
    ├── rvf_parser.c (格式解析)
    │   ├── rvf_is_rvf()
    │   ├── rvf_is_raw_wasm()
    │   ├── rvf_parse()
    │   └── rvf_verify_signature()
    │
    └── nvs_config.c (配置访问)
        └── g_nvs_config.wasm_pubkey
```

### 4.2 HTTP 服务器集成

**与 OTA 服务器共享**:
```c
// main.c:202
esp_err_t ota_ret = ota_update_init_ex(&ota_server);

// main.c:217-218
if (ota_server != NULL) {
    wasm_upload_register(ota_server);
}
```

**端点注册**:
```c
httpd_uri_t upload_uri = {
    .uri      = "/wasm/upload",
    .method   = HTTP_POST,
    .handler  = wasm_upload_handler,
    .user_ctx = NULL,
};
httpd_register_uri_handler(server, &upload_uri);
// ... 其他端点
```

### 4.3 配置依赖

**Kconfig 选项**:
```
CONFIG_WASM_ENABLE=y              # 启用 WASM 功能
CONFIG_WASM_SKIP_SIGNATURE=n      # 生产环境应禁用
```

**NVS 配置**:
```c
// 通过 provision.py --wasm-pubkey <hex> 设置
uint8_t  wasm_pubkey[32];       // Ed25519 公钥
uint8_t  wasm_pubkey_valid;     // 公钥是否有效
```

---

## 5. 依赖与外部交互

### 5.1 头文件依赖

```c
#include "sdkconfig.h"           // Kconfig 配置
#include "wasm_upload.h"         // 自身头文件
#include "wasm_runtime.h"        // WASM 运行时接口
#include "rvf_parser.h"          // RVF 解析
#include "nvs_config.h"          // 全局配置

#include <string.h>
#include <stdio.h>
#include "esp_log.h"
#include "esp_heap_caps.h"       // PSRAM 分配
```

### 5.2 ESP-IDF 组件依赖

| 组件 | 用途 |
|------|------|
| esp_http_server | HTTP 服务器 API |
| esp_heap_caps | PSRAM 内存分配 |
| esp_log | 日志输出 |

### 5.3 内部模块依赖

| 模块 | 依赖内容 |
|------|---------|
| wasm_runtime | 模块生命周期管理 |
| rvf_parser | RVF 格式解析和签名验证 |
| nvs_config | 公钥和验证配置 |

### 5.4 外部变量依赖

```c
extern nvs_config_t g_nvs_config;  // 来自 main.c
```

### 5.5 线程安全

**注意**: HTTP 处理函数在系统任务上下文中执行，与 WASM 运行时的 DSP 任务不同核心，但共享 WASM 运行时数据结构。

**WASM 运行时的线程安全**:
- `wasm_runtime_load/start/stop/unload`: 内部使用互斥锁
- `wasm_runtime_get_info`: 内部使用互斥锁
- 安全并发访问

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 |
|------|---------|------|
| 大文件 DoS | 高 | 超大上传可能耗尽 PSRAM |
| 签名绕过 | 高 | `CONFIG_WASM_SKIP_SIGNATURE` 误用于生产 |
| 并发上传 | 中 | 同时多个上传请求可能竞争资源 |
| 恶意 WASM | 中 | 即使签名正确，WASM 代码可能有逻辑错误 |
| 内存碎片 | 低 | 频繁上传/卸载可能产生 PSRAM 碎片 |

### 6.2 边界条件

1. **上传大小**: 最大约 135 KB，超出返回 400
2. **模块 ID 范围**: 0-3（默认），URL 解析验证
3. **并发请求**: ESP-IDF HTTP 服务器默认单线程处理
4. **PSRAM 不足**: 分配失败时回退到内部 RAM，可能失败
5. **签名验证**: 公钥未配置时拒绝所有 RVF 上传

### 6.3 改进建议

#### 安全增强

1. **速率限制**
   ```c
   #define WASM_UPLOAD_RATE_LIMIT_MS 60000  // 每分钟最多 1 次上传
   
   static int64_t s_last_upload_time = 0;
   
   if (esp_timer_get_time() - s_last_upload_time < WASM_UPLOAD_RATE_LIMIT_MS * 1000) {
       httpd_resp_send_err(req, HTTPD_429_TOO_MANY_REQUESTS, "Rate limited");
       return ESP_FAIL;
   }
   ```

2. **上传认证**
   ```c
   // 复用 OTA 的 PSK 认证
   if (!ota_check_auth(req)) {
       httpd_resp_send_err(req, HTTPD_403_FORBIDDEN, "Authentication required");
       return ESP_FAIL;
   }
   ```

3. **WASM 沙箱测试**
   ```c
   // 上传后在隔离环境测试运行一帧
   esp_err_t wasm_runtime_test_run(uint8_t module_id, uint32_t timeout_ms);
   ```

#### 功能扩展

1. **模块更新（热替换）**
   ```c
   // POST /wasm/update/:id
   // 不停机更新模块，保持状态
   esp_err_t wasm_runtime_hot_swap(uint8_t module_id, 
                                   const uint8_t *wasm_data, 
                                   uint32_t wasm_len);
   ```

2. **批量操作**
   ```c
   // POST /wasm/stop-all
   // POST /wasm/start-all
   // DELETE /wasm/all
   ```

3. **模块日志接口**
   ```c
   // GET /wasm/logs/:id?lines=100
   // 获取模块的 csi_log 输出
   ```

4. **配置更新端点**
   ```c
   // POST /wasm/config/:id
   // 动态调整模块预算、能力
   ```

#### 监控与诊断

1. **上传审计日志**
   ```c
   typedef struct {
       uint32_t timestamp;
       uint8_t node_id;
       char module_name[32];
       uint32_t wasm_size;
       uint8_t action;  // upload/start/stop/unload
       esp_err_t result;
   } wasm_audit_entry_t;
   ```

2. **健康检查端点**
   ```c
   // GET /wasm/health
   {
     "status": "healthy",
     "total_modules": 4,
     "running_modules": 2,
     "psram_free": 1234567,
     "last_error": null
   }
   ```

### 6.4 测试建议

1. **功能测试**: 验证所有端点的正常行为
2. **安全测试**: 
   - 无认证访问（应拒绝）
   - 错误签名（应拒绝）
   - 超大文件（应拒绝）
3. **压力测试**: 高频上传/卸载循环
4. **并发测试**: 同时多个客户端请求
5. **故障恢复**: 上传过程中断电/断网

### 6.5 部署检查清单

```
□ CONFIG_WASM_ENABLE=y
□ CONFIG_WASM_SKIP_SIGNATURE=n (生产环境)
□ wasm_pubkey 已通过 provision.py 设置
□ OTA PSK 已设置（用于上传认证）
□ 防火墙限制 8032 端口访问
□ 上传速率限制已启用
□ 审计日志已配置
```
