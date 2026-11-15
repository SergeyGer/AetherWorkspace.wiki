# Testing Strategy – Windows 11 Reference Desktop

Implements **Technical Specification / Addendum A01** (Windows 11 reference desktop automated
testing strategy) for the v0.4–v0.5 scope.

## Lanes

| Lane | Environment | Role |
|---|---|---|
| L1 | GitHub Actions Ubuntu | contracts, unit/security, FDC3/DACP, headless E2E, provider mocks, OS-level blocked egress |
| W1 | GitHub Actions Windows | WPF build, real Named Pipes, workflow demo, IPC benchmark, firewall egress check, FlaUI UI automation, Named-Pipes GUI E2E |
| R1 | Physical Windows 11 laptop (interactive, unlocked) | authoritative GUI/DPI/monitor/focus evidence |
| H1 | Hetzner Linux VPS (optional) | long-running/exploratory headless runs |

The laptop is **never** a GitHub self-hosted runner. Only a reviewed full 40-hex SHA is executed
locally; locked/asleep sessions are `SKIPPED`, never forced. GitHub CI remains the mandatory gate.

## Published run lifecycle

![Reference Desktop: Automated Test Run](https://raw.githubusercontent.com/SergeyGer/AetherWorkspace/main/docs/testing/reference-desktop-automated-test-run.png)

Trigger → Trust → Preflight → Prepare → Execute → Assert/Capture → Cleanup → Result.

## v0.4 test IDs

WT-04-01 Named-Pipes reference workflow · WT-04-02 RESTRICTED/UNKNOWN no cloud egress ·
WT-04-03 detector escalation · WT-04-04 token vault lifecycle · WT-04-05 consent/provider health ·
WT-04-06 adversarial plan denial · WT-04-07 UIA contract · WT-04-08 evidence scrubbing.

Automated coverage: `tests/Aether.Shell.UiTests` (shell smoke/workflow),
`tests/Aether.Desktop.E2E.Tests` (named-pipe GUI E2E + privacy assertions) in the Windows UI CI
lane; portable privacy tests in the L1 lane. Physical-device run evidence is recorded via
`tools/windows-test/Run-AetherTests.ps1` (`run-result.json` + environment manifest), retained
locally and curated manually.

## Docs

- [Windows 11 reference strategy](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/windows11-reference.md)
- [Reference Desktop lifecycle](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/reference-desktop.md)
- [Local orchestrator](https://github.com/SergeyGer/AetherWorkspace/blob/main/tools/windows-test/README.md)

Issues AW-039–AW-048 track the remaining physical-desktop and v0.5 work.
