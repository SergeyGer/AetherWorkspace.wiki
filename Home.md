# AetherWorkspace Wiki

AetherWorkspace is an independent, vendor-neutral **.NET 10 reference implementation** of a
local-first desktop interoperability workspace. A policy-aware planner proposes a versioned
`ActionPlan`; a deterministic executor validates and authorizes every step; a local broker drives
independent desktop applications over authenticated local IPC (gRPC over Windows named pipes;
Unix sockets on Linux dev/CI).

All data is **synthetic**. This is not production software and makes no compliance, FDC3
conformance, PII or performance guarantees. Detailed status and evidence live here; the
[README](https://github.com/SergeyGer/AetherWorkspace/blob/main/README.md) stays brief.

## Where to go next

| I want to… | Page |
|---|---|
| Understand the product and boundaries | [Project status](Project-Status) · [Known limitations](Known-Limitations) |
| Explore the design | [Architecture](Architecture) · [Decision log](Decision-Log) · [Repository layout](Repository-Layout) |
| Get the code running | [README quick start](https://github.com/SergeyGer/AetherWorkspace/blob/main/README.md#quick-start) · [Quick start](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/quickstart.md) |
| See the end-to-end story | [Narrated demo](Narrated-Demo) |
| Work on the code | [Development guide](Development-Guide) |
| Test on physical Windows 11 | [Testing strategy – Windows 11](Testing-Strategy-Windows11) |
| Track release readiness | [Roadmap](Roadmap) · [Release criteria](Release-Criteria) |
| See how the demo was produced | [Demo & Video Production](Demo-and-Video-Production) · [Capture Runbook](Windows-11-Demo-Capture-Runbook) |

## Current state

- **Latest release:** [v1.5.3](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v1.5.3)
  — final quality correction: authoritative live app state, ordered stage evidence/Timeline and the
  v1.1 25-second live-LLM demo. v1.5.2 remains the hero presentation patch and v1.5.1 the AI Command
  Center functional release; all planned milestone Issues are closed.
- **25-second live-LLM short — v1.1 final quality correction (owner-approved 2026-12-15):**
  [landscape 16:9](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/AetherWorkspace_Demo_25s_16x9.mp4) ·
  [vertical 9:16](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/AetherWorkspace_Demo_25s_9x16.mp4) ·
  [optional captioned 16:9](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/assets/AetherWorkspace_Demo_25s_16x9_v1.1_captioned.mp4) ·
  [YouTube](https://youtu.be/Ie9wS5eE4F0) ·
  [evidence](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-12-15-live-short25-v1.1-gate.md) ·
  [Narrated demo](Narrated-Demo). Fresh live state (three selected apps HEALTHY with PIDs, legacy
  chart STOPPED), ordered stage timeline, same-frame vertical sync bands. v1.0 is preserved under
  `docs/assets/archive/v1.0/`; its approval does not carry forward. The v1.5.2 full walkthrough
  remains unchanged.
- **Implemented:** WPF shell + three independent WPF samples; independent WebView2 chart host with
  a strict typed-context bridge; deterministic Windows named-pipe workflow; durable multi-monitor
  layouts; Live Inspector and sanitized diagnostics; review-only contract studio; provider-agnostic
  hybrid-AI routing with a supported local profile and gold-corpus evaluation.
- **Physical evidence:** Windows 11 reference-desktop release-full gates, WT layout suites, UI
  responsiveness and packaged-bundle smoke are recorded in the repository evidence.
- **v1.5.1 UX:** AI Command Center with local instruction templates, trusted Preferred/Strict
  application selection and lifecycle controls, WPF+WebView2 demo preset, and a reviewed
  caption-free V151 hero with synthetic English voiceover. The composed v1.5.2 hero is on
  [YouTube](https://youtu.be/gYbkSSczabY).
- **Verification:** physical reference-full **616/616 PASS**; clean 100-cycle UI rerun PASS with zero
  threshold violations. The combined final gate's UI step failed in that session and is retained as
  failed evidence, not relabelled PASS. Video build/validation PASS and human review PASS.
  Evidence:
  [final gate/video](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-19-v1.5.1-final-gate.md).
- **Accepted limitation:** five manual WT-05 rows are explicitly **won't test / accepted known
  limitations**, not PASS (see [Known limitations](Known-Limitations)).
- **Docking:** AW-030 is not planned; top-level window arrangement remains the supported path.

## Ground rules

- Synthetic data only; no real financial/personal data and no credentials in the repository.
- AI output is an untrusted proposal; validation/authorization/execution are deterministic.
- Cloud is denied by default; `RESTRICTED`/`UNKNOWN` data never reaches a cloud provider, and
  sanitized `INTERNAL` cloud routing is explicitly rejected (`ADR-011`).
- No network listener and no telemetry egress by default; diagnostics export is local and sanitized.
- FDC3 support is a declared bounded subset (`ADR-013`), not a conformance claim.
- Public documentation is English-only; internal Word assignment/specifications stay in the private
  engineering repository, and private infrastructure identifiers are not published. See the
  [public documentation policy](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/documentation-policy.md).
