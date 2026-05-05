# SoundOrb (ReSpeaker XVF3800) Interactive Guide

Real-time sound direction visualization with:
- ReSpeaker XVF3800 mic array input
- WebSocket bridge for UI streaming
- Interactive 3D orb UI (wireframe-only)

## 1) Requirements

- Windows + Python 3.11
- ReSpeaker XVF3800 connected via USB
- `xvf_host.exe` + required DLLs in `tools/` (already supported by this repo)
- Python venv in this folder (`.venv`)

## 2) Start In 3 Terminals

### Terminal A — DOA Producer
```powershell
cd "c:\Users\upill\getting strted\soundorb"
.\.venv\Scripts\python.exe doa_respeaker_only.py --array-preset xvf3800-usb-6ch --doa-source hybrid-3d --xyz-jsonl doa_xyz_frames.jsonl --always-estimate --mirror-lr-output --fw-az-poll-s 0.07 --dir-smooth-alpha 0.28 --dir-deadband-deg 0.8 --dir-max-step-deg 20 --update-hz 16
```

### Terminal B — WebSocket Bridge
```powershell
cd "c:\Users\upill\getting strted\soundorb"
.\.venv\Scripts\python.exe ws_jsonl_bridge.py --jsonl doa_xyz_frames.jsonl --from-end --xyz-only --type xyz_frame --host 127.0.0.1 --port 8765
```

### Terminal C — UI Server
```powershell
cd "c:\Users\upill\getting strted\Furhat_DOA_3DVisualization_fresh"
python -m http.server 8080
```

Open:
`http://127.0.0.1:8080/?v=clean-wire-1`

If UI looks stale, press `Ctrl+F5`.

### Noise-resistant command (busy environments)
If traffic/fan/background noise is high, run this producer command instead of Terminal A:
```powershell
cd "c:\Users\upill\getting strted\soundorb"
.\.venv\Scripts\python.exe doa_respeaker_only.py --array-preset xvf3800-usb-6ch --doa-source hybrid-3d --xyz-jsonl doa_xyz_frames.jsonl --mirror-lr-output --energy-threshold 90 --energy-update-threshold 140 --min-speech-frames 3 --speech-hold-ms 180 --snr-speech-ratio 1.8 --snr-speech-add 30 --snr-update-ratio 1.7 --snr-update-add 24 --dir-deadband-deg 1.4 --dir-smooth-alpha 0.24 --dir-max-step-deg 16 --fw-az-poll-s 0.10 --update-hz 14
```
Notes:
- This profile is stricter and ignores more ambient noise.
- It may react slightly slower than the default profile.

---

## 3) Interactive UI Controls

- **Orb Mode**: wireframe only
- **Style controls**: fill color/opacity, wire color/opacity
- **Live status panel**:
  - WebSocket URL
  - connection status
  - latest DOA payload

Recommended URL:
- `http://127.0.0.1:8080/?v=clean-wire-1`

---

## 4) Fast vs Stable Tuning

Current producer supports fast runtime tuning via flags:

- **Faster response**
  - `--update-hz`
  - `--fw-az-poll-s` (lower = faster firmware azimuth refresh)
  - `--smooth-alpha`, `--lock-alpha`
  - `--dir-smooth-alpha`

- **More stable / less flicker**
  - increase `--dir-deadband-deg`
  - reduce `--dir-max-step-deg`
  - reduce `--dir-smooth-alpha`

Example (very fast):
```powershell
.\.venv\Scripts\python.exe doa_respeaker_only.py --array-preset xvf3800-usb-6ch --doa-source hybrid-3d --xyz-jsonl doa_xyz_frames.jsonl --always-estimate --mirror-lr-output --fw-az-poll-s 0.05 --update-hz 22 --dir-smooth-alpha 0.45 --dir-deadband-deg 0.2 --dir-max-step-deg 70 --min-speech-frames 1 --speech-hold-ms 120
```

---

## 5) Left/Right and Y Behavior

- Left/right correction:
  - `--mirror-lr-output`

- Keep Y non-negative (enabled by default):
  - default: `force_positive_y = true`
  - disable and allow negative Y:
    - `--no-force-positive-y`

---

## 6) Common Errors

### `OSError [Errno 10048] ... bind on 8765`
Port already in use. You started a second bridge.
- Stop old process on 8765, or
- do not run duplicate bridge.

### UI says Connected but dot not moving
- Producer not running, or no new JSONL appends.
- Restart Terminal A (producer).

### `xvf_host` not found
- Place `xvf_host.exe`, `command_map.dll`, `device_usb.dll` in `tools/`
- or set `XVF_HOST` / PATH.

---

## 7) Stop Everything

Use one PowerShell command:
```powershell
$targets = Get-CimInstance Win32_Process | Where-Object { ($_.CommandLine -like '*doa_respeaker_only.py*') -or ($_.CommandLine -like '*ws_jsonl_bridge.py*') -or ($_.CommandLine -like '*http.server 8080*') }; $targets | ForEach-Object { Stop-Process -Id $_.ProcessId -Force }
```

