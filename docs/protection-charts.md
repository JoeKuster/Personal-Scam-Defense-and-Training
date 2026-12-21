# Protection charts

![Coverage and cost by tier, and what to do first.](../assets/headers/docs-protection-charts.svg)

Checked December 2026.

All charts use the scores from the [protection matrix](protection-matrix.md) and list prices from [costs.md](costs.md). Scores are judgment calls for planning, not lab measurements. The rows are not equally important, and your own weights matter more than any total.

Product names on this page come from the Microsoft worked example. Other platforms use other names. See [alternatives](alternatives.md#translating-the-worked-example).

## Coverage by tier (device threats)

![Bar chart of device threat coverage out of 30: Tier 0 scores 9, Tier 1 scores 16, Tier 2 scores 22, Tier 3 scores 27, Tier 4 scores 30](../assets/chart-coverage-by-tier.svg)

This chart covers the ten device threats only. It leaves out the scams that cost people the most money, which happen in conversation and are covered by free steps. See [part 2 of the matrix](protection-matrix.md#part-2-scams-that-happen-in-conversation).

## Coverage of conversation scams

![Bar chart of conversation scam coverage out of 18: Tier 0 scores 0, Tier 1 scores 5, Tier 1 plus the free scenario packs scores 12](../assets/chart-conversation-coverage.svg)

Paid tiers do not move this chart. The free [scenario packs](scenarios.md) do.

## Cost per protected user per year

![Bar chart of list cost per protected user per year in US dollars: Tier 0 is 0, Tier 1 is up to 60, Tier 2 is 132, Tier 3 is 264, Tier 4 is 720](../assets/chart-cost-by-tier.svg)

Bars for Tiers 2 to 4 show license cost only, for the Microsoft worked example. Tier 1 uses the top of its range ($60). The Tier 1 items (up to $60) carry into every higher tier and are not included in the bars for Tiers 2 to 4. See [costs.md](costs.md) for the breakdown.

## What each step up buys

| Step | Device rows raised | Added cost per user per year | What changes |
| --- | --- | --- | --- |
| Tier 0 to Tier 1 | 6 of 10 (+7 points) | $0 to $60 | Links, pop-ups, passwords, and backups get a real control |
| Tier 1 plus free packs | Conversation scams +7 points | $0 | Bank, carrier, and family safeguards |
| Tier 1 to Tier 2 | 5 of 10 (+6 points) | about $132 | Apps and settings are enforced, and the helper is alerted |
| Tier 2 to Tier 3 | 5 of 10 (+5 points) | about $132 more | Business accounts and email get layered protection |
| Tier 3 to Tier 4 | 3 of 10 (+3 points) | about $456 more | People watch the alerts |

The first step and the free packs raise the most rows for the least money. Each later step costs more for less, and makes sense only when the threats it covers are real for you.

## Controls by cost and impact

![Chart of controls by cost and impact. Low cost and high impact, so do these first: Approved apps only, Device health check, Credit freeze and bank alerts, Unplugged backup drive, Password manager, Passkeys on main accounts, Trusted-helper rule, Automatic updates, Family passcode, Standard user on PC, Filtering DNS, Router update and guest network, Monthly training.](../assets/chart-do-these-first.svg)

Positions are judgment calls for a household or a business with a handful of users, not measurements.

## Where to invest next

Find the protected user's current tier, then look at the lowest scores left in that column. Those are the next controls to add.

| If you are at | Threats still weak | Next best control |
| --- | --- | --- |
| Tier 0 | Pop-ups, remote-access takeover, phishing | Trusted-helper rule, filtering DNS, password manager |
| Tier 0 or 1 | Ransomware and data loss, unsafe networks, account takeover | A [backup](backups.md) drive you unplug, a [hardened router](home-network.md), and [passkeys](passkeys.md) on email and bank |
| Any tier | Impersonation calls, payment pressure, identity theft, phone number takeover, fake shops and jobs | The free [scenario packs](scenarios.md). The packs in the matrix raise the conversation-scam score from 5 to 12 out of 18 |
| Tier 1 | Malicious apps, remote-access takeover | Managed devices with approved apps only (Tier 2) |
| Tier 2 | Business email compromise | For a business: the free payment call-back rule first, then Tier 3 email protection. For a family: training is enough |
| Tier 3 | Remote-access takeover, unsafe networks, invoice fraud at scale | An MDR service, secure web gateway, phishing simulation |

Back to the [README](../README.md).
