# WiFi-DensePose Training Crate - Integration Tests Research

## Executive Summary

This document provides a comprehensive analysis of the integration tests located in `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/tests/`. These tests validate the core training pipeline components for WiFi-DensePose, a system that performs human pose estimation using WiFi CSI (Channel State Information) signals.

---

## 1. 场景与职责 (Scenarios and Responsibilities)

### 1.1 Test Suite Purpose

The integration tests serve as the primary validation layer for the WiFi-DensePose training infrastructure. They ensure:

- **Deterministic behavior**: All tests use fixed seeds and deterministic data generation, avoiding `rand` crate or OS entropy
- **Training pipeline integrity**: Validation of configuration, data loading, loss computation, metrics calculation, and proof verification
- **Cross-platform reproducibility**: Tests must pass consistently across different platforms and execution orders

### 1.2 Test Files Overview

| Test File | Lines | Purpose | Feature Gate |
|-----------|-------|---------|--------------|
| `test_config.rs` | 457 | Training configuration validation and serialization | None |
| `test_dataset.rs` | 460 | Dataset abstractions (Synthetic & MM-Fi) and DataLoader | None |
| `test_losses.rs` | 451 | Loss function validation (keypoint, DensePose, transfer) | `tch-backend` |
| `test_metrics.rs` | 413 | Evaluation metrics (PCK, OKS, Hungarian assignment) | Partial `tch-backend` |
| `test_proof.rs` | 225 | Deterministic training proof verification | `tch-backend` |
| `test_subcarrier.rs` | 389 | Subcarrier interpolation and variance-based selection | None |

### 1.3 System Context

```
┌─────────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose Training                       │
├─────────────────────────────────────────────────────────────────┤
│  Tests Layer                                                     │
│  ├── test_config.rs    → TrainingConfig validation              │
│  ├── test_dataset.rs   → CsiDataset / DataLoader                │
│  ├── test_losses.rs    → WiFiDensePoseLoss (tch)                │
│  ├── test_metrics.rs   → EvalMetrics / PCK / OKS                │
│  ├── test_proof.rs     → Deterministic training proof           │
│  └── test_subcarrier.rs→ Subcarrier interpolation               │
├─────────────────────────────────────────────────────────────────┤
│  Core Modules                                                    │
│  ├── config.rs         → TrainingConfig (hyperparameters)       │
│  ├── dataset.rs        → CsiDataset trait + implementations     │
│  ├── losses.rs         → Loss functions (tch-backend)           │
│  ├── metrics.rs        → Evaluation metrics (tch-backend)       │
│  ├── proof.rs          → Deterministic proof protocol           │
│  ├── subcarrier.rs     → Interpolation / selection              │
│  ├── model.rs          → WiFiDensePoseModel (tch-backend)       │
│  └── trainer.rs        → Training loop orchestration            │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的 (Functional Objectives)

### 2.1 Configuration Testing (`test_config.rs`)

**Purpose**: Validate the `TrainingConfig` structure that defines all hyperparameters for training.

**Key Test Categories**:
1. **Default config invariants** (8 tests): Verify default values match MM-Fi/COCO standards
   - `num_subcarriers = 56` (MM-Fi target)
   - `native_subcarriers = 114` (raw MM-Fi hardware output)
   - `num_keypoints = 17` (COCO skeleton)
   - `num_antennas_tx/rx = 3` (3×3 MIMO)
   - Loss weights sum to 1.0 (`lambda_kp=0.3, lambda_dp=0.6, lambda_tr=0.1`)

2. **JSON serialization round-trip** (2 tests): Config must survive serialize→deserialize cycle with all fields intact

3. **Validation error cases** (7 tests): Invalid configs must be rejected
   - Zero values for critical dimensions
   - Negative learning rate
   - `warmup_epochs >= num_epochs`
   - All-zero loss weights
   - Non-increasing LR milestones

### 2.2 Dataset Testing (`test_dataset.rs`)

**Purpose**: Validate dataset implementations that feed CSI data to the training loop.

**Key Components Tested**:

| Component | Description | Test Count |
|-----------|-------------|------------|
| `SyntheticCsiDataset` | Deterministic physics-based CSI generator | 12 |
| `MmFiDataset` | MM-Fi NPY file loader | 2 |
| `DataLoader` | Batched iteration with optional shuffle | 6 |

**Synthetic Dataset Physics Model**:
```rust
// Amplitude: A = 0.5 + 0.3 × sin(2π × (idx × 0.01 + t × 0.1 + k × 0.05))
// Phase: φ = (2π × k / num_subcarriers) × (i + 1) × (j + 1)
// Keypoints: x = 0.5 + 0.1 × sin(2π × idx × 0.007 + j), y = 0.3 + j × 0.04
```

**Critical Invariants**:
- All amplitude values in `[0.2, 0.8]` (physics model range)
- All keypoint coordinates in `[0, 1]` (normalized space)
- Visibility always `2.0` (visible) for synthetic data
- Deterministic: same index → bit-identical results

### 2.3 Loss Function Testing (`test_losses.rs`)

**Purpose**: Validate the multi-component loss function for training.

**Loss Components**:

```
L_total = λ_kp · L_keypoint + λ_dp · L_densepose + λ_tr · L_transfer
```

| Component | Implementation | Test Coverage |
|-----------|----------------|---------------|
| `L_keypoint` | MSE on Gaussian heatmaps, visibility-masked | 5 tests |
| `L_densepose` | Part cross-entropy + UV Smooth-L1 | 3 tests |
| `L_transfer` | MSE between student/teacher features | 2 tests |
| Combined forward | All components integrated | 4 tests |

**Gaussian Heatmap Generation**:
```rust
H[r, c] = exp(-((c - kp_x × S)² + (r - kp_y × S)²) / (2 × σ²))
// where S = heatmap_size - 1, σ = 2.0 (default)
// Clamped to 0 outside 3σ radius
```

### 2.4 Metrics Testing (`test_metrics.rs`)

**Purpose**: Validate pose estimation evaluation metrics.

**Metrics Implemented**:

| Metric | Description | Test Coverage |
|--------|-------------|---------------|
| PCK@0.2 | Percentage of Correct Keypoints at 20% torso threshold | 4 tests |
| PCK@0.5 | PCK at 50% threshold | 1 test |
| OKS | Object Keypoint Similarity (COCO standard) | 3 tests |
| Hungarian | Min-cost bipartite matching for person assignment | 4 tests |

**PCK Computation**:
```rust
// Torso diameter = ||left_hip - right_shoulder||₂
// Keypoint correct if: distance ≤ threshold × torso_diameter
```

**OKS Computation**:
```rust
// OKS = Σᵢ exp(-dᵢ² / (2 × s² × kᵢ²)) × δ(vᵢ>0) / Σᵢ δ(vᵢ>0)
// where kᵢ = COCO_KP_SIGMAS[i], s = object scale
```

### 2.5 Proof Testing (`test_proof.rs`)

**Purpose**: Validate deterministic training proof protocol for reproducibility verification.

**Proof Protocol**:
1. Create `SyntheticCsiDataset` with `seed = 42`
2. Initialize model with `tch::manual_seed(0)`
3. Run exactly `N_PROOF_STEPS = 50` training steps
4. Verify loss decreased from initial to final
5. Compute SHA-256 hash of all model weights
6. Compare against expected hash in `expected_proof.sha256`

**Test Coverage**:
- `verify_checkpoint_dir`: Directory validation (6 tests)
- Future API placeholders: `run_proof`, `generate_expected_hash` (3 ignored tests)

### 2.6 Subcarrier Testing (`test_subcarrier.rs`)

**Purpose**: Validate CSI subcarrier interpolation and selection.

**Key Functions**:

| Function | Purpose | Test Coverage |
|----------|---------|---------------|
| `interpolate_subcarriers` | Linear interpolation along subcarrier axis | 8 tests |
| `compute_interp_weights` | Precompute interpolation indices/weights | 4 tests |
| `select_subcarriers_by_variance` | Select top-k subcarriers by temporal variance | 4 tests |
| `interpolate_subcarriers_sparse` | Sparse regularized least-squares (ruvector-solver) | Not directly tested |

**Interpolation Formula**:
```rust
// Map output index k to source position
pos = k × (src_sc - 1) / (target_sc - 1)  // endpoints preserved
i0 = floor(pos), i1 = ceil(pos), frac = pos - floor(pos)
output[k] = src[i0] × (1 - frac) + src[i1] × frac
```

---

## 3. 具体技术实现 (Technical Implementation)

### 3.1 Key Data Structures

#### TrainingConfig
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TrainingConfig {
    // Data / Signal
    pub num_subcarriers: usize,      // 56 (MM-Fi target)
    pub native_subcarriers: usize,   // 114 (raw hardware)
    pub num_antennas_tx: usize,      // 3
    pub num_antennas_rx: usize,      // 3
    pub window_frames: usize,        // 100
    pub heatmap_size: usize,         // 56
    
    // Model
    pub num_keypoints: usize,        // 17 (COCO)
    pub num_body_parts: usize,       // 24
    pub backbone_channels: usize,    // 256
    
    // Optimization
    pub batch_size: usize,           // 8
    pub learning_rate: f64,          // 1e-3
    pub weight_decay: f64,           // 1e-4
    pub num_epochs: usize,           // 50
    pub warmup_epochs: usize,        // 5
    pub lr_milestones: Vec<usize>,   // [30, 45]
    pub lr_gamma: f64,               // 0.1
    pub grad_clip_norm: f64,         // 1.0
    
    // Loss weights
    pub lambda_kp: f64,              // 0.3
    pub lambda_dp: f64,              // 0.6
    pub lambda_tr: f64,              // 0.1
    
    // Device
    pub use_gpu: bool,
    pub gpu_device_id: i64,
    pub num_workers: usize,
    pub seed: u64,                   // 42
}
```

#### CsiSample
```rust
pub struct CsiSample {
    pub amplitude: Array4<f32>,           // [T, n_tx, n_rx, n_sc]
    pub phase: Array4<f32>,               // [T, n_tx, n_rx, n_sc]
    pub keypoints: Array2<f32>,           // [17, 2] - (x, y) in [0, 1]
    pub keypoint_visibility: Array1<f32>, // [17] - 0=not labeled, 1=labeled not visible, 2=visible
    pub subject_id: u32,
    pub action_id: u32,
    pub frame_id: u64,
}
```

### 3.2 Key Algorithms

#### Xorshift Shuffle (DataLoader)
```rust
fn xorshift_shuffle(indices: &mut [usize], seed: u64) {
    let n = indices.len();
    let mut state = if seed == 0 { 0x853c49e6748fea9b } else { seed };
    for i in (1..n).rev() {
        state ^= state << 13;
        state ^= state >> 7;
        state ^= state << 17;
        let j = (state as usize) % (i + 1);
        indices.swap(i, j);
    }
}
```

#### Hungarian Algorithm (O(n³))
```rust
pub fn hungarian_assignment(cost_matrix: &[Vec<f32>]) -> Vec<(usize, usize)> {
    // Potential-based Hungarian / Kuhn-Munkres algorithm
    // 1. Pad non-square matrices to square with sentinel values
    // 2. Process each row with Dijkstra-style potential relaxation
    // 3. Strip padded assignments before returning
}
```

#### Model Weight Hashing (SHA-256)
```rust
pub fn hash_model_weights(model: &WiFiDensePoseModel) -> String {
    let vs = model.var_store();
    let mut hasher = Sha256::new();
    let mut named: Vec<(String, Tensor)> = vs.variables().into_iter().collect();
    named.sort_by(|a, b| a.0.cmp(&b.0));  // Deterministic order
    
    for (name, tensor) in &named {
        // Length-prefixed name bytes
        hasher.update((name_bytes.len() as u32).to_le_bytes());
        hasher.update(name_bytes);
        // Little-endian f32 tensor values
        hasher.update(&buf);
    }
    format!("{:x}", hasher.finalize())
}
```

### 3.3 Feature Gating Strategy

The crate uses Cargo features to conditionally compile PyTorch-dependent code:

```rust
// In lib.rs
#[cfg(feature = "tch-backend")]
pub mod losses;
#[cfg(feature = "tch-backend")]
pub mod metrics;
#[cfg(feature = "tch-backend")]
pub mod model;
#[cfg(feature = "tch-backend")]
pub mod proof;
#[cfg(feature = "tch-backend")]
pub mod trainer;
```

Tests that require `tch-backend` are wrapped in a conditional module:

```rust
#[cfg(feature = "tch-backend")]
mod tch_tests {
    // tch-dependent tests here
}

#[cfg(not(feature = "tch-backend"))]
#[test]
fn tch_backend_not_enabled() {
    // Trivial pass when feature is disabled
}
```

---

## 4. 关键代码路径与文件引用 (Key Code Paths)

### 4.1 Test-to-Source Mapping

| Test File | Source Files Tested | Lines of Source |
|-----------|---------------------|-----------------|
| `test_config.rs` | `src/config.rs` | 507 |
| `test_dataset.rs` | `src/dataset.rs` | 1000+ |
| `test_losses.rs` | `src/losses.rs` | 1000+ |
| `test_metrics.rs` | `src/metrics.rs` | 1000+ |
| `test_proof.rs` | `src/proof.rs` | 461 |
| `test_subcarrier.rs` | `src/subcarrier.rs` | 414 |

### 4.2 Critical Execution Paths

**Training Data Flow**:
```
MmFiDataset::discover() → scan directory structure
    ↓
MmFiDataset::get(idx) → load NPY files
    ↓
interpolate_subcarriers() → 114 → 56 subcarriers
    ↓
DataLoader::iter() → batch samples
    ↓
WiFiDensePoseModel::forward_train() → predictions
    ↓
WiFiDensePoseLoss::forward() → compute losses
    ↓
MetricsAccumulator::update() → track metrics
```

**Proof Verification Flow**:
```
run_proof(proof_dir)
    ├── tch::manual_seed(MODEL_SEED)
    ├── WiFiDensePoseModel::new()
    ├── build_proof_dataset()
    │   └── SyntheticCsiDataset::new(PROOF_DATASET_SIZE, cfg)
    ├── for step in 0..N_PROOF_STEPS:
    │   ├── model.forward_train()
    │   ├── generate_target_heatmaps()
    │   ├── loss_fn.forward()
    │   ├── opt.zero_grad()
    │   ├── total_tensor.backward()
    │   └── opt.step()
    ├── hash_model_weights()
    └── compare with expected_proof.sha256
```

### 4.3 External Dependencies

| Crate | Purpose | Test Impact |
|-------|---------|-------------|
| `tch` | PyTorch Rust bindings | Required for loss/metrics/model tests |
| `ndarray` | N-dimensional arrays | Core to all data structures |
| `ndarray-npy` | NumPy file I/O | Required for MM-Fi dataset tests |
| `serde_json` | JSON serialization | Config round-trip tests |
| `tempfile` | Temporary directories | File-based tests |
| `approx` | Floating-point comparison | Numerical validation |
| `sha2` | SHA-256 hashing | Proof verification |
| `ruvector-solver` | Sparse linear solvers | Subcarrier interpolation |
| `ruvector-mincut` | Dynamic min-cut | Person matching |

---

## 5. 依赖与外部交互 (Dependencies and External Interactions)

### 5.1 MM-Fi Dataset Format

Expected directory structure for real-world training data:
```
<root>/
  S01/                    # Subject 01
    A01/                  # Action 01
      wifi_csi.npy        # Amplitude [T, 3, 3, 114]
      wifi_csi_phase.npy  # Phase [T, 3, 3, 114]
      gt_keypoints.npy    # Keypoints [T, 17, 3] (x, y, vis)
    A02/
      ...
  S02/
    ...
```

### 5.2 NPY File Parsing

The `peek_npy_first_dim()` function parses NPY headers without loading full arrays:

```rust
fn peek_npy_first_dim(path: &Path) -> Result<usize, DatasetError> {
    // Read magic: b"\x93NUMPY"
    // Read version: 2 bytes
    // Read header length: 2 bytes (v1) or 4 bytes (v2)
    // Parse header string for 'shape': (dim0, ...)
}
```

### 5.3 PyTorch Integration

The `tch` crate provides Rust bindings to PyTorch:

```rust
// Device selection
let device = if cfg.use_gpu { Device::cuda_if_available() } else { Device::Cpu };

// Tensor operations
let pred = Tensor::zeros([B, 17, H, W], (Kind::Float, device));
let loss = pred.mse_loss(&target, Reduction::Mean);

// Optimizer
let mut opt = nn::AdamW::default()
    .wd(cfg.weight_decay)
    .build(model.var_store(), cfg.learning_rate)?;
```

### 5.4 ruvector Integration

The crate integrates with internal `ruvector-*` crates for advanced algorithms:

| Crate | Functionality | Usage Location |
|-------|---------------|----------------|
| `ruvector-solver` | Neumann series sparse solver | `subcarrier.rs` |
| `ruvector-mincut` | Dynamic min-cut for person matching | `metrics.rs` |
| `ruvector-temporal-tensor` | Tiered quantization for CSI compression | `dataset.rs` |

---

## 6. 风险、边界与改进建议 (Risks, Boundaries, and Recommendations)

### 6.1 Identified Risks

| Risk | Severity | Description | Mitigation |
|------|----------|-------------|------------|
| **tch-backend feature gate drift** | Medium | Tests may not compile when feature is disabled | CI matrix testing with/without feature |
| **Determinism assumptions** | High | Tests assume bit-identical floating-point across platforms | Use epsilon comparisons, document tolerance |
| **Ignored proof tests** | Medium | 3 tests marked `#[ignore]` document unimplemented API | Implement `run_proof` or remove placeholders |
| **MM-Fi dataset dependency** | Low | Tests use synthetic data; real MM-Fi data not validated | Add integration tests with sample NPY files |
| **GPU/CUDA testing gap** | Medium | Tests only exercise CPU path | Add CUDA CI runners or mock tests |

### 6.2 Boundary Conditions

**Numerical Precision**:
- Float comparisons use `epsilon = 1e-5` to `1e-9` depending on operation
- Bit-identical checks use `to_bits()` comparison for exact equality
- Heatmap values clamped to `[0, 1]` with `1e-6` tolerance

**Shape Constraints**:
- CSI arrays: `[T, n_tx, n_rx, n_sc]` where `T >= window_frames`
- Keypoints: `[17, 2]` for COCO skeleton
- Heatmaps: `[B, 17, H, W]` where `H = W = heatmap_size`

**Index Bounds**:
- Dataset indices: `0 <= idx < len()`
- Subcarrier selection: `k <= n_sc`
- Batch size: must be > 0

### 6.3 Improvement Recommendations

#### High Priority

1. **Implement Ignored Tests**
   ```rust
   // test_proof.rs lines 109-168
   // Remove #[ignore] and implement:
   // - proof_runs_without_panic
   // - proof_is_deterministic
   // - hash_generation_and_verification_roundtrip
   ```

2. **Add Property-Based Tests**
   ```rust
   // Use proptest for:
   // - Config validation invariants
   // - Interpolation round-trip properties
   // - Loss function mathematical properties
   ```

3. **Expand MM-Fi Coverage**
   ```rust
   // Add tests for:
   // - Partial dataset loading (missing phase files)
   // - Subcarrier interpolation on real data shapes
   // - Error handling for malformed NPY files
   ```

#### Medium Priority

4. **Performance Benchmarks**
   ```rust
   // The crate has criterion in dev-dependencies
   // Add benches for:
   // - interpolate_subcarriers (114→56)
   // - DataLoader iteration speed
   // - Loss computation throughput
   ```

5. **CUDA Test Coverage**
   ```rust
   // Add conditional CUDA tests:
   #[cfg(all(feature = "tch-backend", feature = "cuda"))]
   mod cuda_tests { ... }
   ```

6. **Documentation Tests**
   ```rust
   // Ensure all doc examples in src/*.rs are tested
   // Currently some examples marked `no_run` or `ignore`
   ```

#### Low Priority

7. **Test Organization**
   ```rust
   // Consider splitting large test files:
   // - test_dataset_synthetic.rs
   // - test_dataset_mmfi.rs
   // - test_dataset_loader.rs
   ```

8. **Fuzzing Targets**
   ```rust
   // Add fuzz targets for:
   // - NPY parser (peek_npy_first_dim)
   // - Config JSON parser
   // - Subcarrier interpolation edge cases
   ```

### 6.4 Technical Debt

| Location | Issue | Recommended Action |
|----------|-------|-------------------|
| `test_losses.rs:446-451` | Fallback test when tch disabled | Consider removing; adds no value |
| `test_proof.rs:14` | Entire module gated behind feature | Document why in module comment |
| `test_metrics.rs:18` | Mixed gated/non-gated tests | Refactor to separate modules |
| `test_subcarrier.rs:208-216` | LCG-style deterministic formula | Extract to shared test utility |

---

## Appendix A: Test Execution Commands

```bash
# Run all tests (requires tch-backend)
cd rust-port/wifi-densepose-rs/crates/wifi-densepose-train
cargo test --features tch-backend

# Run tests without PyTorch (limited coverage)
cargo test

# Run specific test file
cargo test --features tch-backend --test test_config
cargo test --features tch-backend --test test_dataset
cargo test --features tch-backend --test test_losses
cargo test --features tch-backend --test test_metrics
cargo test --features tch-backend --test test_proof
cargo test --test test_subcarrier

# Run ignored tests
cargo test --features tch-backend -- --ignored

# Run with output
cargo test --features tch-backend -- --nocapture
```

## Appendix B: Coverage Summary

| Module | Unit Tests | Integration Tests | Total Lines |
|--------|------------|-------------------|-------------|
| config.rs | 12 | 18 | 507 |
| dataset.rs | 4 | 20 | 1000+ |
| losses.rs | 18 | 14 | 1000+ |
| metrics.rs | 0 | 16 | 1000+ |
| proof.rs | 6 | 9 | 461 |
| subcarrier.rs | 8 | 16 | 414 |

**Total Integration Tests**: 93 tests across 6 test files
