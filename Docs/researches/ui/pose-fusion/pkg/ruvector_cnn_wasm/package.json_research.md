# package.json 研究文档

## 文件信息
- **路径**: `ui/pose-fusion/pkg/ruvector_cnn_wasm/package.json`
- **大小**: 548 bytes
- **类型**: NPM 包配置文件
- **生成方式**: wasm-pack 构建自动生成

---

## 场景与职责

### 定位
此 `package.json` 是 RuVector CNN WASM 模块的浏览器端包配置文件，位于 `ui/pose-fusion/pkg/ruvector_cnn_wasm/` 目录下。该目录包含由 wasm-pack 从 Rust 源码编译生成的完整 WASM 绑定包。

### 核心职责
1. **包元数据声明**: 定义模块名称、版本、许可证、仓库信息
2. **模块类型标识**: 声明 `"type": "module"` 表示 ES Module 格式
3. **入口点配置**: 指定 `main` 字段指向 `ruvector_cnn_wasm.js`
4. **文件清单**: 列出发布时包含的 WASM 二进制和 JS 绑定文件
5. **副作用声明**: 标记 `./snippets/*` 为副作用代码（wasm-bindgen 生成的辅助代码）

---

## 功能点目的

### 1. 包身份标识
```json
{
  "name": "ruvector-cnn-wasm",
  "version": "0.1.0",
  "description": "WASM bindings for ruvector-cnn - CNN feature extraction for image embeddings"
}
```
- **name**: 遵循 npm 命名规范，使用 kebab-case
- **version**: 0.1.0 表示早期开发版本
- **description**: 明确说明用途——CNN 图像特征提取的 WASM 绑定

### 2. 双许可证策略
```json
"license": "MIT OR Apache-2.0"
```
- 采用 Rust 生态常见的双许可证模式
- 允许用户选择 MIT（宽松）或 Apache-2.0（专利保护）条款

### 3. 模块系统配置
```json
"type": "module",
"main": "ruvector_cnn_wasm.js"
```
- 强制使用 ES Module 而非 CommonJS
- 与现代浏览器原生模块系统兼容
- 入口文件由 wasm-bindgen 生成

### 4. 文件分发控制
```json
"files": [
  "ruvector_cnn_wasm_bg.wasm",
  "ruvector_cnn_wasm.js"
]
```
- 仅包含运行时必需的两个核心文件
- WASM 二进制 (~150KB) 包含编译后的 Rust CNN 代码
- JS 胶水代码 (~27KB) 提供浏览器 API 绑定

### 5. 副作用声明
```json
"sideEffects": ["./snippets/*"]
```
- 告知打包工具（Webpack/Rollup）snippets 目录包含副作用代码
- 防止 tree-shaking 误删 wasm-bindgen 生成的辅助模块

### 6. 关键词标签
```json
"keywords": ["cnn", "embeddings", "wasm", "simd", "machine-learning"]
```
- 便于 npm 搜索发现
- 突出核心技术特性：SIMD 加速、机器学习、CNN

---

## 具体技术实现

### 构建流程关联
该文件由 `ui/pose-fusion/build.sh` 脚本调用 wasm-pack 生成：

```bash
wasm-pack build "$VENDOR_DIR/crates/ruvector-cnn-wasm" \
  --target web \
  --out-dir "$OUT_DIR" \
  --no-typescript
```

参数说明：
- `--target web`: 生成浏览器兼容的 ES Module 格式
- `--no-typescript`: 不生成 .d.ts 类型定义文件（项目使用纯 JS）

### 运行时加载机制
在 `cnn-embedder.js` 中，该包通过动态导入加载：

```javascript
const mod = await import(`${wasmPath}/ruvector_cnn_wasm.js`);
await mod.default();  // 初始化 WASM 模块
const config = new mod.EmbedderConfig();
config.input_size = this.inputSize;
config.embedding_dim = this.embeddingDim;
config.normalize = this.normalize;
this.wasmEmbedder = new mod.WasmCnnEmbedder(config);
```

---

## 关键代码路径与文件引用

### 被调用方（调用此包的代码）
| 文件 | 调用方式 | 用途 |
|------|----------|------|
| `ui/pose-fusion/js/cnn-embedder.js` | `import(`${wasmPath}/ruvector_cnn_wasm.js`)` | 备用 WASM 加载路径（当 ruvector-attention 不可用时） |
| `ui/pose-fusion/build.sh` | wasm-pack 生成 | 构建脚本输出目录 |

### 同目录依赖文件
| 文件 | 关系 | 说明 |
|------|------|------|
| `ruvector_cnn_wasm.js` | 主入口 | 由 `main` 字段指向的 JS 绑定文件 |
| `ruvector_cnn_wasm_bg.wasm` | 二进制依赖 | WASM 模块本体，由 JS 代码动态加载 |
| `snippets/` | 副作用模块 | wasm-bindgen 生成的辅助代码片段 |

### 上游源码位置（构建来源）
根据 `build.sh` 中的路径：
```bash
VENDOR_DIR="$SCRIPT_DIR/../../vendor/ruvector"
wasm-pack build "$VENDOR_DIR/crates/ruvector-cnn-wasm"
```

但当前 `vendor/ruvector/` 目录为空（可能是子模块未初始化），实际构建需要：
- Rust 源码 crate: `vendor/ruvector/crates/ruvector-cnn-wasm`
- 依赖 `ruvector-cnn` crate 的核心 CNN 实现

---

## 依赖与外部交互

### 运行时依赖
| 依赖 | 类型 | 说明 |
|------|------|------|
| WebAssembly API | 浏览器原生 | `WebAssembly.instantiateStreaming` 等 |
| ES Module 系统 | 浏览器原生 | `import`/`export` 语法 |
| FinalizationRegistry | 浏览器原生 | 用于 WASM 对象自动内存回收 |

### 无 NPM 依赖
该包是零依赖的纯 WASM 绑定包，所有功能通过：
1. 浏览器原生 WebAssembly API
2. wasm-bindgen 生成的胶水代码
3. 内联的 TextEncoder/TextDecoder 等工具函数

---

## 风险、边界与改进建议

### 当前风险

#### 1. 版本管理风险
```json
"version": "0.1.0"
```
- 版本号长期停留在 0.1.0，无法通过 semver 追踪 API 变更
- 建议：建立自动化版本递增机制（与 git tag 同步）

#### 2. 缺失类型定义
```bash
--no-typescript
```
- 项目禁用了 TypeScript 定义生成
- 现代 IDE 无法提供智能提示和类型检查
- 建议：保留 .d.ts 文件供开发时使用（即使运行时不用）

#### 3. vendor 目录为空
```bash
$ ls vendor/ruvector/
# 空目录
```
- 源码缺失导致无法重新构建
- 可能是 git 子模块未初始化：
  ```bash
  git submodule update --init --recursive
  ```

#### 4. 硬编码路径依赖
```javascript
// cnn-embedder.js 第 105 行
const mod = await import(`${wasmPath}/ruvector_cnn_wasm.js`);
```
- 动态导入路径在打包工具中可能处理不当
- 建议：使用标准导入语法 `import * as mod from './pkg/...'`

### 边界条件

#### 浏览器兼容性
| 特性 | 最低版本 | 降级策略 |
|------|----------|----------|
| WebAssembly | Chrome 57, Firefox 52 | 使用 JS fallback（cnn-embedder.js 已实现） |
| ES Modules | Chrome 61, Firefox 60 | 需要构建时转译 |
| SIMD128 | Chrome 91, Firefox 89 | 自动降级到标量实现 |
| FinalizationRegistry | Chrome 84, Firefox 79 | 使用空实现（内存泄漏风险） |

#### 文件大小约束
- WASM 二进制需通过 gzip/brotli 压缩传输
- 当前未配置 `files` 字段包含压缩版本

### 改进建议

#### 1. 添加 exports 字段（Node.js 兼容性）
```json
{
  "exports": {
    ".": {
      "import": "./ruvector_cnn_wasm.js",
      "types": "./ruvector_cnn_wasm.d.ts"
    }
  }
}
```

#### 2. 启用类型定义生成
修改 `build.sh`：
```bash
# 移除 --no-typescript 或添加条件判断
wasm-pack build ...  # 保留 TypeScript 定义
```

#### 3. 添加引擎要求
```json
{
  "engines": {
    "node": ">=16.0.0"
  },
  "browser": ">=Chrome 91, >=Firefox 89"
}
```

#### 4. 集成到 CI/CD
- 在 GitHub Actions 中添加 wasm-pack 构建步骤
- 验证 vendor 子模块已正确初始化

#### 5. 考虑使用 import.meta.url 优化加载
```javascript
// 在生成的 JS 中使用相对路径
const wasmUrl = new URL('ruvector_cnn_wasm_bg.wasm', import.meta.url);
```

---

## 相关 ADR

- **ADR-058**: Dual-Modal WASM Browser Pose Estimation — 定义了该 WASM 模块在双模态姿态估计中的角色
- 该包是 ADR-058 架构中的核心组件，提供 CNN 特征提取能力
