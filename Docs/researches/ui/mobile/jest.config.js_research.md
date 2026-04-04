# jest.config.js 研究文档

## 场景与职责

`jest.config.js` 是 Jest 测试框架的配置文件，定义测试运行环境、模块解析、转换规则和设置流程。在 Expo/React Native 项目中，它确保测试能在 Node.js 环境中正确执行 RN 代码。

## 功能点目的

1. **测试环境配置**：基于 `jest-expo` 预设，支持 Expo SDK
2. **模块转换**：配置哪些模块需要 Babel 转译
3. **测试生命周期**：定义设置文件和前置/后置钩子
4. **路径忽略**：排除不需要测试的目录

## 具体技术实现

### 预设继承
```javascript
const expoPreset = require('jest-expo/jest-preset');

module.exports = {
  preset: 'jest-expo',
  // ...
};
```

**jest-expo 预设包含**：
- `transform`: 使用 `babel-jest` 转译
- `moduleNameMapper`: 处理静态资源导入
- `setupFiles`: 初始化 React Native 环境
- `testEnvironment`: `node` 环境

### 设置文件链
```javascript
{
  setupFiles: [
    '<rootDir>/jest.setup.pre.js',      // 前置设置
    ...(expoPreset.setupFiles || []),   // Expo 默认设置
  ],
  setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'], // 环境准备后设置
}
```

**执行顺序**：
1. `jest.setup.pre.js` - 最先执行，定义全局保护变量
2. Expo 预设设置文件 - 初始化 RN 环境
3. `jest.setup.ts` - 环境就绪后，配置 mock

### 模块转换规则
```javascript
transformIgnorePatterns: [
  'node_modules/(?!(expo|expo-.+|react-native|@react-native|react-native-webview|react-native-reanimated|react-native-svg|react-native-safe-area-context|react-native-screens|@react-navigation|@expo|@unimodules|expo-modules-core|react-native-worklets)/)',
]
```

**规则解析**：
- 默认忽略 `node_modules` 转换（性能优化）
- 白名单模式：显式列出需要转译的包
- 覆盖 React Native 生态系统的 ESM/CJS 混合包

**白名单包分类**：
| 类别 | 包 |
|------|-----|
| Expo 核心 | `expo`, `expo-+` |
| React Native | `react-native`, `@react-native` |
| 导航 | `@react-navigation` |
| 原生模块 | `react-native-reanimated`, `react-native-webview`, ... |
| Expo 模块 | `@expo`, `@unimodules`, `expo-modules-core` |
| Worklets | `react-native-worklets` |

### 路径忽略
```javascript
testPathIgnorePatterns: ['/node_modules/', '/__mocks__/']
```
- 不搜索 `node_modules` 中的测试
- 不搜索 `__mocks__` 目录（mock 实现，非测试）

## 关键代码路径与文件引用

### 依赖文件
| 文件 | 用途 |
|------|------|
| `jest.setup.pre.js` | 保护全局变量，解决 ESM/CJS 冲突 |
| `jest.setup.ts` | 配置模块 mock |
| `jest-expo/jest-preset` | Expo 测试预设 |

### 相关依赖
| 包 | 版本 | 用途 |
|----|----|----|
| `jest` | ^30.2.0 | 测试框架 |
| `jest-expo` | ^55.0.9 | Expo 测试预设 |
| `@testing-library/react-native` | ^13.3.3 | RN 测试工具 |
| `@testing-library/jest-native` | ^5.4.3 | 自定义匹配器 |

### 命令映射
```bash
npm test              # 运行所有测试
jest --watch          # 监视模式
jest --coverage       # 生成覆盖率报告
jest --testPathPattern=stores  # 仅运行 stores 测试
```

## 依赖与外部交互

### Jest 生态
```
jest.config.js
├── jest-expo (预设)
│   ├── babel-jest (转译)
│   ├── react-native (环境模拟)
│   └── jest (核心)
├── jest.setup.pre.js (全局保护)
└── jest.setup.ts (mock 配置)
```

### 测试执行流程
```
jest
├── 读取 jest.config.js
├── 应用 preset 和配置
├── 执行 setupFiles
├── 执行 setupFilesAfterEnv
├── 发现测试文件 (**/*.test.ts)
├── 应用 transformIgnorePatterns
├── 使用 babel-jest 转译
└── 运行测试
```

## 风险、边界与改进建议

### 风险
1. **transformIgnorePatterns 不完整**：新添加的 RN 包可能需要加入白名单
2. **版本冲突**：Jest 30 与某些旧版 mock 可能不兼容
3. **性能问题**：白名单过长会减慢测试启动
4. **内存泄漏**：未清理的定时器/订阅可能导致测试挂起

### 边界
1. **Node 环境**：测试在 Node 中运行，非真实 RN 环境
2. **原生模块限制**：无法测试原生模块的实际行为
3. **ESM 限制**：混合 ESM/CJS 模块可能有兼容问题

### 改进建议

1. **添加覆盖率配置**：
```javascript
module.exports = {
  // ...existing
  collectCoverageFrom: [
    'src/**/*.{ts,tsx}',
    '!src/**/*.d.ts',
    '!src/**/__tests__/**',
    '!src/**/test-utils/**',
  ],
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80,
    },
  },
};
```

2. **添加模块别名解析**：
```javascript
module.exports = {
  // ...existing
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
    '^@components/(.*)$': '<rootDir>/src/components/$1',
    '^@screens/(.*)$': '<rootDir>/src/screens/$1',
  },
};
```

3. **添加测试超时配置**：
```javascript
module.exports = {
  // ...existing
  testTimeout: 10000,  // 10 秒超时
  verbose: true,
};
```

4. **添加快照配置**：
```javascript
module.exports = {
  // ...existing
  snapshotFormat: {
    escapeString: true,
    printBasicPrototype: true,
  },
};
```

5. **分离测试环境**：
```javascript
module.exports = {
  // ...existing
  projects: [
    {
      displayName: 'unit',
      testMatch: ['<rootDir>/src/**/*.test.ts'],
    },
    {
      displayName: 'component',
      testMatch: ['<rootDir>/src/**/*.test.tsx'],
      setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'],
    },
  ],
};
```

6. **添加 CI 优化**：
```javascript
const isCI = process.env.CI === 'true';

module.exports = {
  // ...existing
  maxWorkers: isCI ? 2 : '50%',
  cacheDirectory: '.jest-cache',
  clearMocks: true,
  restoreMocks: true,
};
```

7. **更新 transformIgnorePatterns**：
```javascript
// 使用更简洁的正则
const expoModules = [
  'expo',
  'expo-.+',
  '@expo',
  '@expo-.+',
].join('|');

const reactNativeModules = [
  'react-native',
  '@react-native',
  'react-native-.+',
].join('|');

const otherModules = [
  '@react-navigation',
  '@unimodules',
  'expo-modules-core',
].join('|');

transformIgnorePatterns: [
  `node_modules/(?!(${expoModules}|${reactNativeModules}|${otherModules})/)`,
];
```
