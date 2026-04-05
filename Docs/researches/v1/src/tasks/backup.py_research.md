# backup.py 深度研究文档

## 1. 场景与职责

### 1.1 定位
`backup.py` 是 WiFi-DensePose API 的**数据备份任务模块**，负责系统数据的定期备份、归档和保留管理。作为系统运维的核心组件，确保数据安全性和可恢复性。

### 1.2 核心职责
- **数据库备份**：使用 `pg_dump` 执行 PostgreSQL 全量备份
- **配置备份**：备份应用程序配置文件和环境设置
- **数据导出**：将关键业务数据导出为 JSON 格式
- **日志备份**：归档应用程序日志文件
- **备份生命周期管理**：自动清理过期备份文件

### 1.3 业务价值
- 数据灾难恢复能力
- 配置版本追溯
- 合规性审计支持
- 系统迁移辅助

---

## 2. 功能点目的

### 2.1 备份类型对比

| 备份类型 | 类名 | 目的 | 输出格式 | 保留策略 |
|---------|------|------|---------|---------|
| 数据库备份 | `DatabaseBackup` | 完整数据库快照 | `.sql.gz` (pg_dump custom) | `database_backup_retention_days` |
| 配置备份 | `ConfigurationBackup` | 应用配置归档 | `.tar.gz` | `config_backup_retention_days` |
| 数据导出 | `DataExportBackup` | 业务数据导出 | `.json.gz` | `data_export_retention_days` |
| 日志备份 | `LogsBackup` | 日志文件归档 | `.tar.gz` | `logs_backup_retention_days` |

### 2.2 各功能点详细说明

#### 2.2.1 DatabaseBackup (数据库备份)
- **触发条件**：定期执行（默认每天）
- **备份内容**：完整 PostgreSQL 数据库
- **技术方案**：使用 `pg_dump --format=custom --compress=9` 创建压缩备份
- **连接方式**：支持 `database_url` 或独立连接参数
- **安全处理**：通过 `PGPASSWORD` 环境变量传递密码，避免命令行暴露

#### 2.2.2 ConfigurationBackup (配置备份)
- **备份文件清单**：
  - `src/config/settings.py` - 主配置模块
  - `.env` - 环境变量文件
  - `pyproject.toml` - 项目配置
  - `docker-compose.yml` - Docker 编排配置
  - `Dockerfile` - 容器构建配置
- **动态内容**：运行时设置快照（JSON 格式）
- **打包方式**：使用 `tar -czf` 创建压缩归档

#### 2.2.3 DataExportBackup (数据导出)
- **导出数据范围**：
  - `devices` - 所有设备记录
  - `sessions` - 所有会话记录
  - `csi_data_recent` - 最近 7 天的 CSI 数据
  - `pose_detections_recent` - 最近 7 天的姿态检测结果
- **序列化方式**：SQLAlchemy 模型 `to_dict()` 方法或反射列属性
- **压缩格式**：gzip 压缩的 JSON

#### 2.2.4 LogsBackup (日志备份)
- **源目录**：`settings.log_directory` (默认 `./logs`)
- **处理方式**：直接打包整个日志目录
- **边界处理**：目录不存在时返回空结果而非报错

---

## 3. 具体技术实现

### 3.1 类层次结构

```
BackupTask (抽象基类)
├── DatabaseBackup
├── ConfigurationBackup
├── DataExportBackup
└── LogsBackup
```

### 3.2 核心流程

#### 3.2.1 备份任务执行流程

```python
async def run(self, session: AsyncSession) -> Dict[str, Any]:
    start_time = datetime.utcnow()
    try:
        result = await self.execute_backup(session)  # 子类实现
        self.last_run = start_time
        self.run_count += 1
        return {
            "task": self.name,
            "status": "success",
            "start_time": start_time.isoformat(),
            "duration_ms": ...,
            **result
        }
    except Exception as e:
        self.error_count += 1
        return {
            "task": self.name,
            "status": "error",
            "error": str(e),
            ...
        }
```

#### 3.2.2 备份管理器执行流程

```python
async def run_all_tasks(self) -> Dict[str, Any]:
    # 1. 检查是否已在运行
    if self.running:
        return {"status": "already_running"}
    
    # 2. 串行执行所有任务
    async with self.db_manager.get_async_session() as session:
        for task in self.tasks:
            result = await task.run(session)
            results.append(result)
    
    # 3. 汇总统计
    return {
        "status": "completed",
        "total_backup_size_mb": ...,
        "task_results": results,
    }
```

### 3.3 关键数据结构

#### 3.3.1 备份任务统计
```python
{
    "name": str,           # 任务名称
    "enabled": bool,       # 是否启用
    "last_run": str,       # ISO 格式时间戳
    "run_count": int,      # 执行次数
    "error_count": int,    # 错误次数
    "backup_directory": str,
}
```

#### 3.3.2 备份结果
```python
{
    "task": str,
    "status": "success" | "error",
    "start_time": str,
    "duration_ms": float,
    "backup_file": str,      # 文件名
    "backup_path": str,      # 完整路径
    "backup_size_mb": float,
    # 任务特定字段...
}
```

### 3.4 外部命令调用

#### 3.4.1 pg_dump 命令构建
```python
pg_dump_cmd = [
    "pg_dump",
    "--verbose",
    "--no-password",        # 禁用密码提示
    "--format=custom",      # 自定义格式（可压缩）
    "--compress=9",         # 最大压缩级别
    "--file", str(backup_path),
    # 连接参数...
]

# 环境变量设置
env = os.environ.copy()
env["PGPASSWORD"] = self.settings.db_password
```

#### 3.4.2 tar 命令构建
```python
tar_cmd = [
    "tar", "-czf", str(backup_path),
    "-C", str(temp_dir),    # 切换目录
    "."                      # 打包当前目录内容
]
```

### 3.5 备份清理策略

```python
def _cleanup_old_backups(self, pattern: str, retention_days: int):
    if retention_days <= 0:
        return
    
    cutoff_date = datetime.utcnow() - timedelta(days=retention_days)
    
    for backup_file in self.backup_dir.glob(pattern):
        if backup_file.stat().st_mtime < cutoff_date.timestamp():
            backup_file.unlink()
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖关系

```
backup.py
├── src.config.settings.Settings
├── src.database.connection.get_database_manager
├── src.database.models
│   ├── Device
│   ├── Session
│   ├── CSIData
│   ├── PoseDetection
│   ├── SystemMetric
│   └── AuditLog
└── src.logger.get_logger
```

### 4.2 关键代码位置

| 功能 | 行号范围 | 说明 |
|-----|---------|------|
| BackupTask 基类 | 26-117 | 抽象基类定义 |
| DatabaseBackup | 119-181 | 数据库备份实现 |
| ConfigurationBackup | 184-282 | 配置备份实现 |
| DataExportBackup | 284-374 | 数据导出实现 |
| LogsBackup | 377-431 | 日志备份实现 |
| BackupManager | 434-578 | 备份管理器 |
| 全局实例管理 | 581-590 | 单例模式实现 |
| 周期执行入口 | 593-610 | run_periodic_backup |

### 4.3 调用方引用

| 调用方 | 路径 | 用途 |
|-------|------|------|
| CLI 任务命令 | `src/cli.py:316-318` | 手动触发备份 |
| CLI 状态命令 | `src/cli.py:363` | 获取备份状态 |
| 启动命令 | `src/commands/start.py:175-179` | 启动周期备份任务 |

---

## 5. 依赖与外部交互

### 5.1 Python 标准库
- `asyncio` - 异步执行
- `gzip` - 压缩处理
- `json` - 数据序列化
- `shutil` - 文件操作
- `subprocess` - 外部命令执行（通过 `asyncio.create_subprocess_exec`）

### 5.2 第三方依赖
- `sqlalchemy` - 数据库查询（数据导出）
- `psutil` - 系统监控（间接依赖）

### 5.3 外部系统/命令

| 命令 | 用途 | 必需性 |
|-----|------|-------|
| `pg_dump` | PostgreSQL 备份 | 仅数据库备份任务需要 |
| `tar` | 归档打包 | 配置备份、日志备份需要 |

### 5.4 配置依赖

```python
# 来自 Settings
backup_directory: str = "./backups"
backup_interval_seconds: int = 86400  # 24小时
database_backup_retention_days: int  # 需配置
config_backup_retention_days: int    # 需配置
data_export_retention_days: int      # 需配置
logs_backup_retention_days: int      # 需配置

# 数据库连接
database_url: Optional[str]
db_host, db_port, db_name, db_user, db_password

# 日志目录
log_directory: str = "./logs"
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高优先级风险
1. **pg_dump 命令注入风险**
   - 位置：`DatabaseBackup.execute_backup()` 第 142-150 行
   - 风险：如果 `database_url` 包含恶意字符，可能导致命令注入
   - 缓解：当前实现依赖配置安全性，建议增加 URL 验证

2. **备份期间数据库锁定**
   - 风险：`pg_dump` 可能对大型表施加长时间锁
   - 影响：影响在线业务性能
   - 建议：使用 `--lock-wait-timeout` 参数，或采用流复制备份

3. **磁盘空间耗尽**
   - 风险：备份文件持续增长可能导致磁盘满
   - 缓解：保留策略清理，但缺乏磁盘空间检查

#### 6.1.2 中优先级风险
1. **并发执行问题**
   - 当前 `run_all_tasks()` 串行执行，但缺少任务间依赖管理
   - 建议：数据库备份应在数据导出之前完成

2. **错误恢复机制缺失**
   - 单个任务失败不影响其他任务，但缺少重试机制
   - 建议：增加指数退避重试

### 6.2 边界情况

| 场景 | 当前行为 | 建议 |
|-----|---------|------|
| 备份目录不可写 | 抛出异常 | 提前检查并给出清晰错误 |
| pg_dump 不存在 | 抛出异常 | 启动时检查依赖 |
| 备份文件已存在 | 覆盖（基于时间戳命名，概率低） | 增加存在性检查 |
| 保留天数为 0 | 跳过清理 | 文档化此行为 |
| 日志目录不存在 | 返回空结果 | 行为一致，但应记录警告 |

### 6.3 改进建议

#### 6.3.1 功能增强
1. **增量备份支持**
   - 当前仅支持全量备份
   - 建议：基于 WAL 的增量备份，减少存储和备份时间

2. **备份验证机制**
   - 当前缺少备份完整性验证
   - 建议：备份后执行 `pg_restore --list` 验证

3. **远程备份存储**
   - 当前仅支持本地存储
   - 建议：支持 S3、GCS 等对象存储

4. **备份加密**
   - 敏感数据备份缺少加密
   - 建议：支持 GPG 加密备份文件

#### 6.3.2 代码质量
1. **类型注解完善**
   - 部分函数返回类型为 `Dict[str, Any]`，可进一步细化

2. **单元测试覆盖**
   - 当前无专门测试文件
   - 建议：添加 `tests/test_backup.py`

3. **配置验证**
   - 启动时验证 `pg_dump` 可用性
   - 验证备份目录可写性

#### 6.3.3 监控增强
1. **备份指标上报**
   - 当前仅记录日志
   - 建议：将备份状态写入 `SystemMetric` 表

2. **告警机制**
   - 备份失败时主动通知
   - 备份大小异常增长告警

### 6.4 配置建议

```python
# 生产环境推荐配置
backup_interval_seconds = 86400  # 每天一次
database_backup_retention_days = 30
config_backup_retention_days = 90
data_export_retention_days = 7
logs_backup_retention_days = 14
```
