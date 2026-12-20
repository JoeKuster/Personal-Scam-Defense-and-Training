# Protection matrix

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
| 3 | Fake virus pop-ups (tech support scams) | 0 | 2 | 2 | 3 | 3 |
| 4 | Remote-access takeover | 0 | 1 | 3 | 3 | 3 |
| 5 | Account takeover | 1 | 2 | 2 | 3 | 3 |
| 6 | Unpatched operating system | 2 | 2 | 3 | 3 | 3 |
| 7 | Lost or stolen device | 1 | 1 | 3 | 3 | 3 |
| 8 | Data loss and ransomware | 1 | 2 | 2 | 3 | 3 |
| 9 | Business email compromise and invoice fraud | 0 | 1 | 1 | 2 | 3 |
| 10 | Unsafe networks | 0 | 1 | 2 | 2 | 3 |
| | **Total (out of 30)** | **7** | **15** | **23** | **28** | **30** |

## The controls behind each score

| # | Threat | Tier 0 | Tier 1 adds | Tier 2 adds | Tier 3 adds | Tier 4 adds |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Phishing links | Browser safe browsing | Filtering DNS, password manager fills only real sites, training | Defender web protection on phones, DNS locked by policy | Safe Links in email, Conditional Access limits what a stolen sign-in can reach | Phishing simulation, secure web gateway |
| 2 | Malicious and adware apps | Official store, Play Protect or Gatekeeper | Training, one browser | Approved apps only, sideloading blocked, Defender malware scanning | EDR on computers | Advanced hunting |
| 3 | Fake virus pop-ups | None | Filtering DNS and ad blocking, the trusted-helper rule, printed guide | SmartScreen with no override, standard user | EDR flags follow-on installs | MDR team responds |
| 4 | Remote-access takeover | None | Trusted-helper rule, standard user | Remote tools not on the allow-list cannot be installed, approved remote tool only | Conditional Access blocks the attacker's own devices | MDR team responds |
| 5 | Account takeover | Account recovery set | Password manager, MFA on key accounts | Background tenant account with MFA | Conditional Access, phishing-resistant MFA for admins | Identity risk policies, privileged identity management |
| 6 | Unpatched operating system | Device health check, automatic updates | Same | Compliance policy with minimum OS, update rings, alerts | Access blocked when non-compliant | Vulnerability management |
| 7 | Lost or stolen device | Screen lock, find my device | Same | Remote lock, passcode reset, wipe, encryption required | Conditional Access cuts access | Same |
| 8 | Data loss and ransomware | Cloud backup | Verified backups, standard user | Defender ransomware protections on Windows | EDR, OneDrive versioning | MDR, advanced hunting |
| 9 | Business email compromise | None | Training | Same | Impersonation protection, DMARC, payment call-back rule | Simulation training for finance staff, automated email investigation |
| 10 | Unsafe networks | None | Encrypted filtering DNS | Defender network protection (rogue Wi-Fi and certificates) | Same | Secure web gateway for all traffic |

## How to read it

- The biggest jump for a family is Tier 0 to Tier 1: it doubles coverage for little or no cash.
- Tier 2 is where malicious apps and remote-access takeover go from "hope they notice" to "blocked by policy."
- Tiers 3 and 4 mostly add business email protection, access control that depends on device health, and people who watch alerts.

Charts built from these scores: [protection charts](protection-charts.md).

## Part 2: scams that happen in conversation

The ten threats above reach a person through a device, so technology can block them. Many of the costliest scams never touch a technical control. They happen in a phone call or a long chat, and the victim sends the money willingly. Higher tiers barely help here. The free [scenario packs](scenarios.md) do.

For these rows, a 2 means an agreed rule plus a safeguard at the bank or carrier that still works when the person has been convinced. A 3 means the safeguard blocks the fraud outright.

| # | Threat | Tier 0 | Tier 1 | Tier 1 plus packs | Pack that raises the score |
| --- | --- | --- | --- | --- | --- |
| A | Impersonation calls (bank, government, "grandchild in trouble," cloned voices) | 0 | 1 | 2 | [Family verification](scenarios.md#family-verification-pack) |
| B | Romance and investment scams | 0 | 1 | 2 | [Relationship and investment](scenarios.md#relationship-and-investment-pack), [Money and identity](scenarios.md#money-and-identity-pack) |
| C | Payment pressure (gift cards, wires, crypto, payment apps) | 0 | 1 | 2 | [Money and identity](scenarios.md#money-and-identity-pack) |
| D | Identity theft and accounts opened in your name | 0 | 0 | 3 | [Money and identity](scenarios.md#money-and-identity-pack) |
| E | Phone number takeover (SIM swap, port-out) | 0 | 1 | 3 | [Phone number](scenarios.md#phone-number-pack) |
| F | Fake shops, jobs, rentals, and marketplace deals | 0 | 2 | 2 | [Money and identity](scenarios.md#money-and-identity-pack) |
| | **Total (out of 18)** | **0** | **6** | **14** | |

The packs cost nothing. For most households they are the best use of the next hour after Tier 1.

## Build your own matrix

The scores above describe a typical household. Yours will differ. Building your own takes about 30 minutes and gives you a plan you can defend.

1. **List the people and their devices.** One row per device in [templates/device-inventory.csv](../templates/device-inventory.csv).
2. **Pick the threats that apply.** Start from the 16 rows on this page. Strike the ones that do not apply (a retiree has no business email). Add any of your own.
3. **Weigh each threat: low, medium, or high.** Ask two things. How likely is it for this person? How bad would it be? A threat that has already happened once is high.
4. **Score today honestly, 0 to 3,** using the scale at the top of this page. Score what is switched on and working, not what is planned. If the person could turn the control off, it cannot score above 2.
5. **Find the gaps.** A high-weight threat with a score of 0 or 1 is a gap. Rank the gaps.
6. **Choose the cheapest control that raises each gap by one point.** Use the controls table, the [scenario packs](scenarios.md), and [free tools](free-tools.md). Prefer controls that also help other rows.
7. **Write down the owner and the date** for each control. Then do them.
8. **Re-score every three months,** and after any scam attempt that got further than it should have.

Use [templates/protection-matrix-worksheet.csv](../templates/protection-matrix-worksheet.csv), or ask an AI assistant to interview you with the [matrix builder prompt](../prompts/helper-prompts.md#build-my-protection-matrix).

### A filled-in example

A retired parent with an Android phone and a Windows laptop, at Tier 1, who was recently called by a fake "bank fraud department":

| Threat | Weight | Score today | Gap? | Next control | Cost |
| --- | --- | --- | --- | --- | --- |
| A. Impersonation calls | High | 1 | Yes | Family code word, call-back rule, call screening | Free |
| C. Payment pressure | High | 1 | Yes | Transaction alerts, lower transfer limits | Free |
| 4. Remote-access takeover | High | 1 | Yes | Tier 2 approved apps only | About $132 per year |
| D. Identity theft | Medium | 0 | Yes | Credit freeze at three bureaus | Free |
| 1. Phishing links | Medium | 2 | No | Keep training | Free |
| 9. Business email compromise | Not applicable | | | | |

Reading it: three free controls close three of the four gaps this week. Tier 2 is worth its cost only for the remote-access row, so it can wait a month to see whether the free controls are enough.

## Keeping the matrix honest

- **Score outcomes, not purchases.** A license nobody configured scores 0.
- **Test it.** The [dry run](../playbooks/dry-run.md) and the exit checks in each tier exist to prove a control works.
- **A score of 3 needs three things:** more than one layer, enforcement the person cannot switch off, and someone who is told when it triggers.
- **These numbers are judgment, not measurement.** They are for comparing options, not for promising safety.
