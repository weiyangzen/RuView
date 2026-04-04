# Vite 依赖优化元数据 (_metadata.json) 研究文档

## 场景与职责

本文件是 Vite 依赖优化（Dependency Pre-bundling）生成的元数据文件，位于 `.vite/deps/` 目录下。记录了预构建过程的配置哈希、文件映射关系和 chunk 依赖图，用于缓存管理和增量构建。

**核心职责**：
- 标识预构建缓存版本（hash）
- 记录原始模块到预构建文件的映射
- 追踪 chunk 文件依赖关系
- 支持 Vite 的增量重建决策

## 功能点目的

### 1. 缓存标识

| 字段 | 值 | 用途 |
|------|-----|------|
| `hash` | `6d7d2bc8` | 本次预构建的唯一标识 |
| `configHash` | `85bee8b1` | Vite 配置的哈希 |
| `lockfileHash` | `c11f8b2c` | 包管理器 lockfile 哈希 |
| `browserHash` | `17d61b64` | 浏览器环境哈希 |

### 2. 优化模块映射（optimized）

记录每个被优化的 npm 包如何映射到预构建文件：

```json
"@tauri-apps/api/core": {
  "src": "../../node_modules/@tauri-apps/api/core.js",
  "file": "@tauri-apps_api_core.js",
  "fileHash": "c0acaaf2",
  "needsInterop": false
}
```

| 字段 | 说明 |
|------|------|
| `src` | 原始源文件相对路径 |
| `file` | 预构建输出文件名 |
| `fileHash` | 文件内容哈希 |
| `needsInterop` | 是否需要 CommonJS 互操作包装 |

### 3. Chunk 映射（chunks）

记录共享 chunk 文件：

```json
"chunks": {
  "chunk-JCH2SJW3": { "file": "chunk-JCH2SJW3.js" },  // React 核心
  "chunk-YQTFE5VL": { "file": "chunk-YQTFE5VL.js" },  // Tauri 核心
  "chunk-BUSYA2B4": { "file": "chunk-BUSYA2B4.js" }   // CommonJS 辅助
}
```

## 具体技术实现

### 预构建决策流程

```
启动 Vite 开发服务器
    ↓
读取 package.json 依赖
    ↓
检查 node_modules/.vite/deps/_metadata.json
    ↓
对比哈希值（configHash, lockfileHash）
    ↓
├─ 哈希匹配 → 使用缓存
└─ 哈希不匹配 → 重新预构建
```

### 文件映射解析

当代码中导入 `@tauri-apps/api/core` 时：

```javascript
// 源码中的导入
import { invoke } from "@tauri-apps/api/core";

// Vite 解析过程
1. 查找 _metadata.json 中的 optimized 映射
2. 找到匹配项："@tauri-apps/api/core"
3. 重定向到：/.vite/deps/@tauri-apps_api_core.js
4. 浏览器加载预构建文件
```

### 依赖关系图

```
@tauri-apps_api_core.js
└── chunk-YQTFE5VL.js (Tauri 核心实现)
    └── chunk-BUSYA2B4.js (CommonJS 辅助)

@tauri-apps_api_event.js
└── chunk-YQTFE5VL.js
    └── chunk-BUSYA2B4.js

@tauri-apps_plugin-dialog.js
└── chunk-YQTFE5VL.js
    └── chunk-BUSYA2B4.js

react.js
└── chunk-JCH2SJW3.js (React 核心)
    └── chunk-BUSYA2B4.js
```

## 关键代码路径与文件引用

### 生成方（由谁生成）

```
Vite 构建工具
├── 开发服务器启动时自动生成
├── 位置：node_modules/.vite/deps/（开发模式）
└── 位置：.vite/deps/（本项目自定义配置）
```

### 消费方（被谁使用）

```
Vite 开发服务器
├── 模块解析时读取映射
├── 决定是否需要重新预构建
└── 生成 import map 给浏览器

浏览器
├── 通过 /@id/xxx 路径请求模块
└── Vite 根据 metadata 返回对应文件
```

### 关联文件

```
.vite/deps/
├── _metadata.json          # 本文件：元数据
├── @tauri-apps_api_core.js # Tauri 核心 API
├── @tauri-apps_api_event.js # Tauri 事件 API
├── @tauri-apps_plugin-dialog.js # Tauri 对话框插件
├── react.js                # React
├── react-dom_client.js     # React DOM
├── react_jsx-dev-runtime.js # JSX 运行时
├── chunk-JCH2SJW3.js       # React 核心 chunk
├── chunk-YQTFE5VL.js       # Tauri 核心 chunk
├── chunk-BUSYA2B4.js       # CommonJS 辅助 chunk
└── package.json            # ES 模块标记
```

## 依赖与外部交互

### 构建时依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `vite` | ^6.0.0 | 构建工具，生成预构建缓存 |
| `@tauri-apps/api` | ^2.0.0 | 被优化的包 |
| `@tauri-apps/plugin-dialog` | ^2.6.0 | 被优化的包 |
| `react` | ^18.3.1 | 被优化的包 |
| `react-dom` | ^18.3.1 | 被优化的包 |

### 配置影响

```typescript
// vite.config.ts 中影响预构建的配置
export default defineConfig({
  optimizeDeps: {
    include: ['@tauri-apps/api/core'],  // 强制包含
    exclude: ['some-pkg'],               // 排除
    force: true,                         // 强制重新构建
  }
});
```

## 风险、边界与改进建议

### 风险点

1. **缓存失效问题**
   - 手动修改预构建文件会被 Vite 覆盖
   - 升级依赖后需要清理缓存
   - 团队协作时可能因缓存不一致导致问题

2. **路径硬编码**
   - `src` 字段使用相对路径 `../../node_modules/...`
   - 如果项目结构改变，映射会失效

3. **哈希冲突**
   - 虽然概率极低，但哈希碰撞可能导致错误缓存

### 边界条件

| 场景 | 行为 |
|------|------|
| 删除 `.vite` 目录 | 下次启动重新预构建 |
| 修改 vite.config.ts | configHash 变化，重新预构建 |
| 更新 package-lock.json | lockfileHash 变化，重新预构建 |
| 添加新依赖 | 新依赖被加入下次预构建 |

### 改进建议

1. **缓存清理脚本**
   ```json
   // package.json
   "scripts": {
     "clean": "rm -rf .vite node_modules/.vite",
     "clean:dev": "rm -rf .vite && npm run dev"
   }
   ```

2. **版本控制**
   - `.vite` 目录应加入 `.gitignore`
   - 当前项目已正确处理（检查 .gitignore）

3. **CI/CD 优化**
   ```yaml
   # 在 CI 中缓存预构建结果
   - name: Cache Vite deps
     uses: actions/cache@v3
     with:
       path: .vite
       key: vite-${{ hashFiles('package-lock.json') }}
   ```

4. **调试技巧**
   ```bash
   # 强制重新预构建
   npx vite --force
   
   # 查看详细日志
   npx vite --debug
   ```

5. **性能监控**
   - 监控预构建时间
   - 大型项目考虑拆分预构建配置

### 相关配置

```typescript
// vite.config.ts 完整配置参考
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  optimizeDeps: {
    // 预构建配置
    include: [
      '@tauri-apps/api/core',
      '@tauri-apps/api/event',
      '@tauri-apps/plugin-dialog',
    ],
    // 排除某些包（如果它们有原生依赖问题）
    exclude: [],
    // 强制 ES 模块转换
    esbuildOptions: {
      target: 'esnext',
    },
  },
  build: {
    // 生产构建也使用类似优化
    commonjsOptions: {
      transformMixedEsModules: true,
    },
  },
});
```

### 相关文件

- `vite.config.ts` - Vite 配置，影响预构建行为
- `package.json` - 定义依赖版本
- `package-lock.json` - 影响 lockfileHash
- 所有 `.vite/deps/*.js` 文件 - 预构建输出
