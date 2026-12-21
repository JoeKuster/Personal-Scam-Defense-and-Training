# Hardening devices, with and without a management tool

![Lock down phones and computers by hand, and what a management tool adds.](../assets/headers/docs-device-hardening.svg)

Checked December 2026.

"Hardening" means changing a device's settings so there are fewer ways in. You can do a great deal of it by hand, for free, on the phones and computers you already own. A management tool does the same job across many devices at once, and keeps checking that the settings stay put.

This page covers both, and where the line between them sits.

Not sure what a word means? See the [glossary](glossary.md).

## What a security baseline is

A **security baseline** is a published list of recommended settings for a device or program, written by the maker or by an independent body. It answers the question "what should this be set to?" so you do not have to work it out setting by setting.

| Baseline | Covers | Cost | Good for |
| --- | --- | --- | --- |
| The per-device guides in this repository | Windows, Mac, Linux, Android, iPhone | Free | Homes. Start here: [platform guides](platforms/README.md) |
| [Microsoft security baselines](https://learn.microsoft.com/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines) | Windows, Edge, Microsoft 365 apps | Free | Windows Pro and business PCs |
| [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) | Almost every system, phone, browser, and cloud service | Free to read as PDFs | Anyone who wants a thorough checklist. "Level 1" is the sensible everyday set |
| [macOS Security Compliance Project](https://github.com/usnistgov/macos_security) | Mac | Free, from NIST | Helpers and businesses managing Macs |
| Apple's and Google's own security guides | iPhone, iPad, Android | Free | Phones |
| [Ubuntu Security Guide](https://documentation.ubuntu.com/security/compliance/usg/) | Ubuntu | Free for personal use with Ubuntu Pro (up to 5 machines) | Linux servers and desktops |

Three cautions:

- **A baseline is a starting point, not a law.** Some settings will break something you need. Change those on purpose and write down why.
- **Apply it in stages.** A full enterprise baseline dropped onto a family laptop in one go will cause trouble. Test on one device first.
- **Full baselines are written for organizations.** At home, the short lists in the platform guides give most of the benefit.

To push settings to always-on machines and servers, see [systems management with Ansible and Azure Arc](systems-management.md). For the full catalog (CISA SCuBA, DISA STIGs, NIST, CIS Controls, network guidance) and how to find a balance point between security and usability, see [security baselines](security-baselines.md).

## Hardening without a management tool

Everything here is free and done by hand on each device. For the exact menu paths, follow the guide for each system.

### Every device

1. **Automatic updates on,** for the system and the apps.
2. **A screen lock,** with a PIN of six digits or more, or a strong password, and a short auto-lock time.
3. **Turn on disk encryption.** It scrambles the drive so a thief cannot read it. Phones do this once a passcode is set. On computers, turn on BitLocker or Device Encryption (Windows) or FileVault (Mac). Before you turn it on, or today if it is already on, find the recovery key and write it down on paper. On Windows it is usually saved to your Microsoft account. A firmware update or repair can ask for it without warning, and without it the data is gone.
4. **Find-my-device on,** so a lost device can be locked or erased.
5. **Daily use on a standard account, not an administrator account.** In the guide's experience this one change stops many installers and most "just type your password to continue" tricks, because anything that needs administrator rights must ask for the separate administrator password. First create a separate administrator account, sign in to it once, and save its password in your password manager. Only then change your daily account to standard. Never leave a computer with no administrator account you can sign in to.
6. **Apps only from the official store** or the maker's own site.
7. **Remove apps and browser add-ons you do not use.**
8. **Built-in protection left on:** Windows Security, Gatekeeper and XProtect on Mac, Play Protect on Android.
9. **Backups running.** See [backups](backups.md).
10. **Sign-in protected with a passkey** on the account that controls the device (Apple, Google, or Microsoft). See [passkeys](passkeys.md).

### By device

| Device | The settings that matter most | Guide |
| --- | --- | --- |
| Windows | Standard user account, Smart App Control or reputation-based protection, BitLocker, Windows Hello, remote access tools removed, controlled folder access for ransomware | [Windows](platforms/windows.md) |
| Mac | FileVault, Gatekeeper left at its default, standard user account, firewall on, Background Security Improvements set to install automatically (called Rapid Security Responses before macOS 26) | [Mac](platforms/macos.md) |
| iPhone and iPad | Stolen Device Protection, a longer passcode, app installs limited, unknown callers silenced. Lockdown Mode for people at high risk | [iPhone](platforms/ios.md) |
| Android | Play Protect, installs from unknown sources off, theft protection, Advanced Protection where available | [Android](platforms/android.md) |
| Linux | Automatic security updates, firewall on, no everyday use of the root account, disk encryption chosen at install | [Linux](platforms/linux.md) |

### Going further by hand on Windows

On Windows Pro, a helper can apply Microsoft's baseline without any management service. The free [Security Compliance Toolkit](https://learn.microsoft.com/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10) includes the baseline settings and a tool to apply them to a single PC. This is a job for a confident helper, on a test PC first, with a backup taken beforehand. There is no single undo button. Export the PC's current policy with the same tool first, and expect older printers, file sharing with old devices, and remote access to need settings relaxed. The baseline is not for Windows Home.

### The limits of doing it by hand

Manual hardening works well for one to five devices. Its weaknesses are the same every time:

- **It drifts.** A setting gets switched off to fix a problem and never goes back. An update resets something. Nobody notices.
- **You cannot see it.** You only know a device's state when you are holding it.
- **It does not scale.** Each new device is another hour, and each change means visiting every device again.
- **Nothing happens when a device falls out of line.** An unpatched or infected device keeps full access to email and files.

A paper checklist helps. Use the [device inventory template](../templates/device-inventory.csv), and recheck each device every few months.

## What a management tool adds

A device management tool, usually called **MDM** (mobile device management), applies settings to devices over the internet. Microsoft Intune is the example used in this guide. Others are listed in [alternatives](alternatives.md).

| Job | By hand | With a tool such as Intune |
| --- | --- | --- |
| Apply a baseline | One device at a time | To every device, or a chosen group, in one step |
| New device | An hour of setup | It configures itself when the person signs in |
| A setting gets changed back | Nobody notices | The tool notices the **configuration drift** and puts it right |
| Is everything updated and encrypted? | Ask, or go and look | One report for all devices |
| A device is lost | Hope find-my-device was on | Lock or wipe it remotely |
| Fix a problem on many devices | Visit each one | Push the fix (**remediation**) to all of them |
| Prove it to an insurer or auditor | A spreadsheet you hope is current | A report |

It is worth it when there are more devices than one person can keep in their head, when the people using them cannot do the settings themselves, or when a business has to show that its devices are protected. That is [Tier 2](tier-2-managed-family.md) and above. See [managed enrollment](../playbooks/managed-enrollment.md) for the consent and ownership rules, which matter as much as the technology.

## Linking the tools together: Conditional Access

The real gain comes when the tools talk to each other.

1. The management tool checks each device against a **compliance policy**: encrypted, updated, screen lock on, protection running, no active threat found.
2. It marks the device as **compliant** or **not compliant**.
3. The sign-in service checks that mark every time someone opens email or files.
4. **Conditional Access** then decides: allow, ask for stronger sign-in, or block.

![How Conditional Access decides: a device is checked for compliance, then the sign-in service allows, asks for stronger sign-in, or blocks](../assets/diagram-conditional-access.svg)

The result: a device that is infected, out of date, or unknown is locked out of your email and files automatically, until it is fixed. A stolen password used from a stranger's laptop gets nowhere, because that laptop is not one of yours, provided the policy requires a compliant device for every app. It does not stop an attacker who steals a sign-in token or session cookie that was already issued to your device, for example through a fake sign-in page or malware. Microsoft's token protection binds tokens to the device to close that gap, but it needs Entra ID P2 and covers only some apps. [Microsoft](https://learn.microsoft.com/entra/identity/devices/protecting-tokens-microsoft-entra-id), [token protection](https://learn.microsoft.com/entra/identity/conditional-access/concept-token-protection). This is [zero trust](home-network.md#the-idea-do-not-trust-a-device-because-of-where-it-is) working as intended: access depends on who you are and on the state of the device, checked each time.

Conditional Access can also require phishing-resistant sign-in for sensitive roles, block sign-ins from countries you never visit, and limit what an unmanaged device may download.

**The catch:** this only works when your email, your sign-in, and your device management live in the same place. In practice that means using a Microsoft 365 account for email and security together (Microsoft 365 Business Premium includes Intune, Conditional Access, and Defender for Business). A consumer email account cannot do it.

### The author's recommendation

If you like the idea of managing your own security layer, instead of trusting that a consumer email company has it in hand, moving your email and security into Microsoft 365 is worth it. Conditional Access is a fantastic tool, and well worth the effort for anyone already in Microsoft 365.

It is a real commitment. You become the administrator, with all that follows: you must protect the admin accounts, keep emergency access, and keep learning. Read [the helper's own locks](methodology.md#the-helpers-own-locks) first, and see [the Microsoft tenant example](microsoft-tenant-example.md) and [costs](costs.md). For most single households, Tier 0 and Tier 1 by hand are enough.

### A candid remark about the Microsoft security stack

This is an opinion, offered with affection, from someone who uses the product daily.

> Running the Microsoft security stack is a bit like being sold a race horse, and finding on delivery that it is 47 cats duct-taped together. It works. But you end up taking care of 47 ninja cats rather than one cohesive platform. Granted, no other platform offers the same breadth of coverage either, so I just accept that it is 47 cats.
>
> The author

What that means in practice:

- **Expect many portals.** Entra, Intune, Defender, Purview, and the Microsoft 365 admin center each have their own, with settings that overlap.
- **Names and menus change often.** In the author's experience, instructions more than a year old are often out of date. Check the date on any guide, including this one.
- **Licensing decides what you can turn on.** The same feature can sit in different plans. See [costs](costs.md).
- **Start small.** Turn on one policy, in report-only mode where that is offered, and watch it for a week before enforcing it.
- **Always keep two emergency admin accounts** outside your Conditional Access policies, with hardware keys stored separately. A wrong policy can lock everyone out, including you.
- **Use the free [Zero Trust Assessment](https://learn.microsoft.com/security/zero-trust/assessment/overview)** to find what is not configured.

See the [disclaimer](../README.md#disclaimer).

## Which route is right for you?

| Your situation | Route |
| --- | --- |
| One household, a few devices, people who can follow a checklist | Harden by hand with the [platform guides](platforms/README.md) |
| A helper looking after several relatives' devices | By hand at first. Consider management at [Tier 2](tier-2-managed-family.md) once it becomes a chore or the user cannot do the settings |
| A small business, or anyone who must show devices are protected | Management plus Conditional Access. [Tier 3](tier-3-small-business.md) |
| Curious and want to learn it properly | Build it in a practice tenant first. See [learning labs](learning-labs.md) |

## Learn more

- [Microsoft: security baselines in Intune](https://learn.microsoft.com/mem/intune/protect/security-baselines)
- [Microsoft: device compliance policies in Intune](https://learn.microsoft.com/mem/intune/protect/device-compliance-get-started)
- [Microsoft: what is Conditional Access?](https://learn.microsoft.com/entra/identity/conditional-access/overview)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [CISA: secure yourself and your family](https://www.cisa.gov/audiences/individuals-and-families)

```text
Help me harden my devices without any management software. Ask me, one at a time, which phones and computers I have and which version of the system each runs.
Then give me a short checklist for each one, most important setting first, with the menu path.
Tell me which settings might break something, and how to undo each one.
At the end, tell me honestly whether my situation would benefit from a device management tool, and why.
```

Back to the [README](../README.md).
