# rvf_parser.c 深度研究文档

## 场景与职责

`rvf_parser.c` 实现了 RVF (RuVector Format) 容器解析器，用于验证和处理 WASM 感知模块的打包格式。RVF 容器将 WASM 二进制文件与清单（manifest，包含能力、预算、模式）、Ed25519 签名和测试向量打包在一起，提供完整的模块元数据和完整性验证。

**核心定位**: 容器解析器 + 完整性验证器 + 签名验证器

## 功能点目的

### 1. RVF 容器解析
解析 RVF 容器格式：
- 验证魔数 (`RVF_MAGIC = 0x01465652`)
- 验证格式版本
- 验证各段长度一致性
- 定位各段指针（header、manifest、WASM、signature、test_vectors）

### 2. 完整性验证
- 计算 WASM 负载的 SHA-256 哈希
- 与 manifest 中的 build_hash 比较
- 验证 WASM 魔数 (`\0asm`)

### 3. 签名验证
- 实现基于 SHA-256-HMAC 的签名验证（替代 Ed25519）
- 签名覆盖 header + manifest + WASM
- 使用 32 字节公钥进行密钥绑定验证

### 4. 原始 WASM 检测
- 检测原始 WASM 二进制（无 RVF 包装）
- 用于开发模式下的直接上传

## 具体技术实现

### 关键流程

**RVF 解析流程**:
```
rvf_parse(data, data_len, out)
├── 参数验证 (NULL 检查)
├── 最小大小检查 (header + manifest + 8 字节 WASM)
├── 解析 header
│   ├── 验证魔数
│   ├── 验证格式版本
│   ├── 验证 manifest 长度
│   ├── 验证 WASM 长度 (1 - 128KB)
│   ├── 验证签名长度 (0 或 64)
│   └── 验证 total_len 一致性
├── 定位各段指针
│   ├── manifest = data + RVF_HEADER_SIZE
│   ├── wasm_data = manifest + RVF_MANIFEST_SIZE
│   ├── signature = wasm_data + wasm_len (如果存在)
│   └── test_vectors = signature + sig_len (如果存在)
├── 验证 manifest
│   ├── 检查 required_host_api 兼容性
│   └── 验证 module_name 以 null 结尾
├── 验证 build_hash
│   ├── 计算 SHA-256(WASM)
│   └── 与 manifest->build_hash 比较
├── 验证 WASM 魔数
│   └── 检查前 4 字节是否为 "\0asm"
└── 填充输出结构
```

**签名验证流程**:
```
rvf_verify_signature(parsed, data, pubkey)
├── 参数验证
├── 检查签名是否存在
├── 计算签名覆盖长度 (header + manifest + wasm)
├── SHA-256-HMAC 计算
│   ├── 初始化 mbedtls_sha256_context
│   ├── 更新公钥 (32 字节)
│   ├── 更新签名区域数据
│   └── 完成哈希计算
└── 比较前 32 字节签名与预期值
```

### 数据结构

**RVF 头部** (`rvf_header_t`):
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;             // RVF_MAGIC = 0x01465652
    uint16_t format_version;    // RVF_FORMAT_VERSION = 1
    uint16_t flags;             // RVF_FLAG_* 位掩码
    uint32_t manifest_len;      // 固定 96 字节
    uint32_t wasm_len;          // WASM 负载大小
    uint32_t signature_len;     // 0 或 64
    uint32_t test_vectors_len;  // 0 或测试向量大小
    uint32_t total_len;         // 所有段总和
    uint32_t reserved;          // 必须为 0
} rvf_header_t;
// 静态断言: sizeof(rvf_header_t) == 32
```

**RVF 清单** (`rvf_manifest_t`):
```c
typedef struct __attribute__((packed)) {
    char     module_name[32];       // 模块名称（null 结尾）
    uint16_t required_host_api;     // 所需主机 API 版本
    uint32_t capabilities;          // RVF_CAP_* 能力位掩码
    uint32_t max_frame_us;          // 每帧预算（微秒）
    uint16_t max_events_per_sec;    // 事件速率限制
    uint16_t memory_limit_kb;       // WASM 堆限制
    uint16_t event_schema_version;  // 事件模式版本
    uint8_t  build_hash[32];        // WASM 的 SHA-256
    uint16_t min_subcarriers;       // 最小子载波数
    uint16_t max_subcarriers;       // 最大子载波数
    char     author[10];            // 作者（null 填充）
    uint8_t  _reserved[2];          // 填充到 96 字节
} rvf_manifest_t;
// 静态断言: sizeof(rvf_manifest_t) == 96
```

**能力标志**:
```c
#define RVF_CAP_READ_PHASE     (1 << 0)   // csi_get_phase
#define RVF_CAP_READ_AMPLITUDE (1 << 2)   // csi_get_amplitude
#define RVF_CAP_READ_VARIANCE  (1 << 2)   // csi_get_variance
#define RVF_CAP_READ_VITALS    (1 << 3)   // csi_get_bpm_*, presence
#define RVF_CAP_READ_HISTORY   (1 << 4)   // csi_get_phase_history
#define RVF_CAP_EMIT_EVENTS    (1 << 5)   // csi_emit_event
#define RVF_CAP_LOG            (1 << 6)   // csi_log
#define RVF_CAP_ALL            0x7F
```

**解析结果** (`rvf_parsed_t`):
```c
typedef struct {
    const rvf_header_t   *header;       // 指向输入缓冲区
    const rvf_manifest_t *manifest;     // 指向输入缓冲区
    const uint8_t        *wasm_data;    // 指向 WASM 负载
    uint32_t              wasm_len;     // WASM 长度
    const uint8_t        *signature;    // 指向签名（或 NULL）
    const uint8_t        *test_vectors; // 指向测试向量（或 NULL）
    uint32_t              test_vectors_len;
} rvf_parsed_t;
```

### 核心算法

**魔数检测**:
```c
bool rvf_is_rvf(const uint8_t *data, uint32_t data_len) {
    if (data == NULL || data_len < 4) return false;
    uint32_t magic;
    memcpy(&magic, data, sizeof(magic));
    return magic == RVF_MAGIC;  // 0x01465652 "RVF\x01"
}

bool rvf_is_raw_wasm(const uint8_t *data, uint32_t data_len) {
    if (data == NULL || data_len < 4) return false;
    uint32_t magic;
    memcpy(&magic, data, sizeof(magic));
    return magic == WASM_BINARY_MAGIC;  // 0x6D736100 "\0asm"
}
```

**SHA-256 哈希计算**:
```c
uint8_t computed_hash[32];
int ret = mbedtls_sha256(wasm_data, hdr->wasm_len, computed_hash, 0);
if (memcmp(computed_hash, manifest->build_hash, 32) != 0) {
    return ESP_ERR_INVALID_CRC;  // 构建哈希不匹配
}
```

**SHA-256-HMAC 签名验证**:
```c
// 签名 = SHA-256(pubkey || header || manifest || wasm)
mbedtls_sha256_context ctx;
mbedtls_sha256_init(&ctx);
mbedtls_sha256_starts(&ctx, 0);
mbedtls_sha256_update(&ctx, pubkey, 32);  // 公钥作为 HMAC 密钥
mbedtls_sha256_update(&ctx, data, signed_len);  // 签名区域
uint8_t expected[32];
mbedtls_sha256_finish(&ctx, expected);

// 比较前 32 字节
if (memcmp(parsed->signature, expected, 32) != 0) {
    return ESP_ERR_INVALID_CRC;  // 签名验证失败
}
```

### 错误处理

| 错误码 | 场景 |
|--------|------|
| `ESP_ERR_INVALID_ARG` | 参数为 NULL |
| `ESP_ERR_INVALID_SIZE` | 数据太小或大小不一致 |
| `ESP_ERR_INVALID_STATE` | 魔数错误、版本不匹配、name 未 null 结尾 |
| `ESP_ERR_NOT_SUPPORTED` | 所需 API 版本过高 |
| `ESP_ERR_INVALID_CRC` | 构建哈希或签名验证失败 |
| `ESP_ERR_NOT_FOUND` | 签名不存在 |

## 关键代码路径与文件引用

### 头文件依赖
```c
#include "rvf_parser.h"      // 自身头文件
#include <string.h>          // memcpy, memcmp
#include "esp_log.h"         // 日志
#include "mbedtls/sha256.h"  // SHA-256 计算
```

### 调用关系

**被调用方** (导出 API):
- `rvf_parse()` - `wasm_upload.c:101` 解析上传的 RVF
- `rvf_verify_signature()` - `wasm_upload.c:129` 验证签名
- `rvf_is_rvf()` - `wasm_upload.c:97` 检测 RVF 格式
- `rvf_is_raw_wasm()` - `wasm_upload.c:175` 检测原始 WASM

**调用方**:
- `wasm_upload.c` - WASM 模块上传处理

### 二进制布局

```
RVF Container:
┌─────────────────────────────────────┐
│ Header (32 bytes)                   │
│   - magic: 0x01465652              │
│   - format_version: 1              │
│   - flags                          │
│   - manifest_len: 96               │
│   - wasm_len                       │
│   - signature_len: 0 or 64         │
│   - test_vectors_len               │
│   - total_len                      │
├─────────────────────────────────────┤
│ Manifest (96 bytes)                 │
│   - module_name[32]                │
│   - required_host_api              │
│   - capabilities                   │
│   - max_frame_us                   │
│   - ...                            │
│   - build_hash[32]                 │
├─────────────────────────────────────┤
│ WASM Payload (N bytes)              │
│   - "\0asm" magic                  │
│   - wasm32-unknown-unknown         │
├─────────────────────────────────────┤
│ Ed25519 Signature (0 or 64 bytes)   │
│   - 签名区域: header+manifest+wasm │
├─────────────────────────────────────┤
│ Test Vectors (M bytes, optional)    │
│   - 用于验证 WASM 逻辑             │
└─────────────────────────────────────┘
```

## 依赖与外部交互

### ESP-IDF 依赖
- `mbedtls/sha256.h` - SHA-256 哈希计算
- `esp_log.h` - 日志输出

### 标准库依赖
- `<string.h>` - 内存操作

### 项目模块依赖
- `rvf_parser.h` - 常量定义和数据结构

### 外部工具交互
- RVF 构建工具（Rust wifi-densepose-wasm-edge  crate）
- 签名工具（生成 Ed25519/SHA-256-HMAC 签名）

## 风险、边界与改进建议

### 已知风险

1. **签名方案降级**
   - 风险: 注释说明 ESP-IDF v5.2 mbedtls 不支持 Ed25519，使用 SHA-256-HMAC 替代
   - 安全影响: HMAC 提供完整性保护但非非对称认证
   - 代码注释:
     ```c
     /* ESP-IDF v5.2 mbedtls does NOT include Ed25519 ...
      * We use a SHA-256-HMAC integrity check ... */
     ```

2. **缓冲区溢出风险**
   - 风险: 解析器依赖 `total_len` 字段定位各段
   - 缓解: 验证 `total_len` 与计算值一致
   - 建议: 增加更多边界检查

3. **Packed 结构体可移植性**
   - 风险: `__attribute__((packed))` 依赖 GCC
   - 现状: ESP-IDF 使用 GCC，无问题

4. **无内存分配**
   - 设计: 所有指针指向输入缓冲区，无堆分配
   - 优点: 避免内存泄漏和碎片
   - 限制: 输入缓冲区必须在整个使用期间保持有效

### 边界条件

| 检查项 | 条件 | 处理 |
|--------|------|------|
| 最小大小 | < 32 + 96 + 8 = 136 字节 | 返回 INVALID_SIZE |
| WASM 大小 | 0 或 > 128KB | 返回 INVALID_SIZE |
| 签名大小 | 非 0 且非 64 | 返回 INVALID_SIZE |
| total_len | 与计算值不一致 | 返回 INVALID_SIZE |
| 数据截断 | data_len < total_len | 返回 INVALID_SIZE |
| API 版本 | > RVF_HOST_API_V1 | 返回 NOT_SUPPORTED |
| 名称结尾 | module_name[31] != '\0' | 返回 INVALID_STATE |

### 改进建议

1. **完整 Ed25519 支持**
   ```c
   #ifdef CONFIG_MBEDTLS_EDDSA_C
   #include "mbedtls/ed25519.h"
   esp_err_t rvf_verify_ed25519(const rvf_parsed_t *parsed, 
                                 const uint8_t *pubkey);
   #endif
   ```

2. **测试向量验证**
   ```c
   esp_err_t rvf_verify_test_vectors(const rvf_parsed_t *parsed,
                                      wasm_runtime_t *runtime);
   // 运行测试向量验证 WASM 逻辑正确性
   ```

3. **清单扩展验证**
   ```c
   esp_err_t rvf_validate_manifest(const rvf_manifest_t *manifest);
   // 验证 min/max_subcarriers 合理性
   // 验证 memory_limit_kb 不超过可用内存
   ```

4. **增量解析**
   ```c
   typedef struct {
       const uint8_t *data;
       uint32_t offset;
       uint32_t remaining;
   } rvf_stream_t;
   
   esp_err_t rvf_parse_stream(rvf_stream_t *stream, 
                               rvf_parsed_t *out);
   // 支持流式解析大文件
   ```

5. **多签名支持**
   ```c
   #define RVF_MAX_SIGNATURES 4
   typedef struct {
       uint8_t n_signatures;
       const uint8_t *signatures[RVF_MAX_SIGNATURES];
   } rvf_signatures_t;
   // 支持多个签名者（多签钱包模式）
   ```

6. **压缩支持**
   ```c
   #define RVF_FLAG_WASM_COMPRESSED (1 << 2)
   esp_err_t rvf_decompress_wasm(const rvf_parsed_t *parsed,
                                  uint8_t *out_buf, 
                                  uint32_t *out_len);
   // 支持 WASM 负载压缩
   ```
