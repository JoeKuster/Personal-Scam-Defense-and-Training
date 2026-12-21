# Tier 1: Family basics

![A password manager, filtering, passkeys, a hardened router, and a backup.](../assets/headers/docs-tier-1-family-basics.svg)

Checked December 2026.

**Cost:** $0 to about $60 per year (mostly a password manager and an optional paid DNS filter), plus one external backup drive (about $60 to $100, one time). **Time:** about 4 hours, spread over a weekend. **Goal:** block bad links before they load, stop password reuse, and give the protected user one simple rule for every scam call.

## Controls

| Control | Why | Low-cost options |
| --- | --- | --- |
| Password manager | Stops password reuse and fills passwords only on the real site | A family plan the helper already pays for, or the one built into the phone or browser |
| Two-step sign-in (also called MFA or 2FA) on key accounts | A stolen password alone is no longer enough | Authenticator app or passkeys on email, bank and the main Google, Apple or Microsoft account |
| Filtering DNS | Blocks known phishing, malware and ad domains in every app, not only the browser | Hosted filtering DNS (for example NextDNS, about $19.90 per year for unlimited queries), or a free malware-only resolver such as Quad9 |
| One safe browser | Fewer places for scam pop-ups to live | One browser with built-in ad and tracker blocking, set as the default; remove the others where possible |
| Message scam protection | Catches scam texts before they are read | Spam and scam protection in the phone's messaging app |
| Standard user on the computer | Most junk installs need admin rights | Make the helper a separate admin; the protected user becomes a standard user |
| The trusted-helper rule | Defeats remote-access and "tech support" scams | Only the named helper ever connects to the device, and only after the protected user asked for help |
| Short monthly training | Builds the habit of stopping and asking | The [six-month curriculum](../training/curriculum.md) |
| Printed one-page guide | Something to look at when panic sets in | [training/one-page-guide.md](../training/one-page-guide.md) |
| Router updated and hardened | Every device sits behind it | Free. See [home network](home-network.md) |
| One backup copy kept unplugged | Ransomware cannot reach a drive that is not connected | One external drive. See [backups](backups.md) |
| Passkeys where offered | A fake website cannot capture one | Free. See [passkeys](passkeys.md) |

## Filtering DNS, the simplest way

- **Android:** open Settings, search for "Private DNS," choose "Private DNS provider hostname," and type `dns.quad9.net`. That is the free Quad9 service.
- **iPhone and iPad:** install the provider's app or profile from its website or the App Store.
- **The whole house:** ask whoever set up your Wi-Fi to change the DNS setting on the router.
- **Check it worked:** open the provider's test page on each device. For Quad9, go to on.quad9.net and look for "Yes, you are using Quad9."

## Notes on filtering DNS (for helpers who want detail)

- **Android:** use Private DNS (DNS-over-TLS) with the provider's hostname. Android's specified-hostname mode fails closed: if the resolver is unreachable, the phone has no DNS at all. A hosted service avoids tying the protected user's internet to the helper's home network.
- **Self-hosting** (AdGuard Home, Pi-hole) is free in cash but not in practice. Doing it reliably means a small cloud VM (about $48 to $72 a year), a public port, certificates, and patching. For one family, a hosted filter is usually cheaper and more reliable.
- **Free tiers** with query caps can stop filtering silently when the cap is hit. Pay for unlimited lookups if the device is used a lot. Busy devices reach the free limit sooner.

## Steps

1. Set up the password manager. If you chose the one built into the phone or browser, you are done. If you chose a separate app, move saved browser passwords into it and then turn off the browser's own password saving, so there is only one place to look.
2. Turn on two-step sign-in for email, banking and the main platform account. Print the backup codes for each account and keep them with important papers. Turn on backup inside the authenticator app.
3. Configure filtering DNS on every device, and turn on its security protections and one ad and tracker list.
4. Pick one browser, set it as the default, and remove or disable the others where the platform allows. In its settings, block websites from asking to send notifications. Many fake virus warnings arrive that way.
5. Turn on spam and scam protection in the messaging app.
6. On computers, create a separate admin account for the helper and make the everyday account a standard user. Before you change anything, write down the admin account's password and test that it signs in. Without it, nobody can install or fix anything.
7. Teach the two rules (the contact-first rule and the trusted-helper rule), plus the [five habits](start-here.md#five-habits-to-agree-on-free) behind them. Also teach: never search for a support phone number, and treat a QR code like a link from a stranger. Agree on a family passcode in person (see the [family verification pack](scenarios.md#family-verification-pack)). Print the one-page guide, and do training month 1 together.

## Exit check

- [ ] One password manager in use, and only one.
- [ ] Two-step sign-in on email, bank and platform account, with backup codes printed.
- [ ] The provider's test page shows the filtering DNS is active on every device.
- [ ] The protected user is a standard user on every computer.
- [ ] The one-page guide is printed and the protected user can repeat both rules.
- [ ] The router is updated, its admin password is changed, and smart devices are on the guest network.
- [ ] One backup copy is unplugged, and one file was restored as a test.
- [ ] The main email account has a passkey.

## Free ways to do every control in this tier

| Control | Free option | Paid upgrade, if you want one |
| --- | --- | --- |
| Password manager | The one built into the phone (Google Password Manager, Apple Passwords), or [Bitwarden](https://bitwarden.com/) free | A family plan, for sharing and emergency access |
| MFA | Any authenticator app, or passkeys. Look up a site at [2FA Directory](https://2fa.directory/) | A pair of security keys |
| Filtering DNS | [Quad9](https://www.quad9.net/) or [Cloudflare for Families](https://one.one.one.one/family/) (no account, no limits) | A customizable service with ad blocking and logs, such as NextDNS |
| One safe browser | Any current browser with its protection on, plus [uBlock Origin Lite](https://github.com/uBlockOrigin/uBOL-home) | None needed |
| Message scam protection | Built into the phone's messaging app | None needed |
| Training | The [six-month curriculum](../training/curriculum.md) | None needed |

The full list is in [free tools](free-tools.md).

## Official how-to guides

- Turn on two-step sign-in: [Google](https://support.google.com/accounts/answer/185839), [Apple](https://support.apple.com/en-us/102660), [Microsoft](https://support.microsoft.com/en-us/account-billing/how-to-use-two-step-verification-with-your-microsoft-account-c7910146-672f-01e9-50a0-93b4585e7eb4).
- Passkeys explained: [FIDO Alliance](https://fidoalliance.org/passkeys/).
- Android Private DNS: [Google's instructions](https://support.google.com/android/answer/9654714#zippy=%2Cprivate-dns).
- Make a Windows account a standard user: [Microsoft's instructions](https://support.microsoft.com/en-us/windows/manage-user-accounts-in-windows-104dc19f-6430-4b49-6a2b-e4dbd1dcdf32).
- Block scam calls and texts: [FTC guide](https://consumer.ftc.gov/articles/how-block-unwanted-calls).

## Home network

Update the router, change its admin password, and turn off three risky router features (remote management, WPS, and UPnP, each explained on the linked page). Move smart devices (TVs, speakers, cameras, plugs) to the router's guest network, and turn on automatic updates everywhere. All of it is free. See [home network, smart devices, and updates](home-network.md).

## Backups

Three copies, two kinds of storage, one somewhere else, and one drive you unplug. See [backups](backups.md).

## Passkeys

Where an account offers a passkey, use it. It is the one sign-in method a fake website cannot capture. See [passkeys and phishing-resistant sign-in](passkeys.md).

## Settings for each device

See the [platform guides](platforms/README.md) for Windows, Mac, Linux, Android, and iPhone.

## Next

- Add the free [scenario packs](scenarios.md) that fit: money and identity, family verification, phone number.
- Stay here if things are quiet. Move to [Tier 2](tier-2-managed-family.md) only if junk apps or "support" calls keep getting through.

**Ask your AI assistant:** "Explain filtering DNS as if I have never heard of it, then help me pick a free one for an [Android phone / iPhone / home router] and show me how to test that it is working." More in the [prompts folder](../prompts/README.md).

Previous: [Tier 0](tier-0-foundation.md). Next: [Tier 2](tier-2-managed-family.md). Back to the [README](../README.md).
