# NetworkDiscovery.tsx 研究文档

## 场景与职责

`NetworkDiscovery.tsx` 是 RuView Desktop 应用的网络发现页面组件，提供 ESP32 CSI 节点的综合发现和管理功能。该组件整合了多种发现机制（网络扫描、串口扫描、手动添加）和 WiFi 配置功能，是设备管理的核心入口。

### 核心职责
1. **网络发现**: 通过 mDNS 和 UDP 广播发现局域网中的 ESP32 节点
2. **串口管理**: 扫描并显示可用的 ESP32 兼容串口
3. **WiFi 配置**: 通过串口向 ESP32 发送 WiFi 凭证
4. **手动添加**: 支持手动输入 IP/MAC 添加节点
5. **节点展示**: 以卡片形式展示发现的节点，支持搜索和过滤
6. **详情查看**: 点击节点显示详细信息弹窗

---

## 功能点目的

### 1. 三标签页设计
- **Network Discovery**: 网络扫描和节点管理
- **Serial Ports**: 串口设备列表和快捷操作
- **Manual Add**: 手动添加节点

### 2. 节点发现策略
- **mDNS**: 通过 `_ruview._udp.local.` 服务发现
- **UDP Broadcast**: 向端口 5006 发送广播 beacon
- **去重合并**: 基于 MAC 地址合并两种发现方式的结果

### 3. WiFi 配置流程
- 选择 ESP32 兼容串口
- 输入 WiFi SSID 和密码
- 通过串口发送配置命令
- 自动重启设备应用配置

---

## 具体技术实现

### 关键数据结构

```typescript
// 发现的节点（扩展版，包含完整信息）
interface DiscoveredNode {
  ip: string;
  mac: string | null;
  hostname: string | null;
  node_id: number;
  firmware_version: string | null;
  health: HealthStatus;
  last_seen: string;
  chip: Chip;                    // 芯片类型
  mesh_role: MeshRole;           // Mesh 角色
  discovery_method: DiscoveryMethod; // 发现方式
  tdm_slot: number | null;       // TDM 时隙
  tdm_total: number | null;      // TDM 总数
  edge_tier: number | null;      // 边缘层级
  uptime_secs: number | null;    // 运行时间
  capabilities: {                // 能力标志
    wasm: boolean;
    ota: boolean;
    csi: boolean;
  } | null;
  friendly_name: string | null;  // 友好名称
  notes: string | null;          // 备注
}

// 串口信息
interface SerialPortInfo {
  name: string;
  vid: number | null;            // USB Vendor ID
  pid: number | null;            // USB Product ID
  manufacturer: string | null;
  serial_number: string | null;
  is_esp32_compatible: boolean;  // 是否兼容 ESP32
}

// 标签页类型
type DiscoveryTab = "network" | "serial" | "manual";
```

### 关键流程

#### 1. 网络扫描流程
```typescript
const scanNetwork = useCallback(async () => {
  setIsScanning(true);
  setError(null);
  try {
    const found = await invoke<DiscoveredNode[]>("discover_nodes", {
      timeoutMs: scanDuration,  // 可配置: 1000/3000/5000/10000ms
    });
    setNodes(found);
  } catch (err) {
    setError(err instanceof Error ? err.message : String(err));
  } finally {
    setIsScanning(false);
  }
}, [scanDuration]);
```

**后端对应命令**: `discovery::discover_nodes` (discovery.rs:34)

**后端实现细节**:
```rust
pub async fn discover_nodes(timeout_ms: Option<u64>) -> Result<Vec<DiscoveredNode>, String> {
    let timeout_duration = Duration::from_millis(timeout_ms.unwrap_or(3000));
    
    // 并发执行 mDNS 和 UDP 发现
    let (mdns_nodes, udp_nodes) = tokio::join!(
        discover_via_mdns(timeout_duration),
        discover_via_udp(timeout_duration),
    );
    
    // 基于 MAC 地址去重合并
    let mut registry = NodeRegistry::new();
    for node in mdns_nodes.unwrap_or_default() {
        if let Some(ref mac) = node.mac {
            registry.upsert(MacAddress::new(mac), node);
        }
    }
    for node in udp_nodes.unwrap_or_default() {
        if let Some(ref mac) = node.mac {
            registry.upsert(MacAddress::new(mac), node);
        }
    }
    
    Ok(registry.all().into_iter().cloned().collect())
}
```

#### 2. 串口扫描流程
```typescript
const scanSerialPorts = useCallback(async () => {
  setIsScanning(true);
  try {
    const ports = await invoke<SerialPortInfo[]>("list_serial_ports");
    setSerialPorts(ports);
  } catch (err) {
    setError(err instanceof Error ? err.message : String(err));
  }
}, []);
```

**后端对应命令**: `discovery::list_serial_ports` (discovery.rs:278)

**ESP32 兼容性检测** (discovery.rs:394):
```rust
fn is_esp32_compatible(vid: u16, pid: u16) -> bool {
    // CP210x (Silicon Labs)
    if vid == 0x10C4 && (pid == 0xEA60 || pid == 0xEA70) { return true; }
    // CH340/CH341 (QinHeng)
    if vid == 0x1A86 && (pid == 0x7523 || pid == 0x5523) { return true; }
    // FTDI
    if vid == 0x0403 && (pid == 0x6001 || pid == 0x6010 || pid == 0x6011 || pid == 0x6014 || pid == 0x6015) {
        return true;
    }
    // ESP32-S2/S3 native USB
    if vid == 0x303A { return true; }
    false
}
```

#### 3. WiFi 配置流程
```typescript
const configureWifi = useCallback(async () => {
  if (!wifiConfigPort || !wifiSsid) return;
  setConfiguringWifi(true);
  try {
    const result = await invoke<string>("configure_esp32_wifi", {
      port: wifiConfigPort,
      ssid: wifiSsid,
      password: wifiPassword,
    });
    setWifiResult(result);
  } catch (err) {
    setWifiResult(`Error: ${err instanceof Error ? err.message : String(err)}`);
  }
}, [wifiConfigPort, wifiSsid, wifiPassword]);
```

**后端对应命令**: `discovery::configure_esp32_wifi` (discovery.rs:419)

**串口协议实现** (discovery.rs:439):
```rust
// 尝试多种命令格式以兼容不同固件版本
let commands = [
    format!("wifi_config {} {}\r\n", ssid, password),
    format!("wifi {} {}\r\n", ssid, password),
    format!("set ssid {}\r\n", ssid),
];

for cmd in &commands {
    serial.write_all(cmd.as_bytes())?;
    serial.flush()?;
    std::thread::sleep(Duration::from_millis(500));
    
    // 检查成功响应
    if text.to_lowercase().contains("ok")
        || text.to_lowercase().contains("saved")
        || text.to_lowercase().contains("configured") {
        return Ok(format!("WiFi configured! Response: {}", text.trim()));
    }
}

// 发送重启命令
let _ = serial.write_all(b"reboot\r\n");
```

#### 4. 手动添加节点
```typescript
const addManualNode = useCallback(async () => {
  if (!manualIp.trim()) return;
  const newNode: DiscoveredNode = {
    ip: manualIp.trim(),
    mac: manualMac.trim() || null,
    hostname: null,
    node_id: 0,
    firmware_version: null,
    health: "unknown",
    last_seen: new Date().toISOString(),
    chip: "esp32",
    mesh_role: "node",
    discovery_method: "manual",
    // ... 其他字段为 null
  };
  // 去重添加（基于 IP）
  setNodes((prev) => [...prev.filter((n) => n.ip !== newNode.ip), newNode]);
}, [manualIp, manualMac]);
```

#### 5. 节点过滤和搜索
```typescript
const filteredNodes = nodes.filter((node) => {
  if (filterOnline && node.health !== "online") return false;
  if (searchQuery) {
    const q = searchQuery.toLowerCase();
    return (
      node.ip.toLowerCase().includes(q) ||
      (node.mac?.toLowerCase().includes(q) ?? false) ||
      (node.hostname?.toLowerCase().includes(q) ?? false) ||
      (node.friendly_name?.toLowerCase().includes(q) ?? false)
    );
  }
  return true;
});
```

---

## 关键代码路径与文件引用

### 前端文件
- **当前文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/pages/NetworkDiscovery.tsx`
- **类型定义**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/types.ts`
- **状态徽章**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/components/StatusBadge.tsx`

### 后端文件
- **发现命令**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/discovery.rs`
- **节点领域模型**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/domain/node.rs`
- **应用状态**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/state.rs`

### Tauri 命令注册
在 `lib.rs` 中注册：
```rust
.invoke_handler(tauri::generate_handler![
    discovery::discover_nodes,
    discovery::list_serial_ports,
    discovery::configure_esp32_wifi,
    // ...
])
```

---

## 依赖与外部交互

### NPM 依赖
| 包名 | 用途 |
|------|------|
| `@tauri-apps/api/core` | `invoke` API |
| `react` | UI 组件框架 |

### Tauri 命令
| 命令名 | 参数 | 返回值 | 说明 |
|--------|------|--------|------|
| `discover_nodes` | timeoutMs | `DiscoveredNode[]` | 网络发现 |
| `list_serial_ports` | - | `SerialPortInfo[]` | 串口列表 |
| `configure_esp32_wifi` | port, ssid, password | `string` | WiFi 配置 |

### 外部工具依赖
- **串口访问**: 需要系统权限访问串口设备
  - Linux: 用户需在 `dialout` 组
  - macOS: 需要驱动（CH340/CP2102）
  - Windows: 需要驱动程序

---

## 风险、边界与改进建议

### 已知风险

1. **网络发现依赖**
   - mDNS 需要 Bonjour/Avahi 服务
   - UDP 广播可能被防火墙阻止
   - 某些网络环境（企业网）可能限制广播

2. **串口权限**
   - Linux/macOS 需要正确的用户组权限
   - 串口被其他程序占用时无法访问

3. **WiFi 配置兼容性**
   - 不同固件版本使用不同的命令格式
   - 当前实现尝试多种格式但仍可能失败
   - 没有反馈确认设备是否成功连接 WiFi

4. **状态同步**
   - 节点状态不会自动更新
   - 需要手动刷新才能获取最新状态

### 边界情况

1. **空网络**: 显示引导提示，检测 USB 设备并提示切换标签页
2. **大量节点**: 使用 CSS Grid 自适应布局，支持滚动
3. **重复节点**: 基于 MAC 地址去重，相同 IP 更新信息
4. **无效输入**: IP/MAC 格式验证依赖后端或设备响应

### 改进建议

1. **实时状态更新**
   - 使用 WebSocket 或轮询自动更新节点状态
   - 显示节点上线/离线时间线

2. **WiFi 配置增强**
   - 添加 WiFi 扫描功能（列出可用网络）
   - 配置后主动验证连接状态
   - 支持企业级 WiFi（WPA2-Enterprise）

3. **批量操作**
   - 批量选择节点进行 OTA 更新
   - 批量配置 WiFi
   - 批量重启

4. **节点管理**
   - 编辑节点友好名称和备注
   - 节点分组/标签
   - 导出节点列表

5. **发现机制扩展**
   - 支持蓝牙发现（BLE）
   - 支持以太网设备发现
   - 自定义发现端口配置

6. **UI/UX 改进**
   - 节点卡片显示更多实时信息（RSSI、数据速率）
   - 添加网络拓扑图（与 MeshView 集成）
   - 深色/浅色主题切换

7. **错误处理**
   - 更详细的错误分类和提示
   - 重试机制（自动重试失败的操作）
   - 操作日志记录

8. **安全性**
   - WiFi 密码加密存储
   - 串口访问权限确认
   - 网络发现白名单
