# provision_swarm.sh 研究文档

## 场景与职责

该 Bash 脚本用于 **批量配置 ESP32-S3 Swarm 节点**，实现酒店幸福感感知部署的快速初始化。基于 ADR-065/066 架构，支持多节点（lobby、hallway、restaurant、pool、conference）的自动化配置下发。

**核心职责：**
1. 批量为多个 ESP32 节点写入 WiFi 凭证、节点 ID、区域名称和 Seed Token
2. 调用底层 `provision.py` 脚本生成并烧录 NVS（Non-Volatile Storage）分区
3. 提供统一的配置界面，简化多节点部署流程
4. 支持故障节点的快速重新配置

## 功能点目的

### 1. 环境变量配置

| 环境变量 | 必需 | 说明 |
|----------|------|------|
| `SWARM_WIFI_SSID` | 是 | WiFi 网络名称 |
| `SWARM_WIFI_PASSWORD` | 是 | WiFi 密码 |
| `SWARM_SEED_URL` | 是 | Cognitum Seed 基础 URL |
| `SWARM_SEED_TOKEN` | 是 | Seed API Bearer Token（通过配对获取）|

### 2. 节点定义

```bash
NODES=(
    "COM5  1  lobby"        # 大堂
    "COM6  2  hallway"      # 走廊
    "COM8  3  restaurant"   # 餐厅
    "COM9  4  pool"         # 泳池
    "COM10 5  conference"   # 会议室
)
```

每个节点定义包含：
- **PORT**: 串口设备（Windows: COMx, Linux: /dev/ttyUSBx）
- **NODE_ID**: 节点唯一标识（1-255）
- **ZONE**: 区域名称（用于 Seed 端数据分区）

### 3. 配置流程

```
for each node in NODES:
    1. 调用 provision.py 生成 NVS CSV
    2. 调用 nvs_partition_gen 生成二进制
    3. 调用 esptool 烧录到 ESP32 NVS 分区 (0x9000)
    4. 输出成功/失败状态
```

## 具体技术实现

### 脚本参数与约束

```bash
set -euo pipefail
# -e: 命令失败立即退出
# -u: 未定义变量报错
# -o pipefail: 管道中任一命令失败即退出
```

### NVS 分区布局

| 参数 | 值 | 说明 |
|------|-----|------|
| NVS_PARTITION_OFFSET | 0x9000 | 分区起始地址 |
| NVS_PARTITION_SIZE | 0x6000 (24 KiB) | 分区大小 |

### 生成的 NVS 键值

| 键 | 类型 | 来源 |
|----|------|------|
| `ssid` | string | `$SWARM_WIFI_SSID` |
| `password` | string | `$SWARM_WIFI_PASSWORD` |
| `seed_url` | string | `$SWARM_SEED_URL` |
| `seed_token` | string | `$SWARM_SEED_TOKEN` |
| `node_id` | u8 | 节点定义 |
| `zone_name` | string | 节点定义 |

### provision.py 调用参数

```bash
python "$PROVISION" \
    --port "$port" \
    --ssid "$SSID" \
    --password "$PASSWORD" \
    --node-id "$node_id" \
    --seed-url "$SEED_URL" \
    --seed-token "$SEED_TOKEN" \
    --zone "$zone"
```

## 关键代码路径与文件引用

### 依赖文件

| 文件路径 | 职责 |
|----------|------|
| `firmware/esp32-csi-node/provision.py` | NVS 配置生成和烧录主脚本 |
| `firmware/esp32-csi-node/main/swarm_bridge.c` | 读取 NVS 配置的固件模块 |
| `firmware/esp32-csi-node/main/swarm_bridge.h` | Swarm Bridge 配置结构体定义 |

### provision.py 核心功能

```python
# 生成 NVS CSV
def build_nvs_csv(args):
    # 写入 csi_cfg namespace
    # 支持：ssid, password, target_ip, target_port, node_id
    #       tdm_slot, tdm_total, edge_tier, pres_thresh, fall_thresh
    #       seed_url, seed_token, zone_name, swarm_hb, swarm_ingest

# 生成 NVS 二进制
def generate_nvs_binary(csv_content, size):
    # 尝试多种方法：
    # 1. python -m esp_idf_nvs_partition_gen
    # 2. python -m nvs_partition_gen
    # 3. $IDF_PATH/components/nvs_flash/nvs_partition_generator/nvs_partition_gen.py

# 烧录到 ESP32
def flash_nvs(port, baud, nvs_bin):
    # esptool --chip esp32s3 --port $port write_flash 0x9000 nvs.bin
```

### swarm_bridge 配置结构

```c
typedef struct {
    char     seed_url[64];     // Seed 基础 URL
    char     seed_token[64];   // Bearer Token
    char     zone_name[16];    // 区域名称
    uint16_t heartbeat_sec;    // 心跳间隔（默认 30s）
    uint16_t ingest_sec;       // 向量摄取间隔（默认 5s）
    uint8_t  enabled;          // 启用标志
} swarm_config_t;
```

## 依赖与外部交互

### 外部工具依赖

| 工具 | 用途 | 安装方式 |
|------|------|----------|
| `esptool` | ESP32 烧录 | `pip install esptool` |
| `nvs_partition_gen` | NVS 二进制生成 | ESP-IDF 或 `pip install esp-idf-nvs-partition-gen` |
| `python3` | 脚本执行 | 系统包管理器 |

### ESP-IDF 依赖

```bash
# 可选：使用 ESP-IDF 内置工具
export IDF_PATH=/path/to/esp-idf
$IDF_PATH/components/nvs_flash/nvs_partition_generator/nvs_partition_gen.py
```

### Seed 配对流程

```bash
# 获取 Token（Seed 通过 USB 连接时）
curl -X POST http://169.254.42.1/api/v1/pair
# 响应：{ "token": "<bearer_token>" }
```

### 网络拓扑

```
[ESP32 Node 1] --WiFi--+--[AP]--[Cognitum Seed]
[ESP32 Node 2] --WiFi--|
[ESP32 Node 3] --WiFi--|
       ...             |
[ESP32 Node N] --WiFi--+
```

## 风险、边界与改进建议

### 风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 串口权限不足 | 烧录失败 | Linux: `sudo usermod -aG dialout $USER` |
| Seed Token 过期 | 节点无法注册 | Token 持久化存储，定期轮换 |
| WiFi 凭证错误 | 节点离线 | 配置前验证 WiFi 连通性 |
| 节点 ID 冲突 | 数据混淆 | 严格按脚本分配唯一 ID |
| NVS 损坏 | 配置丢失 | 保留配置备份，支持快速重烧 |

### 边界条件

1. **最大节点数**: 255（受 node_id u8 限制）
2. **区域名称长度**: 16 字符（含终止符）
3. **URL 长度**: 64 字符
4. **Token 长度**: 64 字符
5. **串口波特率**: 460800（provision.py 默认）

### 改进建议

1. **配置文件化**: 支持 YAML/JSON 配置文件替代硬编码 NODES 数组
   ```yaml
   nodes:
     - port: COM5
       node_id: 1
       zone: lobby
     - port: COM6
       node_id: 2
       zone: hallway
   ```

2. **并行烧录**: 多节点并行配置减少部署时间
   ```bash
   # 使用 GNU parallel 或 xargs -P
   printf "%s\n" "${NODES[@]}" | xargs -P 4 -I {} bash -c 'provision_node "$@"' _ {}
   ```

3. **配置验证**: 烧录后自动验证节点在线状态
   ```bash
   # 添加验证步骤
   curl -s "http://$SEED_URL/api/v1/peers" | jq ".[] | select(.node_id == $node_id)"
   ```

4. **日志记录**: 记录每次配置的详细日志
   ```bash
   exec 1> >(tee -a provision_$(date +%Y%m%d_%H%M%S).log)
   exec 2>&1
   ```

5. **交互式配置**: 支持交互式输入环境变量
   ```bash
   read -p "WiFi SSID: " SSID
   read -s -p "WiFi Password: " PASSWORD
   ```

6. **回滚机制**: 保存旧配置支持快速回滚
   ```bash
   # 烧录前读取现有 NVS 并备份
   esptool read_flash 0x9000 0x6000 nvs_backup_$(date +%s).bin
   ```
