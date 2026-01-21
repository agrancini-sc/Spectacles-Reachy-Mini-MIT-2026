# Reachy Mini Spectacles Control

Control a Reachy Mini robot from Snap Spectacles using AR. This Lens Studio project connects to the Reachy Mini daemon via WebSocket.

> **Note:** This README uses example IP addresses (192.168.1.100, 192.168.1.200) for documentation purposes. Replace these with your actual network addresses when setting up the project.

## Setup Paths

Choose your setup path based on what you're working with:

| Setup Type | When to Use | Jump to Section |
|------------|-------------|-----------------|
| **Simulation** | Testing without physical robot, using MuJoCo simulator | [Quick Start - Simulation](#quick-start---simulation) |
| **Real Robot** | Physical Reachy Mini assembled and ready | [Quick Start - Real Robot](#quick-start---real-robot) |

---

## Network Architecture - All Scenarios

This section shows where each component runs and how they connect in all possible configurations.

### Scenario 1: Testing in Lens Studio Editor with Simulator

```
┌─────────────────────────────────────────────────────────────────┐
│                     YOUR COMPUTER (192.168.1.100)                │
│                                                                 │
│  ┌────────────────────┐      ┌─────────────────────────────┐  │
│  │  Lens Studio       │      │  MuJoCo Simulator           │  │
│  │  (Preview Mode)    │      │  localhost:8000             │  │
│  │                    │      │  (Reachy Mini Daemon)       │  │
│  └─────────┬──────────┘      └──────────────┬──────────────┘  │
│            │                          ┌──────┴──────┐          │
│            │ WebSocket                │ WS+HTTP     │          │
│            │ ws://192.168.1.100:8001/ws│ (Hybrid)    │          │
│            │                          │             │          │
│            │      ┌──────────────────────┐          │          │
│            └──────┤  WebSocket Bridge    ├──────────┘          │
│                   │  (Python Script)     │                     │
│                   │  Port: 8001          │                     │
│                   └──────────────────────┘                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

Configuration:
- DaemonInterface.ts COMPUTER_IP: "192.168.1.100" (your computer's IP)
- ReachyUIController.ts START_IN_SIMULATION_MODE: true
- Bridge command: python3 websocket_bridge.py --daemon-url http://localhost:8000 --ws-port 8001

Addresses Needed:
1. Daemon URL (localhost:8000): The MuJoCo simulator daemon on your computer
   - Why localhost: Simulator runs on same machine as bridge
   - Why 8000: Default port for Reachy daemon (set by daemon software)
   - Protocol: **Hybrid - WS + HTTP**
     - WebSocket: Bridge maintains persistent connection to `ws://localhost:8000/api/move/ws/set_target` for 60fps tracking
     - HTTP: Bridge makes REST API calls to `http://localhost:8000/api/move/*` for other operations
   - Used in: Bridge command --daemon-url parameter

2. Computer IP (192.168.1.100): Your computer's network address
   - Find with: ifconfig | grep "inet " | grep -v 127.0.0.1
   - Used in: DaemonInterface.ts COMPUTER_IP constant
   - Why needed: Even in editor preview, keeps config consistent for when testing on Spectacles

3. Bridge Port (8001): WebSocket server on your computer
   - Why 8001: Avoids conflict with daemon on 8000
   - Protocol: WebSocket (better for Lens Studio than HTTP)
   - Used by: Lens Studio editor to connect to bridge

Why use network IP when everything is on same computer:
- Lens Studio editor CAN use localhost, but using your network IP keeps config consistent
- When you later test on physical Spectacles, you won't need to change DaemonInterface.ts
- Bridge connects to simulator via localhost using hybrid WebSocket+HTTP internally
```

### Scenario 2: Testing on Physical Spectacles with Simulator

```
┌─────────────────────────────────────────────────────────────────┐
│                     YOUR COMPUTER (192.168.1.100)                │
│                                                                 │
│                   ┌─────────────────────────────┐              │
│                   │  MuJoCo Simulator           │              │
│                   │  localhost:8000             │              │
│                   │  (Reachy Mini Daemon)       │              │
│                   └──────────────┬──────────────┘              │
│                            ┌─────┴─────┐                        │
│                            │ WS+HTTP   │                        │
│                            │ (Hybrid)  │                        │
│                   ┌────────┴───────────┴────┐                  │
│                   │  WebSocket Bridge       │                  │
│                   │  (Python Script)        │                  │
│                   │  Port: 8001             │                  │
│                   └──────────────┬──────────┘                  │
│                                  │                              │
└──────────────────────────────────┼──────────────────────────────┘
                                   │
                                   │ WebSocket
                                   │ ws://192.168.1.100:8001/ws
                                   │
                       ┌───────────▼────────────┐
                       │  Snap Spectacles       │
                       │  (Physical Device)     │
                       │  Running Lens          │
                       └────────────────────────┘

Configuration:
- DaemonInterface.ts COMPUTER_IP: "192.168.1.100" (your computer's IP)
- ReachyUIController.ts START_IN_SIMULATION_MODE: true
- Bridge command: python3 websocket_bridge.py --daemon-url http://localhost:8000 --ws-port 8001

Addresses Needed:
1. Daemon URL (localhost:8000): The MuJoCo simulator on your computer
   - Why localhost: Simulator runs on same machine as bridge
   - Why 8000: Default Reachy daemon port
   - Protocol: **Hybrid - WS + HTTP**
     - WebSocket: Bridge maintains persistent connection to `ws://localhost:8000/api/move/ws/set_target` for 60fps tracking
     - HTTP: Bridge makes REST API calls to `http://localhost:8000/api/move/*` for other operations
   - Used in: Bridge command --daemon-url parameter

2. Computer IP (192.168.1.100): Your computer's network address
   - Find with: ifconfig | grep "inet " | grep -v 127.0.0.1
   - Used in: DaemonInterface.ts COMPUTER_IP constant
   - Why needed: Physical Spectacles CANNOT use localhost - they are a separate device on network

3. Bridge Port (8001): WebSocket server on your computer
   - Why 8001: Avoids port conflict with daemon on 8000
   - Protocol: WebSocket (required for Spectacles communication)
   - Used by: Spectacles to connect to your computer

Critical difference from Scenario 1:
- Spectacles are a separate physical device, not running on your computer
- They MUST use your network IP (192.168.1.100), not localhost
- Your computer and Spectacles must be on same WiFi network
```

### Scenario 3: Testing in Lens Studio Editor with Real Robot

```
┌─────────────────────────────────────────────────────────────────┐
│                     YOUR COMPUTER (192.168.1.100)                │
│                                                                 │
│  ┌────────────────────┐                                        │
│  │  Lens Studio       │                                        │
│  │  (Preview Mode)    │                                        │
│  │                    │                                        │
│  └─────────┬──────────┘                                        │
│            │                                                    │
│            │ WebSocket                                         │
│            │ ws://192.168.1.100:8001/ws                        │
│            │                                                    │
│            │      ┌──────────────────────┐                    │
│            └──────┤  WebSocket Bridge    │                    │
│                   │  (Python Script)     │                    │
│                   │  Port: 8001          │                    │
│                   └──────────┬───────────┘                    │
│                              │                                 │
└──────────────────────────────┼─────────────────────────────────┘
                               │
                               │ WS+HTTP (Hybrid)
                               │ ws://192.168.1.200:8000/api/move/ws/set_target
                               │ http://192.168.1.200:8000/api/move/*
                               │
                  ┌────────────▼─────────────┐
                  │  Reachy Mini Robot       │
                  │  (Physical Robot)        │
                  │  IP: 192.168.1.200        │
                  │  Daemon Port: 8000       │
                  └──────────────────────────┘

Configuration:
- DaemonInterface.ts COMPUTER_IP: "192.168.1.100" (your computer's IP)
- ReachyUIController.ts START_IN_SIMULATION_MODE: false
- Bridge command: python3 websocket_bridge.py --daemon-url http://192.168.1.200:8000 --ws-port 8001

Addresses Needed:
1. Robot IP (192.168.1.200): The physical robot's network address
   - Find with: nmap -p 8000 192.168.1.0/24 or check router DHCP list
   - Used in: Bridge command --daemon-url parameter
   - Note: Robot is on a different subnet (192.168.1.x) than computer (192.168.2.x)

2. Robot Port (8000): The Reachy daemon port
   - Why 8000: Default port set by Reachy daemon software
   - Protocol: **Hybrid - WS + HTTP**
     - WebSocket: Bridge maintains persistent connection to `ws://192.168.1.200:8000/api/move/ws/set_target` for 60fps tracking
     - HTTP: Bridge makes REST API calls to `http://192.168.1.200:8000/api/move/*` for other operations (goto, play, stop, health)
   - Used by: Bridge to send commands to robot across network

3. Computer IP (192.168.1.100): Your computer's network address
   - Find with: ifconfig | grep "inet " | grep -v 127.0.0.1
   - Used in: DaemonInterface.ts COMPUTER_IP constant
   - Why needed: Keeps config consistent with Scenario 4 (physical Spectacles)

4. Bridge Port (8001): WebSocket server on your computer
   - Why 8001: Avoids conflict with robot daemon on 8000
   - Protocol: WebSocket (better for Lens Studio than HTTP)
   - Used by: Lens Studio editor to connect to bridge

Key difference from Scenario 1:
- Bridge connects to real robot over network, not localhost simulator
- Robot must be powered on, on same network, and daemon must be running
- Bridge command uses robot's IP (192.168.1.200) instead of localhost
- Bridge uses hybrid WebSocket+HTTP to communicate with robot
```

### Scenario 4: Testing on Physical Spectacles with Real Robot

```
┌─────────────────────────────────────────────────────────────────┐
│                     YOUR COMPUTER (192.168.1.100)                │
│                                                                 │
│                   ┌──────────────────────┐                     │
│                   │  WebSocket Bridge    │                     │
│                   │  (Python Script)     │                     │
│                   │  Port: 8001          │                     │
│                   └──────────┬───────────┘                     │
│                              │                                  │
└──────────────────────────────┼──────────────────────────────────┘
                               │
                ┌──────────────┴──────────────┐
                │                             │
                │ WS+HTTP (Hybrid)            │ WebSocket
                │ ws://192.168.1.200:8000      │ ws://192.168.1.100:8001/ws
                │ http://192.168.1.200:8000    │
                │                             │
   ┌────────────▼─────────────┐  ┌───────────▼────────────┐
   │  Reachy Mini Robot       │  │  Snap Spectacles       │
   │  (Physical Robot)        │  │  (Physical Device)     │
   │  IP: 192.168.1.200        │  │  Running Lens          │
   │  Daemon Port: 8000       │  │                        │
   └──────────────────────────┘  └────────────────────────┘

Configuration:
- DaemonInterface.ts COMPUTER_IP: "192.168.1.100" (your computer's IP)
- ReachyUIController.ts START_IN_SIMULATION_MODE: false
- Bridge command: python3 websocket_bridge.py --daemon-url http://192.168.1.200:8000 --ws-port 8001

Addresses Needed:
1. Robot IP (192.168.1.200): The physical robot's network address
   - Find with: nmap -p 8000 192.168.1.0/24 or check router DHCP list
   - Used in: Bridge command --daemon-url parameter

2. Robot Port (8000): The Reachy daemon port
   - Why 8000: Default port set by Reachy daemon software (can be changed in daemon config)
   - Protocol: **Hybrid - WS + HTTP**
     - WebSocket: Bridge maintains persistent connection to `ws://192.168.1.200:8000/api/move/ws/set_target` for 60fps tracking
     - HTTP: Bridge makes REST API calls to `http://192.168.1.200:8000/api/move/*` for other operations (goto, play, stop, health)
   - Used by: Bridge to send commands to robot

3. Computer IP (192.168.1.100): Your computer's network address
   - Find with: ifconfig | grep "inet " | grep -v 127.0.0.1
   - Used in: DaemonInterface.ts COMPUTER_IP constant
   - Why needed: Spectacles cannot connect to "localhost" - they need your actual network IP

4. Bridge Port (8001): The WebSocket server port on your computer
   - Why 8001: Chosen to avoid common port conflicts (8000 already used by robot)
   - Can be any free port above 1024 (just update bridge command and TypeScript if changed)
   - Protocol: WebSocket (Lens Studio supports WebSocket but has limited HTTP access)
   - Used by: Spectacles to connect to bridge

Why Hybrid (WebSocket + HTTP) for robot:
- **WebSocket** for set_target: Persistent connection ideal for 60fps real-time tracking
- **HTTP** for other operations: Simpler for request-response (goto, play, stop, health checks)
- Robot daemon provides both endpoints natively
- Bridge translates Spectacles' simple messages to appropriate robot endpoint

### Key Takeaways

1. **The WebSocket Bridge ALWAYS runs on your computer**, never on Spectacles or the robot
2. **Your computer acts as the middleman** between Spectacles and either the simulator (localhost) or real robot (network IP)
3. **The COMPUTER_IP in DaemonInterface.ts is always your computer's IP**, not the robot's IP
4. **The robot's IP goes in the bridge command**, not in the TypeScript code
5. **Lens Studio Editor can use localhost:8001** when testing, but you should still configure COMPUTER_IP for consistency
6. **Physical Spectacles CANNOT connect to localhost** - they must use your computer's network IP address

### Why These Ports and Protocols?

**Port 8000 - Robot Daemon (Hybrid: WebSocket + HTTP)**
- **What it is**: The Reachy Mini daemon's API server (supports both WebSocket and HTTP)
- **Where it runs**: On the robot (real) or your computer (simulator)
- **Why 8000**: Default port chosen by Pollen Robotics in the daemon software
- **Protocols**:
  - **WebSocket** (`/api/move/ws/set_target`): For 60fps real-time tracking - persistent connection, fire-and-forget
  - **HTTP REST** (`/api/move/*`): For other operations (goto, play, stop, health) - request-response pattern
- **Can you change it**: Yes, but requires changing daemon configuration (not recommended)
- **Used by**: The WebSocket bridge connects to both endpoints

**Port 8001 - WebSocket Bridge**
- **What it is**: The WebSocket server that bridges between Spectacles and the daemon
- **Where it runs**: Always on your computer
- **Why 8001**: Chosen to avoid conflict with daemon on 8000, any free port works
- **Why WebSocket**: Lens Studio has better WebSocket support than HTTP for real-time bidirectional communication
- **Can you change it**: Yes, just update both the bridge command `--ws-port` and TypeScript WEBSOCKET_PORT
- **Used by**: Spectacles/Lens Studio to connect to your computer

**Why use hybrid (WebSocket + HTTP) approach?**
1. **Performance for tracking**: WebSocket persistent connection is ideal for 60fps set_target commands
   - No connection overhead per command
   - Fire-and-forget for minimum latency
   - Robot's native `/api/move/ws/set_target` endpoint designed for this

2. **Simplicity for other operations**: HTTP REST is better for goto, play, stop, health checks
   - Clear request-response pattern with UUIDs
   - Easier error handling
   - No need to maintain persistent connections for infrequent operations

3. **Best of both worlds**: Bridge uses the right protocol for each use case
   - High-frequency tracking → WebSocket
   - Infrequent commands → HTTP
   - Spectacles get simple unified interface via bridge

**What's actually happening in the communication flow?**

There are TWO separate connections with different protocols:

**Connection 1: Lens Studio ↔ Bridge (WebSocket)**
```
Lens Studio  ←────WebSocket────→  Bridge
            (persistent, bidirectional)
```
- **Protocol**: WebSocket (ws://)
- **Type**: Persistent connection, stays open
- **Communication**: Full-duplex (both sides can send anytime)
- **Messages**: JSON WebSocket frames
- **Example**: `{"type": "set_target", "head_pose": {...}}`

**Connection 2: Bridge ↔ Robot (Hybrid: WebSocket + HTTP)**
```
Bridge  ←────WebSocket──────→  Robot (for set_target - persistent)
        ────HTTP POST────→  Robot (for goto, play, stop - request-response)
        ←───HTTP Response──
```
- **set_target (WebSocket)**:
  - Protocol: WebSocket (ws://)
  - Type: Persistent connection to `/api/move/ws/set_target`
  - Used for: 60fps real-time tracking
  - Auto-reconnects if connection drops

- **Other operations (HTTP REST)**:
  - Protocol: HTTP REST API
  - Type: Request-response (new connection each time)
  - Used for: goto, play_recorded_move, stop_move, health checks
  - Example: `POST http://192.168.1.200:8000/api/move/goto`

**Complete flow for set_target (60fps tracking):**
```
1. Lens Studio sends WebSocket message: {"type": "set_target", "head_pose": {...}}
   ↓ (WebSocket frame to bridge)
2. Bridge receives WebSocket message
   ↓ (converts format to FullBodyTarget)
3. Bridge sends through persistent WebSocket to robot:
   {"target_head_pose": {...}, "target_antennas": [0,0], "target_body_yaw": 0}
   ↓ (WebSocket frame to robot)
4. Robot executes command (no response for performance)
5. Bridge immediately responds to Lens Studio: {"status": "ok", "_id": 1}
   ↓ (WebSocket frame)
6. Lens Studio receives confirmation
```

**Complete flow for other commands (goto, play, etc.):**
```
1. Lens Studio sends WebSocket message: {"type": "goto", ...}
   ↓ (WebSocket frame to bridge)
2. Bridge receives WebSocket message
   ↓ (translates to HTTP)
3. Bridge sends HTTP POST to robot: POST /api/move/goto
   ↓ (HTTP request)
4. Robot executes command and responds: {"uuid": "..."}
   ↓ (HTTP response)
5. Bridge receives HTTP response
   ↓ (translates back to WebSocket)
6. Bridge sends WebSocket message back: {"status": "ok", "uuid": "...", "_id": 1}
   ↓ (WebSocket frame)
7. Lens Studio receives WebSocket response
```

**Key differences:**
- **WebSocket**: Connection stays open, either side can send messages anytime (like a phone call)
- **HTTP**: Connection opens, request is sent, response is received, connection closes (like sending letters)

**Important**:
- Spectacles connect via WebSocket to the bridge on your computer (single connection)
- Bridge maintains a persistent WebSocket to robot for set_target (high-frequency)
- Bridge makes HTTP requests to robot for other operations (goto, play, stop)

**The Bridge Now Uses Native WebSocket!**

After reviewing the Reachy daemon source code, the robot HAS native WebSocket endpoints:

- `/api/move/ws/set_target` - WebSocket for real-time control (streaming set_target calls)
- `/api/move/ws/updates` - WebSocket for move status updates
- `/api/state/ws/full` - WebSocket for full robot state streaming
- And several others for logs, apps, etc.

**Our Updated Architecture:**

The bridge now uses a **hybrid approach** for optimal performance:

1. **WebSocket for set_target** (60fps real-time tracking)
   - Bridge maintains persistent WebSocket connection to `ws://ROBOT_IP:8000/api/move/ws/set_target`
   - High-frequency tracking commands go through this persistent connection
   - Automatic reconnection with exponential backoff if connection drops
   - Lower latency than HTTP for real-time control

2. **HTTP REST for everything else** (goto, play, stop, health checks)
   - These operations don't need persistent connections
   - HTTP REST API is simpler for request-response operations
   - Well-documented and reliable

**Why we still need the bridge:**

1. **Message Format Translation**
   - Bridge accepts simple `{"type": "set_target", "head_pose": {...}}` from Spectacles
   - Converts to robot's `FullBodyTarget` format with `target_head_pose`, `target_antennas`, `target_body_yaw`
   - Adds `_id` field for request tracking

2. **Connection Management**
   - Bridge handles WebSocket connection lifecycle (connect, reconnect, error handling)
   - Spectacles code stays simple - just sends messages, doesn't manage connections
   - Automatic reconnection if robot WebSocket drops

3. **Unified Interface**
   - Single WebSocket connection from Spectacles to bridge
   - Bridge routes messages to appropriate robot endpoint (WebSocket or HTTP)
   - Easier debugging with centralized logging

**The current architecture:**
```
Spectacles ←WebSocket→ Bridge ←WebSocket→ Robot (for set_target at 60fps)
                               ←HTTP REST→ Robot (for goto, play, stop, etc.)
```

**Benefits of this hybrid approach:**
- ✅ Persistent WebSocket for high-frequency tracking (best performance)
- ✅ HTTP REST for infrequent operations (simpler, more reliable)
- ✅ Automatic reconnection if robot WebSocket drops
- ✅ Spectacles code remains simple and clean

### localhost vs Network IP - Important Distinction

**What is localhost?**
- `localhost` (or `127.0.0.1`) is a special loopback address
- It ALWAYS means "this computer" - whichever device is making the request
- It only works for connections within the same physical device

**What is your network IP?**
- Your network IP (like `192.168.1.100`) is how OTHER devices on the network reach your computer
- It's assigned by your WiFi router when you connect to the network
- Other devices need this address to connect to your computer

**The critical difference:**

When **your computer** uses `localhost`:
```bash
# Bridge connecting to simulator on same computer
python3 websocket_bridge.py --daemon-url http://localhost:8000
# ✅ Works! Both bridge and simulator are on YOUR COMPUTER
```

When **Spectacles** use `localhost`:
```typescript
// ❌ WRONG - This tries to connect to the Spectacles device itself!
ws://localhost:8001/ws

// ✅ CORRECT - This connects to your computer from Spectacles
ws://192.168.1.100:8001/ws
```

**Why Spectacles can't use localhost:**
- Spectacles are a separate physical device, not running on your computer
- When Spectacles try `localhost`, they're asking "is there a server on the Spectacles device?"
- They need your computer's actual network IP to find your computer on the WiFi network

**Example with addresses:**
```
┌─────────────────────────┐
│  Your Computer          │
│  Network IP: 192.168.1.100│
│                         │
│  Bridge uses:           │
│  localhost:8000 ✅      │
│  (talks to itself)      │
└─────────────────────────┘
           ↑
           │ Must use network IP!
           │ ws://192.168.1.100:8001/ws
           │
┌──────────────────────────┐
│  Spectacles              │
│  Network IP: 192.168.2.50 │
│                          │
│  Cannot use localhost ❌ │
│  (would refer to itself) │
└──────────────────────────┘
```

**Summary:**
- **Same device**: Use `localhost` (bridge → simulator on your computer)
- **Different devices**: Use network IP (Spectacles → bridge on your computer)

---

## Quick Start - Simulation

Use this if you want to test with MuJoCo simulation on your computer (no physical robot needed).

### 1. Install Dependencies

```bash
pip install aiohttp websockets
# Note: websockets library is required for the native robot WebSocket connection
```

### 2. Start the Reachy Mini Daemon (Simulation)

```bash
cd ~/reachy_mini
mjpython -m reachy_mini.daemon.app.main --sim --scene minimal
```

This starts the daemon on `http://localhost:8000` and opens a MuJoCo simulation window.

### 3. Start the WebSocket Bridge (Simulation)

```bash
cd /Users/agrancini/Snapchat/Dev/_websocket-examples/spectacles-reachy-mini-johannes

# Kill any existing processes on port 8001 (if bridge was previously running)
lsof -ti:8001 | xargs kill -9 2>/dev/null || true

# Start the bridge
python3 websocket_bridge.py --daemon-url http://localhost:8000 --ws-port 8001
```

This starts the bridge on `ws://localhost:8001/ws` that forwards WebSocket messages to the simulated daemon.

### 4. Configure Lens Studio for Simulation

Update `Assets/Project/Scripts/DaemonInterface.ts` line 43:
```typescript
private static readonly COMPUTER_IP: string = "YOUR_COMPUTER_IP";  // e.g., "192.168.1.100"
```

Find your IP with: `ifconfig | grep "inet " | grep -v 127.0.0.1`

### 5. Open Lens Studio

1. Open `Spectacles.esproj` in Lens Studio
2. Press Play
3. Use the UI to control the simulated robot

---

## Quick Start - Real Robot

Use this if you have a physical Reachy Mini robot assembled and ready.

### 1. Install Dependencies

```bash
pip install aiohttp websockets
# Note: websockets library is required for the native robot WebSocket connection
```

### 2. Power On and Connect Robot to WiFi

Follow the WiFi setup guide: [Pollen Robotics - Getting Started (Step 2)](https://pollen-robotics-reachy-mini.hf.space/#/getting-started)

Quick steps:
- Power on robot, wait 30 seconds
- Connect to WiFi hotspot: `reachy-mini-ap` (password: `reachy-mini`)
- Navigate to `http://10.0.0.1` and configure your WiFi network

### 3. Find Robot IP Address

The robot needs to be discovered on your network. Here's how we found it:

#### Option 1: Try mDNS Hostname (Quick but Often Fails)

```bash
ping reachy-mini.local
```

**If this works**, you'll see:
```
PING reachy-mini.local (192.168.1.200): 56 data bytes
64 bytes from 192.168.1.200: icmp_seq=0 ttl=64 time=2.123 ms
```
Use that IP address (192.168.1.200 in this example).

**If this fails** (common on corporate networks):
```
ping: cannot resolve reachy-mini.local: Unknown host
```
This is normal - mDNS is disabled on many networks. Continue to Option 2.

#### Option 2: Network Scanning with nmap (Most Reliable)

First, identify your network range:
```bash
# Find your computer's IP to determine network range
ifconfig | grep "inet " | grep -v 127.0.0.1
# Example output: inet 192.168.1.100 netmask 0xffffff00
# This means you're on 192.168.2.x network
```

**Scan for devices with port 8000 open** (the default Reachy Mini daemon port):
```bash
# Update the network range to match yours (192.168.1.x, 192.168.2.x, 192.168.1.x, etc.)
nmap -p 8000 192.168.1.0/24
```

**Note:** Port 8000 is the default port for the Reachy Mini daemon. If someone changed the daemon configuration, it could be on a different port. You can scan common alternative ports:
```bash
# Scan multiple ports if 8000 doesn't work
nmap -p 8000,8080,3000,5000 192.168.1.0/24
```

**What successful output looks like:**
```
Starting Nmap 7.94 ( https://nmap.org )
Nmap scan report for 192.168.1.200
Host is up (0.0023s latency).

PORT     STATE SERVICE
8000/tcp open  http-alt

Nmap done: 256 IP addresses (1 host up) scanned in 12.45 seconds
```

The robot is at **192.168.1.200** (the host with port 8000 open).

**Faster scan for multiple network ranges:**
```bash
# If you're not sure which subnet the robot is on, scan multiple ranges
nmap -p 8000 192.168.1.0/24 192.168.2.0/24 192.168.1.0/24
```

**If nmap finds multiple devices with port 8000 open**, test each one to verify it's the robot:
```bash
curl http://192.168.1.200:8000/api/health
```

**Important:** Port 8000 is just a common HTTP port - other devices might use it too. Always verify with `curl` to confirm you've found the actual Reachy robot by checking for the `/api/health` endpoint response.

#### Option 3: Check Your Router's DHCP Client List

1. Log into your WiFi router's admin panel (usually `192.168.1.1` or `10.0.0.1`)
2. Look for "Connected Devices", "DHCP Clients", or "Device List"
3. Find device named **"reachy-mini"** or with hostname starting with "reachy"
4. Note its IP address

#### Option 4: Test a Known IP Directly

If someone tells you the robot's IP, verify it:
```bash
curl http://192.168.1.200:8000/api/health
```

**Expected responses:**
```json
{"status": "ok"}  ← Daemon is running, this is the robot!
```
or
```json
{"detail":"Backend not running"}  ← Correct robot, but daemon needs to be started
```

**If it's not the robot:**
```
curl: (7) Failed to connect to 192.168.1.200 port 8000: Connection refused
```

#### How We Found It (Real Example)

In our setup:
1. Tried `ping reachy-mini.local` → Failed (mDNS blocked on Snap network)
2. Checked computer IP: `192.168.1.100` → Indicated we're on 192.168.x.x network
3. Scanned nearby subnet: `nmap -p 8000 192.168.1.0/24`
4. Found host at `192.168.1.200` with port 8000 open
5. Verified with `curl http://192.168.1.200:8000/api/health` → Got `{"detail":"Backend not running"}`
6. Started daemon: `curl -X POST "http://192.168.1.200:8000/api/daemon/start?wake_up=true"`
7. Confirmed: `curl http://192.168.1.200:8000/api/health` → Got `{"status": "ok"}`

**Your robot will likely be on a different IP** - follow the steps above to find yours.

### 4. Start the Robot Daemon

```bash
# Start daemon with servos engaged
curl -X POST "http://192.168.1.200:8000/api/daemon/start?wake_up=true"

# Verify it's running
curl http://192.168.1.200:8000/api/health
# Expected: {"status": "ok"}
```

### 5. Start the WebSocket Bridge (Real Robot)

```bash
cd /Users/agrancini/Snapchat/Dev/_websocket-examples/spectacles-reachy-mini-johannes

# Kill any existing processes on port 8001 (if bridge was previously running)
lsof -ti:8001 | xargs kill -9 2>/dev/null || true

# Start the bridge (replace IP with your robot's IP)
python3 websocket_bridge.py --daemon-url http://192.168.1.200:8000 --ws-port 8001
```

Replace `192.168.1.200` with your robot's actual IP address.

### 6. Configure Lens Studio for Real Robot

Update `Assets/Project/Scripts/DaemonInterface.ts` line 43:
```typescript
private static readonly COMPUTER_IP: string = "YOUR_COMPUTER_IP";  // e.g., "192.168.1.100"
```

Find your computer's IP with: `ifconfig | grep "inet " | grep -v 127.0.0.1`

Update `Assets/Project/Scripts/ReachyUIController.ts` line 27:
```typescript
private static readonly START_IN_SIMULATION_MODE: boolean = false;  // false = real robot
```

### 7. Open Lens Studio

1. Open `Spectacles.esproj` in Lens Studio
2. Press Play
3. Use the UI to control the physical robot

---

## Understanding the Two Modes

The robot operates in two completely different modes controlled by the tracking toggle switch:

**Idle Mode**: Plays a pre-recorded "attentive2" animation on loop. All UI parameters (sliders, wobble, presets) are ignored. The animation is a fixed sequence like a video file.

**Look-At Target Mode**: Real-time control where the robot tracks the AR target. When you toggle this ON:
1. The lookAtTarget prefab is instantiated at targetSpawnPosition
2. The target animates in (scales from 0 to full size)
3. Reachy starts tracking this target in real-time
4. All UI parameters work - smoothing speeds, wobble settings, movement limits, and presets affect how the robot moves
5. You can move the instantiated target anywhere in the scene and Reachy will follow
6. When you toggle back to Idle, the target is destroyed

To test presets or parameter changes, you must be in Look-At Target mode.

## UI Panels

**Panel 1 - Tracking Mode**
- Tracking toggle: Switch between Idle and Look-At Target
- Robot mode: Choose Simulation (localhost) or Real Robot (network IP)

**Panel 2 - Speed Controls**
- Head yaw/pitch speed, body follow speed, antenna speed, motion intensity
- Only affects Look-At Target mode

**Panel 3 - Movement Limits**
- Max yaw/pitch/antenna speeds per frame
- Only affects Look-At Target mode

**Panel 4 - Character/Wobble**
- Enable wobble, pitch/yaw/roll wobble, antenna movement, wobble speed
- Only affects Look-At Target mode

**Panel 5 - Presets**
- Robotic: Fast, precise, no wobble
- Natural: Balanced, medium wobble
- Expressive: Slow, high wobble, animated
- Only affects Look-At Target mode

## Project Structure

```
Assets/Project/Scripts/
├── DaemonInterface.ts         # WebSocket client
├── ReachyMiniController.ts    # Robot control logic
├── ReachyUIController.ts      # UI parameter mapping
└── ReachyUIManager.ts         # UI component management

websocket_bridge.py            # WebSocket to HTTP bridge
```

## Configuration

### Inspector Setup (Required)

**DaemonInterface Component:**
- internetModule: Assign InternetModule from Resources

**ReachyMiniController Component:**
- daemonInterface: Assign DaemonInterface component
- Reachy Position in AR Space:
  - reachyWorldPosition: Assign where Reachy exists in AR (typically SpectaclesCamera or a fixed anchor)
  - reachyHeadOffset: Offset from position to head center (default: 0, 15, 0 = 15cm above)
- Look-At Target Configuration:
  - targetSpawnPosition: SceneObject defining where to instantiate the target when entering Look-At mode
  - lookAtTarget: Prefab to instantiate as the target Reachy will follow (instantiated on toggle, destroyed when returning to Idle)

**ReachyUIController Component:**
- simulationUrl: `http://localhost:8000`
- realRobotUrl: `http://192.168.1.108:8000` (update IP as needed)
- startInSimulationMode: Check for simulation

### Switching Between Simulation and Real Robot

If you've already set up both simulation and real robot, you can switch between them:

1. **Stop the current bridge and start the new one:**
   ```bash
   # Kill any existing bridge processes on port 8001
   lsof -ti:8001 | xargs kill -9 2>/dev/null || true

   # For simulation
   python3 websocket_bridge.py --daemon-url http://localhost:8000 --ws-port 8001

   # For real robot (replace IP with your robot's IP)
   python3 websocket_bridge.py --daemon-url http://192.168.1.200:8000 --ws-port 8001
   ```

2. **Update TypeScript configuration** in `ReachyUIController.ts` line 27:
   ```typescript
   // For simulation
   private static readonly START_IN_SIMULATION_MODE: boolean = true;

   // For real robot
   private static readonly START_IN_SIMULATION_MODE: boolean = false;
   ```

4. **Restart Lens Studio** to reload the TypeScript changes

## Real Robot Setup (Physical Reachy Mini)

**Note:** For a quick setup guide, see [Quick Start - Real Robot](#quick-start---real-robot) above.

This section provides detailed information about real robot setup, including WiFi configuration, testing commands, and troubleshooting.

### Prerequisites

Install required Python dependencies:

```bash
# For WebSocket bridge
pip install aiohttp websockets

# Or using pip3
pip3 install aiohttp websockets
```

### First-Time WiFi Configuration

If this is your first time setting up the robot, you need to connect it to your WiFi network.

**For detailed setup instructions with screenshots, see the official guide:**
[Pollen Robotics - Getting Started (Step 2)](https://pollen-robotics-reachy-mini.hf.space/#/getting-started)

**Quick Steps:**

1. **Power on the robot** - Wait about 30 seconds for it to boot up

2. **Connect to robot's hotspot** - The robot creates a WiFi access point named `reachy-mini-ap`
   - SSID: `reachy-mini-ap`
   - Password: `reachy-mini`

3. **Configure WiFi** - Once connected to the hotspot, navigate to the configuration page:
   ```bash
   # Open in browser
   open http://10.0.0.1
   ```
   - Enter your WiFi network name (SSID) and password
   - Click "Connect"
   - The robot will reboot and connect to your network

4. **Find robot on your network** - After the robot connects to WiFi, find its IP address:
   ```bash
   # Option 1: Try mDNS hostname (often blocked on corporate networks like Snap)
   ping reachy-mini.local
   # If this fails with "cannot resolve", mDNS is disabled - use options below

   # Option 2: Check your router/network admin panel DHCP client list for "reachy-mini"

   # Option 3: Scan network range to find devices on port 8000
   # (Update IP range to match your network, e.g., 192.168.1.x, 192.168.1.x)
   nmap -p 8000 192.168.1.0/24

   # Option 4: Scan all devices on network, then test each
   nmap -sn 192.168.1.0/24

   # Option 5: If you found a potential IP, test it:
   curl http://192.168.1.200:8000/api/health
   # Should return: {"status": "ok"} or {"detail":"Backend not running"}
   ```

### Network Architecture

```
Spectacles (Lens Studio)
    ↓ WebSocket (ws://YOUR_COMPUTER_IP:8001/ws)
WebSocket Bridge (running on your computer)
    ↓ HTTP REST API (http://ROBOT_IP:8000)
Reachy Mini Daemon (running on robot)
```

**Important Notes:**
- Spectacles cannot connect to `localhost` - you must use your computer's actual network IP address
- Port **8000** is the default port for the Reachy Mini daemon (can be changed in daemon config)
- Port **8001** is what we use for the WebSocket bridge (chosen to avoid conflicts, can be any free port)

### Finding Your Computer's IP Address

```bash
# macOS/Linux - Find your local network IP
ifconfig | grep "inet " | grep -v 127.0.0.1

# Example output:
# inet 192.168.1.100 netmask 0xffffff00 broadcast 192.168.1.255
# Use the IP: 192.168.1.100
```

### Robot Initialization and Shutdown Commands

#### Initializing the Robot (Power On)

When you first power on the robot or after a reset, follow these steps:

```bash
# 1. Check if daemon is accessible (should return backend not running initially)
curl http://192.168.1.200:8000/api/health

# 2. Start the daemon with wake_up=true to initialize all servos
curl -X POST "http://192.168.1.200:8000/api/daemon/start?wake_up=true"

# Expected response:
# {"status": "ok", "message": "Daemon started"}

# 3. Verify daemon is now running
curl http://192.168.1.200:8000/api/health

# Expected response when ready:
# {"status": "ok"}

# 4. Optional: Check robot state to verify all joints are initialized
curl http://192.168.1.200:8000/api/state
```

**Start Options:**
```bash
# Start daemon WITHOUT waking up servos (compliant mode, motors off)
curl -X POST "http://192.168.1.200:8000/api/daemon/start"

# Start daemon WITH wake_up (stiff mode, motors engaged - recommended for control)
curl -X POST "http://192.168.1.200:8000/api/daemon/start?wake_up=true"
```

#### Stopping the Robot (Shutdown)

Before powering off or when done using the robot:

```bash
# 1. Stop all running moves first
curl http://192.168.1.200:8000/api/move/running

# Get UUIDs from response, then stop each:
curl -X POST -H "Content-Type: application/json" \
  -d '{"uuid":"UUID_FROM_ABOVE"}' \
  http://192.168.1.200:8000/api/move/stop

# 2. Stop the daemon (puts robot in compliant mode, motors off)
curl -X POST "http://192.168.1.200:8000/api/daemon/stop"

# Expected response:
# {"status": "ok", "message": "Daemon stopped"}

# 3. Verify daemon is stopped
curl http://192.168.1.200:8000/api/health

# Expected response:
# {"detail":"Backend not running"}
```

#### Emergency Stop

If the robot is behaving unexpectedly:

```bash
# Immediately stop all moves
curl -X POST "http://192.168.1.200:8000/api/move/stop_all"

# Then stop the daemon
curl -X POST "http://192.168.1.200:8000/api/daemon/stop"
```

#### Checking Robot Status

```bash
# Check if daemon is running
curl http://192.168.1.200:8000/api/health

# Check running moves
curl http://192.168.1.200:8000/api/move/running

# Get full robot state (joint positions, velocities, temperatures)
curl http://192.168.1.200:8000/api/state

# Check specific joint (example: head_yaw)
curl http://192.168.1.200:8000/api/joints/head_yaw
```

**Note**: If you get `{"detail":"Backend not running"}` from the health check, the daemon needs to be started with the initialization commands above.

### Updating TypeScript Configuration

You must hardcode your computer's IP address in the TypeScript files so Spectacles can connect:

**File: `Assets/Project/Scripts/DaemonInterface.ts`**

Update line 43 with your computer's IP:
```typescript
// IMPORTANT: Update this IP to match your computer's IP address on the network
// Run: ifconfig | grep "inet " | grep -v 127.0.0.1
private static readonly COMPUTER_IP: string = "192.168.1.100";  // ← Update this
```

**File: `Assets/Project/Scripts/ReachyUIController.ts`**

The URLs are already set to use the bridge (localhost from your computer's perspective):
```typescript
private static readonly SIMULATION_URL: string = "http://localhost:8000";
private static readonly REAL_ROBOT_URL: string = "http://localhost:8000";  // Bridge forwards to robot
private static readonly START_IN_SIMULATION_MODE: boolean = false;  // false = real robot
```

### Starting the WebSocket Bridge

Start the bridge on your computer, pointing it to your robot's IP:

```bash
cd /Users/agrancini/Snapchat/Dev/_websocket-examples/spectacles-reachy-mini-johannes

# Start bridge connected to real robot
python3 websocket_bridge.py --daemon-url http://192.168.1.200:8000 --ws-port 8001

# With debug logging
python3 websocket_bridge.py --daemon-url http://192.168.1.200:8000 --ws-port 8001 --debug
```

The bridge will listen on `ws://0.0.0.0:8001/ws` and forward commands to the robot at `http://192.168.1.200:8000`.

### Testing with curl Commands

Test the robot directly via HTTP REST API before using Spectacles:

#### 1. Health Check
```bash
curl http://192.168.1.200:8000/api/health
# Expected: {"status": "ok"}
```

#### 2. Start/Stop Daemon
```bash
# Start daemon
curl -X POST "http://192.168.1.200:8000/api/daemon/start?wake_up=true"

# Stop daemon
curl -X POST "http://192.168.1.200:8000/api/daemon/stop"
```

#### 3. List Available Emotions (Recorded Moves)
```bash
# List all emotions in the library
curl "http://192.168.1.200:8000/api/move/recorded-move-datasets/list/pollen-robotics%2Freachy-mini-emotions-library"

# Response includes: attentive1, attentive2, determined, dubious, happy, laughing1, laughing2, sad, surprised
```

#### 4. Play Emotions
```bash
# Play "attentive2" emotion (robot looks attentive)
curl -X POST "http://192.168.1.200:8000/api/move/play/recorded-move-dataset/pollen-robotics%2Freachy-mini-emotions-library/attentive2"

# Play "laughing1" emotion
curl -X POST "http://192.168.1.200:8000/api/move/play/recorded-move-dataset/pollen-robotics%2Freachy-mini-emotions-library/laughing1"

# Play "happy" emotion
curl -X POST "http://192.168.1.200:8000/api/move/play/recorded-move-dataset/pollen-robotics%2Freachy-mini-emotions-library/happy"

# Play "dubious" emotion
curl -X POST "http://192.168.1.200:8000/api/move/play/recorded-move-dataset/pollen-robotics%2Freachy-mini-emotions-library/dubious"
```

Each play command returns a UUID you can use to stop the move.

#### 5. Get Running Moves
```bash
# List all currently running moves
curl http://192.168.1.200:8000/api/move/running

# Example response: {"moves": [{"uuid": "abc123..."}]}
```

#### 6. Stop a Move
```bash
# Stop a specific move by UUID
curl -X POST -H "Content-Type: application/json" \
  -d '{"uuid":"abc123-def456-ghi789"}' \
  http://192.168.1.200:8000/api/move/stop

# Note: Replace abc123-def456-ghi789 with actual UUID from running moves
```

#### 7. Goto Command (Interpolated Movement)
```bash
# Move head to neutral position with smooth interpolation
curl -X POST -H "Content-Type: application/json" \
  -d '{
    "head_pose": {"x": 0, "y": 0, "z": 0, "roll": 0, "pitch": 0, "yaw": 0},
    "body_yaw": 0,
    "duration": 1.0,
    "interpolation": "minjerk"
  }' \
  http://192.168.1.200:8000/api/move/goto

# Returns: {"uuid": "...", "status": "ok"}
```

#### 8. Goto with Custom Pose
```bash
# Look to the right (positive yaw)
curl -X POST -H "Content-Type: application/json" \
  -d '{
    "head_pose": {"x": 0, "y": 0, "z": 0, "roll": 0, "pitch": 0, "yaw": 0.5},
    "body_yaw": 0.3,
    "duration": 0.8,
    "interpolation": "minjerk"
  }' \
  http://192.168.1.200:8000/api/move/goto
```

#### 9. Set Target (Real-Time Tracking)
```bash
# Set immediate target pose (no interpolation, for 60fps tracking)
curl -X POST -H "Content-Type: application/json" \
  -d '{
    "head_pose": {"x": 0, "y": 0, "z": 0, "roll": 0, "pitch": 0.1, "yaw": 0.2},
    "body_yaw": 0.1,
    "antennas": [0.2, -0.2]
  }' \
  http://192.168.1.200:8000/api/move/set_target
```

#### 10. Play Audio on Robot
```bash
# Play an audio file (if available on robot)
curl -X POST -H "Content-Type: application/json" \
  -d '{"file_path": "/path/to/audio.wav"}' \
  http://192.168.1.200:8000/api/audio/play
```

#### 11. Check Robot State
```bash
# Get full robot state (joint positions, velocities, etc.)
curl http://192.168.1.200:8000/api/state

# Returns detailed state information about all joints
```

#### 12. List All Recorded Move Datasets
```bash
# List available datasets (returns Hugging Face dataset names)
curl http://192.168.1.200:8000/api/move/recorded-move-datasets/list
```

### Testing with Python WebSocket Client

Test the WebSocket bridge before using Spectacles:

Create `/tmp/test_bridge.py`:
```python
import asyncio
import json
import websockets

async def test():
    uri = 'ws://localhost:8001/ws'
    async with websockets.connect(uri) as ws:
        # Test play emotion
        msg = {
            'type': 'play_recorded_move',
            'dataset_name': 'pollen-robotics/reachy-mini-emotions-library',
            'move_name': 'laughing1',
            '_id': 1
        }
        print(f"Sending: {msg}")
        await ws.send(json.dumps(msg))
        response = await ws.recv()
        print(f"Response: {response}")

asyncio.run(test())
```

Run the test:
```bash
python3 /tmp/test_bridge.py
```

Expected output:
```
Sending: {'type': 'play_recorded_move', 'dataset_name': 'pollen-robotics/reachy-mini-emotions-library', 'move_name': 'laughing1', '_id': 1}
Response: {"status": "ok", "uuid": "...", "_id": 1}
```

### Complete Setup Checklist

- [ ] Robot powered on and connected to WiFi
- [ ] Found robot IP address (e.g., `192.168.1.200`)
- [ ] Found computer IP address (e.g., `192.168.1.100`)
- [ ] Updated `COMPUTER_IP` in `DaemonInterface.ts`
- [ ] Installed Python dependencies: `pip install aiohttp websockets`
- [ ] Started robot daemon: `curl -X POST "http://ROBOT_IP:8000/api/daemon/start?wake_up=true"`
- [ ] Tested robot with curl: `curl http://ROBOT_IP:8000/api/health`
- [ ] Started WebSocket bridge: `python3 websocket_bridge.py --daemon-url http://ROBOT_IP:8000 --ws-port 8001`
- [ ] Tested bridge with Python WebSocket client
- [ ] Opened Lens Studio project and pressed Play
- [ ] Robot responds to Spectacles UI controls

### Known Issues & Differences from Official Guide

This section documents issues we encountered that differ from the official Pollen Robotics documentation.

#### Dashboard Shows Blank Page

**Issue:** The official guide mentions accessing a dashboard at `http://reachy-mini.local:8000/`, but navigating to this URL shows a blank page instead of the expected dashboard interface.

**What we found:**
```bash
# This doesn't show the dashboard (blank page):
curl http://192.168.1.200:8000/
curl http://reachy-mini.local:8000/

# But the API endpoints work fine:
curl http://192.168.1.200:8000/api/health
curl http://192.168.1.200:8000/api/state
```

**Workaround:** Use the REST API endpoints directly via curl commands (see "Testing with curl Commands" section). All robot functionality works through the API even though the web dashboard doesn't render.

#### mDNS Hostname Doesn't Resolve

**Issue:** `reachy-mini.local` hostname doesn't resolve on many networks, particularly corporate networks like Snap's network.

**Error:**
```bash
$ ping reachy-mini.local
ping: cannot resolve reachy-mini.local: Unknown host
```

**Why:** mDNS (Multicast DNS) is often disabled on enterprise networks for security reasons.

**Workaround:** Use the robot's IP address directly instead of the `.local` hostname:
- Find IP: `nmap -p 8000 192.168.1.0/24` (update network range)
- Use IP directly: `curl http://192.168.1.200:8000/api/health`

#### Daemon Not Running on First Boot

**Issue:** When the robot is first powered on or assembled, the daemon is not automatically running. API calls return `{"detail":"Backend not running"}`.

**Solution:** Manually start the daemon:
```bash
curl -X POST "http://192.168.1.200:8000/api/daemon/start?wake_up=true"
```

This initializes the servos and starts the daemon. See "Robot Initialization and Shutdown Commands" section for details.

#### Spectacles Cannot Connect to localhost

**Issue:** Snap Spectacles running Lens Studio projects cannot make HTTP requests to `localhost` or `127.0.0.1` - they can only connect to network IP addresses.

**Why:** Spectacles run in a sandboxed environment where localhost refers to the device itself, not your development computer.

**Solution:** This is why we use the WebSocket bridge architecture:
1. Update `COMPUTER_IP` in `DaemonInterface.ts` to your computer's network IP (e.g., `192.168.1.100`)
2. Run the bridge on your computer: `python3 websocket_bridge.py --daemon-url http://ROBOT_IP:8000 --ws-port 8001`
3. Spectacles connects to `ws://YOUR_COMPUTER_IP:8001/ws`
4. Bridge forwards commands to robot at `http://ROBOT_IP:8000`

#### Lens Studio Performance Issues

**Issue:** Lens Studio can crash or become unresponsive if you use tight async loops checking connection status at 60fps.

**What caused it:** Original code had `waitForReady()` method being called every frame:
```typescript
// DON'T DO THIS - causes CPU spike and crashes:
async waitForReady() {
    while (!this.isConnected) {
        await new Promise(resolve => setTimeout(resolve, 100));
    }
}
```

**Solution:** Use simple boolean checks with graceful degradation:
```typescript
// Do this instead:
if (!DaemonInterface.isReady()) {
    return; // Skip this frame, try again next frame
}
```

See `DaemonInterface.ts` and `ReachyMiniController.ts` for the corrected implementation.

### Common Issues

**Port 8001 already in use:**
```
OSError: [Errno 48] error while attempting to bind on address ('0.0.0.0', 8001): address already in use
```
- A previous bridge process is still running
- Kill it with: `lsof -ti:8001 | xargs kill -9 2>/dev/null || true`
- Then start the bridge again

**"Backend not running" error:**
- Start the daemon: `curl -X POST "http://ROBOT_IP:8000/api/daemon/start?wake_up=true"`

**"Cannot resolve reachy-mini.local" (mDNS not working):**
- mDNS is often disabled on corporate networks (like Snap's network)
- This is normal - use IP address directly instead
- Find robot IP using: `nmap -p 8000 192.168.1.0/24` (update network range)
- Or check your router's DHCP client list for "reachy-mini"
- Once found, use IP directly: `curl http://192.168.1.200:8000/api/health`

**Spectacles can't connect to bridge:**
- Verify `COMPUTER_IP` in `DaemonInterface.ts` matches your actual network IP
- Don't use `localhost` or `127.0.0.1` - use your network IP (e.g., `192.168.1.100`)

**Robot not moving:**
- Check all three layers: Spectacles → Bridge → Robot
- Test each layer independently with curl/Python commands
- Verify network connectivity: `ping ROBOT_IP` (use IP, not .local hostname)

**Bridge connection errors:**
- Ensure bridge is running and listening on port 8001
- Check firewall settings allow connections on port 8001
- Verify robot is reachable: `curl http://ROBOT_IP:8000/api/health`

## Troubleshooting

### Robot Not Moving

Check all three are running:
```bash
# Terminal 1: Daemon
mjpython -m reachy_mini.daemon.app.main --sim --scene minimal

# Terminal 2: Bridge
python3 websocket_bridge.py --debug

# Terminal 3: Test connection
curl http://localhost:8001/health
```

Expected response: `{"status": "ok", "daemon_url": "http://localhost:8000"}`

### WebSocket Connection Issues

In Lens Studio Logger, if you see "WebSocket closed":
- Verify bridge is running
- Check bridge logs for errors
- Ensure daemon is running on port 8000

### Robot Not Tracking

If robot doesn't follow the target:
- Verify reachyWorldPosition is assigned (where Reachy is in AR space)
- Verify targetSpawnPosition is assigned (where target is instantiated when toggled)
- Verify lookAtTarget prefab is assigned (the prefab to instantiate)
- Make sure you're in Look-At Target mode (toggle switch ON)
- Check Logger for "Instantiated lookAtTarget at targetSpawnPosition" message
- Check if the target appears in the scene hierarchy when toggled ON
- Try moving the instantiated target manually in the scene to test tracking

### Parameters Not Working

Remember: All parameter changes only work in Look-At Target mode. If in Idle mode, the pre-recorded animation overrides everything.

### Cache Errors

```bash
rm -rf Cache/
```

Reopen Lens Studio to rebuild.

## WebSocket Bridge

The bridge is required because Spectacles cannot access localhost via HTTP. Architecture:

```
Spectacles (Lens Studio)
    ↓ WebSocket (ws://localhost:8001/ws)
WebSocket Bridge (Python)
    ↓ HTTP REST API (http://localhost:8000)
Reachy Mini Daemon
```

Security note: The bridge runs in insecure mode (ws://) for local development only. For production, deploy on a server with SSL/TLS and use wss://.

### Protocol

The bridge accepts JSON messages:

**Health Check:**
```json
{"type": "health"}
```

**Set Target (60fps tracking):**
```json
{
  "type": "set_target",
  "head_pose": {"x": 0, "y": 0, "z": 0, "roll": 0, "pitch": 0, "yaw": 0},
  "body_yaw": 0,
  "antennas": [0, 0]
}
```

**Goto (interpolated movement):**
```json
{
  "type": "goto",
  "head_pose": {"x": 0, "y": 0, "z": 0, "roll": 0, "pitch": 0, "yaw": 0},
  "body_yaw": 0,
  "duration": 0.5,
  "interpolation": "minjerk"
}
```

**Play Recorded Move:**
```json
{
  "type": "play_recorded_move",
  "dataset_name": "pollen-robotics/reachy-mini-emotions-library",
  "move_name": "attentive2"
}
```

See `websocket_bridge.py` for full protocol details.

## Testing

```bash
# Test WebSocket bridge
python3 test_websocket.py

# Test with custom URL
python3 test_websocket.py --url ws://ROBOT_IP:8001/ws
```

## Resources

- [Reachy Mini Documentation](https://github.com/pollen-robotics/reachy_mini)
- [Lens Studio Documentation](https://docs.snap.com/lens-studio)
- [Spectacles UI Kit](https://github.com/Snapchat/SpectaclesUIKit)
