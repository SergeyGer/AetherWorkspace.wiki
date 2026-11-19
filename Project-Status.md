# Project status and evidence

Authoritative, versioned status for AetherWorkspace. Detailed automated evidence lives in the
repository tests/scripts; physical-desktop evidence is summarized in the
[Windows 11 testing strategy](Testing-Strategy-Windows11).

## Milestones

| Milestone | Status | Evidence |
|---|---|---|
| M0 feasibility & foundations (AW-001…AW-006) | **Complete** | Solution/CI skeleton, versioned Protobuf + JSON contracts, local transport prototype, deny-by-default policy, threat model/ADRs, benchmark harness |
| v0.1.0 MVP (AW-007…AW-015) | **Complete** | One automated three-process synthetic workflow (launch/publish/arrange/summarize), authenticated sessions and capability checks, deterministic guarded executor, private local summary, denial and cloud-denial paths, 100-entry unsafe-plan corpus |
| v0.2 reliability (AW-016…AW-020) | **Implemented for the tested scope** | bounded queues/FIFO/dedup + idempotent RPC retries, hang/kill/broker-disconnect fault injection, heartbeat + bounded restart, IPC benchmark baseline, offline mode with provider health, rotating/retained hash-chained audit |
| v0.3 bounded FDC3 (AW-021…AW-024) | **Implemented for the declared subset** | `fdc3.instrument` + `fdc3.organization` contexts on `default` channel, provenance, bounded intents (`ViewInstrument`/`ViewAnalysis`/`ViewChart`), app-directory subset, official FDC3 3.0 JSON-Schema validation + deviation register, DACP interop with FINOS Sail (5/5 checks). No conformance claim |
| v0.4 privacy, model routing, evidence (AW-025…AW-029) | **Complete** | classifier escalation, session token vault, capability-based model router/eval, OpenAI/Gemini/local provider smokes, Windows 11 R1 test infrastructure and physical `release-full` evidence |
| v0.5 durable layouts, Inspector, diagnostics (AW-031…AW-033) | **Released (v0.5.0)** | strict workspace-layout model/planner + atomic store, Save/Restore RPC with capabilities/audit, Windows display topology (device/work-area/DPI), WT-05 layout suite (`layout05`) in CI + reference orchestrator; physical dual-monitor run PASS (484/484 at that increment, later 491/491 release run); WPF Live Inspector timeline; sanitized local diagnostics export (no telemetry) |
| v0.6 contract studio (AW-034…AW-035) | **Released (v0.6.0)** | review-only bounded draft generators (registry/proto/schema), untrusted staging envelopes, CLI generate/review/apply `--confirm`, validation gate with breaking-change classification + forbidden paths; contracts suite 63/63; Windows CLI smoke |
| v1.0 reproducible release (AW-036…AW-038) | **Released (v1.0.0), corrective v1.0.1** | AW-036 release-verification script + reproducibility guide (verified v0.6.0 assets: VERIFY PASS, SPDX-2.2, 64 packages); final documentation/narrated demo and acceptance gate pending |
| v1.0.2 packaged-desktop diagnostics/verification | **Released (clean-machine verified)** | Windows bundle self-test + diagnostics collector; WPF sample heartbeat/diagnostics; real-WPF-sample CI regression (WT-04-09). Clean-machine: assets VERIFY PASS, self-test 6/6 steps, GUI 6/6 Succeeded with three open WPF windows — G-01/G-11 closed |
| v1.0.1 corrective release (post-v1.0 gap assessment) | **Released** | Windows x64 WPF desktop bundle in releases (Shell + 3 WPF apps + broker + launcher), docs reconciliation, R1 provenance record, machine-readable acceptance manifest; remaining findings explicitly dispositioned (PUBLIC-only cloud ADR-009, template-based studio ADR-010, planned v1.1 gaps) |
| AW-030 owned-window docking | **Not planned** | no go decision from the feasibility spike; top-level arrangement remains the supported path |

## Quality gates

- **Required CI checks:** Linux build/tests/headless demo; Windows build/tests/named-pipe demo; Windows WPF UI automation (FlaUI). Branch protection requires a PR, those checks and no force-push.
- **Local reference-desktop lane (R1):** physical Windows 11 laptop runs `release-full`/`daily-smoke` profiles with an approved 40-hex SHA and deterministic per-project TRX counters.
- **Evidence rules:** no machine/user names or screenshots in the repository; raw logs stay local and are sanitized into `docs/testing/evidence/`.
- **Test totals (current):** portable suite grows with each feature; see repository test output and release notes for the versioned counters. v0.5.0 physical release run: **491 passed / 0 failed**.

## Releases

Tags `v0.1.0` … `v0.6.0` publish portable binaries, source snapshot, SPDX SBOM and
`SHA256SUMS`; verify with [Verify-Release.ps1](../tools/release/Verify-Release.ps1) as
described in the reproducibility guide. Release notes summarize scope, evidence and known
boundaries. The latest desktop-milestone evidence remains the v0.5.0 dual-monitor run.

## Links

- [v1.0.2 clean-machine evidence](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-16-windows11-v1.0.2-desktop-bundle.md)
- [Gap-assessment response and dispositions](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/audit/2026-11-16-gap-assessment-response.md)
- [Implementation status (repository mapping)](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/IMPLEMENTATION_STATUS.md)
- [Windows 11 testing strategy](Testing-Strategy-Windows11)
- [Repository layout](Repository-Layout) · [Known limitations](Known-Limitations)

## v1.1 demo and measurements

The primary Track B demo is validated on the physical reference laptop and the 100-cycle UI
responsiveness baseline is accepted. AW-065 manual WT rows are **formal exceptions, not PASS**,
tracked by #120.

## Released: v1.5.0 (2026-11-19)

All planned v1.2–v1.5 issues are closed and the cumulative release is published and verified. v1.2
physical gate PASS (`85e5466`, desktop E2E 8/8 incl. WebView2); v1.3 provider config + live/local
evaluation + local profile; v1.4 ADR-011 privacy rejection; v1.5 ADR-012/013 extension decisions.
Remaining follow-up: #120 manual WT matrix (formal exceptions from v1.1).

## v1.5 closed — extension decisions (2026-11-18)

Electron adapter NO-GO (ADR-012) and no broader FDC3 surface (ADR-013), with measured footprint and
rejection tests. v1.2/v1.3 code is merged; physical WebView2 gate and local-model measurement remain
the only open evidence items before the cumulative release.

## v1.4 closed — privacy gateway rejection (2026-11-18)

ADR-011 rejects sanitized INTERNAL cloud routing for v1.x; cloud stays PUBLIC-only, the latent policy
branch is hard-disabled and the token vault is local-only. #89/#90 closed with default-denial tests.

## v1.3 in progress — hybrid AI (2026-11-18)

Per-capability provider catalog, local planning route and credential lifecycle (#87/#95 closed;
local profile measured on a fresh Linux host: 4.9 GB RSS, ~23.5 s latency, limited scope), plus the
120-item gold corpus and live gpt-4o-mini evaluation (#88 closed: 98.75% plan / 100% denial,
measured TTFT). Only the v1.2 physical WebView2 gate remains before the cumulative release.

## v1.2 in progress — WebView2 bridge (2026-11-18)

Merged on `f984953`: independent WebView2 chart host (`sample.chart.webview2`), strict
host→JavaScript typed-context bridge for NRST/VEGA/ORIN, JS render acknowledgements, runtime
fallback, packaging/CI wiring and Windows E2E tests. Required CI is green; physical Windows 11
reference evidence and issue closure follow the operator gate.

## Released: v1.1.1 (2026-11-18)

Presentation patch published: narrated English hero published on YouTube (https://youtu.be/CFJJZX-QcnU),
clean capture rebuild with non-overlapping captions, final-state social preview, YouTube link added to
README and evidence. Release assets verified **VERIFY PASS**; no runtime/contract changes from v1.1.0.

## Released: v1.1.0 (2026-11-18)

`v1.1.0` is published and fully verified. The narrated English hero and final-state social preview
are on `main` as a presentation patch; **v1.1.1** follows operator review of the final media.

`v1.1.0` is published with Windows x64 desktop/headless/source/SBOM/checksums assets; packaged
bundle smoke PASS and independent full-asset verification returned **VERIFY PASS**. The clean
Track B hero capture, UI responsiveness baseline and WT formal exceptions are linked from the
Roadmap. The documented formal exceptions remain unverified and tracked by #120.
