# firmware/esp32-csi-node/test/fuzz_nvs_config.c 研究文档

## 场景与职责

本文件是 libFuzzer 模糊测试目标，专门测试 NVS（Non-Volatile Storage）配置验证逻辑。由于 ESP-IDF 的 NVS API 难以在主机上完全模拟，该 fuzzer 采用**验证逻辑提取**策略：从 `nvs_config.c` 中提取所有验证范围和边界检查，用随机输入进行测试。

**核心职责：**
- 验证所有 NVS 配置字段的边界检查逻辑
- 测试数值范围验证（hop_count、channel、thresholds 等）
- 验证字符串长度限制（SSID、密码、IP）
- 测试阈值转换和定点数处理
- 确保配置结构体的一致性约束

**设计约束：**
- 不直接调用 `nvs_config_load()`（依赖 ESP-IDF NVS API）
- 重现所有验证函数的逻辑
- 测试 `nvs_config_t` 结构体的填充和一致性

## 功能点目的

### 1. 验证函数矩阵

| 函数 | 验证字段 | 有效范围 | 无效返回值 |
|------|----------|----------|------------|
| `validate_hop_count()` | `channel_hop_count` | 1..NVS_CFG_HOP_MAX (6) | 0 |
| `validate_dwell_ms()` | `dwell_ms` | >= 10 ms | 0 |
| `validate_tdm_node_count()` | `tdm_node_count` | >= 1 | 0 |
| `validate_edge_tier()` | `edge_tier` | 0..2 | 0xFF |
| `validate_vital_window()` | `vital_window` | 32..256 | 0 |
| `validate_vital_interval()` | `vital_interval_ms` | >= 100 ms | 0 |
| `validate_top_k()` | `top_k_count` | 1..32 | 0 |
| `validate_power_duty()` | `power_duty` | 10..100 % | 0 |
| `validate_wasm_max()` | `wasm_max_modules` | 1..8 | 0 |
| `validate_csi_channel()` | `csi_channel` | 1-14 或 36-177 | 0 |
| `validate_tdm_slot()` | `tdm_slot_index` | < `tdm_node_count` | 0 |

### 2. 输入布局（32 字节最小）

```
[0]     hop_count       // 信道跳变计数
[1-4]   dwell_ms        // LE u32，驻留时间
[5]     tdm_slot        // TDM 时隙索引
[6]     tdm_nodes       // TDM 节点总数
[7]     edge_tier       // 边缘处理层级
[8-9]   vital_win       // LE u16，生命体征窗口
[10-11] vital_int       // LE u16，生命体征间隔
[12]    top_k           // Top-K 子载波数
[13]    power_duty      // 电源占空比
[14]    wasm_max        // 最大 WASM 模块数
[15]    csi_channel     // CSI 信道
[16-17] pres_thresh     // LE u16，存在阈值（原始值 * 1000）
[18-19] fall_thresh     // LE u16，跌倒阈值（原始值 * 1000）
[20]    node_id         // 节点 ID
[21-22] target_port     // LE u16，目标端口
[23]    wasm_verify     // WASM 验证标志
[24+]   剩余数据用于字符串测试和 MAC 地址
```

### 3. 字符串边界测试

```c
static void test_string_bounds(const uint8_t *data, size_t len)
{
    char ssid[NVS_CFG_SSID_MAX];      // 33
    char password[NVS_CFG_PASS_MAX];  // 65
    char ip[NVS_CFG_IP_MAX];          // 16

    // 模拟 strncpy 行为，确保 null 终止
    size_t ssid_len = (len > NVS_CFG_SSID_MAX - 1) ? NVS_CFG_SSID_MAX - 1 : len;
    memcpy(ssid, data, ssid_len);
    ssid[ssid_len] = '\0';
    // ... 密码和 IP 类似
}
```

**目的：** 验证字符串字段不会发生缓冲区溢出，且始终正确 null 终止。

### 4. 阈值转换测试

```c
static void test_thresh_conversion(uint16_t pres_raw, uint16_t fall_raw)
{
    float pres = (float)pres_raw / 1000.0f;
    float fall = (float)fall_raw / 1000.0f;

    // NaN 检查
    if (pres != pres) __builtin_trap();
    if (fall != fall) __builtin_trap();

    // 范围检查：u16/1000 最大约 65.536
    if (pres < 0.0f || pres > 65.536f) __builtin_trap();
    if (fall < 0.0f || fall > 65.536f) __builtin_trap();
}
```

**目的：** 验证定点数到浮点数的转换不会产生 NaN 或 Inf，且结果在合理范围内。

### 5. 结构体一致性验证

```c
// 最终一致性检查
if (cfg.channel_hop_count > NVS_CFG_HOP_MAX) __builtin_trap();
if (cfg.tdm_slot_index >= cfg.tdm_node_count) __builtin_trap();
if (cfg.edge_tier > 2) __builtin_trap();
if (cfg.wasm_max_modules > 8 || cfg.wasm_max_modules < 1) __builtin_trap();
if (cfg.top_k_count > 32 || cfg.top_k_count < 1) __builtin_trap();
if (cfg.power_duty > 100 || cfg.power_duty < 10) __builtin_trap();
```

**目的：** 确保经过验证和默认值填充后的配置结构体满足所有不变量。

## 具体技术实现

### 核心函数流程

```
LLVMFuzzerTestOneInput(data, size)
├── 检查最小长度 (size < 32)
├── 解析所有配置字段（按字节偏移）
├── 运行所有验证函数
│   ├── validate_hop_count()
│   ├── validate_dwell_ms()
│   ├── validate_tdm_node_count()
│   ├── validate_edge_tier()
│   ├── validate_vital_window()
│   ├── validate_vital_interval()
│   ├── validate_top_k()
│   ├── validate_power_duty()
│   ├── validate_wasm_max()
│   └── validate_csi_channel()
├── 验证 TDM 时隙约束
│   └── validate_tdm_slot(tdm_slot, valid_nodes)
├── 测试阈值转换
│   └── test_thresh_conversion(pres_thresh, fall_thresh)
├── 测试字符串边界（如果 size > 24）
│   └── test_string_bounds(data + 24, size - 24)
├── 构建完整的 nvs_config_t 结构体
│   ├── 应用验证结果和默认值
│   ├── 填充信道列表
│   ├── 设置 MAC 过滤器（如果 size >= 32）
│   └── 应用 TDM 约束（slot < node_count）
└── 最终一致性验证
```

### 默认值策略

| 字段 | 验证失败时的默认值 | 说明 |
|------|-------------------|------|
| `channel_hop_count` | 1 | 单信道模式 |
| `dwell_ms` | 50 | 50ms 驻留 |
| `tdm_node_count` | 1 | 单节点 TDM |
| `tdm_slot_index` | 0 | 重置为 0 |
| `edge_tier` | 2 | 完整处理 |
| `vital_window` | 256 | 最大窗口 |
| `vital_interval_ms` | 1000 | 1秒间隔 |
| `top_k_count` | 8 | 8 个子载波 |
| `power_duty` | 100 | 100% 占空比 |
| `wasm_max_modules` | 4 | 4 个模块 |
| `csi_channel` | 0 | 自动检测 |

### MAC 地址过滤器测试

```c
if (size >= 32) {
    memcpy(cfg.filter_mac, data + 24, 6);
    cfg.filter_mac_set = (data[30] & 0x01) ? 1 : 0;
}
```

**设计：** 使用输入数据的第 24-29 字节作为 MAC 地址，第 30 字节的最低位作为启用标志。

## 关键代码路径与文件引用

### 与生产代码的对应关系

```
fuzz_nvs_config.c                    nvs_config.c
─────────────────                    ────────────
validate_hop_count()      <──────>   行 150-158: hop_count 验证
validate_dwell_ms()       <──────>   行 172-180: dwell_ms 验证
validate_tdm_node_count() <──────>   行 190-198: tdm_nodes 验证
validate_edge_tier()      <──────>   行 201-207: edge_tier 验证
validate_vital_window()   <──────>   行 223-229: vital_win 验证
validate_vital_interval() <──────>   行 231-237: vital_int 验证
validate_top_k()          <──────>   行 239-245: subk_count 验证
validate_power_duty()     <──────>   行 247-253: power_duty 验证
validate_wasm_max()       <──────>   行 256-262: wasm_max 验证
validate_csi_channel()    <──────>   行 285-294: csi_channel 验证
validate_tdm_slot()       <──────>   行 325-330: tdm_slot 约束
```

### 文件依赖

```
fuzz_nvs_config.c
├── "esp_stubs.h"          // stubs/esp_stubs.h
└── "nvs_config.h"         // ../main/nvs_config.h
    ├── NVS_CFG_SSID_MAX     // 33
    ├── NVS_CFG_PASS_MAX     // 65
    ├── NVS_CFG_IP_MAX       // 16
    ├── NVS_CFG_HOP_MAX      // 6
    └── nvs_config_t 结构体定义

生产代码引用：
../main/nvs_config.c         // 验证逻辑来源（行 19-333）
```

### 关键代码行号

| 文件 | 行号 | 内容 |
|------|------|------|
| `fuzz_nvs_config.c` | 25-33 | `validate_hop_count()` |
| `fuzz_nvs_config.c` | 35-43 | `validate_dwell_ms()` |
| `fuzz_nvs_config.c` | 45-52 | `validate_tdm_node_count()` |
| `fuzz_nvs_config.c` | 54-61 | `validate_edge_tier()` |
| `fuzz_nvs_config.c` | 63-70 | `validate_vital_window()` |
| `fuzz_nvs_config.c` | 72-79 | `validate_vital_interval()` |
| `fuzz_nvs_config.c` | 81-88 | `validate_top_k()` |
| `fuzz_nvs_config.c` | 90-97 | `validate_power_duty()` |
| `fuzz_nvs_config.c` | 99-106 | `validate_wasm_max()` |
| `fuzz_nvs_config.c` | 108-115 | `validate_csi_channel()` |
| `fuzz_nvs_config.c` | 117-124 | `validate_tdm_slot()` |
| `fuzz_nvs_config.c` | 126-152 | `test_string_bounds()` |
| `fuzz_nvs_config.c` | 154-170 | `test_thresh_conversion()` |
| `fuzz_nvs_config.c` | 172-286 | `LLVMFuzzerTestOneInput()` |
| `fuzz_nvs_config.c` | 277-284 | 最终一致性检查 |
| `nvs_config.h` | 16-22 | 字符串长度常量 |
| `nvs_config.h` | 24-65 | `nvs_config_t` 结构体 |
| `nvs_config.c` | 148-158 | `hop_count` 加载和验证 |
| `nvs_config.c` | 285-294 | `csi_channel` 验证 |

## 依赖与外部交互

### 头文件依赖

| 头文件 | 提供内容 | 用途 |
|--------|----------|------|
| `esp_stubs.h` | 基本类型定义 | `uint8_t`, `uint16_t` 等 |
| `nvs_config.h` | 配置常量和结构体 | `NVS_CFG_*`, `nvs_config_t` |

### 全局状态

无全局状态，所有操作都在 `LLVMFuzzerTestOneInput` 的栈上完成：
```c
nvs_config_t cfg;
memset(&cfg, 0, sizeof(cfg));
```

每个 fuzz 迭代都是独立的，没有跨调用的状态依赖。

## 风险、边界与改进建议

### 已知风险

1. **验证逻辑不同步风险（关键）**
   - `fuzz_nvs_config.c` 中的验证函数是手动从 `nvs_config.c` 复制的
   - 如果生产代码修改范围检查而 fuzzer 未更新，会产生测试缺口
   - **示例：** `csi_channel` 验证（行 111-115）与生产代码（行 285-294）
   - **缓解建议**: 添加 CI 检查，确保验证范围一致

2. **信道验证不一致**
   ```c
   // fuzzer 版本（行 111-115）
   if ((val >= 1 && val <= 14) || (val >= 36 && val <= 177)) return val;
   
   // 生产代码（行 285-294）
   if ((csi_ch_val >= 1 && csi_ch_val <= 14) || (csi_ch_val >= 36 && csi_ch_val <= 177)) {
       cfg->csi_channel = csi_ch_val;
   }
   ```
   - 当前一致，但需要持续维护

3. **字符串测试不完整**
   ```c
   // 当前只测试 null 终止
   if (ssid[NVS_CFG_SSID_MAX - 1] != '\0' && ssid_len == NVS_CFG_SSID_MAX - 1) {
       // OK: we set terminator above.
   }
   ```
   - 不验证实际内容复制
   - 不测试非打印字符处理

4. **TDM 时隙验证不完整**
   ```c
   // 只验证 slot < node_count，不验证 slot >= 0（uint8_t 自然满足）
   if (slot >= node_count) return 0;
   ```
   - 不测试生产代码中的 clamp 行为（行 325-330）

### 边界条件覆盖

| 条件 | 覆盖状态 | 说明 |
|------|----------|------|
| hop_count = 0 | ✅ | 验证失败，使用默认值 |
| hop_count = 6 (max) | ✅ | 边界值 |
| hop_count = 7 | ✅ | 超界 |
| dwell_ms = 0 | ✅ | 验证失败 |
| dwell_ms = 10 (min) | ✅ | 边界值 |
| dwell_ms = UINT32_MAX | ✅ | 极端值 |
| edge_tier = 0,1,2 | ✅ | 有效值 |
| edge_tier = 3 | ✅ | 无效值 |
| vital_window = 31 | ✅ | 低于最小值 |
| vital_window = 32 (min) | ✅ | 边界值 |
| vital_window = 256 (max) | ✅ | 边界值 |
| csi_channel = 1-14 | ✅ | 2.4GHz 有效 |
| csi_channel = 15-35 | ✅ | 无效 |
| csi_channel = 36-177 | ✅ | 5GHz 有效 |
| csi_channel = 178-255 | ✅ | 无效 |
| pres_thresh NaN/Inf | ⚠️ | 未显式测试 |
| 空字符串 | ✅ | len=0 |
| 超长字符串 | ✅ | 截断测试 |

### 改进建议

1. **自动化同步检查**
   ```bash
   # 建议添加的 CI 脚本
   #!/bin/bash
   # 提取并比较验证范围
   grep -A2 "if (val >= 1 && val <= NVS_CFG_HOP_MAX)" ../main/nvs_config.c
   grep -A2 "if (val >= 1 && val <= NVS_CFG_HOP_MAX)" fuzz_nvs_config.c
   # 比较输出...
   ```

2. **增强字符串测试**
   ```c
   // 添加内容验证
   for (size_t i = 0; i < ssid_len; i++) {
       if (ssid[i] != data[i]) __builtin_trap();
   }
   
   // 测试特殊字符
   if (len > 0 && data[0] == '\0') {
       // 测试嵌入 null 字符的处理
   }
   ```

3. **添加浮点异常测试**
   ```c
   // 测试极端 raw 值
   test_thresh_conversion(0xFFFF, 0xFFFF);  // 最大值
   test_thresh_conversion(0, 0);             // 最小值
   
   // 验证浮点精度
   float pres = 65535.0f / 1000.0f;
   if (fabsf(pres - 65.535f) > 0.001f) __builtin_trap();
   ```

4. **测试配置加载流程**
   ```c
   // 当前只测试验证函数
   // 建议：模拟完整的 nvs_config_load 流程
   // 需要更完整的 NVS stub 实现
   ```

5. **添加字段交叉验证**
   ```c
   // 测试字段间的依赖关系
   // 例如：tdm_slot_index 和 tdm_node_count 的组合
   for (uint8_t slot = 0; slot < 10; slot++) {
       for (uint8_t nodes = 1; nodes < 10; nodes++) {
           uint8_t valid_slot = validate_tdm_slot(slot, nodes);
           if (slot >= nodes && valid_slot != 0) __builtin_trap();
           if (slot < nodes && valid_slot != slot) __builtin_trap();
       }
   }
   ```

6. **CI 集成建议**
   ```yaml
   fuzz-nvs:
     runs-on: ubuntu-latest
     steps:
       - uses: actions/checkout@v3
       - name: Install clang
         run: sudo apt-get install -y clang
       - name: Verify validation sync
         run: ./scripts/check_nvs_validation_sync.sh
       - name: Build fuzzer
         run: |
           cd firmware/esp32-csi-node/test
           make fuzz_nvs
       - name: Run fuzzer
         run: |
           mkdir -p corpus_nvs
           ./fuzz_nvs corpus_nvs/ -max_total_time=60 -max_len=256
   ```

7. **添加覆盖率报告**
   ```makefile
   # Makefile 添加
   coverage_nvs: fuzz_nvs
       LLVM_PROFILE_FILE="fuzz_nvs.profraw" ./fuzz_nvs corpus_nvs/ -max_total_time=10
       llvm-profdata merge -sparse fuzz_nvs.profraw -o fuzz_nvs.profdata
       llvm-cov report ./fuzz_nvs -instr-profile=fuzz_nvs.profdata
   ```
