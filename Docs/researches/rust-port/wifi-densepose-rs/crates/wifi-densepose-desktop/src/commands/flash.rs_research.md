# flash.rs 深度研究文档

## 1. 场景与职责

`flash.rs` 是 RuView WiFi DensePose 桌面应用的固件刷写模块，负责通过串口将固件二进制文件烧录到 ESP32 设备。该模块是设备生命周期管理的关键环节，支持开发调试、固件更新和设备恢复等场景。

**核心职责：**
- 调用 `espflash` 工具执行固件刷写
- 实时解析刷写进度并通过 Tauri 事件推送到前端
- 计算和验证固件 SHA-256 哈希
- 提供芯片类型检测和 espflash 工具检查

**使用场景：**
- 开发阶段频繁刷写测试固件
- 生产环境批量设备初始化
- 设备变砖后的恢复刷写
- 固件版本回滚

---

## 2. 功能点目的

### 2.1 固件刷写 (`flash_firmware`)

**目的：** 提供完整的固件刷写流程，包括连接、擦除、写入、验证四个阶段。

**流程设计：**
1. **验证阶段**：检查固件文件存在性和可读性
2. **哈希计算**：预计算 SHA-256 用于后续验证
3. **连接阶段**：启动 espflash 并建立连接
4. **进度跟踪**：实时解析 espflash 输出，提取进度百分比
5. **结果返回**：返回刷写结果和耗时统计

### 2.2 进度查询 (`flash_progress`)

**目的：** 为轮询式前端提供当前刷写状态。

**注意：** 当前实现从 `AppState` 读取状态，但实际进度通过 Tauri 事件实时推送，此命令主要用于兼容性。

### 2.3 固件验证 (`verify_firmware`)

**目的：** 计算本地固件哈希，为后续设备端验证提供基准值。

**当前限制：** 实际读取设备固件进行比对的完整验证尚未实现，依赖 espflash 的内置验证。

### 2.4 工具检查 (`check_espflash`)

**目的：** 检测 espflash 工具是否安装及其版本信息。

---

## 3. 具体技术实现

### 3.1 espflash 调用流程

```rust
pub async fn flash_firmware(
    app: AppHandle,
    port: String,
    firmware_path: String,
    chip: Option<String>,
    baud: Option<u32>,
) -> Result<FlashResult, String>
```

**命令构建（行 48-63）：**
```rust
let mut cmd = Command::new("espflash");
cmd.arg("flash");
cmd.args(["--port", &port]);
cmd.args(["--baud", &baud_rate.to_string()]);
if let Some(ref chip_type) = chip {
    cmd.args(["--chip", chip_type]);
}
cmd.arg("--no-monitor");  // 禁用监控模式以获得干净输出
cmd.arg(&firmware_path);
```

**进度解析（行 82-116）：**
```rust
let progress_handle = tokio::task::spawn_blocking(move || {
    let reader = BufReader::new(stderr);
    for line in reader.lines() {
        if line.contains("Connecting") {
            // 阶段: connecting, 进度: 5%
        } else if line.contains("Erasing") {
            // 阶段: erasing, 进度: 20%
        } else if line.contains("Writing") || line.contains("Flashing") {
            // 解析百分比: 20-90%
        } else if line.contains("Hard resetting") || line.contains("Done") {
            // 阶段: verifying, 进度: 95%
        }
        // 发射 Tauri 事件
        app_clone.emit("flash-progress", FlashProgress { ... });
    }
});
```

### 3.2 进度百分比解析

**正则表达式匹配（行 273-279）：**
```rust
fn parse_progress_percentage(line: &str) -> Option<f32> {
    let re = regex::Regex::new(r"(\d+)%").ok()?;
    re.captures(line)
        .and_then(|caps| caps.get(1))
        .and_then(|m| m.as_str().parse().ok())
}
```

**匹配模式：**
- `[##########] 100%` - espflash 进度条格式
- `Writing 50%` - 简化格式

### 3.3 SHA-256 哈希计算

**分块读取实现（行 249-270）：**
```rust
fn calculate_sha256(path: &str) -> Result<String, String> {
    let file = std::fs::File::open(path)?;
    let mut reader = BufReader::new(file);
    let mut hasher = Sha256::new();
    let mut buffer = [0u8; 8192];  // 8KB 缓冲区

    loop {
        let bytes_read = reader.read(&mut buffer)?;
        if bytes_read == 0 { break; }
        hasher.update(&buffer[..bytes_read]);
    }

    Ok(hex::encode(hasher.finalize()))
}
```

**设计考虑：**
- 8KB 缓冲区平衡内存使用和 I/O 效率
- 流式处理支持大固件文件（ESP32 固件通常 1-4MB）

### 3.4 支持的芯片类型

**芯片列表（行 218-246）：**
| ID | 名称 | 描述 |
|----|------|------|
| esp32 | ESP32 | 原始双核版本 |
| esp32s2 | ESP32-S2 | 单核 + USB OTG |
| esp32s3 | ESP32-S3 | 双核 + USB OTG + AI 加速 |
| esp32c3 | ESP32-C3 | RISC-V 单核 |
| esp32c6 | ESP32-C6 | RISC-V + WiFi 6 + Thread |

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/
├── commands/
│   ├── flash.rs              # 本文件
│   ├── mod.rs                # 模块导出
│   └── ...
├── domain/
│   └── firmware.rs           # FirmwareBinary, FlashPhase, FlashSession
├── state.rs                  # AppState, FlashState
└── lib.rs                    # Tauri 命令注册
```

### 4.2 类型依赖

| 类型 | 来源文件 | 用途 |
|------|----------|------|
| `AppState` | `state.rs` | 全局应用状态 |
| `FlashState` | `state.rs` | 刷写进度状态 |
| `FirmwareBinary` | `domain/firmware.rs` | 固件元数据 |
| `FlashPhase` | `domain/firmware.rs` | 刷写阶段枚举 |
| `FlashSession` | `domain/firmware.rs` | 刷写会话聚合 |

### 4.3 命令注册

**lib.rs 注册位置（行 17-22）：**
```rust
.invoke_handler(tauri::generate_handler![
    flash::flash_firmware,
    flash::flash_progress,
    flash::verify_firmware,
    flash::check_espflash,
    flash::supported_chips,
    // ...
])
```

### 4.4 Tauri 事件

| 事件名称 | 发射位置 | 说明 |
|----------|----------|------|
| `flash-progress` | 行 40-46, 107-113, 129-135, 144-150 | 刷写进度更新 |

---

## 5. 依赖与外部交互

### 5.1 外部 crate 依赖

| Crate | 版本 | 用途 |
|-------|------|------|
| `sha2` | 0.10 | SHA-256 哈希计算 |
| `hex` | 0.4 | 哈希值十六进制编码 |
| `regex` | 1.10 | 进度百分比解析 |

### 5.2 外部工具

| 工具 | 用途 | 安装方式 |
|------|------|----------|
| `espflash` | ESP32 固件刷写 | `cargo install espflash` |
| `which` | 查找 espflash 路径 | 系统内置 |

### 5.3 espflash 接口契约

**命令格式：**
```bash
espflash flash --port <PORT> --baud <BAUD> [--chip <CHIP>] --no-monitor <FIRMWARE.bin>
```

**输出解析：**
- 标准错误流 (stderr) 包含进度信息
- 关键阶段关键词：
  - `Connecting` - 连接阶段
  - `Erasing` - 擦除阶段
  - `Writing`/`Flashing` - 写入阶段
  - `Hard resetting`/`Done` - 完成阶段

**退出码：**
- 0 - 成功
- 非 0 - 失败（具体错误信息在 stderr）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **espflash 依赖**
   - 风险：工具未安装时刷写失败
   - 位置：行 70-71
   - 缓解：`check_espflash` 命令可预先检查

2. **进度解析脆弱性**
   - 风险：espflash 输出格式变化导致进度无法解析
   - 位置：行 90-105
   - 缓解：使用正则表达式而非固定格式，但仍依赖关键词

3. **进程僵尸**
   - 风险：espflash 子进程异常时可能成为僵尸进程
   - 位置：行 119-120
   - 缓解：使用 `child.wait()` 等待退出，但无超时机制

4. **大文件哈希计算阻塞**
   - 风险：计算大固件哈希时阻塞异步运行时
   - 位置：行 37
   - 缓解：当前在异步上下文中同步执行，应使用 `spawn_blocking`

### 6.2 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| 固件文件不存在 | 返回错误 | 行 31-32 |
| 空固件文件 | 正常处理 | 无特殊检查 |
| 串口不存在 | espflash 报错 | 依赖外部工具 |
| 设备未进入下载模式 | espflash 报错 | 依赖外部工具 |
| 波特率不支持 | espflash 报错 | 默认 921600 |

### 6.3 改进建议

1. **异步哈希计算**
   ```rust
   // 建议：将哈希计算移到阻塞线程
   let firmware_hash = tokio::task::spawn_blocking(|| {
       calculate_sha256(&firmware_path)
   }).await.map_err(|e| ...)?;
   ```

2. **进程超时控制**
   ```rust
   // 建议：添加刷写超时
   let status = tokio::time::timeout(
       Duration::from_secs(300),
       child.wait()
   ).await.map_err(|_| "Flash timeout")?;
   ```

3. **更健壮的进度解析**
   ```rust
   // 建议：支持 JSON 输出（espflash 支持 --json）
   cmd.arg("--json");
   // 解析结构化输出而非文本
   ```

4. **完整固件验证**
   ```rust
   // 建议：实现 read_flash 验证
   pub async fn verify_firmware(
       port: String,
       firmware_path: String,
       chip: Option<String>,
   ) -> Result<VerifyResult, String> {
       // 使用 esptool.py read_flash 读取并比对
       let temp_file = tempfile::NamedTempFile::new()?;
       read_flash(&port, chip, temp_file.path()).await?;
       let actual_hash = calculate_sha256(temp_file.path())?;
       // 比对哈希
   }
   ```

5. **批量刷写支持**
   ```rust
   // 建议：类似 batch_ota_update 的批量串口刷写
   pub async fn batch_flash(
       ports: Vec<String>,
       firmware_path: String,
       max_concurrent: usize,
   ) -> Result<BatchFlashResult, String> { ... }
   ```

6. **刷写日志持久化**
   ```rust
   // 建议：保存 espflash 完整输出用于故障排查
   let log_file = File::create(format!("flash_{}.log", session_id))?;
   cmd.stdout(Stdio::from(log_file.try_clone()?));
   cmd.stderr(Stdio::from(log_file));
   ```

### 6.4 安全考虑

1. **固件来源验证**
   - 当前：无签名验证
   - 建议：支持 Ed25519 签名验证

2. **刷写权限**
   - Linux：需要 `dialout` 组或 root
   - 建议：文档明确说明，或提供 udev 规则配置

3. **降级保护**
   - 当前：无版本检查
   - 建议：可选的降级警告或阻止
