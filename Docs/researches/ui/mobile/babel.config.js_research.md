# babel.config.js 研究文档

## 场景与职责

`babel.config.js` 是 Babel 转译器的配置文件，负责将现代 JavaScript/TypeScript 代码转换为兼容目标环境的代码。在 React Native/Expo 项目中，它确保 JSX、TS 语法和实验性特性能在 Hermes/JavaScriptCore 引擎上正确运行。

## 功能点目的

1. **语法转译**：将 ESNext 和 TS 语法转为 ES5/ES6
2. **JSX 转换**：将 JSX 转为 React.createElement
3. **Reanimated 支持**：为 react-native-reanimated 提供 Babel 插件
4. **Metro 缓存优化**：启用 Babel 缓存加速构建

## 具体技术实现

### 缓存配置
```javascript
api.cache(true);
```
- 启用 Babel 配置缓存
- 避免每次构建重新解析配置
- 显著提升 Metro bundler 启动速度

### Preset 配置
```javascript
presets: ['babel-preset-expo']
```
**包含的转换**：
- `@babel/preset-env`: 根据目标环境转译 ES 语法
- `@babel/preset-typescript`: TypeScript 支持
- `@babel/preset-react`: JSX 转换
- `metro-react-native-babel-preset`: React Native 特定优化

### 插件配置
```javascript
plugins: [
  'react-native-reanimated/plugin'
]
```
**作用**：
- Reanimated 2/3 需要专门的 Babel 插件
- 转换 worklet 函数（`worklet` 指令标记的函数）
- 确保动画在 UI 线程运行

## 关键代码路径与文件引用

### 依赖关系
| 依赖 | 版本 | 来源 |
|------|------|------|
| `babel-preset-expo` | ^55.0.10 | package.json devDependencies |
| `react-native-reanimated` | 4.2.1 | package.json dependencies |

### 调用方
| 工具 | 用途 |
|------|------|
| Metro bundler | 打包时转译代码 |
| Jest (通过 jest-expo) | 测试时转译代码 |
| EAS Build | 云构建时转译 |

## 依赖与外部交互

### Babel 生态
```
babel.config.js
├── babel-preset-expo
│   ├── @babel/preset-env
│   ├── @babel/preset-typescript
│   ├── @babel/preset-react
│   └── metro-react-native-babel-preset
└── react-native-reanimated/plugin
    └── 转换 worklet 函数
```

### Metro 集成
```
Metro bundler
├── 读取 babel.config.js
├── 应用 presets 和 plugins
└── 输出兼容 Hermes 的字节码
```

## 风险、边界与改进建议

### 风险
1. **插件顺序**：Reanimated 插件必须在最后（已遵守）
2. **缓存失效**：修改配置后需清除 Metro 缓存
3. **版本不兼容**：Babel 7/8 配置格式差异

### 边界
1. **仅构建时生效**：不影响运行时行为
2. **Metro 特定**：配置格式与标准 Babel 略有不同
3. **不支持异步**：配置必须是同步的

### 改进建议

1. **添加模块解析插件**（支持路径别名）：
```javascript
plugins: [
  'react-native-reanimated/plugin',
  ['module-resolver', {
    alias: {
      '@': './src',
      '@components': './src/components',
      '@screens': './src/screens',
    },
  }],
]
```

2. **环境特定配置**：
```javascript
module.exports = function (api) {
  api.cache(true);
  
  const isTest = api.env('test');
  
  return {
    presets: ['babel-preset-expo'],
    plugins: [
      'react-native-reanimated/plugin',
      isTest && 'dynamic-import-node',
    ].filter(Boolean),
  };
};
```

3. **添加 loose 模式优化**：
```javascript
presets: [
  ['babel-preset-expo', {
    loose: true,  // 生成更简洁的代码
  }],
]
```

4. **开发/生产差异化**：
```javascript
module.exports = function (api) {
  api.cache(true);
  
  const isDev = process.env.NODE_ENV === 'development';
  
  return {
    presets: ['babel-preset-expo'],
    plugins: [
      'react-native-reanimated/plugin',
      !isDev && 'transform-remove-console',  // 生产移除 console
    ].filter(Boolean),
  };
};
```

5. **添加 TypeScript 声明插件**（用于类型检查）：
```javascript
plugins: [
  'react-native-reanimated/plugin',
  '@babel/plugin-transform-typescript',
]
```

6. **性能优化 - 按需加载**：
```javascript
plugins: [
  'react-native-reanimated/plugin',
  ['lodash', { id: ['lodash', 'recompose'] }],  // 按需加载 lodash
]
```
