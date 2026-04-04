# Cargo.toml 研究文档

## 场景与职责

`Cargo.toml` 是 `wifi-densepose-desktop` crate 的清单文件，定义了 RuView WiFi DensePose 桌面应用程序的元数据、构建配置和依赖关系。该 crate 是基于 Tauri v2 的桌面前端，为 ESP32 CSI（Channel State Information）设备提供管理和监控功能。

该 crate 在 workspace 中的定位：
- 属于 `rust-port/wifi-densepose-rs` workspace 的 16 个成员之一
- 版本继承 workspace 配置 (`version.workspace = true`)
- 作为 Tauri 桌面应用，提供 GUI 界面管理 ESP32 设备网络

## 功能点目的

### 1. 包元数据配置
```toml
[package]
name = "wifi-densepose-desktop"
version.workspace = true
edition.workspace = true
description = "Tauri v2 desktop frontend for RuView WiFi DensePose"
license.workspace = true
authors.workspace = true
```
- 使用 workspace 继承机制统一管理版本、edition、license 和 authors
- 描述表明这是 Tauri v2 桌面前端应用

### 2. 库类型配置
```toml
[lib]
name = "wifi_densepose_desktop"
crate-type = ["staticlib", "cdylib", "rlib"]
```
- 生成三种库类型以支持不同场景：
  - `staticlib`: 静态链接（iOS 等平台需要）
  - `cdylib`: 动态库（Tauri 原生插件需要）
  - `rlib`: Rust 静态库（其他 Rust crate 依赖）

### 3. 构建依赖
```toml
[build-dependencies]
tauri-build = { version = "2", features = [] }
```
- `tauri-build`: Tauri v2 构建工具，处理资源打包、图标生成等

### 4. 核心运行时依赖

#### Tauri 生态
- `tauri = "2"`: 核心框架，提供 Rust-前端通信能力
- `tauri-plugin-shell = "2"`: 执行外部命令（如 espflash）
- `tauri-plugin-dialog = "2"`: 文件对话框（选择固件文件）

#### 序列化与异步
- `serde`, `serde_json`: 数据结构序列化（workspace 继承）
- `tokio`: 异步运行时（workspace 继承）
- `thiserror`: 错误处理（workspace 继承）
- `chrono`: 时间戳处理，启用 serde 特性

#### 设备发现 (mDNS + UDP)
- `mdns-sd = "0.11"`: mDNS 服务发现，扫描网络中的 ESP32 设备
- `flume = "0.11"`: 高性能异步通道，用于 mDNS 事件接收

#### 串口通信
- `tokio-serial = "5.4"`: 异步串口通信，用于 ESP32 烧录和配置
- `serialport.workspace = true`: 底层串口访问（workspace 统一版本）

#### HTTP 客户端
- `reqwest = "0.12"`: OTA 更新和 WASM 管理 HTTP 请求
  - 启用 `native-tls` 以兼容 Windows
  - 支持 `multipart` 用于固件上传

#### 加密与安全
- `sha2 = "0.10"`: 固件 SHA-256 校验
- `hmac = "0.12"`: OTA PSK（预共享密钥）签名验证

#### 系统信息
- `sysinfo = "0.32"`: 监控 sensing-server 子进程的 CPU/内存使用

#### 其他工具
- `futures = "0.3"`: 异步工具集
- `tracing = "0.1"`: 结构化日志
- `uuid = "1.0"`: 会话 ID 生成
- `hex = "0.4"`: 哈希值十六进制编码
- `regex = "1.10"`: 解析 espflash 输出进度

#### Unix 信号处理
```toml
[target.'cfg(unix)'.dependencies]
libc = "0.2"
```
- 用于向子进程发送 SIGTERM/SIGKILL 实现优雅关闭

## 具体技术实现

### 依赖版本策略
- **Workspace 继承**: 核心依赖（serde、tokio、thiserror）使用 workspace 统一版本
- **独立指定**: 特定功能依赖（如 tauri、mdns-sd）独立指定版本
- **平台特定**: Unix 信号处理使用条件编译

### 功能模块映射

| 依赖 | 功能模块 | 用途 |
|------|----------|------|
| mdns-sd + flume | `commands/discovery.rs` | mDNS 设备发现 |
| tokio-serial + serialport | `commands/flash.rs`, `commands/provision.rs` | 串口烧录和配置 |
| reqwest + sha2 + hmac | `commands/ota.rs` | OTA 固件更新 |
| reqwest | `commands/wasm.rs` | WASM 模块管理 |
| sysinfo + libc | `commands/server.rs` | 子进程管理 |
| tauri + plugins | `lib.rs`, `main.rs` | 桌面应用框架 |

## 关键代码路径与文件引用

### 直接依赖的文件
- `build.rs`: 调用 `tauri_build::build()` 进行构建时处理
- `tauri.conf.json`: Tauri 运行时配置（前端路径、窗口设置等）

### 被依赖的模块（调用方）
- `src/lib.rs`: 主库入口，组织所有命令模块
- `src/main.rs`: 二进制入口，调用 `wifi_densepose_desktop::run()`
- `src/state.rs`: 应用状态管理（依赖 tokio、serde）
- `src/commands/*.rs`: 各功能命令实现

### 测试依赖
- `tests/api_integration.rs`: 集成测试，验证命令实现

## 依赖与外部交互

### 外部系统/工具依赖
1. **espflash**: 烧录固件到 ESP32（通过 shell 插件调用）
2. **sensing-server**: 后端感知服务器（作为子进程管理）
3. **Node.js/npm**: 构建前端 UI（通过 tauri.conf.json 配置）

### 网络协议交互
- **mDNS**: 发现 `_ruview._udp.local.` 服务
- **UDP**: 端口 5006 广播发现
- **HTTP**: 端口 8032 (OTA), 8033 (WASM)

### 硬件交互
- USB 串口（CP210x, CH340, FTDI, ESP32-S2/S3 native USB）

## 风险、边界与改进建议

### 风险点

1. **版本兼容风险**
   - Tauri v2 相对较新，插件生态可能不稳定
   - reqwest 的 `native-tls` 在 Windows 上依赖系统 TLS 实现

2. **平台差异**
   - `libc` 依赖仅在 Unix 有效，Windows 子进程终止使用不同机制
   - 串口设备路径格式差异（`/dev/ttyUSB0` vs `COM3` vs `/dev/cu.usb*`）

3. **安全考虑**
   - OTA PSK 以明文形式存储在设置中（`ota_psk` 字段）
   - reqwest 的 native-tls 可能存在证书验证绕过风险

### 边界条件

1. **资源限制**
   - OTA 上传超时 120 秒（`OTA_TIMEOUT_SECS`）
   - WASM 操作超时 30 秒
   - 批处理 OTA 默认最大并发 1（顺序执行）

2. **硬件兼容性**
   - 仅支持特定 VID/PID 的 USB-串口芯片
   - ESP32-C6 支持需要 espflash 版本兼容

### 改进建议

1. **依赖优化**
   ```toml
   # 考虑使用 rustls 替代 native-tls 减少系统依赖
   reqwest = { version = "0.12", default-features = false, features = ["json", "multipart", "rustls-tls"] }
   ```

2. **安全增强**
   - 使用 keyring 或类似 crate 安全存储 OTA PSK
   - 添加固件签名验证（当前仅 HMAC）

3. **功能扩展**
   - 考虑添加 `tauri-plugin-updater` 实现应用自动更新
   - 添加 `tauri-plugin-store` 替代手动 settings 文件管理

4. **平台支持**
   - 添加 Windows 特定的子进程终止实现
   - 考虑使用 `serialport` 的枚举功能替代手动 fallback

5. **构建优化**
   - 考虑启用 LTO 和 codegen-units=1（已在 workspace 配置）
   - 评估是否需要在 dev-dependencies 中添加测试专用 crate
