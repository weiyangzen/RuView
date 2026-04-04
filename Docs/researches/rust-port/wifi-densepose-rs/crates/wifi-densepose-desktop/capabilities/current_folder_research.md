# wifi-densepose-desktop/capabilities 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/capabilities`  
> **执行器**: kimi (k2p5)  
> **研究时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`capabilities` 目录位于 RuView WiFi DensePose 项目的桌面端 Tauri 应用 crate 中，是 Tauri v2 权限系统的核心配置文件存放位置。该目录仅包含一个文件 `default.json`，定义了桌面应用的**能力集（Capability Set）**。

### 1.2 架构上下文

```
wifi-densepose-desktop/          # Tauri v2 桌面应用 crate
├── capabilities/
│   └── default.json            # 本研究目标：Tauri 权限能力配置
├── src/
│   ├── commands/               # Tauri 命令处理器（7个模块）
│   ├── domain/                 # 领域模型（节点、配置、固件）
│   ├── state.rs                # 应用状态管理
│   └── lib.rs                  # Tauri 运行时入口
├── Cargo.toml                  # 依赖声明
└── tauri.conf.json            # Tauri 应用配置
```

### 1.3 核心职责

`default.json` 作为 Tauri v2 安全模型的关键组件，承担以下职责：

1. **权限声明**: 明确应用所需的系统权限（shell 执行、文件对话框等）
2. **窗口绑定**: 将权限集绑定到特定窗口（`main` 窗口）
3. **安全边界**: 限制前端 JavaScript 可调用的后端能力范围
4. **跨平台兼容**: 统一 macOS/Linux/Windows 的权限行为

---

## 2. 功能点目的

### 2.1 能力配置详解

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

| 权限标识 | 来源插件 | 功能目的 | 使用场景 |
|---------|---------|---------|---------|
| `core:default` | Tauri Core | 基础能力集（事件、窗口操作） | 所有 Tauri 应用必需 |
| `shell:allow-execute` | tauri-plugin-shell | 允许执行系统命令 | 调用 `espflash` 烧录固件 |
| `shell:allow-open` | tauri-plugin-shell | 允许打开外部文件/URL | 打开固件文件、日志目录 |
| `dialog:allow-open` | tauri-plugin-dialog | 允许打开文件选择对话框 | 选择固件文件 (.bin) |
| `dialog:allow-save` | tauri-plugin-dialog | 允许保存文件对话框 | 保存配置、导出日志 |

### 2.2 权限与功能映射

```
┌─────────────────────────────────────────────────────────────────┐
│                     RuView Desktop 功能矩阵                       │
├─────────────────────────────────────────────────────────────────┤
│  功能模块        │  需要权限              │  实现文件              │
├─────────────────────────────────────────────────────────────────┤
│  固件烧录        │  shell:allow-execute   │  commands/flash.rs     │
│  串口发现        │  (无需特殊权限)         │  commands/discovery.rs │
│  OTA 更新        │  (无需特殊权限)         │  commands/ota.rs       │
│  文件选择        │  dialog:allow-open     │  UI 前端调用            │
│  配置保存        │  dialog:allow-save     │  UI 前端调用            │
│  服务器管理      │  shell:allow-execute   │  commands/server.rs    │
│  打开日志目录    │  shell:allow-open      │  UI 前端调用            │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. 具体技术实现

### 3.1 Tauri v2 能力系统架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        Tauri v2 安全模型                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│   ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐  │
│   │   前端 UI   │───▶│  IPC Bridge │───▶│   Tauri Runtime     │  │
│   │  (React)    │    │  (Isolated) │    │                     │  │
│   └─────────────┘    └─────────────┘    └─────────────────────┘  │
│                                                  │                │
│                              ┌───────────────────┘                │
│                              ▼                                   │
│                    ┌─────────────────────┐                        │
│                    │   Capability Check  │                        │
│                    │   (capabilities/)   │                        │
│                    └─────────────────────┘                        │
│                              │                                   │
│           ┌──────────────────┼──────────────────┐                │
│           ▼                  ▼                  ▼                │
│    ┌────────────┐    ┌────────────┐    ┌────────────┐           │
│    │shell:allow │    │dialog:allow│    │ core:allow │           │
│    │ -execute   │    │ -open      │    │            │           │
│    └────────────┘    └────────────┘    └────────────┘           │
│           │                  │                  │                │
│           ▼                  ▼                  ▼                │
│    ┌────────────┐    ┌────────────┐    ┌────────────┐           │
│    │ espflash   │    │ 文件选择器  │    │ 窗口管理    │           │
│    │ 子进程     │    │            │    │            │           │
│    └────────────┘    └────────────┘    └────────────┘           │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 关键流程：权限验证

当前端调用 `invoke('flash_firmware', ...)` 时：

1. **IPC 请求**: 前端通过 `@tauri-apps/api/core` 发起 IPC 调用
2. **能力检查**: Tauri runtime 检查 `capabilities/default.json`
3. **权限匹配**: 确认 `shell:allow-execute` 已授予 `main` 窗口
4. **命令执行**: 允许调用 `commands/flash.rs` 中的 `flash_firmware` 函数
5. **子进程创建**: 使用 `std::process::Command` 执行 `espflash`

### 3.3 数据结构：权限声明

```rust
// Tauri v2 内部权限模型（概念性）
pub struct Capability {
    /// 唯一标识符
    pub identifier: String,
    /// 人类可读描述
    pub description: String,
    /// 适用的窗口标签列表
    pub windows: Vec<String>,
    /// 权限列表
    pub permissions: Vec<Permission>,
}

pub enum Permission {
    Core(CorePermission),
    Shell(ShellPermission),
    Dialog(DialogPermission),
}

pub enum ShellPermission {
    AllowExecute,
    AllowOpen,
    // ... 其他
}
```

### 3.4 协议：Tauri 命令调用

前端调用示例（TypeScript）：

```typescript
// ui/src/pages/FlashFirmware.tsx
import { invoke } from '@tauri-apps/api/core';
import { open } from '@tauri-apps/plugin-dialog';

// 使用 dialog:allow-open 权限
async function selectFirmware() {
  const selected = await open({
    multiple: false,
    filters: [{ name: 'Firmware', extensions: ['bin'] }]
  });
  return selected;
}

// 使用 shell:allow-execute 权限
async function flashDevice(port: string, firmwarePath: string) {
  return await invoke('flash_firmware', {
    port,
    firmwarePath,
    chip: 'esp32s3'
  });
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 直接相关文件

| 文件路径 | 作用 | 与本能力配置的关系 |
|---------|------|------------------|
| `capabilities/default.json` | 权限声明配置 | **本研究核心目标** |
| `Cargo.toml` | 依赖声明 | 声明 `tauri-plugin-shell`、`tauri-plugin-dialog` |
| `tauri.conf.json` | Tauri 应用配置 | 引用 `capabilities` 目录 |
| `src/lib.rs` | 运行时入口 | 初始化插件、注册命令处理器 |

### 4.2 调用方（权限使用者）

```
commands/flash.rs:70-71
    let mut child = cmd.spawn()
        .map_err(|e| format!("Failed to start espflash: {}", e))?;
    
    ▲ 需要 shell:allow-execute 权限

commands/server.rs:120
    let child = cmd.spawn()
        .map_err(|e| format!("Failed to start server: {}", e))?;
    
    ▲ 需要 shell:allow-execute 权限
```

### 4.3 被调用方（插件实现）

```
Cargo.toml:18-19
    tauri-plugin-shell = "2"
    tauri-plugin-dialog = "2"
    
    ▲ 提供 shell:* 和 dialog:* 权限的实现

src/lib.rs:8-10
    tauri::Builder::default()
        .plugin(tauri_plugin_shell::init())
        .plugin(tauri_plugin_dialog::init())
        
        ▲ 初始化权限插件
```

### 4.4 代码引用链

```
ui/src/pages/FlashFirmware.tsx
    └── invoke('flash_firmware', ...)
        └── src/lib.rs::flash_firmware
            └── src/commands/flash.rs::flash_firmware
                └── std::process::Command::spawn("espflash")
                    └── [TAURI SECURITY CHECK]
                        └── capabilities/default.json
                            └── "shell:allow-execute" ✓
```

---

## 5. 依赖与外部交互

### 5.1 依赖图谱

```
wifi-densepose-desktop/capabilities/default.json
    │
    ├── 依赖 Tauri v2 运行时
    │   └── tauri = "2"
    │
    ├── 依赖 tauri-plugin-shell
    │   └── tauri-plugin-shell = "2"
    │   └── 提供 shell:allow-execute, shell:allow-open
    │
    ├── 依赖 tauri-plugin-dialog
    │   └── tauri-plugin-dialog = "2"
    │   └── 提供 dialog:allow-open, dialog:allow-save
    │
    └── 被 tauri.conf.json 引用
        └── "$schema": ".../schema.json"
```

### 5.2 外部系统交互

| 交互目标 | 交互方式 | 所需权限 | 安全考虑 |
|---------|---------|---------|---------|
| 操作系统 Shell | 子进程 (`espflash`) | `shell:allow-execute` | 命令注入风险，参数需校验 |
| 操作系统 Shell | 打开文件/目录 | `shell:allow-open` | 路径遍历风险 |
| 操作系统对话框 | 文件选择器 | `dialog:allow-open` | 用户显式选择，相对安全 |
| 操作系统对话框 | 保存对话框 | `dialog:allow-save` | 用户显式选择，相对安全 |

### 5.3 生成文件

Tauri 构建时会根据 `capabilities/default.json` 生成：

```
gen/schemas/
├── acl-manifests.json      # 权限清单（编译时生成）
├── capabilities.json       # 能力集合并（编译时生成）
├── desktop-schema.json     # 桌面端 schema
├── macOS-schema.json       # macOS 特定 schema
└── windows-schema.json     # Windows 特定 schema
```

---

## 6. 风险、边界与改进建议

### 6.1 安全风险分析

#### 6.1.1 当前风险

| 风险项 | 严重程度 | 说明 |
|-------|---------|------|
| `shell:allow-execute` 过于宽泛 | **中** | 允许执行任意命令，尽管实际只调用 `espflash` |
| 命令注入 | **中** | `flash_firmware` 中的 `port` 和 `firmware_path` 参数未经严格校验 |
| 路径遍历 | **低** | `shell:allow-open` 可能允许访问敏感目录 |

#### 6.1.2 代码层面的风险点

```rust
// commands/flash.rs:50-63
let mut cmd = Command::new("espflash");
cmd.arg("flash");
cmd.args(["--port", &port]);        // ⚠️ port 参数未严格校验
cmd.arg(&firmware_path);             // ⚠️ 路径未校验是否在允许范围内

// 潜在风险：如果 port 包含 "; rm -rf /"，在某些 shell 环境下可能被执行
```

### 6.2 边界情况

| 边界情况 | 行为 | 建议处理 |
|---------|------|---------|
| 权限被拒绝 | Tauri 返回权限错误，前端显示调用失败 | 前端应友好提示用户 |
| espflash 不存在 | `flash_firmware` 返回错误 | 已处理：提示安装 espflash |
| 多窗口场景 | 只有 `main` 窗口拥有这些权限 | 如需多窗口，需扩展 `windows` 列表 |
| 权限配置缺失 | Tauri 默认拒绝所有权限 | 构建时会检查配置有效性 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **细化 shell 权限范围**

```json
// 建议：使用更细粒度的权限控制（Tauri v2 支持）
{
  "permissions": [
    {
      "identifier": "shell:allow-execute",
      "allow": [{ "name": "espflash", "cmd": "espflash" }]
    }
  ]
}
```

2. **输入参数校验**

```rust
// commands/flash.rs 建议添加
fn validate_port(port: &str) -> Result<(), String> {
    // 只允许 /dev/tty* 或 COM* 格式
    if !port.starts_with("/dev/tty") && !port.starts_with("COM") {
        return Err("Invalid port format".into());
    }
    Ok(())
}

fn validate_firmware_path(path: &str) -> Result<(), String> {
    // 检查文件存在且扩展名为 .bin
    let path = std::path::Path::new(path);
    if path.extension() != Some(std::ffi::OsStr::new("bin")) {
        return Err("Firmware must be .bin file".into());
    }
    Ok(())
}
```

#### 6.3.2 中期改进

1. **分离权限集**

```json
// capabilities/flash.json
{
  "identifier": "flash",
  "windows": ["main"],
  "permissions": ["shell:allow-execute"]
}

// capabilities/dialog.json
{
  "identifier": "dialog",
  "windows": ["main"],
  "permissions": ["dialog:allow-open", "dialog:allow-save"]
}
```

2. **添加审计日志**

```rust
// 记录所有 shell 命令执行
pub async fn flash_firmware(...) {
    tracing::info!("Executing espflash for port: {}", port);
    // ... 执行逻辑
    tracing::info!("espflash completed with status: {:?}", status);
}
```

#### 6.3.3 长期改进

1. **权限动态申请**：考虑使用 Tauri 的权限提示机制，在首次需要时请求用户授权
2. **沙箱化执行**：考虑使用更严格的沙箱环境执行外部命令
3. **代码签名验证**：对执行的 `espflash` 二进制进行签名验证

### 6.4 测试建议

```rust
// tests/security_tests.rs
#[test]
fn test_port_injection_prevention() {
    let malicious_port = "/dev/ttyUSB0; rm -rf /";
    assert!(validate_port(malicious_port).is_err());
}

#[test]
fn test_firmware_path_validation() {
    let invalid_path = "/etc/passwd";
    assert!(validate_firmware_path(invalid_path).is_err());
    
    let valid_path = "/path/to/firmware.bin";
    // 需要 mock 文件存在
}
```

---

## 7. 总结

`capabilities/default.json` 是 RuView Desktop 应用的安全基石，以最小权限原则声明了应用所需的系统能力：

- **核心权限**: `shell:allow-execute` 用于固件烧录和服务器管理
- **文件交互**: `dialog:allow-open/save` 用于文件选择
- **窗口绑定**: 仅作用于 `main` 窗口

该配置与 Tauri v2 的安全模型紧密集成，通过声明式权限控制实现了前端与系统资源的受控交互。建议后续版本中细化权限范围，加强输入校验，以进一步提升安全性。

---

## 附录：文件引用索引

### 本目录内文件
- `default.json` - Tauri 能力配置文件

### 相关源码文件
- `../Cargo.toml` - 依赖声明
- `../tauri.conf.json` - Tauri 应用配置
- `../src/lib.rs` - 运行时入口
- `../src/commands/flash.rs` - 固件烧录（使用 shell:allow-execute）
- `../src/commands/server.rs` - 服务器管理（使用 shell:allow-execute）
- `../tests/api_integration.rs` - 集成测试

### 前端调用方
- `../ui/src/pages/FlashFirmware.tsx` - 固件烧录页面
- `../ui/src/pages/OtaUpdate.tsx` - OTA 更新页面
- `../ui/src/pages/Settings.tsx` - 设置页面
