# Changelog

All notable changes of the EntraOps Maester Pack. The pack has the version of the EntraOps PowerShell
module it is generated from; the release workflow uses the section of a version as its release notes.

## 1.2.2

Synced from EntraOps 1.2.2.

- Classification Explorer history names the added and removed role actions and API permission categories.
- Required modules are imported at the exact installed version that meets the EntraOps requirement.
- Alternate tier filter warnings are de-duplicated per session or object type.
- Tenant Governance and ServiceEM reporting and assignment-policy handling are corrected.

## 1.2.1

For EntraOps 1.2.1; works with the `findings.json` of EntraOps 1.2.0 and later.

- MITRE ATT&CK (`Mitre`), NIST SP 800-53 (`Control`), license (`License`) and related product (`RelatedProduct`)
  mappings for every test. Licenses are only checked while Maester is connected to the tenant.
- Severity: `MP.EOPS.3006` High to Medium, `MP.EOPS.3008` Medium to Low, `MP.EOPS.4009` Low to Medium.
- User impact and implementation cost: `MP.EOPS.1004` and `MP.EOPS.1005` Medium user impact, `MP.EOPS.6006` Medium.
- Passed tests with a classification data gap say that classifying the objects can still add results.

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