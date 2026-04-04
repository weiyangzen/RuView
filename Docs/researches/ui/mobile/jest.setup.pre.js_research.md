# jest.setup.pre.js 研究文档

## 场景与职责

`jest.setup.pre.js` 是 Jest 测试的前置设置文件，在测试框架初始化之前执行。它的核心目的是解决 Jest 30 与 Expo 之间的全局变量冲突问题，确保测试环境能正确加载。

## 功能点目的

1. **全局变量保护**：预定义 Expo 尝试设置的全局变量
2. **ESM/CJS 兼容**：解决 Jest 30 对 ESM 导入的严格限制
3. **环境稳定化**：防止重复定义导致的运行时错误

## 具体技术实现

### 问题背景
Expo 的 `runtime.native.ts` 使用 `require()` 配合 ESM 导入来延迟安装全局变量（如 `TextDecoder`, `URL` 等）。Jest 30 对这种模式有更严格的检查，可能导致测试失败。

### 保护的全局变量列表
```javascript
const globalsToProtect = [
  'TextDecoder',        // 文本解码器
  'TextDecoderStream',  // 文本解码流
  'TextEncoderStream',  // 文本编码流
  'URL',                // URL 解析器
  'URLSearchParams',    // URL 查询参数
  '__ExpoImportMetaRegistry', // Expo 导入元数据注册表
  'structuredClone',    // 结构化克隆
];
```

### 核心逻辑
```javascript
for (const name of globalsToProtect) {
  if (globalThis[name] !== undefined) {
    // 已存在（如 Node 原生提供），设为不可配置
    try {
      Object.defineProperty(globalThis, name, {
        value: globalThis[name],
        configurable: false,  // 关键：阻止重新配置
        enumerable: true,
        writable: true,
      });
    } catch {
      // 已是不可配置，忽略
    }
  } else {
    // 不存在，设置占位值并设为不可配置
    Object.defineProperty(globalThis, name, {
      value: name === '__ExpoImportMetaRegistry' 
        ? { url: 'http://localhost:8081' } 
        : undefined,
      configurable: false,
      enumerable: false,
      writable: true,
    });
  }
}
```

### 技术细节

**为什么 `configurable: false` 有效**：
```javascript
// Expo 的 install() 函数逻辑（简化）
function installGlobal(name, value) {
  if (Object.getOwnPropertyDescriptor(globalThis, name)?.configurable === false) {
    console.error(`Global ${name} is not configurable, skipping`);
    return;  // 跳过安装
  }
  globalThis[name] = value;
}
```

通过将属性设为 `configurable: false`，Expo 的 `install()` 会检测到并跳过，避免冲突。

**`__ExpoImportMetaRegistry` 特殊处理**：
- Expo 需要此对象来处理 `import.meta`
- 提供默认 URL `http://localhost:8081`（Metro 默认端口）
- 避免 `import.meta.url` 访问时出错

## 关键代码路径与文件引用

### 被引用方
| 文件 | 引用方式 |
|------|----------|
| `jest.config.js` | `setupFiles: ['<rootDir>/jest.setup.pre.js', ...]` |

### 执行顺序
```
Jest 启动
├── 读取 jest.config.js
├── 执行 setupFiles[0] (jest.setup.pre.js) ← 当前文件
├── 执行 setupFiles[1] (expoPreset.setupFiles)
├── 初始化测试环境
├── 执行 setupFilesAfterEnv (jest.setup.ts)
└── 开始运行测试
```

### 相关 Expo 代码
| 路径 | 作用 |
|------|------|
| `expo/src/winter/runtime.native.ts` | 尝试安装全局变量 |
| `expo/src/winter/installGlobal.ts` | 全局安装逻辑 |

## 依赖与外部交互

### Jest 30 变化
| 特性 | Jest 29 | Jest 30 |
|------|---------|---------|
| ESM 支持 | 实验性 | 更严格 |
| 全局变量 | 宽松 | 严格检查 |
| require + ESM | 允许 | 警告/错误 |

### Node.js 全局变量
| 变量 | Node 提供 | 用途 |
|------|-----------|------|
| `TextDecoder` | ✓ | 解码 Uint8Array 为字符串 |
| `URL` | ✓ | URL 解析和操作 |
| `structuredClone` | ✓ (v17+) | 深拷贝对象 |
| `TextEncoderStream` | ✗ | 需要 polyfill |
| `TextDecoderStream` | ✗ | 需要 polyfill |

## 风险、边界与改进建议

### 风险
1. **版本锁定**：解决方案特定于 Jest 30 和当前 Expo 版本
2. **隐藏问题**：可能掩盖真正的兼容性问题
3. **维护负担**：Expo 更新后可能需要调整
4. **副作用**：影响所有测试的全局环境

### 边界
1. **仅测试环境**：不影响生产代码
2. **Node 特定**：假设 Node 提供部分全局变量
3. **顺序依赖**：必须在 Expo 设置之前执行

### 改进建议

1. **添加版本检查**：
```javascript
// 确保在正确的 Jest 版本运行
const jestVersion = require('jest/package.json').version;
if (!jestVersion.startsWith('30.')) {
  console.warn(`jest.setup.pre.js designed for Jest 30, running on ${jestVersion}`);
}
```

2. **动态检测需要保护的变量**：
```javascript
// 从 Expo 源码动态读取（如果可能）
const expoGlobals = require('expo/src/winter/globals.json');
const globalsToProtect = expoGlobals.native || [];
```

3. **添加调试日志**：
```javascript
const DEBUG = process.env.DEBUG_JEST_SETUP === 'true';

for (const name of globalsToProtect) {
  if (DEBUG) {
    console.log(`[jest.setup.pre] Protecting global: ${name}`);
  }
  // ...existing logic
}
```

4. **条件执行**：
```javascript
// 仅在必要时执行
const isExpoProject = require('fs').existsSync('./node_modules/expo');
if (!isExpoProject) {
  return; // 跳过
}

// 检查是否已保护
if (globalThis.__jestPreProtected) {
  return;
}
globalThis.__jestPreProtected = true;

// ...existing logic
```

5. **文档化已知问题**：
```javascript
/**
 * @fileoverview
 * Workaround for Jest 30 + Expo compatibility issue.
 * 
 * Issue: expo/src/winter/runtime.native.ts uses require() with ESM imports
 * to lazily install globals. Jest 30 rejects this pattern.
 * 
 * Solution: Pre-define globals as non-configurable so Expo skips them.
 * 
 * Related:
 * - https://github.com/expo/expo/issues/XXXX
 * - https://jestjs.io/docs/ecmascript-modules
 * 
 * @todo Revisit when Expo updates to pure ESM or Jest relaxes restrictions
 */
```

6. **考虑替代方案**：
   - 使用 `jest-environment-node` 的自定义环境
   - 等待 Expo 官方修复
   - 降级到 Jest 29（如果功能允许）

7. **添加测试验证**：
```javascript
// 在 jest.setup.ts 中验证保护生效
test('globals are protected', () => {
  expect(() => {
    Object.defineProperty(globalThis, 'TextDecoder', {
      value: {},
      configurable: true,
    });
  }).toThrow();
});
```
