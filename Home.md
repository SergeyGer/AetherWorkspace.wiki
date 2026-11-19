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

- **Latest release:** [v1.5.0](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v1.5.0)
  — cumulative v1.2–v1.5 milestone release. All planned GitHub Issues and milestones are closed.
- **Implemented:** WPF shell + three independent WPF samples; independent WebView2 chart host with
  a strict typed-context bridge; deterministic Windows named-pipe workflow; durable multi-monitor
  layouts; Live Inspector and sanitized diagnostics; review-only contract studio; provider-agnostic
  hybrid-AI routing with a supported local profile and gold-corpus evaluation.
- **Physical evidence:** Windows 11 reference-desktop release-full gates, WT layout suites, UI
  responsiveness and packaged-bundle smoke are recorded in the repository evidence.
- **Next release:** **v1.5.1 Workspace UX & AI Command Center** — physical Windows 11 R1 gate
  **PASS** (616/616 tests; 100-cycle UI with zero threshold violations). The first V151 video was
  rejected at human review (burned captions, Shell covering windows, instant instruction); a revised
  caption-free voiceover capture is pending, so v1.5.1 is **not released and final media is not
  approved**. Evidence:
  [R1 gate](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-19-v1.5.1-r1-gate.md).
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
