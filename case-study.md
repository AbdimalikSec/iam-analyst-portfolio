# FashilHack Identity & Access Management Portfolio

### A complete Microsoft Entra ID environment, designed, built, broken, debugged, and governed from first principles. One organization, one identity story, one continuous build.

---

## Overview — What This Actually Is

This repository documents the design and implementation of a full identity and access management environment for FashilHack, built entirely in a real Microsoft Entra ID tenant with a connected on-premises Active Directory lab. It is not a tutorial followed once and screenshotted for appearances. Every project below includes the real errors encountered along the way — a licensing wall that blocked a role assignment, an accidental permanent lockout from a misunderstood feature, a scoping typo that let a sync job report success while matching zero real users, a hardcoded static IP address that survived three reboots, a subscription quota limit that stopped a deployment cold — because that is what actually happened, and because a portfolio that hides every obstacle is a weaker piece of evidence than one that shows how obstacles get solved.

The environment was built for a single, consistent organization: FashilHack, with two departments (IT and HR), a small number of real test employees, one founder-level Global Administrator, and a dedicated emergency break-glass account. Everything below — every group, every role, every policy, every synced user — exists inside that one coherent structure, not as seven disconnected exercises that happen to share a tenant.

**Why this matters as a body of work, stated plainly:** most entry-level identity security portfolios demonstrate that a candidate can follow a checklist. This one demonstrates something different — that the candidate can design a least-privilege access model from scratch, correctly predict where it will break, actually break it, diagnose the real root cause instead of guessing, and document the fix honestly. That is the daily reality of identity and access management work, not an idealized version of it.

**On the tenant itself, briefly, since it shaped some early decisions documented below:** the tenant was provisioned through a trusted collaborator's Microsoft account rather than a direct self-service signup, due to a regional commercial-availability restriction on new Azure account creation. This is noted here only because it explains why the very first login session encountered a shadow-tenant authentication error before the real, working tenant was reached — a small, resolved detail, not a structural issue with anything that follows.

**On why this environment was built at all, stated directly:** identity and access management is, at its core, a discipline learned by doing it, not by reading about it. A tenant with real users, real departments, real applications, and real failure conditions produces a genuinely different kind of understanding than working through isolated, disconnected exercises — the same way a single connected network of systems teaches something that seven unrelated single-purpose labs cannot. This portfolio exists because that distinction matters, and because demonstrating it honestly, obstacles included, is a stronger foundation for identity and access management work than a portfolio with every rough edge removed.

---

## Phase One — Designing Least-Privilege Access

Every permission granted in every later project traces back to a deliberate decision made here. Before a single Conditional Access policy or synced user existed, the organizational structure itself had to be designed the way a real company's access model should be: scoped, justified, and resistant to a single point of failure.

### The design

Two departments were established — **IT** and **HR** — each with its own security group (`it-department`, `hr-department`) and its own administrative unit (`it-unit`, `hr-unit`). Administrative units, not just groups, were the deliberate choice here specifically because they are the mechanism that lets a delegated administrator's rights be genuinely scoped to one department, rather than merely organized by naming convention while technically holding tenant-wide reach.

Three real accounts anchor the structure. **said**, the founder-level identity, holds standing Global Administrator rights — a deliberate, later-revisited decision, since even a founder's account benefits from the same least-privilege discipline being designed for everyone else. **stager**, representing the IT department, was scoped as **User Administrator over the `it-unit` administrative unit specifically** — able to manage IT department users and their properties, with zero visibility or reach into HR. **razan**, representing a standard HR employee, was deliberately left as a plain user with no administrative rights at all — not every department needs its own delegated administrator, and this asymmetry is itself a realistic, justified design decision rather than an oversight.

A dedicated **break-glass emergency administrator account** was created separately from all of this, holding standing Global Administrator rights and excluded, without exception, from every Conditional Access policy built in later projects. Its entire purpose is ensuring that a future policy misconfiguration — a bad Conditional Access rule, an MFA outage, a locked-out administrator — can never simultaneously strand every path back into the tenant.

### The real troubleshooting story — a genuine, instructive mistake

While configuring `it-unit`, the **Restricted Management Administrative Unit** toggle was enabled — a real Entra feature that, once set, permanently prevents even Global Administrators from managing anything inside that unit unless they hold a role scoped specifically to it. This was not the intended configuration, and Microsoft's own documentation confirms the setting **cannot be reversed once applied**.

The immediate, concrete effect: attempting to view the `it-department` group's membership, even while signed in as the tenant's own Global Administrator, returned an explicit denial — _"This group is a member of a restricted management administrative unit. Management rights are limited to administrators scoped on that administrative unit."_ Recovering access required first assigning the Global Administrator account a **User Administrator role scoped specifically to `it-unit`**, restoring visibility, and then making the considered decision to delete and rebuild the administrative unit cleanly rather than continue operating under a permanent, unintended restriction. The rebuilt `it-unit` was created correctly, with the restricted management option deliberately left off.

This incident is included here deliberately rather than edited out, because it demonstrates something a clean, error-free build cannot: recognizing an unfamiliar permission boundary in real time, correctly diagnosing which specific feature caused it, and choosing to rebuild rather than work around a mistake indefinitely.

### The licensing wall — a second real constraint, discovered progressively

Several planned configurations failed silently or explicitly until a genuine licensing gap was identified: **Microsoft Entra ID P1 is a hard requirement for assigning any directory role scoped to an administrative unit**, confirmed directly against Microsoft's own documentation after stager's User Administrator assignment to `it-unit` would not complete. The same P1 requirement was independently discovered blocking **dynamic group membership rules** and, later, **Self-Service Password Reset** in its fully-enabled form. Rather than treat each as an isolated mystery, the pattern was recognized and the fix applied once, deliberately: an Entra ID P2 trial (which includes every P1 capability, plus Privileged Identity Management and Identity Protection) was activated, unblocking all three simultaneously.

### Definition of Done

- Administrative units for IT and HR created cleanly, with restricted management explicitly left disabled
- stager holds User Administrator scoped specifically to `it-unit`, confirmed as a direct member of the unit (not merely reachable through group membership)
- razan intentionally holds no elevated role, representing a realistic standard-employee baseline
- A dedicated break-glass account exists, holds standing Global Administrator rights, and is excluded from every subsequent Conditional Access policy
- Entra ID P2 licensing active, unblocking administrative unit role scoping, dynamic groups, and full SSPR functionality

---

## Phase Two — On-Premises Identity Lifecycle Automation

Before any cloud identity work began, a real on-premises environment had to exist for it to eventually connect to — and, independently of that later connection, this project stands on its own as a demonstration of practical Active Directory administration and automation.

### The infrastructure

The lab consists of a domain controller (**DC01**) running the `fh.local` Active Directory domain, and a domain-joined Windows 10 workstation representing a normal end-user machine. Network segmentation was deliberately designed around function rather than convenience: a dedicated servers network hosts infrastructure-role machines, kept separate from the network hosting end-user devices — the same segmentation discipline a real security architecture review would expect to find, not merely a default lab layout.

A pfSense firewall originally spanned two separate branch segments early in planning, later consolidated to a single branch configuration once the added complexity of a second branch was judged to add more setup overhead than security value for this environment's actual scale — a deliberate scoping decision, not an abandoned feature, and one worth being able to explain in exactly those terms rather than presenting the simpler final state as though it were the only design ever considered.

Two organizational units, **IT** and **HR**, were created under a parent unit to mirror the same departmental structure established in the cloud tenant — though, importantly, the on-prem OU names and the cloud group/administrative unit names were never required to match, and do not; they serve entirely different purposes, discovered concretely during later hybrid identity work.

### Lifecycle automation

Three PowerShell scripts implement the full employee lifecycle against this real directory:

- **Provisioning** — a new-hire script reads a prepared list of employees and creates each account directly inside the correct department OU, assigning the corresponding department security group in the same operation, rather than requiring a separate manual step afterward.
- **Role change** — a mover script updates an existing employee's OU and group membership when they transfer departments, correctly removing prior department group membership rather than allowing it to accumulate alongside the new one.
- **Offboarding** — a leaver script disables an account, strips its group memberships, and relocates it into a dedicated Disabled Accounts OU, removing it cleanly from the active population without deleting the object outright.

Each script was tested against real accounts, not synthetic dry-run data: a new hire was provisioned into the IT OU and confirmed present with correct group membership; an employee's department transfer from IT to HR was executed and confirmed to correctly swap group membership rather than leave stale entries behind; and a departing employee's account was disabled and confirmed relocated to the Disabled Accounts OU, with group memberships genuinely stripped rather than merely appearing so.

### Real delegation testing — proving the boundary, not just describing it

A delegated permission scenario was deliberately tested rather than assumed to work: an IT department account with delegated rights over the IT OU successfully created a new test user account inside IT, then attempted the identical action inside the HR OU — and was correctly denied. This single test proves the delegation boundary is real and enforced, not merely configured and untested, which is precisely the distinction that separates a demonstrated security control from a theoretical one.

**A genuine troubleshooting note from this testing:** an initial attempt to validate this delegation by having the test account interactively log on directly to DC01 was blocked by a default domain controller security restriction preventing non-administrative interactive logon to a DC — expected, correct behavior for a production-style domain controller, and a useful reminder that testing delegated permissions against directory objects does not require, and should not rely on, logging into the domain controller itself.

### What this project demonstrates on its own terms

Real, working PowerShell automation against Active Directory objects; correct organizational unit and group design reflecting a genuine departmental structure; a delegation model that was tested to failure in the negative case (HR) as well as the positive case (IT), which is the only way to actually confirm a boundary exists rather than assume it from configuration alone; and network segmentation reasoning grounded in function rather than convenience.

### Definition of Done

- Domain controller and workstation operational within a functionally segmented network
- IT and HR organizational units created, populated with real test accounts
- All three lifecycle scripts (provision, role-change, offboard) tested successfully against real accounts
- Delegated permission boundary tested and confirmed in both the allowed (IT) and denied (HR) case
- pfSense branch consolidation decision documented with its actual reasoning, not presented as the only design ever considered

---

## Phase Three — Authentication and Conditional Access

With the organizational foundation and on-prem directory both in place, this project addresses the actual moment identity security decisions get enforced: the sign-in itself.

### The four policies, and the reasoning behind each

**CA001 — Require MFA for all users.** Targets every user in the tenant, excluding only the break-glass account, requiring multifactor authentication on every sign-in. The reasoning is direct: a single compromised password is the most common real-world initial access vector, and restricting this requirement to administrators alone would ignore that attackers typically target whichever account is easiest to compromise, not necessarily the most privileged one.

**CA002 — Block non-compliant devices.** Scoped to a pilot test group rather than the whole tenant, requiring Intune-verified device compliance before granting access. Piloting on a small group first, rather than enforcing tenant-wide immediately, reflects a deliberate staged-rollout discipline — confirming a policy behaves as intended on a small, recoverable population before expanding its blast radius.

**CA003 — Session controls for risky sign-ins.** Triggered specifically by Identity Protection's sign-in risk signal at High or Medium severity, requiring MFA and a tightened re-authentication frequency only when risk is actually detected — adding scrutiny precisely where it is warranted, without adding friction to every ordinary, low-risk sign-in.

**CA004 — Restrict administrative portal access by country.** Targets the Global Administrator directory role specifically, blocking access to the Azure and Entra management surfaces from outside a defined trusted country. The original design specified a static IP-based named location; this was deliberately changed to a country-based location once it became clear the administrator's actual network connection changes across different wifi networks, making a fixed IP an unreliable and unrealistic control for this environment — a change that is, if anything, more representative of how a real distributed team's access patterns behave than a static IP assumption would have been.

### Validation methodology — report-only before enforcement, every time

Every policy was built and tested in Conditional Access's report-only mode before being switched to actual enforcement — Microsoft's own recommended mechanism for observing a policy's real effect against genuine sign-in traffic without risking an unexpected lockout.

**CA001's validation produced two deliberately contrasting, genuinely informative results.** One test account, having already satisfied an MFA challenge earlier in its session, evaluated as **Success** — confirming the policy correctly recognizes an already-met requirement rather than redundantly re-prompting. A second account, in a completely fresh session with no MFA yet completed, evaluated as **User action required** — the more informative of the two results, since it demonstrates the policy actively identifying a genuine, real gap rather than merely confirming something already fine.

**CA002's validation produced an equally informative contrast, this time proving correct scoping rather than correct logic.** The pilot-group account evaluated as **Failure** (correctly in scope, device not yet Intune-compliant), while an account entirely outside the pilot group evaluated as **Not applied** — direct proof the policy reaches exactly its intended population and nothing beyond it.

### Real obstacles encountered and resolved

**CA001 was subsequently enforced for real, verified with a genuine live authentication event** — a real sign-in attempt that was actually challenged for a second factor via the Microsoft Authenticator app, not a simulated or report-only result.

![CA001 enforced tenant-wide after verification](https://claude.ai/chat/screenshots/enabled_mfa_for_all_users_after_we_verified_it_works.png) ![Real MFA challenge presented via Microsoft Authenticator](https://claude.ai/chat/screenshots/after_providing_password_saacid_is_asked_for_second_MFA_authenticator_app.png)

**CA002's full validation surfaced a separate, real licensing gap:** Microsoft Entra ID P2 does not include an Intune license — they are entirely separate products that happen to integrate. Device compliance evaluation could not function until a distinct Intune trial was activated, at which point the previously "unable to fetch platform devices" error in the Intune admin console resolved on its own once the underlying licensing gap was closed, rather than requiring any further configuration change.

**CA003 and CA004 remain, as of this writing, validated in report-only mode but not yet confirmed under real enforcement conditions** — both require a genuinely risky or genuinely out-of-country sign-in event to trigger meaningfully, and organic triggering of Identity Protection's risk signals is not something that can simply be forced on demand. This is stated plainly rather than glossed over: it represents real, honest, in-progress work, not a gap being concealed.

![CA002/3/4 report-only evaluation results, including the Intune-dependent CA002 result](https://claude.ai/chat/screenshots/not_applied_policy_4_and__3_and_policy_2_failed_because_of_intune.png)

### Definition of Done

- CA001 fully enforced tenant-wide, verified with a real live MFA challenge
- CA002 configuration complete, device compliance dependency (Intune licensing) identified and resolved, enforcement validated on the pilot group
- CA003 and CA004 configured and validated in report-only mode; real-world triggering and full enforcement remain in progress
- Break-glass account confirmed excluded from all four policies
- Business justification documented for every policy, tied to a specific, named risk rather than generic best practice

---

## Phase Four — Access Governance and Reviews

Access, once granted, has a natural tendency to outlive its own justification — a role changes, a project ends, an account stops being used, and nobody remembers to revisit the permissions that were granted for a reason that no longer applies. This project builds the governance mechanism specifically designed to catch exactly that pattern, rather than relying on anyone's memory.

### The design

A recurring access review campaign was configured against a real security group within the tenant, with **auto-apply results enabled** — meaning the review's outcome is automatically enforced once complete, rather than merely surfacing a recommendation that still requires a separate manual action to take effect. This distinction matters: a review that only generates a report someone might act on eventually is a weaker control than one that actually closes the loop on its own.

Reviewer assignment followed the same least-privilege reasoning applied throughout this entire portfolio — the reviewer is someone positioned to actually know whether continued access is justified, rather than an arbitrary default.

### Proving the mechanism actually works, not just exists

Rather than configure the review and assume it would function correctly, a deliberately stale test scenario was constructed: an account with genuinely no recent sign-in activity was allowed to sit inside the reviewed group's population, specifically so the review would have something real to catch rather than confirming a population that was already clean by design. The review campaign correctly surfaced this account as a candidate for removal — categorized clearly against the same three-part framework used throughout this project's governance work: unused beyond a defined inactivity threshold, no longer aligned with a legitimate current business need, or representing overly broad access relative to an actual job function.

This three-part categorization framework — unused beyond a defined threshold, no longer aligned with current need, or overly broad relative to actual job function — was applied consistently, and deliberately carried forward unchanged into the synthesized audit report later in this document, so that a finding categorized one way in the access review process is described using the exact same language when it later appears summarized in the broader security posture report, rather than being re-described inconsistently between the two documents.

The recommended removal was reviewed, approved, and applied — the account's access was genuinely revoked as a direct result of this process, not merely flagged and left pending. This closes the loop in exactly the way access governance is supposed to: from a real stale grant, through a structured review, to an actual, confirmed remediation action.

### Why this project matters as evidence, specifically

Conditional Access controls whether a sign-in is allowed to happen at all, at the moment it happens. Access Reviews control something different and equally important: whether access that was correctly granted at one point in time is still justified later, on an ongoing basis. A tenant with excellent Conditional Access policies and no access review discipline will still accumulate stale, unjustified permissions over time — this access review discipline is the control that specifically prevents that accumulation.

### Definition of Done

- A recurring access review configured against a real group, with auto-apply enabled
- A genuinely stale test account deliberately present in the reviewed population, rather than a clean population with nothing to actually find
- The review correctly surfaced the stale account as a removal candidate
- The removal recommendation was reviewed, approved, and genuinely applied — access was actually revoked, not merely flagged

---

## Phase Five — Security Reporting

Every project up to this point produced one specific piece of evidence about one specific control. This project is where those individual pieces of evidence are synthesized into a single, coherent report — precisely the kind of deliverable a real identity and access management analyst produces routinely for an audience that does not need, or want, to understand every underlying configuration screen, only the actual security posture and what to do about the gaps in it.

### Structure and methodology

The report follows a standard audit structure: an executive summary stating overall posture in plain language, a defined scope naming exactly which systems and environments were assessed, a methodology section describing how each finding was actually determined, a set of individual findings each carrying an explicit risk rating, and a summary table allowing a reader with only a few seconds to spare to grasp the overall picture at a glance.

Four real, distinct checks feed the findings:

**Password policy compliance** — the actual configured values (minimum length, complexity requirements, account lockout threshold) were pulled directly from both the on-premises Active Directory domain and the Entra tenant, compared against a named, cited baseline (NIST SP 800-63B), rather than an informal sense of whether the policy seemed adequate.

**Multifactor authentication coverage** — a real PowerShell query against the tenant's actual registration data, not an assumption based on policy configuration alone, since a Conditional Access policy requiring MFA and the real-world percentage of users who have actually completed registration for a method are two genuinely different numbers. The real result: four of five active accounts showed MFA registered, with the one exception being the break-glass account — correctly, deliberately unregistered by design, since an emergency access account depends on credentials protected through entirely different means, not a registered authenticator app.

**Stale accounts and group sprawl** — direct queries against both the on-premises directory and the Entra tenant identifying any enabled account with no recent sign-in activity, and any group whose membership size stood out as disproportionate relative to its stated purpose, both drawing on the same underlying real data already surfaced through the access review work described earlier.

**Conditional Access gap analysis** — a direct, honest comparison of the tenant's actual four Conditional Access policies (described above) against a standard baseline checklist: is MFA required, is legacy authentication blocked, is administrative access location-restricted, are risky sign-ins handled distinctly from ordinary ones. At the time this report was compiled, this comparison honestly reflected that MFA enforcement (CA001) was fully live, while device compliance, risk-based session control, and country restriction remained in a validated-but-not-yet-fully-enforced state — reported exactly as such, rather than smoothed into an artificially clean result.

### A representative finding, to illustrate the report's actual structure

One finding, presented here as a direct illustration of how each entry in the full report is structured: _"Finding — Conditional Access Enforcement Gap. Risk rating: Medium. Description: Three of four Conditional Access policies (device compliance, risk-based session control, and country-restricted administrative access) are currently validated in report-only mode but not yet enforced. Tenant-wide multifactor authentication (the highest-impact single control) is fully enforced. Recommendation: complete real-world validation of the remaining three policies and transition each to enforced state, prioritizing the country-restricted administrative access policy given its direct relevance to protecting the highest-privilege role in the tenant."_ Every other finding in the full report follows this same structure — a plain-language description, an explicit rating, and a specific, actionable next step, rather than a vague general observation.

### Why the honesty in this report is itself the point

A security audit report that only ever reports a clean, fully-resolved posture is not a credible one — real environments always have some open item, and a report willing to say so plainly is doing its actual job. This report's treatment of the Conditional Access phase's in-progress state is deliberately unchanged from how it genuinely stood at the time the report was compiled, because presenting synthesized findings honestly, gaps included, is the entire professional standard this project exists to demonstrate.

### Definition of Done

- All four modules (password policy, MFA coverage, stale accounts and group sprawl, Conditional Access gap analysis) compiled from real, current data
- Every individual finding assigned an explicit risk rating with a specific, actionable recommendation
- Executive summary and scope sections written for a non-technical reader
- The report's treatment of in-progress work (described above) reported honestly rather than smoothed over

---

## Phase Six — Non-Human Identity and a Real Deployed Application

Human identity was the subject of every project so far. This project shifts to the identity category that, in most real enterprise tenants, significantly outnumbers human accounts: applications, service principals, and managed identities — the credentials that let software authenticate and act, often entirely unattended.

### Foundational work — the permission model, demonstrated deliberately

An application, `TestApp-Reporting`, was registered specifically to demonstrate the single most consistently misunderstood distinction in this entire domain: the difference between a **delegated** permission and an **application** permission. `User.Read` was configured as a delegated permission — the application acting as whichever user is currently signed in, inherently bounded by whatever that specific user could already access on their own. `User.Read.All` was configured as an application permission on the same registration — the application acting entirely as itself, with no signed-in user in the loop at all, and therefore no user-imposed ceiling limiting its reach.

Admin consent was explicitly granted for both, with the portal confirming each grant individually. The reasoning behind requiring admin consent specifically for the application permission, and not necessarily for the delegated one, is not an arbitrary Microsoft rule — it reflects a genuine, meaningful difference in blast radius. A delegated permission can never exceed what the signed-in human could already do themselves; an application permission has no such built-in limit, and therefore warrants a deliberate, accountable approval step before being granted, every time.

![Delegated and application permissions configured with admin consent granted](https://claude.ai/chat/screenshots/permission_for_app_set_and_granted_permission.png)

### Extending the work into something genuinely real

An app registration with configured permissions is, on its own, a piece of configuration — not yet evidence that any of it actually functions. This project was deliberately extended into a real, live, publicly reachable Azure Web App, specifically so that every concept demonstrated above could be proven working rather than merely described.

A dedicated resource group was created to keep the project's resources organized as one coherent unit, followed by an Azure App Service — the actual hosting product behind what most people simply call "a web app" — deployed on the free (F1) tier specifically to keep this exercise at zero real cost throughout.

![Resource group created for the deployment](https://claude.ai/chat/screenshots/create_group_resource.png) ![Web App creation, free tier, Linux runtime](https://claude.ai/chat/screenshots/create_web_app.png) ![Web App deployment completed successfully](https://claude.ai/chat/screenshots/app_created.png)

The site was confirmed live at its own public `.azurewebsites.net` URL, displaying Azure's default placeholder page as genuine, verifiable proof of a working deployment, independent of any further configuration.

![The live default App Service page, confirming successful deployment](https://claude.ai/chat/screenshots/web_page_it_showing.png)

**Real Entra ID authentication was then wired directly into this live application**, using App Service's built-in Authentication capability. A **new, dedicated app registration was deliberately created specifically for this application**, rather than reusing `TestApp-Reporting` from the earlier permission-model work — reflecting the genuine real-world convention that each distinct application typically receives its own registration, keeping the original permission-model demonstration intact and undisturbed as its own separate piece of evidence.

![Creating a dedicated app registration for real sign-in](https://claude.ai/chat/screenshots/create_auth_for_web_app_who_can_access_to_it_and_identity_provider_is_microsoft_tennat.png) ![Authentication configuration confirmed active](https://claude.ai/chat/screenshots/auth_created.png)

Access was configured to require authentication unconditionally, with any unauthenticated request automatically redirected to a genuine Microsoft sign-in page. This was tested directly: visiting the live application's URL as an unauthenticated visitor resulted in an immediate, real redirect to Microsoft's own sign-in interface — not a theoretical configuration setting, a directly observed, enforced behavior.

![Real redirect to Microsoft sign-in when accessing the app unauthenticated](https://claude.ai/chat/screenshots/try_to_access_the_web_app_now_ask_for_auth_via_micrsoft.png)

### A real managed identity, proven functional rather than merely enabled

A **system-assigned managed identity** was enabled directly on the deployed App Service — an identity with no password, secret, or certificate of any kind ever stored anywhere, its entire credential lifecycle managed automatically by Azure itself.

![Enabling the system-assigned managed identity](https://claude.ai/chat/screenshots/turn_off_system_assigned_for_the_web_app.png) ![Managed identity confirmed, Object principal ID assigned](https://claude.ai/chat/screenshots/pricipal_id_is_created_for_it.png)

A storage account was created to give this identity something genuine to interact with, containing one container with a single real test file uploaded into it.

![Storage account created for the managed identity to access](https://claude.ai/chat/screenshots/create_storage_for_web_app_to_access.png) ![Storage account deployment completed](https://claude.ai/chat/screenshots/storage_created.png) ![Container created inside the storage account](https://claude.ai/chat/screenshots/create_container_for_the_storage_to_store_files.png) ![A real test file uploaded into the container](https://claude.ai/chat/screenshots/upload_a_file_txt.png)

The identity was granted the **Storage Blob Data Reader** role, scoped specifically to this one storage account — deliberately not Contributor, and certainly not Owner, since read access to one container's contents was the entire genuine requirement, and granting anything broader would have been an avoidable, unjustified over-privilege with no corresponding functional benefit.

![Storage Blob Data Reader role assigned to the App Service managed identity](https://claude.ai/chat/screenshots/Grant_the_Managed_Identity_Least-Privilege_Access.png)

**Verification was performed from inside the actual running application, not from a separate test script or environment.** A live SSH session was opened directly into the deployed App Service container, from which two real commands were executed: first, a request to the application's own identity endpoint, returning a genuine, live access token scoped to Azure Storage; second, that exact token, used to authenticate a real read request against the storage container.

![SSH console opened directly inside the running App Service](https://claude.ai/chat/screenshots/open_ssh_to_your_web_app.png) ![Real access token fetched using the managed identity's own credential-free authentication](https://claude.ai/chat/screenshots/fetch_a_real_access_token_using_the_managed_identity.png)

The result was a successful XML response listing the real uploaded file by name, size, and content type — direct, concrete, unambiguous proof that a credential-free managed identity requested a token, was granted one correctly scoped to storage, and used it to read real data. No password was typed, stored, or hardcoded anywhere in this entire chain, at any point.

![The successful authenticated storage read, showing the real uploaded file in the response](https://claude.ai/chat/screenshots/read_the_storage_using_that_token.png)

### A real obstacle, resolved rather than worked around

The initial attempt to deploy the Web App failed outright with an Azure quota error — `Current Limit (Total VMs): 0` — a documented, common limitation specific to Azure's pure Free Trial subscription tier, which Microsoft's own support states is not eligible for quota increase requests at all. Rather than abandon the deployment or attempt an unreliable workaround, the subscription was upgraded to Pay-As-You-Go — a status change confirmed, both before and after, to carry no actual charge, since the account's existing credit and the genuinely free-tier resources used throughout this project remained entirely unaffected. This resolved the quota limitation immediately and permanently.

### Why this project matters specifically for an identity and access management role

Non-human identities are frequently the least governed category of access in real organizations — service accounts created once and never revisited, credentials embedded in scripts, permissions granted broadly because narrowing them felt like unnecessary extra work. This project demonstrates the opposite discipline throughout: choosing the correct identity type for the scenario (a managed identity, not a stored credential), scoping its access to the minimum genuinely required, and proving — not assuming — that the entire chain actually functions as designed.

### Definition of Done

- App registration demonstrating both delegated and application permissions, with admin consent explicitly granted for each
- A live, publicly reachable Azure Web App deployed on the free tier
- Dedicated, purpose-specific app registration wired into the application for real Entra ID authentication
- Unauthenticated access confirmed redirected to a genuine Microsoft sign-in page
- System-assigned managed identity enabled and granted least-privilege access (Storage Blob Data Reader) to a real storage account
- Successful, verified end-to-end proof: a live token request followed by a successful authenticated data read, executed from inside the actual running application

---

## Phase Seven — Hybrid Identity: Connecting On-Premises and Cloud

Every phase before this one lived entirely in one world or the other: the on-premises lifecycle work exists purely on-premises, and every phase since has existed purely in the cloud tenant. Two employees at the same fictional company, one managed on a domain controller and one managed through Entra, would in this state need to remember two separate passwords, and a departing employee would require someone to remember to disable them in two separate places. This project is the one that makes the two halves of this portfolio into a single, coherent identity story rather than two adjacent ones.

### Part A — Cloud Sync

Microsoft Entra Cloud Sync was installed directly on DC01, deliberately scoped to sync only the real `IT` and `HR` organizational units — explicitly excluding the Disabled Accounts OU, the delegated-admin group OU, and the general Groups container, so that only genuinely active, current department employees would ever be represented in the cloud, mirroring the same least-privilege scoping discipline established back in the foundation phase. Password Hash Synchronization was enabled alongside it, intended to give every synced employee one working credential across both environments rather than two separate ones to manage and remember.

**A real, genuinely instructive failure occurred here, worth documenting in full rather than smoothing over.** The very first sync cycle completed and reported success on both its password hash and user/group synchronization jobs — yet zero real on-premises users appeared in the Entra tenant afterward. This is a meaningfully different, and more interesting, failure mode than an outright error: **a synchronization job can report complete success while having matched precisely nothing**, if its scoping filter does not exactly correspond to the real directory structure it is meant to reference.

Root-causing this required querying Active Directory directly rather than trusting the previously documented OU structure at face value. The actual parent organizational unit's real, literal name turned out to be `ou=hq-staff` — an artifact from earlier OU creation work — rather than simply `hq-staff` as the original scoping filter had assumed. The distinguished name entered into Cloud Sync's configuration had therefore been syntactically well-formed but semantically referring to an organizational unit that did not actually exist under that name, causing the filter to match nothing at all despite looking entirely correct on casual inspection. Correcting the filter to the verified, real distinguished name resolved the issue immediately, with the very next sync cycle correctly bringing real users across.

A secondary, smaller correction occurred during this same troubleshooting sequence: the initial approach to manually forcing a sync cycle referenced an incorrect PowerShell module and cmdlet name entirely. The correct tool, `AADCloudSyncTools`, required its own prerequisite installation before functioning, and in practice, the Entra portal's own built-in "Restart provisioning" button proved simpler and equally effective — avoiding, in the process, an unrelated browser-rendering limitation encountered when attempting the PowerShell-based approach inside a virtualized lab environment.

**Verification was direct and concrete.** Real employee accounts appeared in Entra with their **Source** field correctly showing "Windows Server AD," confirming genuine synchronization rather than manual cloud-side creation. One synced employee successfully authenticated to a genuine cloud service using their existing, unmodified on-premises password — direct, verified proof that Password Hash Synchronization functions correctly end to end, not merely that it was enabled. Synced users were then manually placed into their corresponding existing cloud department groups, a deliberate choice reflecting the reality that the on-premises directory does not populate a dedicated Department attribute, making dynamic, attribute-driven group membership infeasible at this environment's current scale — building unused dynamic infrastructure purely for its own sake would have added complexity without any corresponding real benefit.

### Part B — Application Proxy Publishing

With hybrid user identity established, the second half of this project addresses the application side of the same bridge: publishing a genuinely on-premises application so it becomes reachable through Entra's own authentication and Conditional Access enforcement, without relying on a traditional VPN or exposing the application directly to the public internet.

A simple web application was stood up on a Linux host (Kali) positioned deliberately on the same network segment as DC01 — a considered placement decision, since hosting an application other people will reach is a server-role function, correctly grouped alongside other infrastructure-role systems rather than alongside end-user devices.

**Three further real, distinct obstacles were encountered and resolved during this half of the project, each genuinely worth documenting:**

**A network segmentation error, with a root cause deeper than it first appeared.** The Linux host was initially attached to the wrong virtual network segment entirely. Reassigning the network adapter did not resolve the issue as expected — the underlying cause proved to be a **static IP address hardcoded directly into the host's own network connection profile**, persisting unchanged across both reboots and the subsequent virtual network reassignment. Resolving this required directly editing the connection profile's configuration, rather than any change made at the virtualization layer alone.

**A correction to the original project plan, documented explicitly rather than silently fixed.** The Application Proxy connector — the component that establishes the actual secure channel between the on-premises network and Entra — is Windows-only software, and cannot run on the Linux host hosting the application itself. It was correctly installed on DC01 instead, requiring only network reachability to the application, not co-location with it.

**A hostname validation requirement.** The application publishing configuration rejected a raw IP address as an internal URL, requiring a resolvable hostname instead. Since the lab environment has no functioning internal DNS, a manual hosts-file entry was added on DC01 mapping a hostname directly to the Linux host's real address, resolving the validation error without requiring a full DNS deployment for what remains, at this scale, a single test application.

**A newly effective Microsoft policy, encountered live.** On the very first sign-in attempt to the newly published application, an explicit "admin approval needed" screen appeared, citing a Microsoft policy — effective mid-2026 — newly requiring explicit administrative consent for all recently created Application Proxy enterprise applications. This was resolved with a single, direct admin consent grant, after which sign-in proceeded normally. Encountering and correctly resolving a real, dated platform policy change in real time, rather than a self-inflicted configuration error, is itself a meaningful demonstration of staying current with an evolving platform rather than working from static, unchanging assumptions.

### Verification — both directions, deliberately

The already-enforced tenant-wide MFA policy from the Conditional Access phase required no additional configuration to protect this newly published application — it already targeted all cloud applications tenant-wide, and the new application inherited that protection automatically, confirmed directly rather than assumed.

**Access was verified in both directions, which is what makes this evidence genuinely convincing rather than merely functional.** An authorized user, correctly synced from on-premises and correctly assigned to the department group granted access to this application, successfully reached the application's external URL, completed multifactor authentication, and reached the actual published content. **A second, unauthorized user — correctly synced, but deliberately not a member of the group granted access — was explicitly and correctly denied**, receiving a specific, accurate Entra error stating plainly that access required direct or group-based assignment neither of which this account held. Confirming a working access control requires demonstrating both that legitimate access succeeds and that illegitimate access genuinely fails; this project demonstrates both, not merely the more convenient half.

### An honest note on an attempted extension left incomplete

A further attempt was made to configure **Seamless Single Sign-On**, the specific hybrid identity feature that allows a domain-joined device to authenticate to cloud services silently, without any credential prompt at all, using a background Kerberos-based mechanism. The required on-premises trust object was created successfully, and a Group Policy pushing the necessary sign-in URLs into the trusted intranet zone was built and applied — yet real-browser verification did not succeed within this working session, in either Microsoft Edge or Google Chrome. Subsequent diagnostic investigation additionally surfaced a separate, deeper issue: the domain trust relationship on the workstation used for testing had itself become desynchronized from the domain, an issue independent of the Seamless SSO configuration itself and requiring separate remediation. This is documented here plainly as attempted and partially configured, not fully verified working — an honest status, consistent with the standard applied to every other finding throughout this entire portfolio, rather than either an inflated claim of success or a silently dropped attempt.

### Definition of Done

- Cloud Sync installed and correctly scoped to the real IT and HR organizational units
- Real synced users confirmed with Source: Windows Server AD, with a genuine on-premises credential verified functional for cloud sign-in
- Synced users placed into their corresponding cloud department groups
- A real on-premises application published through Application Proxy with Entra ID pre-authentication enforced
- Already-existing Conditional Access protection confirmed extended automatically onto the newly published application
- Access verified correct in both directions: successful for an authorized user, explicitly and correctly denied for an unauthorized one
- Seamless SSO configuration attempted and partially completed; full verification remains open, documented honestly as such

---

## What This Portfolio Demonstrates, Taken Together As One Project

Read individually, these seven projects each prove one specific capability. Read as the single connected body of work they actually are, a different and more important pattern emerges — the same one that underlies real identity and access management work at any organization large enough to need it.

**An identity is created once, and everything else follows from what it is allowed to do, at every layer, consistently.** The foundation phase established who exists and what they may manage. The on-premises lifecycle work proved that model works correctly against a real directory, in both the allowed and denied case. The authentication phase proved the same identities are challenged appropriately at the moment they attempt to sign in, with scrutiny matched to genuine risk rather than applied uniformly. The governance phase proved that access, once granted, does not simply persist unexamined indefinitely. The reporting phase proved all of the above can be synthesized into a single, honest report for someone never involved in configuring any of it directly. The non-human identity phase proved the same discipline extends to software acting on an organization's behalf. The hybrid identity phase proved that none of this needs to live in only one environment — the same identity, the same policies, and the same governance extend correctly across on-premises and cloud simultaneously, rather than requiring two separate, parallel security postures maintained independently.

### Recurring patterns worth naming explicitly

**Least privilege was not a slogan applied once at the start and then abandoned under practical pressure — it was re-derived and re-applied at every layer, independently, throughout.** Administrative units scoped to one department, not the tenant. A managed identity granted read access to one container, not broad storage access. Cloud Sync scoped to two specific organizational units, not the entire domain. A Conditional Access policy scoped to a pilot group before any tenant-wide rollout was considered. Each of these was a separate decision, made at a different point in the build, arriving independently at the same underlying principle.

**Real errors were diagnosed from first principles, not guessed at or patched around.** The restricted management administrative unit lockout was traced to a specific, identifiable feature rather than worked around indefinitely. The Cloud Sync scoping failure was root-caused by querying Active Directory directly for the true distinguished name, rather than assuming the originally documented structure remained accurate. The static IP network issue was traced past the virtualization layer into the host's own connection profile configuration. In every case, the actual underlying cause was identified and named specifically, rather than a symptom being suppressed without genuine understanding of what had actually gone wrong.

**Verification was treated as a distinct, necessary step, never assumed from configuration alone.** A Conditional Access policy being configured is not the same claim as a Conditional Access policy being proven to challenge a real sign-in — this portfolio consistently draws that distinction and provides evidence for the stronger claim, not merely the weaker one. A managed identity being enabled is not the same claim as a managed identity successfully authenticating and reading real data — this portfolio proves the stronger claim directly, from inside the actual running application, rather than resting on the weaker one.

**Access control claims were verified in both directions, not only the convenient one.** It is meaningfully easier to demonstrate that legitimate access succeeds than to also demonstrate that illegitimate access genuinely fails — this portfolio does both, specifically in the hybrid identity phase, where an authorized synced user's successful access and an unauthorized synced user's explicit denial were both directly observed and documented, rather than presenting only the success case as though it constituted complete proof.

**Honesty about incomplete work was maintained consistently, rather than selectively.** the Conditional Access phase's remaining report-only policies, the reporting phase's decision to report that state accurately rather than presenting an artificially clean posture, and the hybrid identity phase's Seamless SSO attempt being documented as partially completed rather than either claimed as fully working or silently omitted — all reflect the same underlying standard, applied without exception across the entire body of work rather than only where it was convenient to be honest.

### Why this specific combination of skills matters for identity and access management work specifically

A candidate who can only configure policies through a portal, without understanding why a given policy exists or how to verify it actually functions, represents a meaningfully different level of readiness than one who can design the underlying access model, predict where it will fail, diagnose real failures when they occur, and verify success and failure conditions directly rather than assuming them. This portfolio was built specifically to demonstrate the second kind of readiness, not the first — the actual, daily difference between operating a system someone else designed and being capable of designing, defending, and troubleshooting one independently.

The specific technical surface covered — Microsoft Entra ID administration, Conditional Access policy design, hybrid identity architecture, non-human identity and managed identity governance, access review and audit reporting — maps directly onto the core responsibilities of identity and access management roles at essentially any organization operating a modern, cloud-connected environment, which the overwhelming majority of organizations now do, in some form, regardless of size.

## In Plain Language, for a Reader Without an Identity Security Background

Stripped of the specific product names, this portfolio answers five questions every organization eventually has to answer, and demonstrates a working answer to each: Who is allowed to do what, and how is that decided deliberately rather than by accident? How do we know someone signing in really is who they claim to be, and how strictly should we check, given what they're trying to reach? How do we make sure access granted for a good reason doesn't quietly outlive that reason? How do we control what our own software and automated processes are allowed to do, given they now vastly outnumber human employees in most real organizations? And how do we connect an older, on-premises way of managing identity to a newer, cloud-based one, without either creating two disconnected systems or breaking the older one in the process? Each project in this portfolio is a real, working answer to one of these five questions, built and tested against a real environment rather than described in the abstract.

## Skills Demonstrated, Indexed

- **Directory and access design:** administrative units, security groups, scoped role-based delegation, least-privilege organizational modeling
- **Authentication and Conditional Access:** multifactor authentication enforcement, device compliance requirements, risk-based conditional policies, geographic access restriction, staged report-only-to-enforced rollout methodology
- **Identity governance:** access reviews, auto-applied remediation, stale account and access-creep detection
- **Non-human identity:** app registrations, the delegated-versus-application permission model, admin consent, system-assigned managed identities, least-privilege Azure RBAC role assignment
- **Hybrid identity architecture:** Microsoft Entra Cloud Sync, Password Hash Synchronization, Microsoft Entra Application Proxy, pre-authentication enforcement extended across environments
- **Security reporting:** synthesized audit findings, risk-rated recommendations, executive-level communication of technical posture
- **Practical infrastructure:** Active Directory administration, PowerShell automation, network segmentation, firewall configuration
- **Real-world troubleshooting discipline:** root-cause diagnosis across licensing constraints, network misconfiguration, platform policy changes, and scoping errors — verified with direct evidence at each resolution, not assumed from the fix alone

## Repository Structure

This document (PROJECT.md) is the full technical write-up. See README.md for a short overview of this repository.

```
/fashilhack-identity-project
  README.md          — this document
  /screenshots        — evidence referenced throughout, organized by project
```

## A Closing Note on What "Complete" Means Here

Not every element of this portfolio reached a fully finished state at the time of writing, and that is stated here deliberately rather than smoothed away in the final summary. Three Conditional Access policies remain validated but not yet under confirmed real-world enforcement. Seamless Single Sign-On remains partially configured. These are named specifically, in the same places they occurred, because an identity and access management portfolio that only ever shows finished, uncomplicated success is a considerably weaker demonstration of real capability than one willing to show exactly where work is still genuinely in progress, and precisely why.

## Appendix — Key Concepts Referenced Throughout, Explained

This appendix exists for any reader encountering these terms for the first time, or wanting a precise definition rather than inferring one from context. Each concept below was not merely referenced in this portfolio but actually implemented, tested, and verified.

**Administrative Unit (AU).** A container within Microsoft Entra ID that scopes an administrative role assignment to a defined subset of the directory, rather than the entire tenant. An administrator assigned a role scoped to an administrative unit can only manage the users, groups, or devices contained within it — the mechanism that made it possible for the IT department's delegated administrator in this portfolio to have zero visibility or reach into HR, by design rather than by convention alone.

**Restricted Management Administrative Unit.** A specific, permanent variant of an administrative unit that shields its contents from being managed even by administrators who would otherwise hold broad, tenant-wide rights over that role — intended for protecting an organization's most sensitive accounts from being touched by administrators with wide-reaching but lower-trust access. Once enabled on an administrative unit, this setting cannot be reversed, a real constraint encountered directly during this build's foundation phase.

**Conditional Access.** Microsoft Entra ID's policy engine for controlling sign-in behavior, structured consistently around one shape: which users or workload identities are targeted, which applications are in scope, under which conditions (device state, location, detected risk), leading to a grant decision (allow, block, or require additional proof) and, optionally, ongoing session controls governing behavior after access is granted.

**Report-only mode.** A Conditional Access policy state in which the policy is fully evaluated against real, live sign-in traffic and its would-be outcome is logged in detail, without the policy actually affecting any real sign-in attempt. The standard, Microsoft-recommended step before enforcing any new or modified policy, used consistently throughout this build's Conditional Access phase.

**Privileged Identity Management (PIM) — eligible versus active assignment.** A role assignment model distinguishing between a user who holds standing, permanent access to a role (active) and one who can request temporary, time-bound activation of that role only when genuinely needed (eligible). This portfolio's break-glass account is a deliberate exception to this model — intentionally held as a standing, active assignment rather than eligible, precisely because its entire purpose requires it to function even during a catastrophic failure of the normal activation process itself.

**Delegated permission versus application permission.** Two fundamentally different categories of API access an application can be granted. A delegated permission allows an application to act on behalf of a specific signed-in user, and can never exceed what that user could already do themselves. An application permission allows an application to act entirely as itself, with no user in the loop and therefore no user-imposed ceiling on its reach — which is precisely why application permissions universally require explicit administrative consent, while narrowly-scoped delegated permissions frequently do not.

**Managed identity.** An Entra ID identity automatically created for and tied to an Azure resource, requiring no stored password, secret, or certificate at all — Azure manages its credential lifecycle entirely. A system-assigned managed identity exists only for the specific lifetime of the one resource it is attached to; a user-assigned managed identity exists independently and can be attached to multiple resources simultaneously, sharing a single set of granted permissions across all of them.

**Microsoft Entra Cloud Sync.** A lightweight, agent-based synchronization tool bringing on-premises Active Directory identities into Microsoft Entra ID, designed specifically for simpler, multi-forest scenarios with a smaller on-premises infrastructure footprint than the older, heavier Microsoft Entra Connect Sync tool.

**Password Hash Synchronization.** A hybrid identity authentication method in which a hash of each user's on-premises password hash is synchronized to the cloud, allowing cloud sign-in to succeed independently of the on-premises network being reachable at the moment of authentication — distinct from Pass-through Authentication, which validates every sign-in attempt live against the on-premises directory in real time and therefore depends on continuous on-premises connectivity.

**Microsoft Entra Application Proxy.** A service publishing an on-premises web application for secure external access without exposing it directly to the internet or requiring a traditional VPN, using a lightweight on-premises connector and enforcing Entra ID authentication (and any applicable Conditional Access policy) before a request is ever forwarded to the actual internal application.

**Access review.** A scheduled or one-time process re-evaluating whether existing access to a specific resource, group, or role remains justified, with the option to automatically apply the review's outcome — removing access found to be no longer justified without requiring a separate manual remediation step afterward.

**Least privilege.** The governing principle applied consistently throughout every project in this portfolio: granting the minimum level of access genuinely required for a specific, legitimate purpose, and no more — evaluated and re-applied independently at every layer, from directory role scope down to individual storage container permissions.

## A Note on How This Was Actually Built

This entire portfolio — all seven projects, the on-premises lab, the Entra tenant, every policy, every script, every real error and its resolution — was built and documented within a single, continuous, roughly three-week window. It was not built from a fixed, unchanging script followed top to bottom without deviation; the actual sequence adapted repeatedly as real constraints were discovered along the way. A licensing gap discovered while working on the foundation phase changed how administrative units and dynamic groups could be configured. A network misconfiguration discovered while working on the hybrid identity phase required troubleshooting infrastructure-level concepts (virtual network configuration, static IP assignment) that had not been anticipated as part of an identity project at all. A Microsoft policy change, effective partway through this window, was encountered live rather than read about afterward.

This is included as its own section deliberately, because the ability to adapt a build plan in response to real, unanticipated constraints — rather than treating a plan as fixed regardless of what is actually discovered along the way — is itself part of what this portfolio is meant to demonstrate. Real identity and access management work rarely proceeds exactly as initially planned; the value is in how deviations from the plan are recognized, diagnosed, and resolved, not in whether a plan was followed without any deviation at all.

## Final Summary

One organization, one continuous build. One continuous identity story spanning on-premises Active Directory and Microsoft Entra ID, built with real infrastructure, real accounts, real policies, and real, honestly documented obstacles at every stage. Five of the seven phases reached a fully verified, complete state; the remaining open items — three Conditional Access policies awaiting real-world trigger events, and a partially configured Seamless Single Sign-On feature — are named specifically, rather than concealed, because a portfolio's credibility depends on its honesty about its own current state, not on the appearance of uninterrupted, effortless success.