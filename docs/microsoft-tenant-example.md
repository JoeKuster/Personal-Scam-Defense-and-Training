# Worked example: extending a Microsoft tenant to family or a small business

![A worked example: one Microsoft tenant protecting a family or a small business.](../assets/headers/docs-microsoft-tenant-example.svg)

Checked December 2026.

This page explains the design behind the Microsoft-based playbooks in this repository. It is one working example of the method, written for a helper who is comfortable in an admin portal. If you are on Apple or Google, read [alternatives](alternatives.md) alongside it.

You do not need any of this for Tier 0 or Tier 1.

## The idea

A **tenant** is an organization's private space in Microsoft's cloud. It holds accounts, devices, and the rules that apply to them. Businesses use it to manage staff laptops and phones.

Nothing stops a tenant from also looking after a few family members. The helper adds each protected user as an account in the tenant, gives that account the right licenses, and enrolls the person's devices. From then on, the same tools a company uses now protect a parent's phone:

- **Approved apps only**, so junk and scammer remote tools cannot be installed.
- **Managed protection** that reports to the helper, not only to the person holding the phone.
- **Remote lock, reset, and erase** if a device is lost.
- **One place to see** whether every device is updated and healthy.

In words: the helper administers one Microsoft tenant. Entra ID holds the accounts and sign-in rules, Intune holds the device rules and approved apps, and Defender for Endpoint protects devices and sends alerts to the helper. Intune manages the family's phones and laptops and any small business devices. Filtering DNS is a separate service on the family devices.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#11111f','primaryTextColor':'#e8e8f5','primaryBorderColor':'#5ab3ff','lineColor':'#9664ff','secondaryColor':'#1a1a2e','tertiaryColor':'#050510','edgeLabelBackground':'#11111f','clusterBkg':'#050510','clusterBorder':'#9664ff','titleColor':'#5ab3ff','fontFamily':'Inter, Segoe UI, system-ui, sans-serif'}}}%%
flowchart TB
    subgraph Tenant["The helper's Microsoft tenant"]
        ID["Entra ID<br/>accounts and sign-in rules"]
        MDM["Intune<br/>device rules and approved apps"]
        MDE["Defender for Endpoint<br/>protection and alerts"]
        ID --> MDM
        MDM <--> MDE
    end
    subgraph Family["Protected users"]
        P1["Parent's Android phone<br/>fully managed"]
        P2["Parent's Windows laptop<br/>MDM enrolled, standard user"]
    end
    subgraph Biz["Small business staff"]
        B1["Company laptops"]
        B2["Staff phones"]
    end
    Helper["Trusted helper<br/>(admin)"] --> Tenant
    MDM --> P1
    MDM --> P2
    MDM --> B1
    MDM --> B2
    MDE -. alerts .-> Helper
    DNS["Filtering DNS<br/>(separate service)"] --> P1
    DNS --> P2
```

## Two ways in

| Starting point | License per protected user | What you get | Tier |
| --- | --- | --- | --- |
| The helper already has a tenant (work lab, side business, or personal domain) and wants to add a relative | Intune Plan 1 plus Defender for Endpoint Plan 1 | Device management, approved apps, managed protection on up to five devices | [Tier 2](tier-2-managed-family.md) |
| A small business starting fresh, or a family that also wants managed email and sign-in rules | Microsoft 365 Business Premium | Everything above, plus Conditional Access, Defender for Business (EDR), email protection, Office apps, and a mailbox | [Tier 3](tier-3-small-business.md) |

Prices and sources are in [costs.md](costs.md). The licensing traps in [Tier 2](tier-2-managed-family.md#licensing-traps) explain why mixing the two paths in one tenant needs care.

## The design choices, and why

| Choice | Reason | Learn more |
| --- | --- | --- |
| The protected user gets a **member account** the helper controls (a "background account") | The person never has to remember a work-style password. The helper signs in once at enrollment | [Add users in Entra](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-create-delete-users) |
| Android phones are **fully managed**, not a work profile | A work profile protects only a work container. The personal side, where the junk arrives, stays unmanaged | [Fully managed Android enrollment](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/android-fully-managed-enroll) |
| Apps come only from **Managed Google Play** | The store shows approved apps and nothing else | [Managed Google Play apps in Intune](https://learn.microsoft.com/en-us/intune/intune-service/apps/apps-add-android-for-work) |
| Windows laptops use **MDM-only enrollment** | The person keeps their existing Windows account and files. No domain or Entra join is needed | [Windows enrollment methods](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/deployment-guide-enrollment-windows) |
| The person is a **standard user** on Windows | Most scam software needs admin rights to install | [Tier 1](tier-1-family-basics.md) |
| **Defender** runs on every device and reports to the tenant | The helper sees blocked threats without touching the device | [Defender for Endpoint on Android](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint-android) |
| **Compliance policies** alert the helper | An out-of-date or unprotected device shows up in a report | [Compliance policies in Intune](https://learn.microsoft.com/en-us/intune/intune-service/protect/device-compliance-get-started) |
| **Security defaults** cover MFA at Tier 2 | Conditional Access needs a higher license. Security defaults are free | [Security defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults) |
| Policies target **dedicated groups** only | The helper's own rules never land on a relative by accident, and the reverse | [Groups in Intune](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/groups-add) |

## Protect the tenant itself

A tenant that manages other people's devices is worth attacking. Before enrolling anyone:

1. Use a **separate admin account** for administration, with a passkey or security key. Do not do daily email from it.
2. Keep two **emergency access accounts** with a long random password stored offline. See [emergency access accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access).
3. Turn on **security defaults**, or Conditional Access if you are licensed for it. Do not plan on text-message codes for MFA: Microsoft's own SMS and voice delivery for sign-in codes is retired from 1 February 2027 ([Microsoft](https://learn.microsoft.com/entra/identity/authentication/concept-sms-voice-retirement)); only a separately contracted text provider keeps it working. Register an authenticator app or a passkey.
4. Give the protected user's account **no admin roles**.
5. Treat the enrollment QR code and any tokens like passwords.
6. **Turn off user consent to apps,** or allow it only for verified publishers and low-risk permissions, so a phishing page cannot trick someone into granting an app access to their mail. [Microsoft](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-user-consent).
7. **Block automatic forwarding to outside addresses** by setting the outbound spam policy's forwarding rule to Off. Microsoft notes the default "can differ by organization". [Microsoft](https://learn.microsoft.com/defender-office-365/outbound-spam-policies-external-email-forwarding).
8. Write down how a second trusted person would take over if you could not. A tenant with one admin is a single point of failure for the whole family.

## What the helper can and cannot see

Say this out loud before enrolling anyone, and get a clear yes.

| Shown in the management console | Not shown in the management console |
| --- | --- |
| Device model, operating system version, and whether it is updated | Photos, messages, email, and call history |
| The list of installed apps | What is inside any app |
| Whether the device meets the rules (PIN set, encrypted, protected) | Passwords |
| Threats that Defender blocked, including the web address that was blocked | A general list of pages visited (at Tier 2) |
| The device's location, only if the helper triggers a "locate lost device" action, where supported | Location history |

This table describes what the tools show by default at Tier 2. It is not a technical guarantee. Be plain about the rest:

- **The helper is an administrator.** An administrator on the laptop can open files on it. An administrator can change policies or install apps.
- **The helper can lock or erase the whole device and reset its passcode.** Agree in advance when that would be used.
- **The filtering DNS service logs every site name the device looks up,** unless you shorten or turn off the log. Decide the log setting together.
- **A remote-assist session shows the helper the screen** while it is open.
- **At Tier 3 and above,** the security tools on computers also record which sites and programs were used.

The real safeguard is trust in the helper, so choose the helper with care, tell the person all of this before they agree, and follow the [checks on the helper](methodology.md#checks-on-the-helper).

Microsoft's own list: [What information can your organization see](https://learn.microsoft.com/en-us/intune/intune-service/user-help/what-info-can-your-company-see-when-you-enroll-your-device-in-intune).

## For a small business

The same tenant pattern is simply the normal way to run a small business on Microsoft 365. The differences from the family case:

- Staff have **their own accounts and passwords**, with MFA. No background accounts.
- Company-owned laptops are **Entra joined**, ideally through Windows Autopilot.
- Personal phones that only read work email can use **app protection policies** instead of full management. See [app protection policies](https://learn.microsoft.com/en-us/intune/intune-service/apps/app-protection-policy).
- **Conditional Access** enforces the rules: no healthy device, no access to company data.
- Email gets **Defender for Office 365** and the domain gets SPF, DKIM, and DMARC.

Start with Microsoft's own guided setup: [Microsoft 365 Business Premium security](https://learn.microsoft.com/en-us/microsoft-365/business-premium/).

## Honest limits

- **Licensing.** These are commercial products licensed per user. Read the current product terms for your situation, and note that this repository does not give licensing advice.
- **Effort.** Expect a day of setup, a half-day dry run, and about 30 minutes a week afterward. See [ongoing operations](../playbooks/ongoing-operations.md).
- **A reset is required** to fully manage an Android phone. Back up first, using the [managed enrollment playbook](../playbooks/managed-enrollment.md).
- **It does not stop a phone call.** A managed phone still rings. The [family verification pack](scenarios.md#family-verification-pack) and training matter at every tier.
- **Stopping is possible.** See [ending management](../playbooks/managed-enrollment.md#ending-management).
- **iPhones** can be enrolled in Intune too, but supervising a personal iPhone needs Apple Business (formerly Apple Business Manager), which is for registered organizations. See [alternatives](alternatives.md#iphone-households).

## Next steps

1. Run the [device health check](../playbooks/device-health-check.md).
2. Build the [app allow-list](../playbooks/app-allowlist.md).
3. Do the [dry run](../playbooks/dry-run.md) on your own spare devices.
4. Follow the [managed enrollment playbook](../playbooks/managed-enrollment.md).
5. Settle into [ongoing operations](../playbooks/ongoing-operations.md).
6. Measure the tenant against the [CISA SCuBA baselines and the Purview Data Protection Baseline](security-baselines.md#cloud-and-microsoft-365), set up [sensitivity labels and data loss prevention](sensitive-data-storage.md) for the files that matter, and write the [disaster recovery runbooks](disaster-recovery.md), including emergency access accounts.
See also [hardening devices, with and without a management tool](device-hardening.md), which explains security baselines, configuration drift, and Conditional Access, with a candid note on what running the Microsoft security stack is like. For response and recovery features, see [getting full value from Intune and Defender](intune-defender-value.md).

Back to the [README](../README.md).
