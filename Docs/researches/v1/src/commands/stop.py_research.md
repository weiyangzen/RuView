# Research: v1/src/commands/stop.py

## 场景与职责

`stop.py` 是 WiFi-DensePose API 的服务器停止命令实现模块，负责服务的优雅关闭和进程管理。该模块在以下场景中使用：

1. **计划内停机**: 系统维护、升级前的正常关闭
2. **故障恢复**: 服务异常时的强制终止
3. **配置重载**: 先停止再启动以加载新配置
4. **资源清理**: 关闭时释放数据库连接、临时文件
5. **进程管理**: 通过 PID 文件定位和管理服务进程
6. **自动化运维**: CI/CD 流程中的服务控制

核心职责包括：
- 服务停止（优雅/强制两种模式）
- 进程状态检测与管理
- PID 文件清理
- 后台任务停止信号发送
- 资源清理（数据库连接、临时文件）
- 服务重启功能
- 重载信号发送（SIGHUP）
- 停止操作状态摘要

## 功能点目的

### 1. 服务停止主入口 (`stop_command`)
**目的**: 提供统一的异步服务停止接口

**参数**:
- `force`: 是否强制停止（SIGKILL 而非 SIGTERM）
- `timeout`: 优雅停止超时时间（默认 30 秒）

**流程**:
```
获取服务器状态
├── 未运行 + PID 文件存在 → 清理 PID 文件
├── 未运行 + PID 文件不存在 → 直接返回
└── 运行中
    ├── force=True → _force_stop_server()
    └── force=False → _graceful_stop_server()
```

### 2. 优雅停止 (`_graceful_stop_server`)
**目的**: 给服务足够时间完成当前请求和清理工作

**实现机制**:
1. 发送 SIGTERM 信号
2. 轮询等待进程终止（每秒检查）
3. 超时后自动转为强制停止
4. 清理 PID 文件

**信号说明**:
- `SIGTERM` (15): 请求终止，可被捕获和处理

### 3. 强制停止 (`_force_stop_server`)
**目的**: 立即终止服务，不等待清理

**实现机制**:
1. 发送 SIGKILL 信号
2. 等待 2 秒确认进程终止
3. 验证进程是否仍在运行
4. 清理 PID 文件

**信号说明**:
- `SIGKILL` (9): 强制终止，不可被捕获或忽略

### 4. PID 文件清理 (`_cleanup_pid_file`)
**目的**: 移除 PID 文件，避免状态不一致

**文件位置**: `{settings.log_directory}/wifi-densepose-api.pid`

### 5. 服务器状态查询 (`get_server_status`)
**目的**: 获取服务运行状态，是进程管理的基础

**返回结构**:
```python
{
    "running": bool,           # 是否运行中
    "pid": int | None,         # 进程 ID
    "pid_file": str,           # PID 文件完整路径
    "pid_file_exists": bool,   # PID 文件是否存在
}
```

**检测机制**:
```python
os.kill(pid, 0)  # 信号 0 仅检测进程是否存在
```

### 6. 后台任务停止 (`stop_all_background_tasks`)
**目的**: 通知后台任务停止（预留接口）

**现状**: 当前仅记录日志，实际任务停止依赖进程终止

### 7. 资源清理 (`cleanup_resources`)
**目的**: 关闭数据库连接，清理临时文件

**清理项**:
- 数据库连接池关闭
- 临时目录清理 (`{log_directory}/temp`, `{backup_directory}/temp`)

### 8. 服务重启 (`restart_server`)
**目的**: 组合停止和启动操作

**流程**:
```
检查运行状态
├── 运行中
│   ├── 执行 stop_command()
│   └── 等待停止完成（带超时）
│       └── 超时未停止 → 强制停止
└── 执行 start_command()
```

### 9. 重载信号发送 (`send_reload_signal`)
**目的**: 发送 SIGHUP 信号触发配置重载

**信号说明**:
- `SIGHUP` (1): 挂起信号，常用于配置重载

**注意**: 当前 `start.py` 中 SIGHUP 处理为退出，此功能需配合修改

### 10. 等待服务停止 (`wait_for_server_stop`)
**目的**: 轮询等待服务完全停止

**参数**:
- `timeout`: 最大等待时间（默认 30 秒）

**返回值**: 是否在规定时间内停止

### 11. 停止状态摘要 (`get_stop_status_summary`)
**目的**: 提供停止操作前的状态快照

**返回结构**:
```python
{
    "server_running": bool,
    "pid": int | None,
    "pid_file_exists": bool,
    "can_stop": bool,          # 是否可以停止
    "cleanup_needed": bool,    # 是否需要清理残留 PID 文件
}
```

## 具体技术实现

### 关键流程

```
stop_command()
├── get_server_status()
│   ├── 读取 PID 文件
│   └── os.kill(pid, 0) 检测进程
├── _graceful_stop_server() [默认]
│   ├── os.kill(pid, signal.SIGTERM)
│   ├── 轮询等待 (最多 timeout 秒)
│   ├── _cleanup_pid_file()
│   └── 超时 → _force_stop_server()
└── _force_stop_server() [force=True]
    ├── os.kill(pid, signal.SIGKILL)
    ├── asyncio.sleep(2)
    ├── 验证进程终止
    └── _cleanup_pid_file()

restart_server()
├── is_server_running()
├── stop_command()
├── wait_for_server_stop()
└── start_command() [from start.py]
```

### 数据结构

**PID 文件格式**:
```
{pid}\n  # 纯文本，仅包含进程 ID
```

**进程检测协议**:
```python
try:
    os.kill(pid, 0)  # 信号 0 不发送实际信号
    running = True   # 进程存在
except OSError:
    running = False  # 进程不存在
```

### 信号处理

| 信号 | 值 | 用途 | 可捕获 |
|------|---|------|--------|
| SIGHUP | 1 | 配置重载 | 是 |
| SIGTERM | 15 | 优雅终止 | 是 |
| SIGKILL | 9 | 强制终止 | 否 |

### 超时控制

**优雅停止超时**:
```python
start_time = time.time()
while time.time() - start_time < timeout:
    try:
        os.kill(pid, 0)  # 检查进程
        await asyncio.sleep(1)
    except OSError:
        # 进程已终止
        return
# 超时，强制停止
await _force_stop_server(pid, settings)
```

## 关键代码路径与文件引用

### 内部依赖

| 模块路径 | 用途 |
|---------|------|
| `src.config.settings.Settings` | 配置访问 |
| `src.logger.get_logger` | 日志记录 |
| `src.database.connection.get_database_manager` | 数据库连接管理 |
| `src.commands.start.start_command` | 重启时调用 |

### 外部依赖

| 包 | 用途 |
|---|------|
| `signal` | Unix 信号常量 |
| `os` | 进程管理 (kill, getpid) |
| `asyncio` | 异步等待 |
| `time` | 超时计时 |
| `pathlib.Path` | 文件路径操作 |

### 关键代码行

- **L18-49**: `stop_command` 主入口
- **L52-85**: `_graceful_stop_server` 优雅停止
- **L88-116**: `_force_stop_server` 强制停止
- **L119-129**: `_cleanup_pid_file` PID 文件清理
- **L132-163**: `get_server_status` 状态查询
- **L166-179**: `stop_all_background_tasks` 后台任务停止
- **L182-214**: `cleanup_resources` 资源清理
- **L217-221**: `is_server_running` 运行状态检查
- **L224-228**: `get_server_pid` 获取 PID
- **L231-241**: `wait_for_server_stop` 等待停止
- **L244-261**: `send_reload_signal` 重载信号
- **L264-280**: `restart_server` 服务重启
- **L283-294**: `get_stop_status_summary` 状态摘要

## 依赖与外部交互

### 进程管理交互

```python
# 发送信号
os.kill(pid, signal.SIGTERM)  # 优雅停止
os.kill(pid, signal.SIGKILL)  # 强制停止
os.kill(pid, signal.SIGHUP)   # 重载信号

# 检测进程
os.kill(pid, 0)  # 仅检测，不发送信号
```

### 文件系统交互

```python
pid_file = Path(settings.log_directory) / "wifi-densepose-api.pid"

# 读取 PID
with open(pid_file, 'r') as f:
    pid = int(f.read().strip())

# 删除 PID 文件
pid_file.unlink()
```

### 数据库交互

```python
# 关闭数据库连接
from src.database.connection import get_database_manager
db_manager = get_database_manager(settings)
await db_manager.close_all_connections()
```

### 临时文件清理

```python
import shutil

temp_files = [
    Path(settings.log_directory) / "temp",
    Path(settings.backup_directory) / "temp",
]

for temp_path in temp_files:
    if temp_path.exists() and temp_path.is_dir():
        shutil.rmtree(temp_path)
```

## 风险、边界与改进建议

### 已知风险

1. **PID 复用风险**
   - 风险: 服务停止后，PID 被新进程复用，误判为原服务
   - 概率: 低（PID 空间较大）
   - 缓解: 结合 PID 文件修改时间判断

2. **权限不足**
   - 风险: 非 root 用户无法向其他用户的进程发送信号
   - 位置: `os.kill()` 调用
   - 异常: `PermissionError`

3. **僵尸进程**
   - 风险: 子进程未正确回收成为僵尸进程
   - 现状: 依赖父进程正确处理 SIGCHLD

4. **跨平台兼容性**
   - 风险: `os.kill()` 在 Windows 上行为不同
   - 现状: 代码未处理 Windows 平台

5. **强制停止数据丢失**
   - 风险: SIGKILL 导致正在处理的请求中断
   - 缓解: 优雅停止超时应足够长

### 边界条件

| 场景 | 行为 |
|------|------|
| PID 文件不存在 | running=false, pid=None |
| PID 文件内容无效 | 捕获 ValueError，running=false |
| PID 文件存在但进程已死 | running=false，建议清理 |
| 向自身发送停止信号 | 当前进程将终止 |
| 优雅停止超时 | 自动转为强制停止 |
| SIGKILL 后进程仍存在 | 记录错误日志 |
| 数据库连接关闭失败 | 记录警告日志，继续清理 |
| 临时目录删除失败 | 记录警告日志 |

### 改进建议

1. **添加 PID 文件锁机制**
```python
import fcntl

def is_process_alive_with_lock(pid_file):
    """结合文件锁判断进程是否存活"""
    try:
        fd = os.open(pid_file, os.O_RDONLY)
        try:
            # 尝试获取锁，非阻塞
            fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
            # 获取锁成功，说明无进程持有
            fcntl.flock(fd, fcntl.LOCK_UN)
            return False
        except BlockingIOError:
            # 无法获取锁，进程正在运行
            return True
        finally:
            os.close(fd)
    except FileNotFoundError:
        return False
```

2. **添加进程启动时间验证**
```python
import psutil

def verify_process_identity(pid, expected_start_time=None):
    """通过启动时间验证进程身份"""
    try:
        proc = psutil.Process(pid)
        actual_start_time = proc.create_time()
        if expected_start_time:
            return abs(actual_start_time - expected_start_time) < 1
        return True
    except psutil.NoSuchProcess:
        return False
```

3. **优雅停止进度反馈**
```python
async def _graceful_stop_server_with_progress(pid, timeout, settings):
    """带进度反馈的优雅停止"""
    start_time = time.time()
    while time.time() - start_time < timeout:
        elapsed = time.time() - start_time
        remaining = timeout - elapsed
        
        try:
            os.kill(pid, 0)
            logger.info(f"Waiting for server to stop... {remaining:.0f}s remaining")
            await asyncio.sleep(1)
        except OSError:
            logger.info("Server stopped gracefully")
            return True
    
    logger.warning(f"Graceful shutdown timeout after {timeout}s")
    return False
```

4. **批量停止支持**
```python
async def stop_multiple_servers(pid_files, timeout=30):
    """停止多个服务实例"""
    tasks = []
    for pid_file in pid_files:
        task = asyncio.create_task(stop_by_pid_file(pid_file, timeout))
        tasks.append(task)
    
    results = await asyncio.gather(*tasks, return_exceptions=True)
    return results
```

5. **Windows 平台支持**
```python
import sys
import platform

if platform.system() == "Windows":
    import ctypes
    from ctypes import wintypes
    
    def send_signal_windows(pid, sig):
        """Windows 下的信号发送"""
        if sig == signal.SIGTERM:
            # 使用 GenerateConsoleCtrlEvent 或 TerminateProcess
            kernel32 = ctypes.windll.kernel32
            handle = kernel32.OpenProcess(1, False, pid)
            if handle:
                kernel32.TerminateProcess(handle, 0)
                kernel32.CloseHandle(handle)
```

6. **停止原因记录**
```python
async def stop_command(settings, force=False, timeout=30, reason=None):
    """支持记录停止原因"""
    if reason:
        logger.info(f"Stopping server, reason: {reason}")
    
    # 将原因写入审计日志
    await audit_log("server_stop", {"force": force, "reason": reason})
```

7. **优雅停止钩子**
```python
# 允许注册停止前回调
_stop_hooks = []

def register_stop_hook(callback):
    _stop_hooks.append(callback)

async def _run_stop_hooks():
    for hook in _stop_hooks:
        try:
            await hook()
        except Exception as e:
            logger.error(f"Stop hook failed: {e}")
```

### 测试建议

1. 单元测试: 模拟各种 PID 文件状态
2. 集成测试: 实际启动/停止服务验证
3. 并发测试: 多客户端同时尝试停止
4. 异常测试: 权限不足、进程不存在等场景
5. 压力测试: 高负载下的优雅停止时间
6. 跨平台测试: Linux/macOS/Windows 行为一致性
