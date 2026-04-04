# GitHub Actions Workflow: firmware-qemu.yml - Firmware QEMU Tests

## 场景与职责

本工作流是**ESP32-S3固件QEMU仿真测试流水线**（ADR-061和ADR-062），实现了无需真实硬件的固件自动化测试。这是项目硬件在环测试的核心基础设施，支持多种NVS配置矩阵测试、模糊测试和多节点集群测试。

**核心职责：**
1. 构建Espressif QEMU（ESP32-S3支持）
2. 多配置NVS矩阵测试（7种配置）
3. 固件模糊测试（Fuzz Testing）
4. 多节点集群测试（Swarm Test - ADR-062）
5. 闪存镜像生成和NVS注入

## 功能点目的

### 1. QEMU构建（build-qemu Job）
- **缓存优化**：使用GitHub Actions缓存QEMU构建产物（月度刷新）
- **源码构建**：从espressif/qemu esp-develop分支构建
- **配置选项**：启用SLIRP用户模式网络，禁用werror
- **产物上传**：供后续job使用

### 2. QEMU测试矩阵（qemu-test Job）
- **7种NVS配置**：default, full-adr060, edge-tier0, edge-tier1, tdm-3node, boundary-max, boundary-min
- **固件构建**：使用sdkconfig.qemu启用mock CSI模式
- **闪存镜像合并**：使用esptool合并bootloader、partition table、app
- **NVS注入**：将NVS分区注入到flash镜像0x9000偏移
- **QEMU执行**：90秒超时运行，捕获UART输出
- **输出验证**：使用validate_qemu_output.py验证16项检查

### 3. 模糊测试（fuzz-test Job）
- **3个Fuzz目标**：serialize, edge enqueue, NVS config
- **60秒持续时间**：每个fuzzer运行60秒
- **崩溃检测**：检查crash/oom/timeout文件
- **产物保留**：崩溃产物保留30天

### 4. NVS矩阵生成验证（nvs-matrix-validate Job）
- **14种配置生成**：验证所有NVS配置可生成
- **大小验证**：每个NVS分区必须为24576字节（0x6000）

### 5. 集群测试（swarm-test Job - ADR-062）
- **3节点集群**：使用ci_matrix预设
- **TDM协调**：验证时分多址无冲突
- **健康断言**：节点启动、无崩溃、帧生成
- **SLIRP网络**：非root环境下使用用户模式网络

## 具体技术实现

### 关键流程

```
固件/QEMU脚本变更触发
    ↓
构建QEMU（缓存优化）
    ↓
并行测试
├── QEMU测试矩阵（7种NVS配置）
│   ├── 构建固件（mock CSI）
│   ├── 生成NVS
│   ├── 合并闪存镜像
│   ├── 注入NVS
│   ├── 运行QEMU（90s）
│   └── 验证输出
├── 模糊测试（3目标 × 60s）
├── NVS矩阵验证（14配置）
└── 集群测试（3节点，ADR-062）
```

### 数据结构

**NVS测试矩阵（7种）：**
| 配置 | 说明 |
|------|------|
| default | 使用Kconfig默认值 |
| full-adr060 | ADR-060完整配置 |
| edge-tier0 | 边缘层0（原始透传） |
| edge-tier1 | 边缘层1（基础检测） |
| tdm-3node | TDM 3节点时隙 |
| boundary-max | 边界最大值测试 |
| boundary-min | 边界最小值测试 |

**QEMU配置：**
```yaml
env:
  IDF_VERSION: "v5.4"
  QEMU_REPO: "https://github.com/espressif/qemu.git"
  QEMU_BRANCH: "esp-develop"
```

**闪存布局：**
| 组件 | 偏移 | 大小 |
|------|------|------|
| bootloader | 0x0 | ~28KB |
| partition table | 0x8000 | 4KB |
| NVS | 0x9000 | 24KB |
| OTA data | 0xf000 | 4KB |
| app | 0x20000 | ~700KB |

### 关键命令

**QEMU构建：**
```bash
git clone --depth 1 -b "$QEMU_BRANCH" "$QEMU_REPO" /tmp/qemu-esp
cd /tmp/qemu-esp/build
../configure \
  --target-list=xtensa-softmmu \
  --prefix=/opt/qemu-esp32 \
  --enable-slirp \
  --disable-werror
ninja -j$(nproc)
ninja install
```

**固件构建（mock CSI）：**
```bash
idf.py set-target esp32s3
idf.py -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.qemu" build
```

**NVS生成：**
```bash
python3 scripts/generate_nvs_matrix.py \
  --output-dir firmware/esp32-csi-node/build/nvs_matrix \
  --only ${{ matrix.nvs_config }}
```

**闪存镜像合并：**
```bash
python3 -m esptool --chip esp32s3 merge_bin \
  -o build/qemu_flash.bin \
  --flash_mode dio --flash_freq 80m --flash_size 8MB \
  --fill-flash-size 8MB \
  0x0     build/bootloader/bootloader.bin \
  0x8000  build/partition_table/partition-table.bin \
  0xf000  build/ota_data_initial.bin \
  0x20000 build/esp32-csi-node.bin
```

**NVS注入：**
```bash
dd if="build/nvs_matrix/nvs_${NVS_CONFIG}.bin" \
   of=build/qemu_flash.bin \
   bs=1 seek=$((0x9000)) conv=notrunc
```

**QEMU执行：**
```bash
timeout 90 /opt/qemu-esp32/bin/qemu-system-xtensa \
  -machine esp32s3 \
  -nographic \
  -drive file=firmware/esp32-csi-node/build/qemu_flash.bin,if=mtd,format=raw \
  -serial mon:stdio \
  -nic user,model=open_eth,net=10.0.2.0/24 \
  -no-reboot
```

**输出验证：**
```bash
python3 scripts/validate_qemu_output.py \
  firmware/esp32-csi-node/build/qemu_output.log
```

**模糊测试：**
```bash
cd firmware/esp32-csi-node/test
make all CC=clang
make run_serialize FUZZ_DURATION=60
make run_edge FUZZ_DURATION=60
make run_nvs FUZZ_DURATION=60
```

**集群测试：**
```bash
python3 scripts/qemu_swarm.py --preset ci_matrix \
  --qemu-path /opt/qemu-esp32/bin/qemu-system-xtensa \
  --output-dir build/swarm-results
```

## 关键代码路径与文件引用

### 工作流文件
- `.github/workflows/firmware-qemu.yml` - 本工作流定义（370行）

### 固件源码
- `firmware/esp32-csi-node/` - ESP32-S3固件主目录
- `firmware/esp32-csi-node/sdkconfig.qemu` - QEMU专用SDK配置
- `firmware/esp32-csi-node/sdkconfig.defaults` - 默认SDK配置

### 测试脚本
- `scripts/validate_qemu_output.py` - UART输出验证器（415行）
- `scripts/generate_nvs_matrix.py` - NVS矩阵生成器（432行）
- `scripts/qemu_swarm.py` - 集群测试编排器（1000+行）
- `scripts/swarm_health.py` - 集群健康检查（671行）

### 集群预设
- `scripts/swarm_presets/ci_matrix.yaml` - CI集群配置
- `scripts/swarm_presets/standard.yaml` - 标准集群配置

### 使用的GitHub Actions
- `actions/checkout@v4` - 代码检出
- `actions/cache@v4` - QEMU构建缓存
- `actions/upload-artifact@v4` - 日志和产物上传
- `actions/download-artifact@v4` - QEMU二进制下载

### 容器镜像
- `espressif/idf:v5.4` - ESP-IDF构建环境

## 依赖与外部交互

### 触发条件
| 事件 | 路径过滤 |
|------|----------|
| push | firmware/**, scripts/qemu*.py, scripts/validate_qemu_output.py, scripts/generate_nvs_matrix.py, scripts/qemu_swarm.py, scripts/swarm_health.py, scripts/swarm_presets/**, .github/workflows/firmware-qemu.yml |
| pull_request | 同上 |

### 上游依赖
- `.github/workflows/firmware-ci.yml` - 固件构建（可选，本工作流独立构建）

### 外部依赖
- **Espressif QEMU** - ESP32-S3仿真（esp-develop分支）
- **ESP-IDF v5.4** - 固件构建框架
- **clang** - 模糊测试编译器
- **esptool** - 闪存镜像操作
- **esp-idf-nvs-partition-gen** - NVS分区生成

### Python依赖
- `pyyaml` - 集群配置解析
- `esptool` - ESP工具
- `esp-idf-nvs-partition-gen` - NVS生成

## 风险、边界与改进建议

### 当前风险

1. **QEMU实验性支持**
   - ESP32-S3 QEMU支持标记为实验性，可能存在行为差异
   - 建议：定期与真实硬件测试结果对比校准

2. **测试覆盖率有限**
   - Mock CSI模式无法完全模拟真实WiFi CSI数据
   - 建议：增加与真实CSI录制的对比测试

3. **模糊测试时间短**
   - 60秒模糊测试可能无法发现深层bug
   - 建议：夜间长时间模糊测试（数小时）

4. **网络模拟局限**
   - SLIRP用户模式网络无法模拟真实WiFi特性
   - 建议：增加网络条件模拟（延迟、丢包）

5. **缓存失效风险**
   - QEMU构建缓存可能过期或不一致
   - 建议：定期强制刷新缓存验证

### 边界条件

1. **超时处理**：QEMU运行90秒超时，某些测试场景可能不够
2. **资源限制**：集群测试在CI runner上运行，资源受限
3. **非root环境**：无法使用TAP网络，限制集群测试真实性
4. **NVS大小固定**：24KB NVS分区大小硬编码

### 改进建议

1. **测试增强**：
   - 增加真实CSI数据回放测试
   - 集成代码覆盖率检查（gcov/lcov）
   - 添加性能基准测试（启动时间、帧率）

2. **模糊测试优化**：
   - 增加语料库种子
   - 延长夜间模糊测试时间
   - 集成libFuzzer高级特性

3. **集群测试增强**：
   - 支持更多拓扑（mesh、line、ring）
   - 增加故障注入测试
   - 模拟节点掉线和恢复

4. **可观测性**：
   - 集成GDB调试支持
   - 增加详细日志分析
   - 生成测试报告仪表板

5. **硬件对比**：
   - 建立QEMU与真实硬件的等效性验证
   - 定期同步测试结果

6. **自动化OTA测试**：
   - 测试OTA升级流程
   - 验证回滚机制
