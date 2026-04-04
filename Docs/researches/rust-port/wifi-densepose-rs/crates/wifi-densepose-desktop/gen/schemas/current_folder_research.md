# wifi-densepose-desktop/gen/schemas 目录研究文档

## 1. 场景与职责

### 1.1 目录定位

`rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/gen/schemas/` 目录是 **Tauri v2 桌面应用** 的**权限能力配置中心**，负责定义和管理应用程序的 IPC (Inter-Process Communication) 安全能力边界。

### 1.2 核心职责

该目录包含 5 个 JSON 文件，共同构成 Tauri 应用的**能力系统 (Capability System)**：

| 文件 | 职责 |
|------|------|
| `capabilities.json` | 应用级能力配置，定义主窗口可访问的权限集合 |
| `desktop-schema.json` | Tauri 桌面平台能力定义的 JSON Schema |
| `macOS-schema.json` | macOS 特定能力定义的 JSON Schema |
| `windows-schema.json` | Windows 特定能力定义的 JSON Schema |
| `acl-manifests.json` | ACL (Access Control List) 清单，定义所有可用权限 |

### 1.3 在架构中的位置

```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (WebView)                       │
├─────────────────────────────────────────────────────────────┤
│                    Tauri Runtime                            │
│  ┌─────────────────────────────────────────────────────┐  │
│  │              Capability System                        │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │  │
│  │  │ capabilities │  │   schemas   │  │    acl      │ │  │
│  │  │   .json     │  │   .json     │  │  manifests  │ │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘ │  │
│  └─────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│              Rust Backend (Commands)                        │
│  - discovery.rs  - flash.rs  - ota.rs  - wasm.rs           │
│  - server.rs     - provision.rs  - settings.rs             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 安全能力边界控制

Tauri v2 采用**能力 (Capability)** 机制替代了 v1 的 allowlist 配置，实现更细粒度的权限控制：

- **窗口级隔离**: 不同窗口可拥有不同能力集
- **权限最小化**: 仅授予必要的 IPC 权限
- **运行时验证**: 每次 IPC 调用都验证权限

### 2.2 当前配置的能力集

根据 `capabilities.json`，RuView 桌面应用授予主窗口以下权限：

```json
{
  "identifier": "default",
  "description": "RuView default capability set",
  "local": true,
  "windows": ["main"],
  "permissions": [
    "core:default",
    "shell:allow-execute",
    "shell:allow-open",
    "dialog:allow-open",
    "dialog:allow-save"
  ]
}
```

| 权限 | 目的 |
|------|------|
| `core:default` | 核心插件默认权限集（path/event/window/webview/app/image/resources/menu/tray） |
| `shell:allow-execute` | 允许执行外部命令（用于调用 espflash 烧录固件） |
| `shell:allow-open` | 允许打开外部链接/文件 |
| `dialog:allow-open` | 允许打开文件选择对话框（选择固件文件） |
| `dialog:allow-save` | 允许打开保存文件对话框 |

### 2.3 各 Schema 文件目的

#### desktop-schema.json
- **作用**: 定义 Tauri 桌面平台通用的能力配置格式
- **内容**: CapabilityFile 的 JSON Schema，包含 Capability、PermissionEntry、Identifier 等定义
- **用途**: IDE 自动补全、配置验证

#### macOS-schema.json / windows-schema.json
- **作用**: 平台特定能力定义
- **内容**: 继承 desktop-schema，添加平台特有权限（如 macOS 的 dock 控制、Windows 的窗口样式）
- **用途**: 跨平台差异化权限管理

#### acl-manifests.json
- **作用**: 完整的权限清单，定义所有可用权限及其元数据
- **内容**: 每个插件的权限定义，包括 identifier、description、commands allow/deny 列表
- **用途**: 运行时权限验证、文档生成

---

## 3. 具体技术实现

### 3.1 能力系统数据流

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Frontend   │────▶│   Tauri IPC  │────▶│  Capability  │
│   JS/TS      │     │   Runtime    │     │   Check      │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                 │
                    ┌──────────────┐            │
                    │   Deny       │◀───────────┤ (fail)
                    │   Response   │            │
                    └──────────────┘            │ (pass)
                                                ▼
                                        ┌──────────────┐
                                        │  Rust        │
                                        │  Command     │
                                        └──────────────┘
```

### 3.2 关键数据结构

#### Capability 结构
```rust
// 对应 JSON Schema 定义
struct Capability {
    identifier: String,           // 唯一标识
    description: String,          // 描述
    local: bool,                  // 本地 URL 启用
    windows: Vec<String>,         // 适用窗口（glob 模式）
    webviews: Vec<String>,        // 适用 webview
    permissions: Vec<PermissionEntry>, // 权限列表
    platforms: Option<Vec<Target>>,    // 目标平台限制
}
```

#### PermissionEntry 结构
```rust
enum PermissionEntry {
    // 简单权限引用
    Identifier(String),  // 如 "shell:allow-execute"
    
    // 带作用域的权限
    Scoped {
        identifier: String,
        allow: Option<Vec<Value>>,  // 允许的资源
        deny: Option<Vec<Value>>,   // 拒绝的资源
    },
}
```

### 3.3 Schema 验证流程

```
┌─────────────────┐
│  tauri.conf.json │──┐
└─────────────────┘  │
                     ▼
┌─────────────────┐  ┌─────────────────┐
│ capabilities.json│─▶│  Schema         │
└─────────────────┘  │  Validation     │
                     │  (tauri-build)  │
┌─────────────────┐  │                 │
│ *.schema.json   │──┤                 │
└─────────────────┘  └────────┬────────┘
                              ▼
                    ┌─────────────────┐
                    │  Embedded in    │
                    │  Binary         │
                    └─────────────────┘
```

### 3.4 与代码的关联

#### 命令注册 (src/lib.rs)
```rust
.invoke_handler(tauri::generate_handler![
    // Discovery
    discovery::discover_nodes,
    discovery::list_serial_ports,
    // ... 其他命令
])
```

每个命令的调用都需要通过 Capability 验证：
- `shell:allow-execute` → 允许 `flash.rs` 调用 `espflash` 命令
- `dialog:allow-open` → 允许选择固件文件

#### 状态管理 (src/state.rs)
```rust
pub struct AppState {
    pub discovery: Mutex<DiscoveryState>,
    pub server: Mutex<ServerState>,
    pub flash: Mutex<FlashState>,
    pub ota: Mutex<OtaState>,
    pub settings: Mutex<SettingsState>,
}
```

状态访问不受 Capability 限制，但前端通过 IPC 调用命令时受 Capability 约束。

---

## 4. 关键代码路径与文件引用

### 4.1 文件清单

| 文件路径 | 类型 | 大小 | 说明 |
|---------|------|------|------|
| `capabilities.json` | 配置 | ~200B | 应用能力配置 |
| `desktop-schema.json` | Schema | ~60KB | 桌面平台能力定义 |
| `macOS-schema.json` | Schema | ~60KB | macOS 能力定义 |
| `windows-schema.json` | Schema | ~60KB | Windows 能力定义 |
| `acl-manifests.json` | 清单 | ~20KB | 完整权限清单 |

### 4.2 相关源代码文件

| 文件 | 功能 | 与 Schema 的关系 |
|------|------|-----------------|
| `src/lib.rs` | 应用入口，命令注册 | 注册的命令需要对应权限 |
| `src/commands/flash.rs` | 固件烧录 | 需要 `shell:allow-execute` |
| `src/commands/discovery.rs` | 设备发现 | 需要 `core:default` |
| `src/commands/ota.rs` | OTA 更新 | 需要网络访问权限 |
| `src/commands/wasm.rs` | WASM 管理 | 需要网络访问权限 |
| `src/commands/server.rs` | 服务器管理 | 需要 `shell:allow-execute` |
| `src/commands/provision.rs` | 设备配置 | 需要串口访问 |
| `src/commands/settings.rs` | 设置管理 | 需要文件系统权限 |
| `src/state.rs` | 状态管理 | 被 Capability 保护 |
| `build.rs` | 构建脚本 | 调用 `tauri_build::build()` 处理 schemas |

### 4.3 构建流程

```
build.rs
    │
    ▼
tauri_build::build()
    │
    ├──▶ 读取 tauri.conf.json
    │
    ├──▶ 读取 capabilities.json
    │
    ├──▶ 验证 against desktop-schema.json
    │
    ├──▶ 嵌入 schemas 到二进制
    │
    └──▶ 生成运行时能力检查代码
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `tauri` | 2.x | 核心框架，提供 Capability 系统 |
| `tauri-build` | 2.x | 构建时处理 schemas |
| `tauri-plugin-shell` | 2.x | 提供 shell 权限 |
| `tauri-plugin-dialog` | 2.x | 提供 dialog 权限 |

### 5.2 与 Tauri 核心交互

```
┌─────────────────────────────────────────┐
│           Tauri Core                    │
│  ┌─────────────────────────────────┐   │
│  │     Capability Manager          │   │
│  │  - 加载 embedded schemas        │   │
│  │  - 验证 IPC 调用权限            │   │
│  │  - 拒绝未授权访问               │   │
│  └─────────────────────────────────┘   │
└─────────────────────────────────────────┘
                    │
                    │ 运行时验证
                    ▼
┌─────────────────────────────────────────┐
│      wifi-densepose-desktop             │
│  ┌─────────────────────────────────┐   │
│  │     gen/schemas/*.json          │   │
│  │  (embedded in binary)           │   │
│  └─────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

### 5.3 前端交互

前端通过 `@tauri-apps/api` 调用后端命令：

```typescript
// 前端代码示例
import { invoke } from '@tauri-apps/api/core';
import { open } from '@tauri-apps/plugin-dialog';

// 需要 dialog:allow-open 权限
const firmwarePath = await open({
  filters: [{ name: 'Firmware', extensions: ['bin'] }]
});

// 需要 shell:allow-execute 权限（通过 flash_firmware 命令间接）
await invoke('flash_firmware', {
  port: '/dev/ttyUSB0',
  firmwarePath: firmwarePath
});
```

---

## 6. 风险、边界与改进建议

### 6.1 安全风险

#### 当前风险
| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| `shell:allow-execute` | **高** | 允许执行任意命令，若前端被 XSS 攻击可能导致系统命令执行 |
| `shell:allow-open` | 中 | 可能打开恶意链接 |
| 无作用域限制 | 中 | 当前权限无细粒度作用域控制 |

#### 风险缓解
当前配置：
```json
{
  "permissions": [
    "shell:allow-execute",  // 无作用域限制！
    "shell:allow-open"
  ]
}
```

### 6.2 边界限制

| 限制 | 说明 |
|------|------|
| 仅主窗口 | 当前能力仅应用于 `main` 窗口 |
| 本地 only | `local: true` 限制本地 URL |
| 无远程访问 | 未配置 `remote.urls`，禁止远程内容访问 |

### 6.3 改进建议

#### 1. 细化 shell 权限作用域（高优先级）
```json
{
  "identifier": "shell:allow-execute",
  "allow": [
    {
      "name": "espflash",
      "cmd": "$HOME/.cargo/bin/espflash",
      "args": ["flash", "--port", { "validator": "^/dev/tty.*$" }]
    }
  ]
}
```

#### 2. 分离窗口能力
```json
{
  "identifier": "admin-capability",
  "windows": ["admin-*"],
  "permissions": ["shell:allow-execute"]
},
{
  "identifier": "user-capability",
  "windows": ["main"],
  "permissions": ["core:default"]
}
```

#### 3. 添加平台特定能力
```json
{
  "identifier": "macos-specific",
  "platforms": ["macOS"],
  "permissions": ["core:app:allow-set-dock-visibility"]
}
```

#### 4. 版本控制建议
- 将 `gen/schemas/` 加入 `.gitignore`（如果由构建生成）
- 或保持版本控制以确保可重现构建

### 6.4 测试建议

| 测试类型 | 测试内容 |
|---------|---------|
| 权限测试 | 验证未授权命令被拒绝 |
| 作用域测试 | 验证 shell 命令作用域限制 |
| 跨平台测试 | 验证不同平台 schema 正确加载 |
| 安全测试 | 尝试绕过权限边界 |

---

## 7. 总结

`gen/schemas/` 目录是 RuView WiFi DensePose 桌面应用的**安全中枢**，通过 Tauri v2 的能力系统实现：

1. **最小权限原则**: 仅授予必要的 IPC 权限
2. **窗口隔离**: 支持多窗口差异化权限
3. **运行时验证**: 每次 IPC 调用都进行权限检查

**关键要点**:
- `capabilities.json` 是应用级配置入口
- `*-schema.json` 提供配置验证和 IDE 支持
- `acl-manifests.json` 是完整的权限清单
- 当前配置授予了较高的 shell 权限，建议细化作用域限制
