# Narrated demo

A walkthrough of the reference workflow. All data is synthetic. Exact commands are in
`docs/quickstart.md`; the local demo is reproducible with `./scripts/demo.sh` (Linux/headless) or
`pwsh ./scripts/demo.ps1` (Windows named-pipe transport). A narrated English video is available at
[youtu.be/gYbkSSczabY](https://youtu.be/gYbkSSczabY) (`v1.5.2` hero with previous intro/outro). The earlier v1.1 Track B narrated demo remains at
[youtu.be/CFJJZX-QcnU](https://youtu.be/CFJJZX-QcnU).

## 25-second live-LLM short (2026-12-15)

A complementary 25-second live-model demo (owner-approved landscape and vertical versions). A real
`cloud-plan` (`usedModel=true`, `openai/gpt-4o-mini`) proposes a five-step ActionPlan; the
deterministic executor validates/authorizes it before launching Watchlist, Risk and the independent
WebView2 chart. The three apps then synchronize VEGA → ORIN through local IPC, with the Processes
view showing named-pipe transport, trace, planner/model, result and process IDs. A repeat live run
reuses the same three PIDs (no duplicates).

- [Landscape master (16:9, 25.0 s)](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/AetherWorkspace_Demo_25s_16x9.mp4) ·
  [Vertical Short (9:16)](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/AetherWorkspace_Demo_25s_9x16.mp4) ·
  [thumbnail](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/thumbnail-16x9.png)
- [Acceptance evidence](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-12-15-live-short25-gate.md) ·
  [publication metadata](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/demo/live-short25-publication.md) ·
  [issue #156](https://github.com/SergeyGer/AetherWorkspace/issues/156)
- Synthetic English voiceover, no burned captions, PUBLIC synthetic data; time edited for brevity,
  not a benchmark. The longer v1.5.2 hero above remains the full walkthrough; Reddit/YouTube uploads
  are owner actions using the prepared metadata.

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
