# Narrated demo

A five-minute walkthrough of the reference workflow. All data is synthetic. Exact commands:
`docs/quickstart.md`; the demo is reproducible with `./scripts/demo.sh` (Linux/headless) or
`pwsh ./scripts/demo.ps1` (Windows named-pipe transport).

## Story

1. **Operator command.** The shell classifies the request source-first; the default workspace is
   local/offline with cloud disabled.
2. **Untrusted proposal.** The deterministic planner (or an opt-in cloud adapter behind the egress
   gateway) proposes a strict, versioned `ActionPlan` — four bounded actions for the reference
   command: launch three synthetic apps, publish a typed `fdc3.instrument` context, arrange their
   top-level windows, produce a private local summary.
3. **Validation and authorization.** The deterministic executor schema-validates the plan,
   enforces budgets, resolves each app/action against the trusted registry and re-checks
   capabilities before any side effect. No executable paths or arbitrary URLs can enter the plan.
4. **Broker execution.** The broker launches the three independent synthetic processes
   (Watchlist, Risk, Chart) over authenticated local IPC, delivers the context on the `default`
   channel and arranges top-level windows deterministically.
5. **Private summary and proof.** The summary is produced locally, egress instrumentation shows
   **zero external attempts** for RESTRICTED data, and the metadata-only hash-chained audit
   verifies. A success prints the trace id, plan, per-step outcomes, layout and audit status.
6. **Layout and diagnostics (v0.5).** Save/restore a durable multi-monitor workspace layout
   (`layout05` tests; physical dual-monitor evidence), open the WPF **Inspector** timeline and
   export a sanitized diagnostics bundle locally — no telemetry, no raw payloads.
7. **Contract studio (v0.6).** Generate an untrusted draft, review it without writing, then apply
   only with explicit confirmation and a clean validation gate; breaking changes and forbidden
   paths are rejected.

## What to look for

- trace id and plan version; per-step state transitions and denial codes;
- `external=0` / denied-egress counters for RESTRICTED flows;
- audit chain validity and metadata-only entries;
- deterministic window geometry inside visible work areas;
- diagnostics bundle flags: `rawPayloadsIncluded=false`, `telemetryUploads=false`.

See [Quick start](https://github.com/SergeyGer/AetherWorkspace/blob/main/docs/quickstart.md) and
[Project status](Project-Status) for versioned evidence.
