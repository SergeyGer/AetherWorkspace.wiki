# AetherWorkspace Wiki

AetherWorkspace is an independent, vendor-neutral **reference implementation** of a
local-only desktop interoperability workspace: a policy-aware AI planner proposes a
versioned `ActionPlan`, a deterministic executor validates/authorizes every step, and a
local broker drives three independent synthetic desktop applications over authenticated
local IPC (gRPC over Windows named pipes, Unix domain sockets on Linux dev/CI).

All data in the repository and demos is **synthetic**. This project is not production
software and makes no compliance, conformance or performance guarantees.

**CI status:** green on Linux and Windows — build, 333 tests, headless reference demo and
Windows named-pipe demo ([CI runs](https://github.com/SergeyGer/AetherWorkspace/actions/workflows/ci.yml)).

## Current status

| Area | Status |
|---|---|
| M0 feasibility & engineering foundations (AW-001…AW-006) | **Complete** |
| v0.1.0 MVP vertical slice (AW-007…AW-015) | **Complete** — three-process workflow, guarded executor, private summary, denial paths, E2E |
| v0.2.0 reliability & observability (AW-016…AW-020) | **Implemented for the tested scope** — bounded queues/dedupe + RPC retries, hang/kill/broker-disconnect fault injection, heartbeat/restart, IPC benchmark baseline, offline mode + provider health, rotating/retained hash-chained audit with cross-restart continuation. Windows reference benchmarks and OS-level blocked-egress capture remain |
| v0.3.0 bounded FDC3 (AW-021…AW-024) | **Implemented for the declared bounded subset** — `fdc3.instrument` + `fdc3.organization` contexts, bounded intent resolution (`ViewInstrument`/`ViewAnalysis`/`ViewChart`), app-directory subset; v0.3.1 added official FDC3 3.0 JSON-Schema validation with an independent Python validator + deviation register. No conformance claim — AW-024 closed for the practicable scope: official FDC3 3.0 JSON-Schema validation + runtime DACP interop with FINOS Sail (5/5 checks). Third-party conformance runner not applicable |
| v0.4.0…v1.0.0 | **Not started** |

The authoritative evidence lives in the repository: tests, demo scripts, benchmark
records and status documents. If a claim is not backed by a test or measured baseline, it
is not made.

## Start here

- [README](https://github.com/SergeyGer/AetherWorkspace/blob/main/README.md) — overview, status, quick start
- [Quick start](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/quickstart.md) — build, run and demo instructions
- [Implementation status](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/IMPLEMENTATION_STATUS.md) — AW-001…AW-038 with evidence
- [Architecture](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/architecture/overview.md) · [ADRs](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/)
- [Threat model](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/security/threat-model.md) · [Limitations](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/limitations.md)
- [Benchmarks](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/BENCHMARKS.md) · [FDC3 supported subset](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/fdc3/supported-subset.md)
- [Issues](https://github.com/SergeyGer/AetherWorkspace/issues) · [Milestones](https://github.com/SergeyGer/AetherWorkspace/milestones) · [Planning baseline](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/planning/)

## Ground rules

- Synthetic data only; no real financial or personal data, no credentials in the repo.
- AI output is an untrusted proposal; deterministic validation/authorization/execution.
- Cloud is disabled by default; RESTRICTED/UNKNOWN data never reaches a cloud provider.
- No network listener and no telemetry egress by default.

**Windows 11 R1 evidence:** first physical reference-desktop `release-full` run passed on 2026-11-16 for v0.4.0 (sanitized summary in the wiki Testing Strategy page). v0.4.1 patch records the evidence and fixes TRX counter aggregation.
