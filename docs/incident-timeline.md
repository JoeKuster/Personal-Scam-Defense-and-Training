# Finding when the attacker landed

![Basic forensics for families and small businesses: find the first sign of the attacker, so you know which backup is clean.](../assets/headers/docs-incident-timeline.svg)

Checked December 2026.

To restore a device or account safely, you need a backup from **before** the attacker arrived. NCSC's advice is to restore from a "'last known' good backup". [NCSC](https://www.ncsc.gov.uk/section/respond-recover/sole-infected-devices). CISA warns to "Confirm the integrity of any clean images/software prior to use, to avoid the risk of re-infection". [CISA](https://www.cisa.gov/eviction-strategies-tool/info-countermeasures/CM0027). This page shows how to estimate that date with free tools. It is basic forensics for a household or small business, not a court-ready investigation. If the incident involves a crime, an insurer, or a regulator, preserve evidence and call a professional first. See [business incident response](../playbooks/business-incident-response.md).

## The idea in one paragraph

The first thing you noticed is rarely the first thing that happened. Work backward: start from the alert or the strange event, then look for the earliest related clue in each place below. The oldest clue you find is your estimated landing time. Restore from a backup made before it, with a margin. In this guide's view, a margin of at least a few days is sensible, because the earliest clue you find is often not the earliest thing the attacker did.

## Before you start

1. **Contain first.** Disconnect the device from the network, or isolate it remotely with Defender. See [Intune and Defender](intune-defender-value.md#respond-isolate-investigate-repair-remotely).
2. **Do not wipe yet** if you can avoid it. The evidence is on the device.
3. **Write things down as you go:** times, what you saw, and what you changed. Use one time zone throughout. In this guide's view, a simple timeline in a spreadsheet is enough.
4. **Work from a clean device** when you sign in to accounts to check their logs.

## Where the clues are

| Place | What it can show | How far back | Source |
| --- | --- | --- | --- |
| Antivirus history (Windows Security > Virus and threat protection > Protection history) | When malware was first detected, and what was done | Varies with log size | [Microsoft](https://learn.microsoft.com/defender-endpoint/troubleshoot-microsoft-defender-antivirus) |
| Windows Event Viewer: Microsoft > Windows > Windows Defender > Operational | Event 1116 (malware detected) and 1117 (action taken) | Varies with log size | [Microsoft](https://learn.microsoft.com/defender-endpoint/troubleshoot-microsoft-defender-antivirus) |
| Windows Event Viewer: System log | Event 7045, "A service was installed in the system". Malware often installs itself as a service | Varies with log size | [Microsoft](https://learn.microsoft.com/troubleshoot/windows-server/performance/troubleshoot-unexpected-reboots-system-event-logs) |
| Windows Event Viewer: Security log | 4624 (sign-in), 4688 (program started), 4698 (scheduled task created), 4697 (service installed). Some need auditing turned on first | Varies with log size | [Microsoft](https://learn.microsoft.com/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor) |
| Autoruns (free, Microsoft Sysinternals) | Everything set to start automatically, with the file's date and signer | Current state | [Microsoft](https://learn.microsoft.com/sysinternals/downloads/autoruns) |
| Browser history and downloads | The download, the fake page, or the "paste this" site | Browser settings | This guide's view |
| Installed programs (Settings > Apps, sort by install date) | Remote-access tools or apps you did not choose | Current state | This guide's view |
| Email: the message and your Sent and Deleted Items | When the lure arrived and when you clicked or replied | Mailbox retention | This guide's view |
| Account sign-in history | The first sign-in you did not make | 28 to 30 days for Google and Microsoft personal accounts | [Recovering an account](account-compromise-recovery.md#where-to-find-the-logs) |
| Defender device timeline (business) | Processes, network connections, file and registry changes for one device | 30 days shown by default; Defender for Endpoint keeps data up to 180 days | [Microsoft](https://learn.microsoft.com/defender-endpoint/investigate-machines#investigate-device-timeline), [Microsoft](https://learn.microsoft.com/defender-endpoint/data-storage-privacy#data-retention) |
| Microsoft 365 audit log and Entra sign-in logs (business) | Rule changes, forwarding, consent, and sign-ins | 180 days audit by default; sign-ins 7 or 30 days | [Recovering an account](account-compromise-recovery.md#where-to-find-the-logs) |

Microsoft notes that command-line details for event 4688 are off by default. [Microsoft](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/component-updates/command-line-process-auditing). If you want these logs to help next time, turn on auditing before an incident, or use Defender, which records this for you.

## A worked example

A family member says their browser keeps opening pages they did not choose, and their bank emailed about a new device.

1. **Antivirus history:** a password stealer was quarantined on 12 November.
2. **Browser downloads:** a "free PDF editor" installer from a search advert, downloaded on 9 November.
3. **Autoruns:** a scheduled task with a random name, file date 9 November.
4. **Email account sign-in history:** first unfamiliar sign-in on 10 November.
5. **Estimated landing time:** 9 November. The antivirus caught a later stage on 12 November, three days after the attacker landed.
6. **Decision:** a password stealer means rebuild, not clean. See [cleaning up after malware](malware-recovery.md). Restore files from a backup made before 9 November, with a margin: this guide would choose one from 6 November or earlier. Change every password saved in the browser, from a clean device.

## Restore or rebuild: using the date

- **Files:** restore from a backup made before the landing date. Scan restored files before you open them.
- **Whole system image:** prefer a fresh reinstall to restoring an old image, because an image can carry the infection if your date is wrong. This guide's view is that only an image you are confident predates the attack is worth restoring.
- **Accounts:** everything since the landing date may have been seen. Treat passwords, cookies, and saved cards in the browser from that date on as stolen.
- **If you cannot find a date:** assume the worst, rebuild, and restore only data files, not programs.

## Offline scanning

Some malware hides from antivirus while Windows is running. An offline scan starts the computer in a separate, trusted environment and scans before the malware can load. Microsoft Defender Offline runs "with one click directly from the Windows Security app". [Microsoft](https://learn.microsoft.com/defender-endpoint/microsoft-defender-offline). Choose **Virus and threat protection > Scan options > Microsoft Defender Offline scan**. The computer restarts, and the scan takes about 15 minutes. Use it when malware returns after removal, or before you trust a device to copy files from. Step-by-step instructions are in the [recovery toolkit](recovery-toolkit.md#step-1-microsoft-defender-offline-scan).

## Preparation is the real forensics

If you have good backups, automatic sign-in to a managed laptop, and files in OneDrive, the exact landing date matters much less: you rebuild, and restore data from before the incident. See [what recovery looks like, with and without preparation](intune-defender-value.md#what-recovery-looks-like-with-and-without-preparation) and [backups](backups.md).

## Learn more

- [NIST SP 800-61r3: incident response recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [NIST SP 800-83r1: guide to malware incident prevention and handling](https://csrc.nist.gov/pubs/sp/800/83/r1/final)
- [Microsoft: investigate a device in Defender](https://learn.microsoft.com/defender-endpoint/investigate-machines)
- [Microsoft: events to monitor](https://learn.microsoft.com/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor)

See also: [cleaning up after malware](malware-recovery.md), [recovering an account after phishing](account-compromise-recovery.md), and [disaster recovery](disaster-recovery.md).

Back to the [README](../README.md).
