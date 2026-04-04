# importMetaRegistry.js 深度研究文档

**文件路径**: `ui/mobile/src/__tests__/__mocks__/importMetaRegistry.js`  
**文件大小**: 112 bytes  
**研究执行器**: kimi (k2p5)  
**所属系统**: WiFi DensePose Mobile UI (Expo/React Native)  

---

## 1. 场景与职责

### 1.1 文件定位

`importMetaRegistry.js` 是 Jest 测试框架中的**手动 Mock 模块**，用于模拟 Expo 框架内部的 `__ExpoImportMetaRegistry` 全局对象。该对象用于在 React Native 环境中 polyfill ESM 的 `import.meta` 功能。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **模拟 Import Meta Registry** | 提供 `import.meta.url` 的替代实现 |
| **解决 ESM 兼容性问题** | 使 Jest 30 能够正确处理 Expo 的 ESM polyfill |
| **保障测试环境稳定性** | 消除对真实运行时 `import.meta` 的依赖 |

### 1.3 解决的问题

在 Expo/React Native 应用中：
- `import.meta.url` 是 ESM 标准，用于获取当前模块的 URL
- React Native 的 Metro bundler 不完全支持 ESM
- Expo 使用 `__ExpoImportMetaRegistry` 作为 polyfill 实现
- Jest 30 对 ESM 的处理更加严格，与 Expo 的懒加载机制冲突

该 mock 与 `jest.setup.pre.js` 配合，提供双重保护机制，确保测试环境稳定。

---

## 2. 功能点目的

### 2.1 模拟目标

该 mock 模拟的是 Expo 框架内部的 `__ExpoImportMetaRegistry` 对象，可能对应：
- `expo/src/winter/runtime.native.ts` 中的全局对象
- 或 `expo/src/winter/importMetaRegistry.ts` 模块

### 2.2 实现代码

```javascript
module.exports = {
  ImportMetaRegistry: {
    get url() {
      return 'http://localhost:8081';
    },
  },
};
```

### 2.3 设计决策

| 决策 | 说明 |
|------|------|
| 使用 getter 属性 | 模拟真实 `import.meta.url` 的访问方式 |
| 固定返回 `localhost:8081` | 与 Metro bundler 默认地址一致 |
| 嵌套对象结构 | 匹配 Expo 内部的对象组织方式 |
| CommonJS 导出 | Jest mock 模块的标准格式 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### Mock 加载流程

```
测试文件导入涉及 import.meta 的模块
           ↓
Expo 内部尝试访问 __ExpoImportMetaRegistry
           ↓
Jest 模块解析器检查 __mocks__/ 目录
           ↓
发现 importMetaRegistry.js，返回 mock 实现
           ↓
测试代码获得 ImportMetaRegistry 对象
```

#### 与 jest.setup.pre.js 的协作流程

```
Jest 启动
   ↓
执行 jest.setup.pre.js
   - 定义 globalThis.__ExpoImportMetaRegistry = { url: 'http://localhost:8081' }
   - 设置 configurable: false (防止被覆盖)
   ↓
执行 jest.setup.ts (模块级 mock)
   ↓
加载测试文件
   - 遇到 Expo 模块导入
   - Jest 检查 __mocks__/importMetaRegistry.js
   - 返回模块级 mock 实现
   ↓
测试执行
```

### 3.2 数据结构

#### 导出结构

```javascript
{
  ImportMetaRegistry: {
    url: string // getter 属性
  }
}
```

#### 属性详情

| 属性 | 类型 | 访问方式 | 值 | 说明 |
|------|------|----------|-----|------|
| `ImportMetaRegistry.url` | string | getter | `'http://localhost:8081'` | 模拟的模块 URL |

### 3.3 与真实实现的对比

**真实 Expo 实现** (概念性):
```typescript
// expo/src/winter/runtime.native.ts (推测)
const ImportMetaRegistry = {
  get url() {
    // 实际从全局或 NativeModules 获取
    return global.__ExpoImportMetaRegistry?.url || getBundleUrl();
  }
};

// 全局注册
globalThis.__ExpoImportMetaRegistry = ImportMetaRegistry;
```

**Mock 实现**:
- 简化为固定 URL 返回
- 使用 getter 保持与真实实现相同的访问语义
- 消除运行时依赖

### 3.4 协议与约定

#### Jest Manual Mock 协议

根据 Jest 文档，`__mocks__` 目录遵循以下协议：
1. **目录位置**: 与 `__tests__` 同级或模块同级
2. **命名约定**: 与被 mock 的模块同名
3. **导出方式**: CommonJS (`module.exports`)
4. **自动加载**: Jest 自动识别，无需显式 `jest.mock()`

---

## 4. 关键代码路径与文件引用

### 4.1 直接相关文件

```
ui/mobile/
├── jest.config.js                         # Jest 配置
├── jest.setup.pre.js                      # 全局预定义脚本 (关键配合文件)
├── jest.setup.ts                          # 模块级 mock 配置
└── src/__tests__/__mocks__/
    ├── getBundleUrl.js                    # 相关 mock
    └── importMetaRegistry.js              # ← 本文件
```

### 4.2 关键配合: jest.setup.pre.js

**jest.setup.pre.js** (行 11, 31-36):
```javascript
const globalsToProtect = [
  // ...其他全局对象
  '__ExpoImportMetaRegistry',  // ← 关键
  // ...
];

for (const name of globalsToProtect) {
  if (globalThis[name] !== undefined) {
    // 已定义，设置为不可配置
    Object.defineProperty(globalThis, name, {
      value: globalThis[name],
      configurable: false,
      enumerable: true,
      writable: true,
    });
  } else {
    // 未定义，设置 stub 值并设为不可配置
    Object.defineProperty(globalThis, name, {
      value: name === '__ExpoImportMetaRegistry' ? { url: 'http://localhost:8081' } : undefined,
      configurable: false,
      enumerable: false,
      writable: true,
    });
  }
}
```

**工作机制**:
1. 预定义 `__ExpoImportMetaRegistry` 全局对象
2. 设置为 `configurable: false`，防止 Expo 的 `install()` 函数覆盖
3. Expo 的 `installGlobal.ts` 检测到已定义且不可配置的对象会跳过安装
4. `__mocks__/importMetaRegistry.js` 提供模块级别的模拟实现

### 4.3 配置关联

**jest.config.js**:
```javascript
module.exports = {
  preset: 'jest-expo',
  setupFiles: [
    '<rootDir>/jest.setup.pre.js',  // ← 先执行
    ...(expoPreset.setupFiles || []),
  ],
  setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'],  // ← 后执行
  testPathIgnorePatterns: ['/node_modules/', '/__mocks__/'],
  // ...
};
```

### 4.4 调用方分析

该 mock 的调用方包括：
1. **Jest 模块解析器** - 自动加载 mock 模块
2. **Expo 内部代码** - 可能通过模块导入访问 `ImportMetaRegistry`

---

## 5. 依赖与外部交互

### 5.1 依赖关系

| 依赖 | 类型 | 说明 |
|------|------|------|
| Jest 30+ | 测试框架 | 提供 manual mock 机制和 ESM 处理 |
| jest-expo | Preset | Expo 的 Jest 预设配置 |
| Expo ~55.0.4 | 框架 | 被模拟的目标框架版本 |
| jest.setup.pre.js | 配置文件 | 提供全局对象预定义 |

### 5.2 依赖关系图

```
┌─────────────────────────────────────────────────────────────┐
│                    Jest Test Runner                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    jest.config.js                            │
│  ├── preset: 'jest-expo'                                    │
│  ├── setupFiles: ['jest.setup.pre.js']                      │
│  └── setupFilesAfterEnv: ['jest.setup.ts']                  │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
┌─────────────────────────┐      ┌──────────────────────────────┐
│   jest.setup.pre.js     │      │      jest.setup.ts           │
│  (全局对象预定义)        │      │  (模块级 Mock)                │
│                         │      │                              │
│  __ExpoImportMetaRegistry│     │  async-storage mock          │
│  = { url: '...' }       │      │  wifi-reborn mock            │
│  (configurable: false)  │      │  reanimated mock             │
└─────────────────────────┘      │  webview mock                │
                                 └──────────────────────────────┘
                                              │
                                              ▼
                              ┌──────────────────────────────┐
                              │   __mocks__/ 目录             │
                              │  ┌──────────────────────┐    │
                              │  │ importMetaRegistry.js│ ←──┤ 本文件
                              │  │ getBundleUrl.js      │    │
                              │  └──────────────────────┘    │
                              └──────────────────────────────┘
```

### 5.3 外部交互

该 mock 模块**无外部交互**，是一个纯数据实现：
- 不访问网络
- 不读取文件系统
- 不依赖其他模块

### 5.4 版本兼容性

| 组件 | 版本 | 兼容性说明 |
|------|------|-----------|
| Expo | ~55.0.4 | 当前验证版本 |
| Jest | 30.2.0 | 更严格的 ESM 处理，需要 mock |
| jest-expo | ^55.0.9 | 提供 React Native 环境模拟 |

**关键兼容性说明**:
- Jest 30 引入了更严格的 ESM 处理
- Expo ~55.0.4 使用 `require()-with-ESM-import` 懒加载机制
- `jest.setup.pre.js` + `__mocks__/importMetaRegistry.js` 提供双重保护

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 风险 1: URL 硬编码与同步问题

**问题**: Mock 中硬编码 `'http://localhost:8081'`，与 `jest.setup.pre.js` 重复定义。

```javascript
// importMetaRegistry.js
get url() { return 'http://localhost:8081'; }

// jest.setup.pre.js
value: name === '__ExpoImportMetaRegistry' ? { url: 'http://localhost:8081' } : undefined
```

**影响**:
- 如果一处修改而另一处未同步，可能导致难以调试的不一致问题
- 全局对象和模块导出可能返回不同的 URL

**缓解**: 两处目前使用相同的值，但缺乏强制同步机制。

#### 风险 2: Expo 升级兼容性

**问题**: Expo 升级可能改变 `__ExpoImportMetaRegistry` 的结构或导出方式。

**影响**:
- Mock 可能失效，导致测试崩溃
- `ImportMetaRegistry` 可能增加新方法或属性

**缓解**: 升级 Expo 时需要同步验证 mock 兼容性。

#### 风险 3: 测试路径忽略配置

**jest.config.js** (行 10):
```javascript
testPathIgnorePatterns: ['/node_modules/', '/__mocks__/']
```

**潜在问题**: 如果项目中有其他 `__mocks__` 目录需要测试，会被误忽略。

### 6.2 边界情况

#### 边界 1: ESM vs CommonJS

当前使用 CommonJS (`module.exports`)，而 Expo 源码可能使用 ESM：

```typescript
// Expo 可能的 ESM 实现
export const ImportMetaRegistry = {
  get url() { return ...; }
};
```

Jest 处理转换，但需要注意：
- 如果 Jest 配置改变，可能需要调整导出方式
- `__esModule: true` 标记可能需要添加

#### 边界 2: getter 属性的局限性

当前实现使用 getter，但：
- 不支持 setter (真实实现可能也不需要)
- 每次访问都返回相同的固定值 (真实实现可能动态计算)

### 6.3 改进建议

#### 建议 1: 统一 URL 配置

创建共享常量文件：

```javascript
// src/__tests__/__mocks__/constants.js
module.exports = {
  MOCK_BUNDLE_URL: 'http://localhost:8081',
};

// importMetaRegistry.js
const { MOCK_BUNDLE_URL } = require('./constants');
module.exports = {
  ImportMetaRegistry: {
    get url() { return MOCK_BUNDLE_URL; }
  }
};

// jest.setup.pre.js 也可以引用同一常量
```

#### 建议 2: 添加 TypeScript 类型定义

```typescript
// src/__tests__/__mocks__/types.d.ts
declare module '__mocks__/importMetaRegistry' {
  export const ImportMetaRegistry: {
    get url(): string;
  };
}
```

#### 建议 3: 添加版本注释

```javascript
/**
 * Mock for Expo's __ExpoImportMetaRegistry
 * Compatible with: expo ~55.0.4
 * Last verified: 2026-04-05
 * 
 * If upgrading Expo, verify:
 * 1. __ExpoImportMetaRegistry structure hasn't changed
 * 2. ImportMetaRegistry export is compatible
 * 3. jest.setup.pre.js global definition is still needed
 */
module.exports = {
  ImportMetaRegistry: {
    get url() {
      return 'http://localhost:8081';
    },
  },
};
```

#### 建议 4: 扩展 Mock 功能

如果未来需要更完整的 `import.meta` 模拟：

```javascript
module.exports = {
  ImportMetaRegistry: {
    get url() {
      return 'http://localhost:8081';
    },
    // 可能的扩展
    get scriptElement() {
      return null; // React Native 环境无 DOM
    },
    resolve(specifier) {
      return new URL(specifier, this.url).href;
    },
  },
};
```

#### 建议 5: 添加验证测试

```typescript
// src/__tests__/__mocks__/importMetaRegistry.verify.test.ts
describe('ImportMetaRegistry mock', () => {
  it('returns expected URL via getter', () => {
    const { ImportMetaRegistry } = require('./importMetaRegistry');
    expect(ImportMetaRegistry.url).toBe('http://localhost:8081');
  });

  it('url is accessible multiple times', () => {
    const { ImportMetaRegistry } = require('./importMetaRegistry');
    expect(ImportMetaRegistry.url).toBe('http://localhost:8081');
    expect(ImportMetaRegistry.url).toBe('http://localhost:8081');
  });
});
```

---

## 附录: 相关文件清单

| 文件路径 | 说明 |
|----------|------|
| `ui/mobile/jest.config.js` | Jest 主配置 |
| `ui/mobile/jest.setup.pre.js` | 全局预定义脚本，关键配合文件 |
| `ui/mobile/jest.setup.ts` | 模块 mock 配置 |
| `ui/mobile/package.json` | 依赖定义 |
| `ui/mobile/src/__tests__/__mocks__/getBundleUrl.js` | 相关 mock 文件 |

## 附录: 术语表

| 术语 | 解释 |
|------|------|
| **Import Meta** | ESM 的 `import.meta` 对象，包含模块元数据如 `url` |
| **Polyfill** | 为环境添加缺失特性的代码填充 |
| **ESM** | ECMAScript Modules (import/export) |
| **CJS** | CommonJS (require/module.exports) |
| **Getter** | JavaScript 属性访问器，定义读取属性时的行为 |
| **configurable: false** | Object.defineProperty 配置，防止属性被删除或重新配置 |

---

*文档结束*
