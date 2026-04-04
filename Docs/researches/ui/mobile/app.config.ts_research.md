# ui/mobile/app.config.ts 深度研究文档

## 场景与职责

`app.config.ts` 是 WiFi-DensePose 移动应用的 Expo 动态配置文件，用于在构建时动态生成应用配置。该文件采用 TypeScript 编写，支持类型检查和条件逻辑，补充静态的 `app.json` 配置，专门处理需要运行时计算或环境变量注入的配置项。

### 项目定位
- **所属项目**: WiFi-DensePose 移动客户端（ui/mobile/）
- **技术栈**: Expo SDK 55 + React Native + TypeScript
- **配置类型**: Expo Config Plugin 动态配置

### 核心职责
1. 定义应用元数据（名称、标识符、版本）
2. 配置平台特定包名（iOS Bundle ID / Android Package）
3. 支持环境变量动态注入（预留扩展点）
4. 与 EAS Build 服务集成

---

## 功能点目的

### 1. 应用身份标识
- 定义应用在 App Store 和 Google Play 的唯一标识
- 配置跨平台一致的包名规范

### 2. 动态配置能力
- 支持基于环境变量的配置切换（开发/生产环境）
- 允许使用 TypeScript 逻辑进行条件配置

### 3. EAS Build 集成
- 为 Expo Application Services (EAS) 提供构建配置
- 支持自动化版本管理和代码签名

### 4. 配置分层
- 静态配置（app.json）处理 UI 相关配置
- 动态配置（app.config.ts）处理身份和构建相关配置

---

## 具体技术实现

### 配置结构解析

```typescript
export default {
  name: 'WiFi-DensePose',                    // 应用显示名称
  slug: 'wifi-densepose',                    // Expo 项目唯一标识
  version: '1.0.0',                          // 应用版本号
  ios: {
    bundleIdentifier: 'com.ruvnet.wifidensepose',  // iOS Bundle ID
  },
  android: {
    package: 'com.ruvnet.wifidensepose',     // Android 包名
  },
  // 注释说明：使用 expo-env 和项目级默认配置
};
```

### 配置项详解

| 配置项 | 类型 | 值 | 技术含义 |
|--------|------|-----|----------|
| `name` | string | 'WiFi-DensePose' | 应用显示名称，出现在设备主屏幕和商店列表 |
| `slug` | string | 'wifi-densepose' | Expo 项目 URL 友好标识，用于 `expo.dev/@username/slug` |
| `version` | string | '1.0.0' | 语义化版本号，面向用户的版本标识 |
| `ios.bundleIdentifier` | string | 'com.ruvnet.wifidensepose' | iOS 应用唯一标识，反向域名格式 |
| `android.package` | string | 'com.ruvnet.wifidensepose' | Android 应用唯一标识，与 iOS 保持一致 |

### 平台特定配置

#### iOS 配置 (`ios`)
```typescript
ios: {
  bundleIdentifier: 'com.ruvnet.wifidensepose',
  // 扩展配置项（当前未启用）：
  // - buildNumber: 内部构建号
  // - supportsTablet: 是否支持 iPad
  // - infoPlist: 自定义 Info.plist 条目
  // - entitlements: 权限声明
}
```

#### Android 配置 (`android`)
```typescript
android: {
  package: 'com.ruvnet.wifidensepose',
  // 扩展配置项（当前未启用）：
  // - versionCode: 内部版本号（整数）
  // - adaptiveIcon: 自适应图标配置
  // - permissions: 权限列表
  // - softwareKeyboardLayoutMode: 键盘处理模式
}
```

### 配置继承与合并

Expo 配置系统按以下优先级合并（高优先级覆盖低优先级）：

```
1. app.config.ts (动态配置，最高优先级)
       ↓
2. app.json (静态配置)
       ↓
3. package.json (expo 字段)
       ↓
4. Expo 默认值 (最低优先级)
```

### 与 app.json 的关系

| 配置项 | app.json | app.config.ts | 说明 |
|--------|----------|---------------|------|
| name | "mobile" | "WiFi-DensePose" | TS 配置覆盖，使用品牌名 |
| slug | "mobile" | "wifi-densepose" | TS 配置覆盖，更语义化 |
| version | "1.0.0" | "1.0.0" | 一致 |
| ios.bundleIdentifier | 未定义 | 已定义 | TS 补充 |
| android.package | 未定义 | 已定义 | TS 补充 |
| orientation | "portrait" | 未定义 | 继承自 app.json |
| icon | "./assets/icon.png" | 未定义 | 继承自 app.json |

---

## 关键代码路径与文件引用

### 配置引用关系

```
app.config.ts (本文件)
    ├── 被 Expo CLI 读取
    │       ├── expo start
    │       ├── expo prebuild
    │       └── eas build
    ├── 与 app.json 合并
    │       └── 本文件优先级更高
    ├── 影响原生项目生成
    │       ├── ios/ 目录（Xcode 项目）
    │       └── android/ 目录（Gradle 项目）
    └── 与 EAS 配置关联
            └── eas.json (构建配置)
```

### 相关配置文件

| 文件路径 | 关联关系 | 说明 |
|----------|----------|------|
| `app.json` | 静态配置 | UI 相关配置（图标、启动屏、方向） |
| `eas.json` | 构建配置 | EAS Build 的构建变体定义 |
| `package.json` | 依赖定义 | Expo SDK 版本和脚本 |
| `.env.example` | 环境模板 | 环境变量参考模板 |

### 配置使用场景

```bash
# 开发模式
expo start
    └── 读取 app.config.ts 获取应用名称和 slug

# 预构建原生项目
expo prebuild
    └── 生成 ios/ android/ 目录
    └── 使用 bundleIdentifier 和 package 配置原生项目

# EAS 构建
eas build --platform ios
    └── 使用配置进行代码签名和上传
```

---

## 依赖与外部交互

### Expo 生态系统依赖

| 包/服务 | 版本/类型 | 职责 |
|---------|-----------|------|
| `expo` | ~55.0.4 | Expo SDK 核心，解析配置文件 |
| `@expo/config` | 内置 | 配置解析和合并逻辑 |
| `expo-constants` | 内置 | 运行时读取配置值 |
| EAS Build | 云服务 | 使用配置进行云端构建 |

### 运行时配置访问

应用代码中通过 `expo-constants` 访问配置：

```typescript
import Constants from 'expo-constants';

// 获取应用名称
const appName = Constants.expoConfig?.name; // 'WiFi-DensePose'

// 获取版本号
const version = Constants.expoConfig?.version; // '1.0.0'

// 获取 iOS Bundle ID
const iosBundleId = Constants.expoConfig?.ios?.bundleIdentifier;
```

### 与 EAS Build 集成

```
eas.json
    ├── build.development
    │       └── 使用 app.config.ts 配置进行开发构建
    ├── build.preview
    │       └── 使用 app.config.ts 配置进行预览构建
    └── build.production
            └── 使用 app.config.ts 配置进行生产构建
            └── autoIncrement: true 自动递增版本号
```

---

## 风险、边界与改进建议

### 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 版本号硬编码 | 中 | `version: '1.0.0'` 需手动更新，易遗漏 |
| 缺少 versionCode/buildNumber | 中 | Android/iOS 内部版本号未配置 |
| 环境变量注释化 | 低 | 注释说明使用 expo-env，但未实际实现 |
| 缺少隐私合规配置 | 中 | 未配置隐私政策 URL、广告标识符使用声明 |

### 边界限制

1. **配置合并规则**
   - 数组类型配置会完全覆盖而非合并
   - 嵌套对象会浅合并

2. **原生项目生成时机**
   - `expo prebuild` 后修改配置需重新执行 prebuild
   - 开发客户端（development client）需重新构建

3. **EAS 构建缓存**
   - 配置变更可能触发完整重新构建
   - 大版本升级需清理 EAS 缓存

### 改进建议

#### 短期优化

1. **添加版本号自动化**
```typescript
// 从 package.json 同步版本号
import pkg from './package.json';

export default {
  version: pkg.version,
  // ...
};
```

2. **配置内部版本号**
```typescript
export default {
  ios: {
    bundleIdentifier: 'com.ruvnet.wifidensepose',
    buildNumber: '1',  // 每次提交递增
  },
  android: {
    package: 'com.ruvnet.wifidensepose',
    versionCode: 1,    // 整数，每次发布递增
  },
};
```

3. **环境变量支持**
```typescript
export default {
  name: process.env.APP_NAME || 'WiFi-DensePose',
  ios: {
    bundleIdentifier: process.env.IOS_BUNDLE_ID || 'com.ruvnet.wifidensepose',
  },
  // ...
};
```

#### 中期增强

1. **添加隐私和合规配置**
```typescript
export default {
  privacy: 'unlisted',  // 或 'public'
  githubUrl: 'https://github.com/ruvnet/wifi-densepose',
  // iOS 特定合规
  ios: {
    config: {
      usesNonExemptEncryption: false,  // 出口合规
    },
  },
};
```

2. **深度链接配置**
```typescript
export default {
  scheme: 'wifidensepose',  // 自定义 URL Scheme
  ios: {
    associatedDomains: ['applinks:ruvnet.github.io'],
  },
  android: {
    intentFilters: [
      {
        action: 'VIEW',
        data: [{ scheme: 'https', host: 'ruvnet.github.io' }],
        category: ['BROWSABLE', 'DEFAULT'],
      },
    ],
  },
};
```

3. **插件扩展**
```typescript
import withCustomConfig from './plugins/custom-config';

export default {
  plugins: [
    ['expo-build-properties', { ios: { newArchEnabled: true } }],
    withCustomConfig,
  ],
};
```

#### 长期规划

1. **多环境配置**
```typescript
// app.config.ts
export default ({ config }) => {
  const environment = process.env.ENVIRONMENT || 'development';
  
  const envConfig = {
    development: {
      name: 'WiFi-DensePose (Dev)',
      ios: { bundleIdentifier: 'com.ruvnet.wifidensepose.dev' },
    },
    production: {
      name: 'WiFi-DensePose',
      ios: { bundleIdentifier: 'com.ruvnet.wifidensepose' },
    },
  };
  
  return {
    ...config,
    ...envConfig[environment],
  };
};
```

2. **CI/CD 集成**
   - 在 GitHub Actions 中自动递增 versionCode/buildNumber
   - 根据分支自动切换 bundleIdentifier（dev/staging/prod）

3. **配置验证**
```typescript
import { ExpoConfig } from '@expo/config-types';
import { validateConfig } from './config-validator';

const config: ExpoConfig = {
  // ...配置
};

validateConfig(config);  // 构建时验证
export default config;
```

---

## 附录：配置调试命令

```bash
# 查看合并后的完整配置
npx expo config

# 查看特定平台配置
npx expo config --platform ios
npx expo config --platform android

# 验证配置有效性
npx expo config --type introspect

# 查看 EAS 构建配置
eas build:configure
```

---

## 附录：配置优先级示例

```typescript
// app.config.ts 输出
{ name: 'WiFi-DensePose', version: '1.0.0' }

// app.json 内容
{ name: 'mobile', version: '1.0.0', orientation: 'portrait' }

// 最终合并结果
{
  name: 'WiFi-DensePose',      // TS 配置优先
  version: '1.0.0',            // 相同值
  orientation: 'portrait'      // 继承自 app.json
}
```
