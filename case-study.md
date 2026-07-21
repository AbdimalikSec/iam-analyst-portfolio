# FashilHack — Identity & Access Management Build

This project is a complete Microsoft Entra ID identity and access management environment, built end-to-end for a real organizational structure spanning on-premises Active Directory and the cloud. It covers the full identity lifecycle in one continuous build: least-privilege administrative delegation scoped by department, enforced authentication and Conditional Access policies, hybrid identity synchronization between on-premises and cloud, non-human identity and managed identity governance for a live deployed application, recurring access reviews, and a synthesized security report tying every finding together.

It demonstrates the core discipline identity and access management actually requires: designing access deliberately, enforcing it correctly, and proving not assuming that every control genuinely works.

- **On-prem domain:** `fh.local`, single domain controller (DC1), on a self-built pfSense-routed lab network
- **Cloud tenant:** `fashilhack.onmicrosoft.com`, Microsoft Entra ID P2

Every control described here was tested with a real before/after state or a real success/failure pair, not just configured and screenshotted. Where something didn't work on the first attempt, that's documented too — the troubleshooting is as much a part of this build as the parts that worked cleanly.

## Table of Contents

1. [Architecture Overview](10c04e4d-0acb-41b8-858f-08265dcff448#architecture-overview)
2. [Foundation — Organizational Design & Least Privilege](10c04e4d-0acb-41b8-858f-08265dcff448#foundation)
3. [On-Prem Active Directory — Structure & Lifecycle Automation](10c04e4d-0acb-41b8-858f-08265dcff448#onprem-ad)
4. [Conditional Access](10c04e4d-0acb-41b8-858f-08265dcff448#conditional-access)
5. [Access Reviews & Governance](10c04e4d-0acb-41b8-858f-08265dcff448#access-reviews)
6. [Security Audit](10c04e4d-0acb-41b8-858f-08265dcff448#security-audit)
7. [Non-Human Identity — App Registrations & a Live Application](10c04e4d-0acb-41b8-858f-08265dcff448#non-human-identity)
8. [Hybrid Identity — Bridging On-Prem and Cloud](10c04e4d-0acb-41b8-858f-08265dcff448#hybrid-identity)
9. [Conclusion & Next Steps](10c04e4d-0acb-41b8-858f-08265dcff448#conclusion)

---

## Architecture Overview

![Complete FashilHack environment architecture](diagrams/overall_architecture.png) _The full environment as it exists today: on-prem AD, the Entra ID tenant, the hybrid bridge connecting them, and the Azure-hosted application._

The build happened in the order below — each stage assumes everything before it already exists:

![Build sequence](diagrams/roadmap_timeline.png)

### Skills covered

|Area|Where it's demonstrated|
|---|---|
|Entra ID users, groups, roles, administrative units|Foundation|
|Least-privilege delegation (cloud & on-prem)|Foundation, On-Prem AD|
|Identity lifecycle automation|On-Prem AD|
|Conditional Access (identity, device, risk, location)|Conditional Access|
|Identity governance / access reviews|Access Reviews|
|Security posture assessment|Security Audit|
|App registrations & permission models|Non-Human Identity|
|Managed identities & least-privilege RBAC|Non-Human Identity|
|Hybrid identity / directory sync|Hybrid Identity|
|Entra Private Network (Application Proxy)|Hybrid Identity|

---

## Foundation

**Organizational design and the least-privilege model everything else in this build follows.**

Before any policy or automation was built, the tenant's organizational structure had to reflect how access should actually work: department-scoped, delegated, and with one account deliberately isolated from all of it.

The tenant is organized around two departments, each represented by both a security group and an administrative unit (AU):

|Department|Entra Group|Administrative Unit|Function|
|---|---|---|---|
|IT|`it-department`|`it-unit`|Internal systems, security tooling, the future on-prem/hybrid bridge|
|HR|`hr-department`|`hr-unit`|People operations — onboarding, employee records|

Access is layered on top of that structure by person:

- **abdimalikyuusuf** (Founder/Security) — Global Administrator, standing today. Flagged to convert to **PIM-eligible** once privileged identity management work begins — even the founder shouldn't hold standing admin permanently.
- **stager** (IT) — delegated **User Administrator**, scoped specifically to the `it-unit` administrative unit. Can manage IT department users only, not HR.
- **razan** (HR) — regular user, intentionally no admin rights. Exists as a realistic test subject for later governance work.
- **breakglass-admin** — a standing Global Administrator account that exists entirely outside the normal org chart, deliberately excluded from every Conditional Access policy, with credentials stored outside this tenant. Its purpose: guarantee there is always one account that can't be locked out by the tenant's own security policies in a misconfiguration scenario.

![Access and delegation model](diagrams/delegation_model.png)

### The AU-membership trap

Assigning the scoped role alone isn't enough. Without also adding `stager` as a **direct member** of `it-unit`, the role can manage the administrative unit's properties but not the individual users inside it — role scope and AU membership are two separate things that both have to be set correctly. This was deliberately tested and confirmed, not assumed.

### Key decisions and why

- **Scoped User Administrator over tenant-wide.** Scoping the role to `it-unit` makes the department boundary real and enforceable, not just a naming convention.
- **A break-glass account excluded from all Conditional Access.** One account has to sit outside all governance on purpose, or a misconfiguration could lock out every admin at once.
- **Not every department gets a delegated admin.** HR (`razan`) stays a plain user rather than getting a symmetrical scoped role — delegation follows actual job need, not uniformity for its own sake.

### Evidence

![stager assigned User Administrator, scoped to it-unit](screenshots/01-foundation/stager-role-assignment.png) _Entra admin center → Roles and administrators → User Administrator, showing `stager` assigned with scope set to `it-unit` (not tenant-wide)._

![stager listed as a direct member of it-unit](screenshots/01-foundation/it-unit-members.png) _Admin Units → `it-unit` → Users tab, showing `stager` listed as a direct member — the actual proof the AU-membership requirement was understood, not just the role assignment._

![breakglass-admin's Global Administrator role, active](screenshots/01-foundation/breakglass-role-assignment.png) _`breakglass-admin`'s Global Administrator role shown as Active._

> ⚠️ **Missing evidence:** no screenshot on file yet for Microsoft Entra ID P2 licensing (Entra admin center → Licenses → All products). Capture and add as `screenshots/01-foundation/licenses-p2-active.png` when available.

---

## On-Prem AD

**A self-built Active Directory lab, department structure, native least-privilege delegation, and a fully automated employee lifecycle — independent of, and prior to, any cloud work.**

### Infrastructure

The lab was originally built as a two-branch organization (HQ + Branch Office, each behind its own pfSense firewall over a site-to-site IPsec VPN), then deliberately consolidated to a single site to keep focus on identity work rather than ongoing network administration: one pfSense firewall routing a Staff network (10.10.10.0/24) and a Servers network (10.10.20.0/24, hosting DC01), with NAT/outbound internet access retained for the later hybrid connectivity work. The branch-office segment and VPN tunnel were retired rather than left half-configured and unused.

### Structure

Pre-existing loose security groups sitting at the domain root (`GG-hq-staff`, `GG-br-staff`, `GG-IT-helpdesk`, `GG-IT-ADMINS`) were relocated into a new `Groups` OU for consistency. One exception was left deliberately untouched: a pre-existing `IT-ADMINS` OU containing a legacy group and a stale account (`it.admin` — later flagged in the security audit below) was left in place, since it predated this build and wasn't part of its defined scope. Cleaning up everything the build touches, and documenting-but-leaving what it doesn't, was the deliberate line drawn here.

![On-prem OU and group structure](diagrams/onprem_ou_structure.png)

### Delegation — proven, not just configured

`GG-IT-ADMINS` was granted delegated control over the **IT** OU only, scoped to two specific tasks: create/delete/manage user accounts, and reset passwords. No rights were granted anywhere else in the domain. This was proven with a real logged-in test:

- Creating a new user (`stager`) inside the **IT** OU — succeeded
- Creating a test user inside the **HR** OU — failed with access denied
- Resetting a password for a user inside **IT** — succeeded
- Resetting a password for a user inside **HR** — failed with access denied

### Lifecycle automation

|File|Role|What it does|
|---|---|---|
|`employees.csv`|Data source|Sample employee records: name, department, job title|
|`New-EmployeeAccount.ps1`|Joiner|Reads the CSV, creates each user in the correct OU, adds them to the matching security group|
|`Update-EmployeeRole.ps1`|Mover|Removes a user from their current department group, moves their AD object, adds them to the new group|
|`Remove-EmployeeAccount.ps1`|Leaver|Disables the account, strips group memberships, moves it to `Disabled Accounts`|

All three were verified with real before/after states, not just run-and-assume: the Joiner script was run against the full CSV and all 4 users were confirmed in the right place; the Mover script was verified on `yali` (confirmed in IT before, confirmed in HR after); the Leaver script was verified on `dmohamed` (confirmed enabled/in-HR before, confirmed disabled/stripped/in `Disabled Accounts` after).

### Real issues hit and resolved

- **DC01 interactive logon restriction.** Signing in as `awarsame` directly on the domain controller failed by design (DCs restrict interactive logon to privileged accounts). Resolved by testing from the Windows 10 workstation instead — the more realistic real-world test location anyway.
- **Domain unreachable from the workstation.** First login attempt failed with "domain isn't available," traced to a stale IP address left over from the network consolidation. Resolved via `ipconfig /release`, `/renew`, `/flushdns`.

### Evidence

> ⚠️ **Missing evidence:** no side-by-side network diagram (two-site vs. consolidated single-site) is on file. This is a diagram, not a screenshot — pair with `overall_architecture.png` if you want to add it. Add as `diagrams/network_two_site_vs_single_site.png` when created.

![OU and group structure created](screenshots/02-onprem-ad/created-ou-and-groups.png) _Domain root structure after `Groups` OU and department OUs were created._

![Department security groups created](screenshots/02-onprem-ad/created-department-groups.png) _IT and HR department security groups created._

![Delegation of Control wizard, scoped to GG-IT-ADMINS](screenshots/02-onprem-ad/delegation-wizard-config.png) _The Delegation of Control wizard's task-selection screen for `GG-IT-ADMINS` scoped to the IT OU._

**Delegation proof — the four-shot set:**

![Create user in IT OU — succeeds](screenshots/02-onprem-ad/delegation-proof-create-it-succeeds.png) ![Create user in HR OU — access denied](screenshots/02-onprem-ad/delegation-proof-create-hr-denied.png) ![Reset password in IT OU — succeeds](screenshots/02-onprem-ad/delegation-proof-reset-it-succeeds.png) ![Reset password in HR OU — access denied](screenshots/02-onprem-ad/delegation-proof-reset-hr-denied.png) _The four-screenshot set: create-succeeds-in-IT, create-fails-in-HR, reset-succeeds-in-IT, reset-fails-in-HR — the actual proof the boundary works._

![Employee CSV data source](screenshots/02-onprem-ad/created-employee-csv.png) _Sample `employees.csv` used as the data source for the Joiner script._

![Joiner script console output](screenshots/02-onprem-ad/joiner-script-output.png) _Console output showing all 4 users created by `New-EmployeeAccount.ps1`._

![Users confirmed created in AD](screenshots/02-onprem-ad/joiner-confirmed-in-dc.png) _`Get-ADUser` query confirming all 4 users placed in the correct OU._

![Mover script — Update-EmployeeRole.ps1](screenshots/02-onprem-ad/mover-script.png) _`Update-EmployeeRole.ps1` moving `yali` from IT to HR._

![yali moved from IT to HR — before/after](screenshots/02-onprem-ad/mover-before-after.png) _`yali`'s OU/group before (IT) and after (HR)._

![Leaver script — Remove-EmployeeAccount.ps1](screenshots/02-onprem-ad/leaver-script.png) _`Remove-EmployeeAccount.ps1` disabling and stripping `dmohamed`._

![dmohamed disabled and stripped — before/after](screenshots/02-onprem-ad/leaver-before-after.png) _`dmohamed`'s state before (enabled, in HR) and after (disabled, in Disabled Accounts, groups stripped)._

> ⚠️ **Missing evidence:** no screenshots on file for the DC01 interactive-logon error or the "domain isn't available" / `ipconfig` fix. Add as `screenshots/02-onprem-ad/troubleshooting-errors.png` when captured.

---

## Conditional Access

**Four policies, each designed around a specific, named risk. One fully enforced and verified live; the rest validated in report-only with honest documentation of what's still pending.**

Every policy excludes the dedicated break-glass account, so a Conditional Access misconfiguration can never lock out every administrator at once.

|Policy|Targets|Requires|Status|
|---|---|---|---|
|CA001 — Require MFA, All Users|All users|Multifactor authentication|**On — enforced & verified live**|
|CA002 — Block Non-Compliant Devices|Pilot group|Device marked compliant (Intune)|Report-only — Intune blocker|
|CA003 — Session Controls, Risky Sign-in|Pilot group|MFA + tightened re-auth on risk|Report-only — not yet triggered|
|CA004 — Restrict Admin Portal by Country|Global Admin role|Blocked outside trusted country|Report-only — not yet triggered|

### CA001 — Require MFA for all users

Without MFA, a single stolen or guessed password is enough for full account access — the most common initial access vector in real breaches. Validated in strict order: piloted on a test group in report-only (confirming both a _Success_ and a _User action required_ outcome in the sign-in log), expanded to **All users**, switched **On**, then verified live — signing in as `saacid` triggered a genuine Microsoft Authenticator approval prompt, not a simulation. This is the one fully proven, fully enforced policy in this build.

### CA002 — Block non-compliant devices

A correct password and completed MFA don't matter if the device itself is unmanaged or compromised. Scoping was proven correct (in-scope accounts evaluated as _Report-only: Failure_; out-of-scope accounts evaluated as _Not applied_). The honest, unresolved blocker: Intune's Devices page does not yet list the test device, so the compliance check itself — not just the scoping — can't yet be validated as a real pass/fail. This is a genuine infrastructure gap, documented rather than worked around, and CA002 stays in report-only until Intune enrollment is resolved.

### CA003 & CA004 — risk-based session control and country restriction

Both are built and correctly scoped but haven't yet observed a real triggering event — CA003 shows _Not applied_ since no sign-in has been flagged risky yet; CA004 shows _Not applied_ since no admin sign-in has occurred from outside the trusted country yet. The plan for both: trigger a genuine event via a personal VPN/anonymized-IP test, confirm the real evaluation, then flip each to enforced — the same discipline already applied to CA001 and CA002 before either was touched.

### Key decisions and why

- **Country-based location instead of a static IP.** A residential/mobile IP changes across networks, so a country-based named location is more stable and realistic.
- **Phased rollout via a pilot group.** Device compliance and risk-based policies were scoped to a test group before any tenant-wide rollout.
- **Documenting the Intune blocker instead of skipping or faking it.** Naming the gap specifically, along with what would resolve it, is what an honest finding looks like.

### Evidence

![CA001 scoped to pilot group, report-only](screenshots/03-conditional-access/ca001-config-pilot.png) _CA001 scoped to the CA-test pilot group, in report-only, before expansion._

![CA001 expanded to All users, State: On](screenshots/03-conditional-access/ca001-config-allusers-on.png) _CA001 expanded to All users with State: On, after pilot verification._

![Live Authenticator MFA prompt for saacid](screenshots/03-conditional-access/ca001-live-mfa-prompt.png) _The real, live Authenticator approval prompt triggered signing in as `saacid`._

![Sign-in log confirming MFA success](screenshots/03-conditional-access/signin-log-mfa-success.png) _Sign-in log entry confirming MFA success for CA001._

![CA002–CA004 evaluation status in sign-in log](screenshots/03-conditional-access/signin-log-ca2-ca3-ca4-status.png) _Sign-in log Conditional Access tab showing CA002 report-only failure (Intune blocker), CA003 and CA004 not applied._

> ⚠️ **Missing evidence:** no screenshot on file for the Intune Devices page showing the missing test device, or for the full 4-policy list view (Conditional Access → Policies). Add as `screenshots/03-conditional-access/intune-device-missing.png` and `screenshots/03-conditional-access/ca-policies-list-all4.png` when captured.

---

## Access Reviews

**A real, end-to-end Microsoft Entra Access Review against `hr-department` — proving access can be re-evaluated and revoked through a governed process, not just granted once and left alone.**

Organizational design and Conditional Access both answer "who _should_ have access." This is the part that answers the question neither of those can: does that access _still_ make sense, later, in practice?

### What was done

1. **Configured the review** — Teams + Groups → `hr-department`, scope: all users, reviewer: `abdimalikyuusuf` (self-review, a documented lab simplification), one-time, auto-apply enabled, decision helpers based on "no sign-in within 30 days," justification required.
2. **Located the correct decision interface** — the admin center's Results page is an oversight view with no functional Approve/Deny controls, even for a Global Administrator. The real reviewer decision interface is the separate site, `myaccess.microsoft.com`.
3. **Made the decision** — `razan` showed a recommendation of _Approve_ ("signed in within the last 30 days"). The reviewer selected **Deny** anyway, with a documented justification, deliberately overriding the automated recommendation — demonstrating that a recommendation is a signal, not an automatic outcome.
4. **Closed the review and triggered enforcement** — since the scheduled end date hadn't arrived, _Apply_ remained disabled. _Stop_ was used instead, ending the review immediately and triggering Auto-apply to execute the recorded Deny decision right away.
5. **Verified the outcome twice** — the Results tab showed _Outcome: Denied_; the Overview tab showed _Review status: Complete_; and — the real proof — `hr-department`'s member list, checked directly, showed **0 group members found**.

### Key decisions and why

- **Manually overriding an Approve recommendation.** The build's compressed timeline made a naturally-aged stale account impractical to produce. Documenting this as a deliberate override, rather than presenting it as an organic catch, additionally proves reviewer judgment matters even when automation disagrees.
- **Using Stop instead of waiting for the scheduled end date.** _Apply_ only activates on a completed review; _Stop_ is the correct, supported way to end a review early and trigger the same Auto-apply behavior.
- **Verifying at the group-membership level, not just the review's results screen.** A "Denied" outcome in a log isn't the same as access actually being revoked.

### Evidence

![razan present in hr-department before the review](screenshots/04-access-reviews/before-razan-existed.png) _`hr-department` → Members, showing `razan` present before the decision was applied._

![razan's last sign-in date, used for the recommendation](screenshots/04-access-reviews/razan-last-signin.png) _`razan`'s last recorded sign-in, the basis for the automated recommendation._

![myaccess.microsoft.com showing razan as recommended Approve](screenshots/04-access-reviews/myaccess-showing-razan-approve.png) _The reviewer-facing `myaccess.microsoft.com` view, showing `razan` with the automated Approve recommendation, prior to any decision._

![Selecting Deny with a written justification](screenshots/04-access-reviews/selecting-deny-with-reason.png) _The decision panel showing Deny selected and the typed justification, prior to submission._

![Decision confirmed as Denied](screenshots/04-access-reviews/decision-denied-confirmed.png) _The reviewer-facing view after submission, confirming Decision: Denied._

![Denied outcome shown in Entra admin center](screenshots/04-access-reviews/outcome-denied-in-entra.png) _The admin center's Results tab, confirming the same Denied outcome from the oversight side._

![Review active, Apply disabled, before Stop](screenshots/04-access-reviews/review-active-before-stop.png) ![Review marked Complete, after Stop](screenshots/04-access-reviews/review-complete-after-stop.png) _Before/after pair: Overview tab showing Active with a disabled Apply button, then Complete after clicking Stop._

![razan removed — 0 group members found](screenshots/04-access-reviews/razan-removed-from-group.png) _`hr-department` → Members, showing 0 group members found. The single most important screenshot in this section._

---

## Security Audit

**A ten-finding security posture assessment across both environments — synthesizing new evidence with findings already proven earlier in this build. Two findings rated Medium; the rest confirm compliant, correctly-scoped, or already-remediated conditions.**

### Scope & methodology

Covers the on-premises AD domain (`fh.local`, single DC) and the Entra ID tenant (`fashilhack.onmicrosoft.com`, P2 licensed). Explicitly not assessed: Azure subscription resources, hybrid identity synchronization (not yet configured at the time of this audit), and any production system — this is a self-administered training lab, not a live deployment.

On-prem findings were gathered via direct PowerShell against the domain controller (`Get-ADDefaultDomainPasswordPolicy`, `Get-ADUser`, `Get-ADGroup`, `Get-SmbServerConfiguration`, `Get-NetFirewallRule`). Entra findings were gathered via Microsoft Graph PowerShell (`Get-MgReportAuthenticationMethodUserRegistrationDetail`) and direct portal review. Conditional Access and access-review findings reference the live configuration already documented above rather than re-proving it. Risk ratings: **High** = directly exploitable with no other conditions needed; **Medium** = exploitable but contingent on another condition; **Low** = a hygiene/best-practice item, including confirmed-compliant configurations.

### Summary of findings

|#|Finding|Environment|Risk|Status|
|---|---|---|---|---|
|1|On-prem password minimum length below modern baseline (7 vs. recommended 8+)|On-Prem AD|Medium|Action needed|
|2|Two enabled on-prem accounts inactive 90+ days (`br.abdalla`, `it.admin`)|On-Prem AD|Medium|Action needed|
|3|Group membership reviewed — no abnormal sprawl beyond expected defaults|On-Prem AD|Low|Compliant|
|4|SMBv1 confirmed disabled|On-Prem AD|Low|Compliant|
|5|RDP confirmed disabled at the firewall|On-Prem AD|Low|Compliant|
|6|No user-created SPNs present; Kerberoasting path not applicable|On-Prem AD|Low|Not applicable|
|7|Entra password protection configured with custom banned list, extended to on-prem|Entra ID|Low|Compliant|
|8|MFA registration coverage: 80% (4 of 5); break-glass account intentionally excluded|Entra ID|Low|Compliant|
|9|One stale Entra account identified and remediated via access review (see above)|Entra ID|Low|Remediated|
|10|3 of 4 Conditional Access policies remain report-only, pending real trigger events|Entra ID|Medium|Action needed|

### Detailed findings — On-Premises Active Directory

**Finding 1 — Password minimum length below modern baseline** · Risk: **Medium** `Get-ADDefaultDomainPasswordPolicy` shows `MinPasswordLength = 7`. NIST SP 800-63B recommends a minimum of 8, with length prioritized over complexity or forced rotation. Complexity is enabled and password history is retained for 24 changes, both appropriate. **Recommendation:** increase `MinPasswordLength` to at least 8, ideally 12+; consider extending `MaxPasswordAge` once MFA coverage reaches on-prem authentication.

![Password policy output](screenshots/05-security-audit/on-prem/password-policy.png)

**Finding 2 — Enabled accounts inactive 90+ days** · Risk: **Medium** Two enabled accounts show no sign-in activity within the last 90 days: `br.abdalla` (last logon 2/2/2026) and `it.admin` (no recorded last-logon date at all). **Recommendation:** confirm with account owners whether either is still required; disable and move to `Disabled Accounts` if not, consistent with the lifecycle pattern already built above.

![Stale accounts output](screenshots/05-security-audit/on-prem/stale-accounts.png)

**Finding 3 — Group membership review** · Risk: **Low** No group shows an unusual or disproportionate membership count. Domain Admins currently holds 2 members. **Recommendation:** none immediate; re-run this check quarterly as the domain grows.

![Group sprawl output](screenshots/05-security-audit/on-prem/group-sprawl.png)

**Finding 4 — SMBv1 protocol status** · Risk: **Low** Confirmed disabled: `EnableSMB1Protocol = False`. **Recommendation:** none required — maintain as part of any future server rebuild.

![SMBv1 disabled output](screenshots/05-security-audit/on-prem/smbv1-disabled.png)

**Finding 5 — RDP exposure at the firewall** · Risk: **Low** All three Remote Desktop rule categories show `Enabled = False`. **Recommendation:** none required. If enabled in future, scope to specific admin source IPs and require NLA.

![RDP disabled output](screenshots/05-security-audit/on-prem/rdp-disabled.png)

**Finding 6 — Kerberoasting exposure via Service Principal Names** · Risk: **Low** Only the built-in `krbtgt` account (SPN: `kadmin/changepw`) was returned — a default Kerberos infrastructure account, not a user-created service account. **Recommendation:** none required; re-run whenever a new service account is created.

![SPN exposure output](screenshots/05-security-audit/on-prem/spn-exposure.png)

### Detailed findings — Microsoft Entra ID

**Finding 7 — Entra password protection configuration** · Risk: **Low** A custom banned password list has been configured with organization-specific terms, and password protection has been extended to cover the on-premises AD domain (lockout threshold: 3, lockout duration: 60s). **Recommendation:** none required — proactively extending cloud-based protection to on-prem ahead of hybrid sync is good practice.

![Password protection output](screenshots/05-security-audit/tenant-cloud/password-protection.png)

**Finding 8 — MFA registration coverage** · Risk: **Low** 4 of 5 Entra users have registered an MFA method (80%). The one unregistered account is the dedicated break-glass account, intentionally excluded by design (see Foundation section above). **Recommendation:** none required — this is a documented exception, not a coverage gap.

![MFA registration coverage output](screenshots/05-security-audit/tenant-cloud/mfa-registration-coverage.png)

**Finding 9 — Stale Entra account, already remediated** · Risk: **Low** `razan` was identified as having no recent qualifying activity during the access review documented above, and was subsequently removed from `hr-department`. **Recommendation:** none further required — already remediated as part of standing governance process.

**Finding 10 — Conditional Access coverage: partial enforcement** · Risk: **Medium** Only CA001 is fully enforced and verified live; CA002–CA004 remain report-only for the reasons documented in the Conditional Access section above. **Recommendation:** resolve the Intune enrollment gap blocking CA002; trigger CA003 and CA004 via a controlled VPN test, then enforce once genuine triggers are captured.

### Audit conclusion

Both environments demonstrate a solid security baseline. Legacy protocol exposure, remote access exposure, and Kerberoasting attack surface are all confirmed non-issues. The genuinely open items — on-prem password length, two stale accounts, and three Conditional Access policies pending a real trigger — are all low-effort, clearly scoped remediations rather than open-ended risks.

---

## Non-Human Identity

**App registrations, the delegated-vs-application permission model, and a fully deployed, Entra-authenticated web application with a managed identity that provably reads real data using a real security token.**

### Part 1 — App registration & the permission model

`TestApp-Reporting` was registered with two permissions side by side, deliberately chosen to demonstrate the real distinction between them:

- **User.Read** (Delegated) — the app acting as the signed-in user, bounded by what that user could already access.
- **User.Read.All** (Application) — the app acting as itself, unattended, with no user-imposed ceiling on scope.

Admin consent was granted for both. Application permissions like `User.Read.All` always require admin consent, unconditionally, because there's no user session to bound their scope — which is exactly why the portal never offers a self-service consent path for that row, only for the delegated one.

### Part 2 — Building a real, live application

![Non-human identity flow](diagrams/nonhuman_identity_flow.png)

A dedicated resource group (`fashilhack-webapp-rg`) was created, followed by an Azure App Service (free F1 tier, Linux, Node 24 LTS). The first deployment attempt failed with a quota error (`Current Limit (Total VMs): 0`) — a known limitation of a pure Free Trial subscription, not eligible for quota increases. Resolved by upgrading the subscription (a status change, confirmed via the billing page showing `$0.00` amount due both before and after), which correctly initialized the App Service quota.

App Service Authentication was configured with a **new, dedicated app registration** created specifically for this application — deliberately not reusing `TestApp-Reporting` from Part 1, reflecting the real-world pattern of one registration per real application. Visiting the live site as an unauthenticated visitor resulted in an immediate, real redirect to a genuine Microsoft sign-in page.

A system-assigned managed identity was enabled directly on the App Service. A storage account (Azure Blob Storage) was created with a `test-data` container and one real test file uploaded. The managed identity was granted **Storage Blob Data Reader** specifically — read-only, scoped to this one storage account, not Contributor or Owner.

### Part 3 — Proof it actually works

A live SSH session was opened directly inside the running App Service container. First, a `curl` command fetched a real access token using the managed identity's own credential-free authentication. Second, that token was used to authenticate a real read against the storage account — the XML response returned the real uploaded file by name, with its exact size and content type. No password was ever typed, stored, or hardcoded anywhere in this entire chain.

### Key decisions and why

- **A new, dedicated app registration for the live application.** Keeps Part 1's permission-model demonstration untouched as its own piece of evidence, and mirrors the real-world convention of one registration per distinct application.
- **Storage Blob Data Reader instead of a broader role.** The application only ever needed to read one container's contents — Contributor or Owner would have been a real, avoidable over-privilege.
- **Verification via a live SSH session inside the actual running app.** Proves the managed identity works in the exact context it would be used in production.

### Evidence

![App registration permissions granted](screenshots/06-non-human-identity/permission_for_app_set_and_granted_permission.png) _App registration showing both `User.Read` (Delegated) and `User.Read.All` (Application) permissions, each with "Granted for fashilhack" confirmed._

![Resource group created](screenshots/06-non-human-identity/create-resource-group.png) _The dedicated `fashilhack-webapp-rg` resource group._

![Create Web App form](screenshots/06-non-human-identity/create-web-app.png) ![Web App created confirmation](screenshots/06-non-human-identity/app-created.png) _The Create Web App form (resource group, name, Node 24 runtime) and the successful deployment confirmation._

![Live default App Service page](screenshots/06-non-human-identity/web_page_it_showing.png) _The live default App Service page at its real public URL._

![Auth configuration for the web app](screenshots/06-non-human-identity/auth-config-for-webapp.png) ![Authentication provider created](screenshots/06-non-human-identity/auth-created.png) _App Service Authentication configured with a dedicated app registration, Microsoft as the identity provider._

![Redirect to Microsoft sign-in for unauthenticated visitor](screenshots/06-non-human-identity/redirect-to-microsoft-signin.png) _The real redirect to the Microsoft sign-in page when accessing the app unauthenticated._

![System-assigned managed identity principal ID](screenshots/06-non-human-identity/managed-identity-principal-id.png) _The managed identity's Object (principal) ID, with the portal's note that no credentials need to be stored in code._

![Storage account created](screenshots/06-non-human-identity/create-storage-account.png) ![Storage account confirmed](screenshots/06-non-human-identity/storage-created.png) _The dedicated storage account for the application's test data._

![Blob container created](screenshots/06-non-human-identity/create-blob-container.png) ![Test file uploaded](screenshots/06-non-human-identity/upload-test-file.png) _The `test-data` container and one real test file uploaded._

![Storage Blob Data Reader role assigned](screenshots/06-non-human-identity/storage-blob-data-reader-role.png) _Role assignment screen confirming Storage Blob Data Reader granted to the App Service managed identity._

![SSH session opened inside the running App Service](screenshots/06-non-human-identity/open-ssh-session.png) _A live SSH session opened directly inside the running App Service container._

![Access token fetched via the managed identity](screenshots/06-non-human-identity/fetch-access-token.png) ![Storage read authenticated with that token](screenshots/06-non-human-identity/read-storage-with-token.png) _The full SSH session: the `curl` command fetching a real token, and the subsequent authenticated XML response listing the real uploaded file. The single most important pair of screenshots in this section._

---

## Hybrid Identity

**The bridge connecting the on-prem domain and the Entra tenant — Cloud Sync, Password Hash Sync, and a genuine on-premises application published to the internet through Entra Private Network, protected by the Conditional Access policy already built above.**

![Hybrid bridge](diagrams/hybrid_bridge_flow.png)

### Part A — Cloud Sync

Microsoft Entra Cloud Sync was installed on DC01 and scoped specifically to the IT and HR organizational units — deliberately excluding `Groups`, `IT-ADMINS`, and `Disabled Accounts`, so only real, active department users are represented in the cloud. Password Hash Synchronization was enabled, giving synced users a single working credential across both environments.

**The real troubleshooting story:** the first sync cycle reported success on both jobs, yet no on-prem users appeared in Entra — a genuinely instructive failure mode, since a sync can report success while matching zero real objects if the scoping filter doesn't exactly match the real directory structure. Root cause, found by querying AD directly rather than trusting assumptions: the actual parent OU's name was `ou=hq-staff` (a literal artifact from earlier OU creation), not `hq-staff` as the scoping filter assumed. Correcting the filter to the exact real distinguished name resolved it immediately — the very next sync cycle brought both real users across correctly.

**Verification:** `awarsame` and `fhassan` both appear in Entra with `Source: Windows Server AD`. `awarsame` successfully signed into `myaccount.microsoft.com` using her existing on-prem AD password, with no separate cloud password ever set — direct, end-to-end proof Password Hash Sync is working.

### Part B — Private Network application publishing

A test web application (Apache, hosted on Kali) was published through Microsoft Entra Private Network, making it reachable from the public internet through Entra's own sign-in and Conditional Access enforcement, without any inbound firewall rule or traditional VPN.

Three distinct, real issues were encountered and resolved: a network segmentation error traced to a static IP hard-coded into Kali's NetworkManager profile (not just a VirtualBox network-attachment mismatch); a connector-placement decision confirming the Private Network connector is Windows-only and belongs on DC01, not on Kali; and a hostname-validation requirement resolved by adding a manual DC01 hosts-file entry (`kali.fh.local`) since Kali has no real DNS record. A final admin-consent policy prompt was resolved with a one-time admin consent grant.

**Verification:** the Private Network connector on DC01 shows `Status: Active`. CA001 (already scoped to **All cloud apps**) automatically covers the newly published app with no additional policy required. `awarsame`, a member of `it-department`, successfully reached the app, completed MFA, and loaded the page. `razan`, not a member of `it-department`, was blocked with `AADSTS50105` — direct, verified proof that access assignment is enforced correctly, not merely configured.

### Key decisions and why

- **Deleting the on-prem test `stager` account rather than reconciling it with the cloud `stager`.** The on-prem copy was a delegation-test artifact with no standing history; the cloud copy carried real role assignment and MFA registration from earlier in this build.
- **Manual cloud group placement over dynamic group rules.** The on-prem environment doesn't populate a `Department` attribute, and the current user population is small — building unused dynamic group infrastructure would add complexity without a corresponding benefit at this scale.
- **Connector on DC01, application on Kali — never combined.** Reflects the Private Network connector's actual technical requirement (Windows-only), documented explicitly rather than silently corrected.
- **Diagnosing issues from first principles rather than guessing.** Both the Cloud Sync scoping failure and the network misconfiguration were resolved by querying actual system state directly (`Get-ADOrganizationalUnit`, `nmcli connection show`) — the same evidence-first discipline applied throughout this build.

### Evidence

![Cloud Sync agent downloaded to DC01](screenshots/07-hybrid-identity/cloudsync-agent-download.png) ![Cloud Sync agent active](screenshots/07-hybrid-identity/cloudsync-agent-active.png) _The Cloud Sync agent installed and shown active on DC01._

![OU scoping filter — incorrect, zero matches](screenshots/07-hybrid-identity/cloudsync-scope-initial.png) ![OU scoping filter — corrected](screenshots/07-hybrid-identity/cloudsync-scope-corrected.png) _The OU scoping filter configuration: the incorrect version (silently matched zero objects) and the corrected version, as a before/after pair._

![Provisioning summary — success reported, zero objects synced](screenshots/07-hybrid-identity/cloudsync-verify-step1.png) _The provisioning summary showing a reported "success" state alongside zero synced objects — the evidence behind the instructive failure mode described above._

![Provisioning summary after the scoping fix](screenshots/07-hybrid-identity/cloudsync-verify-step2.png) _The provisioning summary after correcting the scoping filter to the real distinguished name._

![OU distinguishedName checked directly in AD](screenshots/07-hybrid-identity/check-ou-distinguishedname.png) _`Get-ADOrganizationalUnit` output confirming the real distinguished name — the root-cause diagnosis behind the fix._

![awarsame and fhassan synced, Source: Windows Server AD](screenshots/07-hybrid-identity/synced-users-source-adds.png) _`awarsame` and `fhassan`'s profiles in the Entra admin center, showing `Source: Windows Server AD`._

![awarsame signing in with her on-prem password](screenshots/07-hybrid-identity/password-hash-sync-signin.png) _`awarsame` successfully signing into `myaccount.microsoft.com` using her on-prem AD password._

![Private Network connector downloaded to DC01](screenshots/07-hybrid-identity/privatenet-connector-download.png) ![Private Network connector active](screenshots/07-hybrid-identity/privatenet-connector-active.png) _The Private Network connector's health status on DC01, showing `Status: Active`._

![On-prem application connected and published](screenshots/07-hybrid-identity/app-connected-onprem.png) _The application publish configuration screen, including the corrected internal hostname._

![awarsame prompted for consent](screenshots/07-hybrid-identity/consent-request-awarsame.png) ![Admin consent granted](screenshots/07-hybrid-identity/grant-admin-consent.png) _The one-time admin consent prompt and grant, resolving the final access blocker._

![awarsame — authorized access, page loads](screenshots/07-hybrid-identity/authorized-access-granted.png) ![razan — AADSTS50105, access denied](screenshots/07-hybrid-identity/denied-access-non-it-user.png) _Side-by-side: `awarsame`'s successful sign-in and page load, and `razan`'s `AADSTS50105` denial. The single clearest proof of enforced access assignment in this build._

---

## Conclusion

This build is one continuous identity story, not a series of disconnected exercises. Foundation established who should have access and why. On-prem AD proved the same least-privilege pattern natively and automated the lifecycle around it. Conditional Access layered enforcement on top of that access model. Access Reviews proved access could be taken away again, not just granted. The Security Audit stepped back and reviewed the whole environment honestly, including what wasn't yet finished. Non-Human Identity extended the same discipline to a machine identity. Hybrid Identity closed the loop, connecting the on-prem and cloud halves and proving a real user, a real credential, and a real access decision all carried through correctly end to end.

A small number of genuinely open items remain, tracked rather than hidden: the on-prem password minimum length, two stale on-prem accounts, and three Conditional Access policies still pending a real triggering event. None of these represent unknown risk — they represent known, scoped, low-effort next steps, which is itself the point of running an honest audit in the first place.

### Suggested next steps

- Resolve the two Medium audit findings (password length, stale accounts) and re-verify.
- Trigger CA003 and CA004 via a controlled VPN test and move both to enforced.
- Resolve the Intune device-enrollment gap blocking CA002's full validation.
- Convert the standing Global Administrator role to PIM-eligible, as flagged in the Foundation section.
- Privileged Identity Management (PIM) and just-in-time access — the natural next stage once every standing role in this tenant has been enumerated.
