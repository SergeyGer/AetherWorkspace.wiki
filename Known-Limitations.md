# Known limitations (summary)

- **Reference implementation, not production software.** No compliance (GDPR/DORA/…), conformance
  (FDC3/others) or performance guarantees are claimed.
- **Synthetic data only.** No real customer, position, transaction or market data; no credentials in
  the repository. Same-user process isolation is a residual risk; rule-based PII detection can miss
  entities. Local-admin audit tampering and loopback-model air-gapping remain documented residual
  risks in the threat model.
- **Windows desktop behaviour needs the R1 lane.** WPF shell/WebView2 desktop tests run in the
  Windows UI CI lane and on a physical Windows 11 reference laptop; Linux CI substitutes Unix sockets
  and headless samples.
- **Accepted manual-verification limitation (won't test).** Five WT-05 rows are explicitly
  **not PASS** and are not claimed as verified: DPI 125%/150% with rollback, focus/keyboard/modal,
  display-topology recovery, physical child crash/hang recovery and manual Inspector/export privacy
  confirmation. Automated rows, dual-monitor restore/fallback, the 100-cycle UI measurement and
  sanitized audit/redaction tests remain PASS. The risk is accepted; re-testing requires a new scoped
  issue and operator run.
- **WebView2 chart runtime.** The independent WebView2 sample needs the Microsoft Edge WebView2
  Evergreen Runtime. If absent, it shows a readable fallback while the rest of the workspace keeps
  running; the runtime is not bundled. The local page has no remote content.
- **Hybrid AI boundaries.** Cloud remains PUBLIC-only with explicit consent. `RESTRICTED`/`UNKNOWN`
  never reach cloud. Sanitized `INTERNAL` cloud routing is rejected (`ADR-011`); the token vault is a
  local primitive, not a provider-path sanitizer. The local model is measured on a Linux host with a
  limited 4-item scope; local TTFT is unavailable (non-streaming adapter, explicit deviation), and
  provider-token/cost figures are labelled estimates unless billed data is attached.
- **Extension scope.** No Electron adapter is included (`ADR-012`: measured runtime footprint and
  duplicate typed-context evidence make it a no-go for this line).
- **FDC3 is a declared bounded subset** (`fdc3.instrument`, `fdc3.organization`, project-specific
  `aether.exposure`, single `default` channel, three intents). User/global channels, broader
  contexts/intents/listeners, directory federation, Desktop Agent Bridge and conformance claims are
  rejected (`ADR-013`).
- **Contract studio never compiles or executes** generated artifacts; drafts require explicit human
  review and `apply --confirm`.
- **Release distribution is unsigned portable**; Windows SmartScreen may warn. Verify downloads with
  SHA-256 + SPDX SBOM. Bit-for-bit rebuild equivalence is not claimed.

Full detail: `docs/limitations.md`, `docs/security/threat-model.md`, [Project status](Project-Status).
Report vulnerabilities per `SECURITY.md`.
