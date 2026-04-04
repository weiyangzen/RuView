# provision.rs 深度研究文档

## 1. 场景与职责

`provision.rs` 是 RuView WiFi DensePose 桌面应用的设备配网模块，负责通过串口与 ESP32 设备进行底层配置交互。该模块实现了自定义的 NVS（Non-Volatile Storage）配置协议，支持设备初始化、配置读取和擦除等全生命周期管理。

**核心职责：**
- 向 ESP32 下发 NVS 配置（WiFi、TDM、阈值等参数）
- 读取设备当前 NVS 配置
- 擦除 NVS 分区恢复出厂设置
- 生成 Mesh 网络多节点配置
- 验证配置合法性

**使用场景：**
- 新设备首次配网
- 批量部署时统一配置
- 设备故障恢复
- Mesh 网络节点参数协调

---

## 2. 功能点目的

### 2.1 配置下发 (`provision_node`)

**目的：** 将完整的设备配置通过串口写入 ESP32 的 NVS 分区。

**协议流程：**
1. 验证配置合法性（TDM 时隙、信道列表等约束）
2. 序列化配置为 NVS 二进制格式
3. 计算 SHA-256 校验和（前 8 字节）
4. 打开串口并发送协议头（Magic + Version + Size）
5. 等待设备 ACK 确认
6. 分块发送配置数据（256 字节/块）
7. 发送校验和并等待确认

### 2.2 配置读取 (`read_nvs`)

**目的：** 读取设备当前 NVS 配置用于备份或克隆。

**协议流程：**
1. 发送读取命令 `RUVIEW_NVS_READ\n`
2. 读取 4 字节大小头
3. 读取指定长度的 NVS 数据
4. 反序列化为 `ProvisioningConfig`

### 2.3 配置擦除 (`erase_nvs`)

**目的：** 擦除 NVS 分区，使设备恢复出厂默认状态。

### 2.4 Mesh 配置生成 (`generate_mesh_configs`)

**目的：** 为 Mesh 网络中的多个节点生成协调的配置集合。

**生成规则：**
- 节点 ID：0 到 node_count-1
- TDM 时隙：与节点 ID 相同
- TDM 总数：node_count

---

## 3. 具体技术实现

### 3.1 NVS 序列化协议

**数据格式（行 249-342）：**
```
[key_len: u8][key: bytes][value_len: u16][value: bytes]...[0: u8]
```

**序列化实现：**
```rust
fn serialize_nvs_config(config: &ProvisioningConfig) -> Result<Vec<u8>, String> {
    let mut data = Vec::new();
    
    // 字符串类型字段
    fn write_str(data: &mut Vec<u8>, key: &str, value: &str) {
        data.push(key.len() as u8);
        data.extend_from_slice(key.as_bytes());
        data.extend_from_slice(&(value.len() as u16).to_le_bytes());
        data.extend_from_slice(value.as_bytes());
    }
    
    // u8 类型字段
    fn write_u8(data: &mut Vec<u8>, key: &str, value: u8) {
        data.push(key.len() as u8);
        data.extend_from_slice(key.as_bytes());
        data.extend_from_slice(&1u16.to_le_bytes());
        data.push(value);
    }
    
    // u16 类型字段
    fn write_u16(data: &mut Vec<u8>, key: &str, value: u16) {
        data.push(key.len() as u8);
        data.extend_from_slice(key.as_bytes());
        data.extend_from_slice(&2u16.to_le_bytes());
        data.extend_from_slice(&value.to_le_bytes());
    }
    
    // 序列化各字段
    if let Some(ref ssid) = config.wifi_ssid {
        write_str(&mut data, "wifi_ssid", ssid);
    }
    // ... 其他字段
    
    data.push(0); // 结束标记
    Ok(data)
}
```

**支持的配置字段：**
| 字段 | 键名 | 类型 | 说明 |
|------|------|------|------|
| WiFi SSID | `wifi_ssid` | string | 无线网络名称 |
| WiFi 密码 | `wifi_pass` | string | 无线网络密码 |
| 目标 IP | `target_ip` | string | 数据上报服务器地址 |
| 目标端口 | `target_port` | u16 | 数据上报服务器端口 |
| 节点 ID | `node_id` | u8 | Mesh 网络节点标识 |
| TDM 时隙 | `tdm_slot` | u8 | 时分复用时隙编号 |
| TDM 总数 | `tdm_total` | u8 | 时隙总数 |
| 边缘层级 | `edge_tier` | u8 | 边缘计算层级 |
| 存在阈值 | `presence_th` | u16 | 人体存在检测阈值 |
| 跌倒阈值 | `fall_th` | u16 | 跌倒检测阈值 |
| 生命体征窗口 | `vital_win` | u16 | 生命体征计算窗口 |
| 生命体征间隔 | `vital_int` | u16 | 生命体征上报间隔 |
| Top-K 计数 | `top_k` | u8 | 多人检测最大人数 |
| 跳频次数 | `hop_count` | u8 | 信道跳变次数 |
| 信道列表 | `channels` | string | 逗号分隔的信道号 |
| 电源占空比 | `power_duty` | u8 | 电源管理占空比 |
| WASM 最大模块数 | `wasm_max` | u8 | 最大 WASM 模块数 |
| WASM 验证 | `wasm_verify` | u8 | 是否验证 WASM 签名 |
| OTA PSK | `ota_psk` | string | OTA 预共享密钥 |

### 3.2 配置反序列化

**实现（行 345-423）：**
```rust
fn deserialize_nvs_config(data: &[u8]) -> Result<ProvisioningConfig, String> {
    let mut config = ProvisioningConfig::default();
    let mut pos = 0;
    
    while pos < data.len() {
        let key_len = data[pos] as usize;
        pos += 1;
        
        if key_len == 0 { break; } // 结束标记
        
        let key = std::str::from_utf8(&data[pos..pos + key_len])?;
        pos += key_len;
        
        let value_len = u16::from_le_bytes([data[pos], data[pos + 1]]) as usize;
        pos += 2;
        
        let value_bytes = &data[pos..pos + value_len];
        pos += value_len;
        
        // 根据键名解析值
        match key {
            "wifi_ssid" => config.wifi_ssid = Some(String::from_utf8_lossy(value_bytes).to_string()),
            "target_port" if value_len == 2 => {
                config.target_port = Some(u16::from_le_bytes([value_bytes[0], value_bytes[1]]));
            }
            // ... 其他字段
            _ => {} // 忽略未知键
        }
    }
    
    Ok(config)
}
```

### 3.3 配置验证

**验证规则（`ProvisioningConfig::validate`）：**
```rust
pub fn validate(&self) -> Result<(), String> {
    // TDM 时隙必须小于总数
    if let (Some(slot), Some(total)) = (self.tdm_slot, self.tdm_total) {
        if slot >= total {
            return Err(format!("tdm_slot ({}) must be less than tdm_total ({})", slot, total));
        }
    }
    
    // 信道列表长度必须等于跳频次数
    if let (Some(ref channels), Some(hops)) = (&self.channel_list, self.hop_count) {
        if channels.len() != hops as usize {
            return Err(format!("channel_list length ({}) must equal hop_count ({})", ...));
        }
    }
    
    // 电源占空比必须在 10-100 范围内
    if let Some(duty) = self.power_duty {
        if !(10..=100).contains(&duty) {
            return Err(format!("power_duty ({}) must be between 10 and 100", duty));
        }
    }
    
    Ok(())
}
```

### 3.4 串口通信协议

**协议头结构（行 426-439）：**
```rust
#[repr(C, packed)]
struct ProvisionHeader {
    magic: [u8; 10],      // "RUVIEW_NVS"
    version: u8,          // 协议版本（当前为 1）
    size: u32,            // NVS 数据大小（小端序）
}

fn bincode_header(header: &ProvisionHeader) -> Vec<u8> {
    let mut bytes = Vec::with_capacity(15);
    bytes.extend_from_slice(&header.magic);
    bytes.push(header.version);
    bytes.extend_from_slice(&header.size.to_le_bytes());
    bytes
}
```

**通信流程（行 30-117）：**
```rust
pub async fn provision_node(port: String, config: ProvisioningConfig) -> Result<ProvisionResult, String> {
    // 1. 验证配置
    config.validate()?;
    
    // 2. 序列化配置
    let nvs_data = serialize_nvs_config(&config)?;
    let checksum = calculate_checksum(&nvs_data);
    
    // 3. 打开串口
    let port_settings = tokio_serial::SerialPortBuilderExt::open_native_async(...)?;
    let (mut reader, mut writer) = tokio::io::split(port_settings);
    
    // 4. 发送协议头
    let header = ProvisionHeader { ... };
    tokio::io::AsyncWriteExt::write_all(&mut writer, &bincode_header(&header)).await?;
    
    // 5. 等待 ACK
    let mut ack_buf = [0u8; 4];
    tokio::time::timeout(..., tokio::io::AsyncReadExt::read_exact(&mut reader, &mut ack_buf)).await?;
    if &ack_buf != b"ACK\n" { return Err(...); }
    
    // 6. 分块发送数据
    const CHUNK_SIZE: usize = 256;
    for chunk in nvs_data.chunks(CHUNK_SIZE) {
        tokio::io::AsyncWriteExt::write_all(&mut writer, chunk).await?;
        tokio::time::sleep(Duration::from_millis(10)).await; // 设备处理延迟
    }
    
    // 7. 发送校验和
    tokio::io::AsyncWriteExt::write_all(&mut writer, checksum.as_bytes()).await?;
    tokio::io::AsyncWriteExt::write_all(&mut writer, b"\n").await?;
    
    // 8. 等待确认
    // OK -> 成功, ERR -> 失败
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/
├── commands/
│   ├── provision.rs          # 本文件
│   ├── mod.rs                # 模块导出
│   └── ...
├── domain/
│   ├── config.rs             # ProvisioningConfig, MeshConfig
│   └── ...
├── state.rs                  # AppState
└── lib.rs                    # Tauri 命令注册
```

### 4.2 类型依赖

| 类型 | 来源文件 | 用途 |
|------|----------|------|
| `ProvisioningConfig` | `domain/config.rs` | NVS 配置数据结构 |
| `MeshConfig` | `domain/config.rs` | Mesh 网络配置 |
| `MeshNodeEntry` | `domain/config.rs` | Mesh 节点条目 |
| `AppState` | `state.rs` | 全局应用状态 |

### 4.3 命令注册

**lib.rs 注册位置（行 40-45）：**
```rust
.invoke_handler(tauri::generate_handler![
    provision::provision_node,
    provision::read_nvs,
    provision::erase_nvs,
    provision::validate_config,
    provision::generate_mesh_configs,
    // ...
])
```

---

## 5. 依赖与外部交互

### 5.1 外部 crate 依赖

| Crate | 版本 | 用途 |
|-------|------|------|
| `tokio-serial` | 5.4 | 异步串口通信 |
| `sha2` | 0.10 | SHA-256 校验和计算 |
| `hex` | 0.4 | 校验和十六进制编码 |

### 5.2 串口协议契约

**写入协议：**
```
Host -> Device: [RUVIEW_NVS][version: u8][size: u32le]
Device -> Host: "ACK\n"
Host -> Device: [nvs_data...]  (256 bytes/chunk)
Host -> Device: [checksum: hex][\n]
Device -> Host: "OK\n" | "ERR <message>\n"
```

**读取协议：**
```
Host -> Device: "RUVIEW_NVS_READ\n"
Device -> Host: [size: u32le]
Device -> Host: [nvs_data...]
```

**擦除协议：**
```
Host -> Device: "RUVIEW_NVS_ERASE\n"
Device -> Host: "OK\n" | "ERR <message>\n"
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **校验和截断**
   - 风险：仅使用 SHA-256 前 8 字节，碰撞概率增加
   - 位置：行 42-44
   - 缓解：8 字节在设备端验证场景下通常足够

2. **分块延迟累积**
   - 风险：每 256 字节 10ms 延迟，大配置可能较慢
   - 位置：行 85
   - 计算：4KB 配置 = 16 块 = 160ms 延迟

3. **串口缓冲区溢出**
   - 风险：快速发送可能超出设备接收缓冲区
   - 缓解：分块发送 + 延迟，但无流控确认

4. **协议版本兼容**
   - 风险：协议头版本固定为 1，未来扩展受限
   - 位置：行 57
   - 缓解：设备端可检查版本并拒绝不兼容请求

### 6.2 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| 配置大小 > 4KB | 无限制 | 行 145-147 仅在读取时检查 |
| 空配置 | 允许 | 仅发送结束标记 |
| 串口断开 | 返回错误 | 异步超时 |
| 设备无响应 | 5 秒超时 | 行 12 |
| Mesh 节点数 > 32 | 返回错误 | 行 225-227 |

### 6.3 改进建议

1. **压缩支持**
   ```rust
   // 建议：支持配置数据压缩
   fn serialize_nvs_config(config: &ProvisioningConfig, compress: bool) -> Result<Vec<u8>, String> {
       let data = serialize_fields(config)?;
       if compress {
           Ok(miniz_oxide::deflate::compress_to_vec(&data, 6))
       } else {
           Ok(data)
       }
   }
   ```

2. **增量更新**
   ```rust
   // 建议：仅发送变更的字段
   pub async fn provision_node_delta(
       port: String,
       current: ProvisioningConfig,
       target: ProvisioningConfig,
   ) -> Result<ProvisionResult, String> {
       let delta = current.diff(&target);
       let nvs_data = serialize_nvs_delta(&delta)?;
       // ...
   }
   ```

3. **批量配网优化**
   ```rust
   // 建议：并行配网多个设备
   pub async fn provision_mesh_nodes(
       entries: Vec<MeshNodeEntry>,
       base_config: ProvisioningConfig,
       max_concurrent: usize,
   ) -> Result<Vec<ProvisionResult>, String> {
       let configs = generate_mesh_configs(base_config, entries.len() as u8)?;
       // 使用 semaphore 限制并发
   }
   ```

4. **配置模板支持**
   ```rust
   // 建议：支持配置模板继承
   #[derive(Clone, Serialize, Deserialize)]
   pub struct ProvisioningTemplate {
       pub name: String,
       pub base: ProvisioningConfig,
       pub overrides: HashMap<String, ProvisioningConfig>,
   }
   ```

5. **配置加密**
   ```rust
   // 建议：敏感字段加密传输
   fn serialize_nvs_config_encrypted(
       config: &ProvisioningConfig,
       key: &[u8],
   ) -> Result<Vec<u8>, String> {
       let mut data = serialize_nvs_config(config)?;
       // 使用 AES-GCM 加密敏感字段
       encrypt_sensitive_fields(&mut data, key)?;
       Ok(data)
   }
   ```

6. **增强校验**
   ```rust
   // 建议：设备端回显校验
   tokio::io::AsyncWriteExt::write_all(&mut writer, b"ECHO\n").await?;
   // 读取回显数据与发送数据比对
   ```

### 6.4 安全考虑

1. **WiFi 密码明文存储**
   - 当前：密码以明文形式序列化
   - 建议：使用设备公钥加密敏感字段

2. **OTA PSK 泄露**
   - 当前：PSK 包含在配置中
   - 建议：单独的安全通道下发

3. **串口访问权限**
   - 风险：物理串口访问可读取/修改配置
   - 建议：配置读取需要认证（如按钮确认）
