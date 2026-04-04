# package.json 研究文档

## 场景与职责

`package.json` 是 RuView Desktop 前端 UI 项目的 npm 配置文件，位于 `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/` 目录。该文件定义了项目的元数据、依赖关系、脚本命令等核心配置。

**核心职责**：
- 定义项目名称、版本、类型等元数据
- 声明运行时依赖（dependencies）和开发依赖（devDependencies）
- 配置 npm 脚本命令（scripts）
- 指定模块类型（ES Module）

## 功能点目的

### 1. 项目元数据
```json
{
  "name": "ruview-desktop-ui",
  "private": true,
  "version": "0.4.4",
  "type": "module"
}
```

- `name`: 包名，与 `package-lock.json` 中的名称一致（但注意版本号不一致）
- `private: true`: 防止意外发布到 npm registry
- `version`: 项目版本号 `0.4.4`，与 `src/version.ts` 中定义的 `APP_VERSION` 保持一致
- `type: "module"`: 启用 ES Module 模式，支持 `import/export` 语法

### 2. 脚本命令
```json
"scripts": {
  "dev": "vite",
  "build": "tsc && vite build",
  "preview": "vite preview"
}
```

| 命令 | 功能 |
|------|------|
| `npm run dev` | 启动 Vite 开发服务器，支持 HMR |
| `npm run build` | 先运行 TypeScript 编译检查，再执行 Vite 生产构建 |
| `npm run preview` | 预览生产构建结果 |

### 3. 运行时依赖

**Tauri 框架相关**：
- `@tauri-apps/api@^2.0.0`: Tauri v2 核心 JavaScript API，提供与 Rust 后端的 IPC 通信能力
- `@tauri-apps/plugin-dialog@^2.6.0`: 原生文件对话框插件
- `@tauri-apps/plugin-shell@^2.3.5`: 系统 shell 操作插件（打开浏览器、执行命令等）

**React 框架**：
- `react@^18.3.1`: React 核心库，用于构建用户界面
- `react-dom@^18.3.1`: React DOM 渲染器，将 React 组件渲染到浏览器 DOM

### 4. 开发依赖

**类型定义**：
- `@types/react@^18.3.0`: React TypeScript 类型定义
- `@types/react-dom@^18.3.0`: ReactDOM TypeScript 类型定义

**构建工具**：
- `@vitejs/plugin-react@^4.3.0`: Vite 官方 React 插件，提供 Fast Refresh 支持
- `typescript@^5.5.0`: TypeScript 编译器
- `vite@^6.0.0`: 下一代前端构建工具，替代 webpack

## 具体技术实现

### 依赖版本策略

所有依赖使用语义化版本控制（SemVer）的 caret (`^`) 范围：
- `^2.0.0` 允许 `2.x.x` 但不允许 `3.0.0`
- 这允许自动获取次要版本和补丁版本的更新

### 模块系统配置

`"type": "module"` 启用原生 ES Module 支持：
- 所有 `.js` 和 `.ts` 文件默认使用 ESM 语法
- 支持顶层 `await`
- 与 Vite 的 ESM-first 理念一致

### 与 Tauri 的集成

**前端调用 Rust 命令**：
```typescript
// src/hooks/useNodes.ts
import { invoke } from "@tauri-apps/api/core";

const discovered = await invoke<Node[]>("discover_nodes", {
  timeoutMs: 5000,
});
```

**使用对话框插件**：
```typescript
import { open } from "@tauri-apps/plugin-dialog";

const selected = await open({
  multiple: false,
  filters: [{ name: "Firmware", extensions: ["bin"] }],
});
```

## 关键代码路径与文件引用

### 配置文件关联

| 文件 | 用途 |
|------|------|
| `vite.config.ts` | Vite 构建配置，定义插件和构建设置 |
| `tsconfig.json` | TypeScript 编译配置 |
| `package-lock.json` | 锁定依赖版本（注意：版本号与 package.json 不一致） |

### 源代码结构

```
src/
├── main.tsx          # React 应用入口
├── App.tsx           # 根组件，包含路由逻辑
├── types.ts          # TypeScript 类型定义
├── version.ts        # 版本号常量（与 package.json 同步）
├── design-system.css # 设计系统样式
├── hooks/            # 自定义 React Hooks
│   ├── useNodes.ts   # 节点发现 Hook
│   └── useServer.ts  # 服务器管理 Hook
├── components/       # 可复用组件
└── pages/            # 页面组件
```

### 版本同步机制

`src/version.ts` 中定义：
```typescript
export const APP_VERSION = "0.4.4";
```

此值应与 `package.json` 中的 `version` 保持一致，用于在 UI 中显示版本信息。

## 依赖与外部交互

### Tauri 生态系统

```
┌─────────────────────────────────────────────────────┐
│                   Frontend (UI)                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │
│  │ @tauri-apps │  │ @tauri-apps │  │ @tauri-apps │  │
│  │ /api        │  │ /plugin-    │  │ /plugin-    │  │
│  │             │  │ dialog      │  │ shell       │  │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  │
│         │                │                │         │
│         └────────────────┴────────────────┘         │
│                          │                          │
│                    Tauri Bridge                      │
└──────────────────────────┼──────────────────────────┘
                           │ IPC
┌──────────────────────────┼──────────────────────────┐
│                   Backend (Rust)                     │
│  ┌───────────────────────┴───────────────────────┐  │
│  │           Tauri Runtime (Rust)                 │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

### 构建流程

```
Development:
npm run dev → Vite Dev Server → HMR → Browser

Production:
npm run build → tsc (type check) → vite build → dist/
                ↓
         esbuild (transform)
                ↓
         rollup (bundle)
                ↓
            dist/
```

### 与 Rust 项目的关联

该 npm 项目是 Tauri 桌面应用的前端部分，与 Rust 项目的关系：
- Rust 项目路径：`rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/`
- Tauri 配置在 Rust 项目中定义
- 前端构建输出被 Rust 项目引用作为静态资源

## 风险、边界与改进建议

### 风险点

1. **版本号不一致**
   - `package.json`: `0.4.4`
   - `package-lock.json`: `0.3.0`
   - 风险：可能导致依赖解析混乱
   - 建议：运行 `npm install` 更新锁定文件

2. **Tauri v2 兼容性**
   - 使用 `@tauri-apps/api@^2.0.0`，这是 Tauri v2 版本
   - 需要确保 Rust 端也使用 Tauri v2
   - 风险：v1 和 v2 API 不兼容

3. **依赖更新滞后**
   - React 18.3.1 是当前最新稳定版
   - 但 Vite 6.0.0 可能有更新版本可用
   - 建议定期运行 `npm outdated` 检查

### 边界条件

1. **Node.js 版本要求**
   - Vite 6.x 要求 Node.js `^18.0.0 || ^20.0.0 || >=22.0.0`
   - 需要确保开发和 CI 环境满足要求

2. **浏览器兼容性**
   - React 18 放弃对 IE 的支持
   - Tauri 应用使用系统 WebView，兼容性取决于操作系统

3. **平台限制**
   - `@tauri-apps/plugin-shell` 在某些平台可能有权限限制
   - 沙盒环境可能限制某些功能

### 改进建议

1. **同步版本号**
   ```bash
   cd rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui
   npm install
   # 或手动更新 package-lock.json 中的版本
   ```

2. **添加引擎限制**
   ```json
   "engines": {
     "node": ">=18.0.0",
     "npm": ">=9.0.0"
   }
   ```

3. **添加脚本增强**
   ```json
   "scripts": {
     "lint": "eslint . --ext ts,tsx",
     "type-check": "tsc --noEmit",
     "clean": "rm -rf dist node_modules/.vite"
   }
   ```

4. **依赖优化**
   - 考虑使用 `pnpm` 替代 `npm`，减少磁盘占用
   - 评估是否可以升级到 React 19（如果已发布稳定版）

5. **安全加固**
   ```bash
   # 添加 npm 脚本
   "audit": "npm audit",
   "audit:fix": "npm audit fix"
   ```

### 监控指标

- 构建时间：`npm run build` 的执行时间
- 包大小：`dist/` 目录大小
- 依赖数量：`npm list --depth=0 | wc -l`
- 安全漏洞：`npm audit --json | jq '.metadata.vulnerabilities.total'`
