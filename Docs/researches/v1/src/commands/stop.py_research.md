# stop.py 深度研究文档

## 1. 场景与职责

### 1.1 定位与用途
`stop.py` 是 WiFi-DensePose API 的服务器停止命令核心实现模块，负责：
- **优雅关闭服务**：发送 SIGTERM 信号，等待服务自然退出
- **强制停止服务**：发送 SIGKILL 信号，立即终止进程
- **进程状态检测**：通过 PID 文件和系统调用判断服务运行状态
- **资源清理**：关闭数据库连接、清理临时文件、删除 PID 文件
- **重启支持**：封装 stop + start 的完整重启流程
- **信号发送**：支持配置重载信号 (SIGHUP) 发送

### 1.2 使用场景

| 场景 | 命令示例 | 行为 |
|------|----------|------|
| 优雅停止 | `wifi-densepose stop` | SIGTERM → 等待 30s → 清理 |
| 强制停止 | `wifi-densepose stop --force` | SIGKILL → 立即终止 |
| 自定义超时 | `stop --timeout 60` | SIGTERM → 等待 60s |
| 服务重启 | `restart_server(settings)` | stop → wait → start |
| 配置重载 | `send_reload_signal(settings)` | SIGHUP → 服务重载配置 |
| 状态检查 | `is_server_running(settings)` | 返回布尔值 |

### 1.3 架构位置
```
CLI Entry (cli.py)
    ↓
stop_command() ← 本模块主入口
    ↓
get_server_status() 获取当前状态
    ↓
[未运行] → 清理 PID 文件 → 返回
    ↓
[运行中] → 选择停止策略
    ├── graceful → _graceful_stop_server()
    │               ├── os.kill(pid, SIGTERM)
    │               ├── 轮询等待进程退出
    │               └── 超时后强制停止
    └── force → _force_stop_server()
                    ├── os.kill(pid, SIGKILL)
                    ├── 等待 2s
                    └── 验证进程终止
    ↓
_cleanup_pid_file() 删除 PID 文件
cleanup_resources() 清理系统资源
```

---

## 2. 功能点目的

### 2.1 核心功能清单

| 功能点 | 目的 | 关键参数 |
|--------|------|----------|
| 进程状态检测 | 判断服务是否运行，获取 PID | settings |
| 优雅停止 | 给服务清理机会，避免数据丢失 | timeout=30s |
| 强制停止 | 服务无响应时的最后手段 | force=True |
| PID 文件清理 | 防止残留文件导致误判 | 自动执行 |
| 资源清理 | 关闭数据库连接、清理临时文件 | 自动执行 |
| 重启服务 | 封装完整的重启流程 | timeout |
| 重载信号 | 支持配置热重载 | SIGHUP |
| 等待停止 | 阻塞直到服务停止或超时 | timeout |

### 2.2 停止流程时序

#### 2.2.1 优雅停止流程

```
[收到停止命令]
   ↓
[读取 PID 文件] → 获取进程 ID
   ↓
[检查进程存在] → os.kill(pid, 0)
   ↓
[发送 SIGTERM] → os.kill(pid, signal.SIGTERM)
   ↓
[轮询等待] ← 每秒检查一次
   ↓
[进程已退出?]
   ├── 是 → [清理 PID 文件] → [完成]
   └── 否 → [超时?]
              ├── 否 → [继续轮询]
              └── 是 → [强制停止] → [SIGKILL]
```

#### 2.2.2 强制停止流程

```
[收到强制停止命令]
   ↓
[发送 SIGKILL] → os.kill(pid, signal.SIGKILL)
   ↓
[等待 2 秒] → 给操作系统时间终止进程
   ↓
[验证进程状态] → os.kill(pid, 0)
   ↓
[进程仍存在?]
   ├── 是 → [记录错误] → [完成]
   └── 否 → [清理 PID 文件] → [完成]
```

### 2.3 状态机转换

```
┌─────────────┐     start      ┌─────────────┐
│   STOPPED   │ ─────────────→ │   RUNNING   │
│  (初始状态)  │                │  (PID文件+  │
└─────────────┘                │   进程存在)  │
       ↑                       └─────────────┘
       │                              │
       │ stop                         │ SIGTERM/SIGKILL
       │ (清理PID文件)                 │ (终止进程)
       │                              ↓
       └──────────────────────┐ ┌─────────────┐
                              └─┤  STOPPING   │
                                │  (停止中)    │
                                └─────────────┘
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 服务器状态字典
```python
{
    "running": bool,        # 是否运行中
    "pid": Optional[int],   # 进程ID（可能为None）
    "pid_file": str,        # PID文件完整路径
    "pid_file_exists": bool,# PID文件是否存在
}
```

#### 3.1.2 停止操作状态摘要
```python
{
    "server_running": bool,     # 服务是否运行
    "pid": Optional[int],       # 进程ID
    "pid_file_exists": bool,    # PID文件是否存在
    "can_stop": bool,           # 是否可以停止（运行中）
    "cleanup_needed": bool,     # 是否需要清理（残留PID文件）
}
```

### 3.2 核心流程详解

#### 3.2.1 进程状态检测 (`get_server_status`)

```python
def get_server_status(settings: Settings) -> dict:
    pid_file = Path(settings.log_directory) / "wifi-densepose-api.pid"
    
    status = {
        "running": False,
        "pid": None,
        "pid_file": str(pid_file),
        "pid_file_exists": pid_file.exists(),
    }
    
    if pid_file.exists():
        try:
            # 读取 PID
            with open(pid_file, 'r') as f:
                pid = int(f.read().strip())
            
            status["pid"] = pid
            
            # 检查进程是否存在
            try:
                os.kill(pid, 0)  # Signal 0 仅检查，不发送信号
                status["running"] = True
            except OSError:
                # 进程不存在（errno 3: ESRCH）
                status["running"] = False
                
        except (ValueError, IOError):
            # PID 文件内容无效
            status["running"] = False
    
    return status
```

**技术要点**：
- `os.kill(pid, 0)` 是 POSIX 标准方法，用于检查进程存在性
- 返回 `OSError` (errno=3) 表示进程不存在
- 需要处理 PID 文件损坏的情况

#### 3.2.2 优雅停止实现 (`_graceful_stop_server`)

```python
async def _graceful_stop_server(pid: int, timeout: int, settings: Settings) -> None:
    logger.info(f"Attempting graceful shutdown (timeout: {timeout}s)...")
    
    try:
        # 1. 发送 SIGTERM
        os.kill(pid, signal.SIGTERM)
        logger.info("Sent SIGTERM signal")
        
        # 2. 轮询等待进程退出
        start_time = time.time()
        while time.time() - start_time < timeout:
            try:
                os.kill(pid, 0)  # 检查进程是否存在
                await asyncio.sleep(1)  # 等待 1 秒后重试
            except OSError:
                # 进程已退出
                logger.info("Server stopped gracefully")
                _cleanup_pid_file(settings)
                return
        
        # 3. 超时，强制停止
        logger.warning(f"Graceful shutdown timeout ({timeout}s) reached")
        await _force_stop_server(pid, settings)
        
    except OSError as e:
        if e.errno == 3:  # ESRCH: No such process
            logger.info("Process already terminated")
            _cleanup_pid_file(settings)
        else:
            raise
```

**设计决策**：
- 轮询间隔 1 秒：平衡响应速度和 CPU 使用
- 超时后自动降级到强制停止：避免无限等待
- 处理进程已提前退出的竞态条件

#### 3.2.3 强制停止实现 (`_force_stop_server`)

```python
async def _force_stop_server(pid: int, settings: Settings) -> None:
    logger.info("Force stopping server...")
    
    try:
        # 1. 发送 SIGKILL
        os.kill(pid, signal.SIGKILL)
        logger.info("Sent SIGKILL signal")
        
        # 2. 等待进程终止
        await asyncio.sleep(2)
        
        # 3. 验证进程是否已终止
        try:
            os.kill(pid, 0)
            logger.error(f"Process {pid} still running after SIGKILL")
            # 进程仍在运行，可能处于不可中断睡眠状态(D 状态)
        except OSError:
            logger.info("Server force stopped")
            
    except OSError as e:
        if e.errno == 3:  # 进程已不存在
            logger.info("Process already terminated")
        else:
            raise
    
    finally:
        # 无论如何都清理 PID 文件
        _cleanup_pid_file(settings)
```

**SIGKILL 特性**：
- 信号无法被捕获、阻塞或忽略
- 进程立即终止，无清理机会
- 某些情况下（如 D 状态）可能无法立即终止

#### 3.2.4 资源清理 (`cleanup_resources`)

```python
async def cleanup_resources(settings: Settings) -> None:
    logger.info("Cleaning up resources...")
    
    # 1. 关闭数据库连接
    try:
        from src.database.connection import get_database_manager
        db_manager = get_database_manager(settings)
        await db_manager.close_all_connections()
        logger.info("Database connections closed")
    except Exception as e:
        logger.warning(f"Failed to close database connections: {e}")
    
    # 2. 清理临时文件
    try:
        temp_files = [
            Path(settings.log_directory) / "temp",
            Path(settings.backup_directory) / "temp",
        ]
        
        for temp_path in temp_files:
            if temp_path.exists() and temp_path.is_dir():
                import shutil
                shutil.rmtree(temp_path)
                logger.info(f"Cleaned up temporary directory: {temp_path}")
    except Exception as e:
        logger.warning(f"Failed to clean up temporary files: {e}")
```

### 3.3 信号协议

| 信号 | 值 | 用途 | 可捕获 |
|------|-----|------|--------|
| SIGTERM | 15 | 优雅关闭请求 | 是 |
| SIGKILL | 9 | 强制终止 | 否 |
| SIGHUP | 1 | 配置重载 | 是 |

```python
# 发送重载信号
def send_reload_signal(settings: Settings) -> bool:
    status = get_server_status(settings)
    if not status["running"]:
        return False
    
    try:
        os.kill(status["pid"], signal.SIGHUP)
        return True
    except OSError:
        return False
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖关系

```
stop.py
├── src.config.settings.Settings          # 配置类 [v1/src/config/settings.py]
├── src.logger.get_logger                 # 日志 [v1/src/logger.py]
├── src.database.connection
│   └── get_database_manager              # 数据库管理器 [v1/src/database/connection.py]
└── src.commands.start
    └── start_command                     # 启动命令（重启时使用）[v1/src/commands/start.py]
```

### 4.2 外部依赖

| 包 | 用途 | 关键 API |
|----|------|----------|
| os | 进程信号发送 | os.kill(), os.getpid() |
| signal | 信号常量 | signal.SIGTERM, signal.SIGKILL, signal.SIGHUP |
| asyncio | 异步等待 | asyncio.sleep() |
| time | 超时计时 | time.time() |
| pathlib | 路径操作 | Path.exists(), Path.unlink() |

### 4.3 关键代码行引用

| 功能 | 行号 | 代码片段 |
|------|------|----------|
| 主入口 | 18-50 | `async def stop_command(...)` |
| 优雅停止 | 52-86 | `async def _graceful_stop_server(...)` |
| 强制停止 | 88-117 | `async def _force_stop_server(...)` |
| PID 清理 | 119-130 | `def _cleanup_pid_file(...)` |
| 状态获取 | 132-163 | `def get_server_status(...)` |
| 后台任务停止 | 166-180 | `async def stop_all_background_tasks(...)` |
| 资源清理 | 182-214 | `async def cleanup_resources(...)` |
| 运行检查 | 217-222 | `def is_server_running(...)` |
| 获取 PID | 224-229 | `def get_server_pid(...)` |
| 等待停止 | 231-242 | `async def wait_for_server_stop(...)` |
| 重载信号 | 244-262 | `def send_reload_signal(...)` |
| 重启服务 | 264-281 | `async def restart_server(...)` |
| 停止摘要 | 283-294 | `def get_stop_status_summary(...)` |

---

## 5. 依赖与外部交互

### 5.1 配置依赖

**必需配置项**：
```python
log_directory: str      # PID 文件位置
# 默认: "./logs/wifi-densepose-api.pid"
```

**可选配置项**：
```python
# 停止命令参数
timeout: int = 30       # 优雅停止超时（秒）
force: bool = False    # 是否强制停止
```

### 5.2 PID 文件协议

**文件路径**：`{settings.log_directory}/wifi-densepose-api.pid`

**文件格式**：
```
<进程ID>\n
# 示例:
12345
```

**生命周期**：
1. **创建**：`start.py` 启动时写入当前进程 PID
2. **读取**：`stop.py/status.py` 读取以获取进程 ID
3. **删除**：进程退出时清理（正常或异常）

### 5.3 数据库交互

```python
# 关闭所有数据库连接
from src.database.connection import get_database_manager
db_manager = get_database_manager(settings)
await db_manager.close_all_connections()

# 关闭内容：
# - 异步 PostgreSQL 引擎 (dispose)
# - 同步 PostgreSQL 引擎 (dispose)
# - Redis 连接 (close)
```

### 5.4 启动命令交互

```python
# 重启时调用 start_command
from src.commands.start import start_command
await start_command(settings)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| PID 复用 | 中 | 原进程退出后，新进程获得相同 PID | 结合启动时间验证 |
| 僵尸进程 | 低 | 子进程成为僵尸，PID 仍存在 | 无法完全避免，需父进程回收 |
| D 状态进程 | 低 | 进程处于不可中断睡眠，SIGKILL 无效 | 记录警告，需系统重启 |
| PID 文件残留 | 中 | 崩溃导致 PID 文件未清理 | 启动时检查进程存在性 |
| 权限不足 | 中 | 无法向进程发送信号 | 检查用户权限，记录错误 |
| 竞态条件 | 低 | 检查与停止之间进程状态变化 | 接受短暂不一致 |

### 6.2 边界条件

```python
# 1. 进程在检查后立即退出
try:
    os.kill(pid, signal.SIGTERM)  # 进程可能已不存在
except OSError as e:
    if e.errno == 3:  # ESRCH
        logger.info("Process already terminated")

# 2. PID 文件内容无效
try:
    pid = int(f.read().strip())  # 可能抛出 ValueError
except ValueError:
    status["running"] = False  # 视为未运行

# 3. 超时为 0 或负数
# 当前实现：会立即触发强制停止
# 建议：添加参数验证

# 4. 权限不足发送信号
# os.kill() 抛出 PermissionError (errno 1)
# 当前未显式处理
```

### 6.3 改进建议

#### 6.3.1 高优先级

1. **PID 文件锁机制**
```python
# 使用文件锁防止竞态条件
import fcntl

def acquire_pid_lock(pid_file: Path) -> bool:
    try:
        fd = os.open(pid_file, os.O_RDWR | os.O_CREAT)
        fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
        return True
    except (IOError, OSError):
        return False
```

2. **启动时间验证**
```python
# 防止 PID 复用误判
import psutil

def verify_process_identity(pid: int, expected_start_time: float) -> bool:
    try:
        process = psutil.Process(pid)
        actual_start_time = process.create_time()
        return abs(actual_start_time - expected_start_time) < 1.0
    except psutil.NoSuchProcess:
        return False
```

3. **停止进度回调**
```python
class StopProgress:
    def on_signal_sent(self, signal_type: str): ...
    def on_waiting(self, elapsed: int): ...
    def on_complete(self, success: bool): ...

async def stop_command(settings, progress: Optional[StopProgress] = None):
    if progress:
        progress.on_signal_sent("SIGTERM")
```

#### 6.3.2 中优先级

4. **批量停止支持**
```python
async def stop_multiple_servers(pids: List[int], timeout: int) -> Dict[int, bool]:
    """同时停止多个服务器实例"""
    tasks = [stop_single_server(pid, timeout) for pid in pids]
    results = await asyncio.gather(*tasks, return_exceptions=True)
    return dict(zip(pids, results))
```

5. **停止原因记录**
```python
async def stop_command(settings: Settings, force: bool = False, 
                       timeout: int = 30, reason: str = "user_request"):
    """记录停止原因到日志/审计"""
    logger.info(f"Stopping server, reason: {reason}")
    # 可扩展：写入 audit_log 表
```

6. **优雅关闭确认**
```python
async def _graceful_stop_server(pid: int, timeout: int, settings: Settings):
    # 添加应用层确认机制
    # 如：等待 HTTP /health 端点返回 503 或连接拒绝
    await wait_for_health_check_failure(pid, timeout=5)
    # 然后发送 SIGTERM
```

#### 6.3.3 低优先级

7. **停止超时动态调整**
```python
# 根据服务负载动态调整超时
def calculate_timeout(settings: Settings) -> int:
    # 考虑：活跃连接数、待处理请求数等
    base_timeout = 30
    # ... 计算逻辑
    return min(base_timeout, 300)  # 上限 5 分钟
```

8. **停止后健康验证**
```python
async def stop_with_verification(settings: Settings, timeout: int) -> bool:
    await stop_command(settings, timeout=timeout)
    # 验证端口已释放
    await wait_for_port_release(settings.port, timeout=10)
    # 验证 PID 文件已清理
    assert not get_server_status(settings)["pid_file_exists"]
    return True
```

### 6.4 测试建议

| 测试类型 | 测试内容 |
|----------|----------|
| 单元测试 | 各函数独立测试（mock os.kill）|
| 集成测试 | 完整停止流程（启动真实服务）|
| 异常测试 | 进程不存在、权限不足、PID 文件损坏 |
| 竞态测试 | 并发停止请求处理 |
| 压力测试 | 高负载下优雅停止时间 |
| 边界测试 | timeout=0, timeout=-1, PID=0, PID=-1 |

---

## 7. 附录

### 7.1 相关文件清单

| 文件路径 | 说明 |
|----------|------|
| v1/src/commands/stop.py | 本文件 |
| v1/src/commands/start.py | 启动命令（互补，重启时使用）|
| v1/src/commands/status.py | 状态查询（复用 get_server_status）|
| v1/src/cli.py | CLI 入口 |
| v1/src/config/settings.py | 配置定义 |
| v1/src/database/connection.py | 数据库连接管理 |

### 7.2 信号处理对照表

| 信号 | 命令 | 处理方式 | 应用场景 |
|------|------|----------|----------|
| SIGTERM | `stop` | 优雅关闭，等待处理完请求 | 正常维护 |
| SIGKILL | `stop --force` | 立即终止，无清理 | 服务无响应 |
| SIGHUP | `send_reload_signal()` | 配置重载 | 更新配置 |

### 7.3 日志输出示例

```
# 优雅停止成功
INFO - Stopping WiFi-DensePose API server...
INFO - Found running server with PID 12345
INFO - Attempting graceful shutdown (timeout: 30s)...
INFO - Sent SIGTERM signal
INFO - Server stopped gracefully
INFO - Cleaned up PID file

# 优雅停止超时，强制停止
INFO - Attempting graceful shutdown (timeout: 5s)...
INFO - Sent SIGTERM signal
WARNING - Graceful shutdown timeout (5s) reached, forcing stop...
INFO - Force stopping server...
INFO - Sent SIGKILL signal
INFO - Server force stopped
INFO - Cleaned up PID file

# 服务未运行
INFO - Stopping WiFi-DensePose API server...
INFO - Server is not running
```

### 7.4 POSIX 信号参考

```python
import errno

# 常见错误码
errno.EPERM   = 1   # Operation not permitted (权限不足)
errno.ESRCH   = 3   # No such process (进程不存在)
errno.EINVAL  = 22  # Invalid argument (无效信号)

# 信号编号
signal.SIGHUP  = 1   # Hangup
signal.SIGINT  = 2   # Interrupt (Ctrl+C)
signal.SIGKILL = 9   # Kill (不可捕获)
signal.SIGTERM = 15  # Termination (默认终止信号)
```
