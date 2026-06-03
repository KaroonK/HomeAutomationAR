# VITURE XR + Home Assistant Gesture Control — Project Context

## Hardware
- **VITURE Luma Ultra** — XR glasses with optical passthrough, front RGB camera, dual side grayscale stereo cameras (6DoF tracking), connects to Neckband via proprietary cable (NOT USB-C — Neckband USB-C port remains free)
- **VITURE Pro Neckband** — Android host (12GB RAM, Snapdragon), runs the app, WiFi for Home Assistant API, USB-C free for charging during dev
- **Smart devices (any room)** — any Home Assistant-connected device: SwitchBot Curtain 3, Govee floor lamp, Hisense Canvas TV, Apple TV, etc.

## Goal
Unity AR app running on Neckband: glance at the curtain → world snaps → floating control panels appear on all devices in the room → control any of them via hand gestures. No phone needed, fully self-contained.

Devices do not need to be visually detected at runtime. The curtain grommet row is the room anchor — once it is found, all other device panels appear at their pre-mapped positions automatically.

---

## Dev Environment
- **Language/Engine:** Unity 2022 LTS, Android target, ARM64, min API 26
- **SDK:** VITURE Unity XR SDK (`com.viture.xr`)
- **Deploy:** Wireless ADB over WiFi (Neckband + desktop on same network)
  - Enable: Settings → About Neckband → Build number (×7) → Developer Options → Wireless Debugging
  - Note: can't accept wireless debug prompt while in SpaceWalker/hand tracking mode — use VITURE Neckband Remote app or physical bottom-left button to switch to Android mode first
- **Charging during dev:** USB-C to wall charger while Luma Ultra connected via its own cable — fully parallel, no conflict
- **Iteration:** Unity incremental/patch build → ADB push → test on Neckband. First build slow, subsequent ~30–60s

---

## VITURE Unity SDK — Key APIs

### `VitureXR.Camera.RGB`
Front-facing RGB camera on Luma Ultra.
```csharp
if (VitureXR.Camera.RGB.isSupported)
    VitureXR.Camera.RGB.Start(); // or Start(1280, 720)

VitureXR.Camera.RGB.frameAvailable += OnFrameAvailable;

void OnFrameAvailable(long timestampNs) {
    int texId = VitureXR.Camera.RGB.GetNativeTextureId();
    // texId is an OES texture — needs samplerExternalOES shader, not standard sampler2D
    // Do NOT use TextureFormat.RGBA32 naively — test format with Neckband GL context
}

void OnDisable() {
    VitureXR.Camera.RGB.frameAvailable -= OnFrameAvailable;
    VitureXR.Camera.RGB.Stop(); // also auto-called on pause/focus loss
}
```
- `GetSupportedResolutions()` → `Vector2Int[]`
- `GetDefaultResolution()` → likely 1920×1080
- Resolution change: must `Stop()` then `Start(w, h)`
- Cannot change resolution during First-Person Recording

### `VitureXR.HeadTracking`
```csharp
VitureXR.HeadTracking.GetHeadTrackingCapability(); // → SixDoF on Luma Ultra
VitureXR.HeadTracking.SetWorldOrigin();            // set current pose as origin (yaw only)
VitureXR.HeadTracking.SetWorldOrigin(position, rotation); // explicit pose
VitureXR.HeadTracking.Reset();                     // full re-init, ~1s stall, use sparingly
```
- 6DoF = rotation + position in meters
- Only yaw applied on SetWorldOrigin (pitch/roll remain gravity-anchored)

### `VitureXR.Hand Tracking`
- Integrated with Unity XRI / XR Hands subsystem
- Built-in gestures + custom gesture support
- Skeletal hand tracking, 21 landmarks
- Subscribe via standard `XRHand` subsystem events

### `VitureXR.Rendering`
```csharp
VitureXR.Rendering.SetHalfFrameRate(true);   // 90→45fps, saves battery
VitureXR.Rendering.SetTimeWarpOnlyMode(true); // testing only
```

---

## Carina Native SDK (C) — Luma Ultra Specific
Lower-level access via `viture_device_carina.h`. Use via Unity Native Plugin (`.so`) if needed.

### 6DoF Pose Polling
```c
// pose = [px, py, pz, qw, qx, qy, qz] — position in meters, OpenGL Y-up right-handed
float pose[7];
int pose_status; // 0=stable, 1=unstable
xr_device_provider_get_gl_pose_carina(handle, pose, 16e6, &pose_status);
// 16e6 ns = 16ms pose prediction (render latency compensation)
```
- Poll at 120Hz (8ms sleep) for smooth tracking
- `pose_status=1` (unstable) briefly after startup or sudden movement — render normally, optionally show indicator

### Recentering
```c
// Lightweight — use for normal recentering
xr_device_provider_reset_origin_carina(handle, pose); // anchors to current position+yaw

// Heavyweight — only if tracking irrecoverably lost
xr_device_provider_reset_pose_carina(handle); // full VIO re-init, interrupts tracking
```

### Stereo Camera Callback
```c
xr_device_provider_register_callbacks_carina(
    handle,
    NULL,            // pose callback (25Hz) — usually unneeded
    NULL,            // vsync timestamp
    NULL,            // raw IMU [ax,ay,az,gx,gy,gz]
    on_carina_camera // stereo 8-bit grayscale frames from SIDE cameras
);
```
- Side grayscale cameras = what the internal SLAM engine uses
- Raw frames exposed → feed into ORB-SLAM3 for apartment mapping
- Separate from front RGB camera

---

## Localization

### Model

Two mechanisms work together:

**WiFi RSSI — room identification**
RSSI from all visible access points is fingerprinted once per room during setup. On launch a scan identifies which room the user is in and loads that room's device map. No BLE, no beacons, no special hardware beyond the existing WiFi network.

**Visual alignment — world snap**
VIO tracks precise relative movement but starts without knowing its absolute position in the room. A single glance at a pre-registered visual reference (the curtain grommet row) aligns the VIO coordinate system to the room's world coordinates. All device panels snap into their correct positions at that moment.

This step is natural rather than deliberate — the curtain is the first device you'd look at anyway.

**VITURE 6DoF VIO — continuous tracking**
Once aligned, VIO runs at sub-centimetre precision for the rest of the session. No further scans or re-alignment needed unless significant drift accumulates.

### Runtime Flow

```
Launch app
  → WiFi scan (< 1 second) → room identified → room's device map loaded
  → Glance at curtain → grommet detection fires → world aligns → all panels appear
  → VIO tracks continuously from that point
```

### Setup Flow (one-time per room)

1. Enter setup mode in the room
2. Look at the curtain — grommet detection fires, sets the room origin
3. Look at each device — a placement reticle follows your gaze
4. Pinch to drop an anchor, label it, link to a Home Assistant entity ID
5. Record WiFi fingerprint for this room
6. Save to JSON on the Neckband

Total setup time per room: ~5 minutes.

### Anchor Data (saved per room)

Each room file stores the WiFi RSSI fingerprint and a list of device anchors. Each anchor has a 3D position relative to the room origin, a panel offset, an HA entity ID, and a display label. Stored as JSON on the Neckband, not in source.

---

## Home Assistant Integration

All device control goes through Home Assistant's REST API. No SwitchBot Hub 2 or direct LAN API.

```csharp
IEnumerator SetCurtainPosition(string entityId, int position) {
    // position: 0=closed, 100=open
    var url = $"http://{haHost}:8123/api/services/cover/set_cover_position";
    var body = JsonUtility.ToJson(new {
        entity_id = entityId,  // e.g. "cover.living_room_curtain"
        position = position
    });
    using var req = new UnityWebRequest(url, "POST");
    req.uploadHandler = new UploadHandlerRaw(Encoding.UTF8.GetBytes(body));
    req.downloadHandler = new DownloadHandlerBuffer();
    req.SetRequestHeader("Content-Type", "application/json");
    req.SetRequestHeader("Authorization", $"Bearer {haToken}"); // long-lived access token
    yield return req.SendWebRequest();
}
```

- `haHost` and `haToken` stored in a local config file on the Neckband (not in source)
- SwitchBot Curtain 3 exposes `cover.*` entities in HA with full position support

### Gesture → Command Mapping
| Gesture | HA Service Call |
|---|---|
| Pinch + pull right | `cover.open_cover` |
| Pinch + pull left | `cover.close_cover` |
| Pinch + drag (continuous) | `cover.set_cover_position` mapped to hand travel |
| Open palm hold | `cover.stop_cover` |

Continuous drag → real-time curtain position is the most compelling interaction.

---

## Build Order

### Phase 1 — MVP (1–2 weeks)
1. Unity project + VITURE SDK configured
2. RGB passthrough background rendering (OES shader)
3. Hand tracking + pinch gesture detection
4. Grommet detection → `SetWorldOrigin()` world alignment
5. Hardcoded single-room device map (curtain + lamp at fixed positions), no setup mode yet
6. Pinch gesture on panel → Home Assistant REST API → device responds
7. **Milestone:** glance at curtain, panels appear, gesture controls devices

### Phase 2 — WiFi + Setup Mode (1–2 weeks)
8. WiFi RSSI fingerprinting → automatic room identification on launch
9. Setup mode: look at curtain to set origin, drop anchors per device, label, link HA entity, save WiFi fingerprint
10. Anchor save/load JSON system
11. **Milestone:** fully self-configuring, walk into any room and it just works

### Phase 3 — Full Apartment (1 week)
12. Multi-room support, all devices
13. **Milestone:** whole apartment covered

---

## Starting Claude Code Prompt
```
Create a Unity 2022 LTS project targeting Android (ARM64, min API 26) 
for VITURE Neckband Pro + Luma Ultra glasses.

Configure:
- XR Plugin Management with VITURE XR plugin
- Android camera permission enabled in VITURE XR settings
- IL2CPP scripting backend

Create a scene with:
- RGB passthrough background using VitureXR.Camera.RGB with OES texture shader
- Hand tracking via XR Hands subsystem, log pinch gesture detected
- Box collider tagged "SwitchBotCurtain" at position (0, 0, 2) as placeholder
- Gaze raycast: when looking at collider, activate a world-space Canvas UI panel
- On pinch gesture while panel active: log "Home Assistant command fired"

No HA API integration yet — just the gesture detection and UI trigger.
```

---

## Key Gotchas

**VITURE SDK**
- OES texture from `GetNativeTextureId()` needs custom shader (`samplerExternalOES`) — standard Unity shaders won't work
- Wireless debug prompt can't be clicked in SpaceWalker mode — switch to Android mode first
- `SetWorldOrigin()` only applies yaw, never pitch/roll
- `Reset()` on HeadTracking causes ~1s stall — don't call frequently
- First-Person Recording locks to default camera resolution

**WiFi / BLE**
- WiFi RSSI is noisy — fingerprinting needs 5–10 samples per position averaged, not a single reading
- BLE RSSI varies with body occlusion (hand, body between glasses and device) — triangulate from 3+ devices to average out
- Some devices (Apple TV) only advertise BLE when HomeKit is active — verify discovery before relying on them as BLE beacons
- Neckband needs `ACCESS_FINE_LOCATION` permission for WiFi RSSI scans on Android 12+ (Android requirement, not optional)
- BLE and WiFi scanning drains battery — scan on room entry, then rely on VIO; rescan only on drift detection

**Home Assistant**
- Long-lived access token must be generated from your HA profile page and stored in a local config file on the Neckband, never in source
