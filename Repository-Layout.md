# Repository layout

| Path | Purpose |
|---|---|
| `src/Aether.Contracts` | Protobuf/gRPC contracts, strict JSON models, schemas, bridge contracts, error codes |
| `src/Aether.Security` | Classification, policy, egress gateway, audit, token vault, credential sources |
| `src/Aether.Execution` | Plan validation, capability authorization, deterministic executor |
| `src/Aether.AI` | Deterministic grammar, cloud/local plan adapters, provider routing, summarization |
| `src/Aether.Broker` / `.Client` | Local gRPC broker, launcher, channels, layouts, sessions and client |
| `src/Aether.Shell` / `.Headless` | WPF shell (Windows) and headless CI/E2E host |
| `src/Aether.SampleApps` / `.Headless` | Independent synthetic Watchlist/Risk/Chart processes |
| `src/Aether.SampleApps.WebView2` | Independent WebView2 chart host with local JS renderer and typed-context bridge |
| `tests/` | Portable, security, FDC3, E2E and Windows-only desktop/UI test projects |
| `tools/windows-test` | Physical gate, TRX/WT ledger export and UI responsiveness measurement |
| `tools/demo` | Approved-SHA capture preflight, OBS control, FFmpeg media build/validation |
| `tools/model-eval` | Provider configuration docs, gold-corpus generator, local-model measurement |
| `tools/release` | Release asset verification (`VERIFY PASS`) |
| `packaging/windows` | Packaged launcher, self-test and diagnostics scripts |
| `samples/` | Synthetic fixtures, trusted context catalog and app registry |
| `docs/` | Architecture, ADRs, contracts, testing/evidence, evaluation, demo and release docs |
| `scripts/` | Linux/Windows headless demo and verification entry points |
| `benchmarks/` | IPC benchmark and benchmark harness |

Start points: [README](https://github.com/SergeyGer/AetherWorkspace/blob/main/README.md) ·
[Quick start](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/quickstart.md) ·
[Development guide](Development-Guide) · [Architecture](Architecture).
