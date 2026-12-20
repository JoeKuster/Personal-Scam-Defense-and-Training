# Tier 4: Enterprise grade

**Cost:** about $60 per user per month at list price for Microsoft 365 E5 (about $720 per year), or add-on suites on top of Business Premium or E3. **Goal:** full detection and response across devices, identity, email and web, plus realistic phishing simulation and someone watching alerts around the clock.

This tier is rarely worth it for a family. It fits regulated businesses, larger teams, or anyone who is a likely target (executives, finance staff, public figures).

## What this tier adds

| Capability | Example product | What it adds over Tier 3 |
| --- | --- | --- |
| Full endpoint detection and response | Microsoft Defender for Endpoint Plan 2 | Advanced hunting, longer data retention, threat analytics |
| Advanced email protection and phishing simulation | Microsoft Defender for Office 365 Plan 2 with Attack Simulation Training | Realistic simulated phishing campaigns with built-in training, automated investigation for email |
| Identity risk | Microsoft Entra ID P2 | Risk-based Conditional Access, privileged identity management, access reviews |
| Secure web gateway and private access | Microsoft Entra Internet Access and Private Access (Global Secure Access) | Web filtering and Conditional Access for all internet traffic, zero-trust access to private apps |
| Premium vulnerability management | Defender Vulnerability Management add-on | Continuous assessment and prioritized remediation |
| Remote help for managed devices | Intune Suite (Remote Help) | Helper sessions tied to Intune roles and audit logs. On Android it supports dedicated (kiosk) devices only |
| Managed detection and response | Microsoft Defender Experts or a third-party MDR or SOC | People watching and responding to alerts 24 hours a day |

## Ways to buy

- **Microsoft 365 E5:** everything in one license.
- **Business Premium plus add-ons:** the Defender Suite or Purview Suite add-ons for Business Premium (each listed at $10 per user per month in the US).
- **E3 plus add-ons:** Microsoft Defender Suite or Microsoft Entra Suite (each listed at $12 per user per month).

## Notes

- Attack Simulation Training only targets mailboxes in your own tenant. It cannot send simulations to a protected user's personal email address.
- On Android, the Global Secure Access client ships inside the Microsoft Defender app, alongside Defender's web protection. Test how the two interact (and how a filtering Private DNS behaves with them) on a test phone before rollout.
