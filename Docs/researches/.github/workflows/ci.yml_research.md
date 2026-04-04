# GitHub Actions Workflow: ci.yml - Continuous Integration

## 场景与职责

本工作流是项目的**持续集成（CI）流水线**，负责在代码提交和PR时执行全面的质量验证。它是WiFi-DensePose项目的核心质量门禁，确保所有进入主分支的代码都经过严格的自动化测试和检查。

**核心职责：**
1. 代码质量和安全检查（格式化、lint、类型检查、安全扫描）
2. 多版本Python单元测试和集成测试
3. 性能测试（Locust负载测试）
4. Docker镜像构建、测试和安全扫描
5. API文档自动生成和发布
6. 自动化GitHub Release创建

## 功能点目的

### 1. 代码质量门禁（code-quality Job）
- **Black格式化检查**：确保代码风格一致
- **Flake8 Linting**：检查代码规范和潜在问题
- **MyPy类型检查**：静态类型验证
- **Bandit安全扫描**：Python代码安全漏洞检测
- **Safety依赖扫描**：检查依赖包已知漏洞

### 2. 多版本测试矩阵（test Job）
- 支持Python 3.10、3.11、3.12
- 使用PostgreSQL和Redis服务容器
- 单元测试（pytest）+ 覆盖率报告
- 集成测试
- Codecov覆盖率上传

### 3. 性能测试（performance-test Job）
- 使用Locust执行负载测试
- 50并发用户，5用户/秒递增
- 60秒测试时长
- 仅在main分支push时触发

### 4. Docker构建和扫描（docker-build Job）
- 多平台构建（linux/amd64, linux/arm64）
- Buildx缓存优化
- 镜像安全扫描（Trivy）
- SARIF结果上传到GitHub Security

### 5. API文档（docs Job）
- 自动生成OpenAPI规范
- 部署到GitHub Pages

### 6. 通知和发布（notify Job）
- Slack通知（成功/失败）
- 自动创建GitHub Release

## 具体技术实现

### 关键流程

```
Push/PR触发
    ↓
代码质量检查（并行）
    ↓
测试矩阵（3 Python版本 × PostgreSQL + Redis）
    ↓
性能测试（main分支）
    ↓
Docker构建 + 安全扫描
    ↓
API文档生成（main分支）
    ↓
通知 + Release创建
```

### 数据结构

**测试矩阵配置：**
```yaml
strategy:
  matrix:
    python-version: ['3.10', '3.11', '3.12']
```

**服务容器：**
| 服务 | 镜像 | 端口 | 健康检查 |
|------|------|------|----------|
| PostgreSQL | postgres:15 | 5432:5432 | pg_isready |
| Redis | redis:7 | 6379:6379 | redis-cli ping |

**环境变量：**
```yaml
PYTHON_VERSION: '3.11'
NODE_VERSION: '18'
REGISTRY: ghcr.io
IMAGE_NAME: ${{ github.repository }}
```

### 关键命令

**代码质量检查：**
```bash
# 格式化检查
black --check --diff src/ tests/

# Linting
flake8 src/ tests/ --max-line-length=88 --extend-ignore=E203,W503

# 类型检查
mypy src/ --ignore-missing-imports

# 安全扫描
bandit -r src/ -f json -o bandit-report.json
safety check --json --output safety-report.json
```

**测试执行：**
```bash
# 单元测试
pytest tests/unit/ -v --cov=src --cov-report=xml --cov-report=html --junitxml=junit.xml

# 集成测试
pytest tests/integration/ -v --junitxml=integration-junit.xml
```

**性能测试：**
```bash
# 启动应用
uvicorn src.api.main:app --host 0.0.0.0 --port 8000 &

# 执行Locust测试
locust -f tests/performance/locustfile.py --headless --users 50 --spawn-rate 5 --run-time 60s --host http://localhost:8000
```

**Docker构建：**
```bash
# 多平台构建
docker/build-push-action@v5
  platforms: linux/amd64,linux/arm64
  cache-from: type=gha
  cache-to: type=gha,mode=max
```

**OpenAPI生成：**
```python
from src.api.main import app
import json
with open('openapi.json', 'w') as f:
    json.dump(app.openapi(), f, indent=2)
```

## 关键代码路径与文件引用

### 工作流文件
- `.github/workflows/ci.yml` - 本工作流定义（323行）

### 代码质量工具配置
- `pyproject.toml` - Black、MyPy等工具配置
- `requirements.txt` - 项目依赖

### 测试相关
- `tests/unit/` - 单元测试目录
- `tests/integration/` - 集成测试目录
- `tests/performance/locustfile.py` - Locust性能测试脚本

### 应用代码
- `src/` - 主源代码目录
- `src/api/main.py` - FastAPI应用入口

### 文档
- `docs/` - 文档目录（API文档部署源）

### 使用的GitHub Actions
- `actions/checkout@v4` - 代码检出
- `actions/setup-python@v5` - Python环境设置
- `actions/upload-artifact@v4` - 产物上传
- `codecov/codecov-action@v4` - 覆盖率上传
- `docker/setup-buildx-action@v3` - Docker Buildx
- `docker/login-action@v3` - 容器注册表登录
- `docker/metadata-action@v5` - 镜像元数据
- `docker/build-push-action@v5` - 镜像构建
- `aquasecurity/trivy-action@master` - 容器安全扫描
- `github/codeql-action/upload-sarif@v3` - SARIF上传
- `peaceiris/actions-gh-pages@v4` - GitHub Pages部署
- `8398a7/action-slack@v3` - Slack通知
- `softprops/action-gh-release@v2` - Release创建

## 依赖与外部交互

### Secrets依赖
| Secret | 用途 |
|--------|------|
| GITHUB_TOKEN | 容器注册表登录、Release创建、Pages部署 |
| SLACK_WEBHOOK_URL | Slack通知（可选） |
| CODECOV_TOKEN | 覆盖率上传（可选） |

### 外部服务
- **GitHub Container Registry (ghcr.io)** - 镜像存储
- **Codecov** - 覆盖率报告托管
- **Slack** - 通知渠道
- **GitHub Pages** - API文档托管

### 触发条件
| 事件 | 分支 | 执行内容 |
|------|------|----------|
| push | main, develop, feature/*, feat/*, hotfix/* | 完整CI |
| pull_request | main, develop | 完整CI |
| workflow_dispatch | - | 手动触发完整CI |

## 风险、边界与改进建议

### 当前风险

1. **测试覆盖率依赖**
   - 当前仅上传覆盖率报告，无强制覆盖率门控
   - 建议：增加覆盖率阈值检查（如80%），低于阈值则失败

2. **性能测试环境不稳定**
   - 性能测试在GitHub Actions runner上执行，资源不保证一致
   - 建议：使用专用性能测试环境或基准测试对比（与历史数据比较）

3. **安全扫描误报**
   - Bandit和Safety可能产生误报，使用continue-on-error
   - 建议：建立漏洞白名单机制，区分可接受和必须修复的漏洞

4. **Docker测试简单**
   - 仅检查/health端点，不验证完整功能
   - 建议：增加容器内集成测试

5. **多平台构建时间长**
   - arm64构建需要模拟，耗时较长
   - 建议：使用原生arm64 runner或交叉编译优化

### 边界条件

1. **服务容器启动时间**：PostgreSQL和Redis需要健康检查通过后才可用
2. **并发限制**：GitHub Actions并发job数限制可能影响大矩阵构建
3. **缓存失效**：Docker层缓存和pip缓存策略需要优化
4. **资源限制**：免费版GitHub Actions有运行时间和存储限制

### 改进建议

1. **测试并行化**：
   - 使用pytest-xdist加速单元测试
   - 分离快速测试（PR）和完整测试（main分支）

2. **安全扫描增强**：
   - 集成Snyk或SonarQube进行更全面的安全分析
   - 建立漏洞响应SLA

3. **性能基准**：
   - 存储历史性能数据，检测回归
   - 集成Grafana或类似工具可视化趋势

4. **构建优化**：
   - 使用BuildKit缓存挂载优化层缓存
   - 分离依赖安装和应用代码层

5. **质量门禁强化**：
   - 增加代码复杂度检查（radon）
   - 增加导入排序检查（isort）
   - 增加文档覆盖率检查

6. **可观测性**：
   - 集成OpenTelemetry追踪测试执行
   - 建立CI指标仪表板（执行时间、成功率、 flaky test识别）
