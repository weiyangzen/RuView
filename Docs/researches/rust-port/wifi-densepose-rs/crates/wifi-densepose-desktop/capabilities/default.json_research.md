# RuView Desktop Capability Configuration Research

## 文件信息

- **目标文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/capabilities/default.json`
- **文件类型**: Tauri v2 Capability Configuration (JSON)
- **所属项目**: RuView WiFi DensePose - Desktop Application
- **版本**: 0.4.4

---

## 1. 场景与职责

### 1.1 核心定位

`default.json` 是 RuView Desktop 应用的 Tauri v2 能力集（Capability）配置文件，定义了主窗口（`main`）的权限集合。它是 Tauri 安全模型的关键组成部分，负责：

1. **进程间通信权限控制**: 声明前端（React/Vite）可以调用的后端（Rust）命令和系统 API
2. **安全沙箱边界定义**: 限制 WebView 可以访问的系统资源和功能
3. **运行时权限验证**: Tauri 在调用敏感操作前会检查此配置

### 1.2 应用场景

该配置服务于 RuView Desktop 的核心功能场景：

| 场景 | 描述 | 依赖的权限 |
|------|------|-----------|
| 固件烧录 | 通过串口向 ESP32 设备烧录固件 | `shell:allow-execute` (调用 espflash) |
| 网络发现 | 发现局域网内的 ESP32 CSI 节点 | `core:default` |
| OTA 更新 | 通过 HTTP 向节点推送固件更新 | `core:default` |
| 文件选择 | 选择固件二进制文件 (.bin) | `dialog:allow-open`, `dialog:allow-save` |
| 串口配置 | 配置 ESP32 WiFi 凭证 | `shell:allow-execute` |
| 边缘模块管理 | 上传/控制 WASM 模块 | `core:default` |
| 传感服务器管理 | 启动/停止 sensing-server 进程 | `shell:allow-execute` |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                     RuView Desktop                          │
│  ┌─────────────────┐      ┌─────────────────────────────┐  │
│  │   Frontend      │      │       Backend (Rust)        │  │
│  │  (React/Vite)   │◄────►│  - commands/discovery.rs    │  │
│  │                 │ IPC  │  - commands/flash.rs        │  │
│  │ @tauri-apps/api │      │  - commands/ota.rs          │  │
│  │                 │      │  - commands/server.rs       │  │
│  └─────────────────┘      │  - commands/wasm.rs         │  │
│           ▲               └─────────────────────────────┘  │
│           │                          ▲                      │
│           │                          │                      │
│           └──────────────────────────┘                      │
│              Capability: default.json                       │
│              (Permission Enforcement)                       │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 配置内容详解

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

#### 2.1.1 元数据字段

| 字段 | 值 | 说明 |
|------|-----|------|
| `identifier` | `"default"` | 能力集唯一标识符，被 `tauri.conf.json` 引用 |
| `description` | `"RuView default capability set"` | 人类可读描述 |
| `windows` | `["main"]` | 应用此能力集的窗口标识符列表，对应 `tauri.conf.json` 中定义的窗口 |
| `permissions` | 见下文 | 权限声明数组 |

#### 2.1.2 权限项详解

| 权限 | 来源插件 | 功能描述 | 在 RuView 中的使用场景 |
|------|---------|---------|----------------------|
| `core:default` | tauri (core) | 核心默认权限，包括基本的 IPC 通信、窗口操作、文件系统读取等 | 所有 Tauri 命令调用基础 |
| `shell:allow-execute` | tauri-plugin-shell | 允许执行外部命令/程序 | 调用 `espflash` 烧录固件、启动 sensing-server |
| `shell:allow-open` | tauri-plugin-shell | 允许使用系统默认程序打开文件/URL | 打开文档、访问外部链接 |
| `dialog:allow-open` | tauri-plugin-dialog | 允许打开系统文件选择对话框 | 选择固件 .bin 文件、选择 WASM 模块 |
| `dialog:allow-save` | tauri-plugin-dialog | 允许打开系统保存对话框 | 保存日志、导出配置 |

### 2.2 权限与代码的映射关系

#### shell:allow-execute 的具体使用

```rust
// rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/flash.rs
// 第 50 行: 调用 espflash 命令行工具
let mut cmd = Command::new("espflash");
cmd.arg("flash");
cmd.args(["--port", &port]);
cmd.args(["--baud", &baud_rate.to_string()]);

// rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/server.rs
// 第 120 行: 启动 sensing-server 子进程
let child = cmd.spawn()
    .map_err(|e| format!("Failed to start server: {}", e))?;
```

#### dialog:allow-open 的具体使用

```typescript
// rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/pages/FlashFirmware.tsx
// 第 45-59 行: 选择固件文件
const pickFirmware = async () => {
  const { open } = await import("@tauri-apps/plugin-dialog");
  const selected = await open({
    multiple: false,
    filters: [
      { name: "Firmware Binary", extensions: ["bin"] },
      { name: "All Files", extensions: ["*"] },
    ],
  });
  if (selected && typeof selected === "string") setFirmwarePath(selected);
};
```

---

## 3. 具体技术实现

### 3.1 Tauri v2 能力系统架构

Tauri v2 引入了基于能力（Capability）的安全模型，替代了 v1 的 `allowlist` 配置。能力系统的工作流程：

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Frontend       │────►│  Tauri Runtime   │────►│  Capability     │
│  invoke()       │     │  (IPC Bridge)    │     │  Validation     │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                                          │
                              ┌───────────────────────────┘
                              ▼
                       ┌─────────────────┐
                       │  Permission     │
                       │  Granted?       │
                       └─────────────────┘
                              │
                    ┌─────────┴─────────┐
                    ▼                   ▼
            ┌──────────────┐    ┌──────────────┐
            │  Execute     │    │  Deny        │
            │  Command     │    │  (Error)     │
            └──────────────┘    └──────────────┘
```

### 3.2 编译时能力生成

在构建过程中，Tauri 会解析能力配置并生成 ACL（Access Control List）清单：

```rust
// build.rs
fn main() {
    tauri_build::build();
    // 生成 gen/schemas/acl-manifests.json
    // 生成 gen/schemas/capabilities.json
}
```

生成的 `capabilities.json`（精简）：
```json
{
  "default": {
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
}
```

### 3.3 运行时权限检查

当前端调用 `invoke("flash_firmware")` 时：

1. Tauri 运行时查找对应的命令处理器
2. 检查当前窗口（`main`）的能力集
3. 验证 `flash_firmware` 命令所需的权限是否在 `default` 能力集中
4. `flash_firmware` 内部调用 `Command::new("espflash")` 需要 `shell:allow-execute`
5. 权限验证通过，执行命令；否则返回权限错误

### 3.4 数据结构定义

#### 能力配置 Schema

```typescript
interface Capability {
  identifier: string;           // 唯一标识符
  description?: string;         // 描述
  windows?: string[];           // 适用的窗口标识符
  permissions: Permission[];    // 权限列表
  platforms?: Platform[];       // 可选：限制平台
}

type Permission = 
  | "core:default"
  | "shell:allow-execute"
  | "shell:allow-open"
  | "dialog:allow-open"
  | "dialog:allow-save"
  | string;  // 插件定义的自定义权限
```

---

## 4. 关键代码路径与文件引用

### 4.1 能力配置相关文件

| 文件路径 | 作用 |
|---------|------|
| `capabilities/default.json` | 主能力配置文件（本研究目标） |
| `gen/schemas/capabilities.json` | 编译生成的能力集 JSON |
| `gen/schemas/acl-manifests.json` | ACL 权限清单 |
| `tauri.conf.json` | Tauri 应用配置，引用能力集 |
| `build.rs` | 构建脚本，触发能力生成 |

### 4.2 调用方代码路径

#### 前端调用点

```
ui/src/pages/
├── FlashFirmware.tsx    # 第 45-59 行: dialog:allow-open (选择固件)
├── OtaUpdate.tsx        # 第 74-88 行: dialog:allow-open (选择固件)
├── Settings.tsx         # 设置保存/加载
└── EdgeModules.tsx      # WASM 模块上传

ui/src/App.tsx           # 第 69-76 行: core:default (invoke 调用)
```

#### 后端命令实现

```
src/commands/
├── flash.rs             # shell:allow-execute (espflash)
├── server.rs            # shell:allow-execute (sensing-server)
├── discovery.rs         # core:default
├── ota.rs               # core:default
├── wasm.rs              # core:default
├── provision.rs         # core:default
└── settings.rs          # core:default (文件系统访问)
```

### 4.3 关键代码片段

#### 4.3.1 Flash 命令中的 Shell 执行

```rust
// src/commands/flash.rs
#[tauri::command]
pub async fn flash_firmware(
    app: AppHandle,
    port: String,
    firmware_path: String,
    chip: Option<String>,
    baud: Option<u32>,
) -> Result<FlashResult, String> {
    // ... 验证固件文件 ...
    
    // 构建 espflash 命令 - 需要 shell:allow-execute
    let mut cmd = Command::new("espflash");
    cmd.arg("flash");
    cmd.args(["--port", &port]);
    cmd.args(["--baud", &baud_rate.to_string()]);
    if let Some(ref chip_type) = chip {
        cmd.args(["--chip", chip_type]);
    }
    cmd.arg("--no-monitor");
    cmd.arg(&firmware_path);
    
    // 执行命令
    let mut child = cmd.spawn()
        .map_err(|e| format!("Failed to start espflash: {}", e))?;
    
    // ... 进度跟踪 ...
}
```

#### 4.3.2 Server 命令中的进程管理

```rust
// src/commands/server.rs
#[tauri::command]
pub async fn start_server(
    app: AppHandle,
    config: ServerConfig,
    state: State<'_, AppState>,
) -> Result<ServerStartResult, String> {
    // 查找服务器二进制文件
    let server_path = find_server_binary(&app, config.server_path.as_deref())?;
    
    // 构建命令 - 需要 shell:allow-execute
    let mut cmd = Command::new(&server_path);
    
    // 配置参数
    if let Some(port) = config.http_port {
        cmd.args(["--http-port", &port.to_string()]);
    }
    // ... 更多参数 ...
    
    // 启动子进程
    let child = cmd.spawn()
        .map_err(|e| format!("Failed to start server: {}", e))?;
    
    // ... 状态管理 ...
}
```

#### 4.3.3 前端 Dialog 调用

```typescript
// ui/src/pages/FlashFirmware.tsx
const pickFirmware = async () => {
  try {
    // 动态导入插件 - 需要 dialog:allow-open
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

---

## 5. 依赖与外部交互

### 5.1 Tauri 插件依赖

| 插件 | 版本 | Cargo.toml | 用途 |
|------|------|-----------|------|
| `tauri` | 2.x | `[dependencies]` | 核心框架 |
| `tauri-plugin-shell` | 2 | `[dependencies]` | Shell 命令执行 |
| `tauri-plugin-dialog` | 2 | `[dependencies]` | 系统对话框 |
| `tauri-build` | 2 | `[build-dependencies]` | 构建时代码生成 |

### 5.2 外部程序依赖

| 程序 | 用途 | 调用位置 |
|------|------|---------|
| `espflash` | ESP32 固件烧录 | `commands/flash.rs` |
| `sensing-server` | 传感数据服务器 | `commands/server.rs` |
| `which` | 查找可执行文件路径 | `commands/flash.rs`, `commands/server.rs` |

### 5.3 前端依赖

```json
// ui/package.json (相关部分)
{
  "dependencies": {
    "@tauri-apps/api": "^2.0.0",
    "@tauri-apps/plugin-dialog": "^2.0.0"
  }
}
```

### 5.4 系统交互图

```
┌─────────────────────────────────────────────────────────────────────┐
│                         RuView Desktop                              │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │  Frontend    │  │  Tauri Core  │  │  Shell Plugin│              │
│  │  (React)     │  │  (IPC)       │  │              │              │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘              │
│         │                 │                 │                       │
│         │  invoke()       │  check perm     │  execute()            │
│         │────────────────►│────────────────►│                       │
│         │                 │  (default.json) │                       │
│         │                 │                 │                       │
└─────────┼─────────────────┼─────────────────┼───────────────────────┘
          │                 │                 │
          │                 │                 ▼
          │                 │         ┌──────────────┐
          │                 │         │  espflash    │
          │                 │         │  (external)  │
          │                 │         └──────────────┘
          │                 │
          │                 ▼
          │         ┌──────────────┐
          │         │  OS Dialog   │
          │         │  (system)    │
          │         └──────────────┘
          │
          ▼
┌─────────────────┐
│  ESP32 Device   │
│  (Serial/USB)   │
└─────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 安全风险分析

#### 6.1.1 当前权限的潜在风险

| 权限 | 风险等级 | 风险描述 | 缓解措施 |
|------|---------|---------|---------|
| `shell:allow-execute` | **高** | 允许执行任意外部命令，可能被滥用执行恶意程序 | 当前实现已限制为特定程序（espflash, sensing-server） |
| `dialog:allow-open` | 低 | 用户可选择任意文件，需配合前端验证 | 前端已限制文件类型为 .bin |
| `core:default` | 中 | 包含文件系统读取权限 | 应用仅访问必要的配置目录 |

#### 6.1.2 权限滥用场景

```rust
// 假设恶意代码通过 XSS 等方式注入：
// 如果 shell:allow-execute 没有正确限制作用域，
// 可能执行任意命令：

// 危险示例（当前实现不存在此漏洞）：
#[tauri::command]
pub async fn dangerous_command(cmd: String) -> Result<(), String> {
    // 如果直接执行用户输入的命令：
    let _ = Command::new(&cmd).spawn();  // 严重安全漏洞！
    Ok(())
}
```

**当前实现的安全性**：RuView 的实现是安全的，因为：
1. 命令名称是硬编码的（`"espflash"`, `"sensing-server"`）
2. 用户输入仅作为参数传递，且经过验证
3. 没有暴露通用的命令执行接口给前端

### 6.2 边界条件

#### 6.2.1 权限边界

```
当前配置边界：
┌─────────────────────────────────────────────────────────┐
│ 允许的操作                                              │
│  ✓ 执行 espflash 命令                                  │
│  ✓ 执行 sensing-server 命令                            │
│  ✓ 打开文件选择对话框                                  │
│  ✓ 打开保存对话框                                      │
│  ✓ 基本的 IPC 通信                                     │
├─────────────────────────────────────────────────────────┤
│ 禁止的操作（需要额外权限）                              │
│  ✗ 访问任意文件系统路径（需要 fs:allow-*）             │
│  ✗ 访问网络（需要 http:allow-*）                       │
│  ✗ 访问剪贴板（需要 clipboard:allow-*）                │
│  ✗ 访问系统通知（需要 notification:allow-*）           │
│  ✗ 访问全局快捷键（需要 globalShortcut:allow-*）       │
└─────────────────────────────────────────────────────────┘
```

#### 6.2.2 平台差异

| 平台 | shell:allow-execute 行为差异 |
|------|---------------------------|
| Windows | 使用 `CreateProcessW`，需要 `.exe` 扩展名 |
| macOS | 使用 `posix_spawn`，支持 Unix 信号 |
| Linux | 使用 `posix_spawn`，与 macOS 类似 |

### 6.3 改进建议

#### 6.3.1 权限最小化原则

**建议 1**: 将 `shell:allow-execute` 替换为更细粒度的作用域限制

```json
// 当前配置
{
  "permissions": [
    "shell:allow-execute"
  ]
}

// 建议改进：限制可执行的程序
{
  "permissions": [
    {
      "identifier": "shell:allow-execute",
      "allow": [
        { "name": "espflash", "cmd": "espflash" },
        { "name": "sensing-server", "cmd": "sensing-server" },
        { "name": "which", "cmd": "which" }
      ]
    }
  ]
}
```

**建议 2**: 添加文件系统权限限制

当前应用通过标准库 `std::fs` 访问文件，这属于 `core:default` 的一部分。建议显式声明：

```json
{
  "permissions": [
    "fs:allow-read-data",
    "fs:allow-write-data",
    {
      "identifier": "fs:scope",
      "allow": [
        "$APPData/*",
        "$DOWNLOAD/*"
      ]
    }
  ]
}
```

#### 6.3.2 多窗口场景支持

如果未来添加更多窗口（如设置窗口、日志窗口），建议分离能力集：

```json
// capabilities/default.json - 主窗口
{
  "identifier": "main",
  "windows": ["main"],
  "permissions": ["shell:allow-execute", "dialog:allow-open"]
}

// capabilities/settings.json - 设置窗口
{
  "identifier": "settings",
  "windows": ["settings"],
  "permissions": ["dialog:allow-save"]
}
```

#### 6.3.3 远程能力考虑

如果未来需要支持远程管理功能，建议添加：

```json
{
  "permissions": [
    {
      "identifier": "http:default",
      "allow": [
        { "url": "http://localhost:*" },
        { "url": "http://192.168.*:*" }
      ]
    }
  ]
}
```

### 6.4 测试建议

```rust
// tests/api_integration.rs 应添加权限测试

#[test]
fn test_capability_configuration() {
    // 验证能力配置 JSON 格式正确
    let cap_json = include_str!("../capabilities/default.json");
    let cap: serde_json::Value = serde_json::from_str(cap_json).unwrap();
    
    assert_eq!(cap["identifier"], "default");
    assert!(cap["permissions"].as_array().unwrap().contains(&"shell:allow-execute".into()));
}

#[test]
fn test_shell_execution_scope() {
    // 验证只能执行白名单中的命令
    // 这需要 Tauri 的测试工具支持
}
```

---

## 7. 总结

`default.json` 是 RuView Desktop 应用的安全基石，它：

1. **定义了应用的安全边界**：明确前端可以访问的系统功能
2. **支持核心业务流程**：固件烧录、OTA 更新、文件选择等功能依赖这些权限
3. **遵循最小权限原则**：仅声明必要的权限，没有过度授权
4. **与代码实现一致**：权限声明与实际使用场景匹配

该配置在当前应用场景下是合理的，但随着功能扩展，建议定期审查并细化权限配置，特别是 `shell:allow-execute` 的作用域限制。

---

## 附录：相关文件索引

### 配置文件
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/capabilities/default.json`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/tauri.conf.json`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/gen/schemas/capabilities.json`

### 源代码
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/lib.rs` - 命令注册
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/flash.rs`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/server.rs`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/discovery.rs`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/ota.rs`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/wasm.rs`

### 前端代码
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/App.tsx`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/pages/FlashFirmware.tsx`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/pages/OtaUpdate.tsx`
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/pages/Settings.tsx`

### 测试
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/tests/api_integration.rs`
