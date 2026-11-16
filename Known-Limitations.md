# Known limitations (summary)

- **Reference implementation, not production software.** No compliance (GDPR/DORA/…),
  conformance (FDC3/others) or performance guarantees are claimed.
- **Synthetic data only.** No real customer, position, transaction or market data; no credentials
  in the repository. Same-user process isolation is a residual risk; rule-based PII detection can
  miss entities. Local-admin audit tampering and loopback-model air-gapping remain documented
  residual risks in the threat model.
- **Windows desktop behaviour needs the R1 lane.** WPF shell/desktop tests run in the Windows UI
  CI lane and on a physical Windows 11 reference laptop; Linux CI substitutes Unix sockets and
  headless samples. The Win32 window-placement visuals are verified only on that lane.
- **Cross-process window embedding/reparenting** (`SetParent`/`HwndHost`) is excluded; no docking
  claims are made (AW-030 not planned).
- **Display configuration changes** (resolution/DPI/auto-layout) are manual/approval-only; layout
  restore tolerates topology changes via clamping/fallback but automated display-mode changes are
  not performed.
- **Contract studio never compiles or executes** generated artifacts; proto drafts are bounded
  structurally-validated snippets (no `protoc` run). Generator output requires explicit human
  review and `apply --confirm`.
- **Release distribution is unsigned portable**; Windows SmartScreen may warn. Since v1.0.1 the
  release includes a Windows x64 WPF desktop bundle with a launcher; the earlier headless-only
  archive is renamed. Verify downloads with SHA-256 + SPDX SBOM before running.
- **Post-v1.0 gap assessment dispositions:** model-accuracy/latency corpus (G-02), full WT-04/WT-05
  matrix incl. DPI/focus/responsiveness (G-04/G-06) and local-model/credential lifecycle (G-10) are
  accepted gaps planned beyond v1.0.x; cloud is formally PUBLIC-only (ADR-009) and the contract
  studio is template-based/review-only (ADR-010). See the gap-assessment response in the repository. Bit-for-bit rebuild
  equivalence is not claimed — verifiable contract is tagged source + SHA-256 checksums + SPDX SBOM.
- **FDC3 support is a declared bounded subset** (`fdc3.instrument`, `fdc3.organization`,
  `default` channel, three intents). User channels and third-party Desktop-Agent runtimes are not
  supported. Chart sample uses WPF vector rendering rather than WebView2.

Full detail: `docs/limitations.md`, `docs/security/threat-model.md`, and the versioned
[Project status](Project-Status). Report vulnerabilities per `SECURITY.md`.
