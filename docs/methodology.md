# Methodology

![The principles, the threat model, and how to choose a tier.](../assets/headers/docs-methodology.svg)

Checked December 2026.

This method protects non-technical people with layers that are cheap first and stronger later. It assumes one **trusted helper** (a family member, friend, or IT provider) looks after one or more **protected users**.
![Five tiers of protection, from a free foundation to an enterprise program. Most households need only the first two](../assets/diagram-tiers.svg)


## Principles

1. **Fix the device before the defenses.** An end-of-life phone or computer stops getting security fixes, so known flaws stay open no matter what runs on top of it. See [end-of-life devices](end-of-life.md). The [device health check](../playbooks/device-health-check.md) comes first.
2. **Block at the door.** Most harm arrives as a link, an app, or a phone call. Stop bad links with filtering DNS and web protection, stop bad apps with an allow-list, and stop bad calls with one simple rule.
3. **Make the safe path the easy path.** One browser, one password manager, one person to call. Protected users should never have to make a technical decision.
4. **The helper does the technical work.** Sign-ins, approvals, updates, and recovery are handled by the helper. The protected user keeps using their device the way they always have.
5. **Train in small doses.** One short item a month beats one long course a year. Celebrate reports, never shame clicks.
6. **Spend only where the matrix says it helps.** Each tier is justified by threats it covers in the [protection matrix](protection-matrix.md).
7. **There is no one thing.** No single product, setting, or habit makes anyone safe, and attackers change tactics constantly. Layers do the work: when one fails, the next one catches it.

## Why you are a target

**"I have nothing worth stealing" is the most expensive belief in security.** Attacks are automated. Nobody chose you. A program sent the same message to millions of people, and AI now writes fluent, personal messages: in one study, AI-automated phishing was as effective as human experts and far cheaper at scale. [Heiding and others](https://arxiv.org/abs/2412.00586), [FBI](https://www.ic3.gov/PSA/2024/PSA241203). You are never "not worth their time," because it costs them no time.

There is almost always something of value:

- **Your money,** in any amount.
- **Your identity,** for opening accounts and filing false claims.
- **Your email and social accounts,** which are trusted by everyone who knows you. A stolen account is used to scam your contacts in your name.
- **Your device,** where a criminal can live rent free: sending spam, hiding their traffic, or attacking others.
- **Your saved passwords and sign-in sessions,** which information-stealing malware collects in bulk. [CISA](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-141b).
- **Your access to someone else:** your employer, a relative with savings, a business you buy from.

The good news, in this guide's view, is that automated attacks move on quickly from anyone who is a little harder than average. The next section explains how little that takes.

## The locksmith's advice

A locksmith will tell you that you do not need the best lock in the world. You need a better lock than your neighbors, because a thief working down the street takes the easy doors first.

That still holds, and the free steps in [Tier 0](tier-0-foundation.md) and [Tier 1](tier-1-family-basics.md) are that better lock. They defeat the automated, try-every-door attacks that make up most of what reaches you.

Two things have changed since the locksmith's day:

- **AI lets attackers try every door on every street at once.** So everyone gets tried, including you. The good lock still works: the automated attack moves on when the door does not open.
- **Many scams do not pick the lock at all.** They ring the bell and talk their way in. Habits, a family passcode, and safeguards at the bank cover that. See the [scenario packs](scenarios.md).

So: no single fix, no perfect safety, and no reason for despair. A handful of layers puts you well ahead, and reviewing them a few times a year keeps you there.

## The threats that actually hit families and small teams

| # | Threat | What it looks like |
| --- | --- | --- |
| 1 | Phishing links | A text about a package, toll, bank alert or prize, with a link to a fake sign-in or payment page |
| 2 | Malicious and adware apps | "Cleaner", "booster", flashlight, wallpaper or free VPN apps full of ads, apps installed from outside the official store, or a fake "verify you are human" page that tells you to paste a command |
| 3 | Fake virus pop-ups | A browser page that says the device is infected, an email about a charge you did not make, or a search result, each showing a phone number to call |
| 4 | Remote-access takeover | A "support agent" asks the user to install a remote tool, then takes over the device or bank account |
| 5 | Account takeover | Reused or weak passwords, or codes read out to a scammer |
| 6 | Unpatched operating system | An old phone or computer that no longer gets security updates |
| 7 | Lost or stolen device | A phone left in a taxi with no lock and no way to wipe it |
| 8 | Data loss and ransomware | Photos and documents gone with no backup |
| 9 | Business email compromise and invoice fraud | A fake invoice or "change our bank details" email (mostly small businesses) |
| 10 | Unsafe networks | Rogue Wi-Fi, fake certificates, captive portals that phish |

These ten reach a person through a device, so technology can block them. Six more happen mostly in conversation (impersonation calls, romance and investment scams, payment pressure, identity theft, phone number takeover, and fake shops or jobs). They are scored separately in [part 2 of the protection matrix](protection-matrix.md#part-2-scams-that-happen-in-conversation) and handled by the free [scenario packs](scenarios.md).

For what these threats look like this year, see [what attackers are doing now](current-tactics.md). For claims that are not true, see [myths and marketing tricks](myths.md).

## Two kinds of upgrade

- **Up a tier:** more technical control, more cost, more helper time. Do this when a device threat stays weak.
- **Sideways into a scenario pack:** free habits and safeguards at the bank, the carrier, and inside the family. Do this for a specific worry, at any tier.

Most households should go sideways before they go up.

## Choosing a tier

In words: first, make sure every device still gets security updates, and replace any that do not. Then apply Tiers 0 and 1. If adware, scam apps, or remote-access calls keep getting through, move to Tier 2. A business with staff, customer data, or invoices moves to Tier 3. Regulated data, many staff, or a security team means Tier 4.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#11111f','primaryTextColor':'#e8e8f5','primaryBorderColor':'#5ab3ff','lineColor':'#9664ff','secondaryColor':'#1a1a2e','tertiaryColor':'#050510','edgeLabelBackground':'#11111f','clusterBkg':'#050510','clusterBorder':'#9664ff','titleColor':'#5ab3ff','fontFamily':'Inter, Segoe UI, system-ui, sans-serif'}}}%%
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
| Protected user | Uses devices normally, asks before installing, reports anything odd, completes one training item a month | Have to make technical decisions alone, share codes, install remote tools |

## Checks on the helper

One person holding the keys to another adult's devices is a position of trust. The CFPB's guide for families lists warning signs of financial exploitation by caregivers and others close to an older adult, such as isolating them or sudden changes to accounts. [CFPB](https://files.consumerfinance.gov/f/documents/cfpb_preventing-elder-financial-abuse_friends-family-guide.pdf). Build in checks from the start:

- The helper never holds bank passwords or cards. Receiving alerts is enough.
- The helper keeps device and recovery details, not the person's own passwords or codes, unless the person asks them to.
- A second trusted person knows the arrangement and how to reach the helper. Their name and number are on the [printed sheet](../training/one-page-guide.md), not only in the helper's head.
- The helper never asks the protected user for money, gift cards, bank passwords, or codes, and never asks them to keep something from the family. If "the helper" does, the user calls the second person.
- The helper never sends someone else to help, and never asks the user to call a different number.
- The protected user can end the arrangement at any time. The helper then removes management within a week and hands back every account.
- Review the arrangement together once a year.
- At Tier 2, tell the person in advance that the phone will show a notice saying it is managed by an organization.

## The helper's own locks

The helper holds the keys for everyone they protect, which makes the helper the best target. A scammer who takes over the helper's account can reach every protected user.

- Use a separate admin account that reads no email.
- Protect it with a passkey or security key, not a text code. Keep a printed way back in.
- Never approve a sign-in you did not start.
- If you think your own account or phone was taken over, tell every protected user's second person by voice that nothing from you counts until you have met in person. Then remove remote access and reset your sign-ins.

## The two rules

Every page in this repository leans on two short rules for the protected user:

- **The contact-first rule:** nobody who contacts you first gets a code, a password, a payment, or access to your device.
- **The trusted-helper rule:** only your named helper sees or controls your screen, and only after you called them. Never install anything, share your screen, or read out numbers from an app unless you called your helper first, on the number you already had. A text, an email, or a call that comes to you is never enough, even if it shows your helper's name or sounds like them.

Connecting means anything that lets another person see your screen or move your pointer, even when nothing is installed: a website that asks for a code, a meeting link, a Share or Give control button, a browser add-on, or a tool already on the device.

If a problem appears and help arrives by itself a few minutes later, the "help" caused the problem. A flood of emails or sign-in prompts followed by a call offering to fix it is one scam, not two events.

Five habits back them up (the same ones appear in [start here](start-here.md#five-habits-to-agree-on-free)):

- **Fall back to what you already had.** The number on your card, the contact already saved, a paper bill. A "new number" or "new email" is confirmed on the old one first. See [when the call back does not settle it](scenarios.md#when-the-call-back-does-not-settle-it).
- **Use a family passcode** with family and with your helper. Share it in person, or on an ordinary phone call you started to a number you already had. Never in a text, email, chat, voicemail, or recorded call. The family passcode can only say no. It can never say yes. See the [family verification pack](scenarios.md#family-verification-pack).
- **Never do what a page tells you to do outside the page.** No pasting commands, opening files, or installing add-ons because a page, a caller, or a chat said to. See [fake CAPTCHA pages](scenarios.md#fake-captcha-and-paste-this-command-pages).
- **Never install an app that lets someone see or control your screen** unless your helper told you which app, on a call you started. See the [trusted-helper rule](#the-two-rules).
- **A voice or a face is not proof.** Both can be faked. See [deepfakes](deepfakes.md).

## What this method does not cover

- Someone who is in the room, or who already knows your family's rules. A family passcode and a call back do nothing there. What helps: low transfer limits, bank alerts that also go to the second person, a trusted contact at the bank, and a rule that no single family member, including the helper, moves the person's money alone.
- Physical safety, stalking, or abusive situations. If a device may be monitored by someone harmful, contact a local support organization before changing anything.
- Legal advice about managing another adult's device. Get clear consent and keep it simple.
- Full incident response for an active compromise. If money has moved, call the bank first, then follow [If you were scammed](if-you-were-scammed.md).

## Not tied to one vendor

The playbooks use Microsoft products as a [worked example](microsoft-tenant-example.md). The method is the tiers, the matrix, and the roles. Any platform that can do the same jobs fits. See [alternatives](alternatives.md).

Back to the [README](../README.md).
