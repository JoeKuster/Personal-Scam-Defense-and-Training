# Glossary

![Plain meanings for every technical word in this guide.](../assets/headers/docs-glossary.svg)

Checked December 2026.

Plain-language meanings for the words used in this repository. Listed A to Z.

Jump to: [0-9](#0-9), [A](#a), [B](#b), [C](#c), [D](#d), [E](#e), [F](#f), [G](#g), [H](#h), [I](#i), [J](#j), [L](#l), [M](#m), [N](#n), [O](#o), [P](#p), [Q](#q), [R](#r), [S](#s), [T](#t), [U](#u), [V](#v), [W](#w), [X](#x), [Z](#z)

## 0-9

| Term | What it means |
| --- | --- |
| 3-2-1 backup | Three copies, on two kinds of storage, with one somewhere else. See [backups](backups.md). |

## A

| Term | What it means |
| --- | --- |
| ACR (automatic content recognition) | A smart TV feature that samples what is on screen to work out what you are watching, for advertising. See [smart TVs and streaming devices](smart-tvs-and-streaming.md). |
| Admin (administrator) account | A computer account that is allowed to install software and change system settings. Everyday use is safer from a standard account. |
| Adversary in the middle (AiTM) | A fake sign-in page that passes your password and code to the real site and keeps the session it gets back. Passkeys defeat it. See [beyond the password](beyond-the-password.md). |
| Adware | An app whose real job is to show ads, often full-screen and hard to close. Usually arrives disguised as a "cleaner" or "booster." |
| After-action review | A short meeting after an exercise or incident to list what went well, what to fix, and who fixes it. See [tabletop exercises](tabletop-exercises.md). |
| AI agent | An AI tool that can take actions for you, such as browsing, clicking, sending, or running commands, not only answer questions. |
| Air gap | Keeping a device off every network, so data reaches it only by hand, for example on a USB drive. See [end-of-life devices](end-of-life.md). |
| Allow-list | A list of approved apps. Anything not on the list cannot be installed. The opposite of trying to list everything bad. |
| Ansible | Free, open-source software that applies settings to many machines over SSH or WinRM, described in YAML playbooks. See [systems management](systems-management.md). |
| Antivirus | Software that looks for and blocks known malicious programs. Windows, Mac, Android, and iPhone all have protection built in. |
| API key | A long secret code that lets a program use a paid service on your account. Treat it like a password. |
| Authenticator app | An app that shows a short, changing code or an approval prompt as your second step when signing in. |
| Azure Arc | A Microsoft service that lists and manages machines outside Azure from the Azure portal. The core is free; many add-on services are paid. See [systems management](systems-management.md). |

## B

| Term | What it means |
| --- | --- |
| Background account | In the worked example, an account the helper creates and runs for a protected user so that devices can be managed. The protected user never needs its password. |
| Backup | A second copy of your photos, contacts, and files, kept somewhere other than the device. |
| BEC (business email compromise) | A scam where a criminal pretends to be a boss, vendor, or customer by email to redirect a payment. |
| Blue team, red team | Security jobs. The blue team defends. The red team tests defenses by attacking them with permission. |
| Browser | The app you use to open websites, such as Chrome, Safari, Edge, or Firefox. |

## C

| Term | What it means |
| --- | --- |
| Carrier | The company that provides your mobile phone service. |
| Certificate authority (CA) | The system that issues digital certificates and vouches for them. You can run a private one for your own devices. See [encryption and PKI](encryption-and-pki.md). |
| Checkpoint (snapshot) | A saved point in time for a virtual machine that you can roll back to. See [learning labs](learning-labs.md). |
| ClickFix | The security industry's name for the fake CAPTCHA trick. See Fake CAPTCHA. |
| Clipboard | Where your device holds what you last copied, until you paste it. |
| Code signing | Adding a digital signature to a script or program so a computer can check who made it and that it has not changed. See [encryption and PKI](encryption-and-pki.md). |
| Code word | See Family passcode. |
| Compliance policy | A set of minimum rules for a managed device, such as "has a PIN" or "is updated." The helper is alerted when a device falls below them. |
| Compliant device | A device that a management tool has checked and found to meet the rules: encrypted, updated, and protected. |
| Conditional Access | A Microsoft feature that decides whether a sign-in is allowed based on conditions, such as "only from a healthy, managed device." Other platforms call this context-aware access. |
| Configuration drift | Settings slowly moving away from how they were set, through changes, updates, or fixes that were never undone. |
| Connector | A link that lets an AI assistant read or act in another account, such as email or files. |
| Consent phishing | Tricking someone into clicking "Allow" so an attacker's app can read their mail or files, with no password needed. See [beyond the password](beyond-the-password.md). |
| Contact-first rule | Nobody who contacts you first gets a code, a password, a payment, or access to your device. |
| Control | Any setting, tool, or habit that lowers a risk. A screen lock is a control. So is a call-back rule. |
| Credit freeze | A free lock on your credit file (US) that stops anyone opening new credit in your name. You can lift it whenever you need to. |
| Credit monitoring | A service that tells you after something changes on your credit file. It reports. It does not prevent. See [credit freezes](credit-freeze.md). |

## D

| Term | What it means |
| --- | --- |
| Data broker | A company that collects and sells personal details about people. See [security versus privacy](security-vs-privacy.md). |
| Data loss prevention (DLP) | Business tools that spot sensitive data, such as card or Social Security numbers, and warn or block before it is shared. See [sensitive data storage](sensitive-data-storage.md). |
| Deepfake | Audio, video, or a picture made by a computer to look or sound like a real person. |
| Device code phishing | Getting someone to type an attacker's code into the real sign-in page, which signs the attacker's device in as them. See [beyond the password](beyond-the-password.md). |
| Disaster recovery plan | A written plan for getting data and systems back after a loss, with priorities, who does what, and tested restores. See [disaster recovery](disaster-recovery.md). |
| DMARC, SPF, DKIM | Three settings a business publishes so other mail systems can tell real email from its domain apart from forgeries. |
| DNS | The internet's phone book. It turns a name like example.com into the address a device connects to. |

## E

| Term | What it means |
| --- | --- |
| EDR (endpoint detection and response) | Security software that watches a computer's behavior, not only known bad files, and helps investigate and undo an attack. |
| Elicitation | Steering a conversation so that you reveal details without noticing, for example by saying something wrong so you correct it. See [trusted communication plan](trusted-communication.md). |
| Encryption | Scrambling a device's storage so a thief cannot read it without your password or recovery key. BitLocker (Windows) and FileVault (Mac) do this. |
| End of support (end of life) | The date after which a device or program no longer gets security fixes. |
| End-of-life (EOL) | A device or system the maker no longer updates. New security holes stay open forever. |
| End-to-end encryption | Encryption where only the sender and recipient can read the data, not the company in the middle. See [encryption and PKI](encryption-and-pki.md). |
| Endpoint | Any device a person uses: phone, tablet, laptop, desktop. |
| eSIM | A SIM card built into the phone and set up by software, with no plastic card to swap. |
| Extension or add-on | A small program installed in a browser. It can read the pages you open. |

## F

| Term | What it means |
| --- | --- |
| Factory reset | Erasing a device back to the state it was in when new. |
| Fake CAPTCHA | A fake "prove you are human" page that tells you to press keys and paste a command. Doing so installs malicious software. |
| Family passcode | A word or short phrase your family and helper agree on in private and never send in a message. It can only say no: a caller who knows it still gets a call back. A caller asking for money, a code, or access must say it. See the [trusted communication plan](trusted-communication.md). |
| FIDO2 | The open standard behind passkeys and hardware security keys. See [passkeys](passkeys.md). |
| Filtering DNS | A DNS service that refuses to look up known scam, malware, or ad sites, so they fail to load in any app. |
| Firewall | Built-in protection that refuses unwanted incoming connections. |
| Firmware | The built-in software of a device such as a router, camera, or TV. It needs updates like any other software. |
| Fraud alert | A free note on a US credit file asking lenders to check identity before opening credit. Weaker than a freeze. See [credit freezes](credit-freeze.md). |
| Full-disk encryption | A setting that scrambles everything on a drive so a thief cannot read it without your passcode or key. |
| Fully managed (Android) | A setup where the whole phone is controlled by a management service. It requires a factory reset to start. |

## G

| Term | What it means |
| --- | --- |
| Global Privacy Control | A browser setting that tells websites not to sell or share your data. See [security versus privacy](security-vs-privacy.md). |
| Guest network | A second Wi-Fi name on your router whose devices can reach the internet and cannot reach your main devices. |

## H

| Term | What it means |
| --- | --- |
| Hardening | Changing a device's settings so there are fewer ways in. |
| Hardware security key | A small USB or tap-to-phone device that holds a passkey and cannot be copied. YubiKey is a well-known brand. |
| Home lab | Spare or virtual computers set up at home for safe practice. See [learning labs](learning-labs.md). |

## I

| Term | What it means |
| --- | --- |
| Immutable storage | Backup storage that cannot be changed or deleted for a set time, even by an administrator. See [disaster recovery](disaster-recovery.md). |
| Incident response plan | A short written plan of who does what when something goes wrong, agreed in advance. See the [incident response playbook](../playbooks/business-incident-response.md). |
| Infostealer | Malware that copies saved passwords, sign-in sessions, and wallet files and sends them to a criminal. See [runbook 3](disaster-recovery.md#runbook-3-information-stealing-malware). |
| Inject | A new fact dropped into a practice exercise to make it harder. |
| IoT (Internet of Things) | Everyday devices that connect to the internet: TVs, cameras, speakers, plugs, thermostats. |
| IP address | The number that identifies an internet connection or a device on a network. |
| ISO file | A single file that holds an installer disc, used to install an operating system in a virtual machine. |

## J

| Term | What it means |
| --- | --- |
| Jailbreaking or rooting | Removing a phone maker's locks so it runs anything. It also removes protections. See [end-of-life devices](end-of-life.md#jailbreaking-and-rooting-phones-research-carefully-first). |
| Juice jacking | Using a tampered USB charging port or cable to reach a phone's data. Rare, but easy to prevent. See [USB data blockers](travel-and-borders.md#usb-data-blockers). |

## L

| Term | What it means |
| --- | --- |
| Legacy contact | A person you name in an account's settings who can get access after your death. |
| Lockdown Mode | An Apple setting for people at high risk that switches off features attackers often abuse. |

## M

| Term | What it means |
| --- | --- |
| Malware | Any software made to harm you or steal from you. Viruses and ransomware are kinds of malware. |
| MDM (mobile device management) | A service that lets a helper or company set rules on devices from a distance: required PIN, approved apps, remote lock, and remote erase. |
| MDR (managed detection and response) | A paid team that watches your security alerts around the clock and responds for you. |
| MFA, 2FA, or two-step sign-in (multi-factor or two-factor authentication) | Signing in with two things: something you know (a password) plus something you have (a phone prompt, code, or security key). Also called two-step verification. |

## N

| Term | What it means |
| --- | --- |
| Network segmentation | Splitting one network into separate parts so that a problem in one part cannot reach the others. |
| NFC | The short-range radio behind tap-to-pay. Some security keys use it to tap on a phone. |

## O

| Term | What it means |
| --- | --- |
| Offline backup | A backup copy that is unplugged or otherwise out of reach of the computer, so ransomware cannot touch it. See [backups](backups.md). |
| OSINT (open source intelligence) | Information gathered from public sources: people-search sites, social media, breach data. Scammers use it to sound like they know you. See [trusted communication plan](trusted-communication.md). |
| Operating system (OS) | The main software that runs a device, such as Android, iOS, Windows, or macOS. |

## P

| Term | What it means |
| --- | --- |
| Passcode | Two meanings in this guide: the PIN that unlocks a phone, and the family passcode. See Family passcode. |
| Passkey | A newer way to sign in with your fingerprint, face, or device PIN in place of a password. A passkey cannot be typed into a fake site. |
| Passphrase | A password made of several words, such as the one that unlocks an encrypted drive. For the family check on callers, see Family passcode. |
| Password manager | An app that creates and remembers a different strong password for every site and fills it in only on the real site. |
| Passwordless | Signing in with no password at all, usually with a passkey. |
| Phishing | A message that pretends to be from a company or person you trust to get you to click a link, share a code, or pay. |
| Phishing-resistant MFA | A second step that cannot be handed to a fake website, such as a passkey or security key. |
| Phishing-resistant sign-in | A sign-in method, such as a passkey or security key, that will not answer a fake website. See [passkeys](passkeys.md). |
| PKI (public key infrastructure) | The certificates, certificate authorities, and rules that let devices prove who they are and sign code. See [encryption and PKI](encryption-and-pki.md). |
| Playbook (Ansible) | A file listing the settings and steps Ansible applies to a group of machines. Not the same as this guide's playbooks folder. See [systems management](systems-management.md). |
| Pop-up | A small window or message that appears on top of what you were doing. Many fake virus warnings are pop-ups. |
| Port forwarding | A router setting that lets the internet reach one device in your home. Remove any you do not recognize. |
| Port-out or SIM swap | A scam where a criminal convinces your phone carrier to move your number to their SIM, so they receive your calls and text codes. |
| Power of attorney | A legal document in which a person names someone to act for them, for example on money matters. See the [caregiver pack](scenarios.md#caregiver-and-older-relative-pack). |
| Private DNS | The Android setting where you enter a filtering DNS provider's name. |
| Project, skill, custom assistant | Names different AI assistants use for a saved helper with its own instructions and files. The names change often. |
| Prompt bombing (MFA fatigue) | Sending sign-in approval prompts over and over until someone taps yes. Never approve one you did not start. See [beyond the password](beyond-the-password.md). |
| Prompt injection | Hidden instructions inside a web page, email, or document that try to steer an AI assistant reading it. |
| Protected user | In this repository, the person being looked after. No technical skill is expected. |
| Protection matrix | A table of threats (rows) against protection levels (columns), with a score in each cell. It shows where you are weak and what to add next. |

## Q

| Term | What it means |
| --- | --- |
| QR code | A square barcode you scan with a phone camera. It opens a link, so treat it like a link from whoever put it there. |

## R

| Term | What it means |
| --- | --- |
| Ransomware | Malicious software that locks or scrambles your files and demands payment. |
| Recovery key | A long code that unlocks an encrypted device or backup if the password is lost. Keep a paper copy away from the device. See [encryption and PKI](encryption-and-pki.md). |
| Recovery phone and recovery email | The phone number and second email address an account uses to let you back in if you forget the password. |
| Recovery point objective (RPO) | How much recent data you can afford to lose, which sets how often you back up. See [disaster recovery](disaster-recovery.md). |
| Recovery scam | A second scam where someone offers to get your lost money back for a fee. |
| Recovery time objective (RTO) | How long you can be without a system before it really hurts. See [disaster recovery](disaster-recovery.md). |
| Remediation | Putting a setting back the way it should be, by hand or automatically by a management tool. |
| Remote access tool | An app that lets someone see or control a device from elsewhere. Useful for a trusted helper, dangerous in a stranger's hands. |
| Router | The box that provides Wi-Fi at home. |
| Runbook | Step-by-step instructions for one situation, written in advance, such as a hacked email account. See [disaster recovery](disaster-recovery.md). |

## S

| Term | What it means |
| --- | --- |
| Sandbox | A safe, separate copy of a system for practice, where mistakes do not touch real data. |
| Scenario pack | A small set of mostly free controls for one specific worry, such as an aging parent or a business that pays invoices. Works at any tier. |
| Second person | Someone other than the helper, named on the printed sheet, whom the protected user calls if the helper ever asks for money or secrets, or if something feels wrong. |
| Secure DNS | Encrypted address lookups (DNS over HTTPS or DNS over TLS), so your internet provider cannot read them. See [security versus privacy](security-vs-privacy.md). |
| Secure web gateway | A business service that checks all web traffic from a device, not only site names. |
| Security baseline | A published list of recommended settings for a device or program. See [hardening devices](device-hardening.md) and the [baselines catalog](security-baselines.md). |
| Security key | A small physical device (USB or tap) used as a very strong second sign-in step. |
| Security patch | An update that fixes a security hole. |
| Sensitivity label | A Microsoft Purview tag on a file or email, such as Confidential, that can add encryption and markings that travel with it. See [sensitive data storage](sensitive-data-storage.md). |
| Session cookie | The small file that proves to a site you already signed in. If stolen, it can let someone in without your password, so sign out everywhere after any theft. See [beyond the password](beyond-the-password.md). |
| Sextortion | A threat to share a private picture unless the victim pays or sends more. |
| Sideloading | Installing an app from outside the official app store. A common way junk and malware arrive. |
| Sign-in session | The "stay signed in" state a browser keeps. A thief who copies it is signed in as you without the password. |
| SIM swap | Persuading a carrier to move your phone number to the attacker's SIM or eSIM, so they get your text codes. See [beyond the password](beyond-the-password.md#phone-number-takeover). |
| Single sign-on (SSO) | Signing in once to reach several apps, usually through a work or school account. |
| Smishing | Phishing by text message. |
| SOC (security operations center) | A team that monitors security alerts. |
| Stalkerware | Hidden software that lets someone watch another person's phone: messages, location, calls. See the [stalkerware and trackers pack](scenarios.md#stalkerware-and-trackers-pack). |
| Standard user | A computer account that cannot install most software or change system settings without an admin's password. |
| STIG | Security Technical Implementation Guide: the US Department of Defense's strict settings for a specific product. See [security baselines](security-baselines.md). |
| Sync | Keeps the same files on every device, and copies deletions and damage too. Not a backup. See [backups](backups.md). |

## T

| Term | What it means |
| --- | --- |
| Tabletop exercise | A talk-through of a made-up incident, to find gaps in a plan without touching real systems. See [tabletop exercises](tabletop-exercises.md). |
| Tenant | An organization's private space in a cloud service such as Microsoft 365 or Google Workspace. It holds the organization's accounts, devices, and rules. |
| Terminal, Run box, PowerShell | Places on a computer where typed commands run. No website needs you to open one. |
| Tier | A level of protection in this repository, from 0 (free basics) to 4 (enterprise grade). Each tier includes the ones below it. |
| Tor | A free browser that hides your location by passing traffic through several volunteer computers. See [security versus privacy](security-vs-privacy.md). |
| Trusted contact | A person a bank or investment firm may contact if it suspects fraud or cannot reach you. They cannot move money. See the [caregiver pack](scenarios.md#caregiver-and-older-relative-pack). |
| Trusted helper | The one named person who handles the technical side for a protected user. |
| Trusted-helper rule | Only your named helper connects to your device, and only after you asked for help. |
| Two-step sign-in | See MFA. |

## U

| Term | What it means |
| --- | --- |
| UPnP | A router feature that lets devices open their own paths in from the internet. Safer switched off. See [home network](home-network.md). |
| USB data blocker | A small adapter that passes power but not data, so a public charger cannot talk to your phone. See [USB data blockers](travel-and-borders.md#usb-data-blockers). |

## V

| Term | What it means |
| --- | --- |
| Virtual machine (VM) | A whole pretend computer running in a window on your real one. Used for safe practice. See [learning labs](learning-labs.md). |
| Vishing | Phishing by voice call. |
| VLAN | A way for one router or switch to run several separate networks. See [home network](home-network.md). |
| VPN | A service that hides your traffic from the network you are on. It does not stop phishing, scam calls, or malware. |

## W

| Term | What it means |
| --- | --- |
| Windows Hello | The face, fingerprint, or PIN sign-in on a Windows PC. The PIN works only on that PC. |
| Windows LAPS | A free Windows feature that gives each PC a unique, regularly changed local administrator password. See [Tier 3](tier-3-small-business.md). |
| Winget | The Windows Package Manager, a free Microsoft tool that installs and updates programs from a command. See [home network](home-network.md). |
| Work profile | An Android setup that manages only a separate work area of the phone and leaves the personal side alone. |
| WPA2 and WPA3 | The current locks for Wi-Fi. WPA3 is the newest. Older ones (WEP, or "open") are not safe. |
| WPS | A push-button way to join Wi-Fi that is easy to attack. Safer switched off. |

## X

| Term | What it means |
| --- | --- |
| XDR (extended detection and response) | EDR that also covers email, sign-ins, and cloud apps in one place. |

## Z

| Term | What it means |
| --- | --- |
| Zero trust | A way of designing security that never trusts a device or person because of where they are. Check every time, and give the least access that does the job. See [zero trust networking](zero-trust.md). |


Back to the [README](../README.md).
