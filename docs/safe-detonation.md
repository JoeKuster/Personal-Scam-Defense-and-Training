# Opening suspicious links and files safely

![Use a throwaway sandbox, a virtual machine snapshot, or an online scanner to look at a suspicious link or file without risking your real computer.](../assets/headers/docs-safe-detonation.svg)

Checked December 2026.

"Detonation" means opening a suspicious link or file somewhere disposable, so that if it is malicious, it harms nothing that matters. Email security products do this automatically: Microsoft Safe Attachments "uses a virtual environment to check attachments in email messages ... (a process known as detonation)". [Microsoft](https://learn.microsoft.com/defender-office-365/safe-attachments-about). This page shows how a helper or small business can do it by hand.

**Most people should not do this at all.** The safest choice for an unexpected link or attachment is to delete it, and to reach the sender or company another way. This page is for helpers who need to know what a message does, for example to warn others or to check whether a family member's click was harmful. See [phishing triage](phishing-triage.md) first.

## Choose the right tool

| Tool | Best for | Cost | Main caution |
| --- | --- | --- | --- |
| Online URL scanner (urlscan.io, Google Safe Browsing site status) | Seeing where a link goes and what the page looks like, without visiting it | Free | Scans may be visible to others. Never scan a link with personal data in it |
| Online file scanner (VirusTotal) | Checking whether antivirus engines know a file or link is bad | Free | Uploaded files can be shared with security companies. Never upload private documents |
| Online sandbox (ANY.RUN, Hybrid Analysis) | Watching what a file does when it runs | Free community tiers, with paid private analysis | Free submissions are usually public |
| Windows Sandbox | Opening a link or document on your own PC, in a throwaway desktop | Included with Windows Pro, Enterprise, and Education | Network is on by default. Not available on Windows Home |
| Virtual machine with snapshots (Hyper-V, VirtualBox) | Repeated testing, or a different operating system | Free | Takes setup. Keep it separate from your real files and accounts |

## Online scanners: privacy first

These services are useful, but treat everything you submit as potentially public.

- **urlscan.io** loads a submitted address in a browser on its servers and records what the page does. Scans can be public, unlisted, or private. Its FAQ says to use public only when "There is no PII or confidential data in the URL", and its blog acknowledges "non-public information is being scanned". [urlscan.io](https://docs.urlscan.io/pages/faq), [urlscan.io](https://urlscan.io/blog/2022/07/27/scan-visibility-best-practices/).
- **VirusTotal** "inspects items with over 70 antivirus scanners and URL/domain blocklisting services", and "The contents of submitted files or pages may also be shared with premium VirusTotal customers". [VirusTotal](https://docs.virustotal.com/docs/how-it-works). Searching for a file's hash (its fingerprint) instead of uploading the file shares nothing new.
- **ANY.RUN** offers a free community plan with part of its features; private analysis needs a paid plan. [ANY.RUN](https://any.run/plans/). **Hybrid Analysis** is a free malware analysis service run by CrowdStrike. [Hybrid Analysis](https://www.hybrid-analysis.com/).
- **Google Safe Browsing site status** reports whether Google currently lists a site as unsafe. [Google](https://transparencyreport.google.com/safe-browsing/search).

A personalized link (for example one with your email address or an account number in it) identifies you to the attacker and to anyone who can see the scan. In this guide's view, remove those parts of the address before scanning, or do not scan it.

**A clean result does not prove a link or file is safe.** Scanners only know what they have seen before, and new phishing pages and malware often score clean for hours or days. Microsoft notes that "False positives or negatives can occasionally occur with any threat protection solution". [Microsoft](https://learn.microsoft.com/defender-xdr/m365d-autoir-report-false-positives-negatives).

## Windows Sandbox

Windows Sandbox is a lightweight, temporary desktop inside Windows. Microsoft describes it as "Disposable: Nothing persists on the device. Everything is discarded when the user closes the application." [Microsoft](https://learn.microsoft.com/windows/security/application-security/application-isolation/windows-sandbox/).

**Requirements:** Windows Pro, Enterprise, or Education (not Home), with hardware virtualization turned on.

**Turn it on:** Start > "Turn Windows features on or off" > tick **Windows Sandbox** > restart. Or, in an administrator terminal:

```powershell
dism /Online /Enable-Feature /FeatureName:Containers-DisposableClientVM /All
```

**Safer settings with a configuration file.** A `.wsb` file sets up the sandbox when you open it. Microsoft documents a setting to "Enable or disable network access within the sandbox", and read-only shared folders. [Microsoft](https://learn.microsoft.com/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-configure-using-wsb-file). Save this as `offline-viewer.wsb` to open a downloaded file with no network and no way to write back to your PC:

```xml
<Configuration>
  <Networking>Disable</Networking>
  <ClipboardRedirection>Disable</ClipboardRedirection>
  <MappedFolders>
    <MappedFolder>
      <HostFolder>C:\Quarantine</HostFolder>
      <SandboxFolder>C:\Users\WDAGUtilityAccount\Desktop\Quarantine</SandboxFolder>
      <ReadOnly>true</ReadOnly>
    </MappedFolder>
  </MappedFolders>
</Configuration>
```

To look at a **link**, you need the network on, so use the default sandbox (or a `.wsb` without the `Networking` line), and type nothing into any page you open.

**Rules for using it:**

1. Never sign in to a real account inside the sandbox. A fake sign-in page steals the password wherever you type it.
2. Do not copy anything back out unless you are sure it is safe. A folder shared with write access keeps its changes after the sandbox closes.
3. Close the sandbox when you are done. Everything inside is discarded.
4. In this guide's view, a sandbox with the network on still reaches your home network. Malware rarely targets other devices from inside one, but use a guest network if you test often.

## Virtual machines and snapshots

A virtual machine (VM) is a whole computer running in a window. A **snapshot** (Hyper-V calls it a **checkpoint**) saves its exact state, so you can wind it back after a test. Microsoft: "If you want to revert your virtual machine to a previous point-in-time, you can apply an existing checkpoint." [Microsoft](https://learn.microsoft.com/windows-server/virtualization/hyper-v/checkpoints).

A simple routine:

1. Build a VM with a fully updated operating system and a browser. Do not sign in to any of your real accounts in it.
2. Take a checkpoint named "clean".
3. Open the link or file, and watch what happens.
4. Apply the "clean" checkpoint to go back. In PowerShell: `Checkpoint-VM` creates one and `Restore-VMCheckpoint` reverts to it.

In this guide's view, a VM is better than Windows Sandbox for repeated testing, or for opening something meant for a Mac or Linux computer. Some malware detects that it is in a VM and behaves innocently, so nothing happening is not proof of safety.

## What to record

When you detonate something on purpose, write down what you saw: the final address after redirects, what the page asked for, any file it downloaded, and the time. Report it (see [reporting](reporting.md)), and warn anyone else who received it.

## Learn more

- [Microsoft: Windows Sandbox](https://learn.microsoft.com/windows/security/application-security/application-isolation/windows-sandbox/)
- [Microsoft: sample Windows Sandbox configuration](https://learn.microsoft.com/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-sample-configuration)
- [urlscan.io: scan visibility best practices](https://urlscan.io/blog/2022/07/27/scan-visibility-best-practices/)
- [VirusTotal: how it works](https://docs.virustotal.com/docs/how-it-works)

See also: [phishing triage](phishing-triage.md), [an AI firewall for messages](ai-firewall.md), and [cleaning up after malware](malware-recovery.md).

Back to the [README](../README.md).
