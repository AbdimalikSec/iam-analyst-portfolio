# FashilHack Identity & Access Management Project

**A real Microsoft Entra ID environment, built from nothing — and broken on purpose along the way, so it could be fixed for real.**

Most identity security portfolios show you the finished configuration. This one shows the whole thing: an organization designed from scratch with least-privilege access at every layer, a Conditional Access framework tested and enforced against real sign-ins, an on-premises Active Directory connected live to the cloud, a working non-human identity that actually authenticates and reads real data with zero stored passwords and every real mistake that happened getting there, diagnosed and fixed the way it actually happens in production, not edited out to look clean.

**Read the full build:** [`CASE-STUDY.md`](CASE-STUDY.md)

## What's actually in here

- Least-privilege administrative delegation, scoped to the department it belongs to
- Four Conditional Access policies, validated before enforcement, one already live and verified with a real MFA challenge
- Hybrid identity connecting on-premises Active Directory to Entra ID, including a real scoping bug that let a sync report success while matching nothing
- A managed identity that genuinely authenticates and reads real data — no password, anywhere, ever
- Access reviews that catch real stale accounts, and a security report that says so honestly

## Evidence

Every claim above is backed by a real screenshot in `/screenshots`, referenced directly in the write-up not asserted without proof.

## Where this stands right now

Five of seven build phases are fully done and verified. Two are genuinely still open — stated plainly in the write-up, not hidden, because a portfolio that only shows success isn't a believable one.