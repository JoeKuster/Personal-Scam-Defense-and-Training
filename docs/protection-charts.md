# Protection charts

All charts use the scores from the [protection matrix](protection-matrix.md) and list prices from [costs.md](costs.md). Scores are a planning aid, not a lab measurement.

## Coverage by tier

```mermaid
xychart-beta
    title "Protection coverage score by tier (out of 30)"
    x-axis ["Tier 0", "Tier 1", "Tier 2", "Tier 3", "Tier 4"]
    y-axis "Coverage score" 0 --> 30
    bar [7, 15, 23, 28, 30]
```

## Cost per protected user per year

```mermaid
xychart-beta
    title "List cost per protected user per year (USD, paid upfront)"
    x-axis ["Tier 0", "Tier 1", "Tier 2", "Tier 3", "Tier 4"]
    y-axis "USD per year" 0 --> 800
    bar [0, 60, 132, 264, 720]
```

Tier 1 uses the top of its range ($60). Tier 2 adds Tier 1's filtering DNS and password manager on top of the $132 shown. See [costs.md](costs.md) for the breakdown.

## What each step up buys

| Step | Added coverage | Added cost per user per year | Coverage points per $100 |
| --- | --- | --- | --- |
| Tier 0 to Tier 1 | +8 | $0 to $60 | 13 or more |
| Tier 1 to Tier 2 | +8 | about $132 | about 6 |
| Tier 2 to Tier 3 | +5 | about $132 more | about 4 |
| Tier 3 to Tier 4 | +2 | about $456 more | under 1 |

The first step up is by far the cheapest protection you can buy. Each later step costs more per point and makes sense only when the threats it covers are real for you.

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
    Managed SOC: [0.84, 0.88]
    Conditional Access: [0.66, 0.80]
    Trusted helper rule: [0.14, 0.74]
    Defender on devices: [0.46, 0.70]
    EDR: [0.70, 0.68]
    Automatic updates: [0.28, 0.67]
    Standard user on PC: [0.10, 0.62]
    Filtering DNS: [0.44, 0.60]
    Monthly training: [0.24, 0.55]
    Phishing simulation: [0.80, 0.42]
    Secure web gateway: [0.84, 0.32]
```

Positions are judgment calls for a household or a business with a handful of users, not measurements.

## Where to invest next

Find the protected user's current tier, then look for the threats still scoring 0 or 1. Those are the next controls to add.

| If you are at | Threats still weak | Next best control |
| --- | --- | --- |
| Tier 0 | Pop-ups, remote-access takeover, phishing | Trusted-helper rule, filtering DNS, password manager |
| Tier 1 | Malicious apps, remote-access takeover, lost device | Managed devices with approved apps only (Tier 2) |
| Tier 2 | Business email compromise | For a business: Tier 3 email protection and a payment call-back rule. For a family: training is enough |
| Tier 3 | Unsafe networks, invoice fraud at scale | Secure web gateway, phishing simulation, MDR |
| Any tier | Impersonation calls, payment pressure, identity theft, phone number takeover | The free [scenario packs](scenarios.md). They raise the conversation-scam score from 6 to 14 out of 18 at no cost |
