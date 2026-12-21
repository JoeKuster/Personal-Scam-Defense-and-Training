# Costs

![Every price in this guide, with a source and an as-of date.](../assets/headers/docs-costs.svg)

Checked December 2026.

All prices are US list prices per user, checked in December 2026. They exclude tax, and your agreement or reseller may differ. Check current pricing before you buy.

## Microsoft licenses

| Product | List price | Used in | Source |
| --- | --- | --- | --- |
| Microsoft Intune Plan 1 | $8.00 per user per month, paid yearly | Tier 2 | [Microsoft Intune pricing](https://www.microsoft.com/en-us/security/business/microsoft-intune-pricing) |
| Microsoft Defender for Endpoint Plan 1 | About $3.00 per user per month (covers up to 5 devices) | Tier 2 | [Microsoft security products pricing](https://www.microsoft.com/en-us/security/pricing/enterprise/featured-security-products), cross-checked with [Secureframe](https://secureframe.com/blog/defender-for-endpoint-p1-vs-p2-vs-business) |
| Microsoft Defender for Endpoint Plan 2 | About $5.20 per user per month | Tier 4 | [Microsoft security products pricing](https://www.microsoft.com/en-us/security/pricing/enterprise/featured-security-products), cross-checked with [Secureframe](https://secureframe.com/blog/defender-for-endpoint-p1-vs-p2-vs-business) |
| Microsoft Defender for Business (standalone) | $3.00 per user per month, paid yearly | Tier 3 alternative | [Microsoft Defender for Business](https://www.microsoft.com/en-us/security/business/endpoint-security/microsoft-defender-business) |
| Microsoft 365 Business Premium | $22.00 per user per month, paid yearly | Tier 3 | [Microsoft 365 Business Premium](https://www.microsoft.com/en-us/microsoft-365/business/microsoft-365-business-premium) |
| Defender Suite or Purview Suite for Business Premium | $10.00 per user per month each, paid yearly | Tier 4 add-on | [Microsoft security add-on plans](https://www.microsoft.com/security/pricing/small-medium-business/security-add-on-plans) |
| Microsoft Defender Suite or Microsoft Entra Suite (for E3) | $12.00 per user per month each, paid yearly | Tier 4 add-on | [Microsoft security suites pricing](https://www.microsoft.com/en-us/security/pricing/enterprise/security-suites) |
| Microsoft 365 E5 | $60.00 per user per month, paid yearly | Tier 4 | [Microsoft 365 enterprise plans](https://www.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-plans-and-pricing) |

**Monthly billing:** since April 2025, Microsoft prices annual subscriptions paid monthly about 5% higher than paying the year upfront ([Microsoft Tech Community](https://techcommunity.microsoft.com/t5/microsoft-365-blog/flexible-billing-for-microsoft-365-copilot-pricing-updates-for-annual/ba-p/4288536)).

## Other services

| Service | Price | Used in | Source |
| --- | --- | --- | --- |
| Windows Home to Pro upgrade | About $99 in the US, one time per PC. The price shown in Settings > System > Activation is the one that applies | Tier 2 and up: Defender for Endpoint and BitLocker management need Pro ([Microsoft](https://learn.microsoft.com/defender-endpoint/minimum-requirements)) | Microsoft Store, in Windows Settings |
| Microsoft 365 Backup | $0.15 per GB of protected content per month, restores free | Tier 3 backup of Microsoft 365 data | [Microsoft](https://learn.microsoft.com/microsoft-365/backup/backup-pricing) |
| Bitwarden Teams | $4 per user per month, billed annually | Tier 3 business password manager | [Bitwarden pricing](https://bitwarden.com/pricing/business/) |
| 1Password Teams Starter Pack, 1Password Business | $24.95 per month for up to 10 users; Business $8.99 per user per month, billed annually | Tier 3 business password manager | [1Password pricing](https://1password.com/business-pricing) |
| NextDNS Free | $0, capped at 300,000 queries a month. Past the cap the internet keeps working but nothing is blocked until the month resets | Tier 1 | [NextDNS pricing](https://nextdns.io/pricing) |
| NextDNS Pro | $19.90 per year, unlimited queries | Tier 1 | [NextDNS pricing](https://nextdns.io/pricing) |
| TeamViewer free | $0 for personal, non-commercial use; Android support is limited | Tier 2 remote assist | [TeamViewer product description](https://www.teamviewer.com/en-us/legal/product-descriptions/teamviewer-remote/) |
| TeamViewer Remote Access | $24.90 per month, billed annually; mobile support is an add-on | Paid remote assist | [TeamViewer pricing](https://www.teamviewer.com/en-us/pricing/), figure from [RealVNC's comparison](https://www.realvnc.com/en/blog/teamviewer-pricing/) |
| RustDesk (open-source server) | $0, self-hosted | Self-hosted remote assist | [RustDesk pricing](https://rustdesk.com/pricing) |
| RustDesk Server Pro Individual | $11.88 per month, billed annually | Self-hosted remote assist with audit log, access control, 2FA | [RustDesk pricing](https://rustdesk.com/pricing) |
| Small cloud VM (for self-hosting) | About $4 to $6 per month for the smallest sizes | Optional | [DigitalOcean](https://www.digitalocean.com/pricing/droplets), [Hetzner](https://www.hetzner.com/cloud) |
| Password manager family plan | Varies by vendor; check current pricing | Tier 1 | Vendor sites |
| External backup drive | About $60 to $100, one time | Tier 1 | [backups](backups.md) |
| Two hardware security keys | About $50 to $60, one time | High-risk person pack | [passkeys](passkeys.md) |
| Router hardening, guest network, passkeys, credit freeze (US) | $0 | Tier 0 and Tier 1 | [home network](home-network.md), [credit freezes](credit-freeze.md) |
| Paid credit monitoring or identity protection | $10 to $30 a month. Optional | Not required at any tier | [credit freezes](credit-freeze.md#what-monitoring-cannot-do) |
| Practice accounts and lab software | $0 for the options listed | Learning | [learning labs](learning-labs.md) |
| Training content | $0 | All tiers | [training/curriculum.md](../training/curriculum.md) |

## Per-user totals used in the charts

| Tier | What is counted | Per user per year (paid upfront) |
| --- | --- | --- |
| 0 | Built-in features | $0 |
| 1 | Password manager share plus optional NextDNS Pro | $0 to about $60 (estimate) |
| 2 | Intune Plan 1 plus Defender for Endpoint Plan 1 at $3.00 | $132 (plus Tier 1 costs) |
| 3 | Microsoft 365 Business Premium | $264 (plus Tier 1 costs) |
| 4 | Microsoft 365 E5 | $720 (plus Tier 1 costs) |

A month-to-month subscription with no annual commitment costs more again: Business Premium is $26.40 per user per month that way. Microsoft's plan page now leads with a Business Premium with Copilot bundle at $32.00. The plan without Copilot is still $22.00 and is all this guide needs.

**Example, one protected user at Tier 2:** $132 for licenses plus $19.90 for NextDNS Pro comes to about $152 a year paid upfront, or about $159 with monthly billing on the Microsoft licenses. Add cloud backup storage if the user's photos outgrow the free tier.

Back to the [README](../README.md).
