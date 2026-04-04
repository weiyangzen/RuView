# kalman.rs 深度研究文档

## 场景与职责

`kalman.rs` 实现了用于幸存者位置跟踪的卡尔曼滤波器，采用恒定速度模型（Constant-Velocity Model）在3D空间中跟踪幸存者的运动状态。这是WiFi DensePose系统的核心跟踪组件，负责平滑位置估计、预测运动轨迹，并提供数据关联的统计门控。

**核心职责：**
1. 通过传感器观测（多AP三角定位）估计幸存者位置
2. 预测幸存者在信号丢失期间的运动轨迹
3. 提供马氏距离（Mahalanobis Distance）用于观测-轨迹关联的门控
4. 量化位置估计的不确定性（协方差矩阵）

**应用场景：**
- 灾难救援中的幸存者定位
- 多AP WiFi三角定位结果的后处理
- 遮挡或信号弱时的位置预测

---

## 功能点目的

### 1. KalmanState 结构体

状态向量（6维）：
```
x = [px, py, pz, vx, vy, vz]
    │   │   │   │   │   └── z轴速度 (m/s)
    │   │   │   │   └────── y轴速度 (m/s)
    │   │   │   └────────── x轴速度 (m/s)
    │   │   └────────────── z轴位置 (m)
    │   └────────────────── y轴位置 (m)
    └────────────────────── x轴位置 (m)
```

**状态协方差矩阵 P（6×6）：**
- 对角线元素表示各状态分量的方差
- 非对角线元素表示状态分量间的相关性
- 初始值 P₀ = 10·I₆（高不确定性）

**噪声参数：**
- `process_noise_var` (σ²ₐ)：过程噪声方差，表示加速度扰动的强度
- `obs_noise_var` (σ²_obs)：观测噪声方差，表示传感器测量误差

### 2. 预测步骤（Predict）

**恒定速度模型假设：**
- 假设幸存者在短时间内的速度保持不变
- 位置更新：p(t+dt) = p(t) + v(t) × dt

**状态转移矩阵 F：**
```
F = | I₃  dt·I₃ |
    | 0₃   I₃   |

其中 I₃ 是3×3单位矩阵，0₃ 是3×3零矩阵
```

**过程噪声矩阵 Q：**
采用分段恒定加速度模型（Piecewise-Constant Acceleration）：
```
Q = σ²ₐ × | dt⁴/4·I₃   dt³/2·I₃ |
          | dt³/2·I₃   dt²  ·I₃ |
```

### 3. 更新步骤（Update）

**观测模型：**
- 仅观测位置：H = [I₃ | 0₃]
- 观测向量 z = [px, py, pz]

**卡尔曼增益计算：**
```
K = P·Hᵀ · (H·P·Hᵀ + R)⁻¹
```

**状态更新：**
```
x ← x + K · (z - H·x)
```

**协方差更新：**
```
P ← (I₆ - K·H) · P
```

### 4. 马氏距离门控

**目的：** 判断观测是否与当前轨迹兼容

**计算公式：**
```
d² = (z - H·x)ᵀ · S⁻¹ · (z - H·x)

其中 S = H·P·Hᵀ + R 是创新协方差
```

**门控阈值：**
- 默认 gate_mahalanobis_sq = 9.0（3σ门控，3D空间中约99%置信度）
- d² < 9.0：观测在门控内，可能匹配
- d² ≥ 9.0：观测在门控外，视为无关

---

## 具体技术实现

### 关键数据结构

```rust
pub struct KalmanState {
    pub x: [f64; 6],           // 状态向量 [px, py, pz, vx, vy, vz]
    pub p: [[f64; 6]; 6],      // 状态协方差矩阵 (6×6)
    process_noise_var: f64,    // 过程噪声方差 σ²ₐ
    obs_noise_var: f64,        // 观测噪声方差 σ²_obs
}

// 类型别名
type Mat6 = [[f64; 6]; 6];     // 6×6矩阵
type Mat3 = [[f64; 3]; 3];     // 3×3矩阵
type Vec6 = [f64; 6];          // 6维向量
type Vec3 = [f64; 3];          // 3维向量
```

### 核心算法流程

**1. 预测流程（predict）：**
```rust
pub fn predict(&mut self, dt_secs: f64) {
    // 1. 状态传播: x ← F·x
    for i in 0..3 {
        self.x[i] += dt_secs * self.x[i + 3];  // p += v * dt
    }
    
    // 2. 构建状态转移矩阵 F
    let mut f = mat6_identity();
    for i in 0..3 {
        f[i][i + 3] = dt_secs;  // 右上角3×3块 = dt·I₃
    }
    
    // 3. 协方差预测: P ← F·P·Fᵀ + Q
    let ft = mat6_transpose(&f);
    let fp = mat6_mul(&f, &self.p);
    let fpft = mat6_mul(&fp, &ft);
    let q = build_process_noise(dt_secs, self.process_noise_var);
    self.p = mat6_add(&fpft, &q);
}
```

**2. 更新流程（update）：**
```rust
pub fn update(&mut self, observation: Vec3) {
    // 1. 计算创新: y = z - H·x
    let hx = [self.x[0], self.x[1], self.x[2]];  // H·x = 位置部分
    let y = vec3_sub(observation, hx);
    
    // 2. P·Hᵀ = P 的前3列 (6×3矩阵)
    let ph_t = mat6x3_from_cols(&self.p);
    
    // 3. H·P·Hᵀ = P 的左上3×3块
    let hpht = mat3_from_top_left(&self.p);
    
    // 4. S = H·P·Hᵀ + R
    let mut s = hpht;
    for i in 0..3 { s[i][i] += self.obs_noise_var; }
    
    // 5. S⁻¹ (3×3解析求逆)
    let s_inv = match mat3_inv(&s) {
        Some(m) => m,
        None => return,  // 奇异矩阵，跳过更新
    };
    
    // 6. K = P·Hᵀ · S⁻¹ (6×3)
    let k = mat6x3_mul_mat3(&ph_t, &s_inv);
    
    // 7. x ← x + K·y
    let kv = mat6x3_mul_vec3(&k, y);
    self.x = vec6_add(self.x, kv);
    
    // 8. P ← (I₆ - K·H)·P
    // K·H: 由于 H=[I₃|0₃]，(K·H)[i][j] = K[i][j] (j<3), 否则 0
    let mut kh = [[0.0f64; 6]; 6];
    for i in 0..6 { for j in 0..3 { kh[i][j] = k[i][j]; } }
    let i_minus_kh = mat6_sub(&mat6_identity(), &kh);
    self.p = mat6_mul(&i_minus_kh, &self.p);
}
```

**3. 马氏距离计算：**
```rust
pub fn mahalanobis_distance_sq(&self, observation: Vec3) -> f64 {
    let hx = [self.x[0], self.x[1], self.x[2]];
    let y = vec3_sub(observation, hx);  // 创新向量
    
    let hpht = mat3_from_top_left(&self.p);
    let mut s = hpht;
    for i in 0..3 { s[i][i] += self.obs_noise_var; }
    
    let s_inv = match mat3_inv(&s) {
        Some(m) => m,
        None => return f64::INFINITY,  // 奇异矩阵
    };
    
    // d² = yᵀ · S⁻¹ · y
    let s_inv_y = mat3_mul_vec3(&s_inv, y);
    s_inv_y[0] * y[0] + s_inv_y[1] * y[1] + s_inv_y[2] * y[2]
}
```

### 矩阵运算实现

**3×3矩阵求逆（解析法）：**
```rust
fn mat3_inv(m: &Mat3) -> Option<Mat3> {
    // 余子式计算
    let c00 = m[1][1] * m[2][2] - m[1][2] * m[2][1];
    let c01 = -(m[1][0] * m[2][2] - m[1][2] * m[2][0]);
    // ... 其他余子式
    
    let det = m[0][0] * c00 + m[0][1] * c01 + m[0][2] * c02;
    if det.abs() < 1e-12 { return None; }  // 奇异矩阵检测
    
    let inv_det = 1.0 / det;
    // M⁻¹ = (1/det) · Cᵀ
    Some([[c00 * inv_det, c10 * inv_det, c20 * inv_det],
          [c01 * inv_det, c11 * inv_det, c21 * inv_det],
          [c02 * inv_det, c12 * inv_det, c22 * inv_det]])
}
```

---

## 关键代码路径与文件引用

### 内部模块结构

```
kalman.rs
├── KalmanState (主结构体)
│   ├── new()          - 初始化
│   ├── predict()      - 预测步骤
│   ├── update()       - 更新步骤
│   ├── mahalanobis_distance_sq() - 门控距离
│   ├── position()     - 获取位置估计
│   ├── velocity()     - 获取速度估计
│   └── position_uncertainty() - 位置不确定性
│
└── 私有数学辅助函数
    ├── mat6_mul()     - 6×6矩阵乘法
    ├── mat6_add()     - 6×6矩阵加法
    ├── mat6_sub()     - 6×6矩阵减法
    ├── mat6_identity() - 6×6单位矩阵
    ├── mat6_transpose() - 6×6矩阵转置
    ├── mat3_inv()     - 3×3矩阵求逆
    ├── mat6x3_from_cols() - 提取前3列
    ├── mat3_from_top_left() - 提取左上3×3
    ├── vec6_add()     - 6维向量加法
    ├── vec3_sub()     - 3维向量减法
    ├── mat6x3_mul_vec3() - 6×3矩阵乘3维向量
    ├── mat3_mul_vec3()   - 3×3矩阵乘3维向量
    ├── mat6x3_mul_mat3() - 6×3矩阵乘3×3矩阵
    └── build_process_noise() - 构建Q矩阵
```

### 被调用方

主要在 `tracker.rs` 中使用：

```rust
// tracker.rs 中的使用

// 1. 创建新track时初始化Kalman
let kalman = KalmanState::new(pos_vec, config.process_noise_var, config.obs_noise_var);

// 2. 每帧预测步骤
for track in &mut self.tracks {
    if !track.lifecycle.is_terminal() {
        track.kalman.predict(dt_secs);
    }
}

// 3. 数据关联时的马氏距离门控
let d_sq = self.tracks[track_idx].kalman.mahalanobis_distance_sq(obs_vec);
if d_sq < self.config.gate_mahalanobis_sq {
    costs[ti][oi] = d_sq;  // 在门控内
}

// 4. 匹配成功后更新
self.tracks[track_idx].kalman.update(obs_vec);
```

---

## 依赖与外部交互

### 编译依赖

**Cargo.toml 依赖：**
- 纯标准库实现，无外部crate依赖
- 使用 `std::f64` 进行浮点运算

### 配置参数交互

从 `TrackerConfig` 获取：
```rust
pub struct TrackerConfig {
    pub gate_mahalanobis_sq: f64,  // 默认 9.0 (3σ门控)
    pub obs_noise_var: f64,        // 默认 2.25 (1.5m²)
    pub process_noise_var: f64,    // 默认 0.01
}
```

### 运行时数据流

```
感知管道（多AP三角定位）
    │
    ▼
DetectionObservation.position ──► KalmanState::new() ──► 初始状态
    │
    │   每帧更新
    ▼
KalmanState::predict(dt) ──► 预测位置
    │
    │   数据关联
    ▼
KalmanState::mahalanobis_distance_sq() ──► 门控判断
    │
    │   匹配成功
    ▼
KalmanState::update(observation) ──► 修正估计
```

---

## 风险、边界与改进建议

### 已知风险

**1. 矩阵奇异性（Singular Matrix）**
- **风险**：当几何配置退化时（如所有AP共线），S矩阵可能奇异
- **当前处理**：检测到 |det| < 1e-12 时跳过更新，返回 INFINITY
- **潜在问题**：长时间无法更新会导致协方差无限增长

**2. 恒定速度模型的局限性**
- **风险**：幸存者实际运动可能非恒定速度（加速、转向、停止）
- **当前处理**：过程噪声 σ²ₐ = 0.01 允许一定加速度扰动
- **潜在问题**：快速机动时跟踪滞后

**3. 数值稳定性**
- **风险**：长时间运行后协方差矩阵可能失去正定性
- **当前处理**：使用双精度浮点数（f64），但无显式正定性检查

### 边界条件

| 边界情况 | 处理方式 | 潜在问题 |
|---------|---------|---------|
| dt = 0 | Q矩阵为零，F=I | 无预测效果，但数学正确 |
| 观测为原点 | 正常更新 | 可能表示三角定位失败 |
| 协方差发散 | P对角线元素增大 | 门控变宽，可能引入错误关联 |
| 速度估计异常 | 可能产生高速估计 | 需要速度门控（当前缺失） |

### 改进建议

**1. 自适应过程噪声（高优先级）**
```rust
pub fn predict_adaptive(&mut self, dt_secs: f64, maneuver_detected: bool) {
    let adaptive_q = if maneuver_detected {
        self.process_noise_var * 10.0  // 机动时增大噪声
    } else {
        self.process_noise_var
    };
    // ... 使用 adaptive_q 构建 Q 矩阵
}
```

**2. 速度门控（中优先级）**
```rust
pub fn is_velocity_reasonable(&self) -> bool {
    let v = self.velocity();
    let speed = (v[0]*v[0] + v[1]*v[1] + v[2]*v[2]).sqrt();
    speed < MAX_HUMAN_SPEED  // 例如 5 m/s
}
```

**3. 协方差矩阵正则化（中优先级）**
```rust
fn regularize_covariance(&mut self) {
    // 确保正定性，添加微小对角加载
    for i in 0..6 {
        self.p[i][i] = self.p[i][i].max(1e-6);
    }
}
```

**4. 交互式多模型（IMM）（低优先级）**
- 实现多个运动模型（恒定速度、恒定加速度、静止）
- 根据场景动态切换模型概率

**5. 数值优化（低优先级）**
- 使用 `nalgebra` 或 `ndarray` 替代手写矩阵运算
- 利用 SIMD 加速矩阵乘法

### 性能特征

| 操作 | 时间复杂度 | 实际耗时估算 | 备注 |
|------|-----------|-------------|------|
| predict | O(6³) ≈ O(216) | ~1μs | 6×6矩阵乘法 |
| update | O(6²·3) ≈ O(108) | ~0.5μs | 6×3矩阵运算 |
| mahalanobis_distance_sq | O(3³) ≈ O(27) | ~0.1μs | 3×3矩阵求逆 |

**性能评估**：单个卡尔曼滤波器开销极小，即使在100个track的场景中，每帧总开销 < 1ms。

### 测试覆盖分析

当前测试覆盖：
- ✅ 静止目标预测
- ✅ 更新收敛性
- ✅ 马氏距离计算（近/远观测）

建议增加：
- 奇异矩阵处理测试
- 长时间预测发散测试
- 高速度场景测试
- 数值稳定性压力测试
