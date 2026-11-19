# Windows 11 Demo Capture Runbook

Local-only production workflow used for the delivered narrated hero and future demo recaptures.
**DeepSeek Harness runs on Hetzner Linux and cannot operate the Windows desktop, OBS or FFmpeg
remotely.**

## Prerequisites (local laptop)

- Windows 11 x64, unlocked interactive user session, AC power, sufficient free disk.
- .NET 10 Desktop Runtime; PowerShell 7; OBS Studio with authenticated WebSocket bound to
  `127.0.0.1`; FFmpeg.
- Clean desktop/region: notifications off, no personal windows, synthetic fixtures only.
- Approved full 40-hex commit SHA in an operator-controlled approval file.

## Flow

1. **Trust:** fetch from the trusted clone, verify the full SHA and create a detached worktree.
2. **Preflight:** session/power/disk/display/runtime/OBS/FFmpeg checks. Failures return
   `SKIPPED_ENVIRONMENT`/`SKIPPED_UNAPPROVED_SHA`, never a product FAIL.
3. **Prepare:** start only owned broker/shell processes, reset demo-owned layout/trace directories,
   verify exactly the expected apps.
4. **Capture:** start OBS locally; timestamp zero; drive the demo by FlaUI `AutomationId`s; assert
   selected ticker, Risk metrics, Chart series, real PIDs and shared trace.
5. **Stop/cleanup:** always terminate only owned process IDs; finalize event manifest.
6. **Edit/validate:** FFmpeg MKV→MP4 + GIF; validate codec/duration/black frames/captions/PIDs/
   traces and synthetic-only content; human review before publication.
7. **Hand-off:** commit sanitized manifest and storyboard/acceptance updates; raw media stays local.

## Failure codes

`SKIPPED_UNAPPROVED_SHA`, `SKIPPED_ENVIRONMENT`, `FAIL_HARNESS`, `FAIL_PRODUCT`, `FAIL_MEDIA`.

## Safety

No inbound remote-control service, no unattended unlock/RDP/self-hosted runner on the laptop; no
credentials, personal notifications or full-desktop screenshots in published evidence. OBS
WebSocket auth stays local and is never committed.

The capture harness/media pipeline are implemented under `tools/demo/`; the published hero is linked
from [Demo & Video Production](Demo-and-Video-Production).
