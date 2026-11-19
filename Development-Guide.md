# Development Guide

## Prerequisites

- .NET 10 SDK (the repository pins SDK 10.0.100 and rolls forward to the latest 10.0 feature band).
- Windows 11 x64 for the WPF shell/sample windows; Linux is supported for the cross-platform core, headless hosts and full test suite.

## Build and verify

```bash
dotnet build AetherWorkspace.slnx -c Release   # warnings are errors
dotnet test  AetherWorkspace.slnx -c Release   # current suite incl. multi-process E2E, fault injection, FDC3 and evaluation contracts
./scripts/demo.sh                              # reference workflow demo (Linux/headless)
./scripts/verify.sh                            # build + tests + demo
pwsh ./scripts/demo.ps1                        # Windows named-pipe demo
```

Measured benchmark baselines: [docs/BENCHMARKS.md](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/BENCHMARKS.md).

## Implementation order

Follow the milestone order in [Roadmap](Roadmap) and the issue backlog. Attempt
`AW-` issues only after their prerequisites are satisfied; every change needs normal,
failure and authorization-denied test coverage where applicable.

## Contribution rules

- Synthetic data only; no real customer/financial data or credentials.
- Never bypass the deterministic executor, policy engine or egress gateway.
- Keep warnings-as-errors green; update docs/ADR/limitations when claims change.
- Windows-specific claims require Windows CI evidence.
- Full rules: [CONTRIBUTING](https://github.com/SergeyGer/AetherWorkspace/blob/main/CONTRIBUTING.md) · security: [SECURITY](https://github.com/SergeyGer/AetherWorkspace/blob/main/SECURITY.md).

## Environment notes

- Windows named pipes and WPF paths are compile-verified on non-Windows agents; the Windows CI job runs build/tests/demo.
- Headless sample processes + Unix domain sockets are the deterministic CI/E2E substitute.
- Local cloud model adapters are optional and disabled by default; provider use requires explicit consent and an allowed classification.

## Windows WPF UI automation

`tests/Aether.Shell.UiTests` (FlaUI/UIA3) is built and executed only by the dedicated
`Windows WPF UI automation (FlaUI)` CI job (it is intentionally not part of
`AetherWorkspace.slnx`). Locally on Windows:

```powershell
dotnet build AetherWorkspace.slnx -c Release
dotnet build tests/Aether.Shell.UiTests/Aether.Shell.UiTests.csproj -c Release
dotnet test  tests/Aether.Shell.UiTests/Aether.Shell.UiTests.csproj -c Release --no-build
```

## Delivered scope

All milestone v0.1–v1.5 work is delivered; see the [Roadmap](Roadmap) and
[execution plan](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/planning/v1.1-v1.5-execution-plan.md).
The current tree includes the WebView2 chart host/bridge, hybrid-AI provider configuration and
evaluation tooling, and the privacy-gateway/extension decisions. Local Windows demo capture is
documented in the [Windows 11 Demo Capture Runbook](Windows-11-Demo-Capture-Runbook).
