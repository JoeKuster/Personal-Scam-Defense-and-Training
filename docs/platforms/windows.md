# Windows

For Windows 11. Windows 10 reached end of support in October 2025. If the PC cannot run Windows 11, plan to replace it, or see the [Linux guide](linux.md) for ways to keep old hardware safe.

Most scam software reaches a Windows PC in one of three ways: the user installs it, the user is talked into letting someone connect, or the user pastes a command. The settings below target those three.

## Do these first

| # | Setting | Where | Why |
| --- | --- | --- | --- |
| 1 | Automatic updates on, and restart when asked | Settings > Windows Update | Closes known holes |
| 2 | Everyday account is a **standard user**, with a separate administrator account | Settings > Accounts > Other users | Most junk needs admin rights to install. Write down the admin password before you change anything |
| 3 | Windows Security shows all green | Start > Windows Security | Confirms antivirus, firewall, and browser protection are on |
| 4 | Reputation-based protection: all switches on, including "Potentially unwanted app blocking" | Windows Security > App and browser control | Blocks junk installers and fake download sites |
| 5 | Sign in with a PIN, fingerprint, or face (Windows Hello) | Settings > Accounts > Sign-in options | A PIN works only on this device, so it is useless to a phishing site |
| 6 | Device encryption or BitLocker on, and the recovery key saved | Settings > Privacy and security > Device encryption | A stolen laptop cannot be read. Without the recovery key you can lock yourself out, so confirm it is saved to your Microsoft account or printed |
| 7 | Backup on | Settings > Accounts > Windows Backup, or OneDrive folder backup | Ransomware and failed drives |
| 8 | Find my device on | Settings > Privacy and security > Find my device | Locate or lock a lost laptop |

## Close the scam routes

| Setting | Where | Why |
| --- | --- | --- |
| Remove Quick Assist unless it is your chosen remote tool | Settings > Apps > Installed apps | Scammers ask victims to open it |
| Remote Desktop off | Settings > System > Remote Desktop | Not needed at home |
| Uninstall remote access apps you did not choose (AnyDesk, TeamViewer, ScreenConnect, and similar) | Settings > Apps > Installed apps | A leftover remote tool is an open door |
| Block website notifications | Browser settings > Site permissions > Notifications | Fake virus warnings arrive as notifications |
| Turn on the browser's strongest protection | Edge: Privacy, search, and services. Chrome: Privacy and security > Safe Browsing > Enhanced protection | Blocks more fake sites and scareware pages |
| Review browser extensions and remove any you do not recognize | Browser menu > Extensions | Extensions can read every page you open |
| Show file extensions | File Explorer > View > Show > File name extensions | "invoice.pdf.exe" becomes visible |
| Controlled folder access on (optional) | Windows Security > Virus and threat protection > Ransomware protection | Stops unknown programs changing your documents. It can block legitimate apps until you allow them |
| Smart App Control on, where offered | Windows Security > App and browser control | Blocks untrusted programs outright. It is not available on every PC |

## The paste-a-command trick on Windows

A fake "verify you are human" page tells you to press the Windows key and R, then Ctrl and V, then Enter. That runs a hidden command that installs password-stealing software.

- **No real website ever asks you to open Run, PowerShell, Terminal, or Command Prompt.** Close the tab.
- A standard account does **not** stop this. The command runs as you and can steal everything your account can reach.
- If you already did it: disconnect from the internet, and follow [if you were scammed](../if-you-were-scammed.md). Change your passwords from a different device, starting with email. Passwords saved in the browser should be treated as stolen.
- At [Tier 2](../tier-2-managed-family.md), a helper can disable the Run box and restrict PowerShell for the protected user's account by policy.

## Habits

- Install programs from the Microsoft Store or the maker's own site. Type the address yourself. Sponsored search results for popular software are a common source of fakes.
- Windows, Microsoft, and your internet provider will never call you about a virus, and no error message carries a phone number.
- A full-screen warning you cannot close is a web page. Hold the power button to shut down, or press Alt and F4.
- Do not open attachments you were not expecting, even from people you know. Check with them another way.

## For helpers: going further

- Managed policies, attack surface reduction rules, and application control: [Tier 2](../tier-2-managed-family.md) and the [managed enrollment playbook](../../playbooks/managed-enrollment.md).
- Microsoft's own guides: [Windows Security app](https://support.microsoft.com/en-us/windows/stay-protected-with-the-windows-security-app-2ae0363d-0ada-c064-8b56-6a39afb6a963), [manage user accounts](https://support.microsoft.com/en-us/windows/manage-user-accounts-in-windows-104dc19f-6430-4b49-6a2b-e4dbd1dcdf32), [device encryption](https://support.microsoft.com/en-us/windows/device-encryption-in-windows-cf7e2b6f-3e70-4882-9532-18633605b7df), [Smart App Control](https://support.microsoft.com/en-us/topic/what-is-smart-app-control-285ea03d-fa88-4d56-882e-6698afdb7003), [Windows 11 lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/windows-11-home-and-pro).

Back to the [platform guides](README.md).
