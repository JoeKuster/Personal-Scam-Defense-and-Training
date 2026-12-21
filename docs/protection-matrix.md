# Protection matrix

![Ten device threats scored against five tiers, and how to build your own.](../assets/headers/docs-protection-matrix.svg)

Checked December 2026.

New here? You do not need this page yet. Go to [Start here](start-here.md). This page is for the helper who is planning what to add next.

The protection matrix is the core of this method. It is a table with **threats down the side** and **protection levels across the top**. Each cell holds a score from 0 to 3 for how well that level covers that threat. Every tier includes the controls of the tiers below it.

You use it to answer three questions:

1. Where am I weak right now? (Look for 0s and 1s in your column.)
2. What is the cheapest thing that raises that score? (Look at the controls table.)
3. Is the next tier worth paying for? (Only if it raises a score on a threat that is real for you.)

New to the terms? See the [glossary](glossary.md).

| Score | Meaning |
| --- | --- |
| 0 | No real protection |
| 1 | Basic: relies on built-in defaults or on the protected user noticing |
| 2 | Good: a technical control blocks most cases |
| 3 | Strong: layered technical controls, enforced by policy, with someone alerted |

## Scores

| # | Threat | Tier 0 | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Phishing links | 1 | 2 | 2 | 3 | 3 |
| 2 | Malicious and adware apps | 1 | 1 | 3 | 3 | 3 |
| 3 | Fake virus pop-ups | 0 | 2 | 2 | 3 | 3 |
| 4 | Remote-access takeover | 0 | 1 | 2 | 2 | 3 |
| 5 | Account takeover | 1 | 2 | 2 | 3 | 3 |
| 6 | Unpatched operating system | 2 | 2 | 3 | 3 | 3 |
| 7 | Lost or stolen device | 2 | 2 | 3 | 3 | 3 |
| 8 | Data loss and ransomware | 1 | 2 | 2 | 3 | 3 |
| 9 | Business email compromise and invoice fraud | 0 | 1 | 1 | 2 | 3 |
| 10 | Unsafe networks | 1 | 1 | 2 | 2 | 3 |
| | **Total (out of 30)** | **9** | **16** | **22** | **27** | **30** |

## The controls behind each score

Product names in this table come from the Microsoft worked example. Other platforms use other names. See [alternatives](alternatives.md#translating-the-worked-example).

| # | Threat | Tier 0 | Tier 1 adds | Tier 2 adds | Tier 3 adds | Tier 4 adds |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Phishing links | Browser safe browsing | Filtering DNS, password manager fills only real sites, training | Defender web protection on phones, DNS locked by policy | Safe Links in email, Conditional Access limits what a stolen sign-in can reach | Phishing simulation, secure web gateway |
| 2 | Malicious and adware apps | Official store, Play Protect or Gatekeeper | Training, one browser, the never-paste-a-command rule | Approved apps only, sideloading blocked, Defender malware scanning | EDR on computers | Advanced hunting |
| 3 | Fake virus pop-ups | None | Filtering DNS and ad blocking, website notifications blocked, the trusted-helper rule, printed guide | SmartScreen with no override, standard user | EDR flags follow-on installs | MDR team responds |
| 4 | Remote-access takeover | None | Trusted-helper rule, standard user | Phones: remote tools not on the allow-list cannot be installed. Computers: known scammer tools blocked, Quick Assist removed. Screen sharing inside approved chat apps is still possible | EDR can alert on remote tools if someone watches the alerts | MDR team watches and responds |
| 5 | Account takeover | Account recovery set | Password manager, MFA on key accounts, [passkeys](passkeys.md) where offered, backup codes printed | Same as Tier 1 | Conditional Access, phishing-resistant MFA for admins | Identity risk policies, privileged identity management |
| 6 | Unpatched operating system | Device health check, automatic updates | Same | Compliance policy with minimum OS, update rings, alerts | Access blocked when non-compliant | Vulnerability management |
| 7 | Lost or stolen device | Screen lock, built-in encryption, find my device with remote lock and erase, built-in theft protection | Same | The helper can lock, reset the passcode, and wipe without the user's account. Encryption enforced | Conditional Access cuts access | Same |
| 8 | Data loss and ransomware | Cloud backup | 3-2-1 [backups](backups.md) with one copy unplugged, a tested restore, standard user | Defender ransomware protections on Windows | EDR, OneDrive versioning | MDR, advanced hunting |
| 9 | Business email compromise and invoice fraud | None | Training. The free payment call-back rule from the [small business payments pack](scenarios.md#small-business-payments-pack) raises this to 2 | Same | Impersonation protection, DMARC, passkeys for people who approve payments | Simulation training for finance staff, automated email investigation |
| 10 | Unsafe networks | Encrypted websites by default, built-in warnings | Encrypted filtering DNS, an updated and [hardened router](home-network.md), smart devices on the guest network | Defender network protection (rogue Wi-Fi and certificates) | Same | Secure web gateway for all traffic |

## How to read it

- The biggest jump for a family is Tier 0 to Tier 1: it raises the most rows for little or no cash.
- Tier 2 is where malicious apps go from "hope they notice" to "blocked by policy." It makes remote-access takeover much harder, but it cannot stop someone sharing their screen in an ordinary chat app, so the trusted-helper rule still matters.
- Tiers 3 and 4 mostly add business email protection, access control that depends on device health, and people who watch alerts.
- Scores for Tiers 3 and 4 assume business accounts inside the tenant. A personal email or bank account stays at its Tier 2 score.
- Fake "prove you are human" pages that have you paste a command belong to row 2. You run the attacker's program yourself, so antivirus and a standard account often do not stop it. The rule in the [fake CAPTCHA pack](scenarios.md#fake-captcha-and-paste-this-command-pages) is the main defense below Tier 2.
- No tier reaches "safe." A 3 means strong, not solved. Attackers change tactics, so re-score a few times a year.
- The totals add ten rows as if they were equally important. They are not. Use the totals to compare tiers, and use your own weights to decide.
- Row 8 assumes a real backup. A cloud sync folder alone scores 1. See [backups](backups.md).
- Rows 2, 6, and 7 at Tier 0 and Tier 1 are settings done by hand. Tier 2 is where a tool enforces them. See [hardening devices](device-hardening.md).

Charts built from these scores: [protection charts](protection-charts.md).

## Part 2: scams that happen in conversation

The ten threats above reach a person through a device, so technology can block them. Many of the costliest scams never touch a technical control. They happen in a phone call or a long chat, and the victim sends the money willingly. Higher tiers barely help here. The free [scenario packs](scenarios.md) do.

For these rows, a 2 means an agreed rule plus a safeguard at the bank or carrier that still works when the person has been convinced. A 3 means the safeguard stops most attempts. No score means safe.

| # | Threat | Tier 0 | Tier 1 | Tier 1 plus packs | Packs that help |
| --- | --- | --- | --- | --- | --- |
| A | Impersonation calls (bank, government, "grandchild in trouble," cloned voices and deepfake video) | 0 | 1 | 2 | [Family verification](scenarios.md#family-verification-pack), [Money and identity](scenarios.md#money-and-identity-pack) |
| B | Romance and investment scams | 0 | 1 | 1 | [Relationship and investment](scenarios.md#relationship-and-investment-pack), [Money and identity](scenarios.md#money-and-identity-pack) |
| C | Payment pressure (gift cards, wires, crypto, payment apps) | 0 | 1 | 2 | [Money and identity](scenarios.md#money-and-identity-pack) |
| D | Identity theft and new accounts in your name | 0 | 0 | 2 | [Money and identity](scenarios.md#money-and-identity-pack) |
| E | Phone number takeover (SIM swap, port-out) | 0 | 1 | 3 | [Phone number](scenarios.md#phone-number-pack) |
| F | Fake shops, jobs, rentals, and marketplace deals | 0 | 1 | 2 | [Buying, selling, and jobs](scenarios.md#buying-selling-and-jobs-pack) |
| | **Total (out of 18)** | **0** | **5** | **12** | |

Notes on these scores:

- **Row B stays at 1.** A person who has been convinced over weeks will raise their own limits. It reaches 2 only if a second person receives the account alerts, or the bank requires a second approver for large transfers.
- **Row D is 2, not 3.** A credit freeze blocks most new credit. It does not stop misuse of accounts you already have. [FTC](https://consumer.ftc.gov/articles/what-know-about-credit-freezes-fraud-alerts).
- **Row E is 3 only when email and bank no longer use text-message codes.** With the carrier lock alone, score 2.

The packs in this table cost nothing. For most households they are the best use of the next hour after Tier 1.

## Build your own matrix

The scores above describe a typical household. Yours will differ. Building your own takes about 30 minutes and gives you a plan you can defend.

1. **List the people and their devices.** One row per device in [templates/device-inventory.csv](../templates/device-inventory.csv).
2. **Pick the threats that apply.** Start from the 16 rows on this page. Strike the ones that do not apply (a retiree has no business email). Add any of your own.
3. **Weigh each threat: low, medium, or high.** Ask two things. How likely is it for this person? How bad would it be? A threat that has already happened once is high.
4. **Score today honestly, 0 to 3,** using the scale at the top of this page. For the conversation rows A to F, use the part 2 meanings of 2 and 3. Score what is switched on and working, not what is planned. If the person could turn the control off, it cannot score above 2. If two people score a row differently, use the lower number.
5. **Find the gaps.** A high-weight threat with a score of 0 or 1 is a gap. So is a medium-weight threat with a score of 0. Rank the gaps.
6. **Choose the cheapest control that raises each gap by one point.** Use the controls table, the [scenario packs](scenarios.md), and [free tools](free-tools.md). Prefer controls that also help other rows.
7. **Write down the owner and the date** for each control. Then do them.
8. **Re-score every three months,** and after any scam attempt that got further than it should have.

Use [templates/protection-matrix-worksheet.csv](../templates/protection-matrix-worksheet.csv), or ask an AI assistant to interview you with the [Build my protection matrix prompt](../prompts/helper-prompts.md#build-my-protection-matrix).

### A filled-in example

A retired parent with an Android phone and a Windows laptop, at Tier 1, who was recently called by a fake "bank fraud department":

| Threat | Weight | Score today | Gap? | Next control | Cost |
| --- | --- | --- | --- | --- | --- |
| A. Impersonation calls | High | 1 | Yes | Family passcode, call-back rule, call screening | Free |
| C. Payment pressure | High | 1 | Yes | Transaction alerts, lower transfer limits | Free |
| 4. Remote-access takeover | High | 1 | Yes | Tier 2 approved apps only | About $132 per year |
| D. Identity theft and new accounts | Medium | 0 | Yes | Credit freeze at three bureaus | Free |
| 1. Phishing links | Medium | 2 | No | Keep training | Free |
| 9. Business email compromise | Not applicable | | | | |

Reading it: three free controls close three of the four gaps this week. Tier 2 is worth its cost only for the remote-access row, so it can wait a month to see whether the free controls are enough.

## Keeping the matrix honest

- **Score outcomes, not purchases.** A license nobody configured scores 0.
- **Test it.** The [dry run](../playbooks/dry-run.md) and the exit checks in each tier exist to prove a control works.
- **A score of 3 needs three things:** more than one layer, enforcement the person cannot switch off, and someone who is told when it triggers.
- **These numbers are judgment, not measurement.** They are for comparing options, not for promising safety.

Back to the [README](../README.md).
