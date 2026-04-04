# WiFi-DensePose CLI 深度研究文档

**研究目标**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-cli/src`  
**研究范围**: CLI 源码、依赖关系、MAT 模块集成  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`wifi-densepose-cli` 是 WiFi-DensePose 系统的**命令行接口层**，提供面向救援现场操作员的终端交互能力。该 crate 位于整个 Rust 端口架构的**最外层**，直接面向终端用户。

```
┌─────────────────────────────────────────────────────────────────┐
│                      系统架构层次                                │
├─────────────────────────────────────────────────────────────────┤
│  Layer 4: CLI / UI                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  wifi-densepose-cli  ← 当前研究目标                      │   │
│  │  - 命令解析 (clap)                                       │   │
│  │  - 交互式输出 (colored/tabled/indicatif)                 │   │
│  │  - 模拟模式支持                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│  Layer 3: Domain Logic (MAT)                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  wifi-densepose-mat                                      │   │
│  │  - 灾难事件管理                                          │   │
│  │  - 扫描区域 (Zone) 管理                                  │   │
│  │  - 幸存者检测与分类                                      │   │
│  │  - 警报系统                                              │   │
│  └─────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│  Layer 2: Core Services                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  wifi-densepose-core / wifi-densepose-signal            │   │
│  │  - CSI 信号处理                                          │   │
│  │  - 检测管道                                              │   │
│  │  - 定位算法                                              │   │
│  └─────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│  Layer 1: Hardware / NN                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  wifi-densepose-hardware / wifi-densepose-nn            │   │
│  │  - 硬件适配器                                            │   │
│  │  - 神经网络推理                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 核心职责

| 职责域 | 描述 |
|--------|------|
| **命令解析** | 使用 `clap` 框架解析用户输入，支持子命令、参数、选项 |
| **交互输出** | 提供彩色表格、进度条、格式化状态输出 |
| **模拟模式** | 在无硬件环境下提供演示/测试功能 |
| **数据导出** | 支持 JSON/CSV 格式的扫描数据导出 |
| **区域管理** | 扫描区域的增删改查操作 |
| **幸存者查询** | 按分类、区域筛选幸存者列表 |
| **警报管理** | 警报的确认、解决、升级操作 |

### 1.3 使用场景

1. **灾难现场部署**: 救援队员通过 CLI 快速建立扫描区域
2. **实时监测**: 连续扫描模式监测幸存者生命体征变化
3. **数据导出**: 将扫描结果导出供后续分析
4. **模拟演练**: 训练场景下的无硬件演示

---

## 2. 功能点目的

### 2.1 顶层命令结构

```rust
// lib.rs
pub enum Commands {
    #[command(subcommand)]
    Mat(mat::MatCommand),    // MAT 子命令组
    Version,                  // 版本信息
}
```

### 2.2 MAT 子命令详解

| 命令 | 目的 | 典型使用场景 |
|------|------|-------------|
| `mat scan` | 启动幸存者扫描 | 在指定区域开始扫描 |
| `mat status` | 查看系统状态 | 检查扫描进度和检测统计 |
| `mat zones` | 管理扫描区域 | 添加/删除/暂停扫描区域 |
| `mat survivors` | 列出幸存者 | 查看检测到的幸存者及分类 |
| `mat alerts` | 管理警报 | 确认、解决、升级警报 |
| `mat export` | 导出数据 | 将扫描结果导出为 JSON/CSV |

### 2.3 扫描命令参数设计

```rust
// mat.rs - ScanArgs
pub struct ScanArgs {
    pub zone: Option<String>,           // 指定区域（可选，默认全部）
    pub disaster_type: DisasterTypeArg, // 灾难类型（影响检测算法）
    pub sensitivity: f64,               // 检测灵敏度 0.0-1.0
    pub max_depth: f64,                 // 最大扫描深度（米）
    pub continuous: bool,               // 连续监测模式
    pub interval: u64,                  // 扫描间隔（毫秒）
    pub simulate: bool,                 // 模拟模式
}
```

**设计意图**:
- `disaster_type`: 不同灾难类型（地震/雪崩/洪水等）有不同的瓦砾特征，影响信号穿透模型
- `sensitivity`: 平衡检测精度与误报率
- `max_depth`: 限制扫描深度以优化性能
- `simulate`: 允许在无硬件环境下进行功能演示和集成测试

### 2.4 区域管理命令

```rust
pub enum ZonesCommand {
    List { active: bool },              // 列出区域
    Add { name, zone_type, bounds, sensitivity }, // 添加区域
    Remove { zone, force },             // 删除区域
    Pause { zone },                     // 暂停扫描
    Resume { zone },                    // 恢复扫描
}
```

支持两种区域几何形状:
- **Rectangle**: `min_x,min_y,max_x,max_y`
- **Circle**: `center_x,center_y,radius`

### 2.5 幸存者查询功能

```rust
pub struct SurvivorsArgs {
    pub triage: Option<TriageFilter>,   // 按分类筛选
    pub zone: Option<String>,           // 按区域筛选
    pub sort_by: SortOrder,             // 排序方式
    pub format: OutputFormat,           // 输出格式
    pub active: bool,                   // 仅活跃幸存者
    pub limit: Option<usize>,           // 结果限制
}
```

排序选项:
- `Triage`: 按 START 分类优先级（紧急优先）
- `Time`: 按检测时间（最新优先）
- `Zone`: 按区域分组
- `Confidence`: 按置信度排序

### 2.6 警报生命周期管理

```rust
pub enum AlertsCommand {
    List,                               // 列出警报
    Ack { alert_id, by },              // 确认警报
    Resolve { alert_id, resolution, notes }, // 解决警报
    Escalate { alert_id },              // 升级警报
}
```

警报状态流转:
```
Pending → Acknowledged → InProgress → Resolved
   ↓           ↓            ↓
Cancelled   Escalated   Escalated
```

---

## 3. 具体技术实现

### 3.1 项目结构

```
wifi-densepose-cli/src/
├── main.rs          # 程序入口，日志初始化，命令分发
├── lib.rs           # 库入口，CLI 结构定义，命令枚举
└── mat.rs           # MAT 子命令实现（1236 行，核心逻辑）
```

### 3.2 入口点实现 (main.rs)

```rust
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    // 1. 初始化 tracing 日志系统
    tracing_subscriber::registry()
        .with(EnvFilter::try_from_default_env()
            .unwrap_or_else(|_| EnvFilter::new("info")))
        .with(tracing_subscriber::fmt::layer().with_target(false))
        .init();

    // 2. 解析命令行参数
    let cli = Cli::parse();

    // 3. 命令分发
    match cli.command {
        Commands::Mat(mat_cmd) => {
            wifi_densepose_cli::mat::execute(mat_cmd).await?;
        }
        Commands::Version => {
            println!("wifi-densepose {}", env!("CARGO_PKG_VERSION"));
            println!("MAT module version: {}", wifi_densepose_mat::VERSION);
        }
    }

    Ok(())
}
```

**关键技术点**:
- 使用 `tokio::main` 宏启用异步运行时
- `tracing_subscriber` 提供结构化日志，支持 `RUST_LOG` 环境变量控制级别
- `anyhow::Result` 简化错误处理

### 3.3 CLI 结构定义 (lib.rs)

```rust
#[derive(Parser, Debug)]
#[command(name = "wifi-densepose")]
#[command(author, version, about = "WiFi-based pose estimation and disaster response")]
#[command(propagate_version = true)]  // 版本信息传递到子命令
pub struct Cli {
    #[command(subcommand)]
    pub command: Commands,
}
```

### 3.4 MAT 命令执行流程 (mat.rs)

#### 3.4.1 命令分发器

```rust
pub async fn execute(command: MatCommand) -> Result<()> {
    match command {
        MatCommand::Scan(args) => execute_scan(args).await,
        MatCommand::Status(args) => execute_status(args).await,
        MatCommand::Zones(args) => execute_zones(args).await,
        MatCommand::Survivors(args) => execute_survivors(args).await,
        MatCommand::Alerts(args) => execute_alerts(args).await,
        MatCommand::Export(args) => execute_export(args).await,
    }
}
```

#### 3.4.2 扫描执行流程

```rust
async fn execute_scan(args: ScanArgs) -> Result<()> {
    // 1. 显示配置信息
    print_configuration(&args);

    if args.simulate {
        // 2a. 模拟模式：使用演示数据
        simulate_scan_output().await?;
    } else {
        // 2b. 真实模式：构建配置并初始化检测管道
        let config = DisasterConfig::builder()
            .disaster_type(args.disaster_type.into())
            .sensitivity(args.sensitivity)
            .max_depth(args.max_depth)
            .continuous_monitoring(args.continuous)
            .scan_interval_ms(args.interval)
            .build();

        // 注：当前实现仅显示配置，实际硬件集成待实现
        println!("[WARN] No hardware detected. Use --simulate for demo mode.");
    }
    Ok(())
}
```

#### 3.4.3 模拟扫描实现

使用 `indicatif` 进度条库创建视觉反馈:

```rust
async fn simulate_scan_output() -> Result<()> {
    let pb = ProgressBar::new(100);
    pb.set_style(
        ProgressStyle::default_bar()
            .template("{spinner:.green} [{elapsed_precise}] [{bar:40.cyan/blue}] {pos}/{len} ({eta})")?
            .progress_chars("#>-"),
    );

    for i in 0..100 {
        pb.set_position(i);
        tokio::time::sleep(Duration::from_millis(50)).await;

        // 在特定进度点模拟检测事件
        if i == 25 {
            pb.suspend(|| print_detection("SURV-001", ..., TriageStatus::Immediate, 0.92, ...));
        }
        // ... 更多检测事件
    }

    pb.finish_with_message("Scan complete");
}
```

### 3.5 数据结构定义

#### 3.5.1 显示用结构体

```rust
// 幸存者表格行
#[derive(Tabled, Serialize, Deserialize)]
struct SurvivorRow {
    #[tabled(rename = "ID")]
    id: String,
    #[tabled(rename = "Zone")]
    zone: String,
    #[tabled(rename = "Triage")]
    triage: String,
    #[tabled(rename = "Status")]
    status: String,
    #[tabled(rename = "Confidence")]
    confidence: String,
    #[tabled(rename = "Location")]
    location: String,
    #[tabled(rename = "Last Update")]
    last_update: String,
}

// 系统状态
#[derive(Serialize, Deserialize)]
struct SystemStatus {
    scanning: bool,
    active_zones: usize,
    total_zones: usize,
    survivors_detected: usize,
    critical_survivors: usize,
    pending_alerts: usize,
    disaster_type: String,
    uptime: String,
}
```

#### 3.5.2 CLI 到 Domain 的类型转换

```rust
// 灾难类型转换
impl From<DisasterTypeArg> for DisasterType {
    fn from(val: DisasterTypeArg) -> Self {
        match val {
            DisasterTypeArg::Earthquake => DisasterType::Earthquake,
            DisasterTypeArg::BuildingCollapse => DisasterType::BuildingCollapse,
            // ... 其他变体
        }
    }
}

// 分类筛选转换
impl From<TriageFilter> for TriageStatus {
    fn from(val: TriageFilter) -> Self {
        match val {
            TriageFilter::Immediate => TriageStatus::Immediate,
            // ... 其他变体
        }
    }
}
```

### 3.6 区域边界解析

```rust
fn parse_bounds(zone_type: &ZoneType, bounds: &str) -> Result<ZoneBounds> {
    let parts: Vec<f64> = bounds
        .split(',')
        .map(|s| s.trim().parse::<f64>())
        .collect::<std::result::Result<Vec<_>, _>>()
        .context("Failed to parse bounds values as numbers")?;

    match zone_type {
        ZoneType::Rectangle => {
            if parts.len() != 4 {
                anyhow::bail!("Rectangle requires 4 values: min_x,min_y,max_x,max_y");
            }
            Ok(ZoneBounds::rectangle(parts[0], parts[1], parts[2], parts[3]))
        }
        ZoneType::Circle => {
            if parts.len() != 3 {
                anyhow::bail!("Circle requires 3 values: center_x,center_y,radius");
            }
            Ok(ZoneBounds::circle(parts[0], parts[1], parts[2]))
        }
    }
}
```

### 3.7 格式化辅助函数

```rust
// 分类状态彩色格式化
fn format_triage(status: &TriageStatus) -> String {
    match status {
        TriageStatus::Immediate => "IMMEDIATE (Red)".red().bold().to_string(),
        TriageStatus::Delayed => "DELAYED (Yellow)".yellow().bold().to_string(),
        TriageStatus::Minor => "MINOR (Green)".green().bold().to_string(),
        TriageStatus::Deceased => "DECEASED (Black)".dimmed().to_string(),
        TriageStatus::Unknown => "UNKNOWN".dimmed().to_string(),
    }
}

// 警报优先级格式化
fn format_priority(priority: Priority) -> String {
    match priority {
        Priority::Critical => "CRITICAL".red().bold().to_string(),
        Priority::High => "HIGH".bright_red().to_string(),
        Priority::Medium => "MEDIUM".yellow().to_string(),
        Priority::Low => "LOW".blue().to_string(),
    }
}
```

### 3.8 数据导出实现

```rust
async fn execute_export(args: ExportArgs) -> Result<()> {
    // 构建导出数据结构
    let data = ExportData {
        exported_at: Utc::now(),
        survivors: vec![...],
        zones: vec![...],
        alerts: vec![...],
    };

    match args.format {
        ExportFormat::Json => {
            let json = serde_json::to_string_pretty(&data)?;
            std::fs::write(&args.output, json)?;
        }
        ExportFormat::Csv => {
            let mut wtr = csv::Writer::from_path(&args.output)?;
            for survivor in &data.survivors {
                wtr.serialize(survivor)?;
            }
            wtr.flush()?;
        }
    }
    Ok(())
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 代码文件清单

| 文件 | 行数 | 职责 |
|------|------|------|
| `main.rs` | 31 | 程序入口，日志初始化 |
| `lib.rs` | 51 | CLI 结构定义，命令枚举 |
| `mat.rs` | 1236 | MAT 子命令完整实现 |

### 4.2 关键代码路径

```
扫描命令执行路径:
main.rs:11 main()
  → main.rs:18 Cli::parse()
  → main.rs:21-22 mat::execute(mat_cmd).await
    → mat.rs:442 execute(command)
      → mat.rs:444 execute_scan(args).await
        → mat.rs:454-604 扫描逻辑
          → mat.rs:495-528 真实模式配置
          → mat.rs:534-604 模拟模式

区域管理路径:
mat.rs:722 execute_zones()
  → mat.rs:724-830 子命令匹配
    → mat.rs:724-765 ZonesCommand::List
    → mat.rs:766-799 ZonesCommand::Add
      → mat.rs:836-863 parse_bounds() 边界解析

幸存者查询路径:
mat.rs:866 execute_survivors()
  → mat.rs:898-913 筛选逻辑
  → mat.rs:915-964 格式化输出
```

### 4.3 测试代码位置

```rust
// mat.rs 底部内联测试
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_parse_rectangle_bounds() { ... }

    #[test]
    fn test_parse_circle_bounds() { ... }

    #[test]
    fn test_parse_invalid_bounds() { ... }

    #[test]
    fn test_disaster_type_conversion() { ... }

    #[test]
    fn test_triage_filter_conversion() { ... }
}
```

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖分析

```toml
[dependencies]
# Internal crates
wifi-densepose-mat = { version = "0.3.0", path = "../wifi-densepose-mat" }

# CLI framework
clap = { version = "4.4", features = ["derive", "env", "cargo"] }

# Output formatting
colored = "2.1"           # 终端彩色输出
tabled = { version = "0.15", features = ["ansi"] }  # 表格渲染
indicatif = "0.17"        # 进度条
console = "0.15"          # 控制台工具

# Async runtime
tokio = { version = "1.35", features = ["full"] }

# Serialization
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
csv = "1.3"

# Error handling
anyhow = "1.0"
thiserror = "1.0"

# Time
chrono = { version = "0.4", features = ["serde"] }

# UUID
uuid = { version = "1.6", features = ["v4", "serde"] }

# Logging
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }
```

### 5.2 外部 crate 交互图

```
┌─────────────────────────────────────────────────────────────────┐
│                    wifi-densepose-cli                           │
├─────────────────────────────────────────────────────────────────┤
│  CLI Framework                                                  │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐                         │
│  │  clap   │  │ colored │  │ tabled  │                         │
│  │ (解析)   │  │ (着色)   │  │ (表格)   │                         │
│  └────┬────┘  └────┬────┘  └────┬────┘                         │
│       └─────────────┴─────────────┘                             │
│                     ↓                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   indicatif (进度条)                     │   │
│  └─────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│  Runtime & Utils                                                │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐            │
│  │  tokio  │  │ chrono  │  │  uuid   │  │ tracing │            │
│  │ (异步)   │  │ (时间)   │  │ (ID)    │  │ (日志)   │            │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘            │
├─────────────────────────────────────────────────────────────────┤
│  Data                                                           │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐                         │
│  │  serde  │  │serde_json│  │   csv   │                         │
│  │ (序列化) │  │ (JSON)   │  │ (CSV)   │                         │
│  └─────────┘  └─────────┘  └─────────┘                         │
├─────────────────────────────────────────────────────────────────┤
│  Error Handling                                                 │
│  ┌─────────┐  ┌─────────┐                                      │
│  │ anyhow  │  │thiserror│                                      │
│  │ (便捷)   │  │ (定义)   │                                      │
│  └─────────┘  └─────────┘                                      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│              wifi-densepose-mat (Domain Layer)                  │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐            │
│  │ DisasterConfig │  │ ScanZone │  │ TriageStatus │  │ Alert   │            │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘            │
└─────────────────────────────────────────────────────────────────┘
```

### 5.3 从 wifi-densepose-mat 导入的类型

```rust
// mat.rs:18-21
use wifi_densepose_mat::{
    DisasterConfig, DisasterType, Priority, ScanZone, TriageStatus, ZoneBounds,
    ZoneStatus, domain::alert::AlertStatus,
};
```

**核心依赖类型**:

| 类型 | 来源文件 | 用途 |
|------|----------|------|
| `DisasterConfig` | `mat/lib.rs:203` | 扫描配置构建 |
| `DisasterType` | `mat/domain/disaster_event.rs:43` | 灾难类型枚举 |
| `Priority` | `mat/domain/alert.rs:38` | 警报优先级 |
| `ScanZone` | `mat/domain/scan_zone.rs:267` | 扫描区域实体 |
| `TriageStatus` | `mat/domain/triage.rs:9` | START 分类状态 |
| `ZoneBounds` | `mat/domain/scan_zone.rs:36` | 区域边界几何 |
| `ZoneStatus` | `mat/domain/scan_zone.rs:165` | 区域状态枚举 |
| `AlertStatus` | `mat/domain/alert.rs:166` | 警报状态枚举 |

### 5.4 版本信息获取

```rust
// main.rs:24-26
Commands::Version => {
    println!("wifi-densepose {}", env!("CARGO_PKG_VERSION"));
    println!("MAT module version: {}", wifi_densepose_mat::VERSION);
}
```

`wifi_densepose_mat::VERSION` 定义于:
```rust
// wifi-densepose-mat/src/lib.rs:153
pub const VERSION: &str = env!("CARGO_PKG_VERSION");  // "0.3.0"
```

---

## 6. 风险、边界与改进建议

### 6.1 当前限制与风险

#### 6.1.1 硬件集成未完全实现

**现状**: `execute_scan` 在非模拟模式下仅显示警告，未实际连接硬件

```rust
// mat.rs:524-527
println!(
    "{} No hardware detected. Use --simulate for demo mode.",
    "[WARN]".yellow()
);
```

**风险**: 
- 无法在实际救援场景中使用
- 硬件适配器接口未定义

**建议**:
```rust
// 建议实现硬件检测和连接逻辑
async fn initialize_hardware(config: &DisasterConfig) -> Result<HardwareAdapter> {
    let adapter = HardwareAdapter::detect().await
        .context("No WiFi sensing hardware detected")?;
    adapter.initialize(config).await?;
    Ok(adapter)
}
```

#### 6.1.2 模拟数据硬编码

**现状**: 幸存者、区域、警报数据均为硬编码的演示数据

```rust
// mat.rs:868-896 硬编码幸存者数据
let survivors = vec![
    SurvivorRow {
        id: "SURV-001".to_string(),
        zone: "Zone A".to_string(),
        // ... 固定数据
    },
    // ...
];
```

**风险**:
- 无法反映真实扫描结果
- 数据与 MAT 核心状态不同步

**建议**:
- 实现与 `DisasterResponse` 状态机的连接
- 通过 API 或共享状态获取实时数据

#### 6.1.3 缺乏持久化

**现状**: 所有配置和数据仅在内存中，程序退出后丢失

**建议**:
```rust
// 添加配置和数据持久化
pub struct CliState {
    config_path: PathBuf,
    data_store: Arc<dyn DataStore>,
}

impl CliState {
    async fn save_zones(&self, zones: &[ScanZone]) -> Result<()> {
        // 序列化到本地文件或数据库
    }
}
```

#### 6.1.4 错误处理不够精细

**现状**: 大量使用 `anyhow` 的通用错误，缺乏用户友好的错误提示

**建议**:
```rust
#[derive(thiserror::Error, Debug)]
pub enum CliError {
    #[error("Zone '{0}' not found. Use 'zones list' to see available zones.")]
    ZoneNotFound(String),
    
    #[error("Invalid bounds format: {0}. Expected 'min_x,min_y,max_x,max_y' for rectangle.")]
    InvalidBoundsFormat(String),
    
    #[error("Hardware not connected. Use --simulate for demo mode.")]
    HardwareNotConnected,
}
```

### 6.2 性能边界

| 边界条件 | 当前状态 | 潜在问题 |
|----------|----------|----------|
| 最大区域数 | 无限制 | 大量区域时列表渲染缓慢 |
| 幸存者数量 | 硬编码 3 个 | 真实场景可能有数百幸存者 |
| 扫描频率 | 最小 100ms 间隔 | 高频扫描可能耗尽系统资源 |
| 数据导出 | 全量加载到内存 | 大数据集可能导致 OOM |

### 6.3 安全考虑

#### 6.3.1 路径遍历风险

```rust
// mat.rs:1134 文件写入
std::fs::write(&args.output, json)?;
```

**风险**: 用户可能通过 `--output` 参数写入系统敏感路径

**建议**:
```rust
use std::path::Path;

fn validate_output_path(path: &Path) -> Result<()> {
    let canonical = path.canonicalize()
        .context("Invalid output path")?;
    let cwd = std::env::current_dir()?.canonicalize()?;
    
    if !canonical.starts_with(&cwd) {
        anyhow::bail!("Output path must be within current directory");
    }
    Ok(())
}
```

#### 6.3.2 日志敏感信息泄露

**风险**:  survivor ID 和位置信息可能出现在日志中

**建议**: 对敏感字段实现 `Debug` 和 `Display` 的自定义脱敏版本

### 6.4 改进建议

#### 6.4.1 短期改进（1-2 周）

1. **实现配置持久化**
   - 使用 `dirs` crate 获取系统配置目录
   - 支持 TOML/JSON 格式存储区域配置

2. **增强错误信息**
   - 为每个子命令定义专用错误类型
   - 添加建议性修复提示

3. **添加交互式确认**
   ```rust
   // 危险操作添加确认提示
   ZonesCommand::Remove { zone, force } => {
       if !force {
           print!("Remove zone '{}' permanently? [y/N] ", zone);
           // 读取用户确认
       }
   }
   ```

#### 6.4.2 中期改进（1-2 月）

1. **实时数据连接**
   - 实现与 `DisasterResponse` 状态机的 WebSocket/API 连接
   - `watch` 模式下的实时状态更新

2. **批处理支持**
   ```rust
   // 支持从文件批量导入区域
   wifi-densepose mat zones import --file zones.toml
   
   // 支持批量导出
   wifi-densepose mat export --format json --since "2024-01-01"
   ```

3. **配置验证**
   ```rust
   // 添加配置验证子命令
   wifi-densepose config validate
   wifi-densepose config doctor
   ```

#### 6.4.3 长期改进（3-6 月）

1. **插件系统**
   - 支持自定义输出格式插件
   - 支持硬件适配器热插拔

2. **分布式 CLI**
   - 支持远程连接到部署在边缘设备上的 MAT 服务
   - 多节点集群管理

3. **TUI 模式**
   ```rust
   // 使用 ratatui 实现终端用户界面
   wifi-densepose tui
   ```

### 6.5 测试覆盖建议

当前测试仅覆盖边界解析和类型转换，建议增加:

```rust
#[cfg(test)]
mod integration_tests {
    use super::*;
    use assert_cmd::Command;
    use predicates::prelude::*;
    use tempfile::TempDir;

    #[tokio::test]
    async fn test_scan_simulate_mode() {
        let mut cmd = Command::cargo_bin("wifi-densepose").unwrap();
        cmd.arg("mat")
            .arg("scan")
            .arg("--simulate")
            .assert()
            .success()
            .stdout(predicate::str::contains("Scan complete"));
    }

    #[test]
    fn test_export_json() {
        let temp = TempDir::new().unwrap();
        let output = temp.path().join("export.json");
        
        let mut cmd = Command::cargo_bin("wifi-densepose").unwrap();
        cmd.arg("mat")
            .arg("export")
            .arg("--output")
            .arg(&output)
            .arg("--format")
            .arg("json")
            .assert()
            .success();
        
        assert!(output.exists());
    }
}
```

---

## 7. 总结

`wifi-densepose-cli` 是一个设计良好的命令行接口，提供了完整的 MAT（大规模伤亡评估工具）交互能力。其主要特点包括:

**优势**:
- 清晰的命令层次结构
- 丰富的输出格式化（彩色表格、进度条）
- 完整的模拟模式支持
- 与 Domain 层的类型安全集成

**待完善**:
- 硬件集成实现
- 真实数据连接
- 配置和数据持久化
- 更完善的错误处理

该模块作为用户与复杂 WiFi 感知系统的桥梁，其易用性和可靠性对于救援现场的实际应用至关重要。

---

**文档结束**
