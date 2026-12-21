# Tier 4: Enterprise grade

![Monitoring, response, and governance for a whole organization.](../assets/headers/docs-tier-4-enterprise.svg)

Checked December 2026.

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
| Remote help for managed devices | Remote Help add-on or Intune Suite | Helper sessions tied to Intune roles and audit logs. On Android it supports only certain devices enrolled as dedicated (kiosk) devices |
| Managed detection and response | Microsoft Defender Experts or a third-party MDR or SOC | People watching and responding to alerts 24 hours a day |

## Ways to buy

- **Microsoft 365 E5:** everything in one license.
- **Business Premium plus add-ons:** the Defender Suite or Purview Suite add-ons for Business Premium (each listed at $10 per user per month in the US).
- Microsoft also sells an E7 plan above E5. It adds nothing this guide relies on.
- **E3 plus add-ons:** Microsoft Defender Suite or Microsoft Entra Suite (each listed at $12 per user per month).

## Notes

- Attack Simulation Training only targets mailboxes in your own tenant. It cannot send simulations to a protected user's personal email address.
- On Android, the Global Secure Access client ships inside the Microsoft Defender app, alongside Defender's web protection. Test how the two interact (and how a filtering Private DNS behaves with them) on a test phone before rollout.

## Do you really need this tier?

Ask these before spending:

1. Does a law, contract, or insurer require specific controls or 24-hour monitoring?
2. Is there a threat in your [protection matrix](protection-matrix.md) that still scores 2 or lower at Tier 3 and would be costly if it happened?
3. Does anyone have the time to act on the extra alerts? If not, buy the people (an MDR service) before the product.

For one high-risk person, as opposed to a whole organization, start with the free [high-risk person pack](scenarios.md#high-risk-person-pack).

Want to learn these tools before you buy them? See [learning labs](learning-labs.md). To see what attackers do at this level, see [public threat reports](threat-reports.md).
Rehearse the response before you need it: see [tabletop exercises](tabletop-exercises.md#level-4-enterprise-2-to-4-hours).

## On another platform

See [alternatives](alternatives.md#the-same-tiers-on-each-ecosystem) for the equivalent on Google Workspace, Apple, and independent tools, and for MDR providers.

## Official documentation

- [Microsoft Defender XDR overview](https://learn.microsoft.com/en-us/defender-xdr/microsoft-365-defender)
- [Attack simulation training](https://learn.microsoft.com/en-us/defender-office-365/attack-simulation-training-get-started)
- [Microsoft Entra ID Protection](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection)
- [Global Secure Access](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access)
- [Remote Help on Android](https://learn.microsoft.com/intune/remote-help/plan#supported-platforms)

**Ask your AI assistant:** "Help me decide whether my business needs an MDR service. Ask me about our size, our data, and who reads alerts today." More in the [small business prompts](../prompts/small-business-prompts.md).

Previous: [Tier 3](tier-3-small-business.md). Back to the [README](../README.md).
