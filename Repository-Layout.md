# Repository layout

| Path | Contents |
|---|---|
| `src/Aether.Contracts` | Protobuf envelopes/broker service, strict JSON models and schemas, contract-studio draft/validation gate |
| `src/Aether.Security` | classification, deny-by-default policy, egress gateway, consent, hash-chained audit, sanitized diagnostics builder |
| `src/Aether.Execution` | plan parser/validator, capability authorization, deterministic state machine, compensation |
| `src/Aether.AI` | deterministic command planner, optional cloud/local adapters, privacy-routed summarization |
| `src/Aether.Broker` (+ `.Client`) | local gRPC broker: registry, launcher, sessions, channels, windows, workspace-layout store, health, audit |
| `src/Aether.BrokerApp` | broker process host (local-only, endpoint handshake, `--layout-store`) |
| `src/Aether.Workflow` | end-to-end orchestration and typed action handlers |
| `src/Aether.Shell` / `.Headless` | WPF shell (Windows; Live Inspector tab, diagnostics export) and CI/E2E headless host (`--export-diagnostics`) |
| `src/Aether.SampleApps` / `.Headless` | three independent synthetic apps (WPF and headless) |
| `samples/` | trusted app registry, context catalog, synthetic fixtures |
| `tests/` | contracts, security, execution, AI, broker, workflow, FDC3, E2E and Windows-focused suites, negative corpora |
| `tools/` | contract studio CLI, Windows reference-desktop orchestrator, release verification |
| `benchmarks/` | BenchmarkDotNet microbenchmarks and measured IPC latency harness |
| `docs/` | architecture, ADRs, threat model, contracts/schemas, testing evidence, distribution verification, planning baseline |
| `scripts/` | demo, verification and benchmark helper scripts |

## Build and test

```bash
dotnet build AetherWorkspace.slnx -c Release   # warnings are errors
dotnet test  AetherWorkspace.slnx -c Release   # unit, contract, integration, E2E
```

The 100-entry unsafe-plan corpus, zero-external-call regressions for `RESTRICTED`/`UNKNOWN`,
audit-tamper/rotation tests, fault injection, multi-process E2E and Windows UI/desktop lanes
run in CI. Benchmarks: `docs/BENCHMARKS.md`.

## Technical design references

Architecture: `docs/architecture/overview.md`. Threat model: `docs/security/threat-model.md`.
ADRs: `docs/adr/`. Schemas: `docs/contracts/`. Planning baseline: `docs/planning/`.
