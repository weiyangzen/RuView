# GitHub Actions Workflow: desktop-release.yml - Desktop Release

## 场景与职责

本工作流负责构建和发布**RuView Desktop**跨平台桌面应用程序。这是一个基于Tauri框架的Rust+前端技术栈桌面应用，支持macOS（Apple Silicon和Intel）以及Windows平台的自动构建和发布。

**核心职责：**
1. 多平台桌面应用自动构建（macOS arm64/x64, Windows x64）
2. Tauri应用签名和打包
3. 自动创建GitHub Release并上传构建产物
4. 支持手动触发和标签触发两种模式

## 功能点目的

### 1. macOS构建（build-macos Job）
- **双架构支持**：同时构建Apple Silicon (aarch64) 和 Intel (x86_64) 版本
- **前端构建**：Node.js/npm构建前端资源
- **Tauri构建**：Rust/Tauri CLI构建原生应用
- **代码签名**：使用Ed25519密钥进行应用签名
- **产物打包**：生成.zip格式的应用包

### 2. Windows构建（build-windows Job）
- **MSI安装包**：生成Windows Installer安装包
- **NSIS安装包**：生成可执行安装程序
- **前端构建**：与macOS相同的前端构建流程
- **Tauri构建**：Windows原生应用构建

### 3. Release创建（create-release Job）
- **产物收集**：下载所有平台构建产物
- **Release创建**：使用softprops/action-gh-release创建Release
- **自动文档生成**：生成包含下载链接和安装说明的Release Notes

## 具体技术实现

### 关键流程

```
触发条件（desktop-v*标签或手动）
    ↓
并行构建
├── macOS (aarch64) ──→ zip包
├── macOS (x86_64) ──→ zip包
└── Windows ──→ MSI + NSIS
    ↓
创建Release
├── 收集所有产物
├── 生成Release Notes
└── 上传产物
```

### 数据结构

**构建矩阵：**
```yaml
strategy:
  matrix:
    target: [aarch64-apple-darwin, x86_64-apple-darwin]
```

**架构映射：**
| target | 架构名称 | 产物文件名 |
|--------|----------|------------|
| aarch64-apple-darwin | arm64 | RuView-Desktop-*-macos-arm64.zip |
| x86_64-apple-darwin | x64 | RuView-Desktop-*-macos-x64.zip |

**目录结构：**
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/
├── ui/                    # 前端代码
│   ├── package.json
│   └── ...
├── src/                   # Rust源码
└── target/                # 构建输出
    ├── release/
    │   └── bundle/
    │       ├── macos/     # macOS产物
    │       ├── msi/       # Windows MSI
    │       └── nsis/      # Windows NSIS
```

### 关键命令

**前端构建：**
```bash
cd rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui
npm ci
npm run build
```

**Tauri CLI安装：**
```bash
cargo install tauri-cli --version "^2.0.0"
```

**macOS构建：**
```bash
cd rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop
cargo tauri build --target ${{ matrix.target }}
```

**macOS打包：**
```bash
cd rust-port/wifi-densepose-rs/target/${{ matrix.target }}/release/bundle/macos
zip -r "RuView-Desktop-${VERSION}-macos-${ARCH}.zip" "RuView Desktop.app"
```

**Windows构建：**
```bash
cd rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop
cargo tauri build
```

**产物上传：**
```yaml
- uses: actions/upload-artifact@v4
  with:
    name: ruview-macos-${{ steps.arch.outputs.arch }}
    path: rust-port/wifi-densepose-rs/target/*/release/bundle/macos/*.zip
```

## 关键代码路径与文件引用

### 工作流文件
- `.github/workflows/desktop-release.yml` - 本工作流定义（184行）

### Tauri项目结构
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/` - Tauri桌面应用主目录
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/` - 前端代码
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/Cargo.toml` - Rust项目配置
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/tauri.conf.json` - Tauri配置

### 使用的GitHub Actions
- `actions/checkout@v4` - 代码检出
- `actions/setup-node@v4` - Node.js环境
- `dtolnay/rust-toolchain@stable` - Rust工具链
- `actions/upload-artifact@v4` - 构建产物上传
- `actions/download-artifact@v4` - 构建产物下载
- `softprops/action-gh-release@v2` - Release创建

### 产物输出路径
| 平台 | 产物类型 | 路径 |
|------|----------|------|
| macOS arm64 | .zip | target/aarch64-apple-darwin/release/bundle/macos/*.zip |
| macOS x64 | .zip | target/x86_64-apple-darwin/release/bundle/macos/*.zip |
| Windows | .msi | target/release/bundle/msi/*.msi |
| Windows | .exe | target/release/bundle/nsis/*.exe |

## 依赖与外部交互

### Secrets依赖
| Secret | 用途 |
|--------|------|
| TAURI_SIGNING_PRIVATE_KEY | Tauri应用签名私钥 |
| TAURI_SIGNING_PRIVATE_KEY_PASSWORD | 私钥密码 |
| GITHUB_TOKEN | Release创建和产物上传 |

### 外部服务
- **GitHub Releases** - 发布托管
- **crates.io** - Rust依赖下载
- **npm registry** - Node.js依赖下载

### 触发条件
| 事件 | 说明 |
|------|------|
| push tags desktop-v* | 自动触发桌面版本发布 |
| workflow_dispatch | 手动触发，可指定版本号和是否附加到现有Release |

### 版本处理
```yaml
# 优先级：手动输入 > 标签提取 > 默认值
version: ${{ github.event.inputs.version || '0.4.0' }}
tag_name: ${{ github.event.inputs.attach_to_existing || format('desktop-v{0}', version) }}
```

## 风险、边界与改进建议

### 当前风险

1. **签名密钥安全**
   - Tauri签名私钥存储在GitHub Secrets中，泄露风险
   - 建议：使用硬件安全模块(HSM)或云密钥管理服务

2. **macOS公证缺失**
   - 当前未配置Apple Developer ID公证，用户可能遇到Gatekeeper警告
   - 建议：集成`notarytool`进行应用公证

3. **Windows签名缺失**
   - Windows产物未进行代码签名，可能触发SmartScreen警告
   - 建议：购买代码签名证书并集成到构建流程

4. **构建时间**
   - Rust编译和Tauri构建耗时较长
   - 建议：使用sccache或GitHub Actions缓存优化

5. **Linux支持缺失**
   - 当前不支持Linux桌面版本构建
   - 建议：增加Linux AppImage或deb/rpm构建

### 边界条件

1. **Rust版本**：使用stable工具链，可能受版本更新影响
2. **Tauri版本**：固定使用2.0.0+版本
3. **Node版本**：使用Node.js 20
4. **产物大小**：zip/msi文件较大，受GitHub Release附件大小限制（2GB）

### 改进建议

1. **代码签名增强**：
   - macOS：集成Apple Developer ID和notarytool公证
   - Windows：购买EV代码签名证书
   - 考虑使用signpath.io或类似服务

2. **构建优化**：
   - 启用sccache缓存Rust编译产物
   - 使用self-hosted runner加速构建
   - 分离前端依赖缓存

3. **测试增强**：
   - 增加桌面应用自动化测试（Playwright/Selenium）
   - 在构建后执行smoke test验证应用可启动

4. **发布流程**：
   - 增加beta/alpha预发布通道
   - 集成自动更新机制（Tauri updater）
   - 支持增量更新

5. **多平台扩展**：
   - 增加Linux桌面版本（AppImage/Flatpak/Snap）
   - 考虑Web版本作为fallback

6. **可观测性**：
   - 集成崩溃报告（Sentry）
   - 收集匿名使用统计
