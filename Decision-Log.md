# Decision log

| ADR | Decision | Status | Document |
|---|---|---|---|
| ADR-001 | .NET 10 LTS + C# 14; Windows 11 reference desktop, cross-platform core | Accepted | [ADR-001](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-001-dotnet10-windows-baseline.md) |
| ADR-002 | gRPC/HTTP2 over local IPC (named pipes), Unix sockets for Linux dev/CI; no network listener | Accepted | [ADR-002](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-002-grpc-over-local-ipc.md) |
| ADR-003 | Separate untrusted AI planning from deterministic execution | Accepted (mandatory) | [ADR-003](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-003-separate-planning-and-execution.md) |
| ADR-004 | Fail-closed classification, deny-by-default cloud policy and explicit consent | Accepted (mandatory) | [ADR-004](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-004-fail-closed-data-policy.md) |
| ADR-005 | Deterministic top-level window arrangement; docking excluded and not evaluated | Accepted | [ADR-005](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-005-top-level-window-arrangement.md) |
| ADR-006 | Declared bounded FDC3 3.0 alignment, no conformance claim | Accepted | [ADR-006](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-006-bounded-fdc3-subset.md) |
| ADR-007 | No network listener and no telemetry egress by default | Accepted (mandatory) | [ADR-007](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-007-local-only-no-telemetry.md) |
| ADR-008 | Reference workflow uses 6 actions; library default stays 5 | Accepted | [ADR-008](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-008-reference-workflow-action-budget.md) |
| ADR-009 | v1.x cloud routing is PUBLIC-only; no INTERNAL/RESTRICTED cloud | Accepted | [ADR-009](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-009-public-only-cloud-policy.md) |
| ADR-010 | Template-based contract studio; no arbitrary artifact generation | Accepted | [ADR-010](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-010-template-based-contract-studio.md) |
| ADR-011 | Reject sanitized INTERNAL cloud routing for v1.x; hard-disable the latent policy branch | Accepted (mandatory) | [ADR-011](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-011-reject-sanitized-internal-cloud-routing.md) |
| ADR-012 | Electron adapter proof-of-concept: NO-GO for v1.x | Accepted | [ADR-012](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-012-electron-adapter-no-go.md) |
| ADR-013 | Keep the bounded FDC3 subset; reject broader channels/contexts/intents/directory surfaces | Accepted | [ADR-013](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-013-no-broader-fdc3-surface.md) |
| ADR-014 | Trusted launch-selection context adjacent to the untrusted plan; Strict whole-plan preflight | Accepted | [ADR-014](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-014-trusted-launch-selection-context.md) |

New architecture decisions that constrain future work should be added as ADRs in the repository and
linked here.
