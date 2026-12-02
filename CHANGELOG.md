# Changelog

All notable changes of the EntraOps Maester Pack. The pack has the version of the EntraOps PowerShell
module it is generated from; the release workflow uses the section of a version as its release notes.

## 1.2.0

First release of the EntraOps Maester Pack (code `EOPS`), for EntraOps 1.2.0 and later.

- 59 tests (`MP.EOPS.<n>`), one per EntraOps finding rule (`EO.<n>`), in eight categories: tier boundaries,
  classification, just-in-time access, account protection, workload and agent identities, access governance,
  ownership and delegation, and drift.
- Reads the `findings.json` that EntraOps writes; needs no connection, permission or module (`Test-MtPack`: Low risk).
- Respects EntraOps finding exceptions (dismissed and risk accepted) and excluded rules.
- Failed tests list the affected objects with their tier, evidence and links to the Entra admin center and the
  EntraOps reports; they also appear on Maester's Affected objects page.
- Own report menu and setup guide in the Maester report (Maester 3.0 or later).

See the [README](README.md) for settings and result details.