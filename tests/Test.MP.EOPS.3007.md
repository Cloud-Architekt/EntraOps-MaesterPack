**Reported when:** A Control Plane role can be activated without approval. Every eligible user, and an attacker in control of such an account, can activate the role alone. Approval delays every activation, so it is not expected for every role: review the roles and require approval for the most critical ones (for example Global Administrator and Privileged Role Administrator). With approval turned on but no approvers selected, the Privileged Role Administrators approve. The tier of a role is the most privileged of its classification and of its current assignments, as the setting applies to every assignment of the role at any scope; only a role definition overwrite of the tenant can lower it. Control Plane roles are evaluated with or without an assignment; Management Plane roles are not evaluated. Built-in roles that cannot be assigned (for example User or Guest User) are not evaluated. The PIM settings of Microsoft Entra roles are evaluated; those of Azure roles and PIM for Groups are not.

EntraOps evaluates this rule as EO.3007 (PimRequestFlow.noApprovalActivation). The EntraOps reports show the same result as the finding 'Control Plane role can be activated without approval'. The check asks for a review, not a fix: its findings are reported as Investigate, not as Failed.

#### Remediation action

1. Decide for which Control Plane roles an activation has to wait for an approver.
2. For these roles, in Microsoft Entra admin center > ID Governance > Privileged Identity Management > Microsoft Entra roles > Settings > the role > Activation, turn on 'Require approval to activate' and select approvers of the role's tier.
3. For the other roles, compensate with an authentication context and activation alerts, and accept the result with a finding exception.

| Implementation effort | User impact |
| --- | --- |
| Medium: One setting per role, plus defining and staffing approvers who are available when needed. | High: Every activation waits for an approver, which delays administrative tasks. |

#### Dismiss or accept a finding

A finding that is a false positive, or whose risk is accepted until a date, is an exception in the EntraOps Finding Exceptions File (`Findings.ExceptionsFilePath`, default `./Classification/FindingExceptions.json`). The test doesn't fail for it: with dismissed findings only it passes, and with risk-accepted findings but no open one it is skipped with the accepted risks as the reason, because the control is not met. Add exceptions in the Findings view of the EntraOps Privileged Assets report (*Accept* at an affected object of EO.3007) and export the file to the EntraOps folder; the next EntraOps evaluation applies it.

#### Related links

- [Approve or deny requests for Microsoft Entra roles in PIM](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-approval-workflow)
- [Configure Microsoft Entra role settings in PIM](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings)
- [Overview of PIM rules (unifiedRoleManagementPolicy)](https://learn.microsoft.com/graph/identity-governance-pim-rules-overview)
- [EntraOps findings and Maester Pack](https://www.entraops.com/docs/reportings/index.html#findings)
- [EntraOps finding exceptions](https://www.entraops.com/docs/reportings/index.html#finding-exceptions)
- [EntraOps finding rules](https://github.com/Cloud-Architekt/EntraOps/blob/main/EntraOps/Private/Findings/FindingRules.json)

<!--- Results --->
%TestResult%
