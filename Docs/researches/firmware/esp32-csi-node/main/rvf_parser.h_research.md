# rvf_parser.h 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/rvf_parser.h`
- **大小**: 5,549 bytes
- **功能**: RVF (RuVector Format) 容器格式定义和解析接口

---

## 一、场景与职责

### 1.1 定位
`rvf_parser.h` 定义 RVF 容器格式的数据结构、常量和解析接口。RVF 是 WASM 可编程感知模块的安全包装格式，用于 ADR-040 实现。

### 1.2 核心职责
1. **格式定义**: RVF 头部、清单结构
2. **常量定义**: 魔数、版本、能力标志
3. **解析接口**: 容器解析和签名验证 API
4. **类型安全**: 编译时结构大小验证

---

## 二、功能点目的

### 2.1 魔数和版本
```c
#define RVF_MAGIC           0x01465652  // "RVF\x01" LE
#define RVF_FORMAT_VERSION  1
#define RVF_HEADER_SIZE     32
#define RVF_MANIFEST_SIZE   96
#define RVF_HOST_API_V1     1
#define RVF_SIGNATURE_LEN   64  // Ed25519
```

**魔数选择**:
- `0x01` + "RVF" 小端表示
- 可识别文本特征
- 版本字节预留扩展

### 2.2 WASM 魔数
```c
#define WASM_BINARY_MAGIC   0x6D736100  // "\0asm" LE
```

**用途**: 检测原始 WASM 二进制（非 RVF 包装）

### 2.3 能力标志系统
```c
#define RVF_CAP_READ_PHASE     (1 << 0)   // 读取相位
#define RVF_CAP_READ_AMPLITUDE (1 << 1)   // 读取幅度
#define RVF_CAP_READ_VARIANCE  (1 << 2)   // 读取方差
#define RVF_CAP_READ_VITALS    (1 << 3)   // 读取生命体征
#define RVF_CAP_READ_HISTORY   (1 << 4)   // 读取历史数据
#define RVF_CAP_EMIT_EVENTS    (1 << 5)   // 发送事件
#define RVF_CAP_LOG            (1 << 6)   // 日志输出
#define RVF_CAP_ALL            0x7F
```

**设计原则**:
- 位掩码支持组合能力
- 从基础数据读取到高级功能递进
- 预留位用于未来扩展

### 2.4 头部标志
```c
#define RVF_FLAG_HAS_SIGNATURE    (1 << 0)   // 包含签名
#define RVF_FLAG_HAS_TEST_VECTORS (1 << 1)   // 包含测试向量
```

### 2.5 头部结构 (32 bytes)
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;             // RVF_MAGIC
    uint16_t format_version;    // RVF_FORMAT_VERSION
    uint16_t flags;             // RVF_FLAG_*
    uint32_t manifest_len;      // RVF_MANIFEST_SIZE
    uint32_t wasm_len;          // WASM 负载大小
    uint32_t signature_len;     // 0 或 RVF_SIGNATURE_LEN
    uint32_t test_vectors_len;  // 测试向量大小
    uint32_t total_len;         // 总大小
    uint32_t reserved;          // 保留，必须为 0
} rvf_header_t;

_Static_assert(sizeof(rvf_header_t) == RVF_HEADER_SIZE, 
               "RVF header must be 32 bytes");
```

**内存布局**:
```
Offset  Size  Field
0       4     magic
4       2     format_version
6       2     flags
8       4     manifest_len
12      4     wasm_len
16      4     signature_len
20      4     test_vectors_len
24      4     total_len
28      4     reserved
Total: 32 bytes
```

### 2.6 清单结构 (96 bytes)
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
    uint8_t  _reserved[2];          // 填充到 96 字节
} rvf_manifest_t;

_Static_assert(sizeof(rvf_manifest_t) == RVF_MANIFEST_SIZE,
               "RVF manifest must be 96 bytes");
```

**内存布局**:
```
Offset  Size  Field
0       32    module_name
32      2     required_host_api
34      4     capabilities
38      4     max_frame_us
42      2     max_events_per_sec
44      2     memory_limit_kb
46      2     event_schema_version
48      32    build_hash
80      2     min_subcarriers
82      2     max_subcarriers
84      10    author
94      2     _reserved
Total: 96 bytes
```

### 2.7 解析结果结构
```c
typedef struct {
    const rvf_header_t   *header;       // 指向输入缓冲区
    const rvf_manifest_t *manifest;     // 指向输入缓冲区
    const uint8_t        *wasm_data;    // WASM 负载指针
    uint32_t              wasm_len;     // WASM 长度
    const uint8_t        *signature;    // 签名指针（或 NULL）
    const uint8_t        *test_vectors; // 测试向量指针（或 NULL）
    uint32_t              test_vectors_len;
} rvf_parsed_t;
```

**设计特点**:
- 零拷贝：指针指向输入缓冲区
- 无堆分配：适合嵌入式环境
- 调用者负责缓冲区生命周期

---

## 三、具体技术实现

### 3.1 头文件保护
```c
#ifndef RVF_PARSER_H
#define RVF_PARSER_H
...
#endif /* RVF_PARSER_H */
```

### 3.2 依赖头文件
```c
#include <stdint.h>     // 固定宽度整数
#include <stdbool.h>    // bool 类型
#include "esp_err.h"    // ESP-IDF 错误码
```

### 3.3 编译时断言
```c
_Static_assert(sizeof(rvf_header_t) == RVF_HEADER_SIZE, ...);
_Static_assert(sizeof(rvf_manifest_t) == RVF_MANIFEST_SIZE, ...);
```

**用途**: 确保结构体打包正确，防止编译器填充破坏二进制兼容性。

---

## 四、关键代码路径与文件引用

### 4.1 文件依赖
```
rvf_parser.h
├── <stdint.h>
├── <stdbool.h>
└── "esp_err.h"
```

### 4.2 被引用关系
```
rvf_parser.h ←──┬── rvf_parser.c      // 实现
                └── wasm_upload.c     // 使用解析器
                └── wasm_runtime.c    // 使用清单数据
```

### 4.3 API 调用流程
```
wasm_upload.c
├── rvf_is_rvf(data, len)      // 快速检测
├── rvf_is_raw_wasm(data, len) // 原始 WASM 检测
├── rvf_parse(data, len, &parsed)  // 解析容器
└── rvf_verify_signature(&parsed, data, pubkey)  // 验证签名
```

---

## 五、依赖与外部交互

### 5.1 编译时依赖
| 头文件 | 用途 |
|--------|------|
| `<stdint.h>` | 固定宽度整数类型 |
| `<stdbool.h>` | `bool` 类型 |
| `"esp_err.h"` | `esp_err_t` 错误码 |

### 5.2 运行时依赖
| 模块 | 交互方式 |
|------|----------|
| `rvf_parser.c` | 实现声明的函数 |
| `wasm_upload.c` | 调用解析和验证 |
| `wasm_runtime.c` | 使用解析结果 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### R1: 字节序依赖
**问题**: 所有多字节字段为小端  
**影响**: 大端系统解析错误  
**缓解**: ESP32 是小端，当前无问题  
**建议**: 添加字节序转换宏

#### R2: 结构体对齐
**问题**: `__attribute__((packed))` 可能降低访问性能  
**影响**: 极小，头部/清单只访问一次  
**现状**: 可接受

#### R3: 字符串终止
**问题**: `module_name[31]` 必须为 '\0'  
**影响**: 未终止导致越界读取  
**缓解**: 解析器验证（rvf_parser.c 行 121-124）

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| wasm_len = 0 | 无效，拒绝 |
| wasm_len > 128KB | 无效，拒绝 |
| signature_len = 0 | 有效，无签名 |
| test_vectors_len = 0 | 有效，无测试向量 |
| total_len 不匹配 | 无效，拒绝 |

### 6.3 改进建议

#### I1: 字节序抽象
```c
// 建议添加
#if __BYTE_ORDER__ == __ORDER_LITTLE_ENDIAN__
#define rvf_le32(x) (x)
#define rvf_le16(x) (x)
#else
#define rvf_le32(x) __builtin_bswap32(x)
#define rvf_le16(x) __builtin_bswap16(x)
#endif
```

#### I2: 清单扩展字段
```c
// 建议添加版本 2 字段
typedef struct {
    // ... 现有字段
    uint32_t created_at;        // 创建时间戳
    uint32_t expires_at;        // 过期时间戳
    uint8_t  min_host_version;  // 最小主机版本
} rvf_manifest_v2_t;
```

#### I3: 能力查询 API
```c
// 建议添加
bool rvf_has_capability(const rvf_manifest_t *m, uint32_t cap);
const char* rvf_capability_name(uint32_t cap);
```

#### I4: 清单序列化
```c
// 建议添加（用于构建工具）
esp_err_t rvf_serialize_header(const rvf_header_t *h, uint8_t *buf);
esp_err_t rvf_serialize_manifest(const rvf_manifest_t *m, uint8_t *buf);
```

#### I5: 调试输出
```c
// 建议添加
void rvf_print_header(const rvf_header_t *h);
void rvf_print_manifest(const rvf_manifest_t *m);
```

---

## 七、设计模式

### 7.1 零拷贝解析
`rvf_parsed_t` 使用指针而非复制数据：
- 减少内存使用
- 提高解析速度
- 要求输入缓冲区在访问期间保持有效

### 7.2 编译时验证
使用 `_Static_assert` 确保结构体大小：
- 捕获编译器填充问题
- 确保二进制兼容性
- 零运行时开销

### 7.3 能力位掩码
使用位标志表示能力：
- 紧凑表示
- 高效测试
- 易于扩展

---

## 八、RVF 格式演进

| 版本 | 特性 | 状态 |
|------|------|------|
| 0 | 原型 | 废弃 |
| 1 | 当前标准 | 稳定 |
| 2 | 计划：时间戳、过期、扩展字段 | 设计中 |

---

## 九、与相关标准对比

| 特性 | RVF | WASM 标准 | ELF |
|------|-----|-----------|-----|
| 魔数 | 0x01465652 | 0x0061736D | 0x7F454C46 |
| 清单 | ✓ | ✗ | 有限 |
| 签名 | ✓ | ✗ | ✗ |
| 能力声明 | ✓ | 导入/导出 | ✗ |
| 测试向量 | ✓ | ✗ | ✗ |
| 设计目标 | 嵌入式安全 | 通用执行 | 通用执行 |
