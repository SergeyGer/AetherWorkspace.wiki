# Release criteria

Release tags follow completed milestone exit gates; no calendar commitments are implied.
The authoritative gates are in the [Implementation & Release Plan v3.0](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/planning/implementation-release-plan-v3.0.md).

| Gate | Required evidence | Current status |
|---|---|---|
| M0 → v0.1 | IPC feasibility, HWND decision, policy baseline, benchmark method, CI skeleton | **Met** (docking decision: excluded/deferred and not evaluated; documented in ADR-005) |
| v0.1 exit | Fully automated three-app synthetic workflow; policy denials and offline path demonstrated | **Met** (`tests/Aether.E2E.Tests`, demo scripts) |
| v0.2 exit | Fault injection and baseline latency results; no process cascade or runaway queues | **Partial** — crash/restart and latency baselines exist; full fault-injection matrix and Windows reference benchmarks pending |
| v0.3 exit | Published FDC3 3.0 subset matrix with interoperability evidence | **Partial** — honest subset matrix written; intents/user channels/external interop not implemented |
| v0.4 exit | Privacy egress report, model evaluation harness, selected-model evidence | **Not met** |
| v0.5 exit | Desktop UX tests, Inspector usability, docking risk decision | **Not met** |
| v0.6 exit | Generated artifacts validated by compiler/parser with developer sign-off | **Not met** |
| v1.0 exit | Fresh-install reproduction, SBOM/licence review, threat model, demos, docs and signed-off acceptance matrix | **Not met** |

## Universal release-blocking checks

- Release build succeeds with warnings-as-errors on Linux and Windows CI.
- Full test suite green, including the 100-entry unsafe-plan corpus and RESTRICTED/UNKNOWN zero-external-call regressions.
- No real or customer data, credentials or provider tokens in the tree; synthetic-content policy reviewed.
- No unverified compliance, performance or interoperability claim in docs or release notes.
- Threat model, limitations, benchmarks and ADR index updated for the claimed scope.
