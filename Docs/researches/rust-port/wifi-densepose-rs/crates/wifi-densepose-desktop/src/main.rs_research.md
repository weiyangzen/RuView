# main.rs 研究文档

## 场景与职责

`main.rs` 是 `wifi-densepose-desktop` 应用程序的可执行文件入口点。其职责极其单一：

1. **Windows 子系统配置**：在非调试 Windows 构建中隐藏控制台窗口
2. **库函数委托**：将实际应用逻辑委托给 `lib.rs` 中定义的 `run()` 函数

这是 Rust 二进制项目的标准模式，将可执行入口与库逻辑分离，便于测试和代码复用。

## 功能点目的

### 1. Windows 子系统属性
```rust
#![cfg_attr(
    all(not(debug_assertions), target_os = "windows"),
    windows_subsystem = "windows"
)]
```

该属性在发布模式（非调试构建）且目标平台为 Windows 时生效：
- **效果**：禁用控制台窗口，仅显示 GUI 窗口
- **目的**：桌面应用不需要命令行窗口，提升用户体验
- **条件**：仅在 `not(debug_assertions)` 时生效，保留调试构建的控制台以便查看日志

### 2. 主函数委托
```rust
fn main() {
    wifi_densepose_desktop::run();
}
```

- 调用库 crate 的 `run()` 函数启动 Tauri 应用
- 保持 `main.rs` 最小化，所有业务逻辑在 `lib.rs` 中实现

## 具体技术实现

### 代码结构分析

| 行号 | 代码 | 说明 |
|------|------|------|
| 1-4 | `#![cfg_attr(...)]` | 条件编译属性 |
| 6-8 | `fn main()` | 程序入口 |

### 条件编译详解

```rust
#![cfg_attr(
    all(not(debug_assertions), target_os = "windows"),
    windows_subsystem = "windows"
)]
```

- `cfg_attr`：条件属性宏
- `all(...)`：所有条件必须同时满足
- `not(debug_assertions)`：非调试构建（即 release 模式）
- `target_os = "windows"`：目标操作系统为 Windows
- `windows_subsystem = "windows"`：链接 Windows GUI 子系统而非控制台子系统

### 构建模式行为

| 构建模式 | 平台 | 效果 |
|----------|------|------|
| debug | Windows | 显示控制台窗口 |
| release | Windows | 仅 GUI 窗口，无控制台 |
| debug/release | macOS/Linux | 无影响（属性仅对 Windows 生效） |

## 关键代码路径与文件引用

### 调用链
```
main.rs
└── wifi_densepose_desktop::run()  [lib.rs]
    └── tauri::Builder::default()...
```

### 相关文件
- `lib.rs`：包含实际的 `run()` 函数实现
- `Cargo.toml`：定义 crate 类型和依赖

```toml
[lib]
name = "wifi_densepose_desktop"
crate-type = ["staticlib", "cdylib", "rlib"]
```

## 依赖与外部交互

### 内部依赖
- `wifi_densepose_desktop`（当前 crate 的库部分）

### 无外部依赖
本文件不直接依赖任何外部 crate，所有依赖通过 `lib.rs` 管理。

## 风险、边界与改进建议

### 当前风险

1. **panic 传播**：如果 `run()` 内部 panic，没有捕获机制，应用直接崩溃
2. **退出码**：无论成功或失败，进程退出码都为 0，不利于脚本调用
3. **错误信息**：用户无法看到启动失败的详细错误信息（Windows release 模式无控制台）

### 边界情况

1. **库加载失败**：如果库 crate 链接失败，程序无法启动
2. **多实例运行**：没有防止多实例运行的机制

### 改进建议

1. **错误处理与退出码**
   ```rust
   fn main() {
       if let Err(e) = std::panic::catch_unwind(|| {
           wifi_densepose_desktop::run();
       }) {
           eprintln!("Application crashed: {:?}", e);
           std::process::exit(1);
       }
   }
   ```

2. **单实例检查**
   ```rust
   fn main() {
       // 使用文件锁或命名互斥量确保单实例
       let _single_instance = single_instance::SingleInstance::new("wifi-densepose-desktop")
           .expect("Another instance is already running");
       wifi_densepose_desktop::run();
   }
   ```

3. **日志初始化**
   ```rust
   fn main() {
       // 在调用 run() 前初始化日志系统
       tracing_subscriber::fmt::init();
       wifi_densepose_desktop::run();
   }
   ```

4. **命令行参数支持**
   ```rust
   fn main() {
       let args = std::env::args().collect::<Vec<_>>();
       if args.contains(&"--version".to_string()) {
           println!("{}", env!("CARGO_PKG_VERSION"));
           return;
       }
       wifi_densepose_desktop::run();
   }
   ```
