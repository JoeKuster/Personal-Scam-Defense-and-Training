# Beyond the password: attacks that get past two-step sign-in

![How attackers take over accounts without needing your password or your code, and what stops each one.](../assets/headers/docs-beyond-the-password.svg)

Two-step sign-in (MFA) stops most password attacks. So attackers have moved to tricks that never need your password or your code: they get you to approve something, or they steal the proof that you already signed in. This page names each trick, how to spot it, and what to do. The short version for everyone is at the top. The details for helpers and small businesses follow.

Not sure what a word means? See the [glossary](glossary.md).

Checked December 2026.

## The short version

1. **Never approve a sign-in you did not start,** whether it is a phone prompt, a code, or a "grant access" screen.
2. **Never type a code from a message or a meeting invite into a sign-in page.** A real colleague never needs you to do that.
3. **Passkeys stop fake sign-in pages.** They only work on the real site. See [passkeys](passkeys.md).
4. **If malware may have been on a device, changing your password is not enough.** You must also sign out of everything. See [runbook 3](disaster-recovery.md#runbook-3-information-stealing-malware), [cleaning up after malware](malware-recovery.md), and [recovering an account after phishing](account-compromise-recovery.md).
5. **Search ads and unexpected "call us" invoices are common traps.** Type the address you know, or call the number on your card or account.

## Tricks that skip the password

| Trick | How it works | What stops it |
| --- | --- | --- |
| **"Grant access" phishing** (consent phishing) | A link opens the real Microsoft or Google screen asking you to let an app read your mail or files. Approving gives the attacker's app access with no password. Microsoft notes that normal fixes "aren't effective against this type of attack": a password reset or MFA does not remove the app. [Microsoft](https://learn.microsoft.com/defender-office-365/detect-and-remediate-illicit-consent-grants) | Approve only apps you went looking for. Review connected apps: Microsoft at [myapps.microsoft.com](https://myapps.microsoft.com), Google under third-party connections. [Google](https://support.google.com/accounts/answer/13533235). Businesses: limit user consent to verified publishers. [Microsoft](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-user-consent) |
| **Device code phishing** | A fake meeting invite or chat asks you to enter a code at the real Microsoft sign-in page. The code was the attacker's, so their device gets signed in as you. A campaign using fake Teams invites has run since 2024. [Microsoft](https://www.microsoft.com/en-us/security/blog/2025/02/13/storm-2372-conducts-device-code-phishing-campaign/) | Never enter a code you did not request yourself on a TV, printer, or other device. Businesses: block the device code flow in Conditional Access. [Microsoft](https://learn.microsoft.com/entra/identity/conditional-access/policy-block-authentication-flows) |
| **Fake sign-in page that relays** (adversary in the middle) | The fake page passes your password and your code to the real site and keeps the session cookie that proves you signed in. Microsoft: "this is not a vulnerability in MFA", and one campaign targeted more than 10,000 organizations. [Microsoft](https://www.microsoft.com/en-us/security/blog/2022/07/12/from-cookie-theft-to-bec-attackers-use-aitm-phishing-sites-as-entry-point-to-further-financial-fraud/) | Passkeys or security keys, which refuse to work on the fake site. Businesses: Conditional Access requiring compliant devices, and token protection where licensed. [Microsoft](https://learn.microsoft.com/entra/identity/conditional-access/concept-token-protection) |
| **Prompt bombing** (MFA fatigue) | The attacker already has your password and sends approval prompts until you tap yes to make them stop | Never approve. Change that password, because the attacker has it, and sign out everywhere. Microsoft Authenticator now requires typing a number shown on the sign-in screen for every push. [Microsoft](https://learn.microsoft.com/entra/identity/authentication/how-to-mfa-number-match) |
| **Information-stealing malware** | Malware copies saved passwords, cookies, card details, and crypto wallets from the browser. Microsoft counted over 394,000 Windows PCs infected by one such tool in two months of 2025. [Microsoft](https://blogs.microsoft.com/on-the-issues/2025/05/21/microsoft-leads-global-action-against-favored-cybercrime-tool/), [CISA](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-141b) | Install apps only from official stores, keep the browser and system updated, and follow [runbook 3](disaster-recovery.md#runbook-3-information-stealing-malware) if infected |

## Why a password change is not enough

Your browser keeps a sign-in "session" so you do not have to sign in every time. Stolen session data can keep working after a password change. Microsoft's own documentation says "A password reset alone doesn't revoke all refresh tokens", and its token table shows some sessions "Stays alive" after a password change. [Microsoft](https://learn.microsoft.com/entra/fundamentals/users-reset-password-azure-portal), [Microsoft](https://learn.microsoft.com/entra/identity-platform/refresh-tokens). So after any suspected theft:

1. Change the password **from a clean device**.
2. **Sign out of all sessions:** Google's security page lists your devices and lets you sign them out; Microsoft accounts have "sign out everywhere"; business admins revoke sessions.
3. Remove any connected apps you do not recognize.

## Browser extensions

An extension can read every page you visit. Two risks:

- **A trusted extension turns bad.** In December 2024 an attacker phished the developer of a security company's Chrome extension and published a malicious update, which reached users through automatic updates for about a day. [TechCrunch](https://techcrunch.com/2024/12/27/cyberhaven-says-it-was-hacked-to-publish-a-malicious-update-to-its-chrome-extension). Other extensions have been sold to new owners who added adware. [The Register](https://www.theregister.com/2021/01/07/great_suspender_malware/).
- **What to do:** keep as few extensions as possible, remove ones you do not use, and limit what each can read (Chrome can restrict an extension to sites you click on). [Google](https://support.google.com/chrome/answer/2664769). Businesses: allow-list extensions by policy.

## Phone number takeover

- **SIM or eSIM swap:** the attacker persuades your carrier to move your number to their SIM or eSIM, then receives your text codes. US rules adopted in 2023 require carriers to authenticate customers before a SIM change and to notify them. [Federal Register](https://www.federalregister.gov/documents/2023/12/08/2023-26338/protecting-consumers-from-sim-swap-and-port-out-fraud). Turn on your carrier's free number lock: [Verizon](https://www.verizon.com/about/account-security/unauthorized-port-outs), [T-Mobile](https://www.t-mobile.com/customers/secure). Better still, move accounts off text-message codes. See [passkeys](passkeys.md).
- **Fake cell towers ("SMS blasters"):** a device in a car or bag pretends to be a phone mast and sends scam texts directly, skipping the carrier's spam filters. UK police made the first known arrests in 2024. [City of London Police](https://www.cityoflondon.police.uk/news/city-of-london/news/2024/june/two-people-arrested-in-connection-with-investigation-into-homemade-mobile-antenna-used-to-send-thousands-of-smishing-text-messages-to-the-public/). Many rely on forcing phones onto old 2G networks. On supported Android phones you can turn 2G off, and emergency calls still work. [Google](https://security.googleblog.com/2023/08/android-14-introduces-first-of-its-kind.html). On iPhone, Lockdown Mode also blocks 2G.

## Callback scams and search ads

- **Callback phishing:** an email says you were charged for a subscription or that your account has a problem, and gives a phone number. The "support agent" then asks you to install a remote tool. CISA has documented these help-desk lures leading to remote access software. [CISA](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-025a). Never call a number from an unexpected email. See [remote access tools](current-tactics.md).
- **Malicious search ads:** criminals buy ads that look like a brand's real site and lead to malware or fake sign-in pages. The FBI advises checking the address and typing it directly instead of clicking ads. [FBI](https://www.ic3.gov/PSA/2022/PSA221221).

## AI coding and software supply chain

If you build software with AI help, or install packages and tools:

- **AI tools invent package names.** In a study of 16 models, hallucinated packages averaged at least 5.2% for commercial models and 21.7% for open-source ones, and attackers can publish packages under those names. [Spracklen and others, USENIX Security 2025](https://arxiv.org/abs/2406.10279). Check that a package exists, has the expected publisher, a history, and real downloads before installing it.
- **Lookalike names** (typosquatting) catch people who mistype. [SLSA](https://slsa.dev/blog/2024/08/dep-confusion-and-typosquatting). Commit a lockfile so installs stay pinned to what you reviewed.
- **AI tool servers (MCP)** run with your permissions. OWASP: "Only install MCP servers from trusted, verified sources", and require confirmation for destructive, financial, or data-sharing actions. [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html). See [AI safety](ai-safety.md).
- **Sign your own code** instead of loosening security to run it. See [encryption and PKI](encryption-and-pki.md).

## For a small business

- Restrict user consent to apps, block device code flow, and require compliant devices in Conditional Access. See the [Microsoft tenant example](microsoft-tenant-example.md).
- Move admins and finance staff to passkeys or security keys first.
- Alert on new inbox forwarding rules, a common step after any of these tricks. Microsoft's default alert policies include "Suspicious email forwarding activity". [Microsoft](https://learn.microsoft.com/defender-xdr/alert-policies).
- Practice with a [tabletop exercise](tabletop-exercises.md).

See also: [passkeys](passkeys.md), [disaster recovery](disaster-recovery.md), [current tactics](current-tactics.md), and [if you were scammed](if-you-were-scammed.md).

Back to the [README](../README.md).
