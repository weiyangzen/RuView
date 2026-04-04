# ui/mobile/src/__tests__/__mocks__ 深度研究文档

**研究执行器**: kimi (k2p5)  
**研究范围**: ui/mobile/src/__tests__/__mocks__  
**研究时间**: 2026-04-05  
**关联系统**: WiFi DensePose Mobile UI (Expo/React Native)

---

## 1. 场景与职责

### 1.1 目录定位

`ui/mobile/src/__tests__/__mocks__` 是 WiFi DensePose 移动应用测试框架中的**手动 Mock 模块目录**，专门用于存放 Jest 测试运行时需要替换的模块模拟实现。

### 1.2 核心职责

该目录服务于以下测试场景：

| 场景 | 说明 |
|------|------|
| **Expo 运行时模拟** | 模拟 Expo 框架在测试环境中的全局对象行为 |
| **Bundle URL 解析** | 提供测试环境下的 Metro bundler URL 模拟 |
| **ESM/CJS 兼容性** | 解决 Jest 30 与 Expo 模块的导入兼容性问题 |

### 1.3 与 Jest 配置的关系

```
jest.config.js
├── setupFiles: ['<rootDir>/jest.setup.pre.js']  ← 全局预定义
├── setupFilesAfterEnv: ['<rootDir>/jest.setup.ts']  ← 模块 Mock
└── testPathIgnorePatterns: ['/node_modules/', '/__mocks__/']  ← 排除 mock 文件本身
```

**关键设计**: `__mocks__` 目录被显式排除在测试路径外，这些文件**仅通过 Jest 的模块解析机制被自动加载**，不会作为测试用例执行。

---

## 2. 功能点目的

### 2.1 getBundleUrl.js

**目的**: 模拟 Expo 的 `getBundleUrl` 工具函数

**解决的问题**:
- Expo 框架在运行时通过 `getBundleUrl()` 获取 Metro bundler 的 URL
- 测试环境中没有真实的 bundler 服务
- 需要提供稳定的 mock 返回值以避免测试失败

**实现**:
```javascript
module.exports = {
  getBundleUrl: () => 'http://localhost:8081',
};
```

### 2.2 importMetaRegistry.js

**目的**: 模拟 `__ExpoImportMetaRegistry` 全局对象

**解决的问题**:
- Expo 使用 `import.meta.url` 的 polyfill 实现
- `__ExpoImportMetaRegistry` 是 Expo 内部用于追踪模块 URL 的注册表
- Jest 30 对 ESM 导入的处理与 Expo 的懒加载机制冲突

**实现**:
```javascript
module.exports = {
  ImportMetaRegistry: {
    get url() {
      return 'http://localhost:8081';
    },
  },
};
```

### 2.3 与 jest.setup.pre.js 的协作

**文件**: `ui/mobile/jest.setup.pre.js`

```javascript
// 预定义全局对象，防止 Expo 的 install() 函数覆盖
const globalsToProtect = [
  'TextDecoder',
  'TextDecoderStream', 
  'TextEncoderStream',
  'URL',
  'URLSearchParams',
  '__ExpoImportMetaRegistry',  // ← 关键
  'structuredClone',
];
```

**工作机制**:
1. `jest.setup.pre.js` 在 Jest 初始化时预定义全局对象
2. 将 `__ExpoImportMetaRegistry` 设置为不可配置 (`configurable: false`)
3. Expo 的 `installGlobal.ts` 检测到已定义且不可配置的对象会跳过安装
4. `__mocks__/importMetaRegistry.js` 提供模块级别的模拟实现

---

## 3. 具体技术实现

### 3.1 关键流程

#### 流程: Jest 测试启动时的 Mock 加载

```
1. Jest 启动
   ↓
2. 执行 jest.setup.pre.js
   - 定义全局 __ExpoImportMetaRegistry = { url: 'http://localhost:8081' }
   - 设置 configurable: false
   ↓
3. 执行 jest.setup.ts
   - Mock @react-native-async-storage/async-storage
   - Mock react-native-wifi-reborn
   - Mock react-native-reanimated
   - Mock react-native-webview
   ↓
4. 加载测试文件
   - 遇到 import 'expo/...' 时
   - Jest 检查 __mocks__/ 目录
   - 发现同名 mock 则替换模块
   ↓
5. 测试执行
```

### 3.2 数据结构

#### Mock 模块导出结构

| 文件 | 导出类型 | 属性/方法 | 返回值 |
|------|----------|-----------|--------|
| `getBundleUrl.js` | CommonJS 对象 | `getBundleUrl` | `'http://localhost:8081'` |
| `importMetaRegistry.js` | CommonJS 对象 | `ImportMetaRegistry.url` (getter) | `'http://localhost:8081'` |

#### 与真实 Expo 的对比

**真实 Expo 运行时**:
```typescript
// expo/src/winter/runtime.native.ts (概念性)
const getBundleUrl = () => {
  // 实际从 NativeModules 获取 dev server URL
  return global.__DEV__ ? 'http://192.168.x.x:8081' : 'file://...';
};

const ImportMetaRegistry = {
  get url() {
    return getBundleUrl();
  }
};
```

**Mock 实现**:
- 固定返回 `'http://localhost:8081'`
- 消除对 NativeModules 的依赖
- 确保测试环境一致性

### 3.3 协议与约定

#### Jest Manual Mock 协议

根据 Jest 文档，`__mocks__` 目录遵循以下协议：

1. **目录位置**: 与 `__tests__` 同级或模块同级
2. **命名约定**: 与被 mock 的模块同名
3. **导出方式**: CommonJS (`module.exports`)
4. **自动加载**: Jest 自动识别，无需显式 `jest.mock()`

#### 本项目中的扩展约定

```javascript
// jest.config.js
testPathIgnorePatterns: ['/node_modules/', '/__mocks__/']
```

- 显式排除 `__mocks__` 目录，防止测试文件被误识别
- 这是防御性配置，确保 mock 文件不会作为测试用例执行

---

## 4. 关键代码路径与文件引用

### 4.1 直接相关文件

```
ui/mobile/
├── jest.config.js                 # Jest 主配置
├── jest.setup.pre.js              # 全局预定义脚本
├── jest.setup.ts                  # 模块 Mock 配置
├── src/
│   └── __tests__/
│       ├── __mocks__/
│       │   ├── getBundleUrl.js    # ← 本研究目标
│       │   └── importMetaRegistry.js  # ← 本研究目标
│       ├── test-utils.tsx         # 测试工具封装
│       ├── components/            # 组件测试
│       ├── hooks/                 # Hook 测试
│       ├── screens/               # 屏幕测试
│       ├── services/              # 服务测试
│       ├── stores/                # Store 测试
│       └── utils/                 # 工具测试
```

### 4.2 调用方分析

#### 调用方: Jest 模块解析器

**触发条件**: 当测试代码或源码中出现以下导入时：

```typescript
// 假设的 Expo 内部导入
import { getBundleUrl } from 'expo/src/environment/getBundleUrl';
// 或
const { ImportMetaRegistry } = require('expo/src/winter/importMetaRegistry');
```

**解析流程**:
```
import 'expo/src/environment/getBundleUrl'
   ↓
Jest 解析器检查 __mocks__/ 目录
   ↓
发现 ui/mobile/src/__tests__/__mocks__/getBundleUrl.js
   ↓
返回 mock 模块替代真实模块
```

#### 调用方: jest.setup.pre.js

```javascript
// 行 31-36
Object.defineProperty(globalThis, name, {
  value: name === '__ExpoImportMetaRegistry' ? { url: 'http://localhost:8081' } : undefined,
  configurable: false,
  enumerable: false,
  writable: true,
});
```

**注意**: `jest.setup.pre.js` 直接定义全局对象，**不通过 `__mocks__`**。这是双重保护机制：
- 全局预定义: 防止 Expo 安装函数覆盖
- Mock 模块: 提供模块级别的替代实现

### 4.3 被调用方分析

#### 被模拟的模块 (概念性)

基于代码注释分析，这些 mock 模拟的是 Expo 内部模块：

| Mock 文件 | 模拟的 Expo 模块 | 用途 |
|-----------|------------------|------|
| `getBundleUrl.js` | `expo/src/environment/getBundleUrl.ts` | 获取 bundle URL |
| `importMetaRegistry.js` | `expo/src/winter/runtime.native.ts` 中的 `__ExpoImportMetaRegistry` | ESM URL 追踪 |

---

## 5. 依赖与外部交互

### 5.1 依赖关系图

```
┌─────────────────────────────────────────────────────────────────┐
│                        Jest Test Runner                          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    jest.config.js                                │
│  ├── preset: 'jest-expo'                                        │
│  ├── setupFiles: ['jest.setup.pre.js']                          │
│  └── setupFilesAfterEnv: ['jest.setup.ts']                      │
└─────────────────────────────────────────────────────────────────┘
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
                              │  │ getBundleUrl.js      │    │
                              │  │ importMetaRegistry.js│    │
                              │  └──────────────────────┘    │
                              └──────────────────────────────┘
```

### 5.2 外部依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| Jest 30 | 测试框架 | 主测试运行器 |
| jest-expo | Preset | Expo 的 Jest 预设配置 |
| Expo ~55.0.4 | 框架 | 被模拟的目标框架 |

### 5.3 版本兼容性说明

**关键版本约束**:
- Jest 30: 引入了更严格的 ESM 处理
- Expo ~55.0.4: 使用 `require()-with-ESM-import` 懒加载机制
- 兼容性解决方案: `jest.setup.pre.js` + `__mocks__` 双重保护

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 风险 1: URL 硬编码

**问题**: Mock 中硬编码 `'http://localhost:8081'`

```javascript
// getBundleUrl.js
getBundleUrl: () => 'http://localhost:8081'

// importMetaRegistry.js  
get url() { return 'http://localhost:8081'; }
```

**影响**: 
- 如果测试需要验证不同 URL 场景，mock 无法支持
- 与 `jest.setup.pre.js` 中的定义重复，维护负担

**缓解**: 当前仅用于基础模块加载，不影响业务逻辑测试

#### 风险 2: Mock 与实际 Expo 版本不匹配

**问题**: Expo 升级可能改变内部模块结构

**影响**:
- `getBundleUrl` 或 `ImportMetaRegistry` 的导出方式可能改变
- Mock 可能失效，导致测试崩溃

**缓解**: 升级 Expo 时需要同步验证 mock 兼容性

#### 风险 3: 测试路径忽略配置

```javascript
// jest.config.js 行 10
testPathIgnorePatterns: ['/node_modules/', '/__mocks__/']
```

**潜在问题**: 如果项目中有其他 `__mocks__` 目录需要测试，会被误忽略

### 6.2 边界情况

#### 边界 1: ESM vs CommonJS

当前 mock 使用 CommonJS (`module.exports`)，而 Expo 源码可能使用 ESM。

Jest 处理转换，但需要注意：
- 如果 Jest 配置改变，可能需要调整导出方式
- `__esModule: true` 标记可能需要添加

#### 边界 2: 全局对象与模块导出的同步

`jest.setup.pre.js` 和 `__mocks__/importMetaRegistry.js` 都定义了 URL：
- 全局: `globalThis.__ExpoImportMetaRegistry.url`
- 模块: `ImportMetaRegistry.url`

如果两者不一致，可能导致难以调试的问题。

### 6.3 改进建议

#### 建议 1: 统一 URL 配置

创建共享常量，避免硬编码重复：

```javascript
// src/__tests__/__mocks__/constants.js
module.exports = {
  MOCK_BUNDLE_URL: 'http://localhost:8081',
};

// getBundleUrl.js
const { MOCK_BUNDLE_URL } = require('./constants');
module.exports = { getBundleUrl: () => MOCK_BUNDLE_URL };

// importMetaRegistry.js
const { MOCK_BUNDLE_URL } = require('./constants');
module.exports = {
  ImportMetaRegistry: {
    get url() { return MOCK_BUNDLE_URL; }
  }
};
```

#### 建议 2: 添加 TypeScript 类型定义

为 mock 模块添加类型支持：

```typescript
// src/__tests__/__mocks__/types.d.ts
declare module '__mocks__/getBundleUrl' {
  export function getBundleUrl(): string;
}

declare module '__mocks__/importMetaRegistry' {
  export const ImportMetaRegistry: {
    get url(): string;
  };
}
```

#### 建议 3: 文档化 Expo 版本依赖

在 mock 文件中添加版本注释：

```javascript
/**
 * Mock for Expo's getBundleUrl
 * Compatible with: expo ~55.0.4
 * Last verified: 2026-04-05
 * 
 * If upgrading Expo, verify:
 * 1. Module path hasn't changed
 * 2. Export structure is compatible
 */
```

#### 建议 4: 考虑使用 jest-expo 内置 mock

检查 `jest-expo` 是否已提供这些 mock：

```javascript
// jest.config.js
// 如果 jest-expo 已包含，可能可以简化配置
module.exports = {
  preset: 'jest-expo',
  // ... 其他配置
};
```

**调研结果**: `jest-expo` 主要处理 React Native 组件 mock，Expo 内部工具函数的 mock 仍需手动维护。

### 6.4 测试覆盖建议

当前 `__mocks__` 目录本身没有测试，建议添加：

```typescript
// src/__tests__/__mocks__/mocks.verify.test.ts
/**
 * 验证 mock 模块的基本功能
 * 这些测试确保 mock 本身是可用的
 */

describe('Mock modules', () => {
  it('getBundleUrl returns expected URL', () => {
    const { getBundleUrl } = require('./getBundleUrl');
    expect(getBundleUrl()).toBe('http://localhost:8081');
  });

  it('ImportMetaRegistry.url returns expected URL', () => {
    const { ImportMetaRegistry } = require('./importMetaRegistry');
    expect(ImportMetaRegistry.url).toBe('http://localhost:8081');
  });
});
```

---

## 附录 A: 完整文件清单

### 研究目标文件

| 文件路径 | 行数 | 说明 |
|----------|------|------|
| `ui/mobile/src/__tests__/__mocks__/getBundleUrl.js` | 3 | Bundle URL mock |
| `ui/mobile/src/__tests__/__mocks__/importMetaRegistry.js` | 7 | ImportMetaRegistry mock |

### 相关配置文件

| 文件路径 | 行数 | 说明 |
|----------|------|------|
| `ui/mobile/jest.config.js` | 14 | Jest 主配置 |
| `ui/mobile/jest.setup.pre.js` | 38 | 全局预定义脚本 |
| `ui/mobile/jest.setup.ts` | 24 | 模块 mock 配置 |
| `ui/mobile/tsconfig.json` | 10 | TypeScript 配置 |
| `ui/mobile/package.json` | 53 | 依赖定义 |

### 相关测试文件 (部分)

| 文件路径 | 行数 | 说明 |
|----------|------|------|
| `ui/mobile/src/__tests__/test-utils.tsx` | 36 | 测试工具封装 |
| `ui/mobile/src/__tests__/services/api.service.test.ts` | 185 | API 服务测试 |
| `ui/mobile/src/__tests__/services/ws.service.test.ts` | 169 | WebSocket 服务测试 |
| `ui/mobile/src/__tests__/stores/poseStore.test.ts` | 168 | Pose Store 测试 |
| `ui/mobile/src/__tests__/stores/settingsStore.test.ts` | 87 | Settings Store 测试 |

---

## 附录 B: 术语表

| 术语 | 解释 |
|------|------|
| **Metro** | React Native 的 JavaScript bundler |
| **Bundle URL** | Metro dev server 提供的 JS bundle 地址 |
| **Mock** | 测试中用于替代真实模块的模拟实现 |
| **Jest Preset** | Jest 的预定义配置集合 |
| **ESM** | ECMAScript Modules (import/export) |
| **CJS** | CommonJS (require/module.exports) |
| **Import Meta** | ESM 的 `import.meta` 对象，包含模块元数据 |
| **Polyfill** | 为旧环境添加新特性的代码填充 |

---

*文档结束*
