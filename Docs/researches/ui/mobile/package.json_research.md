# package.json 研究文档

## 文件信息
- **路径**: `ui/mobile/package.json`
- **大小**: 1,574 bytes
- **类型**: NPM 包配置文件

---

## 场景与职责

`package.json` 是 React Native + Expo 移动应用的 NPM 包管理核心配置文件，位于 `ui/mobile/` 目录下。该应用是 WiFi DensePose 系统的移动端客户端，用于实时显示人体姿态估计、WiFi 信号强度扫描、区域 occupancy 可视化等功能。

### 核心职责
1. **依赖管理**: 定义生产环境和开发环境的 NPM 依赖
2. **脚本定义**: 配置应用启动、构建、测试、代码检查等命令
3. **元数据声明**: 包名、版本、入口文件等基础信息
4. **平台适配**: 支持 iOS、Android、Web 三端运行

---

## 功能点目的

### 1. 应用元数据
```json
{
  "name": "mobile",
  "version": "1.0.0",
  "main": "index.ts",
  "private": true
}
```
- `name`: 包名标识
- `version`: 语义化版本
- `main`: 应用入口文件为 `index.ts`
- `private`: 防止意外发布到 NPM

### 2. 脚本命令 (scripts)

| 命令 | 功能 | 底层工具 |
|------|------|----------|
| `start` | 启动 Expo 开发服务器 | `expo start` |
| `android` | 启动 Android 开发模式 | `expo start --android` |
| `ios` | 启动 iOS 开发模式 | `expo start --ios` |
| `web` | 启动 Web 开发模式 | `expo start --web` |
| `test` | 运行 Jest 测试 | `jest` |
| `lint` | 运行 ESLint 代码检查 | `eslint .` |

### 3. 生产依赖 (dependencies)

#### 核心框架
- **expo (~55.0.4)**: React Native 应用开发框架，提供原生模块抽象
- **react (19.2.0) / react-dom (19.2.0)**: React 核心库
- **react-native (0.83.2)**: React Native 核心
- **react-native-web (^0.21.0)**: Web 平台适配层

#### 导航与 UI
- **@react-navigation/native (^7.1.31)**: 导航核心
- **@react-navigation/bottom-tabs (^7.15.3)**: 底部标签导航
- **@expo/vector-icons (^15.0.2)**: Expo 图标库
- **react-native-safe-area-context (~5.6.2)**: 安全区域处理
- **react-native-screens (~4.23.0)**: 屏幕优化

#### 动画与手势
- **react-native-gesture-handler (~2.30.0)**: 手势处理
- **react-native-reanimated (4.2.1)**: 高性能动画

#### 网络与通信
- **axios (^1.13.6)**: HTTP 客户端
- **react-native-wifi-reborn (^4.13.6)**: WiFi 扫描原生模块
- **react-native-webview (13.16.0)**: WebView 组件

#### 状态管理
- **zustand (^5.0.11)**: 轻量级状态管理
- **@react-native-async-storage/async-storage (2.2.0)**: 本地持久化存储

#### 数据可视化
- **victory-native (^41.20.2)**: 图表库
- **three (^0.183.2) / @types/three**: 3D 渲染
- **react-native-svg (15.15.3)**: SVG 支持

### 4. 开发依赖 (devDependencies)

#### 类型定义
- **@types/react (~19.2.2)**: React 类型
- **@types/jest (^30.0.0)**: Jest 类型

#### 测试框架
- **jest (^30.2.0)**: 测试运行器
- **jest-expo (^55.0.9)**: Expo Jest 预设
- **@testing-library/react-native (^13.3.3)**: React Native 测试工具
- **@testing-library/jest-native (^5.4.3)**: Jest 匹配器扩展

#### 代码质量
- **eslint (^10.0.2)**: 代码检查
- **@typescript-eslint/eslint-plugin/parser (^8.56.1)**: TypeScript ESLint 支持
- **prettier (^3.8.1)**: 代码格式化

#### 构建工具
- **typescript (~5.9.2)**: TypeScript 编译器
- **babel-preset-expo (^55.0.10)**: Babel 预设
- **react-native-worklets (^0.7.4)**: Worklet 支持（动画）

---

## 具体技术实现

### 依赖版本策略
- **Expo SDK 55**: 使用 Expo 托管工作流
- **React 19**: 采用最新 React 版本
- **React Native 0.83**: 接近最新稳定版
- **波浪号(~)**: 锁定 minor 版本（如 `~55.0.4` 允许 55.0.x）
- **插入符(^)**: 允许兼容更新（如 `^1.13.6` 允许 1.x.x）

### 平台兼容性矩阵

| 依赖 | iOS | Android | Web | 说明 |
|------|-----|---------|-----|------|
| expo | ✓ | ✓ | ✓ | 核心框架 |
| react-native-wifi-reborn | ✓ | ✓ | ✗ | WiFi 扫描原生模块 |
| react-native-reanimated | ✓ | ✓ | ✓* | 动画库 |
| three | ✓ | ✓ | ✓ | 3D 渲染 |
| victory-native | ✓ | ✓ | ✓ | 图表 |

*Web 支持需额外配置

---

## 关键代码路径与文件引用

### 入口流程
```
package.json (main: index.ts)
    ↓
index.ts → registerRootComponent(App)
    ↓
App.tsx → 应用根组件
    ↓
RootNavigator → MainTabs → 各 Screen 组件
```

### 相关配置文件
| 文件 | 用途 | 与 package.json 关系 |
|------|------|---------------------|
| `app.json` | Expo 应用配置 | 应用元数据、图标、启动屏 |
| `app.config.ts` | 动态 Expo 配置 | 包名、Bundle ID |
| `tsconfig.json` | TypeScript 配置 | 编译选项、路径别名 |
| `babel.config.js` | Babel 转译配置 | 预设、插件 |
| `metro.config.js` | Metro 打包配置 | 模块解析 |
| `jest.config.js` | Jest 测试配置 | 测试环境 |
| `.eslintrc.js` | ESLint 规则 | 代码质量 |
| `eas.json` | EAS 构建配置 | 云构建 |

---

## 依赖与外部交互

### 运行时依赖图
```
App.tsx
├── @react-navigation/native ← 导航状态管理
├── react-native-gesture-handler ← 手势系统
├── react-native-safe-area-context ← 安全区域
├── expo-status-bar ← 状态栏
├── @/services/api.service ← axios
├── @/services/ws.service ← WebSocket
├── @/services/rssi.service ← react-native-wifi-reborn
├── @/stores/* ← zustand + async-storage
└── @/theme/ThemeContext ← 主题系统
```

### 外部服务交互
1. **HTTP API**: 通过 `axios` 与后端 REST API 通信
2. **WebSocket**: 实时接收姿态估计数据流
3. **WiFi 扫描**: 通过 `react-native-wifi-reborn` 扫描周围 WiFi 信号
4. **本地存储**: 通过 `@react-native-async-storage` 持久化设置

### 原生模块依赖
- **iOS**: 需要 Xcode、CocoaPods
- **Android**: 需要 Android SDK、NDK（部分原生模块）
- **WiFi 权限**: 需要 `ACCESS_FINE_LOCATION` 等权限

---

## 风险、边界与改进建议

### 风险点

1. **React Native 版本兼容性**
   - React Native 0.83.2 与 Expo SDK 55 的组合需要验证兼容性
   - 部分第三方库可能尚未适配 React 19

2. **WiFi 扫描权限**
   - `react-native-wifi-reborn` 需要位置权限才能扫描 WiFi
   - Android 10+ 和 iOS 13+ 有更严格的权限限制

3. **Web 平台限制**
   - WiFi 扫描在 Web 平台不可用（使用 mock 实现）
   - 部分原生功能需要 polyfill

4. **依赖版本冲突**
   - `react-native-reanimated` v4 与部分导航库可能存在冲突
   - `jest-expo` 与 `jest` 30 的兼容性需关注

### 边界条件

1. **Node.js 版本**: 建议 18.x 或 20.x LTS
2. **Expo CLI**: 需要安装 `@expo/cli` 或全局 `expo-cli`
3. **原生构建**: EAS Build 或本地 Xcode/Android Studio

### 改进建议

1. **依赖更新**
   ```json
   // 建议添加 resolutions 避免子依赖冲突
   "resolutions": {
     "@types/react": "^19.2.2"
   }
   ```

2. **脚本增强**
   ```json
   "scripts": {
     "typecheck": "tsc --noEmit",
     "test:coverage": "jest --coverage",
     "lint:fix": "eslint . --fix",
     "preinstall": "npx only-allow npm"
   }
   ```

3. **引擎约束**
   ```json
   "engines": {
     "node": ">=18.0.0",
     "npm": ">=9.0.0"
   }
   ```

4. **依赖分类**
   - 考虑将 `three` 移至 `devDependencies`（如仅在特定场景使用）
   - 评估 `react-native-web` 是否为生产必需

5. **安全审计**
   ```bash
   npm audit
   npm outdated
   ```

---

## 参考链接
- [Expo SDK 55 文档](https://docs.expo.dev/versions/v55.0.0/)
- [React Native 0.83 变更日志](https://github.com/facebook/react-native/releases)
- [Zustand 文档](https://docs.pmnd.rs/zustand)
- [React Navigation v7](https://reactnavigation.org/docs/getting-started/)
