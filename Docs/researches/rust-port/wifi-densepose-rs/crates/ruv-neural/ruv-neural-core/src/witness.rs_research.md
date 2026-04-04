# witness.rs 研究报告

## 场景与职责

`witness.rs` 是 `ruv-neural-core` crate 中实现加密见证证明（cryptographic witness attestation）的模块。该模块生成 Ed25519 签名的能力证明包，用于验证构建时能力测试的通过情况。第三方可通过验证签名确认软件 capabilities 的真实性和完整性。

**核心职责：**
1. 定义能力证明（CapabilityAttestation）数据结构
2. 实现见证包（WitnessBundle）的生成和签名
3. 提供 Ed25519 签名验证功能
4. 维护完整的能力证明矩阵，覆盖所有 ruv-neural 子 crate

## 功能点目的

### 1. CapabilityAttestation 结构体
单个能力的证明记录：
- `crate_name`: 提供能力的 crate 名称
- `capability`: 人类可读的能力描述
- `evidence`: 证明证据（测试函数名）
- `source_hash`: 源文件 SHA-256 哈希（当前为空占位）
- `status`: 状态（"verified" 或 "unverified"）

### 2. WitnessBundle 结构体
完整的签名证明包：
- `version`: 见证格式版本
- `timestamp`: ISO 8601 时间戳
- `commit`: Git commit hash（短）
- `workspace_version`: 工作空间版本
- `total_tests`, `tests_passed`, `tests_failed`: 测试统计
- `capabilities`: 能力证明列表
- `capabilities_digest`: 能力列表的 SHA-256 哈希
- `signature`: Ed25519 签名（hex 编码）
- `public_key`: Ed25519 公钥（hex 编码）

### 3. 能力证明矩阵（attest_capabilities）
覆盖 11 个 crate 的 30+ 项能力证明：
- ruv-neural-core: 6 项（脑图类型、RVF 格式、嵌入向量等）
- ruv-neural-sensor: 5 项（NV Diamond、OPM、EEG 等）
- ruv-neural-signal: 4 项（Hilbert 变换、频谱分析等）
- ruv-neural-graph: 3 项（图构建、谱分析、图度量）
- ruv-neural-mincut: 5 项（Stoer-Wagner、谱二分、归一化割等）
- ruv-neural-embed: 4 项（谱嵌入、Node2Vec 等）
- ruv-neural-memory: 2 项（HNSW、嵌入存储）
- ruv-neural-decoder: 4 项（KNN、阈值、转换解码器等）
- ruv-neural-esp32: 5 项（ADC、TDM、数据包协议等）
- ruv-neural-viz: 1 项（导出格式）
- ruv-neural-cli: 1 项（完整管道）
- ruv-neural-wasm: 1 项（WASM 绑定）

## 具体技术实现

### 关键数据结构

```rust
// 能力证明（行 12-24）
pub struct CapabilityAttestation {
    pub crate_name: String,
    pub capability: String,
    pub evidence: String,
    pub source_hash: String,
    pub status: String,
}

// 见证包（行 27-51）
pub struct WitnessBundle {
    pub version: String,
    pub timestamp: String,
    pub commit: String,
    pub workspace_version: String,
    pub total_tests: u32,
    pub tests_passed: u32,
    pub tests_failed: u32,
    pub capabilities: Vec<CapabilityAttestation>,
    pub capabilities_digest: String,
    pub signature: String,
    pub public_key: String,
}
```

### 核心算法实现

**见证包构造与签名**（行 54-93）：
```rust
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

    // 2. 计算 SHA-256 摘要
    let mut hasher = Sha256::new();
    hasher.update(caps_json.as_bytes());
    let digest = hasher.finalize();
    let digest_hex = hex_encode(&digest);

    // 3. 生成 Ed25519 密钥对并签名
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
```

**签名验证**（行 96-118）：
```rust
pub fn verify(&self) -> Result<bool, String> {
    use ed25519_dalek::{Signature, Verifier, VerifyingKey};

    // 1. 解码 hex
    let pubkey_bytes = hex_decode(&self.public_key)?;
    let sig_bytes = hex_decode(&self.signature)?;
    let digest_bytes = hex_decode(&self.capabilities_digest)?;

    // 2. 转换为固定大小数组
    let pubkey_arr: [u8; 32] = pubkey_bytes.try_into()
        .map_err(|_| "Public key must be 32 bytes".to_string())?;
    let sig_arr: [u8; 64] = sig_bytes.try_into()
        .map_err(|_| "Signature must be 64 bytes".to_string())?;

    // 3. 验证签名
    let verifying_key = VerifyingKey::from_bytes(&pubkey_arr)
        .map_err(|e| format!("Invalid public key: {e}"))?;
    let signature = Signature::from_bytes(&sig_arr);

    Ok(verifying_key.verify(&digest_bytes, &signature).is_ok())
}
```

**摘要验证**（行 121-127）：
```rust
pub fn verify_digest(&self) -> bool {
    let caps_json = serde_json::to_string(&self.capabilities).unwrap_or_default();
    let mut hasher = Sha256::new();
    hasher.update(caps_json.as_bytes());
    let digest = hasher.finalize();
    hex_encode(&digest) == self.capabilities_digest
}
```

**完整验证**（行 130-137）：
```rust
pub fn verify_full(&self) -> Result<bool, String> {
    if !self.verify_digest() {
        return Err("Capabilities digest mismatch — data may be tampered".to_string());
    }
    self.verify()
}
```

**Hex 编解码**（行 450-463）：
```rust
fn hex_encode(bytes: &[u8]) -> String {
    bytes.iter().map(|b| format!("{:02x}", b)).collect()
}

fn hex_decode(hex: &str) -> std::result::Result<Vec<u8>, String> {
    if hex.len() % 2 != 0 {
        return Err("Odd-length hex string".into());
    }
    (0..hex.len()).step_by(2)
        .map(|i| u8::from_str_radix(&hex[i..i + 2], 16).map_err(|e| e.to_string()))
        .collect()
}
```

**时间戳生成**（行 466-473）：
```rust
fn epoch_timestamp() -> String {
    use std::time::{SystemTime, UNIX_EPOCH};
    let secs = SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .unwrap_or_default()
        .as_secs();
    format!("epoch:{secs}")
}
```

## 关键代码路径与文件引用

| 功能 | 代码位置 | 说明 |
|------|----------|------|
| CapabilityAttestation | 行 12-24 | 能力证明结构 |
| WitnessBundle | 行 27-137 | 见证包结构及方法 |
| attest_capabilities | 行 141-447 | 能力证明矩阵 |
| hex_encode/decode | 行 450-463 | Hex 编解码辅助函数 |
| epoch_timestamp | 行 466-473 | 时间戳生成 |

**测试覆盖**（行 475-543）：
- `witness_sign_and_verify`: 验证签名生成和验证流程
- `tampered_bundle_fails_verification`: 验证篡改检测
- `attestation_matrix_covers_all_crates`: 验证所有 crate 都有能力证明
- `hex_roundtrip`: 验证 hex 编解码正确性

## 依赖与外部交互

### 内部依赖
- 无（本模块独立，仅使用标准库和外部 crate）

### 外部依赖
- `serde`（行 8）: 序列化
- `sha2`（行 9）: SHA-256 哈希
- `ed25519_dalek`（行 63, 97）: Ed25519 签名
- `rand`（行 64）: 随机数生成（密钥对）

### 被依赖情况
- `lib.rs`: 模块声明但不重新导出（内部使用）
- 构建脚本可能调用 `attest_capabilities()` 生成见证包

## 风险、边界与改进建议

### 潜在风险
1. **密钥管理**: 每次生成新密钥对，无法长期验证历史见证
2. **source_hash 占位**: 所有 `source_hash` 字段为空字符串，未实现源代码验证
3. **时间戳精度**: 仅精确到秒，可能无法区分快速连续生成
4. **证据字符串化**: `evidence` 使用字符串而非结构化数据
5. **固定版本**: `version` 硬编码为 "1.0.0"，无版本协商机制

### 边界情况
1. **空能力列表**: `capabilities` 为空时，摘要仍有效，但签名意义有限
2. **零测试**: `total_tests = 0` 时通过率为未定义（应 100% 或报错）
3. **公钥丢失**: 公钥未外部存储，见证包自身包含验证所需全部信息
4. **Hex 大小写**: `hex_encode` 生成小写，`hex_decode` 接受大写（`from_str_radix` 行为）
5. **时间溢出**: `epoch_timestamp` 在 2106 年后溢出 u32

### 改进建议

1. **持久化密钥**: 
   ```rust
   pub fn new_with_keypair(
       signing_key: &SigningKey,  // 传入预生成密钥
       ...
   ) -> Self
   ```

2. **源代码哈希**: 
   ```rust
   pub fn compute_source_hash(path: &Path) -> String {
       let content = fs::read(path).unwrap();
       hex_encode(Sha256::digest(&content).as_slice())
   }
   ```

3. **结构化证据**: 
   ```rust
   pub struct Evidence {
       pub test_name: String,
       pub test_file: String,
       pub line_number: u32,
       pub duration_ms: u64,
   }
   ```

4. **版本协商**: 
   ```rust
   pub const SUPPORTED_VERSIONS: &[&str] = &["1.0.0", "1.1.0"];
   pub fn verify_version(&self) -> Result<(), String> { ... }
   ```

5. **证书链**: 支持多级签名，实现组织级认证
   ```rust
   pub struct WitnessBundle {
       // ...
       pub parent_signature: Option<String>,  // 上级签名
       pub certificate_chain: Vec<Certificate>,
   }
   ```

6. **时间戳服务**: 集成 RFC 3161 时间戳服务，提供不可否认的时间证明

7. **能力依赖图**: 添加能力间的依赖关系，支持传递验证
   ```rustn   pub struct CapabilityAttestation {
       // ...
       pub depends_on: Vec<String>,  // 依赖的其他能力 ID
   }
   ```

8. **撤销机制**: 支持能力撤销列表（CRL）或在线证书状态协议（OCSP）

9. **性能优化**: 对大量能力证明使用 Merkle 树聚合签名

10. **标准化格式**: 考虑兼容 W3C Verifiable Credentials 或 Sigstore 标准
