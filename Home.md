# AetherWorkspace Wiki

AetherWorkspace is an independent, vendor-neutral **reference implementation** of a local-only
desktop interoperability workspace: a policy-aware AI planner proposes a versioned `ActionPlan`,
a deterministic executor validates/authorizes every step, and a local broker drives independent
synthetic desktop applications over authenticated local IPC (gRPC over Windows named pipes,
Unix domain sockets on Linux dev/CI).

All data is **synthetic**. This is not production software and makes no compliance, conformance
or performance guarantees. Detailed status, evidence and technical reference live here; the
[README](https://github.com/SergeyGer/AetherWorkspace/blob/main/README.md) stays intentionally brief.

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
| Follow the v1.1 demo work | [Demo & Video Production](Demo-and-Video-Production) · [Capture Runbook](Windows-11-Demo-Capture-Runbook) |

## Current state

- **Released:** v0.1.0 … **v1.0.2** (v1.0.0 reproducible reference release; v1.0.1 corrective: Windows desktop bundle, evidence governance, docs; v1.0.2: packaged self-test/diagnostics and clean-machine desktop verification) (v0.5.0 = durable layouts/Live Inspector/diagnostics,
  v0.6.0 = review-only developer contract studio).
- **Current:** v1.0.2 packaged-desktop verification release; **v1.1–v1.5 execution started** (demo-ready hero, WebView2, hybrid AI, privacy gateway, extensions) — issues AW-047…AW-067 with milestones.
- **Demo:** [Demo & Video Production](Demo-and-Video-Production) · [Windows 11 Capture Runbook](Windows-11-Demo-Capture-Runbook)
- **Quality gates:** required Linux + Windows + WPF-UI CI checks, branch protection, and a physical
  Windows 11 reference-desktop lane. Current physical release-run evidence: **491 passed / 0 failed**.
- **Docking:** AW-030 not planned (no go decision); top-level window arrangement remains supported.

## Ground rules

- Synthetic data only; no real financial/personal data and no credentials in the repository.
- AI output is an untrusted proposal; validation/authorization/execution are deterministic.
- Cloud is denied by default; `RESTRICTED`/`UNKNOWN` data never reaches a cloud provider.
- No network listener, no telemetry egress by default; diagnostics export is local and sanitized.
