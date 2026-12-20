# Protection matrix

Each cell scores how well a tier covers a threat, from 0 to 3. Every tier includes the controls of the tiers below it.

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
