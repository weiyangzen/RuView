# GitHub Workflows 深度研究文档

## 概述

本目录包含 WiFi-DensePose 项目的 GitHub Actions CI/CD 工作流配置，共 8 个工作流文件，覆盖从代码质量检查、测试、安全扫描到部署和发布的完整软件生命周期。

---

## 一、场景与职责

### 1.1 工作流全景图

| 工作流文件 | 触发场景 | 核心职责 |
|-----------|---------|---------|
| `ci.yml` | Push/PR 到 main/develop/feature/* 分支 | 代码质量检查、单元/集成测试、性能测试、Docker 构建、API 文档生成 |
| `cd.yml` | CI 完成/main 分支推送/标签推送 | 多环境部署（staging/production）、蓝绿部署、自动回滚 |
| `desktop-release.yml` | desktop-v* 标签推送 | 跨平台桌面应用构建（macOS/Windows）和发布 |
| `firmware-ci.yml` | firmware/** 路径变更 | ESP32-S3 固件编译、二进制大小检查、完整性验证 |
| `firmware-qemu.yml` | firmware/** 或相关脚本变更 | QEMU 模拟测试、NVS 矩阵测试、模糊测试、集群测试 |
| `security-scan.yml` | Push/PR/定时触发 | 全方位安全扫描（SAST/依赖/容器/IaC/密钥/许可证） |
| `update-submodules.yml` | 定时（每6小时）或手动 | 自动更新 vendor 子模块并创建 PR |
| `verify-pipeline.yml` | v1/src/core/** 等路径变更 | 验证信号处理管道的确定性输出 |

### 1.2 架构定位

```
┌─────────────────────────────────────────────────────────────────┐
│                        GitHub Workflows                          │
├─────────────────────────────────────────────────────────────────┤
│  CI Layer          │  cd.yml ← ci.yml (workflow_run)             │
│  (持续集成)         │  verify-pipeline.yml (确定性验证)            │
├─────────────────────────────────────────────────────────────────┤
│  Firmware Layer    │  firmware-ci.yml → firmware-qemu.yml        │
│  (固件层)           │  (编译 → QEMU 测试 → 模糊测试 → 集群测试)      │
├─────────────────────────────────────────────────────────────────┤
│  Security Layer    │  security-scan.yml (定时 + 事件触发)         │
│  (安全层)           │  SAST + SCA + Container + IaC + Secrets     │
├─────────────────────────────────────────────────────────────────┤
│  Release Layer     │  desktop-release.yml (跨平台构建)            │
│  (发布层)           │  update-submodules.yml (依赖更新)            │
└─────────────────────────────────────────────────────────────────┘
```

---

## 二、功能点目的

### 2.1 ci.yml - 持续集成核心

**目标**：确保每次代码变更的质量和可部署性

**功能模块**：
1. **code-quality**: 代码格式（Black）、Lint（Flake8）、类型检查（MyPy）、安全扫描（Bandit + Safety）
2. **test**: 多版本 Python（3.10/3.11/3.12）矩阵测试，依赖 PostgreSQL + Redis 服务容器
3. **performance-test**: 使用 Locust 进行负载测试（50 并发用户，60 秒）
4. **docker-build**: 多平台镜像构建（linux/amd64, linux/arm64），Trivy 容器安全扫描
5. **docs**: OpenAPI 规范生成和 GitHub Pages 部署
6. **notify**: Slack 通知和自动 GitHub Release 创建

### 2.2 cd.yml - 持续部署

**目标**：实现零停机、可回滚的自动化部署

**核心机制**：
1. **预部署检查**：环境确定、镜像标签解析、镜像存在性验证
2. **Staging 部署**：kubectl 滚动更新、健康检查、集成测试
3. **Production 部署**：
   - 蓝绿部署（Blue-Green Deployment）
   - 部署前备份（deployment + database）
   - 流量切换验证
   - 自动清理旧版本
4. **自动回滚**：部署失败时自动触发 `kubectl rollout undo`
5. **后部署监控**：5 分钟持续健康检查

### 2.3 firmware-ci.yml - 固件编译验证

**目标**：确保 ESP32-S3 固件编译成功且符合资源约束

**关键检查点**：
1. **编译验证**：使用 ESP-IDF v5.4 容器编译
2. **大小门控**：二进制大小 < 1100 KB（包含 WASM 运行时 + HTTP 客户端）
3. **完整性验证**：
   - 分区表魔数检查（0xAA50）
   - Bootloader 存在性检查
   - 非零数据验证（防止全 0xFF 填充）

### 2.4 firmware-qemu.yml - 固件模拟测试（ADR-061/062）

**目标**：在无硬件环境下验证固件功能和集群行为

**测试矩阵**：
1. **build-qemu**: 从源码构建 Espressif QEMU（xtensa-softmmu 目标）
2. **qemu-test**: 7 种 NVS 配置矩阵测试
   - default, full-adr060, edge-tier0, edge-tier1, tdm-3node, boundary-max, boundary-min
3. **fuzz-test**: 使用 libFuzzer 进行 3 类模糊测试（serialize/edge/NVS）
4. **nvs-matrix-validate**: 验证 14 种 NVS 配置生成
5. **swarm-test**: 3 节点集群测试（ADR-062）

### 2.5 security-scan.yml - 安全扫描

**目标**：全方位安全漏洞发现和合规检查

**扫描维度**：
1. **SAST**: Bandit（Python）、Semgrep（多语言规则集）
2. **依赖扫描**: Safety、pip-audit、Snyk
3. **容器扫描**: Trivy、Grype、Docker Scout
4. **IaC 扫描**: Checkov、Terrascan、KICS
5. **密钥扫描**: TruffleHog、GitLeaks、detect-secrets
6. **许可证合规**: pip-licenses、licensecheck
7. **策略合规**: SECURITY.md 存在性检查、安全头部检查、K8s securityContext 检查

### 2.6 verify-pipeline.yml - 管道确定性验证

**目标**：验证信号处理管道的确定性（Determinism）

**验证逻辑**：
1. 使用固定种子（numpy seed=42）生成参考信号
2. 运行管道处理并计算 SHA-256 哈希
3. 与预期哈希值比对
4. 扫描未种子化的 `np.random` 使用（潜在非确定性来源）

---

## 三、具体技术实现

### 3.1 关键流程详解

#### 3.1.1 CI 测试流程（ci.yml）

```yaml
# 服务容器配置
services:
  postgres:
    image: postgres:15
    env:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: test_wifi_densepose
    options: >-
      --health-cmd pg_isready
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
    ports:
      - 5432:5432
  redis:
    image: redis:7
    # 类似健康检查配置
```

**技术要点**：
- 使用 GitHub Actions 服务容器提供测试依赖
- 健康检查确保服务就绪后才执行测试
- 矩阵策略测试多 Python 版本兼容性
- 环境变量注入数据库连接信息

#### 3.1.2 蓝绿部署流程（cd.yml）

```bash
# 1. 创建绿色部署（新版本）
kubectl patch deployment wifi-densepose -n wifi-densepose -p \
  '{"spec":{"template":{"metadata":{"labels":{"version":"green"}}}}}'
kubectl set image deployment/wifi-densepose \
  wifi-densepose=${IMAGE}:${TAG} -n wifi-densepose

# 2. 等待绿色部署就绪
kubectl rollout status deployment/wifi-densepose -n wifi-densepose --timeout=600s
kubectl wait --for=condition=ready pod -l app=wifi-densepose,version=green \
  -n wifi-densepose --timeout=300s

# 3. 流量切换到绿色
kubectl patch service wifi-densepose-service -n wifi-densepose -p \
  '{"spec":{"selector":{"version":"green"}}}'

# 4. 清理蓝色部署
kubectl label pods -n wifi-densepose -l app=wifi-densepose,version!=green version-
```

#### 3.1.3 QEMU 固件测试流程（firmware-qemu.yml）

```bash
# 1. 构建固件（mock CSI 模式）
idf.py -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.qemu" build

# 2. 生成 NVS 分区
python3 scripts/generate_nvs_matrix.py --output-dir build/nvs_matrix --only ${CONFIG}

# 3. 合并闪存镜像
python3 -m esptool --chip esp32s3 merge_bin \
  -o build/qemu_flash.bin \
  --flash_mode dio --flash_freq 80m --flash_size 8MB \
  --fill-flash-size 8MB \
  0x0     build/bootloader/bootloader.bin \
  0x8000  build/partition_table/partition-table.bin \
  0x20000 build/esp32-csi-node.bin

# 4. 注入 NVS 分区（如需要）
dd if="build/nvs_matrix/nvs_${CONFIG}.bin" of=build/qemu_flash.bin \
  bs=1 seek=$((0x9000)) conv=notrunc

# 5. 运行 QEMU
timeout 90 qemu-system-xtensa \
  -machine esp32s3 \
  -nographic \
  -drive file=build/qemu_flash.bin,if=mtd,format=raw \
  -serial mon:stdio \
  -nic user,model=open_eth,net=10.0.2.0/24 \
  -no-reboot

# 6. 验证输出
python3 scripts/validate_qemu_output.py build/qemu_output.log
```

### 3.2 数据结构

#### 3.2.1 NVS 配置数据结构（generate_nvs_matrix.py）

```python
@dataclass
class NvsEntry:
    key: str
    type: str       # "data" or "namespace"
    encoding: str   # "string", "u8", "u16", "u32", "hex2bin", ""
    value: str

@dataclass
class NvsConfig:
    name: str
    description: str
    entries: List[NvsEntry]
```

**14 种预定义配置**：
1. default - 使用 Kconfig 默认值
2. wifi-only - 仅 WiFi 凭证
3. full-adr060 - ADR-060 完整配置
4. edge-tier0~2 - 边缘计算层级配置
5. tdm-3node - TDM 时隙配置
6. wasm-signed/unsigned - WASM 运行时配置
7. 5ghz-channel - 5GHz 信道覆盖
8. boundary-max/min - 边界值测试
9. power-save - 省电模式
10. empty-strings - 空字符串回退测试

#### 3.2.2 集群配置数据结构（qemu_swarm.py）

```python
@dataclass
class NodeConfig:
    role: str           # "sensor", "coordinator", "gateway"
    node_id: int
    scenario: int = 0
    channel: int = 6
    tdm_slot: Optional[int] = None
    edge_tier: int = 0
    is_gateway: bool = False
    filter_mac: Optional[str] = None

@dataclass
class SwarmConfig:
    name: str
    duration_s: int
    topology: str       # "star", "mesh", "line", "ring"
    aggregator_port: int
    nodes: List[NodeConfig]
    assertions: List[Any]
```

### 3.3 协议与接口

#### 3.3.1 SARIF 报告协议

安全扫描工作流统一使用 SARIF（Static Analysis Results Interchange Format）格式输出，通过 `github/codeql-action/upload-sarif` 上传到 GitHub Security 标签页。

```yaml
- name: Upload Trivy results to GitHub Security
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: 'trivy-results.sarif'
    category: trivy
```

#### 3.3.2 Docker 元数据提取

```yaml
- name: Extract metadata
  id: meta
  uses: docker/metadata-action@v5
  with:
    images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
    tags: |
      type=ref,event=branch
      type=ref,event=pr
      type=sha,prefix={{branch}}-
      type=raw,value=latest,enable={{is_default_branch}}
```

### 3.4 关键命令与工具

| 工具/命令 | 用途 | 所在工作流 |
|-----------|-----|-----------|
| `black --check --diff` | Python 代码格式检查 | ci.yml |
| `flake8 --max-line-length=88` | Python Lint | ci.yml |
| `mypy --ignore-missing-imports` | 静态类型检查 | ci.yml |
| `bandit -r src/ -f sarif` | Python 安全扫描 | ci.yml, security-scan.yml |
| `safety check --json` | 依赖漏洞扫描 | ci.yml, security-scan.yml |
| `pytest --cov=src --cov-report=xml` | 测试与覆盖率 | ci.yml |
| `locust --headless --users 50` | 负载测试 | ci.yml |
| `docker buildx build --platform linux/amd64,linux/arm64` | 多平台镜像构建 | ci.yml |
| `trivy image --format sarif` | 容器漏洞扫描 | ci.yml, security-scan.yml |
| `semgrep --config=p/security-audit` | 多语言 SAST | security-scan.yml |
| `trufflehog --only-verified` | 密钥泄露检测 | security-scan.yml |
| `idf.py set-target esp32s3 && idf.py build` | ESP32 固件编译 | firmware-ci.yml |
| `qemu-system-xtensa -machine esp32s3` | 固件模拟运行 | firmware-qemu.yml |
| `clang -fsanitize=fuzzer,address` | 模糊测试编译 | firmware-qemu.yml |
| `kubectl rollout status/status` | K8s 部署管理 | cd.yml |
| `cargo tauri build --target` | 桌面应用构建 | desktop-release.yml |

---

## 四、关键代码路径与文件引用

### 4.1 工作流依赖关系图

```
.github/workflows/
├── ci.yml
│   ├── src/ (Python 源码)
│   ├── tests/ (测试目录 - 引用但可能不存在)
│   ├── requirements.txt
│   ├── pyproject.toml
│   └── Dockerfile
├── cd.yml
│   └── 依赖 ci.yml 的 workflow_run 触发
│   └── 使用 KUBE_CONFIG_DATA_STAGING/PRODUCTION secrets
├── firmware-ci.yml
│   └── firmware/esp32-csi-node/
│       ├── CMakeLists.txt
│       ├── sdkconfig.defaults
│       └── main/
├── firmware-qemu.yml
│   ├── scripts/qemu-esp32s3-test.sh
│   ├── scripts/validate_qemu_output.py
│   ├── scripts/generate_nvs_matrix.py
│   ├── scripts/qemu_swarm.py
│   ├── scripts/swarm_presets/
│   │   ├── ci_matrix.yaml
│   │   ├── smoke.yaml
│   │   └── standard.yaml
│   └── firmware/esp32-csi-node/test/
│       ├── Makefile
│       ├── fuzz_csi_serialize.c
│       ├── fuzz_edge_enqueue.c
│       └── fuzz_nvs_config.c
├── security-scan.yml
│   └── 扫描整个仓库
├── verify-pipeline.yml
│   ├── v1/src/core/csi_processor.py
│   ├── v1/src/hardware/csi_extractor.py
│   ├── v1/data/proof/verify.py
│   └── v1/requirements-lock.txt
├── desktop-release.yml
│   └── rust-port/wifi-densepose-rs/
│       └── crates/wifi-densepose-desktop/
└── update-submodules.yml
    └── vendor/ (子模块目录)
```

### 4.2 核心脚本详解

#### 4.2.1 validate_qemu_output.py

**职责**：解析 QEMU UART 日志，执行 16 项验证检查

**检查项**：
1. Boot - 固件启动检测
2. NVS load - NVS 配置加载
3. Mock CSI init - 模拟 CSI 初始化
4. Frame generation - 帧生成检测
5. Edge pipeline - 边缘处理管道
6. Vitals output - 生命体征输出
7. Presence detection - 存在检测
8. Fall detection - 跌倒检测
9. MAC filter - MAC 过滤
10. ADR-018 serialize - 序列化/流式传输
11. No crash - 崩溃检测
12. Heap OK - 堆错误检测
13. Stack OK - 栈溢出检测
14. Clean exit - 干净退出
15. Scenario completion - 场景完成
16. Frame rate - 帧率合理性

**严重级别映射**：
```python
class Severity(IntEnum):
    PASS = 0
    SKIP = 1
    WARN = 2
    ERROR = 3
    FATAL = 4
```

#### 4.2.2 generate_nvs_matrix.py

**职责**：生成 14 种 NVS 分区二进制配置

**技术实现**：
- 使用 `esp_idf_nvs_partition_gen` 或 ESP-IDF 内置脚本生成 NVS 二进制
- 分区大小：0x6000（24576 字节）
- 分区偏移：0x9000

#### 4.2.3 qemu_swarm.py

**职责**：多节点 QEMU 集群编排

**网络拓扑支持**：
- **mesh**: 单网桥，所有节点互通
- **star**: 每个传感器独立网桥连接到协调器
- **line**: 链式连接（node0 <-> node1 <-> node2）
- **ring**: 环形连接（首尾相连）

**断言类型**：
- `all_nodes_boot`: 所有节点启动
- `no_crashes`: 无崩溃
- `tdm_no_collision`: TDM 时隙无冲突
- `all_nodes_produce_frames`: 所有传感器产生帧
- `coordinator_receives_from_all`: 协调器接收所有传感器数据
- `frame_rate_above`: 帧率阈值检查
- `max_boot_time_s`: 最大启动时间

#### 4.2.4 verify.py（管道确定性验证）

**职责**：验证 CSI 处理管道的确定性输出

**核心算法**：
```python
# 1. 加载参考信号（固定种子生成）
frames = signal_data["frames"][:VERIFICATION_FRAME_COUNT]

# 2. 通过生产管道处理
for frame in frames:
    csi_data = frame_to_csi_data(frame, signal_data)
    preprocessed = processor.preprocess_csi_data(csi_data)
    features = processor.extract_features(preprocessed)
    hasher.update(features_to_bytes(features))

# 3. 比对哈希
computed_hash == expected_hash
```

---

## 五、依赖与外部交互

### 5.1 外部服务依赖

| 服务 | 用途 | 工作流 |
|-----|-----|-------|
| PostgreSQL | 测试数据库 | ci.yml |
| Redis | 缓存/消息队列测试 | ci.yml |
| GitHub Container Registry | Docker 镜像存储 | ci.yml, cd.yml |
| Slack Webhook | 通知 | ci.yml, cd.yml, security-scan.yml |
| Kubernetes Cluster | 部署目标 | cd.yml |
| Snyk | 依赖漏洞扫描 | security-scan.yml |
| Semgrep | SAST 扫描 | security-scan.yml |

### 5.2 Secrets 依赖

| Secret | 用途 | 工作流 |
|-------|-----|-------|
| `GITHUB_TOKEN` | 包管理、PR 创建、Release | 多个 |
| `SLACK_WEBHOOK_URL` | Slack 通知 | ci.yml, cd.yml |
| `SECURITY_SLACK_WEBHOOK_URL` | 安全告警 | security-scan.yml |
| `KUBE_CONFIG_DATA_STAGING` | Staging K8s 配置 | cd.yml |
| `KUBE_CONFIG_DATA_PRODUCTION` | Production K8s 配置 | cd.yml |
| `SNYK_TOKEN` | Snyk 扫描 | security-scan.yml |
| `SEMGREP_APP_TOKEN` | Semgrep 扫描 | security-scan.yml |
| `TAURI_SIGNING_PRIVATE_KEY` | 桌面应用签名 | desktop-release.yml |
| `GITLEAKS_LICENSE` | GitLeaks 扫描 | security-scan.yml |

### 5.3 容器镜像依赖

| 镜像 | 用途 | 工作流 |
|-----|-----|-------|
| `espressif/idf:v5.4` | ESP-IDF 编译环境 | firmware-ci.yml, firmware-qemu.yml |
| `postgres:15` | 测试数据库 | ci.yml |
| `redis:7` | 测试缓存 | ci.yml |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高风险

1. **CD 工作流使用已弃用的 upload-artifact@v3**
   - 文件：`cd.yml:207`
   - 问题：`actions/upload-artifact@v3` 已于 2024 年底弃用
   - 建议：升级到 `actions/upload-artifact@v4`

2. **生产数据库备份直接存储在 Runner**
   - 文件：`cd.yml:154`
   - 问题：`pg_dump` 输出存储在 GitHub Runner，存在泄露风险
   - 建议：加密后上传到安全存储（S3 with SSE）

3. **K8s 配置使用 base64 编码存储**
   - 文件：`cd.yml:97`, `cd.yml:143`
   - 问题：base64 不是加密，只是编码
   - 建议：使用 GitHub Environments + 加密 secrets

#### 6.1.2 中风险

1. **QEMU 测试超时硬编码**
   - 文件：`firmware-qemu.yml:182`
   - 问题：90 秒超时可能不足以完成所有测试场景
   - 建议：根据 NVS 配置动态调整超时

2. **模糊测试持续时间较短**
   - 文件：`firmware-qemu.yml:229-237`
   - 问题：每类仅 60 秒，可能无法发现深层 bug
   - 建议：夜间运行更长时间的模糊测试

3. **子模块更新无代码审查**
   - 文件：`update-submodules.yml`
   - 问题：自动创建的 PR 可能未经充分审查就合并
   - 建议：添加 CODEOWNERS 强制审查

#### 6.1.3 低风险

1. **CI 工作流中测试目录可能不存在**
   - 文件：`ci.yml:40`
   - 问题：`tests/` 目录在仓库中不存在
   - 建议：创建测试目录或调整工作流

2. **性能测试仅在 main 分支运行**
   - 文件：`ci.yml:150`
   - 问题：feature 分支的性能问题无法及时发现
   - 建议：在 PR 时运行轻量级性能测试

### 6.2 边界条件

1. **QEMU ESP32-S3 支持**
   - ESP32-S3 QEMU 支持在 ESP-IDF v5.4 中仍为实验性
   - 某些 WiFi 功能可能无法完全模拟

2. **TAP 网络需要 root**
   - 集群测试在非 root CI runner 上回退到 SLIRP
   - 节点间无法直接通信，只能通过主机转发

3. **确定性验证依赖特定库版本**
   - `v1/requirements-lock.txt` 中的版本必须严格匹配
   - 升级 numpy/scipy 可能导致哈希变化

### 6.3 改进建议

#### 6.3.1 短期改进

1. **升级弃用的 Actions**
   ```yaml
   # 替换 cd.yml 中的
   uses: actions/upload-artifact@v3
   # 为
   uses: actions/upload-artifact@v4
   ```

2. **添加工作流并发控制**
   ```yaml
   concurrency:
     group: ${{ github.workflow }}-${{ github.ref }}
     cancel-in-progress: true
   ```

3. **分离 secrets 扫描为独立工作流**
   - 避免在每次 push 时运行完整的 secrets 扫描
   - 使用 `on: push` 但限制路径为敏感文件

#### 6.3.2 中期改进

1. **实现 Canary 部署**
   - 在蓝绿部署前增加 canary 阶段
   - 先部署 5% 流量，观察错误率后再全量切换

2. **添加性能基准回归检测**
   - 使用 `benchmark_baseline.json` 进行回归检测
   - 性能下降 > 10% 时自动告警

3. **实现固件 OTA 测试**
   - 在 QEMU 中模拟 OTA 升级流程
   - 验证固件升级后配置持久化

#### 6.3.3 长期改进

1. **迁移到 GitHub Environments**
   - 使用 environments 管理 staging/production 部署
   - 添加审批流程和部署保护规则

2. **实现端到端混沌测试**
   - 在集群测试中注入网络延迟、丢包
   - 验证系统容错能力

3. **构建可复现的固件构建**
   - 使用 Nix 或容器化确保固件构建可复现
   - 验证构建产物哈希一致性

---

## 七、附录

### 7.1 工作流触发条件汇总

| 工作流 | Push | PR | Schedule | Manual | Workflow Call |
|-------|------|-----|----------|--------|---------------|
| ci.yml | main/develop/feature/* | main/develop | - | ✓ | - |
| cd.yml | main/tags | - | - | ✓ | ✓ (from ci) |
| firmware-ci.yml | firmware/** | firmware/** | - | - | - |
| firmware-qemu.yml | firmware/**, scripts/** | firmware/**, scripts/** | - | - | - |
| security-scan.yml | main/develop/feat/* | main/develop | 每天 2AM | ✓ | - |
| verify-pipeline.yml | main/claude/** | main/master | - | ✓ | - |
| update-submodules.yml | - | - | 每6小时 | ✓ | - |
| desktop-release.yml | desktop-v* tags | - | - | ✓ | - |

### 7.2 环境变量汇总

| 变量 | 定义位置 | 用途 |
|-----|---------|-----|
| `PYTHON_VERSION` | ci.yml | Python 版本（3.11） |
| `NODE_VERSION` | ci.yml | Node.js 版本（18） |
| `REGISTRY` | ci.yml, cd.yml | 容器注册表（ghcr.io） |
| `IMAGE_NAME` | ci.yml, cd.yml | 镜像名称 |
| `KUBE_CONFIG_DATA` | cd.yml | K8s 配置（已弃用） |
| `IDF_VERSION` | firmware-qemu.yml | ESP-IDF 版本（v5.4） |
| `QEMU_REPO` | firmware-qemu.yml | QEMU 源码仓库 |
| `QEMU_BRANCH` | firmware-qemu.yml | QEMU 分支（esp-develop） |
| `QEMU_PATH` | firmware-qemu.yml | QEMU 二进制路径 |
| `QEMU_TIMEOUT` | firmware-qemu.yml | QEMU 超时（90s） |
| `CARGO_TERM_COLOR` | desktop-release.yml | Cargo 输出颜色 |

### 7.3 相关 ADR 参考

- **ADR-039**: Edge Intelligence Tiers（边缘智能层级）
- **ADR-060**: Channel Override and MAC Filter（信道覆盖和 MAC 过滤）
- **ADR-061**: QEMU Firmware Testing（QEMU 固件测试）
- **ADR-062**: QEMU Swarm Configurator（QEMU 集群配置器）
- **ADR-066**: Swarm Bridge Configuration（集群桥接配置）
- **ADR-073**: Multi-frequency Channel Hopping（多频信道跳变）

---

*文档生成时间：2026-04-05*
*研究范围：.github/workflows/*.yml 及其直接依赖的脚本和配置*
