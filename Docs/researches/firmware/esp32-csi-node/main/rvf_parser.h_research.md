# rvf_parser.h 研究报告

## 场景与职责

`rvf_parser.h` 是 RVF（RuVector Format）容器格式的公共头文件，定义了：

1. **容器格式规范**：RVF 文件的二进制布局
2. **数据结构定义**：Header、Manifest、解析结果结构体
3. **能力标志系统**：WASM 模块能力声明
4. **版本控制**：格式版本和 Host API 版本
5. **解析接口**：解析和验证函数声明

该头文件是 WASM 可编程感知（ADR-040）的格式契约，定义了主机与 WASM 模块之间的元数据交换标准。

## 功能点目的

### 1. Magic 和版本常量
- **`RVF_MAGIC = 0x01465652`**："RVF\x01" 小端表示
- **`RVF_FORMAT_VERSION = 1`**：当前格式版本
- **`RVF_HEADER_SIZE = 32`**：Header 固定大小
- **`RVF_MANIFEST_SIZE = 96`**：Manifest 固定大小
- **`RVF_HOST_API_V1 = 1`**：当前 Host API 版本

### 2. 能力标志系统
定义 WASM 模块可使用的 Host API：

```c
#define RVF_CAP_READ_PHASE     (1 << 0)  /* csi_get_phase */
#define RVF_CAP_READ_AMPLITUDE (1 << 0)  /* csi_get_amplitude */
#define RVF_CAP_READ_VARIANCE  (1 << 2)  /* csi_get_variance */
#define RVF_CAP_READ_VITALS    (1 << 3)  /* csi_get_bpm_* */
#define RVF_CAP_READ_HISTORY   (1 << 4)  /* csi_get_phase_history */
#define RVF_CAP_EMIT_EVENTS    (1 << 5)  /* csi_emit_event */
#define RVF_CAP_LOG            (1 << 6)  /* csi_log */
#define RVF_CAP_ALL            0x7F
```

### 3. Header 结构 (`rvf_header_t`)
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;             /* RVF_MAGIC */
    uint16_t format_version;    /* RVF_FORMAT_VERSION */
    uint16_t flags;             /* RVF_FLAG_* */
    uint32_t manifest_len;      /* = RVF_MANIFEST_SIZE */
    uint32_t wasm_len;          /* WASM 载荷大小 */
    uint32_t signature_len;     /* 0 or RVF_SIGNATURE_LEN */
    uint32_t test_vectors_len;  /* 测试向量大小 */
    uint32_t total_len;         /* 总文件大小 */
    uint32_t reserved;          /* = 0 */
} rvf_header_t;
```

### 4. Manifest 结构 (`rvf_manifest_t`)
```c
typedef struct __attribute__((packed)) {
    char     module_name[32];       /* 模块名称 */
    uint16_t required_host_api;     /* 要求的 Host API 版本 */
    uint32_t capabilities;          /* RVF_CAP_* 位掩码 */
    uint32_t max_frame_us;          /* 每帧预算（微秒） */
    uint16_t max_events_per_sec;    /* 事件速率限制 */
    uint16_t memory_limit_kb;       /* WASM 内存限制 */
    uint16_t event_schema_version;  /* 事件格式版本 */
    uint8_t  build_hash[32];        /* WASM SHA-256 */
    uint16_t min_subcarriers;       /* 最小子载波数 */
    uint16_t max_subcarriers;       /* 最大子载波数 */
    char     author[10];            /* 作者 */
    uint8_t  _reserved[2];          /* 填充 */
} rvf_manifest_t;
```

### 5. 解析结果结构 (`rvf_parsed_t`)
```c
typedef struct {
    const rvf_header_t   *header;       /* 指向输入缓冲区 */
    const rvf_manifest_t *manifest;     /* 指向输入缓冲区 */
    const uint8_t        *wasm_data;    /* WASM 载荷指针 */
    uint32_t              wasm_len;     /* WASM 载荷长度 */
    const uint8_t        *signature;    /* 签名指针（可能 NULL） */
    const uint8_t        *test_vectors; /* 测试向量指针 */
    uint32_t              test_vectors_len;
} rvf_parsed_t;
```

## 具体技术实现

### 打包属性

```c
_Static_assert(sizeof(rvf_header_t) == RVF_HEADER_SIZE, 
               "RVF header must be 32 bytes");
_Static_assert(sizeof(rvf_manifest_t) == RVF_MANIFEST_SIZE,
               "RVF manifest must be 96 bytes");
```

**设计理由**：
- `__attribute__((packed))` 确保无填充字节
- 静态断言确保编译时大小检查
- 小端字节序（ESP32 原生）

### 字节序处理

RVF 格式采用小端字节序：
- 与 ESP32 架构一致
- 与 WASM 标准一致
- 无需运行时字节序转换

### 指针语义

`rvf_parsed_t` 中的所有指针指向输入缓冲区：
- **零拷贝设计**：避免内存复制
- **生命周期依赖**：输入缓冲区必须保持有效
- **只读访问**：`const` 限定防止修改

## 关键代码路径与文件引用

### 包含关系

```
rvf_parser.h
├── <stdint.h>           /* 固定宽度整数 */
├── <stdbool.h>          /* bool 类型 */
└── esp_err.h            /* ESP 错误码 */
```

### 被包含关系

```
rvf_parser.c ───┐
                ├──→ rvf_parser.h
wasm_upload.c ──┘
```

### 使用模式

**解析 RVF 文件**：
```c
#include "rvf_parser.h"

uint8_t rvf_data[1024];
size_t len = read_rvf_file(rvf_data, sizeof(rvf_data));

rvf_parsed_t parsed;
esp_err_t err = rvf_parse(rvf_data, len, &parsed);

if (err == ESP_OK) {
    printf("Module: %s\n", parsed.manifest->module_name);
    printf("WASM size: %lu bytes\n", parsed.wasm_len);
    
    if (parsed.signature) {
        err = rvf_verify_signature(&parsed, rvf_data, pubkey);
    }
}
```

**检查格式**：
```c
if (rvf_is_rvf(data, len)) {
    /* 是 RVF 格式 */
} else if (rvf_is_raw_wasm(data, len)) {
    /* 是原始 WASM */
}
```

## 依赖与外部交互

### 标准库依赖

| 头文件 | 用途 |
|---|---|
| `<stdint.h>` | `uint32_t`, `uint16_t`, `uint8_t` |
| `<stdbool.h>` | `bool` |

### ESP-IDF 依赖

| 头文件 | 用途 |
|---|---|
| `esp_err.h` | `esp_err_t` 错误码 |

### 模块间契约

**与 wasm_upload.c 的契约**：
- 上传处理程序使用 `rvf_is_rvf()` 检测格式
- 调用 `rvf_parse()` 解析容器
- 调用 `rvf_verify_signature()` 验证签名
- 使用 `parsed.wasm_data` 加载 WASM 模块

**与 wasm_runtime.h 的契约**：
- `RVF_CAP_*` 与 `WASM_CAP_*` 对应
- Manifest 中的 `max_frame_us` 传递给运行时

## 风险、边界与改进建议

### 设计风险

1. **ABI 稳定性**
   - 风险：结构体字段变更导致二进制不兼容
   - 现状：使用 `_Static_assert` 确保大小
   - 建议：添加 `struct_version` 字段

2. **字符串编码**
   - 风险：`module_name` 和 `author` 编码未明确
   - 现状：假设 ASCII
   - 建议：明确指定 UTF-8 或纯 ASCII

3. **字节序依赖**
   - 风险：小端假设在大端平台上失效
   - 现状：ESP32 仅支持小端
   - 建议：添加字节序标记字段

4. **指针生命周期**
   - 风险：`rvf_parsed_t` 指针依赖输入缓冲区
   - 现状：文档未明确说明
   - 建议：添加生命周期注释

### 边界条件

| 边界 | 定义 | 处理 |
|---|---|---|
| module_name 非 null 终止 | 第 32 字节 != '\0' | 解析失败 |
| wasm_len = 0 | 无载荷 | 解析失败 |
| wasm_len > 128KB | 过大 | 解析失败 |
| signature_len != 0 && != 64 | 无效 | 解析失败 |
| required_host_api > V1 | 不兼容 | 解析失败 |

### 改进建议

1. **版本扩展**
   ```c
   typedef struct __attribute__((packed)) {
       uint32_t magic;
       uint16_t format_version;    /* 当前 = 1 */
       uint16_t struct_version;    /* 新增：结构体版本 */
       /* ... */
   } rvf_header_t;
   ```

2. **字节序标记**
   ```c
   #define RVF_FLAG_LITTLE_ENDIAN (1 << 0)
   #define RVF_FLAG_BIG_ENDIAN    (1 << 1)
   
   /* 解析时检查并必要时转换 */
   ```

3. **扩展字段**
   ```c
   typedef struct __attribute__((packed)) {
       /* ... 现有字段 ... */
       uint64_t issue_timestamp;      /* 签发时间 */
       uint64_t expiry_timestamp;     /* 过期时间 */
       uint8_t  signature_algorithm;  /* 签名算法 */
       uint8_t  _reserved_ext[16];    /* 未来扩展 */
   } rvf_manifest_v2_t;
   ```

4. **能力扩展**
   ```c
   #define RVF_CAP_READ_MMWAVE    (1 << 7)  /* mmWave 数据访问 */
   #define RVF_CAP_CONTROL_WIFI   (1 << 8)  /* WiFi 控制 */
   #define RVF_CAP_FILE_SYSTEM    (1 << 9)  /* 文件系统访问 */
   #define RVF_CAP_NETWORK        (1 << 10) /* 网络访问 */
   ```

5. **测试向量支持**
   ```c
   typedef struct {
       uint8_t input[64];
       uint8_t expected_output[64];
       uint32_t test_type;
   } rvf_test_vector_t;
   
   /* 运行时验证测试向量 */
   esp_err_t rvf_run_test_vectors(const rvf_parsed_t *parsed);
   ```

### 文档建议

1. **格式规范文档**：详细的二进制格式规范
2. **工具链集成**：RVF 生成工具的使用说明
3. **安全指南**：签名和验证的最佳实践
4. **示例模块**：完整的 RVF 模块示例
