# wifi-densepose-cli Cargo.toml 研究文档

## 1. 场景与职责

### 1.1 定位

`wifi-densepose-cli` 是 WiFi-DensePose 项目的命令行接口 crate，作为用户与整个 WiFi-DensePose 系统交互的主要入口。它位于 workspace 的 `rust-port/wifi-densepose-rs/crates/wifi-densepose-cli/` 目录下。

### 1.2 核心职责

1. **CLI 命令解析与路由**：使用 `clap` 框架解析用户命令，支持多级子命令结构
2. **MAT (Mass Casualty Assessment Tool) 模块交互**：提供灾难响应场景下的幸存者扫描、分类、定位等功能的 CLI 接口
3. **输出格式化**：支持多种输出格式（Table/JSON/Compact），使用颜色增强可读性
4. **模拟模式支持**：在无硬件环境下提供演示/测试功能

### 1.3 使用场景

```
# 扫描幸存者
wifi-densepose mat scan --zone "Building A" --disaster-type earthquake

# 查看系统状态
wifi-densepose mat status

# 列出检测到的幸存者
wifi-densepose mat survivors --sort-by triage

# 管理扫描区域
wifi-densepose mat zones add --name "Zone A" --bounds "0,0,50,30"

# 导出数据
wifi-densepose mat export --output report.json --format json
```

---

## 2. 功能点目的

### 2.1 功能特性 (Features)

| Feature | 默认 | 说明 |
|---------|------|------|
| `mat` | ✅ | 启用 MAT 模块支持（Mass Casualty Assessment Tool） |
| `default` | ✅ | 默认启用 `mat` |

### 2.2 二进制产物

```toml
[[bin]]
name = "wifi-densepose"
path = "src/main.rs"
```

编译后生成 `wifi-densepose` 可执行文件，作为统一的 CLI 入口。

### 2.3 命令结构

```
wifi-densepose
├── mat              # MAT 子命令
│   ├── scan         # 开始扫描幸存者
│   ├── status       # 查看扫描状态
│   ├── zones        # 管理扫描区域
│   ├── survivors    # 列出幸存者
│   ├── alerts       # 查看和管理警报
│   └── export       # 导出数据
└── version          # 显示版本信息
```

---

## 3. 具体技术实现

### 3.1 依赖架构

```
wifi-densepose-cli
├── wifi-densepose-mat (internal)     # MAT 核心库
├── clap 4.4 (CLI framework)          # 命令解析
├── colored 2.1                       # 终端颜色
├── tabled 0.15                       # 表格输出
├── indicatif 0.17                    # 进度条
├── tokio 1.35 (async runtime)        # 异步运行时
├── serde/serde_json/csv              # 序列化
├── anyhow/thiserror                  # 错误处理
├── chrono                            # 时间处理
├── uuid                              # UUID 生成
└── tracing/tracing-subscriber        # 日志追踪
```

### 3.2 关键数据结构

#### 3.2.1 CLI 结构定义 (`src/lib.rs`)

```rust
#[derive(Parser, Debug)]
#[command(name = "wifi-densepose")]
pub struct Cli {
    #[command(subcommand)]
    pub command: Commands,
}

#[derive(Subcommand, Debug)]
pub enum Commands {
    #[command(subcommand)]
    Mat(mat::MatCommand),
    Version,
}
```

#### 3.2.2 MAT 命令枚举 (`src/mat.rs`)

```rust
#[derive(Subcommand, Debug)]
pub enum MatCommand {
    Scan(ScanArgs),
    Status(StatusArgs),
    Zones(ZonesArgs),
    Survivors(SurvivorsArgs),
    Alerts(AlertsArgs),
    Export(ExportArgs),
}
```

#### 3.2.3 扫描参数 (`src/mat.rs`)

```rust
#[derive(Args, Debug)]
pub struct ScanArgs {
    #[arg(short, long)]
    pub zone: Option<String>,
    
    #[arg(short, long, value_enum, default_value = "earthquake")]
    pub disaster_type: DisasterTypeArg,
    
    #[arg(short, long, default_value = "0.8")]
    pub sensitivity: f64,
    
    #[arg(short = 'd', long, default_value = "5.0")]
    pub max_depth: f64,
    
    #[arg(short, long)]
    pub continuous: bool,
    
    #[arg(short, long, default_value = "500")]
    pub interval: u64,
    
    #[arg(long)]
    pub simulate: bool,
}
```

### 3.3 核心流程

#### 3.3.1 主入口流程 (`src/main.rs`)

```rust
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    // 1. 初始化日志
    tracing_subscriber::registry()
        .with(EnvFilter::try_from_default_env().unwrap_or_else(|_| EnvFilter::new("info")))
        .with(tracing_subscriber::fmt::layer().with_target(false))
        .init();

    // 2. 解析命令
    let cli = Cli::parse();

    // 3. 路由到对应处理器
    match cli.command {
        Commands::Mat(mat_cmd) => wifi_densepose_cli::mat::execute(mat_cmd).await?,
        Commands::Version => { /* 显示版本 */ }
    }

    Ok(())
}
```

#### 3.3.2 扫描命令执行流程 (`src/mat.rs`)

```rust
async fn execute_scan(args: ScanArgs) -> Result<()> {
    // 1. 显示配置信息
    println!("[MAT] Starting survivor scan...");
    display_configuration(&args);

    if args.simulate {
        // 2a. 模拟模式：显示进度条和模拟检测事件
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
        
        // 注：当前实现仅显示配置，实际硬件连接待实现
        println!("[WARN] No hardware detected. Use --simulate for demo mode.");
    }
    
    Ok(())
}
```

#### 3.3.3 模拟扫描输出流程

```rust
async fn simulate_scan_output() -> Result<()> {
    // 1. 创建进度条
    let pb = ProgressBar::new(100);
    pb.set_style(/* 自定义样式 */);

    // 2. 模拟扫描进度
    for i in 0..100 {
        pb.set_position(i);
        tokio::time::sleep(Duration::from_millis(50)).await;

        // 3. 在特定进度点模拟检测事件
        if i == 25 { print_detection("SURV-001", ..., TriageStatus::Immediate, ...); }
        if i == 55 { print_detection("SURV-002", ..., TriageStatus::Delayed, ...); }
        if i == 80 { print_detection("SURV-003", ..., TriageStatus::Minor, ...); }
    }

    pb.finish_with_message("Scan complete");
    Ok(())
}
```

### 3.4 类型转换映射

CLI 层与内部库层之间的类型转换：

```rust
// DisasterTypeArg (CLI) -> DisasterType (MAT)
impl From<DisasterTypeArg> for DisasterType {
    fn from(val: DisasterTypeArg) -> Self {
        match val {
            DisasterTypeArg::Earthquake => DisasterType::Earthquake,
            DisasterTypeArg::BuildingCollapse => DisasterType::BuildingCollapse,
            // ...
        }
    }
}

// TriageFilter (CLI) -> TriageStatus (MAT)
impl From<TriageFilter> for TriageStatus {
    fn from(val: TriageFilter) -> Self {
        match val {
            TriageFilter::Immediate => TriageStatus::Immediate,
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
├── Cargo.toml              # 包配置（研究目标）
└── src/
    ├── main.rs             # 程序入口
    ├── lib.rs              # 库根模块，CLI 结构定义
    └── mat.rs              # MAT 子命令实现（~1235 行）
```

### 4.2 关键代码路径

| 功能 | 文件 | 行号范围 | 关键函数/结构 |
|------|------|----------|---------------|
| 程序入口 | `src/main.rs` | 1-31 | `main()`, `tokio::main` |
| CLI 定义 | `src/lib.rs` | 27-51 | `Cli`, `Commands` |
| MAT 命令枚举 | `src/mat.rs` | 24-43 | `MatCommand` |
| 扫描参数 | `src/mat.rs` | 46-75 | `ScanArgs` |
| 扫描执行 | `src/mat.rs` | 454-531 | `execute_scan()` |
| 模拟输出 | `src/mat.rs` | 534-604 | `simulate_scan_output()` |
| 区域管理 | `src/mat.rs` | 722-833 | `execute_zones()` |
| 幸存者列表 | `src/mat.rs` | 866-967 | `execute_survivors()` |
| 警报管理 | `src/mat.rs` | 970-1056 | `execute_alerts()` |
| 数据导出 | `src/mat.rs` | 1059-1152 | `execute_export()` |
| 格式化辅助 | `src/mat.rs` | 1158-1200 | `format_triage()`, `format_priority()` |
| 单元测试 | `src/mat.rs` | 1202-1235 | `mod tests` |

### 4.3 依赖库关键路径

| 依赖 | 用途 | 关键类型 |
|------|------|----------|
| `wifi-densepose-mat` | MAT 核心功能 | `DisasterConfig`, `ScanZone`, `ZoneBounds`, `TriageStatus`, `Priority`, `AlertStatus` |
| `clap` | 命令解析 | `Parser`, `Subcommand`, `Args`, `ValueEnum` |
| `tabled` | 表格输出 | `Table`, `Tabled`, `Style` |
| `indicatif` | 进度条 | `ProgressBar`, `ProgressStyle` |
| `colored` | 终端颜色 | `Colorize` trait |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```toml
[dependencies]
wifi-densepose-mat = { version = "0.3.0", path = "../wifi-densepose-mat" }
```

**依赖分析**：
- `wifi-densepose-mat` 是 CLI 的唯一内部依赖，封装了所有 MAT 业务逻辑
- CLI 层仅负责参数解析、命令路由和输出格式化，业务逻辑完全下沉到 MAT crate

### 5.2 外部依赖详解

| 依赖 | 版本 | 用途 | 关键特性使用 |
|------|------|------|-------------|
| `clap` | 4.4 | CLI 框架 | derive, env, cargo |
| `colored` | 2.1 | 终端颜色输出 | 颜色格式化 |
| `tabled` | 0.15 | 表格输出 | ansi 特性 |
| `indicatif` | 0.17 | 进度条 | 扫描进度显示 |
| `console` | 0.15 | 控制台工具 | 终端检测 |
| `tokio` | 1.35 | 异步运行时 | full 特性 |
| `serde` | 1.0 | 序列化 | derive |
| `serde_json` | 1.0 | JSON 输出 | 格式化输出 |
| `csv` | 1.3 | CSV 导出 | 数据导出 |
| `anyhow` | 1.0 | 错误处理 | 错误传播 |
| `thiserror` | 1.0 | 错误定义 | 未直接使用（为一致性保留） |
| `chrono` | 0.4 | 时间处理 | serde 特性 |
| `uuid` | 1.6 | UUID 生成 | v4, serde |
| `tracing` | 0.1 | 日志追踪 | 结构化日志 |
| `tracing-subscriber` | 0.3 | 日志订阅 | env-filter, json |

### 5.3 Workspace 继承

```toml
[package]
name = "wifi-densepose-cli"
version.workspace = true      # 0.3.0
edition.workspace = true      # 2021
authors.workspace = true
license.workspace = true      # MIT OR Apache-2.0
repository.workspace = true
```

### 5.4 测试依赖

```toml
[dev-dependencies]
assert_cmd = "2.0"      # CLI 测试断言
predicates = "3.0"      # 条件断言
tempfile = "3.9"        # 临时文件
```

---

## 6. 风险、边界与改进建议

### 6.1 当前限制与风险

#### 6.1.1 功能限制

1. **硬件集成未完成**
   - 当前 `execute_scan()` 在非模拟模式下仅显示警告，未实现真实硬件连接
   - 代码位置：`src/mat.rs:524-527`
   ```rust
   println!("{} No hardware detected. Use --simulate for demo mode.",
            "[WARN]".yellow());
   ```

2. **状态命令静态数据**
   - `execute_status()` 返回硬编码的演示数据，未连接实际系统状态
   - 代码位置：`src/mat.rs:631-642`

3. **区域管理无持久化**
   - 区域添加/删除仅打印确认消息，无实际存储或状态管理
   - 代码位置：`src/mat.rs:766-829`

#### 6.1.2 架构风险

1. **直接依赖 MAT crate**
   - CLI 与 `wifi-densepose-mat` 紧耦合，MAT 接口变更直接影响 CLI
   - 建议：考虑引入抽象层或 API 契约版本控制

2. **异步运行时假设**
   - 使用 `tokio::main` 假设整个系统使用 tokio，与其他运行时兼容性待验证

3. **错误处理一致性**
   - 混合使用 `anyhow::Result` 和自定义错误类型，可能导致错误信息格式不一致

### 6.2 边界情况

| 边界情况 | 当前行为 | 风险等级 |
|----------|----------|----------|
| 无硬件连接 | 显示警告，退出 | 低 |
| 无效区域边界格式 | 返回错误，提示正确格式 | 低 |
| 灵敏度 > 1.0 | MAT crate 内部 clamp 到 1.0 | 低 |
| 扫描间隔 < 100ms | MAT crate 内部强制为 100ms | 低 |
| 空幸存者列表 | 显示 "No survivors detected" | 低 |
| 导出路径无效 | 返回 IO 错误 | 中 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **完善硬件检测逻辑**
   ```rust
   // 建议：实现硬件检测和自动回退到模拟模式
   match hardware::detect().await {
       Some(adapter) => run_real_scan(adapter, config).await?,
       None if args.simulate => run_simulation().await?,
       None => {
           eprintln!("No hardware detected. Use --simulate for demo mode.");
           std::process::exit(1);
       }
   }
   ```

2. **添加配置文件支持**
   - 支持从配置文件读取默认参数，减少命令行重复输入
   - 可使用 `wifi-densepose-config` crate（workspace 中已存在）

3. **增强状态命令**
   - 连接到实际的 `DisasterResponse` 实例或守护进程
   - 支持实时状态更新（watch 模式已实现但使用静态数据）

#### 6.3.2 中期改进

1. **引入 gRPC/HTTP API 客户端**
   - CLI 作为 API 客户端，与后端服务通信
   - 支持远程操作和分布式部署

2. **添加交互式 TUI 模式**
   - 使用 `ratatui` 或类似库提供实时仪表板
   - 适合持续监控场景

3. **完善测试覆盖**
   - 当前测试仅覆盖边界解析和类型转换
   - 建议添加集成测试，使用 `assert_cmd` 测试完整命令流程

#### 6.3.3 长期改进

1. **插件化架构**
   - 支持动态加载检测算法插件
   - 允许第三方扩展 CLI 功能

2. **多语言支持**
   - 提取字符串资源，支持国际化
   - 关键：医疗/救援术语的准确翻译

3. **审计日志**
   - 记录所有操作（扫描、警报确认、导出）到审计日志
   - 满足灾难响应场景的合规要求

### 6.4 依赖更新建议

| 依赖 | 当前 | 最新 | 建议 |
|------|------|------|------|
| `clap` | 4.4 | 4.5+ | 考虑升级以获取新特性 |
| `tokio` | 1.35 | 1.37+ | 跟踪最新稳定版 |
| `tabled` | 0.15 | 0.16+ | 检查破坏性变更后升级 |

---

## 7. 附录

### 7.1 完整 Cargo.toml

```toml
[package]
name = "wifi-densepose-cli"
version.workspace = true
edition.workspace = true
description = "CLI for WiFi-DensePose"
authors.workspace = true
license.workspace = true
repository.workspace = true
documentation = "https://docs.rs/wifi-densepose-cli"
keywords = ["wifi", "cli", "densepose", "disaster", "detection"]
categories = ["command-line-utilities", "science"]
readme = "README.md"

[[bin]]
name = "wifi-densepose"
path = "src/main.rs"

[features]
default = ["mat"]
mat = []

[dependencies]
# Internal crates
wifi-densepose-mat = { version = "0.3.0", path = "../wifi-densepose-mat" }

# CLI framework
clap = { version = "4.4", features = ["derive", "env", "cargo"] }

# Output formatting
colored = "2.1"
tabled = { version = "0.15", features = ["ansi"] }
indicatif = "0.17"
console = "0.15"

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

[dev-dependencies]
assert_cmd = "2.0"
predicates = "3.0"
tempfile = "3.9"
```

### 7.2 相关文档索引

- MAT 核心库：`rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/lib.rs`
- Workspace 配置：`rust-port/wifi-densepose-rs/Cargo.toml`
- 扫描区域领域模型：`rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/domain/scan_zone.rs`
- 分类状态领域模型：`rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/domain/triage.rs`
- 警报领域模型：`rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/domain/alert.rs`
- 检测管道：`rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/detection/pipeline.rs`
