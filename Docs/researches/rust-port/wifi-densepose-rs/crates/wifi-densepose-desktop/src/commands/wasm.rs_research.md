# wasm.rs 深度研究文档

## 1. 场景与职责

`wasm.rs` 是 RuView WiFi DensePose 桌面应用的 WebAssembly 模块管理模块，负责与 ESP32 节点上的 WASM 运行时交互。该模块支持上传、控制、监控 WASM 模块，实现边缘计算能力的动态扩展。

**核心职责：**
- 列出节点上已加载的 WASM 模块
- 上传新的 WASM 模块到节点
- 控制模块生命周期（启动、停止、卸载、重启）
- 获取模块详细信息和运行时统计
- 检测节点 WASM 支持能力

**使用场景：**
- 部署自定义边缘计算逻辑
- 更新现场设备的算法模块
- 监控 WASM 运行时资源使用
- 验证节点 WASM 兼容性

---

## 2. 功能点目的

### 2.1 模块列表 (`wasm_list`)

**目的：** 获取节点上所有 WASM 模块的概览信息。

**返回信息：**
- 模块 ID 和名称
- 大小和状态
- SHA-256 哈希
- 加载时间
- 内存和 CPU 使用
- 执行次数

### 2.2 模块上传 (`wasm_upload`)

**目的：** 将 WASM 文件部署到指定节点。

**流程：**
1. 读取并验证 WASM 文件（魔数检查）
2. 计算 SHA-256 哈希
3. POST multipart/form-data 到节点
4. 返回分配的模块 ID

### 2.3 模块控制 (`wasm_control`)

**目的：** 管理模块运行状态。

**支持操作：**
| 操作 | 说明 |
|------|------|
| `start` | 启动模块执行 |
| `stop` | 暂停模块执行 |
| `unload` | 从内存卸载模块 |
| `restart` | 停止后重新启动 |

### 2.4 模块信息 (`wasm_info`)

**目的：** 获取模块详细信息，包括导入/导出接口。

### 2.5 运行时统计 (`wasm_stats`)

**目的：** 获取节点 WASM 运行时的整体统计信息。

### 2.6 支持检测 (`check_wasm_support`)

**目的：** 预检查节点是否支持 WASM 及能力限制。

---

## 3. 具体技术实现

### 3.1 WASM 验证

**魔数检查（行 62-65）：**
```rust
// Validate WASM magic bytes
if wasm_data.len() < 4 || &wasm_data[0..4] != b"\0asm" {
    return Err("Invalid WASM file: missing magic bytes".into());
}
```

**WASM 格式：**
- 魔数：`\0asm`（4 字节）
- 版本：紧随其后的 4 字节（通常为 1）

### 3.2 模块上传

**实现（行 46-125）：**
```rust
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
    
    // 2. 验证魔数
    if wasm_data.len() < 4 || &wasm_data[0..4] != b"\0asm" {
        return Err("Invalid WASM file: missing magic bytes".into());
    }
    
    // 3. 计算 SHA-256
    let mut hasher = Sha256::new();
    hasher.update(&wasm_data);
    let wasm_hash = hex::encode(hasher.finalize());
    
    // 4. 提取模块名
    let name = module_name.unwrap_or_else(|| {
        std::path::Path::new(&wasm_path)
            .file_stem()
            .and_then(|s| s.to_str())
            .unwrap_or("module")
            .to_string()
    });
    
    // 5. 构建 multipart 请求
    let wasm_part = Part::bytes(wasm_data)
        .file_name(format!("{}.wasm", name))
        .mime_str("application/wasm")?;
    
    let form = Form::new()
        .part("wasm", wasm_part)
        .text("name", name.clone())
        .text("sha256", wasm_hash.clone())
        .text("size", wasm_size.to_string())
        .text("auto_start", auto_start.unwrap_or(false).to_string());
    
    // 6. 发送请求
    let url = format!("http://{}:{}/wasm/upload", node_ip, WASM_PORT);
    let response = client.post(&url)
        .multipart(form)
        .send()
        .await?;
    
    // 7. 解析响应
    let upload_response: WasmUploadResponse = response.json().await?;
    
    Ok(WasmUploadResult {
        success: true,
        module_id: upload_response.module_id,
        message: format!("Module '{}' uploaded successfully", name),
        sha256: Some(wasm_hash),
    })
}
```

### 3.3 模块控制

**实现（行 134-178）：**
```rust
pub async fn wasm_control(
    node_ip: String,
    module_id: String,
    action: String,
) -> Result<WasmControlResult, String> {
    // 验证操作
    let valid_actions = ["start", "stop", "unload", "restart"];
    if !valid_actions.contains(&action.as_str()) {
        return Err(format!("Invalid action '{}'", action));
    }
    
    let client = reqwest::Client::builder()
        .timeout(Duration::from_secs(WASM_TIMEOUT_SECS))
        .build()?;
    
    let url = format!(
        "http://{}:{}/wasm/{}/{}",
        node_ip, WASM_PORT, module_id, action
    );
    
    let response = client.post(&url).send().await?;
    
    if !response.status().is_success() {
        let body = response.text().await.unwrap_or_default();
        return Err(format!("WASM {} failed: {}", action, body));
    }
    
    Ok(WasmControlResult {
        success: true,
        module_id,
        action,
        message: "Operation completed successfully".into(),
    })
}
```

### 3.4 运行时统计

**数据结构（行 328-336）：**
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct WasmRuntimeStats {
    pub total_modules: u8,       // 总模块数
    pub running_modules: u8,     // 运行中模块数
    pub memory_used_kb: u32,     // 已用内存（KB）
    pub memory_limit_kb: u32,    // 内存限制（KB）
    pub total_executions: u64,   // 总执行次数
    pub errors: u64,             // 错误次数
}
```

### 3.5 能力检测

**实现（行 231-277）：**
```rust
pub async fn check_wasm_support(node_ip: String) -> Result<WasmSupportInfo, String> {
    let client = reqwest::Client::builder()
        .timeout(Duration::from_secs(5))
        .build()?;
    
    let url = format!("http://{}:{}/wasm/info", node_ip, WASM_PORT);
    
    match client.get(&url).send().await {
        Ok(response) if response.status().is_success() => {
            let body = response.text().await.unwrap_or_default();
            let info = serde_json::from_str::<serde_json::Value>(&body).ok();
            
            Ok(WasmSupportInfo {
                supported: true,
                max_modules: info.as_ref()
                    .and_then(|v| v.get("max_modules").and_then(|v| v.as_u64()))
                    .map(|v| v as u8),
                memory_limit_kb: info.as_ref()
                    .and_then(|v| v.get("memory_limit_kb").and_then(|v| v.as_u64()))
                    .map(|v| v as u32),
                verify_signatures: info.as_ref()
                    .and_then(|v| v.get("verify_signatures").and_then(|v| v.as_bool()))
                    .unwrap_or(false),
            })
        }
        Ok(response) if response.status() == reqwest::StatusCode::NOT_FOUND => {
            Ok(WasmSupportInfo {
                supported: false,
                max_modules: None,
                memory_limit_kb: None,
                verify_signatures: false,
            })
        }
        _ => Ok(WasmSupportInfo { supported: false, ... }),
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/
├── commands/
│   ├── wasm.rs               # 本文件
│   ├── mod.rs                # 模块导出
│   └── ...
├── domain/
│   └── node.rs               # NodeCapabilities (wasm flag)
├── state.rs                  # AppState
└── lib.rs                    # Tauri 命令注册
```

### 4.2 类型依赖

| 类型 | 来源文件 | 用途 |
|------|----------|------|
| `NodeCapabilities` | `domain/node.rs` | 节点能力标志（wasm）|
| `AppState` | `state.rs` | 全局应用状态 |

### 4.3 命令注册

**lib.rs 注册位置（行 27-33）：**
```rust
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

---

## 5. 依赖与外部交互

### 5.1 外部 crate 依赖

| Crate | 版本 | 用途 |
|-------|------|------|
| `reqwest` | 0.12 | HTTP 客户端 |
| `sha2` | 0.10 | SHA-256 哈希计算 |
| `hex` | 0.4 | 十六进制编码 |

### 5.2 HTTP API 契约

**模块列表：**
```http
GET http://<node_ip>:8033/wasm/list
Response: [WasmModuleInfo]
```

**模块上传：**
```http
POST http://<node_ip>:8033/wasm/upload
Content-Type: multipart/form-data

wasm: <binary>
name: <module_name>
sha256: <hash>
size: <bytes>
auto_start: <true|false>

Response: {"module_id": "<id>"}
```

**模块控制：**
```http
POST http://<node_ip>:8033/wasm/<module_id>/<start|stop|unload|restart>
```

**模块信息：**
```http
GET http://<node_ip>:8033/wasm/<module_id>
Response: WasmModuleDetail
```

**运行时统计：**
```http
GET http://<node_ip>:8033/wasm/stats
Response: WasmRuntimeStats
```

**能力信息：**
```http
GET http://<node_ip>:8033/wasm/info
Response: {"max_modules": 8, "memory_limit_kb": 512, "verify_signatures": true}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **WASM 验证有限**
   - 风险：仅检查魔数，不验证完整格式
   - 位置：行 62-65
   - 缓解：依赖设备端验证

2. **大文件内存占用**
   - 风险：WASM 文件完全读入内存
   - 位置：行 56-58
   - 缓解：使用流式上传

3. **无签名验证**
   - 风险：恶意 WASM 模块可能被上传
   - 位置：行 46-125
   - 缓解：设备端可选择性验证

4. **操作幂等性**
   - 风险：重复操作可能导致意外状态
   - 位置：行 134-178
   - 缓解：依赖设备端处理

### 6.2 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| 文件小于 4 字节 | 返回错误 | 行 63 |
| 无效魔数 | 返回错误 | 行 64 |
| 无效操作 | 返回错误 | 行 141-147 |
| 节点不支持 WASM | 返回 supported: false | 行 270-275 |
| 模块不存在 | HTTP 404 | 依赖设备端 |

### 6.3 改进建议

1. **完整 WASM 验证**
   ```rust
   // 建议：使用 wasmparser 验证模块
   use wasmparser::{Validator, WasmFeatures};
   
   fn validate_wasm(data: &[u8]) -> Result<(), Error> {
       let mut validator = Validator::new_with_features(WasmFeatures::all());
       validator.validate_all(data)?;
       Ok(())
   }
   ```

2. **流式上传**
   ```rust
   // 建议：大文件流式传输
   let file = tokio::fs::File::open(&wasm_path).await?;
   let stream = tokio_util::codec::FramedRead::new(file, BytesCodec::new());
   let wasm_part = Part::stream(stream)
       .file_name(format!("{}.wasm", name))
       .mime_str("application/wasm")?;
   ```

3. **模块签名验证**
   ```rust
   // 建议：上传前本地验证签名
   pub async fn wasm_upload_verified(
       node_ip: String,
       wasm_path: String,
       public_key: &[u8],
       signature: &[u8],
   ) -> Result<WasmUploadResult, String> {
       let wasm_data = fs::read(&wasm_path)?;
       
       // 验证 Ed25519 签名
       use ed25519_dalek::{PublicKey, Signature, Verifier};
       let pub_key = PublicKey::from_bytes(public_key)?;
       let sig = Signature::from_bytes(signature)?;
       pub_key.verify(&wasm_data, &sig)?;
       
       // 继续上传
       wasm_upload(node_ip, wasm_path, None, None).await
   }
   ```

4. **批量操作**
   ```rust
   // 建议：批量上传/控制
   pub async fn wasm_batch_upload(
       node_ips: Vec<String>,
       wasm_path: String,
       max_concurrent: usize,
   ) -> Result<Vec<WasmUploadResult>, String> {
       // 类似 batch_ota_update 的实现
   }
   ```

5. **模块依赖管理**
   ```rust
   // 建议：支持模块依赖声明和自动部署
   #[derive(Debug, Clone, Serialize, Deserialize)]
   pub struct WasmModuleManifest {
       pub name: String,
       pub version: String,
       pub dependencies: Vec<WasmDependency>,
       pub exports: Vec<String>,
   }
   
   pub async fn wasm_deploy_stack(
       node_ip: String,
       manifest: WasmModuleManifest,
   ) -> Result<(), String> {
       // 按依赖顺序部署模块栈
   }
   ```

6. **执行监控**
   ```rust
   // 建议：实时流式监控模块输出
   pub async fn wasm_logs(
       node_ip: String,
       module_id: String,
       app: AppHandle,
   ) -> Result<(), String> {
       let url = format!("http://{}:{}/wasm/{}/logs", node_ip, WASM_PORT, module_id);
       let response = client.get(&url).send().await?;
       let mut stream = response.bytes_stream();
       
       while let Some(chunk) = stream.next().await {
           let log_line = String::from_utf8_lossy(&chunk?);
           app.emit("wasm-log", WasmLogEvent {
               node_ip: node_ip.clone(),
               module_id: module_id.clone(),
               line: log_line.to_string(),
           })?;
       }
       Ok(())
   }
   ```

### 6.4 安全考虑

1. **WASM 沙箱逃逸**
   - 风险：恶意 WASM 可能利用运行时漏洞
   - 建议：设备端使用成熟的沙箱（如 Wasmtime）

2. **资源耗尽**
   - 风险：WASM 模块占用过多内存/CPU
   - 建议：严格的资源限制和监控

3. **供应链攻击**
   - 风险：依赖的 WASM 模块被篡改
   - 建议：强制签名验证和审计日志
