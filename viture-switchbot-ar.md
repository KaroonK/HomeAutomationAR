# VITURE XR + Home Assistant Gesture Control — Project Context

## Hardware
- **VITURE Luma Ultra** — XR glasses with optical passthrough, front RGB camera, dual side grayscale stereo cameras (6DoF tracking), connects to Neckband via proprietary cable (NOT USB-C — Neckband USB-C port remains free)
- **VITURE Pro Neckband** — Android host (12GB RAM, Snapdragon), runs the app, WiFi for Home Assistant API, USB-C free for charging during dev
- **SwitchBot Curtain 3** — grommet-style curtain, controlled via Home Assistant (`cover.set_cover_position`, position 0–100)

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

---

## Spatial Anchoring — Lazy Re-localization

No SLAM, no native plugins. VITURE's internal VIO handles per-session 6DoF tracking. Re-localization corrects drift on demand by detecting pre-registered visual anchors in the room.

### How It Works

**Setup (once per room):**
1. User looks at each anchor point → capture ORB feature descriptors from RGB camera frame
2. Record the anchor's 3D position in VITURE space
3. Save descriptors + position to JSON on-device

**Runtime:**
1. Gaze ray enters an anchor's registered region
2. Run ORB feature matching on that camera crop
3. If match confidence exceeds threshold → `solvePnP` → recover camera pose → `SetWorldOrigin()`
4. All AR panels snap to corrected positions

Re-localization happens automatically as a side effect of looking at devices to control them — zero extra user steps.

### Good Anchors

Feature-rich, static, high-contrast surfaces with known or measurable geometry:

| Anchor | Notes |
|---|---|
| **Grommet curtain row** | Metallic circles, evenly spaced, measurable diameter/spacing — use Hough circle detection |
| Door frame | Sharp corners, always present |
| Power outlet | Standardized size gives free scale reference |
| Picture frame | Distinctive, feature-rich edges |
| Window frame | Strong edges |

Avoid: plain walls, curtain fabric, anything that moves or changes.

3–4 anchors per room is sufficient. Any single detected anchor re-localizes the whole room.

### Grommet Detection (Primary Anchor)

The SwitchBot curtain's grommet row is the primary anchor — the user is already looking at it to control the curtain.

```csharp
// Feed RGB camera frame to OpenCV
Mat gray = new Mat();
Imgproc.cvtColor(rgbFrame, gray, Imgproc.COLOR_RGBA2GRAY);

Mat circles = new Mat();
Imgproc.HoughCircles(gray, circles, Imgproc.CV_HOUGH_GRADIENT,
    dp: 1, minDist: grommetsSpacingPx * 0.8f,
    param1: 100, param2: 30,
    minRadius: grommetsRadiusMinPx, maxRadius: grommetsRadiusMaxPx);

// 3+ circles in a horizontal row → solvePnP with known physical spacing
```

Known parameters (measured once during setup): grommet diameter, center-to-center spacing.

### Gaze Raycast for UI Activation

```csharp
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

---

## Home Assistant Integration

All device control goes through Home Assistant's REST API.

```csharp
IEnumerator SetCurtainPosition(string entityId, int position) {
    var url = $"http://{haHost}:8123/api/services/cover/set_cover_position";
    var body = JsonUtility.ToJson(new {
        entity_id = entityId,  // e.g. "cover.living_room_curtain"
        position = position
    });
    using var req = new UnityWebRequest(url, "POST");
    req.uploadHandler = new UploadHandlerRaw(Encoding.UTF8.GetBytes(body));
    req.downloadHandler = new DownloadHandlerBuffer();
    req.SetRequestHeader("Content-Type", "application/json");
    req.SetRequestHeader("Authorization", $"Bearer {haToken}");
    yield return req.SendWebRequest();
}
```

- `haHost` and `haToken` stored in a local config file on the Neckband (not in source)
- HA communicates with SwitchBot Curtain 3 via BLE (if HA host has Bluetooth) or cloud

### Gesture → Command Mapping
| Gesture | HA Service Call |
|---|---|
| Pinch + pull right | `cover.open_cover` |
| Pinch + pull left | `cover.close_cover` |
| Pinch + drag (continuous) | `cover.set_cover_position` mapped to hand travel |
| Open palm hold | `cover.stop_cover` |

---

## Build Order

### Phase 1 — MVP (1–2 weeks)
1. Unity project + VITURE SDK configured
2. RGB passthrough background rendering (OES shader)
3. Hand tracking + pinch gesture detection
4. Grommet detection via OpenCV → `SetWorldOrigin()` re-localization
5. Hardcoded curtain anchor, gaze raycast → UI panel
6. Pinch → Home Assistant REST API → curtain moves
7. **Milestone:** gesture controls curtain, world re-aligns on grommet detection

### Phase 2 — Full Apartment (1–2 weeks)
8. Multi-anchor system: ORB feature matching for non-grommet anchors
9. Setup mode (look at anchor → save descriptors + position → label)
10. Anchor save/load JSON, gaze-triggered re-localization for all anchors
11. Additional rooms and devices
12. **Milestone:** full apartment, all devices, automatic drift correction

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
- OES texture from `GetNativeTextureId()` needs custom shader (`samplerExternalOES`) — standard Unity shaders won't work
- Wireless debug prompt can't be clicked in SpaceWalker mode — switch to Android mode first
- `SetWorldOrigin()` only applies yaw, never pitch/roll
- `Reset()` on HeadTracking causes ~1s stall — don't call frequently
- Hough circle detection is sensitive to `param1`/`param2` — tune against real grommet photos before coding
- ORB feature matching confidence threshold needs tuning — too low causes false re-localizations, too high misses valid anchors
- HA long-lived access token must be generated from your HA profile page and stored securely on-device
- First-Person Recording locks to default camera resolution — can't use custom res during recording
