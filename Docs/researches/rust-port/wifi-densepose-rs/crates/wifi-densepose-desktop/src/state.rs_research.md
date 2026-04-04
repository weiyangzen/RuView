# state.rs 研究文档

## 场景与职责

`state.rs` 实现 Tauri 桌面应用的全局状态管理系统，负责：

1. **应用状态聚合**：定义 `AppState` 作为顶层状态容器，包含所有子状态
2. **线程安全共享**：使用 `std::sync::Mutex` 保护共享状态，支持多线程并发访问
3. **子状态隔离**：按功能域划分独立子状态（Discovery、Server、Flash、OTA、Settings）
4. **状态生命周期管理**：提供状态初始化、重置、清理功能
5. **进程管理集成**：在状态重置时自动清理子进程（如感知服务器）

该模块是 Tauri 应用状态管理的核心，通过 Tauri 的依赖注入系统在应用启动时注册，供所有命令处理器共享访问。

## 功能点目的

### 1. DiscoveryState - 设备发现状态
```rust
#[derive(Default)]
pub struct DiscoveryState {
    pub nodes: Vec<DiscoveredNode>,
    pub last_discovery: Option<Instant>,
}
```

- **nodes**：存储发现的 ESP32 节点列表
- **last_discovery**：记录上次发现操作的时间戳

### 2. ServerState - 感知服务器状态
```rust
pub struct ServerState {
    pub running: bool,
    pub pid: Option<u32>,
    pub http_port: Option<u16>,
    pub ws_port: Option<u16>,
    pub udp_port: Option<u16>,
    pub child: Option<Child>,
    pub start_time: Option<Instant>,
}
```

- **running**：服务器是否运行中
- **pid**：进程 ID，用于外部监控
- **http_port/ws_port/udp_port**：服务端口配置
- **child**：子进程句柄，用于进程控制和清理
- **start_time**：启动时间，用于计算运行时长

### 3. FlashState - 固件烧录进度状态
```rust
#[derive(Default)]
pub struct FlashState {
    pub phase: String,
    pub progress_pct: f32,
    pub bytes_written: u64,
    pub bytes_total: u64,
    pub message: Option<String>,
    pub session_id: Option<String>,
}
```

- **phase**：当前阶段（connecting/erasing/writing/verifying）
- **progress_pct**：进度百分比（0.0-100.0）
- **bytes_written/bytes_total**：字节级进度追踪
- **message**：状态描述信息
- **session_id**：会话标识，支持多会话并发

### 4. OtaState - OTA 升级状态
```rust
#[derive(Default)]
pub struct OtaState {
    pub active_updates: Vec<OtaUpdateTracker>,
}

pub struct OtaUpdateTracker {
    pub node_ip: String,
    pub phase: String,
    pub progress_pct: f32,
    pub started_at: Instant,
}
```

- **active_updates**：追踪多个并行的 OTA 升级任务
- 每个追踪器记录目标节点 IP、当前阶段、进度和开始时间

### 5. SettingsState - 应用设置状态
```rust
pub struct SettingsState {
    pub loaded: bool,
    pub dirty: bool,
}
```

- **loaded**：设置是否已从磁盘加载
- **dirty**：是否有未保存的修改

### 6. AppState - 顶层状态容器
```rust
pub struct AppState {
    pub discovery: Mutex<DiscoveryState>,
    pub server: Mutex<ServerState>,
    pub flash: Mutex<FlashState>,
    pub ota: Mutex<OtaState>,
    pub settings: Mutex<SettingsState>,
}
```

所有子状态使用 `Mutex` 包装，确保线程安全。

## 具体技术实现

### 数据结构关系图
```
AppState
├── discovery: Mutex<DiscoveryState>
│   └── nodes: Vec<DiscoveredNode>
├── server: Mutex<ServerState>
│   ├── child: Option<Child>
│   └── ports: Option<u16>
├── flash: Mutex<FlashState>
│   └── progress tracking fields
├── ota: Mutex<OtaState>
│   └── active_updates: Vec<OtaUpdateTracker>
└── settings: Mutex<SettingsState>
    └── loaded/dirty flags
```

### 关键方法实现

#### Default  trait 实现
```rust
impl Default for AppState {
    fn default() -> Self {
        Self {
            discovery: Mutex::new(DiscoveryState::default()),
            server: Mutex::new(ServerState::default()),
            flash: Mutex::new(FlashState::default()),
            ota: Mutex::new(OtaState::default()),
            settings: Mutex::new(SettingsState::default()),
        }
    }
}
```

#### 状态重置
```rust
pub fn reset(&self) {
    if let Ok(mut discovery) = self.discovery.lock() {
        *discovery = DiscoveryState::default();
    }
    if let Ok(mut server) = self.server.lock() {
        // Kill child process if running
        if let Some(ref mut child) = server.child {
            let _ = child.kill();
        }
        *server = ServerState::default();
    }
    // ... 其他子状态重置
}
```

**关键行为**：
- 使用 `let _ = ...` 忽略错误，确保即使部分失败也继续清理
- 在重置 ServerState 前主动终止子进程
- 每个子状态独立加锁，减少锁竞争范围

### 并发安全设计

| 设计决策 | 实现 | 理由 |
|----------|------|------|
| 细粒度锁 | 每个子状态独立 Mutex | 减少锁竞争，提高并发 |
| 非阻塞清理 | 忽略 kill() 错误 | 确保清理流程不中断 |
| 独立重置 | 每个子状态单独处理 | 部分失败不影响其他状态 |

## 关键代码路径与文件引用

### 状态使用路径
```
lib.rs
├── .manage(state::AppState::default())  [注册状态]
└── 命令处理器
    ├── discovery.rs
    │   └── state: State<'_, AppState>   [读取/写入 discovery]
    ├── server.rs
    │   └── state: State<'_, AppState>   [读取/写入 server]
    ├── flash.rs
    │   └── state: State<'_, AppState>   [读取/写入 flash]
    ├── ota.rs
    │   └── state: State<'_, AppState>   [读取/写入 ota]
    └── settings.rs
        └── state: State<'_, AppState>   [读取/写入 settings]
```

### 依赖文件
- `domain/node.rs`：`DiscoveredNode` 定义
- 各命令处理器：通过 `State<'_, AppState>` 参数访问状态

### Tauri 状态注入
```rust
// lib.rs
.manage(state::AppState::default())

// 命令处理器中使用
#[tauri::command]
pub async fn some_command(
    state: State<'_, AppState>,  // Tauri 自动注入
) -> Result<..., String> {
    let discovery = state.discovery.lock().map_err(|e| e.to_string())?;
    // ...
}
```

## 依赖与外部交互

### 标准库依赖
| 模块 | 用途 |
|------|------|
| `std::process::Child` | 子进程管理 |
| `std::sync::Mutex` | 线程安全锁 |
| `std::time::Instant` | 时间戳记录 |

### 内部依赖
| 模块 | 用途 |
|------|------|
| `domain::node::DiscoveredNode` | 节点数据结构 |

### 外部 crate 依赖
| crate | 用途 |
|-------|------|
| `chrono` | 测试中的时间戳生成 |

## 风险、边界与改进建议

### 当前风险

1. **死锁风险**：`std::sync::Mutex` 不支持异步上下文，在 async 命令中可能阻塞线程池
   ```rust
   // 当前实现 - 可能阻塞
   let flash = state.flash.lock().map_err(|e| e.to_string())?;
   ```

2. **锁中毒**：如果持有锁的线程 panic，锁会进入中毒状态，后续获取返回错误

3. **进程泄漏**：`reset()` 中的 `child.kill()` 是异步的，可能无法立即终止进程

4. **状态不一致**：各子状态独立加锁，可能出现部分重置的中间状态

### 边界情况

1. **并发重置**：如果 `reset()` 与其他操作并发执行，可能导致状态不一致
2. **大列表性能**：`DiscoveryState.nodes` 使用 `Vec<DiscoveredNode>`，节点数量大时查找效率低
3. **内存增长**：`OtaState.active_updates` 不会自动清理已完成的更新记录

### 改进建议

1. **异步锁迁移**
   ```rust
   use tokio::sync::RwLock;
   
   pub struct AppState {
       pub discovery: RwLock<DiscoveryState>,
       // ...
   }
   
   // 命令中使用
   let discovery = state.discovery.read().await;
   ```

2. **锁中毒恢复**
   ```rust
   pub fn reset(&self) {
       // 使用 into_inner() 恢复中毒锁
       let mut discovery = match self.discovery.lock() {
           Ok(guard) => guard,
           Err(poisoned) => poisoned.into_inner(),
       };
       *discovery = DiscoveryState::default();
   }
   ```

3. **进程清理增强**
   ```rust
   // 使用 wait_with_output 确保进程完全终止
   if let Some(ref mut child) = server.child {
       let _ = child.kill();
       let _ = child.wait();  // 等待进程实际退出
   }
   ```

4. **节点存储优化**
   ```rust
   // 使用 HashMap 替代 Vec，按 MAC 地址索引
   pub struct DiscoveryState {
       pub nodes: HashMap<MacAddress, DiscoveredNode>,
       // ...
   }
   ```

5. **OTA 任务清理**
   ```rust
   impl OtaState {
       pub fn cleanup_completed(&mut self) {
           let timeout = Duration::from_secs(300);
           self.active_updates.retain(|u| {
               u.started_at.elapsed() < timeout
           });
       }
   }
   ```

6. **状态快照功能**
   ```rust
   impl AppState {
       pub fn snapshot(&self) -> Result<AppStateSnapshot, String> {
           Ok(AppStateSnapshot {
               discovery: self.discovery.lock()?.nodes.len(),
               server_running: self.server.lock()?.running,
               // ...
           })
       }
   }
   ```

### 测试覆盖分析

当前测试覆盖：
- ✅ `AppState::default()` 初始化
- ✅ `AppState::reset()` 重置功能
- ✅ `ServerState` 默认状态
- ✅ `FlashState` 默认状态

建议增加：
- 并发访问测试
- 锁中毒恢复测试
- 大状态列表性能测试
- 进程清理验证测试
