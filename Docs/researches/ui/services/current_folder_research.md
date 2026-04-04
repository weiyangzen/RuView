# UI Services Layer Research Document

## Executive Summary

This document provides a comprehensive analysis of the `ui/services` directory within the WiFi-DensePose project. The services layer implements the client-side API communication infrastructure, managing HTTP REST calls, WebSocket connections, data processing, and real-time streaming for both desktop web UI and mobile React Native applications.

**Research Scope**: `ui/services/` and related dependencies (`ui/config/`, `ui/utils/`, `ui/mobile/src/services/`)

---

## 1. 场景与职责 (Scenarios & Responsibilities)

### 1.1 Core Scenarios

The services layer operates in three primary scenarios:

1. **Real-time Pose Estimation Streaming**: WebSocket-based live pose data streaming from the DensePose backend to visualization components
2. **WiFi Sensing Data Acquisition**: CSI (Channel State Information) data collection from ESP32 hardware via WebSocket
3. **Model Training & Management**: Training lifecycle management, CSI recording, and LoRA profile operations

### 1.2 Service Responsibilities

| Service | Primary Responsibility | Runtime Context |
|---------|----------------------|-----------------|
| `api.service.js` | HTTP REST API communication with interceptors, auth token management | Web UI |
| `websocket.service.js` | Centralized WebSocket connection management with reconnection logic | Web UI |
| `websocket-client.js` | Standalone WebSocket client for Three.js visualization | Web UI |
| `pose.service.js` | Pose stream lifecycle, message validation, performance metrics | Web UI |
| `sensing.service.js` | WiFi sensing WebSocket connection, simulation fallback, data source detection | Web UI |
| `data-processor.js` | Transform API data into Three.js geometry, demo pose generation | Web UI |
| `health.service.js` | System health monitoring, periodic health checks | Web UI |
| `model.service.js` | Model loading, LoRA profile management | Web UI |
| `stream.service.js` | Streaming control (start/stop/broadcast) | Web UI |
| `training.service.js` | Training lifecycle, progress streaming, CSI recordings | Web UI |
| `api.service.ts` (mobile) | TypeScript Axios-based API client with retry logic | Mobile |
| `ws.service.ts` (mobile) | React Native WebSocket with simulation fallback | Mobile |
| `rssi.service.ts` (mobile) | Platform-specific WiFi RSSI scanning (Android/iOS/Web) | Mobile |
| `simulation.service.ts` | Deterministic sensing data generation for offline testing | Mobile |

---

## 2. 功能点目的 (Feature Purposes)

### 2.1 Web UI Services (`ui/services/`)

#### 2.1.1 API Service (`api.service.js`)
**Purpose**: Provide a unified HTTP client with interceptor support for the WiFi-DensePose REST API.

**Key Features**:
- Request/response interceptors for cross-cutting concerns (logging, auth, error handling)
- Automatic backend detection (real vs mock server)
- Bearer token authentication
- RESTful HTTP methods (GET, POST, PUT, DELETE)
- Silent error handling for expected connection failures

#### 2.1.2 WebSocket Service (`websocket.service.js`)
**Purpose**: Centralized WebSocket connection manager with enterprise-grade reliability features.

**Key Features**:
- Connection pooling with multiple concurrent WebSockets
- Exponential backoff reconnection (delays: 1s, 2s, 4s, 8s, 16s, 30s)
- Heartbeat mechanism (30-second ping/pong)
- Connection state callbacks
- Connection timeout handling (10 seconds)
- Debug logging toggle

#### 2.1.3 Pose Service (`pose.service.js`)
**Purpose**: High-level pose estimation stream management with data validation and performance tracking.

**Key Features**:
- Dual stream support: pose data + system events
- Message type handling: `pose_data`, `historical_data`, `zone_statistics`, `system_event`, `pong`
- Configurable validation with error tracking (max 10 errors)
- Performance metrics: message count, latency (SMA), error count, dropped frames
- Model inference mode with adjusted confidence thresholds (0.15 vs 0.3)
- Zone-based data format conversion

#### 2.1.4 Sensing Service (`sensing.service.js`)
**Purpose**: WiFi sensing data acquisition with intelligent fallback to simulation.

**Key Features**:
- Data source detection: `live` (ESP32), `server-simulated`, `reconnecting`, `simulated`
- Reconnection strategy: 20 max attempts with delays up to 16s
- Simulation fallback after 5 failed attempts
- RSSI history ring buffer (60 samples)
- Per-node RSSI tracking
- Server source detection via `/api/v1/status`

#### 2.1.5 Data Processor (`data-processor.js`)
**Purpose**: Transform backend data into visualization-ready formats.

**Key Features**:
- COCO 17-keypoint format normalization
- Pre-recorded demo poses (10 poses: standing, walk left/right, arms up, sitting, waving)
- Smooth pose interpolation using smoothstep function
- Confidence heatmap generation for zone occupancy
- Signal data extraction (amplitude, phase, doppler)

#### 2.1.6 Training Service (`training.service.js`)
**Purpose**: End-to-end training lifecycle management.

**Key Features**:
- Training types: standard, pretraining, LoRA
- CSI recording management (start/stop/list/delete)
- Progress streaming via WebSocket (`/ws/train/progress`)
- Event emitter pattern for training state changes

### 2.2 Mobile Services (`ui/mobile/src/services/`)

#### 2.2.1 API Service (`api.service.ts`)
**Purpose**: TypeScript Axios client with automatic retry.

**Key Features**:
- 2 automatic retries on failure
- Base URL configuration
- Axios error normalization
- Generic type support for responses

#### 2.2.2 WebSocket Service (`ws.service.ts`)
**Purpose**: React Native compatible WebSocket with simulation fallback.

**Key Features**:
- Same-port WebSocket derivation (no hardcoded ports)
- Connection status: `disconnected` | `connecting` | `connected` | `simulated`
- Integration with Zustand pose store
- 10 max reconnection attempts

#### 2.2.3 RSSI Service (`rssi.service.ts`)
**Purpose**: Platform-agnostic WiFi scanning with native implementations.

**Key Features**:
- Platform-specific implementations via Metro bundler
- Android: Native module integration
- iOS: CoreLocation WiFi scanning
- Web: Mock implementation for browser testing

---

## 3. 具体技术实现 (Technical Implementation)

### 3.1 Key Data Structures

#### 3.1.1 COCO 17-Keypoint Format
```javascript
// Keypoint indices (COCO standard)
const COCO_KEYPOINTS = [
  0: 'nose',
  1: 'left_eye', 2: 'right_eye',
  3: 'left_ear', 4: 'right_ear',
  5: 'left_shoulder', 6: 'right_shoulder',
  7: 'left_elbow', 8: 'right_elbow',
  9: 'left_wrist', 10: 'right_wrist',
  11: 'left_hip', 12: 'right_hip',
  13: 'left_knee', 14: 'right_knee',
  15: 'left_ankle', 16: 'right_ankle'
];

// Normalized keypoint structure
{
  x: number,        // [0, 1] normalized
  y: number,        // [0, 1] normalized
  confidence: number // [0, 1]
}
```

#### 3.1.2 Sensing Frame Structure
```typescript
interface SensingFrame {
  type: 'sensing_update';
  timestamp: number;
  source: 'esp32' | 'simulated' | 'simulate';
  nodes: SensingNode[];
  features: {
    mean_rssi: number;
    variance: number;
    motion_band_power: number;
    breathing_band_power: number;
    spectral_entropy: number;
    dominant_freq_hz: number;
  };
  classification: {
    motion_level: 'absent' | 'present_still' | 'active';
    presence: boolean;
    confidence: number;
  };
  signal_field: {
    grid_size: [number, number, number];
    values: number[]; // Flattened 3D grid
  };
}
```

#### 3.1.3 WebSocket Message Types
```javascript
// Pose data message
{
  type: 'pose_data',
  timestamp: '2026-01-07T12:00:00Z',
  zone_id: 'zone_1',
  data: {
    pose: {
      persons: [{
        id: 'person_0',
        confidence: 0.85,
        keypoints: [...], // 17 keypoints
        bbox: { x, y, width, height }
      }]
    },
    confidence: 0.9,
    activity: 'standing'
  },
  metadata: {
    frame_id: 'frame_123',
    processing_time_ms: 15,
    mock_data: false,
    source: 'csi'
  }
}
```

### 3.2 Critical Implementation Flows

#### 3.2.1 WebSocket Connection Lifecycle
```
connect() -> createWebSocketWithTimeout() -> setupEventHandlers()
    -> startHeartbeat() -> [connected state]
    
On disconnect/error:
    -> scheduleReconnect() -> exponential backoff -> connect()
    
On max attempts exceeded:
    -> cleanupConnection() -> notify failure
```

#### 3.2.2 Sensing Service State Machine
```
disconnected -> connecting -> connected
                    |
                    v
              reconnecting (up to 20 attempts)
                    |
        +-----------+-----------+
        |                       |
    [success]              [after 5 attempts]
        |                       |
        v                       v
    connected              simulated (fallback)
```

#### 3.2.3 Data Source Detection Flow
```
WebSocket onopen -> _detectServerSource()
    -> fetch('/api/v1/status')
    -> _applyServerSource(rawSource)
    -> Map to UI label:
        'esp32'/'wifi'/'live' -> 'live'
        'simulated'/'simulate' -> 'server-simulated'
        unknown -> 'server-simulated'
```

### 3.3 Protocols & Commands

#### 3.3.1 Heartbeat Protocol
```javascript
// Client -> Server
{ type: 'ping', timestamp: 1704624000000, connectionId: 'ws_xxx' }

// Server -> Client
{ type: 'pong', timestamp: 1704624000000 }
```

#### 3.3.2 Stream Configuration Commands
```javascript
// Update stream config
poseService.updateStreamConfig(connectionId, {
  zone_ids: ['zone_1', 'zone_2'],
  min_confidence: 0.5,
  max_fps: 30
});

// Request status
poseService.requestStreamStatus(connectionId);
// Sends: { type: 'get_status', timestamp: '...' }
```

#### 3.3.3 API Endpoints (REST)
| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/health/health` | GET | No | System health check |
| `/health/ready` | GET | No | Readiness probe |
| `/api/v1/pose/current` | GET | No | Current pose estimation |
| `/api/v1/pose/zones/summary` | GET | No | Zone occupancy summary |
| `/api/v1/pose/calibrate` | POST | Yes | Trigger calibration |
| `/api/v1/stream/start` | POST | Yes | Start streaming |
| `/api/v1/stream/stop` | POST | Yes | Stop streaming |
| `/api/v1/models` | GET | No | List available models |
| `/api/v1/models/load` | POST | Yes | Load model |
| `/api/v1/train/start` | POST | Yes | Start training |
| `/api/v1/recording/start` | POST | Yes | Start CSI recording |

---

## 4. 关键代码路径与文件引用 (Key Code Paths)

### 4.1 Service Initialization Chain

```
ui/services/websocket.service.js (wsService singleton)
    -> ui/config/api.config.js (API_CONFIG, buildWsUrl)
        -> ui/utils/backend-detector.js (backend availability check)

ui/services/pose.service.js (poseService singleton)
    -> ui/services/websocket.service.js
    -> ui/services/api.service.js
    
ui/services/sensing.service.js (sensingService singleton)
    -> Self-contained, uses native WebSocket
    
ui/mobile/src/services/ws.service.ts
    -> ui/mobile/src/stores/poseStore.ts (Zustand)
    -> ui/mobile/src/services/simulation.service.ts
```

### 4.2 Component Usage References

```
ui/components/PoseDetectionCanvas.js
    -> ui/services/pose.service.js
    -> ui/utils/pose-renderer.js

ui/components/SensingTab.js
    -> ui/services/sensing.service.js
    -> ui/components/gaussian-splats.js

ui/components/TrainingPanel.js
    -> ui/services/training.service.js
```

### 4.3 Critical File References

| File | Lines | Purpose |
|------|-------|---------|
| `ui/services/api.service.js` | 150 | HTTP client with interceptors |
| `ui/services/websocket.service.js` | 610 | WebSocket connection manager |
| `ui/services/pose.service.js` | 750 | Pose stream management |
| `ui/services/sensing.service.js` | 394 | WiFi sensing data acquisition |
| `ui/services/data-processor.js` | 380 | Data transformation & demo generation |
| `ui/services/training.service.js` | 211 | Training lifecycle management |
| `ui/config/api.config.js` | 135 | API configuration & URL builders |
| `ui/utils/backend-detector.js` | 102 | Backend availability detection |
| `ui/utils/mock-server.js` | 427 | Mock server for testing |
| `ui/mobile/src/services/api.service.ts` | 92 | Mobile Axios client |
| `ui/mobile/src/services/ws.service.ts` | 165 | Mobile WebSocket |
| `ui/mobile/src/services/simulation.service.ts` | 108 | Simulation data generator |

---

## 5. 依赖与外部交互 (Dependencies & External Interactions)

### 5.1 External Dependencies

#### 5.1.1 Browser APIs
- `WebSocket` - Native WebSocket API
- `fetch` - HTTP requests
- `ResizeObserver` - Canvas auto-resize
- `performance.now()` - High-res timing
- `localStorage` - Potential auth token storage

#### 5.1.2 Mobile Dependencies
```json
{
  "axios": "^1.6.0",
  "zustand": "^4.4.0",
  "react-native-wifi-reborn": "^4.8.0"
}
```

### 5.2 Backend Interactions

#### 5.2.1 DensePose API (Python Backend)
- **Port**: 8000 (default)
- **Protocol**: HTTP/REST + WebSocket
- **WebSocket Endpoint**: `/api/v1/stream/pose`
- **Health Endpoint**: `/health/live`

#### 5.2.2 Sensing Server (Rust Backend)
- **Port**: 8765 (dedicated) or same as HTTP (3000)
- **Protocol**: WebSocket only
- **Endpoint**: `/ws/sensing`
- **Data Format**: Custom JSON with CSI features

### 5.3 Service Dependencies Graph

```
┌─────────────────────────────────────────────────────────────┐
│                        UI Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ PoseCanvas   │  │ SensingTab   │  │ TrainingPanel│      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
└─────────┼─────────────────┼─────────────────┼──────────────┘
          │                 │                 │
          ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────┐
│                      Services Layer                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │pose.service  │  │sensing.service│  │training.svc │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                  │              │
│         ▼                 ▼                  ▼              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ws.service    │  │(native WS)   │  │api.service   │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
└─────────┼─────────────────┼─────────────────┼──────────────┘
          │                 │                 │
          ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────┐
│                      Backend Layer                          │
│         ┌──────────────┐        ┌──────────────┐           │
│         │ DensePose API│        │Sensing Server│           │
│         │   :8000      │        │   :8765      │           │
│         └──────────────┘        └──────────────┘           │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议 (Risks, Boundaries & Improvements)

### 6.1 Identified Risks

#### 6.1.1 High Severity

**R1: No Request Deduplication**
- **Location**: `api.service.js:68-108`
- **Risk**: Concurrent identical requests may overwhelm backend
- **Mitigation**: Implement request deduplication using promise cache

**R2: Memory Leak in Event Listeners**
- **Location**: `websocket.service.js:291-312`
- **Risk**: Message handlers not cleaned up on disconnect
- **Evidence**: `messageHandlers` Map grows unbounded
- **Mitigation**: Auto-cleanup handlers on connection close

**R3: No Circuit Breaker Pattern**
- **Location**: `sensing.service.js:157-181`
- **Risk**: Continuous reconnection attempts during backend outage
- **Mitigation**: Implement circuit breaker with half-open state

#### 6.1.2 Medium Severity

**R4: Console Logging in Production**
- **Location**: Multiple services use `console.debug/info/warn/error`
- **Risk**: Performance impact and potential data leakage
- **Mitigation**: Replace with configurable logger, strip in production

**R5: No Request Timeout on POST/PUT**
- **Location**: `api.service.js:119-146`
- **Risk**: Hanging requests on slow networks
- **Mitigation**: Add AbortController with timeout

### 6.2 Boundary Conditions

#### 6.2.1 WebSocket Limits
```javascript
// Maximum reconnection attempts
MAX_RECONNECT_ATTEMPTS = 20;  // sensing.service.js:18
MAX_RECONNECT_ATTEMPTS = 10;  // websocket.service.js:18

// Maximum validation errors stored
maxValidationErrors = 10;     // pose.service.js:32

// Maximum persons per frame
maxPersons = 10;              // pose.service.js:35
```

#### 6.2.2 Buffer Sizes
```javascript
// RSSI history ring buffer
_maxHistory = 60;             // sensing.service.js:47

// Demo pose cycle time
demoPoseCycleTime = 4; // seconds  // data-processor.js:10
```

#### 6.2.3 Threshold Values
```javascript
// Confidence thresholds
confidenceThreshold = 0.3;                    // Standard mode
confidenceThresholdModelInference = 0.15;     // Model active mode

// Simulation fallback trigger
SIM_FALLBACK_AFTER_ATTEMPTS = 5;              // sensing.service.js:21
```

### 6.3 Improvement Recommendations

#### 6.3.1 Architecture Improvements

**I1: Unify WebSocket Implementations**
- **Current**: Two separate WebSocket services (`websocket.service.js` for pose, `sensing.service.js` for CSI)
- **Recommended**: Create a generic `WebSocketManager` class used by both
- **Benefits**: Reduced code duplication, consistent reconnection logic

**I2: Implement Proper State Management**
- **Current**: Services maintain their own state
- **Recommended**: Integrate with a centralized store (Zustand/Redux)
- **Benefits**: Predictable state flow, better debugging

**I3: Add Request/Response Interceptor Registry**
- **Current**: Fixed interceptor arrays in ApiService
- **Recommended**: Plugin-based interceptor system
- **Benefits**: Extensibility without modifying core service

#### 6.3.2 Performance Improvements

**I4: Implement Message Batching**
- **Current**: Each WebSocket message triggers individual renders
- **Recommended**: Batch rapid messages using requestAnimationFrame
- **Expected Gain**: 30-50% reduction in render cycles

**I5: Add WebWorker for Data Processing**
- **Current**: Data processing blocks main thread
- **Recommended**: Offload `data-processor.js` to WebWorker
- **Expected Gain**: Smoother UI at high message rates

#### 6.3.3 Reliability Improvements

**I6: Add End-to-End Health Checks**
- **Current**: HTTP health checks only
- **Recommended**: WebSocket ping/pong latency tracking
- **Implementation**: Track round-trip time, alert on degradation

**I7: Implement Graceful Degradation**
- **Current**: Binary connected/disconnected states
- **Recommended**: Quality levels based on latency/error rate
- **States**: `excellent` | `good` | `degraded` | `poor` | `offline`

#### 6.3.4 Code Quality Improvements

**I8: Add Comprehensive Test Coverage**
- **Current**: Mobile services have tests, web services do not
- **Recommended**: Jest tests for all service methods
- **Priority**: `pose.service.js`, `sensing.service.js`

**I9: TypeScript Migration**
- **Current**: JavaScript services lack type safety
- **Recommended**: Gradual migration to TypeScript
- **Priority**: `api.service.js`, `websocket.service.js`

**I10: Add Structured Logging**
- **Current**: Ad-hoc console logging
- **Recommended**: Structured JSON logging with correlation IDs
- **Benefits**: Better observability in production

### 6.4 Security Considerations

**S1: Auth Token Storage**
- **Current**: Token stored in memory (`api.service.js:8`)
- **Risk**: Lost on page refresh
- **Recommendation**: Use httpOnly cookies or secure storage

**S2: WebSocket Origin Validation**
- **Current**: No origin checking in WebSocket connections
- **Risk**: Potential CSWSH (Cross-Site WebSocket Hijacking)
- **Recommendation**: Validate Origin header server-side

**S3: Input Validation**
- **Current**: Basic validation in `pose.service.js:382-433`
- **Gap**: No sanitization of string fields
- **Recommendation**: Add DOMPurify for any HTML-bound data

---

## 7. Appendix

### 7.1 File Size Summary

| Directory | Files | Total Lines |
|-----------|-------|-------------|
| `ui/services/` | 10 | ~3,400 |
| `ui/config/` | 1 | 135 |
| `ui/utils/` | 3 | ~930 |
| `ui/mobile/src/services/` | 7 | ~520 |
| `ui/mobile/src/constants/` | 3 | ~50 |
| `ui/mobile/src/types/` | 2 | ~115 |

### 7.2 Test Coverage

| Service | Test File | Coverage |
|---------|-----------|----------|
| Mobile API Service | `api.service.test.ts` | Good (185 lines) |
| Mobile WS Service | `ws.service.test.ts` | Good (169 lines) |
| Web Services | None | None |

### 7.3 Related Documentation

- `CLAUDE.md` - Project architecture overview
- `ui/mobile/src/types/sensing.ts` - TypeScript type definitions
- `ui/mobile/src/constants/simulation.ts` - Simulation constants
- `ui/mobile/src/constants/websocket.ts` - WebSocket constants

---

*Document generated: 2026-04-05*
*Research scope: ui/services/ and related dependencies*
*Executor: kimi (k2p5)*
