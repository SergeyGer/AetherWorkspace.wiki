# Decision log

| ADR | Decision | Status | Document |
|---|---|---|---|
| ADR-001 | .NET 10 LTS + C# 14; Windows 11 reference desktop, cross-platform core | Accepted | [ADR-001](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-001-dotnet10-windows-baseline.md) |
| ADR-002 | gRPC/HTTP2 over local IPC (named pipes), Unix sockets for Linux dev/CI; no network listener | Accepted | [ADR-002](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-002-grpc-over-local-ipc.md) |
| ADR-003 | Separate untrusted AI planning from deterministic execution | Accepted (mandatory) | [ADR-003](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-003-separate-planning-and-execution.md) |
| ADR-004 | Fail-closed classification, deny-by-default cloud policy and explicit consent | Accepted (mandatory) | [ADR-004](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-004-fail-closed-data-policy.md) |
| ADR-005 | MVP uses deterministic top-level window arrangement; docking excluded and not evaluated | Accepted | [ADR-005](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-005-top-level-window-arrangement.md) |
| ADR-006 | Declared bounded FDC3 3.0 alignment, no conformance claim | Accepted | [ADR-006](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-006-bounded-fdc3-subset.md) |
| ADR-007 | No network listener and no telemetry egress by default | Accepted (mandatory) | [ADR-007](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-007-local-only-no-telemetry.md) |
| ADR-008 | Reference workflow uses 6 actions; library default stays 5 (documented deviation) | Accepted | [ADR-008](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/ADR-008-reference-workflow-action-budget.md) |

New architecture decisions that constrain future work should be added as ADRs in the
repository and linked here.
