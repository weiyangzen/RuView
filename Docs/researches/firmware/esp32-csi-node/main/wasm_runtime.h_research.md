# wasm_runtime.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_runtime.h` 是 ADR-040 Tier 3 可编程感知架构的公共接口头文件。它定义了 WASM 运行时的配置常量、数据结构和 API，使其他模块能够加载、管理和执行 WebAssembly 模块。

### 1.2 架构角色
```
┌─────────────────────────────────────────────────────────────────┐
│                      Tier 3: WASM 可编程感知                      │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                 wasm_runtime.h                            │  │
│  │  - 配置常量 (最大模块数、栈大小、预算等)                     │  │
│  │  - 数据结构 (事件、输出包、模块信息)                         │  │
│  │  - 状态枚举 (EMPTY, LOADED, RUNNING, STOPPED, ERROR)        │  │
│  │  - API 声明 (load/start/stop/unload/on_frame/on_timer)      │  │
│  └───────────────────────────────────────────────────────────┘  │
│                      ▲                    ▲                      │
│          ┌───────────┴──────────┐ ┌───────┴────────┐             │
│          ▼                      ▼ ▼                ▼             │
│  ┌───────────────┐      ┌──────────────┐   ┌──────────────┐     │
│  │ wasm_runtime.c│      │wasm_upload.c │   │edge_processing│     │
│  │   (实现)      │      │  (HTTP API)  │   │  (调用 on_frame)│    │
│  └───────────────┘      └──────────────┘   └──────────────┘     │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责
1. **配置抽象**: 提供可配置的编译时参数
2. **数据契约**: 定义 WASM 模块与宿主之间的数据交换格式
3. **生命周期管理**: 声明模块管理 API
4. **协议规范**: 定义输出包格式 (magic number, 事件结构)

---

## 2. 功能点目的

### 2.1 配置常量
| 常量 | 默认值 | 说明 |
|------|--------|------|
| `WASM_MAX_MODULES` | 4 | 最大并发模块数 (可配置) |
| `WASM_MAX_MODULE_SIZE` | 128 KB | 单个 WASM 二进制大小上限 |
| `WASM_STACK_SIZE` | 8 KB | WASM 执行栈大小 |
| `WASM_OUTPUT_MAGIC` | 0xC5110004 | 输出包魔数 |
| `WASM_MAX_EVENTS` | 16 | 每包最大事件数 |
| `WASM_FRAME_BUDGET_US` | 10000 | 每帧执行预算 (10ms) |
| `WASM_ARENA_SIZE` | 160 KB | 每模块 PSRAM 预分配 |

### 2.2 核心数据结构

#### WASM 事件 (5 字节)
```c
typedef struct __attribute__((packed)) {
    uint8_t event_type;   // 事件类型标识
    float   value;        // 事件值 (32位浮点)
} wasm_event_t;
```

#### WASM 输出包 (变长)
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;                    // 0xC5110004
    uint8_t  node_id;                  // ESP32 节点 ID
    uint8_t  module_id;                // 模块槽位索引
    uint16_t event_count;              // 事件数量
    wasm_event_t events[WASM_MAX_EVENTS];  // 事件数组
} wasm_output_pkt_t;
```

#### 模块状态枚举
```c
typedef enum {
    WASM_MODULE_EMPTY = 0,   // 槽位空闲
    WASM_MODULE_LOADED,      // 已加载，未启动
    WASM_MODULE_RUNNING,     // 运行中
    WASM_MODULE_STOPPED,     // 已停止
    WASM_MODULE_ERROR,       // 错误状态
} wasm_module_state_t;
```

#### 模块信息 (用于查询)
```c
typedef struct {
    uint8_t             id;                // 槽位索引
    wasm_module_state_t state;             // 当前状态
    uint32_t            binary_size;       // 二进制大小
    uint32_t            frame_count;       // 处理帧数
    uint32_t            event_count;       // 事件总数
    uint32_t            error_count;       // 错误计数
    uint32_t            total_us;          // 累计执行时间
    uint32_t            max_us;            // 最大单帧时间
    uint32_t            budget_faults;     // 预算超限次数
    char                module_name[32];   // 模块名称
    uint32_t            capabilities;      // 能力标志
    uint32_t            manifest_budget_us;// 自定义预算
} wasm_module_info_t;
```

### 2.3 API 概览
| 函数 | 用途 |
|------|------|
| `wasm_runtime_init()` | 初始化运行时环境 |
| `wasm_runtime_load()` | 加载 WASM 二进制到槽位 |
| `wasm_runtime_start()` | 启动模块 (调用 on_init) |
| `wasm_runtime_stop()` | 停止模块 |
| `wasm_runtime_unload()` | 卸载模块并释放资源 |
| `wasm_runtime_on_frame()` | 帧处理回调 (从 DSP 调用) |
| `wasm_runtime_on_timer()` | 定时器回调 |
| `wasm_runtime_get_info()` | 获取模块信息 |
| `wasm_runtime_set_manifest()` | 应用 RVF 清单元数据 |

---

## 3. 具体技术实现

### 3.1 配置可覆盖机制
```c
#ifdef CONFIG_WASM_MAX_MODULES
#define WASM_MAX_MODULES CONFIG_WASM_MAX_MODULES
#else
#define WASM_MAX_MODULES 4
#endif
```
- 优先使用 sdkconfig 中的配置
- 提供合理的默认值

### 3.2 打包属性
```c
typedef struct __attribute__((packed)) { ... } wasm_event_t;
```
- 确保结构体按字节紧凑排列
- 保证网络传输格式一致性

### 3.3 静态断言验证
```c
_Static_assert(sizeof(edge_vitals_pkt_t) == 32, "vitals packet must be 32 bytes");
```
- 编译时验证结构体大小
- 防止对齐问题导致协议不匹配

### 3.4 模块生命周期函数约定
WASM 模块应导出以下函数（可选）：
```wat
(func $on_init (export "on_init"))                    ;; 初始化
(func $on_frame (export "on_frame") (param i32))      ;; 帧处理，参数为 n_sc
(func $on_timer (export "on_timer"))                  ;; 定时器回调
```

---

## 4. 关键代码路径与文件引用

### 4.1 包含关系
```
wasm_runtime.h
├── <stdint.h>
├── <stdbool.h>
├── "esp_err.h"
└── "edge_processing.h"     // 依赖 edge_vitals_pkt_t
    └── [定义生命体征结构]

[被以下文件包含]
├── wasm_runtime.c          // 实现
├── wasm_upload.c           // HTTP 管理接口
└── edge_processing.c       // 调用 on_frame
```

### 4.2 与 RVF 解析器的关联
```c
// rvf_parser.h 定义的能力标志
#define RVF_CAP_READ_PHASE     (1 << 0)
#define RVF_CAP_READ_AMPLITUDE (1 << 1)
// ...

// wasm_runtime.h 使用这些标志进行能力检查
```

### 4.3 输出包流向
```
WASM 模块
    │ csi_emit_event(type, value)
    ▼
wasm_runtime.c (收集到 slot->events[])
    │
    ▼
send_wasm_output() (死区过滤)
    │
    ▼
stream_sender_send() (UDP 发送)
    │
    ▼
聚合器 (解析 0xC5110004 魔数)
```

---

## 5. 依赖与外部交互

### 5.1 标准库依赖
| 头文件 | 用途 |
|--------|------|
| `<stdint.h>` | 固定宽度整数类型 |
| `<stdbool.h>` | bool 类型 |

### 5.2 ESP-IDF 依赖
| 头文件 | 用途 |
|--------|------|
| `"esp_err.h"` | `esp_err_t` 错误码 |
| `"edge_processing.h"` | `edge_vitals_pkt_t` 结构 |

### 5.3 协议依赖
| 协议/格式 | 用途 |
|----------|------|
| RVF 清单 | 能力标志定义 (来自 rvf_parser.h) |
| ADR-018 | 输出包魔数 0xC5110004 |

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

#### 风险 1: 结构体对齐差异
- **问题**: `__attribute__((packed))` 是 GCC 扩展
- **影响**: 其他编译器可能不支持
- **缓解**: ESP-IDF 使用 GCC，但限制了可移植性

#### 风险 2: 魔数冲突
- **问题**: `0xC5110004` 与其他 ADR 魔数接近
- **影响**: 解析器可能误判包类型
- **当前魔数分配**:
  - `0xC5110002`: Vitals 包
  - `0xC5110003`: Feature 向量包
  - `0xC5110004`: WASM 输出包 / Fused vitals 包

#### 风险 3: 固定事件数量限制
```c
#define WASM_MAX_EVENTS 16
wasm_event_t events[WASM_MAX_EVENTS];
```
- **问题**: 编译时固定，无法动态调整
- **影响**: 高事件率模块可能丢失事件

#### 风险 4: 浮点精度
```c
float value;  // 32位单精度
```
- **问题**: 某些应用可能需要双精度
- **影响**: 精度损失

### 6.2 边界条件

| 场景 | 当前行为 | 评估 |
|------|---------|------|
| module_id >= WASM_MAX_MODULES | 返回 ESP_ERR_INVALID_ARG | 正确 |
| 重复调用 start | 返回 ESP_ERR_INVALID_STATE | 正确 |
| 未加载调用 start | 返回 ESP_ERR_INVALID_STATE | 正确 |
| info 数组过小 | 未定义行为 | 应添加大小参数 |
| manifest_budget_us = 0 | 使用全局默认值 | 合理 |

### 6.3 改进建议

#### 建议 1: 版本化输出格式
```c
#define WASM_OUTPUT_MAGIC_V1 0xC5110004
#define WASM_OUTPUT_MAGIC_V2 0xC5110005  // 支持更多事件类型

uint32_t wasm_runtime_get_output_magic(void);
```

#### 建议 2: 动态事件缓冲
```c
// 运行时配置事件缓冲大小
esp_err_t wasm_runtime_set_event_buffer(uint8_t module_id, uint8_t max_events);
```

#### 建议 3: 扩展模块信息
```c
typedef struct {
    // ... 现有字段
    uint32_t wasm_memory_size;     // WASM 内存大小
    uint32_t wasm_table_size;      // 函数表大小
    uint32_t host_api_version;     // Host API 版本
    char     wasm_version[16];     // WASM 规范版本
} wasm_module_info_v2_t;
```

#### 建议 4: 批量状态查询
```c
// 一次性查询所有模块状态
esp_err_t wasm_runtime_get_all_info(wasm_module_info_t *info, 
                                     uint8_t *count,
                                     uint8_t max_count);
```

#### 建议 5: 配置接口
```c
// 运行时修改配置
esp_err_t wasm_runtime_set_budget(uint8_t module_id, uint32_t budget_us);
esp_err_t wasm_runtime_set_capabilities(uint8_t module_id, uint32_t caps);
```

#### 建议 6: 事件类型注册
```c
// 注册人类可读的事件类型名称
typedef struct {
    uint8_t event_type;
    const char *name;
    const char *unit;  // 单位，如 "dBm", "BPM"
} wasm_event_schema_t;

esp_err_t wasm_runtime_register_event_schema(uint8_t module_id,
                                              const wasm_event_schema_t *schema,
                                              uint8_t count);
```

### 6.4 文档改进
1. **WASM 模块开发指南**: 如何编写兼容的 Rust/C 模块
2. **Host API 参考**: 每个函数的详细语义和边界
3. **性能调优**: 预算设置建议和优化技巧
4. **调试指南**: 如何诊断 WASM 模块问题
5. **安全最佳实践**: 能力最小化原则
