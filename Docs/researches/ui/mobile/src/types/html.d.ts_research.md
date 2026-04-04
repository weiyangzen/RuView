# html.d.ts 研究文档

## 场景与职责

`html.d.ts` 是 RuView 移动端应用的 TypeScript 模块声明文件，位于 `ui/mobile/src/types/html.d.ts`。它为核心功能提供 HTML 文件的类型支持，使 TypeScript 编译器能够识别 `*.html` 文件的导入语句。这对于使用 WebView 加载本地 HTML 资源的 React Native 应用至关重要。

## 功能点目的

### 模块声明
- **目的**: 声明 `*.html` 文件的模块类型
- **用途**: 允许在 TypeScript 代码中直接导入 HTML 文件内容
- **实现**: 使用 `declare module '*.html'` 语法

### 导出内容
- **content**: HTML 文件的字符串内容
- **类型**: `string`
- **导出方式**: 默认导出 (`export default`)

## 具体技术实现

### 模块声明语法

```typescript
declare module '*.html' {
  const content: string;
  export default content;
}
```

### 工作原理

1. **模块解析**: TypeScript 编译器遇到 `import html from './file.html'` 时，会查找匹配的模块声明
2. **类型推断**: 根据声明，导入的内容被推断为 `string` 类型
3. **运行时行为**: 实际内容由 Metro bundler 或 webpack 等构建工具处理（可能内联为字符串或作为资源引用）

### 使用场景

在 React Native WebView 组件中加载本地 HTML:
```typescript
import localHtml from './assets/viewer.html';

// 在 WebView 中使用
<WebView source={{ html: localHtml }} />
```

## 关键代码路径与文件引用

### 引用分析

通过全局搜索，未发现该类型声明文件被显式导入。这是正常的，因为：
1. TypeScript 的模块声明是全局生效的
2. 任何导入 `*.html` 的文件都会自动应用此类型声明
3. 不需要显式 `import type` 语句

### 潜在使用场景

该声明文件可能支持以下使用模式：

| 场景 | 示例代码 | 说明 |
|-----|---------|------|
| WebView 本地 HTML | `import html from './viewer.html'` | 加载可视化组件 |
| 内联 HTML 模板 | `import template from './template.html'` | 动态生成 HTML |
| 离线资源 | `import offlinePage from './offline.html'` | 离线页面内容 |

### 相关文件

虽然未找到直接引用，但以下文件可能间接受益：
- `ui/mobile/src/screens/LiveScreen/GaussianSplatWebView.tsx` - WebView 组件
- `ui/mobile/src/screens/MATScreen/MatWebView.tsx` - MAT WebView 组件

## 依赖与外部交互

### 构建工具依赖

该类型声明依赖于构建工具正确处理 `.html` 文件导入：

| 构建工具 | 配置要求 | 处理方式 |
|---------|---------|---------|
| Metro (React Native) | 需要自定义 loader | 可能内联为字符串 |
| Webpack | `raw-loader` 或内置 asset 模块 | 作为字符串导入 |
| Expo | 内置支持 | 自动处理 |

### TypeScript 配置

确保 `tsconfig.json` 包含类型声明文件的目录：
```json
{
  "compilerOptions": {
    "typeRoots": ["./src/types", "./node_modules/@types"]
  }
}
```

## 风险、边界与改进建议

### 潜在风险

1. **构建工具不匹配**:
   - 风险：类型声明假设 HTML 文件会被处理为字符串，但如果构建工具未配置相应 loader，运行时可能得到意外结果
   - 缓解：确保 Metro/webpack 配置正确处理 `.html` 文件

2. **内存占用**:
   - 风险：大型 HTML 文件被内联为字符串可能导致 bundle 体积增大
   - 缓解：考虑使用 `*.html?raw` 查询参数或动态导入

3. **平台差异**:
   - 风险：React Native 和 Web 平台对静态资源处理可能不同
   - 缓解：使用 Platform 特定代码或条件编译

### 边界情况

1. **空 HTML 文件**:
   - 导入空文件会得到空字符串 `''`
   - WebView 会渲染空白页面

2. **二进制文件误匹配**:
   - 如果存在非文本的 `.html` 文件，可能导致编码问题
   - 建议：确保 HTML 文件使用 UTF-8 编码

3. **路径解析**:
   - 相对路径 `./file.html` 和绝对路径 `/assets/file.html` 解析行为可能不同
   - 建议：统一使用相对路径或配置 alias

### 改进建议

1. **添加资源类型区分**:
   ```typescript
   // 建议：区分内联 HTML 和 URL 引用
   declare module '*.html?inline' {
     const content: string;
     export default content;
   }
   
   declare module '*.html?url' {
     const url: string;
     export default url;
   }
   ```

2. **添加内容验证**:
   ```typescript
   // 建议：使用 branded type 表示已验证的 HTML
   type SafeHTML = string & { __brand: 'SafeHTML' };
   
   declare module '*.html' {
     const content: SafeHTML;
     export default content;
   }
   ```

3. **扩展其他静态资源**:
   ```typescript
   // 建议：统一处理其他文本资源
   declare module '*.svg' {
     const content: string;
     export default content;
   }
   
   declare module '*.css' {
     const content: string;
     export default content;
   }
   ```

4. **添加 JSDoc 注释**:
   ```typescript
   /**
    * HTML file content as a string.
    * Used for inline WebView sources or HTML templates.
    */
   declare module '*.html' {
     const content: string;
     export default content;
   }
   ```

5. **考虑使用 react-native-static-server**:
   - 对于复杂的本地 HTML 应用，考虑使用静态服务器替代内联 HTML
   - 更好的资源加载支持和调试体验
