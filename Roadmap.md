# Roadmap

Milestone names denote capability gates, not calendar deadlines. Each milestone is
defined by its GitHub issues; release labels only follow completed exit gates.

| Milestone | Issues | Current status |
|---|---|---|
| M0 | [AW-001](https://github.com/SergeyGer/AetherWorkspace/issues/1), [AW-002](https://github.com/SergeyGer/AetherWorkspace/issues/2), [AW-003](https://github.com/SergeyGer/AetherWorkspace/issues/3), [AW-004](https://github.com/SergeyGer/AetherWorkspace/issues/4), [AW-005](https://github.com/SergeyGer/AetherWorkspace/issues/5), [AW-006](https://github.com/SergeyGer/AetherWorkspace/issues/6) | Complete — foundation implemented with tests and evidence |
| v0.1.0 | [AW-007](https://github.com/SergeyGer/AetherWorkspace/issues/7), [AW-008](https://github.com/SergeyGer/AetherWorkspace/issues/8), [AW-009](https://github.com/SergeyGer/AetherWorkspace/issues/9), [AW-010](https://github.com/SergeyGer/AetherWorkspace/issues/10), [AW-011](https://github.com/SergeyGer/AetherWorkspace/issues/11), [AW-012](https://github.com/SergeyGer/AetherWorkspace/issues/12), [AW-013](https://github.com/SergeyGer/AetherWorkspace/issues/13), [AW-014](https://github.com/SergeyGer/AetherWorkspace/issues/14), [AW-015](https://github.com/SergeyGer/AetherWorkspace/issues/15) | Complete — vertical slice implemented with multi-process E2E |
| v0.2.0 | [AW-016](https://github.com/SergeyGer/AetherWorkspace/issues/16), [AW-017](https://github.com/SergeyGer/AetherWorkspace/issues/17), [AW-018](https://github.com/SergeyGer/AetherWorkspace/issues/18), [AW-019](https://github.com/SergeyGer/AetherWorkspace/issues/19), [AW-020](https://github.com/SergeyGer/AetherWorkspace/issues/20) | Implemented for the tested scope — bounded queues/dedupe + RPC retries, hang/kill/broker-disconnect fault injection, heartbeat/restart, IPC benchmark, offline mode + provider health, rotating/retained hash-chained audit with cross-restart continuation. Windows reference benchmarks and OS-level blocked-egress capture remain |
| v0.3.0 | [AW-021](https://github.com/SergeyGer/AetherWorkspace/issues/21), [AW-022](https://github.com/SergeyGer/AetherWorkspace/issues/22), [AW-023](https://github.com/SergeyGer/AetherWorkspace/issues/23), [AW-024](https://github.com/SergeyGer/AetherWorkspace/issues/24) | Implemented for the declared bounded subset — `fdc3.instrument`/`fdc3.organization`, bounded intents and app-directory projection; v0.3.1 external standards interop increment (official FDC3 3.0 JSON schemas validated independently + deviation register). AW-024 closed for the practicable scope with runtime DACP interop vs FINOS Sail; user channels remain unsupported; no conformance claim |
| v0.4.0 | [AW-025](https://github.com/SergeyGer/AetherWorkspace/issues/25), [AW-026](https://github.com/SergeyGer/AetherWorkspace/issues/26), [AW-027](https://github.com/SergeyGer/AetherWorkspace/issues/27), [AW-028](https://github.com/SergeyGer/AetherWorkspace/issues/28), [AW-029](https://github.com/SergeyGer/AetherWorkspace/issues/29) | Not started |
| v0.5.0 | [AW-030](https://github.com/SergeyGer/AetherWorkspace/issues/30), [AW-031](https://github.com/SergeyGer/AetherWorkspace/issues/31), [AW-032](https://github.com/SergeyGer/AetherWorkspace/issues/32), [AW-033](https://github.com/SergeyGer/AetherWorkspace/issues/33) | Not started |
| v0.6.0 | [AW-034](https://github.com/SergeyGer/AetherWorkspace/issues/34), [AW-035](https://github.com/SergeyGer/AetherWorkspace/issues/35) | Not started |
| v1.0.0 | [AW-036](https://github.com/SergeyGer/AetherWorkspace/issues/36), [AW-037](https://github.com/SergeyGer/AetherWorkspace/issues/37), [AW-038](https://github.com/SergeyGer/AetherWorkspace/issues/38) | Not started |

## Notes

- The issue backlog is imported from the v3.0 GitHub Planning Kit (stable `AW-` ids).
- Dependencies between issues are recorded in the issue bodies; after import they should
  be linked as GitHub dependencies where appropriate.
- Windows-only components (named pipes, WPF shell/sample windows, Win32 window
  placement) are implemented and compile-verified; the Windows CI job provides runtime
  evidence. Cross-process docking is excluded from the MVP and not evaluated.
- See the [implementation status](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/IMPLEMENTATION_STATUS.md) for evidence and
  [limitations](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/limitations.md) for non-claims.
