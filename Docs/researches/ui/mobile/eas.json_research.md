# eas.json 研究文档

## 场景与职责

`eas.json` 是 Expo Application Services (EAS) 的配置文件，定义云构建、提交和更新的工作流。它是 Expo 托管构建服务的核心配置，控制如何构建 iOS/Android 应用。

## 功能点目的

1. **构建配置**：定义 development、preview、production 三种构建环境
2. **版本管理**：自动递增版本号
3. **分发控制**：控制构建产物分发方式（内部测试/商店）
4. **CLI 版本约束**：指定最低 EAS CLI 版本

## 具体技术实现

### CLI 版本约束
```json
{
  "cli": {
    "version": ">= 4.0.0"
  }
}
```
- 要求 EAS CLI 版本 >= 4.0.0
- 防止使用过时 CLI 导致构建失败

### 构建配置
```json
{
  "build": {
    "development": {
      "developmentClient": true,  // 使用开发客户端
      "distribution": "internal"  // 内部分发
    },
    "preview": {
      "distribution": "internal"   // 预览版内部分发
    },
    "production": {
      "autoIncrement": true        // 自动递增版本号
    }
  }
}
```

**配置详解**：

| 配置项 | development | preview | production |
|--------|-------------|---------|------------|
| developmentClient | true | - | - |
| distribution | internal | internal | - |
| autoIncrement | - | - | true |

**developmentClient**: 
- 使用 `expo-dev-client` 构建自定义开发客户端
- 支持热重载、调试功能
- 不适用于生产发布

**distribution**:
- `internal`: 通过 EAS 内部分发或 ad-hoc 安装
- 省略: 提交到 App Store/Play Store

**autoIncrement**:
- 自动递增 `versionCode` (Android) 和 `buildNumber` (iOS)
- 基于远程构建历史

## 关键代码路径与文件引用

### 相关文件
| 文件 | 关系 |
|------|------|
| `app.json` | EAS 读取应用元数据 |
| `app.config.ts` | EAS 合并动态配置 |
| `package.json` | 检查 `expo-dev-client` 依赖 |

### 命令映射
```bash
# development 构建
eas build --profile development

# preview 构建
eas build --profile preview

# production 构建
eas build --profile production

# 自动选择（根据 git 分支）
eas build
```

## 依赖与外部交互

### EAS 服务
| 服务 | 交互 |
|------|------|
| EAS Build | 读取配置执行云构建 |
| EAS Submit | 使用配置提交到商店 |
| EAS Update | 配置更新通道 |

### 构建流程
```
eas build --profile development
├── 读取 eas.json 配置
├── 准备构建环境
├── 安装依赖 (npm install)
├── 执行 prebuild (生成原生项目)
├── 构建原生应用
└── 分发 (internal/商店)
```

## 风险、边界与改进建议

### 风险
1. **版本冲突**：autoIncrement 可能与手动版本管理冲突
2. **凭证缺失**：production 构建需要 Apple/Google 开发者凭证
3. **构建队列**：EAS 免费版有并发构建限制
4. **配置漂移**：本地和远程配置可能不一致

### 边界
1. **仅 EAS 使用**：不影响本地 `expo build` 或 `expo prebuild`
2. **JSON 限制**：不支持条件逻辑（需使用 app.config.ts）
3. **平台差异**：某些配置仅适用于特定平台

### 改进建议

1. **添加平台特定配置**：
```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "android": {
        "buildType": "apk"
      },
      "ios": {
        "simulator": true
      }
    }
  }
}
```

2. **添加环境变量**：
```json
{
  "build": {
    "production": {
      "autoIncrement": true,
      "env": {
        "API_URL": "https://api.production.com",
        "ANALYTICS_ENABLED": "true"
      }
    }
  }
}
```

3. **添加缓存配置**：
```json
{
  "build": {
    "production": {
      "autoIncrement": true,
      "cache": {
        "disabled": false,
        "key": "lockfiles",
        "customPaths": ["./assets"]
      }
    }
  }
}
```

4. **添加提交配置**：
```json
{
  "build": {
    "production": {
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {
      "android": {
        "serviceAccountKeyPath": "./google-service-account.json",
        "track": "internal"
      },
      "ios": {
        "ascAppId": "1234567890",
        "ascTeamId": "TEAM123"
      }
    }
  }
}
```

5. **添加更新通道**：
```json
{
  "build": {
    "preview": {
      "distribution": "internal",
      "channel": "preview"
    },
    "production": {
      "autoIncrement": true,
      "channel": "production"
    }
  },
  "update": {
    "default": {
      "channel": "production"
    }
  }
}
```

6. **添加扩展配置**：
```json
{
  "build": {
    "staging": {
      "distribution": "internal",
      "env": {
        "APP_ENV": "staging"
      },
      "android": {
        "gradleCommand": ":app:assembleStaging"
      }
    }
  }
}
```

7. **使用扩展继承**：
```json
{
  "build": {
    "base": {
      "node": "18.19.0",
      "yarn": "1.22.21"
    },
    "development": {
      "extends": "base",
      "developmentClient": true
    }
  }
}
```
