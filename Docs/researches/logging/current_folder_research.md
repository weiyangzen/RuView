# Logging 目录研究报告

## 1. 场景与职责

### 1.1 目录定位
`logging/` 目录是 WiFi-DensePose 项目的**集中式日志收集与处理基础设施**配置目录，负责在 Kubernetes 环境下提供统一的日志聚合、处理和存储能力。

### 1.2 核心职责

| 职责领域 | 具体描述 |
|---------|---------|
| **日志收集** | 从 Kubernetes 容器、系统服务(systemd)收集日志 |
| **日志处理** | 解析、过滤、丰富日志内容，提取结构化数据 |
| **日志路由** | 根据日志级别(error/warning/info)路由到不同索引 |
| **指标提取** | 从日志中提取 Prometheus 格式的监控指标 |
| **日志存储** | 输出到 Elasticsearch 索引和 S3 长期存储 |
| **监控暴露** | 提供 Fluentd 自身的 Prometheus 指标端点 |

### 1.3 使用场景

1. **生产环境故障排查**：通过 Elasticsearch 查询分布式日志
2. **实时日志监控**：基于日志级别分离错误日志流
3. **审计与合规**：S3 长期存储满足审计要求
4. **性能分析**：从日志提取处理延迟、错误率等指标
5. **容器化部署**：作为 DaemonSet 在每个节点运行收集日志

---

## 2. 功能点目的

### 2.1 功能架构图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Logging 系统架构                                 │
├─────────────────────────────────────────────────────────────────────────┤
│  Sources (输入源)                                                        │
│  ├── Kubernetes 容器日志 (/var/log/containers/*.log)                    │
│  ├── Systemd 服务日志 (kubelet, docker, containerd)                     │
│  └── Prometheus 指标 (Fluentd 自身监控)                                  │
├─────────────────────────────────────────────────────────────────────────┤
│  Processing (处理层)                                                     │
│  ├── 多格式解析 (JSON / 正则 / 多格式)                                    │
│  ├── Kubernetes 元数据丰富 (pod, namespace, labels)                     │
│  ├── 日志级别检测 (level/severity 字段提取)                              │
│  ├── WiFi-DensePose 应用特定解析                                        │
│  └── 标签重写 (按级别路由: error/warning/info)                           │
├─────────────────────────────────────────────────────────────────────────┤
│  Outputs (输出目标)                                                      │
│  ├── Elasticsearch (按级别分索引)                                        │
│  │   ├── wifi-densepose-errors-*                                        │
│  │   ├── wifi-densepose-warnings-*                                      │
│  │   ├── wifi-densepose-info-*                                          │
│  │   ├── kubernetes-*                                                   │
│  │   └── systemd-*                                                      │
│  └── S3 长期存储 (备份所有日志)                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 核心功能点

| 功能点 | 目的 | 实现文件 |
|-------|------|---------|
| **多源日志收集** | 统一收集容器和系统日志 | `fluentd-config.yml:20-222` |
| **结构化解析** | 支持 JSON 和正则两种解析模式 | `fluentd-config.yml:29-72` |
| **K8s 元数据增强** | 自动附加 pod、namespace、labels 信息 | `fluentd-config.yml:44-54` |
| **应用特定处理** | 针对 WiFi-DensePose 应用的专门解析 | `fluentd-config.yml:87-175` |
| **级别路由** | 将 error/warning/info 日志分离到不同索引 | `fluentd-config.yml:154-175` |
| **指标提取** | 从日志生成 Prometheus 计数器 | `fluentd-config.yml:127-151` |
| **多级输出** | 同时输出到 ES 和 S3 | `fluentd-config.yml:261-449` |
| **缓冲机制** | 文件缓冲防止数据丢失 | `fluentd-config.yml:280-292` |

---

## 3. 具体技术实现

### 3.1 关键配置结构

```yaml
# 文件: logging/fluentd-config.yml
# 这是一个 Kubernetes ConfigMap + DaemonSet 组合配置

apiVersion: v1
kind: ConfigMap
metadata:
  name: fluentd-config
  namespace: kube-system
data:
  # 主配置入口，包含子配置文件
  fluent.conf: |
    @include kubernetes.conf      # K8s 容器日志收集
    @include prometheus.conf      # Prometheus 指标暴露
    @include systemd.conf         # 系统服务日志
    @include wifi-densepose.conf  # 应用特定处理
```

### 3.2 日志收集流程

#### 3.2.1 容器日志收集 (Tail 输入)

```yaml
# 代码位置: logging/fluentd-config.yml:22-41
<source>
  @type tail
  @id in_tail_container_logs
  path /var/log/containers/*.log    # 收集所有容器日志
  pos_file /var/log/fluentd-containers.log.pos  # 位置文件，防止重复
  tag kubernetes.*
  read_from_head true
  <parse>
    @type multi_format              # 多格式解析器
    <pattern>
      format json                   # 尝试 JSON 格式
      time_key time
      time_format %Y-%m-%dT%H:%M:%S.%NZ
    </pattern>
    <pattern>
      # 回退到 CRI 日志格式
      format /^(?<time>.+) (?<stream>stdout|stderr) [^ ]* (?<log>.*)$/
      time_format %Y-%m-%dT%H:%M:%S.%N%:z
    </pattern>
  </parse>
</source>
```

**关键技术点**：
- `pos_file`：持久化读取位置，确保 Fluentd 重启后从断点续读
- `multi_format`：先尝试 JSON，失败则回退到 CRI 格式
- `tag kubernetes.*`：为后续路由提供标签前缀

#### 3.2.2 Kubernetes 元数据丰富

```yaml
# 代码位置: logging/fluentd-config.yml:44-54
<filter kubernetes.**>
  @type kubernetes_metadata
  @id filter_kube_metadata
  kubernetes_url "#{ENV['FLUENT_FILTER_KUBERNETES_URL'] || ...}"
  verify_ssl "#{ENV['KUBERNETES_VERIFY_SSL'] || true}"
  # 控制元数据收集粒度
  skip_labels "false"
  skip_container_metadata "false"
  skip_master_url "false"
  skip_namespace_metadata "false"
</filter>
```

**输出字段示例**：
```json
{
  "kubernetes": {
    "pod_name": "wifi-densepose-abc123",
    "namespace_name": "production",
    "container_name": "api",
    "labels": {
      "app": "wifi-densepose",
      "tier": "backend"
    }
  }
}
```

#### 3.2.3 WiFi-DensePose 应用特定处理

```yaml
# 代码位置: logging/fluentd-config.yml:87-124
# 1. 添加应用标签
<filter kubernetes.**wifi-densepose**>
  @type record_transformer
  <record>
    application "wifi-densepose"
    environment "#{ENV['ENVIRONMENT'] || 'production'}"
    cluster "#{ENV['CLUSTER_NAME'] || 'wifi-densepose'}"
    region "#{ENV['AWS_REGION'] || 'us-west-2'}"
  </record>
</filter>

# 2. 解析应用日志格式
<filter kubernetes.**wifi-densepose**>
  @type parser
  key_name log
  <parse>
    @type multi_format
    <pattern>
      format json
      time_key timestamp
      time_format %Y-%m-%dT%H:%M:%S.%L%z
    </pattern>
    <pattern>
      # 自定义格式: 2024-01-15T10:30:00.000Z [INFO] module: message
      format regexp
      expression /^(?<timestamp>\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}\.\d{3}Z) \[(?<level>\w+)\] (?<logger>\S+): (?<message>.*)$/
    </pattern>
  </parse>
</filter>
```

**支持的日志格式**：
1. **JSON 格式**：`{"timestamp": "2024-01-15T10:30:00.000Z", "level": "INFO", "message": "..."}`
2. **结构化文本**：`2024-01-15T10:30:00.000Z [INFO] module: message`
3. **原始文本**：作为 fallback 保留原样

### 3.3 日志路由与输出

#### 3.3.1 级别路由逻辑

```yaml
# 代码位置: logging/fluentd-config.yml:154-175
<match kubernetes.**wifi-densepose**>
  @type copy
  <store>
    @type rewrite_tag_filter
    <rule>
      key level
      pattern ^(error|fatal|panic)$
      tag wifi_densepose.errors      # 错误日志 → 单独标签
    </rule>
    <rule>
      key level
      pattern ^(warn|warning)$
      tag wifi_densepose.warnings    # 警告日志 → 单独标签
    </rule>
    <rule>
      key level
      pattern .*
      tag wifi_densepose.info        # 其他日志 → info 标签
    </rule>
  </store>
</match>
```

#### 3.3.2 Elasticsearch 输出配置

```yaml
# 代码位置: logging/fluentd-config.yml:265-293
<match wifi_densepose.errors>
  @type elasticsearch
  @id out_es_wifi_densepose_errors
  host "#{ENV['FLUENT_ELASTICSEARCH_HOST'] || 'elasticsearch.logging.svc.cluster.local'}"
  port "#{ENV['FLUENT_ELASTICSEARCH_PORT'] || '9200'}"
  scheme "#{ENV['FLUENT_ELASTICSEARCH_SCHEME'] || 'http'}"
  ssl_verify "#{ENV['FLUENT_ELASTICSEARCH_SSL_VERIFY'] || 'true'}"
  user "#{ENV['FLUENT_ELASTICSEARCH_USER'] || use_default}"
  password "#{ENV['FLUENT_ELASTICSEARCH_PASSWORD'] || use_default}"
  index_name wifi-densepose-errors
  logstash_format true
  logstash_prefix wifi-densepose-errors
  logstash_dateformat %Y.%m.%d
  
  # 缓冲配置
  <buffer>
    @type file
    path /var/log/fluentd-buffers/wifi-densepose-errors.buffer
    flush_mode interval
    retry_type exponential_backoff
    flush_thread_count 2
    flush_interval 5s        # 错误日志更频繁刷新
    retry_forever
    retry_max_interval 30
    chunk_limit_size 2M
    queue_limit_length 8
    overflow_action block    # 队列满时阻塞而非丢弃
  </buffer>
</match>
```

**不同级别的刷新策略**：

| 日志级别 | 刷新间隔 | 用途 |
|---------|---------|------|
| errors | 5s | 快速发现故障 |
| warnings | 10s | 平衡实时性与性能 |
| info | 30s | 批量处理减少开销 |
| kubernetes | 60s | 系统日志低频刷新 |

#### 3.3.3 S3 备份配置

```yaml
# 代码位置: logging/fluentd-config.yml:420-449
<match **>
  @type copy
  <store>
    @type s3
    @id out_s3_backup
    aws_key_id "#{ENV['AWS_ACCESS_KEY_ID']}"
    aws_sec_key "#{ENV['AWS_SECRET_ACCESS_KEY']}"
    s3_bucket "#{ENV['S3_BUCKET_NAME'] || 'wifi-densepose-logs'}"
    s3_region "#{ENV['AWS_REGION'] || 'us-west-2'}"
    path logs/
    s3_object_key_format %{path}%{time_slice}_%{index}.%{file_extension}
    time_slice_format %Y/%m/%d/%H    # 按小时分片
    time_slice_wait 10m              # 等待 10 分钟确保数据完整
    utc
    <buffer time>
      @type file
      path /var/log/fluentd-buffers/s3
      timekey 3600                   # 1 小时时间窗口
      timekey_wait 10m
      chunk_limit_size 256m          # 大 chunk 减少 S3 请求
    </buffer>
    <format>
      @type json
    </format>
  </store>
</match>
```

### 3.4 DaemonSet 部署配置

```yaml
# 代码位置: logging/fluentd-config.yml:452-551
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
  namespace: kube-system
spec:
  template:
    spec:
      serviceAccountName: fluentd
      tolerations:
        - key: node-role.kubernetes.io/master      # 容忍 master 污点
          effect: NoSchedule
        - key: node-role.kubernetes.io/control-plane
          effect: NoSchedule
      containers:
        - name: fluentd
          image: fluent/fluentd-kubernetes-daemonset:v1.16-debian-elasticsearch7-1
          resources:
            limits:
              memory: 512Mi
              cpu: 200m
            requests:
              memory: 256Mi
              cpu: 100m
          volumeMounts:
            - name: varlog
              mountPath: /var/log
            - name: varlibdockercontainers
              mountPath: /var/lib/docker/containers
              readOnly: true
            - name: fluentd-config
              mountPath: /fluentd/etc
            - name: fluentd-buffer
              mountPath: /var/log/fluentd-buffers
          ports:
            - containerPort: 24231    # Prometheus 指标端口
              name: prometheus
          livenessProbe:
            httpGet:
              path: /metrics
              port: 24231
            initialDelaySeconds: 30
            periodSeconds: 30
```

**关键部署特性**：
- **DaemonSet**：每个节点运行一个 Pod，确保全集群日志收集
- **Tolerations**：允许在 master/control-plane 节点运行
- **资源限制**：512Mi 内存、200m CPU 上限
- **健康检查**：通过 `/metrics` 端点检查存活状态

### 3.5 RBAC 配置

```yaml
# 代码位置: logging/fluentd-config.yml:563-594
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: fluentd
rules:
  - apiGroups:
      - ""
    resources:
      - pods
      - namespaces
    verbs:
      - get
      - list
      - watch
```

**权限说明**：Fluentd 需要读取 Pod 和 Namespace 信息以丰富日志元数据。

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
logging/
└── fluentd-config.yml          # 完整的 K8s 资源配置（ConfigMap + DaemonSet + RBAC）
```

### 4.2 代码行号索引

| 功能模块 | 起始行 | 结束行 | 描述 |
|---------|-------|-------|------|
| ConfigMap 定义 | 1 | 12 | 元数据和标签 |
| fluent.conf | 13 | 18 | 主配置入口 |
| kubernetes.conf | 20 | 86 | K8s 日志收集 |
| wifi-densepose.conf | 87 | 176 | 应用特定处理 |
| systemd.conf | 177 | 223 | 系统服务日志 |
| prometheus.conf | 224 | 260 | 指标暴露 |
| output.conf | 261 | 450 | 输出配置 |
| DaemonSet 定义 | 451 | 552 | 部署配置 |
| ServiceAccount | 553 | 561 | 服务账户 |
| ClusterRole | 562 | 579 | 集群角色 |
| ClusterRoleBinding | 580 | 594 | 角色绑定 |
| Service | 595 | 617 | 服务暴露 |

### 4.3 与项目其他组件的集成点

| 集成组件 | 集成方式 | 代码位置 |
|---------|---------|---------|
| **deploy.sh** | 部署时应用配置 | `deploy.sh:157` |
| **validate-deployment.sh** | 验证 Fluentd 状态 | `v1/scripts/validate-deployment.sh:309-322` |
| **应用日志** | 通过 `wifi-densepose` 标签匹配 | `logging/fluentd-config.yml:89` |
| **Prometheus** | 抓取 24231 端口指标 | `logging/fluentd-config.yml:470-472` |
| **Elasticsearch** | 日志索引存储 | `logging/fluentd-config.yml:266-417` |
| **S3** | 长期备份存储 | `logging/fluentd-config.yml:423-449` |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖服务 | 用途 | 配置方式 | 默认值 |
|---------|------|---------|-------|
| **Elasticsearch** | 日志索引存储 | 环境变量 | `elasticsearch.logging.svc.cluster.local:9200` |
| **S3** | 长期备份 | 环境变量 | `wifi-densepose-logs` bucket |
| **Kubernetes API** | 元数据查询 | ServiceAccount | 集群内自动配置 |
| **Prometheus** | 指标收集 | 注解/端口 | `24231/metrics` |

### 5.2 环境变量配置

```bash
# Elasticsearch 配置
FLUENT_ELASTICSEARCH_HOST=elasticsearch.logging.svc.cluster.local
FLUENT_ELASTICSEARCH_PORT=9200
FLUENT_ELASTICSEARCH_SCHEME=http
FLUENT_ELASTICSEARCH_SSL_VERIFY=true
FLUENT_ELASTICSEARCH_USER=use_default
FLUENT_ELASTICSEARCH_PASSWORD=use_default

# Kubernetes 配置
FLUENT_FILTER_KUBERNETES_URL=https://kubernetes.default.svc/api
KUBERNETES_VERIFY_SSL=true
KUBERNETES_CA_FILE=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt

# 应用标签配置
ENVIRONMENT=production
CLUSTER_NAME=wifi-densepose
AWS_REGION=us-west-2

# S3 备份配置
AWS_ACCESS_KEY_ID=<aws-key>
AWS_SECRET_ACCESS_KEY=<aws-secret>
S3_BUCKET_NAME=wifi-densepose-logs
```

### 5.3 与 Python 应用日志的关联

```python
# v1/src/logger.py - 应用端日志配置
class StructuredFormatter(logging.Formatter):
    """结构化 JSON 格式，与 Fluentd 解析兼容"""
    def format(self, record):
        log_entry = {
            'timestamp': datetime.utcnow().isoformat(),
            'level': record.levelname,
            'logger': record.name,
            'message': record.getMessage(),
            'module': record.module,
            'function': record.funcName,
            'line': record.lineno,
        }
        return json.dumps(log_entry)
```

**格式匹配**：Python 应用输出的 JSON 日志与 Fluentd 的 `wifi-densepose.conf` 中的 JSON 解析器完全兼容。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 具体风险 | 影响程度 | 缓解措施 |
|---------|---------|---------|---------|
| **单点故障** | Elasticsearch 不可用导致日志堆积 | 高 | 文件缓冲 + S3 备份 |
| **资源耗尽** | 高日志量导致 Fluentd OOM | 中 | 512Mi 内存限制 + 缓冲限制 |
| **数据丢失** | 缓冲目录满导致新日志丢弃 | 中 | `overflow_action block` |
| **权限过大** | ClusterRole 可读取所有 Pod | 低 | 仅需要 get/list/watch |
| **敏感信息** | 日志可能包含密码/密钥 | 高 | 应用层脱敏处理 |

### 6.2 边界条件

| 边界条件 | 限制值 | 说明 |
|---------|-------|------|
| 缓冲 Chunk 大小 | 2M (ES), 256M (S3) | 超过则刷新 |
| 缓冲队列长度 | 8 | 超过则阻塞 |
| 重试间隔 | 最大 30s | 指数退避 |
| 日志保留 | 依赖 ES/S3 策略 | 配置中未定义 |
| 字段长度限制 | ES 默认 32766 bytes | 超长字段可能截断 |

### 6.3 改进建议

#### 6.3.1 高可用性改进

```yaml
# 建议：添加多个 ES 主机配置
host "#{ENV['FLUENT_ELASTICSEARCH_HOSTS'] || 'es1:9200,es2:9200'}"
# 当前仅支持单节点，建议改为集群配置
```

#### 6.3.2 日志采样与过滤

```yaml
# 建议：对高频低价值日志进行采样
<filter kubernetes.**wifi-densepose**>
  @type sampling
  interval 10    # 每 10 条采样 1 条
  key level
  pattern ^debug$
</filter>
```

#### 6.3.3 敏感信息脱敏

```yaml
# 建议：添加敏感信息过滤
<filter kubernetes.**>
  @type record_transformer
  enable_ruby true
  <record>
    log ${record["log"].to_s.gsub(/password[=:]\s*\S+/, 'password=[REDACTED]')}
  </record>
</filter>
```

#### 6.3.4 监控告警增强

```yaml
# 建议：添加 Fluentd 自身健康检查告警
- alert: FluentdBufferHigh
  expr: fluentd_output_status_buffer_queue_length > 5
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "Fluentd buffer queue is high"
```

#### 6.3.5 配置优化建议

| 优先级 | 建议 | 预期收益 |
|-------|------|---------|
| P0 | 添加日志保留策略配置 | 防止存储无限增长 |
| P1 | 支持多行日志合并 | 正确处理异常堆栈 |
| P1 | 添加日志压缩传输 | 减少网络带宽 |
| P2 | 支持日志路由到 Kafka | 增加架构灵活性 |
| P2 | 添加日志处理延迟指标 | 可观测性增强 |

### 6.4 测试建议

```bash
# 1. 验证 Fluentd 配置语法
fluentd --dry-run -c /fluentd/etc/fluent.conf

# 2. 检查 DaemonSet 状态
kubectl get daemonset fluentd -n kube-system

# 3. 查看日志收集状态
kubectl logs -n kube-system -l app=fluentd --tail=100

# 4. 验证 Elasticsearch 索引
curl -X GET "elasticsearch:9200/_cat/indices/wifi-densepose-*"

# 5. 测试日志路由
echo '{"level":"error","message":"test"}' >> /var/log/containers/test.log
```

---

## 7. 总结

`logging/fluentd-config.yml` 是 WiFi-DensePose 项目的核心日志基础设施配置，提供了：

1. **完整的日志流水线**：收集 → 解析 → 丰富 → 路由 → 存储
2. **多级输出策略**：Elasticsearch 用于实时查询，S3 用于长期归档
3. **应用感知处理**：针对 WiFi-DensePose 的专门解析和路由
4. **生产级部署**：DaemonSet + RBAC + 资源限制 + 健康检查

该配置与项目的 Python 日志模块 (`v1/src/logger.py`) 和部署脚本 (`deploy.sh`, `validate-deployment.sh`) 紧密集成，构成了完整的可观测性体系。
