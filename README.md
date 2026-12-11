# Machine Make (`machmake2`)

**Machine Make** is a Flutter Android application for discovering, pairing, monitoring, and controlling custom hardware over Wi-Fi and Bluetooth Low Energy using the **Device Control Protocol (DCP)**.

> **Project Context:** This app is part of the **[Pi4_robot_quad](https://github.com/SolarFlare6/Pi4_robot_quad)** project and was built alongside it as its mobile control, vision-tracking, telemetry, and on-device voice AI interface—while also supporting general-purpose PCs and microcontrollers through the Machine Make server ecosystem.

---

## Ecosystem Repositories

| Component | Repository | Role |
| :--- | :--- | :--- |
| **Quadruped Robot Software** | [SolarFlare6/Pi4_robot_quad](https://github.com/SolarFlare6/Pi4_robot_quad) | Raspberry Pi 4 quadruped robot controller, gait/servo kinematics, camera streaming, object/person tracking, and DCP bridge. |
| **Device Server (PC / Linux / Pi)** | [SolarFlare6/machine_make_server](https://github.com/SolarFlare6/machine_make_server) | General-purpose DCP server for computers and single-board computers (keyboard/mouse, media, system tools, telemetry). |
| **Pi Pico Device Server** | [SolarFlare6/Machine_make_server_for_pi_pico](https://github.com/SolarFlare6/Machine_make_server_for_pi_pico) | Lightweight DCP firmware/server for Raspberry Pi Pico / Pico W (GPIO, PWM, sensors over Wi-Fi / BLE). |
| **Mobile Companion App** | This repository (`machmake2`) | Flutter Android client with profile-specific dashboards, live camera tracking UI, SSH terminal, and on-device Needle AI. |

---

## Key Features

- **Profile-Driven Dashboards (`ProfileRouter`)**: Automatically routes connected devices to a tailored interface based on their advertised DCP profile:
  - **Quadruped / Robot (`QuadrupedDashboardScreen`)**: Dual locomotion & camera pan/tilt control pads, live camera stream with **tap-to-track** and **drag-to-select** bounding box object tracking (plus quick `person` / `center` modes), servo & body pose simulator, IMU/sensor telemetry, RGB LED strip & buzzer/Piper TTS audio controls, autonomy/stabilizer switches, and one-tap **E-STOP**.
  - **Computer (`ComputerDashboardScreen`)**: Remote desktop/media/keyboard/mouse tool execution and custom key/action mapping.
  - **Microcontroller (`MicrocontrollerDashboardScreen`)**: Dynamic GPIO pin grids, PWM sliders, and sensor telemetry gauges.
  - **Generic (`GenericDeviceDashboardScreen`)**: Dynamically generated UI cards built directly from a device's declared DCP capabilities and tools.
- **Multi-Transport Discovery & Pairing**:
  - Local Wi-Fi auto-discovery via **mDNS / DNS-SD** (`_dcp._tcp`).
  - **Bluetooth Low Energy (BLE)** scanning with automatic GATT chunking for large JSON payloads.
  - **QR Code Pairing** and **Direct IP/Port Connect**.
- **On-Device Hybrid Needle AI (Voice & Text Commands)**:
  - Runs offline function-calling models directly on the phone (**Cactus Needle 3** via native C++ NDK bridge, or optional GGUF models via `llama_flutter_android`) with grammar-constrained JSON tool calling, paired with a deterministic fast-rule fallback.
- **Built-in SSH Terminal**: Interactive remote shell (`dartssh2` + `xterm`) for managing Raspberry Pi or Linux hosts directly from the app.

---

## How the App Communicates with the Device Server & Robot

All device communication is built around a layered **Device Control Protocol (DCP v1.0)** stack so the UI and AI engine work identically whether talking to the quadruped robot, a PC server, or a Pi Pico.

```
┌──────────────────────────────────────────────────────────────────────┐
│                      Machine Make Android App                        │
│  UI Dashboards (Robot / PC / Pico)  │  Hybrid Needle AI (Voice/LLM)  │
└──────────────────────────┬──────────────────────────┬────────────────┘
                           │  executeTool / events    │
                           ▼                          ▼
                ┌──────────────────────────────────────────┐
                │     DeviceManager & EventManager         │
                │         DcpSession (DCP v1.0)            │
                └────────────────────┬─────────────────────┘
                                     │
              ┌──────────────────────┼──────────────────────┐
              ▼                      ▼                      ▼
     ┌─────────────────┐   ┌───────────────────┐   ┌─────────────────┐
     │  WifiTransport  │   │ BluetoothTransport│   │  MockTransport  │
     │ ws://host:8765  │   │  BLE GATT + MTU   │   │ (Offline Demo)  │
     │      /dcp       │   │  4-byte Chunking  │   │                 │
     └────────┬────────┘   └─────────┬─────────┘   └─────────────────┘
              │                      │
              ▼                      ▼
   ┌───────────────────────────────────────────────────┐
   │  Pi4_robot_quad  │  machine_make_server  │  Pico  │
   └───────────────────────────────────────────────────┘
```

### 1. Device Discovery
- **Wi-Fi (mDNS / DNS-SD)**: `MdnsDiscoverer` browses for `_dcp._tcp` services on the local network and resolves SRV (host/port), A (IPv4), and TXT records (`device_id`, `name`, `type`, `profile`, `protocol`).
- **Bluetooth Low Energy**: `BleDiscoverer` scans for the standard DCP BLE service UUID `dcf00001-0000-1000-8000-00805f9b34fb` (as well as legacy UUID `4fafc201-1fb5-459e-8fcc-c5c9c331914b`) and parses optional UTF-8 JSON advertisement service data (`device_id`, `name`, `type`).
- **Manual / QR Pairing**: Users can also scan a pairing QR code (`QrScannerScreen`) or connect directly by IP address and port (`DirectConnectDialog`).

### 2. Transport Layer
- **Wi-Fi WebSocket (`WifiTransport`)**:
  - Connects to `ws://<host>:<port>/dcp` (default port `8765`) with WebSocket subprotocol `dcp`.
  - Maintains a 20-second ping interval and automatic reconnection backoff (up to 5 attempts).
- **Bluetooth Low Energy (`BluetoothTransport`)**:
  - Uses a two-characteristic GATT design under service `dcf00001-0000-1000-8000-00805f9b34fb`:
    - **TX (App → Device, Write)**: `dcf00002-0000-1000-8000-00805f9b34fb`
    - **RX (Device → App, Notify)**: `dcf00003-0000-1000-8000-00805f9b34fb`
  - Because BLE MTU is typically 512 bytes or less, outgoing/incoming JSON frames are transparently fragmented and reassembled using a 4-byte binary header:
    - Bytes `0..1`: `total_length` (`uint16`, big-endian)
    - Byte `2`: `chunk_index` (`uint8`, 0-based)
    - Byte `3`: `total_chunks` (`uint8`)
    - Bytes `4..`: UTF-8 JSON payload slice

### 3. DCP v1.0 Session Handshake & Messaging (`DcpSession`)
Once the transport connects, `DcpSession` executes a 5-step JSON handshake:

1. **Hello (`hello` → `hello_ack`)**: Exchanges app/protocol version (`1.0`) and `clientId`. The device responds with its `name`, `profile`/`type` (`quadruped`, `robot`, `computer`, `microcontroller`, `generic`), and `firmware_version`.
2. **Negotiate (`negotiate` → `negotiate_ack`)**: Confirms protocol version `1.0`.
3. **Authentication (`auth` → `auth_ack`)**: When a Pre-Shared Key (PSK) is configured, the app performs a two-step **HMAC-SHA256 challenge-response**:
   - Requests a fresh `nonce` from the device server.
   - Computes `HMAC-SHA256(hex_psk, utf8(nonce))` and sends the hex digest back for verification.
4. **Capabilities Discovery (`capabilities` → `capabilities_response`)**: Retrieves the device's hardware capabilities (e.g., locomotion, camera, IMU, GPIO, PWM).
5. **Dynamic Tool Discovery (`tools` → `tools_response`)**: Retrieves the device's live tool catalog (names, descriptions, and JSON parameter schemas). Both the dynamic UI and the on-device Needle AI engine use these discovered tools directly.

### 4. Runtime Control & Live Streaming
- **Tool Execution (`execute` → `execute_response`)**: Every UI control and voice command invokes a DCP tool by name with JSON arguments—for example:
  - Robot locomotion & camera servos: `walk`, `turn`, `stand`, `sit`, `emergency_stop`, `driver_set_servo_angle_with_index`, `pan_to_left`, `pan_to_right`, `snap_servo_left`, `snap_servo_right`.
  - Vision & object tracking: `track_object` (with normalized tap `{u, v}`, drag bounding box `{x, y, w, h}`, or `{label: "person"}`) and `stop_tracking`.
  - Peripherals & config: `turn_on_strip_with_color`, `play_tone`, `speak` (Piper TTS), `set_autonomy`, `set_stabilizer`.
- **Real-Time Events (`subscribe_events` → `event`)**: The robot/device server streams asynchronous events such as `camera_frame` (JPEG frame bytes with server-drawn tracking overlays + `tracking` / `detections` metadata) and sensor/telemetry updates, which `EventManager` dispatches to active tabs.
- **Long-Running Tasks (`task_status`, `task_update`, `task_cancel`)**: Tracks multi-step operations with progress updates and cancellation support.

---

## Hybrid Needle AI (On-Device Voice & Natural Language Control)

The app includes a multi-stage on-device AI router (`lib/core/needle/`) that converts spoken or typed commands (e.g., *"tell the robot to walk forward"*, *"track the person"*, *"on the connected PC press enter"*, *"turn on pin 4 on the Pico"*) into validated DCP tool calls:

1. **Stage 0 — Normalization & Target Resolution (`IntentNormalizer`, `TargetResolver`)**: Fixes common speech-to-text mishears, converts spoken number words, and resolves which connected device the user is addressing.
2. **Primary Planner — On-Device Local LLM (`LocalLlmRuntime`, `LlmModelManager`)**:
   - Uses **Cactus Needle 3** (`needle3.cact`, 110M parameters, ~34 MB, CQ2 2.125-bit quantization) executed natively through `libneedle.a` (`android/app/src/main/cpp/needle_bridge.cpp`), or an optional **SmolLM2-360M-Instruct** GGUF model via `llama_flutter_android`.
   - Filters the target device's live DCP tools (`ToolRelevanceFilter`), constructs a concise schema prompt (`ToolPromptBuilder`), and enforces valid JSON output with GBNF grammar constraints (`ToolGrammarBuilder`).
3. **Fallback Planner — Deterministic Rules (`RuleIntentMatcher`, `PlanValidator`)**:
   - Provides instant offline command matching when no local model is downloaded or if inference fails, strictly validating every tool call against the target device's available tools and flagging destructive commands (e.g., PC shutdown/restart) for user confirmation.

---

## How the App Is Built

### Project Architecture
```text
machmake2/
├── android/
│   └── app/
│       ├── build.gradle.kts              # Android config (minSdk 26, Java 11 desugaring, CMake)
│       └── src/main/cpp/
│           ├── CMakeLists.txt            # Links needle_bridge.cpp + prebuilt libneedle.a
│           └── needle_bridge.cpp         # Native C++ FFI bridge for Cactus Needle 3
├── lib/
│   ├── main.dart                         # App entry point & startup initialization
│   ├── core/
│   │   ├── connection/                   # DeviceConnection & connection state enum
│   │   ├── dcp/                          # DcpMessage wire format & DcpSession handshake
│   │   ├── discovery/                    # MdnsDiscoverer & BleDiscoverer
│   │   ├── models/                       # Manifests, capabilities, tools, events, tasks
│   │   ├── needle/                       # HybridNeedleRouter, rules, normalizer & local LLM
│   │   ├── routing/                      # ProfileRouter (maps device profile → dashboard)
│   │   └── transport/                    # WifiTransport, BluetoothTransport, MockTransport
│   ├── screens/
│   │   ├── robot/                        # Quadruped dashboard (Move, Sim, Camera, Sensors, Config)
│   │   ├── computer/                     # PC dashboard & action mapping tab
│   │   ├── microcontroller/              # Pico / MCU GPIO & PWM dashboard
│   │   ├── generic/                      # Dynamic capability-driven dashboard
│   │   └── ...                           # Discovery, QR scanner, SSH terminal, Settings
│   ├── services/                         # DeviceManager, EventManager, LlmModelManager, Voice, etc.
│   ├── theme/                            # Dark Material 3 theme (AppTheme)
│   └── widgets/                          # Dynamic UI cards, robot HUD/sim widgets, voice sphere
├── test/
│   └── needle_hybrid_test.dart           # Unit & widget tests (AI router + responsive UI)
└── pubspec.yaml                          # Flutter/Dart dependencies & assets
```

### Tech Stack & Key Libraries
- **Framework**: Flutter & Dart (`sdk: ^3.9.2`), Material 3 dark theme (`google_fonts`, `flutter_svg`).
- **Networking & Hardware**: `web_socket_channel`, `http`, `multicast_dns`, `flutter_blue_plus`, `dartssh2`, `xterm`, `crypto`.
- **On-Device AI & Voice**: Native C++ `libneedle.a` (NDK/CMake for `arm64-v8a`, `armeabi-v7a`, `x86_64`), `llama_flutter_android`, `speech_to_text`.
- **Device & Storage**: `mobile_scanner`, `permission_handler`, `flutter_local_notifications`, `shared_preferences`, `path_provider`, `file_picker`, `rxdart`, `uuid`.
- **Android Build**: Gradle Kotlin DSL, `minSdk = 26`, Java 11 with `desugar_jdk_libs:2.1.4`, Android NDK + CMake (`3.18.1+`).

---

## Building & Running

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart `>=3.9.2`)
- Android Studio / Android SDK with **NDK** and **CMake** installed (required to compile `needle_bridge` in `android/app/src/main/cpp/`)
- An Android device (Android 8.0 / API 26+) or Android emulator

### 1. Install Dependencies
```bash
flutter pub get
```

### 2. Run in Debug Mode
```bash
flutter run
```

### 3. Build a Release APK
```bash
flutter build apk --release
```
The compiled APK will be generated at `build/app/outputs/flutter-apk/app-release.apk`.

### 4. Run Tests
```bash
flutter test
```

---

## Connecting to Your Robot or Device Server

1. Start the DCP server on your target hardware:
   - **Quadruped Robot**: Run the robot stack from [Pi4_robot_quad](https://github.com/SolarFlare6/Pi4_robot_quad) (exposes DCP WebSocket on port `8765` and advertises `_dcp._tcp` via mDNS).
   - **PC / Linux**: Run [machine_make_server](https://github.com/SolarFlare6/machine_make_server).
   - **Raspberry Pi Pico**: Flash and run [Machine_make_server_for_pi_pico](https://github.com/SolarFlare6/Machine_make_server_for_pi_pico).
2. Ensure your phone and target device are on the same Wi-Fi network (or within BLE range).
3. Open **Machine Make**, tap **Discover** (or scan the server's QR code / enter its IP directly), and select the device to open its dashboard.
