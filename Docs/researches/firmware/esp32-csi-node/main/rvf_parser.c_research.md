# rvf_parser.c 深度研究文档

## 1. 场景与职责

`rvf_parser.c` 实现 **RVF（RuVector Format）** 容器解析器，是 ADR-040 WASM 可编程感知子系统的安全基石。核心职责：

- **格式验证**：验证 RVF 容器结构完整性
- **完整性校验**：SHA-256 构建哈希验证 WASM 载荷
- **签名验证**：Ed25519/SHA-256-HMAC 签名验证
- **安全策略**：防止恶意或未授权 WASM 模块执行

### RVF 设计目标
1. **防篡改**：构建哈希检测载荷修改
2. **来源验证**：签名验证发布者身份
3. **能力声明**：清单声明所需权限
4. **预算控制**：执行时间预算防止资源耗尽

## 2. 功能点目的

### 2.1 RVF 容器格式

```
┌─────────────────────────────────────────────────────────────┐
│  Header (32 bytes)                                          │
│  ├── magic: 0x01465652 ("RVF\x01")                          │
│  ├── format_version: 1                                      │
│  ├── flags: HAS_SIGNATURE | HAS_TEST_VECTORS               │
│  ├── manifest_len: 96                                       │
│  ├── wasm_len: N                                            │
│  ├── signature_len: 0 or 64                                 │
│  ├── test_vectors_len: M                                    │
│  ├── total_len: 32+96+N+64+M                                │
│  └── reserved: 0                                            │
├─────────────────────────────────────────────────────────────┤
│  Manifest (96 bytes)                                        │
│  ├── module_name[32]: 模块名称                              │
│  ├── required_host_api: 1                                   │
│  ├── capabilities: 权限位掩码                               │
│  ├── max_frame_us: 每帧预算                                 │
│  ├── max_events_per_sec: 事件速率限制                       │
│  ├── memory_limit_kb: 内存限制                              │
│  ├── event_schema_version: 事件模式版本                     │
│  ├── build_hash[32]: WASM SHA-256                           │
│  ├── min_subcarriers: 最小子载波数                          │
│  ├── max_subcarriers: 最大子载波数                          │
│  ├── author[10]: 作者信息                                   │
│  └── _reserved[2]: 填充                                     │
├─────────────────────────────────────────────────────────────┤
│  WASM Payload (N bytes)                                     │
│  └── 标准 wasm32 二进制                                     │
├─────────────────────────────────────────────────────────────┤
│  Ed25519 Signature (0 or 64 bytes)                          │
│  └── 签名范围: Header + Manifest + WASM                     │
├─────────────────────────────────────────────────────────────┤
│  Test Vectors (M bytes, 可选)                               │
│  └── 自测数据                                               │
└─────────────────────────────────────────────────────────────┘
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

### 2.3 签名方案

**当前实现**：SHA-256-HMAC（因 ESP-IDF v5.2 无原生 Ed25519）

```
signature = SHA-256(pubkey || header || manifest || wasm)
```

**验证流程**：
1. 提取签名前 32 字节
2. 计算 SHA-256(pubkey || signed_region)
3. 常量时间比较

**安全特性**：
- 密钥绑定：不同公钥产生不同哈希
- 防篡改：修改任何字节导致验证失败
- 防重放：无时间戳，依赖密钥保密

## 3. 具体技术实现

### 3.1 解析流程

```c
rvf_parse(data, data_len, out)
├── 参数验证 (NULL 检查)
├── 最小大小检查 (32+96+8 = 136 bytes)
├── 解析 Header
│   ├── 验证 magic (0x01465652)
│   ├── 验证 format_version (1)
│   ├── 验证 manifest_len (96)
│   ├── 验证 wasm_len (1-128KB)
│   ├── 验证 signature_len (0 or 64)
│   └── 验证 total_len 一致性
├── 定位各区域指针
│   ├── manifest = data + 32
│   ├── wasm = manifest + 96
│   ├── signature = wasm + wasm_len (if present)
│   └── test_vectors = signature + sig_len (if present)
├── 验证 Manifest
│   ├── 检查 required_host_api <= 1
│   └── 确保 module_name 以 '\0' 结尾
├── 验证构建哈希
│   ├── 计算 SHA-256(wasm_data, wasm_len)
│   └── 与 manifest->build_hash 比较
├── 验证 WASM 魔数 (0x6D736100)
└── 填充输出结构 rvf_parsed_t
```

### 3.2 签名验证实现

```c
rvf_verify_signature(parsed, data, pubkey)
├── 参数验证
├── 检查 signature 存在
├── 计算签名覆盖长度 (32+96+wasm_len)
├── SHA-256 计算
│   ├── mbedtls_sha256_starts(&ctx, 0)
│   ├── mbedtls_sha256_update(pubkey, 32)
│   ├── mbedtls_sha256_update(data, signed_len)
│   └── mbedtls_sha256_finish(expected_hash)
└── 比较前 32 字节
    └── memcmp(parsed->signature, expected, 32)
```

### 3.3 错误处理

| 错误条件 | 返回码 | 日志 |
|----------|--------|------|
| 参数 NULL | ESP_ERR_INVALID_ARG | 无 |
| 数据太小 | ESP_ERR_INVALID_SIZE | "RVF too small" |
| Magic 错误 | ESP_ERR_INVALID_STATE | "Bad RVF magic" |
| 版本不支持 | ESP_ERR_NOT_SUPPORTED | "Unsupported RVF version" |
| Manifest 大小错误 | ESP_ERR_INVALID_SIZE | "Bad manifest size" |
| WASM 大小错误 | ESP_ERR_INVALID_SIZE | "Bad WASM size" |
| 签名大小错误 | ESP_ERR_INVALID_SIZE | "Bad signature size" |
| total_len 不匹配 | ESP_ERR_INVALID_SIZE | "total_len mismatch" |
| 数据截断 | ESP_ERR_INVALID_SIZE | "RVF truncated" |
| Host API 不支持 | ESP_ERR_NOT_SUPPORTED | "Module requires host API vX" |
| 模块名未终止 | ESP_ERR_INVALID_STATE | "Module name not null-terminated" |
| SHA-256 失败 | ESP_FAIL | "SHA-256 computation failed" |
| 构建哈希不匹配 | ESP_ERR_INVALID_CRC | "Build hash mismatch" |
| WASM 魔数错误 | ESP_ERR_INVALID_STATE | "WASM payload has bad magic" |
| 无签名 | ESP_ERR_NOT_FOUND | "No signature in RVF" |
| 签名验证失败 | ESP_ERR_INVALID_CRC | "Signature verification failed" |

## 4. 关键代码路径与文件引用

### 4.1 核心函数

| 函数 | 行号 | 功能 |
|------|------|------|
| `rvf_is_rvf()` | 17 | 快速检查 RVF 魔数 |
| `rvf_is_raw_wasm()` | 25 | 检查原始 WASM 魔数 |
| `rvf_parse()` | 33 | 完整解析 RVF 容器 |
| `rvf_verify_signature()` | 171 | 验证签名 |

### 4.2 文件依赖

```
rvf_parser.c
├── rvf_parser.h       # 结构定义和常量
├── esp_log.h          # 日志输出
├── mbedtls/sha256.h   # SHA-256 计算
└── string.h           # memcpy, memcmp, memset
```

### 4.3 调用链

```
wasm_upload.c (HTTP POST /wasm/upload)
    ├── 接收上传数据
    ├── rvf_is_rvf() ?
    │   ├── 是 → rvf_parse()
    │   │       └── rvf_verify_signature() (if wasm_verify enabled)
    │   └── 否 → rvf_is_raw_wasm() ?
    │           └── 是 → 检查 wasm_verify 设置
    │               └── 如果要求签名 → 拒绝
    └── 加载到 WASM 运行时
```

## 5. 依赖与外部交互

### 5.1 ESP-IDF 组件

| 组件 | 用途 |
|------|------|
| `mbedtls` | SHA-256 哈希计算 |
| `esp_log` | 解析日志输出 |

### 5.2 与 wasm_upload 协作

```c
// wasm_upload.c 伪代码
esp_err_t wasm_upload_handler(httpd_req_t *req) {
    // 读取上传数据到 buf
    
    rvf_parsed_t parsed;
    if (rvf_is_rvf(buf, len)) {
        // RVF 格式
        esp_err_t err = rvf_parse(buf, len, &parsed);
        if (err != ESP_OK) return HTTP 400;
        
        if (g_nvs_config.wasm_verify) {
            err = rvf_verify_signature(&parsed, buf, g_nvs_config.wasm_pubkey);
            if (err != ESP_OK) return HTTP 403;
        }
        
        // 提取 WASM 加载
        wasm_data = parsed.wasm_data;
        wasm_len = parsed.wasm_len;
    } else if (rvf_is_raw_wasm(buf, len)) {
        // 原始 WASM
        if (g_nvs_config.wasm_verify) {
            return HTTP 403;  // 要求签名但未提供
        }
        wasm_data = buf;
        wasm_len = len;
    } else {
        return HTTP 400;  // 未知格式
    }
    
    // 加载到运行时
    return wasm_runtime_load(wasm_data, wasm_len, &module_id);
}
```

### 5.3 与 nvs_config 协作

```c
// 签名验证使用 NVS 配置的公钥
extern nvs_config_t g_nvs_config;

// 验证条件
g_nvs_config.wasm_verify && g_nvs_config.wasm_pubkey_valid
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 等级 | 描述 |
|------|------|------|
| 签名方案降级 | 高 | SHA-256-HMAC 非标准 Ed25519 |
| 时序攻击 | 中 | memcmp 非恒定时间 |
| 重放攻击 | 中 | 无时间戳/随机数，签名可重放 |
| 缓冲区溢出 | 低 | 指针运算基于 header 字段 |
| 内存耗尽 | 低 | 大 WASM 载荷（最大 128KB） |

### 6.2 边界条件

- **最小 RVF 大小**：136 字节（32+96+8）
- **最大 WASM 大小**：128KB（硬编码检查）
- **模块名长度**：最大 31 字符 + 终止符
- **签名长度**：0 或 64 字节
- **Host API 版本**：当前支持 v1

### 6.3 改进建议

1. **完整 Ed25519 支持**：使用 TweetNaCl 或配置 MBEDTLS_EDDSA_C
2. **恒定时间比较**：使用 mbedtls_ssl_safer_memcmp
3. **防重放机制**：添加时间戳或序列号验证
4. **证书链支持**：支持多级证书链验证
5. **能力沙箱强化**：运行时强制执行能力限制
6. **测试向量验证**：解析后执行测试向量自测
7. **构建溯源**：添加供应链信息记录
8. **增量哈希**：大文件流式哈希减少内存占用
