# Roadmap

Milestone names denote capability gates, not calendar deadlines. Every work item is a GitHub Issue
with acceptance criteria; a milestone closes only when its required issues close with evidence.
The reviewed plan index is
[`docs/planning/v1.1-v1.5-execution-plan.md`](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/planning/v1.1-v1.5-execution-plan.md).

## Completed milestones

| Milestone | Issues | Status |
|---|---|---|
| M0 foundations | [AW-001…AW-006](https://github.com/SergeyGer/AetherWorkspace/issues?q=is%3Aissue+AW-00) | Complete — contracts, broker, threat model, benchmarks, CI |
| v0.1.0 MVP | [AW-007…AW-015](https://github.com/SergeyGer/AetherWorkspace/issues/7) | Complete — three-process workflow, guarded executor, policy denials, E2E |
| v0.2.0 reliability | [AW-016…AW-020](https://github.com/SergeyGer/AetherWorkspace/issues/16) | Complete for the tested scope — bounded queues/dedupe, fault injection, heartbeat/restart, audit, benchmarks |
| v0.3.0 bounded FDC3 | [AW-021…AW-024](https://github.com/SergeyGer/AetherWorkspace/issues/21) | Complete for the declared subset — contexts/intents/app-directory, official schema validation, DACP interop; no conformance claim |
| v0.4.0 privacy/model routing | [AW-025…AW-029](https://github.com/SergeyGer/AetherWorkspace/issues/25) | Released — detectors/escalation, token vault, model router, evaluation smoke, Windows 11 R1 evidence |
| v0.5.0 layouts/Inspector | [AW-031…AW-033](https://github.com/SergeyGer/AetherWorkspace/issues/31) | Released — durable multi-monitor layouts, Live Inspector, sanitized diagnostics export |
| v0.6.0 contract studio | [AW-034…AW-035](https://github.com/SergeyGer/AetherWorkspace/issues/34) | Released — review-only template draft/validation gate |
| v1.0.0 reproducible release | [AW-036…AW-038](https://github.com/SergeyGer/AetherWorkspace/issues/36) | Released — clean-machine desktop bundle, evidence, SBOM/checksums |
| v1.0.1/v1.0.2 corrective | [gap-assessment response](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/audit/2026-11-16-gap-assessment-response.md) | Released — desktop packaging, evidence-governance fixes, packaged self-test/diagnostics, clean-machine desktop verification |

## Active milestones (execution brief v1.1–v1.5)

**v1.1 — Demo-ready — ✅ released as v1.1.0 (2026-11-18)** (hero demo + local recording pipeline + v1.0 measurement gaps):
[#75 AW-047](https://github.com/SergeyGer/AetherWorkspace/issues/75) storyboard/tests-to-scene ✅ ·
[#76 AW-048](https://github.com/SergeyGer/AetherWorkspace/issues/76) catalog/chart fixtures ✅ ·
[#77 AW-049](https://github.com/SergeyGer/AetherWorkspace/issues/77) Watchlist context publish ✅ ·
[#78 AW-050](https://github.com/SergeyGer/AetherWorkspace/issues/78) Risk/Chart real render sync ✅ ·
[#79 AW-051](https://github.com/SergeyGer/AetherWorkspace/issues/79) compact demo layout ✅ ·
[#80 AW-052](https://github.com/SergeyGer/AetherWorkspace/issues/80) PID/transport/trace/denial evidence ✅ ·
[#81 AW-053](https://github.com/SergeyGer/AetherWorkspace/issues/81) optional LLM provenance (Track B) ✅ ·
[#82 AW-054](https://github.com/SergeyGer/AetherWorkspace/issues/82) clean bundle startup gate — ✅ closed on the v1.1.0 release run (packaged smoke PASS) ·
[#83 AW-055](https://github.com/SergeyGer/AetherWorkspace/issues/83) local capture harness — ✅ delivered/validated ·
[#84 AW-056](https://github.com/SergeyGer/AetherWorkspace/issues/84) media pipeline/README hero — ✅ delivered/validated ·
[#93 AW-065](https://github.com/SergeyGer/AetherWorkspace/issues/93) WT-04/WT-05 matrix (gap G-04) — ✅ automated PASS; manual rows are formal exceptions (#120) ·
[#94 AW-066](https://github.com/SergeyGer/AetherWorkspace/issues/94) UI responsiveness (gap G-06) — ✅ 100-cycle physical report accepted

**v1.2 — Heterogeneous UI:**
[#85 AW-057](https://github.com/SergeyGer/AetherWorkspace/issues/85) WebView2 Chart app ·
[#86 AW-058](https://github.com/SergeyGer/AetherWorkspace/issues/86) typed-context WebView2 bridge

**v1.3 — Hybrid AI:**
[#87 AW-059](https://github.com/SergeyGer/AetherWorkspace/issues/87) provider-agnostic configuration ·
[#88 AW-060](https://github.com/SergeyGer/AetherWorkspace/issues/88) ≥100-command gold corpus + metrics (gap G-02) ·
[#95 AW-067](https://github.com/SergeyGer/AetherWorkspace/issues/95) local model/credential lifecycle (gap G-10)

**v1.4 — Privacy gateway:**
[#89 AW-061](https://github.com/SergeyGer/AetherWorkspace/issues/89) INTERNAL-cloud security decision (gap G-03) ·
[#90 AW-062](https://github.com/SergeyGer/AetherWorkspace/issues/90) conditional tokenization/adversarial egress (gap G-03)

**v1.5 — Extensions:**
[#91 AW-063](https://github.com/SergeyGer/AetherWorkspace/issues/91) Electron PoC evaluation ·
[#92 AW-064](https://github.com/SergeyGer/AetherWorkspace/issues/92) broader FDC3 evaluation (gap G-07)

## v1.1 progress

AW-047…AW-052 are accepted (two automated increments, 2026-11-17): execution plan/storyboard/
capture runbook; three-instrument catalog; Watchlist→Risk→Chart typed-context synchronization
automated in the Windows UI CI lane with echo-loop audit assertion; deterministic demo-grid layout
with a compact Demo layout action; real PID/app-id/transport badges and readable Inspector evidence
events. Evidence: [increment 1](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-17-v1.1-interactive-ticker-sync.md)
· [increment 2](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-17-v1.1-demo-layout-process-evidence.md).

AW-053 is accepted with a real PUBLIC LLM smoke (`planner=cloud-plan`, `usedModel=true`, 6/6
validated steps, one PUBLIC-only external attempt): evidence
[live LLM smoke](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-17-v1.1-live-llm-public-smoke.md).
AW-054 packaged-bundle smoke is automated in the release workflow and closes on the v1.1.0 release
run. Measurement tooling is ready: AW-065 per-WT ledger/exporter and AW-066 shell frame/command/memory
telemetry + 100-cycle local runner (CI runs a 3-cycle smoke). Physical Windows 11 runs are the
remaining gate. Next: local capture harness/media pipeline (AW-055/AW-056), with Track B
(LLM-assisted) as the primary hero video and Track A as the deterministic track.

Next: AW-051/052/054 desktop polish/evidence, AW-065/066 measurements, AW-053 optional LLM,
AW-055/056 local capture and media pipeline.

## Execution architecture

- Remote Linux engineering (DeepSeek Harness/Hetzner) writes code/tests/scripts/PRs and runs Linux
  suites; it does **not** operate the laptop desktop or record video.
- The Windows 11 laptop executes GUI automation and OBS/FFmpeg capture locally under an approved
  SHA. No inbound remote control and no public self-hosted runner on the laptop.
- See [Demo & Video Production](Demo-and-Video-Production) and the
  [Windows 11 Demo Capture Runbook](Windows-11-Demo-Capture-Runbook).

## Issue governance

- Issue template: problem/outcome, scope/non-goals, technical notes, dependencies, testable
  acceptance criteria, CI/Windows 11 evidence, files, security/privacy, Definition of Done.
- Close an issue only when every acceptance criterion and linked PR/CI/reference-laptop evidence
  pass. Defer unbuilt work explicitly instead of marking it complete.
- Status vocabulary: Proposed / In Progress / In Review / Accepted / Deferred.

## v1.2 progress

The v1.2 WebView2 chart and bridge are implemented and merged on `f984953` (#127): independent
`sample.chart.webview2` process, strict .NET→JavaScript context projection, all three synthetic
tickers acknowledged by the local renderer, forced fallback path, packaging/CI wiring and unit/E2E
coverage. Windows UI CI is green including the real WebView2 renderer. A physical Windows 11
reference-desktop run is still required before #85/#86 close; evidence lands after the gate.

## v1.3 progress

Per-capability providers and fail-closed config (#87), the Apache-2.0 `qwen2.5:7b` local profile and
credential lifecycle adapter (#95, measured on a fresh Linux host: 4.9 GB RSS, ~23.5 s latency,
limited 4-item scope), and the ≥100-command gold corpus with a live OpenAI evaluation (#88) are
merged. Live result: semantic plan accuracy
98.75%, denial accuracy 100%, TTFT p50/p95/p99 531/822/1213 ms, latency 1633/2172/2724 ms, estimated
cost $0.026556 over 2 trials/240 requests; hardware fingerprint and sanitized report are committed.

## v1.4 progress

The v1.4 privacy-gateway gate is closed as a **rejection** (#89/#90): ADR-011 keeps cloud PUBLIC-only,
hard-disables the latent sanitized-INTERNAL branch, keeps the token vault local-only and proves
default denial/zero external attempts. No zero-leak/PII/tokenization claim is made.

## Released: v1.5.0 (2026-11-19)

Cumulative v1.2–v1.5 release published: Windows x64 desktop bundle, headless binaries, source, SPDX
SBOM and checksums; packaged smoke PASS (6 steps, 0 leaks) and independent full-asset verification
**VERIFY PASS** (SPDX 65 packages). Physical v1.2 gate PASS on approved SHA `85e5466` (portable
590/590, Windows UI 3/3, desktop E2E 8/8 including WebView2 bridge/fallback, layout05 4/4; UI 100
cycles 0 threshold violations). Local profile measured on a fresh Linux host; live OpenAI evaluation
98.75% plan / 100% denial. The only remaining follow-up is #120 (manual WT-05 matrix formal
exceptions).

## v1.5 progress

Both extension evaluations are closed as explicit scope decisions: Electron adapter **NO-GO**
(ADR-012; measured ~151 MiB vs ~3.6 MiB bundle, existing WebView2 evidence sufficient) and FDC3
surface **no expansion** (ADR-013; rejected-surface matrix + tests). Remaining milestone work:
physical v1.2 WebView2 gate and the v1.3 local-model measurement (#95), then release/tag.
