# wasm_runtime.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_runtime.h` 是 **ADR-040 Tier 3** WASM 可编程感知运行时的公共接口头文件。它定义了模块生命周期管理、Host API 接口、数据包格式和配置常量，是连接 WASM 运行时与上层应用（HTTP 上传、边缘处理）的桥梁。

### 1.2 架构位置
```
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ wasm_upload │  │ edge_proc   │  │       main          │ │
│  │   .c/h      │  │   .c/h      │  │       .c            │ │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘ │
└─────────┼────────────────┼────────────────────┼────────────┘
          │                │                    │
          ▼                ▼                    ▼
┌─────────────────────────────────────────────────────────────┐
│                    wasm_runtime.h                           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  - 模块生命周期 API (init/load/start/stop/unload)    │   │
│  │  - 执行时序 API (on_frame/on_timer)                  │   │
│  │  - 数据包格式定义 (wasm_output_pkt_t)                │   │
│  │  - 配置常量 (MAX_MODULES, BUDGET_US, ARENA_SIZE)     │   │
│  └─────────────────────────────────────────────────────┘   │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    wasm_runtime.c                           │
│              (WASM3 解释器封装实现)                          │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 设计目标
- **清晰的模块抽象**: 槽位 (slot) 概念简化多模块管理
- **类型安全**: 使用 packed 结构体确保网络字节序一致
- **可配置性**: 通过 Kconfig 或编译时常量调整参数
- **可观测性**: 详细的模块信息结构体支持监控

---

## 2. 功能点目的

### 2.1 核心常量定义

| 常量 | 值 | 用途 |
|------|-----|------|
| `WASM_MAX_MODULES` | 4 (可配置) | 最大并发模块数 |
| `WASM_MAX_MODULE_SIZE` | 128KB | 单个 WASM 二进制上限 |
| `WASM_STACK_SIZE` | 8KB | WASM 执行栈大小 |
| `WASM_OUTPUT_MAGIC` | 0xC5110004 | 输出包魔数 |
| `WASM_MAX_EVENTS` | 16 | 每包最大事件数 |
| `WASM_FRAME_BUDGET_US` | 10000μs | 每帧执行预算 |
| `WASM_ARENA_SIZE` | 160KB | 每槽位 PSRAM 预分配 |

### 2.2 数据包格式

#### 2.2.1 WASM 事件 (5 字节)
```c
typedef struct __attribute__((packed)) {
    uint8_t event_type;  // 事件类型标识
    float   value;       // 事件值 (IEEE 754)
} wasm_event_t;
```

#### 2.2.2 WASM 输出包 (变长)
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;                    // 0xC5110004
    uint8_t  node_id;                  // ESP32 节点 ID
    uint8_t  module_id;                // 模块槽位索引
    uint16_t event_count;              // 事件数量
    wasm_event_t events[WASM_MAX_EVENTS];  // 事件数组
} wasm_output_pkt_t;
```

**包大小计算**:
- 头部: 8 字节 (magic + node_id + module_id + event_count)
- 事件: 5 字节 × event_count
- 最大包: 8 + 5×16 = 88 字节

### 2.3 模块状态机定义
```c
typedef enum {
    WASM_MODULE_EMPTY = 0,   // 槽位空闲
    WASM_MODULE_LOADED,      // 已加载，未启动
    WASM_MODULE_RUNNING,     // 运行中
    WASM_MODULE_STOPPED,     // 已停止
    WASM_MODULE_ERROR,       // 错误状态
} wasm_module_state_t;
```

### 2.4 模块信息结构
```c
typedef struct {
    uint8_t             id;               // 槽位索引
    wasm_module_state_t state;            // 当前状态
    uint32_t            binary_size;      // WASM 大小
    uint32_t            frame_count;      // 处理帧数
    uint32_t            event_count;      // 事件总数
    uint32_t            error_count;      // 错误次数
    uint32_t            total_us;         // 累计执行时间
    uint32_t            max_us;           // 最大单帧时间
    uint32_t            budget_faults;    // 预算超限次数
    char                module_name[32];  // 模块名称
    uint32_t            capabilities;     // 能力位掩码
    uint32_t            manifest_budget_us; // 清单预算
} wasm_module_info_t;
```

---

## 3. 具体技术实现

### 3.1 可配置常量实现
```c
#ifdef CONFIG_WASM_MAX_MODULES
#define WASM_MAX_MODULES CONFIG_WASM_MAX_MODULES
#else
#define WASM_MAX_MODULES 4
#endif
```

这种设计允许：
1. **Kconfig 配置**: 通过 menuconfig 调整
2. **编译时回退**: 无配置时使用默认值
3. **代码适应性**: 同一套代码适配不同内存配置

### 3.2 Host API 命名空间定义
```c
// 在头文件中以注释形式定义，实际实现在 .c 文件中
// 命名空间: "csi"
//
// csi_get_phase(subcarrier) -> f32
// csi_get_amplitude(subcarrier) -> f32
// ...
```

这种**文档即契约**的方式：
- 明确了 WASM 模块可使用的功能
- 便于开发者编写 Rust/C  WASM 模块
- 版本化后可做兼容性检查

### 3.3 模块生命周期导出函数
```c
// WASM 模块应导出的函数（可选）
// on_init()      — 模块加载时调用一次
// on_frame(n_sc) — 每帧 CSI 处理后调用 (~20Hz)
// on_timer()     — 定时调用 (默认 1Hz)
```

---

## 4. 关键代码路径与文件引用

### 4.1 包含关系
```
wasm_runtime.h
├── <stdint.h>           // 标准整数类型
├── <stdbool.h>          // bool 类型
├── "esp_err.h"          // ESP-IDF 错误码
└── "edge_processing.h"  // edge_vitals_pkt_t 依赖
```

### 4.2 被包含关系
```
main.c ───────────────┐
edge_processing.c ────┤
wasm_upload.c ────────┼──► #include "wasm_runtime.h"
wasm_runtime.c ───────┘
```

### 4.3 与 edge_processing.h 的耦合
```c
#include "edge_processing.h"
```

**耦合点**:
- `edge_vitals_pkt_t` 用于 `wasm_runtime_on_frame()` 参数
- `EDGE_PHASE_HISTORY_LEN` 用于 Host API 实现
- `EDGE_MAX_SUBCARRIERS` 用于数组大小限制

---

## 5. 依赖与外部交互

### 5.1 直接依赖
| 依赖项 | 类型 | 用途 |
|--------|------|------|
| `<stdint.h>` | 标准 C | 固定宽度整数 |
| `<stdbool.h>` | 标准 C | bool 类型 |
| `esp_err.h` | ESP-IDF | 错误码 |
| `edge_processing.h` | 项目内部 | 生命体征数据结构 |

### 5.2 间接依赖（通过 edge_processing.h）
- `esp_err.h`（已直接包含）
- 各种 CSI 处理常量

### 5.3 Kconfig 配置键
```
CONFIG_WASM_ENABLE              // 启用 WASM 支持
CONFIG_WASM_MAX_MODULES         // 最大模块数
CONFIG_WASM_FRAME_BUDGET_US     // 帧预算（微秒）
CONFIG_WASM_TIMER_INTERVAL_MS   // 定时器间隔
```

### 5.4 与 RVF 格式的关系
```
RVF Parser (rvf_parser.h)
├── RVF_CAP_* 常量 ────────┐
│                          ▼
│                   wasm_runtime.h
│                   └── wasm_module_info_t.capabilities
│                          │
└──────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 设计风险

#### 风险 1: 输出包魔数冲突
- **问题**: `WASM_OUTPUT_MAGIC = 0xC5110004`
- **检查**: 与 edge_processing.h 中的魔数对比
  - `EDGE_VITALS_MAGIC = 0xC5110002`
  - `EDGE_FEATURE_MAGIC = 0xC5110003`
  - `EDGE_FUSED_MAGIC = 0xC5110004` ← 冲突！
- **影响**: 接收方可能无法区分 WASM 输出和融合生命体征包
- **建议**: 更改为 `0xC5110006` 或其他未使用值

#### 风险 2: 事件类型无定义
- **问题**: `event_type` (uint8_t) 没有预定义值
- **影响**: 不同模块可能使用冲突的事件类型
- **建议**: 定义标准事件类型枚举

#### 风险 3: 模块名称长度限制
- **问题**: `module_name[32]` 可能不足以容纳长名称
- **影响**: 名称被截断，难以区分模块
- **建议**: 扩展到 64 字节或支持哈希标识

### 6.2 边界条件

| 边界条件 | 当前定义 | 建议 |
|---------|---------|------|
| MAX_MODULES | 4 | 对于复杂场景可能不够 |
| MAX_EVENTS | 16 | 高频事件场景可能溢出 |
| STACK_SIZE | 8KB | 复杂算法可能不足 |
| ARENA_SIZE | 160KB | WASM + 运行时开销，刚好 |

### 6.3 改进建议

#### 建议 1: 标准化事件类型
```c
// 在头文件中定义标准事件类型
typedef enum {
    WASM_EVENT_PRESENCE = 0,      // 存在检测
    WASM_EVENT_MOTION = 1,        // 运动检测
    WASM_EVENT_BREATHING = 2,     // 呼吸事件
    WASM_EVENT_HEARTBEAT = 3,     // 心跳事件
    WASM_EVENT_FALL = 4,          // 跌倒检测
    WASM_EVENT_CUSTOM = 128,      // 自定义事件起始
} wasm_event_type_t;
```

#### 建议 2: 扩展模块信息
```c
typedef struct {
    // ... 现有字段
    
    // 新增字段
    uint32_t min_us;              // 最小执行时间
    uint32_t p95_us;              // P95 延迟
    uint32_t host_api_calls;      // Host API 调用次数
    uint32_t memory_used;         // WASM 内存使用
    uint32_t memory_peak;         // 峰值内存使用
    char version[16];             // 模块版本
    uint64_t compile_timestamp;   // 编译时间戳
} wasm_module_info_t;
```

#### 建议 3: 配置结构体
```c
// 运行时配置（替代编译时常量）
typedef struct {
    uint8_t max_modules;
    uint32_t frame_budget_us;
    uint32_t arena_size;
    uint32_t stack_size;
    uint8_t max_events;
} wasm_runtime_config_t;

// 初始化时传入配置
esp_err_t wasm_runtime_init_ex(const wasm_runtime_config_t *cfg);
```

#### 建议 4: 模块依赖声明
```c
// 支持模块间依赖
typedef struct {
    char name[32];
    uint8_t min_version;
    uint8_t max_version;
} wasm_dependency_t;

// 在 manifest 中声明依赖
#define WASM_MAX_DEPS 4
typedef struct {
    // ... 现有字段
    wasm_dependency_t deps[WASM_MAX_DEPS];
    uint8_t dep_count;
} wasm_manifest_ex_t;
```

#### 建议 5: 安全沙箱配置
```c
// 细粒度沙箱控制
typedef struct {
    bool allow_float;             // 允许浮点运算
    bool allow_memory_grow;       // 允许内存增长
    uint32_t max_memory;          // 最大内存限制
    uint32_t max_table_size;      // 最大表大小
    uint32_t max_branches;        // 最大分支数（防炸弹）
} wasm_sandbox_config_t;
```

#### 建议 6: 版本兼容性检查
```c
// 运行时版本
#define WASM_RUNTIME_VERSION_MAJOR 1
#define WASM_RUNTIME_VERSION_MINOR 0
#define WASM_RUNTIME_VERSION_PATCH 0

// 模块要求的最低运行时版本
typedef struct {
    // ... 现有字段
    uint16_t min_runtime_major;
    uint16_t min_runtime_minor;
} wasm_manifest_ex_t;
```

### 6.4 文档化改进
```c
/**
 * @file wasm_runtime.h
 * @brief ADR-040 Tier 3 — WASM programmable sensing runtime.
 * 
 * ## Quick Start
 * 
 * 1. Compile your Rust/C code to wasm32-unknown-unknown
 * 2. Package as RVF with `rvf-builder`
 * 3. Upload via POST /wasm/upload
 * 4. Module auto-starts and receives on_frame() calls
 * 
 * ## Host API Usage (Rust Example)
 * 
 * ```rust
 * extern "C" {
 *     fn csi_get_phase(sc: i32) -> f32;
 *     fn csi_emit_event(evt: i32, val: f32);
 * }
 * 
 * #[no_mangle]
 * pub extern "C" fn on_frame(n_sc: i32) {
 *     let phase = unsafe { csi_get_phase(0) };
 *     unsafe { csi_emit_event(0, phase); }
 * }
 * ```
 */
```

---

## 7. 相关文档与参考

- `wasm_runtime.c`: 实现文件
- `wasm_upload.h`: HTTP 管理接口
- `edge_processing.h`: CSI 数据提供方
- `rvf_parser.h`: RVF 容器格式
- **ADR-040**: Tier 3 WASM 架构设计
