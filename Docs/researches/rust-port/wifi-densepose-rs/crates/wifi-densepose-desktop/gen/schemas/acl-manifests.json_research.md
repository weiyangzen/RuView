# acl-manifests.json 研究报告

## 场景与职责

`acl-manifests.json` 是 Tauri v2 桌面应用的安全权限清单文件，由 `tauri-build` 在编译时自动生成。该文件定义了 RuView Desktop 应用所需的所有 Tauri 插件权限，是 Tauri 安全模型（ACL - Access Control List）的核心组成部分。

### 生成机制
- **生成时机**: 编译时由 `build.rs` 中的 `tauri_build::build()` 调用生成
- **生成位置**: `gen/schemas/acl-manifests.json`
- **依赖来源**: `Cargo.toml` 中声明的 Tauri 插件依赖

### 安全职责
1. **权限声明**: 声明应用需要访问的系统功能和 API
2. **命令控制**: 定义每个权限允许/拒绝调用的具体命令
3. **能力聚合**: 为能力文件（capabilities）提供权限标识符引用

---

## 功能点目的

### 1. 插件权限管理
文件包含 11 个插件的权限定义：

| 插件 | 用途 | 权限数量 |
|------|------|----------|
| `core` | Tauri 核心功能 | 0 (仅默认权限集) |
| `core:app` | 应用元数据和控制 | 28 |
| `core:event` | 事件系统 | 8 |
| `core:image` | 图像处理 | 10 |
| `core:menu` | 菜单管理 | 44 |
| `core:path` | 文件路径操作 | 16 |
| `core:resources` | 资源管理 | 2 |
| `core:tray` | 系统托盘 | 22 |
| `core:webview` | WebView 控制 | 36 |
| `core:window` | 窗口管理 | 152 |
| `dialog` | 对话框 | 10 |
| `shell` | 系统命令执行 | 10 |

### 2. 权限结构
每个权限定义包含：
```json
{
  "identifier": "allow-xxx",
  "description": "功能描述",
  "commands": {
    "allow": ["command_name"],
    "deny": []
  },
  "scope": { /* 可选的作用域限制 */ }
}
```

### 3. 默认权限集
每个插件可定义默认权限集，如 `core:default` 包含：
- `core:path:default`
- `core:event:default`
- `core:window:default`
- `core:webview:default`
- `core:app:default`
- `core:image:default`
- `core:resources:default`
- `core:menu:default`
- `core:tray:default`

---

## 具体技术实现

### 数据结构

```rust
// 权限条目结构（JSON 表示）
AclPermission {
    identifier: String,      // 唯一标识符，如 "allow-execute"
    description: String,     // 人类可读描述
    commands: CommandList,   // 允许/拒绝的命令列表
    scope: Option<Scope>,    // 可选作用域限制
}

// 命令列表
CommandList {
    allow: Vec<String>,      // 允许的命令
    deny: Vec<String>,       // 明确拒绝的命令
}
```

### 关键权限详解

#### Shell 插件权限 (`shell`)
RuView Desktop 依赖的关键权限：

| 权限标识符 | 允许命令 | 用途 |
|-----------|----------|------|
| `allow-execute` | `execute` | 执行 espflash 等外部工具 |
| `allow-open` | `open` | 打开文件/URL |
| `allow-spawn` | `spawn` | 启动后台进程（sensing server）|
| `allow-kill` | `kill` | 终止进程 |
| `allow-stdin-write` | `stdin_write` | 向子进程写入数据 |

**实际代码引用** (`src/lib.rs`):
```rust
.plugin(tauri_plugin_shell::init())
```

**能力文件引用** (`capabilities/default.json`):
```json
"permissions": [
  "shell:allow-execute",
  "shell:allow-open"
]
```

#### Dialog 插件权限 (`dialog`)

| 权限标识符 | 允许命令 | 用途 |
|-----------|----------|------|
| `allow-open` | `open` | 打开文件选择对话框 |
| `allow-save` | `save` | 打开保存文件对话框 |
| `allow-ask` | `ask` | 显示确认对话框 |
| `allow-message` | `message` | 显示消息对话框 |
| `allow-confirm` | `confirm` | 显示确认对话框 |

**实际代码引用** (`src/lib.rs`):
```rust
.plugin(tauri_plugin_dialog::init())
```

#### Core:Window 权限 (`core:window`)
包含 152 个权限，涵盖窗口生命周期管理：
- `allow-create`: 创建新窗口
- `allow-close`: 关闭窗口
- `allow-minimize`: 最小化窗口
- `allow-maximize`: 最大化窗口
- `allow-set-fullscreen`: 设置全屏

### 权限继承与组合

```
acl-manifests.json (定义权限)
        ↓
capabilities/default.json (引用权限)
        ↓
tauri.conf.json (配置能力文件路径)
        ↓
运行时权限检查
```

---

## 关键代码路径与文件引用

### 生成链

| 文件 | 角色 | 关键内容 |
|------|------|----------|
| `build.rs` | 构建脚本 | `tauri_build::build()` 触发生成 |
| `Cargo.toml` | 依赖声明 | `tauri-plugin-shell = "2"`, `tauri-plugin-dialog = "2"` |
| `tauri.conf.json` | 配置 | `"identifier": "net.ruv.ruview"` |
| `capabilities/default.json` | 能力定义 | 引用权限标识符 |
| `gen/schemas/acl-manifests.json` | **本文件** | 生成的权限清单 |

### 运行时引用

**前端调用路径**:
```javascript
// 前端通过 Tauri API 调用
import { open } from '@tauri-apps/plugin-dialog';
import { execute } from '@tauri-apps/plugin-shell';

// 实际映射到权限检查
// dialog:allow-open → open 命令
// shell:allow-execute → execute 命令
```

**后端命令处理** (`src/lib.rs`):
```rust
.invoke_handler(tauri::generate_handler![
    discovery::discover_nodes,
    flash::flash_firmware,
    ota::ota_update,
    // ... 其他命令
])
```

### 安全边界检查

Tauri 运行时在每个命令调用前执行权限检查：
1. 解析调用命令的标识符
2. 查找当前窗口的能力配置
3. 检查能力是否包含所需权限
4. 拒绝未授权的调用

---

## 依赖与外部交互

### 上游依赖

| 依赖 | 版本 | 作用 |
|------|------|------|
| `tauri` | 2.x | 运行时权限检查框架 |
| `tauri-build` | 2.x | 编译时生成权限清单 |
| `tauri-plugin-shell` | 2.x | 提供 shell 权限定义 |
| `tauri-plugin-dialog` | 2.x | 提供 dialog 权限定义 |

### 下游消费

| 消费者 | 消费方式 | 用途 |
|--------|----------|------|
| `capabilities/default.json` | 权限标识符引用 | 定义应用能力集 |
| Tauri 运行时 | 运行时加载 | 权限验证 |
| 前端代码 | API 调用 | 间接触发权限检查 |

### 与 Tauri 安全模型的关系

```
┌─────────────────────────────────────────────────────────┐
│                    Tauri Security Model                  │
├─────────────────────────────────────────────────────────┤
│  1. Capability Files (capabilities/*.json)              │
│     → 定义哪些窗口拥有哪些权限                           │
│                                                         │
│  2. ACL Manifests (acl-manifests.json)                  │
│     → 定义权限与命令的映射关系                           │
│                                                         │
│  3. Runtime Enforcement                                 │
│     → 命令调用时验证权限                                 │
└─────────────────────────────────────────────────────────┘
```

---

## 风险、边界与改进建议

### 安全风险

#### 1. 权限过度授予风险
**当前状态**: `capabilities/default.json` 授予了 `shell:allow-execute` 权限
```json
"permissions": [
  "shell:allow-execute",
  "shell:allow-open"
]
```

**风险**: 
- `shell:allow-execute` 允许执行任意系统命令
- 如果前端代码被 XSS 攻击，攻击者可执行恶意命令

**缓解措施**:
- 使用 `scope` 限制可执行的命令路径
- 考虑使用 `allow-spawn` 替代 `allow-execute`，配合预定义参数

#### 2. 权限继承风险
**当前状态**: 使用 `core:default` 授予了大量默认权限

**风险**: 
- 可能包含不必要的权限（如 `core:tray:default` 在不需要托盘时）

**建议**: 
- 显式声明所需权限，而非依赖默认权限集
- 定期审计实际使用的权限

### 边界情况

#### 1. 权限文件未生成
如果 `tauri-build` 未正确运行，权限文件可能缺失或过时。

**检测方法**:
```bash
cargo build
ls -la gen/schemas/acl-manifests.json
```

#### 2. 权限标识符不匹配
如果 `Cargo.toml` 中的插件版本与能力文件中的权限标识符不兼容，会导致运行时错误。

**示例错误**:
```
Permission shell:allow-execute not found in ACL manifests
```

### 改进建议

#### 1. 精细化权限控制
```json
// 建议：为 shell:allow-execute 添加作用域限制
{
  "identifier": "shell:allow-execute",
  "scope": {
    "command": ["/usr/bin/espflash", "/usr/local/bin/espflash"]
  }
}
```

#### 2. 分离开发与生产权限
```json
// capabilities/dev.json
{
  "identifier": "dev",
  "permissions": ["core:default", "shell:allow-execute"]
}

// capabilities/prod.json
{
  "identifier": "prod",
  "permissions": ["core:default"]
}
```

#### 3. 权限审计脚本
建议添加 CI 检查：
```bash
#!/bin/bash
# 检查是否使用了危险的通配权限
grep -E "(allow-all|full-access)" capabilities/*.json && exit 1
```

#### 4. 文档化权限映射
为每个 Tauri 命令添加权限注释：
```rust
/// # Permissions Required
/// - `shell:allow-execute` (for espflash)
/// - `dialog:allow-open` (for firmware selection)
#[tauri::command]
pub async fn flash_firmware(...) { ... }
```

### 监控与调试

启用 Tauri 调试日志查看权限检查：
```bash
RUST_LOG=tauri::acl=debug cargo run
```

输出示例：
```
[DEBUG tauri::acl] Checking permission shell:allow-execute for window main
[DEBUG tauri::acl] Permission granted
```
