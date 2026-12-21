# Getting full value from Intune and Defender

![Isolate a device remotely, investigate it, and rebuild it in an hour instead of a weekend: what Intune and Defender already pay for.](../assets/headers/docs-intune-defender-value.svg)

Checked December 2026.

Many small businesses and managed families already pay for Microsoft Intune and a Defender product, usually through Microsoft 365 Business Premium, and use a fraction of it. This page lists the features that matter most when something goes wrong, what each one needs, and how preparation turns a bad day into a minor annoyance. For setting up the tenant, see the [Microsoft tenant example](microsoft-tenant-example.md) and [Tier 3](tier-3-small-business.md).

## Which license gives you what

Microsoft 365 Business Premium "includes Defender for Business and more capabilities". [Microsoft](https://learn.microsoft.com/defender-business/mdb-faq). Defender for Business "includes the features of Defender for Endpoint Plan 1, some features from Defender for Endpoint Plan 2". [Microsoft](https://learn.microsoft.com/defender-business/mdb-overview#how-does-defender-for-business-compare-to-microsoft-defender-for-endpoint). It is limited to 300 users, has no advanced hunting, and servers need an add-on. The table marks what each plan includes as of this check. Licensing changes often, so confirm on the linked page before you rely on a row.

| Feature | Defender for Business (Business Premium) | Defender for Endpoint P1 | Defender for Endpoint P2 | Source |
| --- | --- | --- | --- | --- |
| Isolate a device from the network | Yes | Yes | Yes | [Microsoft](https://learn.microsoft.com/defender-endpoint/respond-machine-alerts#isolate-devices-from-the-network) |
| Run an antivirus scan remotely | Yes | Yes | Yes | [Microsoft](https://learn.microsoft.com/defender-endpoint/respond-machine-alerts) |
| Live response (remote shell, collect files, run a script) | Yes | No | Yes | [Microsoft](https://learn.microsoft.com/defender-business/mdb-review-remediation-actions), [Microsoft](https://learn.microsoft.com/defender-endpoint/live-response) |
| Collect investigation package, restrict app execution | No | No | Yes | [Microsoft](https://learn.microsoft.com/defender-endpoint/respond-machine-alerts) |
| Automated investigation and remediation | Yes | No | Yes | [Microsoft](https://learn.microsoft.com/defender-business/mdb-overview#how-does-defender-for-business-compare-to-microsoft-defender-for-endpoint) |
| Vulnerability management dashboard | Yes (core) | No | Yes | [Microsoft](https://learn.microsoft.com/defender-business/mdb-view-tvm-dashboard) |
| Safe Links and Safe Attachments (email) | Yes, through Defender for Office 365 Plan 1 | Separate product | Separate product | [Microsoft](https://learn.microsoft.com/office365/servicedescriptions/office-365-advanced-threat-protection-service-description) |
| Attack simulation training (phishing drills) | Needs the Defender for Office 365 Plan 2 add-on | Separate product | Separate product | [Microsoft](https://learn.microsoft.com/defender-office-365/attack-simulation-training-get-started) |

## Prevent: turn on what you already own

| Feature | What it does | Source |
| --- | --- | --- |
| Tamper protection | Makes it harder for malware, or a scammer on the phone, to switch off Defender. It "helps protect important security settings from being disabled or changed" | [Microsoft](https://learn.microsoft.com/defender-endpoint/tamper-protection-overview) |
| Attack surface reduction rules | Blocks behaviors malware relies on, such as Office apps starting other programs | [Microsoft](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-overview) |
| Network protection | Blocks connections to known malicious sites from any app, not just the browser | [Microsoft](https://learn.microsoft.com/defender-endpoint/network-protection) |
| Web content filtering | Blocks categories of sites. Defender for Business applies one policy to all users | [Microsoft](https://learn.microsoft.com/defender-endpoint/web-content-filtering) |
| Safe Links and Safe Attachments | Checks links at the time of click, and opens attachments in a virtual environment before delivery, a process Microsoft calls detonation | [Microsoft](https://learn.microsoft.com/defender-office-365/safe-links-about), [Microsoft](https://learn.microsoft.com/defender-office-365/safe-attachments-about) |
| External sender tag and first contact tip | Marks mail from outside the organization, and warns "You don't often get email from" a new sender. Works without Defender for Office 365 | [Microsoft](https://learn.microsoft.com/powershell/module/exchangepowershell/set-externalinoutlook), [Microsoft](https://learn.microsoft.com/defender-office-365/anti-phishing-policies-about#first-contact-safety-tip) |
| Require a compliant device | Conditional Access lets only managed, healthy devices sign in, so a stolen password alone is not enough | [Microsoft](https://learn.microsoft.com/entra/identity/conditional-access/policy-all-users-device-compliance) |
| Windows LAPS | A unique, rotating local admin password per device, stored in Entra ID | [Microsoft](https://learn.microsoft.com/intune/device-security/laps/overview) |
| BitLocker with key escrow | Recovery keys are "automatically backed up to Microsoft Entra ID", so a reset or a lost laptop never strands you | [Microsoft](https://learn.microsoft.com/intune/device-configuration/endpoint-security/encrypt-bitlocker-windows) |
| OneDrive Known Folder Move | Silently moves Desktop, Documents, and Pictures into OneDrive, so a wipe does not lose them | [Microsoft](https://learn.microsoft.com/sharepoint/redirect-known-folders) |

OneDrive is sync, not a full backup: a deletion or encryption also syncs. Keep a separate backup as well. See [backups](backups.md).

## Respond: isolate, investigate, repair remotely

When Defender raises a serious alert on a device you cannot reach in person, this is the order this guide recommends:

1. **Isolate the device.** In the Microsoft Defender portal, open the device and choose **Isolate device**. Isolation "disconnects the compromised device from the network while retaining connectivity to the Defender for Endpoint service". [Microsoft](https://learn.microsoft.com/defender-endpoint/respond-machine-alerts#isolate-devices-from-the-network). Selective isolation can leave Outlook and Teams working so you can still talk to the user. Isolation lifts automatically after 7 days.
2. **Revoke the user's sessions** and reset the password if anything suggests a stolen sign-in. See [recovering an account after phishing](account-compromise-recovery.md).
3. **Run a full antivirus scan** from the portal or Intune (Quick Scan, Full Scan, and update security intelligence are Intune remote actions). [Microsoft](https://learn.microsoft.com/intune/device-management/actions/).
4. **Investigate with live response** (Defender for Business or P2): open a remote shell, collect suspicious files, list running processes, and run approved scripts. [Microsoft](https://learn.microsoft.com/defender-endpoint/live-response). Use the device timeline to find when it started. See [finding when the attacker landed](incident-timeline.md).
5. **Run an offline scan if malware keeps returning.** Microsoft Defender Offline scans before Windows starts. [Microsoft](https://learn.microsoft.com/defender-endpoint/microsoft-defender-offline). Intune has no button for it, but the `Start-MpWDOScan` PowerShell command can be run through live response or an Intune script. This guide has not tested that route on every Windows version, so confirm it on one device first.
6. **Decide: clean or rebuild.** For a password stealer, backdoor, or ransomware, rebuild. See [cleaning up after malware](malware-recovery.md).
7. **Release isolation** only after the device is clean or rebuilt.

## Rebuild: reset without losing a day

| Action | What it keeps | What it removes | Source |
| --- | --- | --- | --- |
| Autopilot Reset | Entra join, Intune enrollment, Wi-Fi | Personal files, apps, and settings. Entra-joined devices only | [Microsoft](https://learn.microsoft.com/autopilot/windows-autopilot-reset) |
| Wipe | Optionally the enrollment state and user account. Otherwise a full factory reset | Everything else | [Microsoft](https://learn.microsoft.com/intune/device-management/actions/wipe) |
| Fresh Start | User data, optionally | Apps, including preinstalled maker apps | [Microsoft](https://learn.microsoft.com/intune/device-management/actions/fresh-start) |

Microsoft warns that the protected wipe option ("continue even if power is lost") can leave a device unable to start. [Microsoft](https://learn.microsoft.com/intune/device-management/actions/wipe). Use the plain wipe unless you need it.

## What recovery looks like, with and without preparation

The same infected laptop, two ways. The times are this guide's rough estimates for one device, not measurements.

| Step | Without preparation | With backups, OneDrive Known Folder Move, Intune, and Autopilot |
| --- | --- | --- |
| Contain | Someone drives over and pulls the network cable | Isolate the device from the Defender portal, from anywhere |
| Save the files | Copy files off a possibly infected disk by hand, and hope the infection does not come with them. NCSC warns rescuing data from an infected device "runs the risk of carrying the infection through". [NCSC](https://www.ncsc.gov.uk/section/respond-recover/sole-infected-devices) | Already in OneDrive and in a separate backup. Nothing to copy |
| Find the keys | Search for the BitLocker recovery key | BitLocker key in Entra ID |
| Reinstall | Make a USB installer, reinstall Windows, then each app by hand, hunting for installers and license keys | Wipe or Autopilot Reset from Intune. Apps and policies install themselves |
| Settings | Reconfigure printers, Wi-Fi, security settings, browser, and backup from memory | Intune reapplies them |
| Result | A day or a weekend, and some data lost: NCSC notes you lose "any data that wasn't backed up" | About an hour or two, mostly waiting, with nothing lost |
| The temptation | Because a rebuild is painful, people try to clean in place and keep an infected machine | Because a rebuild is cheap, you rebuild whenever in doubt |

That last row is the real benefit. Preparation does not just save time. It removes the reason to take a risk.

## Train: practice before the real thing

- **Attack simulation training** sends safe practice phishing to staff and assigns short training to people who click. It needs Microsoft 365 E5 or Defender for Office 365 Plan 2. Business Premium does not include it, but a 90-day trial is available. [Microsoft](https://learn.microsoft.com/defender-office-365/attack-simulation-training-get-started).
- Without it, use the free exercises in [phishing triage](phishing-triage.md#test-yourself) and the [tabletop exercises](tabletop-exercises.md).

## A monthly checklist

1. Review open Defender alerts and incidents, and the vulnerability dashboard.
2. Confirm every device is compliant and checking in to Intune. See [ongoing operations](../playbooks/ongoing-operations.md).
3. Spot-check that Known Folder Move is on, and that one file restores from backup.
4. Confirm BitLocker keys and LAPS passwords are escrowed for new devices.
5. Twice a year, rehearse isolating and resetting a test device.

## Learn more

- [Microsoft Defender for Business documentation](https://learn.microsoft.com/defender-business/mdb-overview)
- [Take response actions on a device](https://learn.microsoft.com/defender-endpoint/respond-machine-alerts)
- [Intune remote device actions](https://learn.microsoft.com/intune/device-management/actions/)
- [Windows Autopilot Reset](https://learn.microsoft.com/autopilot/windows-autopilot-reset)

See also: [managed enrollment](../playbooks/managed-enrollment.md), [security baselines](security-baselines.md), [finding when the attacker landed](incident-timeline.md), and [cleaning up after malware](malware-recovery.md).

Back to the [README](../README.md).
