# wifi-densepose-cli/src/lib.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位

`wifi-densepose-cli` crate 是 WiFi-DensePose 系统的**命令行界面入口**，提供终端用户与系统交互的接口。该 crate 的核心职责包括：

- **CLI 命令解析**：使用 `clap` 框架解析用户输入的命令和参数
- **MAT 模块封装**：封装 `wifi-densepose-mat` crate 的灾害救援功能
- **用户交互输出**：提供表格、JSON、紧凑格式等多种输出形式
- **模拟演示模式**：支持无硬件环境下的功能演示

### 1.2 应用场景

1. **灾害现场救援**：地震、建筑倒塌、雪崩等场景下的幸存者检测
2. **扫描区域管理**：定义矩形/圆形扫描区域，控制扫描状态
3. **幸存者分类**：基于 START 协议的分诊（Immediate/Delayed/Minor/Deceased）
4. **告警生命周期**：告警生成、确认、升级、解决的全流程管理
5. **数据导出**：扫描结果导出为 JSON/CSV 格式供外部系统使用

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    wifi-densepose-cli                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   lib.rs     │  │   mat.rs     │  │   main.rs    │      │
│  │  CLI 定义    │  │ MAT 命令实现  │  │  程序入口     │      │
│  └──────┬───────┘  └──────┬───────┘  └──────────────┘      │
│         │                 │                                 │
│         └─────────────────┘                                 │
│                   │                                         │
│                   ▼                                         │
│         wifi-densepose-mat (灾害检测引擎)                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 顶层命令结构

| 命令 | 目的 | 对应功能 |
|------|------|----------|
| `mat` | 大规模伤亡评估工具 | 幸存者扫描、分诊、告警管理 |
| `version` | 版本信息展示 | 显示 CLI 和 MAT 模块版本 |

### 2.2 MAT 子命令详细说明

#### 2.2.1 `scan` - 幸存者扫描

**目的**：启动 WiFi CSI 信号扫描以检测废墟下的幸存者

**核心参数**：
- `--zone`: 指定扫描区域（默认扫描所有激活区域）
- `--disaster-type`: 灾害类型（earthquake/building-collapse/avalanche/flood/mine-collapse）
- `--sensitivity`: 检测灵敏度 0.0-1.0（默认 0.8）
- `--max-depth`: 最大扫描深度米数（默认 5.0m）
- `--continuous`: 持续监控模式
- `--interval`: 连续模式扫描间隔毫秒（默认 500ms）
- `--simulate`: 模拟模式（无硬件演示）

**灾害类型优化逻辑**：
不同灾害类型对应不同的废墟特征配置文件（`DebrisProfile`），影响信号穿透算法：
- `Earthquake`: 重型混凝土，空隙率 0.2
- `BuildingCollapse`: 混合材料，空隙率 0.25
- `Avalanche`: 雪，空隙率 0.4
- `Flood`: 饱和混合材料，空隙率 0.3

#### 2.2.2 `status` - 系统状态查看

**目的**：显示当前扫描系统运行状态

**输出维度**：
- 扫描状态（激活/非激活）
- 区域统计（激活数/总数）
- 幸存者统计（总数/危急数）
- 待处理告警数
- 系统运行时间

**输出格式**：
- `table`: 彩色表格（默认）
- `json`: JSON 格式供程序解析
- `compact`: 单行紧凑格式

#### 2.2.3 `zones` - 扫描区域管理

**目的**：管理地理扫描区域的 CRUD 操作

**子命令**：
- `list [--active]`: 列出所有区域（可选仅显示激活区域）
- `add --name <name> --bounds <bounds> [--sensitivity <sens>]`: 添加新区域
- `remove <zone> [--force]`: 移除区域
- `pause <zone>`: 暂停区域扫描
- `resume <zone>`: 恢复区域扫描

**区域边界格式**：
- 矩形：`min_x,min_y,max_x,max_y`
- 圆形：`center_x,center_y,radius`

#### 2.2.4 `survivors` - 幸存者列表

**目的**：列出检测到的幸存者及其分诊状态

**过滤与排序**：
- `--triage`: 按分诊状态过滤（immediate/delayed/minor/deceased/unknown）
- `--zone`: 按区域过滤
- `--sort-by`: 排序方式（triage/time/zone/confidence）
- `--active`: 仅显示活跃幸存者
- `--limit`: 限制返回数量

#### 2.2.5 `alerts` - 告警管理

**目的**：查看和管理系统生成的救援告警

**子命令**：
- `list`: 列出所有告警
- `ack <alert_id> --by <team>`: 确认告警
- `resolve <alert_id> --resolution <type> [--notes <notes>]`: 解决告警
- `escalate <alert_id>`: 升级告警优先级

**告警状态流转**：
```
Pending → Acknowledged → InProgress → Resolved
   ↓           ↓              ↓
Cancelled   (expired)    (superseded)
```

#### 2.2.6 `export` - 数据导出

**目的**：将扫描数据导出为外部系统可用格式

**导出内容**：
- 幸存者信息（ID、区域、分诊状态、置信度、位置、时间戳）
- 区域信息（ID、名称、状态、面积、扫描次数）
- 告警信息（ID、优先级、状态、关联幸存者、创建时间）

**格式支持**：
- JSON: 完整结构化数据
- CSV: 仅幸存者数据表格

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CLI 结构定义（lib.rs）

```rust
/// WiFi-DensePose Command Line Interface
#[derive(Parser, Debug)]
#[command(name = "wifi-densepose")]
#[command(author, version, about = "WiFi-based pose estimation and disaster response")]
#[command(propagate_version = true)]
pub struct Cli {
    #[command(subcommand)]
    pub command: Commands,
}

/// Top-level commands
#[derive(Subcommand, Debug)]
pub enum Commands {
    #[command(subcommand)]
    Mat(mat::MatCommand),
    Version,
}
```

**设计要点**：
- 使用 `clap` derive 宏自动生成命令解析
- `propagate_version = true` 确保版本标志传递到子命令
- 模块化设计：MAT 命令独立在 `mat` 模块中实现

#### 3.1.2 MAT 命令枚举（mat.rs）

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

#### 3.1.3 显示数据结构

**SurvivorRow**: 幸存者表格行
```rust
#[derive(Tabled, Serialize, Deserialize)]
struct SurvivorRow {
    id: String,
    zone: String,
    triage: String,
    status: String,
    confidence: String,
    location: String,
    last_update: String,
}
```

**ZoneRow**: 区域表格行
```rust
#[derive(Tabled, Serialize, Deserialize)]
struct ZoneRow {
    id: String,
    name: String,
    status: String,
    area: String,
    scan_count: u32,
    detections: u32,
    last_scan: String,
}
```

**AlertRow**: 告警表格行
```rust
#[derive(Tabled, Serialize, Deserialize)]
struct AlertRow {
    id: String,
    priority: String,
    status: String,
    survivor_id: String,
    title: String,
    age: String,
}
```

### 3.2 关键流程实现

#### 3.2.1 扫描命令执行流程

```rust
async fn execute_scan(args: ScanArgs) -> Result<()> {
    // 1. 显示配置信息
    println!("Configuration:");
    println!("  Disaster Type: {:?}", args.disaster_type);
    println!("  Sensitivity: {:.1}", args.sensitivity);
    // ...

    // 2. 分支处理：模拟模式 vs 真实硬件模式
    if args.simulate {
        simulate_scan_output().await?;
    } else {
        // 构建 DisasterConfig
        let config = DisasterConfig::builder()
            .disaster_type(args.disaster_type.into())
            .sensitivity(args.sensitivity)
            .max_depth(args.max_depth)
            .continuous_monitoring(args.continuous)
            .scan_interval_ms(args.interval)
            .build();
        
        // 初始化检测管道（当前实现仅输出提示，未连接真实硬件）
        println!("[INFO] Initializing detection pipeline...");
        println!("[WARN] No hardware detected. Use --simulate for demo mode.");
    }
    Ok(())
}
```

**模拟扫描流程**（`simulate_scan_output`）：
1. 创建进度条（`indicatif::ProgressBar`）
2. 每 50ms 更新进度，模拟 100 步扫描过程
3. 在特定进度点（25%, 55%, 80%）"检测"到幸存者
4. 使用 `print_detection` 输出彩色检测信息
5. 完成时输出统计汇总

#### 3.2.2 区域边界解析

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

#### 3.2.3 分诊状态格式化

```rust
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

### 3.3 类型转换层

CLI 模块定义了与内部域模型分离的参数类型，通过 `From` trait 实现转换：

```rust
// CLI 参数类型 -> 内部域类型
impl From<DisasterTypeArg> for DisasterType { ... }
impl From<TriageFilter> for TriageStatus { ... }
```

**设计意图**：
- 隔离 CLI 界面与内部实现的变化
- 支持 clap 特定的派生宏（`ValueEnum`）
- 允许 CLI 类型与内部类型不完全对应

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-cli/
├── Cargo.toml              # 包配置
├── README.md               # 文档
└── src/
    ├── lib.rs              # CLI 定义和模块导出
    ├── main.rs             # 程序入口
    └── mat.rs              # MAT 命令实现
```

### 4.2 关键代码路径

#### 4.2.1 命令解析路径

```
main.rs:main()
  └─> Cli::parse()                          [clap 解析命令行]
      └─> match cli.command
          ├─> Commands::Mat(mat_cmd)
          │   └─> mat::execute(mat_cmd).await
          │       └─> match command
          │           ├─> MatCommand::Scan(args)    -> execute_scan(args).await
          │           ├─> MatCommand::Status(args)  -> execute_status(args).await
          │           ├─> MatCommand::Zones(args)   -> execute_zones(args).await
          │           ├─> MatCommand::Survivors(args) -> execute_survivors(args).await
          │           ├─> MatCommand::Alerts(args)  -> execute_alerts(args).await
          │           └─> MatCommand::Export(args)  -> execute_export(args).await
          └─> Commands::Version
              └─> println!("wifi-densepose {}", env!("CARGO_PKG_VERSION"))
```

#### 4.2.2 扫描执行路径

```
mat.rs:execute_scan(args)
  ├─> 打印配置信息
  ├─> if args.simulate
  │   └─> simulate_scan_output().await
  │       ├─> ProgressBar::new(100)
  │       ├─> for i in 0..100
  │       │   ├─> pb.set_position(i)
  │       │   ├─> tokio::time::sleep(Duration::from_millis(50)).await
  │       │   └─> 在特定进度点调用 print_detection()
  │       └─> pb.finish_with_message("Scan complete")
  └─> else
      ├─> DisasterConfig::builder()...build()
      └─> 打印硬件未连接提示
```

#### 4.2.3 区域管理路径

```
mat.rs:execute_zones(args)
  └─> match args.command
      ├─> ZonesCommand::List { active }
      │   └─> 创建演示 ZoneRow 数据 -> Table::new() 输出
      ├─> ZonesCommand::Add { name, zone_type, bounds, sensitivity }
      │   ├─> parse_bounds(&zone_type, &bounds)
      │   │   └─> ZoneBounds::rectangle() / ZoneBounds::circle()
      │   └─> ScanZone::new() / ScanZone::with_parameters()
      ├─> ZonesCommand::Remove { zone, force }
      ├─> ZonesCommand::Pause { zone }
      └─> ZonesCommand::Resume { zone }
```

### 4.3 核心代码行号引用

| 功能 | 文件 | 行号范围 |
|------|------|----------|
| CLI 结构定义 | lib.rs | 32-51 |
| 模块导出 | lib.rs | 29 |
| MAT 命令枚举 | mat.rs | 24-43 |
| 扫描参数定义 | mat.rs | 46-75 |
| 扫描执行 | mat.rs | 454-531 |
| 模拟扫描 | mat.rs | 534-604 |
| 状态查看 | mat.rs | 631-719 |
| 区域管理 | mat.rs | 722-833 |
| 边界解析 | mat.rs | 836-863 |
| 幸存者列表 | mat.rs | 866-967 |
| 告警管理 | mat.rs | 970-1056 |
| 数据导出 | mat.rs | 1059-1152 |
| 格式化辅助函数 | mat.rs | 1158-1200 |
| 单元测试 | mat.rs | 1202-1235 |

---

## 5. 依赖与外部交互

### 5.1 直接依赖（Cargo.toml）

```toml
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
```

### 5.2 内部 crate 交互

#### 5.2.1 wifi-densepose-mat 依赖

| 导入类型 | 来源模块 | 用途 |
|----------|----------|------|
| `DisasterConfig` | `wifi_densepose_mat` | 扫描配置构建 |
| `DisasterType` | `wifi_densepose_mat` | 灾害类型枚举 |
| `Priority` | `wifi_densepose_mat` | 告警优先级 |
| `ScanZone` | `wifi_densepose_mat` | 扫描区域管理 |
| `TriageStatus` | `wifi_densepose_mat` | 分诊状态 |
| `ZoneBounds` | `wifi_densepose_mat` | 区域边界定义 |
| `ZoneStatus` | `wifi_densepose_mat` | 区域状态枚举 |
| `AlertStatus` | `wifi_densepose_mat::domain::alert` | 告警状态 |
| `VERSION` | `wifi_densepose_mat` | MAT 模块版本 |

#### 5.2.2 依赖关系图

```
wifi-densepose-cli
├── wifi-densepose-mat (核心灾害检测)
│   ├── wifi-densepose-core
│   ├── wifi-densepose-signal
│   └── wifi-densepose-nn
├── clap (CLI 解析)
├── tokio (异步运行时)
├── serde/serde_json (序列化)
├── chrono (时间处理)
├── colored/tabled/indicatif (终端输出)
└── anyhow/thiserror (错误处理)
```

### 5.3 外部接口

#### 5.3.1 命令行接口

```bash
# 主命令
wifi-densepose <COMMAND>

# MAT 子命令
wifi-densepose mat scan [OPTIONS]
wifi-densepose mat status [OPTIONS]
wifi-densepose mat zones <COMMAND>
wifi-densepose mat survivors [OPTIONS]
wifi-densepose mat alerts [OPTIONS] [COMMAND]
wifi-densepose mat export [OPTIONS]

# 版本
wifi-densepose version
```

#### 5.3.2 输出接口

**表格输出**（默认）：使用 `tabled` 生成美观的 ASCII 表格
**JSON 输出**：使用 `serde_json` 生成结构化数据
**紧凑输出**：单行键值对格式，适合脚本处理

---

## 6. 风险、边界与改进建议

### 6.1 当前限制与风险

#### 6.1.1 硬件集成未完全实现

**现状**：`execute_scan` 在非模拟模式下仅打印提示信息，未实际连接硬件

```rust
// mat.rs:505-528
if args.simulate {
    simulate_scan_output().await?;
} else {
    let config = DisasterConfig::builder()...build();
    println!("[INFO] Initializing detection pipeline...");
    println!("[WARN] No hardware detected. Use --simulate for demo mode.");
}
```

**风险**：
- 无法在实际灾害场景中使用
- 用户可能误以为系统已就绪

**建议**：
- 实现与 `wifi-densepose-hardware` crate 的集成
- 添加硬件检测和自动连接逻辑
- 提供更清晰的硬件状态反馈

#### 6.1.2 数据持久化缺失

**现状**：所有数据（区域、幸存者、告警）均为内存中的演示数据

**风险**：
- 系统重启后数据丢失
- 无法支持长时间运行的救援任务

**建议**：
- 集成 `wifi-densepose-db` 实现数据持久化
- 添加配置/状态文件存储
- 支持会话恢复功能

#### 6.1.3 错误处理粒度不足

**现状**：大量使用 `anyhow::Result`，缺乏结构化错误类型

**示例**：
```rust
async fn execute_scan(args: ScanArgs) -> Result<()> { ... }
```

**建议**：
- 定义 CLI 特定的错误枚举
- 提供用户友好的错误消息
- 添加错误代码便于故障排查

#### 6.1.4 测试覆盖有限

**现状**：仅 `mat.rs` 包含单元测试（1202-1235 行），覆盖边界解析和类型转换

**测试缺口**：
- 无集成测试
- 无命令行参数解析测试
- 无输出格式验证测试

### 6.2 架构边界

#### 6.2.1 与 MAT 模块的边界

| 边界 | CLI 职责 | MAT 职责 |
|------|----------|----------|
| 命令解析 | ✅ 参数验证、默认值 | ❌ 不参与 |
| 配置构建 | ✅ 构建 DisasterConfig | ❌ 接收配置对象 |
| 业务逻辑 | ❌ 仅调用 | ✅ 检测算法、分诊计算 |
| 输出格式化 | ✅ 表格/JSON/紧凑 | ❌ 返回原始数据 |
| 数据存储 | ❌ 当前内存演示 | ✅ 未来应提供持久化接口 |

#### 6.2.2 当前为演示/开发阶段

从代码注释可见当前实现状态：
```rust
// mat.rs:632
// In a real implementation, this would connect to a running daemon

// mat.rs:729
// Demo data
```

### 6.3 改进建议

#### 6.3.1 短期改进（保持向后兼容）

1. **添加配置文件支持**
   ```rust
   // 支持从文件加载默认配置
   wifi-densepose --config /etc/wifi-densepose.toml mat scan
   ```

2. **增强模拟模式**
   - 支持自定义模拟场景文件
   - 添加噪声和异常模拟
   - 支持回放真实 CSI 数据文件

3. **改进输出格式**
   - 添加 YAML 输出支持
   - 支持自定义表格列
   - 添加颜色主题配置

4. **添加日志级别控制**
   ```rust
   // 当前仅支持 RUST_LOG 环境变量
   // 建议添加 -v/--verbose 标志
   wifi-densepose -vvv mat scan
   ```

#### 6.3.2 中期改进（需要架构调整）

1. **实现守护进程模式**
   ```rust
   wifi-densepose daemon start
   wifi-densepose mat scan  # 通过 IPC 与守护进程通信
   ```

2. **添加实时 WebSocket 输出**
   - 与 `wifi-densepose-api` 集成
   - 支持实时告警推送

3. **多语言支持**
   - 提取字符串到资源文件
   - 支持 i18n/l10n

#### 6.3.3 长期改进（战略方向）

1. **插件系统**
   - 支持自定义输出处理器
   - 允许第三方扩展命令

2. **分布式协调**
   - 多设备扫描协调
   - 区域分配和结果合并

3. **AI 辅助决策**
   - 集成 LLM 解释检测结果
   - 提供救援建议

### 6.4 安全考虑

#### 6.4.1 当前风险

- 导出文件路径未验证（可能导致路径遍历）
- 无输入长度限制
- 敏感数据（幸存者位置）以明文输出

#### 6.4.2 建议措施

1. 验证所有文件路径输入
2. 添加敏感数据脱敏选项
3. 支持导出加密
4. 添加审计日志

---

## 7. 总结

`wifi-densepose-cli` 是一个设计良好的命令行界面 crate，为 WiFi-DensePose 系统提供了用户友好的操作接口。当前实现处于**演示/开发阶段**，具备完整的命令结构和输出格式化能力，但尚未连接真实的硬件检测功能。

**核心优势**：
- 清晰的命令层次结构
- 丰富的输出格式支持
- 良好的错误提示和彩色输出
- 完整的模拟演示模式

**主要缺口**：
- 硬件集成待完成
- 数据持久化缺失
- 测试覆盖不足

**生产就绪路径**：
1. 集成硬件适配器
2. 实现数据持久化
3. 增强测试覆盖
4. 添加配置管理
5. 安全加固
