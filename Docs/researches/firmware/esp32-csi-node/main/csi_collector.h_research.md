# csi_collector.h 深度研究文档

## 文件元数据
- **路径**: `firmware/esp32-csi-node/main/csi_collector.h`
- **大小**: 2,655 bytes
- **所属模块**: ESP32 CSI 固件 - CSI 数据采集接口定义
- **关联 ADR**: ADR-018 (二进制帧格式), ADR-029 (多频段感知)

---

## 场景与职责

### 核心职责
`csi_collector.h` 是 CSI 采集模块的公共接口头文件，定义：
1. **ADR-018 帧格式常量**: Magic 数字、头部大小、最大帧大小
2. **信道跳频配置**: 最大信道数、信道表类型
3. **模块接口函数**: 初始化、序列化、跳频控制、NDP 注入

### 设计原则
- **自包含**: 仅需标准 C 类型和 ESP-IDF 错误类型
- **前向兼容**: 预留扩展空间（如更多天线、更大帧）
- **编译时配置**: 通过宏定义关键限制参数

---

## 功能点目的

### 1. ADR-018 帧格式常量
```c
#define CSI_MAGIC        0xC5110001  // 小端序 Magic
#define CSI_HEADER_SIZE  20          // 固定头部大小
#define CSI_MAX_FRAME_SIZE (CSI_HEADER_SIZE + 4 * 256 * 2)  // 2068 字节
```
**目的**: 确保固件与聚合器之间的二进制协议一致性

### 2. 信道跳频限制
```c
#define CSI_HOP_CHANNELS_MAX 6
```
**目的**: 限制内存占用，同时支持 2.4GHz (1/6/11) + 5GHz (36/40/44/48) 的常见组合

### 3. 接口函数声明
| 函数 | 目的 |
|------|------|
| `csi_collector_init()` | 模块初始化，注册 CSI 回调 |
| `csi_serialize_frame()` | 将 CSI 数据序列化为 ADR-018 格式 |
| `csi_collector_set_hop_table()` | 配置跳频信道表 |
| `csi_hop_next_channel()` | 手动触发信道切换 |
| `csi_collector_start_hop_timer()` | 启动自动跳频 |
| `csi_inject_ndp_frame()` | 注入 NDP 帧进行主动感知 |

---

## 具体技术实现

### 关键宏定义解析

#### CSI_MAX_FRAME_SIZE 计算
```c
CSI_MAX_FRAME_SIZE = 20 + 4 * 256 * 2
                   = 20 (header) + 2048 (payload)
                   = 2068 bytes
```
- 4: 最大天线数
- 256: 最大子载波数
- 2: 每子载波 I+Q 字节数

#### CSI_MAGIC 字节序
```c
0xC5110001  // 小端序 (Little Endian)
// 内存布局: [01] [00] [11] [C5]
```

### 接口函数签名详解

#### csi_serialize_frame
```c
size_t csi_serialize_frame(const wifi_csi_info_t *info, 
                           uint8_t *buf, 
                           size_t buf_len);
```
- **info**: ESP-IDF WiFi CSI 结构体，包含 rx_ctrl 和 I/Q 数据
- **buf**: 输出缓冲区，建议大小为 `CSI_MAX_FRAME_SIZE`
- **buf_len**: 缓冲区实际大小，用于边界检查
- **返回**: 实际写入字节数，0 表示错误

#### csi_collector_set_hop_table
```c
void csi_collector_set_hop_table(const uint8_t *channels, 
                                  uint8_t hop_count, 
                                  uint32_t dwell_ms);
```
- **channels**: 信道号数组 (1-14 for 2.4GHz, 36-177 for 5GHz)
- **hop_count**: 信道数量 (1..CSI_HOP_CHANNELS_MAX)
- **dwell_ms**: 每信道驻留时间 (>=10ms)

#### csi_inject_ndp_frame
```c
esp_err_t csi_inject_ndp_frame(void);
```
- **返回**: ESP_OK 成功，其他错误码失败
- **注意**: 当前为 stub 实现，发送的是普通 null-data 帧

---

## 关键代码路径与文件引用

### 包含关系
```
csi_collector.h
├── <stdint.h>      // uint8_t, uint16_t, etc.
├── <stddef.h>      // size_t
├── "esp_err.h"     // esp_err_t
└── "esp_wifi_types.h"  // wifi_csi_info_t
```

### 被包含关系
```
csi_collector.c      // 实现文件
main.c               // 调用初始化函数
```

---

## 依赖与外部交互

### 外部类型依赖
| 类型 | 来源 | 用途 |
|------|------|------|
| `wifi_csi_info_t` | `esp_wifi_types.h` | CSI 回调数据 |
| `esp_err_t` | `esp_err.h` | 错误码返回 |

### 模块交互
```
┌─────────────────┐
│   csi_collector.h  │ (接口定义)
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌─────────┐ ┌─────────┐
│  .c实现  │ │  main.c │ (调用方)
└─────────┘ └─────────┘
```

---

## 风险、边界与改进建议

### 边界条件

| 边界 | 定义 | 处理责任 |
|------|------|----------|
| hop_count = 0 | 无效 | 调用方检查 (实现中处理) |
| hop_count > 6 | 越界 | 实现中截断 |
| dwell_ms < 10 | 太短 | 实现中强制设为 10 |
| buf_len < frame_size | 缓冲区不足 | 序列化函数返回 0 |

### 潜在风险

#### 1. wifi_csi_info_t 依赖
**风险**: 该结构体由 ESP-IDF 定义，不同版本可能有差异
**影响**: 固件升级 ESP-IDF 时可能需要适配
**建议**: 添加版本检查或抽象层

#### 2. 硬编码限制
**风险**: CSI_MAX_SUBCARRIERS 隐含为 256，但无显式定义
**影响**: 代码可读性降低，容易出错
**建议**: 添加显式宏定义
```c
#define CSI_MAX_ANTENNAS 4
#define CSI_MAX_SUBCARRIERS 256
#define CSI_MAX_FRAME_SIZE (CSI_HEADER_SIZE + \
    CSI_MAX_ANTENNAS * CSI_MAX_SUBCARRIERS * 2)
```

### 改进建议

#### 1. 添加版本信息
```c
#define CSI_COLLECTOR_VERSION_MAJOR 1
#define CSI_COLLECTOR_VERSION_MINOR 0
```

#### 2. 扩展帧类型支持
```c
typedef enum {
    CSI_FRAME_TYPE_RAW = 0,
    CSI_FRAME_TYPE_COMPRESSED = 1,
    CSI_FRAME_TYPE_FILTERED = 2,
} csi_frame_type_t;
```

#### 3. 配置结构体
```c
typedef struct {
    uint8_t node_id;
    uint8_t default_channel;
    uint8_t hop_channels[CSI_HOP_CHANNELS_MAX];
    uint8_t hop_count;
    uint32_t dwell_ms;
} csi_collector_config_t;
```
