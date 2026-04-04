# capabilities.json 研究报告

## 场景与职责

`capabilities.json` 是 Tauri v2 桌面应用的能力定义文件，由 `tauri-build` 在编译时自动生成。该文件汇总了应用所有能力（capabilities）的定义，是连接权限清单（acl-manifests.json）与运行时安全策略的桥梁。

### 生成机制
- **生成时机**: 编译时由 `build.rs` 中的 `tauri_build::build()` 调用生成
- **生成位置**: `gen/schemas/capabilities.json`
- **数据来源**: `capabilities/` 目录下的所有 `.json` 文件

### 安全职责
1. **能力聚合**: 收集并索引所有能力定义
2. **窗口映射**: 定义哪些窗口拥有哪些能力
3. **权限集合**: 汇总每个能力所包含的权限标识符

---

## 功能点目的

### 1. 能力定义结构
文件包含应用的能力定义，每个能力指定：
- **identifier**: 能力唯一标识符
- **description**: 能力描述
- **local**: 是否仅限本地使用（非远程）
- **windows**: 应用该能力的窗口列表
- **permissions**: 该能力包含的权限标识符列表

### 2. 当前能力配置
RuView Desktop 定义了一个默认能力集：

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

### 3. 权限映射
| 权限标识符 | 来源插件 | 功能 |
|-----------|----------|------|
| `core:default` | core | 核心功能默认权限集 |
| `shell:allow-execute` | shell | 执行外部命令（如 espflash）|
| `shell:allow-open` | shell | 打开文件/URL |
| `dialog:allow-open` | dialog | 打开文件选择对话框 |
| `dialog:allow-save` | dialog | 打开保存文件对话框 |

---

## 具体技术实现

### 数据结构

```rust
// 能力集合结构（JSON 表示）
CapabilitiesMap {
    default: Capability,
    // 可包含多个能力定义
}

// 单个能力定义
Capability {
    identifier: String,       // 能力标识符
    description: String,      // 描述
    local: bool,              // 是否本地 only
    windows: Vec<String>,     // 应用窗口列表
    permissions: Vec<String>, // 权限标识符列表
}
```

### 能力解析流程

```
capabilities/default.json (源文件)
        ↓
tauri-build 编译时读取
        ↓
gen/schemas/capabilities.json (生成本文件)
        ↓
Tauri 运行时加载
        ↓
窗口创建时绑定能力
        ↓
命令调用时权限验证
```

### 窗口-能力绑定

**`tauri.conf.json` 窗口定义**:
```json
{
  "app": {
    "windows": [
      {
        "title": "RuView Desktop",
        "width": 1200,
        "height": 800
      }
    ]
  }
}
```

**能力绑定**:
```json
{
  "windows": ["main"],  // 绑定到主窗口
  "permissions": [...]  // 该窗口拥有的权限
}
```

注意：Tauri v2 中窗口标识符默认为 `"main"`（第一个窗口）。

---

## 关键代码路径与文件引用

### 源文件

| 文件 | 路径 | 内容 |
|------|------|------|
| 能力源文件 | `capabilities/default.json` | 原始能力定义 |
| 生成本文件 | `gen/schemas/capabilities.json` | 编译时生成的聚合文件 |

### 能力源文件详解

**`capabilities/default.json`**:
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

与生成文件的差异：
- 源文件不包含 `local` 字段（使用默认值）
- 生成文件添加了 `local: true` 字段

### 配置链

```
tauri.conf.json
  ├── build.frontendDist → UI 构建目录
  ├── app.windows → 窗口配置
  └── bundle → 打包配置

capabilities/default.json
  ├── windows → 绑定到 tauri.conf.json 定义的窗口
  └── permissions → 引用 acl-manifests.json 中的权限

build.rs
  └── tauri_build::build() → 生成本文件
```

### 运行时引用

**应用启动** (`src/main.rs`):
```rust
fn main() {
    wifi_densepose_desktop::run();
}
```

**运行时初始化** (`src/lib.rs`):
```rust
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_shell::init())
        .plugin(tauri_plugin_dialog::init())
        .manage(state::AppState::default())
        .invoke_handler(tauri::generate_handler![...])
        .run(tauri::generate_context!())  // ← 加载能力配置
        .expect("error while running tauri application");
}
```

`tauri::generate_context!()` 宏在编译时嵌入能力配置。

---

## 依赖与外部交互

### 上游依赖

| 依赖 | 作用 |
|------|------|
| `capabilities/default.json` | 能力定义的源文件 |
| `tauri.conf.json` | 窗口定义，与能力绑定 |
| `acl-manifests.json` | 权限定义，被能力引用 |

### 下游消费

| 消费者 | 消费方式 |
|--------|----------|
| Tauri 运行时 | 编译时嵌入，运行时加载 |
| 安全策略引擎 | 验证命令调用权限 |

### 与 Tauri 配置的关系

```
┌────────────────────────────────────────────────────────────┐
│                    Tauri 配置层次                           │
├────────────────────────────────────────────────────────────┤
│  tauri.conf.json                                           │
│  ├── 应用元数据 (名称、版本、标识符)                        │
│  ├── 窗口配置 (大小、标题等)                               │
│  └── 构建配置                                              │
│                                                            │
│  capabilities/*.json                                       │
│  ├── 窗口标识符 (关联到 tauri.conf.json 窗口)              │
│  └── 权限列表 (引用 acl-manifests.json)                    │
│                                                            │
│  gen/schemas/capabilities.json (本文件)                    │
│  └── 能力聚合索引                                          │
└────────────────────────────────────────────────────────────┘
```

---

## 风险、边界与改进建议

### 安全风险

#### 1. 单一能力集风险
**当前状态**: 仅定义了 `default` 能力，应用于所有窗口

**风险**: 
- 所有窗口拥有相同权限
- 无法区分主窗口与可能创建的辅助窗口权限

**建议**: 
- 为不同用途的窗口定义独立能力
- 例如：主窗口（完整权限）、日志窗口（只读权限）

```json
// 建议：分离能力
{
  "identifier": "main",
  "windows": ["main"],
  "permissions": ["core:default", "shell:allow-execute", ...]
}
{
  "identifier": "viewer",
  "windows": ["viewer"],
  "permissions": ["core:default", "dialog:allow-open"]
}
```

#### 2. 权限范围过大
**当前状态**: `shell:allow-execute` 允许执行任意命令

**风险**: 
- 如果前端被攻击，可能执行恶意系统命令

**建议**: 
- 使用 Tauri v2 的作用域（scope）功能限制可执行命令
- 或改用 `allow-spawn` 配合预定义命令模板

### 边界情况

#### 1. 窗口标识符不匹配
如果 `capabilities.json` 中的 `windows` 列表包含未在 `tauri.conf.json` 中定义的窗口标识符，该能力将被忽略。

**调试方法**:
```bash
RUST_LOG=tauri::capability=debug cargo run
```

#### 2. 权限标识符错误
如果引用了不存在的权限标识符，编译时将报错：
```
Error: Permission "shell:allow-invalid" not found in ACL manifests
```

### 改进建议

#### 1. 环境特定能力
```json
// capabilities/dev.json
{
  "identifier": "dev",
  "description": "Development mode with full access",
  "local": true,
  "windows": ["main"],
  "permissions": [
    "core:default",
    "shell:allow-execute",
    "shell:allow-spawn",
    "dialog:allow-open",
    "dialog:allow-save"
  ]
}

// capabilities/prod.json
{
  "identifier": "prod",
  "description": "Production mode with restricted access",
  "local": true,
  "windows": ["main"],
  "permissions": [
    "core:default",
    "shell:allow-open",
    "dialog:allow-open",
    "dialog:allow-save"
  ]
}
```

#### 2. 动态能力加载
对于需要动态权限的场景（如用户选择固件后才允许烧录），考虑：
- 使用 Tauri 的 `emit`/`listen` 机制进行权限检查
- 在应用层实现额外的权限控制

#### 3. 能力文档化
为每个能力添加详细注释：
```json
{
  "identifier": "default",
  "description": "RuView default capability set. Required for: firmware flashing (shell:allow-execute), file selection (dialog:allow-open), configuration save (dialog:allow-save)",
  "windows": ["main"],
  "permissions": [...]
}
```

### 监控与调试

**查看运行时能力配置**:
```rust
// 在 Rust 代码中
use tauri::Manager;

fn debug_capabilities(app: &tauri::App) {
    let capabilities = app.capabilities();
    for (id, cap) in capabilities {
        println!("Capability: {}", id);
        println!("  Windows: {:?}", cap.windows);
        println!("  Permissions: {:?}", cap.permissions);
    }
}
```

**验证配置正确性**:
```bash
# 检查生成的配置
cat gen/schemas/capabilities.json | python3 -m json.tool

# 对比源文件与生成文件
diff <(cat capabilities/default.json | python3 -c "import json,sys; print(json.dumps(json.load(sys.stdin), sort_keys=True))") <(cat gen/schemas/capabilities.json | python3 -c "import json,sys; d=json.load(sys.stdin); print(json.dumps(d['default'], sort_keys=True))")
```
