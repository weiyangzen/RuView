# rvf_parser.c 研究文档

## 场景与职责

`rvf_parser.c` 实现 RVF (RuVector Format) 容器解析器，用于 WASM 可编程感知模块的安全加载：

- **容器验证**: 验证 RVF 魔数、版本、大小一致性
- **结构解析**: 解析 Header、Manifest、WASM payload、签名、测试向量
- **完整性检查**: 计算并验证 WASM payload 的 SHA-256 构建哈希
- **签名验证**: 使用 SHA-256-HMAC 替代 Ed25519（ESP-IDF v5.2 限制）
- **原始 WASM 检测**: 支持回退到原始 WASM 二进制

## 功能点目的

### 1. RVF 容器格式验证
RVF 是 WASM 模块的安全包装格式：
```
[Header: 32 bytes] [Manifest: 96 bytes] [WASM payload: N bytes]
[Signature: 0/64 bytes] [Test vectors: M bytes]
```

**验证项**:
- 魔数: `0x01465652` ("RVF\x01")
- 版本: `RVF_FORMAT_VERSION = 1`
- Manifest 长度: 固定 96 字节
- WASM 长度: 1 - 128KB
- 签名长度: 0 或 64 字节
- 总长度一致性校验

### 2. Manifest 验证
```c
typedef struct __attribute__((packed)) {
    char     module_name[32];       // 模块名称
    uint16_t required_host_api;     // 所需主机 API 版本
    uint32_t capabilities;          // 能力标志位
    uint32_t max_frame_us;          // 每帧预算
    uint16_t max_events_per_sec;    // 事件速率限制
    uint16_t memory_limit_kb;       // 内存限制
    uint16_t event_schema_version;  // 事件模式版本
    uint8_t  build_hash[32];        // WASM SHA-256
    uint16_t min_subcarriers;       // 最小子载波数
    uint16_t max_subcarriers;       // 最大子载波数
    char     author[10];            // 作者
    uint8_t  _reserved[2];         // 填充
} rvf_manifest_t;
```

**验证项**:
- 主机 API 版本兼容性
- 模块名称 null 终止
- 构建哈希匹配（计算 WASM payload 的 SHA-256）

### 3. 签名验证 (SHA-256-HMAC)
由于 ESP-IDF v5.2 的 mbedtls 不包含 Ed25519，使用替代方案：
```
expected = SHA-256(pubkey || header || manifest || wasm)
```
- 签名覆盖 Header + Manifest + WASM payload
- 前 32 字节签名必须与预期哈希匹配
- 提供防篡改和密钥绑定

### 4. 原始 WASM 检测
支持直接加载 `.wasm` 文件（无签名验证）：
- 检测魔数 `0x6D736100` ("\0asm")
- 用于开发测试
- 生产环境应禁用（通过 `wasm_verify` 配置）

## 具体技术实现

### 关键流程

```
rvf_parse(data, data_len, out)
├── 参数检查 (data, out != NULL)
├── 最小大小检查 (32+96+8 = 136 bytes)
├── 解析 Header
│   ├── 验证魔数 RVF_MAGIC
│   ├── 验证版本 RVF_FORMAT_VERSION
│   ├── 验证 manifest_len = 96
│   ├── 验证 wasm_len (1 - 128KB)
│   ├── 验证 signature_len (0 或 64)
│   └── 验证 total_len 一致性
├── 定位各区域
│   ├── manifest = data + 32
│   ├── wasm = data + 32 + 96
│   ├── signature = wasm + wasm_len (如果存在)
│   └── test_vectors = signature + sig_len (如果存在)
├── 验证 Manifest
│   ├── 验证 required_host_api <= RVF_HOST_API_V1
│   └── 验证 module_name[31] == '\0'
├── 验证构建哈希
│   ├── mbedtls_sha256(wasm, wasm_len, computed_hash)
│   └── 比较 computed_hash vs manifest->build_hash
├── 验证 WASM 魔数
│   └── 前 4 字节 == WASM_BINARY_MAGIC
└── 填充输出结构 rvf_parsed_t

rvf_verify_signature(parsed, data, pubkey)
├── 参数检查
├── 检查签名存在
├── 计算签名长度 = 32(Header) + 96(Manifest) + wasm_len
├── 计算 SHA-256(pubkey || signed_region)
│   ├── mbedtls_sha256_starts()
│   ├── mbedtls_sha256_update(pubkey, 32)
│   ├── mbedtls_sha256_update(data, signed_len)
│   └── mbedtls_sha256_finish(expected)
└── 比较前 32 字节签名 vs expected
```

### 关键代码片段

**容器解析**:
```c
esp_err_t rvf_parse(const uint8_t *data, uint32_t data_len, rvf_parsed_t *out)
{
    memset(out, 0, sizeof(rvf_parsed_t));

    /* 最小大小检查 */
    if (data_len < RVF_HEADER_SIZE + RVF_MANIFEST_SIZE + 8) {
        ESP_LOGE(TAG, "RVF too small: %lu bytes", data_len);
        return ESP_ERR_INVALID_SIZE;
    }

    /* 解析并验证 Header */
    const rvf_header_t *hdr = (const rvf_header_t *)data;
    
    if (hdr->magic != RVF_MAGIC) {
        ESP_LOGE(TAG, "Bad RVF magic: 0x%08lx", hdr->magic);
        return ESP_ERR_INVALID_STATE;
    }

    if (hdr->format_version != RVF_FORMAT_VERSION) {
        ESP_LOGE(TAG, "Unsupported RVF version: %u", hdr->format_version);
        return ESP_ERR_NOT_SUPPORTED;
    }

    /* 验证总长度一致性 */
    uint32_t expected_total = RVF_HEADER_SIZE + RVF_MANIFEST_SIZE
                            + hdr->wasm_len + hdr->signature_len
                            + hdr->test_vectors_len;
    if (hdr->total_len != expected_total || data_len < expected_total) {
        return ESP_ERR_INVALID_SIZE;
    }

    /* 定位各区域 */
    const rvf_manifest_t *manifest = (const rvf_manifest_t *)(data + RVF_HEADER_SIZE);
    const uint8_t *wasm_data = data + RVF_HEADER_SIZE + RVF_MANIFEST_SIZE;
    
    /* 验证构建哈希 */
    uint8_t computed_hash[32];
    mbedtls_sha256(wasm_data, hdr->wasm_len, computed_hash, 0);
    if (memcmp(computed_hash, manifest->build_hash, 32) != 0) {
        ESP_LOGE(TAG, "Build hash mismatch");
        return ESP_ERR_INVALID_CRC;
    }

    /* 填充输出 */
    out->header = hdr;
    out->manifest = manifest;
    out->wasm_data = wasm_data;
    out->wasm_len = hdr->wasm_len;
    /* ... */
    
    return ESP_OK;
}
```

**签名验证**:
```c
esp_err_t rvf_verify_signature(const rvf_parsed_t *parsed, 
                                const uint8_t *data,
                                const uint8_t *pubkey)
{
    if (parsed->signature == NULL) {
        return ESP_ERR_NOT_FOUND;
    }

    /* 签名覆盖: header + manifest + wasm */
    uint32_t signed_len = RVF_HEADER_SIZE + RVF_MANIFEST_SIZE + parsed->wasm_len;

    /* SHA-256(pubkey || signed_region) */
    mbedtls_sha256_context ctx;
    mbedtls_sha256_init(&ctx);
    mbedtls_sha256_starts(&ctx, 0);
    mbedtls_sha256_update(&ctx, pubkey, 32);
    mbedtls_sha256_update(&ctx, data, signed_len);
    
    uint8_t expected[32];
    mbedtls_sha256_finish(&ctx, expected);
    mbedtls_sha256_free(&ctx);

    /* 比较前 32 字节 */
    if (memcmp(parsed->signature, expected, 32) != 0) {
        return ESP_ERR_INVALID_CRC;
    }

    return ESP_OK;
}
```

### 关键数据结构

```c
/* Header (32 bytes) */
typedef struct __attribute__((packed)) {
    uint32_t magic;             // 0x01465652
    uint16_t format_version;    // 1
    uint16_t flags;             // RVF_FLAG_*
    uint32_t manifest_len;      // 96
    uint32_t wasm_len;          // WASM 大小
    uint32_t signature_len;     // 0 或 64
    uint32_t test_vectors_len;  // 测试向量大小
    uint32_t total_len;         // 总大小
    uint32_t reserved;          // 0
} rvf_header_t;

/* Manifest (96 bytes) */
typedef struct __attribute__((packed)) {
    char     module_name[32];
    uint16_t required_host_api;
    uint32_t capabilities;      // RVF_CAP_*
    uint32_t max_frame_us;
    uint16_t max_events_per_sec;
    uint16_t memory_limit_kb;
    uint16_t event_schema_version;
    uint8_t  build_hash[32];
    uint16_t min_subcarriers;
    uint16_t max_subcarriers;
    char     author[10];
    uint8_t  _reserved[2];
} rvf_manifest_t;

/* 解析结果 */
typedef struct {
    const rvf_header_t   *header;
    const rvf_manifest_t *manifest;
    const uint8_t        *wasm_data;
    uint32_t              wasm_len;
    const uint8_t        *signature;
    const uint8_t        *test_vectors;
    uint32_t              test_vectors_len;
} rvf_parsed_t;
```

### 常量定义

| 常量 | 值 | 说明 |
|------|-----|------|
| `RVF_MAGIC` | 0x01465652 | "RVF\x01" |
| `RVF_FORMAT_VERSION` | 1 | 格式版本 |
| `RVF_HEADER_SIZE` | 32 | 头大小 |
| `RVF_MANIFEST_SIZE` | 96 | Manifest 大小 |
| `RVF_SIGNATURE_LEN` | 64 | 签名字节数 |
| `RVF_HOST_API_V1` | 1 | 支持的主机 API |
| `WASM_BINARY_MAGIC` | 0x6D736100 | "\0asm" |

## 关键代码路径与文件引用

### 核心调用链

```
wasm_upload.c (推测)
└── 接收 RVF 文件
    ├── rvf_is_rvf() / rvf_is_raw_wasm()  # 检测格式
    ├── rvf_parse(data, len, &parsed)      # 解析容器
    │   ├── rvf_parser.c:33  参数检查
    │   ├── rvf_parser.c:40  大小检查
    │   ├── rvf_parser.c:46  验证 Header
    │   ├── rvf_parser.c:91  定位区域
    │   ├── rvf_parser.c:113 验证 Manifest
    │   ├── rvf_parser.c:127 验证构建哈希
    │   └── rvf_parser.c:150 填充输出
    ├── rvf_verify_signature(&parsed, data, pubkey)  # 验证签名
    │   ├── rvf_parser.c:184 检查签名存在
    │   ├── rvf_parser.c:202-226 SHA-256-HMAC 计算
    │   └── rvf_parser.c:232 比较签名
    └── wasm_runtime_load(parsed.wasm_data, parsed.wasm_len)
```

### 文件依赖关系

```
rvf_parser.c
├── rvf_parser.h       # 自身头文件
├── esp_log.h          # 日志
└── mbedtls/sha256.h   # SHA-256 计算
```

### 被调用方

```
wasm_upload.c (推测)
├── rvf_is_rvf()           # 检测 RVF 格式
├── rvf_is_raw_wasm()      # 检测原始 WASM
├── rvf_parse()            # 解析容器
└── rvf_verify_signature() # 验证签名
```

## 依赖与外部交互

### ESP-IDF 依赖

| 组件 | 用途 |
|------|------|
| `esp_log.h` | 日志输出 |
| `mbedtls/sha256.h` | SHA-256 哈希计算 |

### 内部模块交互

| 模块 | 交互方式 |
|------|----------|
| `wasm_upload.c` | 调用解析和验证 API |
| `wasm_runtime.c` | 接收解析后的 WASM 数据 |

### 数据格式

**RVF 文件布局**:
```
Offset  Size  Content
0       32    Header
32      96    Manifest
128     N     WASM payload
128+N   0/64  Ed25519 signature (可选)
...     M     Test vectors (可选)
```

## 风险、边界与改进建议

### 已知风险

1. **Ed25519 未实现**
   - 使用 SHA-256-HMAC 替代，安全性较弱
   - 建议：升级 ESP-IDF 或链接 TweetNaCl 实现 Ed25519

2. **无时间戳/防重放**
   - 签名不包含时间戳，可能重放旧模块
   - 建议：添加 nonce 或时间戳字段

3. **测试向量未验证**
   - 解析但不验证测试向量
   - 建议：运行时执行测试验证模块正确性

4. **大端/小端假设**
   - 使用 `__attribute__((packed))` 但未处理字节序
   - RVF 规范定义小端序，但代码未显式转换
   - 建议：添加字节序转换宏

5. **内存映射依赖**
   - `rvf_parsed_t` 指针指向输入缓冲区
   - 输入缓冲区必须在整个使用期间有效
   - 建议：文档化生命周期要求

### 边界条件

| 场景 | 处理 |
|------|------|
| data == NULL | 返回 `ESP_ERR_INVALID_ARG` |
| data_len < 136 | 返回 `ESP_ERR_INVALID_SIZE` |
| 魔数不匹配 | 返回 `ESP_ERR_INVALID_STATE` |
| 版本不匹配 | 返回 `ESP_ERR_NOT_SUPPORTED` |
| wasm_len = 0 或 > 128KB | 返回 `ESP_ERR_INVALID_SIZE` |
| 构建哈希不匹配 | 返回 `ESP_ERR_INVALID_CRC` |
| 无签名 | `rvf_verify_signature` 返回 `ESP_ERR_NOT_FOUND` |
| 签名验证失败 | 返回 `ESP_ERR_INVALID_CRC` |

### 改进建议

1. **完整 Ed25519 支持**
   ```c
   #ifdef CONFIG_MBEDTLS_EDDSA_C
   esp_err_t rvf_verify_ed25519(const rvf_parsed_t* parsed, 
                                 const uint8_t* pubkey);
   #endif
   ```

2. **测试向量验证**
   ```c
   esp_err_t rvf_run_test_vectors(const rvf_parsed_t* parsed,
                                   wasm_runtime_t* runtime);
   ```

3. **字节序安全**
   ```c
   #define rvf_le16(x) (x)  // 小端平台
   #define rvf_le32(x) (x)
   // 或在大端平台实现字节交换
   ```

4. **深度验证**
   ```c
   // 验证 WASM 模块结构
   esp_err_t rvf_validate_wasm(const uint8_t* wasm, uint32_t len);
   ```

5. **证书链支持**
   ```c
   // 支持多级签名和证书链
   esp_err_t rvf_verify_chain(const rvf_parsed_t* parsed,
                               const uint8_t* root_cert);
   ```

6. **版本协商**
   ```c
   // 支持向后兼容的格式版本
   uint16_t rvf_negotiate_version(uint16_t requested);
   ```
