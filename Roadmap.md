# Roadmap

Milestone names denote capability gates, not calendar deadlines. Every work item is a GitHub Issue
with acceptance criteria; a milestone closes only when its required issues close with evidence.
The reviewed execution plan is
[`docs/planning/v1.1-v1.5-execution-plan.md`](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/planning/v1.1-v1.5-execution-plan.md).

## In progress

| Milestone | Issues | Scope |
|---|---|---|
| v1.5.1 Workspace UX & AI Command Center | #137–#144 | Application catalog/select panel, launch coordinator and lifecycle controls, trusted Preferred/Strict whole-plan scope, AI Command Center editor/phase provenance, saved local instruction templates, WPF+WebView2 demo preset, Windows R1 regression/video gate |

Execution plan: [`docs/planning/v1.5.1-ux-execution-plan.md`](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/planning/v1.5.1-ux-execution-plan.md).
Nothing in this milestone is PASS until its tests/evidence are committed; physical/video gates remain operator-owned.

**Status:** implementation and physical Windows 11 R1 gate **PASS** (616/616 tests, zero UI
threshold violations). The first V151 video was rejected at human review; revised caption-free
voiceover/video capture is pending, so the milestone remains open. Evidence:
[R1 gate](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-19-v1.5.1-r1-gate.md).

## Completed milestones

| Milestone | Issues | Outcome |
|---|---|---|
| M0 foundations | AW-001…AW-006 | Contracts, broker, policy/threat model, benchmarks, CI |
| v0.1.0 MVP | AW-007…AW-015 | Three-process workflow, guarded executor, policy denials, E2E |
| v0.2.0 reliability | AW-016…AW-020 | Bounded queues/dedupe, fault injection, heartbeat/restart, audit, benchmarks |
| v0.3.0 bounded FDC3 | AW-021…AW-024 | Declared subset, provenance, bounded intents, schema validation, DACP interop; no conformance claim |
| v0.4.0 privacy/model routing | AW-025…AW-029 | Classifier escalation, token vault, model router, R1 infrastructure |
| v0.5.0 layouts/Inspector | AW-031…AW-033 | Durable multi-monitor layouts, Live Inspector, sanitized diagnostics |
| v0.6.0 contract studio | AW-034…AW-035 | Review-only template drafts and validation gate |
| v1.0.0/v1.0.1/v1.0.2 | AW-036…AW-038 + corrective | Reproducible release, Windows desktop bundle, diagnostics/self-test, clean-machine verification |
| v1.1 Demo-ready | AW-047…AW-056, AW-065, AW-066 | Narrated Track A/B hero, capture/media pipeline, WT/UI measurement evidence |
| v1.2 Heterogeneous UI | AW-057, AW-058 | Independent WebView2 chart host + strict typed-context bridge; physical E2E |
| v1.3 Hybrid AI | AW-059, AW-060, AW-067 | Per-capability providers, local profile/credentials, gold-corpus evaluation |
| v1.4 Privacy gateway | AW-061, AW-062 | Sanitized INTERNAL cloud routing rejected; PUBLIC-only enforced |
| v1.5 Extensions | AW-063, AW-064 | Electron adapter NO-GO; bounded FDC3 subset kept |

## v1.1–v1.5 outcomes

- **v1.1:** clean physical Track B hero (live LLM provenance) and deterministic Track A,
  local capture/FFmpeg media pipeline, social preview/narrated English video, WT/UI evidence.
- **v1.2:** independent WebView2 chart process with local-only JavaScript, strict host→JavaScript
  typed-context bridge, runtime fallback and Windows physical E2E.
- **v1.3:** per-capability provider configuration, Apache-2.0 local profile and credential lifecycle,
  120-item labelled gold corpus, live OpenAI evaluation plus local-host measurement; TTFT explicit
  limitations recorded rather than fabricated.
- **v1.4:** ADR-011 **rejects** sanitized INTERNAL cloud routing for v1.x; cloud stays PUBLIC-only,
  the latent policy branch is hard-disabled and the token vault is local-only.
- **v1.5:** ADR-012 Electron adapter **NO-GO** (measured footprint; existing WebView2 evidence
  sufficient) and ADR-013 keeps the bounded FDC3 subset with an explicit rejected-surface matrix.

## Release history

Releases, newest first, with verification links: see [Project status](Project-Status#release-history).

## Issue governance

- Every issue has problem/outcome, scope/non-goals, technical notes, dependencies, testable
  acceptance criteria, required CI/Windows evidence, files and security/privacy considerations.
- An issue closes only when every acceptance criterion and linked PR/CI/physical evidence pass.
- Status vocabulary: Proposed / In Progress / In Review / Accepted / Deferred.
- Manual checks that will not be performed are recorded as **won't test / accepted known
  limitation**, never as PASS.
- No dates are used as milestones; completion is evidenced by links, tests and releases.
