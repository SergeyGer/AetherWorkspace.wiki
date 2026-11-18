# Demo & Video Production

## Narrated hero (2026-11-18)

The published hero is an **English narrated** derivative (YouTube: https://youtu.be/CFJJZX-QcnU) of the clean capture: a social-preview intro,
continuous synthetic professional voiceover (audience/problem → workflow → ticker/safety → GitHub
link), 1-second crossfades, and a final GitHub URL/QR card. Duration 93.37 s; AAC 48 kHz; synthetic
Edge neural TTS (no human voice claimed). The clean capture was rebuilt from the same raw recording
with caption clamping so captions never overlap. Assets:
[narrated MP4](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/demo-hero.mp4),
[capture MP4](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/demo-hero-capture.mp4),
and the final-state [social preview](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/social-preview.png).
Evidence: `docs/testing/evidence/2026-11-18-v1.1-narrated-demo.md`.

## Track B hero delivered (2026-11-18)

The clean physical capture passed the full local gate on approved
`8aee5d34a25345e8d92d64e3834b02df64324de1`:

- `planner=cloud-plan`, `usedModel=true`, trace `9a681503ba16a62018f9b05c43d18a9b`, 3 real PIDs,
  VEGA/ORIN ticker scene;
- OBS display capture with the Windows taskbar auto-hidden/restored; planner label fully readable;
- validated media: 81.37 s H.264/1920×1080/yuv420p, 0 black intervals; GIF 367 KB;
- operator review: no taskbar/terminal/personal windows.

Hero assets:
[`demo-preview.gif`](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/demo-preview.gif)
and [`demo-hero.mp4`](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/demo-hero.mp4).
Evidence:
[2026-11-18 physical Track B demo gate](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-18-v1.1-track-b-demo-gate.md).

The README “See it working” section publishes this primary Track B demo; Track A remains the
deterministic `usedModel=false` secondary track.


The v1.1 hero demonstration is produced **locally on the physical Windows 11 laptop**. The remote
Linux engineering plane authors code, tests, scripts and Issue/Wiki updates but has no desktop or
screen-capture access.

## Source of truth

- [Storyboard](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/demo/storyboard.md) —
  scenes, timing, truthful captions, claim guardrails.
- [Acceptance matrix](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/demo/acceptance-matrix.md) —
  tests-to-scene mapping and mandatory recording gates.
- [Recording runbook](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/demo/recording-runbook.md) —
  local preflight, capture, failure codes and privacy rules.
- [Execution plan v1.1–v1.5](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/planning/v1.1-v1.5-execution-plan.md).

## Deliverables (targets until captured)

| Asset | Target |
|---|---|
| `demo-hero.mp4` | 80–95 s, H.264/yuv420p, 1920×1080, silent-first with English lower-third captions |
| `demo-preview.gif` | 8–12 s crop of command → arrange → ticker switch, ≤8 MB |
| Manifest | commit SHA, environment, event times, plan provider/usedModel, window PIDs, tickers, trace id, policy outcome, output hashes |

## Two truthful tracks

- **Track A — deterministic:** “One command launches three independent applications through
  policy-governed desktop orchestration.” UI must display `usedModel=false`.
- **Track B — live LLM:** only after AW-053; real provider call, PUBLIC-only consent,
  provider/model provenance and a validated plan.

## Current implementation progress

- **Accepted:** three-instrument catalog, Watchlist→Risk→Chart typed-context synchronization with
  echo-loop suppression (AW-048/049/050). Automated Windows GUI evidence:
  [interactive ticker sync](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-17-v1.1-interactive-ticker-sync.md).
- **Accepted:** deterministic demo-grid + compact Demo layout action (#79), real PID/app-id/
  transport badges and readable Inspector evidence (#80). Evidence:
  [increment 2](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-17-v1.1-demo-layout-process-evidence.md).
- **Automated:** packaged-bundle smoke gate (#82) runs in the release workflow (fresh extraction,
  bundled workflow, manifest) and closes on the v1.1.0 release.
- **Accepted:** optional LLM-assisted planning with truthful provenance (#81) — a real PUBLIC OpenAI
  smoke passed 6/6 validated steps with one PUBLIC-only external attempt; Track B video caption
  still requires its own captured run.
- **Tooling ready:** approved-SHA preparation, OBS local WebSocket control, Track A/Track B capture
  scenario (`Category=DemoCapture`), FFmpeg MP4/GIF build with measured-event captions and media QA
  (`tools/demo/README.md`). Track B (LLM-assisted PUBLIC) is the primary track.
- **Pending physical run:** WT/UI measurement (#93/#94) and the Track B capture + human review
  (#83/#84). No video is claimed until captured and reviewed.

## Gates

All scenes must map to automated or physical evidence; the denial scene must occur before side
effects; synthetic-only privacy checks and human review are mandatory. No fabricated success state,
fake PID, false trace or unmeasured latency claim is allowed. Media assets are not published until
the operator approves the captured run.
