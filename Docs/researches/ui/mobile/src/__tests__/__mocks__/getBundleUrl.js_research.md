# getBundleUrl.js 深度研究文档

**文件路径**: `ui/mobile/src/__tests__/__mocks__/getBundleUrl.js`  
**文件大小**: 69 bytes  
**研究执行器**: kimi (k2p5)  
**所属系统**: WiFi DensePose Mobile UI (Expo/React Native)  

---

## 1. 场景与职责

### 1.1 文件定位

`getBundleUrl.js` 是 Jest 测试框架中的**手动 Mock 模块**，用于模拟 Expo 框架内部的 `getBundleUrl` 工具函数。该文件位于 `__mocks__` 目录下，遵循 Jest 的 manual mock 协议，当测试代码导入对应模块时，Jest 会自动使用此 mock 替代真实实现。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **模拟 Bundle URL 获取** | 在测试环境中提供稳定的 Metro bundler URL 返回值 |
| **消除 NativeModules 依赖** | 避免测试运行时依赖真实的 React Native 原生模块 |
| **保障测试一致性** | 确保所有测试用例在相同的 URL 环境下执行 |

### 1.3 解决的问题

在 Expo/React Native 应用中，`getBundleUrl()` 用于获取 Metro bundler 的 URL，这在开发环境中通常是 `http://localhost:8081` 或局域网 IP。但在 Jest 测试环境中：
- 没有真实的 Metro bundler 服务运行
- 无法访问 `NativeModules` 获取设备信息
- 需要稳定的返回值以避免测试不确定性

---

## 2. 功能点目的

### 2.1 模拟目标

该 mock 模拟的是 Expo 框架内部的模块，可能对应：
- `expo/src/environment/getBundleUrl.ts` (Expo 内部路径)
- 或类似功能的内部工具模块

### 2.2 实现代码

```javascript
module.exports = {
  getBundleUrl: () => 'http://localhost:8081',
};
```

### 2.3 设计决策

| 决策 | 说明 |
|------|------|
| 固定返回 `localhost:8081` | 标准 Metro bundler 默认端口，与开发环境一致 |
| 使用 CommonJS 导出 | Jest mock 模块的标准格式 |
| 箭头函数实现 | 简洁的零依赖实现 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### Mock 加载流程

```
测试文件导入 'expo/src/environment/getBundleUrl'
           ↓
Jest 模块解析器检查 __mocks__/ 目录
           ↓
发现 getBundleUrl.js，返回 mock 实现
           ↓
测试代码获得 { getBundleUrl: () => 'http://localhost:8081' }
```

### 3.2 数据结构

#### 导出结构

```javascript
{
  getBundleUrl: Function // 无参数，返回字符串
}
```

#### 返回值

| 属性 | 类型 | 值 | 说明 |
|------|------|-----|------|
| URL | string | `'http://localhost:8081'` | Metro bundler 默认地址 |

### 3.3 与真实实现的对比

**真实 Expo 实现** (概念性):
```typescript
// expo/src/environment/getBundleUrl.ts (推测)
export function getBundleUrl(): string {
  if (global.__DEV__) {
    // 从 NativeModules 获取 dev server URL
    return NativeModules.DevSettings?.debugHttpHost || 'http://localhost:8081';
  }
  // 生产环境返回本地 bundle 路径
  return 'file://...';
}
```

**Mock 实现**:
- 简化为固定返回值
- 消除对 `NativeModules` 的依赖
- 专注于测试环境的最小可用实现

---

## 4. 关键代码路径与文件引用

### 4.1 直接相关文件

```
ui/mobile/
├── jest.config.js                    # Jest 配置，定义 testPathIgnorePatterns
├── jest.setup.pre.js                 # 预定义全局对象
├── jest.setup.ts                     # 模块级 mock 配置
└── src/__tests__/__mocks__/
    └── getBundleUrl.js               # ← 本文件
```

### 4.2 配置关联

**jest.config.js** (行 10):
```javascript
testPathIgnorePatterns: ['/node_modules/', '/__mocks__/']
```
- 确保 `__mocks__` 目录中的文件不会被当作测试用例执行
- mock 文件仅通过 Jest 的模块解析机制被加载

### 4.3 调用方分析

该 mock 的调用方是 **Jest 模块解析器**，而非直接的代码导入。当测试代码或源码中出现对应模块的导入时：

```typescript
// 假设的导入场景 (可能在 Expo 内部或测试代码中)
import { getBundleUrl } from 'expo/src/environment/getBundleUrl';

// Jest 会自动替换为:
const { getBundleUrl } = require('__mocks__/getBundleUrl.js');
```

### 4.4 与 jest.setup.pre.js 的关系

**jest.setup.pre.js** (行 31-36):
```javascript
Object.defineProperty(globalThis, '__ExpoImportMetaRegistry', {
  value: { url: 'http://localhost:8081' },
  configurable: false,
  enumerable: false,
  writable: true,
});
```

- `jest.setup.pre.js` 定义全局 `__ExpoImportMetaRegistry`
- `getBundleUrl.js` 提供模块级别的 mock 实现
- 两者都使用相同的 URL (`http://localhost:8081`)，保持一致性

---

## 5. 依赖与外部交互

### 5.1 依赖关系

| 依赖 | 类型 | 说明 |
|------|------|------|
| Jest 30+ | 测试框架 | 提供 manual mock 机制 |
| jest-expo | Preset | Expo 的 Jest 预设配置 |
| Expo ~55.0.4 | 框架 | 被模拟的目标框架版本 |

### 5.2 外部交互

该 mock 模块**无外部交互**，是一个纯函数实现：
- 不访问网络
- 不读取文件系统
- 不依赖其他模块

### 5.3 版本兼容性

| 组件 | 版本 | 兼容性说明 |
|------|------|-----------|
| Expo | ~55.0.4 | 当前验证版本 |
| Jest | 30.2.0 | 支持 ESM/CJS 混合 |
| jest-expo | ^55.0.9 | 提供 React Native 环境模拟 |

**注意**: Expo 升级时可能需要同步更新 mock，如果内部模块结构发生变化。

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 风险 1: URL 硬编码

**问题**: 固定返回 `'http://localhost:8081'`，无法测试不同 URL 场景。

**影响**: 
- 如果业务逻辑需要处理不同 base URL，mock 无法支持相关测试
- 与 `jest.setup.pre.js` 中的 URL 定义重复，增加维护负担

**缓解**: 当前仅用于基础模块加载，不直接影响业务逻辑测试。

#### 风险 2: Expo 版本升级兼容性

**问题**: Expo 内部模块路径或导出方式可能改变。

**影响**: 
- Mock 可能失效，导致测试崩溃或不可预期的行为
- 需要手动验证和更新

**缓解**: 在升级 Expo 时，检查 `getBundleUrl` 相关模块的变更日志。

### 6.2 边界情况

#### 边界 1: ESM vs CommonJS

当前使用 CommonJS (`module.exports`)，如果未来 Jest 配置改为优先使用 ESM，可能需要调整：

```javascript
// 可能的 ESM 版本
export const getBundleUrl = () => 'http://localhost:8081';
```

#### 边界 2: 与全局对象的同步

如果 `jest.setup.pre.js` 中的 URL 定义改变，但 `getBundleUrl.js` 未同步更新，可能导致不一致：
- 全局: `globalThis.__ExpoImportMetaRegistry.url`
- 模块: `getBundleUrl()` 返回值

### 6.3 改进建议

#### 建议 1: 统一 URL 配置

创建共享常量文件，避免硬编码重复：

```javascript
// src/__tests__/__mocks__/constants.js
module.exports = {
  MOCK_BUNDLE_URL: 'http://localhost:8081',
};

// getBundleUrl.js
const { MOCK_BUNDLE_URL } = require('./constants');
module.exports = {
  getBundleUrl: () => MOCK_BUNDLE_URL,
};
```

#### 建议 2: 添加版本注释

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
module.exports = {
  getBundleUrl: () => 'http://localhost:8081',
};
```

#### 建议 3: 支持可配置 URL

如果需要测试不同 URL 场景：

```javascript
let mockUrl = 'http://localhost:8081';

module.exports = {
  getBundleUrl: () => mockUrl,
  // 测试工具函数
  __setMockUrl: (url) => { mockUrl = url; },
  __resetMockUrl: () => { mockUrl = 'http://localhost:8081'; },
};
```

#### 建议 4: 添加基础验证测试

```typescript
// src/__tests__/__mocks__/getBundleUrl.verify.test.ts
describe('getBundleUrl mock', () => {
  it('returns expected default URL', () => {
    const { getBundleUrl } = require('./getBundleUrl');
    expect(getBundleUrl()).toBe('http://localhost:8081');
  });
});
```

---

## 附录: 相关文件清单

| 文件路径 | 说明 |
|----------|------|
| `ui/mobile/jest.config.js` | Jest 主配置 |
| `ui/mobile/jest.setup.pre.js` | 全局预定义脚本 |
| `ui/mobile/jest.setup.ts` | 模块 mock 配置 |
| `ui/mobile/package.json` | 依赖定义，包含 expo ~55.0.4 |

---

*文档结束*
