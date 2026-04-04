# windows-schema.json 研究文档

## 文件基本信息

- **文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/gen/schemas/windows-schema.json`
- **文件大小**: 2,629 行，约 134KB
- **文件类型**: JSON Schema (JSON Schema Draft 07)
- **生成方式**: Tauri v2 构建时自动生成
- **关联平台**: Windows

---

## 1. 场景与职责

### 1.1 核心定位

`windows-schema.json` 是 Tauri v2 桌面应用框架生成的**能力权限模式文件 (Capability Permission Schema)**，专门用于 Windows 平台。它定义了前端 WebView 与 Rust 后端之间 IPC (Inter-Process Communication) 通信的完整权限控制规范。

### 1.2 应用场景

| 场景 | 说明 |
|------|------|
| **前端安全沙箱** | 控制 WebView 可访问的 Tauri 核心 API |
| **权限边界定义** | 限制特定窗口/插件可调用的命令集 |
| **运行时验证** | 为 Tauri 运行时提供权限校验依据 |
| **IDE 支持** | 为编辑器提供 JSON Schema 验证和自动补全 |

### 1.3 在项目中的角色

该文件属于 `wifi-densepose-desktop` crate，这是一个基于 Tauri v2 的桌面管理工具，用于：
- 发现和管理 ESP32 CSI 节点设备
- 固件刷写 (Flash) 和 OTA 更新
- WASM 模块管理
- 传感服务器生命周期管理

该 schema 文件确保前端 UI 只能访问被明确授权的 API，防止潜在的安全漏洞。

---

## 2. 功能点目的

### 2.1 能力定义 (Capability Definition)

定义应用可以声明的权限集合，包括：
- **核心插件权限**: `core:default`, `core:app:*`, `core:window:*` 等
- **Shell 权限**: `shell:allow-execute`, `shell:allow-open` 等
- **对话框权限**: `dialog:allow-open`, `dialog:allow-save` 等

### 2.2 权限标识符枚举

文件完整枚举了所有可用的权限标识符 (Permission Identifier)，共定义了 **2489+ 个权限常量**，涵盖：

| 插件命名空间 | 权限数量 | 说明 |
|-------------|---------|------|
| `core:app` | 28 | 应用元数据、主题、事件监听 |
| `core:event` | 8 | 事件系统 (emit/listen/unlisten) |
| `core:image` | 10 | 图像处理 |
| `core:menu` | 40 | 菜单管理 |
| `core:path` | 18 | 路径操作 |
| `core:resources` | 2 | 资源管理 |
| `core:tray` | 20 | 系统托盘 |
| `core:webview` | 30 | WebView 控制 |
| `core:window` | 88 | 窗口管理 |
| `dialog` | 10 | 对话框 API |
| `shell` | 10 | Shell 命令执行 |

### 2.3 范围控制 (Scope Control)

支持细粒度的权限范围定义：
- **Allow 列表**: 明确允许的操作参数
- **Deny 列表**: 明确拒绝的操作参数
- **平台限制**: 仅对特定平台生效 (macOS/Windows/Linux/Android/iOS)

### 2.4 Shell 命令范围

特别定义了 Shell 命令执行的详细范围控制：
```json
{
  "name": "command_name",
  "cmd": "/path/to/binary",
  "args": [...],
  "sidecar": false
}
```

支持变量替换: `$AUDIO`, `$CACHE`, `$CONFIG`, `$DATA`, `$HOME`, `$TEMP` 等 20+ 系统路径变量。

---

## 3. 具体技术实现

### 3.1 Schema 结构

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CapabilityFile",
  "anyOf": [
    { "$ref": "#/definitions/Capability" },
    { "type": "array", "items": { "$ref": "#/definitions/Capability" } },
    { "type": "object", "properties": { "capabilities": {...} } }
  ],
  "definitions": {
    "Capability": { ... },
    "PermissionEntry": { ... },
    "Identifier": { ... },
    "Target": { ... },
    "ShellScopeEntry": { ... }
  }
}
```

### 3.2 关键数据结构

#### 3.2.1 Capability (能力定义)

```json
{
  "identifier": "string",      // 唯一标识符
  "description": "string",     // 描述
  "windows": ["main"],         // 适用窗口 (glob 模式)
  "webviews": ["webview-1"],   // 适用 webview
  "permissions": [...],        // 权限列表
  "platforms": ["windows"],    // 平台限制
  "local": true,               // 本地 URL 启用
  "remote": { "urls": [...] }  // 远程 URL 配置
}
```

#### 3.2.2 PermissionEntry (权限条目)

两种形式：
1. **简单引用**: `"core:default"`
2. **扩展定义**:
```json
{
  "identifier": "shell:allow-execute",
  "allow": [{ "cmd": "espflash", "name": "flash" }],
  "deny": []
}
```

#### 3.2.3 Target (平台目标)

```json
{
  "oneOf": [
    { "enum": ["macOS"] },
    { "enum": ["windows"] },
    { "enum": ["linux"] },
    { "enum": ["android"] },
    { "enum": ["iOS"] }
  ]
}
```

### 3.3 权限验证流程

```
前端调用 invoke('command_name')
        ↓
Tauri 运行时拦截
        ↓
检查当前 WebView 关联的 Capability
        ↓
验证 command_name 是否在 permissions 列表中
        ↓
验证平台匹配性 (platforms)
        ↓
验证范围约束 (allow/deny)
        ↓
允许/拒绝执行
```

### 3.4 与 Tauri 配置的关系

该 schema 文件与以下配置协同工作：

| 文件 | 关系 |
|------|------|
| `capabilities/default.json` | 实际能力配置实例，必须符合 schema |
| `tauri.conf.json` | 应用主配置，引用能力文件 |
| `acl-manifests.json` | 权限清单，定义权限与命令的映射 |
| `Cargo.toml` | 依赖的插件决定可用权限集 |

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图

```
windows-schema.json
    ↑ 验证
    ├── capabilities/default.json  (运行时能力配置)
    ├── gen/schemas/capabilities.json  (编译时能力汇总)
    ├── gen/schemas/acl-manifests.json  (ACL 权限清单)
    └── Cargo.toml  (插件依赖定义)

        ↑ 使用
        src/lib.rs  (Tauri 应用构建)
            ├── commands/discovery.rs
            ├── commands/flash.rs
            ├── commands/ota.rs
            ├── commands/wasm.rs
            ├── commands/server.rs
            ├── commands/provision.rs
            └── commands/settings.rs
```

### 4.2 核心调用链

#### 4.2.1 应用启动流程

**文件**: `src/main.rs` → `src/lib.rs`
```rust
// src/lib.rs
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_shell::init())
        .plugin(tauri_plugin_dialog::init())
        .manage(state::AppState::default())
        .invoke_handler(tauri::generate_handler![...])
        .run(tauri::generate_context!())  // ← 加载 tauri.conf.json 和 capabilities
        .expect("error while running tauri application");
}
```

#### 4.2.2 命令注册

**文件**: `src/lib.rs` (第 12-49 行)
```rust
.invoke_handler(tauri::generate_handler![
    // Discovery
    discovery::discover_nodes,
    discovery::list_serial_ports,
    discovery::configure_esp32_wifi,
    // Flash
    flash::flash_firmware,
    flash::flash_progress,
    // ... 更多命令
])
```

#### 4.2.3 能力配置实例

**文件**: `capabilities/default.json`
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

### 4.3 关键命令实现文件

| 命令模块 | 文件路径 | 功能 |
|---------|---------|------|
| Discovery | `src/commands/discovery.rs` | mDNS/UDP 节点发现、串口枚举 |
| Flash | `src/commands/flash.rs` | 固件刷写、进度追踪 |
| OTA | `src/commands/ota.rs` | 无线固件更新 |
| WASM | `src/commands/wasm.rs` | WebAssembly 模块管理 |
| Server | `src/commands/server.rs` | 传感服务器进程管理 |
| Provision | `src/commands/provision.rs` | NVS 配置写入 |
| Settings | `src/commands/settings.rs` | 应用设置持久化 |

### 4.4 状态管理

**文件**: `src/state.rs`
```rust
pub struct AppState {
    pub discovery: Mutex<DiscoveryState>,
    pub server: Mutex<ServerState>,
    pub flash: Mutex<FlashState>,
    pub ota: Mutex<OtaState>,
    pub settings: Mutex<SettingsState>,
}
```

---

## 5. 依赖与外部交互

### 5.1 构建时依赖

**文件**: `Cargo.toml`
```toml
[build-dependencies]
tauri-build = { version = "2", features = [] }
```

构建脚本 `build.rs` 调用 `tauri_build::build()` 生成 schema 文件。

### 5.2 运行时依赖

| Crate | 版本 | 用途 |
|-------|------|------|
| `tauri` | 2 | 核心框架 |
| `tauri-plugin-shell` | 2 | Shell 命令执行 |
| `tauri-plugin-dialog` | 2 | 文件对话框 |

### 5.3 插件与权限映射

```
tauri-plugin-shell → shell:* 权限
                   → windows-schema.json 中的 ShellScopeEntry 定义

tauri-plugin-dialog → dialog:* 权限
                    → Identifier 枚举中的 dialog:default, dialog:allow-open 等
```

### 5.4 外部工具交互

该 schema 支持的命令与外部工具交互：

| 命令 | 外部工具 | 用途 |
|------|---------|------|
| `flash_firmware` | `espflash` | ESP32 固件刷写 |
| `discover_nodes` | mDNS/UDP | 设备发现 |
| `ota_update` | HTTP/OTA | 无线更新 |
| `start_server` | `sensing-server` | 启动传感服务器 |

### 5.5 跨平台 Schema

同目录下存在多个平台 schema：
- `desktop-schema.json` - 通用桌面平台
- `macOS-schema.json` - macOS 特定
- `windows-schema.json` - Windows 特定 (本文件)

内容基本相同，仅在平台特定权限上有差异。

---

## 6. 风险、边界与改进建议

### 6.1 安全风险

#### 6.1.1 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| `shell:allow-execute` | **高** | 允许执行任意命令，需配合 scope 限制 |
| 无 scope 的 dialog 权限 | 中 | 可能访问敏感文件路径 |
| 远程 URL 能力 | 中 | `remote.urls` 配置不当可导致本地 API 暴露 |

#### 6.1.2 当前缓解措施

```json
// capabilities/default.json
{
  "permissions": [
    "shell:allow-execute",  // ← 未限制 scope，风险点
    "shell:allow-open",
    "dialog:allow-open",
    "dialog:allow-save"
  ]
}
```

**建议**: 为 `shell:allow-execute` 添加严格的 scope 限制：
```json
{
  "identifier": "shell:allow-execute",
  "allow": [
    { "cmd": "$RESOURCE/espflash", "name": "espflash" },
    { "cmd": "$RESOURCE/sensing-server", "name": "sensing-server" }
  ]
}
```

### 6.2 技术边界

#### 6.2.1 已知限制

1. **Schema 体积**: 2,629 行，134KB，大型 IDE 可能解析缓慢
2. **权限膨胀**: 2489+ 个权限常量，理解和维护成本高
3. **平台差异**: Windows 与 macOS 的权限行为可能存在细微差异
4. **动态权限**: 不支持运行时动态添加/移除权限

#### 6.2.2 版本兼容性

- Tauri v2 的 ACL 系统与 v1 不兼容
- Schema 版本跟随 Tauri 版本更新
- 升级 Tauri 可能需要重新生成 schema

### 6.3 改进建议

#### 6.3.1 安全加固

```json
// 建议的增强配置 capabilities/secure.json
{
  "identifier": "secure",
  "windows": ["main"],
  "permissions": [
    "core:default",
    {
      "identifier": "shell:allow-execute",
      "allow": [
        { "cmd": "$RESOURCE/bin/espflash", "name": "espflash" },
        { "cmd": "$RESOURCE/bin/sensing-server", "name": "server" }
      ]
    },
    {
      "identifier": "dialog:allow-open",
      "allow": [{ "path": "$HOME/.ruview/**" }]
    }
  ],
  "platforms": ["windows"]
}
```

#### 6.3.2 代码优化

| 建议 | 优先级 | 实施方式 |
|------|--------|---------|
| 拆分权限到多个 capability 文件 | 中 | 按功能模块分离 (flash.json, ota.json, etc.) |
| 添加权限注释文档 | 低 | 在 capability JSON 中添加 description |
| 自动化权限审计 | 中 | CI 检查未使用的权限 |
| 动态权限降级 | 低 | 运行时根据用户选择调整权限 |

#### 6.3.3 测试建议

```rust
// tests/security_tests.rs
#[test]
fn test_capability_scope_restriction() {
    // 验证 shell:allow-execute 有 scope 限制
    let caps = load_capabilities();
    for perm in &caps.permissions {
        if perm.identifier.starts_with("shell:allow") {
            assert!(perm.allow.is_some(), "Shell permissions must have scope");
        }
    }
}
```

### 6.4 监控与审计

建议添加权限使用日志：
```rust
// src/lib.rs
.invoke_handler(tauri::generate_handler![...])
.setup(|app| {
    // 添加权限使用监控
    app.listen("tauri://permission-request", |event| {
        tracing::info!("Permission requested: {:?}", event);
    });
    Ok(())
})
```

---

## 7. 附录

### 7.1 相关文件清单

| 文件路径 | 类型 | 说明 |
|---------|------|------|
| `gen/schemas/windows-schema.json` | Schema | 本研究文件 |
| `gen/schemas/capabilities.json` | 配置 | 编译时能力汇总 |
| `gen/schemas/acl-manifests.json` | 配置 | 权限清单映射 |
| `capabilities/default.json` | 配置 | 默认能力配置 |
| `tauri.conf.json` | 配置 | Tauri 主配置 |
| `Cargo.toml` | 配置 | 包依赖 |
| `build.rs` | 脚本 | 构建时生成 schema |

### 7.2 参考链接

- [Tauri v2 ACL Documentation](https://tauri.app/v2/references/acl/)
- [JSON Schema Draft 07](http://json-schema.org/draft-07/schema#)
- [Tauri Capability Configuration](https://tauri.app/v2/references/config/#capability)

---

*文档生成时间: 2026-04-05*
*研究范围: 代码、配置、测试、脚本*
*排除范围: README、docs、Docs 等文档目录*
