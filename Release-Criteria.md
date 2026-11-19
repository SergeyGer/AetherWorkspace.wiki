# Release criteria

Release tags follow completed milestone exit gates; no calendar commitments are implied. The
authoritative gates are in the [Implementation & Release Plan v3.0](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/planning/implementation-release-plan-v3.0.md)
and the [execution plan](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/planning/v1.1-v1.5-execution-plan.md).

| Gate | Required evidence | Current status |
|---|---|---|
| M0 → v0.1 | IPC feasibility, window-arrangement decision, policy baseline, benchmark method, CI skeleton | **Met** (docking excluded; ADR-005) |
| v0.1 exit | Automated three-app synthetic workflow; policy denials and offline path demonstrated | **Met** (`tests/Aether.E2E.Tests`, demo scripts) |
| v0.2 exit | Fault injection and baseline latency; no process cascade or runaway queues | **Met for tested scope** (crash/restart, bounded queues, benchmarks) |
| v0.3 exit | Published FDC3 3.0 subset matrix with interoperability evidence | **Met for declared subset** (official schema validation + DACP interop; no conformance claim) |
| v0.4 exit | Privacy egress report, model-evaluation harness, selected-model smoke | **Met** (privacy routing/egress tests, evaluation harness, provider smokes) |
| v0.5 exit | Desktop UX tests, Inspector usability, docking risk decision | **Met** (layout/Inspector/diagnostics tests + physical layout evidence) |
| v0.6 exit | Generated artifacts validated by parser/compiler with developer sign-off | **Met for review-only studio** (bounded drafts, validation gate, explicit apply) |
| v1.0 exit | Fresh-install reproduction, SBOM/licence review, threat model, demos, docs/acceptance matrix | **Met** (reproducible release, SBOM/checksums, threat model, acceptance evidence) |
| v1.0.1/v1.0.2 | Corrective release, Windows desktop bundle, clean-machine verification | **Met** (packaged smoke/self-test/diagnostics; full-asset `VERIFY PASS`) |
| v1.1 exit | Demo-ready hero, capture/media pipeline, WT/UI measurement evidence | **Met** (physical Track B gate, narrated hero, WT ledger + 100-cycle UI report; manual rows accepted limitation) |
| v1.2 exit | Independent WebView2 chart + typed-context bridge, Windows physical E2E | **Met** (physical gate desktop E2E 8/8 incl. WebView2 bridge/fallback) |
| v1.3 exit | Provider configuration, ≥100-command evaluation, local profile/credential lifecycle | **Met** (live OpenAI report 98.75%/100%, deterministic baseline, local-host profile measurement) |
| v1.4 exit | Explicit security decision; default-denial tests | **Met** (ADR-011 rejects sanitized INTERNAL cloud; hard-disabled branch) |
| v1.5 exit | Explicit extension decisions with evidence | **Met** (ADR-012 Electron NO-GO; ADR-013 bounded FDC3 subset) |

## Universal release-blocking checks

- Release build succeeds with warnings-as-errors on Linux and Windows CI.
- Required lanes green: Linux build/tests/headless; Windows build/tests/named-pipe demo; Windows WPF
  UI automation (including WebView2); CodeQL.
- Full test suite green, including the unsafe-plan corpus and RESTRICTED/UNKNOWN zero-external-call
  regressions.
- No real or customer data, credentials or provider tokens in the tree; synthetic-content policy
  reviewed.
- No unverified compliance, performance or interoperability claim in docs or release notes.
- Threat model, limitations, benchmarks and ADR index updated for the claimed scope.
- Manual checks not performed are recorded as **won't test / accepted known limitation**, never PASS.
- Release assets verified with `tools/release/Verify-Release.ps1` (`VERIFY PASS`) and packaged smoke.
