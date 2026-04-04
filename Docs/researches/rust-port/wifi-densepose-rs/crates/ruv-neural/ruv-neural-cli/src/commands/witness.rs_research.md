# witness.rs 深度研究文档

## 1. 场景与职责

`witness.rs` 是 rUv Neural CLI 的**能力见证验证命令模块**，实现了基于 Ed25519 数字签名的能力证明（Capability Attestation）系统。该模块用于生成和验证加密签名的能力声明包，确保软件功能的可信性和完整性。

### 核心职责
- 生成 Ed25519 签名的能力见证包（Witness Bundle）
- 验证能力见证包的签名和完整性
- 显示能力声明和验证结果
- 支持第三方审计和合规验证

### 在系统中的位置
```
[构建时/运行时] → attest_capabilities() → WitnessBundle::new() → 签名
                                                      ↓
                                              [JSON 导出]
                                                      ↓
[第三方验证] → witness.rs --verify → verify_digest() + verify()
```

### 应用场景
1. **软件发布**：生成签名证明包，声明软件能力
2. **合规审计**：第三方验证软件功能声明的真实性
3. **供应链安全**：验证软件未被篡改
4. **测试报告**：证明测试通过并生成可验证的报告

## 2. 功能点目的

### 2.1 能力见证生成模式
- **触发**：不指定 `--verify` 参数
- **流程**：
  1. 调用 `attest_capabilities()` 获取能力列表
  2. 创建 `WitnessBundle` 并签名
  3. 输出或保存 JSON 格式的见证包

**见证包内容**：
- 版本信息（witness format version）
- 时间戳（ISO 8601 / epoch）
- Git commit hash
- 工作空间版本
- 测试统计（总数/通过/失败）
- 能力声明列表
- 能力摘要的 SHA-256 哈希
- Ed25519 签名
- Ed25519 公钥

### 2.2 能力见证验证模式
- **触发**：`--verify <path>` 参数
- **流程**：
  1. 读取见证包 JSON
  2. 验证摘要完整性（`verify_digest`）
  3. 验证 Ed25519 签名（`verify`）
  4. 输出验证结果

**验证输出**：
- 版本、commit、测试统计
- 能力数量
- 公钥指纹（前 8 位 + 后 8 位）
- 摘要完整性检查结果
- 签名验证结果
- 最终裁决（PASS/FAIL）

### 2.3 能力声明矩阵
`attest_capabilities()` 返回 32 项能力声明，覆盖：

| Crate | 能力数量 | 主要类别 |
|-------|----------|----------|
| ruv-neural-core | 6 | 图类型、RVF 格式、嵌入、时间序列、图谱、见证 |
| ruv-neural-sensor | 5 | NV 钻石、OPM、EEG、质量监控、校准 |
| ruv-neural-signal | 4 | 希尔伯特变换、谱分析、连接度量、IIR 滤波 |
| ruv-neural-graph | 3 | 图构建、谱分析、图度量 |
| ruv-neural-mincut | 6 | Stoer-Wagner、谱二分、归一化割、Cheeger、动态割 |
| ruv-neural-embed | 4 | 谱嵌入、拓扑嵌入、Node2Vec、RVF 导出 |
| ruv-neural-memory | 2 | HNSW 索引、嵌入存储 |
| ruv-neural-decoder | 4 | KNN、阈值、转移、临床评分解码器 |
| ruv-neural-esp32 | 5 | ADC、TDM、数据包协议、多节点聚合、电源管理 |
| ruv-neural-viz | 1 | 导出格式 |
| ruv-neural-cli | 1 | 完整流程 |
| ruv-neural-wasm | 1 | WebAssembly 绑定 |

### 2.4 密码学安全
- **签名算法**：Ed25519（EdDSA 变体）
- **哈希算法**：SHA-256
- **密钥生成**：每次生成新的密钥对（OsRng）
- **签名内容**：能力列表的 SHA-256 哈希

## 3. 具体技术实现

### 3.1 主入口函数

```rust
pub fn run(
    output: Option<PathBuf>,
    verify: Option<PathBuf>,
) -> Result<(), Box<dyn std::error::Error>>
```

**双模式逻辑**：
```rust
if let Some(path) = verify {
    // 验证模式
    let json = std::fs::read_to_string(&path)?;
    let bundle: WitnessBundle = serde_json::from_str(&json)?;
    
    // 显示信息
    println!("=== rUv Neural — Witness Verification ===\n");
    println!("  Version:   {}", bundle.version);
    // ...
    
    // 验证
    let digest_ok = bundle.verify_digest();
    match bundle.verify() { ... }
    let verdict = match bundle.verify_full() { ... };
    
    if verdict == "FAIL" {
        std::process::exit(1);
    }
} else {
    // 生成模式
    let caps = attest_capabilities();
    let bundle = WitnessBundle::new(
        env!("CARGO_PKG_VERSION"),
        "0.1.0",
        333, 333, 0,  // 测试统计
        caps,
    );
    
    let json = serde_json::to_string_pretty(&bundle)?;
    // 输出或保存...
}
```

### 3.2 WitnessBundle 结构

```rust
pub struct WitnessBundle {
    pub version: String,              // "1.0.0"
    pub timestamp: String,            // "epoch:1234567890"
    pub commit: String,               // Git commit hash
    pub workspace_version: String,    // "0.1.0"
    pub total_tests: u32,
    pub tests_passed: u32,
    pub tests_failed: u32,
    pub capabilities: Vec<CapabilityAttestation>,
    pub capabilities_digest: String,  // SHA-256 hex
    pub signature: String,            // Ed25519 sig hex
    pub public_key: String,           // Ed25519 pubkey hex
}
```

### 3.3 签名流程

```rust
impl WitnessBundle {
    pub fn new(
        commit: &str,
        workspace_version: &str,
        total_tests: u32,
        tests_passed: u32,
        tests_failed: u32,
        capabilities: Vec<CapabilityAttestation>,
    ) -> Self {
        use ed25519_dalek::{Signer, SigningKey};
        use rand::rngs::OsRng;
        
        // 1. 序列化能力列表
        let caps_json = serde_json::to_string(&capabilities).unwrap_or_default();
        
        // 2. 计算 SHA-256 哈希
        let mut hasher = Sha256::new();
        hasher.update(caps_json.as_bytes());
        let digest = hasher.finalize();
        let digest_hex = hex_encode(&digest);
        
        // 3. 生成 Ed25519 密钥对
        let signing_key = SigningKey::generate(&mut OsRng);
        let signature = signing_key.sign(digest.as_slice());
        let public_key = signing_key.verifying_key();
        
        Self {
            version: "1.0.0".to_string(),
            timestamp: epoch_timestamp(),
            commit: commit.to_string(),
            workspace_version: workspace_version.to_string(),
            total_tests,
            tests_passed,
            tests_failed,
            capabilities,
            capabilities_digest: digest_hex,
            signature: hex_encode(signature.to_bytes().as_slice()),
            public_key: hex_encode(public_key.to_bytes().as_slice()),
        }
    }
}
```

### 3.4 验证流程

```rust
impl WitnessBundle {
    /// 验证 Ed25519 签名
    pub fn verify(&self) -> Result<bool, String> {
        use ed25519_dalek::{Signature, Verifier, VerifyingKey};
        
        // 解码 hex
        let pubkey_bytes = hex_decode(&self.public_key)?;
        let sig_bytes = hex_decode(&self.signature)?;
        let digest_bytes = hex_decode(&self.capabilities_digest)?;
        
        // 转换为固定长度数组
        let pubkey_arr: [u8; 32] = pubkey_bytes.try_into()
            .map_err(|_| "Public key must be 32 bytes".to_string())?;
        let sig_arr: [u8; 64] = sig_bytes.try_into()
            .map_err(|_| "Signature must be 64 bytes".to_string())?;
        
        // 验证
        let verifying_key = VerifyingKey::from_bytes(&pubkey_arr)
            .map_err(|e| format!("Invalid public key: {e}"))?;
        let signature = Signature::from_bytes(&sig_arr);
        
        Ok(verifying_key.verify(&digest_bytes, &signature).is_ok())
    }
    
    /// 验证摘要完整性
    pub fn verify_digest(&self) -> bool {
        let caps_json = serde_json::to_string(&self.capabilities).unwrap_or_default();
        let mut hasher = Sha256::new();
        hasher.update(caps_json.as_bytes());
        hex_encode(&hasher.finalize()) == self.capabilities_digest
    }
    
    /// 完整验证
    pub fn verify_full(&self) -> Result<bool, String> {
        if !self.verify_digest() {
            return Err("Capabilities digest mismatch".to_string());
        }
        self.verify()
    }
}
```

### 3.5 能力声明结构

```rust
pub struct CapabilityAttestation {
    pub crate_name: String,       // 提供能力的 crate
    pub capability: String,       // 能力描述
    pub evidence: String,         // 证明证据（测试名）
    pub source_hash: String,      // 源文件哈希（当前为空）
    pub status: String,           // "verified" 或 "unverified"
}
```

## 4. 关键代码路径与文件引用

### 4.1 直接依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `WitnessBundle` | `ruv_neural_core::witness` | 见证包类型定义 |
| `attest_capabilities` | `ruv_neural_core::witness` | 能力声明生成 |
| `ed25519_dalek` | 外部 crate | Ed25519 签名/验证 |
| `sha2` | 外部 crate | SHA-256 哈希 |
| `serde_json` | 外部 crate | JSON 序列化 |

### 4.2 调用链

```
main.rs (CLI 解析)
  └── commands::witness::run()
        ├── 验证模式:
        │     ├── std::fs::read_to_string()
        │     ├── serde_json::from_str() → WitnessBundle
        │     ├── bundle.verify_digest() → bool
        │     ├── bundle.verify() → Result<bool, String>
        │     └── bundle.verify_full() → Result<bool, String>
        └── 生成模式:
              ├── attest_capabilities() → Vec<CapabilityAttestation>
              ├── WitnessBundle::new() → 签名
              └── serde_json::to_string_pretty()
```

### 4.3 核心类型定义位置

**WitnessBundle 和 CapabilityAttestation** 定义在：
```
ruv-neural-core/src/witness.rs
```

**关键方法**：
- `WitnessBundle::new()` - 创建并签名
- `WitnessBundle::verify()` - 验证签名
- `WitnessBundle::verify_digest()` - 验证摘要
- `attest_capabilities()` - 生成能力矩阵

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 版本特性 | 用途 |
|-------|----------|------|
| `ed25519_dalek` | 签名、验证 | Ed25519 椭圆曲线签名 |
| `sha2` | Sha256 | SHA-256 哈希计算 |
| `rand` | rngs::OsRng | 密码学安全随机数生成 |
| `serde` | Serialize, Deserialize | 结构体序列化 |
| `serde_json` | JSON 支持 | JSON 格式处理 |

### 5.2 密码学安全说明

**Ed25519 特性**：
- 基于 Curve25519 椭圆曲线
- 快速签名和验证
- 短签名（64 字节）和公钥（32 字节）
- 确定性签名（无随机数重用风险）

**安全考虑**：
- 每次生成新密钥对，无前向保密问题
- 私钥在签名后立即丢弃
- 公钥嵌入见证包，无需外部证书

### 5.3 与 core crate 的交互

```rust
// ruv_neural_core::witness 模块
pub use ruv_neural_core::witness::{attest_capabilities, WitnessBundle};

// attest_capabilities() 返回预定义的能力矩阵
pub fn attest_capabilities() -> Vec<CapabilityAttestation> {
    vec![
        CapabilityAttestation {
            crate_name: "ruv-neural-core".into(),
            capability: "Brain graph types".into(),
            evidence: "tests::brain_graph_adjacency_matrix".into(),
            source_hash: "".into(),
            status: "verified".into(),
        },
        // ... 共 32 项
    ]
}
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **密钥管理**
   - **风险**：每次生成新密钥对，无法建立长期信任链
   - **影响**：每次见证使用不同公钥，无法追溯
   - **缓解**：当前设计用于单次证明，非持续身份
   - **建议**：支持外部签名密钥导入

2. **source_hash 为空**
   - **风险**：所有能力声明的 `source_hash` 字段为空字符串
   - **影响**：无法验证源代码完整性
   - **建议**：实现源代码哈希计算

3. **测试统计硬编码**
   - **风险**：`WitnessBundle::new` 的测试数为硬编码（333/333/0）
   - **影响**：可能与实际测试情况不符
   - **建议**：从实际测试运行获取统计

4. **时间戳格式**
   - **风险**：使用简单的 "epoch:seconds" 格式
   - **影响**：非标准格式，解析困难
   - **建议**：使用 ISO 8601 格式

5. **无吊销机制**
   - **风险**：签名后无法吊销
   - **影响**：如果私钥泄露，无法撤销已发见证
   - **缓解**：见证有效期短，影响有限

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 验证文件不存在 | 返回 IO 错误 |
| JSON 解析失败 | 返回 serde 错误 |
| 公钥格式错误 | verify() 返回 Err |
| 签名格式错误 | verify() 返回 Err |
| 篡改 capabilities | verify_digest() 返回 false |
| 篡改签名 | verify() 返回 Ok(false) |

### 6.3 改进建议

1. **外部密钥支持**
   ```rust
   pub fn run(
       output: Option<PathBuf>,
       verify: Option<PathBuf>,
       signing_key: Option<PathBuf>,  // 新增
   ) -> Result<...> {
       let bundle = if let Some(key_path) = signing_key {
           let key = load_signing_key(&key_path)?;
           WitnessBundle::new_with_key(..., key)
       } else {
           WitnessBundle::new(...)  // 自动生成密钥
       };
   }
   ```

2. **源代码哈希**
   ```rust
   // 在 attest_capabilities 中计算源文件哈希
   pub fn attest_capabilities() -> Vec<CapabilityAttestation> {
       vec![
           CapabilityAttestation {
               source_hash: compute_source_hash("src/graph.rs"),
               // ...
           },
       ]
   }
   ```

3. **实际测试统计**
   ```rust
   // 集成测试框架获取真实统计
   pub fn run_tests_and_attest() -> (u32, u32, u32) {
       // 运行测试并返回 (total, passed, failed)
   }
   ```

4. **标准时间戳**
   ```rust
   fn iso_timestamp() -> String {
       use std::time::SystemTime;
       let now = SystemTime::now();
       // 格式化为 ISO 8601
       chrono::DateTime::from(now).to_rfc3339()
   }
   ```

5. **见证链**
   ```rust
   pub struct WitnessBundle {
       // ...
       pub parent_witness: Option<String>, // 父见证摘要
       pub witness_chain: Vec<String>,     // 完整链
   }
   ```

6. **过期时间**
   ```rust
   pub struct WitnessBundle {
       // ...
       pub expires_at: Option<String>, // ISO 8601 过期时间
   }
   
   pub fn is_expired(&self) -> bool {
       // 检查当前时间是否超过过期时间
   }
   ```

7. **增强验证输出**
   ```rust
   // 添加详细验证报告
   pub struct VerificationReport {
       pub digest_valid: bool,
       pub signature_valid: bool,
       pub timestamp_valid: bool,
       pub capabilities_summary: Vec<CapabilityStatus>,
       pub overall_trust_score: f64,
   }
   ```

### 6.4 安全加固建议

1. **密钥派生**
   ```rust
   // 使用助记词或密码派生签名密钥
   use bip39::Mnemonic;
   use pbkdf2::pbkdf2_hmac;
   
   fn derive_key_from_mnemonic(mnemonic: &Mnemonic) -> SigningKey {
       // PBKDF2 派生密钥
   }
   ```

2. **多重签名**
   ```rust
   // 支持多方共同签名
   pub struct MultiSigWitness {
       pub signatures: Vec<(String, String)>, // (pubkey, signature)
       pub threshold: usize,                  // 需要的最小签名数
   }
   ```

3. **透明日志集成**
   ```rust
   // 集成 Certificate Transparency 风格日志
   pub fn submit_to_transparency_log(&self) -> Result<LogEntry, Error> {
       // 提交到透明日志服务
   }
   ```
