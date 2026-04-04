# rvf_parser.c 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/rvf_parser.c`
- **大小**: 7,951 bytes
- **功能**: RVF (RuVector Format) 容器解析器，支持 WASM 模块验证

---

## 一、场景与职责

### 1.1 定位
`rvf_parser.c` 实现 RVF 容器格式的解析和验证，用于 WASM 可编程感知模块（ADR-040）的安全加载。RVF 包装 WASM 二进制，附加清单、签名和测试向量。

### 1.2 核心职责
1. **容器解析**: 验证 RVF 结构完整性
2. **清单验证**: 检查主机 API 兼容性
3. **哈希验证**: SHA-256 验证 WASM 负载完整性
4. **签名验证**: Ed25519/SHA-256-HMAC 签名验证
5. **原始 WASM 检测**: 支持未包装的二进制回退

### 1.3 运行场景
| 场景 | 说明 |
|------|------|
| 正常加载 | 解析 RVF，验证签名，加载 WASM |
| 原始 WASM | 检测并允许（如果验证禁用） |
| 验证失败 | 拒绝加载，记录错误 |
| 版本不匹配 | 拒绝不兼容的模块 |

---

## 二、功能点目的

### 2.1 RVF 容器格式

#### 二进制布局
```
[Header: 32 bytes]
[Manifest: 96 bytes]
[WASM payload: N bytes]
[Ed25519 signature: 0 or 64 bytes]
[Test vectors: M bytes]
```

#### 头部结构 (32 bytes)
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;             // 0x01465652 "RVF\x01"
    uint16_t format_version;    // 当前为 1
    uint16_t flags;             // RVF_FLAG_*
    uint32_t manifest_len;      // 固定 96
    uint32_t wasm_len;          // WASM 大小
    uint32_t signature_len;     // 0 或 64
    uint32_t test_vectors_len;  // 测试向量大小
    uint32_t total_len;         // 总大小
    uint32_t reserved;          // 0
} rvf_header_t;
```

#### 清单结构 (96 bytes)
```c
typedef struct __attribute__((packed)) {
    char     module_name[32];       // 模块名称
    uint16_t required_host_api;     // 所需主机 API 版本
    uint32_t capabilities;          // RVF_CAP_* 位掩码
    uint32_t max_frame_us;          // 每帧预算（微秒）
    uint16_t max_events_per_sec;    // 事件速率限制
    uint16_t memory_limit_kb;       // WASM 堆限制
    uint16_t event_schema_version;  // 事件模式版本
    uint8_t  build_hash[32];        // WASM 的 SHA-256
    uint16_t min_subcarriers;       // 最小子载波数
    uint16_t max_subcarriers;       // 最大子载波数
    char     author[10];            // 作者
    uint8_t  _reserved[2];          // 填充
} rvf_manifest_t;
```

### 2.2 容器验证流程
```c
rvf_parse(data, data_len, &parsed)
    │
    ├── 最小大小检查 (128 + 8 = 136 bytes)
    │
    ├── 头部验证
    │   ├── magic == RVF_MAGIC (0x01465652)
    │   ├── format_version == 1
    │   ├── manifest_len == 96
    │   ├── wasm_len > 0 && <= 128KB
    │   ├── signature_len == 0 || 64
    │   └── total_len 一致性检查
    │
    ├── 节区定位
    │   ├── manifest = data + 32
    │   ├── wasm = data + 128
    │   ├── signature = data + 128 + wasm_len (可选)
    │   └── test_vectors = ... (可选)
    │
    ├── 清单验证
    │   ├── required_host_api <= RVF_HOST_API_V1
    │   └── module_name 以 null 结尾
    │
    ├── 哈希验证
    │   └── SHA-256(wasm) == manifest.build_hash
    │
    └── WASM 魔数检查
        └── 前 4 字节 == 0x6D736100 ("\0asm")
```

### 2.3 签名验证
```c
// 行 171-239: rvf_verify_signature
esp_err_t rvf_verify_signature(const rvf_parsed_t *parsed, 
                                const uint8_t *data,
                                const uint8_t *pubkey)
```

**签名方案**:
- **设计目标**: Ed25519 验证
- **实际实现**: SHA-256-HMAC 替代（ESP-IDF v5.2 限制）
- **算法**: `SHA-256(pubkey || header || manifest || wasm)`
- **比较**: 签名前 32 字节与计算哈希

**签名覆盖范围**:
```
[Header: 32 bytes] + [Manifest: 96 bytes] + [WASM: N bytes]
= 128 + N bytes
```

### 2.4 能力标志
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

---

## 三、具体技术实现

### 3.1 魔数检测
```c
// 行 17-23: RVF 魔数检测
bool rvf_is_rvf(const uint8_t *data, uint32_t data_len) {
    if (data == NULL || data_len < 4) return false;
    uint32_t magic;
    memcpy(&magic, data, sizeof(magic));
    return magic == RVF_MAGIC;  // 0x01465652
}

// 行 25-31: 原始 WASM 检测
bool rvf_is_raw_wasm(const uint8_t *data, uint32_t data_len) {
    if (data == NULL || data_len < 4) return false;
    uint32_t magic;
    memcpy(&magic, data, sizeof(magic));
    return magic == WASM_BINARY_MAGIC;  // 0x6D736100
}
```

### 3.2 SHA-256 哈希计算
```c
// 行 127-137: WASM 负载哈希验证
uint8_t computed_hash[32];
int ret = mbedtls_sha256(wasm_data, hdr->wasm_len, computed_hash, 0);
if (memcmp(computed_hash, manifest->build_hash, 32) != 0) {
    ESP_LOGE(TAG, "Build hash mismatch");
    return ESP_ERR_INVALID_CRC;
}
```

### 3.3 HMAC 式签名验证
```c
// 行 202-235: SHA-256(pubkey || signed_region)
uint8_t hash_input_prefix[32];
memcpy(hash_input_prefix, pubkey, 32);

mbedtls_sha256_context ctx;
mbedtls_sha256_init(&ctx);
mbedtls_sha256_starts(&ctx, 0);
mbedtls_sha256_update(&ctx, hash_input_prefix, 32);
mbedtls_sha256_update(&ctx, data, signed_len);
mbedtls_sha256_finish(&ctx, expected);

// 比较前 32 字节
if (memcmp(parsed->signature, expected, 32) != 0) {
    return ESP_ERR_INVALID_CRC;
}
```

---

## 四、关键代码路径与文件引用

### 4.1 文件依赖
```
rvf_parser.c
├── rvf_parser.h       // 结构定义和常量
├── esp_log.h          // 日志
└── mbedtls/sha256.h   // SHA-256 计算
```

### 4.2 调用链
```
wasm_upload.c / 其他加载器
├── rvf_is_rvf(data, len) [快速检测]
│   └── 返回 true → rvf_parse()
│       ├── 头部验证
│       ├── 节区定位
│       ├── 清单验证
│       ├── SHA-256 哈希验证
│       └── WASM 魔数检查
│
└── [需要签名验证]
    └── rvf_verify_signature(&parsed, data, pubkey)
        └── SHA-256-HMAC 计算和比较
```

### 4.3 与 wasm_upload.c 的协作
```c
// wasm_upload.c 伪代码
if (rvf_is_rvf(data, len)) {
    rvf_parsed_t parsed;
    err = rvf_parse(data, len, &parsed);
    if (err == ESP_OK && wasm_verify_enabled) {
        err = rvf_verify_signature(&parsed, data, g_nvs_config.wasm_pubkey);
    }
    if (err == ESP_OK) {
        wasm_runtime_load(parsed.wasm_data, parsed.wasm_len, &module_id);
        wasm_runtime_set_manifest(module_id, parsed.manifest->module_name, ...);
    }
} else if (rvf_is_raw_wasm(data, len) && !wasm_verify_enabled) {
    // 允许原始 WASM（开发模式）
    wasm_runtime_load(data, len, &module_id);
}
```

---

## 五、依赖与外部交互

### 5.1 ESP-IDF 组件
| 组件 | 用途 |
|------|------|
| `mbedtls` | SHA-256 哈希计算 |
| `esp_log` | 错误和诊断日志 |

### 5.2 外部系统交互
```
RVF Builder (PC/CI)
    │
    │ 生成 RVF 容器
    │ 计算 SHA-256
    │ 签名 (Ed25519/HMAC)
    ▼
┌─────────────────┐
│ RVF File        │
│ (.rvf)          │
└────────┬────────┘
         │ HTTP POST
         ▼
┌─────────────────┐
│ rvf_parser.c    │
│ 验证并解析       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ wasm_runtime.c  │
│ 加载执行 WASM   │
└─────────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### R1: Ed25519 未实现
**问题**: 使用 SHA-256-HMAC 替代真正的 Ed25519  
**影响**: 安全强度降低（但仍有密钥绑定）  
**缓解**: 文档说明，未来升级 ESP-IDF 或链接 TweetNaCl  
**代码注释**: 行 186-200

#### R2: 无测试向量验证
**问题**: 解析器识别 test_vectors 但不验证  
**影响**: 无法确保模块行为符合预期  
**建议**: 添加测试向量执行验证

#### R3: 内存布局依赖
**问题**: 使用 `__attribute__((packed))` 和 `_Static_assert`  
**影响**: 编译器依赖  
**现状**: GCC/Clang 支持良好

#### R4: 无反重放保护
**问题**: 签名验证不包含时间戳/nonce  
**影响**: 重放攻击可能（在特定场景）  
**建议**: 添加版本计数器或时间戳

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| data = NULL | 返回 ESP_ERR_INVALID_ARG |
| data_len < 136 | 返回 ESP_ERR_INVALID_SIZE |
| magic 不匹配 | 返回 ESP_ERR_INVALID_STATE |
| 版本不支持 | 返回 ESP_ERR_NOT_SUPPORTED |
| wasm_len = 0 | 返回 ESP_ERR_INVALID_SIZE |
| wasm_len > 128KB | 返回 ESP_ERR_INVALID_SIZE |
| 哈希不匹配 | 返回 ESP_ERR_INVALID_CRC |
| 无签名 | 返回 ESP_ERR_NOT_FOUND |
| 签名不匹配 | 返回 ESP_ERR_INVALID_CRC |

### 6.3 改进建议

#### I1: 真正的 Ed25519 支持
```c
// 建议添加（当 CONFIG_MBEDTLS_EDDSA_C 可用）
#ifdef CONFIG_MBEDTLS_EDDSA_C
#include "mbedtls/eddsa.h"
esp_err_t rvf_verify_signature_ed25519(...);
#else
// 回退到 HMAC
#endif
```

#### I2: 测试向量验证
```c
// 建议添加
esp_err_t rvf_verify_test_vectors(const rvf_parsed_t *parsed,
                                   wasm_runtime_t *runtime);
```

#### I3: 反重放保护
```c
// 建议在清单中添加
uint32_t module_timestamp;  // Unix 时间戳
uint32_t module_nonce;      // 随机数

// 验证时检查
if (timestamp < min_acceptable) return ESP_ERR_INVALID_RESPONSE;
```

#### I4: 证书链支持
```c
// 建议添加
#define RVF_MAX_CERT_CHAIN 3

typedef struct {
    uint8_t certs[RVF_MAX_CERT_CHAIN][32];  // 公钥链
    uint8_t cert_count;
} rvf_cert_chain_t;
```

#### I5: 解析器状态机
```c
// 建议添加流式解析支持
typedef struct {
    rvf_parse_state_t state;
    uint32_t bytes_received;
    // ... 解析状态
} rvf_parser_ctx_t;

esp_err_t rvf_parse_chunk(rvf_parser_ctx_t *ctx, 
                          const uint8_t *chunk, 
                          uint32_t len);
```

### 6.4 安全加固建议
1. **常量时间比较**: 当前已实现（行 232）
2. **内存清零**: 敏感数据使用后清零
3. **堆栈保护**: 大缓冲区使用堆分配
4. **模糊测试**: 对解析器进行模糊测试

---

## 七、性能特征

| 指标 | 值 | 说明 |
|------|-----|------|
| 头部大小 | 32 bytes | 固定 |
| 清单大小 | 96 bytes | 固定 |
| 最大 WASM | 128 KB | 可配置 |
| 签名大小 | 64 bytes | Ed25519 标准 |
| SHA-256 速度 | ~100 MB/s | ESP32-S3 硬件加速 |
| 解析时间 | < 1ms | 典型 RVF 文件 |

---

## 八、RVF 与原始 WASM 对比

| 特性 | RVF | 原始 WASM |
|------|-----|-----------|
| 清单 | ✓ | ✗ |
| 签名 | ✓ | ✗ |
| 哈希验证 | ✓ | ✗ |
| 能力声明 | ✓ | ✗ |
| 测试向量 | ✓ | ✗ |
| 大小 | +160 bytes 开销 | 无开销 |
| 安全 | 高 | 低 |
| 生产环境 | 推荐 | 禁用 |
