# build.sh 深度研究文档

**研究对象**: `ui/pose-fusion/build.sh`  
**研究范围**: 代码、脚本、配置、测试及实现上下文  
**执行器**: kimi (k2p5)  
**文档版本**: 1.0  

---

## 1. 场景与职责

### 1.1 定位与用途

`build.sh` 是 RuView 项目 **双模态姿态估计演示 (Dual-Modal Pose Estimation Demo)** 的构建脚本，专门负责编译生成 WebAssembly (WASM) 模块，使浏览器能够运行高性能的 CNN 特征提取器。

该脚本服务于 **pose-fusion** 子系统，这是一个结合视频 (Video) 和 WiFi CSI (Channel State Information) 信号进行人体姿态估计的演示应用。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| WASM 编译 | 调用 `wasm-pack` 将 Rust 代码编译为浏览器可用的 WASM 模块 |
| 输出管理 | 将编译产物输出到指定目录 `pkg/ruvector_cnn_wasm/` |
| 版本控制适配 | 删除 `.gitignore` 以允许将构建产物提交到 GitHub Pages |
| 构建报告 | 输出 WASM 和 JS 文件的体积统计 |

### 1.3 使用场景

```bash
# 典型使用流程
cd ui/pose-fusion
./build.sh

# 然后启动本地服务器进行测试
cd .. && python3 -m http.server 8080
# 访问 http://localhost:8080/pose-fusion.html
```

---

## 2. 功能点目的

### 2.1 功能拆解

```bash
#!/bin/bash
# Build WASM packages for the dual-modal pose estimation demo.
# Requires: wasm-pack (cargo install wasm-pack)
#
# Usage: ./build.sh
#
# Output: pkg/ruvector_cnn_wasm/ — WASM CNN embedder for browser

set -e  # 严格模式：任何命令失败立即退出

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"  # 脚本所在目录
VENDOR_DIR="$SCRIPT_DIR/../../vendor/ruvector"  # Rust 源码路径
OUT_DIR="$SCRIPT_DIR/pkg/ruvector_cnn_wasm"     # 输出目录

echo "Building ruvector-cnn-wasm..."
wasm-pack build "$VENDOR_DIR/crates/ruvector-cnn-wasm" \
  --target web \
  --out-dir "$OUT_DIR" \
  --no-typescript

# Remove .gitignore so we can commit the build output for GitHub Pages
rm -f "$OUT_DIR/.gitignore"

echo ""
echo "Build complete!"
echo "  WASM: $(du -sh "$OUT_DIR/ruvector_cnn_wasm_bg.wasm" | cut -f1)"
echo "  JS:   $(du -sh "$OUT_DIR/ruvector_cnn_wasm.js" | cut -f1)"
echo ""
echo "Serve the demo: cd $SCRIPT_DIR/.. && python3 -m http.server 8080"
echo "Open: http://localhost:8080/pose-fusion.html"
```

### 2.2 关键参数解析

| 参数 | 值 | 目的 |
|------|-----|------|
| `--target web` | web | 生成浏览器兼容的 ESM 模块，使用 `fetch()` 加载 WASM |
| `--out-dir` | `pkg/ruvector_cnn_wasm` | 指定输出路径，与 JS 代码中的导入路径一致 |
| `--no-typescript` | - | 不生成 TypeScript 定义文件，简化构建产物 |

### 2.3 设计决策

1. **删除 `.gitignore`**: 允许将预编译的 WASM 产物提交到版本控制，便于直接部署到 GitHub Pages 而无需在 CI 中安装 Rust 工具链
2. **使用 `set -e`**: 确保构建失败时脚本立即退出，避免使用不完整的构建产物
3. **体积报告**: 帮助开发者监控 WASM 包大小，及时发觉体积膨胀问题

---

## 3. 具体技术实现

### 3.1 构建流程

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Rust 源码      │     │  wasm-pack build │     │  WASM + JS 胶水 │
│  (ruvector-cnn) │ ──▶ │  --target web    │ ──▶ │  代码           │
│                 │     │                  │     │                 │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                                          │
                                                          ▼
                                                 ┌─────────────────┐
                                                 │  pkg/ruvector_  │
                                                 │  cnn_wasm/      │
                                                 └─────────────────┘
```

### 3.2 数据结构

#### 3.2.1 输入配置 (EmbedderConfig)

```javascript
// 由 wasm-bindgen 生成的 JS 绑定
export class EmbedderConfig {
    get embedding_dim()  // 输出嵌入维度 (默认 128)
    get input_size()     // 输入图像尺寸 (默认 56x56)
    get normalize()      // 是否 L2 归一化
}
```

#### 3.2.2 输出嵌入向量

```javascript
// Float32Array，长度为 embedding_dim (默认 128)
// 用于双模态融合 (视频嵌入 + CSI 嵌入)
```

### 3.3 命令详解

#### wasm-pack 构建命令

```bash
wasm-pack build \
  "$VENDOR_DIR/crates/ruvector-cnn-wasm" \
  --target web \
  --out-dir "$OUT_DIR" \
  --no-typescript
```

**内部执行流程**:
1. 调用 `cargo build --target wasm32-unknown-unknown`
2. 运行 `wasm-bindgen` 生成 JS 胶水代码
3. 可选: 运行 `wasm-opt` 优化 WASM 体积

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图

```
build.sh
    │
    ├──▶ ../../vendor/ruvector/crates/ruvector-cnn-wasm/
    │       └── (Rust 源码 - 当前为空目录)
    │
    └──▶ pkg/ruvector_cnn_wasm/
            ├── ruvector_cnn_wasm.js       # JS 胶水代码
            ├── ruvector_cnn_wasm_bg.wasm  # WASM 二进制
            └── package.json               # NPM 包配置
```

### 4.2 运行时调用链

```
ui/pose-fusion.html
    │
    ├──▶ pose-fusion/js/main.js
    │       │
    │       ├──▶ cnn-embedder.js
    │       │       │
    │       │       ├──▶ (首选) ruvector-attention/ruvector_attention_browser.js
    │       │       │       └── 6 种注意力机制 (Flash/MHA/Hyperbolic/Linear/MoE/L+G)
    │       │       │
    │       │       └──▶ (降级) ruvector_cnn_wasm.js (本脚本构建)
    │       │               └── WasmCnnEmbedder.extract()
    │       │
    │       ├──▶ fusion-engine.js
    │       ├──▶ pose-decoder.js
    │       └──▶ canvas-renderer.js
    │
    └──▶ pose-fusion/css/style.css
```

### 4.3 关键文件清单

| 文件路径 | 类型 | 说明 |
|----------|------|------|
| `build.sh` | Shell 脚本 | 本研究对象 |
| `pkg/ruvector_cnn_wasm/ruvector_cnn_wasm.js` | JS 绑定 | wasm-bindgen 生成的胶水代码 |
| `pkg/ruvector_cnn_wasm/ruvector_cnn_wasm_bg.wasm` | WASM 二进制 | 编译后的 Rust 代码 |
| `pkg/ruvector_cnn_wasm/package.json` | NPM 配置 | 包元数据 |
| `js/cnn-embedder.js` | JS 模块 | CNN 特征提取器，负责加载 WASM |
| `js/main.js` | JS 模块 | 主程序入口 |
| `pose-fusion.html` | HTML | 演示页面 |

### 4.4 WASM 模块接口

```javascript
// 由 build.sh 构建的 WASM 模块暴露的 API
export class WasmCnnEmbedder {
    constructor(config: EmbedderConfig)
    extract(image_data: Uint8Array, width: number, height: number): Float32Array
    cosine_similarity(a: Float32Array, b: Float32Array): number
    get embedding_dim(): number
}

export class EmbedderConfig {
    constructor()
    set embedding_dim(dim: number)
    set input_size(size: number)
    set normalize(norm: boolean)
}

export class SimdOps {
    static dot_product(a: Float32Array, b: Float32Array): number
    static l2_normalize(data: Float32Array): Float32Array
    static relu(data: Float32Array): Float32Array
    static relu6(data: Float32Array): Float32Array
}

export class LayerOps {
    static batch_norm(input, gamma, beta, mean, _var, epsilon): Float32Array
    static global_avg_pool(input, height, width, channels): Float32Array
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 类型 | 用途 | 安装方式 |
|------|------|------|----------|
| `wasm-pack` | 构建工具 | Rust → WASM 编译 | `cargo install wasm-pack` |
| `wasm-bindgen` | 库 | JS/WASM 绑定生成 | 通过 Cargo.toml 依赖 |
| `wasm32-unknown-unknown` | 目标三元组 | WASM 编译目标 | `rustup target add wasm32-unknown-unknown` |

### 5.2 上游依赖 (Rust 源码)

```
vendor/ruvector/
└── crates/
    └── ruvector-cnn-wasm/          # build.sh 的编译目标
        ├── Cargo.toml              # Rust 包配置
        ├── src/
        │   └── lib.rs              # Rust 源码入口
        └── pkg/                    # wasm-pack 默认输出
```

**注意**: 当前 `vendor/ruvector/` 目录为空，说明 Rust 源码可能尚未提交或需要从外部仓库获取。

### 5.3 下游消费者

| 消费者 | 文件 | 使用方式 |
|--------|------|----------|
| CnnEmbedder | `js/cnn-embedder.js` | 降级路径，当 ruvector-attention 不可用时使用 |
| main.js | `js/main.js` | 通过 CnnEmbedder 间接使用 |

### 5.4 运行时加载流程

```javascript
// cnn-embedder.js 中的加载逻辑
async tryLoadWasm(wasmPath) {
    // 第一优先: RuVector Attention WASM (功能更完整)
    try {
        const attnBase = new URL('../pkg/ruvector-attention/ruvector_attention_browser.js', import.meta.url).href;
        const mod = await import(attnBase);
        await mod.default();
        // 初始化 6 种注意力机制...
        this.useRuVector = true;
        return true;
    } catch (e) {
        console.log('[CNN] RuVector Attention WASM not available:', e.message);
    }

    // 第二优先: ruvector-cnn-wasm (build.sh 构建的模块)
    try {
        const mod = await import(`${wasmPath}/ruvector_cnn_wasm.js`);
        await mod.default();
        const config = new mod.EmbedderConfig();
        config.input_size = this.inputSize;
        config.embedding_dim = this.embeddingDim;
        config.normalize = this.normalize;
        this.wasmEmbedder = new mod.WasmCnnEmbedder(config);
        return true;
    } catch (e) {
        console.log('[CNN] WASM CNN not available, using JS fallback:', e.message);
        return false;
    }
}
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 源码缺失风险

```
vendor/ruvector/crates/ruvector-cnn-wasm/ 目录为空
```

- **影响**: build.sh 无法实际执行编译，因为缺少 Rust 源码
- **缓解**: 需要补充 Rust 源码或修改脚本从外部仓库拉取

#### 6.1.2 预编译产物依赖

- build.sh 删除 `.gitignore` 的设计意味着依赖预编译的 WASM 文件
- 如果源码更新但忘记重新运行 build.sh，会导致代码与产物不一致

#### 6.1.3 版本锁定缺失

- 脚本未锁定 `wasm-pack` 版本，不同版本可能生成不兼容的绑定代码
- 未指定 Rust 工具链版本

### 6.2 边界条件

| 场景 | 行为 | 备注 |
|------|------|------|
| vendor/ruvector 不存在 | 构建失败 | 需要检查目录存在性 |
| wasm-pack 未安装 | 构建失败 | 错误信息清晰 |
| 输出目录已存在 | 覆盖 | wasm-pack 默认行为 |
| 文件权限不足 | 构建失败 | 需要写权限 |

### 6.3 改进建议

#### 6.3.1 增加前置检查

```bash
#!/bin/bash
set -e

# 建议增加的前置检查
command -v wasm-pack >/dev/null 2>&1 || { echo "Error: wasm-pack not installed. Run: cargo install wasm-pack"; exit 1; }

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
VENDOR_DIR="$SCRIPT_DIR/../../vendor/ruvector"
OUT_DIR="$SCRIPT_DIR/pkg/ruvector_cnn_wasm"

# 检查源码目录
if [ ! -d "$VENDOR_DIR/crates/ruvector-cnn-wasm" ]; then
    echo "Error: Rust source not found at $VENDOR_DIR/crates/ruvector-cnn-wasm"
    echo "Please clone the ruvector repository or ensure source is present."
    exit 1
fi

# 检查 Cargo.toml
if [ ! -f "$VENDOR_DIR/crates/ruvector-cnn-wasm/Cargo.toml" ]; then
    echo "Error: Cargo.toml not found in source directory"
    exit 1
fi

# 原有构建逻辑...
```

#### 6.3.2 增加版本锁定

```bash
# 在脚本头部增加版本要求
WASM_PACK_MIN_VERSION="0.12.0"

# 版本检查函数
check_wasm_pack_version() {
    local version=$(wasm-pack --version | cut -d' ' -f2)
    # 版本比较逻辑...
}
```

#### 6.3.3 增加增量构建支持

```bash
# 检查是否需要重新构建
CARGO_TOML="$VENDOR_DIR/crates/ruvector-cnn-wasm/Cargo.toml"
SRC_DIR="$VENDOR_DIR/crates/ruvector-cnn-wasm/src"
WASM_FILE="$OUT_DIR/ruvector_cnn_wasm_bg.wasm"

if [ -f "$WASM_FILE" ] && \
   [ "$WASM_FILE" -nt "$CARGO_TOML" ] && \
   [ "$WASM_FILE" -nt "$SRC_DIR" ]; then
    echo "WASM build is up to date, skipping..."
    exit 0
fi
```

#### 6.3.4 增加 CI/CD 集成

```yaml
# .github/workflows/build-wasm.yml 建议
name: Build WASM
on:
  push:
    paths:
      - 'vendor/ruvector/**'
      - 'ui/pose-fusion/build.sh'
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust@stable
      - run: cargo install wasm-pack
      - run: cd ui/pose-fusion && ./build.sh
      - uses: actions/upload-artifact@v4
        with:
          name: wasm-build
          path: ui/pose-fusion/pkg/ruvector_cnn_wasm/
```

#### 6.3.5 与主注意力模块的整合

当前系统同时存在两个 WASM 模块:
1. `ruvector-attention` (功能完整，6 种注意力机制)
2. `ruvector-cnn-wasm` (本脚本构建，基础 CNN)

**建议**: 考虑统一为单一 WASM 模块，或明确两者的使用场景边界，避免维护负担。

### 6.4 监控指标

建议增加的构建监控:

| 指标 | 说明 | 阈值建议 |
|------|------|----------|
| WASM 体积 | `ruvector_cnn_wasm_bg.wasm` 大小 | < 500KB |
| JS 胶水体积 | `ruvector_cnn_wasm.js` 大小 | < 100KB |
| 构建时间 | wasm-pack 执行时间 | < 60s |
| 内存使用 | 编译时峰值内存 | < 2GB |

---

## 7. 附录

### 7.1 相关 ADR 参考

- ADR-018: CSI Frame Format (影响 `csi-simulator.js` 的数据解析)

### 7.2 浏览器兼容性

| 特性 | 最低版本 | 说明 |
|------|----------|------|
| WebAssembly | Chrome 57, Firefox 52, Safari 11 | 必需 |
| ES Modules | Chrome 61, Firefox 60, Safari 10.1 | 必需 |
| WASM Streaming | Chrome 61, Firefox 58 | 性能优化 |

### 7.3 调试技巧

```bash
# 检查 WASM 模块导出
wasm2wat pkg/ruvector_cnn_wasm/ruvector_cnn_wasm_bg.wasm | head -100

# 检查 WASM 体积构成
du -sh pkg/ruvector_cnn_wasm/*

# 浏览器控制台调试
# 在 main.js 中设置: localStorage.debug = 'pose-fusion:*'
```

---

*文档结束*
