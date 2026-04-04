# Maestro E2E 测试配置目录研究报告

**研究对象**: `ui/mobile/e2e/.maestro/`  
**研究执行器**: kimi  
**模型**: k2p5  
**研究日期**: 2026-04-05  
**项目**: WiFi-DensePose Mobile (FieldView)

---

## 1. 场景与职责

### 1.1 目录定位

`.maestro/` 目录是 WiFi-DensePose Mobile 应用的 **Maestro 端到端 (E2E) 测试框架配置目录**。Maestro 是一个声明式移动应用 UI 测试框架，支持 iOS 和 Android 平台。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| E2E 测试配置存储 | 存放 Maestro 测试框架的配置文件 |
| 测试规范定义 | 定义 UI 自动化测试的行为规范（YAML 格式） |
| CI/CD 集成点 | 为持续集成流水线提供自动化测试入口 |
| 跨平台测试支持 | 支持 iOS/Android 双平台的 UI 测试 |

### 1.3 与 E2E 目录的关系

```
ui/mobile/e2e/
├── .maestro/                    # Maestro 框架配置目录
│   └── config.yaml              # Maestro 配置文件（当前为空）
├── live_screen.yaml             # Live 屏幕 E2E 测试规范（空文件）
├── mat_screen.yaml              # MAT 屏幕 E2E 测试规范（空文件）
├── offline_fallback.yaml        # 离线回退 E2E 测试规范（空文件）
├── settings_screen.yaml         # 设置屏幕 E2E 测试规范（空文件）
├── vitals_screen.yaml           # 生命体征屏幕 E2E 测试规范（空文件）
└── zones_screen.yaml            # 区域屏幕 E2E 测试规范（空文件）
```

**关键发现**: 当前所有 E2E YAML 测试文件均为 **空文件**（0 字节），`.maestro/config.yaml` 同样为空。这表明 E2E 测试基础设施已搭建但测试用例尚未实现。

---

## 2. 功能点目的

### 2.1 Maestro 框架集成目的

根据 ADR-034 架构决策记录，选择 Maestro 作为 E2E 测试框架的目的：

| 目的 | 详细说明 |
|------|----------|
| 声明式测试 | 使用 YAML 定义测试流程，无需编写代码 |
| 无原生构建依赖 | 相比 Detox 不需要复杂的原生构建配置 |
| CI 友好 | 可在持续集成环境中运行 |
| 跨平台 | 一套测试规范可同时测试 iOS 和 Android |

### 2.2 计划中的 E2E 测试覆盖范围

根据 ADR-034 第 4.5 节，计划中的 6 个 E2E 测试规范：

| 测试文件 | 测试目标 | 验收标准 |
|----------|----------|----------|
| `live_screen.yaml` | LiveScreen 3D 高斯 splat 渲染 | 验证 splat 渲染、HUD 数据显示 |
| `vitals_screen.yaml` | VitalsScreen 仪表盘 | 验证仪表盘动画、sparkline 更新 |
| `zones_screen.yaml` | ZonesScreen 楼层平面图 | 验证楼层平面图渲染、图例可见性 |
| `mat_screen.yaml` | MATScreen 灾难响应 | 验证幸存者计数、警报列表 |
| `settings_screen.yaml` | SettingsScreen 设置 | 验证 URL 输入、主题切换 |
| `offline_fallback.yaml` | 离线回退模式 | 验证服务器断开时模拟模式激活 |

### 2.3 配置目录设计意图

`.maestro/config.yaml` 的设计用途（根据 Maestro 框架规范）：

```yaml
# 预期的 Maestro 配置结构（当前为空）
# 参考: https://maestro.mobile.dev/cli/configuration

# 应用包名/Bundle ID
appId: com.ruvnet.wifidensepose

# 默认超时配置
timeouts:
  default: 10000      # 默认 10 秒
  long: 60000         # 长操作 60 秒

# 环境变量
env:
  TEST_SERVER_URL: "http://localhost:3000"
  
# 执行配置
executionOrder:
  continueOnFailure: false
  
# 设备配置
device:
  locale: en_US
```

---

## 3. 具体技术实现

### 3.1 当前实现状态

**现状**: 基础设施就绪，内容待填充

```
状态: 骨架代码阶段 (Scaffolding Phase)
├── config.yaml: 0 bytes (空文件占位)
├── e2e/*.yaml:  6 个空文件占位
└── 实现进度: 0% (根据 ADR-034 Phase 5 计划)
```

### 3.2 Maestro YAML 测试规范语法

基于 Maestro 框架规范，预期的测试文件结构：

```yaml
# live_screen.yaml 预期实现示例
appId: com.ruvnet.wifidensepose
---
# 启动应用
- launchApp

# 等待 Live 屏幕加载
- waitForAnimationToEnd

# 验证 HUD 元素存在
- assertVisible: "Live"
- assertVisible: "FPS"

# 验证连接状态横幅
- assertVisible: 
    id: "connection-banner"

# 测试导航到 Vitals 屏幕
- tapOn: "Vitals"
- assertVisible: "RSSI HISTORY"
```

### 3.3 与移动应用的技术集成

#### 3.3.1 应用标识配置

```typescript
// app.config.ts
export default {
  name: 'WiFi-DensePose',
  slug: 'wifi-densepose',
  ios: {
    bundleIdentifier: 'com.ruvnet.wifidensepose',  // Maestro appId 对应
  },
  android: {
    package: 'com.ruvnet.wifidensepose',           // Maestro appId 对应
  },
};
```

#### 3.3.2 测试可访问性支持

应用组件已预留测试钩子：

```typescript
// ConnectionBanner.tsx - 可测试元素示例
export const ConnectionBanner = ({ status }: Props) => {
  return (
    <View testID="connection-banner">  {/* Maestro 可通过 id 定位 */}
      <ThemedText testID="connection-status-text">
        {getStatusText(status)}
      </ThemedText>
    </View>
  );
};
```

### 3.4 数据流与测试交互

```
┌─────────────────────────────────────────────────────────────┐
│                      Maestro E2E 测试流程                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐      ┌──────────────┐      ┌───────────┐ │
│  │ Maestro CLI  │─────▶│  测试 YAML   │─────▶│  被测应用  │ │
│  │   maestro    │      │   规范文件   │      │   (APP)   │ │
│  │   test e2e/  │      │              │      │           │ │
│  └──────────────┘      └──────────────┘      └───────────┘ │
│         │                                           │       │
│         │                                           │       │
│         ▼                                           ▼       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              验证断言 (Assert)                        │   │
│  │   - assertVisible: 元素可见性                         │   │
│  │   - assertNotVisible: 元素不可见                      │   │
│  │   - assertTrue: 条件为真                             │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. 关键代码路径与文件引用

### 4.1 配置文件路径

| 文件路径 | 类型 | 状态 | 用途 |
|----------|------|------|------|
| `ui/mobile/e2e/.maestro/config.yaml` | 配置 | 空 | Maestro 全局配置 |
| `ui/mobile/e2e/live_screen.yaml` | 测试规范 | 空 | Live 屏幕 E2E 测试 |
| `ui/mobile/e2e/vitals_screen.yaml` | 测试规范 | 空 | Vitals 屏幕 E2E 测试 |
| `ui/mobile/e2e/zones_screen.yaml` | 测试规范 | 空 | Zones 屏幕 E2E 测试 |
| `ui/mobile/e2e/mat_screen.yaml` | 测试规范 | 空 | MAT 屏幕 E2E 测试 |
| `ui/mobile/e2e/settings_screen.yaml` | 测试规范 | 空 | Settings 屏幕 E2E 测试 |
| `ui/mobile/e2e/offline_fallback.yaml` | 测试规范 | 空 | 离线回退测试 |

### 4.2 被测应用关键文件

| 文件路径 | 职责 | 与 E2E 测试关系 |
|----------|------|----------------|
| `ui/mobile/App.tsx` | 应用根组件 | E2E 测试入口点 |
| `ui/mobile/src/navigation/MainTabs.tsx` | 底部标签导航 | E2E 测试导航目标 |
| `ui/mobile/src/screens/LiveScreen/index.tsx` | Live 屏幕 | `live_screen.yaml` 测试目标 |
| `ui/mobile/src/screens/VitalsScreen/index.tsx` | Vitals 屏幕 | `vitals_screen.yaml` 测试目标 |
| `ui/mobile/src/screens/ZonesScreen/index.tsx` | Zones 屏幕 | `zones_screen.yaml` 测试目标 |
| `ui/mobile/src/screens/MATScreen/index.tsx` | MAT 屏幕 | `mat_screen.yaml` 测试目标 |
| `ui/mobile/src/screens/SettingsScreen/index.tsx` | Settings 屏幕 | `settings_screen.yaml` 测试目标 |
| `ui/mobile/src/components/ConnectionBanner.tsx` | 连接状态横幅 | 所有测试的通用断言目标 |

### 4.3 应用配置相关文件

| 文件路径 | 关键配置项 |
|----------|-----------|
| `ui/mobile/app.config.ts` | `bundleIdentifier: 'com.ruvnet.wifidensepose'` |
| `ui/mobile/app.json` | Expo 应用配置 |
| `ui/mobile/package.json` | 依赖管理、测试脚本 |

### 4.4 测试基础设施文件

| 文件路径 | 用途 |
|----------|------|
| `ui/mobile/jest.config.js` | Jest 单元测试配置 |
| `ui/mobile/jest.setup.ts` | Jest 测试环境设置 |
| `ui/mobile/jest.setup.pre.js` | Jest 预设置（全局变量保护） |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 Maestro 框架

```
依赖类型: 外部工具 (CLI)
安装方式: curl -Ls "https://get.maestro.mobile.dev" | bash
版本要求: Latest (根据 ADR-034)
作用: 执行 YAML 测试规范
```

#### 5.1.2 被测应用依赖

```json
// package.json 关键依赖
{
  "dependencies": {
    "expo": "~55.0.4",                    // 应用运行时
    "react-native": "0.83.2",             // 原生层
    "@react-navigation/bottom-tabs": "^7.15.3"  // 导航测试目标
  }
}
```

### 5.2 交互关系图

```
┌─────────────────────────────────────────────────────────────────┐
│                        E2E 测试生态                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────┐         ┌─────────────────────────────┐  │
│   │   Maestro CLI   │◄───────▶│   ui/mobile/e2e/.maestro/   │  │
│   │   (外部工具)     │         │   - config.yaml             │  │
│   │                 │         │   - *.yaml (测试规范)        │  │
│   └────────┬────────┘         └─────────────────────────────┘  │
│            │                                                    │
│            │ 启动/控制                                          │
│            ▼                                                    │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │              被测应用 (WiFi-DensePose Mobile)             │  │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │  │
│   │  │  LiveScreen │  │VitalsScreen │  │   MATScreen     │   │  │
│   │  └─────────────┘  └─────────────┘  └─────────────────┘   │  │
│   │  ┌─────────────┐  ┌─────────────────────────────────────┐ │  │
│   │  │ ZonesScreen │  │         SettingsScreen              │ │  │
│   │  └─────────────┘  └─────────────────────────────────────┘ │  │
│   └─────────────────────────────────────────────────────────┘  │
│            │                                                    │
│            │ WebSocket / REST                                   │
│            ▼                                                    │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │           Rust Sensing Server (测试依赖服务)               │  │
│   │              ws://host:3001/ws/sensing                   │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.3 测试执行流程

```bash
# 根据 ADR-034 和 README.md 的测试执行命令

# 1. 启动被测应用
npx expo start --ios     # 或 --android

# 2. 执行 E2E 测试
maestro test e2e/        # 运行所有 E2E 规范

# 3. 单独测试特定屏幕
maestro test e2e/live_screen.yaml
maestro test e2e/offline_fallback.yaml
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **E2E 测试缺失** | 高 | 所有 YAML 文件为空，无自动化 E2E 覆盖 |
| **配置未初始化** | 中 | `config.yaml` 为空，缺少 appId 等关键配置 |
| **测试与开发进度不匹配** | 中 | 应用功能已实现（ADR-034 Phase 1-4），但 Phase 5 测试未完成 |
| **CI/CD 集成风险** | 中 | 无法在当前状态下集成到 CI 流水线 |

### 6.2 边界条件

#### 6.2.1 测试环境边界

```
┌─────────────────────────────────────────────────────────────┐
│                    E2E 测试边界条件                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  平台边界:                                                   │
│   - iOS: 需要 macOS + Xcode + iOS Simulator                 │
│   - Android: 需要 Android SDK + Emulator                    │
│   - 物理设备: 需要连接真机并启用开发者模式                      │
│                                                             │
│  网络边界:                                                   │
│   - 需要 Rust Sensing Server 运行 (ws://host:3001)          │
│   - offline_fallback.yaml 需要模拟网络断开场景                │
│                                                             │
│  状态边界:                                                   │
│   - 应用冷启动 vs 热启动                                     │
│   - 模拟数据模式 vs 实时数据模式                               │
│   - 不同连接状态 (connected/simulated/disconnected)          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### 6.2.2 Maestro 框架限制

| 限制 | 影响 |
|------|------|
| WebView 内容测试有限 | GaussianSplatWebView 内部 3D 渲染难以断言 |
| 动画断言精度 | SparklineChart 等动态图表难以精确验证 |
| 传感器模拟 | RSSI 扫描需要物理设备或复杂模拟 |

### 6.3 改进建议

#### 6.3.1 立即行动项 (P0)

1. **填充 Maestro 配置**

```yaml
# ui/mobile/e2e/.maestro/config.yaml 建议内容
appId: com.ruvnet.wifidensepose

flows:
  - "*.yaml"

timeouts:
  default: 10000
  long: 30000

env:
  TEST_SERVER_URL: "http://localhost:3000"
  TEST_WS_URL: "ws://localhost:3001"
```

2. **实现基础 E2E 测试规范**

```yaml
# ui/mobile/e2e/live_screen.yaml 建议内容
appId: com.ruvnet.wifidensepose
---
- launchApp:
    clearState: true

- waitForAnimationToEnd

# 验证底部导航存在
- assertVisible: "Live"
- assertVisible: "Vitals"
- assertVisible: "Zones"
- assertVisible: "MAT"
- assertVisible: "Settings"

# 验证 Live 屏幕元素
- assertVisible: "Loading live renderer"

# 等待渲染完成（模拟模式下）
- extendedWaitUntil:
    visible: "FPS"
    timeout: 10000
```

#### 6.3.2 短期改进 (P1)

1. **添加测试标识符 (Test IDs)**

```typescript
// 在关键组件中添加 testID
// src/components/ConnectionBanner.tsx
<View testID="connection-banner" accessibilityLabel={status}>
  <Text testID="connection-status-text">{text}</Text>
</View>
```

2. **实现离线回退测试**

```yaml
# offline_fallback.yaml 建议内容
appId: com.ruvnet.wifidensepose
---
# 测试无服务器时的模拟模式自动激活
- launchApp
- waitForAnimationToEnd
- assertVisible: "SIMULATED DATA"  # 验证模拟模式激活
```

3. **CI/CD 集成**

```yaml
# .github/workflows/e2e.yml 建议
name: E2E Tests
on: [push, pull_request]
jobs:
  maestro:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Maestro
        run: curl -Ls "https://get.maestro.mobile.dev" | bash
      - name: Run E2E Tests
        run: maestro test ui/mobile/e2e/
```

#### 6.3.3 长期优化 (P2)

1. **测试数据工厂**
   - 创建模拟数据生成器用于 E2E 测试
   - 与 `simulation.service.ts` 集成

2. **视觉回归测试**
   - 集成 screenshot testing
   - 验证 3D splat 渲染结果

3. **性能测试**
   - 添加启动时间测试
   - 内存使用监控

4. **多设备测试矩阵**
   - iPhone 15 Pro / iPhone SE
   - Android API 34+ 多种屏幕尺寸

---

## 7. 附录

### 7.1 参考文档

| 文档 | 路径 | 相关性 |
|------|------|--------|
| ADR-034 | `docs/adr/ADR-034-expo-mobile-app.md` | 架构决策，E2E 测试规划 |
| Mobile README | `ui/mobile/README.md` | 开发指南，测试命令 |
| Maestro 官方文档 | https://maestro.mobile.dev/ | 框架参考 |

### 7.2 相关代码统计

```
ui/mobile/e2e/ 目录统计:
├── 文件总数: 7
├── 空文件: 7 (100%)
├── 配置目录: 1 (.maestro/)
├── 测试规范: 6 (*.yaml)
└── 总大小: 0 bytes
```

### 7.3 实现优先级矩阵

| 测试文件 | 业务价值 | 实现难度 | 建议优先级 |
|----------|----------|----------|------------|
| `settings_screen.yaml` | 高 | 低 | P0 (基础功能) |
| `offline_fallback.yaml` | 高 | 中 | P0 (核心特性) |
| `live_screen.yaml` | 高 | 高 | P1 (复杂 UI) |
| `vitals_screen.yaml` | 中 | 中 | P1 |
| `zones_screen.yaml` | 中 | 中 | P2 |
| `mat_screen.yaml` | 中 | 高 | P2 |

---

**研究结论**: `.maestro/` 目录是 WiFi-DensePose Mobile 应用 E2E 测试的基础设施占位符。当前所有配置文件均为空，需要根据 ADR-034 的规划填充 Maestro 配置和 YAML 测试规范，以实现完整的端到端测试覆盖。
