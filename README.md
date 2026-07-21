# FashilHack Identity & Access Management Project

A complete Microsoft Entra ID identity and access management environment, built end-to-end for a fictional organization — least-privilege administrative delegation, enforced Conditional Access, hybrid identity connecting on-premises Active Directory to the cloud, non-human identity and managed identity governance, access reviews, and synthesized security reporting.

Built as one continuous, real environment rather than a set of disconnected exercises — including the real errors encountered along the way (a licensing wall, an accidental permanent lockout, a scoping typo, a hardcoded static IP, a subscription quota limit) and how each was actually diagnosed and resolved.

## What's in this repo

- **[PROJECT.md](PROJECT.md)** — the full technical write-up: every phase of the build, the reasoning behind each design decision, the real obstacles encountered, and how each was resolved.
- **`/screenshots`** — evidence referenced throughout PROJECT.md.

## Skills demonstrated

Microsoft Entra ID administration · Conditional Access policy design · hybrid identity (Cloud Sync, Application Proxy) · non-human identity and managed identities · access reviews and governance · security audit reporting · Active Directory and PowerShell automation · least-privilege access design

## Status

Five of seven build phases fully complete and verified. Two items remain openly in progress (three Conditional Access policies awaiting real-world trigger events, and a partially configured Seamless SSO feature) — documented honestly in PROJECT.md rather than hidden.