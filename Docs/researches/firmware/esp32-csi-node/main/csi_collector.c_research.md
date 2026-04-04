# csi_collector.c 深度研究文档

## 文件元数据
- **路径**: `firmware/esp32-csi-node/main/csi_collector.c`
- **大小**: 13,998 bytes
- **所属模块**: ESP32 CSI 固件 - CSI 数据采集与序列化
- **关联 ADR**: ADR-018 (二进制帧格式), ADR-029 (多频段感知), ADR-039 (边缘处理), ADR-057 (编译时检查), ADR-060 (NVS 配置)

---

## 场景与职责

### 核心职责
`csi_collector.c` 是 ESP32 CSI 节点的核心数据采集模块，负责：
1. **WiFi CSI 回调注册**: 向 ESP-IDF WiFi 子系统注册 CSI 数据接收回调
2. **ADR-018 二进制帧序列化**: 将原始 CSI 数据打包为标准化二进制帧格式
3. **UDP 流发送**: 通过 `stream_sender` 将序列化数据发送到聚合器
4. **ADR-029 信道跳频**: 支持多信道扫描以增强感知覆盖
5. **NDP 帧注入**: 提供主动感知能力（sensing-first TX 机制）

### 运行场景
- **单信道模式**: 固定在一个 WiFi 信道采集 CSI（默认兼容模式）
- **跳频模式**: 按配置的时间间隔在多个信道间切换（ADR-029）
- **混杂模式**: 启用 promiscuous mode 以捕获所有帧的 CSI
- **MAC 过滤**: 支持按源 MAC 地址过滤 CSI 帧（ADR-060）

---

## 功能点目的

### 1. CSI 数据采集与回调机制
**目的**: 从 ESP-IDF WiFi 子系统获取原始 CSI 数据

**实现要点**:
- 注册 `wifi_csi_callback` 到 `esp_wifi_set_csi_rx_cb()`
- 启用混杂模式 (`esp_wifi_set_promiscuous(true)`) 确保捕获所有帧
- 设置 CSI 配置启用 LTF 和 HT-LTF (`lltf_en`, `htltf_en`, `stbc_htltf2_en`)

### 2. ADR-018 二进制帧序列化
**目的**: 将 CSI 数据标准化为 20 字节头部 + I/Q 数据的二进制帧

**帧格式**:
```
[0..3]   Magic: 0xC5110001 (LE)
[4]      Node ID (来自 NVS 配置)
[5]      天线数量 (通常为 1)
[6..7]   子载波数量 (LE u16)
[8..11]  频率 MHz (从信道号计算)
[12..15] 序列号 (LE u32)
[16]     RSSI (i8)
[17]     噪声底 (i8)
[18..19] 保留
[20..]   I/Q 数据 (原始字节)
```

### 3. 速率限制与流控
**目的**: 防止 CSI 高频率触发导致 lwIP 缓冲区耗尽 (ENOMEM)

**机制**:
- 最小发送间隔: 20ms (50Hz 上限)
- 使用 `esp_timer_get_time()` 进行微秒级时间戳比较
- 统计跳过帧数 (`s_rate_skip`)

### 4. 信道跳频 (ADR-029)
**目的**: 多频段感知以扩展覆盖范围和减少干扰

**配置**:
- 最大信道数: 6 (`CSI_HOP_CHANNELS_MAX`)
- 默认信道表: {1, 6, 11, 36, 40, 44} (2.4GHz + 5GHz)
- 驻留时间: 可配置，最小 10ms

**实现**:
- `esp_timer` 周期性触发信道切换
- `esp_wifi_set_channel()` 执行实际切换
- 单信道模式兼容 (hop_count=1 时跳过定时器)

### 5. MAC 地址过滤 (ADR-060)
**目的**: 减少无关流量，专注于特定信号源

**机制**:
- 在 CSI 回调中比较 `info->mac` 与 `g_nvs_config.filter_mac`
- 不匹配则直接返回，不处理该帧

---

## 具体技术实现

### 关键数据结构

```c
// 信道跳频状态
static uint8_t  s_hop_channels[CSI_HOP_CHANNELS_MAX];  // 信道表
static uint8_t  s_hop_count;                           // 活跃信道数
static uint32_t s_dwell_ms;                            // 驻留时间
static uint8_t  s_hop_index;                           // 当前索引
static esp_timer_handle_t s_hop_timer;                 // 定时器句柄

// 统计计数器
static uint32_t s_sequence;      // 帧序列号
static uint32_t s_cb_count;      // 回调计数
static uint32_t s_send_ok;       // 成功发送数
static uint32_t s_send_fail;     // 发送失败数
static uint32_t s_rate_skip;     // 速率限制跳过数
```

### 关键流程

#### CSI 回调处理流程
```
wifi_csi_callback()
├── MAC 过滤检查 (ADR-060)
├── 更新统计计数器
├── 序列化帧 (csi_serialize_frame)
│   ├── 计算频率 (信道→MHz 转换)
│   ├── 填充 20 字节头部
│   └── 复制 I/Q 数据
├── 速率限制检查
│   └── (now - last_send) >= 20ms ?
├── 发送 UDP (stream_sender_send)
└── 入队边缘处理 (edge_enqueue_csi)
```

#### 信道跳频流程
```
hop_timer_cb() [每 dwell_ms 触发]
└── csi_hop_next_channel()
    ├── 计算下一信道索引 (循环)
    ├── esp_wifi_set_channel() 切换
    └── 日志记录 (每 200 帧)
```

#### 频率计算算法
```c
if (channel >= 1 && channel <= 13) {
    freq_mhz = 2412 + (channel - 1) * 5;   // 2.4GHz
} else if (channel == 14) {
    freq_mhz = 2484;                        // 日本信道 14
} else if (channel >= 36 && channel <= 177) {
    freq_mhz = 5000 + channel * 5;          // 5GHz
}
```

### 编译时检查 (ADR-057)
```c
#ifndef CONFIG_ESP_WIFI_CSI_ENABLED
#error "CONFIG_ESP_WIFI_CSI_ENABLED must be set in sdkconfig..."
#endif
```
- 防止用户未启用 CSI 支持时编译固件
- 避免运行时出现难以理解的崩溃

---

## 关键代码路径与文件引用

### 内部调用图
```
csi_collector.c
├── csi_collector_init()
│   ├── 读取 NVS 信道配置 (g_nvs_config.csi_channel)
│   ├── 启用混杂模式
│   ├── 配置 CSI 参数
│   └── 注册 CSI 回调
│
├── wifi_csi_callback() [ISR 上下文]
│   ├── csi_serialize_frame()
│   ├── stream_sender_send() → stream_sender.c
│   └── edge_enqueue_csi() → edge_processing.c
│
└── csi_collector_start_hop_timer()
    └── hop_timer_cb() → csi_hop_next_channel()
```

### 依赖文件
| 文件 | 用途 |
|------|------|
| `csi_collector.h` | 头文件，定义常量和接口 |
| `nvs_config.h` | NVS 配置结构体 (`g_nvs_config`) |
| `stream_sender.h` | UDP 发送接口 |
| `edge_processing.h` | 边缘处理入队接口 |
| `sdkconfig.h` | 编译时配置 (CSI 使能检查) |

### 外部 ESP-IDF API
| API | 用途 |
|-----|------|
| `esp_wifi_set_csi_rx_cb()` | 注册 CSI 回调 |
| `esp_wifi_set_csi()` | 启用 CSI 采集 |
| `esp_wifi_set_csi_config()` | 配置 CSI 参数 |
| `esp_wifi_set_promiscuous()` | 启用混杂模式 |
| `esp_wifi_set_channel()` | 信道切换 |
| `esp_timer_create()` / `esp_timer_start_periodic()` | 跳频定时器 |
| `esp_wifi_80211_tx()` | NDP 帧注入 |

---

## 依赖与外部交互

### 上游依赖（调用本模块）
- `main.c`: 调用 `csi_collector_init()` 和 `csi_collector_start_hop_timer()`

### 下游依赖（本模块调用）
| 模块 | 函数 | 说明 |
|------|------|------|
| stream_sender | `stream_sender_send()` | 发送序列化帧 |
| edge_processing | `edge_enqueue_csi()` | 入队原始 I/Q 数据 |

### 全局状态依赖
```c
extern nvs_config_t g_nvs_config;  // ADR-060: MAC 过滤和信道配置
```

### 配置依赖 (sdkconfig)
- `CONFIG_ESP_WIFI_CSI_ENABLED`: CSI 功能使能
- `CONFIG_CSI_WIFI_CHANNEL`: 默认 CSI 信道

---

## 风险、边界与改进建议

### 已知风险

#### 1. 速率限制导致数据丢失
**风险**: 50Hz 的速率限制在密集 CSI 场景下会丢弃大量帧
**影响**: 边缘处理可能无法获得足够数据点
**缓解**: 当前通过 `s_rate_skip` 统计，但无告警机制

#### 2. NDP 注入未完整实现
**风险**: `csi_inject_ndp_frame()` 是 stub 实现，发送的是普通 null-data 帧而非真正 NDP
**影响**: 主动感知效果不如预期
**代码位置**: 第 384-420 行

#### 3. 信道切换时序
**风险**: `esp_wifi_set_channel()` 可能在 CSI 回调执行时切换信道
**影响**: 可能导致帧信道信息不一致
**缓解**: 当前无显式同步机制

#### 4. 静态缓冲区限制
**风险**: `CSI_MAX_FRAME_SIZE` 固定为 20 + 4*256*2 = 2068 字节
**影响**: 如果未来支持更多天线/子载波，需要修改代码

### 边界条件

| 边界 | 处理 |
|------|------|
| 信道号无效 | 频率设为 0 |
| I/Q 长度为 0 | 返回 0，不发送 |
| 缓冲区不足 | 返回 0，记录警告日志 |
| hop_count=1 | 跳过跳频定时器启动 |
| dwell_ms < 10 | 强制设为 10ms |

### 改进建议

#### 1. 动态速率调整
```c
// 建议: 根据网络状况动态调整发送速率
if (s_send_fail > 10) {
    // 增加发送间隔，降低速率
}
```

#### 2. 完整的 NDP 实现
- 实现真正的 NDP (Null Data Packet) 前导码发送
- 考虑使用 `esp_wifi_80211_tx()` 发送自定义前导帧

#### 3. 信道切换同步
```c
// 建议: 使用原子标志或互斥量保护信道状态
static volatile bool s_channel_changing;
```

#### 4. 统计信息导出
- 当前统计仅用于日志，建议通过 MQTT/HTTP 暴露指标
- 便于远程监控丢帧率和发送成功率

#### 5. 自适应跳频
- 根据各信道 CSI 质量动态调整驻留时间
- 避开干扰严重的信道

### 性能特征
- **典型 CSI 回调频率**: 100-500 Hz (混杂模式下)
- **实际发送频率**: 上限 50 Hz
- **帧处理延迟**: < 1ms (序列化 + 发送)
- **跳频开销**: ~5ms 每切换 (含日志)
