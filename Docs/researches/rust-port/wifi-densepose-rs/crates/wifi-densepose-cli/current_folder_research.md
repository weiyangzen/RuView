# wifi-densepose-cli 研究文档

> 研究范围: `rust-port/wifi-densepose-rs/crates/wifi-densepose-cli`
> 研究日期: 2026-04-05
> 执行器: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位与目标

`wifi-densepose-cli` 是 WiFi-DensePose 系统的**命令行界面入口**，为灾难响应场景提供交互式操作能力。它是整个 Rust 移植版系统的用户-facing 组件，负责：

- 为救援人员提供**直观的 CLI 工具**来操作 Mass Casualty Assessment Tool (MAT)
- 封装底层 `wifi-densepose-mat` crate 的复杂功能
- 提供**模拟模式**用于培训和演示
- 支持数据导出（JSON/CSV）用于后续分析

### 1.2 应用场景

```
┌─────────────────────────────────────────────────────────────────┐
│                      灾难响应场景                                 │
├─────────────────────────────────────────────────────────────────┤
│  地震搜救          →  wifi-densepose mat scan --zone "Building A" │
│  建筑物倒塌        →  wifi-densepose mat scan --disaster-type building-collapse│
│  雪崩救援          →  wifi-densepose mat survivors --triage immediate│
│  状态监控          →  wifi-densepose mat status --watch           │
│  数据导出          →  wifi-densepose mat export --output report.json│
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────────┐
│                    wifi-densepose-cli                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   CLI Args  │  │   Commands  │  │   Output Formatters     │  │
│  │   (clap)    │  │   (mat)     │  │   (table/json/csv)      │  │
│  └──────┬──────┘  └──────┬──────┘  └─────────────────────────┘  │
│         └─────────────────┘                                     │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                  wifi-densepose-mat                             │
│  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌─────────────────┐  │
│  │ Detection │ │Localization│ │ Alerting  │ │   Domain Model  │  │
│  │  Pipeline │ │  Service   │ │ Dispatcher│ │                 │  │
│  └───────────┘ └───────────┘ └───────────┘ └─────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 命令结构

```rust
// main.rs 中定义的顶级命令分发
pub enum Commands {
    /// Mass Casualty Assessment Tool commands
    #[command(subcommand)]
    Mat(mat::MatCommand),

    /// Display version information
    Version,
}
```

### 2.2 MAT 子命令详解

| 命令 | 功能目的 | 关键参数 |
|------|----------|----------|
| `mat scan` | 启动幸存者扫描 | `--zone`, `--disaster-type`, `--sensitivity`, `--continuous`, `--simulate` |
| `mat status` | 查看系统状态 | `--verbose`, `--format`, `--watch` |
| `mat zones` | 管理扫描区域 | `list`, `add`, `remove`, `pause`, `resume` |
| `mat survivors` | 列出检测到的幸存者 | `--triage`, `--zone`, `--sort-by`, `--format` |
| `mat alerts` | 查看和管理警报 | `list`, `ack`, `resolve`, `escalate` |
| `mat export` | 导出数据 | `--output`, `--format`, `--include-history` |

### 2.3 功能设计意图

#### 2.3.1 扫描命令 (`mat scan`)

```rust
// src/mat.rs: ScanArgs
pub struct ScanArgs {
    pub zone: Option<String>,           // 指定扫描区域
    pub disaster_type: DisasterTypeArg, // 灾害类型优化检测
    pub sensitivity: f64,               // 检测灵敏度 (0.0-1.0)
    pub max_depth: f64,                 // 最大扫描深度（米）
    pub continuous: bool,               // 持续监控模式
    pub interval: u64,                  // 扫描间隔（毫秒）
    pub simulate: bool,                 // 模拟模式（演示/测试）
}
```

**设计意图**：
- `--simulate` 模式允许在没有硬件的情况下进行功能演示和培训
- `--disaster-type` 根据灾害类型调整检测算法参数
- `--continuous` 支持长时间监控场景

#### 2.3.2 区域管理 (`mat zones`)

支持两种区域形状：
- **Rectangle**: `min_x,min_y,max_x,max_y`
- **Circle**: `center_x,center_y,radius`

```rust
// ZoneBounds 解析逻辑
fn parse_bounds(zone_type: &ZoneType, bounds: &str) -> Result<ZoneBounds> {
    let parts: Vec<f64> = bounds
        .split(',')
        .map(|s| s.trim().parse::<f64>())
        .collect::<std::result::Result<Vec<_>, _>>()
        .context("Failed to parse bounds values as numbers")?;
    // ...
}
```

#### 2.3.3 幸存者列表 (`mat survivors`)

支持多维度排序：
```rust
pub enum SortOrder {
    Triage,     // 按分诊优先级（最危急优先）
    Time,       // 按检测时间（最新优先）
    Zone,       // 按区域分组
    Confidence, // 按置信度排序
}
```

#### 2.3.4 警报管理 (`mat alerts`)

完整的警报生命周期：
```
Pending → Acknowledged → InProgress → Resolved
   ↓           ↓              ↓
Escalate   Cancelled      Expired
```

---

## 3. 具体技术实现

### 3.1 命令解析架构

使用 `clap` derive 宏实现声明式命令定义：

```rust
// src/lib.rs
#[derive(Parser, Debug)]
#[command(name = "wifi-densepose")]
#[command(author, version, about = "WiFi-based pose estimation and disaster response")]
#[command(propagate_version = true)]
pub struct Cli {
    #[command(subcommand)]
    pub command: Commands,
}
```

### 3.2 命令执行流程

```rust
// src/mat.rs: execute 函数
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

### 3.3 扫描执行流程

```rust
// src/mat.rs: execute_scan (简化逻辑)
async fn execute_scan(args: ScanArgs) -> Result<()> {
    // 1. 显示配置信息
    print_configuration(&args);
    
    if args.simulate {
        // 2a. 模拟模式：显示进度条和模拟检测事件
        simulate_scan_output().await
    } else {
        // 2b. 真实模式：构建 DisasterConfig 并初始化检测管道
        let config = DisasterConfig::builder()
            .disaster_type(args.disaster_type.into())
            .sensitivity(args.sensitivity)
            .max_depth(args.max_depth)
            .continuous_monitoring(args.continuous)
            .scan_interval_ms(args.interval)
            .build();
        
        // 注意：当前实现仅显示配置，实际硬件连接待实现
        println!("[WARN] No hardware detected. Use --simulate for demo mode.");
    }
}
```

### 3.4 模拟扫描实现

```rust
// src/mat.rs: simulate_scan_output
async fn simulate_scan_output() -> Result<()> {
    use indicatif::{ProgressBar, ProgressStyle};
    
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
        if i == 25 { pb.suspend(|| print_detection("SURV-001", ..., TriageStatus::Immediate, ...)); }
        if i == 55 { pb.suspend(|| print_detection("SURV-002", ..., TriageStatus::Delayed, ...)); }
        if i == 80 { pb.suspend(|| print_detection("SURV-003", ..., TriageStatus::Minor, ...)); }
    }
    
    pb.finish_with_message("Scan complete");
}
```

### 3.5 输出格式化

#### 3.5.1 表格输出

使用 `tabled` crate 实现美观的表格：

```rust
// src/mat.rs: SurvivorRow 定义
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

// 使用方式
let table = Table::new(filtered).with(Style::rounded()).to_string();
println!("{}", table);
```

#### 3.5.2 颜色编码

使用 `colored` crate 实现优先级颜色：

```rust
// src/mat.rs: format_triage
fn format_triage(status: &TriageStatus) -> String {
    match status {
        TriageStatus::Immediate => "IMMEDIATE (Red)".red().bold().to_string(),
        TriageStatus::Delayed => "DELAYED (Yellow)".yellow().bold().to_string(),
        TriageStatus::Minor => "MINOR (Green)".green().bold().to_string(),
        TriageStatus::Deceased => "DECEASED (Black)".dimmed().to_string(),
        TriageStatus::Unknown => "UNKNOWN".dimmed().to_string(),
    }
}
```

### 3.6 类型转换层

CLI 定义独立的参数枚举，与内部 domain 类型分离：

```rust
// src/mat.rs: 类型转换示例
#[derive(ValueEnum, Clone, Debug)]
pub enum DisasterTypeArg {
    Earthquake, BuildingCollapse, Avalanche, Flood, MineCollapse, Unknown,
}

impl From<DisasterTypeArg> for DisasterType {
    fn from(val: DisasterTypeArg) -> Self {
        match val {
            DisasterTypeArg::Earthquake => DisasterType::Earthquake,
            // ...
        }
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
wifi-densepose-cli/
├── Cargo.toml              # 包配置
├── src/
│   ├── main.rs             # 程序入口 (31行)
│   ├── lib.rs              # 库根/CLI定义 (51行)
│   └── mat.rs              # MAT命令实现 (1235行)
└── README.md               # 文档
```

### 4.2 关键代码路径

| 功能 | 文件 | 行号范围 | 关键函数/结构 |
|------|------|----------|---------------|
| 程序入口 | `src/main.rs` | 1-31 | `main()`, `tokio::main` |
| CLI定义 | `src/lib.rs` | 32-51 | `Cli`, `Commands` |
| 命令分发 | `src/mat.rs` | 442-451 | `execute()` |
| 扫描命令 | `src/mat.rs` | 454-531 | `execute_scan()` |
| 模拟扫描 | `src/mat.rs` | 534-604 | `simulate_scan_output()` |
| 状态命令 | `src/mat.rs` | 631-719 | `execute_status()` |
| 区域管理 | `src/mat.rs` | 722-833 | `execute_zones()` |
| 区域解析 | `src/mat.rs` | 836-863 | `parse_bounds()` |
| 幸存者列表 | `src/mat.rs` | 866-967 | `execute_survivors()` |
| 警报管理 | `src/mat.rs` | 970-1056 | `execute_alerts()` |
| 数据导出 | `src/mat.rs` | 1059-1152 | `execute_export()` |
| 格式化 | `src/mat.rs` | 1158-1200 | `format_triage()`, `format_priority()` |
| 单元测试 | `src/mat.rs` | 1202-1235 | `mod tests` |

### 4.3 关键数据结构

```rust
// 显示用结构体（位于 mat.rs）
SurvivorRow       // 幸存者表格行
ZoneRow           // 区域表格行
AlertRow          // 警报表格行
SystemStatus      // 系统状态概览

// 命令参数结构体
ScanArgs          // 扫描参数
StatusArgs        // 状态查询参数
ZonesArgs         // 区域管理参数
SurvivorsArgs     // 幸存者列表参数
AlertsArgs        // 警报管理参数
ExportArgs        // 导出参数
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
colored = "2.1"           # 终端颜色
tabled = { version = "0.15", features = ["ansi"] }  # 表格输出
indicatif = "0.17"        # 进度条
console = "0.15"          # 控制台工具

# Async runtime
tokio = { version = "1.35", features = ["full"] }

# Serialization
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
csv = "1.3"               # CSV导出

# Error handling
anyhow = "1.0"            # 错误处理
thiserror = "1.0"

# Time
chrono = { version = "0.4", features = ["serde"] }

# UUID
uuid = { version = "1.6", features = ["v4", "serde"] }

# Logging
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }
```

### 5.2 与 wifi-densepose-mat 的交互

```rust
// 导入的 domain 类型
use wifi_densepose_mat::{
    DisasterConfig, DisasterType, Priority, ScanZone, TriageStatus, ZoneBounds,
    ZoneStatus, domain::alert::AlertStatus,
};

// 使用示例：构建 DisasterConfig
let config = DisasterConfig::builder()
    .disaster_type(args.disaster_type.into())
    .sensitivity(args.sensitivity)
    .max_depth(args.max_depth)
    .continuous_monitoring(args.continuous)
    .scan_interval_ms(args.interval)
    .build();

// 使用示例：创建扫描区域
let zone = ScanZone::with_parameters(&name, zone_bounds, params);
```

### 5.3 依赖关系图

```
wifi-densepose-cli
├── wifi-densepose-mat (核心功能)
│   ├── wifi-densepose-core (核心类型)
│   ├── wifi-densepose-signal (信号处理)
│   └── wifi-densepose-nn (神经网络)
├── clap (CLI框架)
├── tokio (异步运行时)
├── serde/serde_json (序列化)
├── tabled (表格输出)
├── colored (终端颜色)
├── indicatif (进度条)
└── anyhow/thiserror (错误处理)
```

---

## 6. 风险、边界与改进建议

### 6.1 当前限制

#### 6.1.1 硬件集成未完成

```rust
// src/mat.rs: execute_scan
if args.simulate {
    simulate_scan_output().await?;
} else {
    // 仅构建配置，未实际连接硬件
    let config = DisasterConfig::builder()...build();
    println!("[WARN] No hardware detected. Use --simulate for demo mode.");
}
```

**风险**：当前 CLI 仅支持模拟模式，真实硬件集成待实现。

#### 6.1.2 状态查询为静态数据

```rust
// src/mat.rs: execute_status
let status = SystemStatus {
    scanning: false,  // 硬编码
    active_zones: 0,  // 硬编码
    // ...
};
```

**风险**：`status` 命令返回的是模拟数据，未连接真实系统状态。

#### 6.1.3 区域管理为本地操作

```rust
// src/mat.rs: execute_zones - Add 命令
ZonesCommand::Add { name, zone_type, bounds, sensitivity } => {
    let bounds_parsed = parse_bounds(&zone_type, &bounds)?;
    let zone = ScanZone::with_parameters(&name, zone_bounds, params);
    println!("[OK] Zone '{}' created with ID: {}", name, zone.id());
    // 注意：zone 变量在此丢弃，未持久化
}
```

**风险**：创建的区域仅存在于内存中，未持久化到任何存储。

### 6.2 边界情况

| 边界情况 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| 灵敏度 > 1.0 | `DisasterConfigBuilder` 自动 clamp 到 1.0 | 用户输入被静默修改 |
| 扫描间隔 < 100ms | 自动调整为 100ms | 用户配置被覆盖 |
| 无效区域边界格式 | 返回错误并提示正确格式 | 良好 |
| 矩形区域需要4个值 | 检查并返回错误 | 良好 |
| 圆形区域需要3个值 | 检查并返回错误 | 良好 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **实现真实硬件集成**
   ```rust
   // 建议：添加硬件适配器层
   pub struct HardwareManager {
       adapter: Box<dyn HardwareAdapter>,
   }
   
   impl HardwareManager {
       pub async fn connect(&mut self) -> Result<()>;
       pub async fn start_scan(&mut self, config: &DisasterConfig) -> Result<()>;
       pub async fn get_status(&self) -> SystemStatus;
   }
   ```

2. **添加持久化存储**
   ```rust
   // 建议：集成 wifi-densepose-db
   pub struct ZoneRepository {
       db: Arc<dyn DataStore>,
   }
   ```

3. **实现真实状态查询**
   - 连接到正在运行的 MAT 服务
   - 通过 API 或共享状态获取实时数据

#### 6.3.2 中优先级

4. **增强错误处理**
   - 添加更详细的错误上下文
   - 实现错误码系统便于脚本处理

5. **添加配置文件支持**
   ```yaml
   # wifi-densepose.yaml
   mat:
     default_sensitivity: 0.8
     default_disaster_type: earthquake
     output_format: table
   ```

6. **支持批量操作**
   ```bash
   wifi-densepose mat zones import zones.json
   wifi-densepose mat survivors export --format csv survivors.csv
   ```

#### 6.3.3 低优先级

7. **交互式模式**
   ```bash
   wifi-densepose interactive
   > mat scan --zone "Zone A"
   > survivors list
   ```

8. **日志文件输出**
   ```bash
   wifi-densepose mat scan --log-file scan.log --log-level debug
   ```

### 6.4 测试覆盖

当前测试仅覆盖边界解析和类型转换：

```rust
// src/mat.rs: tests 模块 (行 1202-1235)
#[cfg(test)]
mod tests {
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

**建议增加**：
- 集成测试（使用 `assert_cmd` 和 `predicates`）
- 模拟模式输出验证
- 导出文件格式验证

---

## 7. 附录

### 7.1 命令使用示例

```bash
# 启动扫描（模拟模式）
wifi-densepose mat scan --simulate --zone "Building A" --disaster-type earthquake

# 查看状态
wifi-densepose mat status --format table

# 添加扫描区域
wifi-densepose mat zones add --name "Zone A" --zone-type rectangle --bounds "0,0,50,30"

# 列出幸存者
wifi-densepose mat survivors --triage immediate --sort-by confidence

# 导出数据
wifi-densepose mat export --output report.json --format json --include-history
```

### 7.2 相关文件索引

| 文件路径 | 描述 |
|----------|------|
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-cli/src/main.rs` | CLI入口 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-cli/src/lib.rs` | CLI定义 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-cli/src/mat.rs` | MAT命令实现 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/lib.rs` | MAT库核心 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/domain/` | Domain模型 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/detection/pipeline.rs` | 检测管道 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/alerting/dispatcher.rs` | 警报分发 |

---

*文档结束*
