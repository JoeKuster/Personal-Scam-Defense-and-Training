# Tier 2: Managed family

![A trusted helper manages the device, with the person's agreement.](../assets/headers/docs-tier-2-managed-family.svg)

Checked December 2026.

**Cost:** about $11 per protected user per month at list price ($132 per year paid upfront, about $139 if an annual term is paid monthly). **Time:** about one day of setup plus a half-day dry run. **Goal:** the protected user can only install approved apps, every device has managed endpoint protection, and the helper can lock, wipe and assist remotely.

**Who this page is for:** a helper who is comfortable with administrator tools, or willing to learn them. If that is not you, stay at Tier 1, add the free [scenario packs](scenarios.md), and consider asking a technical relative or a local IT provider to run this tier for you.

**Before you start:** this tier is for an adult who has agreed to it. It is not for a spouse or partner, and never for anyone who has not agreed. Managing another adult's device without their knowledge is illegal in many places. It needs a factory reset of the phone and about 30 minutes a week from the helper afterward. Try the free [scenario packs](scenarios.md), especially the [simple device pack](scenarios.md#simple-device-pack), first.

Use this tier when Tier 1 is in place and the protected user still ends up with adware, scam apps, or remote-access calls.

Not sure you need a tool yet? [Hardening devices](device-hardening.md) shows how far free settings done by hand can go. Never used these tools? Practice in a free test tenant first. See [learning labs](learning-labs.md#microsoft).

## What it uses

| Piece | Product used in this guide | Role |
| --- | --- | --- |
| Identity | A member account for the protected user in the helper's Microsoft Entra tenant | Ties devices to management. Runs as a background account: the helper handles every sign-in |
| Device management | Microsoft Intune Plan 1 (list $8 per user per month) | Approved-app store, policies, compliance, lock and wipe |
| Endpoint protection | Microsoft Defender for Endpoint Plan 1 (list about $3.00 per user per month) | Antivirus, web protection on phones, attack surface reduction on Windows. One user license covers up to 5 devices |
| Filtering DNS | Carried over from Tier 1, now locked by policy | Users cannot change it |
| Remote assist | TeamViewer (free personal-use tier) or self-hosted RustDesk | The helper connects only when the protected user asks |

Any comparable MDM and endpoint product can follow the same pattern. Microsoft is used here because one license pair covers Android and Windows and many helpers already know it. The design is explained in the [Microsoft tenant worked example](microsoft-tenant-example.md), and the same tier on Google, Apple, and independent tools is in [alternatives](alternatives.md).

## Key design decisions

1. **Android fully managed, not a work profile.** A work profile only protects the work container, so junk on the personal side keeps arriving. Fully managed controls the whole phone, but needs a factory reset to enroll.
2. **Approved apps only.** Fully managed devices show only apps the helper approves in Managed Google Play. The protected user asks, and the helper approves. Sideloading stays blocked.
3. **Windows needs the Pro edition or higher.** Defender for Endpoint supports Windows 10 and 11 Pro, Enterprise, and Education, not Home ([Microsoft](https://learn.microsoft.com/defender-endpoint/minimum-requirements)), and BitLocker management needs the same editions ([Microsoft](https://learn.microsoft.com/windows/security/operating-system-security/data-protection/bitlocker/configure#windows-edition-and-licensing-requirements)). Most family laptops ship with Home. Check Settings > System > About first, and budget for the upgrade to Pro in Settings > System > Activation (about $99 in the US; the price shown there is the one that applies).
4. **Windows: MDM-only enrollment.** The protected user keeps their existing local or Microsoft account and profile. The helper becomes a separate local admin, and the protected user becomes a standard user.
5. **Background account.** The protected user never needs to know the tenant password. The helper signs in once at enrollment, and apps renew tokens silently after that.
6. **Skip simple-sign-in methods meant for frontline workers.** QR code sign-in needs an Entra ID P1 or frontline license, works only on shared mobile devices, and is single-factor. SMS sign-in needs the same licenses, and Microsoft's own SMS and voice delivery for sign-in codes is retired from 1 February 2027 ([Microsoft](https://learn.microsoft.com/entra/identity/authentication/concept-sms-voice-retirement)); only a separately contracted text provider keeps it working. Neither fits a personal device.

## Licensing traps

- **Defender for Business does not mix.** A tenant with both Defender for Business and Defender for Endpoint Plan 2 defaults everyone to the Defender for Business experience. If the helper's tenant already uses Defender for Endpoint (for example for their own lab or business), license protected users with Defender for Endpoint Plan 1, not Business Premium or Defender for Business.
- **Plan 1 and Plan 2 in one tenant.** If the tenant has Plan 2 for other users, set Defender subscription settings to mixed mode and tag the protected user's devices as Plan 1.
- **No Conditional Access.** Intune Plan 1 plus Defender for Endpoint Plan 1 does not include Entra ID P1. Compliance policies alert the helper but do not block access. Cover the protected user's MFA with security defaults or per-user MFA.
- **Monthly billing.** Annual terms paid monthly cost about 5% more than paying upfront. Annual terms can only be cancelled in a short window after purchase, so buy after the device health check passes.

## Controls this tier adds

| Area | Android (fully managed) | Windows (MDM-only) |
| --- | --- | --- |
| App control | Approved apps only, unknown sources blocked, second app stores disabled | Standard user, SmartScreen with no override, common scammer remote tools blocked, Quick Assist removed |
| Endpoint protection | Defender app with web protection (local VPN) and malware scanning | Defender Antivirus with cloud protection, potentially unwanted apps blocked, tamper protection, attack surface reduction rules |
| DNS | Private DNS locked to the filtering resolver | Filtering resolver via its app or the browser's DNS-over-HTTPS policy |
| Device hygiene | PIN required, developer options blocked, automatic system updates, minimum OS in compliance | Update ring with short deadlines, BitLocker required |
| Recovery | Remote lock, passcode reset, wipe (do not block factory reset on Samsung devices, or Intune wipes fail) | Remote lock and wipe |

Full steps: [managed enrollment playbook](../playbooks/managed-enrollment.md). Build the [app allow-list](../playbooks/app-allowlist.md) first, choose a tool with the [remote assist playbook](../playbooks/remote-assist.md), and run the [dry run](../playbooks/dry-run.md) on the helper's own devices before touching the protected user's.

## What this tier does not stop

- A phone call. The phone still rings, and the two rules still matter.
- Screen sharing inside an approved chat or video app.
- Anything the person does willingly at their bank. Add the free [scenario packs](scenarios.md).

## Exit check

- [ ] Devices show as compliant in Intune and onboarded in Defender.
- [ ] Installing an app from a browser download is blocked.
- [ ] The store shows only approved apps.
- [ ] A test of Defender's web protection is blocked.
- [ ] The helper completed a remote-assist session with full control.
- [ ] A remote wipe was tested on a test device.

## Official documentation

- [Set up Intune enrollment for Android Enterprise fully managed devices](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/android-fully-managed-enroll)
- [Connect Intune to Managed Google Play](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/connect-intune-android-enterprise)
- [Android Enterprise device restriction settings](https://learn.microsoft.com/en-us/intune/intune-service/configuration/device-restrictions-android-for-work)
- [Microsoft Defender for Endpoint on Android](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint-android)
- [Defender for Endpoint Plan 1 overview](https://learn.microsoft.com/en-us/defender-endpoint/defender-endpoint-plan-1)
- [Attack surface reduction rules](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction)
- [Security defaults in Microsoft Entra](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- [What the organization can see on an enrolled device](https://learn.microsoft.com/en-us/intune/intune-service/user-help/what-info-can-your-company-see-when-you-enroll-your-device-in-intune)

**Ask your AI assistant:** "Help me plan a respectful conversation with my [relative] about managing their phone. Cover what changes for them, what I can and cannot see, and that it is their choice." More in the [helper prompts](../prompts/helper-prompts.md).

Previous: [Tier 1](tier-1-family-basics.md). Next: [Tier 3](tier-3-small-business.md). See also [hardening devices, with and without a management tool](device-hardening.md), which explains security baselines, configuration drift, and Conditional Access, with a candid note on what running the Microsoft security stack is like.

Back to the [README](../README.md).
