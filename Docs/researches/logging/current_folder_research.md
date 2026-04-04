# DIR Logging 研究文档

> 研究范围：项目中的日志目录（logging/）及相关日志系统实现
> 研究执行器：kimi (k2p5)
> 研究时间：2026-04-05

---

## 1. 场景与职责

### 1.1 目录结构定位

项目中的日志相关代码分布在以下位置：

```
logging/
└── fluentd-config.yml          # Kubernetes 环境下的 Fluentd 日志收集配置

v1/src/
├── logger.py                   # 核心日志配置模块
├── config/settings.py          # 日志配置参数（log_directory, log_file 等）
├── commands/
│   ├── start.py               # 启动时创建/检查日志目录
│   ├── stop.py                # PID 文件存放在日志目录
│   └── status.py              # 健康检查包含日志目录状态
└── tasks/
    ├── backup.py              # LogsBackup 任务备份日志目录
    └── cleanup.py             # 清理旧审计日志
```

### 1.2 核心职责

| 组件 | 职责描述 |
|------|----------|
| `logging/fluentd-config.yml` | Kubernetes 环境下集中式日志收集、处理和存储配置 |
| `v1/src/logger.py` | 应用级日志配置：格式化、处理器、级别控制 |
| `v1/src/config/settings.py` | 日志目录路径配置 (`log_directory` 默认为 `./logs`) |
| `v1/src/commands/start.py` | 启动时验证并创建日志目录，PID 文件管理 |
| `v1/src/tasks/backup.py` | 定期备份日志目录到压缩归档 |

### 1.3 运行环境场景

1. **开发环境**：日志输出到控制台 + 本地文件（`./logs/` 目录）
2. **生产环境（Kubernetes）**：Fluentd DaemonSet 收集容器日志，输出到 Elasticsearch + S3
3. **守护进程模式**：PID 文件存放在日志目录，用于进程管理

---

## 2. 功能点目的

### 2.1 日志目录配置 (`log_directory`)

**目的**：统一管理应用日志文件的存储位置

**配置项**（`v1/src/config/settings.py` 第111行）：
```python
log_directory: str = Field(default="./logs", description="Log directory path")
```

**相关配置**：
- `log_file`: 可选的日志文件路径（如设置则启用文件日志）
- `log_max_size`: 单个日志文件最大大小（默认 10MB）
- `log_backup_count`: 日志文件备份数量（默认 5 个）
- `log_level`: 日志级别（默认 INFO）

### 2.2 日志备份保留配置

**目的**：控制日志备份的保留策略

**配置项**（`v1/src/tasks/backup.py` 第382行）：
```python
# 在 LogsBackup 类中引用
self.retention_days = settings.logs_backup_retention_days
```

**注意**：`logs_backup_retention_days` 在 settings.py 中**未明确定义**，实际使用 `settings` 对象的动态属性访问。

### 2.3 Fluentd 日志收集

**目的**：在 Kubernetes 环境下实现集群级日志聚合

**功能**：
- 收集容器标准输出/错误日志
- 解析 WiFi-DensePose 应用日志格式
- 按级别分类（error/warning/info）路由到不同 Elasticsearch 索引
- 长期备份到 S3

---

## 3. 具体技术实现

### 3.1 日志目录创建流程

**代码路径**：`v1/src/config/settings.py` 第369-380行

```python
def create_directories(self):
    """Create necessary directories."""
    directories = [
        self.data_storage_path,
        self.model_storage_path,
        self.temp_storage_path,
        self.log_directory,      # <-- 日志目录
        self.backup_directory,
    ]
    
    for directory in directories:
        os.makedirs(directory, exist_ok=True)
```

**调用时机**：
1. `get_settings()` 被调用时（`@lru_cache` 装饰的工厂函数，第383-388行）
2. `start_command` 启动验证时（`v1/src/commands/start.py` 第118-126行）

### 3.2 PID 文件管理

**代码路径**：`v1/src/commands/start.py` 第226-257行

```python
def _create_pid_file(settings: Settings) -> Path:
    """Create PID file for daemon mode."""
    pid_file = Path(settings.log_directory) / "wifi-densepose-api.pid"
    
    # 检查是否已有进程在运行
    if pid_file.exists():
        try:
            with open(pid_file, 'r') as f:
                old_pid = int(f.read().strip())
            
            # 检查进程是否仍在运行
            try:
                os.kill(old_pid, 0)  # Signal 0 仅检查进程是否存在
                logger.error(f"Server already running with PID {old_pid}")
                sys.exit(1)
            except OSError:
                # 进程不存在，删除陈旧的 PID 文件
                pid_file.unlink()
                logger.info("Removed stale PID file")
        except (ValueError, IOError):
            pid_file.unlink()
            logger.info("Removed invalid PID file")
    
    # 写入当前 PID
    with open(pid_file, 'w') as f:
        f.write(str(os.getpid()))
    
    return pid_file
```

**停止时清理**（`v1/src/commands/stop.py` 第119-129行）：
```python
def _cleanup_pid_file(settings: Settings) -> None:
    """Clean up PID file."""
    pid_file = Path(settings.log_directory) / "wifi-densepose-api.pid"
    
    if pid_file.exists():
        try:
            pid_file.unlink()
            logger.info("Cleaned up PID file")
        except Exception as e:
            logger.warning(f"Failed to remove PID file: {e}")
```

### 3.3 日志备份实现

**代码路径**：`v1/src/tasks/backup.py` 第377-431行

```python
class LogsBackup(BackupTask):
    """Backup application logs."""
    
    def __init__(self, settings: Settings):
        super().__init__("logs_backup", settings)
        self.retention_days = settings.logs_backup_retention_days
        self.logs_directory = Path(settings.log_directory)
    
    async def execute_backup(self, session: AsyncSession) -> Dict[str, Any]:
        """Execute logs backup."""
        if not self.logs_directory.exists():
            return {
                "backup_file": None,
                "backup_path": None,
                "backup_size_mb": 0,
                "message": "Logs directory does not exist",
            }
        
        backup_filename = self._get_backup_filename("logs", ".tar.gz")
        backup_path = self.backup_dir / backup_filename
        
        # 使用 tar 命令创建压缩归档
        tar_cmd = [
            "tar", "-czf", str(backup_path),
            "-C", str(self.logs_directory.parent),
            self.logs_directory.name
        ]
        
        process = await asyncio.create_subprocess_exec(
            *tar_cmd,
            stdout=asyncio.subprocess.PIPE,
            stderr=asyncio.subprocess.PIPE
        )
        
        stdout, stderr = await process.communicate()
        
        if process.returncode != 0:
            error_msg = stderr.decode() if stderr else "Unknown tar error"
            raise Exception(f"tar failed: {error_msg}")
        
        # 统计日志文件数量
        log_files = list(self.logs_directory.glob("*.log*"))
        
        # 清理旧备份
        self._cleanup_old_backups("logs_*.tar.gz", self.retention_days)
        
        return {
            "backup_file": backup_filename,
            "backup_path": str(backup_path),
            "backup_size_mb": backup_size_mb,
            "log_files_count": len(log_files),
            "retention_days": self.retention_days,
        }
```

### 3.4 日志健康检查

**代码路径**：`v1/src/commands/status.py` 第329-336行

```python
# Check log directory
log_dir = Path(settings.log_directory)
if log_dir.exists() and log_dir.is_dir():
    health["checks"]["log_directory"] = "healthy"
else:
    health["checks"]["log_directory"] = "unhealthy"
    health["issues"].append(f"Log directory not accessible: {log_dir}")
    health["status"] = "unhealthy"
```

### 3.5 Fluentd 配置结构

**代码路径**：`logging/fluentd-config.yml`

**核心组件**：

1. **输入源**（Sources）：
   - `kubernetes.conf`: 收集容器日志（`/var/log/containers/*.log`）
   - `systemd.conf`: 收集系统服务日志（kubelet, docker, containerd）
   - `prometheus.conf`: 暴露 Prometheus 指标（端口 24231）

2. **过滤器**（Filters）：
   - `kubernetes_metadata`: 添加 K8s 元数据（pod, namespace, labels）
   - `parser`: 解析 JSON 日志
   - `record_transformer`: 添加应用标签（`wifi-densepose`）
   - `prometheus`: 提取指标（错误计数等）

3. **输出目标**（Outputs）：
   - `wifi-densepose-errors`: Elasticsearch 索引（错误日志）
   - `wifi-densepose-warnings`: Elasticsearch 索引（警告日志）
   - `wifi-densepose-info`: Elasticsearch 索引（信息日志）
   - `s3`: S3 长期存储备份

**缓冲配置**（以错误日志为例）：
```yaml
<buffer>
  @type file
  path /var/log/fluentd-buffers/wifi-densepose-errors.buffer
  flush_mode interval
  retry_type exponential_backoff
  flush_thread_count 2
  flush_interval 5s
  retry_forever
  retry_max_interval 30
  chunk_limit_size 2M
  queue_limit_length 8
  overflow_action block
</buffer>
```

---

## 4. 关键代码路径与文件引用

### 4.1 日志目录配置链

```
v1/src/config/settings.py:111
    ↓ log_directory: str = Field(default="./logs", ...)
    
v1/src/config/settings.py:369-380
    ↓ create_directories() 创建目录
    
v1/src/config/settings.py:383-388
    ↓ get_settings() 调用 create_directories()
```

### 4.2 日志目录使用点

| 文件 | 行号 | 用途 |
|------|------|------|
| `v1/src/commands/start.py` | 119 | 启动验证时检查日志目录 |
| `v1/src/commands/start.py` | 229 | 创建 PID 文件路径 |
| `v1/src/commands/stop.py` | 122, 135 | 读取/清理 PID 文件 |
| `v1/src/commands/status.py` | 330 | 健康检查日志目录 |
| `v1/src/tasks/backup.py` | 383 | LogsBackup 备份源目录 |
| `v1/src/tasks/backup.py` | 201 | 临时文件清理路径 |

### 4.3 日志配置链

```
v1/src/logger.py:94-119
    ↓ setup_logging(settings)
    
v1/src/logger.py:122-217
    ↓ build_logging_config(settings)
        - 控制台处理器（始终启用）
        - 文件处理器（log_file 设置时启用）
        - 结构化 JSON 处理器（log_file 设置时启用）
```

### 4.4 Fluentd 部署配置

```
logging/fluentd-config.yml:452-551
    ↓ DaemonSet 定义
        - 镜像: fluent/fluentd-kubernetes-daemonset:v1.16-debian-elasticsearch7-1
        - 资源限制: 512Mi 内存, 200m CPU
        - 挂载: /var/log, /var/lib/docker/containers
        - 健康检查: /metrics 端口 24231
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
logger.py
    ↓ 依赖: src.config.settings.Settings
    
commands/start.py, stop.py, status.py
    ↓ 依赖: src.logger.get_logger
    ↓ 依赖: src.config.settings.Settings
    
tasks/backup.py
    ↓ 依赖: src.config.settings.Settings
    ↓ 依赖: src.logger.get_logger
    ↓ 依赖: src.database.connection.get_database_manager
```

### 5.2 外部依赖

| 组件 | 外部依赖 | 用途 |
|------|----------|------|
| Fluentd | Elasticsearch | 日志存储和索引 |
| Fluentd | S3 (AWS) | 长期日志归档 |
| Fluentd | Prometheus | 指标暴露和监控 |
| LogsBackup | tar 命令 | 创建日志归档 |
| LogsBackup | PostgreSQL | 备份任务元数据存储 |

### 5.3 环境变量

**Fluentd 配置**（`logging/fluentd-config.yml` 第483-503行）：
```yaml
env:
  - name: FLUENT_ELASTICSEARCH_HOST
    value: "elasticsearch.logging.svc.cluster.local"
  - name: FLUENT_ELASTICSEARCH_PORT
    value: "9200"
  - name: ENVIRONMENT
    valueFrom:
      fieldRef:
        fieldPath: metadata.namespace
  - name: CLUSTER_NAME
    value: "wifi-densepose"
  - name: AWS_REGION
    value: "us-west-2"
  - name: S3_BUCKET_NAME
    value: "wifi-densepose-logs"
```

---

## 6. 风险、边界与改进建议

### 6.1 已识别风险

#### 风险 1：缺失的备份保留配置
**问题**：`logs_backup_retention_days` 在 `settings.py` 中未定义

**代码位置**：`v1/src/tasks/backup.py:382`
```python
self.retention_days = settings.logs_backup_retention_days  # 可能 AttributeError
```

**建议修复**：
```python
# 在 settings.py 中添加
logs_backup_retention_days: int = Field(default=30, description="Logs backup retention in days")
```

#### 风险 2：PID 文件与日志目录耦合
**问题**：PID 文件存放在日志目录，如果日志目录被清空或删除，PID 管理失效

**代码位置**：`v1/src/commands/start.py:229`
```python
pid_file = Path(settings.log_directory) / "wifi-densepose-api.pid"
```

**建议**：使用独立的 PID 目录（如 `/var/run/` 或 `./run/`）

#### 风险 3：日志目录权限问题
**问题**：`create_directories()` 使用默认权限，可能在多用户环境出现权限冲突

**代码位置**：`v1/src/config/settings.py:380`
```python
os.makedirs(directory, exist_ok=True)  # 未指定权限模式
```

#### 风险 4：Fluentd 配置硬编码
**问题**：Elasticsearch 和 S3 配置硬编码在 YAML 中，缺乏环境适配性

**代码位置**：`logging/fluentd-config.yml:268-275`

### 6.2 边界情况

| 场景 | 当前行为 | 潜在问题 |
|------|----------|----------|
| 日志目录不可写 | 启动时 `os.makedirs` 可能抛出 PermissionError | 应用启动失败 |
| 磁盘空间不足 | 日志写入失败，RotatingFileHandler 尝试轮转 | 可能丢失日志 |
| PID 文件残留 | 启动时检测并清理 | 竞态条件可能导致误判 |
| 日志备份时目录被修改 | tar 命令可能包含不一致状态 | 备份可能损坏 |

### 6.3 改进建议

#### 建议 1：配置完整性修复
```python
# v1/src/config/settings.py

# 添加缺失的备份保留配置
logs_backup_retention_days: int = Field(default=30, description="Logs backup retention in days")
database_backup_retention_days: int = Field(default=30, description="Database backup retention in days")
config_backup_retention_days: int = Field(default=90, description="Config backup retention in days")
data_export_retention_days: int = Field(default=30, description="Data export retention in days")
```

#### 建议 2：日志目录权限控制
```python
def create_directories(self):
    """Create necessary directories with proper permissions."""
    directories = [
        (self.data_storage_path, 0o755),
        (self.model_storage_path, 0o755),
        (self.temp_storage_path, 0o755),
        (self.log_directory, 0o755),
        (self.backup_directory, 0o700),  # 备份目录更严格
    ]
    
    for directory, mode in directories:
        path = Path(directory)
        path.mkdir(parents=True, exist_ok=True, mode=mode)
```

#### 建议 3：PID 文件分离
```python
# 添加新的配置项
pid_directory: str = Field(default="./run", description="PID file directory")

# 修改 PID 文件路径
pid_file = Path(settings.pid_directory) / "wifi-densepose-api.pid"
```

#### 建议 4：Fluentd 配置模板化
- 使用 ConfigMap 模板或 Helm Charts
- 支持通过环境变量覆盖所有配置
- 添加配置验证脚本

#### 建议 5：日志目录监控
```python
# 在 monitoring.py 中添加磁盘监控
class LogDirectoryMonitoring(MonitoringTask):
    """Monitor log directory health."""
    
    async def collect_metrics(self, session: AsyncSession) -> List[Dict[str, Any]]:
        log_dir = Path(self.settings.log_directory)
        
        # 检查目录可写性
        try:
            test_file = log_dir / ".write_test"
            test_file.touch()
            test_file.unlink()
            writable = True
        except (PermissionError, OSError):
            writable = False
        
        # 获取目录大小
        total_size = sum(f.stat().st_size for f in log_dir.rglob('*') if f.is_file())
        
        return [{
            "name": "log_directory_writable",
            "type": "gauge",
            "value": 1 if writable else 0,
            ...
        }, {
            "name": "log_directory_size_bytes",
            "type": "gauge",
            "value": total_size,
            ...
        }]
```

#### 建议 6：日志轮转策略优化
当前使用 `RotatingFileHandler` 基于文件大小轮转，建议增加：
- 基于时间的轮转（`TimedRotatingFileHandler`）
- 日志压缩归档
- 异步日志写入（避免 I/O 阻塞）

---

## 7. 附录：关键数据结构

### 7.1 日志配置字典结构

```python
# build_logging_config 返回的结构
{
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'console': {...},
        'file': {...},
        'structured': {...}
    },
    'handlers': {
        'console': {...},
        'file': {...},        # 可选
        'structured': {...}   # 可选
    },
    'loggers': {
        '': {...},            # Root logger
        'src': {...},         # Application logger
        'uvicorn': {...},
        'fastapi': {...},
        'sqlalchemy': {...}
    }
}
```

### 7.2 备份任务统计结构

```python
# LogsBackup.get_stats() 返回
{
    "name": "logs_backup",
    "enabled": True,
    "last_run": "2026-04-05T04:00:00",
    "run_count": 10,
    "error_count": 0,
    "backup_directory": "./backups"
}
```

### 7.3 健康检查日志目录状态

```python
# status.py 健康检查
{
    "checks": {
        "log_directory": "healthy" | "unhealthy",
        "backup_directory": "healthy" | "unhealthy"
    },
    "issues": [
        "Log directory not accessible: /path/to/logs"
    ],
    "status": "healthy" | "warning" | "critical" | "unhealthy"
}
```

---

*文档结束*
