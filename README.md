# Reachy Mini Spectacles Control

Control a Reachy Mini robot from Snap Spectacles using AR. This Lens Studio project connects to the Reachy Mini daemon via WebSocket.

## Quick Start

### 1. Install Dependencies

```bash
pip install aiohttp
```

### 2. Start the Reachy Mini Daemon

```bash
cd ~/reachy_mini
mjpython -m reachy_mini.daemon.app.main --sim --scene minimal
```

This starts the daemon on `http://localhost:8000` and opens a MuJoCo simulation window.

### 3. Start the WebSocket Bridge

```bash
cd /Users/agrancini/Snapchat/Dev/_websocket-examples/spectacles-reachy-mini-johannes
python3 websocket_bridge.py
```

This starts the bridge on `ws://localhost:8001/ws` that forwards WebSocket messages to the daemon.

Bridge options:
```bash
# Connect to real robot
python3 websocket_bridge.py --daemon-url http://192.168.1.108:8000

# Enable debug logging
python3 websocket_bridge.py --debug

# Use different port
python3 websocket_bridge.py --ws-port 9001
```

### 4. Open Lens Studio

1. Open `Spectacles.esproj` in Lens Studio
2. Press Play
3. Use the UI to control the robot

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

### Connecting to Real Robot

1. Find robot IP on your network
2. Update realRobotUrl in ReachyUIController Inspector
3. Start bridge: `python3 websocket_bridge.py --daemon-url http://ROBOT_IP:8000`
4. Toggle robot mode switch in UI Panel 1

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
