# server.rs 深度研究文档

## 1. 场景与职责

`server.rs` 是 RuView WiFi DensePose 桌面应用的感知服务器管理模块，负责启动、停止和监控 `wifi-densepose-sensing-server` 进程。该模块将独立的感知服务器作为子进程管理，为桌面应用提供 CSI 数据处理能力。

**核心职责：**
- 查找并启动感知服务器二进制文件
- 管理服务器进程生命周期（启动、停止、重启）
- 监控服务器资源使用情况（内存、CPU）
- 提供服务器状态查询接口

**使用场景：**
- 应用启动时自动启动感知服务器
- 用户手动控制服务器启停
- 服务器异常时自动重启
- 监控服务器性能指标

---

## 2. 功能点目的

### 2.1 服务器启动 (`start_server`)

**目的：** 查找并启动感知服务器进程。

**查找优先级：**
1. 自定义路径（`config.server_path`）
2. Tauri 应用资源目录（`Contents/Resources/bin/`）
3. 可执行文件同级目录
4. 系统 PATH

### 2.2 服务器停止 (`stop_server`)

**目的：** 优雅地终止感知服务器进程。

**终止策略：**
1. 首先发送 SIGTERM 信号
2. 等待 500ms
3. 如仍在运行，发送 SIGKILL
4. 验证进程已终止

### 2.3 状态监控 (`server_status`)

**目的：** 获取服务器运行状态和资源使用情况。

**监控指标：**
- 运行状态
- 进程 ID
- 监听端口（HTTP/WebSocket/UDP）
- 内存使用（MB）
- CPU 使用率
- 运行时长

### 2.4 服务器重启 (`restart_server`)

**目的：** 快速重启服务器，支持配置变更。

---

## 3. 具体技术实现

### 3.1 服务器二进制查找

**实现（行 19-64）：**
```rust
fn find_server_binary(app: &AppHandle, custom_path: Option<&str>) -> Result<String, String> {
    // 1. 自定义路径
    if let Some(path) = custom_path {
        if std::path::Path::new(path).exists() {
            return Ok(path.to_string());
        }
    }
    
    // 2. Tauri 资源目录
    if let Ok(resource_dir) = app.path().resource_dir() {
        let bundled = resource_dir.join("bin").join(DEFAULT_SERVER_BIN);
        if bundled.exists() {
            return Ok(bundled.to_string_lossy().to_string());
        }
        let direct = resource_dir.join(DEFAULT_SERVER_BIN);
        if direct.exists() {
            return Ok(direct.to_string_lossy().to_string());
        }
    }
    
    // 3. 可执行文件同级目录
    if let Ok(exe_path) = std::env::current_exe() {
        if let Some(exe_dir) = exe_path.parent() {
            let sibling = exe_dir.join(DEFAULT_SERVER_BIN);
            if sibling.exists() {
                return Ok(sibling.to_string_lossy().to_string());
            }
        }
    }
    
    // 4. 系统 PATH
    if let Ok(output) = Command::new("which").arg(DEFAULT_SERVER_BIN).output() {
        if output.status.success() {
            let path = String::from_utf8_lossy(&output.stdout).trim().to_string();
            if !path.is_empty() {
                return Ok(path);
            }
        }
    }
    
    Err("Sensing server binary not found".into())
}
```

### 3.2 进程启动

**实现（行 73-144）：**
```rust
pub async fn start_server(
    app: AppHandle,
    config: ServerConfig,
    state: State<'_, AppState>,
) -> Result<ServerStartResult, String> {
    // 检查是否已运行
    {
        let srv = state.server.lock().map_err(|e| e.to_string())?;
        if srv.running {
            return Err("Server is already running".into());
        }
    }
    
    // 查找二进制
    let server_path = find_server_binary(&app, config.server_path.as_deref())?;
    
    // 构建命令
    let mut cmd = Command::new(&server_path);
    if let Some(port) = config.http_port {
        cmd.args(["--http-port", &port.to_string()]);
    }
    if let Some(port) = config.ws_port {
        cmd.args(["--ws-port", &port.to_string()]);
    }
    if let Some(port) = config.udp_port {
        cmd.args(["--udp-port", &port.to_string()]);
    }
    if let Some(ref bind_addr) = config.bind_address {
        cmd.args(["--bind", bind_addr]);
    }
    if let Some(ref log_level) = config.log_level {
        cmd.args(["--log-level", log_level]);
    }
    
    // 数据源（默认模拟）
    let source = config.source.as_deref().unwrap_or("simulate");
    cmd.args(["--source", source]);
    
    // 重定向输出
    cmd.stdout(Stdio::piped());
    cmd.stderr(Stdio::piped());
    
    // 启动进程
    let child = cmd.spawn()?;
    let pid = child.id();
    
    // 更新状态
    {
        let mut srv = state.server.lock().map_err(|e| e.to_string())?;
        srv.running = true;
        srv.pid = Some(pid);
        srv.http_port = config.http_port;
        srv.ws_port = config.ws_port;
        srv.udp_port = config.udp_port;
        srv.child = Some(child);
    }
    
    Ok(ServerStartResult { pid, ... })
}
```

### 3.3 进程终止

**实现（行 149-245）：**
```rust
pub async fn stop_server(state: State<'_, AppState>) -> Result<(), String> {
    // 获取进程信息
    let (child_id, mut child_process) = {
        let mut srv = state.server.lock().map_err(|e| e.to_string())?;
        if !srv.running {
            return Err("Server is not running".into());
        }
        let pid = srv.pid;
        let child = srv.child.take();
        (pid, child)
    };
    
    let child_id = child_id.ok_or("No server process found")?;
    
    // 发送 SIGTERM
    #[cfg(unix)]
    {
        unsafe {
            let _ = libc::kill(-(child_id as i32), libc::SIGTERM);  // 进程组
            let _ = libc::kill(child_id as i32, libc::SIGTERM);      // 主进程
        }
    }
    
    // 等待优雅关闭
    tokio::time::sleep(std::time::Duration::from_millis(500)).await;
    
    // 检查是否仍在运行
    let still_running = {
        let mut sys = System::new();
        let pid = Pid::from_u32(child_id);
        sys.refresh_processes(ProcessesToUpdate::Some(&[pid]), true);
        sys.process(pid).is_some()
    };
    
    // 强制终止
    if still_running {
        #[cfg(unix)]
        {
            unsafe {
                let _ = libc::kill(-(child_id as i32), libc::SIGKILL);
                let _ = libc::kill(child_id as i32, libc::SIGKILL);
            }
        }
        if let Some(ref mut child) = child_process {
            let _ = child.kill();
        }
    }
    
    // 等待进程退出
    if let Some(ref mut child) = child_process {
        let _ = child.wait();
    }
    
    // 清理状态
    {
        let mut srv = state.server.lock().map_err(|e| e.to_string())?;
        srv.running = false;
        srv.pid = None;
        srv.child = None;
    }
    
    Ok(())
}
```

### 3.4 资源监控

**实现（行 248-293）：**
```rust
pub async fn server_status(state: State<'_, AppState>) -> Result<ServerStatusResponse, String> {
    let srv = state.server.lock().map_err(|e| e.to_string())?;
    
    if !srv.running || srv.pid.is_none() {
        return Ok(ServerStatusResponse {
            running: false,
            pid: None,
            // ...
        });
    }
    
    let pid = srv.pid.unwrap();
    let mut sys = System::new();
    let sysinfo_pid = Pid::from_u32(pid);
    sys.refresh_processes(ProcessesToUpdate::Some(&[sysinfo_pid]), true);
    
    let (memory_mb, cpu_percent) = sys.process(sysinfo_pid)
        .map(|proc| {
            let mem = proc.memory() as f64 / 1024.0 / 1024.0;
            let cpu = proc.cpu_usage();
            (Some(mem), Some(cpu))
        })
        .unwrap_or((None, None));
    
    let uptime_secs = srv.start_time.map(|start| {
        std::time::Instant::now().duration_since(start).as_secs()
    });
    
    Ok(ServerStatusResponse {
        running: srv.running,
        pid: Some(pid),
        memory_mb,
        cpu_percent,
        uptime_secs,
        // ...
    })
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/
├── commands/
│   ├── server.rs             # 本文件
│   ├── mod.rs                # 模块导出
│   └── ...
├── domain/
│   └── ...
├── state.rs                  # AppState, ServerState
└── lib.rs                    # Tauri 命令注册
```

### 4.2 类型依赖

| 类型 | 来源文件 | 用途 |
|------|----------|------|
| `AppState` | `state.rs` | 全局应用状态 |
| `ServerState` | `state.rs` | 服务器进程状态 |
| `ServerConfig` | 本文件 | 服务器配置参数 |
| `ServerStartResult` | 本文件 | 启动结果 |
| `ServerStatusResponse` | 本文件 | 状态响应 |

### 4.3 命令注册

**lib.rs 注册位置（行 34-39）：**
```rust
.invoke_handler(tauri::generate_handler![
    server::start_server,
    server::stop_server,
    server::server_status,
    server::restart_server,
    server::server_logs,
    // ...
])
```

---

## 5. 依赖与外部交互

### 5.1 外部 crate 依赖

| Crate | 版本 | 用途 |
|-------|------|------|
| `sysinfo` | 0.32 | 进程信息查询 |
| `libc` | 0.2 | Unix 信号发送（Unix 平台） |

### 5.2 外部进程

| 进程 | 用途 | 通信方式 |
|------|------|----------|
| `wifi-densepose-sensing-server` | CSI 数据处理 | 标准输入输出 |

### 5.3 感知服务器接口

**命令行参数：**
```bash
wifi-densepose-sensing-server \
  --http-port <PORT> \
  --ws-port <PORT> \
  --udp-port <PORT> \
  --bind <ADDRESS> \
  --log-level <LEVEL> \
  --source <auto|wifi|esp32|simulate>
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **僵尸进程**
   - 风险：子进程异常退出时可能未被正确回收
   - 位置：行 123-124
   - 缓解：使用 `child.wait()`，但应在单独任务中执行

2. **信号发送失败**
   - 风险：`libc::kill` 可能失败但错误被忽略
   - 位置：行 172-177, 196-201
   - 缓解：检查返回值并记录警告

3. **Windows 支持缺失**
   - 风险：SIGTERM/SIGKILL 仅适用于 Unix
   - 位置：行 170-178, 195-202
   - 缓解：需要添加 Windows 的 `TerminateProcess` 实现

4. **端口冲突**
   - 风险：启动时端口可能被占用
   - 位置：行 120-121
   - 缓解：依赖感知服务器报错，无预检查

### 6.2 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| 服务器已在运行 | 返回错误 | 行 80-84 |
| 二进制未找到 | 返回错误 | 行 60-63 |
| 进程终止超时 | 强制 SIGKILL | 行 191-207 |
| 状态查询时进程已死 | 返回空指标 | 行 276 |

### 6.3 改进建议

1. **Windows 支持**
   ```rust
   #[cfg(windows)]
   fn terminate_process(pid: u32) -> Result<(), Error> {
       use windows_sys::Win32::System::Threading::{OpenProcess, TerminateProcess};
       use windows_sys::Win32::Security::PROCESS_TERMINATE;
       
       unsafe {
           let handle = OpenProcess(PROCESS_TERMINATE, 0, pid);
           if handle.is_null() {
               return Err(Error::last_os_error());
           }
           TerminateProcess(handle, 1);
           CloseHandle(handle);
       }
       Ok(())
   }
   ```

2. **日志捕获**
   ```rust
   // 建议：捕获并存储服务器输出
   pub struct ServerLogBuffer {
       stdout: Arc<Mutex<RingBuffer<String>>>,
       stderr: Arc<Mutex<RingBuffer<String>>>,
   }
   
   // 在 start_server 中启动捕获任务
   let stdout_handle = tokio::spawn(capture_output(child.stdout.take(), log_buffer.stdout.clone()));
   ```

3. **健康检查**
   ```rust
   // 建议：主动健康检查而非被动查询
   pub async fn health_check(node_ip: &str, port: u16) -> Result<HealthStatus, Error> {
       let client = reqwest::Client::new();
       let response = client
           .get(format!("http://{}:{}/health", node_ip, port))
           .timeout(Duration::from_secs(5))
           .send()
           .await?;
       Ok(response.json().await?)
   }
   ```

4. **自动重启**
   ```rust
   // 建议：崩溃自动重启（带退避）
   pub async fn start_server_with_restart(
       app: AppHandle,
       config: ServerConfig,
       state: State<'_, AppState>,
       max_restarts: u32,
   ) -> Result<ServerStartResult, String> {
       for attempt in 0..max_restarts {
           match start_server(app.clone(), config.clone(), state.clone()).await {
               Ok(result) => return Ok(result),
               Err(e) if attempt < max_restarts - 1 => {
                   let delay = Duration::from_secs(2u64.pow(attempt));
                   tokio::time::sleep(delay).await;
               }
               Err(e) => return Err(e),
           }
       }
       Err("Max restarts exceeded".into())
   }
   ```

5. **配置热重载**
   ```rust
   // 建议：支持配置变更时优雅重启
   pub async fn reload_config(
       app: AppHandle,
       new_config: ServerConfig,
       state: State<'_, AppState>,
   ) -> Result<ServerStartResult, String> {
       // 发送 SIGHUP 信号触发配置重载
       // 或优雅重启（先启动新进程，再停止旧进程）
   }
   ```

6. **进程组管理**
   ```rust
   // 建议：使用进程组确保子进程被一起终止
   use nix::unistd::setpgid;
   
   // 在子进程中设置新进程组
   unsafe {
       libc::setpgid(0, 0);
   }
   ```

### 6.4 安全考虑

1. **自定义二进制路径风险**
   - 风险：`server_path` 可能指向恶意程序
   - 建议：验证二进制签名或限制可执行路径

2. **端口绑定**
   - 风险：绑定到 0.0.0.0 可能暴露服务
   - 建议：默认绑定 127.0.0.1

3. **日志泄露**
   - 风险：服务器日志可能包含敏感信息
   - 建议：日志脱敏或访问控制
