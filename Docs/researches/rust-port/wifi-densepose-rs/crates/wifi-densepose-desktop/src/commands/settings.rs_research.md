# settings.rs 深度研究文档

## 1. 场景与职责

`settings.rs` 是 RuView WiFi DensePose 桌面应用的设置管理模块，负责应用配置的持久化存储和读取。该模块使用 JSON 文件在应用数据目录中保存用户偏好设置，确保配置在应用重启后仍然保留。

**核心职责：**
- 从磁盘加载应用设置
- 保存应用设置到磁盘
- 提供默认配置值
- 管理设置文件路径

**使用场景：**
- 应用启动时加载用户偏好
- 用户修改设置后自动保存
- 首次使用时创建默认配置
- 跨会话保持用户自定义

---

## 2. 功能点目的

### 2.1 设置加载 (`get_settings`)

**目的：** 从应用数据目录读取 `settings.json` 文件。

**行为：**
- 文件不存在时返回 `None`（使用默认值）
- 解析失败时返回错误

### 2.2 设置保存 (`save_settings`)

**目的：** 将设置持久化到磁盘。

**行为：**
- 自动创建应用数据目录（如不存在）
- 使用美观格式（pretty-print）JSON
- 原子写入（潜在改进点）

### 2.3 默认配置

**目的：** 为新用户提供合理的初始配置。

**默认值：**
| 字段 | 默认值 | 说明 |
|------|--------|------|
| `server_http_port` | 8080 | HTTP API 端口 |
| `server_ws_port` | 8765 | WebSocket 端口 |
| `server_udp_port` | 5005 | UDP 数据端口 |
| `bind_address` | "127.0.0.1" | 绑定地址 |
| `ui_path` | "" | UI 资源路径 |
| `ota_psk` | "" | OTA 预共享密钥 |
| `auto_discover` | true | 自动发现设备 |
| `discover_interval_ms` | 10000 | 发现间隔（10秒）|
| `theme` | "dark" | UI 主题 |

---

## 3. 具体技术实现

### 3.1 设置数据结构

**定义（行 7-34）：**
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AppSettings {
    pub server_http_port: u16,
    pub server_ws_port: u16,
    pub server_udp_port: u16,
    pub bind_address: String,
    pub ui_path: String,
    pub ota_psk: String,
    pub auto_discover: bool,
    pub discover_interval_ms: u32,
    pub theme: String,
}

impl Default for AppSettings {
    fn default() -> Self {
        Self {
            server_http_port: 8080,
            server_ws_port: 8765,
            server_udp_port: 5005,
            bind_address: "127.0.0.1".into(),
            ui_path: String::new(),
            ota_psk: String::new(),
            auto_discover: true,
            discover_interval_ms: 10_000,
            theme: "dark".into(),
        }
    }
}
```

### 3.2 设置文件路径

**实现（行 37-48）：**
```rust
fn settings_path(app: &AppHandle) -> Result<PathBuf, String> {
    let app_dir = app
        .path()
        .app_data_dir()
        .map_err(|e| format!("Failed to get app data dir: {}", e))?;
    
    // 确保目录存在
    fs::create_dir_all(&app_dir)
        .map_err(|e| format!("Failed to create app data dir: {}", e))?;
    
    Ok(app_dir.join("settings.json"))
}
```

**路径规则：**
- macOS: `~/Library/Application Support/com.ruview.app/settings.json`
- Windows: `%APPDATA%\RuView\settings.json`
- Linux: `~/.config/RuView/settings.json`

### 3.3 设置加载

**实现（行 51-66）：**
```rust
#[tauri::command]
pub async fn get_settings(app: AppHandle) -> Result<Option<AppSettings>, String> {
    let path = settings_path(&app)?;
    
    if !path.exists() {
        return Ok(None);
    }
    
    let contents = fs::read_to_string(&path)
        .map_err(|e| format!("Failed to read settings: {}", e))?;
    
    let settings: AppSettings = serde_json::from_str(&contents)
        .map_err(|e| format!("Failed to parse settings: {}", e))?;
    
    Ok(Some(settings))
}
```

### 3.4 设置保存

**实现（行 69-80）：**
```rust
#[tauri::command]
pub async fn save_settings(app: AppHandle, settings: AppSettings) -> Result<(), String> {
    let path = settings_path(&app)?;
    
    let contents = serde_json::to_string_pretty(&settings)
        .map_err(|e| format!("Failed to serialize settings: {}", e))?;
    
    fs::write(&path, contents)
        .map_err(|e| format!("Failed to write settings: {}", e))?;
    
    Ok(())
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/
├── commands/
│   ├── settings.rs           # 本文件
│   ├── mod.rs                # 模块导出
│   └── ...
├── state.rs                  # SettingsState
└── lib.rs                    # Tauri 命令注册
```

### 4.2 类型依赖

| 类型 | 来源文件 | 用途 |
|------|----------|------|
| `SettingsState` | `state.rs` | 设置状态跟踪（loaded, dirty）|

### 4.3 命令注册

**lib.rs 注册位置（行 46-49）：**
```rust
.invoke_handler(tauri::generate_handler![
    settings::get_settings,
    settings::save_settings,
    // ...
])
```

---

## 5. 依赖与外部交互

### 5.1 外部 crate 依赖

| Crate | 版本 | 用途 |
|-------|------|------|
| `serde` | workspace | 序列化/反序列化 |
| `serde_json` | workspace | JSON 格式处理 |

### 5.2 Tauri API

| API | 用途 |
|-----|------|
| `AppHandle::path().app_data_dir()` | 获取应用数据目录 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **非原子写入**
   - 风险：写入过程中断可能导致配置文件损坏
   - 位置：行 76
   - 缓解：文件较小，风险较低

2. **敏感信息明文存储**
   - 风险：`ota_psk` 以明文存储在 JSON 中
   - 位置：行 14
   - 缓解：当前无加密，依赖文件系统权限

3. **并发写入**
   - 风险：多实例同时写入可能导致数据丢失
   - 位置：行 69-80
   - 缓解：Tauri 应用通常为单实例

### 6.2 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| 文件不存在 | 返回 None | 行 55-57 |
| 目录不存在 | 自动创建 | 行 44-45 |
| JSON 解析失败 | 返回错误 | 行 62-63 |
| 磁盘满 | 返回错误 | 行 76-77 |

### 6.3 改进建议

1. **原子写入**
   ```rust
   // 建议：使用临时文件 + 重命名实现原子写入
   pub async fn save_settings(app: AppHandle, settings: AppSettings) -> Result<(), String> {
       let path = settings_path(&app)?;
       let temp_path = path.with_extension("json.tmp");
       
       let contents = serde_json::to_string_pretty(&settings)?;
       fs::write(&temp_path, contents)?;
       fs::rename(&temp_path, &path)?;  // 原子操作
       
       Ok(())
   }
   ```

2. **敏感信息加密**
   ```rust
   // 建议：使用 keyring 存储敏感信息
   use keyring::Entry;
   
   pub fn save_ota_psk(psk: &str) -> Result<(), Error> {
       let entry = Entry::new("ruview", "ota_psk")?;
       entry.set_password(psk)?;
       Ok(())
   }
   ```

3. **配置验证**
   ```rust
   // 建议：保存前验证配置合法性
   impl AppSettings {
       pub fn validate(&self) -> Result<(), String> {
           if self.server_http_port == self.server_ws_port {
               return Err("HTTP and WebSocket ports must be different".into());
           }
           if self.discover_interval_ms < 1000 {
               return Err("Discovery interval must be at least 1 second".into());
           }
           Ok(())
       }
   }
   ```

4. **配置迁移**
   ```rust
   // 建议：支持配置版本和迁移
   #[derive(Debug, Clone, Serialize, Deserialize)]
   pub struct AppSettings {
       #[serde(default = "default_version")]
       pub version: u32,
       // ... 其他字段
   }
   
   pub fn migrate_settings(old: serde_json::Value) -> Result<AppSettings, Error> {
       let version = old.get("version").and_then(|v| v.as_u64()).unwrap_or(0);
       match version {
           0 => migrate_v0_to_v1(old),
           1 => Ok(serde_json::from_value(old)?),
           _ => Err("Unknown settings version".into()),
       }
   }
   ```

5. **监听配置变更**
   ```rust
   // 建议：支持配置热重载
   pub fn watch_settings(app: AppHandle) -> Result<(), Error> {
       let (tx, rx) = channel();
       let mut watcher = notify::recommended_watcher(move |res| {
           tx.send(res).unwrap();
       })?;
       
       watcher.watch(&settings_path(&app)?, RecursiveMode::NonRecursive)?;
       
       // 在单独任务中监听变更
       tokio::spawn(async move {
           while let Ok(event) = rx.recv() {
               // 重新加载配置并通知前端
           }
       });
       
       Ok(())
   }
   ```

6. **导出/导入配置**
   ```rust
   // 建议：支持配置备份和恢复
   #[tauri::command]
   pub async fn export_settings(app: AppHandle, export_path: String) -> Result<(), String> {
       let settings = get_settings(app).await?;
       let contents = serde_json::to_string_pretty(&settings)?;
       fs::write(&export_path, contents)?;
       Ok(())
   }
   
   #[tauri::command]
   pub async fn import_settings(app: AppHandle, import_path: String) -> Result<(), String> {
       let contents = fs::read_to_string(&import_path)?;
       let settings: AppSettings = serde_json::from_str(&contents)?;
       settings.validate()?;
       save_settings(app, settings).await?;
       Ok(())
   }
   ```

### 6.4 安全考虑

1. **文件权限**
   - 当前：依赖系统默认权限
   - 建议：设置 0600 权限（仅所有者可读写）

2. **路径遍历**
   - 风险：`app_data_dir()` 返回的路径可能被篡改
   - 缓解：Tauri 框架处理路径安全

3. **配置注入**
   - 风险：恶意修改配置可能导致应用行为异常
   - 建议：数字签名验证（企业场景）
