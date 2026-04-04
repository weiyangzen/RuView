# wasm_upload.c 深度研究文档

## 1. 场景与职责

### 1.2 功能定位
`wasm_upload.c` 是 ESP32 CSI 节点的 **WASM 模块 HTTP 管理接口**（ADR-040），在现有的 OTA HTTP 服务器（端口 8032）上注册 REST 端点，支持通过 HTTP 上传、管理和控制 WASM 传感模块。

### 1.2 架构位置
```
┌─────────────────────────────────────────────────────────────────────────┐
│                         ESP32 CSI Node                                  │
│                                                                         │
│  ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐   │
│  │   HTTP Client   │────▶│  OTA Server     │────▶│  wasm_upload.c  │   │
│  │  (开发者工具)   │     │  (Port 8032)    │     │  (REST Handler) │   │
│  │                 │     │                 │     │                 │   │
│  │  - provision.py │     │  - /ota         │     │  - /wasm/upload │   │
│  │  - curl         │     │  - /status      │     │  - /wasm/list   │   │
│  └─────────────────┘     └─────────────────┘     │  - /wasm/start  │   │
│                                                  │  - /wasm/stop   │   │
│                                                  │  - /wasm/:id    │   │
│                                                  └────────┬────────┘   │
│                                                           │            │
│                                                           ▼            │
│                                                  ┌─────────────────┐   │
│                                                  │  wasm_runtime.c │   │
│                                                  │  (WASM3 Engine) │   │
│                                                  └─────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责
- **模块上传**：接收 RVF 容器或原始 WASM 二进制（开发模式）
- **签名验证**：验证 RVF 容器的 Ed25519 签名（ADR-050）
- **模块管理**：列出、启动、停止、卸载 WASM 模块
- **格式检测**：自动识别 RVF 容器（"RVF\x01"）和原始 WASM（"\0asm"）

---

## 2. 功能点目的

### 2.1 REST API 端点

| 方法 | 端点 | 功能 | 请求体 | 响应 |
|------|------|------|--------|------|
| POST | `/wasm/upload` | 上传模块 | RVF 或 WASM 二进制 | JSON 状态 |
| GET | `/wasm/list` | 列出模块 | 无 | JSON 模块列表 |
| POST | `/wasm/start/:id` | 启动模块 | 无 | JSON 状态 |
| POST | `/wasm/stop/:id` | 停止模块 | 无 | JSON 状态 |
| DELETE | `/wasm/:id` | 卸载模块 | 无 | JSON 状态 |

### 2.2 上传格式支持

```
┌─────────────────────────────────────────────────────────────────┐
│                        上传格式选择                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐                    ┌─────────────┐            │
│  │  RVF 容器   │                    │  原始 WASM  │            │
│  │  (推荐)     │                    │  (开发模式) │            │
│  └──────┬──────┘                    └──────┬──────┘            │
│         │                                  │                   │
│         ▼                                  ▼                   │
│  ┌─────────────┐                    ┌─────────────┐            │
│  │ Header      │                    │ WASM magic  │            │
│  │ (32 bytes)  │                    │ "\0asm"     │            │
│  ├─────────────┤                    ├─────────────┤            │
│  │ Manifest    │                    │ Version     │            │
│  │ (96 bytes)  │                    ├─────────────┤            │
│  ├─────────────┤                    │ Sections... │            │
│  │ WASM binary │                    │             │            │
│  │ (N bytes)   │                    │             │            │
│  ├─────────────┤                    └─────────────┘            │
│  │ Signature   │                                               │
│  │ (64 bytes)  │                                               │
│  │ (可选)      │                                               │
│  └─────────────┘                                               │
│                                                                 │
│  魔数: "RVF\x01"              魔数: "\0asm" (0x6D736100)        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. 具体技术实现

### 3.1 关键常量

```c
// 最大上传大小计算
#define MAX_UPLOAD_SIZE (RVF_HEADER_SIZE + RVF_MANIFEST_SIZE + \
                         WASM_MAX_MODULE_SIZE + RVF_SIGNATURE_LEN + 4096)
// = 32 + 96 + 131072 + 64 + 4096 ≈ 135 KB
```

| 常量 | 值 | 来源 |
|------|-----|------|
| `RVF_HEADER_SIZE` | 32 | rvf_parser.h |
| `RVF_MANIFEST_SIZE` | 96 | rvf_parser.h |
| `WASM_MAX_MODULE_SIZE` | 128 KB | wasm_runtime.h |
| `RVF_SIGNATURE_LEN` | 64 | rvf_parser.h |

### 3.2 请求体接收流程

```c
receive_body(req, out_len)
    ├── 检查 content_len > 0
    ├── 检查 content_len <= MAX_UPLOAD_SIZE
    ├── 分配 PSRAM 内存 (优先) 或堆内存
    └── 循环接收数据直到完整
```

### 3.3 上传处理流程

```c
wasm_upload_handler(req)
    ├── 接收完整请求体到 PSRAM
    ├── 检测格式
    │   ├── rvf_is_rvf() → RVF 路径
    │   └── rvf_is_raw_wasm() → 原始 WASM 路径
    │   └── 其他 → 400 错误
    ├──
    │   ├─── RVF 路径 ─────────────────────────┐
    │   │  ├── 解析 RVF (rvf_parse)
    │   │  ├── 验证签名 (如未设置 CONFIG_WASM_SKIP_SIGNATURE)
    │   │  │   ├── 检查 pubkey 是否配置
    │   │  │   ├── 检查签名是否存在
    │   │  │   └── 调用 rvf_verify_signature()
    │   │  ├── 加载 WASM (wasm_runtime_load)
    │   │  ├── 应用清单 (wasm_runtime_set_manifest)
    │   │  ├── 启动模块 (wasm_runtime_start)
    │   │  └── 返回 JSON 响应
    │   │
    │   └─── 原始 WASM 路径 ───────────────────┤
    │      ├── 检查 CONFIG_WASM_SKIP_SIGNATURE
    │      │   ├── 未设置 → 403 拒绝
    │      │   └── 已设置 → 继续
    │      ├── 加载 WASM (wasm_runtime_load)
    │      ├── 启动模块 (wasm_runtime_start)
    │      └── 返回 JSON 响应
    │
    └── 清理和响应
```

### 3.4 签名验证流程（ADR-050）

```c
#ifndef CONFIG_WASM_SKIP_SIGNATURE
    // 1. 检查公钥是否配置
    if (!g_nvs_config.wasm_pubkey_valid) {
        return 403 "wasm_verify enabled but no pubkey in NVS"
    }
    
    // 2. 检查签名是否存在
    if (parsed.signature == NULL) {
        return 403 "RVF has no signature"
    }
    
    // 3. 验证签名
    err = rvf_verify_signature(&parsed, buf, g_nvs_config.wasm_pubkey);
    if (err != ESP_OK) {
        return 403 "Signature verification failed"
    }
#endif
```

### 3.5 模块列表响应格式

```json
{
  "modules": [
    {
      "id": 0,
      "state": "running",
      "name": "presence_detector",
      "binary_size": 15420,
      "caps": "0x0028",
      "frame_count": 12345,
      "event_count": 678,
      "error_count": 0,
      "mean_us": 2345,
      "max_us": 5678,
      "budget_us": 10000,
      "budget_faults": 0
    }
  ],
  "loaded": 1,
  "max": 4
}
```

### 3.6 关键 API 实现

#### 3.6.1 模块 ID 解析
```c
static int parse_module_id_from_uri(const char *uri, const char *prefix)
{
    const char *id_str = uri + strlen(prefix);
    if (*id_str == '\0') return -1;
    int id = atoi(id_str);
    if (id < 0 || id >= WASM_MAX_MODULES) return -1;
    return id;
}
```

#### 3.6.2 状态名称映射
```c
static const char *state_name(wasm_module_state_t state)
{
    switch (state) {
        case WASM_MODULE_EMPTY:   return "empty";
        case WASM_MODULE_LOADED:  return "loaded";
        case WASM_MODULE_RUNNING: return "running";
        case WASM_MODULE_STOPPED: return "stopped";
        case WASM_MODULE_ERROR:   return "error";
        default: return "unknown";
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本文件关键代码段

**行 43-79: 请求体接收**
```c
static uint8_t *receive_body(httpd_req_t *req, int *out_len)
```
- PSRAM 优先分配
- 循环接收处理超时

**行 85-214: 上传处理（核心）**
```c
static esp_err_t wasm_upload_handler(httpd_req_t *req)
```
- 格式检测分支
- RVF 签名验证
- 模块加载和启动

**行 232-273: 模块列表**
```c
static esp_err_t wasm_list_handler(httpd_req_t *req)
```
- JSON 构建（2048 字节缓冲区）
- 统计信息计算

**行 279-360: 启动/停止/删除处理**
```c
static esp_err_t wasm_start_handler(httpd_req_t *req)
static esp_err_t wasm_stop_handler(httpd_req_t *req)
static esp_err_t wasm_delete_handler(httpd_req_t *req)
```

**行 366-419: 端点注册**
```c
esp_err_t wasm_upload_register(httpd_handle_t server)
```
- 注册 5 个 URI 处理程序
- 通配符 URI 支持（`/wasm/start/*`）

### 4.2 调用方（上游）

| 文件 | 调用点 | 用途 |
|------|--------|------|
| `main.c` | 行 218 | 在 OTA 服务器上注册 WASM 端点 |
| `ota_update.c` | 间接 | 提供 HTTP 服务器句柄 |

### 4.3 被调用方（下游）

| 库/模块 | 函数 | 用途 |
|---------|------|------|
| `wasm_runtime.h/c` | `wasm_runtime_load()` | 加载 WASM 模块 |
| `wasm_runtime.h/c` | `wasm_runtime_start()` | 启动模块 |
| `wasm_runtime.h/c` | `wasm_runtime_stop()` | 停止模块 |
| `wasm_runtime.h/c` | `wasm_runtime_unload()` | 卸载模块 |
| `wasm_runtime.h/c` | `wasm_runtime_get_info()` | 获取模块信息 |
| `wasm_runtime.h/c` | `wasm_runtime_set_manifest()` | 应用清单 |
| `rvf_parser.h/c` | `rvf_is_rvf()` | 检测 RVF 格式 |
| `rvf_parser.h/c` | `rvf_is_raw_wasm()` | 检测 WASM 格式 |
| `rvf_parser.h/c` | `rvf_parse()` | 解析 RVF 容器 |
| `rvf_parser.h/c` | `rvf_verify_signature()` | 验证签名 |
| ESP-IDF HTTP Server | `httpd_register_uri_handler()` | 注册端点 |
| ESP-IDF HTTP Server | `httpd_req_recv()` | 接收请求体 |
| ESP-IDF HTTP Server | `httpd_resp_send()` | 发送响应 |

---

## 5. 依赖与外部交互

### 5.1 头文件依赖
```c
#include "sdkconfig.h"        // Kconfig 配置
#include "wasm_upload.h"      // 自身头文件
#include "wasm_runtime.h"     // WASM 运行时 API
#include "rvf_parser.h"       // RVF 解析和验证
#include "nvs_config.h"       // g_nvs_config 全局配置

#include <string.h>
#include <stdio.h>
#include "esp_log.h"
#include "esp_heap_caps.h"    // PSRAM 分配
```

### 5.2 条件编译
```c
#if defined(CONFIG_WASM_ENABLE)
    // 完整实现
#else
    // 空存根：wasm_upload_register() 记录警告并返回
#endif
```

### 5.3 与 NVS 配置的集成
```c
// 签名验证使用 NVS 中的公钥
extern nvs_config_t g_nvs_config;

if (!g_nvs_config.wasm_pubkey_valid) {
    // 返回 403 错误
}

rvf_verify_signature(&parsed, buf, g_nvs_config.wasm_pubkey);
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 | 缓解措施 |
|------|----------|------|----------|
| 大文件上传 | 中 | 135KB 上传可能耗尽内存 | PSRAM 优先分配，大小限制检查 |
| 签名绕过 | 高（开发） | `CONFIG_WASM_SKIP_SIGNATURE` 禁用验证 | 生产环境必须启用验证 |
| 并发上传 | 中 | 同时多个上传请求可能冲突 | 依赖 HTTP 服务器单线程处理 |
| JSON 缓冲区溢出 | 低 | 2048 字节缓冲区可能不足 | 当前设计支持 4 个模块 |
| 公钥未配置 | 中 | 启用验证但无公钥时上传失败 | 清晰的错误信息引导配置 |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| content_len = 0 | 返回 400 "Empty body" |
| content_len > MAX_UPLOAD_SIZE | 返回 400 "Upload too large" |
| 无法识别格式 | 返回 400 "Unrecognized format" |
| 签名验证失败 | 返回 403 "Signature verification failed" |
| 无公钥配置 | 返回 403 "wasm_verify enabled but no pubkey" |
| 模块 ID 无效 | 返回 400 "Invalid module ID" |
| 模块状态不匹配 | 返回 400 + 具体错误信息 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **分块上传支持**
   ```c
   // 当前：一次性接收完整请求体
   // 建议：支持 Transfer-Encoding: chunked
   ```

2. **上传进度反馈**
   ```c
   // 使用 WebSocket 或 SSE 报告上传和处理进度
   ```

3. **批量操作**
   ```c
   POST /wasm/start_all
   POST /wasm/stop_all
   DELETE /wasm/unload_all
   ```

4. **响应缓存**
   ```c
   // 模块列表可缓存，减少运行时查询开销
   ```

#### 6.3.2 长期改进
1. **HTTPS 支持**
   - 当前仅 HTTP
   - 生产环境需要 TLS 加密

2. **认证授权**
   - 添加 API Key 或 Token 验证
   - 区分管理员和普通用户权限

3. **模块仓库集成**
   - 直接从远程仓库拉取模块
   - 版本管理和自动更新

4. **A/B 测试支持**
   ```c
   POST /wasm/activate/:id  // 激活新版本
   POST /wasm/rollback      // 回滚到上一版本
   ```

### 6.4 调试与监控

| 日志级别 | 触发条件 | 信息内容 |
|----------|----------|----------|
| INFO | 端点注册 | "WASM upload endpoints registered:" + 端点列表 |
| INFO | 上传开始 | "Received upload: N bytes" |
| INFO | RVF 解析成功 | 通过 rvf_parser 输出 |
| INFO | 模块启动 | 通过 wasm_runtime 输出 |
| WARNING | WASM 禁用 | "WASM upload disabled (CONFIG_WASM_ENABLE not set)" |
| ERROR | 接收错误 | "Receive error" |

### 6.5 性能特征

| 指标 | 值 | 说明 |
|------|-----|------|
| 最大上传大小 | ~135 KB | RVF + WASM + 开销 |
| JSON 响应缓冲区 | 2048 字节 | 列表端点 |
| 内存分配策略 | PSRAM 优先 | 失败回退到堆 |
| 超时处理 | HTTPD_SOCK_ERR_TIMEOUT | 继续接收 |

---

## 7. 版本历史与变更

| 版本 | 变更内容 |
|------|----------|
| ADR-040 | 初始实现：基础上传、列表、启动、停止、删除 |
| ADR-050 | 添加 RVF 签名验证支持 |
| 增强 | 添加 PSRAM 优先分配策略 |
| 增强 | 添加自动格式检测（RVF vs 原始 WASM） |

---

## 8. 使用示例

### 8.1 上传 RVF 模块（推荐）
```bash
# 使用 curl 上传 RVF 容器
curl -X POST http://esp32-ip:8032/wasm/upload \
  --data-binary @module.rvf \
  -H "Content-Type: application/octet-stream"

# 响应
{
  "status": "ok",
  "format": "rvf",
  "module_id": 0,
  "name": "presence_detector",
  "wasm_size": 15420,
  "caps": "0x0028",
  "budget_us": 5000,
  "started": true
}
```

### 8.2 列出模块
```bash
curl http://esp32-ip:8032/wasm/list

# 响应
{
  "modules": [
    {
      "id": 0,
      "state": "running",
      "name": "presence_detector",
      "binary_size": 15420,
      "caps": "0x0028",
      "frame_count": 12345,
      "event_count": 678,
      "error_count": 0,
      "mean_us": 2345,
      "max_us": 5678,
      "budget_us": 10000,
      "budget_faults": 0
    }
  ],
  "loaded": 1,
  "max": 4
}
```

### 8.3 控制模块
```bash
# 启动模块
curl -X POST http://esp32-ip:8032/wasm/start/0

# 停止模块
curl -X POST http://esp32-ip:8032/wasm/stop/0

# 卸载模块
curl -X DELETE http://esp32-ip:8032/wasm/0
```

---

## 9. 相关文档

- **ADR-040**: WASM 可编程传感运行时架构
- **ADR-050**: WASM 模块签名验证规范
- **wasm_upload.h**: 公共接口定义
- **wasm_runtime.h/c**: WASM 运行时 API
- **rvf_parser.h/c**: RVF 容器解析
- **nvs_config.h**: NVS 配置结构（wasm_pubkey 等）
- **ESP-IDF HTTP Server**: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/protocols/esp_http_server.html
