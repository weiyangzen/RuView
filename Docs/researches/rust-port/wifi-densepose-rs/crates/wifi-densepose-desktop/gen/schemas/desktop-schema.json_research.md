# desktop-schema.json 研究文档

> **文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/gen/schemas/desktop-schema.json`  
> **文件大小**: 134,117 字节 (2,629 行)  
> **研究执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 文件定位

`desktop-schema.json` 是 **Tauri v2 桌面应用框架** 自动生成的能力文件(JSON Schema)，用于定义和验证 RuView WiFi DensePose 桌面应用的**权限能力(Capability)**配置。该文件位于 `gen/schemas/` 目录下，是 Tauri 构建过程的产物。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **权限模式定义** | 定义应用窗口和 WebView 对 Tauri 核心、插件命令的细粒度访问控制 |
| **安全边界控制** | 通过 Capability 机制隔离 IPC 层访问，减少前端漏洞影响 |
| **配置验证** | 作为 JSON Schema 验证 `capabilities/*.json` 配置文件的合法性 |
| **跨平台支持** | 与 `macOS-schema.json`、`windows-schema.json` 并行存在，支持平台特定权限 |

### 1.3 应用场景

该 Schema 服务于 RuView Desktop —— 一个用于管理 ESP32 CSI (Channel State Information) 节点的桌面应用，支持以下核心功能：
- **节点发现**: mDNS + UDP 广播发现 ESP32 设备
- **固件烧录**: 通过串口烧录固件到 ESP32
- **OTA 更新**: 通过 HTTP 推送固件更新
- **WASM 模块管理**: 管理边缘 WASM 运行时模块
- **NVS 配置**: 配置 ESP32 的 Non-Volatile Storage
- **感知服务器管理**: 启动/停止后台 sensing-server 进程

---

## 2. 功能点目的

### 2.1 权限系统架构

Tauri v2 采用**能力(Capability)驱动**的安全模型：

```
┌─────────────────────────────────────────────────────────────┐
│                    Tauri Application                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐ │
│  │   Window    │    │   Window    │    │     WebView     │ │
│  │   (main)    │    │  (settings) │    │   (sub-webview) │ │
│  └──────┬──────┘    └──────┬──────┘    └────────┬────────┘ │
│         │                  │                    │          │
│         └──────────────────┴────────────────────┘          │
│                            │                                │
│                    ┌───────┴───────┐                        │
│                    │  Capability   │ ←── desktop-schema.json │
│                    │   Engine      │      定义验证规则       │
│                    └───────┬───────┘                        │
│                            │                                │
│         ┌──────────────────┼──────────────────┐            │
│         ▼                  ▼                  ▼            │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    │
│  │  core:app   │    │  shell:open │    │ dialog:open │    │
│  │  core:event │    │ shell:spawn │    │ dialog:save │    │
│  │  core:path  │    │             │    │             │    │
│  └─────────────┘    └─────────────┘    └─────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Schema 顶层结构

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CapabilityFile",
  "description": "Capability formats accepted in a capability file.",
  "anyOf": [
    { "description": "A single capability", "$ref": "#/definitions/Capability" },
    { "description": "A list of capabilities", "type": "array", "items": { "$ref": "#/definitions/Capability" } },
    { "description": "A list of capabilities", "type": "object", "required": ["capabilities"], "properties": { "capabilities": { "type": "array", "items": { "$ref": "#/definitions/Capability" } } } }
  ]
}
```

支持三种配置格式：
1. **单能力对象**: 直接定义一个 Capability
2. **能力数组**: 定义多个 Capability 的数组
3. **包装对象**: 通过 `capabilities` 字段包装数组

### 2.3 核心定义概览

| 定义名称 | 用途 | 行号范围 |
|---------|------|---------|
| `Capability` | 能力分组和边界机制 | 39-105 |
| `CapabilityRemote` | 远程 URL 关联配置 | 106-121 |
| `PermissionEntry` | 权限条目（标识符或扩展对象） | 122-385 |
| `Identifier` | 权限标识符枚举（核心+插件） | 386-2489 |
| `Value` | ACL 支持的值类型 | 2491-2529 |
| `Number` | ACL 数值类型 | 2530-2544 |
| `Target` | 平台目标枚举 | 2545-2584 |
| `ShellScopeEntry` | Shell 命令范围条目 | 嵌套于 PermissionEntry |
| `ShellScopeEntryAllowedArg` | Shell 参数验证规则 | 2585-2612 |
| `ShellScopeEntryAllowedArgs` | Shell 参数集合 | 2613-2628 |

---

## 3. 具体技术实现

### 3.1 Capability 结构定义

```json
{
  "Capability": {
    "type": "object",
    "required": ["identifier", "permissions"],
    "properties": {
      "identifier": { "type": "string", "description": "能力标识符" },
      "description": { "type": "string", "default": "", "description": "能力描述" },
      "remote": { "$ref": "#/definitions/CapabilityRemote" },
      "local": { "type": "boolean", "default": true, "description": "本地 URL 启用" },
      "windows": { "type": "array", "items": { "type": "string" }, "description": "影响的窗口列表（支持 glob）" },
      "webviews": { "type": "array", "items": { "type": "string" }, "description": "影响的 WebView 列表" },
      "permissions": { 
        "type": "array", 
        "items": { "$ref": "#/definitions/PermissionEntry" },
        "uniqueItems": true,
        "description": "权限列表（格式：${plugin}:${permission}）"
      },
      "platforms": { 
        "type": ["array", "null"], 
        "items": { "$ref": "#/definitions/Target" },
        "description": "目标平台限制"
      }
    }
  }
}
```

### 3.2 权限标识符系统

Schema 定义了完整的权限标识符枚举，覆盖以下插件：

#### 3.2.1 Core 插件权限 (行 386-1443)

| 插件 | 权限数量 | 说明 |
|------|---------|------|
| `core:default` | 1 | 默认核心插件集合 |
| `core:app` | 28 | 应用信息、隐藏/显示、主题设置 |
| `core:event` | 8 | 事件监听/发射 |
| `core:image` | 10 | 图像处理 |
| `core:menu` | 42 | 菜单管理 |
| `core:path` | 18 | 路径操作 |
| `core:resources` | 2 | 资源管理 |
| `core:tray` | 22 | 系统托盘 |
| `core:webview` | 38 | WebView 管理 |
| `core:window` | 116 | 窗口管理（最大权限集） |

#### 3.2.2 插件权限 (行 2357-2488)

| 插件 | 权限 | 说明 |
|------|------|------|
| `dialog` | 10 | 对话框（ask/confirm/message/open/save） |
| `shell` | 11 | Shell 命令（open/spawn/execute/kill） |

#### 3.2.3 权限命名模式

```
${plugin}:default          # 默认权限集
${plugin}:allow-${command} # 允许特定命令
${plugin}:deny-${command}  # 拒绝特定命令
```

### 3.3 Shell 权限范围控制

Shell 权限支持细粒度的命令范围控制（行 212-335）：

```json
{
  "identifier": "shell:allow-execute",
  "allow": [
    {
      "name": "espflash",
      "cmd": "$HOME/.cargo/bin/espflash",
      "args": ["flash", "--port", { "validator": "^/dev/ttyUSB[0-9]+$" }]
    }
  ],
  "deny": [
    { "name": "dangerous", "cmd": "rm", "args": ["-rf", "/"] }
  ]
}
```

**支持的环境变量替换**:
- 系统目录: `$AUDIO`, `$CACHE`, `$CONFIG`, `$DATA`, `$DESKTOP`, `$DOCUMENT`, `$DOWNLOAD`, `$EXE`, `$FONT`, `$HOME`, `$PICTURE`, `$PUBLIC`, `$RUNTIME`, `$TEMPLATE`, `$VIDEO`
- 应用目录: `$RESOURCE`, `$LOG`, `$TEMP`, `$APPCONFIG`, `$APPDATA`, `$APPLOCALDATA`, `$APPCACHE`, `$APPLOG`

### 3.4 平台目标定义

```json
{
  "Target": {
    "oneOf": [
      { "description": "MacOS.", "type": "string", "enum": ["macOS"] },
      { "description": "Windows.", "type": "string", "enum": ["windows"] },
      { "description": "Linux.", "type": "string", "enum": ["linux"] },
      { "description": "Android.", "type": "string", "enum": ["android"] },
      { "description": "iOS.", "type": "string", "enum": ["iOS"] }
    ]
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件生成链

```
tauri.conf.json ──► tauri-build ──► gen/schemas/*.json
                                        │
                                        ▼
                              desktop-schema.json (本文件)
                              macOS-schema.json
                              windows-schema.json
                              acl-manifests.json
                              capabilities.json
```

### 4.2 关键引用文件

| 文件路径 | 用途 | 与本文件关系 |
|---------|------|-------------|
| `tauri.conf.json` | Tauri 应用配置 | 触发 Schema 生成 |
| `capabilities/default.json` | 实际能力配置 | 被本 Schema 验证 |
| `Cargo.toml` | Rust 依赖定义 | 声明 tauri 插件依赖 |
| `src/lib.rs` | 应用入口 | 注册需要权限的 command |

### 4.3 实际能力配置示例

**capabilities/default.json**:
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

### 4.4 代码中权限使用点

**src/lib.rs** (命令注册):
```rust
.invoke_handler(tauri::generate_handler![
    discovery::discover_nodes,      // 使用 core:default
    flash::flash_firmware,          // 使用 shell:allow-execute
    ota::ota_update,                // 使用网络权限
    wasm::wasm_list,                // 使用网络权限
    server::start_server,           // 使用 shell:allow-spawn
    settings::get_settings,         // 使用 core:path
])
```

**src/commands/flash.rs** (Shell 权限使用):
```rust
let mut cmd = Command::new("espflash");  // 需要 shell:allow-execute
cmd.arg("flash");
cmd.args(["--port", &port]);
```

---

## 5. 依赖与外部交互

### 5.1 构建时依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `tauri-build` | 2 | 构建时生成 Schema |
| `tauri` | 2 | 运行时权限检查 |
| `tauri-plugin-shell` | 2 | Shell 权限实现 |
| `tauri-plugin-dialog` | 2 | 对话框权限实现 |

### 5.2 运行时交互

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Frontend      │────▶│  Tauri Runtime  │────▶│  Capability     │
│  (WebView)      │ IPC │  (WebView)      │ ACL │  Engine         │
└─────────────────┘     └─────────────────┘     └────────┬────────┘
                                                         │
                              ┌─────────────────────────┼─────────────────────────┐
                              ▼                         ▼                         ▼
                        ┌─────────┐              ┌─────────┐               ┌─────────┐
                        │ Allowed │              │  Deny   │               │ Scope   │
                        │         │              │         │               │ Check   │
                        └────┬────┘              └────┬────┘               └────┬────┘
                             │                        │                        │
                             ▼                        ▼                        ▼
                        ┌─────────┐              ┌─────────┐               ┌─────────┐
                        │ Execute │              │ Return  │               │ Validate│
                        │ Command │              │  Error  │               │  Scope  │
                        └─────────┘              └─────────┘               └─────────┘
```

### 5.3 与 ESP32 设备交互

桌面应用通过以下方式与 ESP32 设备交互（均需相应权限）：

| 功能 | 协议 | 端口 | 所需权限 |
|------|------|------|---------|
| mDNS 发现 | UDP | 5353 | 网络权限 |
| UDP Beacon | UDP | 5006 | 网络权限 |
| 串口通信 | Serial | - | `serialport` crate |
| OTA 更新 | HTTP | 8032 | 网络权限 |
| WASM 管理 | HTTP | 8033 | 网络权限 |
| 固件烧录 | Shell | - | `shell:allow-execute` |

---

## 6. 风险、边界与改进建议

### 6.1 安全风险

| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| **Shell 执行权限** | 高 | `shell:allow-execute` 允许执行任意命令，需配合 Scope 限制 |
| **远程 URL 能力** | 中 | `CapabilityRemote` 允许远程源访问本地系统 |
| **平台特定权限** | 低 | 不同平台 Schema 可能产生权限差异 |

**当前配置分析**:
```json
// capabilities/default.json
"permissions": [
  "core:default",
  "shell:allow-execute",  // ⚠️ 无 Scope 限制，可执行任意命令
  "shell:allow-open",
  "dialog:allow-open",
  "dialog:allow-save"
]
```

### 6.2 边界情况

| 边界 | 说明 |
|------|------|
| **Schema 版本** | 使用 JSON Schema Draft-07，需确保验证器兼容 |
| **权限继承** | 窗口匹配任意模式即获得完整能力权限 |
| **平台过滤** | `platforms` 字段为 null 时作用于所有平台 |
| **权限唯一性** | `permissions` 数组设置 `uniqueItems: true`，重复权限会报错 |

### 6.3 改进建议

#### 6.3.1 安全加固

```json
// 建议的增强配置
{
  "identifier": "default-secure",
  "description": "RuView secure capability set",
  "windows": ["main"],
  "permissions": [
    "core:default",
    {
      "identifier": "shell:allow-execute",
      "allow": [
        {
          "name": "espflash",
          "cmd": "$HOME/.cargo/bin/espflash",
          "args": ["flash", "--port", { "validator": "^(/dev/ttyUSB[0-9]+|/dev/ttyACM[0-9]+|COM[0-9]+)$" }]
        }
      ]
    },
    {
      "identifier": "shell:allow-open",
      "allow": [{ "url": "^https?://.*" }]
    },
    "dialog:allow-open",
    "dialog:allow-save"
  ]
}
```

#### 6.3.2 架构优化

| 建议 | 优先级 | 实施难度 |
|------|--------|---------|
| 拆分能力配置为多个文件（discovery.json, flash.json, ota.json） | 中 | 低 |
| 为不同窗口配置不同能力（main vs settings） | 低 | 低 |
| 添加运行时权限审计日志 | 中 | 中 |
| 实现动态权限申请（按需提升） | 低 | 高 |

#### 6.3.3 代码改进

**src/commands/flash.rs** - 添加命令白名单验证:
```rust
// 当前实现直接执行用户传入的路径
let mut cmd = Command::new("espflash");

// 建议：验证命令路径在白名单中
const ALLOWED_FLASH_TOOLS: &[&str] = &["espflash", "esptool.py", "esptool"];
```

**capabilities/flash.json** - 分离烧录权限:
```json
{
  "identifier": "flash-capability",
  "description": "Firmware flashing capability",
  "windows": ["main"],
  "permissions": [
    {
      "identifier": "shell:allow-execute",
      "allow": [
        { "name": "espflash", "cmd": "espflash", "sidecar": false }
      ]
    }
  ]
}
```

### 6.4 维护建议

1. **版本控制**: Schema 文件为生成产物，建议不纳入版本控制，或添加 `.gitattributes` 标记为 generated
2. **CI 验证**: 在 CI 中添加 `tauri capability validate` 步骤
3. **文档同步**: 更新权限时需同步更新本研究文档的"代码中权限使用点"章节
4. **安全审计**: 定期审查 `capabilities/*.json` 中的权限配置

---

## 附录：Schema 统计信息

| 指标 | 数值 |
|------|------|
| 总行数 | 2,629 |
| 定义数量 | 10 |
| 权限标识符数量 | ~400+ |
| 支持的插件 | core, dialog, shell |
| 支持的平台 | macOS, Windows, Linux, Android, iOS |

---

*文档结束*
