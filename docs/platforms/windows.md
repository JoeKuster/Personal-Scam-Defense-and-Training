# Windows

![The Windows settings that matter most, in order.](../../assets/headers/docs-platforms-windows.svg)

Checked December 2026.

For Windows 11. Windows 10 reached end of support on October 14, 2025. A Windows 10 PC can still get security fixes until October 12, 2027 by enrolling in Microsoft's [Extended Security Updates](https://www.microsoft.com/windows/extended-security-updates) program (Settings > Update and Security > Windows Update > Enroll now). That buys time, not a future. If the PC cannot run Windows 11, plan to replace it, or see the [Linux guide](linux.md) for ways to keep old hardware safe.

Most scam software reaches a Windows PC in one of three ways: the user installs it, the user is talked into letting someone connect, or the user pastes a command. The settings below target those three.

## Do these first

| # | Setting | Where | Why |
| --- | --- | --- | --- |
| 1 | Automatic updates on, and restart when asked | Settings > Windows Update | Closes known holes. Also check Settings > System > About: the version should be 25H2 or newer. Older versions of Windows 11 no longer get fixes |
| 2 | Everyday account is a **standard user**, with a separate administrator account | Settings > Accounts > Other users | Most junk needs admin rights to install. Do this with your helper, in this order: create the new administrator account, sign in to it once to prove the password works, write that password on paper, and only then change your everyday account to Standard. Never change the only administrator account to Standard |
| 2a | Administrator protection on, where offered | Windows Security > Account protection > Administrator protection, then restart | Every change that needs admin rights asks for your PIN, fingerprint, or face first. Use it as well as a standard account, or in place of one if a second account is too much to manage. It may not have reached every PC yet |
| 3 | Windows Security shows all green | Start > Windows Security | Confirms antivirus, firewall, and browser protection are on |
| 4 | Reputation-based protection: all switches on, including "Potentially unwanted app blocking" | Windows Security > App and browser control > Reputation-based protection settings | Blocks junk installers and fake download sites. Under Phishing protection, also tick the warning boxes. Those only work if you sign in to Windows by typing a password |
| 5 | Sign in with a PIN, fingerprint, or face (Windows Hello) | Settings > Accounts > Sign-in options | A PIN works only on this device, so it cannot be used from anywhere else. Still, never say it to anyone |
| 6 | Device encryption or BitLocker on, and the recovery key saved | Settings > Privacy and security > Device encryption. On Windows 11 Pro you may see BitLocker drive encryption | A stolen laptop cannot be read. If you signed in with a Microsoft account it is probably already on, with the recovery key saved to that account. Check that you can see the key by signing in to your Microsoft account from another device. If you use a local account, turn it on yourself and write the key on paper. Without the key you can be locked out for good |
| 7 | Backup on | Settings > Accounts > Windows Backup, or OneDrive folder backup | Ransomware and failed drives |
| 8 | Find my device on | Settings > Privacy and security > Find my device | Locate or lock a lost laptop |

Do steps 6 to 8 while signed in to the administrator account. Some of these settings are hidden from a standard account.

## Close the scam routes

| Setting | Where | Why |
| --- | --- | --- |
| Remove Quick Assist unless it is your chosen remote tool | Settings > Apps > Installed apps | Scammers ask victims to open it. They may also tell you to press Ctrl, the Windows key, and Q, or to reinstall it from the Microsoft Store. Removing it is a speed bump, not a lock |
| Remote Desktop off | Settings > System > Remote Desktop | Not needed at home |
| Uninstall remote access apps you did not choose (AnyDesk, TeamViewer, ScreenConnect, and similar) | Settings > Apps > Installed apps | A leftover remote tool is an open door |
| Block website notifications | Browser settings > Site permissions > Notifications | Fake virus warnings arrive as notifications |
| Turn on the browser's strongest protection | Edge: Settings > Privacy, search, and services > Security. Turn on Microsoft Defender SmartScreen and Scareware blocker, and switch on "Enhance your security on the web." Chrome: Settings > Privacy and security > Security > Enhanced protection | Blocks more fake sites and the full-screen fake virus pages |
| Review browser extensions and remove any you do not recognize | Browser menu > Extensions | Extensions can read every page you open |
| Show file extensions | File Explorer > View > Show > File name extensions | "invoice.pdf.exe" becomes visible |
| Controlled folder access on (optional) | Windows Security > Virus and threat protection > Manage ransomware protection | Stops unknown programs changing Documents, Pictures, Videos, Music, and Desktop. Expect some ordinary programs to fail to save until you allow them: select the "App is blocked" message, then "Add an allowed app." Best set up with a helper |
| Smart App Control on, where offered | Windows Security > App and browser control | Blocks untrusted programs outright. It can now be switched on without reinstalling Windows. It may be unavailable if the PC is managed by work or school or is in S mode. It can block older or home-made programs, so try it, and turn it off again if something you need stops working |
| Tamper Protection on | Windows Security > Virus and threat protection > Manage settings | Stops other programs switching your protection off |

## The paste-a-command trick on Windows

A fake "verify you are human" page tells you to press the Windows key and R, then Ctrl and V, then Enter. That runs a hidden command that installs password-stealing software. Newer versions ask for the Windows key and X, or tell you to paste into the address bar of File Explorer.

- **No real website ever asks you to open Run, PowerShell, Terminal, or Command Prompt, or to paste anything into the File Explorer address bar.** Close the tab. Windows will not warn you.
- The same goes for a page that asks you to open a file it just downloaded, or to install a browser add-on, to "verify."
- A standard account does **not** stop this. The command runs as you and can steal everything your account can reach.
- **If you already did it,** turn the PC off and leave it off. Call your helper. From a different device, change your email password first, then your bank's. If a site offers "sign out everywhere," use it. Treat every password saved on that PC as stolen. Then follow [if you were scammed](../if-you-were-scammed.md).
- At [Tier 2](../tier-2-managed-family.md), a helper can disable the Run box and restrict PowerShell for the protected user's account by policy.

## Habits

- Install programs from the Microsoft Store or the maker's own site. Type the address yourself. Sponsored search results for popular software are a common source of fakes.
- Windows, Microsoft, and your internet provider will never call you about a virus, and no error message carries a phone number.
- A full-screen warning you cannot close is a web page. Hold the power button to shut down, or press Alt and F4.
- Do not open attachments you were not expecting, even from people you know. Check with them another way.

## For helpers: going further

- Managed policies, attack surface reduction rules, and application control: [Tier 2](../tier-2-managed-family.md) and the [managed enrollment playbook](../../playbooks/managed-enrollment.md).
- Microsoft's own guides: [Quick Assist, with Microsoft's scam warning](https://learn.microsoft.com/en-us/windows/client-management/client-tools/quick-assist), [passkeys in Windows](https://support.microsoft.com/en-us/windows/passkeys-in-windows-301c8944-5ea2-452b-9886-97e4d2ef4422), [Windows Security app](https://support.microsoft.com/en-us/windows/stay-protected-with-the-windows-security-app-2ae0363d-0ada-c064-8b56-6a39afb6a963), [manage user accounts](https://support.microsoft.com/en-us/windows/manage-user-accounts-in-windows-104dc19f-6430-4b49-6a2b-e4dbd1dcdf32), [device encryption](https://support.microsoft.com/en-us/windows/device-encryption-in-windows-cf7e2b6f-3e70-4882-9532-18633605b7df), [Smart App Control](https://support.microsoft.com/en-us/topic/what-is-smart-app-control-285ea03d-fa88-4d56-882e-6698afdb7003), [Windows 11 lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/windows-11-home-and-pro).

Back to the [platform guides](README.md).
