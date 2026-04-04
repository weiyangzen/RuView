# info.rs 深度研究文档

## 1. 场景与职责

`info.rs` 是 rUv Neural CLI 的**系统信息展示命令模块**，负责显示软件版本、可用功能、支持的导出格式和系统平台信息。该模块作为用户了解系统能力和环境兼容性的入口点，在调试、文档编写和系统验证场景中发挥重要作用。

### 核心职责
- 显示 CLI 工具版本信息
- 列出所有 crate 及其版本
- 展示可用的功能特性列表
- 列出支持的导出格式
- 显示标准处理流程（pipeline）
- 报告目标平台信息

### 在系统中的位置
```
用户 → ruv-neural info → 系统能力报告
  ↓
[版本/功能/平台信息]
```

### 使用场景
1. **安装验证**：确认安装成功和版本正确
2. **功能确认**：检查所需功能是否可用
3. **问题报告**：提供环境信息用于故障排查
4. **文档参考**：快速查看支持的功能列表

## 2. 功能点目的

### 2.1 版本信息展示
- **CLI 版本**：从 `CARGO_PKG_VERSION` 环境变量读取
- **二进制名称**：显示 "ruv-neural"
- **用途**：版本追踪和兼容性确认

### 2.2 Crate 版本列表
显示工作空间中所有相关 crate 的版本：
- ruv-neural-core
- ruv-neural-sensor
- ruv-neural-signal
- ruv-neural-graph
- ruv-neural-mincut
- ruv-neural-embed
- ruv-neural-memory
- ruv-neural-decoder
- ruv-neural-viz
- ruv-neural-cli

**实现特点**：所有 crate 使用相同版本号（工作空间统一版本管理）

### 2.3 功能特性列表
展示 16 项核心功能及其状态：

| 功能类别 | 具体功能 | 技术细节 |
|----------|----------|----------|
| 传感器 | Sensor simulation | 模拟神经传感器数据生成 |
| 信号处理 | Signal processing | 基础信号处理管道 |
| 滤波 | Bandpass filtering | Butterworth IIR, SOS 形式 |
| 伪影去除 | Artifact rejection | 眼动、肌肉、心电伪影 |
| 连接度量 | PLV connectivity | 相位锁定值 |
| 连接度量 | Coherence metrics | 相干性和虚部相干 |
| 图分割 | Stoer-Wagner mincut | 全局最小割 O(V³) |
| 图分割 | Normalized cut | Shi-Malik 谱二分 |
| 图分割 | Multi-way cut | 递归归一化割 |
| 嵌入 | Spectral embedding | 拉普拉斯特征向量编码 |
| 嵌入 | Topology embedding | 手工拓扑特征 |
| 嵌入 | Node2Vec embedding | 随机游走共现 |
| 解码 | Threshold decoder | 基于规则的认知状态 |
| 解码 | KNN decoder | K 近邻分类器 |
| 可视化 | Force-directed layout | Fruchterman-Reingold |
| 可视化 | Anatomical layout | MNI 坐标基础布局 |

### 2.4 导出格式列表
展示 5 种支持的导出格式：
- D3.js JSON
- Graphviz DOT
- GEXF (Graph Exchange XML Format)
- CSV edge list
- RVF (RuVector File)

### 2.5 标准处理流程
展示默认的数据处理管道：
```
simulate → filter → PLV graph → mincut → embed → decode
```

### 2.6 平台信息
显示编译目标平台信息：
- **OS**：操作系统（linux, windows, macos 等）
- **Arch**：架构（x86_64, aarch64 等）
- **Family**：操作系统家族（unix, windows 等）

## 3. 具体技术实现

### 3.1 主入口函数

```rust
pub fn run() {
    let version = env!("CARGO_PKG_VERSION");
    
    // 打印标题和版本
    println!("=== rUv Neural — System Information ===");
    println!();
    println!("  Version:     {version}");
    println!("  Binary:      ruv-neural");
    
    // 打印 crate 版本
    println!();
    println!("  Crate Versions:");
    println!("    ruv-neural-core     {version}");
    // ... 其他 crate
    
    // 打印功能列表
    println!();
    println!("  Features:");
    println!("    Sensor simulation       [available]");
    // ... 其他功能
    
    // 打印导出格式
    println!();
    println!("  Export Formats:");
    println!("    D3.js JSON              [available]");
    // ... 其他格式
    
    // 打印处理流程
    println!();
    println!("  Pipeline:");
    println!("    simulate -> filter -> PLV graph -> mincut -> embed -> decode");
    
    // 打印平台信息
    println!();
    println!("  Platform:");
    println!("    OS:           {}", std::env::consts::OS);
    println!("    Arch:         {}", std::env::consts::ARCH);
    println!("    Family:       {}", std::env::consts::FAMILY);
}
```

### 3.2 编译时版本获取

```rust
let version = env!("CARGO_PKG_VERSION");
```

**说明**：
- `env!` 是编译时宏，从环境变量读取值
- `CARGO_PKG_VERSION` 由 Cargo 在编译时设置
- 确保版本信息与 `Cargo.toml` 同步

### 3.3 平台常量

使用 `std::env::consts` 模块获取平台信息：

| 常量 | 类型 | 示例值 |
|------|------|--------|
| `OS` | `&str` | "linux", "windows", "macos" |
| `ARCH` | `&str` | "x86_64", "aarch64" |
| `FAMILY` | `&str" | "unix", "windows" |

## 4. 关键代码路径与文件引用

### 4.1 代码结构

```rust
// 纯展示函数，无外部依赖（除标准库）
pub fn run() { ... }

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn info_runs_without_panic() {
        run();  // 简单测试：确保不 panic
    }
}
```

### 4.2 调用链

```
main.rs (CLI 解析)
  └── Commands::Info
        └── commands::info::run()
              └── println!()  [标准库宏]
```

### 4.3 测试覆盖

**测试函数**：
- `info_runs_without_panic`：验证函数正常执行不 panic

**测试特点**：
- 简单 smoke test
- 验证输出到 stdout 不会导致错误

## 5. 依赖与外部交互

### 5.1 依赖分析

| 依赖 | 类型 | 用途 |
|------|------|------|
| `std::env::consts` | 标准库 | 平台信息 |
| `env!` 宏 | 编译时 | 版本信息 |
| `println!` | 标准库 | 输出 |

### 5.2 无外部 Crate 依赖

`info.rs` 是一个**纯标准库模块**，不依赖任何外部 crate：
- 不依赖 `ruv_neural_core`
- 不依赖 `serde`
- 不依赖 `clap`

这使得该模块极其轻量且稳定。

### 5.3 版本同步机制

版本信息通过 Cargo 工作空间统一管理：

```toml
# Cargo.toml (workspace root)
[workspace.package]
version = "0.1.0"

# 各 crate 的 Cargo.toml
[package]
version.workspace = true
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **硬编码功能列表**
   - **风险**：功能列表是硬编码的字符串，可能与实际代码不同步
   - **影响**：用户可能看到已移除或尚未实现的功能标记为 "[available]"
   - **缓解**：需要人工维护，在功能变更时同步更新

2. **版本假设**
   - **风险**：假设所有 crate 使用相同版本
   - **影响**：如果某个 crate 单独升级，显示信息会误导
   - **当前状态**：工作空间统一管理，风险较低

3. **平台信息限制**
   - **风险**：`std::env::consts` 提供的信息较基础
   - **缺失**：CPU 特性、内存信息、GPU 信息等

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 任何环境 | 正常输出，无失败条件 |
| 非 UTF-8 终端 | 可能显示乱码（Unicode 字符） |
| 管道输出 | 正常输出到管道，格式保持不变 |

### 6.3 改进建议

1. **动态功能检测**
   ```rust
   // 建议：通过编译特性动态显示
   #[cfg(feature = "cuda")]
   println!("    CUDA acceleration       [available]");
   
   #[cfg(not(feature = "cuda"))]
   println!("    CUDA acceleration       [unavailable]");
   ```

2. **详细模式**
   ```rust
   pub fn run(detailed: bool) {
       // 基础信息...
       if detailed {
           println!("  Build Info:");
           println!("    Target:      {}", env!("TARGET"));
           println!("    Profile:     {}", env!("PROFILE"));
           println!("    Rustc:       {}", env!("RUSTC_VERSION"));
       }
   }
   ```

3. **JSON 输出模式**
   ```rust
   // 支持机器可读输出
   if json_output {
       let info = serde_json::json!({
           "version": version,
           "crates": { "ruv-neural-core": version, ... },
           "features": ["sensor-simulation", ...],
           "platform": { "os": std::env::consts::OS, ... }
       });
       println!("{}", serde_json::to_string_pretty(&info)?);
   }
   ```

4. **功能可用性验证**
   ```rust
   // 运行时检查某些功能是否真正可用
   fn check_feature_availability() -> HashMap<&str, bool> {
       let mut map = HashMap::new();
       map.insert("sensor-simulation", check_sensor_sim());
       map.insert("signal-processing", check_signal_proc());
       // ...
       map
   }
   ```

5. **添加依赖树信息**
   ```rust
   // 显示关键依赖的版本
   println!("  Key Dependencies:");
   println!("    serde:        {}", serde::VERSION);
   println!("    tokio:        {}", tokio::VERSION);
   ```

### 6.4 维护建议

1. **版本发布检查清单**
   - [ ] 更新 `info.rs` 中的功能列表（如有新增/移除功能）
   - [ ] 验证 crate 版本号一致性
   - [ ] 测试在不同平台上的输出格式

2. **自动化测试**
   ```rust
   #[test]
   fn info_output_contains_version() {
       use std::sync::Mutex;
       lazy_static::lazy_static! {
           static ref OUTPUT: Mutex<String> = Mutex::new(String::new());
       }
       
       // 捕获 stdout 并验证包含版本号
       // ...
   }
   ```

### 6.5 国际化考虑

当前所有输出为英文，如需支持多语言：
- 引入 `rust-i18n` 或类似 crate
- 将字符串提取到翻译文件
- 根据系统区域设置选择语言
