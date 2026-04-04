# ota.rs 深度研究文档

## 1. 场景与职责

`ota.rs` 是 RuView WiFi DensePose 桌面应用的空中固件更新（Over-The-Air）模块，负责通过网络将固件推送到已部署的 ESP32 节点。该模块支持单节点更新和批量滚动更新，是设备运维的核心工具。

**核心职责：**
- 单节点 OTA 固件推送
- 批量节点的滚动更新策略（串行/并行/TDM 安全）
- OTA 端点健康检查
- 重启确认和状态跟踪

**使用场景：**
- 现场设备固件升级
- 批量部署后的统一更新
- 紧急安全补丁推送
- 灰度发布验证

---

## 2. 功能点目的

### 2.1 单节点 OTA (`ota_update`)

**目的：** 向单个 ESP32 节点推送固件并确认重启成功。

**协议流程：**
1. 读取固件文件并计算 SHA-256
2. 使用 PSK 计算 HMAC-SHA256 签名（如提供）
3. POST multipart/form-data 到 `http://<node_ip>:8032/ota/upload`
4. 等待设备重启并重新上线
5. 返回更新结果和耗时

### 2.2 批量 OTA (`batch_ota_update`)

**目的：** 协调多个节点的更新，支持不同策略。

**更新策略：**
| 策略 | 说明 | 适用场景 |
|------|------|----------|
| `sequential` | 单节点依次更新 | 保守更新，最小化网络负载 |
| `parallel` | 多节点并行（受 max_concurrent 限制） | 快速更新，可控并发 |
| `tdm_safe` | 尊重 TDM 时隙避免同时重启 | 保持网络覆盖连续性 |

### 2.3 端点检查 (`check_ota_endpoint`)

**目的：** 预检查节点 OTA 服务可用性和当前版本。

---

## 3. 具体技术实现

### 3.1 OTA 协议实现

**常量定义（行 11-18）：**
```rust
const OTA_PORT: u16 = 8032;
const OTA_PATH: &str = "/ota/upload";
const OTA_TIMEOUT_SECS: u64 = 120;
type HmacSha256 = Hmac<Sha256>;
```

**单节点更新流程（行 31-171）：**
```rust
pub async fn ota_update(
    app: AppHandle,
    node_ip: String,
    firmware_path: String,
    psk: Option<String>,
) -> Result<OtaResult, String> {
    // 1. 读取固件
    let mut file = File::open(&firmware_path)?;
    let mut firmware_data = Vec::new();
    file.read_to_end(&mut firmware_data)?;
    
    // 2. 计算 SHA-256
    let mut hasher = Sha256::new();
    hasher.update(&firmware_data);
    let firmware_hash = hex::encode(hasher.finalize());
    
    // 3. 计算 HMAC（如提供 PSK）
    let signature = if let Some(ref key) = psk {
        let mut mac = HmacSha256::new_from_slice(key.as_bytes())?;
        mac.update(&firmware_data);
        Some(hex::encode(mac.finalize().into_bytes()))
    } else { None };
    
    // 4. 构建 multipart 请求
    let firmware_part = Part::bytes(firmware_data)
        .file_name("firmware.bin")
        .mime_str("application/octet-stream")?;
    
    let form = Form::new()
        .part("firmware", firmware_part)
        .text("sha256", firmware_hash.clone())
        .text("size", firmware_size.to_string());
    
    // 5. 发送请求
    let mut request = client.post(&url).multipart(form);
    if let Some(ref sig) = signature {
        request = request.header("X-OTA-Signature", sig);
    }
    request = request.header("X-OTA-SHA256", &firmware_hash);
    
    // 6. 等待重启确认
    let reboot_ok = wait_for_reboot(&client, &node_ip, Duration::from_secs(30)).await;
}
```

### 3.2 批量更新实现

**并行策略（行 206-256）：**
```rust
"parallel" => {
    let semaphore = std::sync::Arc::new(tokio::sync::Semaphore::new(max_concurrent));
    let firmware_path = std::sync::Arc::new(firmware_path);
    let psk = std::sync::Arc::new(psk);
    let app = std::sync::Arc::new(app.clone());
    
    let tasks: Vec<_> = node_ips.into_iter().map(|ip| {
        let sem = semaphore.clone();
        let fw_path = firmware_path.clone();
        let psk_clone = psk.clone();
        let app_clone = app.clone();
        
        async move {
            let _permit = sem.acquire().await.unwrap();
            ota_update((*app_clone).clone(), ip, (*fw_path).clone(), (*psk_clone).clone()).await
        }
    }).collect();
    
    let task_results = futures::future::join_all(tasks).await;
    // 聚合结果
}
```

**串行策略（行 257-294）：**
```rust
_ => {
    // Sequential execution (default)
    for ip in node_ips {
        // 发射进度事件
        app.emit("batch-ota-progress", BatchOtaProgress { ... });
        
        match ota_update(app.clone(), ip.clone(), ...).await {
            Ok(r) => { /* 统计成功/失败 */ }
            Err(e) => { /* 记录错误 */ }
        }
    }
}
```

### 3.3 重启等待机制

**实现（行 361-379）：**
```rust
async fn wait_for_reboot(client: &reqwest::Client, node_ip: &str, timeout: Duration) -> bool {
    let url = format!("http://{}:{}/ota/status", node_ip, OTA_PORT);
    
    // 先等待设备下线
    tokio::time::sleep(Duration::from_secs(2)).await;
    
    // 轮询等待上线
    while start.elapsed() < timeout {
        if let Ok(response) = client.get(&url).send().await {
            if response.status().is_success() {
                return true;
            }
        }
        tokio::time::sleep(Duration::from_millis(500)).await;
    }
    false
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/
├── commands/
│   ├── ota.rs                # 本文件
│   ├── mod.rs                # 模块导出
│   └── ...
├── domain/
│   └── firmware.rs           # OtaPhase, OtaSession, BatchOtaSession
├── state.rs                  # AppState, OtaState, OtaUpdateTracker
└── lib.rs                    # Tauri 命令注册
```

### 4.2 类型依赖

| 类型 | 来源文件 | 用途 |
|------|----------|------|
| `AppState` | `state.rs` | 全局应用状态 |
| `OtaState` | `state.rs` | OTA 更新跟踪 |
| `OtaUpdateTracker` | `state.rs` | 单个更新跟踪 |
| `OtaPhase` | `domain/firmware.rs` | OTA 阶段枚举 |
| `OtaSession` | `domain/firmware.rs` | OTA 会话聚合 |
| `BatchOtaSession` | `domain/firmware.rs` | 批量 OTA 会话 |
| `OtaStrategy` | `domain/firmware.rs` | 更新策略枚举 |

### 4.3 命令注册

**lib.rs 注册位置（行 23-26）：**
```rust
.invoke_handler(tauri::generate_handler![
    ota::ota_update,
    ota::batch_ota_update,
    ota::check_ota_endpoint,
    // ...
])
```

### 4.4 Tauri 事件

| 事件名称 | 发射位置 | 说明 |
|----------|----------|------|
| `ota-progress` | 行 40-45, 73-78, 128-133, 141-145, 156-161 | 单节点 OTA 进度 |
| `batch-ota-progress` | 行 193-199, 260-267, 299-305 | 批量 OTA 进度 |

---

## 5. 依赖与外部交互

### 5.1 外部 crate 依赖

| Crate | 版本 | 用途 |
|-------|------|------|
| `reqwest` | 0.12 | HTTP 客户端 |
| `sha2` | 0.10 | SHA-256 哈希计算 |
| `hmac` | 0.12 | HMAC-SHA256 签名 |
| `hex` | 0.4 | 十六进制编码 |
| `futures` | 0.3 | 批量操作并发 |

### 5.2 HTTP API 契约

**上传端点：**
```http
POST http://<node_ip>:8032/ota/upload
Content-Type: multipart/form-data
X-OTA-SHA256: <firmware_hash>
X-OTA-Signature: <hmac_signature>  # 可选

------form-data-boundary
Content-Disposition: form-data; name="firmware"; filename="firmware.bin"
Content-Type: application/octet-stream

<binary_firmware_data>
------form-data-boundary
Content-Disposition: form-data; name="sha256"

<firmware_hash>
------form-data-boundary
Content-Disposition: form-data; name="size"

<firmware_size>
------form-data-boundary--
```

**状态端点：**
```http
GET http://<node_ip>:8032/ota/status

Response:
{
  "version": "0.3.0",
  "status": "idle|updating|rebooting"
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **PSK 泄露**
   - 风险：PSK 通过函数参数传递，可能在日志中泄露
   - 位置：行 31, 63
   - 缓解：使用 `secrecy::SecretString` 包装敏感数据

2. **并发限制不足**
   - 风险：`max_concurrent` 过大可能导致网络拥塞
   - 位置：行 191
   - 缓解：默认值 1，但无上限检查

3. **重启检测不可靠**
   - 风险：设备可能在 30 秒内无法恢复上线
   - 位置：行 136, 361-379
   - 缓解：返回警告而非错误，但用户可能忽略

4. **内存占用**
   - 风险：大固件文件完全读入内存
   - 位置：行 51-53
   - 缓解：使用流式上传（reqwest 支持）

### 6.2 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| 固件文件不存在 | 返回错误 | 行 48-49 |
| 空节点列表 | 正常返回（0 完成 0 失败） | 无特殊检查 |
| PSK 无效 | HMAC 初始化错误 | 行 64-65 |
| HTTP 超时 | 120 秒 | 行 18 |
| 重启超时 | 30 秒 | 行 136 |

### 6.3 改进建议

1. **流式固件上传**
   ```rust
   // 建议：避免完全读入内存
   let file = tokio::fs::File::open(&firmware_path).await?;
   let stream = tokio_util::codec::FramedRead::new(file, BytesCodec::new());
   let firmware_part = Part::stream(stream)
       .file_name("firmware.bin")
       .mime_str("application/octet-stream")?;
   ```

2. **增强重启检测**
   ```rust
   // 建议：检测版本变化确认更新成功
   async fn wait_for_reboot_with_version(
       client: &reqwest::Client,
       node_ip: &str,
       expected_version: &str,
       timeout: Duration,
   ) -> Result<bool, Error> {
       // 等待状态端点返回新版本
   }
   ```

3. **断点续传**
   ```rust
   // 建议：支持部分上传恢复
   pub async fn ota_update_resume(
       node_ip: String,
       firmware_path: String,
       resume_offset: u64,  // 从指定偏移恢复
   ) -> Result<OtaResult, String> { ... }
   ```

4. **TDM 安全策略实现**
   ```rust
   // 建议：实现真正的 TDM 安全策略
   "tdm_safe" => {
       // 按 TDM 时隙分组节点
       // 每组内并行，组间串行
       let slots: HashMap<u8, Vec<String>> = group_by_tdm_slot(node_ips);
       for (slot, ips) in slots {
           // 并行更新同组节点
           update_parallel(ips, max_concurrent).await?;
           // 等待该组完全重启
           wait_for_all_reboot(&ips).await?;
       }
   }
   ```

5. **回滚机制**
   ```rust
   // 建议：更新失败自动回滚到上一版本
   pub async fn ota_update_with_rollback(
       node_ip: String,
       firmware_path: String,
       rollback_on_failure: bool,
   ) -> Result<OtaResult, String> {
       let previous_version = get_current_version(&node_ip).await?;
       match ota_update(...).await {
           Err(e) if rollback_on_failure => {
               trigger_rollback(&node_ip, &previous_version).await?;
               Err(e)
           }
           result => result
       }
   }
   ```

6. **进度细化**
   ```rust
   // 建议：基于字节数的精确进度
   let upload_progress = Arc::new(AtomicU64::new(0));
   let body = reqwest::Body::wrap_stream(
       firmware_stream.map(|chunk| {
           upload_progress.fetch_add(chunk.len() as u64, Ordering::SeqCst);
           Ok::<_, std::io::Error>(chunk)
       })
   );
   ```

### 6.4 安全考虑

1. **PSK 安全存储**
   - 当前：明文存储在设置中
   - 建议：使用系统密钥链（keyring crate）

2. **固件签名验证**
   - 当前：仅 HMAC 验证
   - 建议：支持 Ed25519 非对称签名

3. **HTTPS 支持**
   - 当前：明文 HTTP
   - 建议：支持自签名证书或 mTLS
