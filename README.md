# Personal Scam Defense and Training

A low-cost, tiered method for protecting the people you look after (a parent, a relative, a friend, or a small team) from scams, phishing, adware, and remote-access fraud.

It starts with the basics that cost nothing, like making sure a phone is not end-of-life, and climbs step by step to the same controls small businesses and enterprises use.

> Status: version 1, December 2026. Prices and product details change. Every price here has an as-of date and a source in [docs/costs.md](docs/costs.md). Check current pricing before you buy.

## Who this is for

- **Trusted helpers:** the family member, friend, or part-time IT person who ends up fixing everyone's devices.
- **Protected users:** people who click links, install apps they don't need, or get pulled into "your computer has a virus" calls. No technical skill is expected from them.
- **Small businesses:** owners who want real protection without a full-time security team.

## The idea in one picture

```mermaid
flowchart LR
    T0["Tier 0<br/>Foundation<br/>$0"] --> T1["Tier 1<br/>Family basics<br/>about $0 to $60 per year"]
    T1 --> T2["Tier 2<br/>Managed family<br/>about $132 per user per year"]
    T2 --> T3["Tier 3<br/>Small business<br/>about $264 per user per year"]
    T3 --> T4["Tier 4<br/>Enterprise grade<br/>about $720 per user per year"]
```

Each tier keeps everything from the tiers below it. Most families get the biggest return from Tier 0 and Tier 1. Tier 2 is for people who keep getting hit even after the basics. Tiers 3 and 4 are for businesses.

| Tier | Name | Main idea | Typical cost per protected user |
| --- | --- | --- | --- |
| 0 | [Foundation](docs/tier-0-foundation.md) | Supported device, updates on, screen lock, backups, account recovery | $0 |
| 1 | [Family basics](docs/tier-1-family-basics.md) | Password manager, filtering DNS, one safe browser, the trusted-helper rule, short training | $0 to about $60 per year |
| 2 | [Managed family](docs/tier-2-managed-family.md) | Device management plus endpoint protection, approved apps only, remote assist | About $132 per year |
| 3 | [Small business](docs/tier-3-small-business.md) | Business suite with conditional access, EDR, email protection | About $264 per year |
| 4 | [Enterprise grade](docs/tier-4-enterprise.md) | Full XDR, phishing simulation, identity risk, secure web gateway, managed SOC | About $720 per year and up |

## How much protection each tier buys

```mermaid
xychart-beta
    title "Protection coverage score by tier (out of 30)"
    x-axis ["Tier 0", "Tier 1", "Tier 2", "Tier 3", "Tier 4"]
    y-axis "Coverage score" 0 --> 30
    bar [7, 15, 23, 28, 30]
```

The scores come from the [protection matrix](docs/protection-matrix.md): 10 common threats, each scored 0 (none) to 3 (strong) per tier. They are a planning aid, not a lab measurement.

## Start here

1. Read the [methodology](docs/methodology.md) and the [threat list](docs/methodology.md#the-threats-that-actually-hit-families-and-small-teams).
2. Run the [device health check](playbooks/device-health-check.md). If a device is end-of-life, fix that first. Nothing else matters as much.
3. Put Tier 0 and Tier 1 in place.
4. Start the [six-month training plan](training/curriculum.md) and print the [one-page guide](training/one-page-guide.md).
5. If the protected user still gets hit, move to [Tier 2](docs/tier-2-managed-family.md) and follow the [managed enrollment playbook](playbooks/managed-enrollment.md).

## Repository map

| Path | What is in it |
| --- | --- |
| [docs/methodology.md](docs/methodology.md) | Principles, threat model, how to choose a tier |
| [docs/tier-0-foundation.md](docs/tier-0-foundation.md) to [docs/tier-4-enterprise.md](docs/tier-4-enterprise.md) | What each tier adds, how to do it, what it costs |
| [docs/protection-matrix.md](docs/protection-matrix.md) | Threats against tiers, with scores and the controls behind them |
| [docs/protection-charts.md](docs/protection-charts.md) | Cost against impact, coverage by tier, where to invest next |
| [docs/interaction-diagrams.md](docs/interaction-diagrams.md) | How a blocked link, an app request, a remote-assist session and a scam report actually flow |
| [docs/costs.md](docs/costs.md) | Price table with sources and as-of dates |
| [playbooks/](playbooks/) | Step-by-step guides: device health check, managed enrollment, app allow-list, remote assist, dry run, ongoing operations |
| [training/](training/) | Free six-month curriculum and a printable one-page guide |
| [templates/](templates/) | CSV templates for device inventory and an app allow-list |

## Ground rules

- **Consent first.** Only manage devices with the owner's clear agreement. Explain what you can see (installed apps, compliance, lock and wipe) and what you cannot (messages, photos, browsing content).
- **Least privilege.** The protected user gets a standard account, approved apps only, and no admin rights they do not need.
- **One trusted helper.** The protected user learns one rule: only the named helper ever connects to their device, and only when the protected user asked for help first.
- **Prefer prevention over cleanup.** Stopping an app or a link at the door is cheaper than removing adware later.

## Disclaimer

This is general guidance, not legal, financial, or professional security advice. Product names belong to their owners. Nothing here is sponsored. Test every change on your own devices before you apply it to someone else's.

## License

Content is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE).

## Contributing

Corrections, price updates, and new playbooks are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).
