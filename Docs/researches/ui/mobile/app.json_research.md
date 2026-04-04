# app.json 研究文档

## 场景与职责

`app.json` 是 Expo 应用的静态配置文件，定义应用的视觉外观、平台能力和行为。与 `app.config.ts` 不同，此文件为纯 JSON 格式，适用于不需要动态逻辑的配置项。

## 功能点目的

1. **视觉 branding**：应用图标、启动屏、主题色
2. **平台能力**：iOS/Android 特定功能开关
3. **Web 支持**：PWA 相关配置（favicon）
4. **屏幕方向**：锁定为竖屏

## 具体技术实现

### 基础配置
```json
{
  "expo": {
    "name": "mobile",           // 应用名称
    "slug": "mobile",           // Expo 项目 slug
    "version": "1.0.0",         // 版本号
    "orientation": "portrait",  // 屏幕方向
    "userInterfaceStyle": "light" // 默认 UI 风格
  }
}
```

### 图标资源
```json
{
  "icon": "./assets/icon.png",           // 应用图标
  "splash": {
    "image": "./assets/splash-icon.png", // 启动屏
    "resizeMode": "contain",             // 缩放模式
    "backgroundColor": "#ffffff"         // 背景色
  }
}
```

### Android 自适应图标
```json
{
  "android": {
    "adaptiveIcon": {
      "backgroundColor": "#E6F4FE",
      "foregroundImage": "./assets/android-icon-foreground.png",
      "backgroundImage": "./assets/android-icon-background.png",
      "monochromeImage": "./assets/android-icon-monochrome.png"
    },
    "predictiveBackGestureEnabled": false
  }
}
```
**技术细节**：
- Android 13+ 支持自适应图标（分层图标）
- `foregroundImage`：图标前景层
- `backgroundImage`：图标背景层（替代 backgroundColor）
- `monochromeImage`：单色主题图标（Android 13+）

### iOS 配置
```json
{
  "ios": {
    "supportsTablet": true  // 支持 iPad
  }
}
```

### Web 配置
```json
{
  "web": {
    "favicon": "./assets/favicon.png"
  }
}
```

## 关键代码路径与文件引用

### 资源文件
| 路径 | 用途 | 规格建议 |
|------|------|----------|
| `./assets/icon.png` | 应用图标 | 1024x1024 px |
| `./assets/splash-icon.png` | 启动屏 | 1242x2436 px |
| `./assets/android-icon-foreground.png` | Android 前景 | 432x432 px |
| `./assets/android-icon-background.png` | Android 背景 | 432x432 px |
| `./assets/android-icon-monochrome.png` | Android 单色 | 432x432 px |
| `./assets/favicon.png` | Web favicon | 48x48 px |

### 相关配置
| 文件 | 关系 |
|------|------|
| `app.config.ts` | 动态配置，Expo 会合并两者 |
| `eas.json` | EAS Build 引用这些配置 |

## 依赖与外部交互

### Expo 工具链
| 工具 | 交互 |
|------|------|
| `expo prebuild` | 生成本地项目时使用这些配置 |
| `expo build` | 构建独立应用 |
| EAS Build | 云构建服务读取配置 |

### 平台特定
| 平台 | 配置影响 |
|------|----------|
| iOS | Info.plist、Assets.xcassets |
| Android | AndroidManifest.xml、res/ |
| Web | index.html、manifest.json |

## 风险、边界与改进建议

### 风险
1. **资源缺失**：引用的图片不存在会导致构建失败
2. **尺寸不规范**：图标尺寸不符合平台要求可能被拒审
3. **配置冲突**：与 `app.config.ts` 相同键可能产生意外行为
4. **版本不一致**：与 `package.json` 版本号可能不同步

### 边界
1. **静态配置**：不支持条件逻辑或环境变量
2. **JSON 限制**：不支持注释（实际有注释但非标准）
3. **构建时固化**：发布后无法修改（除非使用 EAS Update）

### 改进建议

1. **添加 iOS 特定配置**：
```json
{
  "ios": {
    "supportsTablet": true,
    "requireFullScreen": false,
    "infoPlist": {
      "NSCameraUsageDescription": "This app uses camera for...",
      "NSLocationWhenInUseUsageDescription": "Location is used for WiFi scanning"
    }
  }
}
```

2. **添加 Android 权限**：
```json
{
  "android": {
    "permissions": [
      "ACCESS_FINE_LOCATION",
      "ACCESS_WIFI_STATE",
      "CHANGE_WIFI_STATE"
    ]
  }
}
```

3. **添加插件配置**：
```json
{
  "plugins": [
    [
      "expo-build-properties",
      {
        "android": {
          "compileSdkVersion": 34,
          "targetSdkVersion": 34
        },
        "ios": {
          "deploymentTarget": "15.0"
        }
      }
    ]
  ]
}
```

4. **添加 EAS Update 配置**：
```json
{
  "updates": {
    "enabled": true,
    "checkAutomatically": "ON_LOAD",
    "fallbackToCacheTimeout": 0,
    "url": "https://u.expo.dev/your-project-id"
  },
  "runtimeVersion": {
    "policy": "sdkVersion"
  }
}
```

5. **统一版本管理**：
```json
{
  "version": "1.0.0",
  "android": {
    "versionCode": 1
  },
  "ios": {
    "buildNumber": "1.0.0.1"
  }
}
```

6. **移除与 app.config.ts 的重复**：
   - 建议将 `name`、`slug`、`version` 移至 `app.config.ts`
   - 此文件仅保留视觉相关配置
