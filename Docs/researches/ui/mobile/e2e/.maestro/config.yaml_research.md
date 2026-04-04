# ui/mobile/e2e/.maestro/config.yaml 研究文档

> 研究范围：ui/mobile/e2e/.maestro/config.yaml 及其上下文依赖
> 研究时间：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 文件定位

`ui/mobile/e2e/.maestro/config.yaml` 是 WiFi-DensePose 移动应用的 **Maestro E2E 测试框架全局配置文件**。该文件位于 E2E 测试目录的 `.maestro/` 子目录下，是 Maestro 测试引擎识别和执行的入口配置。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 应用标识配置 | 定义被测应用的 bundle ID / app ID |
| 全局执行参数 | 配置超时、重试策略、截图选项等 |
| 环境配置 | 定义测试环境变量、标签、扩展配置 |
| 测试套件组织 | 作为 Maestro 测试执行的根配置 |

### 1.3 当前状态

**重要发现**：`config.yaml` 当前为 **空文件**（0 字节），尚未配置任何 Maestro 参数。这意味着：

1. Maestro 测试无法执行（缺少必要的 `appId` 配置）
2. E2E 测试框架处于未就绪状态
3. 需要补充基础配置才能启用自动化测试

### 1.4 目录上下文

```
ui/mobile/e2e/
├── .maestro/
│   └── config.yaml          # Maestro 全局配置（当前为空）
├── live_screen.yaml         # Live 屏幕 E2E 测试（当前为空）
├── vitals_screen.yaml       # Vitals 屏幕 E2E 测试（当前为空）
├── zones_screen.yaml        # Zones 屏幕 E2E 测试（当前为空）
├── mat_screen.yaml          # MAT 屏幕 E2E 测试（当前为空）
├── settings_screen.yaml     # Settings 屏幕 E2E 测试（当前为空）
└── offline_fallback.yaml    # 离线降级测试（当前为空）
```

---

## 2. 功能点目的

### 2.1 Maestro 框架概述

Maestro 是移动端 E2E 测试框架，使用声明式 YAML 语法定义用户交互流程。其核心特点：

- **跨平台**：支持 iOS (Simulator/Device) 和 Android (Emulator/Device)
- **声明式**：无需编写代码，YAML 定义测试步骤
- **稳定性**：内置智能等待和重试机制
- **IDE 支持**：Maestro Studio 提供可视化测试编辑

### 2.2 config.yaml 预期功能

基于 Maestro 官方规范和项目上下文，`config.yaml` 应配置：

| 配置项 | 用途 | 预期值 |
|--------|------|--------|
| `appId` | 被测应用标识 | `com.ruvnet.wifidensepose` (Android) / bundle ID (iOS) |
| `name` | 测试套件名称 | `WiFi-DensePose E2E` |
| `tags` | 测试分类标签 | `['regression', 'smoke', 'critical']` |
| `env` | 环境变量 | `BASE_URL`, `TEST_USER` 等 |
| `flows` | 测试流程引用 | 引用同级目录的 YAML 测试文件 |

### 2.3 被测应用功能上下文

该配置文件服务于 WiFi-DensePose 移动应用，应用核心功能包括：

| 功能屏幕 | 测试文件 | 验证目标 |
|----------|----------|----------|
| **Live** | `live_screen.yaml` | 3D Gaussian Splat 渲染、HUD 显示、WebView 加载 |
| **Vitals** | `vitals_screen.yaml` | 呼吸/心率仪表盘、Sparkline 图表、RSSI 历史 |
| **Zones** | `zones_screen.yaml` | 区域热力图、SVG 渲染、手势交互 |
| **MAT** | `mat_screen.yaml` | 幸存者计数、警报列表、WebView Bridge |
| **Settings** | `settings_screen.yaml` | 服务器 URL 配置、主题切换、RSSI 开关 |
| **Offline** | `offline_fallback.yaml` | 离线降级、模拟数据模式、重连恢复 |

---

## 3. 具体技术实现

### 3.1 Maestro 配置规范

#### 3.1.1 基础配置结构

```yaml
# Maestro config.yaml 标准结构
appId: com.ruvnet.wifidensepose
name: WiFi-DensePose Mobile E2E

# 可选：扩展配置
extends:
  - ./base-config.yaml

# 可选：环境变量
env:
  TEST_SERVER_URL: http://localhost:3000
  SIMULATION_MODE: true

# 可选：标签
tags:
  - mobile
  - e2e
  - sensing

# 可选：执行配置
executionOrder:
  flowsOrder:
    - live_screen.yaml
    - vitals_screen.yaml
    - zones_screen.yaml
    - mat_screen.yaml
    - settings_screen.yaml
    - offline_fallback.yaml
```

#### 3.1.2 应用 ID 推导

根据项目配置推导 `appId`：

```typescript
// ui/mobile/app.config.ts
export default {
  ios: {
    bundleIdentifier: 'com.ruvnet.wifidensepose',
  },
  android: {
    package: 'com.ruvnet.wifidensepose',
  },
};
```

**结论**：`appId` 应为 `com.ruvnet.wifidensepose`

### 3.2 测试流程 YAML 规范

#### 3.2.1 示例测试流程（live_screen.yaml 预期实现）

```yaml
# 引用 config.yaml 中的应用 ID
appId: com.ruvnet.wifidensepose
---
# 启动应用
- launchApp

# 等待应用加载
- waitForAnimationToEnd:
    timeout: 10000

# 验证 Live 屏幕元素
- assertVisible: "Live"
- assertVisible: "Loading live renderer"

# 等待 WebView 加载完成
- extendedWaitUntil:
    visible: "RSSI"
    timeout: 15000

# 验证 HUD 元素
- assertVisible: "LIVE|SIMULATED"  # 正则匹配
- assertVisible: ".*dBm"            # RSSI 值
```

#### 3.2.2 关键 Maestro 命令

| 命令 | 用途 | 示例 |
|------|------|------|
| `launchApp` | 启动应用 | `- launchApp` |
| `tapOn` | 点击元素 | `- tapOn: "Settings"` |
| `assertVisible` | 验证可见 | `- assertVisible: "RSSI"` |
| `inputText` | 输入文本 | `- inputText: "192.168.1.100"` |
| `waitForAnimationToEnd` | 等待动画 | `- waitForAnimationToEnd` |
| `extendedWaitUntil` | 条件等待 | `- extendedWaitUntil: { visible: "Connected", timeout: 10000 }` |
| `runFlow` | 引用子流程 | `- runFlow: subflows/login.yaml` |

### 3.3 与移动应用的技术集成

#### 3.3.1 应用启动流程

```
Maestro CLI
    │
    ▼
config.yaml (读取 appId)
    │
    ▼
launchApp ──────────────────────┐
    │                           │
    ▼                           │
Expo / React Native Runtime     │
    │                           │
    ▼                           │
App.tsx (入口)                  │
    │                           │
    ├── ThemeProvider           │
    ├── NavigationContainer     │
    │       │                   │
    │       ▼                   │
    │   MainTabs (底部导航)      │
    │       │                   │
    │       ├── LiveScreen ◄────┤
    │       ├── VitalsScreen    │
    │       ├── ZonesScreen     │
    │       ├── MATScreen       │
    │       └── SettingsScreen  │
    │                           │
    └── WebSocket 连接          │
            │                   │
            ▼                   │
    ws.service.ts               │
            │                   │
            ├── 连接成功 ───────┤
            │   (LIVE 模式)     │
            │                   │
            └── 连接失败 ───────┤
                (SIM 模式)      │
```

#### 3.3.2 测试可观测元素

基于源代码分析，Maestro 可交互/验证的 UI 元素：

| 屏幕 | 可测试元素 | 选择器策略 |
|------|------------|------------|
| **Live** | "Live" 标签、RSSI 文本、FPS 计数、Confidence 百分比、"Retry" 按钮 | 文本匹配、部分匹配 |
| **Vitals** | "Vitals" 标签、呼吸率数值、心率数值、"RSSI HISTORY" 标签 | 文本匹配 |
| **Zones** | "Zones" 标签、"Floor Plan" 文本、人员计数、更新时间 | 文本匹配 |
| **MAT** | "MAT" 标签、幸存者计数、警报列表、"Zone A/B" | 文本匹配 |
| **Settings** | "Settings" 标签、服务器 URL 输入框、RSSI 开关、主题选择器 | ID 或文本匹配 |

### 3.4 状态管理影响测试

应用使用 Zustand 进行状态管理，测试需考虑：

```typescript
// src/stores/settingsStore.ts
export const useSettingsStore = create<SettingsState>()(
  persist(
    (set) => ({
      serverUrl: 'http://localhost:3000',  // 默认服务器地址
      rssiScanEnabled: false,
      theme: 'system',
      alertSoundEnabled: true,
    }),
    {
      name: 'wifi-densepose-settings',
      storage: createJSONStorage(() => AsyncStorage),  // 持久化
    },
  ),
);
```

**测试影响**：
- 设置持久化意味着测试之间可能相互影响
- 需要在测试前清理 AsyncStorage 或使用独立测试环境
- 建议在 `config.yaml` 中配置 `clearState: true` 或等效操作

---

## 4. 关键代码路径与文件引用

### 4.1 E2E 测试层

| 文件 | 路径 | 当前状态 | 预期职责 |
|------|------|----------|----------|
| `config.yaml` | `ui/mobile/e2e/.maestro/config.yaml` | **空文件** | Maestro 全局配置 |
| `live_screen.yaml` | `ui/mobile/e2e/live_screen.yaml` | 空文件 | Live 屏幕 E2E 测试 |
| `vitals_screen.yaml` | `ui/mobile/e2e/vitals_screen.yaml` | 空文件 | Vitals 屏幕 E2E 测试 |
| `zones_screen.yaml` | `ui/mobile/e2e/zones_screen.yaml` | 空文件 | Zones 屏幕 E2E 测试 |
| `mat_screen.yaml` | `ui/mobile/e2e/mat_screen.yaml` | 空文件 | MAT 屏幕 E2E 测试 |
| `settings_screen.yaml` | `ui/mobile/e2e/settings_screen.yaml` | 空文件 | Settings 屏幕 E2E 测试 |
| `offline_fallback.yaml` | `ui/mobile/e2e/offline_fallback.yaml` | 空文件 | 离线降级 E2E 测试 |

### 4.2 被测屏幕层

| 文件 | 路径 | 关键导出 | 测试关注点 |
|------|------|----------|------------|
| `LiveScreen` | `src/screens/LiveScreen/index.tsx` | `LiveScreen` | WebView 加载、HUD 渲染 |
| `VitalsScreen` | `src/screens/VitalsScreen/index.tsx` | `VitalsScreen` | 仪表盘动画、数值显示 |
| `ZonesScreen` | `src/screens/ZonesScreen/index.tsx` | `ZonesScreen` | SVG 渲染、热力图更新 |
| `MATScreen` | `src/screens/MATScreen/index.tsx` | `MATScreen` | WebView Bridge、警报列表 |
| `SettingsScreen` | `src/screens/SettingsScreen/index.tsx` | `SettingsScreen` | 输入验证、持久化 |

### 4.3 服务层（影响 E2E 行为）

| 文件 | 路径 | 关键导出 | E2E 相关行为 |
|------|------|----------|--------------|
| `ws.service.ts` | `src/services/ws.service.ts` | `wsService` | WebSocket 连接、重连、模拟模式 |
| `api.service.ts` | `src/services/api.service.ts` | `apiService` | REST API 调用、超时处理 |
| `simulation.service.ts` | `src/services/simulation.service.ts` | `generateSimulatedData` | 模拟数据生成 |
| `rssi.service.ts` | `src/services/rssi.service.ts` | `rssiService` | 平台 RSSI 扫描 |

### 4.4 状态管理层

| 文件 | 路径 | 关键导出 | E2E 相关状态 |
|------|------|----------|--------------|
| `poseStore.ts` | `src/stores/poseStore.ts` | `usePoseStore` | 连接状态、传感帧数据 |
| `settingsStore.ts` | `src/stores/settingsStore.ts` | `useSettingsStore` | 服务器 URL、主题、RSSI 开关 |
| `matStore.ts` | `src/stores/matStore.ts` | `useMatStore` | 幸存者、警报、事件 |

### 4.5 常量配置

| 文件 | 路径 | E2E 相关常量 |
|------|------|--------------|
| `api.ts` | `src/constants/api.ts` | API 路径、端点定义 |
| `websocket.ts` | `src/constants/websocket.ts` | `WS_PATH`, `RECONNECT_DELAYS`, `MAX_RECONNECT_ATTEMPTS` |
| `simulation.ts` | `src/constants/simulation.ts` | `SIMULATION_TICK_INTERVAL_MS` |

### 4.6 项目配置（用于推导 appId）

| 文件 | 路径 | 关键配置 |
|------|------|----------|
| `app.config.ts` | `ui/mobile/app.config.ts` | `ios.bundleIdentifier`, `android.package` |
| `app.json` | `ui/mobile/app.json` | Expo 应用配置 |
| `package.json` | `ui/mobile/package.json` | 依赖版本、脚本 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 Maestro CLI

| 依赖 | 版本要求 | 用途 |
|------|----------|------|
| Maestro CLI | Latest | 执行 E2E 测试 |
| Java | 11+ | Maestro 运行依赖 |
| Android SDK | API 33+ | Android 测试 |
| Xcode | 15+ | iOS 测试（macOS） |

#### 5.1.2 安装命令

```bash
# 安装 Maestro
curl -Ls https://get.maestro.mobile.dev | bash

# 验证安装
maestro --version

# 执行测试（需要 config.yaml 配置后）
cd ui/mobile
maestro test e2e/
```

### 5.2 与被测应用的交互

#### 5.2.1 应用启动参数

Maestro 可通过 `launchApp` 传递参数：

```yaml
- launchApp:
    appId: com.ruvnet.wifidensepose
    clearState: true  # 清理 AsyncStorage
    clearKeychain: true  # iOS Keychain
    arguments:
      testMode: true
      mockServer: true
```

#### 5.2.2 深层链接（Deep Link）测试

应用支持通过 URL Scheme 导航：

```yaml
# 测试深层链接
- openLink: "wifidensepose://settings"
- assertVisible: "SERVER"
```

### 5.3 与后端服务的交互

E2E 测试需要后端服务配合：

| 服务 | 端点 | E2E 测试用途 |
|------|------|--------------|
| Sensing Server | `ws://host:3001/ws/sensing` | WebSocket 数据流测试 |
| REST API | `http://host:3000/api/v1/...` | 配置、历史数据测试 |
| Health Check | `http://host:3000/health` | 服务可用性验证 |

### 5.4 项目内依赖关系图

```
ui/mobile/e2e/.maestro/config.yaml
    │
    ├── 配置引用 ───────────────────────────────────────────────┐
    │    ├── appId: com.ruvnet.wifidensepose                    │
    │    └── flows: *.yaml                                      │
    │                                                           │
    ▼                                                           ▼
ui/mobile/e2e/*.yaml ◄────────────────────────────── ui/mobile/src/screens/*
    │                                                           │
    │ 测试执行                                                  │
    │                                                           │
    ▼                                                           ▼
Maestro CLI ◄──────────────────────────────────────── ui/mobile/src/services/*
    │                                                           │
    │ 驱动                                                      │
    │                                                           │
    ▼                                                           ▼
Expo / React Native Runtime ◄──────────────────────── ui/mobile/src/stores/*
    │                                                           │
    │ 运行                                                      │
    │                                                           │
    ▼                                                           ▼
App.tsx ◄──────────────────────────────────────────── ui/mobile/src/constants/*
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 高优先级风险

| 风险 | 影响 | 说明 |
|------|------|------|
| **config.yaml 为空** | E2E 测试完全无法执行 | Maestro 需要 `appId` 配置才能识别应用 |
| **所有 YAML 测试文件为空** | 无自动化 E2E 覆盖 | 7 个测试文件均为 0 字节 |
| **无 CI/CD 集成** | 无法自动化验证 | 缺少 GitHub Actions 工作流运行 Maestro |

#### 6.1.2 中优先级风险

| 风险 | 影响 | 说明 |
|------|------|------|
| **WebView 测试复杂性** | 难以验证 3D 渲染 | Gaussian Splat WebView 内容难以通过文本选择器验证 |
| **异步数据加载** | 测试不稳定 | WebSocket 数据到达时间不确定，需要智能等待 |
| **平台差异** | 测试碎片化 | iOS/Android 的 bundle ID 相同但行为可能有差异 |

### 6.2 边界情况

#### 6.2.1 WebSocket 连接边界

```typescript
// src/services/ws.service.ts
const RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];
const MAX_RECONNECT_ATTEMPTS = 10;
```

**E2E 测试边界**：
- 测试需等待最多 31 秒（退避总和）才能确认进入模拟模式
- 重连测试需要控制后端服务的启停

#### 6.2.2 数据边界

| 边界 | 值 | 测试考虑 |
|------|-----|----------|
| RSSI 历史长度 | 60 个样本 | 验证图表渲染大量数据点 |
| 热力图网格 | 20x20 = 400 单元格 | 验证 SVG 性能 |
| 人员位置上限 | 16 个（代码中 slice） | 验证多人检测显示 |

#### 6.2.3 平台边界

| 平台 | 特殊行为 | 测试策略 |
|------|----------|----------|
| iOS | RSSI 扫描为模拟数据 | 跳过 RSSI 验证或调整期望 |
| Android | 需要位置权限 | 测试权限请求流程 |
| Web | 使用 iframe 而非 WebView | 需要不同的选择器策略 |

### 6.3 改进建议

#### 6.3.1 立即执行（高优先级）

**1. 实现 config.yaml 基础配置**

```yaml
# ui/mobile/e2e/.maestro/config.yaml 建议实现
appId: com.ruvnet.wifidensepose
name: WiFi-DensePose Mobile E2E

tags:
  - mobile
  - e2e
  - sensing

env:
  TEST_SERVER_URL: http://localhost:3000
  TEST_TIMEOUT: 30000

# 可选：执行顺序
executionOrder:
  continueOnFailure: false
  flowsOrder:
    - settings_screen.yaml
    - live_screen.yaml
    - vitals_screen.yaml
    - zones_screen.yaml
    - mat_screen.yaml
    - offline_fallback.yaml
```

**2. 实现基础测试流程（live_screen.yaml）**

```yaml
appId: com.ruvnet.wifidensepose
---
# 基础启动测试
- launchApp:
    clearState: true
- waitForAnimationToEnd:
    timeout: 10000

# 验证 Live 屏幕加载
- assertVisible: "Live"
- assertVisible: "Loading live renderer"

# 等待连接状态确定（LIVE 或 SIMULATED）
- extendedWaitUntil:
    or:
      - visible: "LIVE STREAM"
      - visible: "SIMULATED DATA"
    timeout: 35000  # 考虑重连退避时间

# 验证 HUD 元素
- assertVisible: ".*dBm"  # RSSI 值
```

**3. 实现离线降级测试（offline_fallback.yaml）**

```yaml
appId: com.ruvnet.wifidensepose
---
# 确保无服务器连接
- launchApp:
    clearState: true

# 等待进入模拟模式
- extendedWaitUntil:
    visible: "SIMULATED DATA"
    timeout: 35000

# 验证模拟数据 HUD
- assertVisible: "SIM"
- assertVisible: ".*dBm"
```

#### 6.3.2 短期改进（中优先级）

| 建议 | 目标文件 | 预期收益 |
|------|----------|----------|
| 添加测试 ID（testID） | `src/screens/*` | 提高测试选择器稳定性 |
| 实现设置持久化验证 | `e2e/settings_screen.yaml` | 验证 AsyncStorage 功能 |
| 添加 MAT 警报流程测试 | `e2e/mat_screen.yaml` | 验证关键业务路径 |
| 实现截图对比测试 | `e2e/*.yaml` | 防止 UI 回归 |
| 添加 CI/CD 工作流 | `.github/workflows/e2e.yml` | 自动化测试执行 |

#### 6.3.3 长期改进（低优先级）

| 建议 | 说明 |
|------|------|
| 性能基准测试 | 测量 FPS、内存使用、启动时间 |
| 跨平台 E2E | 在 iOS Simulator 和 Android Emulator 并行运行 |
| 视觉回归测试 | 集成 Percy 或 Chromatic 对比截图 |
| 测试数据工厂 | 创建可重复的测试数据生成器 |
| Mock 服务器 | 使用 MSW 或专用 Mock 服务替代真实后端 |

#### 6.3.4 代码质量建议

| 文件 | 建议 | 优先级 |
|------|------|--------|
| `config.yaml` | 添加基础配置（appId、name、env） | 高 |
| `e2e/*.yaml` | 实现所有占位测试文件 | 高 |
| `src/components/*.tsx` | 添加 `testID` prop 支持 | 中 |
| `src/screens/*/index.tsx` | 添加可访问性标签（accessibilityLabel） | 中 |

---

## 7. 附录

### 7.1 文件大小统计

```
ui/mobile/e2e/.maestro/
└── config.yaml                   0 bytes（空文件）

ui/mobile/e2e/
├── .maestro/config.yaml          0 bytes
├── live_screen.yaml              0 bytes
├── vitals_screen.yaml            0 bytes
├── zones_screen.yaml             0 bytes
├── mat_screen.yaml               0 bytes
├── settings_screen.yaml          0 bytes
└── offline_fallback.yaml         0 bytes

总计: 0 字节（全部为空文件）
```

### 7.2 测试执行命令

```bash
# 单元测试
cd ui/mobile && npm test

# E2E 测试（需要实现 config.yaml 后）
cd ui/mobile && maestro test e2e/

# 特定屏幕 E2E
cd ui/mobile && maestro test e2e/live_screen.yaml

# 带环境变量执行
cd ui/mobile && maestro test e2e/ -e TEST_SERVER_URL=http://192.168.1.100:3000
```

### 7.3 相关文档

| 文档 | 路径 | 说明 |
|------|------|------|
| Maestro 官方文档 | https://maestro.mobile.dev/ | E2E 测试框架文档 |
| Expo Testing | https://docs.expo.dev/develop/unit-testing/ | Expo 单元测试指南 |
| React Native Testing Library | https://callstack.github.io/react-native-testing-library/ | 组件测试文档 |
| ADR-034 | `docs/adr/ADR-034-expo-mobile-app.md` | 移动应用架构决策记录 |
| E2E 目录研究 | `Docs/researches/ui/mobile/e2e/current_folder_research.md` | 父目录研究文档 |

### 7.4 应用标识确认

```typescript
// 从 app.config.ts 确认
const APP_CONFIG = {
  ios: {
    bundleIdentifier: 'com.ruvnet.wifidensepose',
  },
  android: {
    package: 'com.ruvnet.wifidensepose',
  },
};

// Maestro appId 应设置为：com.ruvnet.wifidensepose
```

---

*文档生成时间: 2026-04-05*
*研究范围: ui/mobile/e2e/.maestro/config.yaml 及其代码依赖*
*排除范围: README、docs、Docs 等文档目录（除必要上下文引用外）*
