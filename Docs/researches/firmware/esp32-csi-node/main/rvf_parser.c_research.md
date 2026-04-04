# rvf_parser.c 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/rvf_parser.c`
- **大小**: 7,951 bytes
- **所属模块**: ESP32-S3 CSI Node - RVF 容器解析器
- **架构标准**: ADR-040 (WASM 可编程感知)

---

## 1. 场景与职责

### 1.1 核心定位
`rvf_parser.c` 实现了 **RVF (RuVector Format) 容器解析器**，用于验证和解析包含 WASM 模块的签名容器。它是 WASM 可编程感知功能的安全入口，确保只有经过验证的模块才能在设备上执行。

### 1.2 运行场景

| 场景 | 描述 |
|------|------|
| **WASM 上传** | 通过 HTTP 接收 RVF 容器，解析后加载到运行时 |
| **安全验证** | 验证签名、哈希、版本兼容性 |
| **开发测试** | 支持原始 WASM 回退（无签名） |
| **CI 验证** | 验证构建工具生成的 RVF 文件格式正确性 |

### 1.3 关键职责

1. **格式验证**: 检查 Magic、版本、长度等字段
2. **完整性校验**: SHA-256 构建哈希验证
3. **签名验证**: Ed25519/SHA-256-HMAC 签名验证
4. **能力检查**: 验证模块请求的 API 版本和能力
5. **零拷贝解析**: 所有指针指向输入缓冲区，无堆分配

---

## 2. 功能点目的

### 2.1 RVF 容器格式

```
┌─────────────────────────────────────────────────────────────┐
│ Header (32 bytes)                                           │
│   - magic: 0x01465652 ("RVF\x01")                           │
│   - format_version: 1                                       │
│   - flags: HAS_SIGNATURE | HAS_TEST_VECTORS                 │
│   - manifest_len: 96 (固定)                                  │
│   - wasm_len: N (WASM 载荷大小)                              │
│   - signature_len: 0 或 64                                   │
│   - test_vectors_len: M                                      │
│   - total_len: 32 + 96 + N + signature_len + M              │
├─────────────────────────────────────────────────────────────┤
│ Manifest (96 bytes)                                         │
│   - module_name[32]: 模块名称                               │
│   - required_host_api: 1                                    │
│   - capabilities: RVF_CAP_* 位掩码                          │
│   - max_frame_us: 每帧预算 (微秒)                            │
│   - max_events_per_sec: 事件率限制                           │
│   - memory_limit_kb: WASM 堆限制                             │
│   - event_schema_version: 事件模式版本                        │
│   - build_hash[32]: WASM 载荷的 SHA-256                      │
│   - min/max_subcarriers: 子载波要求                          │
│   - author[10]: 作者信息                                     │
├─────────────────────────────────────────────────────────────┤
│ WASM Payload (N bytes)                                      │
│   - 标准 wasm32-unknown-unknown 二进制                       │
│   - 以 "\0asm" magic (0x6D736100) 开头                      │
├─────────────────────────────────────────────────────────────┤
│ Signature (0 或 64 bytes)                                   │
│   - Ed25519 签名 或 SHA-256-HMAC                             │
│   - 覆盖: header + manifest + wasm                           │
├─────────────────────────────────────────────────────────────┤
│ Test Vectors (M bytes, 可选)                                 │
│   - 用于验证模块行为的测试输入/输出                           │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 能力标志

```c
#define RVF_CAP_READ_PHASE     (1 << 0)   // csi_get_phase
#define RVF_CAP_READ_AMPLITUDE (1 << 1)   // csi_get_amplitude
#define RVF_CAP_READ_VARIANCE  (1 << 2)   // csi_get_variance
#define RVF_CAP_READ_VITALS    (1 << 3)   // csi_get_bpm_*, presence
#define RVF_CAP_READ_HISTORY   (1 << 4)   // csi_get_phase_history
#define RVF_CAP_EMIT_EVENTS    (1 << 5)   // csi_emit_event
#define RVF_CAP_LOG            (1 << 6)   // csi_log
#define RVF_CAP_ALL            0x7F
```

### 2.3 解析流程

```
rvf_parse(data, len, out)
├── 参数检查 (NULL 检查)
├── 最小长度检查 (32 + 96 + 8 = 136 bytes)
├── 解析 Header
│   ├── 验证 Magic (0x01465652)
│   ├── 验证 format_version (1)
│   ├── 验证 manifest_len (96)
│   ├── 验证 wasm_len (1-131072)
│   └── 验证 total_len 一致性
├── 定位各区域
│   ├── manifest = data + 32
│   ├── wasm_data = data + 32 + 96
│   ├── signature = wasm_data + wasm_len (如果存在)
│   └── test_vectors = signature + signature_len (如果存在)
├── 验证 Manifest
│   ├── 检查 required_host_api <= 1
│   └── 确保 module_name 以 null 结尾
├── 验证构建哈希
│   ├── 计算 WASM 载荷的 SHA-256
│   └── 与 manifest->build_hash 比较
├── 验证 WASM Magic
│   └── 检查前 4 字节是否为 0x6D736100
└── 填充输出结构
```

### 2.4 签名验证

**当前实现**: SHA-256-HMAC（Ed25519 的替代方案）

```
签名算法:
expected = SHA-256(pubkey || header || manifest || wasm)

验证:
memcmp(signature[0:32], expected, 32) == 0
```

**原因**: ESP-IDF v5.2 mbedtls 不包含 Ed25519 验证

---

## 3. 具体技术实现

### 3.1 快速检测函数

```c
bool rvf_is_rvf(const uint8_t *data, uint32_t data_len)
{
    if (data == NULL || data_len < 4) return false;
    uint32_t magic;
    memcpy(&magic, data, sizeof(magic));
    return magic == RVF_MAGIC;  // 0x01465652
}

bool rvf_is_raw_wasm(const uint8_t *data, uint32_t data_len)
{
    if (data == NULL || data_len < 4) return false;
    uint32_t magic;
    memcpy(&magic, data, sizeof(magic));
    return magic == WASM_BINARY_MAGIC;  // 0x6D736100
}
```

### 3.2 主解析函数

```c
esp_err_t rvf_parse(const uint8_t *data, uint32_t data_len, rvf_parsed_t *out)
{
    // 参数检查
    if (data == NULL || out == NULL) return ESP_ERR_INVALID_ARG;
    memset(out, 0, sizeof(rvf_parsed_t));
    
    // 最小长度: header(32) + manifest(96) + wasm_min(8)
    if (data_len < RVF_HEADER_SIZE + RVF_MANIFEST_SIZE + 8) {
        ESP_LOGE(TAG, "RVF too small: %lu bytes", (unsigned long)data_len);
        return ESP_ERR_INVALID_SIZE;
    }
    
    // 解析 Header
    const rvf_header_t *hdr = (const rvf_header_t *)data;
    
    // 验证 Magic
    if (hdr->magic != RVF_MAGIC) {
        ESP_LOGE(TAG, "Bad RVF magic: 0x%08lx", (unsigned long)hdr->magic);
        return ESP_ERR_INVALID_STATE;
    }
    
    // 验证版本
    if (hdr->format_version != RVF_FORMAT_VERSION) {
        ESP_LOGE(TAG, "Unsupported RVF version: %u", hdr->format_version);
        return ESP_ERR_NOT_SUPPORTED;
    }
    
    // ... 更多验证 ...
    
    // 计算期望的总长度
    uint32_t expected_total = RVF_HEADER_SIZE + RVF_MANIFEST_SIZE
                            + hdr->wasm_len + hdr->signature_len
                            + hdr->test_vectors_len;
    
    if (hdr->total_len != expected_total) {
        ESP_LOGE(TAG, "RVF total_len mismatch");
        return ESP_ERR_INVALID_SIZE;
    }
    
    // 定位各区域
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
    
    // 验证 Manifest
    if (manifest->required_host_api > RVF_HOST_API_V1) {
        ESP_LOGE(TAG, "Module requires host API v%u", manifest->required_host_api);
        return ESP_ERR_NOT_SUPPORTED;
    }
    
    // 确保 module_name 以 null 结尾
    if (manifest->module_name[31] != '\0') {
        ESP_LOGE(TAG, "Module name not null-terminated");
        return ESP_ERR_INVALID_STATE;
    }
    
    // 验证构建哈希
    uint8_t computed_hash[32];
    mbedtls_sha256(wasm_data, hdr->wasm_len, computed_hash, 0);
    
    if (memcmp(computed_hash, manifest->build_hash, 32) != 0) {
        ESP_LOGE(TAG, "Build hash mismatch");
        return ESP_ERR_INVALID_CRC;
    }
    
    // 验证 WASM Magic
    uint32_t wasm_magic;
    memcpy(&wasm_magic, wasm_data, sizeof(wasm_magic));
    if (wasm_magic != WASM_BINARY_MAGIC) {
        ESP_LOGE(TAG, "WASM payload has bad magic");
        return ESP_ERR_INVALID_STATE;
    }
    
    // 填充输出
    out->header = hdr;
    out->manifest = manifest;
    out->wasm_data = wasm_data;
    out->wasm_len = hdr->wasm_len;
    out->signature = signature;
    // ...
    
    ESP_LOGI(TAG, "RVF parsed: \"%s\" v%u, wasm=%lu bytes",
             manifest->module_name, manifest->required_host_api,
             (unsigned long)hdr->wasm_len);
    
    return ESP_OK;
}
```

### 3.3 签名验证实现

```c
esp_err_t rvf_verify_signature(const rvf_parsed_t *parsed, const uint8_t *data,
                                const uint8_t *pubkey)
{
    if (parsed == NULL || data == NULL || pubkey == NULL) {
        return ESP_ERR_INVALID_ARG;
    }
    
    if (parsed->signature == NULL) {
        ESP_LOGE(TAG, "No signature in RVF");
        return ESP_ERR_NOT_FOUND;
    }
    
    // 签名覆盖: header + manifest + wasm
    uint32_t signed_len = RVF_HEADER_SIZE + RVF_MANIFEST_SIZE + parsed->wasm_len;
    
    // SHA-256-HMAC: SHA-256(pubkey || signed_region)
    uint8_t hash_input_prefix[32];
    memcpy(hash_input_prefix, pubkey, 32);
    
    mbedtls_sha256_context ctx;
    mbedtls_sha256_init(&ctx);
    mbedtls_sha256_starts(&ctx, 0);
    mbedtls_sha256_update(&ctx, hash_input_prefix, 32);
    mbedtls_sha256_update(&ctx, data, signed_len);
    
    uint8_t expected[32];
    mbedtls_sha256_finish(&ctx, expected);
    mbedtls_sha256_free(&ctx);
    
    // 比较前 32 字节
    if (memcmp(parsed->signature, expected, 32) != 0) {
        ESP_LOGE(TAG, "Signature verification failed");
        return ESP_ERR_INVALID_CRC;
    }
    
    ESP_LOGI(TAG, "Signature verified (SHA-256-HMAC)");
    return ESP_OK;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rvf_parser.c
├── 头文件包含 (L9-13)
├── 日志标签 (L15)
├── rvf_is_rvf() (L17-23)
├── rvf_is_raw_wasm() (L25-31)
├── rvf_parse() (L33-169)
│   ├── 参数检查 (L35-38)
│   ├── 长度检查 (L40-44)
│   ├── Header 解析和验证 (L46-89)
│   ├── 区域定位 (L91-111)
│   ├── Manifest 验证 (L113-124)
│   ├── 构建哈希验证 (L126-137)
│   ├── WASM Magic 验证 (L139-148)
│   └── 填充输出 (L150-168)
└── rvf_verify_signature() (L171-239)
    ├── 参数检查 (L173-176)
│   ├── 签名存在检查 (L178-181)
│   ├── 计算签名长度 (L183)
│   ├── SHA-256-HMAC 计算 (L185-228)
│   └── 签名比较 (L231-238)
```

### 4.2 调用链

```
wasm_upload.c (HTTP 上传处理)
├── rvf_is_rvf(data, len)
│   └── true: 是 RVF 容器
├── rvf_parse(data, len, &parsed)
│   └── 验证格式、哈希
├── rvf_verify_signature(&parsed, data, pubkey)
│   └── 验证签名
└── wasm_runtime_load(parsed.wasm_data, parsed.wasm_len, ...)
    └── 加载到运行时
```

### 4.3 依赖关系

```
rvf_parser.c
├── 依赖的头文件
│   ├── "rvf_parser.h"      (结构定义)
│   ├── <string.h>          (memcpy, memcmp, memset)
│   ├── "esp_log.h"         (日志)
│   └── "mbedtls/sha256.h"  (SHA-256 计算)
├── 被依赖的模块
│   └── wasm_upload.c       (调用解析和验证)
```

---

## 5. 依赖与外部交互

### 5.1 加密库依赖

| 库 | 用途 | 替代方案 |
|----|------|----------|
| mbedtls SHA-256 | 哈希计算 | 硬件 SHA 加速器 |
| mbedtls (未来) | Ed25519 验证 | TweetNaCl, libsodium |

### 5.2 与 wasm_upload.c 的交互

```c
// wasm_upload.c 中的使用流程
static esp_err_t wasm_upload_handler(httpd_req_t *req)
{
    // 1. 读取上传数据
    uint8_t *buf = malloc(req->content_len);
    httpd_req_recv(req, buf, req->content_len);
    
    // 2. 检测格式
    if (rvf_is_rvf(buf, req->content_len)) {
        // 3. 解析 RVF
        rvf_parsed_t parsed;
        esp_err_t err = rvf_parse(buf, req->content_len, &parsed);
        if (err != ESP_OK) { ... }
        
        // 4. 验证签名（如果启用）
        if (g_nvs_config.wasm_verify && g_nvs_config.wasm_pubkey_valid) {
            err = rvf_verify_signature(&parsed, buf, g_nvs_config.wasm_pubkey);
            if (err != ESP_OK) { ... }
        }
        
        // 5. 加载到运行时
        wasm_runtime_load(parsed.wasm_data, parsed.wasm_len, &module_id);
    } else if (rvf_is_raw_wasm(buf, req->content_len)) {
        // 原始 WASM（仅开发模式）
        if (g_nvs_config.wasm_verify) {
            // 拒绝：需要签名
        }
        wasm_runtime_load(buf, req->content_len, &module_id);
    }
}
```

---

## 6. 风险、边界与改进建议

### 6.1 安全风险

| 风险 | 等级 | 描述 | 缓解 |
|------|------|------|------|
| 签名绕过 | **高** | 禁用 `wasm_verify` 接受原始 WASM | 生产环境强制启用验证 |
| 哈希碰撞 | 低 | SHA-256 理论碰撞 | 使用 SHA-256 足够安全 |
| 缓冲区溢出 | 中 | 长度验证不完整 | 严格的边界检查 |
| 时序攻击 | 低 | memcmp 非恒定时间 | 使用恒定时间比较 |

### 6.2 边界条件

1. **最小文件大小**
   ```c
   // header(32) + manifest(96) + wasm_min(8) = 136 bytes
   if (data_len < 136) return ESP_ERR_INVALID_SIZE;
   ```

2. **最大 WASM 大小**
   ```c
   // 128KB (RVF 限制)
   if (hdr->wasm_len > 128 * 1024) return ESP_ERR_INVALID_SIZE;
   ```

3. **Module Name 长度**
   ```c
   // 固定 32 字节，必须 null 结尾
   if (manifest->module_name[31] != '\0') return ESP_ERR_INVALID_STATE;
   ```

### 6.3 改进建议

#### 高优先级

1. **Ed25519 支持**
   ```c
   // 当 CONFIG_MBEDTLS_EDDSA_C 启用时
   #ifdef CONFIG_MBEDTLS_EDDSA_C
   esp_err_t rvf_verify_ed25519(const rvf_parsed_t *parsed, 
                                 const uint8_t *pubkey);
   #endif
   ```

2. **恒定时间比较**
   ```c
   // 替换 memcmp
   static bool constant_time_cmp(const uint8_t *a, const uint8_t *b, size_t len) {
       volatile uint8_t result = 0;
       for (size_t i = 0; i < len; i++) {
           result |= a[i] ^ b[i];
       }
       return result == 0;
   }
   ```

#### 中优先级

3. **测试向量验证**
   ```c
   // 验证 test_vectors 中的输入/输出对
   esp_err_t rvf_verify_test_vectors(const rvf_parsed_t *parsed);
   ```

4. **能力冲突检查**
   ```c
   // 检查请求的 capabilities 是否被支持
   esp_err_t rvf_check_capabilities(const rvf_parsed_t *parsed, 
                                     uint32_t host_capabilities);
   ```

#### 低优先级

5. **压缩支持**
   ```c
   // 支持 gzip/brotli 压缩的 WASM
   #define RVF_FLAG_WASM_GZIPPED (1 << 2)
   esp_err_t rvf_decompress_wasm(const rvf_parsed_t *parsed, 
                                  uint8_t *out, size_t out_len);
   ```

6. **多签名支持**
   ```c
   // 支持多个签名（多签钱包模式）
   uint8_t required_signatures;  // 需要的最小签名数
   uint8_t signature_count;      // 实际签名数
   ```

### 6.4 测试覆盖建议

| 测试场景 | 验证点 |
|----------|--------|
| 有效 RVF | 成功解析 |
| 错误 Magic | ESP_ERR_INVALID_STATE |
| 错误版本 | ESP_ERR_NOT_SUPPORTED |
| 哈希不匹配 | ESP_ERR_INVALID_CRC |
| 签名无效 | ESP_ERR_INVALID_CRC |
| 原始 WASM | rvf_is_raw_wasm 返回 true |
| 超大 WASM | ESP_ERR_INVALID_SIZE |
| 截断文件 | ESP_ERR_INVALID_SIZE |

---

## 7. 与 ADR-040 的关联

### 7.1 ADR-040 要求

> WASM 模块必须通过签名容器（RVF）上传，支持 Ed25519 签名验证

### 7.2 实现映射

| ADR-040 要求 | 本文件实现 |
|--------------|------------|
| RVF 格式 | Header + Manifest + WASM + Signature |
| 签名验证 | SHA-256-HMAC（Ed25519 替代） |
| 构建哈希 | SHA-256(WASM) |
| 能力声明 | RVF_CAP_* 位掩码 |
| 零拷贝 | 所有指针指向输入缓冲区 |

### 7.3 安全模型

```
信任链:
1. 构建工具 (受信任) -> 生成 RVF，计算哈希，签名
2. 设备公钥 (NVS 存储) -> 验证签名
3. rvf_parser.c -> 解析和验证容器
4. wasm_runtime.c -> 在沙箱中执行
```

### 7.4 未来扩展

```c
// 版本 2 可能添加:
- 压缩支持 (gzip/brotli)
- 多签名 (M-of-N)
- 时间戳和过期
- 撤销列表检查
- 依赖管理 (模块间依赖)
```
