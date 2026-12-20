# macOS

Macs have strong built-in protection, and they are targeted anyway. Password-stealing software for Mac is common, and it almost always arrives because the user was talked into bypassing the Mac's own warnings or pasting a command into Terminal.

Apple supports the current macOS version and, in practice, the two before it with security updates. Check your Mac's version under Apple menu > About This Mac, and compare with [Apple security releases](https://support.apple.com/en-us/100100).

## Do these first

| # | Setting | Where | Why |
| --- | --- | --- | --- |
| 1 | Automatic updates on, including security responses and system files | System Settings > General > Software Update > Automatic Updates | Closes known holes quickly |
| 2 | Everyday account is **Standard**, with a separate Administrator account | System Settings > Users and Groups | An admin password prompt becomes a moment to stop and think. Write down the admin password first |
| 3 | Allow applications from "App Store and Known Developers" (or App Store only) | System Settings > Privacy and Security | Gatekeeper blocks unsigned software |
| 4 | FileVault on, and the recovery key saved | System Settings > Privacy and Security > FileVault | A stolen Mac cannot be read |
| 5 | Firewall on | System Settings > Network > Firewall | Blocks unwanted incoming connections |
| 6 | Find My Mac on | System Settings > your name > iCloud > Find My Mac | Locate, lock, or erase a lost Mac |
| 7 | Time Machine or iCloud backup on | System Settings > General > Time Machine | Ransomware, theft, and failed drives |
| 8 | Require password immediately after sleep or screen saver | System Settings > Lock Screen | An unattended Mac is an open one |

## Close the scam routes

| Setting | Where | Why |
| --- | --- | --- |
| All sharing services off unless you use them: Screen Sharing, Remote Login, Remote Management, File Sharing | System Settings > General > Sharing | These are remote access doors |
| Check for configuration profiles you did not install | System Settings > General > Device Management | A rogue profile can redirect your traffic or install software. No entry there is normal for a personal Mac |
| Review which apps have Accessibility, Screen Recording, and Full Disk Access | System Settings > Privacy and Security | These permissions let an app watch and control the Mac |
| Review login items and background items | System Settings > General > Login Items and Extensions | Malware keeps itself running here |
| Safari: fraudulent website warning on, and block notification requests | Safari > Settings > Security, and Websites > Notifications | Fake virus warnings arrive as notifications |
| Remove browser extensions you do not recognize | Safari > Settings > Extensions, or the Chrome menu | Extensions can read every page |

## The two tricks that beat a Mac's protection

**"Right-click and choose Open," or "go to Privacy and Security and click Open Anyway."** Any installer that comes with instructions for getting past the Mac's warning is malware until proven otherwise. Legitimate software from known developers opens without that step.

**"Open Terminal and paste this."** A fake "verify you are human" page, a fake meeting-app download, or a fake support chat gives you a line to paste. It installs password-stealing software.

- No real website asks you to open Terminal. Close the tab.
- **Never type your Mac password into a window that appeared right after you downloaded or opened something.** Real system prompts come from System Settings or a named Apple installer.
- If you already did either: disconnect from the internet and follow [if you were scammed](../if-you-were-scammed.md). Change your passwords from a different device, starting with your Apple Account and email. Treat passwords saved in the browser, and any crypto wallet on the Mac, as stolen.

## Habits

- Install from the Mac App Store or the developer's own site, typed by you. Sponsored search results are a common source of fake installers.
- Apple will never call you about a virus, and a browser page cannot scan your Mac.
- Use the Passwords app and passkeys. A password manager will not fill on a fake site.
- A full-screen warning is a web page. Press Command and Q to quit the browser, or hold the power button.

## If you are a likely target

[Lockdown Mode](https://support.apple.com/en-us/105120) sharply limits what messages, websites, and attachments can do. It is meant for people who may be personally targeted. See the [high-risk person pack](../scenarios.md#high-risk-person-pack).

## Apple's own guides

[Update macOS](https://support.apple.com/en-us/108382), [safely open apps on your Mac](https://support.apple.com/en-us/102445), [FileVault](https://support.apple.com/guide/mac-help/protect-data-on-your-mac-with-filevault-mh11785/mac), [Time Machine](https://support.apple.com/en-us/104984), [Find My](https://support.apple.com/find-my), [Personal Safety User Guide](https://support.apple.com/guide/personal-safety/welcome/web).

Back to the [platform guides](README.md).
