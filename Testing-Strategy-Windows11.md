# Testing strategy – Windows 11 reference desktop

Implements the Windows 11 reference-desktop automated testing strategy for the current release
line. All claims answer to committed tests, sanitized evidence or the physical gate.

## Lanes

| Lane | Environment | Role |
|---|---|---|
| L1 | GitHub Actions Ubuntu | contracts, units/security, FDC3/DACP, headless E2E, provider mocks, blocked-egress check, deterministic evaluation baseline |
| W1 | GitHub Actions Windows | WPF/WebView2 build, real named pipes, workflow demo, IPC benchmark, firewall egress check, FlaUI UI automation, named-pipe GUI/WebView2 E2E |
| R1 | Physical Windows 11 laptop (interactive, unlocked) | authoritative GUI/DPI/monitor/focus evidence and the physical release gate |
| H1 | Hetzner Linux VPS (optional) | long-running/exploratory headless runs |

The laptop is never a GitHub self-hosted runner. Only a reviewed full 40-hex SHA is executed locally;
locked/asleep sessions are `SKIPPED`, never forced. GitHub CI remains the mandatory gate.

## Published run lifecycle

Trigger → Trust → Preflight → Prepare → Execute → Assert/Capture → Cleanup → Result.

## Test surfaces

- **Automated rows (latest physical gate):** portable 590/590, Windows UI 3/3, desktop E2E 8/8
  (including the real WebView2 bridge/fallback), layout05 4/4; zero inbound TCP listeners and clean
  worktree.
- **UI responsiveness:** 100-cycle physical measurement with command/frame percentiles and
  threshold assertions; report in the evidence directory.
- **WT-04/WT-05 matrix:** per-ID ledger at `docs/testing/wt-matrix.md`; automated rows PASS,
  dual-monitor restore/fallback PASS, five manual rows registered as **accepted known limitation
  (won't test), not PASS**.
- **Packaged bundle smoke:** release workflow extracts the Windows desktop ZIP, runs the bundled
  reference workflow (six steps), verifies no leaked owned processes and emits a sanitized manifest.
- **Release verification:** independent full-asset `VERIFY PASS` for desktop/headless/source/SBOM and
  SHA-256 checksums.

## Physical gate

`tools/windows-test/Run-PhysicalReleaseGate.ps1` runs trust → release-full → WT ledger → UI
measurement for an approved SHA. `-SkipMeasurements` skips only the UI measurement; the
reference-full suite and WT ledger are always part of a gate. `-SkipCapture` omits OBS media capture.

Sanitized evidence (labels; URLs retain the repository artifact names):
- [v1.2/WebView2 physical gate](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-18-v1.2-webview2-bridge.md)
  and the gate artifact directory;
- [UI responsiveness baseline](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/ui-responsiveness.md);
- [WT matrix](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/wt-matrix.md);
- [v1.5.2 hero intro/outro composition](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-19-v1.5.2-hero-intro-outro.md);
- [v1.5.1 final gate + approved video](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-19-v1.5.1-final-gate.md);
- [v1.5.1 earlier overall-PASS gate](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence/2026-11-19-v1.5.1-r1-gate.md);
- [v1.5.1 R1 gate runbook](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/v1.5.1-r1-gate.md);
- [Packaged-bundle smoke evidence](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/evidence).

Raw logs/screenshots stay local and are not committed. The laptop is never a GitHub runner.

## Docs

- [Windows 11 reference strategy](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/windows11-reference.md)
- [Reference Desktop lifecycle](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/testing/reference-desktop.md)
- [Local orchestrator](https://github.com/SergeyGer/AetherWorkspace/blob/main/tools/windows-test/README.md)
