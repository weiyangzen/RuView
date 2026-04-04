# tsconfig.json 研究文档

## 文件信息
- **路径**: `ui/mobile/tsconfig.json`
- **大小**: 152 bytes
- **类型**: TypeScript 编译器配置文件

---

## 场景与职责

`tsconfig.json` 是 WiFi DensePose 移动端应用的 TypeScript 编译配置文件。该应用基于 React Native + Expo 技术栈，需要 TypeScript 提供类型安全、智能提示和代码重构支持。

### 核心职责
1. **编译配置**: 定义 TypeScript 编译器行为
2. **类型检查**: 启用严格模式确保代码质量
3. **路径映射**: 配置模块路径别名简化导入
4. **继承扩展**: 复用 Expo 官方推荐的 TS 配置

---

## 功能点目的

### 1. 配置继承 (extends)
```json
"extends": "expo/tsconfig.base"
```
**目的**: 继承 Expo 团队维护的基础 TypeScript 配置

**expo/tsconfig.base 包含的关键配置**:
```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "lib": ["ESNext"],
    "jsx": "react-jsx",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

**继承优势**:
- 自动适配 React Native 的 Metro 打包器
- 预设 JSX 转换配置 (`react-jsx`)
- 正确处理原生模块类型
- 随 Expo SDK 更新自动优化

### 2. 严格模式 (strict)
```json
"strict": true
```
**目的**: 启用所有严格类型检查选项

**启用的具体规则**:
| 规则 | 说明 |
|------|------|
| `noImplicitAny` | 禁止隐式 any 类型 |
| `strictNullChecks` | 严格 null/undefined 检查 |
| `strictFunctionTypes` | 函数参数严格逆变检查 |
| `strictBindCallApply` | bind/call/apply 严格检查 |
| `strictPropertyInitialization` | 类属性必须初始化 |
| `noImplicitThis` | this 表达式必须明确类型 |
| `alwaysStrict` | 生成严格模式 JS |

**项目影响**:
- 需要在 `jest.setup.pre.js` 中处理全局变量类型声明
- 服务类（如 `api.service.ts`）必须明确返回值类型
- Store 状态接口必须完整定义

### 3. 基础路径 (baseUrl)
```json
"baseUrl": "."
```
**目的**: 设置模块解析的基础目录为项目根目录

**作用**:
- 配合 `paths` 实现绝对路径导入
- 简化深层目录文件的模块引用
- 避免 `../../../` 相对路径地狱

### 4. 路径别名 (paths)
```json
"paths": {
  "@/*": ["./src/*"]
}
```
**目的**: 配置 `@/` 前缀映射到 `src/` 目录

**使用示例**:
```typescript
// 不使用别名
import { apiService } from '../../../services/api.service';

// 使用别名
import { apiService } from '@/services/api.service';
```

**项目中的实际应用**:
| 文件 | 导入示例 |
|------|----------|
| `App.tsx` | `import { apiService } from '@/services/api.service';` |
| `ws.service.ts` | `import { usePoseStore } from '@/stores/poseStore';` |
| `usePoseStream.ts` | `import { wsService } from '@/services/ws.service';` |

---

## 具体技术实现

### 配置解析流程
```
tsconfig.json
    ↓ extends
expo/tsconfig.base (node_modules 中)
    ↓ 合并
最终编译配置
    ↓
TypeScript 编译器 / VSCode 语言服务
```

### Metro 打包器集成
React Native 使用 Metro 作为打包工具，TypeScript 配置需要与其协调：

1. **模块解析**: Metro 使用 `nodeModulesPaths` 解析
2. **路径别名**: 需要在 `babel.config.js` 或 `metro.config.js` 中同步配置

**当前项目配置验证**:
```javascript
// babel.config.js
module.exports = function (api) {
  api.cache(true);
  return {
    presets: ['babel-preset-expo'],
    plugins: ['react-native-reanimated/plugin']
  };
};
```
> 注意: 当前 Babel 配置未显式配置路径别名，依赖 Expo 默认支持

### VSCode 集成
`tsconfig.json` 同时作为 VSCode TypeScript 语言服务的配置源：
- 提供 IntelliSense 自动补全
- 类型错误实时提示
- 重构操作支持

---

## 关键代码路径与文件引用

### 类型定义文件
| 文件 | 用途 |
|------|------|
| `src/types/api.ts` | API 响应类型定义 |
| `src/types/mat.ts` | MAT（运动分析）类型 |
| `src/types/sensing.ts` | 感知数据类型 |
| `src/types/navigation.ts` | 导航类型定义 |
| `src/types/html.d.ts` | HTML 模块声明 |
| `src/types/react-native-wifi-reborn.d.ts` | WiFi 模块类型补充 |

### 使用 TypeScript 的核心文件
```
src/
├── services/
│   ├── api.service.ts      ← 泛型类、接口定义
│   ├── ws.service.ts       ← 私有方法、类型守卫
│   ├── rssi.service.ts     ← 平台特定类型
│   └── simulation.service.ts
├── stores/
│   ├── settingsStore.ts    ← Zustand 状态类型
│   ├── poseStore.ts
│   └── matStore.ts
├── hooks/
│   ├── usePoseStream.ts    ← 自定义 Hook 类型
│   ├── useRssiScanner.ts
│   └── useServerReachability.ts
└── screens/
    └── */index.tsx         ← 组件 Props 类型
```

### 类型使用示例
```typescript
// src/services/api.service.ts
import type { ApiError, PoseStatus } from '@/types/api';

class ApiService {
  private client: AxiosInstance;  // 显式类型声明
  
  getStatus(): Promise<PoseStatus> {
    return this.get<PoseStatus>(API_POSE_STATUS_PATH);
  }
  
  private normalizeError(error: unknown): ApiError {
    // 类型守卫
    if (axios.isAxiosError(error)) {
      const axiosError = error as AxiosError<{ message?: string }>;
      // ...
    }
  }
}
```

---

## 依赖与外部交互

### 与 Expo 的交互
```
Expo SDK 55
├── expo/tsconfig.base
│   └── 基础编译配置
├── babel-preset-expo
│   └── TypeScript 转译
└ jest-expo
    └── TypeScript 测试支持
```

### 与构建工具的交互
| 工具 | 配置交互 |
|------|----------|
| **Metro** | 读取 tsconfig paths 解析模块 |
| **Babel** | 转译 TS/TSX 文件 |
| **ESLint** | @typescript-eslint 读取类型信息 |
| **Jest** | ts-jest 或 babel-jest 编译测试文件 |
| **VSCode** | 语言服务提供智能提示 |

### 类型依赖
```json
// package.json devDependencies
{
  "@types/react": "~19.2.2",
  "@types/jest": "^30.0.0",
  "@types/three": "^0.183.1",
  "typescript": "~5.9.2"
}
```

---

## 风险、边界与改进建议

### 风险点

1. **路径别名不一致**
   - `tsconfig.json` 中配置了 `@/*` 路径
   - 但 `babel.config.js` 未显式配置对应 alias
   - **风险**: Metro 可能无法正确解析路径
   
   **验证方法**:
   ```bash
   cd ui/mobile && npx tsc --traceResolution | grep "@/"
   ```

2. **严格模式的兼容性**
   - 第三方库的类型定义可能不完全兼容 strict 模式
   - `skipLibCheck: true` 已继承自 expo 配置，可缓解此问题

3. **React 19 类型**
   - `@types/react` 版本为 `~19.2.2`
   - React 19 有 breaking changes，需确保类型定义匹配

### 边界条件

1. **模块解析策略**
   - 当前使用 `"moduleResolution": "bundler"`（来自 expo 配置）
   - 适用于 Metro 但可能与某些旧库不兼容

2. **JSX 转换**
   - 使用 `"jsx": "react-jsx"`（自动 runtime）
   - 无需手动导入 React

3. **装饰器支持**
   - 当前配置未启用实验性装饰器
   - 如需使用需添加 `"experimentalDecorators": true`

### 改进建议

1. **显式配置 Babel 路径别名**
   ```javascript
   // babel.config.js
   module.exports = function (api) {
     api.cache(true);
     return {
       presets: ['babel-preset-expo'],
       plugins: [
         'react-native-reanimated/plugin',
         [
           'module-resolver',
           {
             root: ['./src'],
             alias: {
               '@': './src',
             },
           },
         ],
       ],
     };
   };
   ```
   需安装: `npm install --save-dev babel-plugin-module-resolver`

2. **添加类型检查脚本**
   ```json
   // package.json
   "scripts": {
     "typecheck": "tsc --noEmit",
     "typecheck:watch": "tsc --noEmit --watch"
   }
   ```

3. **增强路径映射**
   ```json
   // tsconfig.json
   "paths": {
     "@/*": ["./src/*"],
     "@components/*": ["./src/components/*"],
     "@screens/*": ["./src/screens/*"],
     "@services/*": ["./src/services/*"],
     "@stores/*": ["./src/stores/*"],
     "@utils/*": ["./src/utils/*"],
     "@types/*": ["./src/types/*"]
   }
   ```

4. **添加 include/exclude 优化**
   ```json
   {
     "extends": "expo/tsconfig.base",
     "compilerOptions": {
       "strict": true,
       "baseUrl": ".",
       "paths": {
         "@/*": ["./src/*"]
       }
     },
     "include": ["src/**/*", "App.tsx", "index.ts"],
     "exclude": ["node_modules", "**/*.test.ts", "**/*.test.tsx"]
   }
   ```

5. **类型声明文件优化**
   ```json
   "compilerOptions": {
     "declaration": true,
     "declarationMap": true,
     "outDir": "./dist"
   }
   ```
   （如计划发布为库）

---

## 参考链接
- [Expo TypeScript 指南](https://docs.expo.dev/guides/typescript/)
- [TypeScript 配置参考](https://www.typescriptlang.org/tsconfig)
- [React Native TypeScript](https://reactnative.dev/docs/typescript)
- [Metro 配置文档](https://facebook.github.io/metro/docs/configuration)
