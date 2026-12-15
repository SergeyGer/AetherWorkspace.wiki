# Narrated demo

A walkthrough of the reference workflow. All data is synthetic. Exact commands are in
`docs/quickstart.md`; the local demo is reproducible with `./scripts/demo.sh` (Linux/headless) or
`pwsh ./scripts/demo.ps1` (Windows named-pipe transport). A narrated English video is available at
[youtu.be/gYbkSSczabY](https://youtu.be/gYbkSSczabY) (`v1.5.2` hero with previous intro/outro). The earlier v1.1 Track B narrated demo remains at
[youtu.be/CFJJZX-QcnU](https://youtu.be/CFJJZX-QcnU).

## 25-second live-LLM short (2026-12-15)

A complementary 25-second live-model demo, corrected to **v1.1** and approved by the owner for
landscape, vertical, thumbnails, EN.srt and an optional captioned 16:9 export on 2026-12-15 (exact
SHA-256 values are in the publication metadata and evidence). A real `cloud-plan`
(`usedModel=true`, `openai/gpt-4o-mini`) proposes a five-step ActionPlan; the deterministic executor
validates and authorizes it before launching Watchlist, Risk and the independent WebView2 chart.
Fresh broker state shows all three selected apps HEALTHY with current PIDs (22640, 27836, 25680),
the legacy WPF chart STOPPED, and a read-only ordered stage timeline (validation + whole-plan
authorization before execution). The three apps synchronize VEGA → ORIN through local IPC; the
Processes close-up shows named-pipe transport, trace, planner/model, result, current PIDs and
historical execution PIDs. A repeat live run reuses the same PIDs.

- **[Watch the 25-second live demo on YouTube](https://youtu.be/Ie9wS5eE4F0)** (owner-published)
- [Landscape master (16:9, 25.0 s)](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/AetherWorkspace_Demo_25s_16x9.mp4) ·
  [Vertical Short (9:16)](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/AetherWorkspace_Demo_25s_9x16.mp4) ·
  [optional captioned 16:9](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/AetherWorkspace_Demo_25s_16x9_v1.1_captioned.mp4) ·
  [thumbnail](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/thumbnail-16x9.png)
- [v1.1 acceptance evidence](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-12-15-live-short25-v1.1-gate.md) ·
  [publication metadata](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/demo/live-short25-publication.md) ·
  [issue #165](https://github.com/SergeyGer/AetherWorkspace/issues/165) ·
  [archived v1.0](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/archive/v1.0/README.md)
- Synthetic English voiceover; primary masters caption-free; PUBLIC synthetic data; time edited for
  brevity, not a benchmark. The vertical cut uses same-frame stacked Watchlist/Risk/WebView2 bands
  for the sync; labels sit in reserved negative space. Actual-phone playback was NOT RUN; 1080p and
  360 px-wide previews were reviewed (dense logs require full resolution). The longer v1.5.2 hero
  remains the full walkthrough; the owner published the 25-second video at
  [https://youtu.be/Ie9wS5eE4F0](https://youtu.be/Ie9wS5eE4F0) and remaining social uploads are owner
  actions using the prepared metadata.

## Story

1. **Operator command.** The shell classifies the request source-first; the default workspace is
   local/offline with cloud disabled.
2. **Untrusted proposal.** The deterministic planner (or an opt-in cloud/local adapter behind the
   egress policy) proposes a strict, versioned `ActionPlan`: launch three synthetic apps, publish
   typed `fdc3.instrument` context, arrange top-level windows and produce a private local summary.
3. **Validation and authorization.** The deterministic executor schema-validates the plan, enforces
   budgets, resolves each app/action against the trusted registry and re-checks capabilities before
   any side effect. No executable paths or arbitrary URLs can enter the plan.
4. **Broker execution.** The broker launches the independent synthetic processes (Watchlist, Risk,
   Chart; optionally the WebView2 chart) over authenticated local IPC, delivers context on the
   `default` channel and arranges top-level windows deterministically.
5. **Private summary and proof.** The summary is produced locally, egress instrumentation shows zero
   external attempts for RESTRICTED data, and the metadata-only hash-chained audit verifies. A
   success prints the trace id, plan, per-step outcomes, layout and audit status.
6. **Layout and diagnostics.** Save/restore a durable multi-monitor workspace layout, open the WPF
   **Inspector** timeline and export a sanitized diagnostics bundle locally — no telemetry, no raw
   payloads.
7. **Hybrid AI and heterogeneous UI.** Optional Track B uses a live model proposal with truthful
   provenance; the independent WebView2 chart demonstrates typed-context delivery through a local
   JavaScript bridge, with a runtime fallback when WebView2 is unavailable.

## What to look for

- trace id and plan version; per-step state transitions and denial codes;
- `external=0` / denied-egress counters for RESTRICTED flows;
- audit chain validity and metadata-only entries;
- deterministic window geometry inside visible work areas;
- diagnostics bundle flags: `rawPayloadsIncluded=false`, `telemetryUploads=false`;
- WebView2 PID/bridge acknowledgement for the independent chart sample.

See [Quick start](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/quickstart.md) and
[Project status](Project-Status) for versioned evidence.
