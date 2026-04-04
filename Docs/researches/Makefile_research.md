# Makefile 研究文档

## 场景与职责

`Makefile` 是 WiFi-DensePose 项目的构建自动化入口，提供统一的命令接口来管理安装、验证、构建和运行等全生命周期操作。作为项目根目录的核心构建文件，它抽象了底层脚本（`install.sh`、`verify`）的复杂性，为开发者提供简洁的命令行接口。

**核心职责：**
- 提供标准化的构建目标（targets）
- 封装 `install.sh` 和 `verify` 脚本的调用
- 支持多配置文件（verify/python/rust/browser/docker/field/full）的安装
- 管理 Rust 工作空间的构建和测试
- 提供开发服务器启动命令

## 功能点目的

### 1. 安装目标（Installation）

| 目标 | 说明 | 对应脚本 |
|------|------|----------|
| `install` | 交互式引导安装 | `./install.sh` |
| `install-verify` | 仅验证环境（~5 MB） | `./install.sh --profile verify --yes` |
| `install-python` | 完整 Python 管道（~500 MB） | `./install.sh --profile python --yes` |
| `install-rust` | Rust 管道（~810x 加速） | `./install.sh --profile rust --yes` |
| `install-browser` | WASM 浏览器部署（~10 MB） | `./install.sh --profile browser --yes` |
| `install-docker` | Docker 部署 | `./install.sh --profile docker --yes` |
| `install-field` | WiFi-Mat 灾难响应套件（~62 MB） | `./install.sh --profile field --yes` |
| `install-full` | 完整安装 | `./install.sh --profile full --yes` |
| `check` | 仅硬件/环境检查 | `./install.sh --check-only` |

**设计意图：**
- 分层安装策略，根据需求选择最小必要组件
- 非交互式安装（`--yes`）用于 CI/CD 自动化
- `check` 目标用于预检，避免不必要的安装

### 2. 验证目标（Verification）

| 目标 | 说明 |
|------|------|
| `verify` | 信任终止开关 - 一键证明重放 |
| `verify-verbose` | 详细模式 - 显示特征统计和多普勒频谱 |
| `verify-audit` | 完整审计 - 验证管道 + 扫描代码库的 mock/random 模式 |

**信任验证机制：**
- 运行 `v1/data/proof/verify.py` 进行 SHA-256 哈希验证
- 对比计算哈希与 `expected_features.sha256` 中的预期值
- 扫描生产代码中是否包含 `np.random.rand` 等随机生成器调用

### 3. Rust 构建目标

| 目标 | 说明 | 命令 |
|------|------|------|
| `build-rust` | 构建 Rust 工作空间（release） | `cargo build --release` |
| `build-wasm` | 构建 WASM 包（浏览器） | `wasm-pack build ... --target web` |
| `build-wasm-mat` | 构建带 WiFi-Mat 的 WASM（现场部署） | 添加 `--features mat` |
| `test-rust` | 运行所有 Rust 测试 | `cargo test --workspace` |
| `bench` | 运行信号处理基准测试 | `cargo bench --package wifi-densepose-signal` |

**Rust 工作空间结构：**
```
rust-port/wifi-densepose-rs/
├── Cargo.toml          # 工作空间定义
├── crates/
│   ├── wifi-densepose-core/      # 核心类型和错误处理
│   ├── wifi-densepose-signal/    # 信号处理（~810x 加速）
│   ├── wifi-densepose-api/       # Axum Web API
│   ├── wifi-densepose-wasm/      # WASM 绑定
│   ├── wifi-densepose-mat/       # WiFi-Mat 灾难响应
│   └── ... (共 18+ crates)
```

### 4. 运行目标（Run）

| 目标 | 说明 | 命令 |
|------|------|------|
| `run-api` | 启动 Python API 服务器 | `uvicorn v1.src.api.main:app --host 0.0.0.0 --port 8000` |
| `run-api-dev` | 启动 API（热重载） | 添加 `--reload` |
| `run-viz` | 服务 3D 可视化 | `python3 -m http.server 3000 --directory ui` |
| `run-docker` | 启动 Docker 开发栈 | `docker compose up` |

### 5. 工具目标

| 目标 | 说明 |
|------|------|
| `clean` | 移除构建产物（`.install.log`、Rust target） |
| `help` | 显示帮助信息 |

## 具体技术实现

### 构建系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                         Makefile                             │
├─────────────────────────────────────────────────────────────┤
│  Installation  │  Verification  │  Rust Builds  │  Run     │
├────────────────┼────────────────┼───────────────┼──────────┤
│   install.sh   │    verify      │    cargo      │ uvicorn  │
│   (bash)       │    (bash)      │    (Rust)     │ http.server
└────────────────┴────────────────┴───────────────┴──────────┘
```

### 关键流程

#### 安装流程
```bash
make install
  └── ./install.sh
       ├── Step 1: System Detection (OS, RAM, Disk, GPU)
       ├── Step 2: Toolchain Detection (Python, Rust, Docker, Node)
       ├── Step 3: WiFi Hardware Detection
       ├── Step 4: Profile Selection
       ├── Step 5: Install Dependencies
       ├── Step 6: Build
       └── Step 7: Post-Install Summary
```

#### 验证流程
```bash
make verify
  └── ./verify
       ├── Phase 1: Environment Checks (Python, numpy, scipy)
       ├── Phase 2: Proof Pipeline Replay
       │    └── python v1/data/proof/verify.py
       │         ├── Load sample_csi_data.json
       │         ├── Process through CSIProcessor
       │         ├── Compute SHA-256 hash
       │         └── Compare with expected_features.sha256
       ├── Phase 3: Production Code Integrity Scan
       └── Final Summary (PASS/FAIL/SKIP)
```

#### Rust 构建流程
```bash
make build-rust
  └── cd rust-port/wifi-densepose-rs && cargo build --release
       └── 编译 18+ crates，生成:
            ├── wifi-densepose-cli (二进制)
            ├── wifi-densepose-api (二进制)
            └── *.rlib (库文件)
```

### 数据结构

#### 安装配置（来自 install.sh）
```bash
# 硬件检测结果
HAS_PYTHON=false; PYTHON_CMD=""
HAS_RUST=false; RUST_VERSION=""
HAS_CARGO=false
HAS_WASM_PACK=false
HAS_DOCKER=false
HAS_WIFI=false; WIFI_IFACE=""
HAS_GPU=false; GPU_INFO=""

# 系统信息
OS_TYPE=""      # linux/macos/other
OS_RELEASE=""   # 发行版信息
ARCH=""         # x86_64/aarch64
TOTAL_RAM_MB=0
DISK_FREE_MB=0
```

#### 验证配置（来自 verify）
```bash
PROOF_DIR="${SCRIPT_DIR}/v1/data/proof"
VERIFY_PY="${PROOF_DIR}/verify.py"
V1_SRC="${SCRIPT_DIR}/v1/src"

# 退出码
0 = PASS   # 哈希匹配
1 = FAIL   # 哈希不匹配或错误
2 = SKIP   # 无预期哈希文件
```

#### CSI 处理配置（来自 verify.py）
```python
PROCESSOR_CONFIG = {
    "sampling_rate": 100,
    "window_size": 56,
    "overlap": 0.5,
    "noise_threshold": -60,
    "human_detection_threshold": 0.8,
    "smoothing_factor": 0.9,
    "max_history_size": 500,
    "enable_preprocessing": True,
    "enable_feature_extraction": True,
    "enable_human_detection": True,
}
VERIFICATION_FRAME_COUNT = 100  # 处理前 100 帧
```

### 信号处理管道

```
sample_csi_data.json
       │
       ▼
┌─────────────────┐
│  CSIData        │  (v1/src/hardware/csi_extractor.py)
│  - amplitude    │
│  - phase        │
│  - timestamp    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preprocess     │  (csi_processor.py:preprocess_csi_data)
│  - noise removal│
│  - Hamming win  │
│  - normalize    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Extract Features│ (csi_processor.py:extract_features)
│  - amplitude_mean│
│  - amplitude_var │
│  - phase_diff    │
│  - correlation   │
│  - doppler_shift │  ← scipy.fft
│  - psd           │  ← scipy.fft
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  SHA-256 Hash   │  (verify.py:compute_pipeline_hash)
└─────────────────┘
```

## 关键代码路径与文件引用

### 直接调用链

```
Makefile
├── install → install.sh
│   ├── 检测系统 → uname, sw_vers, /proc/meminfo
│   ├── 检测工具链 → python3, rustc, cargo, docker
│   ├── 检测 WiFi → /proc/net/wireless, iwconfig, airport
│   └── 构建 → cargo build, pip install
│
├── verify → verify
│   └── python v1/data/proof/verify.py
│       ├── src.hardware.csi_extractor.CSIData
│       └── src.core.csi_processor.CSIProcessor
│
├── build-rust → cargo
│   └── rust-port/wifi-densepose-rs/Cargo.toml
│       └── 18+ crates
│
└── run-api → uvicorn
    └── v1/src/api/main.py
```

### 核心依赖文件

| 文件 | 类型 | 说明 |
|------|------|------|
| `install.sh` | Bash 脚本 | 安装主逻辑，1080 行 |
| `verify` | Bash 脚本 | 验证主逻辑，220 行 |
| `v1/data/proof/verify.py` | Python | 管道验证实现，533 行 |
| `v1/src/core/csi_processor.py` | Python | CSI 处理核心，467 行 |
| `v1/src/hardware/csi_extractor.py` | Python | CSI 数据提取 |
| `rust-port/wifi-densepose-rs/Cargo.toml` | Rust | 工作空间定义 |
| `pyproject.toml` | Python | Python 项目配置 |
| `requirements.txt` | Python | 依赖列表 |

### RVF 容器大小参考

```
IoT (ESP32):        ~0.7 MB  (int4 量化)
Browser (Chrome):   ~10 MB   (int8 量化)
Mobile (WebView):   ~6 MB    (int8 量化)
Field (Disaster):   ~62 MB   (fp16 权重)
```

## 依赖与外部交互

### 系统依赖

| 依赖 | 用途 | 检测方式 |
|------|------|----------|
| Python 3.8+ | Python 管道 | `command -v python3` |
| Rust/Cargo | Rust 管道 | `command -v rustc` |
| Node.js/npm | WASM 构建 | `command -v node` |
| Docker | 容器部署 | `command -v docker` |
| OpenBLAS | 信号处理 | `pkg-config --exists openblas` |
| WiFi 接口 | 实时感知 | `/proc/net/wireless` |

### Python 包依赖

```
numpy>=1.24.0      # 数组计算
scipy>=1.11.0      # FFT, 信号处理
torch>=2.1.0       # 神经网络
fastapi>=0.104.0   # API 框架
uvicorn>=0.24.0    # ASGI 服务器
```

### Rust Crate 依赖（工作空间）

```toml
[workspace.dependencies]
ndarray = "0.15"           # 多维数组
rustfft = "6.1"            # FFT 实现
axum = "0.7"               # Web 框架
tch = "0.14"               # PyTorch 绑定
wasm-bindgen = "0.2"       # WASM 绑定
```

### 外部服务交互

```
make run-api
    └── uvicorn
         └── FastAPI
              ├── PostgreSQL (可选)
              ├── Redis (可选)
              └── Prometheus (可选)

make run-docker
    └── docker compose
         ├── Postgres
         ├── Redis
         ├── Prometheus
         └── Grafana
```

## 风险、边界与改进建议

### 风险

1. **平台兼容性风险**
   - `install.sh` 使用 Bash 特定语法（`[[`, `&>`, `read -rp`）
   - macOS 默认 Bash 3.2 可能不支持某些特性
   - **缓解**: 已使用 `#!/usr/bin/env bash`，建议添加 `set -euo pipefail` 检查

2. **网络依赖风险**
   - `npx @claude-flow/cli@latest` 需要网络
   - `cargo build` 需要 crates.io
   - `pip install` 需要 PyPI
   - **缓解**: 提供离线安装模式，支持本地缓存

3. **资源消耗风险**
   - `install-full` 可能需要 >5GB 磁盘空间
   - Rust 编译需要大量内存
   - **缓解**: 分层安装，文档明确说明资源需求

4. **硬件检测误判**
   - WiFi 检测依赖 `/proc/net/wireless`，某些发行版可能不存在
   - GPU 检测仅支持 NVIDIA 和 Apple Metal
   - **缓解**: 添加更多检测方法，提供手动覆盖选项

### 边界

1. **操作系统支持**
   - 主要支持 Linux 和 macOS
   - Windows 支持有限（需 WSL）

2. **架构支持**
   - x86_64 和 aarch64 已测试
   - 其他架构可能需要额外配置

3. **Python 版本**
   - 要求 Python 3.9+
   - 不支持 Python 2

4. **Rust 版本**
   - 要求较新的 Rust 版本（Edition 2021）
   - 某些 crate 需要 nightly

### 改进建议

1. **添加 CI/CD 目标**
   ```makefile
   ci-test:
       @make install-verify
       @make verify
       @make test-rust
   
   ci-build:
       @make build-rust
       @make build-wasm
   ```

2. **添加日志目标**
   ```makefile
   logs:
       @tail -f .install.log
   
   debug:
       @cat .install.log | grep -E "(FAIL|ERROR|WARN)"
   ```

3. **添加清理目标细化**
   ```makefile
   clean-rust:
       cd rust-port/wifi-densepose-rs && cargo clean
   
   clean-python:
       find . -type d -name __pycache__ -exec rm -rf {} +
       rm -rf .pytest_cache .mypy_cache
   
   clean-all: clean clean-rust clean-python
   ```

4. **添加健康检查目标**
   ```makefile
   health-check:
       @curl -f http://localhost:8000/health || echo "API not running"
       @docker ps --filter "name=wifi-densepose" || echo "No containers"
   ```

5. **改进帮助系统**
   ```makefile
   help-%:
       @grep -A5 "^$*:" Makefile | head -6
   ```

6. **并行构建支持**
   ```makefile
   .PHONY: build-all
   build-all: build-rust build-wasm
       @echo "All builds complete"
   ```

7. **版本锁定**
   - 在 `requirements.txt` 中使用精确版本
   - 在 `Cargo.toml` 中定期更新并锁定依赖
   - 提供 `requirements-dev.txt` 用于开发

8. **文档生成目标**
   ```makefile
   docs:
       cd docs && make html
   
   docs-serve:
       cd docs/_build/html && python3 -m http.server 8080
   ```
