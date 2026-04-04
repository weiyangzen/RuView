# @tauri-apps/plugin-dialog.js 研究文档

## 场景与职责

本文件是 Vite 预构建缓存文件，对应 `@tauri-apps/plugin-dialog` 模块。提供 Tauri 桌面应用的本地对话框功能，包括文件选择、保存、消息提示、确认询问等。

**核心职责**：
- 文件/目录选择对话框（open）
- 文件保存对话框（save）
- 消息提示框（message）
- 确认询问框（ask/confirm）
- 按钮配置序列化（适配 Rust 端枚举）

## 功能点目的

### 1. 文件对话框

| 函数 | 用途 | 返回值 |
|------|------|--------|
| `open(options)` | 打开文件/目录选择对话框 | `string \| string[] \| null` |
| `save(options)` | 打开文件保存对话框 | `string \| null` |

**options 配置**：
```typescript
interface OpenDialogOptions {
  multiple?: boolean;      // 允许多选
  directory?: boolean;     // 选择目录而非文件
  defaultPath?: string;    // 默认路径
  filters?: FileFilter[];  // 文件类型过滤
  title?: string;          // 对话框标题
}

interface FileFilter {
  name: string;            // 过滤描述
  extensions: string[];    // 扩展名列表（不含点）
}
```

### 2. 消息对话框

| 函数 | 用途 | 按钮类型 |
|------|------|----------|
| `message(msg, options?)` | 显示信息/警告/错误消息 | 仅确定按钮 |
| `ask(msg, options?)` | 是/否询问 | Yes/No |
| `confirm(msg, options?)` | 确认/取消询问 | OK/Cancel |

**消息类型（kind）**：
- `"info"` - 信息提示
- `"warning"` - 警告
- `"error"` - 错误

### 3. 按钮配置序列化

JavaScript 按钮配置需要转换为 Rust 端枚举格式：

```javascript
// JS 配置
{ ok: "确认", cancel: "取消" }
// ↓ 序列化为 ↓
{ OkCancelCustom: ["确认", "取消"] }

// JS 配置
{ yes: "是", no: "否", cancel: "取消" }
// ↓ 序列化为 ↓
{ YesNoCancelCustom: ["是", "否", "取消"] }

// JS 配置
{ ok: "确定" }
// ↓ 序列化为 ↓
{ OkCustom: "确定" }
```

## 具体技术实现

### 按钮序列化函数

```javascript
function buttonsToRust(buttons) {
  if (buttons === void 0) return void 0;
  if (typeof buttons === "string") return buttons;  // 直接传递字符串
  
  // Ok + Cancel 自定义
  if ("ok" in buttons && "cancel" in buttons) {
    return { OkCancelCustom: [buttons.ok, buttons.cancel] };
  }
  
  // Yes + No + Cancel 自定义
  else if ("yes" in buttons && "no" in buttons && "cancel" in buttons) {
    return { YesNoCancelCustom: [buttons.yes, buttons.no, buttons.cancel] };
  }
  
  // 仅 Ok 自定义
  else if ("ok" in buttons) {
    return { OkCustom: buttons.ok };
  }
  
  return void 0;
}
```

### 文件选择实现

```javascript
async function open(options = {}) {
  // 冻结配置对象，防止运行时修改
  if (typeof options === "object") {
    Object.freeze(options);
  }
  // 调用 Rust dialog 插件
  return await invoke("plugin:dialog|open", { options });
}
```

### 消息对话框实现

```javascript
async function message(message2, options) {
  // 支持简写：message("text", "title")
  const opts = typeof options === "string" 
    ? { title: options } 
    : options;
    
  return invoke("plugin:dialog|message", {
    message: message2.toString(),
    title: opts?.title?.toString(),
    kind: opts?.kind,
    okButtonLabel: opts?.okLabel?.toString(),
    buttons: buttonsToRust(opts?.buttons)
  });
}
```

## 关键代码路径与文件引用

### 调用方（被谁使用）

```
ui/src/pages/FlashFirmware.tsx:47
├── const { open } = await import("@tauri-apps/plugin-dialog");
├── 用于选择固件二进制文件 (.bin)
└── 配置：multiple: false, filters: [{name: "Firmware Binary", extensions: ["bin"]}]

ui/src/pages/EdgeModules.tsx:3
├── import { open } from "@tauri-apps/plugin-dialog";
└── 用于选择 WASM 模块文件

ui/src/pages/OtaUpdate.tsx:76
├── const { open } = await import("@tauri-apps/plugin-dialog");
└── 用于选择 OTA 更新文件
```

### 被调用方（依赖谁）

```
chunk-YQTFE5VL.js
└── invoke() - 调用 Rust dialog 插件命令

Rust 后端（Tauri dialog 插件）
├── plugin:dialog|open   - 文件选择
├── plugin:dialog|save   - 文件保存
├── plugin:dialog|message - 消息提示
├── plugin:dialog|ask    - 是/否询问
└── plugin:dialog|confirm - 确认/取消
```

### 实际使用案例

**FlashFirmware.tsx - 固件文件选择**：
```typescript
const pickFirmware = async () => {
  try {
    const { open } = await import("@tauri-apps/plugin-dialog");
    const selected = await open({
      multiple: false,
      filters: [
        { name: "Firmware Binary", extensions: ["bin"] },
        { name: "All Files", extensions: ["*"] },
      ],
    });
    if (selected && typeof selected === "string") {
      setFirmwarePath(selected);
    }
  } catch (err) {
    setError(err instanceof Error ? err.message : String(err));
  }
};
```

## 依赖与外部交互

### 模块依赖

```
@tauri-apps_plugin-dialog.js
├── chunk-YQTFE5VL.js
│   └── invoke() - IPC 调用核心
└── chunk-BUSYA2B4.js (间接)
```

### IPC 命令映射

| JS 函数 | IPC 命令 | Rust 对应 |
|---------|----------|-----------|
| `open()` | `plugin:dialog|open` | `dialog::open()` |
| `save()` | `plugin:dialog|save` | `dialog::save()` |
| `message()` | `plugin:dialog|message` | `dialog::message()` |
| `ask()` | `plugin:dialog|ask` | `dialog::ask()` |
| `confirm()` | `plugin:dialog|confirm` | `dialog::confirm()` |

### 构建信息

- 原始源文件：`../../node_modules/@tauri-apps/plugin-dialog/dist-js/index.js`
- 文件哈希：`615805d9`
- 无需 CommonJS 互操作
- 插件版本：`^2.6.0`

## 风险、边界与改进建议

### 风险点

1. **异步导入风险**
   - FlashFirmware.tsx 使用动态导入 `await import(...)`
   - 如果用户快速多次点击，可能导致重复打开对话框
   - 建议添加加载状态锁

2. **返回值类型**
   - `open()` 返回类型不统一：`string`（单选）/ `string[]`（多选）/ `null`（取消）
   - 需要运行时类型检查（当前代码已处理）

3. **平台差异**
   - 不同操作系统对话框行为可能有差异
   - macOS/Linux/Windows 的过滤器显示不同

### 边界条件

| 场景 | 行为 |
|------|------|
| 用户取消对话框 | 返回 `null` |
| 选择多个文件（multiple: true） | 返回 `string[]` |
| 选择单个文件（multiple: false） | 返回 `string` |
| 无效文件路径 | 返回 `null` 或抛出异常 |
| 后端对话框插件未启用 | IPC 调用失败，Promise 拒绝 |

### 改进建议

1. **添加加载锁**
   ```typescript
   const [isPicking, setIsPicking] = useState(false);
   
   const pickFirmware = async () => {
     if (isPicking) return;
     setIsPicking(true);
     try {
       const { open } = await import("@tauri-apps/plugin-dialog");
       const selected = await open({...});
       if (selected && typeof selected === "string") {
         setFirmwarePath(selected);
       }
     } finally {
       setIsPicking(false);
     }
   };
   ```

2. **统一封装**
   ```typescript
   // 建议创建 hooks/useDialog.ts
   export function useFilePicker(options: OpenDialogOptions) {
     const [isPicking, setIsPicking] = useState(false);
     
     const pick = useCallback(async (): Promise<string | null> => {
       setIsPicking(true);
       try {
         const { open } = await import("@tauri-apps/plugin-dialog");
         const result = await open(options);
         return typeof result === "string" ? result : null;
       } finally {
         setIsPicking(false);
       }
     }, []);
     
     return { pick, isPicking };
   }
   ```

3. **错误处理增强**
   - 当前仅捕获并显示错误消息
   - 建议区分用户取消和系统错误
   - 添加重试机制

4. **类型安全**
   ```typescript
   // 建议明确定义返回值类型
   type DialogResult<T extends boolean> = T extends true 
     ? string[] | null  // multiple: true
     : string | null;   // multiple: false
   ```

### 相关文件

- `chunk-YQTFE5VL.js` - 提供 IPC 调用基础设施
- `ui/src/pages/FlashFirmware.tsx` - 固件文件选择
- `ui/src/pages/EdgeModules.tsx` - WASM 模块选择
- `ui/src/pages/OtaUpdate.tsx` - OTA 文件选择
- `ui/package.json` - 定义插件依赖 `^2.6.0`
