# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Unity AR app running on the **VITURE Pro Neckband** + **VITURE Luma Ultra XR glasses**: look at a physical device (SwitchBot curtain, etc.) → a floating control panel appears → control it via hand gestures. All device control routes through **Home Assistant** (local REST API). No phone needed.

The full technical specification and all API references live in `viture-switchbot-ar.md`. Read it before implementing anything.

## Current Sprint

**Status:** Planning — no Unity project or source code exists yet.
**Next action:** Start with the "Starting Claude Code Prompt" in `viture-switchbot-ar.md`.
**Completed tasks:** _(none yet)_

---

### Sprint management (Claude's responsibility)

At the start of each session, read this section and orient the user on where we are.

During a session, update **Completed tasks** as each item is finished. When all tasks in the current sprint are done, or the user says we're moving on:

1. Move the sprint summary into a one-line entry under **Sprint history** below.
2. Replace the **Status**, **Next action**, and **Completed tasks** fields with the new sprint's details.
3. Commit the updated CLAUDE.md so the history is in git.

Do this without being asked — it is part of wrapping up a sprint.

### Sprint history

_(none yet)_

## Build & Deployment

- **Engine:** Unity 2022 LTS, Android ARM64, min API 26
- **Scripting backend:** IL2CPP
- **Deploy:** Wireless ADB over WiFi

```bash
adb connect <neckband-ip>:5555
adb install -r <build.apk>
```

Build from Unity: `File → Build Settings → Android → Build and Run`

To accept wireless debug pairing: switch Neckband out of SpaceWalker mode first (VITURE Remote app or bottom-left button).

## Architecture

### Localization

- **WiFi RSSI fingerprinting:** identifies which room on entry → loads that room's device map
- **Visual alignment:** glance at curtain → grommet detection → `SetWorldOrigin()` → all panels snap into place
- **VITURE 6DoF VIO:** continuous sub-cm tracking for the rest of the session

Device panels are placed from pre-mapped world positions — no runtime visual detection of individual devices needed.

### Subsystems

| Subsystem | Details |
|---|---|
| Passthrough rendering | `VitureXR.Camera.RGB` + custom OES shader (`samplerExternalOES`) |
| Hand tracking | XR Hands subsystem (VITURE-integrated), pinch gesture, 21 landmarks |
| Room detection | WiFi RSSI fingerprinting, Android `WifiManager` |
| Visual alignment | Grommet detection (Hough circles) → `solvePnP` → `SetWorldOrigin()` |
| Precise tracking | VITURE internal 6DoF VIO |
| Device control | Home Assistant REST API, Bearer token auth |
| Anchor persistence | JSON per room, stored on Neckband |

### Gesture → HA Service
| Gesture | Call |
|---|---|
| Pinch + pull right | `cover.open_cover` |
| Pinch + pull left | `cover.close_cover` |
| Pinch + drag | `cover.set_cover_position` (real-time) |
| Open palm hold | `cover.stop_cover` |

### Build Phases
1. **MVP (1–2 weeks)** — RGB passthrough, pinch gesture, grommet detection, hardcoded device map, HA API
2. **WiFi + Setup mode (1–2 weeks)** — WiFi room detection, setup flow, anchor JSON save/load
3. **Full apartment (1 week)** — multi-room, all devices

## Key Dependencies
- `com.viture.xr` — VITURE Unity XR SDK
- OpenCV for Unity — Hough circle detection + ORB feature matching (no NDK required)
- Home Assistant — local instance, long-lived access token stored on-device (not in source)
