# rvf_parser.h 深度研究文档

## 场景与职责

`rvf_parser.h` 是 RVF (RuVector Format) 容器解析器的公共接口头文件，定义了 RVF 格式常量、头部和清单结构体、能力标志以及解析函数声明。RVF 是 RuView 项目定义的 WASM 感知模块容器格式，将 WASM 二进制与元数据、签名和测试向量打包。

**核心定位**: RVF 格式规范 + 数据结构定义 + 解析接口契约

## 功能点目的

### 1. RVF 格式常量定义
定义 RVF 容器格式的魔数、版本和大小常量：
- `RVF_MAGIC`: 0x01465652 ("RVF\x01")
- `RVF_FORMAT_VERSION`: 1
- `RVF_HEADER_SIZE`: 32 字节
- `RVF_MANIFEST_SIZE`: 96 字节
- `RVF_SIGNATURE_LEN`: 64 字节 (Ed25519)

### 2. 能力标志系统
定义 WASM 模块可请求的主机 API 能力：
- 读取 CSI 数据（相位、幅度、方差）
- 读取生命体征（心率、呼吸率、存在）
- 读取历史数据
- 发射事件
- 日志输出

### 3. 头部标志定义
- `RVF_FLAG_HAS_SIGNATURE`: 包含签名
- `RVF_FLAG_HAS_TEST_VECTORS`: 包含测试向量

### 4. 数据结构定义
定义打包的结构体用于解析 RVF 容器：
- `rvf_header_t`: 32 字节头部
- `rvf_manifest_t`: 96 字节清单
- `rvf_parsed_t`: 解析结果（指针集合）

### 5. 解析 API 声明
提供完整的解析和验证接口：
- `rvf_parse()`: 解析 RVF 容器
- `rvf_verify_signature()`: 验证 Ed25519 签名
- `rvf_is_rvf()`: 检测 RVF 魔数
- `rvf_is_raw_wasm()`: 检测原始 WASM

## 具体技术实现

### 常量定义

**魔数和版本**:
```c
#define RVF_MAGIC           0x01465652   // "RVF\x01" 小端序
#define RVF_FORMAT_VERSION  1
#define RVF_HEADER_SIZE     32
#define RVF_MANIFEST_SIZE   96
#define RVF_HOST_API_V1     1
#define RVF_SIGNATURE_LEN   64           // Ed25519 签名长度
```

**原始 WASM 魔数**:
```c
#define WASM_BINARY_MAGIC   0x6D736100   // "\0asm" 小端序
```

**能力标志**:
```c
#define RVF_CAP_READ_PHASE     (1 << 0)   // 读取相位
#define RVF_CAP_READ_AMPLITUDE (1 << 1)   // 读取幅度
#define RVF_CAP_READ_VARIANCE  (1 << 2)   // 读取方差
#define RVF_CAP_READ_VITALS    (1 << 3)   // 读取生命体征
#define RVF_CAP_READ_HISTORY   (1 << 4)   // 读取历史数据
#define RVF_CAP_EMIT_EVENTS    (1 << 5)   // 发射事件
#define RVF_CAP_LOG            (1 << 6)   // 日志输出
#define RVF_CAP_ALL            0x7F
```

**头部标志**:
```c
#define RVF_FLAG_HAS_SIGNATURE    (1 << 0)
#define RVF_FLAG_HAS_TEST_VECTORS (1 << 1)
```

### 数据结构

**RVF 头部** (32 字节，packed):
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;             // RVF_MAGIC
    uint16_t format_version;    // RVF_FORMAT_VERSION
    uint16_t flags;             // RVF_FLAG_* 位掩码
    uint32_t manifest_len;      // 固定 RVF_MANIFEST_SIZE
    uint32_t wasm_len;          // WASM 负载大小
    uint32_t signature_len;     // 0 或 RVF_SIGNATURE_LEN
    uint32_t test_vectors_len;  // 0 或测试向量大小
    uint32_t total_len;         // 所有段总和
    uint32_t reserved;          // 必须为 0
} rvf_header_t;

_Static_assert(sizeof(rvf_header_t) == RVF_HEADER_SIZE, 
               "RVF header must be 32 bytes");
```

**RVF 清单** (96 字节，packed):
```c
typedef struct __attribute__((packed)) {
    char     module_name[32];       // 模块名称（null 结尾 ASCII）
    uint16_t required_host_api;     // 所需主机 API 版本
    uint32_t capabilities;          // RVF_CAP_* 位掩码
    uint32_t max_frame_us;          // 每帧预算（微秒，0=默认）
    uint16_t max_events_per_sec;    // 事件速率限制（0=无限制）
    uint16_t memory_limit_kb;       // WASM 堆限制（0=默认）
    uint16_t event_schema_version;  // 事件模式版本
    uint8_t  build_hash[32];        // WASM 负载的 SHA-256
    uint16_t min_subcarriers;       // 最小所需子载波（0=任意）
    uint16_t max_subcarriers;       // 最大预期子载波（0=任意）
    char     author[10];            // 作者（null 填充 ASCII）
    uint8_t  _reserved[2];          // 填充到 96 字节
} rvf_manifest_t;

_Static_assert(sizeof(rvf_manifest_t) == RVF_MANIFEST_SIZE,
               "RVF manifest must be 96 bytes");
```

**解析结果**:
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

### API 接口

**解析函数**:
```c
esp_err_t rvf_parse(const uint8_t *data, uint32_t data_len, rvf_parsed_t *out);
```
- 验证头部、清单、WASM 完整性
- 不验证签名（需单独调用 `rvf_verify_signature`）
- 所有输出指针指向输入缓冲区

**签名验证**:
```c
esp_err_t rvf_verify_signature(const rvf_parsed_t *parsed, 
                                const uint8_t *data,
                                const uint8_t *pubkey);
```
- 验证 Ed25519/SHA-256-HMAC 签名
- `pubkey`: 32 字节公钥
- 签名覆盖 header + manifest + wasm

**魔数检测**:
```c
bool rvf_is_rvf(const uint8_t *data, uint32_t data_len);
bool rvf_is_raw_wasm(const uint8_t *data, uint32_t data_len);
```
- 检查前 4 字节魔数
- 数据长度至少 4 字节

### 头文件保护
```c
#ifndef RVF_PARSER_H
#define RVF_PARSER_H

#include <stdint.h>
#include <stdbool.h>
#include "esp_err.h"

// ... 内容 ...

#endif /* RVF_PARSER_H */
```

## 关键代码路径与文件引用

### 包含的头文件
```c
#include <stdint.h>     // 固定宽度整数
#include <stdbool.h>    // 布尔类型
#include "esp_err.h"    // ESP-IDF 错误码
```

### 被包含关系

**直接包含此头文件的源文件**:
- `rvf_parser.c` - 实现文件
- `wasm_upload.c` - WASM 上传处理
- `wasm_runtime.h` - 可能引用能力标志

### 使用场景

| 常量/类型 | 使用位置 | 用途 |
|-----------|----------|------|
| `RVF_MAGIC` | `rvf_parser.c`, `wasm_upload.c` | 格式检测 |
| `RVF_CAP_*` | `wasm_runtime.c` | 能力检查 |
| `rvf_header_t` | `rvf_parser.c` | 头部解析 |
| `rvf_manifest_t` | `rvf_parser.c`, `wasm_upload.c` | 清单处理 |
| `rvf_parsed_t` | `rvf_parser.c`, `wasm_upload.c` | 解析结果传递 |
| `rvf_parse()` | `wasm_upload.c:101` | 容器解析 |
| `rvf_verify_signature()` | `wasm_upload.c:129` | 签名验证 |

## 依赖与外部交互

### 标准库依赖
- `<stdint.h>` - 整数类型
- `<stdbool.h>` - 布尔类型

### ESP-IDF 依赖
- `esp_err.h` - 错误码类型

### 无项目内依赖
作为基础格式定义头文件，不依赖项目内其他模块。

### 外部工具交互
- RVF 构建工具（生成 RVF 容器）
- 签名工具（生成 Ed25519 签名）

## 风险、边界与改进建议

### 已知风险

1. **Packed 结构体对齐**
   - 风险: `__attribute__((packed))` 可能导致未对齐访问
   - 缓解: ESP32 支持未对齐访问，但性能略降
   - 建议: 使用 `memcpy` 访问字段以确保安全

2. **字节序假设**
   - 风险: RVF 使用小端序，与 ESP32 匹配
   - 注意: 若在其他平台解析需字节序转换

3. **静态断言依赖**
   - 使用 `_Static_assert` (C11) 验证结构体大小
   - 需要支持 C11 的编译器

4. **签名长度固定**
   - `RVF_SIGNATURE_LEN` 固定为 64 字节
   - 不支持其他签名算法（如 ECDSA 的 71-72 字节）

### 边界条件

| 场景 | 处理 |
|------|------|
| module_name 过长 | 截断到 31 字符 + null |
| author 过长 | 截断到 9 字符 + null |
| reserved 非零 | 解析器忽略，但建议设为 0 |
| max_frame_us = 0 | 使用全局默认预算 |
| memory_limit_kb = 0 | 使用全局默认限制 |

### 改进建议

1. **版本兼容性宏**
   ```c
   #define RVF_FORMAT_VERSION_1 1
   #define RVF_FORMAT_VERSION_CURRENT RVF_FORMAT_VERSION_1
   
   // 未来版本
   #define RVF_FORMAT_VERSION_2 2
   ```

2. **扩展标志位**
   ```c
   #define RVF_FLAG_WASM_COMPRESSED (1 << 2)
   #define RVF_FLAG_DEBUG_BUILD     (1 << 3)
   #define RVF_FLAG_RESERVED_MASK   0xFFF0
   ```

3. **清单扩展字段**
   ```c
   typedef struct __attribute__((packed)) {
       // ... 现有字段 ...
       uint32_t created_at;          // Unix 时间戳
       uint32_t expires_at;          // 过期时间（0=永不过期）
       uint8_t  dependencies_hash[32]; // 依赖哈希
   } rvf_manifest_v2_t;
   ```

4. **能力标志扩展**
   ```c
   #define RVF_CAP_NETWORK_ACCESS   (1 << 7)   // 网络访问
   #define RVF_CAP_FILE_SYSTEM      (1 << 8)   // 文件系统访问
   #define RVF_CAP_GPIO_ACCESS      (1 << 9)   // GPIO 控制
   ```

5. **多架构支持**
   ```c
   typedef enum {
       RVF_ARCH_WASM32 = 0,          // wasm32-unknown-unknown
       RVF_ARCH_WASM64 = 1,          // wasm64 (未来)
       RVF_ARCH_RISCV32 = 2,         // RISC-V 32位 (未来)
   } rvf_arch_t;
   
   // 添加到清单
   rvf_arch_t target_arch;
   ```

6. **文档生成支持**
   ```c
   /**
    * @brief RVF 容器头部
    * @schema {
    *   "magic": { "type": "uint32", "value": "0x01465652" },
    *   "format_version": { "type": "uint16", "min": 1, "max": 1 }
    * }
    */
   typedef struct { ... } rvf_header_t;
   ```
