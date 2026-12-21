# Recovery prompts

![Prompts for an AI assistant to guide you, step by step, through recovering an infected or broken computer.](../assets/headers/prompts-recovery-prompts.svg)

Checked December 2026.

These prompts turn an AI assistant into a calm, patient guide while you work on an infected or broken computer. Read these rules first:

1. **Use the assistant on a different, clean device,** such as your phone. Do not sign in to accounts on the infected computer.
2. **Never paste passwords, recovery keys, codes, or account numbers.** Describe what you see instead.
3. **Never run a command you do not understand** just because an AI suggested it. Ask it to explain each command first, and compare it with the official guide linked in [the recovery toolkit](../docs/recovery-toolkit.md). AI can be wrong.
4. **Download tools only from the maker's own site.** Ask the assistant for the official site name, then type it yourself. Never use a download link from a search advert.
5. **If money was taken or accounts were changed,** call your bank and follow [if you were scammed](../docs/if-you-were-scammed.md) first. The computer can wait.

## Guide me through the whole recovery

```text
Act as a patient computer recovery guide. I think my computer is infected. I am working from a different device, and I am a [beginner / confident user / IT helper].
The computer: [Windows 11 / Windows 10 / Mac / Chromebook], about [age] years old.
What happened: [the alert text, the pop-up, what I clicked or installed, whether anyone had remote access, and when].
What I have: [backups yes or no, where], [a USB stick of 16 GB or more yes or no], [another working computer yes or no].

Guide me one step at a time. Wait for me to say "done" or describe what I see before giving the next step.
Follow this order: contain (disconnect from the internet), protect money and accounts from a clean device, decide whether to clean or rebuild, scan or rebuild, restore data, then check for return.
Use the three outcomes from my guide: caught and contained; infected but cleanable; time to factory reset. Tell me which one you think I am in, and why, and what would change your mind.
Prefer built-in Microsoft or Apple tools. For every command, explain what it does and whether it changes anything before I run it.
If anything suggests a password stealer, a backdoor, ransomware, or a remote-access tool a scammer installed, tell me to rebuild rather than clean.
```

## Explain this alert

```text
My antivirus showed this alert. I have removed any personal details.
Alert text, exactly: [paste]
Where it appeared: [Windows Security / Defender for Business / another product]
What I was doing: [opening an email attachment / installing a program / browsing]

Explain in plain words: what kind of threat the name suggests (using Microsoft's naming, for example Trojan, PWS, Backdoor, Adware, PUA), what the action taken means (blocked, quarantined, removed, allowed), and which of the three outcomes (caught and contained, cleanable, factory reset) it points to. Tell me what to check next.
```

## Walk me through a Microsoft Defender Offline scan

```text
Walk me through running a Microsoft Defender Offline scan on Windows [10 / 11], one step at a time, using only the Windows Security app. Tell me what I will see at each step, how long it takes, what to do if the option is greyed out or missing, and where to find the results afterward. Remind me to save my work first. Do not suggest third-party tools unless I ask.
```

## Should I clean or rebuild?

```text
Help me decide whether to clean this computer or wipe and rebuild it. Ask me up to eight questions, one at a time, about: what was detected, whether it ran, whether anyone had remote access, whether passwords are saved in the browser, whether symptoms continue after scans, how important the data on it is, whether I have a backup from before the problem, and how much time I have.
Then give a recommendation with your reasons and your confidence. Lean toward rebuilding when in doubt, and say what I would lose by rebuilding and how to avoid losing it.
```

## Plan a rescue USB

```text
I need to make a rescue USB stick for a computer that may not start properly. I have [a working Windows PC / a Mac] and a [size] USB stick.
Explain the options: the Windows installation media from Microsoft, a bootable antivirus rescue disk, and a Windows PE rescue environment such as Hiren's BootCD PE. For each, tell me what it is good for, where the official download page is (just the site name; I will type it), and how to check I have the genuine file.
Then guide me through making the one I choose, step by step, and warn me before any step that erases a drive.
```

## Repair Windows that will not start properly

```text
My Windows [10 / 11] computer [will not start / crashes / starts very slowly / shows errors] after [an update / a malware infection / a power cut]. Guide me through the built-in repair options in this order, waiting for me after each: Safe Mode, Startup Repair, uninstalling the latest update, System Restore, the SFC and DISM repair commands, a disk check, reinstalling Windows while keeping my files, and finally a full reset.
For each, explain what it can fix, what it can change or remove, and how to undo it if possible. Tell me if BitLocker might ask for a recovery key, and where to find it (my Microsoft account or my organization), without asking me for the key.
```

## Restore my data safely

```text
I have rebuilt my computer and want to restore my files from [OneDrive / an external drive / Kopia / Time Machine / another backup]. The problem started around [date].
Guide me to: pick a backup from before that date with a safety margin, scan the restored files before opening them, restore documents and photos but not programs or installers, and reinstall programs fresh from official sources. Warn me about any file types I should not restore.
```

## Is it really gone?

```text
I cleaned or rebuilt my computer [days] ago. Give me a checklist for the next two weeks to confirm the infection is gone and my accounts are safe: what to look for on the computer (pop-ups, new programs, browser extensions, startup items), what to check in my email and bank accounts, and which signs mean I should rebuild again. Keep it short enough to print.
```

## For helpers: remote triage notes

```text
I am an IT helper supporting a family member or small business remotely. Turn my notes below into a short incident record: timeline (with times and time zone), what was detected, actions taken, accounts reset, devices isolated or rebuilt, data restored and from which backup date, open questions, and follow-up checks with dates. Do not add facts that are not in my notes.

---
[paste notes]
---
```

See also: [recovery toolkit](../docs/recovery-toolkit.md), [cleaning up after malware](../docs/malware-recovery.md), [triage prompts](triage-prompts.md), and [helper prompts](helper-prompts.md).

Back to the [prompts index](README.md).
