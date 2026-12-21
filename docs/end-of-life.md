# End-of-life software and devices

![When a device stops getting fixes, and the ways to keep using it safely or let it go.](../assets/headers/docs-end-of-life.svg)

Every operating system, app, phone, and router eventually stops getting security fixes. After that date, "Weaknesses found in unsupported products will remain unpatched." [UK NCSC](https://www.ncsc.gov.uk/collection/device-security-guidance/managing-deployed-devices/obsolete-products). The device keeps working, which is what makes it easy to forget. This page shows how to spot it and the options, from cheapest to most drastic, when replacing it is not possible yet.

Not sure what a word means? See the [glossary](glossary.md).

Checked December 2026. Support dates change, so check the linked pages before you rely on one.

## Why it matters

- The US CISA lists using unsupported or end-of-life software as a "bad practice" for critical services. [CISA](https://www.cisa.gov/stopransomware/bad-practices). The same logic applies at home, with lower stakes.
- Apps can leave before the system does. Chrome, for example, now needs macOS 13 or later on a Mac. [Google](https://support.google.com/chrome/a/answer/7100626).

## Dates worth knowing

| Product | Status | Source |
| --- | --- | --- |
| Windows 10 | Support ended October 14, 2025. Home users can get security updates until October 12, 2027 through Extended Security Updates: free if you sync your PC settings with Windows Backup, or for 1,000 Microsoft Rewards points, or $30. Terms differ in the European Economic Area | [Microsoft ESU](https://www.microsoft.com/windows/extended-security-updates), [Microsoft](https://learn.microsoft.com/en-us/microsoft-365-apps/end-of-support/windows-10-support) |
| Microsoft 365 apps on Windows 10 | Security updates until October 10, 2028 | [Microsoft](https://learn.microsoft.com/en-us/microsoft-365-apps/end-of-support/windows-10-support) |
| Chrome on Mac | Needs macOS 13 Ventura or later | [Google](https://support.google.com/chrome/a/answer/7100626) |
| iPhone, iPad, Mac | Apple publishes no end dates. It warns that "not all known security issues are addressed in previous versions", so only the latest system is fully patched | [Apple](https://support.apple.com/guide/deployment/about-software-updates-depc4c80847a/web) |
| Google Pixel 8 and later | "7 years of OS and security updates" from launch | [Google](https://support.google.com/pixelphone/answer/4457705) |
| Samsung Galaxy S24 and later flagships | Seven generations of system upgrades, as Samsung announced. It varies by model and market | [9to5Google](https://9to5google.com/2024/01/17/samsung-galaxy-s24-android-updates-policy/) |
| Routers, cameras, smart TVs | Many makers publish nothing. Look up your model on the maker's site | [Home network](home-network.md) |

On Windows, check yours in [Windows lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/windows-11-home-and-pro). On a phone, look in Settings for the security update date: older than a few months, with no update offered, means trouble.

## Options, from easiest to most drastic

### 1. Update or upgrade if you can

Most "old" devices just need the newer version. A Windows 10 PC that meets the requirements can move to Windows 11. See [Windows](platforms/windows.md).

### 2. Buy time with extended updates

Windows 10's Extended Security Updates, above, keep a PC patched while you plan. That buys time, not a future.

### 3. Change the operating system

An old PC with sound hardware can get years more of fixes on a different system:

| Option | Support | Best for |
| --- | --- | --- |
| [ChromeOS Flex](https://chromeos.google/products/chromeos-flex/) | Free, automatic updates. Officially supported only on certified models, each with its own end year | A non-technical person who mainly uses a browser |
| [Linux Mint](https://linuxmint.com/download_all.php) | The 22.x releases are "supported until April 2029" | Someone used to Windows who wants a familiar layout |
| [Ubuntu LTS](https://ubuntu.com/about/release-cycle) | "5 years of standard security maintenance", longer with Ubuntu Pro, which is "free for personal use on up to five machines" | A helper comfortable with Linux |

Back up first, and check that the programs you need have a version or an alternative. The [Linux guide](platforms/linux.md) covers set-up and the safety basics.

### 4. Shrink what the device does

If it must stay as it is, give it less to lose:

- **No email, banking, shopping, or password manager on it.** Do those on a supported device.
- Use a browser that is still supported on it, or none at all.
- Sign in as a standard user, not an administrator. See [device hardening](device-hardening.md).
- Remove programs and accounts it no longer needs.

### 5. Isolate it on the network

The NCSC advises to "Treat obsolete systems as unmanaged or untrusted" and to separate them, "zoning the network" to "reduce the ability for malware to spread". [NCSC](https://www.ncsc.gov.uk/collection/device-security-guidance/managing-deployed-devices/obsolete-products).

- Put it on the guest network, or a separate network with rules, so it cannot reach your other devices. See [home network](home-network.md).
- Block it from the internet entirely if it does not need it. Many old devices (a scanner PC, a music library, a machine running one old program) do not.
- Never open a port to it from the internet. If you must reach it remotely, see [zero trust networking](zero-trust.md).

### 6. Air gap it

An air gap means the device is not connected to any network at all. NIST defines it as an interface between two systems where "they are not connected physically". [NIST](https://csrc.nist.gov/glossary/term/air_gap).

This is the strongest option for a device that runs one old program, controls a machine, or holds an archive you rarely touch. The NCSC says: "If you can, use network air gaps." [NCSC](https://www.ncsc.gov.uk/collection/device-security-guidance/managing-deployed-devices/obsolete-products).

The weak point is whatever you carry across. ESET studied tools built to cross air gaps and found that all of them used "weaponized USB drives". [ESET](https://www.eset.com/blog/en/research/jumping-air-gap-15-years-nation-state-effort). Those were nation-state tools, but the lesson holds at home:

1. Use one USB drive for that device only, and label it.
2. Scan files on a supported, protected computer before carrying them over.
3. Turn off Wi-Fi and Bluetooth on the device, and unplug the network cable. Taping over a network port is a cheap reminder.
4. Carry data out, not programs in, wherever you can.

### 7. Retire it

When none of the above fits, replace it. Wipe it first. See [physical security](physical-security.md) and [backups](backups.md) for keeping what matters.

## Jailbreaking and rooting phones: research carefully first

Jailbreaking (iPhone) and rooting (Android) remove the maker's locks so you can run anything. People do it to keep an old phone useful, to remove bloat, or for control. It can be done safely by people who know exactly what they are doing. For most people it trades one risk for several:

- **It removes protections on purpose.** Apple says jailbreaking "eliminates security layers designed to protect your personal information", and warns of crashes, battery drain, and a phone that may become "permanently inoperable" after a future update. Apple may deny service. [Apple](https://support.apple.com/en-us/HT201954).
- **It opens a path for attack code.** NIST's mobile threat catalog lists using an unlocked bootloader "to gain root access" and "to launch attack code". [NIST](https://pages.nist.gov/mobile-threat-catalogue/stack-threats/STA-15.html). Android phones ship locked so attackers cannot install "a new system or boot image". [Android](https://source.android.com/docs/core/architecture/bootloader/locking_unlocking).
- **The tools themselves are a lure.** In 2019 Cisco Talos found a fake jailbreak site that tried "to install malicious profile onto the end-user device" and used it for click fraud. [Cisco Talos](https://blog.talosintelligence.com/checkrain-click-fraud/).
- **Banking and payment apps may refuse to run.** Apps can check whether a device is "untrustworthy" and respond. [Google Play Integrity](https://developer.android.com/google/play/integrity/overview). Some banks block rooted and jailbroken phones outright, because such a device "is more susceptible to malware infection". [CIMB Bank](https://cimb.com.my/en/business/help-and-support/faq/faq-bizchannel-cimb/mobile-app/software-hardware-requirements/why-cant-rooted-or-jailbroken-devices-access-mobile-app.html).
- **Updates may stop.** You may need to choose between staying jailbroken and taking the next security fix.

If you are considering it:

1. **Research the exact tool, your exact model, and your exact system version** from the project's own site and long-running community sources, never from an ad, a video description, or a site that asks you to install a profile or pay.
2. **Never do it on the phone you bank on,** sign in to work on, or use for two-step codes.
3. **Back up first** and expect to wipe the phone.
4. **Prefer a maintained alternative system** over a jailbreak where one exists. In this guide's view, for an old Android phone, a reputable community system that is still updated is usually safer than a rooted, unpatched stock one. Check that it supports your exact model.

Often the better answer for an old phone is to retire it from daily use: keep it offline as a music player or a camera, or recycle it.

## For helpers

- Keep a list of every device in the family with its end-of-support date, and check it once a year.
- Plan replacements a year ahead, so a deadline does not force a rushed purchase.
- An old device that must stay gets the guest network, a standard user, and no banking. Write that down next to it.

See also: [device hardening](device-hardening.md), [home network](home-network.md), [Linux guide](platforms/linux.md), [Windows guide](platforms/windows.md), and [zero trust networking](zero-trust.md).

Back to the [README](../README.md).
