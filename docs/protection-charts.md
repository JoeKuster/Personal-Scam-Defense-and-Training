# Protection charts

![](../assets/headers/docs-protection-charts.svg)

All charts use the scores from the [protection matrix](protection-matrix.md) and list prices from [costs.md](costs.md). Scores are judgment calls for planning, not lab measurements. The rows are not equally important, and your own weights matter more than any total.

Product names on this page come from the Microsoft worked example. Other platforms use other names. See [alternatives](alternatives.md#translating-the-worked-example).

## Coverage by tier (device threats)

```mermaid
xychart-beta
    title "Device threat coverage score by tier (out of 30)"
    x-axis ["Tier 0", "Tier 1", "Tier 2", "Tier 3", "Tier 4"]
    y-axis "Coverage score" 0 --> 30
    bar [9, 16, 22, 27, 30]
```

This chart covers the ten device threats only. It leaves out the scams that cost people the most money, which happen in conversation and are covered by free steps. See [part 2 of the matrix](protection-matrix.md#part-2-scams-that-happen-in-conversation).

## Coverage of conversation scams

```mermaid
xychart-beta
    title "Conversation scam coverage score (out of 18)"
    x-axis ["Tier 0", "Tier 1", "Tier 1 plus free packs"]
    y-axis "Coverage score" 0 --> 18
    bar [0, 5, 12]
```

Paid tiers do not move this chart. The free [scenario packs](scenarios.md) do.

## Cost per protected user per year

```mermaid
xychart-beta
    title "List cost per protected user per year (USD, paid upfront)"
    x-axis ["Tier 0", "Tier 1", "Tier 2", "Tier 3", "Tier 4"]
    y-axis "USD per year" 0 --> 800
    bar [0, 60, 132, 264, 720]
```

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

```mermaid
quadrantChart
    title Controls by cost and impact for a family or small team
    x-axis Low cost --> High cost
    y-axis Lower impact --> Higher impact
    quadrant-1 Invest when the risk is real
    quadrant-2 Do these first
    quadrant-3 Nice to have
    quadrant-4 Usually not worth it yet
    Device health check: [0.12, 0.90]
    Approved apps only: [0.46, 0.92]
    Password manager: [0.30, 0.80]
    MDR service: [0.84, 0.88]
    Sign-in tied to device health: [0.66, 0.80]
    Trusted-helper rule: [0.14, 0.74]
    Credit freeze and bank alerts: [0.06, 0.84]
    Unplugged backup drive: [0.20, 0.82]
    Passkeys on main accounts: [0.08, 0.78]
    Router update and guest network: [0.09, 0.52]
    Family code word: [0.05, 0.66]
    Managed endpoint protection: [0.50, 0.70]
    EDR: [0.70, 0.68]
    Automatic updates: [0.22, 0.70]
    Standard user on PC: [0.10, 0.60]
    Filtering DNS: [0.18, 0.56]
    Monthly training: [0.26, 0.50]
    Phishing simulation: [0.80, 0.42]
    Secure web gateway: [0.84, 0.32]
```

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
