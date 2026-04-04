# metro.config.js 研究文档

## 场景与职责

`metro.config.js` 是 Metro bundler 的配置文件，负责控制 JavaScript 代码的打包、转换和模块解析。在 Expo/React Native 项目中，它决定了应用如何加载、解析依赖，以及如何处理现代 JavaScript 特性。

## 功能点目的

1. **模块解析控制**：配置包导出解析策略
2. **Hermes 兼容性**：禁用 `import.meta` 依赖的 ESM 特性
3. **打包优化**：控制 bundle 大小和加载性能
4. **开发体验**：配置热重载和 source map

## 具体技术实现

### 基础配置
```javascript
const { getDefaultConfig } = require('expo/metro-config');

const config = getDefaultConfig(__dirname);
```

**`getDefaultConfig` 提供**：
- 默认的 transformer 配置（Babel）
- 模块解析规则
- 资源处理配置（图片、字体等）
- Watchman 配置
- Cache 配置

### 关键修改：禁用 Package Exports
```javascript
config.resolver = {
  ...config.resolver,
  unstable_enablePackageExports: false,
};
```

**技术背景**：
- Node.js 14+ 支持 `exports` 字段的 package.json
- 允许包作者定义条件导出（`import` vs `require`）
- 某些导出使用 `import.meta`，在 Hermes 引擎中不支持

**Hermes 限制**：
```javascript
// 以下代码在 Hermes 中会报错
const url = import.meta.url;  // SyntaxError
```

**解决方案**：
- 禁用 `unstable_enablePackageExports`
- Metro 回退到传统的 `main` 字段解析
- 使用 CommonJS 入口，避免 `import.meta`

## 关键代码路径与文件引用

### 依赖关系
| 依赖 | 来源 | 用途 |
|------|------|------|
| `expo/metro-config` | `expo` 包 | 获取默认配置 |

### 调用方
| 工具 | 用途 |
|------|------|
| `expo start` | 开发服务器使用 Metro |
| `expo export` | 生产打包使用 Metro |
| `expo prebuild` | 生成本地项目时使用 |
| `eas build` | 云构建时使用 |

### 配置合并
```
metro.config.js
├── getDefaultConfig()  (Expo 默认)
│   ├── transformer (babel)
│   ├── resolver (模块解析)
│   ├── server (开发服务器)
│   └── cache (缓存)
└── 自定义覆盖
    └── resolver.unstable_enablePackageExports = false
```

## 依赖与外部交互

### Metro 架构
```
Metro bundler
├── Entry point (index.ts)
├── Dependency graph resolution
│   └── resolver (受配置影响)
├── Transformation (Babel)
├── Serialization (bundle 生成)
└── Output (Hermes bytecode/JS bundle)
```

### 模块解析流程
```
import 'some-package'
├── 检查 package.json exports (已禁用)
├── 检查 package.json main
├── 解析相对路径
└── 返回模块
```

## 风险、边界与改进建议

### 风险
1. **unstable 前缀**：`unstable_enablePackageExports` 是实验性功能，未来可能变化
2. **包兼容性**：某些现代包可能依赖 `exports` 字段
3. **性能影响**：禁用后可能解析到非最优的入口文件
4. **未来升级**：Expo/RN 升级后可能需要调整

### 边界
1. **仅 Metro 使用**：不影响 Jest 或其他工具
2. **构建时生效**：不影响运行时行为
3. **全局配置**：影响所有模块解析

### 改进建议

1. **添加注释说明原因**：
```javascript
const { getDefaultConfig } = require('expo/metro-config');

const config = getDefaultConfig(__dirname);

/**
 * Disable package exports to avoid import.meta usage.
 * Hermes JavaScript engine doesn't support import.meta,
 * which is used by some packages' ESM exports.
 * 
 * @see https://github.com/facebook/hermes/issues/...
 * @todo Revisit when Hermes adds import.meta support
 */
config.resolver.unstable_enablePackageExports = false;

module.exports = config;
```

2. **添加路径别名配置**：
```javascript
config.resolver.alias = {
  ...config.resolver.alias,
  '@': './src',
  '@components': './src/components',
  '@screens': './src/screens',
  '@services': './src/services',
  '@stores': './src/stores',
  '@utils': './src/utils',
  '@types': './src/types',
};
```

3. **添加额外文件扩展名**：
```javascript
config.resolver.sourceExts = [
  ...config.resolver.sourceExts,
  'mjs',
  'cjs',
];
```

4. **添加 asset 扩展名**：
```javascript
config.resolver.assetExts = [
  ...config.resolver.assetExts,
  'glb',  // 3D 模型
  'gltf',
  'obj',
];
```

5. **优化 blockList**：
```javascript
config.resolver.blockList = [
  ...config.resolver.blockList,
  /\.git\/.*/,
  /\.vscode\/.*/,
  /node_modules\/.*\/node_modules\/.*/,  // 嵌套 node_modules
];
```

6. **配置 transformer**：
```javascript
config.transformer = {
  ...config.transformer,
  babelTransformerPath: require.resolve('react-native-svg-transformer'),
  getTransformOptions: async () => ({
    transform: {
      experimentalImportSupport: false,
      inlineRequires: true,  // 优化启动性能
    },
  }),
};
```

7. **添加缓存配置**：
```javascript
config.cacheStores = [
  {
    get: (key) => /* ... */,
    set: (key, value) => /* ... */,
  },
];
```

8. **开发/生产差异化配置**：
```javascript
const isDevelopment = process.env.NODE_ENV === 'development';

if (!isDevelopment) {
  // 生产优化
  config.transformer.minifierConfig = {
    compress: {
      drop_console: true,
    },
  };
}
```

9. **监控模块解析问题**：
```javascript
// 添加调试日志
if (process.env.DEBUG_METRO) {
  const originalResolveRequest = config.resolver.resolveRequest;
  config.resolver.resolveRequest = (context, moduleName, platform) => {
    console.log(`[Metro] Resolving: ${moduleName}`);
    return originalResolveRequest(context, moduleName, platform);
  };
}
```

10. **考虑替代方案**：
    - 使用 `@rnx-kit/metro-config` 提供更丰富的配置
    - 监控 Hermes 的 `import.meta` 支持进展
    - 考虑使用 `metro-resolver-symlinks` 处理 monorepo
