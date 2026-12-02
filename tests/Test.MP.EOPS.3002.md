**Fails when:** A group holds a Control Plane role permanently and has permanent (active) user members, instead of an eligible role assignment of the group or eligible memberships in PIM for Groups. Its members have standing Control Plane access, and anyone who can manage the members of the group can grant it. Each result is one Control Plane role assignment of a group (at its scope), with its permanent members in the evidence (PermanentMembers): the standing access is removed at the group, for all of its members at once. Permanent members of a group with an eligible role assignment are not reported: they have to activate the role. Neither are groups whose role assignment is delegated access of Tenant Governance: the managing tenant grants it, so it cannot be made eligible here. A permanent member of a group that is itself a permanent member of the group with the role assignment has standing access as well (Nested Permanent group member, NestedThrough in the evidence; Privileged EAM data of EntraOps 1.2.0 or later); time-bound and activated memberships are not standing.

EntraOps evaluates this rule as EO.3002 (PrivilegedEAM.permanentControlPlaneMembership). The EntraOps reports show the same result as the finding 'Group with permanent members and a permanent Control Plane role'.

#### Remediation action

1. Open the group and its permanent members (PermanentMembers in the evidence).
2. Make the role assignment of the group eligible in PIM, or manage the group with PIM for Groups (Privileged Identity Management > Groups) and make its members eligible.
3. Remove the active memberships, including the memberships of nested groups.

| Implementation effort | User impact |
| --- | --- |
| Medium: The role assignment of the group becomes eligible, or the group needs PIM for Groups and its members move to eligible memberships. | Medium: Members have to activate the membership before each use. |

#### Dismiss or accept a finding

A finding that is a false positive, or whose risk is accepted until a date, is an exception in the EntraOps Finding Exceptions File (`Findings.ExceptionsFilePath`, default `./Classification/FindingExceptions.json`). The test doesn't fail for it: with dismissed findings only it passes, and with risk-accepted findings but no open one it is skipped with the accepted risks as the reason, because the control is not met. Add exceptions in the Findings view of the EntraOps Privileged Assets report (*Accept* at an affected object of EO.3002) and export the file to the EntraOps folder; the next EntraOps evaluation applies it.

#### Related links

- [PIM for Groups](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/concept-pim-for-groups)
- [Assign eligibility for a group in PIM for Groups](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/groups-assign-member-owner)
- [EntraOps findings and Maester Pack](https://www.entraops.com/docs/reportings/index.html#findings)
- [EntraOps finding exceptions](https://www.entraops.com/docs/reportings/index.html#finding-exceptions)
- [EntraOps finding rules](https://github.com/Cloud-Architekt/EntraOps/blob/main/EntraOps/Private/Findings/FindingRules.json)

<!--- Results --->
%TestResult%
