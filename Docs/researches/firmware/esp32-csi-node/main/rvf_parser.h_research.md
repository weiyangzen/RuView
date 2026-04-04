# rvf_parser.h 研究文档

## 场景与职责

`rvf_parser.h` 是 RVF (RuVector Format) 容器解析器的公共接口头文件，定义了：

- **魔数和版本常量**: RVF 格式标识和版本控制
- **能力标志位**: WASM 模块能力声明
- **二进制结构定义**: Header、Manifest、解析结果的结构体
- **解析 API**: 容器解析、签名验证、格式检测

该头文件是 RVF 安全容器与 WASM 运行时之间的契约，确保模块来源可信、功能明确。

## 功能点目的

### 1. 格式标识常量
```c
#define RVF_MAGIC           0x01465652  // "RVF\x01" 小端序
#define RVF_FORMAT_VERSION  1
#define RVF_HEADER_SIZE     32
#define RVF_MANIFEST_SIZE   96
#define RVF_HOST_API_V1     1
#define RVF_SIGNATURE_LEN   64
```

### 2. 能力标志系统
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

### 3. 二进制结构定义

**Header (32 bytes)**:
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;
    uint16_t format_version;
    uint16_t flags;
    uint32_t manifest_len;
    uint32_t wasm_len;
    uint32_t signature_len;
    uint32_t test_vectors_len;
    uint32_t total_len;
    uint32_t reserved;
} rvf_header_t;
```

**Manifest (96 bytes)**:
```c
typedef struct __attribute__((packed)) {
    char     module_name[32];
    uint16_t required_host_api;
    uint32_t capabilities;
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
```

**解析结果**:
```c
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

### 4. 公共 API
- `rvf_parse()`: 解析 RVF 容器
- `rvf_verify_signature()`: 验证 Ed25519 签名
- `rvf_is_rvf()`: 检测 RVF 格式
- `rvf_is_raw_wasm()`: 检测原始 WASM

## 具体技术实现

### API 设计

```c
/**
 * 从字节缓冲区解析 RVF 容器
 *
 * 验证头魔数、版本、大小和 SHA-256 构建哈希
 * 不验证 Ed25519 签名（需单独调用 rvf_verify_signature）
 *
 * @param data     包含完整 RVF 的输入缓冲区
 * @param data_len 输入缓冲区长度
 * @param out      解析结果，指针指向输入缓冲区
 * @return ESP_OK 结构有效
 */
esp_err_t rvf_parse(const uint8_t *data, uint32_t data_len, rvf_parsed_t *out);

/**
 * 验证 RVF 的 Ed25519 签名
 *
 * @param parsed   rvf_parse() 的结果
 * @param data     原始输入缓冲区
 * @param pubkey   32 字节 Ed25519 公钥
 * @return ESP_OK 签名有效
 */
esp_err_t rvf_verify_signature(const rvf_parsed_t *parsed, 
                                const uint8_t *data,
                                const uint8_t *pubkey);

/**
 * 检查缓冲区是否以 RVF 魔数开头
 */
bool rvf_is_rvf(const uint8_t *data, uint32_t data_len);

/**
 * 检查缓冲区是否以原始 WASM 魔数开头
 */
bool rvf_is_raw_wasm(const uint8_t *data, uint32_t data_len);
```

### 编译时断言
```c
_Static_assert(sizeof(rvf_header_t) == RVF_HEADER_SIZE, 
               "RVF header must be 32 bytes");
_Static_assert(sizeof(rvf_manifest_t) == RVF_MANIFEST_SIZE,
               "RVF manifest must be 96 bytes");
```

## 关键代码路径与文件引用

### 包含关系

```
rvf_parser.h
├── <stdint.h>       // 固定宽度整数
├── <stdbool.h>      // bool 类型
└── esp_err.h        // ESP-IDF 错误码
```

### 被包含关系

```
rvf_parser.c
├── rvf_parser.h      // 实现声明

wasm_upload.c (推测)
├── rvf_parser.h      // 上传处理

wasm_runtime.h
├── rvf_parser.h (可能)  // 使用 RVF_CAP_* 常量
```

### 使用示例

```c
// WASM 上传处理中的典型用法
#include "rvf_parser.h"

uint8_t upload_buf[256*1024];
size_t len = receive_upload(upload_buf, sizeof(upload_buf));

if (rvf_is_rvf(upload_buf, len)) {
    rvf_parsed_t parsed;
    esp_err_t err = rvf_parse(upload_buf, len, &parsed);
    if (err != ESP_OK) {
        return err;  // 解析失败
    }
    
    // 验证签名（如果启用）
    if (g_nvs_config.wasm_verify && g_nvs_config.wasm_pubkey_valid) {
        err = rvf_verify_signature(&parsed, upload_buf, 
                                    g_nvs_config.wasm_pubkey);
        if (err != ESP_OK) {
            return err;  // 签名验证失败
        }
    }
    
    // 加载 WASM
    wasm_runtime_load(parsed.wasm_data, parsed.wasm_len, &module_id);
} else if (rvf_is_raw_wasm(upload_buf, len)) {
    // 原始 WASM（仅开发模式）
    if (g_nvs_config.wasm_verify) {
        return ESP_ERR_NOT_SUPPORTED;  // 生产环境拒绝原始 WASM
    }
    wasm_runtime_load(upload_buf, len, &module_id);
}
```

## 依赖与外部交互

### 标准库依赖

| 头文件 | 用途 |
|--------|------|
| `<stdint.h>` | 固定宽度整数 |
| `<stdbool.h>` | bool 类型 |

### ESP-IDF 依赖

| 头文件 | 用途 |
|--------|------|
| `esp_err.h` | 错误码类型 |

### 模块交互

| 模块 | 交互方式 |
|------|----------|
| `rvf_parser.c` | 实现声明的 API |
| `wasm_upload.c` | 调用解析和验证 |
| `wasm_runtime.c` | 接收解析后的数据 |

## 风险、边界与改进建议

### 已知风险

1. **结构体打包依赖**
   - 使用 `__attribute__((packed))` 但依赖编译器特定扩展
   - 建议：添加 `#pragma pack` 备用方案

2. **小端序假设**
   - 所有多字节字段假设小端序
   - ESP32 是小端，但文档应明确说明

3. **指针生命周期**
   - `rvf_parsed_t` 指针依赖输入缓冲区
   - 缓冲区释放后指针失效
   - 建议：文档化生命周期要求

4. **无版本协商**
   - 仅支持单一版本
   - 建议：添加版本兼容性检查函数

### 边界条件

| 场景 | 处理 |
|------|------|
| data_len < 4 | `rvf_is_rvf/rvf_is_raw_wasm` 返回 false |
| data == NULL | 实现中检查并返回错误 |
| 头大小不匹配 | 编译时断言失败 |
| Manifest 大小不匹配 | 编译时断言失败 |

### 改进建议

1. **版本兼容性**
   ```c
   #define RVF_FORMAT_VERSION_MIN 1
   #define RVF_FORMAT_VERSION_MAX 1
   
   bool rvf_version_supported(uint16_t version);
   ```

2. **序列化支持**
   ```c
   esp_err_t rvf_serialize(const rvf_parsed_t* parsed, 
                           uint8_t* out, 
                           uint32_t* out_len);
   ```

3. **Manifest 验证辅助**
   ```c
   bool rvf_manifest_valid(const rvf_manifest_t* m);
   ```

4. **能力检查宏**
   ```c
   #define RVF_HAS_CAP(manifest, cap) \
       ((manifest)->capabilities & (cap))
   ```

5. **人类可读输出**
   ```c
   void rvf_header_to_json(const rvf_header_t* h, char* buf, size_t len);
   void rvf_manifest_to_json(const rvf_manifest_t* m, char* buf, size_t len);
   ```
