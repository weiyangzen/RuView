# matStore.test.ts 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`matStore.test.ts` 是 RuView 项目移动端 UI 的 Zustand 状态管理库 `matStore` 的单元测试文件。该 store 负责管理 **MAT (Mass Casualty Triage/大规模伤亡分类)** 模块的核心业务状态。

### 1.2 业务场景
MAT 模块面向灾害救援场景，支持以下功能：
- **灾害事件管理**: 记录地震、塌方、洪水等灾害事件
- **扫描区域管理**: 定义和管理搜救扫描区域（矩形/圆形）
- **幸存者追踪**: 记录被困人员的位置、生命体征、分类状态
- **告警系统**: 实时告警通知（如生命体征恶化）

### 1.3 测试职责
本测试文件验证 `matStore` 的所有状态操作逻辑，确保：
- 初始状态正确性
- CRUD 操作符合预期
- 状态更新不可变性
- 选择器逻辑正确

---

## 2. 功能点目的

### 2.1 测试覆盖的功能点

| 功能模块 | 测试用例 | 目的 |
|---------|---------|------|
| **初始状态** | 5 个测试 | 验证 store 创建时的默认值 |
| **upsertEvent** | 3 个测试 | 验证灾害事件的增改逻辑（按 event_id 去重） |
| **addZone** | 3 个测试 | 验证扫描区域的增改逻辑（按 id 去重） |
| **upsertSurvivor** | 2 个测试 | 验证幸存者数据的增改逻辑（按 id 去重） |
| **addAlert** | 3 个测试 | 验证告警的增改逻辑（按 id 去重） |
| **setSelectedEvent** | 2 个测试 | 验证当前选中事件的设置/清除 |

### 2.2 测试辅助函数

测试文件提供 4 个工厂函数用于生成测试数据：

```typescript
makeEvent(overrides?: Partial<DisasterEvent>)   // 生成灾害事件
makeZone(overrides?: Partial<ScanZone>)         // 生成扫描区域
makeSurvivor(overrides?: Partial<Survivor>)     // 生成幸存者数据
makeAlert(overrides?: Partial<Alert>)           // 生成告警数据
```

这些工厂函数提供合理的默认值，允许通过 `overrides` 参数覆盖特定字段。

---

## 3. 具体技术实现

### 3.1 测试框架与配置

**测试框架**: Jest + jest-expo (Expo 预设)

**关键配置** (`ui/mobile/jest.config.js`):
```javascript
module.exports = {
  preset: 'jest-expo',
  setupFiles: ['<rootDir>/jest.setup.pre.js'],
  setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'],
  // ...
};
```

**Mock 配置** (`ui/mobile/jest.setup.ts`):
- `@react-native-async-storage/async-storage`: 使用官方 mock
- `react-native-wifi-reborn`: 模拟 WiFi 扫描
- `react-native-reanimated`: 使用官方 mock
- `react-native-webview`: 模拟 WebView 组件

### 3.2 测试生命周期

```typescript
beforeEach(() => {
  useMatStore.setState({
    events: [],
    zones: [],
    survivors: [],
    alerts: [],
    selectedEventId: null,
  });
});
```

每个测试前重置 store 状态，确保测试隔离性。

### 3.3 核心测试模式

#### 3.3.1 初始状态验证
```typescript
it('has empty events array', () => {
  expect(useMatStore.getState().events).toEqual([]);
});
```

#### 3.3.2 Upsert 逻辑验证
测试同时覆盖 "新增" 和 "更新" 两种场景：
```typescript
it('updates an existing event by event_id', () => {
  const event = makeEvent();
  useMatStore.getState().upsertEvent(event);
  
  const updated = makeEvent({ description: 'Updated description' });
  useMatStore.getState().upsertEvent(updated);
  
  const events = useMatStore.getState().events;
  expect(events).toHaveLength(1);  // 验证去重
  expect(events[0].description).toBe('Updated description');  // 验证更新
});
```

#### 3.3.3 选择器验证
```typescript
it('sets the selected event id', () => {
  useMatStore.getState().setSelectedEvent('evt-1');
  expect(useMatStore.getState().selectedEventId).toBe('evt-1');
});
```

### 3.4 数据结构定义

**DisasterEvent** (灾害事件):
```typescript
interface DisasterEvent {
  event_id: string;           // 唯一标识
  disaster_type: DisasterType; // 枚举: BuildingCollapse, Earthquake, etc.
  latitude: number;           // 纬度
  longitude: number;          // 经度
  description: string;        // 描述
}
```

**ScanZone** (扫描区域) - 联合类型:
```typescript
type ScanZone = RectangleZone | CircleZone;

interface RectangleZone {
  id: string;
  name: string;
  zone_type: 'rectangle';
  status: ZoneStatus;         // Active, Paused, Complete, Inaccessible
  scan_count: number;
  detection_count: number;
  bounds_json: string;        // 几何边界 JSON
}
```

**Survivor** (幸存者):
```typescript
interface Survivor {
  id: string;
  zone_id: string;            // 所属区域
  x, y: number;               // 2D 位置
  depth: number;              // 深度（地下/坍塌深度）
  triage_status: TriageStatus; // Immediate, Delayed, Minor, Deceased
  triage_color: string;       // 分类颜色标识
  confidence: number;         // 检测置信度
  breathing_rate: number;
  heart_rate: number;
  is_deteriorating: boolean;  // 生命体征是否恶化
}
```

**Alert** (告警):
```typescript
interface Alert {
  id: string;
  survivor_id: string;        // 关联幸存者
  priority: AlertPriority;    // Critical, High, Medium, Low
  title, message: string;
  recommended_action: string;
  location_x, location_y: number;
  created_at: string;         // ISO 8601 时间戳
  priority_color: string;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图

```
matStore.test.ts
├── @/stores/matStore (被测模块)
│   ├── zustand (状态管理库)
│   └── @/types/mat (类型定义)
├── @/types/mat (测试用类型)
│   ├── DisasterType enum
│   ├── TriageStatus enum
│   ├── ZoneStatus enum
│   └── AlertPriority enum
```

### 4.2 关键文件路径

| 文件 | 路径 | 职责 |
|-----|------|------|
| 测试文件 | `ui/mobile/src/__tests__/stores/matStore.test.ts` | 本文件 |
| Store 实现 | `ui/mobile/src/stores/matStore.ts` | Zustand store 实现 |
| 类型定义 | `ui/mobile/src/types/mat.ts` | MAT 模块所有类型 |
| Jest 配置 | `ui/mobile/jest.config.js` | 测试框架配置 |
| Jest Setup | `ui/mobile/jest.setup.ts` | Mock 配置 |

### 4.3 Store 实现细节

**matStore.ts 核心逻辑**:
```typescript
export const useMatStore = create<MatState>((set) => ({
  events: [], zones: [], survivors: [], alerts: [], selectedEventId: null,
  
  upsertEvent: (event) => {
    set((state) => {
      const index = state.events.findIndex((item) => item.event_id === event.event_id);
      if (index === -1) {
        return { events: [...state.events, event] };  // 新增
      }
      const events = [...state.events];
      events[index] = event;  // 更新
      return { events };
    });
  },
  // ... 其他 actions
}));
```

**实现特点**:
- 使用不可变更新模式 (`[...state.events]`)
- 所有 upsert 操作基于唯一 ID 去重
- 简单的数组存储，无复杂索引

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

| 依赖 | 版本 | 用途 |
|-----|------|------|
| zustand | ^5.0.11 | 状态管理核心库 |
| @react-native-async-storage/async-storage | 2.2.0 | 持久化存储 (settingsStore 使用) |

### 5.2 开发依赖

| 依赖 | 版本 | 用途 |
|-----|------|------|
| jest | ^30.2.0 | 测试框架 |
| jest-expo | ^55.0.9 | Expo 集成 |
| @testing-library/react-native | ^13.3.3 | React Native 测试工具 |

### 5.3 无外部服务依赖

`matStore` 是纯客户端状态管理，不直接依赖：
- 网络服务
- 原生模块
- 持久化存储（当前实现无持久化）

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 性能风险
- **问题**: 使用简单数组存储，数据量大时 `findIndex` 操作 O(n)
- **场景**: 长时间救援任务可能产生大量 survivor/alert 记录
- **建议**: 考虑使用 Map 或自定义索引结构

#### 6.1.2 数据一致性风险
- **问题**: `addAlert` 与其他 upsert 实现略有不同（使用 `some` + `map`）
- **代码**:
  ```typescript
  addAlert: (alert) => {
    set((state) => {
      if (state.alerts.some((item) => item.id === alert.id)) {
        return { alerts: state.alerts.map((item) => (item.id === alert.id ? alert : item)) };
      }
      return { alerts: [...state.alerts, alert] };
    });
  },
  ```
- **建议**: 统一使用 `findIndex` 模式保持一致性

#### 6.1.3 无持久化
- **问题**: 应用重启后所有 MAT 数据丢失
- **建议**: 考虑对关键数据添加 AsyncStorage 持久化

### 6.2 测试覆盖缺口

| 缺口 | 风险等级 | 说明 |
|-----|---------|------|
| 无并发测试 | 中 | 未验证多组件同时更新状态 |
| 无性能测试 | 低 | 未测试大数据量场景 |
| 无边界测试 | 中 | 未测试 null/undefined 输入 |
| 无订阅测试 | 低 | 未测试状态订阅回调 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **统一 upsert 实现**: 将 `addAlert` 改为与其他方法一致的 `findIndex` 模式
2. **添加边界测试**: 测试 null/undefined/空字符串输入的处理
3. **添加删除操作**: 当前只有 upsert，无 delete 功能

#### 6.3.2 中期改进
1. **性能优化**: 大数据量时使用 Map 结构
   ```typescript
   events: Map<string, DisasterEvent>
   ```
2. **持久化支持**: 使用 zustand persist 中间件
3. **状态派生**: 添加 computed values（如 survivorsByZone）

#### 6.3.3 长期改进
1. **服务端同步**: 与后端 API 集成，支持离线/在线同步
2. **状态分片**: 按 event 分片存储，减少不必要渲染
3. **时间旅行**: 集成 Redux DevTools 支持状态回溯

### 6.4 测试代码改进建议

```typescript
// 建议添加的测试用例

// 1. 边界测试
describe('edge cases', () => {
  it('handles empty event_id gracefully', () => {
    // 应定义预期行为
  });
  
  it('handles duplicate zone with different types', () => {
    // 测试 RectangleZone vs CircleZone 同 ID 场景
  });
});

// 2. 性能测试
describe('performance', () => {
  it('handles 1000 survivors efficiently', () => {
    // 验证大数据量下操作性能
  });
});

// 3. 订阅测试
describe('subscriptions', () => {
  it('notifies subscribers on state change', () => {
    // 验证 Zustand 订阅机制
  });
});
```

---

## 7. 总结

`matStore.test.ts` 为 MAT 模块提供了基础但完整的单元测试覆盖，验证了核心 CRUD 操作的正确性。测试代码结构清晰，使用工厂函数提高可维护性。

**主要优点**:
- 测试覆盖所有公共 API
- 使用 beforeEach 确保测试隔离
- 工厂函数简化测试数据创建

**主要不足**:
- 缺乏边界和异常场景测试
- 缺乏性能相关测试
- 未测试状态订阅机制

**建议优先级**: P1 - 统一 upsert 实现 | P2 - 添加边界测试 | P3 - 性能优化
