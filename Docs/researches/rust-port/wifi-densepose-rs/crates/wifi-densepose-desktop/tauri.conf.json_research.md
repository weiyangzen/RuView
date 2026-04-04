# tauri.conf.json 研究文档

## 场景与职责

`tauri.conf.json` 是 Tauri v2 桌面应用的核心配置文件，定义了 RuView Desktop 应用的运行时行为、窗口属性、构建流程和打包配置。该文件被 `build.rs` 在编译时读取，用于生成平台特定的应用包。

作为桌面前端配置，它桥接了 Rust 后端与 React/TypeScript 前端，定义了：
- 应用标识和元数据
- 前端资源路径和开发服务器配置
- 应用窗口属性
- 打包和分发配置

## 功能点目的

### 1. Schema 验证
```json
"$schema": "https://raw.githubusercontent.com/tauri-apps/tauri/dev/crates/tauri-config-schema/schema.json"
```
- 提供 JSON Schema 验证，确保配置符合 Tauri v2 规范
- 支持 IDE 自动补全和类型检查

### 2. 应用标识配置
```json
"productName": "RuView Desktop",
"version": "0.4.4",
"identifier": "net.ruv.ruview"
```

| 字段 | 用途 | 影响 |
|------|------|------|
| `productName` | 应用显示名称 | 窗口标题、菜单栏、安装包名称 |
| `version` | 应用版本 | 关于对话框、更新检查、包版本 |
| `identifier` | 唯一标识符 | macOS bundle ID、Windows 注册表、Linux App ID |

**注意**: `version` (0.4.4) 与 workspace version (0.3.0) 不一致，这是有意为之，表示桌面应用的独立发布周期。

### 3. 构建配置
```json
"build": {
  "frontendDist": "ui/dist",
  "devUrl": "http://localhost:5173",
  "beforeDevCommand": "cd ../ui && npm run dev",
  "beforeBuildCommand": "cd ../ui && npm run build"
}
```

| 字段 | 说明 |
|------|------|
| `frontendDist` | 生产构建时前端资源目录（Vite 默认输出） |
| `devUrl` | 开发模式前端开发服务器地址（Vite 默认端口） |
| `beforeDevCommand` | 开发模式启动前执行的命令 |
| `beforeBuildCommand` | 构建前执行的命令（编译前端） |

**路径关系**:
```
wifi-densepose-desktop/
├── src/           # Rust 源码
├── ui/            # 前端源码 (React + Vite)
│   ├── src/
│   └── dist/      # frontendDist 指向这里
└── tauri.conf.json
```

### 4. 应用窗口配置
```json
"app": {
  "windows": [
    {
      "title": "RuView Desktop",
      "width": 1200,
      "height": 800,
      "minWidth": 900,
      "minHeight": 600,
      "resizable": true
    }
  ]
}
```

窗口规格：
- **默认尺寸**: 1200×800（适合桌面监控界面）
- **最小尺寸**: 900×600（防止界面元素被过度压缩）
- **可调整大小**: 支持用户自定义窗口尺寸

**设计考量**:
- 1200px 宽度适合并排显示设备列表和详情面板
- 800px 高度提供足够的垂直空间显示日志和状态
- 最小尺寸限制确保 TDM 网格等复杂组件正常显示

### 5. 打包配置
```json
"bundle": {
  "active": true,
  "targets": "all",
  "icon": [
    "icons/32x32.png",
    "icons/128x128.png",
    "icons/128x128@2x.png",
    "icons/icon.icns",
    "icons/icon.ico"
  ]
}
```

| 字段 | 说明 |
|------|------|
| `active` | 启用应用打包 |
| `targets` | `all` 表示生成所有平台的安装包 |
| `icon` | 多分辨率图标支持各平台显示需求 |

**图标规格**:
- `32x32.png`: Windows 任务栏、Linux 面板
- `128x128.png`: macOS 标准分辨率
- `128x128@2x.png`: macOS Retina 显示
- `icon.icns`: macOS 应用包专用格式
- `icon.ico`: Windows 应用专用格式

## 具体技术实现

### 配置加载流程

```
tauri.conf.json
    ├── build.rs (tauri_build::build())
    │       └── 解析配置
    │       └── 验证前端路径
    │       └── 生成编译时上下文
    └── src/lib.rs (tauri::generate_context!())
            └── 读取编译时上下文
            └── 初始化 Tauri 运行时
```

### 与 Cargo.toml 的关系

| 配置项 | tauri.conf.json | Cargo.toml | 优先级 |
|--------|-----------------|------------|--------|
| 应用名称 | `productName` | `package.name` | tauri.conf.json |
| 版本 | `version` | `package.version` | tauri.conf.json (0.4.4) |
| 标识符 | `identifier` | - | 仅 tauri.conf.json |

### 前端集成细节

**开发模式**:
```bash
# Tauri 自动执行
cd ui && npm run dev  # 启动 Vite 开发服务器
# 然后加载 http://localhost:5173
```

**生产模式**:
```bash
# Tauri 自动执行
cd ui && npm run build  # Vite 构建到 ui/dist
# 然后将 ui/dist 打包到 Rust 二进制中
```

## 关键代码路径与文件引用

### 直接依赖
- `build.rs`: 读取并处理本配置
- `icons/*`: 配置的图标文件
- `ui/dist/`: 生产构建前端资源
- `ui/package.json`: 定义 `dev` 和 `build` 脚本

### 被引用方
- `src/lib.rs`: 第 50 行 `tauri::generate_context!()` 消费配置
- `src/main.rs`: 应用入口

### 相关前端文件
- `ui/vite.config.ts`: Vite 配置（端口 5173）
- `ui/index.html`: 入口 HTML
- `ui/src/main.tsx`: React 应用入口

## 依赖与外部交互

### 外部工具依赖
1. **Node.js/npm**: 执行前端构建命令
2. **Vite**: 前端构建工具（通过 npm 调用）
3. **平台 SDK**: 
   - macOS: Xcode 命令行工具（生成 .app）
   - Windows: WiX 或 NSIS（生成安装程序）
   - Linux: dpkg/rpm 工具链

### 运行时依赖
- **WebView2** (Windows): 系统 WebView 运行时
- **WebKit** (macOS/Linux): 系统 Web 引擎

### 文件系统交互
- 读取: `icons/*`, `capabilities/default.json`
- 监控: `ui/dist/` (开发模式热重载)

## 风险、边界与改进建议

### 风险点

1. **版本不一致风险**
   ```json
   "version": "0.4.4"  // tauri.conf.json
   ```
   vs
   ```toml
   version = "0.3.0"    # Cargo.toml (workspace)
   ```
   - 桌面应用版本领先于核心库版本
   - 可能导致用户混淆

2. **前端构建依赖**
   - `beforeBuildCommand` 依赖 `../ui` 目录存在
   - 如果前端构建失败，整个 Rust 构建失败

3. **硬编码端口**
   - `devUrl` 使用固定端口 5173
   - 如果端口被占用，开发模式启动失败

4. **单窗口限制**
   - 当前只配置一个窗口
   - 多显示器场景下无法独立查看不同视图

### 边界条件

1. **平台特定行为**
   - macOS: 应用包签名和公证要求
   - Windows: WebView2 运行时可能缺失
   - Linux: 不同发行版的依赖差异

2. **资源路径**
   - `frontendDist` 使用相对路径 `ui/dist`
   - 工作目录必须在 `wifi-densepose-desktop` 目录

### 改进建议

1. **版本同步机制**
   ```json
   {
     "version": "../Cargo.toml::package.version"
   }
   ```
   或使用构建脚本自动同步版本

2. **动态端口分配**
   ```json
   {
     "devUrl": "http://localhost:0",
     "portDetection": true
   }
   ```
   避免端口冲突

3. **多窗口支持**
   ```json
   {
     "app": {
       "windows": [
         {
           "label": "main",
           "title": "RuView Desktop"
         },
         {
           "label": "mesh-view",
           "title": "Mesh Topology",
           "visible": false
         }
       ]
     }
   }
   ```
   支持独立打开网格拓扑视图

4. **环境变量支持**
   ```json
   {
     "build": {
       "frontendDist": "${FRONTEND_DIST:-ui/dist}",
       "devUrl": "${DEV_URL:-http://localhost:5173}"
     }
   }
   ```
   支持 CI/CD 环境自定义

5. **安全增强**
   ```json
   {
     "app": {
       "security": {
         "csp": "default-src 'self'; connect-src 'self' http://localhost:* https://*;"
       }
     }
   }
   ```
   添加内容安全策略（CSP）

6. **更新配置**
   ```json
   {
     "plugins": {
       "updater": {
         "active": true,
         "endpoints": ["https://api.ruv.net/updates"],
         "pubkey": "..."
       }
     }
   }
   ```
   启用自动更新功能

7. **深度链接支持**
   ```json
   {
     "app": {
       "deepLinks": ["ruview://"]
     }
   }
   ```
   支持从浏览器或其他应用启动 RuView
