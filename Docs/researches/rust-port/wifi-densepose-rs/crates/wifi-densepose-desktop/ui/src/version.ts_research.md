# version.ts 深度研究文档

## 场景与职责

`version.ts` 是 RuView Desktop 应用的版本管理文件，作为应用版本的单一可信来源（Single Source of Truth）。它在整个前端应用中承担以下职责：

1. **版本常量定义**：集中定义应用当前版本号
2. **UI 版本展示**：在应用标题栏、关于页面等位置显示版本信息
3. **构建一致性**：确保前端版本与 `package.json` 版本保持一致
4. **调试支持**：为错误报告和日志提供版本标识

该文件虽然代码量极小，但在版本管理和发布流程中扮演关键角色。

## 功能点目的

### 1. 版本号集中管理
- **目的**：提供单一位置修改应用版本
- **策略**：手动维护，与 `package.json` 版本同步
- **格式**：遵循语义化版本（SemVer）规范

### 2. 编译时常量
- **目的**：版本号在构建时确定，运行时不可修改
- **优势**：
  - 类型安全
  - 编译优化（可内联）
  - Tree-shaking 友好

## 具体技术实现

### 代码实现

```typescript
// Application version - single source of truth
export const APP_VERSION = "0.4.4";
```

### 技术特点

| 特性 | 说明 |
|------|------|
| `const` 声明 | 编译时常量，不可重新赋值 |
| 字符串字面量 | 精确类型推断为 `"0.4.4"` |
| 命名导出 | 支持 Tree-shaking，按需导入 |
| 注释文档 | 明确说明这是单一可信来源 |

### 使用方式

```typescript
// 在 App.tsx 中导入使用
import { APP_VERSION } from "./version";

// 在 JSX 中显示
<span>v{APP_VERSION}</span>
```

## 关键代码路径与文件引用

### 导入该文件的模块

| 文件路径 | 使用方式 |
|----------|----------|
| `App.tsx` | 在品牌区域显示版本号：`v{APP_VERSION}` |

### 版本一致性检查

| 文件 | 版本 | 同步状态 |
|------|------|----------|
| `version.ts` | 0.4.4 | 源文件 |
| `package.json` | 0.4.4 | ✓ 已同步 |

## 依赖与外部交互

### 无运行时依赖

该文件是纯常量定义，不依赖任何外部库。

### 构建时交互

| 工具 | 交互方式 |
|------|----------|
| TypeScript | 编译为内联常量 |
| Vite | 支持 Tree-shaking |
| Tauri | 打包时包含在 bundle 中 |

## 风险、边界与改进建议

### 当前风险

1. **手动同步风险**：`version.ts` 与 `package.json` 版本需要手动保持同步
2. **无验证机制**：版本格式错误不会触发警告
3. **单一文件**：所有版本信息集中，无法区分前端/后端版本

### 边界情况

1. **预发布版本**：当前不支持 `-alpha`、`-beta` 等预发布标识
2. **构建元数据**：不支持 `+build.123` 等构建元数据
3. **国际化**：版本号格式固定，不支持本地化

### 改进建议

1. **自动生成版本**：
   ```typescript
   // 从 package.json 自动生成
   import { version } from "../package.json";
   export const APP_VERSION = version;
   ```
   或配置 Vite 定义：
   ```typescript
   // vite.config.ts
   export default defineConfig({
     define: {
       __APP_VERSION__: JSON.stringify(process.env.npm_package_version),
     },
   });
   ```

2. **版本工具函数**：
   ```typescript
   export const APP_VERSION = "0.4.4";
   
   export function getFullVersion(): string {
     return `RuView Desktop v${APP_VERSION}`;
   }
   
   export function parseVersion(): {
     major: number;
     minor: number;
     patch: number;
   } {
     const [major, minor, patch] = APP_VERSION.split(".").map(Number);
     return { major, minor, patch };
   }
   
   export function isNewerVersion(other: string): boolean {
     // 语义化版本比较逻辑
   }
   ```

3. **版本检查脚本**：
   ```json
   // package.json
   {
     "scripts": {
       "version:check": "node scripts/check-version.js"
     }
   }
   ```
   
   ```javascript
   // scripts/check-version.js
   const pkg = require('./package.json');
   const { APP_VERSION } = require('./src/version.ts');
   
   if (pkg.version !== APP_VERSION) {
     console.error(`Version mismatch: package.json=${pkg.version}, version.ts=${APP_VERSION}`);
     process.exit(1);
   }
   ```

4. **Git 集成**：
   ```typescript
   // 通过 Vite 注入 Git 信息
   declare const __GIT_COMMIT__: string;
   declare const __GIT_BRANCH__: string;
   declare const __BUILD_TIME__: string;
   
   export const VERSION_INFO = {
     version: APP_VERSION,
     commit: __GIT_COMMIT__,
     branch: __GIT_BRANCH__,
     builtAt: __BUILD_TIME__,
   };
   ```

5. **版本更新自动化**：
   ```bash
   # 使用标准版本工具
   npm install -g standard-version
   
   # 配置 .versionrc 自动更新 version.ts
   {
     "bumpFiles": [
       {
         "filename": "src/version.ts",
         "updater": "scripts/version-updater.js"
       }
     ]
   }
   ```
