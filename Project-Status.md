# Project status and releases

AetherWorkspace is a **.NET 10 reference implementation** for local-first, policy-governed desktop
automation. All planned milestones **M0 through v1.5** are complete and their GitHub Issues and
milestones are closed. The latest release is **v1.5.0**.

This page is the authoritative summary. Detailed automated evidence lives in the repository
tests/scripts; physical-desktop evidence is linked from
[Testing strategy – Windows 11](Testing-Strategy-Windows11) and the repository evidence directory.

## Current status

- **Release:** [v1.5.0](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v1.5.0), cumulative
  v1.2–v1.5; assets verified with `VERIFY PASS` and packaged-bundle smoke.
- **Milestones:** v1.1–v1.5 released; no open milestone issues.
- **Physical gate:** trust / reference-full / WT-ledger / UI responsiveness PASS on the reference
  Windows 11 laptop; desktop E2E includes the real WebView2 bridge and fallback tests.
- **Next release:** **v1.5.1 Workspace UX & AI Command Center** — application
  selection/lifecycle, Preferred/Strict whole-plan scope, AI Command Center, local instruction
  templates and WPF+WebView2 preset.
  - Physical Windows 11 R1 gate: **PASS** (`physical-gate-20261119-105654`, 616/616 automated tests,
    100-cycle UI zero threshold violations).
  - Video: first V151 render was **rejected at human review** (burned captions, Shell covering
    subordinate windows, instant instruction). Demo tooling now writes progressive typing, minimizes
    the Shell and arranges all three windows side-by-side, and builds caption-free with a reviewed
    synthetic voiceover; a **new capture is pending**.
  - Release is not tagged and final media is not approved. Evidence:
    [R1 gate](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-19-v1.5.1-r1-gate.md)
    · [video runbook](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/demo/v1.5.1-video-runbook.md).
- **Accepted limitation:** five manual WT-05 rows are explicitly **won't test / accepted known
  limitations**, not PASS — see [Known limitations](Known-Limitations).
- **Scope:** reference implementation, synthetic data and unsigned portable distribution only.

## Release history

Newest first. Each GitHub release contains the evidence/notes snapshot described on its release page.

| Version | Scope | Verification |
|---|---|---|
| [v1.5.0](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v1.5.0) | Cumulative v1.2–v1.5: WebView2 heterogeneous UI, hybrid-AI provider config/local profile/gold-corpus evaluation, privacy-gateway rejection, extension decisions | CI all lanes; physical Windows 11 gate PASS; packaged smoke; full-asset `VERIFY PASS` |
| [v1.1.1](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v1.1.1) | Narrated English hero, clean capture/captions, final-state social preview, YouTube publication | CI; media hashes/validation; full-asset `VERIFY PASS` |
| [v1.1.0](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v1.1.0) | Demo-ready: Track A/B hero, capture/media pipeline, demo layout/process evidence, measurement evidence | CI; physical Windows 11 gate and demo gate; full-asset `VERIFY PASS` |
| [v1.0.2](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v1.0.2) | Packaged-desktop self-test and diagnostics; clean-machine verification | Full-asset `VERIFY PASS`; packaged smoke |
| [v1.0.1](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v1.0.1) | Corrective release: Windows desktop bundle, evidence governance, docs/ADR scope decisions | CI; full-asset `VERIFY PASS` |
| [v1.0.0](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v1.0.0) | Reproducible reference release; acceptance/evidence packaging | CI; physical Windows 11 gate; full-asset `VERIFY PASS` |
| [v0.6.0](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v0.6.0) | Review-only contract studio | CI; contracts tests; release verification |
| [v0.5.0](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v0.5.0) | Durable multi-monitor layouts, Live Inspector, sanitized diagnostics | CI; physical dual-monitor layout evidence |
| [v0.4.4](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v0.4.4) | Restore TRX aggregation helper | CI; verification |
| [v0.4.3](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v0.4.3) | Deterministic per-project test evidence | CI; verification |
| [v0.4.2](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v0.4.2) | TRX evidence de-duplication and control-run record | CI; verification |
| [v0.4.1](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v0.4.1) | Physical Windows 11 R1 evidence and harness counter fix | CI; physical evidence |
| [v0.4.0](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v0.4.0) | Privacy, model routing/evaluation, Windows 11 test infrastructure | CI; physical R1 evidence |
| [v0.3.2](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v0.3.2) | DACP runtime interop increment with FINOS Sail | CI; interop report |
| [v0.3.1](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v0.3.1) | External FDC3 interop increment | CI; interop report |
| [v0.3.0](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v0.3.0) | Bounded FDC3 contexts/intents and DACP interop | CI; official-schema validation; no conformance claim |
| [v0.2.0](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v0.2.0) | Reliability: queues/dedupe, fault injection, heartbeat/restart, audit, benchmarks | CI; test evidence |
| [v0.1.0](https://github.com/SergeyGer/AetherWorkspace/releases/tag/v0.1.0) | MVP vertical slice: three-process workflow, guarded executor, policy denials | CI; headless E2E |

## Milestone history

| Milestone | Status | Summary |
|---|---|---|
| M0 foundations | Complete | Contracts, broker, threat model/ADRs, benchmarks, CI |
| v0.1.0 MVP | Released | Three-process synthetic workflow, guarded executor, policy denials, E2E |
| v0.2.0 reliability | Released | Bounded queues/dedupe, fault injection, heartbeat/restart, audit, benchmarks |
| v0.3.0 bounded FDC3 | Released | Declared subset, provenance, bounded intents, schema validation + DACP interop; no conformance claim |
| v0.4.0 privacy/model routing | Released | Classifier escalation, egress gateway, model router, Windows 11 R1 infrastructure |
| v0.5.0 layouts/Inspector | Released | Durable layouts, Live Inspector, sanitized diagnostics |
| v0.6.0 contract studio | Released | Review-only template drafts and validation gate |
| v1.0.0–v1.0.2 | Released | Reproducible release, Windows desktop bundle, diagnostics/self-test, clean-machine verification |
| v1.1.0/v1.1.1 Demo-ready | Released | Narrated Track A/B hero, local capture/media pipeline, physical gates, measurement evidence |
| v1.2 Heterogeneous UI | Released | Independent WebView2 chart host + strict typed-context bridge, runtime fallback, physical E2E |
| v1.3 Hybrid AI | Released | Per-capability providers, local profile/credentials, 120-command gold corpus and live evaluation |
| v1.4 Privacy gateway | Released | Sanitized `INTERNAL` cloud routing rejected (`ADR-011`); PUBLIC-only preserved |
| v1.5 Extensions | Released | Electron adapter NO-GO (`ADR-012`); bounded FDC3 subset kept (`ADR-013`) |

## Quality gates and evidence

- **Required CI:** Linux build/tests/headless; Windows build/tests/named-pipe demo; Windows WPF UI
  automation (FlaUI/desktop E2E); CodeQL.
- **Physical reference desktop:** approved-SHA release-full runs with per-project TRX evidence;
  latest v1.5.0 gate passed physical Windows 11 gate.
- **Packaged distribution:** Windows desktop bundle/headless/source/SBOM/checksums; packaged smoke
  and independent `VERIFY PASS`.
- **Accepted limitation:** the WT-05 manual rows above remain not PASS; the risk is accepted and all
  automated/interop evidence remains in the repository.

## Evidence and docs

- [Implementation status (repository mapping)](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/IMPLEMENTATION_STATUS.md)
- [Testing strategy – Windows 11](Testing-Strategy-Windows11)
- [Known limitations](Known-Limitations)
- [Architecture](Architecture) · [Decision log](Decision-Log) · [Repository layout](Repository-Layout)
- [Releases](https://github.com/SergeyGer/AetherWorkspace/releases) ·
  [Issues](https://github.com/SergeyGer/AetherWorkspace/issues?q=is%3Aissue) ·
  [Milestones](https://github.com/SergeyGer/AetherWorkspace/milestones?state=closed)
