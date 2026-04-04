# rvf_parser.h 深度研究文档

## 1. 场景与职责

`rvf_parser.h` 是 RVF（RuVector Format）容器格式的公共接口头文件，定义了：

- **魔数和版本常量**：RVF 格式标识
- **能力标志**：WASM 模块权限声明
- **结构定义**：Header、Manifest、解析结果
- **解析 API**：容器解析和签名验证

### 设计目标
1. **格式标准化**：清晰的二进制布局定义
2. **安全优先**：签名验证和完整性检查
3. **可扩展性**：预留字段支持未来版本
4. **零拷贝**：解析结果指向原始缓冲区

## 2. 功能点目的

### 2.1 魔数和版本

```c
#define RVF_MAGIC           0x01465652  // "RVF\x01" LE
#define RVF_FORMAT_VERSION  1
#define RVF_HEADER_SIZE     32
#define RVF_MANIFEST_SIZE   96
#define RVF_HOST_API_V1     1
#define RVF_SIGNATURE_LEN   64
```

### 2.2 能力标志系统

```c
#define RVF_CAP_READ_PHASE     (1 << 0)   // 读取相位数据
#define RVF_CAP_READ_AMPLITUDE (1 << 1)   // 读取幅度数据
#define RVF_CAP_READ_VARIANCE  (1 << 2)   // 读取方差统计
#define RVF_CAP_READ_VITALS    (1 << 3)   // 读取生命体征
#define RVF_CAP_READ_HISTORY   (1 << 4)   // 读取相位历史
#define RVF_CAP_EMIT_EVENTS    (1 << 5)   // 发送自定义事件
#define RVF_CAP_LOG            (1 << 6)   // 日志输出
#define RVF_CAP_ALL            0x7F
```

### 2.3 Header 结构

```c
typedef struct __attribute__((packed)) {
    uint32_t magic;             // RVF_MAGIC
    uint16_t format_version;    // RVF_FORMAT_VERSION
    uint16_t flags;             // RVF_FLAG_*
    uint32_t manifest_len;      // 固定 96
    uint32_t wasm_len;          // WASM 载荷大小
    uint32_t signature_len;     // 0 或 64
    uint32_t test_vectors_len;  // 测试向量大小
    uint32_t total_len;         // 总长度校验
    uint32_t reserved;          // 保留
} rvf_header_t;
```

### 2.4 Manifest 结构

```c
typedef struct __attribute__((packed)) {
    char     module_name[32];       // 模块名称
    uint16_t required_host_api;     // 所需 Host API 版本
    uint32_t capabilities;          // 能力标志
    uint32_t max_frame_us;          // 每帧执行预算
    uint16_t max_events_per_sec;    // 事件速率限制
    uint16_t memory_limit_kb;       // 内存限制
    uint16_t event_schema_version;  // 事件模式版本
    uint8_t  build_hash[32];        // WASM SHA-256
    uint16_t min_subcarriers;       // 最小子载波要求
    uint16_t max_subcarriers;       // 最大子载波要求
    char     author[10];            // 作者信息
    uint8_t  _reserved[2];          // 填充到 96 字节
} rvf_manifest_t;
```

### 2.5 解析结果结构

```c
typedef struct {
    const rvf_header_t   *header;       // 指向输入缓冲区
    const rvf_manifest_t *manifest;     // 指向输入缓冲区
    const uint8_t        *wasm_data;    // WASM 载荷指针
    uint32_t              wasm_len;     // WASM 长度
    const uint8_t        *signature;    // 签名指针（可能 NULL）
    const uint8_t        *test_vectors; // 测试向量指针
    uint32_t              test_vectors_len;
} rvf_parsed_t;
```

## 3. 具体技术实现

### 3.1 打包属性

```c
__attribute__((packed))
```

确保结构体无填充，布局与二进制格式完全一致。

### 3.2 静态断言

```c
_Static_assert(sizeof(rvf_header_t) == RVF_HEADER_SIZE, 
               "RVF header must be 32 bytes");
_Static_assert(sizeof(rvf_manifest_t) == RVF_MANIFEST_SIZE,
               "RVF manifest must be 96 bytes");
```

编译时验证结构体大小。

### 3.3 API 设计

**解析 API**：
```c
esp_err_t rvf_parse(const uint8_t *data, uint32_t data_len, rvf_parsed_t *out);
```
- 零拷贝：所有指针指向输入缓冲区
- 调用方负责缓冲区生命周期

**签名验证 API**：
```c
esp_err_t rvf_verify_signature(const rvf_parsed_t *parsed, 
                               const uint8_t *data,
                               const uint8_t *pubkey);
```
- 需要原始数据缓冲区（用于计算签名）
- 需要 32 字节公钥

**快速检查 API**：
```c
bool rvf_is_rvf(const uint8_t *data, uint32_t data_len);
bool rvf_is_raw_wasm(const uint8_t *data, uint32_t data_len);
```
- 仅检查魔数，不验证完整性
- 用于快速格式识别

## 4. 关键代码路径与文件引用

### 4.1 引用关系

```
rvf_parser.h
    ↑
    ├── rvf_parser.c       # 实现文件
    └── wasm_upload.c      # 使用方
```

### 4.2 内存布局

```
输入缓冲区
├─ [0:31]      rvf_header_t
├─ [32:127]    rvf_manifest_t
├─ [128:N]     WASM payload
├─ [N:N+63]    Signature (optional)
└─ [N+64:M]    Test vectors (optional)

rvf_parsed_t 指向上述区域
```

## 5. 依赖与外部交互

### 5.1 标准库依赖

```c
#include <stdint.h>   // 固定宽度整数
#include <stdbool.h>  // bool 类型
#include "esp_err.h"  // ESP-IDF 错误码
```

### 5.2 与 wasm_upload 集成

```c
// 典型使用流程
uint8_t upload_buf[MAX_UPLOAD_SIZE];
rvf_parsed_t parsed;

if (rvf_is_rvf(upload_buf, upload_len)) {
    esp_err_t err = rvf_parse(upload_buf, upload_len, &parsed);
    if (err == ESP_OK) {
        if (verify_signature) {
            err = rvf_verify_signature(&parsed, upload_buf, pubkey);
        }
        // 使用 parsed.wasm_data 加载模块
    }
}
```

## 6. 风险、边界与改进建议

### 6.1 结构体兼容性风险

| 风险 | 描述 | 缓解 |
|------|------|------|
| 对齐差异 | 不同平台 packed 行为可能不同 | 使用 _Static_assert 验证 |
| 大小端 | 所有字段小端，大端平台需转换 | 文档明确，ESP32 小端 |
| 版本兼容 | 新增字段破坏旧解析器 | 预留字段，版本检查 |

### 6.2 边界条件

- **最小缓冲区**：4 字节（魔数检查）
- **完整解析最小值**：136 字节（32+96+8）
- **模块名**：必须 null 终止
- **WASM 大小**：1-128KB

### 6.3 改进建议

1. **版本协商**：
   ```c
   #define RVF_FORMAT_VERSION_MIN 1
   #define RVF_FORMAT_VERSION_MAX 1
   
   // 支持版本范围而非单一版本
   ```

2. **扩展头支持**：
   ```c
   typedef struct {
       uint32_t ext_header_len;
       uint16_t ext_header_type;
       // 可选扩展数据
   } rvf_ext_header_t;
   ```

3. **压缩支持**：
   ```c
   #define RVF_FLAG_WASM_COMPRESSED (1 << 2)
   // 支持 gzip/zstd 压缩 WASM
   ```

4. **依赖声明**：
   ```c
   typedef struct {
       uint8_t dep_count;
       char deps[4][32];  // 依赖模块名
   } rvf_dependencies_t;
   ```

5. **构建信息**：
   ```c
   typedef struct {
       uint64_t build_timestamp;
       char git_commit[8];  // short hash
   } rvf_build_info_t;
   ```

6. **平台约束**：
   ```c
   typedef struct {
       uint32_t target_platform;  // ESP32, ESP32-S3, etc.
       uint32_t min_idf_version;
   } rvf_platform_req_t;
   ```
