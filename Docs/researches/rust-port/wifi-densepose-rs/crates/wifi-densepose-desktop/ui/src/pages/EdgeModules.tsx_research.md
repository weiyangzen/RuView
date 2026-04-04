# EdgeModules.tsx 深度研究文档

> 文件路径: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/pages/EdgeModules.tsx`  
> 研究执行器: kimi (k2p5)  
> 研究时间: 2026-04-05

---

## 1. 场景与职责

### 1.1 功能定位

`EdgeModules.tsx` 是 RuView Desktop 应用的**边缘计算模块管理页面**，负责提供 ESP32 节点上 WASM 边缘模块的全生命周期管理界面。它是 RuView 边缘计算架构的核心 UI 组件，连接用户与分布式 ESP32 节点上的 WASM 运行时环境。

### 1.2 业务场景

| 场景 | 描述 |
|------|------|
| **模块部署** | 从本地文件系统或模块库上传 WASM/RVF 模块到 ESP32 节点 |
| **模块管理** | 启动、停止、重启、卸载已部署的模块 |
| **模块发现** | 浏览内置的 67+ 个预构建边缘模块库 |
| **运行时监控** | 查看 WASM 运行时统计信息（内存使用、执行次数等） |
| **节点管理** | 选择目标 ESP32 节点进行模块操作 |

### 1.3 架构位置

```
用户界面 (EdgeModules.tsx)
    ↓ invoke (Tauri IPC)
Rust 后端命令 (wasm.rs)
    ↓ HTTP API
ESP32 WASM Runtime (Port 8033)
    ↓ RVF Container
Edge Modules (WASM3 Interpreter)
```

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 节点发现与选择 (`discover_nodes`)

- **目的**: 自动发现局域网内的 ESP32 节点
- **触发时机**: 组件挂载时自动执行
- **数据来源**: mDNS + UDP 广播双协议发现
- **Rust 命令**: `discovery::discover_nodes`

#### 2.1.2 已部署模块管理 (`wasm_list`, `wasm_control`, `wasm_info`)

| 功能 | 命令 | 用途 |
|------|------|------|
| 获取模块列表 | `wasm_list` | 显示节点上所有 WASM 模块 |
| 模块控制 | `wasm_control` | start/stop/restart/unload 操作 |
| 模块详情 | `wasm_info` | 查看模块元数据、导出函数、错误日志 |

#### 2.1.3 模块上传 (`wasm_upload`)

- **本地文件上传**: 通过 `@tauri-apps/plugin-dialog` 选择 `.wasm` 文件
- **模块库安装**: 从内置 MODULE_LIBRARY 通过 `registry://` 协议安装
- **自动启动**: 支持上传后自动启动模块

#### 2.1.4 运行时统计 (`wasm_stats`, `check_wasm_support`)

- **WASM 支持检测**: 检查节点是否支持 WASM 运行时
- **资源监控**: 内存使用、模块数量、执行次数、错误计数

#### 2.1.5 模块库浏览 (`MODULE_LIBRARY`)

- **67+ 预构建模块**: 涵盖 Core、Medical、Security、Building、Retail、Industrial 等 14 个类别
- **搜索过滤**: 按类别和关键词搜索
- **详情展示**: App Store 风格的模块详情弹窗

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 TypeScript 类型定义 (文件内定义)

```typescript
// 模块状态样式映射
const STATE_STYLES: Record<WasmModuleState, { color: string; label: string }> = {
  running: { color: "var(--status-online)", label: "Running" },
  stopped: { color: "var(--status-warning)", label: "Stopped" },
  error: { color: "var(--status-error)", label: "Error" },
  loading: { color: "var(--status-info)", label: "Loading" },
};

// 库模块定义 (67+ 模块的元数据)
interface LibraryModule {
  id: string;
  name: string;
  description: string;
  fullDescription: string;
  category: string;
  size: string;
  version: string;
  author: string;
  license: string;
  rating: number;
  downloads: number;
  chips: string[];
  memoryKb: number;
  features: string[];
  requirements: string[];
  changelog: { version: string; date: string; notes: string }[];
  exports: string[];
  dependencies: string[];
}

// WASM 运行时统计
interface WasmStats {
  total_modules: number;
  running_modules: number;
  memory_used_kb: number;
  memory_limit_kb: number;
  total_executions: number;
  errors: number;
}

// WASM 支持信息
interface WasmSupport {
  supported: boolean;
  max_modules: number | null;
  memory_limit_kb: number | null;
  verify_signatures: boolean;
}

// 模块详情 (从节点获取)
interface ModuleDetail {
  id: string;
  name: string;
  size_bytes: number;
  status: string;
  sha256: string;
  loaded_at: string;
  memory_used_kb: number;
  exports: string[];
  imports: string[];
  execution_count: number;
  last_error: string | null;
}
```

#### 3.1.2 共享类型 (types.ts)

```typescript
// rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/types.ts

export type WasmModuleState = "running" | "stopped" | "error" | "loading";

export interface WasmModule {
  module_id: string;
  name: string;
  size_bytes: number;
  state: WasmModuleState;
  node_ip: string;
  loaded_at: string | null;
  error: string | null;
  memory_used_kb: number | null;
  cpu_usage_pct: number | null;
  exec_count: number | null;
}

export interface Node {
  ip: string;
  mac: MacAddress | null;
  hostname: string | null;
  node_id: number;
  firmware_version: string | null;
  // ... 其他字段
  capabilities: NodeCapabilities | null;
  friendly_name: string | null;
}

export interface NodeCapabilities {
  wasm: boolean;
  ota: boolean;
  csi: boolean;
}
```

#### 3.1.3 Rust 后端类型 (wasm.rs)

```rust
// rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/wasm.rs

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct WasmModuleInfo {
    pub id: String,
    pub name: String,
    pub size_bytes: u64,
    pub status: String,
    pub sha256: Option<String>,
    pub loaded_at: Option<String>,
    pub memory_used_kb: Option<u32>,
    pub cpu_usage_pct: Option<f32>,
    pub exec_count: Option<u64>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct WasmModuleDetail {
    pub id: String,
    pub name: String,
    pub size_bytes: u64,
    pub status: String,
    pub sha256: String,
    pub loaded_at: String,
    pub memory_used_kb: u32,
    pub exports: Vec<String>,
    pub imports: Vec<String>,
    pub execution_count: u64,
    pub last_error: Option<String>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct WasmRuntimeStats {
    pub total_modules: u8,
    pub running_modules: u8,
    pub memory_used_kb: u32,
    pub memory_limit_kb: u32,
    pub total_executions: u64,
    pub errors: u64,
}

#[derive(Debug, Clone, Serialize)]
pub struct WasmSupportInfo {
    pub supported: bool,
    pub max_modules: Option<u8>,
    pub memory_limit_kb: Option<u32>,
    pub verify_signatures: bool,
}
```

### 3.2 关键流程

#### 3.2.1 组件初始化流程

```typescript
// 1. 组件挂载时自动发现节点
useEffect(() => {
  (async () => {
    const discovered = await invoke<Node[]>("discover_nodes", { timeoutMs: 5000 });
    setNodes(discovered);
    if (discovered.length > 0) {
      setSelectedIp(discovered[0].ip);  // 默认选择第一个节点
    }
  })();
}, []);

// 2. 节点选择变化时刷新数据
useEffect(() => {
  if (selectedIp) {
    fetchModules(selectedIp);   // GET /wasm/list
    fetchStats(selectedIp);     // GET /wasm/stats
    checkSupport(selectedIp);   // GET /wasm/info
  }
}, [selectedIp, fetchModules, fetchStats, checkSupport]);
```

#### 3.2.2 模块上传流程

```typescript
const handleUpload = async () => {
  // 1. 打开文件选择对话框
  const filePath = await open({
    title: "Select WASM Module",
    filters: [{ name: "WASM Modules", extensions: ["wasm"] }],
    multiple: false,
    directory: false,
  });
  
  // 2. 调用 Rust 命令上传
  const result = await invoke("wasm_upload", {
    nodeIp: selectedIp,
    wasmPath: filePath,
  });
  
  // 3. 刷新模块列表
  await fetchModules(selectedIp);
};
```

**Rust 后端实现**:

```rust
#[tauri::command]
pub async fn wasm_upload(
    node_ip: String,
    wasm_path: String,
    module_name: Option<String>,
    auto_start: Option<bool>,
) -> Result<WasmUploadResult, String> {
    // 1. 读取 WASM 文件
    let mut file = File::open(&wasm_path)?;
    let mut wasm_data = Vec::new();
    file.read_to_end(&mut wasm_data)?;
    
    // 2. 验证 WASM magic bytes (\0asm)
    if wasm_data.len() < 4 || &wasm_data[0..4] != b"\0asm" {
        return Err("Invalid WASM file: missing magic bytes".into());
    }
    
    // 3. 计算 SHA-256
    let mut hasher = Sha256::new();
    hasher.update(&wasm_data);
    let wasm_hash = hex::encode(hasher.finalize());
    
    // 4. 构建 multipart/form-data 请求
    let wasm_part = Part::bytes(wasm_data)
        .file_name(format!("{}.wasm", name))
        .mime_str("application/wasm")?;
    
    let form = Form::new()
        .part("wasm", wasm_part)
        .text("name", name)
        .text("sha256", wasm_hash)
        .text("size", wasm_size.to_string())
        .text("auto_start", auto_start.unwrap_or(false).to_string());
    
    // 5. POST 到节点
    let url = format!("http://{}:{}/wasm/upload", node_ip, WASM_PORT);
    let response = client.post(&url).multipart(form).send().await?;
    
    Ok(WasmUploadResult { ... })
}
```

#### 3.2.3 模块控制流程

```typescript
const handleAction = async (moduleId: string, action: "start" | "stop" | "unload" | "restart") => {
  await invoke("wasm_control", {
    nodeIp: selectedIp,
    moduleId,
    action,
  });
  // 刷新状态
  await fetchModules(selectedIp);
};
```

**对应 HTTP API**:

```rust
let url = format!("http://{}:{}/wasm/{}/{}", node_ip, WASM_PORT, module_id, action);
let response = client.post(&url).send().await?;
```

### 3.3 通信协议

#### 3.3.1 Tauri IPC 命令映射

| UI 调用 | Rust 命令 | HTTP 端点 | 方法 |
|---------|-----------|-----------|------|
| `invoke("wasm_list")` | `wasm_list` | `http://{ip}:8033/wasm/list` | GET |
| `invoke("wasm_upload")` | `wasm_upload` | `http://{ip}:8033/wasm/upload` | POST |
| `invoke("wasm_control")` | `wasm_control` | `http://{ip}:8033/wasm/{id}/{action}` | POST |
| `invoke("wasm_info")` | `wasm_info` | `http://{ip}:8033/wasm/{id}` | GET |
| `invoke("wasm_stats")` | `wasm_stats` | `http://{ip}:8033/wasm/stats` | GET |
| `invoke("check_wasm_support")` | `check_wasm_support` | `http://{ip}:8033/wasm/info` | GET |

#### 3.3.2 常量定义

```rust
// rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/wasm.rs
const WASM_PORT: u16 = 8033;
const WASM_TIMEOUT_SECS: u64 = 30;
```

### 3.4 模块库结构

内置 67 个模块，按类别组织：

```typescript
const MODULE_LIBRARY: LibraryModule[] = [
  // Core Modules (7) - 核心功能
  { id: "gesture", name: "Gesture Recognizer", category: "core", ... },
  { id: "coherence", name: "Coherence Gate", category: "core", ... },
  { id: "adversarial", name: "Adversarial Detector", category: "core", ... },
  { id: "rvf", name: "RVF Runtime", category: "core", ... },
  { id: "occupancy", name: "Room Occupancy", category: "core", ... },
  { id: "vital_trend", name: "Vital Trend Monitor", category: "core", ... },
  { id: "intrusion", name: "Intrusion Detection", category: "core", ... },
  
  // Medical Modules (5) - 医疗监测
  { id: "med_sleep_apnea", name: "Sleep Apnea Detector", category: "medical", ... },
  { id: "med_cardiac_arrhythmia", name: "Cardiac Arrhythmia", category: "medical", ... },
  { id: "med_respiratory_distress", name: "Respiratory Distress", category: "medical", ... },
  { id: "med_gait_analysis", name: "Gait Analysis", category: "medical", ... },
  { id: "med_seizure_detect", name: "Seizure Detector", category: "medical", ... },
  
  // Security Modules (5) - 安防监控
  { id: "sec_perimeter_breach", name: "Perimeter Breach", category: "security", ... },
  { id: "sec_weapon_detect", name: "Weapon Detection", category: "security", ... },
  { id: "sec_tailgating", name: "Tailgating Detector", category: "security", ... },
  { id: "sec_loitering", name: "Loitering Alert", category: "security", ... },
  { id: "sec_panic_motion", name: "Panic Motion", category: "security", ... },
  
  // Building Automation (5) - 楼宇自动化
  { id: "bld_hvac_presence", name: "HVAC Presence", category: "building", ... },
  { id: "bld_lighting_zones", name: "Lighting Zones", category: "building", ... },
  { id: "bld_elevator_count", name: "Elevator Counting", category: "building", ... },
  { id: "bld_meeting_room", name: "Meeting Room Status", category: "building", ... },
  { id: "bld_energy_audit", name: "Energy Audit", category: "building", ... },
  
  // Retail Analytics (5) - 零售分析
  // Industrial Modules (5) - 工业应用
  // Exotic/Research (10) - 研究/实验性
  // Signal Intelligence (6) - 信号处理
  // Learning (4) - 机器学习
  // Spatial (3) - 空间计算
  // Temporal (3) - 时序分析
  // AI Security (2) - AI 安全
  // Quantum (2) - 量子计算
  // Autonomous (2) - 自主系统
];
```

---

## 4. 关键代码路径与文件引用

### 4.1 前端代码结构

```
ui/src/
├── pages/
│   └── EdgeModules.tsx          # 主页面组件 (本文件)
├── types.ts                      # 共享 TypeScript 类型
├── App.tsx                       # 应用主组件，定义路由
└── main.tsx                      # 应用入口
```

### 4.2 后端代码结构

```
src/
├── commands/
│   ├── wasm.rs                   # WASM 管理命令实现
│   ├── discovery.rs              # 节点发现命令
│   ├── mod.rs                    # 命令模块导出
│   └── ...
├── domain/
│   ├── node.rs                   # 节点领域模型
│   └── ...
├── lib.rs                        # Tauri 命令注册
└── main.rs                       # 应用入口
```

### 4.3 关键代码引用链

#### 4.3.1 命令注册链

```rust
// src/lib.rs
.invoke_handler(tauri::generate_handler![
    wasm::wasm_list,
    wasm::wasm_upload,
    wasm::wasm_control,
    wasm::wasm_info,
    wasm::wasm_stats,
    wasm::check_wasm_support,
    // ...
])
```

#### 4.3.2 UI 路由链

```typescript
// ui/src/App.tsx
const renderPage = () => {
  switch (activePage) {
    // ...
    case "wasm": return <EdgeModules />;
    // ...
  }
};
```

#### 4.3.3 导航配置

```typescript
// ui/src/App.tsx
const NAV_ITEMS: NavItem[] = [
  // ...
  { id: "wasm", label: "Edge Modules", icon: "\u2B21" },
  // ...
];
```

### 4.4 组件层次结构

```
EdgeModules (主页面)
├── DeployedModulesTab (已部署模块标签页)
│   └── ModuleRow (模块行组件)
│       ├── ModuleStateBadge (状态徽章)
│       └── ActionButton (操作按钮)
├── ModuleLibraryTab (模块库标签页)
│   └── Module Detail Modal (详情弹窗)
├── RuntimeStatsTab (运行时统计标签页)
│   └── StatCard (统计卡片)
├── ModuleDetailModal (模块详情模态框)
├── Banner (成功/错误提示)
└── Th, Td, InfoBox, Section (UI 辅助组件)
```

---

## 5. 依赖与外部交互

### 5.1 前端依赖

```json
// ui/package.json
{
  "dependencies": {
    "@tauri-apps/api": "^2.0.0",         // Tauri IPC 核心
    "@tauri-apps/plugin-dialog": "^2.6.0", // 文件选择对话框
    "@tauri-apps/plugin-shell": "^2.3.5",  // Shell 操作
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  }
}
```

### 5.2 后端依赖

```toml
# Cargo.toml (关键依赖)
[dependencies]
tauri = { version = "2", ... }
reqwest = { version = "0.12", features = ["multipart", "json"] }  # HTTP 客户端
serde = { version = "1", features = ["derive"] }
sha2 = "0.10"           # SHA-256 计算
hex = "0.4"             # 十六进制编码
mdns-sd = "0.11"        # mDNS 发现
chrono = "0.4"          # 时间处理
```

### 5.3 外部系统交互

#### 5.3.1 ESP32 节点 HTTP API

| 端点 | 方法 | 描述 |
|------|------|------|
| `/wasm/list` | GET | 获取所有模块列表 |
| `/wasm/upload` | POST | 上传 WASM 模块 (multipart/form-data) |
| `/wasm/{id}` | GET | 获取模块详情 |
| `/wasm/{id}/start` | POST | 启动模块 |
| `/wasm/{id}/stop` | POST | 停止模块 |
| `/wasm/{id}/restart` | POST | 重启模块 |
| `/wasm/{id}/unload` | POST | 卸载模块 |
| `/wasm/stats` | GET | 运行时统计 |
| `/wasm/info` | GET | WASM 运行时信息 |

#### 5.3.2 发现协议

```rust
// mDNS 服务类型
const MDNS_SERVICE_TYPE: &str = "_ruview._udp.local.";

// UDP 发现端口
const UDP_DISCOVERY_PORT: u16 = 5006;

// 发现信标魔数
const BEACON_MAGIC: &[u8] = b"RUVIEW_BEACON";
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 描述 | 建议 |
|------|------|------|
| WASM 签名验证 | 当前代码未显示签名验证逻辑 | 启用 `verify_signatures` 检查 |
| 文件路径注入 | `wasm_path` 直接传递给文件系统 | 验证路径在白名单内 |
| 网络超时 | 30 秒超时可能过长 | 根据操作类型设置不同超时 |

#### 6.1.2 稳定性风险

| 风险 | 描述 | 建议 |
|------|------|------|
| 节点离线处理 | 节点离线时命令会失败 | 添加健康检查前置 |
| 并发上传 | 同时上传多个模块可能导致内存不足 | 添加并发限制 |
| 大文件上传 | WASM 文件可能较大 | 添加分块上传支持 |

### 6.2 边界条件

#### 6.2.1 已处理的边界

- **空节点列表**: 显示 "No nodes discovered"
- **无 WASM 支持**: 显示 "WASM Not Supported" 状态
- **空模块列表**: 显示引导信息提示用户上传
- **网络错误**: 通过 `setError` 显示错误横幅

#### 6.2.2 未处理的边界

- 模块 ID 冲突处理
- 内存不足时的优雅降级
- 节点重启后的模块状态恢复

### 6.3 改进建议

#### 6.3.1 功能增强

1. **批量操作**: 支持多模块同时启动/停止
2. **模块依赖自动解析**: 自动安装依赖模块
3. **版本管理**: 支持模块版本检查和更新
4. **日志查看**: 集成模块运行时日志
5. **性能分析**: 添加 CPU/内存使用图表

#### 6.3.2 代码优化

1. **虚拟滚动**: 模块库使用虚拟滚动处理大量模块
2. **缓存策略**: 缓存节点发现结果
3. **乐观更新**: UI 操作后乐观更新状态
4. **错误重试**: 网络错误自动重试机制

#### 6.3.3 架构改进

```typescript
// 建议: 提取自定义 Hook
function useWasmModules(nodeIp: string) {
  const [modules, setModules] = useState<WasmModule[]>([]);
  const [stats, setStats] = useState<WasmStats | null>(null);
  const [loading, setLoading] = useState(false);
  
  const refresh = useCallback(async () => {
    setLoading(true);
    const [list, stats] = await Promise.all([
      invoke<WasmModule[]>("wasm_list", { nodeIp }),
      invoke<WasmStats>("wasm_stats", { nodeIp }),
    ]);
    setModules(list);
    setStats(stats);
    setLoading(false);
  }, [nodeIp]);
  
  return { modules, stats, loading, refresh };
}
```

### 6.4 测试覆盖建议

| 测试类型 | 覆盖点 |
|----------|--------|
| 单元测试 | Rust 命令的 WASM magic bytes 验证 |
| 集成测试 | 完整的上传-控制-卸载流程 |
| E2E 测试 | UI 交互和状态更新 |
| 边界测试 | 大文件上传、网络超时、节点离线 |

---

## 7. 附录

### 7.1 相关文件清单

| 文件路径 | 描述 |
|----------|------|
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/pages/EdgeModules.tsx` | 本研究目标文件 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/types.ts` | 共享类型定义 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/App.tsx` | 应用路由配置 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/wasm.rs` | Rust WASM 命令实现 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/discovery.rs` | 节点发现实现 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/lib.rs` | Tauri 命令注册 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/domain/node.rs` | 节点领域模型 |

### 7.2 术语表

| 术语 | 说明 |
|------|------|
| RVF | RuVector Format - RuView 的 WASM 容器格式 |
| CSI | Channel State Information - WiFi 信道状态信息 |
| WASM3 | 轻量级 WASM 解释器，用于 ESP32 |
| Tauri | Rust 编写的桌面应用框架 |
| mDNS | 多播 DNS，用于局域网服务发现 |
| TDM | Time Division Multiplexing - 时分复用 |

---

*文档结束*
