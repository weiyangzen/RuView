# colormap.rs 研究报告

## 场景与职责

`colormap.rs` 是 `ruv-neural-viz` crate 的颜色映射模块，负责将标量值映射到 RGB 颜色空间。主要应用场景包括：

1. **脑网络可视化**：将节点度、边权重等数值映射为颜色
2. **科学可视化**：提供符合科学出版标准的色图（cool-warm、viridis）
3. **模块区分**：为不同社区/模块生成可区分的颜色
4. **数据编码**：将一维标量数据编码为颜色信息

## 功能点目的

### 1. 分段线性色图 (`ColorMap`)

核心数据结构，支持任意色标的线性插值：
- 存储有序的 (位置, RGB) 色标点
- 支持 [0, 1] 范围内任意值的映射
- 越界值自动 clamp

### 2. 预定义色图

- **cool_warm()**: 蓝-白-红发散色图，适合展示偏离中心值的数据
- **viridis()**: 紫-黄顺序色图， perceptually uniform，适合连续数据

### 3. 模块颜色生成

- 基于 HSV 色彩空间均匀采样
- 固定饱和度 (0.7) 和明度 (0.9)
- 色相均匀分布在 0-360° 范围

### 4. 多格式输出

- `map()`: 返回 `[u8; 3]` RGB 数组
- `map_hex()`: 返回 `"#RRGGBB"` 十六进制字符串

## 具体技术实现

### 1. 色图数据结构

```rust
#[derive(Debug, Clone)]
pub struct ColorMap {
    /// 有序的色标点: (位置 [0,1], RGB)
    stops: Vec<(f64, [u8; 3])>,
}

impl ColorMap {
    pub fn new(stops: Vec<(f64, [u8; 3])>) -> Self {
        assert!(stops.len() >= 2, "ColorMap requires at least two stops");
        Self { stops }
    }
}
```

### 2. 线性插值映射

```rust
pub fn map(&self, value: f64) -> [u8; 3] {
    let v = value.clamp(0.0, 1.0);
    
    // 边界处理
    if v <= self.stops[0].0 {
        return self.stops[0].1;
    }
    if v >= self.stops[self.stops.len() - 1].0 {
        return self.stops[self.stops.len() - 1].1;
    }
    
    // 查找相邻色标并插值
    for w in self.stops.windows(2) {
        let (p0, c0) = w[0];
        let (p1, c1) = w[1];
        if v >= p0 && v <= p1 {
            let t = if (p1 - p0).abs() < 1e-12 {
                0.0
            } else {
                (v - p0) / (p1 - p0)
            };
            return [
                lerp_u8(c0[0], c1[0], t),
                lerp_u8(c0[1], c1[1], t),
                lerp_u8(c0[2], c1[2], t),
            ];
        }
    }
    
    // 回退（理论上不会到达）
    self.stops[self.stops.len() - 1].1
}
```

### 3. u8 线性插值

```rust
fn lerp_u8(a: u8, b: u8, t: f64) -> u8 {
    let result = (a as f64) * (1.0 - t) + (b as f64) * t;
    result.round().clamp(0.0, 255.0) as u8
}
```

### 4. HSV 到 RGB 转换

```rust
fn hsv_to_rgb(h: f64, s: f64, v: f64) -> [u8; 3] {
    let c = v * s;  // 色度
    let hp = h / 60.0;  // 色相扇区 [0, 6)
    let x = c * (1.0 - ((hp % 2.0) - 1.0).abs());  // 第二大的分量
    let m = v - c;  // 匹配分量
    
    // 根据扇区选择 RGB 分量
    let (r1, g1, b1) = if hp < 1.0 {
        (c, x, 0.0)
    } else if hp < 2.0 {
        (x, c, 0.0)
    } else if hp < 3.0 {
        (0.0, c, x)
    } else if hp < 4.0 {
        (0.0, x, c)
    } else if hp < 5.0 {
        (x, 0.0, c)
    } else {
        (c, 0.0, x)
    };
    
    [
        ((r1 + m) * 255.0).round() as u8,
        ((g1 + m) * 255.0).round() as u8,
        ((b1 + m) * 255.0).round() as u8,
    ]
}
```

### 5. 预定义色标

```rust
// Cool-warm: 发散色图，适合正负偏差
pub fn cool_warm() -> Self {
    Self {
        stops: vec![
            (0.0, [59, 76, 192]),     // 深蓝
            (0.5, [221, 221, 221]),   // 近白（中性点）
            (1.0, [180, 4, 38]),      // 深红
        ],
    }
}

// Viridis: perceptually uniform 顺序色图
pub fn viridis() -> Self {
    Self {
        stops: vec![
            (0.0, [68, 1, 84]),       // 深紫
            (0.25, [59, 82, 139]),    // 蓝紫
            (0.5, [33, 145, 140]),    // 青绿
            (0.75, [94, 201, 98]),    // 绿色
            (1.0, [253, 231, 37]),    // 黄色
        ],
    }
}
```

### 6. 模块颜色生成

```rust
pub fn module_colors(num_modules: usize) -> Vec<[u8; 3]> {
    if num_modules == 0 {
        return Vec::new();
    }
    (0..num_modules)
        .map(|i| {
            // 均匀分布色相
            let hue = (i as f64) / (num_modules as f64) * 360.0;
            // 固定高饱和度和高明度，确保可读性
            hsv_to_rgb(hue, 0.7, 0.9)
        })
        .collect()
}
```

## 关键代码路径与文件引用

### 内部结构

```
ColorMap
├── stops: Vec<(f64, [u8; 3])>  // 色标点列表
│
├── new()                        // 构造函数
├── cool_warm()                  // 预定义：蓝-白-红
├── viridis()                    // 预定义：紫-黄
├── module_colors()              // 模块颜色生成
├── map()                        // 值 -> RGB
└── map_hex()                    // 值 -> #RRGGBB

辅助函数
├── lerp_u8()                    // u8 线性插值
└── hsv_to_rgb()                 // HSV 转 RGB
```

### 被调用方

| 模块 | 路径 | 用途 |
|------|------|------|
| `animation.rs` | `AnimationFrames::from_graph_sequence()` | 节点度、边权重着色 |

### 调用链示例

```rust
// animation.rs 中的使用
let colormap = ColorMap::cool_warm();

// 节点颜色：基于归一化度数
let norm_degree = degree / max_degree;
let color = colormap.map(norm_degree);

// 边颜色：基于归一化权重
let norm_weight = edge.weight / max_weight;
let color = colormap.map(norm_weight);
```

## 依赖与外部交互

### 无外部 Crate 依赖

本模块为纯计算模块，不依赖其他 crate，仅使用标准库。

### 标准库使用

| 功能 | 用途 |
|------|------|
| `f64::clamp()` | 值域限制 |
| `f64::round()` | 浮点转整数舍入 |
| `Vec::windows()` | 遍历相邻色标对 |
| `std::f64::consts::PI` | 圆形计算（如需要） |

### 测试覆盖

| 测试 | 验证内容 |
|------|----------|
| `cool_warm_blue_at_zero` | 0.0 映射到蓝色 [59, 76, 192] |
| `cool_warm_white_at_half` | 0.5 映射到白色 [221, 221, 221] |
| `cool_warm_red_at_one` | 1.0 映射到红色 [180, 4, 38] |
| `map_hex_format` | 十六进制格式正确性 |
| `module_colors_distinct` | 模块颜色互不相同 |
| `module_colors_empty` | 空模块数处理 |
| `clamp_below_zero` | 负值 clamp 到最小色标 |
| `clamp_above_one` | 大于1值 clamp 到最大色标 |

## 风险、边界与改进建议

### 当前风险

1. **浮点精度**：色标位置比较使用直接比较，极端情况下可能有精度问题
   ```rust
   // 当前代码
   if v >= p0 && v <= p1 { ... }
   ```

2. **色标排序**：构造函数不验证色标是否有序，错误输入会导致异常行为
   ```rust
   // 当前：仅检查长度
   assert!(stops.len() >= 2, "...");
   // 未检查：stops 是否按第一个元素排序
   ```

3. **HSV 转换色相环绕**：`hsv_to_rgb` 未处理 h >= 360 的情况

### 边界条件

1. **空色图**：构造函数通过 `assert!` 阻止，panic 于运行时
2. **单色标**：同上，需要至少两个色标
3. **常数值**：`module_colors(1)` 返回单元素向量
4. **零模块**：`module_colors(0)` 返回空向量

### 改进建议

1. **添加色标排序验证**
   ```rust
   pub fn new(mut stops: Vec<(f64, [u8; 3])>) -> Self {
       assert!(stops.len() >= 2, "...");
       stops.sort_by(|a, b| a.0.partial_cmp(&b.0).unwrap());
       // 检查重复位置...
       Self { stops }
   }
   ```

2. **支持更多预定义色图**
   ```rust
   pub fn plasma() -> Self { ... }
   pub fn magma() -> Self { ... }
   pub fn inferno() -> Self { ... }
   pub fn cividis() -> Self { ... }  // 色盲友好
   ```

3. **添加反向查找**
   ```rust
   /// 将颜色映射回近似值（用于图例）
   pub fn inverse_map(&self, color: [u8; 3]) -> Option<f64>;
   ```

4. **支持透明度**
   ```rust
   pub fn map_rgba(&self, value: f64, alpha: u8) -> [u8; 4];
   ```

5. **色盲友好模式**
   ```rust
   pub fn colorblind_safe() -> Self;  // 使用 ColorBrewer 色盲安全色图
   ```

6. **离散色图支持**
   ```rust
   pub fn discrete(n: usize) -> Self;  // 生成 n 个离散颜色
   ```

7. **性能优化**：对大量映射操作，可考虑预计算查找表
   ```rust
   pub fn precompute_lut(&self, size: usize) -> Vec<[u8; 3]>;
   ```
