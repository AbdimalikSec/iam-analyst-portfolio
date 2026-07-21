# FashilHack Identity & Access Management Build

A complete Microsoft Entra ID identity and access management environment — built end to end for a real organizational structure, with hybrid identity, enforced Conditional Access, non-human identity governance, and continuous security reporting.

![Live, authenticated managed identity reading real data from Azure Blob Storage](https://claude.ai/chat/screenshots/read_the_storage_using_that_token.png)

## Highlights

- ✅ Least-privilege administrative delegation, scoped to individual departments — verified by testing both the allowed and denied case
- ✅ Tenant-wide multifactor authentication, fully enforced and verified with a real, live authentication challenge
- ✅ On-premises Active Directory synchronized into the cloud tenant, with a real credential proving Password Hash Sync end to end
- ✅ A live, publicly deployed Azure Web App, secured with real Entra ID sign-in and a credential-free managed identity — proven with a live token request and a successful authenticated data read
- ✅ Recurring access reviews that catch stale access automatically, and revoke it — not just flag it
- 🟡 Three Conditional Access policies validated and awaiting a real-world trigger event before full enforcement (documented honestly, not hidden)

## What's in this repo

- **[BUILD_LOG.md](https://claude.ai/chat/BUILD_LOG.md)** — the full technical write-up: every phase of the build, the reasoning behind each decision, the real obstacles hit along the way, and exactly how each was diagnosed and resolved.
- **`/screenshots`** — evidence referenced throughout the write-up.

## Skills demonstrated

`Microsoft Entra ID` `Conditional Access` `Hybrid Identity` `Cloud Sync` `Application Proxy` `Managed Identities` `Access Reviews` `Security Reporting` `PowerShell` `Active Directory` `Least-Privilege Design`

## Why this exists

Most identity portfolios show that a checklist was followed. This one shows a real environment with real errors, real root-cause debugging, and honest documentation of what's still in progress. That's the actual, daily work of identity and access management.

Full write-up: **[BUILD_LOG.md](https://claude.ai/chat/BUILD_LOG.md)**