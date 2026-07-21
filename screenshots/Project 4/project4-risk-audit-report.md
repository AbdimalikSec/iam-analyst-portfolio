**FashilHack — IAM Security Audit Report**

_RiskPatch Assessment — Project 4_

# Executive Summary

This report presents a security posture assessment of FashilHack's two current identity environments: an on-premises Active Directory domain and a Microsoft Entra ID tenant. Ten findings were identified across password policy, account hygiene, network exposure, non-human identity risk, and Conditional Access coverage. Two findings are rated Medium risk (an on-prem password length gap and three Conditional Access policies still pending full enforcement); the remaining eight findings confirm compliant, correctly-scoped, or already-remediated conditions. No High-risk findings were identified in either environment at the time of this assessment.

# Scope

This assessment covers two identity environments that are currently independent of one another (not yet joined via hybrid identity — planned separately as a later project):

- On-premises Active Directory domain (fh.local), hosted on a single domain controller (DC1) in a lab environment
- Microsoft Entra ID tenant (fashilhack.onmicrosoft.com), with Entra ID P2 licensing active

Explicitly not assessed: Azure subscription resources (no active subscription at the time of this assessment), hybrid identity synchronization (not yet configured), and any production or customer-facing systems, since this is a self-administered lab environment built for training purposes rather than a live company deployment.

# Methodology

On-premises findings were gathered via direct PowerShell queries against the domain controller using the Active Directory module (Get-ADDefaultDomainPasswordPolicy, Get-ADUser, Get-ADGroup, Get-SmbServerConfiguration, Get-NetFirewallRule). Entra ID findings were gathered via a combination of Microsoft Graph PowerShell (Get-MgReportAuthenticationMethodUserRegistrationDetail) and direct review of the Entra admin center portal. Conditional Access findings reference the live policy configuration and enforcement status documented in Project 2. The stale-account finding for Entra references the completed access review documented in Project 3. Risk ratings follow a consistent standard: High = directly exploitable with no other conditions needed; Medium = exploitable but contingent on another condition; Low = a hygiene or best-practice item, including confirmed-compliant configurations.

# Findings

## On-Premises Active Directory

**Finding 1: Password minimum length below modern baseline**

**Environment:** On-Prem AD

**Risk Rating: Medium**

**Description:** The domain's default password policy requires a minimum length of 7 characters. NIST SP 800-63B recommends a minimum of 8 characters, with length prioritized over complexity rules or forced periodic rotation. Complexity is enabled and password history is retained for 24 changes, both of which are appropriate.

**Evidence:** Get-ADDefaultDomainPasswordPolicy output: MinPasswordLength = 7, ComplexityEnabled = True, MaxPasswordAge = 42 days, LockoutThreshold = 5.

**Recommendation:** Increase MinPasswordLength to at least 8, ideally higher (12+) given modern guidance favors length over complexity. Consider extending MaxPasswordAge given complexity and history controls are already in place, particularly once MFA coverage is extended to on-prem authentication.

**Finding 2: Enabled accounts inactive 90+ days**

**Environment:** On-Prem AD

**Risk Rating: Medium**

**Description:** Two enabled on-prem accounts show no sign-in activity within the last 90 days: br.abdalla (last logon 2/2/2026) and it.admin, which shows no recorded last-logon date at all despite being enabled — indicating either a very old or never-used account.

**Evidence:** Get-ADUser query filtered on LastLogonDate < 90 days and Enabled = True returned both accounts by name and last-logon timestamp.

**Recommendation:** Confirm with account owners whether either account is still required. Disable and move to a dedicated 'Disabled Accounts' OU if not in active use, consistent with the lifecycle pattern used elsewhere in this environment.

**Finding 3: Group membership review — no abnormal sprawl**

**Environment:** On-Prem AD

**Risk Rating: Low**

**Description:** A full group membership count was pulled across the domain. Aside from expected built-in groups (Denied RODC Password Replication Group, Domain Users, Domain Computers), no group showed an unusual or disproportionate membership count relative to the size of this environment. Domain Admins currently holds 2 members.

**Evidence:** Get-ADGroup / Get-ADGroupMember output showing member counts per group, sorted descending.

**Recommendation:** No immediate action required. Recommend a periodic (e.g., quarterly) re-run of this same check as the domain grows, to catch sprawl before it becomes material.

**Finding 4: SMBv1 protocol status**

**Environment:** On-Prem AD

**Risk Rating: Low**

**Description:** SMBv1 is a legacy protocol associated with major real-world exploits (including EternalBlue/WannaCry). This check confirms whether it remains enabled on the domain controller.

**Evidence:** Get-SmbServerConfiguration output: EnableSMB1Protocol = False.

**Recommendation:** No action required — confirmed disabled. Maintain as part of any future server rebuild or template.

**Finding 5: RDP exposure at the firewall**

**Environment:** On-Prem AD

**Risk Rating: Low**

**Description:** Remote Desktop Protocol, if broadly enabled, is a common lateral-movement and brute-force target. This check confirms the current firewall rule state for all Remote Desktop rule categories.

**Evidence:** Get-NetFirewallRule -DisplayGroup 'Remote Desktop' output: all three rules (Shadow, User Mode TCP-In, User Mode UDP-In) show Enabled = False.

**Recommendation:** No action required — confirmed disabled. If RDP is enabled in the future for legitimate administrative use, scope it to specific admin source IPs and require Network Level Authentication.

**Finding 6: Kerberoasting exposure via Service Principal Names**

**Environment:** On-Prem AD

**Risk Rating: Low**

**Description:** Accounts holding a Service Principal Name (SPN) with weak or stale passwords are a well-known Kerberoasting attack path. This check queries for any account holding an SPN.

**Evidence:** Get-ADUser -Filter {ServicePrincipalName -like "*"} returned only the built-in krbtgt account (SPN: kadmin/changepw), which is a default Kerberos infrastructure account present in every AD domain, not a user-created service account.

**Recommendation:** No action required — no user-created SPNs exist in this environment, so this attack path is not currently applicable. Re-run this check whenever a new service account is created.

## Microsoft Entra ID

**Finding 7: Entra password protection configuration**

**Environment:** Entra ID

**Risk Rating: Low**

**Description:** The tenant's password protection policy was reviewed for lockout behavior and banned-password enforcement. A custom banned password list has been configured with organization-specific terms, and password protection has additionally been extended to cover the on-premises Active Directory domain.

**Evidence:** Portal screenshot: Authentication methods > Password protection — Lockout threshold: 3, Lockout duration: 60 seconds, Custom banned password list enforced (organization-specific terms), Password protection for Windows Server Active Directory: enabled.

**Recommendation:** No action required — configuration reflects good practice, including proactively extending cloud-based banned-password protection to the on-prem domain ahead of any future hybrid sync.

**Finding 8: MFA registration coverage**

**Environment:** Entra ID

**Risk Rating: Low**

**Description:** Of 5 total Entra users, 4 have registered an MFA method (80%). The one unregistered account is the dedicated break-glass emergency admin account, which is intentionally excluded from standard MFA and Conditional Access enforcement by design, so that it remains usable in the event of a tenant-wide authentication misconfiguration.

**Evidence:** Get-MgReportAuthenticationMethodUserRegistrationDetail output: Abdimalikmohamud (True), razan (True), saacid (True), stager (True), breakglass-admin (False).

**Recommendation:** No action required. The one unregistered account is a deliberate, documented exception (see Project 0), not a coverage gap.

**Finding 9: Stale Entra account — already remediated**

**Environment:** Entra ID

**Risk Rating: Low**

**Description:** One Entra account (razan) was identified as having no recent qualifying activity during a completed access review of the hr-department group, and was subsequently removed from that group as part of the review's applied decision.

**Evidence:** Documented in full in Project 3 (Access Reviews), including before/after group membership screenshots and the review's recorded decision.

**Recommendation:** No further action required — this finding has already been remediated as part of the organization's standing governance process.

**Finding 10: Conditional Access coverage — partial enforcement**

**Environment:** Entra ID

**Risk Rating: Medium**

**Description:** Of the tenant's 4 Conditional Access policies, 1 (CA001 — Require MFA for all users) is fully enforced and verified live. The remaining 3 (CA002 — device compliance, CA003 — risk-based session control, CA004 — country-based admin restriction) are built and correctly scoped but remain in report-only mode, either due to an unresolved Intune device-enrollment dependency (CA002) or because they have not yet observed a real triggering event (CA003, CA004).

**Evidence:** Documented in full in Project 2, including policy configuration screenshots and sign-in log evidence for each policy's current validation state.

**Recommendation:** Resolve the Intune enrollment issue blocking CA002's full validation. Trigger CA003 and CA004 via a controlled VPN/anonymized-IP test as previously planned, then switch each to enforced once a genuine trigger has been observed and recorded.

# Summary Table

|   |   |   |   |
|---|---|---|---|
|**#**|**Finding**|**Environment**|**Risk Rating**|
|1|On-prem password minimum length below modern baseline (7 vs. recommended 8+)|On-Prem AD|Medium|
|2|Two enabled on-prem accounts inactive 90+ days (br.abdalla, it.admin)|On-Prem AD|Medium|
|3|Group membership reviewed — no abnormal sprawl beyond expected defaults|On-Prem AD|Low|
|4|SMBv1 confirmed disabled|On-Prem AD|Low|
|5|RDP confirmed disabled at the firewall|On-Prem AD|Low|
|6|No user-created SPNs present; Kerberoasting path not applicable|On-Prem AD|Low|
|7|Entra password protection policy configured with custom banned list, extended to on-prem|Entra ID|Low|
|8|MFA registration coverage: 80% (4 of 5); break-glass account intentionally excluded|Entra ID|Low|
|9|One stale Entra account identified and remediated via access review (Project 3)|Entra ID|Low|
|10|3 of 4 Conditional Access policies remain report-only, pending real trigger events|Entra ID|Medium|

_End of report._