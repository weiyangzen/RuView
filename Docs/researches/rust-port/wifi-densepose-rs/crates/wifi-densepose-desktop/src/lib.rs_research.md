# lib.rs 研究文档

## 场景与职责

`lib.rs` 是 `wifi-densepose-desktop` crate 的库入口点，作为 Tauri v2 桌面应用程序的核心启动模块。该文件负责：

1. **模块声明与组织**：声明并导出 `commands`、`domain`、`state` 三个核心子模块
2. **Tauri 应用构建**：配置并启动 Tauri 运行时环境
3. **插件注册**：注册 Tauri 官方插件（shell、dialog）
4. **全局状态管理**：初始化 `AppState` 并通过 Tauri 的依赖注入系统管理
5. **命令处理器注册**：将 30+ 个前端可调用的命令函数注册到 Tauri 运行时

该模块是桌面应用与底层 ESP32 设备交互的桥梁，为前端提供统一的 Rust 后端 API。

## 功能点目的

### 1. 模块导出
```rust
pub mod commands;
pub mod domain;
pub mod state;
```

- `commands`：包含所有 Tauri 命令处理器，处理前端发起的各种操作请求
- `domain`：领域模型定义，包含节点、固件、配置等核心数据结构
- `state`：应用状态管理，使用 Mutex 实现线程安全的共享状态

### 2. 命令模块导入
```rust
use commands::{discovery, flash, ota, provision, server, settings, wasm};
```

按功能域组织命令处理器：
- `discovery`：设备发现（mDNS、UDP 广播、串口枚举）
- `flash`：固件烧录（通过 espflash 工具）
- `ota`：空中固件升级（HTTP OTA）
- `provision`：设备配置（NVS 分区读写）
- `server`：感知服务器进程管理
- `settings`：应用设置持久化
- `wasm`：WebAssembly 模块管理

### 3. Tauri 应用启动
```rust
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_shell::init())
        .plugin(tauri_plugin_dialog::init())
        .manage(state::AppState::default())
        .invoke_handler(tauri::generate_handler![...])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

## 具体技术实现

### Tauri 运行时配置

| 配置项 | 值 | 说明 |
|--------|-----|------|
| Shell 插件 | `tauri_plugin_shell::init()` | 执行系统命令（如 espflash） |
| Dialog 插件 | `tauri_plugin_dialog::init()` | 文件选择对话框 |
| 全局状态 | `AppState::default()` | 共享应用状态 |

### 命令处理器清单

#### Discovery（设备发现）
- `discovery::discover_nodes` - 发现网络中的 ESP32 节点
- `discovery::list_serial_ports` - 列出可用串口
- `discovery::configure_esp32_wifi` - 通过串口配置 WiFi

#### Flash（固件烧录）
- `flash::flash_firmware` - 烧录固件到设备
- `flash::flash_progress` - 获取烧录进度
- `flash::verify_firmware` - 验证固件完整性
- `flash::check_espflash` - 检查 espflash 工具
- `flash::supported_chips` - 获取支持的芯片类型

#### OTA（空中升级）
- `ota::ota_update` - 单节点 OTA 升级
- `ota::batch_ota_update` - 批量 OTA 升级
- `ota::check_ota_endpoint` - 检查 OTA 端点可用性

#### WASM（WebAssembly）
- `wasm::wasm_list` - 列出已加载的 WASM 模块
- `wasm::wasm_upload` - 上传 WASM 模块
- `wasm::wasm_control` - 控制 WASM 模块（启动/停止/卸载）
- `wasm::wasm_info` - 获取模块详细信息
- `wasm::wasm_stats` - 获取运行时统计
- `wasm::check_wasm_support` - 检查节点 WASM 支持

#### Server（感知服务器）
- `server::start_server` - 启动感知服务器进程
- `server::stop_server` - 停止服务器进程
- `server::server_status` - 获取服务器状态
- `server::restart_server` - 重启服务器
- `server::server_logs` - 获取服务器日志

#### Provision（设备配置）
- `provision::provision_node` - 配置节点 NVS
- `provision::read_nvs` - 读取 NVS 配置
- `provision::erase_nvs` - 擦除 NVS 分区
- `provision::validate_config` - 验证配置有效性
- `provision::generate_mesh_configs` - 生成 Mesh 网络配置

#### Settings（应用设置）
- `settings::get_settings` - 加载应用设置
- `settings::save_settings` - 保存应用设置

## 关键代码路径与文件引用

### 依赖关系图
```
lib.rs
├── commands/
│   ├── mod.rs          # 命令模块导出
│   ├── discovery.rs    # 设备发现命令
│   ├── flash.rs        # 固件烧录命令
│   ├── ota.rs          # OTA 升级命令
│   ├── provision.rs    # 设备配置命令
│   ├── server.rs       # 服务器管理命令
│   ├── settings.rs     # 应用设置命令
│   └── wasm.rs         # WASM 管理命令
├── domain/
│   ├── mod.rs          # 领域模块导出
│   ├── node.rs         # 节点领域模型
│   ├── config.rs       # 配置领域模型
│   └── firmware.rs     # 固件领域模型
└── state.rs            # 应用状态管理
```

### 前端调用路径
前端通过 Tauri 的 `invoke` API 调用这些命令：
```javascript
// 示例：调用 discover_nodes
const nodes = await invoke('discover_nodes', { timeout_ms: 5000 });
```

## 依赖与外部交互

### 外部依赖（Cargo.toml）
| 依赖 | 版本 | 用途 |
|------|------|------|
| tauri | 2 | 桌面应用框架 |
| tauri-plugin-shell | 2 | 系统命令执行 |
| tauri-plugin-dialog | 2 | 文件对话框 |
| serde | workspace | 序列化 |
| tokio | workspace | 异步运行时 |
| mdns-sd | 0.11 | mDNS 服务发现 |
| tokio-serial | 5.4 | 串口通信 |
| reqwest | 0.12 | HTTP 客户端 |
| sha2/hmac | 0.10/0.12 | 加密哈希 |
| sysinfo | 0.32 | 系统信息 |

### 外部工具依赖
- `espflash`：用于 ESP32 固件烧录
- `sensing-server`：感知服务器二进制

### 网络端口使用
| 端口 | 用途 |
|------|------|
| 5006 | UDP 发现广播 |
| 8032 | OTA 服务端口 |
| 8033 | WASM 服务端口 |
| 8080 | HTTP 服务器（默认） |
| 8765 | WebSocket 服务器（默认） |
| 5005 | UDP 数据端口（默认） |

## 风险、边界与改进建议

### 当前风险

1. **panic 处理**：使用 `.expect()` 在 Tauri 启动失败时直接 panic，缺乏优雅降级
2. **状态锁竞争**：全局 `AppState` 使用 `std::sync::Mutex`，在高并发场景可能阻塞
3. **命令数量膨胀**：30+ 命令集中注册，随着功能增长可能难以维护

### 边界情况

1. **插件初始化失败**：如果 shell/dialog 插件初始化失败，整个应用无法启动
2. **状态初始化**：`AppState::default()` 在启动时创建，如果资源分配失败会导致启动失败
3. **命令名称冲突**：所有命令在全局命名空间注册，需确保名称唯一

### 改进建议

1. **错误处理增强**
   ```rust
   pub fn run() -> Result<(), Box<dyn std::error::Error>> {
       // 返回 Result 而非 panic
   }
   ```

2. **模块化命令注册**
   ```rust
   // 按功能域分组注册
   .invoke_handler(tauri::generate_handler![
       ...discovery_commands(),
       ...flash_commands(),
       // ...
   ])
   ```

3. **异步状态管理**
   - 考虑使用 `tokio::sync::RwLock` 替代 `std::sync::Mutex` 提高并发性能
   - 对长时间运行的操作使用专用任务通道

4. **插件条件加载**
   ```rust
   let mut builder = tauri::Builder::default();
   if let Ok(plugin) = tauri_plugin_shell::init() {
       builder = builder.plugin(plugin);
   }
   ```

5. **命令文档化**
   - 为每个命令添加详细文档注释
   - 生成前端 TypeScript 类型定义
