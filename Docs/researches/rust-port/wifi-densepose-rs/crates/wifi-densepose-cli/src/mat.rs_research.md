# mat.rs 研究文档

## 场景与职责

`mat.rs` 是 Mass Casualty Assessment Tool (MAT) 的 CLI 子命令实现，为灾难响应行动提供完整的命令行界面。MAT 是一个基于 WiFi CSI（Channel State Information）的灾难幸存者检测和定位系统，支持地震、建筑倒塌、雪崩、洪水等灾害场景。

**核心职责：**
- 定义所有 MAT 子命令和参数结构
- 实现命令执行逻辑
- 提供丰富的输出格式化（表格、JSON、紧凑格式）
- 支持模拟模式用于演示和测试

## 功能点目的

### 1. 命令结构

| 命令 | 用途 |
|------|------|
| `scan` | 启动幸存者扫描 |
| `status` | 显示系统状态 |
| `zones` | 管理扫描区域 |
| `survivors` | 列出检测到的幸存者 |
| `alerts` | 查看和管理警报 |
| `export` | 导出数据到 JSON/CSV |

### 2. 扫描命令 (Scan)

```rust
pub struct ScanArgs {
    pub zone: Option<String>,           // 指定扫描区域
    pub disaster_type: DisasterTypeArg, // 灾害类型（影响检测算法）
    pub sensitivity: f64,               // 检测灵敏度 0.0-1.0
    pub max_depth: f64,                 // 最大扫描深度（米）
    pub continuous: bool,               // 持续监控模式
    pub interval: u64,                  // 扫描间隔（毫秒）
    pub simulate: bool,                 // 模拟模式（演示用）
}
```

### 3. 区域管理 (Zones)

支持矩形和圆形区域定义：
- **矩形**：`min_x,min_y,max_x,max_y`
- **圆形**：`center_x,center_y,radius`

### 4. 幸存者列表 (Survivors)

支持多种过滤和排序：
- 按分诊状态过滤（Immediate/Delayed/Minor/Deceased）
- 按区域过滤
- 排序方式：分诊优先级、时间、区域、置信度

### 5. 警报管理 (Alerts)

完整的警报生命周期：
- 列出警报
- 确认警报 (`ack`)
- 解决警报 (`resolve`)
- 升级警报 (`escalate`)

### 6. 数据导出 (Export)

支持 JSON 和 CSV 格式，可包含：
- 幸存者数据
- 区域信息
- 警报历史

## 具体技术实现

### 关键流程

#### 扫描流程
```
execute_scan()
├── 显示配置信息
├── 检查 simulate 标志
│   ├── true → simulate_scan_output()
│   │   ├── 创建进度条 (indicatif)
│   │   ├── 模拟检测事件（25%, 55%, 80% 进度点）
│   │   └── 显示扫描结果摘要
│   └── false → 构建 DisasterConfig
│       ├── 初始化检测管道
│       └── 等待硬件连接（当前显示警告）
└── 返回 Ok(())
```

#### 区域解析流程
```
parse_bounds()
├── 按逗号分割输入字符串
├── 根据 ZoneType 验证参数数量
│   ├── Rectangle: 需要 4 个值
│   └── Circle: 需要 3 个值
└── 构建 ZoneBounds 枚举
```

### 数据结构

#### 显示结构（用于表格输出）

```rust
#[derive(Tabled)]
struct SurvivorRow {
    id: String,
    zone: String,
    triage: String,
    status: String,
    confidence: String,
    location: String,
    last_update: String,
}

#[derive(Tabled)]
struct ZoneRow {
    id: String,
    name: String,
    status: String,
    area: String,
    scan_count: u32,
    detections: u32,
    last_scan: String,
}

#[derive(Tabled)]
struct AlertRow {
    id: String,
    priority: String,
    status: String,
    survivor_id: String,
    title: String,
    age: String,
}
```

#### 输出格式枚举

```rust
pub enum OutputFormat {
    Table,   // 美观的表格（默认）
    Json,    // JSON 格式
    Compact, // 紧凑单行
}
```

### 类型转换

#### CLI 类型到域类型转换

```rust
impl From<DisasterTypeArg> for DisasterType {
    fn from(val: DisasterTypeArg) -> Self {
        match val {
            DisasterTypeArg::Earthquake => DisasterType::Earthquake,
            // ...
        }
    }
}

impl From<TriageFilter> for TriageStatus {
    fn from(val: TriageFilter) -> Self {
        match val {
            TriageFilter::Immediate => TriageStatus::Immediate,
            // ...
        }
    }
}
```

### 格式化辅助函数

```rust
fn format_triage(status: &TriageStatus) -> String
fn format_zone_status(status: &ZoneStatus) -> String
fn format_priority(priority: Priority) -> String
fn format_alert_status(status: &AlertStatus) -> String
```

使用 `colored` crate 提供颜色输出：
- Immediate/Critical: 红色
- Delayed/High: 黄色
- Minor/Low: 绿色
- Deceased: 灰色

## 关键代码路径与文件引用

### 命令执行映射

```
mat.rs::execute()
├── MatCommand::Scan → execute_scan()
├── MatCommand::Status → execute_status()
├── MatCommand::Zones → execute_zones()
├── MatCommand::Survivors → execute_survivors()
├── MatCommand::Alerts → execute_alerts()
└── MatCommand::Export → execute_export()
```

### 依赖文件

| 文件 | 用途 |
|------|------|
| `wifi-densepose-mat/src/lib.rs` | `DisasterConfig`, `DisasterType`, `VERSION` |
| `wifi-densepose-mat/src/domain/scan_zone.rs` | `ScanZone`, `ZoneBounds`, `ZoneStatus` |
| `wifi-densepose-mat/src/domain/triage.rs` | `TriageStatus` |
| `wifi-densepose-mat/src/domain/alert.rs` | `AlertStatus`, `Priority` |

## 依赖与外部交互

### 外部 crate 依赖

| Crate | 用途 |
|-------|------|
| `clap` | 命令行参数解析（`Args`, `Subcommand`, `ValueEnum`） |
| `anyhow` | 错误处理 |
| `chrono` | 时间处理 |
| `colored` | 终端颜色输出 |
| `serde` | 序列化 |
| `tabled` | 表格格式化 |
| `indicatif` | 进度条 |
| `csv` | CSV 导出 |
| `tokio` | 异步运行时 |

### 内部依赖

| 模块 | 用途 |
|------|------|
| `wifi_densepose_mat` | 核心 MAT 类型和功能 |

### 导入类型详解

```rust
use wifi_densepose_mat::{
    DisasterConfig, DisasterType, Priority, ScanZone, TriageStatus, ZoneBounds,
    ZoneStatus, domain::alert::AlertStatus,
};
```

| 类型 | 来源 | 用途 |
|------|------|------|
| `DisasterConfig` | `lib.rs` | 扫描配置构建器 |
| `DisasterType` | `domain/disaster_event.rs` | 灾害类型枚举 |
| `Priority` | `domain/alert.rs` | 警报优先级 |
| `ScanZone` | `domain/scan_zone.rs` | 扫描区域实体 |
| `TriageStatus` | `domain/triage.rs` | 分诊状态 |
| `ZoneBounds` | `domain/scan_zone.rs` | 区域边界 |
| `ZoneStatus` | `domain/scan_zone.rs` | 区域状态 |
| `AlertStatus` | `domain/alert.rs` | 警报状态 |

## 风险、边界与改进建议

### 风险

1. **模拟模式硬编码**：`simulate_scan_output()` 中的检测事件是硬编码的，仅用于演示
2. **无真实硬件集成**：非模拟模式下仅显示警告，无实际硬件连接逻辑
3. **演示数据**：`execute_survivors()`, `execute_zones()`, `execute_alerts()` 使用硬编码演示数据
4. **区域解析错误处理**：`parse_bounds()` 错误信息可能不够用户友好

### 边界

1. **当前实现限制**：
   - 扫描命令尚未集成真实的 `DisasterResponse` 扫描循环
   - 状态命令返回硬编码的空状态
   - 区域管理仅解析输入，不持久化

2. **输出格式限制**：
   - CSV 导出仅导出幸存者数据（JSON 导出包含完整数据）
   - 表格格式依赖终端宽度，可能在大数据量时换行

3. **并发限制**：
   - 当前命令是顺序执行的
   - `watch` 模式尚未实现（`StatusArgs::watch` 存在但未被使用）

### 改进建议

#### 高优先级

1. **真实硬件集成**
   ```rust
   // 在 execute_scan 中添加真实硬件检测
   if let Ok(adapter) = HardwareAdapter::detect().await {
       adapter.start_scan(config).await?;
   } else {
       // 当前警告逻辑
   }
   ```

2. **状态持久化**
   ```rust
   // 添加配置和数据持久化
   struct MatState {
       config: DisasterConfig,
       zones: Vec<ScanZone>,
       survivors: Vec<Survivor>,
   }
   impl MatState {
       async fn save(&self, path: &Path) -> Result<()>;
       async fn load(path: &Path) -> Result<Self>;
   }
   ```

3. **watch 模式实现**
   ```rust
   async fn execute_status(args: StatusArgs) -> Result<()> {
       if args.watch {
           loop {
               clear_screen();
               print_status().await?;
               tokio::time::sleep(Duration::from_secs(2)).await;
           }
       }
   }
   ```

#### 中优先级

4. **交互式确认**
   ```rust
   // zones remove 命令添加交互式确认
   if !force {
       print!("Confirm removal of zone '{}'? [y/N] ", zone);
       let mut input = String::new();
       std::io::stdin().read_line(&mut input)?;
       if !input.trim().eq_ignore_ascii_case("y") {
           return Ok(());
       }
   }
   ```

5. **配置文件支持**
   ```rust
   #[derive(Args)]
   struct ScanArgs {
       #[arg(short, long)]
       config: Option<PathBuf>,  // 从文件加载配置
   }
   ```

6. **输出分页**
   ```rust
   // 大数据量时使用 less 或内置分页
   if survivors.len() > 50 {
       pager::Pager::new().setup();
   }
   ```

#### 低优先级

7. **国际化支持**
   - 使用 `fluent` 或类似框架支持多语言输出

8. **Shell 补全生成**
   ```rust
   #[derive(Subcommand)]
   enum Commands {
       /// Generate shell completions
       Completions { shell: Shell },
   }
   ```

9. **日志文件输出**
   ```rust
   // 添加 --log-file 选项
   #[arg(long)]
   log_file: Option<PathBuf>,
   ```

### 代码质量评估

| 方面 | 评分 | 说明 |
|------|------|------|
| 可读性 | ⭐⭐⭐⭐⭐ | 结构清晰，命名规范 |
| 文档 | ⭐⭐⭐⭐⭐ | 完整的模块和类型文档 |
| 测试 | ⭐⭐⭐ | 有单元测试但覆盖有限 |
| 错误处理 | ⭐⭐⭐⭐ | 使用 anyhow，但部分错误信息可优化 |
| 扩展性 | ⭐⭐⭐⭐ | 命令结构易于扩展 |

### 测试覆盖

当前测试仅覆盖：
- `parse_bounds()` 矩形和圆形解析
- 无效边界错误处理
- `DisasterTypeArg` 转换
- `TriageFilter` 转换

**建议添加：**
- 命令执行流程测试（使用 mock）
- 输出格式验证测试
- 区域管理状态测试
