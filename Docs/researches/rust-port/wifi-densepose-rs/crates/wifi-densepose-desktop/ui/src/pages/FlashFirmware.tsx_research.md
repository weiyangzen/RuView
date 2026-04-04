# FlashFirmware.tsx 研究文档

## 场景与职责

`FlashFirmware.tsx` 是 RuView Desktop 应用的固件烧录页面组件，负责提供 ESP32 设备固件烧录的完整向导式用户界面。该组件通过 Tauri 的 IPC 机制与 Rust 后端通信，调用 `espflash` 工具完成实际的固件烧录操作。

### 核心职责
1. **串口选择**：扫描并列出可用的串口设备，支持手动刷新
2. **固件选择**：通过文件对话框选择 `.bin` 固件文件
3. **芯片配置**：选择 ESP32 芯片类型（ESP32/ESP32-S3/ESP32-C3）和波特率
4. **烧录执行**：调用后端命令执行固件烧录，实时显示进度
5. **结果反馈**：展示烧录成功/失败状态，支持重新烧录

---

## 功能点目的

### 1. 三步向导流程
- **Step 1**: 选择串口 - 确保目标设备连接正确
- **Step 2**: 选择固件 - 验证固件文件并配置芯片参数
- **Step 3**: 执行烧录 - 展示进度和最终结果

### 2. 实时进度追踪
通过 Tauri 事件监听机制 (`listen<FlashProgress>`) 接收烧录进度更新，包括：
- 连接阶段 (connecting)
- 擦除阶段 (erasing)
- 写入阶段 (writing)
- 验证阶段 (verifying)
- 完成/错误状态

### 3. 芯片兼容性
支持多种 ESP32 芯片变体：
- ESP32 (原始双核)
- ESP32-S3 (双核 + AI 加速)
- ESP32-C3 (RISC-V 单核)

---

## 具体技术实现

### 关键数据结构

```typescript
// 向导步骤类型
type WizardStep = 1 | 2 | 3;

// 组件状态
interface FlashFirmwareState {
  step: WizardStep;
  ports: SerialPort[];           // 可用串口列表
  selectedPort: string;          // 选中串口
  firmwarePath: string;          // 固件文件路径
  chip: Chip;                    // 芯片类型
  baud: number;                  // 波特率
  isLoadingPorts: boolean;       // 扫描中状态
  progress: FlashProgress | null; // 烧录进度
  isFlashing: boolean;           // 烧录中状态
  flashResult: { success: boolean; message: string } | null;
  error: string | null;
}
```

### 关键流程

#### 1. 串口扫描流程
```typescript
const loadPorts = useCallback(async () => {
  setIsLoadingPorts(true);
  try {
    const result = await invoke<SerialPort[]>("list_serial_ports");
    setPorts(result);
    if (result.length === 1) setSelectedPort(result[0].name); // 自动选择唯一端口
  } catch (err) {
    setError(err instanceof Error ? err.message : String(err));
  }
}, []);
```

**后端对应命令**: `discovery::list_serial_ports` (discovery.rs:277)

#### 2. 固件选择流程
```typescript
const pickFirmware = async () => {
  const { open } = await import("@tauri-apps/plugin-dialog");
  const selected = await open({
    multiple: false,
    filters: [
      { name: "Firmware Binary", extensions: ["bin"] },
      { name: "All Files", extensions: ["*"] },
    ],
  });
  if (selected && typeof selected === "string") setFirmwarePath(selected);
};
```

使用 `@tauri-apps/plugin-dialog` 插件打开原生文件对话框。

#### 3. 烧录执行流程
```typescript
const startFlash = async () => {
  if (!selectedPort || !firmwarePath) return;
  setIsFlashing(true);
  try {
    await invoke("flash_firmware", { 
      port: selectedPort, 
      firmwarePath, 
      chip, 
      baud 
    });
    setFlashResult({ success: true, message: "Firmware flashed successfully." });
  } catch (err) {
    setFlashResult({ success: false, message: err instanceof Error ? err.message : String(err) });
  }
};
```

**后端对应命令**: `flash::flash_firmware` (flash.rs:21)

#### 4. 进度监听机制
```typescript
useEffect(() => {
  let unlisten: (() => void) | undefined;
  listen<FlashProgress>("flash-progress", (event) => {
    setProgress(event.payload);
  }).then((fn) => { unlisten = fn; });
  return () => { unlisten?.(); };
}, []);
```

通过 Tauri 的事件系统实时接收烧录进度，事件由后端在 `flash.rs` 中通过 `app.emit()` 发送。

### 烧录阶段映射

| UI 阶段 | 后端阶段 | 进度范围 | 说明 |
|---------|----------|----------|------|
| connecting | Connecting | 0-5% | 连接设备 |
| erasing | Erasing | 20% | 擦除闪存 |
| writing | Writing/Flashing | 20-90% | 写入固件 |
| verifying | Hard resetting/Done | 95% | 验证完成 |
| done | completed | 100% | 烧录成功 |
| error | failed | - | 烧录失败 |

---

## 关键代码路径与文件引用

### 前端文件
- **当前文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/pages/FlashFirmware.tsx`
- **类型定义**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/types.ts` (FlashPhase, FlashProgress, SerialPort, Chip)

### 后端文件
- **烧录命令**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/flash.rs`
- **串口发现**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/discovery.rs`
- **状态管理**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/state.rs`

### Tauri 命令注册
在 `lib.rs` 中注册：
```rust
.invoke_handler(tauri::generate_handler![
    flash::flash_firmware,
    flash::flash_progress,
    // ...
])
```

### 外部工具依赖
- **espflash**: 实际的固件烧录工具，通过命令行调用
- **安装**: `cargo install espflash`

---

## 依赖与外部交互

### NPM 依赖
| 包名 | 用途 |
|------|------|
| `@tauri-apps/api/core` | `invoke`, `listen` API |
| `@tauri-apps/plugin-dialog` | 文件选择对话框 |
| `react` | UI 组件框架 |

### Tauri 命令
| 命令名 | 参数 | 返回值 | 说明 |
|--------|------|--------|------|
| `list_serial_ports` | - | `SerialPort[]` | 列出可用串口 |
| `flash_firmware` | port, firmwarePath, chip, baud | `FlashResult` | 执行固件烧录 |

### Tauri 事件
| 事件名 | 数据类型 | 方向 | 说明 |
|--------|----------|------|------|
| `flash-progress` | `FlashProgress` | 后端→前端 | 烧录进度更新 |

---

## 风险、边界与改进建议

### 已知风险

1. **串口权限问题**
   - Linux/macOS 需要用户加入 `dialout` 组才能访问串口
   - Windows 可能需要驱动程序（CH340/CP2102）

2. **espflash 依赖**
   - 如果系统未安装 espflash，烧录会失败
   - 建议添加预检查逻辑

3. **大文件处理**
   - 固件文件可能较大，SHA-256 计算和传输需要时间
   - 当前实现没有文件大小限制检查

4. **进度解析脆弱性**
   - 进度解析依赖 espflash 的输出格式（正则匹配 `r"(\d+)%"`）
   - espflash 版本更新可能破坏进度显示

### 边界情况

1. **无可用串口**: 显示 "No ports detected"，禁用下一步
2. **烧录中断**: 设备可能处于不一致状态，需要手动复位
3. **并发烧录**: 当前实现不支持同时烧录多个设备
4. **跨平台路径**: Windows 路径使用 `\`，Unix 使用 `/`，代码中已处理

### 改进建议

1. **添加 espflash 预检查**
   ```typescript
   useEffect(() => {
     invoke("check_espflash").catch(() => {
       setError("espflash not installed. Run: cargo install espflash");
     });
   }, []);
   ```

2. **固件验证**
   - 烧录前验证固件文件大小（不超过芯片闪存容量）
   - 支持读取固件头部信息检测芯片兼容性

3. **断点续烧**
   - 大固件烧录中断后支持从断点继续
   - 需要 espflash 支持 `--resume` 参数

4. **批量烧录**
   - 支持选择多个设备同时烧录
   - 需要队列管理和错误隔离

5. **日志记录**
   - 保存烧录日志到文件，便于故障排查
   - 集成 tracing 日志系统

6. **UI 改进**
   - 添加固件拖拽上传功能
   - 显示预计剩余时间
   - 支持烧录历史记录
