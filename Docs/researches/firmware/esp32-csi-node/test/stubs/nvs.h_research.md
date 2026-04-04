# nvs.h 研究文档

## 文件信息
- **路径**: `firmware/esp32-csi-node/test/stubs/nvs.h`
- **大小**: 114 bytes
- **类型**: ESP-IDF 非易失性存储头文件 Stub

---

## 场景与职责

### 使用场景
此文件是 ESP32 CSI 固件测试框架的一部分，用于在主机（Linux/macOS）环境下进行模糊测试时提供 ESP-IDF NVS（Non-Volatile Storage）API 的兼容层。NVS 用于存储设备配置（WiFi 凭证、目标 IP 等），此 stub 允许固件代码在主机上编译而不需要实际的 Flash 存储。

### 核心职责
1. **头文件重定向**: 作为 `nvs.h` 的替代实现，将所有内容重定向到统一的 stubs 头文件 `esp_stubs.h`
2. **防止重复包含**: 使用宏保护 (`NVS_H_STUB`) 避免重复包含
3. **编译兼容性**: 确保引用 ESP-IDF NVS API 的代码能够在主机编译环境中正常编译

---

## 功能点目的

### 1. 宏保护机制
```c
#ifndef NVS_H_STUB
#define NVS_H_STUB
```
- 防止同一编译单元中重复包含此头文件
- 使用 `NVS_H_STUB` 作为唯一标识符，避免与真实 ESP-IDF 的 `NVS_H` 冲突

### 2. 统一 Stubs 包含
```c
#include "esp_stubs.h"
```
- 所有实际的 NVS 类型和函数都在 `esp_stubs.h` 中集中实现

---

## 具体技术实现

### 关键类型和函数（在 esp_stubs.h 中定义）

#### NVS 句柄类型
```c
/* ---- NVS stubs ---- */
typedef uint32_t nvs_handle_t;
#define NVS_READONLY 0
```

#### NVS API 函数
```c
static inline esp_err_t nvs_open(const char *ns, int mode, nvs_handle_t *h) { 
    (void)ns; 
    (void)mode; 
    (void)h; 
    return ESP_FAIL; 
}

static inline void nvs_close(nvs_handle_t h) { 
    (void)h; 
}

static inline esp_err_t nvs_get_str(nvs_handle_t h, const char *k, 
                                     char *v, size_t *l) { 
    (void)h; 
    (void)k; 
    (void)v; 
    (void)l; 
    return ESP_FAIL; 
}

static inline esp_err_t nvs_get_u8(nvs_handle_t h, const char *k, 
                                    uint8_t *v) { 
    (void)h; 
    (void)k; 
    (void)v; 
    return ESP_FAIL; 
}

static inline esp_err_t nvs_get_u16(nvs_handle_t h, const char *k, 
                                     uint16_t *v) { 
    (void)h; 
    (void)k; 
    (void)v; 
    return ESP_FAIL; 
}

static inline esp_err_t nvs_get_u32(nvs_handle_t h, const char *k, 
                                     uint32_t *v) { 
    (void)h; 
    (void)k; 
    (void)v; 
    return ESP_FAIL; 
}

static inline esp_err_t nvs_get_blob(nvs_handle_t h, const char *k, 
                                      void *v, size_t *l) { 
    (void)h; 
    (void)k; 
    (void)v; 
    (void)l; 
    return ESP_FAIL; 
}
```

### 函数说明

| 函数 | ESP-IDF 功能 | Stub 行为 |
|-----|-------------|----------|
| `nvs_open()` | 打开 NVS 命名空间 | 返回 ESP_FAIL |
| `nvs_close()` | 关闭 NVS 句柄 | 空操作 |
| `nvs_get_str()` | 读取字符串值 | 返回 ESP_FAIL |
| `nvs_get_u8()` | 读取 uint8 值 | 返回 ESP_FAIL |
| `nvs_get_u16()` | 读取 uint16 值 | 返回 ESP_FAIL |
| `nvs_get_u32()` | 读取 uint32 值 | 返回 ESP_FAIL |
| `nvs_get_blob()` | 读取二进制数据 | 返回 ESP_FAIL |

### 包含关系图
```
nvs.h (stub)
    └── esp_stubs.h (统一实现)
        ├── nvs_handle_t 类型
        ├── NVS_READONLY 宏
        └── nvs_* 内联函数
```

---

## 关键代码路径与文件引用

### 被以下文件引用
| 文件路径 | 引用方式 | 用途 |
|---------|---------|------|
| `firmware/esp32-csi-node/test/fuzz_nvs_config.c` | 间接通过 `esp_stubs.h` | NVS 配置验证测试 |
| `firmware/esp32-csi-node/main/nvs_config.c` | 通过 stub 重定向 | 配置加载实现 |
| `firmware/esp32-csi-node/main/nvs_config.h` | 通过 stub 重定向 | 配置结构定义 |

### 固件中的实际使用
在真实固件 `nvs_config.c` 中，NVS API 的典型使用：
```c
nvs_config_t g_nvs_config;

void nvs_config_load(nvs_config_t *cfg) {
    nvs_handle_t handle;
    esp_err_t err = nvs_open("storage", NVS_READONLY, &handle);
    
    if (err == ESP_OK) {
        // 从 NVS 读取配置
        nvs_get_str(handle, "wifi_ssid", cfg->wifi_ssid, &len);
        nvs_get_u16(handle, "target_port", &cfg->target_port);
        // ... 更多配置项
        nvs_close(handle);
    } else {
        // 使用 Kconfig 默认值
        strcpy(cfg->wifi_ssid, CONFIG_CSI_WIFI_SSID);
        cfg->target_port = CONFIG_CSI_TARGET_PORT;
        // ...
    }
}
```

### 配置加载流程
```
nvs_config_load()
    ├── nvs_open("storage", NVS_READONLY, &handle)
    │   └── Stub: 返回 ESP_FAIL
    ├── 由于失败，使用默认值
    │   ├── cfg->wifi_ssid = CONFIG_CSI_WIFI_SSID
    │   ├── cfg->target_port = CONFIG_CSI_TARGET_PORT
    │   └── ...
    └── 返回
```

---

## 依赖与外部交互

### 直接依赖
| 依赖项 | 路径 | 说明 |
|-------|------|------|
| esp_stubs.h | `firmware/esp32-csi-node/test/stubs/esp_stubs.h` | 统一 stubs 实现 |

### 被依赖方
- `fuzz_nvs_config.c`: 测试配置验证逻辑
- `nvs_config.c`: 固件配置加载实现

---

## 风险、边界与改进建议

### 当前风险

#### 1. 始终返回失败
```c
static inline esp_err_t nvs_open(...) { return ESP_FAIL; }
```
- 无法测试 NVS 成功路径的代码
- 所有配置都使用默认值，无法测试自定义配置加载

#### 2. 无写入功能
- stub 中未实现 `nvs_set_*` 函数
- 无法测试配置保存功能

#### 3. 无擦除功能
- 未实现 `nvs_erase_key`, `nvs_erase_all`
- 无法测试配置重置功能

### 边界条件

| 边界条件 | 当前行为 | 说明 |
|---------|---------|------|
| NULL 句柄指针 | 返回 ESP_FAIL | 未检查空指针 |
| NULL 键名 | 返回 ESP_FAIL | 未检查空键名 |
| 空命名空间 | 返回 ESP_FAIL | 未验证命名空间 |

### 改进建议

#### 1. 模拟内存中的 NVS
```c
#ifdef STUB_NVS_MEMORY
#define STUB_NVS_MAX_KEYS 32
#define STUB_NVS_MAX_VALUE_LEN 256

typedef struct {
    char key[32];
    uint8_t value[STUB_NVS_MAX_VALUE_LEN];
    size_t len;
    uint8_t type;  // 0=string, 1=u8, 2=u16, 3=u32, 4=blob
} stub_nvs_entry_t;

static stub_nvs_entry_t s_nvs_storage[STUB_NVS_MAX_KEYS];
static bool s_nvs_initialized = false;

static inline esp_err_t nvs_open(const char *ns, int mode, nvs_handle_t *h) {
    (void)ns; (void)mode;
    if (!s_nvs_initialized) {
        memset(s_nvs_storage, 0, sizeof(s_nvs_storage));
        s_nvs_initialized = true;
    }
    *h = 1;  // 伪句柄
    return ESP_OK;
}

static inline esp_err_t nvs_get_str(nvs_handle_t h, const char *k, 
                                     char *v, size_t *l) {
    for (int i = 0; i < STUB_NVS_MAX_KEYS; i++) {
        if (strcmp(s_nvs_storage[i].key, k) == 0) {
            size_t copy_len = (s_nvs_storage[i].len < *l) ? 
                              s_nvs_storage[i].len : *l;
            memcpy(v, s_nvs_storage[i].value, copy_len);
            *l = copy_len;
            return ESP_OK;
        }
    }
    return ESP_ERR_NOT_FOUND;
}
#endif
```

#### 2. 预填充测试配置
```c
#ifdef STUB_NVS_TEST_CONFIG
static inline esp_err_t nvs_open(...) {
    // 预填充测试值
    if (!s_nvs_initialized) {
        strcpy(s_nvs_storage[0].key, "wifi_ssid");
        strcpy((char*)s_nvs_storage[0].value, "test_network");
        s_nvs_storage[0].len = strlen("test_network") + 1;
        
        strcpy(s_nvs_storage[1].key, "target_port");
        *(uint16_t*)s_nvs_storage[1].value = 8080;
        s_nvs_storage[1].len = 2;
        
        s_nvs_initialized = true;
    }
    *h = 1;
    return ESP_OK;
}
#endif
```

#### 3. 添加写入支持
```c
static inline esp_err_t nvs_set_str(nvs_handle_t h, const char *k, 
                                     const char *v) {
    (void)h;
    // 查找或创建条目
    for (int i = 0; i < STUB_NVS_MAX_KEYS; i++) {
        if (s_nvs_storage[i].key[0] == 0 || 
            strcmp(s_nvs_storage[i].key, k) == 0) {
            strncpy(s_nvs_storage[i].key, k, 31);
            s_nvs_storage[i].key[31] = 0;
            size_t len = strlen(v) + 1;
            if (len > STUB_NVS_MAX_VALUE_LEN) len = STUB_NVS_MAX_VALUE_LEN;
            memcpy(s_nvs_storage[i].value, v, len);
            s_nvs_storage[i].len = len;
            s_nvs_storage[i].type = 0;
            return ESP_OK;
        }
    }
    return ESP_ERR_NO_MEM;
}
```

---

## 总结

`nvs.h` stub 是一个简单的重定向头文件，将所有 NVS API 委托给 `esp_stubs.h` 中的实现。当前实现始终返回失败，导致固件在 fuzz 测试中只能使用默认配置。

主要限制：
- 无法测试 NVS 成功路径
- 无法测试配置保存/修改
- 无法测试自定义配置值

适用场景：
- 测试配置验证逻辑（`fuzz_nvs_config.c`）
- 测试使用默认配置的代码路径

不适用场景：
- 测试配置加载成功路径
- 测试配置持久化
- 测试配置修改后的行为

对于需要测试配置加载的用例，建议添加可选的内存中 NVS 模拟功能。
