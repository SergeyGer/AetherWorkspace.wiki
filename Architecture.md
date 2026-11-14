# Architecture

Current-state architecture (M0 + v0.1 vertical slice + selected v0.2 items) is documented
in the repository: [docs/architecture/overview.md](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/architecture/overview.md).
Architecture decisions are in [docs/adr/](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/adr/).

## Components

| Component | Responsibility |
|---|---|
| `Aether.Contracts` | Protobuf envelopes/broker service, strict JSON ActionPlan/manifest/catalog models, error codes |
| `Aether.Security` | Source-first classification, deny-by-default policy, consent, single egress gateway, hash-chained metadata-only audit |
| `Aether.Execution` | Strict plan parse/validation, capability authorization, deterministic bounded executor with deadlines/cancellation/compensation |
| `Aether.AI` | Deterministic command grammar, optional policy-gated cloud/local adapters, private local summarization |
| `Aether.Broker` (+ Client) | Local gRPC endpoint, allowlisted launcher, process-bound sessions, bounded channels, deterministic window layout, health, audit |
| `Aether.Workflow` | End-to-end orchestration and typed action handlers |
| `Aether.Shell` / `.Headless` | WPF shell (Windows) and headless CI/E2E host |
| `Aether.SampleApps` / `.Headless` | Three independent synthetic Watchlist/Risk/Chart processes |

## Trust boundaries (summary)

1. Workspace/app text is untrusted input, not instructions to the model.
2. AI plans are untrusted proposals; only typed, allowlisted, capability-authorized actions execute.
3. Cloud egress goes through one deny-by-default gateway; RESTRICTED/UNKNOWN never reach cloud.
4. Same-user IPC identity is not app trust; sessions are bound to launched processes with capability checks.
5. Local model/plugin endpoints are separate software dependencies and are not assumed air-gapped.

Full threat analysis: [docs/security/threat-model.md](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/security/threat-model.md).

## Key invariants

- No executable paths, shell commands or arbitrary URLs in the plan language.
- Max actions configurable (library default 5, reference demo 6, hard cap 12); flat plans, deadlines, cancellation.
- At-most-once channel delivery; bounded queues with explicit overflow; dedupe keys for idempotent retries.
- Deterministic top-level window arrangement; no reparenting/docking in the MVP.
- No network listener; no telemetry egress by default.
