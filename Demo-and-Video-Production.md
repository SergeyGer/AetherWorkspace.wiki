# Demo & Video Production

The published demos are produced on the physical Windows 11 reference desktop. The Linux
engineering plane authors code, tests, scripts and Issue/Wiki updates and builds the final media from
the local raw capture; the live GUI run and OBS capture happen in an unlocked interactive Windows
session. Raw recordings and credentials stay local and are never committed.

## 25-second live-LLM short (2026-12-15)

The **v1.1** approved short demonstrates the live-model trust boundary: one typed instruction → a
real `cloud-plan` (`usedModel=true`, `openai/gpt-4o-mini`) → deterministic validation/authorization →
Watchlist, Risk and the independent WebView2 chart launching and synchronizing VEGA→ORIN, with fresh
broker state (three selected apps HEALTHY with current PIDs; legacy WPF chart STOPPED) and trace/PIDs
in the Processes view. The read-only stage timeline proves validation + whole-plan authorization
before execution. A repeat live run verifies the same three PIDs are reused. Both masters are
exactly 25.0 s with synthetic English voiceover, caption-free primaries, 0 black intervals,
−16.0 LUFS / −1.9 dBTP and a 4 s v1.1 end card with larger project/slogan/MIT/repository URL.
v1.0 is archived under `docs/assets/archive/v1.0/`; its approval does not carry forward.

- **[Watch the 25-second live demo on YouTube](https://youtu.be/Ie9wS5eE4F0)** (owner-published)
- [Landscape master](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/AetherWorkspace_Demo_25s_16x9.mp4) ·
  [vertical Short](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/AetherWorkspace_Demo_25s_9x16.mp4) ·
  [optional captioned 16:9](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/AetherWorkspace_Demo_25s_16x9_v1.1_captioned.mp4)
- [v1.1 acceptance evidence and AC matrix](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-12-15-live-short25-v1.1-gate.md)
- [Publication metadata and owner approval](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/demo/live-short25-publication.md)
- [Operator capture runbook](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/demo/live-short25-runbook.md) ·
  [narration script](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/demo/narration-script-25s.md)
- [LiveShort25 builder](https://github.com/SergeyGer/AetherWorkspace/blob/main/tools/demo/build_short_video.py) ·
  [timeline](https://github.com/SergeyGer/AetherWorkspace/blob/main/tools/demo/short25-timeline.json)

The v1.1 edit trims idle time and uses real-UI close-ups (instruction/Run, plan, recorded Timeline,
Processes) plus same-frame stacked Watchlist/Risk/WebView2 bands in 9:16; there is no editorial
lower-third over status. Labels are only the four approved strings in reserved negative space.
The owner published the 25-second demo at [https://youtu.be/Ie9wS5eE4F0](https://youtu.be/Ie9wS5eE4F0);
remaining Reddit uploads are owner actions.

## v1.5.2 hero

The current hero is the **V151 AI Command Center** capture: progressive instruction typing, strict
application scope, WPF + independent WebView2 execution, and a continuous synthetic English
voiceover. It is **caption-free**; the Shell is minimized after the workflow so all three windows are
fully visible for the ticker/context change. The earlier v1.1 Track B narrated YouTube hero remains
historical.

- [Watch the v1.5.2 hero on YouTube](https://youtu.be/gYbkSSczabY) ·
  [MP4 with previous intro/outro](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/demo-hero-v152.mp4) ·
  [composition evidence](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-19-v1.5.2-hero-intro-outro.md)
- [v1.5.1 reviewed MP4](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/demo-hero-v151.mp4) ·
  [final gate/video evidence](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-19-v1.5.1-final-gate.md)
- [Narration script](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/demo/narration-script-v151.md)

## v1.1 narrated hero (historical)

The v1.1 narrated hero is an **English narrated** video of the Track B capture: social-preview intro,
continuous synthetic professional voiceover (audience/problem → workflow → ticker/safety → GitHub
link), crossfades, and a final GitHub URL/QR card. Synthetic Edge neural TTS is used; no human voice
is claimed. Captions were rebuilt from the same raw recording with scene clamping so they do not
overlap.

- [Watch on YouTube](https://youtu.be/CFJJZX-QcnU)
- [Narrated MP4](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/demo-hero.mp4) ·
  [clean capture MP4](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/demo-hero-capture.mp4)
- [Social preview](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/social-preview.png)
- [Narrated-video evidence](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-18-v1.1-narrated-demo.md)
- [Capture evidence](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-18-v1.1-track-b-demo-gate.md)

## Two truthful tracks

- **Track A — deterministic:** one command launches three independent applications through
  policy-governed orchestration; provenance displays `usedModel=false`.
- **Track B — live LLM:** a real provider call under PUBLIC-only consent produces a validated plan
  with truthful provider/model provenance (`planner=cloud-plan`, `usedModel=true`). Track B is the
  primary hero; Track A remains the deterministic secondary path.

## Source of truth

- [Storyboard](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/demo/storyboard.md) —
  scenes, timing, truthful captions, claim guardrails.
- [Acceptance matrix](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/demo/acceptance-matrix.md) —
  tests-to-scene mapping and mandatory recording gates.
- [Recording runbook](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/demo/recording-runbook.md) —
  local preflight, capture, failure codes and privacy rules.
- [Execution plan v1.1–v1.5](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/planning/v1.1-v1.5-execution-plan.md).
- [Demo tooling](https://github.com/SergeyGer/AetherWorkspace/blob/main/tools/demo/README.md) —
  approved-SHA preparation, OBS control, V151/Track A/B capture, FFmpeg build and validation.
- [v1.5.1 video runbook](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/demo/v1.5.1-video-runbook.md) —
  AI Command Center / WebView2 hero scene, caption-free voiceover and publication gate.
- [V151 narration script](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/demo/narration-script-v151.md) —
  synthetic English voiceover, no burned-in captions; first render rejected, revised capture pending.

## Production rules

- All scenes must map to automated or physical evidence; the denial scene must occur before side
  effects; synthetic-only privacy checks and human review are mandatory.
- No fabricated success state, fake PID, false trace or unmeasured latency claim.
- Media is published only after operator approval; taskbar/terminal/personal windows must not appear
  and the planner label must be fully readable.
- Raw recordings and provider credentials remain local; only sanitized assets/evidence are committed.
