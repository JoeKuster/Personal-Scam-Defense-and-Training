# Methodology

This method protects non-technical people with layers that are cheap first and stronger later. It assumes one **trusted helper** (a family member, friend, or IT provider) looks after one or more **protected users**.

## Principles

1. **Fix the device before the defenses.** An end-of-life phone or computer stays exploitable no matter what runs on top of it. The [device health check](../playbooks/device-health-check.md) comes first.
2. **Block at the door.** Most harm arrives as a link, an app, or a phone call. Stop bad links with filtering DNS and web protection, stop bad apps with an allow-list, and stop bad calls with one simple rule.
3. **Make the safe path the easy path.** One browser, one password manager, one person to call. Protected users should never have to make a technical decision.
4. **The helper does the technical work.** Sign-ins, approvals, updates, and recovery are handled by the helper. The protected user keeps using their device the way they always have.
5. **Train in small doses.** One short item a month beats one long course a year. Celebrate reports, never shame clicks.
6. **Spend only where the matrix says it helps.** Each tier is justified by threats it covers in the [protection matrix](protection-matrix.md).

## The threats that actually hit families and small teams

| # | Threat | What it looks like |
| --- | --- | --- |
| 1 | Phishing links | A text about a package, toll, bank alert or prize, with a link to a fake sign-in or payment page |
| 2 | Malicious and adware apps | "Cleaner", "booster", flashlight, wallpaper or free VPN apps full of ads, or apps installed from outside the official store |
| 3 | Fake virus pop-ups | A browser page that says the device is infected and shows a phone number to call |
| 4 | Remote-access takeover | A "support agent" asks the user to install a remote tool, then takes over the device or bank account |
| 5 | Account takeover | Reused or weak passwords, or codes read out to a scammer |
| 6 | Unpatched operating system | An old phone or computer that no longer gets security updates |
| 7 | Lost or stolen device | A phone left in a taxi with no lock and no way to wipe it |
| 8 | Data loss and ransomware | Photos and documents gone with no backup |
| 9 | Business email compromise | A fake invoice or "change our bank details" email (mostly small businesses) |
| 10 | Unsafe networks | Rogue Wi-Fi, fake certificates, captive portals that phish |

These ten reach a person through a device, so technology can block them. Six more happen mostly in conversation (impersonation calls, romance and investment scams, payment pressure, identity theft, phone number takeover, and fake shops or jobs). They are scored separately in [part 2 of the protection matrix](protection-matrix.md#part-2-scams-that-happen-in-conversation) and handled by the free [scenario packs](scenarios.md).

## Two kinds of upgrade

- **Up a tier:** more technical control, more cost, more helper time. Do this when a device threat stays weak.
- **Sideways into a scenario pack:** free habits and safeguards at the bank, the carrier, and inside the family. Do this for a specific worry, at any tier.

Most households should go sideways before they go up.

## Choosing a tier

```mermaid
flowchart TD
    A["Start: one protected user"] --> B{"Is every device still<br/>getting security updates?"}
    B -- No --> C["Replace or retire the device<br/>(see device health check)"]
    C --> D
    B -- Yes --> D["Apply Tier 0 and Tier 1"]
    D --> E{"Still getting adware, scam apps<br/>or remote-access calls?"}
    E -- No --> F["Stay at Tier 1<br/>Keep monthly training"]
    E -- Yes --> G["Move to Tier 2<br/>Managed devices, approved apps only"]
    G --> H{"Is this a business with staff,<br/>customer data or invoices?"}
    H -- No --> I["Stay at Tier 2"]
    H -- Yes --> J["Move to Tier 3"]
    J --> K{"Regulated data, many staff,<br/>or a security team?"}
    K -- No --> L["Stay at Tier 3"]
    K -- Yes --> M["Move to Tier 4"]
```

## Roles

| Role | Does | Does not |
| --- | --- | --- |
| Trusted helper | Owns accounts and policies, approves apps, runs remote assist, reviews alerts, delivers training | Connect without being asked, read personal content |
| Protected user | Uses devices normally, asks before installing, reports anything odd, completes one training item a month | Make technical decisions, share codes, install remote tools |

## What this method does not cover

- Physical safety, stalking, or abusive situations. If a device may be monitored by someone harmful, contact a local support organization before changing anything.
- Legal advice about managing another adult's device. Get clear consent and keep it simple.
- Full incident response for an active compromise. If money has moved, call the bank first, then follow [If you were scammed](if-you-were-scammed.md).

## Not tied to one vendor

The playbooks use Microsoft products as a [worked example](microsoft-tenant-example.md). The method is the tiers, the matrix, and the roles. Any platform that can do the same jobs fits. See [alternatives](alternatives.md).
