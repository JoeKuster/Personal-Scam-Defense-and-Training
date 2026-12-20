# Linux

Desktop Linux sees far less scam software than Windows, mostly because fewer people use it. That is luck, not armor. Phishing pages, fake support calls, and payment scams work the same in any browser, and the paste-a-command trick is aimed squarely at people who are used to a terminal.

This page assumes a mainstream desktop distribution such as Ubuntu, Linux Mint, Fedora, or Debian.

## An old PC that cannot run Windows 11

Two free options keep unsupported hardware safe:

- **[ChromeOS Flex](https://chromeenterprise.google/os/chromeosflex/).** Google's free system for older PCs and Macs. It behaves like a Chromebook: a browser, automatic updates, and very little to break. This is usually the best choice for a non-technical person. Check that the model is on Google's certified list.
- **A long-term support Linux distribution,** such as Ubuntu LTS or Linux Mint. More flexible, and it needs a helper who is comfortable with it.

Do not hand a non-technical person a system the helper cannot support.

## Do these first

| # | Setting | How | Why |
| --- | --- | --- | --- |
| 1 | Stay on a supported release | Check your version against [endoflife.date](https://endoflife.date/) | An expired release gets no fixes |
| 2 | Automatic security updates on | Ubuntu and Mint: Software and Updates, or Update Manager preferences. Fedora: Software > Update preferences | Closes known holes without relying on memory |
| 3 | Everyday account is not an administrator | Settings > Users. Keep a separate admin account for the helper | The `sudo` password prompt becomes a moment to stop |
| 4 | Full-disk encryption | Chosen at install time. It cannot easily be added later | A stolen laptop cannot be read |
| 5 | Firewall on | Ubuntu and Mint: enable `ufw` or the Firewall Configuration tool. Fedora: on by default | Blocks unwanted incoming connections |
| 6 | Screen lock on suspend and after a few idle minutes | Settings > Privacy or Screen Lock | An unattended PC is an open one |
| 7 | Backups on, to a drive or cloud you control | Deja Dup (Backups) or Timeshift | Mistakes, theft, and failed drives |

## Close the scam routes

- **Install software from the distribution's own app store or repositories first.** For anything else, use the maker's official site or a verified Flatpak or Snap publisher. Anyone can publish to community stores, so check the publisher name.
- **Never run a command you do not understand.** That includes `curl ... | sh` lines from a web page, a forum, a video description, or an AI assistant. A one-line install is a stranger's program running with your access.
- **Never type your password for a command someone else gave you.** `sudo` hands over the whole computer.
- **No remote access tools or SSH server** unless your helper set them up. Check with `systemctl status ssh` (or `sshd`) if you are unsure, or ask your helper.
- **Do not add third-party repositories or keys** on a stranger's instructions.
- **The browser is the main risk.** Turn on its strongest phishing protection, block notification requests, and keep extensions few. See [free tools](../free-tools.md#safer-browsing).
- **Secure Boot stays on** unless a helper has a specific reason to turn it off.

## The paste-a-command trick on Linux

Fake "verify you are human" pages detect the operating system and show a terminal command for Linux users too. Fake "fix" posts on forums and in video comments do the same.

- No website needs you to open a terminal to prove you are human.
- If you already ran one: disconnect from the internet and follow [if you were scammed](../if-you-were-scammed.md). Change passwords from a different device. Treat browser-saved passwords, SSH keys, and any wallet files on that machine as stolen.

## Habits

- Scam calls about "your Windows computer" are scams on any system. So are calls about your Linux one.
- Antivirus is not the gap on desktop Linux. Updates, careful installs, and the [two rules](../methodology.md#the-two-rules) are.
- A password manager and passkeys work the same here as anywhere. See [Tier 1](../tier-1-family-basics.md).

## Official guides

[Ubuntu security](https://ubuntu.com/security), [Ubuntu Pro](https://ubuntu.com/pro) (free for personal use on a small number of machines, and extends security coverage), [Fedora documentation](https://docs.fedoraproject.org/), [Linux Mint documentation](https://linuxmint.com/documentation.php), [Debian security information](https://www.debian.org/security/).

Back to the [platform guides](README.md).
