# rvf_parser.h 深度研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/main/rvf_parser.h`
- **大小**: 5,549 bytes
- **所属模块**: ESP32-S3 CSI Node - RVF 容器解析器接口
- **架构标准**: ADR-040 (WASM 可编程感知)

---

## 1. 场景与职责

### 1.1 核心定位
`rvf_parser.h` 定义了 **RVF (RuVector Format) 容器格式** 的数据结构和解析 API，是 WASM 模块安全分发和验证的基础接口。

### 1.2 设计目标

| 目标 | 实现方式 |
|------|----------|
| **格式标准化** | 明确的二进制布局定义 |
| **版本控制** | format_version 字段 |
| **能力协商** | capabilities 位掩码 |
| **零拷贝** | 解析结果指向原始缓冲区 |
| **可扩展** | flags 和 reserved 字段 |

### 1.3 使用场景

1. **WASM 上传**: `wasm_upload.c` 解析上传的 RVF 容器
2. **安全验证**: 验证签名和构建哈希
3. **能力检查**: 确认模块请求的 API 是否被支持
4. **元数据提取**: 获取模块名称、作者等信息

---

## 2. 功能点目的

### 2.1 Magic 和版本常量

```c
#define RVF_MAGIC           0x01465652  // "RVF\x01" LE
#define RVF_FORMAT_VERSION  1
#define RVF_HEADER_SIZE     32
#define RVF_MANIFEST_SIZE   96
#define RVF_HOST_API_V1     1
#define RVF_SIGNATURE_LEN   64
```

**设计考量**:
- Magic 包含版本信息（0x01 前缀）
- 固定大小便于解析和验证
- 小端序（ESP32 原生字节序）

### 2.2 能力标志

```c
#define RVF_CAP_READ_PHASE     (1 << 0)   // 读取子载波相位
#define RVF_CAP_READ_AMPLITUDE (1 << 1)   // 读取子载波幅度
#define RVF_CAP_READ_VARIANCE  (1 << 2)   // 读取方差统计
#define RVF_CAP_READ_VITALS    (1 << 3)   // 读取生命体征
#define RVF_CAP_READ_HISTORY   (1 << 4)   // 读取相位历史
#define RVF_CAP_EMIT_EVENTS    (1 << 5)   // 发送事件
#define RVF_CAP_LOG            (1 << 6)   // 日志输出
#define RVF_CAP_ALL            0x7F
```

**能力模型**:
- 模块声明需要的能力
- 运行时检查是否支持
- 沙箱根据能力限制 API 访问

### 2.3 Header 结构 (32 bytes)

```c
typedef struct __attribute__((packed)) {
    uint32_t magic;             // 0x01465652
    uint16_t format_version;    // 1
    uint16_t flags;             // RVF_FLAG_*
    uint32_t manifest_len;      // 96 (固定)
    uint32_t wasm_len;          // WASM 载荷大小
    uint32_t signature_len;     // 0 或 64
    uint32_t test_vectors_len;  // 0 或测试向量大小
    uint32_t total_len;         // 所有区域总和
    uint32_t reserved;          // 必须为 0
} rvf_header_t;

_Static_assert(sizeof(rvf_header_t) == RVF_HEADER_SIZE, 
               "RVF header must be 32 bytes");
```

**Flags**:
```c
#define RVF_FLAG_HAS_SIGNATURE    (1 << 0)
#define RVF_FLAG_HAS_TEST_VECTORS (1 << 1)
```

### 2.4 Manifest 结构 (96 bytes)

```c
typedef struct __attribute__((packed)) {
    char     module_name[32];       // 模块名称，null 结尾
    uint16_t required_host_api;     // 要求的 API 版本
    uint32_t capabilities;          // RVF_CAP_* 位掩码
    uint32_t max_frame_us;          // 每帧预算（微秒）
    uint16_t max_events_per_sec;    // 事件率限制
    uint16_t memory_limit_kb;       // WASM 堆限制（KB）
    uint16_t event_schema_version;  // 事件模式版本
    uint8_t  build_hash[32];        // WASM 的 SHA-256
    uint16_t min_subcarriers;       // 最小子载波数
    uint16_t max_subcarriers;       // 最大子载波数
    char     author[10];            // 作者，null 填充
    uint8_t  _reserved[2];          // 填充到 96 字节
} rvf_manifest_t;

_Static_assert(sizeof(rvf_manifest_t) == RVF_MANIFEST_SIZE,
               "RVF manifest must be 96 bytes");
```

### 2.5 解析结果结构

```c
typedef struct {
    const rvf_header_t   *header;       // 指向输入缓冲区
    const rvf_manifest_t *manifest;     // 指向输入缓冲区
    const uint8_t        *wasm_data;    // 指向 WASM 载荷
    uint32_t              wasm_len;     // WASM 长度
    const uint8_t        *signature;    // 指向签名（或 NULL）
    const uint8_t        *test_vectors; // 指向测试向量（或 NULL）
    uint32_t              test_vectors_len;
} rvf_parsed_t;
```

**零拷贝设计**:
- 所有指针指向输入缓冲区
- 无堆内存分配
- 调用者负责缓冲区生命周期

### 2.6 API 设计

#### 解析
```c
esp_err_t rvf_parse(const uint8_t *data, uint32_t data_len, rvf_parsed_t *out);
```
- 验证格式、版本、哈希
- 不验证签名（单独调用）

#### 签名验证
```c
esp_err_t rvf_verify_signature(const rvf_parsed_t *parsed, 
                                const uint8_t *data,
                                const uint8_t *pubkey);
```
- 验证 Ed25519/SHA-256-HMAC 签名
- 需要原始数据和公钥

#### 快速检测
```c
bool rvf_is_rvf(const uint8_t *data, uint32_t data_len);
bool rvf_is_raw_wasm(const uint8_t *data, uint32_t data_len);
```
- 仅检查 Magic，不验证完整性
- 用于快速格式识别

---

## 3. 具体技术实现

### 3.1 头文件结构

```c
#ifndef RVF_PARSER_H
#define RVF_PARSER_H

#include <stdint.h>
#include <stdbool.h>
#include "esp_err.h"

// 常量定义
// 结构定义
// API 声明

#endif /* RVF_PARSER_H */
```

### 3.2 packed 属性

```c
typedef struct __attribute__((packed)) { ... } rvf_header_t;
```

**原因**:
- 确保结构体大小和布局与二进制格式一致
- 避免编译器填充字节
- 支持跨平台解析

### 3.3 静态断言

```c
_Static_assert(sizeof(rvf_header_t) == RVF_HEADER_SIZE, 
               "RVF header must be 32 bytes");
```

**作用**:
- 编译时验证结构体大小
- 防止意外修改导致格式不兼容

---

## 4. 关键代码路径与文件引用

### 4.1 文件引用关系

```
rvf_parser.h
├── 被引用者:
│   ├── rvf_parser.c        (实现)
│   ├── wasm_upload.c       (调用解析)
│   └── wasm_runtime.c      (使用 manifest 元数据)
├── 引用者:
│   ├── <stdint.h>
│   ├── <stdbool.h>
│   └── "esp_err.h"
```

### 4.2 代码行分析

| 行号范围 | 内容 | 说明 |
|----------|------|------|
| 1-15 | 文件头注释 | 格式说明和二进制布局 |
| 17-18 | 头文件保护 | 标准宏保护 |
| 20-22 | 系统头文件 | 最小依赖 |
| 24-33 | Magic 和大小常量 | 格式标识 |
| 35-43 | 能力标志 | API 能力位 |
| 45-48 | Header flags | 标志位定义 |
| 50-62 | Header 结构 | rvf_header_t |
| 64-80 | Manifest 结构 | rvf_manifest_t |
| 82-91 | 解析结果结构 | rvf_parsed_t |
| 93-134 | API 声明 | 解析和验证函数 |

---

## 5. 依赖与外部交互

### 5.1 编译时依赖

| 依赖项 | 用途 | 替代方案 |
|--------|------|----------|
| `stdint.h` | 固定宽度类型 | 定义本地类型 |
| `stdbool.h` | bool 类型 | 使用 int |
| `esp_err.h` | 错误码 | 定义本地枚举 |

### 5.2 运行时依赖

| 模块 | 交互 | 说明 |
|------|------|------|
| `rvf_parser.c` | 实现 | 必须链接 |
| `wasm_upload.c` | 调用解析 | 上传处理 |
| `wasm_runtime.c` | 读取 manifest | 设置模块元数据 |

### 5.3 与 wasm_runtime.h 的交互

```c
// wasm_runtime.h 使用 rvf_manifest_t 中的信息
esp_err_t wasm_runtime_set_manifest(uint8_t module_id, 
                                     const char *module_name,
                                     uint32_t capabilities, 
                                     uint32_t max_frame_us);
```

---

## 6. 风险、边界与改进建议

### 6.1 结构体风险

| 风险 | 等级 | 描述 | 缓解 |
|------|------|------|------|
| 字节序 | 中 | 小端假设在 big-endian 系统失败 | 添加字节序转换 |
| 对齐 | 低 | packed 可能影响性能 | 解析时复制到对齐结构 |
| 大小变化 | 中 | 编译器差异导致大小变化 | _Static_assert 检查 |

### 6.2 边界条件

1. **Module Name**
   ```c
   // 32 字节，必须 null 结尾
   // 实际最大 31 字符
   char module_name[32];
   ```

2. **Author**
   ```c
   // 10 字节，null 填充
   // 实际最大 9 字符
   char author[10];
   ```

3. **WASM 大小**
   ```c
   // uint32_t 最大 4GB
   // 实际限制 128KB（运行时约束）
   uint32_t wasm_len;
   ```

### 6.3 改进建议

#### 中优先级

1. **添加版本 2 预留**
   ```c
   #define RVF_FORMAT_VERSION_2 2
   
   // 版本 2 可能添加:
   // - 压缩标志
   // - 依赖列表
   // - 时间戳
   ```

2. **字节序抽象**
   ```c
   // 读写函数处理字节序
   uint32_t rvf_read_u32_le(const uint8_t *p);
   uint16_t rvf_read_u16_le(const uint8_t *p);
   ```

3. **Manifest 扩展**
   ```c
   // 添加可选扩展区域
   uint32_t extensions_offset;  // 扩展数据偏移
   uint32_t extensions_len;     // 扩展数据长度
   ```

#### 低优先级

4. **JSON 元数据支持**
   ```c
   // 支持嵌入 JSON 元数据
   #define RVF_FLAG_HAS_JSON_METADATA (1 << 2)
   const char *json_metadata;  // 指向 JSON 字符串
   ```

5. **多架构支持**
   ```c
   // 标识目标架构
   uint16_t target_arch;  // wasm32, wasm64, etc.
   ```

### 6.4 文档改进

1. **添加字段单位注释**
   ```c
   uint32_t max_frame_us;      /**< Microseconds per frame */
   uint16_t memory_limit_kb;   /**< Kilobytes of WASM heap */
   ```

2. **添加范围注释**
   ```c
   uint16_t min_subcarriers;   /**< 0 = any, typical range 0-128 */
   uint16_t max_subcarriers;   /**< 0 = any, typical range 0-128 */
   ```

---

## 7. 与 ADR-040 的关联

### 7.1 ADR-040 安全模型

```
┌─────────────────────────────────────────────┐
│  Build Environment (Trusted)                │
│  - Rust/wasm32 compiler                     │
│  - RVF builder tool                         │
│  - Signing key (Ed25519)                    │
└──────────────────┬──────────────────────────┘
                   │ RVF container
                   v
┌─────────────────────────────────────────────┐
│  Device (Untrusted network)                 │
│  - rvf_parser.c (verify signature)          │
│  - wasm_runtime.c (sandboxed execution)     │
│  - NVS stored public key                    │
└─────────────────────────────────────────────┘
```

### 7.2 信任链

| 环节 | 验证 | 失败处理 |
|------|------|----------|
| 格式 | Magic, version | 拒绝加载 |
| 完整性 | SHA-256 build_hash | 拒绝加载 |
| 真实性 | Ed25519/SHA-256-HMAC signature | 拒绝加载 |
| 兼容性 | required_host_api | 拒绝加载 |
| 能力 | capabilities bitmask | 运行时限制 |

### 7.3 格式演进

```
版本 1 (当前):
- 基础 Header + Manifest + WASM + Signature
- 7 个能力标志
- SHA-256-HMAC 签名

版本 2 (未来):
- 压缩支持 (gzip/brotli)
- 依赖管理
- 多签名 (M-of-N)
- 撤销列表支持

版本 3 (远期):
- 加密 WASM (AES-GCM)
- 差分更新
- 链上验证
```
