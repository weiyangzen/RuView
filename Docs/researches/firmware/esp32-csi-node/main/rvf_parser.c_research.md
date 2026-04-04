# rvf_parser.c 研究报告

## 场景与职责

`rvf_parser.c` 实现 RVF（RuVector Format）容器解析器，核心场景包括：

1. **WASM 模块验证**：解析上传的 RVF 格式 WASM 模块
2. **安全校验**：验证构建哈希和数字签名
3. **格式兼容性检查**：确保模块与运行时兼容
4. **元数据提取**：读取模块名称、能力、预算等清单信息
5. **原始 WASM 回退**：支持无 RVF 包装的原生 WASM 文件

该模块作为 WASM 可编程感知（ADR-040）的安全网关，确保只有经过验证的模块才能加载执行。

## 功能点目的

### 1. RVF 容器解析 (`rvf_parse`)
- **目的**：将二进制 RVF 容器解析为结构化数据
- **验证项**：
  - Magic 数：`0x01465652` ("RVF\x01")
  - 格式版本：当前为 1
  - 结构大小：Header 32 字节，Manifest 96 字节
  - 总长度一致性验证
  - WASM 大小合理性（1B - 128KB）
  - 签名长度（0 或 64 字节）

### 2. 构建哈希验证
- **目的**：确保 WASM 载荷未被篡改
- **算法**：SHA-256
- **实现**：使用 mbedtls SHA-256 计算 WASM 载荷哈希
- **比较**：与 Manifest 中存储的 build_hash 对比

### 3. 签名验证 (`rvf_verify_signature`)
- **目的**：验证模块发布者身份
- **算法**：Ed25519（设计目标）/ SHA-256-HMAC（当前实现）
- **当前实现**：
  - 签名覆盖区域：Header + Manifest + WASM
  - 验证方案：`SHA-256(pubkey || signed_region)`
  - 比较：签名前 32 字节与计算的哈希
- **限制**：ESP-IDF v5.2 mbedtls 不包含 Ed25519

### 4. 原始 WASM 检测 (`rvf_is_raw_wasm`)
- **目的**：支持未包装的原生 WASM 文件
- **Magic**：`0x6D736100` ("\0asm")
- **用途**：开发调试，生产环境建议禁用

### 5. 清单验证
- **Host API 版本**：检查 required_host_api <= RVF_HOST_API_V1
- **模块名称**：确保 null 终止
- **能力标志**：解析 capabilities 位掩码

## 具体技术实现

### RVF 容器布局

```
[Header: 32 bytes]
├── magic: uint32 = 0x01465652
├── format_version: uint16 = 1
├── flags: uint16
├── manifest_len: uint32 = 96
├── wasm_len: uint32
├── signature_len: uint32 (0 or 64)
├── test_vectors_len: uint32
├── total_len: uint32
└── reserved: uint32 = 0

[Manifest: 96 bytes]
├── module_name[32]: char
├── required_host_api: uint16
├── capabilities: uint32
├── max_frame_us: uint32
├── max_events_per_sec: uint16
├── memory_limit_kb: uint16
├── event_schema_version: uint16
├── build_hash[32]: uint8
├── min_subcarriers: uint16
├── max_subcarriers: uint16
├── author[10]: char
└── _reserved[2]: uint8

[WASM Payload: wasm_len bytes]
[Signature: signature_len bytes (optional)]
[Test Vectors: test_vectors_len bytes (optional)]
```

### 解析实现

```c
esp_err_t rvf_parse(const uint8_t *data, uint32_t data_len, rvf_parsed_t *out)
{
    /* 1. 参数检查 */
    if (data == NULL || out == NULL) return ESP_ERR_INVALID_ARG;
    memset(out, 0, sizeof(rvf_parsed_t));
    
    /* 2. 最小大小检查 */
    if (data_len < RVF_HEADER_SIZE + RVF_MANIFEST_SIZE + 8) {
        return ESP_ERR_INVALID_SIZE;
    }
    
    /* 3. 解析 Header */
    const rvf_header_t *hdr = (const rvf_header_t *)data;
    
    if (hdr->magic != RVF_MAGIC) {
        ESP_LOGE(TAG, "Bad RVF magic: 0x%08lx", (unsigned long)hdr->magic);
        return ESP_ERR_INVALID_STATE;
    }
    
    if (hdr->format_version != RVF_FORMAT_VERSION) {
        ESP_LOGE(TAG, "Unsupported RVF version: %u", hdr->format_version);
        return ESP_ERR_NOT_SUPPORTED;
    }
    
    /* 4. 验证大小 */
    if (hdr->manifest_len != RVF_MANIFEST_SIZE) {
        return ESP_ERR_INVALID_SIZE;
    }
    
    if (hdr->wasm_len == 0 || hdr->wasm_len > (128 * 1024)) {
        return ESP_ERR_INVALID_SIZE;
    }
    
    /* 5. 验证总长度 */
    uint32_t expected_total = RVF_HEADER_SIZE + RVF_MANIFEST_SIZE
                            + hdr->wasm_len + hdr->signature_len
                            + hdr->test_vectors_len;
    if (hdr->total_len != expected_total || data_len < expected_total) {
        return ESP_ERR_INVALID_SIZE;
    }
    
    /* 6. 定位各区域 */
    uint32_t offset = RVF_HEADER_SIZE;
    const rvf_manifest_t *manifest = (const rvf_manifest_t *)(data + offset);
    offset += RVF_MANIFEST_SIZE;
    
    const uint8_t *wasm_data = data + offset;
    offset += hdr->wasm_len;
    
    const uint8_t *signature = NULL;
    if (hdr->signature_len > 0) {
        signature = data + offset;
        offset += hdr->signature_len;
    }
    
    /* 7. 验证 Manifest */
    if (manifest->required_host_api > RVF_HOST_API_V1) {
        return ESP_ERR_NOT_SUPPORTED;
    }
    
    if (manifest->module_name[31] != '\0') {
        return ESP_ERR_INVALID_STATE;
    }
    
    /* 8. 验证构建哈希 */
    uint8_t computed_hash[32];
    mbedtls_sha256(wasm_data, hdr->wasm_len, computed_hash, 0);
    
    if (memcmp(computed_hash, manifest->build_hash, 32) != 0) {
        ESP_LOGE(TAG, "Build hash mismatch");
        return ESP_ERR_INVALID_CRC;
    }
    
    /* 9. 验证 WASM Magic */
    uint32_t wasm_magic;
    memcpy(&wasm_magic, wasm_data, sizeof(wasm_magic));
    if (wasm_magic != WASM_BINARY_MAGIC) {
        return ESP_ERR_INVALID_STATE;
    }
    
    /* 10. 填充输出 */
    out->header = hdr;
    out->manifest = manifest;
    out->wasm_data = wasm_data;
    out->wasm_len = hdr->wasm_len;
    out->signature = signature;
    
    return ESP_OK;
}
```

### 签名验证实现

```c
esp_err_t rvf_verify_signature(const rvf_parsed_t *parsed, 
                                const uint8_t *data,
                                const uint8_t *pubkey)
{
    if (parsed == NULL || data == NULL || pubkey == NULL) {
        return ESP_ERR_INVALID_ARG;
    }
    
    if (parsed->signature == NULL) {
        return ESP_ERR_NOT_FOUND;
    }
    
    /* 签名覆盖区域长度 */
    uint32_t signed_len = RVF_HEADER_SIZE + RVF_MANIFEST_SIZE + parsed->wasm_len;
    
    /* 计算 SHA-256(pubkey || signed_region) */
    mbedtls_sha256_context ctx;
    mbedtls_sha256_init(&ctx);
    mbedtls_sha256_starts(&ctx, 0);
    
    /* 先哈希公钥 */
    mbedtls_sha256_update(&ctx, pubkey, 32);
    
    /* 再哈希签名区域 */
    mbedtls_sha256_update(&ctx, data, signed_len);
    
    uint8_t expected[32];
    mbedtls_sha256_finish(&ctx, expected);
    mbedtls_sha256_free(&ctx);
    
    /* 比较签名前 32 字节 */
    if (memcmp(parsed->signature, expected, 32) != 0) {
        return ESP_ERR_INVALID_CRC;
    }
    
    return ESP_OK;
}
```

## 关键代码路径与文件引用

### 文件依赖

```
rvf_parser.c
├── rvf_parser.h         /* 类型定义和常量 */
├── esp_log.h            /* 日志 */
└── mbedtls/sha256.h     /* SHA-256 计算 */
```

### 调用关系

**被调用**（由 wasm_upload.c）：
```c
/* 检查是否为 RVF 格式 */
if (rvf_is_rvf(data, len)) {
    /* 解析 RVF */
    rvf_parsed_t parsed;
    esp_err_t err = rvf_parse(data, len, &parsed);
    
    /* 验证签名 */
    if (g_nvs_config.wasm_verify && g_nvs_config.wasm_pubkey_valid) {
        err = rvf_verify_signature(&parsed, data, g_nvs_config.wasm_pubkey);
    }
    
    /* 加载 WASM */
    wasm_runtime_load(parsed.wasm_data, parsed.wasm_len, &module_id);
    wasm_runtime_set_manifest(module_id, parsed.manifest->module_name, ...);
}
```

### 模块交互

```
┌─────────────────┐
│  wasm_upload.c  │
│  (HTTP 上传处理) │
└────────┬────────┘
         │ 1. rvf_is_rvf()
         │ 2. rvf_parse()
         │ 3. rvf_verify_signature()
         ↓
┌─────────────────┐
│  rvf_parser.c   │
│  (容器解析)      │
└────────┬────────┘
         │
    ┌────┴────┐
    ↓         ↓
┌───────┐ ┌───────────┐
│mbedtls│ │wasm_runtime│
│SHA-256│ │  (加载)    │
└───────┘ └───────────┘
```

## 依赖与外部交互

### ESP-IDF 依赖

| 组件 | 用途 |
|---|---|
| `mbedtls` | SHA-256 哈希计算 |
| `esp_log` | 错误日志 |

### 密码学依赖

| 算法 | 用途 | 实现 |
|---|---|---|
| SHA-256 | 构建哈希验证 | mbedtls |
| SHA-256-HMAC | 签名验证（临时） | mbedtls |
| Ed25519 | 签名验证（目标） | 待实现 |

### 安全考虑

1. **缓冲区溢出防护**
   - 所有大小检查在指针解引用前完成
   - 使用 `const` 限定输入缓冲区

2. **时序攻击防护**
   - `memcmp` 用于哈希比较（可考虑常量时间比较）

3. **降级攻击防护**
   - 版本检查确保不加载旧格式

## 风险、边界与改进建议

### 已知风险

1. **Ed25519 未实现**
   - 风险：当前 SHA-256-HMAC 方案安全性较弱
   - 原因：ESP-IDF v5.2 mbedtls 不包含 Ed25519
   - 建议：链接 TweetNaCl 或等待 ESP-IDF 更新

2. **内存拷贝**
   - 风险：`memcpy` 读取可能未对齐的数据
   - 现状：ESP32 支持非对齐访问
   - 建议：使用 `memcpy` 而非直接指针转换

3. **签名长度固定**
   - 风险：仅支持 64 字节签名
   - 现状：Ed25519 签名固定 64 字节
   - 建议：添加签名算法标识字段

4. **无时间戳**
   - 风险：无法验证模块有效期
   - 建议：添加时间戳和过期检查

### 边界条件

| 边界 | 处理 |
|---|---|
| data = NULL | 返回 ESP_ERR_INVALID_ARG |
| data_len < 最小值 | 返回 ESP_ERR_INVALID_SIZE |
| Magic 不匹配 | 返回 ESP_ERR_INVALID_STATE |
| 版本不匹配 | 返回 ESP_ERR_NOT_SUPPORTED |
| WASM 大小 = 0 | 返回 ESP_ERR_INVALID_SIZE |
| WASM 大小 > 128KB | 返回 ESP_ERR_INVALID_SIZE |
| 哈希不匹配 | 返回 ESP_ERR_INVALID_CRC |
| 签名缺失 | 返回 ESP_ERR_NOT_FOUND |
| 签名验证失败 | 返回 ESP_ERR_INVALID_CRC |

### 改进建议

1. **Ed25519 支持**
   ```c
   /* 添加签名算法标识 */
   #define RVF_SIG_ED25519 1
   #define RVF_SIG_HMAC_SHA256 2
   
   /* 使用 TweetNaCl 或 similar */
   #include "ed25519.h"
   int ed25519_verify(const uint8_t *signature, const uint8_t *message,
                      size_t message_len, const uint8_t *public_key);
   ```

2. **证书链支持**
   ```c
   /* 支持多级证书链 */
   typedef struct {
       uint8_t cert_count;
       uint8_t *certificates;
   } rvf_cert_chain_t;
   ```

3. **时间戳验证**
   ```c
   /* Manifest 添加时间戳 */
   uint64_t issue_timestamp;
   uint64_t expiry_timestamp;
   
   /* 验证时检查 */
   if (now > manifest->expiry_timestamp) {
       return ESP_ERR_INVALID_RESPONSE; /* 模块已过期 */
   }
   ```

4. **增量哈希验证**
   ```c
   /* 大文件流式验证 */
   typedef struct {
       mbedtls_sha256_context ctx;
   } rvf_hash_ctx_t;
   
   void rvf_hash_init(rvf_hash_ctx_t *ctx);
   void rvf_hash_update(rvf_hash_ctx_t *ctx, const uint8_t *data, size_t len);
   esp_err_t rvf_hash_finish(rvf_hash_ctx_t *ctx, uint8_t *hash);
   ```

5. **审计日志**
   ```c
   /* 记录验证事件 */
   typedef struct {
       char module_name[32];
       uint8_t build_hash[32];
       uint64_t verify_timestamp;
       bool signature_valid;
   } rvf_audit_entry_t;
   
   void rvf_log_audit(const rvf_audit_entry_t *entry);
   ```

### 测试建议

1. **格式边界测试**：最小/最大大小、各字段边界值
2. **损坏数据测试**：随机位翻转、截断数据
3. **哈希碰撞测试**：验证哈希比较正确性
4. **签名测试**：有效/无效签名、缺失签名
5. **性能测试**：大文件解析性能
6. **安全测试**：模糊测试发现潜在漏洞
