# macOS-schema.json 深度研究文档

## 文件基本信息

- **文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/gen/schemas/macOS-schema.json`
- **文件类型**: JSON Schema (Draft-07)
- **文件大小**: ~2,630 行
- **所属项目**: wifi-densepose-desktop (Tauri v2 桌面应用)
- **生成方式**: Tauri CLI 自动生成 (`tauri build` / `tauri dev`)

---

## 1. 场景与职责

### 1.1 核心定位

`macOS-schema.json` 是 Tauri v2 框架为 macOS 平台生成的**能力权限模式定义文件** (Capability Permission Schema)。它定义了前端 WebView 与 Rust 后端之间 IPC (进程间通信) 调用的完整权限控制体系。

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| **开发时** | IDE/编辑器通过该 Schema 提供 JSON 自动补全和校验 |
| **构建时** | Tauri CLI 验证 `capabilities/*.json` 文件是否符合规范 |
| **运行时** | Tauri Runtime 加载并强制执行权限控制策略 |
| **安全审计** | 审查应用请求的权限范围是否符合最小权限原则 |

### 1.3 平台特定性

该文件是 **macOS 平台特定** 的 Schema 变体，与以下文件形成平台矩阵：

- `desktop-schema.json` - 通用桌面平台 Schema
- `windows-schema.json` - Windows 平台特定 Schema
- `macOS-schema.json` - macOS 平台特定 Schema (本文件)

### 1.4 项目上下文

该文件属于 `wifi-densepose-desktop` crate，这是一个用于 **RuView WiFi DensePose** 项目的 Tauri v2 桌面前端应用，主要功能包括：

- ESP32 CSI 节点发现与管理
- 固件烧录 (Flash) 与 OTA 更新
- WASM 模块管理
- 感知服务器 (Sensing Server) 生命周期管理
- 设备配置与配网 (Provisioning)

---

## 2. 功能点目的

### 2.1 权限控制体系

该 Schema 定义了 Tauri v2 的**分层权限模型**：

```
Capability (能力组)
  └── PermissionEntry (权限条目)
        ├── Identifier (权限标识符) - 如 "shell:allow-execute"
        ├── Scope Allow (允许范围) - 可选的细粒度控制
        └── Scope Deny (拒绝范围) - 优先级的拒绝规则
```

### 2.2 核心功能模块

| 模块 | 权限前缀 | 功能描述 |
|------|----------|----------|
| **Core** | `core:*` | Tauri 核心功能 (窗口、事件、路径、菜单等) |
| **Shell** | `shell:*` | 系统命令执行、进程管理 |
| **Dialog** | `dialog:*` | 原生文件对话框 |
| **App** | `core:app:*` | 应用生命周期管理 |
| **Window** | `core:window:*` | 窗口控制与状态查询 |
| **Webview** | `core:webview:*` | WebView 控制 |

### 2.3 权限类型定义

Schema 中定义了三种权限类型：

1. **Default Permission Sets** (默认权限集)
   - 如 `core:default`, `shell:default`, `dialog:default`
   - 预定义的一组常用权限组合

2. **Allow Permissions** (允许权限)
   - 格式: `{plugin}:allow-{command}`
   - 如 `shell:allow-execute`, `dialog:allow-open`

3. **Deny Permissions** (拒绝权限)
   - 格式: `{plugin}:deny-{command}`
   - 用于显式禁用某些功能

---

## 3. 具体技术实现

### 3.1 Schema 结构定义

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CapabilityFile",
  "anyOf": [
    { "$ref": "#/definitions/Capability" },           // 单个能力
    { "type": "array", "items": { "$ref": "#/definitions/Capability" } },  // 能力数组
    { "type": "object", "properties": { "capabilities": { "type": "array" } } }  // 对象包装
  ]
}
```

### 3.2 Capability 定义 (核心数据结构)

```json
{
  "Capability": {
    "type": "object",
    "required": ["identifier", "permissions"],
    "properties": {
      "identifier": { "type": "string" },           // 能力唯一标识
      "description": { "type": "string" },          // 人类可读描述
      "local": { "type": "boolean", "default": true }, // 本地 URL 是否启用
      "remote": { "$ref": "#/definitions/CapabilityRemote" }, // 远程 URL 配置
      "windows": { "type": "array", "items": { "type": "string" } }, // 适用窗口 (glob 模式)
      "webviews": { "type": "array", "items": { "type": "string" } }, // 适用 webview
      "permissions": {                                 // 权限列表
        "type": "array",
        "items": { "$ref": "#/definitions/PermissionEntry" },
        "uniqueItems": true
      },
      "platforms": {                                   // 目标平台限制
        "type": ["array", "null"],
        "items": { "$ref": "#/definitions/Target" }
      }
    }
  }
}
```

### 3.3 PermissionEntry 定义

PermissionEntry 支持两种形式：

#### 3.3.1 简单字符串形式
```json
"shell:allow-execute"
```

#### 3.3.2 带作用域的对象形式
```json
{
  "identifier": "shell:allow-execute",
  "allow": [
    { "cmd": "/usr/bin/espflash", "name": "flash", "args": ["--port", "/dev/ttyUSB0"] }
  ],
  "deny": []
}
```

### 3.4 Shell Scope 详细定义

Schema 对 `shell:*` 权限有特殊处理，支持命令作用域限制：

```json
{
  "ShellScopeEntry": {
    "anyOf": [
      {
        // 普通命令
        "type": "object",
        "required": ["cmd", "name"],
        "properties": {
          "cmd": { 
            "type": "string",
            "description": "命令路径，支持变量: $HOME, $CONFIG, $APPDATA 等"
          },
          "name": { "type": "string" },
          "args": { "$ref": "#/definitions/ShellScopeEntryAllowedArgs" }
        }
      },
      {
        // Sidecar 命令
        "type": "object",
        "required": ["name", "sidecar"],
        "properties": {
          "name": { "type": "string" },
          "sidecar": { "type": "boolean" },
          "args": { "$ref": "#/definitions/ShellScopeEntryAllowedArgs" }
        }
      }
    ]
  }
}
```

### 3.5 支持的系统变量

Schema 定义了以下可在 `cmd` 路径中使用的变量：

| 变量 | 说明 |
|------|------|
| `$AUDIO`, `$CACHE`, `$CONFIG`, `$DATA` | 标准 XDG/系统目录 |
| `$DESKTOP`, `$DOCUMENT`, `$DOWNLOAD` | 用户常用目录 |
| `$EXE`, `$HOME`, `$PICTURE`, `$PUBLIC` | 可执行文件/用户目录 |
| `$RESOURCE`, `$TEMP`, `$LOG` | 应用资源/临时/日志目录 |
| `$APPCONFIG`, `$APPDATA`, `$APPLOCALDATA` | 应用特定目录 |
| `$APPCACHE`, `$APPLOG` | 应用缓存/日志目录 |

### 3.6 平台目标定义

```json
{
  "Target": {
    "oneOf": [
      { "description": "MacOS", "type": "string", "enum": ["macOS"] },
      { "description": "Windows", "type": "string", "enum": ["windows"] },
      { "description": "Linux", "type": "string", "enum": ["linux"] },
      { "description": "Android", "type": "string", "enum": ["android"] },
      { "description": "iOS", "type": "string", "enum": ["iOS"] }
    ]
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 相关配置文件

| 文件 | 用途 |
|------|------|
| `capabilities/default.json` | 应用实际使用的能力配置 |
| `tauri.conf.json` | Tauri 主配置文件 |
| `gen/schemas/capabilities.json` | 生成的能力映射 |
| `gen/schemas/acl-manifests.json` | ACL 清单定义 |
| `gen/schemas/desktop-schema.json` | 桌面平台通用 Schema |
| `gen/schemas/windows-schema.json` | Windows 平台 Schema |

### 4.2 当前能力配置 (capabilities/default.json)

```json
{
  "identifier": "default",
  "description": "RuView default capability set",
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

### 4.3 Rust 源码中的权限使用

#### 4.3.1 命令注册 (`src/lib.rs`)
```rust
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_shell::init())
        .plugin(tauri_plugin_dialog::init())
        .manage(state::AppState::default())
        .invoke_handler(tauri::generate_handler![
            discovery::discover_nodes,
            flash::flash_firmware,      // 使用 shell:allow-execute 调用 espflash
            ota::ota_update,            // 使用 HTTP 客户端
            wasm::wasm_list,            // 使用 HTTP 客户端
            server::start_server,       // 使用 shell:allow-execute 启动子进程
            // ... 其他命令
        ])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

#### 4.3.2 Shell 命令使用 (`src/commands/flash.rs`)
```rust
#[tauri::command]
pub async fn flash_firmware(
    app: AppHandle,
    port: String,
    firmware_path: String,
    chip: Option<String>,
    baud: Option<u32>,
) -> Result<FlashResult, String> {
    // 调用外部 espflash 命令 - 需要 shell:allow-execute 权限
    let mut cmd = Command::new("espflash");
    cmd.arg("flash");
    cmd.args(["--port", &port]);
    // ...
}
```

#### 4.3.3 Dialog 使用 (`src/commands/settings.rs`)
```rust
// 通过 tauri-plugin-dialog 使用原生对话框
// 需要 dialog:allow-open 和 dialog:allow-save 权限
```

### 4.4 构建脚本 (`build.rs`)

```rust
fn main() {
    tauri_build::build();  // 触发 Tauri 构建，生成 Schema 文件
}
```

---

## 5. 依赖与外部交互

### 5.1 生成依赖

```
Tauri CLI (cargo tauri)
    └── tauri-build (build.rs)
            └── 生成 gen/schemas/*.json
```

### 5.2 运行时依赖

| 组件 | 版本 | 用途 |
|------|------|------|
| tauri | 2.x | 核心运行时 |
| tauri-plugin-shell | 2.x | Shell 命令执行 |
| tauri-plugin-dialog | 2.x | 原生对话框 |

### 5.3 外部工具依赖

| 工具 | 用途 | 权限要求 |
|------|------|----------|
| `espflash` | ESP32 固件烧录 | `shell:allow-execute` |
| `which` | 查找可执行文件路径 | `shell:allow-execute` |

### 5.4 与 Tauri Runtime 的交互流程

```
1. 应用启动
   └── Tauri Runtime 加载 tauri.conf.json
       └── 解析 capabilities/*.json
           └── 验证权限定义是否符合 Schema
               └── 构建 ACL (Access Control List)
                   └── 前端 IPC 调用时进行权限检查
```

---

## 6. 风险、边界与改进建议

### 6.1 安全风险分析

#### 6.1.1 当前权限配置风险

```json
// capabilities/default.json
{
  "permissions": [
    "core:default",
    "shell:allow-execute",    // ⚠️ 高风险: 允许执行任意系统命令
    "shell:allow-open",       // 中等风险: 允许打开外部链接
    "dialog:allow-open",      // 低风险: 文件打开对话框
    "dialog:allow-save"       // 低风险: 文件保存对话框
  ]
}
```

**风险点**: `shell:allow-execute` 没有配置作用域限制，理论上前端可以执行任意命令。

#### 6.1.2 实际风险缓解

查看源码发现，实际命令执行是通过 Rust 后端封装实现的：

```rust
// src/commands/flash.rs - 封装好的命令
#[tauri::command]
pub async fn flash_firmware(...) -> Result<FlashResult, String> {
    // 参数已验证，命令路径固定
    let mut cmd = Command::new("espflash");
    // ...
}
```

前端**不直接**调用 shell，而是通过类型安全的 Tauri 命令调用，降低了注入风险。

### 6.2 边界情况

| 边界情况 | 行为 |
|----------|------|
| 权限未声明 | IPC 调用被拒绝，返回权限错误 |
| 窗口不匹配 | 即使权限存在，窗口标签不匹配时拒绝 |
| 平台不匹配 | macOS Schema 在 Windows 上被忽略 |
| 远程 URL | 默认禁用，需显式配置 `remote.urls` |

### 6.3 改进建议

#### 6.3.1 权限最小化

建议将 `shell:allow-execute` 替换为带作用域的精细控制：

```json
{
  "identifier": "default",
  "permissions": [
    "core:default",
    {
      "identifier": "shell:allow-execute",
      "allow": [
        { "name": "espflash", "cmd": "espflash", "args": true },
        { "name": "which", "cmd": "which", "args": ["espflash", "sensing-server"] }
      ]
    },
    "shell:allow-open",
    "dialog:allow-open",
    "dialog:allow-save"
  ]
}
```

#### 6.3.2 分离能力配置

建议按功能模块拆分能力配置：

```
capabilities/
├── default.json          # 基础能力
├── flash.json            # 固件烧录相关
├── server.json           # 感知服务器管理
├── discovery.json        # 设备发现
└── settings.json         # 设置管理
```

#### 6.3.3 平台特定优化

macOS 平台可考虑添加：

```json
{
  "permissions": [
    "core:app:allow-set-dock-visibility",    // 控制 Dock 图标显示
    "core:window:allow-set-visible-on-all-workspaces"  // 多工作区支持
  ],
  "platforms": ["macOS"]
}
```

#### 6.3.4 Schema 版本锁定

建议在 `tauri.conf.json` 中锁定 Schema 版本：

```json
{
  "tauri": {
    "security": {
      "capabilities": {
        "schema": "https://raw.githubusercontent.com/tauri-apps/tauri/dev/crates/tauri-config-schema/schema.json"
      }
    }
  }
}
```

### 6.4 监控与审计建议

1. **构建时检查**: 在 CI 中添加 `cargo tauri build` 验证权限配置
2. **依赖扫描**: 定期扫描 `tauri-plugin-*` 的安全更新
3. **权限变更审查**: 任何 `capabilities/*.json` 的变更需安全审查

---

## 7. 附录

### 7.1 权限标识符完整列表 (Schema 中定义)

#### Core 插件权限
- `core:default` - 默认核心权限集
- `core:app:*` - 应用管理 (allow/deny: app-hide, app-show, bundle-type, identifier, name, version 等)
- `core:event:*` - 事件系统 (allow/deny: emit, emit-to, listen, unlisten)
- `core:image:*` - 图像处理 (allow/deny: from-bytes, from-path, new, rgba, size)
- `core:menu:*` - 菜单管理 (20+ 个命令)
- `core:path:*` - 路径操作 (allow/deny: basename, dirname, extname, join, normalize, resolve)
- `core:resources:*` - 资源管理
- `core:tray:*` - 系统托盘
- `core:webview:*` - WebView 控制 (20+ 个命令)
- `core:window:*` - 窗口管理 (50+ 个命令)

#### Shell 插件权限
- `shell:default` - 默认 Shell 权限集 (仅 allow-open)
- `shell:allow-execute` / `shell:deny-execute` - 命令执行
- `shell:allow-kill` / `shell:deny-kill` - 进程终止
- `shell:allow-open` / `shell:deny-open` - 打开外部链接
- `shell:allow-spawn` / `shell:deny-spawn` - 进程派生
- `shell:allow-stdin-write` / `shell:deny-stdin-write` - 标准输入写入

#### Dialog 插件权限
- `dialog:default` - 默认对话框权限集
- `dialog:allow-ask` / `dialog:deny-ask` - 询问对话框
- `dialog:allow-confirm` / `dialog:deny-confirm` - 确认对话框
- `dialog:allow-message` / `dialog:deny-message` - 消息对话框
- `dialog:allow-open` / `dialog:deny-open` - 文件打开对话框
- `dialog:allow-save` / `dialog:deny-save` - 文件保存对话框

### 7.2 相关文档链接

- [Tauri v2 Capability 文档](https://tauri.app/v2/references/capabilities/)
- [Tauri v2 Security 最佳实践](https://tauri.app/v2/references/security/)
- [JSON Schema Draft-07](http://json-schema.org/draft-07/schema#)

### 7.3 文件生成时间戳

该文件由 Tauri CLI 在以下时机自动生成：
- `cargo tauri dev` - 开发服务器启动时
- `cargo tauri build` - 生产构建时
- 修改 `tauri.conf.json` 或 `capabilities/*.json` 后

**注意**: 不应手动编辑此文件，所有修改应通过 `capabilities/*.json` 和 `tauri.conf.json` 进行。

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
