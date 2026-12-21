# Alternatives: other platforms and tools

![The same protection jobs on Google, Apple, independent, and free tools.](../assets/headers/docs-alternatives.svg)

Checked December 2026.

This repository's worked example uses Microsoft products because that is the setup this guide was tested on. The method does not depend on Microsoft. Every job in the [protection matrix](protection-matrix.md) can be done with Google, Apple, or independent tools.

Choose by **job**, not by brand. For each job you need one tool that does it well, and the best choice is usually the one that matches the devices and accounts the family or business already has.

Nothing here is sponsored. Features, free plans, and prices change. Follow the links and check before you buy. Prices for the worked example are in [costs.md](costs.md).

## Which ecosystem should I build on?

| If the people you protect mostly use | Build on | Why |
| --- | --- | --- |
| Windows PCs and Android phones, or Microsoft 365 email | Microsoft (the worked example) | One license set covers Windows and Android |
| iPhones, iPads, and Macs | Apple | Apple's own management and family features cover the whole device |
| Android phones, Chromebooks, and Gmail | Google | Google Workspace manages Android and ChromeOS natively |
| A real mix, or you want to avoid the big three | An independent cross-platform tool | One console for everything, at the cost of another vendor |
| Only a few personal devices, and no one needs "approved apps only" | No tenant at all | Tier 1 plus [scenario packs](scenarios.md) is enough |

## The jobs, and who can do them

| Job | Worked example (Microsoft) | Google | Apple | Independent or cross-platform | Free or self-hosted |
| --- | --- | --- | --- | --- | --- |
| Accounts and sign-in rules (identity) | Microsoft Entra ID | Google Workspace or Cloud Identity | Managed Apple Accounts in Apple Business (formerly Apple Business Manager) | Okta, JumpCloud | Entra security defaults, Cloud Identity Free |
| Device management (MDM) | Microsoft Intune | Google endpoint management | Apple's built-in device management, or an Apple-focused MDM such as Jamf, Mosyle, or Iru (formerly Kandji) | Hexnode, Scalefusion, NinjaOne, ManageEngine, Miradore | Apple Business built-in management (free, Apple devices); free plans from Miradore, Mosyle (Apple devices), and ManageEngine for small device counts; Headwind MDM (open source, Android) |
| Approved apps only | Managed Google Play through Intune; Windows standard user plus app control | Managed Google Play through Workspace | Supervised devices with an app allow-list | Same MDM tools as above | Family controls for children (see below) |
| Endpoint protection | Defender for Endpoint, Defender for Business | Built-in Play Protect and ChromeOS protections | Built-in XProtect and Gatekeeper | Bitdefender GravityZone, CrowdStrike Falcon Go, ESET, Sophos, SentinelOne, Malwarebytes ThreatDown | Built-in protection on every platform |
| Web and DNS filtering | NextDNS plus Defender web protection | Chrome Enterprise policies, Safe Browsing | Content filter profiles through MDM | Cloudflare Zero Trust, Cisco Umbrella, DNSFilter, Control D, AdGuard DNS | Quad9, Cloudflare for Families, Pi-hole, AdGuard Home |
| Email protection | Defender for Office 365 | Gmail's built-in protection and Workspace security settings | Not applicable (iCloud Mail has basic filtering only) | Proofpoint Essentials, Check Point Harmony Email, Sublime Security | SPF, DKIM, and DMARC on your domain |
| Sign-in depends on a healthy device | Conditional Access (Entra ID P1) | Context-Aware Access | Managed device attestation through an MDM and identity provider | Okta or JumpCloud device trust | Not available free |
| Password manager | Any (none is built into the license) | Google Password Manager | Apple Passwords | 1Password, Bitwarden, Dashlane, Keeper, Proton Pass | Bitwarden free, Proton Pass free, KeePassXC |
| Remote assist | TeamViewer or RustDesk; Quick Assist on Windows | Chrome Remote Desktop | Screen sharing in FaceTime and Messages, macOS Screen Sharing | Splashtop, Zoho Assist, AnyDesk | RustDesk, Quick Assist, Chrome Remote Desktop |
| Backup | OneDrive | Google Drive and Google One | iCloud | Backblaze, IDrive | An external drive, rotated |
| Training and phishing practice | Attack Simulation Training (Tier 4) | Workspace has no built-in simulator | Not applicable | KnowBe4, Hoxhunt, Proofpoint | [The free curriculum](../training/curriculum.md), GoPhish |
| Someone watching alerts (MDR) | Microsoft Defender Experts | Not applicable | Not applicable | Huntress, Arctic Wolf, Sophos MDR, Red Canary | Not available free |

Official starting points: [Microsoft Intune](https://learn.microsoft.com/en-us/intune/), [Google endpoint management](https://support.google.com/a/answer/1734200), [Apple Business](https://support.apple.com/guide/business/welcome/web), [Android Enterprise](https://www.android.com/enterprise/).

## The same tiers on each ecosystem

Tier 0 and Tier 1 are the same everywhere: they use built-in features and the [free tools](free-tools.md). The differences start at Tier 2.

| Tier | Microsoft (worked example) | Google | Apple | Independent mix |
| --- | --- | --- | --- | --- |
| 2: Managed family | Intune Plan 1 plus Defender for Endpoint Plan 1. Android fully managed, Windows MDM enrollment | A Google Workspace edition that includes advanced endpoint management. Android fully managed with Managed Google Play; ChromeOS managed with a Chrome Enterprise or Education upgrade | Apple Business with its built-in device management, or another MDM. iPhones and iPads supervised, with an app allow-list. Devices not bought through a business channel can be added with Apple Configurator. This erases the device, and for the first 30 days the person using it can remove it from management | A cross-platform MDM plus a business antivirus plus filtering DNS |
| 3: Small business | Microsoft 365 Business Premium | Google Workspace Business Plus or higher, with 2-Step Verification enforced and an endpoint product for Windows and Mac. Context-Aware Access (sign-in that depends on device health) needs an Enterprise edition or Cloud Identity Premium. Business editions do not include it | Apple devices under MDM, with email and identity from Microsoft 365 or Google Workspace. Apple does not sell a business email security suite | An MDM, an EDR product, an email security service, and an identity provider |
| 4: Enterprise grade | Microsoft 365 E5 or add-on suites | Google Workspace Enterprise editions, with Google Security Operations or a third-party MDR | Enterprise MDM plus third-party EDR and MDR | Best-of-breed tools plus an MDR provider |

Edition names and what each includes change often. Confirm on the vendor's comparison page: [Google Workspace editions](https://workspace.google.com/pricing), [Microsoft 365 business plans](https://www.microsoft.com/en-us/microsoft-365/business/microsoft-365-plans-and-pricing), [Apple Business](https://www.apple.com/business/).

## What about family safety apps?

Google Family Link, Apple Screen Time with Family Sharing, and Microsoft Family Safety are free. They are built for **children's accounts**.

| Question | Family safety apps | Managed devices (Tier 2) |
| --- | --- | --- |
| Who is it designed for | Children and teens | Employees, and adults who agree to it |
| Can it approve every app install | Yes, on a child account | Yes |
| Can it be used on an adult's existing account | Mostly no. Supervision is tied to child accounts and age | Yes |
| Managed antivirus and web protection with alerts to a helper | No | Yes |
| Remote lock and erase by the helper | Limited | Yes |
| Cost | Free | A monthly license |
| Needs a factory reset | No | Yes on phones |

For a child, use the family app. For an adult, try the free no-reset options in the [simple device pack](scenarios.md#simple-device-pack) first: Screen Time restrictions on iPhone, or Advanced Protection on Android. For an adult who wants every app install approved by the helper, Tier 2 is the honest tool. For an adult who mainly finds the phone confusing, try the [simple device pack](scenarios.md#simple-device-pack) first.

## iPhone households

An iPhone is harder to fill with junk than an Android phone or a Windows PC, because apps can only come from the App Store in most countries. For many iPhone users, Tier 1 plus the scenario packs is enough, and the remaining risk is phone calls, texts, and fake websites rather than apps.

Apple Business (formerly Apple Business Manager) is for registered organizations. Most families cannot use it, so the Screen Time method in the [simple device pack](scenarios.md#simple-device-pack) is the practical choice at home.

If you are an organization and need Tier 2 on iPhone:

1. Create an Apple Business account (free). Apple verifies that you are an organization.
2. Add the devices, either bought through a business channel or added by hand with Apple Configurator. This erases the device, and for the first 30 days the person using it can remove it from management, so agree on that up front.
3. Use the built-in device management service (free), or connect another one, and supervise the devices.
4. Apply an app allow-list, a content filter, and a required passcode. Check that your management service offers an allow-list. Apple's free built-in service covers the basics.

Read Apple's own guide first: [Apple Platform Deployment](https://support.apple.com/guide/deployment/welcome/web).

## Translating the worked example

When a playbook in this repository names a Microsoft feature, look for the same idea under another name:

| The worked example says | Look for this elsewhere |
| --- | --- |
| Tenant | Organization, account, workspace, domain |
| Intune | MDM, UEM, endpoint management, device management |
| Android Enterprise fully managed | The same term. It is Google's, and every Android MDM uses it |
| Managed Google Play | The same. It is Google's, and every Android MDM connects to it |
| Compliance policy | Device posture, device trust, compliance rules |
| Conditional Access | Context-aware access, device trust policies, adaptive access |
| Defender for Endpoint | EDR, endpoint protection, next-generation antivirus |
| Defender web protection | Web filtering, secure web gateway, DNS filtering |
| Safe Links and Safe Attachments | Link rewriting or time-of-click protection, attachment sandboxing |
| Security defaults | Enforced 2-step verification |
| Attack Simulation Training | Phishing simulation, security awareness training |

The [helper prompts](../prompts/helper-prompts.md) include one that asks an AI assistant to translate a playbook to your platform. Check its output against the vendor's documentation.

## How to compare two tools for the same job

1. **Does it cover the devices you actually have?** Check the supported versions list.
2. **Does it fail safe?** If the service is down or a free limit is reached, does protection stop silently?
3. **Who gets told when something is blocked?** A control the helper never hears from scores lower in the matrix.
4. **Can the protected user turn it off?** If yes, it is a Tier 1 control, not a Tier 2 one.
5. **What can the helper see?** Prefer tools that show device health, not personal content.
6. **Total cost per person per year,** including the minimum number of licenses and any annual commitment.
7. **How do you leave?** Check how to remove management and export data before you start.
Back to the [README](../README.md).
