# .github 目录深度研究文档

> 研究范围：`.github/workflows/` 下的 8 个 CI/CD 工作流文件及其依赖的脚本、配置和测试体系
> 
> 执行器：kimi | 模型：k2p5 | 时间：2026-04-05

---

## 1. 场景与职责

### 1.1 整体定位

`.github` 目录是项目的 **GitHub Actions CI/CD 中枢**，负责协调整个 RuView/WiFi-DensePose 项目的自动化构建、测试、安全扫描、固件验证和发布流程。该系统支持多平台（Python 后端、Rust 桌面端、ESP32-S3 固件）的复杂交付需求。

### 1.2 核心职责矩阵

| 工作流文件 | 触发场景 | 主要职责 |
|-----------|---------|---------|
| `ci.yml` | Push/PR 到 main/develop/feature/* | 代码质量检查、单元/集成测试、性能测试、Docker 构建、API 文档生成 |
| `cd.yml` | CI 完成/main 推送/v* 标签 | 多环境部署（staging/production）、蓝绿部署、回滚、监控 |
| `security-scan.yml` | 定时/PR/Push | SAST、依赖漏洞扫描、容器安全、IaC 扫描、密钥扫描、许可证合规 |
| `desktop-release.yml` | desktop-v* 标签 | 跨平台桌面应用构建（macOS/Windows）、Tauri 签名、Release 发布 |
| `firmware-ci.yml` | firmware/** 变更 | ESP32-S3 固件编译、二进制大小检查、完整性验证 |
| `firmware-qemu.yml` | firmware/** 或脚本变更 | QEMU 模拟测试、NVS 矩阵测试、模糊测试、Swarm 集群测试 |
| `verify-pipeline.yml` | v1/src/** 变更 | 管道确定性验证、可重复性检查、随机数使用审计 |
| `update-submodules.yml` | 定时每6小时 | 自动更新 vendor 子模块、创建 PR |

---

## 2. 功能点目的

### 2.1 CI 流程 (`ci.yml`)

**目的**：确保代码变更不会破坏现有功能，维持代码质量标准。

**关键功能点**：
- **代码质量关卡**：Black 格式化检查、Flake8 Lint、MyPy 类型检查
- **安全扫描**：Bandit Python 安全扫描、Safety 依赖漏洞检查
- **矩阵测试**：Python 3.10/3.11/3.12 多版本测试
- **服务依赖**：PostgreSQL 15 + Redis 7 容器化测试环境
- **性能基准**：Locust 负载测试（50 用户，60 秒运行）
- **容器构建**：多架构 Docker 镜像构建（linux/amd64, linux/arm64）+ Trivy 安全扫描
- **自动发布**：main 分支成功构建后自动创建 GitHub Release

### 2.2 CD 流程 (`cd.yml`)

**目的**：实现零停机部署，支持快速回滚。

**关键功能点**：
- **环境判定逻辑**：
  - `workflow_dispatch` → 用户选择环境
  - `refs/heads/main` → staging
  - `refs/tags/v*` → production
- **蓝绿部署**：生产环境使用蓝绿策略，先部署 green 版本，验证后切换流量
- **自动回滚**：部署失败时自动触发 `kubectl rollout undo`
- **数据保护**：生产部署前自动备份 Deployment 配置和数据库
- **健康监控**：部署后 5 分钟持续健康检查（10 次检查，间隔 30 秒）

### 2.3 安全扫描 (`security-scan.yml`)

**目的**：建立多层安全防护体系，覆盖代码、依赖、容器、基础设施。

**扫描矩阵**：

| 扫描类型 | 工具 | 输出格式 |
|---------|------|---------|
| SAST | Bandit, Semgrep | SARIF |
| 依赖漏洞 | Safety, pip-audit, Snyk | JSON/SARIF |
| 容器安全 | Trivy, Grype, Docker Scout | SARIF |
| IaC 安全 | Checkov, Terrascan, KICS | SARIF |
| 密钥扫描 | TruffleHog, GitLeaks, detect-secrets | 文本 |
| 许可证合规 | pip-licenses, licensecheck | JSON |

**自动化响应**：
- 关键发现自动创建 GitHub Issue（标签：security, vulnerability, urgent）
- Slack 通知安全团队

### 2.4 固件 CI (`firmware-ci.yml`)

**目的**：确保 ESP32-S3 固件编译成功且符合大小约束。

**关键检查点**：
- **大小门控**：固件二进制必须 < 1100 KB（包含 WASM 运行时 + HTTP 客户端）
- **完整性验证**：
  - 分区表魔数检查（0xAA50）
  - Bootloader 存在性检查
  - 非零数据验证（防止全 0xFF 填充）
- **构建环境**：`espressif/idf:v5.4` 官方容器

### 2.5 QEMU 固件测试 (`firmware-qemu.yml`)

**目的**：在无硬件环境下验证固件功能（ADR-061 实现）。

**测试层次**：

1. **QEMU 构建任务** (`build-qemu`)：
   - 从源码编译 Espressif QEMU（xtensa-softmmu 目标）
   - 使用 Actions 缓存加速（每月刷新）

2. **矩阵测试任务** (`qemu-test`)：
   - 7 种 NVS 配置并行测试：default, full-adr060, edge-tier0, edge-tier1, tdm-3node, boundary-max, boundary-min
   - 每种配置生成独立的 NVS 分区并注入闪存镜像
   - 90 秒超时运行，验证 UART 输出

3. **模糊测试任务** (`fuzz-test`)：
   - 使用 libFuzzer 进行 3 个目标的 60 秒模糊测试
   - 目标：serialize, edge enqueue, NVS config
   - 自动检测 crash/oom/timeout 产物

4. **NVS 矩阵验证** (`nvs-matrix-validate`)：
   - 验证 14 种 NVS 配置全部生成
   - 每个分区大小严格等于 24576 字节 (0x6000)

5. **Swarm 测试任务** (`swarm-test`)：
   - ADR-062 实现：3 节点集群测试
   - 使用 `ci_matrix` 预设配置
   - 验证多节点协调、TDM 时隙分配、集群健康断言

### 2.6 管道确定性验证 (`verify-pipeline.yml`)

**目的**：验证信号处理管道的确定性（ADR-001 信任终止开关）。

**验证逻辑**：
- 重新生成参考信号，验证元数据一致性
- 运行 `verify.py` 进行 SHA-256 哈希比对
- 两次运行确认可重复性
- 扫描生产代码中未设置种子的 `np.random` 使用

**关键文件**：
- `v1/data/proof/generate_reference_signal.py`：生成确定性参考信号
- `v1/data/proof/verify.py`：管道验证脚本
- `v1/data/proof/expected_features.sha256`：预期哈希值

### 2.7 桌面应用发布 (`desktop-release.yml`)

**目的**：自动化跨平台桌面应用构建和发布。

**构建矩阵**：

| 平台 | 目标架构 | 输出格式 |
|-----|---------|---------|
| macOS | aarch64-apple-darwin | .zip (RuView Desktop.app) |
| macOS | x86_64-apple-darwin | .zip (RuView Desktop.app) |
| Windows | x86_64-pc-windows-msvc | .msi, .exe (NSIS) |

**签名配置**：
- Tauri 签名私钥：`TAURI_SIGNING_PRIVATE_KEY`
- 私钥密码：`TAURI_SIGNING_PRIVATE_KEY_PASSWORD`

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 Docker 构建与扫描流程 (ci.yml)

```yaml
# 关键步骤序列
1. docker/setup-buildx-action@v3    # 设置 Buildx
2. docker/login-action@v3           # 登录 GHCR
3. docker/metadata-action@v5        # 生成标签/注释
4. docker/build-push-action@v5      # 多架构构建推送
5. 容器运行健康检查                 # curl /health
6. aquasecurity/trivy-action        # 容器漏洞扫描
7. github/codeql-action/upload-sarif # 上传扫描结果
```

**多架构支持**：`platforms: linux/amd64,linux/arm64`

**缓存策略**：`type=gha` (GitHub Actions 缓存)

#### 3.1.2 蓝绿部署流程 (cd.yml)

```bash
# 部署阶段
1. 备份当前 deployment: kubectl get deployment -o yaml > backup-deployment.yaml
2. 备份数据库: pg_dump ... > backup-db.sql
3. 打 green 标签: kubectl patch deployment ... labels.version=green
4. 更新镜像: kubectl set image ...
5. 等待 rollout: kubectl rollout status ... --timeout=600s
6. 验证 green: kubectl wait --for=condition=ready pod -l version=green
7. 流量切换: kubectl patch service ... selector.version=green
8. 清理旧版本: kubectl label pods ... version-
```

#### 3.1.3 QEMU 固件测试流程 (firmware-qemu.yml)

```bash
# 矩阵测试（单配置）
1. 下载 QEMU 制品
2. 设置 ESP-IDF 环境: . $IDF_PATH/export.sh
3. 设置目标: idf.py set-target esp32s3
4. 构建固件: idf.py -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.qemu" build
5. 生成 NVS: python3 scripts/generate_nvs_matrix.py --only <config>
6. 合并闪存镜像: esptool merge_bin -o qemu_flash.bin ...
7. 注入 NVS: dd if=nvs_<config>.bin of=qemu_flash.bin bs=1 seek=0x9000
8. 运行 QEMU: timeout 90 qemu-system-xtensa -machine esp32s3 ...
9. 验证输出: python3 scripts/validate_qemu_output.py qemu_output.log
```

### 3.2 数据结构

#### 3.2.1 NVS 配置数据结构 (generate_nvs_matrix.py)

```python
@dataclass
class NvsEntry:
    key: str
    type: str       # "data" or "namespace"
    encoding: str   # "string", "u8", "u16", "u32", "hex2bin"
    value: str

@dataclass
class NvsConfig:
    name: str
    description: str
    entries: List[NvsEntry]
```

**14 种预定义配置**：
1. `default` - 使用 Kconfig 默认值
2. `wifi-only` - 仅 WiFi 凭据
3. `full-adr060` - 完整 ADR-060 配置
4. `edge-tier0` - 原始 CSI 透传
5. `edge-tier1` - 基础存在/运动检测
6. `edge-tier2-custom` - 完整管道自定义阈值
7. `tdm-3node` - TDM 网格 3 节点
8. `wasm-signed` - WASM 带 Ed25519 签名验证
9. `wasm-unsigned` - WASM 无签名验证
10. `5ghz-channel` - 5GHz 信道覆盖
11. `boundary-max` - 最大值边界测试
12. `boundary-min` - 最小值边界测试
13. `power-save` - 省电模式
14. `empty-strings` - 空字符串回退测试

#### 3.2.2 Swarm 配置结构 (qemu_swarm.py)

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

### 3.3 协议与命令

#### 3.3.1 QEMU 网络配置协议

**SLIRP 用户模式**（非 root 或 macOS）：
```bash
-nic user,id=net<N>,hostfwd=udp::<port>-:<target_port>
```

**TAP/Bridge 模式**（Linux root）：
```bash
# Mesh 拓扑
ip link add name qemu-sw0 type bridge
ip addr add 10.0.0.1/24 dev qemu-sw0
ip link set qemu-sw0 up
ip tuntap add dev tap<N> mode tap
ip link set tap<N> master qemu-sw0
ip link set tap<N> up

# QEMU 参数
-nic tap,ifname=tap<N>,script=no,downscript=no,mac=52:54:00:00:00:<N>
```

#### 3.3.2 健康断言协议 (swarm_health.py)

| 断言名称 | 检查内容 | 严重级别 |
|---------|---------|---------|
| `all_nodes_boot` | 所有节点启动标志 | FATAL (0节点) / FAIL |
| `no_crashes` | 无崩溃模式匹配 | FATAL |
| `tdm_no_collision` | TDM 时隙唯一性 | FAIL |
| `all_nodes_produce_frames` | 传感器节点产生帧 | WARN |
| `coordinator_receives_from_all` | 协调器接收所有传感器数据 | FAIL |
| `fall_detected_by_node_<N>` | 指定节点检测到跌倒 | WARN |
| `frame_rate_above` | 帧率阈值检查 | WARN |
| `max_boot_time_s` | 启动时间阈值 | WARN |
| `no_heap_errors` | 无堆错误 | FAIL |

---

## 4. 关键代码路径与文件引用

### 4.1 工作流文件清单

| 文件 | 行数 | 关键 Job 数量 |
|-----|------|--------------|
| `.github/workflows/cd.yml` | 352 | 6 (pre-deployment, deploy-staging, deploy-production, rollback, post-deployment, notify) |
| `.github/workflows/ci.yml` | 323 | 5 (code-quality, test, performance-test, docker-build, docs) |
| `.github/workflows/security-scan.yml` | 449 | 7 (sast, dependency-scan, container-scan, iac-scan, secret-scan, license-scan, compliance-check) |
| `.github/workflows/firmware-qemu.yml` | 370 | 5 (build-qemu, qemu-test, fuzz-test, nvs-matrix-validate, swarm-test) |
| `.github/workflows/firmware-ci.yml` | 102 | 1 (build) |
| `.github/workflows/desktop-release.yml` | 184 | 3 (build-macos, build-windows, create-release) |
| `.github/workflows/verify-pipeline.yml` | 105 | 1 (verify-determinism) |
| `.github/workflows/update-submodules.yml` | 50 | 1 (update) |

### 4.2 依赖脚本路径

```
scripts/
├── validate_qemu_output.py      # ADR-061: QEMU UART 输出验证器 (415 行)
├── generate_nvs_matrix.py       # ADR-061: NVS 测试矩阵生成器 (432 行)
├── qemu_swarm.py                # ADR-062: QEMU Swarm 编排器 (1000+ 行)
├── swarm_health.py              # ADR-062: Swarm 健康检查库 (671 行)
├── qemu-esp32s3-test.sh         # ADR-061: QEMU 测试运行脚本 (212 行)
└── swarm_presets/
    ├── ci_matrix.yaml           # CI 优化配置（3节点，30秒）
    ├── standard.yaml            # 标准配置（3节点，60秒）
    ├── smoke.yaml               # 冒烟测试配置
    ├── heterogeneous.yaml       # 异构节点配置
    ├── large_mesh.yaml          # 大规模网格配置
    ├── line_relay.yaml          # 线型中继配置
    └── ring_fault.yaml          # 环形故障测试配置
```

### 4.3 固件相关路径

```
firmware/esp32-csi-node/
├── main/
│   ├── main.c                   # 主入口
│   ├── csi_collector.c/h        # CSI 采集
│   ├── edge_processing.c/h      # 边缘处理
│   ├── nvs_config.c/h           # NVS 配置
│   ├── swarm_bridge.c/h         # Swarm 桥接
│   └── wasm_runtime.c/h         # WASM 运行时
├── sdkconfig.defaults           # 默认配置
├── sdkconfig.qemu               # QEMU 特定配置
└── test/                        # 模糊测试目标
    ├── fuzz_csi_serialize.c
    ├── fuzz_edge_enqueue.c
    └── fuzz_nvs_config.c
```

### 4.4 验证管道路径

```
v1/data/proof/
├── verify.py                    # 管道确定性验证 (533 行)
├── generate_reference_signal.py # 参考信号生成器
├── sample_csi_data.json         # 参考信号数据 (~10MB)
├── sample_csi_meta.json         # 信号元数据
└── expected_features.sha256     # 预期哈希值
```

---

## 5. 依赖与外部交互

### 5.1 外部服务依赖

| 服务 | 用途 | 认证方式 |
|-----|------|---------|
| GitHub Container Registry (ghcr.io) | Docker 镜像存储 | `GITHUB_TOKEN` |
| Slack Webhook | 部署/安全通知 | `SLACK_WEBHOOK_URL`, `SECURITY_SLACK_WEBHOOK_URL` |
| Kubernetes | 应用部署 | `KUBE_CONFIG_DATA_STAGING`, `KUBE_CONFIG_DATA_PRODUCTION` |
| Snyk | 依赖漏洞扫描 | `SNYK_TOKEN` |
| Semgrep | SAST 扫描 | `SEMGREP_APP_TOKEN` |
| GitLeaks | 密钥扫描 | `GITLEAKS_LICENSE` |
| Codecov | 覆盖率报告 | 内置 |

### 5.2 容器镜像依赖

| 镜像 | 用途 | 版本 |
|-----|------|------|
| `espressif/idf` | ESP32 固件构建 | v5.4 |
| `postgres:15` | 测试数据库 | 15 |
| `redis:7` | 测试缓存 | 7 |

### 5.3 工具链依赖

**Python 包**：
- `esptool` - ESP32 闪存工具
- `esp-idf-nvs-partition-gen` - NVS 分区生成
- `bandit`, `safety`, `semgrep` - 安全扫描
- `black`, `flake8`, `mypy` - 代码质量
- `pytest`, `pytest-cov`, `pytest-xdist` - 测试
- `locust` - 性能测试

**系统工具**：
- `qemu-system-xtensa` - ESP32 模拟器
- `kubectl` v1.28.0 - Kubernetes 控制
- `docker buildx` - 多架构构建
- `clang` - 模糊测试编译

### 5.4 项目内部依赖

```
.github/workflows/
    ├── ci.yml ───────────────────────┐
    │                                  │
    ▼                                  │
cd.yml (依赖 CI 成功)                 │
    │                                  │
    ▼                                  │
firmware-qemu.yml ◄──────────────────┘
(依赖 ci.yml 构建的固件)

verify-pipeline.yml ──► v1/data/proof/verify.py
                   ──► v1/src/core/csi_processor.py
                   ──► v1/src/hardware/csi_extractor.py
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 位置 | 级别 | 描述 |
|-----|------|------|------|
| Base64 编码的 Kubeconfig | `cd.yml` | **高** | `KUBE_CONFIG_DATA` 使用 base64 编码存储，虽为 GitHub Secrets 但仍存在泄露风险 |
| 继续执行的安全扫描 | `ci.yml`, `security-scan.yml` | 中 | `continue-on-error: true` 可能导致安全漏洞被忽略 |
| 无签名验证的 WASM | `generate_nvs_matrix.py` | 中 | `wasm-unsigned` 配置允许无签名 WASM 执行 |

#### 6.1.2 稳定性风险

| 风险 | 位置 | 级别 | 描述 |
|-----|------|------|------|
| QEMU 实验性支持 | `firmware-qemu.yml` | 中 | ESP32-S3 QEMU 支持在 ESP-IDF v5.4 中标记为实验性 |
| 模糊测试超时 | `firmware-qemu.yml` | 低 | 60 秒模糊测试可能无法发现深层问题 |
| 定时任务竞争 | `update-submodules.yml` | 低 | 每 6 小时自动更新可能引入破坏性变更 |

#### 6.1.3 维护风险

| 风险 | 位置 | 级别 | 描述 |
|-----|------|------|------|
| 硬编码版本号 | `desktop-release.yml` | 低 | 默认版本 `0.4.0` 可能忘记更新 |
| 重复断言逻辑 | `qemu_swarm.py`, `swarm_health.py` | 中 | 代码注释承认存在重复，需要重构 |
| 缓存失效 | `firmware-qemu.yml` | 低 | QEMU 构建缓存使用日期组件，可能未及时更新 |

### 6.2 边界条件

#### 6.2.1 资源边界

- **固件大小**：严格限制 1100 KB，当前包含 WASM 运行时 + HTTP 客户端
- **NVS 分区**：固定 24576 字节 (0x6000)
- **QEMU 超时**：90 秒单节点，10 分钟 Swarm 测试
- **闪存大小**：8MB（QEMU 模拟）

#### 6.2.2 网络边界

- **非 root 环境**：CI runner 非 root，TAP 桥接不可用，回退到 SLIRP
- **SLIRP 限制**：节点间无法直接通信，仅能访问 aggregator
- **端口范围**：`aggregator_port + 100 + node_id` 用于端口映射

#### 6.2.3 平台边界

- **桌面构建**：macOS 仅支持 ARM64 + x86_64，Windows 仅 x64
- **容器架构**：仅 linux/amd64 和 linux/arm64
- **QEMU 平台**：仅 Linux 支持完整 TAP/Bridge 网络

### 6.3 改进建议

#### 6.3.1 安全增强

1. **Kubeconfig 轮换机制**
   ```yaml
   # 建议：添加定期轮换提醒工作流
   - name: Check Kubeconfig age
     run: |
       # 如果 kubeconfig 超过 90 天，创建提醒 issue
   ```

2. **强制安全扫描失败阻断**
   ```yaml
   # 建议：关键安全扫描失败时阻断发布
   - name: Security gate
     if: ${{ needs.sast.result == 'failure' }}
     run: exit 1
   ```

3. **SARIF 结果聚合**
   - 当前多个扫描工具分别上传 SARIF，建议统一聚合分析

#### 6.3.2 性能优化

1. **并行化改进**
   ```yaml
   # 建议：firmware-qemu.yml 的矩阵任务可以进一步分片
   strategy:
     max-parallel: 4  # 当前未设置，使用默认值
   ```

2. **缓存优化**
   ```yaml
   # 建议：添加 pip 依赖缓存
   - uses: actions/cache@v4
     with:
       path: ~/.cache/pip
       key: pip-${{ hashFiles('**/requirements.txt') }}
   ```

3. **Docker 层缓存**
   - 当前使用 `type=gha`，可考虑引入 registry 缓存加速跨工作流构建

#### 6.3.3 可维护性改进

1. **断言逻辑统一**
   ```python
   # qemu_swarm.py 注释建议：
   # NOTE: These inline assertions duplicate swarm_health.py. A future refactor
   # should delegate to swarm_health.run_assertions() to avoid divergence.
   ```
   **建议**：将 `run_assertions` 完全委托给 `swarm_health.py`

2. **工作流复用**
   ```yaml
   # 建议：提取公共步骤到可复用工作流
   # .github/workflows/common/setup-python.yml
   # .github/workflows/common/setup-idf.yml
   ```

3. **版本管理自动化**
   ```yaml
   # desktop-release.yml 建议：
   # 从 Cargo.toml 或 package.json 自动读取版本号
   - name: Extract version
     run: |
       VERSION=$(grep '^version' rust-port/Cargo.toml | head -1 | cut -d'"' -f2)
       echo "VERSION=$VERSION" >> $GITHUB_ENV
   ```

#### 6.3.4 监控增强

1. **部署指标收集**
   ```yaml
   # cd.yml 建议：
   - name: Collect deployment metrics
     run: |
       echo "deploy_duration=${{ steps.deploy.outputs.duration }}" >> $GITHUB_STEP_SUMMARY
       echo "rollback_count=${{ steps.rollback.outputs.count }}" >> $GITHUB_STEP_SUMMARY
   ```

2. ** flaky 测试检测**
   ```yaml
   # ci.yml 建议：
   - name: Flaky test detection
     if: failure()
     uses: actions/flaky-tester@v1
   ```

---

## 7. 附录

### 7.1 退出码定义

| 退出码 | 含义 | 使用位置 |
|-------|------|---------|
| 0 | PASS / 成功 | 所有验证脚本 |
| 1 | WARN / 警告 | `validate_qemu_output.py`, `swarm_health.py` |
| 2 | FAIL / 失败 | 同上 |
| 3 | FATAL / 致命错误 | 同上 |
| 124 | 超时 | `timeout` 命令 |

### 7.2 环境变量清单

| 变量 | 定义位置 | 用途 |
|-----|---------|------|
| `REGISTRY` | ci.yml, cd.yml | 容器注册表 |
| `IMAGE_NAME` | ci.yml, cd.yml | 镜像名称 |
| `PYTHON_VERSION` | ci.yml | Python 版本 |
| `NODE_VERSION` | ci.yml | Node.js 版本 |
| `QEMU_PATH` | firmware-qemu.yml | QEMU 二进制路径 |
| `IDF_VERSION` | firmware-qemu.yml | ESP-IDF 版本 |
| `QEMU_REPO` | firmware-qemu.yml | QEMU 源码仓库 |
| `QEMU_BRANCH` | firmware-qemu.yml | QEMU 分支 |
| `CARGO_TERM_COLOR` | desktop-release.yml | Rust 输出着色 |

### 7.3 相关 ADR 文档

- **ADR-001**: Pipeline Determinism Verification (verify-pipeline.yml)
- **ADR-018**: Serialization Protocol (ci.yml docs job)
- **ADR-060**: Channel Override + MAC Filter (generate_nvs_matrix.py)
- **ADR-061**: QEMU Firmware Testing (firmware-qemu.yml)
- **ADR-062**: QEMU Swarm Configurator (firmware-qemu.yml swarm-test)

---

*文档生成时间：2026-04-05*
*研究范围：.github/workflows/ 全部 8 个工作流文件及其直接依赖*
