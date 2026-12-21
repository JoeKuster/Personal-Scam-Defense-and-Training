# The recovery toolkit

![Offline scans, second-opinion scanners, Safe Mode, built-in repair, rescue USB drives, and Hiren's BootCD PE: tools of the trade for fixing an infected or broken PC.](../assets/headers/docs-recovery-toolkit.svg)

Checked December 2026.

This page lists the tools helpers use to repair a corrupted or infected Windows PC, in the order this guide recommends trying them, with each tool's official getting-started guide. Decide first whether to clean or rebuild: see [cleaning up after malware](malware-recovery.md). For a password stealer, a backdoor, ransomware, or a scammer's remote-access tool, rebuild. For step-by-step help from an AI assistant, see [recovery prompts](../prompts/recovery-prompts.md).

**Golden rules for every tool here:**

1. **Download only from the maker's own site,** typed in yourself. Hiren's own FAQ says, for example: "Download Hiren's BootCD PE only from the Download page of this site." [Hiren's BootCD PE](https://www.hirensbootcd.org/faq/).
2. **Back up first** if the data matters and the PC still starts. Copy only documents and photos, not programs.
3. **Have the BitLocker recovery key ready** before using recovery options. Many of them ask for it. Find it in your Microsoft account or with your organization.
4. **Making a bootable USB erases it.** Use a spare stick of 8 GB or more.

## Step 1: Microsoft Defender Offline scan

Some malware hides while Windows is running. An offline scan restarts the PC into a separate, trusted environment and scans before that malware can load. It is free and built in to Windows 10 and 11. [Microsoft](https://learn.microsoft.com/defender-endpoint/microsoft-defender-offline).

1. **Save your work and close programs.** The PC will sign you out and restart.
2. Open **Windows Security** (search for it in Start).
3. Select **Virus & threat protection**, then **Scan options**.
4. Choose **Microsoft Defender Offline scan**, then **Scan now**. On some versions the option is called **Microsoft Defender Antivirus (offline scan)**, with a **Start an offline scan** button. [Microsoft Support](https://support.microsoft.com/en-us/windows/help-protect-my-pc-with-microsoft-defender-offline-9306d528-64bf-4668-5b80-ff533f183d6c).
5. Select **Scan**, and **Yes** at the permission prompt. You are signed out within about a minute.
6. Wait. "The Microsoft Defender Offline scan takes about 15 minutes to run. It will restart the endpoint when the scan is complete." [Microsoft](https://learn.microsoft.com/defender-endpoint/microsoft-defender-offline).
7. Sign in, and check the results in **Virus & threat protection > Protection history**.

**If it does not work:**

- **It needs an administrator account,** and it does not run on Windows on ARM devices. [Microsoft](https://learn.microsoft.com/defender-endpoint/microsoft-defender-offline).
- **It needs the Windows Recovery Environment turned on.** In an administrator terminal, `reagentc /info` shows its status, and `reagentc /enable` turns it on. [Microsoft](https://learn.microsoft.com/defender-endpoint/microsoft-defender-offline).
- **From PowerShell** (as administrator): `Start-MpWDOScan`. [Microsoft](https://learn.microsoft.com/powershell/module/defender/start-mpwdoscan).
- The old bootable Defender Offline USB is only for Windows 7 and 8.1. On Windows 10 and 11, use the built-in scan.

## Step 2: second-opinion scanners

A second scanner from a different company can catch what the first missed. Run one at a time, and do not install two real-time antivirus programs side by side. That last point is this guide's view.

| Tool | What it is | Cost | Source |
| --- | --- | --- | --- |
| Microsoft Safety Scanner | An on-demand scanner from Microsoft. "Safety Scanner expires 10 days after being downloaded" | Free | [Microsoft](https://learn.microsoft.com/defender-endpoint/safety-scanner-download) |
| Malwarebytes Free | "A cleanup tool that finds and removes infections already on your device". Real-time protection is paid | Free cleanup | [Malwarebytes](https://www.malwarebytes.com/mwb-download) |
| Emsisoft Emergency Kit | A portable scanner that runs without installing | "free for private use". Businesses need the Pro version | [Emsisoft](https://www.emsisoft.com/en/help/1702/getting-started/) |
| ESET Online Scanner | "a free, one-time malware scanner for a Windows PC" | Free | [ESET](https://www.eset.com/int/home/online-scanner/) |
| Trend Micro HouseCall | A free on-demand scanner for Windows | Free | [Trend Micro](https://www.trendmicro.com/en_us/forHome/products/housecall.html) |
| Kaspersky Virus Removal Tool and Rescue Disk | An on-demand scanner, and a bootable disk that "Detects and removes malware that blocks Windows" | Free. See the US note below | [Kaspersky](https://www.kaspersky.com/downloads/free-virus-removal-tool), [Kaspersky](https://support.kaspersky.com/utility) |

**US readers and Kaspersky:** since September 2024, the US Commerce Department has barred Kaspersky from providing signature updates in the US. [BIS](https://www.bis.gov/kaspersky). In this guide's view, US readers should use the other tools in this table.

**Retired tools to avoid,** because old copies circulating online no longer get updates:

- Norton Power Eraser: "discontinued on April 30, 2026". [Norton](https://support.norton.com/sp/en/gb/norton-download-install/current/solutions/kb20100824120155EN).
- ESET SysRescue Live: "reached its End of Life on September 29, 2023". [ESET](https://support-eol.eset.com/en/sysrescue_live_eol.html).
- Bitdefender Rescue CD: discontinued in July 2020. [Bitdefender](https://www.bitdefender.com/consumer/support/answer/32563).
- Trend Micro Rescue Disk: no longer available for download from April 2025. [Trend Micro](https://helpcenter.trendlife.com/en-us/article/TMKA-12905).

HitmanPro, now from Sophos, is a 30-day free trial, not a free tool. [Sophos](https://www.sophos.com/en-us/products/hitmanpro).

For online second opinions on a single file or link (VirusTotal, urlscan.io, URLhaus, and others), see [free tools](free-tools.md#check-a-suspicious-link-file-or-message) and [safe detonation](safe-detonation.md).

## Step 3: look for what starts automatically

Free Microsoft Sysinternals tools show what a scanner may not flag, such as a remote-access program a scammer installed.

- **Autoruns** lists everything set to start automatically. Its options can "enable signature verification and Virus Total hash and file submission", which checks each entry against VirusTotal. [Microsoft](https://learn.microsoft.com/sysinternals/downloads/autoruns).
- **Process Explorer** shows running programs in detail, and has VirusTotal checking built in. [Microsoft](https://learn.microsoft.com/sysinternals/downloads/process-explorer), [Microsoft](https://techcommunity.microsoft.com/blog/sysinternals-blog/updates-process-explorer-v16-0-psping-v2-01/726014).

Checking by hash sends only a file's fingerprint. Turning on file submission uploads the file itself, which shares it. See [VirusTotal's privacy note](safe-detonation.md#online-scanners-privacy-first).

## Step 4: Safe Mode

Safe Mode "starts Windows in a limited state", with only basic drivers and programs, which can stop malware or a bad driver loading. [Microsoft](https://support.microsoft.com/en-us/windows/start-your-pc-in-safe-mode-in-windows-92c27cff-db89-8644-1ce4-b3e5e56fe234).

1. Hold **Shift** and select **Restart** (from the Start menu or sign-in screen).
2. Choose **Troubleshoot > Advanced options > Startup Settings > Restart**.
3. Press **4** or **F4** for Safe Mode, or **5** for Safe Mode with networking.

Use it to uninstall an unwanted program, or to run a scanner that would not run normally.

## Step 5: built-in repair (Windows Recovery Environment)

The Windows Recovery Environment (WinRE) "can repair common causes of unbootable operating systems". It starts automatically after two failed starts, or from **Settings > System > Recovery > Advanced startup**. [Microsoft](https://learn.microsoft.com/windows-hardware/manufacture/desktop/windows-recovery-environment--windows-re--technical-reference). The options, from least to most drastic. [Microsoft](https://support.microsoft.com/en-us/help/12415):

| Option | What it does |
| --- | --- |
| Startup Repair | Fixes common problems that stop Windows starting |
| Uninstall updates | Removes the latest quality or feature update, if the problem started after one |
| System Restore | "rolls back system files and settings (but not personal files)" to an earlier restore point. In this guide's view, not a fix for malware, which may be in your files or restore points |
| Fix problems using Windows Update (Windows 11) | "reinstalls the current version without affecting your files, apps, or settings" |
| Reset this PC | Reinstalls Windows. "You can choose to keep your personal files or remove everything." For malware, remove everything |

**Repair system files** from an administrator terminal, in this order. [Microsoft](https://support.microsoft.com/en-us/topic/use-the-system-file-checker-tool-to-repair-missing-or-corrupted-system-files-79aa86cb-ca52-166a-92a3-966e85d4094e):

```powershell
DISM.exe /Online /Cleanup-image /Restorehealth
sfc /scannow
```

**Check the disk:** `chkdsk` "Checks the file system and file system metadata of a volume for logical and physical errors". Run on its own it only reports. `chkdsk C: /f` fixes errors, usually at the next restart. [Microsoft](https://learn.microsoft.com/windows-server/administration/windows-commands/chkdsk).

**Reset from the cloud:** when resetting, the cloud download option "downloads a fresh copy of Windows from the cloud", while local reinstall "uses the files already on your PC". [Microsoft](https://support.microsoft.com/en-us/help/4026602/). In this guide's view, choose cloud download after malware, so no files from the infected system are reused.

## Step 6: rescue USB drives

When Windows will not start at all, boot from a USB stick made on another, clean computer.

| Tool | Use it for | Cost | Getting started |
| --- | --- | --- | --- |
| Windows installation media (Media Creation Tool) | A clean reinstall of Windows 10 or 11, or reaching the repair options. Needs "a blank USB flash drive with at least 8GB of space" | Free download. A license is still needed | [Microsoft](https://www.microsoft.com/en-us/software-download/windows11) |
| Hiren's BootCD PE | "The free rescue disk for Windows PCs": a Windows PE desktop with a large set of repair, data recovery, and diagnostic tools. Needs a 64-bit PC with 4 GB of memory or more | Free. A few bundled tools have their own license terms | [Download](https://www.hirensbootcd.org/download/), [USB guide](https://www.hirensbootcd.org/usb-booting/), [guides](https://www.hirensbootcd.org/guides/), [FAQ](https://www.hirensbootcd.org/faq/) |
| Rufus | "a utility that helps format and create bootable USB flash drives" from a downloaded ISO file | Free, open source | [Rufus](https://rufus.ie/en/) |
| Ventoy | Puts several ISO files on one USB stick and lets you choose at start-up | Free, open source | [Ventoy](https://www.ventoy.net/en/index.html) |
| Kaspersky Rescue Disk | A bootable antivirus scan from outside Windows | Free. See the US note above | [Kaspersky](https://support.kaspersky.com/utility) |

**Getting started with Hiren's BootCD PE:**

1. On a clean PC, download the ISO from [hirensbootcd.org/download](https://www.hirensbootcd.org/download/) only, and compare the file's SHA-256 checksum with the one shown on that page. In PowerShell: `Get-FileHash .\HBCD_PE_x64.iso`.
2. Write it to a USB stick (8 GB or more, which will be erased) with Rufus, or copy it onto a Ventoy stick. The site's [USB guide](https://www.hirensbootcd.org/usb-booting/) shows the exact Rufus settings.
3. Start the problem PC from the USB stick, using its boot menu. The key (often F12, F11, or Esc) varies by maker: check the maker's support site.
4. Use its tools to copy files off, recover deleted files, or repair boot problems, following the site's [guides](https://www.hirensbootcd.org/guides/).

In this guide's view, a rescue environment like this is best for getting data off a PC that will not start, and for fixing boot problems. For an infection, copy your data off, then reinstall Windows rather than trusting a hand-cleaned system.

## When to stop and rebuild

Stop repairing and reinstall from clean media when any of these is true (this guide's view, based on the sources in [cleaning up after malware](malware-recovery.md)): the malware returns after removal, the detection was a password stealer, backdoor, ransomware, or remote-access tool, security settings keep switching themselves off, or you have spent more time repairing than a reinstall would take. With good backups, a rebuild is the easy option. See [what recovery looks like, with and without preparation](intune-defender-value.md#what-recovery-looks-like-with-and-without-preparation).

## Learn more

- [Microsoft: recovery options in Windows](https://support.microsoft.com/en-us/help/12415)
- [Microsoft: Microsoft Defender Offline](https://learn.microsoft.com/defender-endpoint/microsoft-defender-offline)
- [Hiren's BootCD PE guides](https://www.hirensbootcd.org/guides/)
- [NIST SP 800-83r1: malware incident prevention and handling](https://csrc.nist.gov/pubs/sp/800/83/r1/final)

See also: [cleaning up after malware](malware-recovery.md), [finding when the attacker landed](incident-timeline.md), [recovery prompts](../prompts/recovery-prompts.md), and [backups](backups.md).

Back to the [README](../README.md).
