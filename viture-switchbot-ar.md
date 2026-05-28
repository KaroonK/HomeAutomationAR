# VITURE XR + SwitchBot Gesture Control — Project Context

## Hardware
- **VITURE Luma Ultra** — XR glasses with optical passthrough, front RGB camera, dual side grayscale stereo cameras (6DoF tracking), connects to Neckband via proprietary cable (NOT USB-C — Neckband USB-C port remains free)
- **VITURE Pro Neckband** — Android host (12GB RAM, Snapdragon), runs the app, WiFi for SwitchBot API, USB-C free for charging during dev
- **SwitchBot Curtain 3** — target device, supports `setPosition` 0–100 integer (not just open/close binary)
- **SwitchBot Hub 2** — enables LAN API (~50ms vs ~300ms cloud)

## Goal
Unity AR app running on Neckband: look at a physical device (curtain, lamp, etc.) → floating control panel appears → control it via hand gestures. No phone needed, fully self-contained.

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

### `VitureXR.Capture`
- First-person mixed reality recording (virtual + RGB layers)
- View sharing to mobile device over LAN
- `SendTrackedMarkerPose(position, rotation)` — send ArUco/QR marker pose to mobile for alignment
- **Not useful for apartment mapping** — capture/recording only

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
- Raw frames exposed → can feed into ORB-SLAM3 for custom apartment mapping
- Separate from front RGB camera

---

## Spatial Anchoring Strategy

### V1 — Manual Anchors (build this first)
No SLAM, no native plugin, works today.

```csharp
// Gaze raycast → show control panel
void Update() {
    Ray ray = new Ray(Camera.main.transform.position, Camera.main.transform.forward);
    if (Physics.Raycast(ray, out RaycastHit hit, 3f)) {
        if (hit.collider.CompareTag("SwitchBotCurtain")) {
            curtainUI.SetActive(true);
            curtainUI.transform.position = hit.point + Vector3.up * 0.3f;
        }
    } else {
        curtainUI.SetActive(false);
    }
}
```

**Per-room calibration flow:**
1. Printed ArUco/QR marker on wall in each room (permanent sticker)
2. App detects marker via RGB camera (OpenCV/ZXing) on launch
3. Calls `SetWorldOrigin()` based on marker pose → all saved anchors re-align
4. Anchor positions saved to JSON on Neckband storage

**Anchor placement (one-time setup per device):**
- Enter setup mode → look at device → gesture to drop anchor → label it → save
- Loads automatically every subsequent launch after marker re-localization

**Accuracy:** ~10–20cm depending on calibration. Fine for curtains (2m wide). May matter for smaller devices (light switches).

### V2 — SLAM Mapping (add later if needed)
Requires Unity Native Plugin wrapping ORB-SLAM3 compiled for Android ARM64.

**What it adds:**
- Auto re-localization anywhere in apartment, any orientation, no calibration gesture
- Continuous tracking across rooms seamlessly
- ~2–3cm anchor accuracy
- One persistent map for entire apartment

**What it costs:**
- Android NDK + CMake toolchain setup
- OpenCV for Android (ORB-SLAM3 dependency)
- JNI/C++ bridge → Unity `[DllImport]`
- Map serialization
- Estimated: 1–2 days of setup/debugging even with Claude Code

**When SLAM is worth it:** 3+ rooms, no tolerance for calibration step, sub-5cm accuracy needed.
**When it's not:** 1–2 rooms, curtain-sized targets, you're fine doing a 2s calibration on launch.

---

## SwitchBot Integration

### LAN API (preferred, ~50ms)
Requires Hub 2 on same WiFi as Neckband.
```csharp
IEnumerator SetCurtainPosition(string deviceId, int position) {
    // position: 0=closed, 100=open
    var url = $"http://{hubIP}/devices/{deviceId}/commands";
    // Auth: HMAC-SHA256 with token + secret (SwitchBot v1.1)
    var body = JsonUtility.ToJson(new { command = "setPosition", parameter = position });
    using var req = new UnityWebRequest(url, "POST");
    req.uploadHandler = new UploadHandlerRaw(Encoding.UTF8.GetBytes(body));
    req.downloadHandler = new DownloadHandlerBuffer();
    req.SetRequestHeader("Content-Type", "application/json");
    // set auth headers
    yield return req.SendWebRequest();
}
```

### Gesture → Command Mapping
| Gesture | Command |
|---|---|
| Pinch + pull right | Open (setPosition 100) |
| Pinch + pull left | Close (setPosition 0) |
| Pinch + drag (continuous) | setPosition mapped to hand travel distance |
| Open palm hold | Stop |

Continuous drag → real-time curtain position is the most compelling interaction — hand movement directly drives curtain position.

---

## Build Order (Recommended)

### Phase 1 — Weekend, Claude Code
1. Unity project + VITURE SDK configured
2. RGB passthrough background rendering (OES shader)
3. Hand tracking + basic gesture detection (pinch)
4. Hardcoded curtain anchor in office
5. Pinch → SwitchBot LAN API → curtain moves
6. **Milestone:** gesture controls curtain in office

### Phase 2 — Next sessions
7. ArUco marker detection via RGB camera (OpenCV Unity plugin or ZXing)
8. `SetWorldOrigin()` on marker detection → auto re-localization
9. Anchor save/load JSON system
10. Setup mode (look at device → gesture → place anchor → label)
11. Add remaining rooms (same code, just more anchors)
12. **Milestone:** full apartment, all SwitchBot devices, auto re-localization

### Phase 3 — Optional
13. ORB-SLAM3 native plugin if manual calibration becomes annoying
14. Dense mapping / occlusion if desired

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
- On pinch gesture while panel active: log "SwitchBot command fired"

No SwitchBot API integration yet — just the gesture detection and UI trigger.
```

---

## Key Gotchas
- OES texture from `GetNativeTextureId()` needs custom shader (`samplerExternalOES`) — standard Unity shaders won't work
- Wireless debug prompt can't be clicked in SpaceWalker mode — switch to Android mode first
- `SetWorldOrigin()` only applies yaw, never pitch/roll
- `Reset()` on HeadTracking causes ~1s stall — don't call frequently
- SwitchBot v1.1 API requires HMAC-SHA256 auth — not just a token header
- ORB-SLAM3 needs OpenCV as dependency — compile both for Android ARM64 with same NDK version
- Map in your typical lighting — SLAM feature points shift with major lighting changes
- First-Person Recording locks to default camera resolution — can't use custom res during recording
